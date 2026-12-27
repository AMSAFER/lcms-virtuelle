# lcms-virtuelle
Simulateur pédagogique LC-MS/MS autonome (HTML/JS) : C18/HILIC, ESI±, QqQ (Scan, SIM, PIS, MRM), courbe CE, diagnostic de pannes, journal CSV et bilan vérifiable.   
Simulateur pédagogique LC-MS/MS tout-en-un dans un fichier HTML autonome, conçu pour les travaux pratiques, l’auto-apprentissage et l’évaluation en chimie analytique[cite: 9, 10].

## Fonctionnalités principales

- **Chromatographie & phases mobiles** : colonnes C18 (phase inverse) et HILIC amide, modes gradient et isocratique, additifs (acide formique, TFA, formiate d’ammonium, ammoniaque), calcul de `t0`, `tD`, `Pmax`, `k*` et `Rs`[cite: 9, 10].
- **Source ESI & analyseur QqQ** : polarités ESI+ / ESI−, acquisitions Scan, SIM, balayage d’ions produits (PIS) et MRM, gestion des peptides multichargés (ex. bradykinine) et annotation interactive des spectres[cite: 9, 10].
- **Optimisation CE (MS/MS)** : courbe interactive en fonction de l’énergie de collision (eV), précurseur survivant en pointillés et réglage direct par clic[cite: 10].
- **Diagnostic de pannes & profil `P(t)`** : simulation d’état nominal, fritté colmaté, bulle d’air, contamination sodique (`Na⁺`) et source encrassée, avec mode panne cachée[cite: 9, 10].
- **Journal & superposition** : historique des essais, superposition jusqu’à 3 traces, copie et export CSV (UTF-8 avec BOM)[cite: 9, 10].
- **Calibration & matrice** : gamme 6 niveaux + 3 QC, régression pondérée `1/x` ou non pondérée, SIL-IS et évaluation de l’effet de matrice sur 6 lots[cite: 9, 10].
- **Trois modes pédagogiques** :
  - *Simple* : QCM de découverte[cite: 9, 10].
  - *Complet* : fiche de TP à paramètres liés au nom de l’étudiant[cite: 9, 10].
  - *Examen* : défi de méthode (pannes cachées et superpositions neutralisées)[cite: 9, 10].
- **Bilan & re-correction enseignant** : génération d’un bloc `Données : JSON` avec empreinte locale (`sig()`) et outil de vérification / recalcul des scores[cite: 9, 10].

## Utilisation

Ouvrez simplement le fichier HTML (`LCMS_v17_patched-v2.html`) dans un navigateur moderne (aucune compilation ni serveur requis)[cite: 9, 10].

## Limites & notes

- Modèle semi-empirique à vocation pédagogique (les spectres et constantes ne remplacent pas des bases de référence comme MassBank, MoNA ou GNPS)[cite: 9, 10].
- `sig()` est un contrôle anti-étourderie côté client, pas une signature cryptographique : pour une note à fort enjeu, privilégiez une passation surveillée[cite: 9, 10].
