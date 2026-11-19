# Reproduire les expérimentations

1. Dans Kaggle, importer `02_Notebook_Kaggle/Sujet6_Projet_Final_Kaggle.ipynb`.
2. Ajouter en Input la variante CIC-IDS2017 avec 8 fichiers Parquet (`Benign-Monday`, `BruteForce-Tuesday`, `DoS-Wednesday`, `WebAttack-Thursday`, `Infiltration-Thursday`, `Botnet-Friday`, `Portscan-Friday`, `DDoS-Friday`).
3. Sélectionner CPU, exécuter le notebook de haut en bas puis enregistrer une version complète.
4. Comparer les CSV produits à ceux de `04_Resultats_CSV_JSON`. Les résultats peuvent varier selon les versions et l'environnement.

Données : 367 064 flux normaux en train, 91 767 en calibration, 392 660 en validation totale et 285 251 en test total ; 30 000 évalués dans chaque ensemble validation/test lors des comparaisons finales.

Le choix des seuils doit être effectué sur calibration normale, jamais sur étiquettes de test. DBSCAN recourt à la distance aux points cœur pour affecter un score aux nouveaux flux. Échantillons d'entraînement : Isolation Forest 80 000, One-Class SVM 12 000, DBSCAN 6 000.

Le contrôle des doublons présent dans les captures porte sur les 68 variables communes et n'exclut pas tout risque de fuite par provenance ou session. Le dataset utilisé est ancien ; les attaques n'ont pas été apprises mais cela ne démontre pas la détection de zero-days réelles.
