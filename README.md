🚗 Analyse prédictive de la sinistralité automobile et création d’un score de risque par commune

📌 Présentation du projet

Ce projet consiste à développer une approche data-driven permettant d’analyser la sinistralité automobile et d’identifier les facteurs influençant la gravité des accidents routiers.

L’objectif est de construire un score de risque par commune afin d’évaluer le niveau de sécurité routière et d’explorer son potentiel d’utilisation dans un contexte assurantiel, notamment pour l’analyse du risque et le zonage tarifaire.

L’étude combine des données issues des accidents routiers avec des informations socio-économiques et démographiques afin de construire des modèles prédictifs de la gravité des sinistres.

🎯 Objectifs

Les objectifs principaux du projet sont :

Nettoyer et préparer des données issues de plusieurs sources.
Construire une base analytique exploitable pour la modélisation.
Identifier les facteurs associés à la gravité des accidents.
Créer un indicateur synthétique de risque par commune.
Comparer différentes approches statistiques et Machine Learning.
Évaluer les performances des modèles et sélectionner les plus pertinents.
📂 Données utilisées

Les données analysées regroupent plusieurs sources :

Données accidents routiers

Les données initiales sont constituées de plusieurs tables décrivant :

Caractéristiques des accidents :
localisation
date et heure
conditions d’éclairage
conditions météorologiques
localisation en agglomération ou hors agglomération
Informations sur les lieux :
type de route
catégorie de circulation
Informations véhicules :
caractéristiques des véhicules impliqués
identifiants véhicules
Informations usagers :
type d’usager
âge
sexe
gravité des blessures

Données socio-économiques

Des données externes ont également été intégrées afin d’enrichir l’analyse avec des informations communales comme :

population
nombre de ménages
superficie

=> Étape 1 — Préparation et transformation des données
            Nettoyage des données
            
            Plusieurs opérations ont été réalisées afin de construire une base exploitable :
            
            suppression des variables inutiles ;
            transformation des formats ;
            création de nouvelles variables ;
            gestion des valeurs manquantes ;
            préparation des variables catégorielles.
            
            L’objectif était d’obtenir une structure adaptée aux analyses statistiques et aux modèles prédictifs.
            
            Fusion des différentes sources
            
            Les différentes tables ont été fusionnées grâce aux identifiants communs des accidents et véhicules afin d’obtenir une base finale contenant l’ensemble des informations nécessaires à l’analyse.
            
            Création des variables explicatives
            
            Plusieurs indicateurs ont été construits :
            
            période jour/nuit ;
            saison ;
            conditions atmosphériques ;
            localisation ;
            type de route ;
            catégorie d’usager ;
            gravité des blessures.
            
            Ces variables permettent d’analyser l’impact des conditions d’accident sur la sinistralité.

=> Étape 2 — Analyse exploratoire des données (EDA)

            Une analyse descriptive a été réalisée afin d’identifier les tendances principales :
            
            Principaux constats :
            La majorité des victimes sont indemnes ou légèrement blessées.
            Les accidents impliquent majoritairement les conducteurs.
            Les routes départementales présentent une proportion importante d’accidents graves.
            Les hommes représentent une part importante des victimes.
            
            
            
            
            Des visualisations ont été utilisées pour analyser :
            
            la répartition des accidents selon la gravité ;
            l’impact du type de route ;
            l’effet des conditions météorologiques ;
            la répartition géographique des accidents.

= Étape 3 — Construction d’un score de risque

            Afin de quantifier la sinistralité au niveau communal, un indicateur synthétique appelé score de risque a été construit.
            
            Ce score prend en compte :
            
            nombre de personnes indemnes ;
            nombre de blessés légers ;
            nombre d’hospitalisations ;
            nombre de décès.
            
            L’objectif est d’obtenir une mesure permettant de comparer le niveau de risque entre différentes communes.
            
            Normalisation du score
            
            Afin de réduire l’impact des valeurs extrêmes :
            
            une transformation logarithmique a été appliquée ;
            une normalisation Min-Max a ensuite permis d’obtenir une variable comprise entre 0 et 1.
            
            Cette étape facilite la comparaison entre communes et améliore l’utilisation du score dans les modèles.

=> Étape 4 — Modélisation statistique

            Plusieurs modèles ont été testés :
            
            Analyse en composantes principales (ACP)
            
            Objectif :
            
            réduire la dimension des données ;
            identifier les principales structures présentes ;
            limiter la corrélation entre variables.
            Régression linéaire
            
            Utilisée pour prédire le score normalisé de risque.
            
            Deux approches ont été comparées :
            
            modèle avec variables initiales ;
            modèle basé sur les composantes principales.
            Régression logistique
            
            Deux problématiques de classification ont été étudiées :
            
            Classification binaire
            
            Prédiction d’un niveau de risque élevé ou faible.
            
            Classification multiclasses
            
            Classification des communes selon plusieurs niveaux de risque.
            
            Les performances ont été évaluées avec :
            
            matrice de confusion ;
            courbe ROC ;
            AUC.

=> Étape 5 — Machine Learning

            Différents algorithmes ont été comparés :
            
            KNN ;
            SVM ;
            Random Forest ;
            Gradient Boosting.
            
            L’objectif était d’identifier les modèles capables de mieux prédire la classe de risque des communes.

=> Optimisation des modèles

            Afin d’améliorer les performances :
            
            recherche des meilleurs hyperparamètres avec GridSearch ;
            validation croisée ;
            analyse de l’importance des variables ;
            sélection automatique des variables (Recursive Feature Elimination).

=> Résultats principaux

            Les différentes approches ont permis :
            
            ✅ de construire une base analytique complète sur la sinistralité automobile ;
            ✅ d’identifier les facteurs influençant la gravité des accidents ;
            ✅ de créer un score de risque communal ;
            ✅ de comparer plusieurs modèles statistiques et Machine Learning ;
            ✅ d’identifier les variables les plus importantes dans la prédiction du risque.

=> Technologies utilisées
            Python
            Pandas
            NumPy
            Scikit-learn
            Matplotlib
            Seaborn
            R
            Analyse statistique
            Modélisation
            Méthodes :
            Data cleaning
            Feature engineering
            ACP
            Régression linéaire
            Régression logistique
            Machine Learning supervisé
            Optimisation d’hyperparamètres


=>  Compétences démontrées:
            Analyse de données assurantielles
            Préparation de données complexes
            Construction d’indicateurs de risque
            Modélisation statistique
            Machine Learning
Évaluation de modèles prédictifs
Feature engineering
