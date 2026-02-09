# Pipeline IA – Prétraitement et modélisation (Bank Marketing)

Projet de **data science appliquée au marketing bancaire** visant à concevoir un
pipeline complet de **prétraitement, sélection de caractéristiques et modélisation
supervisée**, afin de prédire la souscription d’un client à un dépôt à terme.

---

## 🎯 Contexte & enjeu métier

Les institutions bancaires mènent régulièrement des campagnes marketing pour promouvoir
des produits financiers. L’enjeu est de **cibler efficacement les clients** les plus
susceptibles de souscrire, afin d’optimiser les coûts et d’améliorer le taux de conversion.

Ce projet répond à cet enjeu en mettant en place un **pipeline d’intelligence artificielle
reproductible**, basé sur des données réelles issues de campagnes bancaires.

---

## 🧩 Problématique

Comment exploiter les données clients issues de campagnes marketing pour :
- prédire la souscription à un dépôt à terme ;
- améliorer la qualité des décisions marketing ;
- réduire le biais lié au déséquilibre des classes ?

---

## 📊 Données utilisées

- **Source** : UCI Machine Learning Repository – *Bank Marketing*
- **Jeux de données** :
  - `bank-full.csv` : entraînement (45 211 observations)
  - `bank.csv` : test (4 521 observations)
- **Variables** :
  - Numériques : âge, solde, durée de l’appel, nombre de contacts
  - Catégorielles : emploi, état civil, éducation, type de contact
- **Cible** :
  - `y` → souscription au dépôt (`yes` / `no`)

---

## 🔍 Démarche analytique

Le projet suit une démarche professionnelle de machine learning :

### 1. Prétraitement des données
- contrôle des valeurs manquantes
- détection et traitement des valeurs aberrantes (boxplots, winsorisation)
- encodage des variables catégorielles (One-Hot Encoding)
- standardisation des variables numériques
- gestion du déséquilibre des classes avec **SMOTE**

### 2. Sélection de caractéristiques
- utilisation de l’**information mutuelle (mutual_info_classif)**
- méthode adaptée aux variables mixtes et aux relations non linéaires

### 3. Modélisation et évaluation
- modèle supervisé : **Random Forest**
- intégration complète dans un pipeline
- évaluation à l’aide des métriques :
  - précision
  - rappel
  - F1-score
  - AUC-ROC
  - matrice de confusion

---

## 📈 Résultats clés

- Excellentes performances sur le jeu de test (Accuracy et AUC élevées).
- La **durée de l’appel** apparaît comme la variable la plus influente.
- Le suréchantillonnage SMOTE améliore significativement le rappel de la classe minoritaire.
- Les résultats très élevés suggèrent un **risque potentiel de surapprentissage**, à valider
  sur un jeu de données externe.

---

## 🛠️ Technologies utilisées

- Python
- pandas, numpy
- scikit-learn
- imbalanced-learn (SMOTE)
- matplotlib, seaborn
- Jupyter Notebook

---

## 📁 Livrables

- 📘 Notebook Python avec pipeline complet
- 📄 Jeux de données d’entraînement et de test
- 📊 Présentation PowerPoint de synthèse
- 📝 Documentation GitHub

---

## 👤 Auteur

**Thierry Pascal Zokou Tchokonthe**  
Étudiant en **Sciences des données appliquées**  
Orientation : **Machine Learning, Data Analysis, BI**

- GitHub : https://github.com/tzokou  

---

## 🚀 Valeur ajoutée

Ce projet démontre la capacité à :
- construire un pipeline IA de bout en bout,
- traiter des données déséquilibrées,
- justifier des choix techniques,
- relier performance algorithmique et enjeux métier.

Il est directement applicable à des contextes de
**marketing analytique**, **scoring client** et **aide à la décision**.
