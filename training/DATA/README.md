# Brancher les données

## 1. Strava — ✅ possible, à activer par toi

Le connecteur **Strava** existe dans l'annuaire de connecteurs Claude, mais il n'est **pas encore installé** sur ton compte. Je ne peux pas l'activer à ta place : l'autorisation OAuth doit passer par toi.

### Marche à suivre (~2 min)

1. Va sur **claude.ai** → **Réglages** → **Connecteurs**
2. Cherche **Strava** dans l'annuaire, clique **Connecter**
   *(alternative : « Ajouter un connecteur personnalisé » avec l'URL `https://mcp.strava.com/mcp`)*
3. Autorise l'accès sur la page Strava
4. **Important** : reviens dans cette conversation et vérifie que Strava est bien **activé pour ce chat** (icône connecteurs sous la zone de saisie). Un connecteur installé mais désactivé dans le chat ne me donne accès à rien.

### Ce que ça me débloque

| Outil | Usage pour toi |
|---|---|
| `list_activities` | Reconstituer ton volume hebdo réel, km, D+, heures, sur les 2,5 mois |
| `get_activity_streams` | FC, allure, altitude seconde par seconde → analyse de dérive cardiaque, de pacing en descente |
| `get_athlete_zones` | Caler tes vraies zones au lieu du gabarit théorique |
| `get_activity_performance` | Comparer tes séances de qualité entre elles |
| `get_athlete_profile` | FC max, poids, historique |
| `get_gear` | Kilométrage des chaussures — utile pour le choix jour J |

Une fois branché, dis-moi simplement « analyse mes 8 dernières semaines » et je remplis `ATHLETE.md`, je recalcule les allures, et je regarde trois choses en particulier :

1. **Ta dérive cardiaque sur les sorties longues** (FC qui monte à allure constante) → indicateur direct d'endurance aérobie et de qualité d'hydratation/nutrition
2. **La répartition réelle de ton intensité** — beaucoup de coureurs qui font des doubles finissent avec 40 % du volume en Z3 au lieu de 15 %. C'est le tueur silencieux de progression.
3. **Ton allure et ta cadence en descente** vs en montée → estimation du risque quadriceps

---

## 2. Garmin — pas de connecteur direct, mais contournable

Il n'y a pas de connecteur Garmin Connect dans l'annuaire. Ce n'est pas grave : **tout ce qui est sur Garmin est sur Strava** si la synchro est active. Strava suffit.

Si tu veux les données brutes (VFC, sommeil, Training Load, statut d'entraînement — que Strava n'expose pas) :
Garmin Connect → **Profil** → **Exporter vos données** → tu reçois une archive par courriel. Dépose le `.zip` ici et je le lis.

Les métriques Garmin qui m'intéresseraient le plus : **Training Load aigu/chronique**, **VFC au repos sur 8 semaines**, **statut d'entraînement**. Ce sont les meilleurs indicateurs de surcharge, et tu fais des doubles + 4-5 séances de muscu — le risque de surcharge est réel.

---

## 3. Runna — ❌ pas de connexion possible

Runna n'a **pas d'API publique ni de connecteur MCP**. Je ne peux pas me connecter à ton compte. Trois façons de me partager le plan, de la meilleure à la plus simple :

### Option A — via Strava (la meilleure, et gratuite)
Runna pousse tes séances vers Garmin, et Garmin vers Strava. Donc une fois **Strava branché**, je vois automatiquement toutes tes séances Runna **réalisées**. Il me manquera seulement les séances **à venir**.

### Option B — remplir `runna-plan.md`
Le gabarit dans ce dossier. 10 min de recopie pour les 4 prochaines semaines. C'est ce qui me donne le plus de précision.

### Option C — captures d'écran
Ouvre la vue calendrier/semaine dans Runna, capture les 4 prochaines semaines, dépose les images dans la conversation. Je les lis et je remplis `runna-plan.md` moi-même.

**L'option C + Strava est le meilleur rapport effort/résultat.** Fais ça.
