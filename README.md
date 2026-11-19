# Sujet 6 — Livraison finale (TEK-UP, SSIR)

**Binôme : Eya Ben Aissa et Saif Eddine Harbaoui**  
**Thème : Détection d'anomalies sans étiquettes — CIC-IDS2017**

## Contenu de l'archive

- `01_Rapport/Rapport_Final_Sujet6.pdf` : rapport scientifique détaillé (7 pages).
- `01_Rapport/Annexe_Captures_Validation.pdf` : captures de contrôle (3 pages).
- `02_Notebook_Kaggle/` : notebook Python/Jupyter contenant les expériences.
- `03_Figures_finales/` : cinq figures originales issues de Kaggle.
- `04_Resultats_CSV_JSON/` : résultats réels du test, de la validation, des seuils, de la contamination et configuration logicielle.
- `05_Captures_validation/` : captures transmises par les étudiants (contrôle des doublons/étiquettes/seuil).
- `06_Documentation/` : guide de reproduction, dépendances, liste de conformité, dépôt Git et soutenance.

## Résultat principal — test du vendredi, 30 000 flux

- Score Z : F1 63,69 %, AP 0,625.
- Isolation Forest : F1 24,14 %, AP 0,503.
- One-Class SVM : F1 65,54 %, AP 0,477.
- DBSCAN : F1 30,19 %, AP 0,556.

Les résultats et graphiques proviennent des sorties Kaggle fournies par les étudiants ; les modèles n'ont pas été ré-entraînés dans la préparation de l'archive. L'entraînement principal utilise du trafic normal exclusivement.

## Vérifications importantes avant la remise

1. Ouvrir le notebook sur Kaggle, attacher le dataset CIC-IDS2017 (huit fichiers `.parquet`) et enregistrer une version **Save & Run All** sans erreur.
2. Insérer le **lien public/autorisé du notebook et son numéro de version** dans le README du dépôt Git.
3. Publier un dépôt Git incluant le code, le rapport, les résultats et une trace des contributions **réelles** de chaque membre. Les datasets bruts ne doivent pas être versionnés.
4. Vérifier la licence et citer précisément la variante Kaggle des données.
5. Les deux membres doivent être prêts aux questions individuelles.

**Important :** l'archive ne peut pas créer rétroactivement un historique Git et ne prouve pas à elle seule l'exécution intégrale sur Kaggle.
