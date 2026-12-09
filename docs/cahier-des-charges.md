# Cahier des charges — Optimisation des démarques hebdomadaires (H&M)

## La question
Quels articles de la catégorie "Dresses" l'équipe merchandising d'H&M doit-elle démarquer chaque semaine pour écouler les stocks sans brader ceux qui se vendent déjà bien ?

---

## 1. La décision
Chaque semaine, le responsable merchandising de la catégorie choisit, pour chaque article, entre trois options : **ne rien faire (0 %)**, **démarquer de 15 %**, ou **démarquer de 30 %**.

Deux erreurs sont possibles :
- **Démarquer un article qui se serait vendu quand même** : perte sèche de la remise accordée sur chaque unité vendue.
- **Ne pas démarquer un article qui stagne** : l'article reste invendu en fin de saison, ce qui génère une perte sèche de 40 % de son prix initial (coût d'achat non amorti, hors éventuelle valeur de liquidation).

## 2. La cible
- **Variable cible (`nb_ventes`)** : le nombre d'unités vendues d'un article pendant la semaine suivante, mesuré par le nombre de lignes correspondantes dans `transactions_train.csv`.
- **Horizon et disponibilité** : la prédiction est effectuée chaque lundi matin pour la semaine à venir, et la vraie valeur est connue le dimanche soir.
- **Limites (ce que la cible ne capture pas)** : les retours clients (non enregistrés dans les transactions) et les ruptures de stock (un article en rupture affiche 0 vente même s'il était demandé).

## 3. Les métriques
- **Métrique métier** : la marge hebdomadaire estimée par article, sous l'hypothèse d'un coût d'achat égal à 40 % du prix initial $P_0$ : $\text{Marge} = \text{nb\_ventes} \times P_0 \times (1 - r - 0{,}40)$, avec $r \in \{0\,\%, 15\,\%, 30\,\%\}$.
- **Seuil d'utilité** : faire mieux en marge cumulée que la règle actuelle d'H&M, qui applique systématiquement une démarque de 30 % à tout article en vente depuis plus de 8 semaines.
- **Métrique modèle** : l'erreur absolue moyenne (MAE) sur le nombre hebdomadaire d'unités vendues (`nb_ventes`).

## 4. Les garde-fous
- **Plafond de remise** : remise limitée à 30 % maximum afin de préserver l'image de marque et d'éviter une dévalorisation perçue.
- **Protection des données personnelles et équité tarifaire** : aucune donnée client utilisée (`customers.csv` exclu) et aucune différenciation de prix selon le client ou le magasin.
- **Absence de fuite temporelle** : aucune information postérieure au lundi matin de la prédiction n'est utilisée en entrée du modèle, et l'évaluation s'effectue sur un découpage strictement chronologique (entraînement sur les premières semaines, test sur les dernières).
- **Respect de la licence** : aucune donnée brute ou agrégée n'est publiée sur le dépôt GitHub.
- **Supervision humaine** : le modèle fournit une recommandation chiffrée, mais la décision finale appartient au responsable merchandising.

## 5. Les données
- **Source** : jeu de données *H&M Personalized Fashion Recommendations*, compétition Kaggle (2022) — [Lien vers la compétition](https://www.kaggle.com/competitions/h-and-m-personalized-fashion-recommendations).
- **Licence et accès** : règlement de la compétition Kaggle. Usage non commercial uniquement, recherche académique et enseignement autorisés (art. 7.A). Redistribution interdite (art. 7.B) : les données ne figurent pas dans le dépôt GitHub, chaque utilisateur les télécharge depuis Kaggle après acceptation des règles.
- **Fichiers utilisés** : `transactions_train.csv` (date, identifiant article, prix) et `articles.csv` (caractéristiques des articles). Les fichiers `customers.csv` et `images/` sont exclus.
- **Période et volumétrie** : de septembre 2018 à septembre 2020, environ 31 millions de transactions portant sur 105 000 articles. L'étude se concentre sur la catégorie « Robes » (Dresses), agrégée par article et par semaine.
- **Données manquantes** : les coûts réels de production/achat (estimés par hypothèse à 40 % du prix), les niveaux de stock disponibles et le calendrier historique des promotions. Par ailleurs, les prix sont normalisés/transformés et ne correspondent pas à des euros réels ; le prix initial $P_0$ et les démarques passées sont donc estimés à partir du prix maximal historique observé par article.
---

## 6. Le plan de travail

### Approche de modélisation
1. **Méthode simple (référence naïve)** : les ventes de la semaine prochaine sont supposées égales aux ventes de la semaine en cours.
2. **Méthode intermédiaire (Jalon 2)** : régression linéaire (OLS) utilisant le prix actuel (et le taux de démarque appliqué), l'ancienneté de l'article et l'historique des ventes des semaines précédentes.
3. **Méthode avancée (présentation finale)** : modèle de boosting (LightGBM) intégrant les variables précédentes ainsi que des variables contextuelles (saisonnalité, sous-type d'article).
4. **Simulation de décision** : en faisant varier la variable de remise en entrée du modèle (0 %, 15 %, 30 %), on simule la demande et la marge attendue pour chaque scénario, puis on compare la politique optimale obtenue à la règle actuelle des 8 semaines.

### Répartition des rôles
| Rôle | Responsabilités | Membre |
| :--- | :--- | :--- |
| **Données** | Choisir la catégorie, extraire et agréger les ventes par article et par semaine | Germaine |
| **Modèle** | Construire le modèle naïf, la régression (OLS), puis le modèle de boosting | Rémi |
| **Métier et marge** | Fixer l'hypothèse de coût, formaliser la règle actuelle à battre et simuler la marge selon la remise | Chloé |
| **Revue** | Relire le code, vérifier l'absence de fuite de données et tenir `DECISIONS.md` à jour | Amine |

---

## 7. Qui nous sommes

### La persona : Méditerranée Consulting
**Méditerranée Consulting** est un cabinet de conseil spécialisé en stratégie et performance commerciale, avec une expertise en data analytics et en aide à la décision. Mandatés par **H&M**, nous accompagnons l'enseigne dans l'optimisation de ses décisions de merchandising et de politique tarifaire grâce à l'analyse de données et à la modélisation prédictive. Notre mission est d'aider les équipes commerciales à mieux anticiper les ventes et à optimiser les démarques afin de limiter les invendus, tout en préservant les marges et l'image de marque.  
Notre interlocuteur opérationnel est le **responsable merchandising de la catégorie**, et le **directeur commercial** signe et valide la politique de remise.

### L'équipe
- **Chloé** : bac spécialités mathématiques et physique-chimie, classe préparatoire PCSI/PSI au lycée Joffre (Montpellier), puis élève-ingénieure à Centrale Méditerranée (2A en MIE, 3A en option DDEFI, option [PRL en toutes lettres]). Stage en supply chain chez Delvaux (maroquinerie de luxe, groupe Richemont) en tant qu'assistante du *global demand planner*. *Métier visé* : merchandising ou développement/chef de produit dans la mode et le luxe. *Pourquoi ce track* : DDEFI était l'option la plus proche de mon projet ; elle m'apporte des bases solides en data et en finance pour comprendre les chiffres derrière les décisions de prix, de stock et d'assortiment. *Centres d'intérêt* : mode, art et expositions, activités manuelles (couture, scrapbooking).

- **Germaine** : baccalauréat spécialités mathématiques et physique-chimie et classes préparatoires MPSI/MP au Burkina Faso, puis cursus ingénieur à l'École Centrale Casablanca orienté transformation digitale et *data-driven decision making*. Stages de césure de 10 mois : conseil Technology & Digital chez PwC Maroc (gouvernance des données pour des institutions financières), puis conseil en mobilité urbaine. Actuellement en 3A à Centrale Méditerranée, option DDEFI (Analyse et données). *Métier visé* : consultante Data Analyst ou consultante en transformation digitale orientée business et finance d'entreprise. *Pourquoi ce track* : à l'intersection de la data, de la finance et du business, ce projet me permet d'exploiter les données pour analyser la rentabilité et accompagner la prise de décision. *Centres d'intérêt* : entrepreneuriat, lecture et musique.

- **Rémi** : bac mention très bien (spécialités mathématiques, physique-chimie, sciences de l'ingénieur, option maths expertes), prépa PTSI/PT aux Lazaristes (Lyon), puis Centrale Méditerranée (2A parcours DMC : systèmes dynamiques, théorie des valeurs extrêmes, machine learning ; 3A parcours DDEFI). Deux ans d'alternance à l'Institut de Mathématiques de Marseille (I2M) sur la modélisation statistique des événements extrêmes (revue scientifique sur le Double Machine Learning et le Super Learner). *Métier visé* : analyste quantitatif, analyste des risques de marché ou structureur en finance de marché. *Pourquoi ce track* : appliquer les probabilités, les statistiques et le machine learning à des problèmes concrets de décision sous incertitude (arbitrage volume/marge). *Centres d'intérêt* : football, golf, ball-trap et musculation.

- **Amine** : classes préparatoires PCSI/PSI et cycle ingénieur en génie électrique, électronique et télécoms à l'AIAC (Casablanca, 2023–2025), puis double diplôme à Centrale Méditerranée en dernière année (spécialisation data science). Stage au Ministère de l'Intérieur (Maroc), puis stage d'AI Engineer chez We Are IT Consulting (Marseille, été 2026) sur la conception d'un système multi-agents à base de LLM ; projet en cours en partenariat avec le département Risques d'Amundi. *Métier visé* : Data Scientist / AI Engineer. *Pourquoi ce track* : passer de la technique pure (LLM, RAG) à la modélisation orientée décision métier, en mesurant l'impact financier en euros de marge plutôt qu'uniquement la précision statistique. *Centres d'intérêt* : football, musculation, voyages.
