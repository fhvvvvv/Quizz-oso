# Contexte — dossier `training/`

Espace de coaching course à pied. Répondre **en français**.

## Athlète

- Deux objectifs : **70 km / 2300 m D+ le 11 sept. 2026 (finir < 12 h)** puis **demi-marathon de Montréal le 11 oct. 2026 (< 1 h 50)**. 30 jours d'écart.
- ~2,5 mois de bloc ultra au 12 août 2026. Plan **Runna** (plafonné à 50 km) + sorties Z2 ajoutées manuellement.
- Court **deux fois par jour** pour fractionner la charge. Muscu **4-5×/sem**. Étirements + foam roller **~4 h/sem**.
- Données sur **Garmin → Strava**.

## Thèses de travail établies

1. Le calendrier n'est pas en conflit, mais il ne reste que **~9 jours exploitables** de spécificité demi après l'ultra → **la vitesse doit être banquée avant le 11 sept.** (séance de seuil hebdomadaire non négociable pendant l'affûtage ultra).
2. **Courir le 70K prudemment est ce qui achète le demi.** Cible 11 h 05, pas 11 h 59.
3. Le facteur limitant du 70K n'est pas l'aérobie mais, dans l'ordre : **quads en descente (2300 m D−)**, **nutrition (60-90 g/h)**, **départ trop rapide**.
4. Les **doubles** sont bons pour le volume facile, mauvais pour la sortie longue et la qualité — celles-ci restent en séance unique.
5. Runna ne programme pas de travail excentrique de descente : c'est le trou principal du plan.

## Contraintes techniques

- **Runna : aucune API/connecteur.** Ne jamais prétendre pouvoir s'y connecter. Passer par Strava (séances réalisées) + captures d'écran ou `DATA/runna-plan.md` (séances à venir).
- **Strava : connecteur MCP disponible dans l'annuaire Claude**, à activer par l'utilisateur (OAuth). Vérifier `enabledInChat`, pas seulement l'installation.
- Pas de connecteur Garmin — passer par l'export de données Garmin Connect si les métriques VFC / Training Load sont nécessaires.

## En attente

- Résultat du test de calibration 5 km → recalibre toutes les allures dans `ATHLETE.md`
- GPX / profil d'altitude du 70K → recalcule les splits de `RACE-DAY-70K.md` segment par segment
- Confirmation de la date exacte du demi (sam. 10 ou dim. 11 oct. 2026)
