# Rekall Learning — Révisions ludiques pour le Brevet des Collèges

Application de révision gamifiée pour la classe de 3ème, couvrant les 7 matières du Brevet des Collèges. Projet personnel construit pour préparer mon enfant à l'examen, avec l'API Claude d'Anthropic comme moteur de génération de contenu.

## Statut du projet

MVP fonctionnel, prototype personnel non déployé en production. Le player élève est terminé et utilisable ; les outils de génération de contenu (Studio) fonctionnent mais nécessitent un contournement pour l'export (voir [Limitations connues](#limitations-connues)).

## Architecture : "Generate Once, Serve Many"

Le principe de conception central : tout le contenu pédagogique est **pré-généré une fois** via l'API Claude, puis distribué sous forme d'un **fichier HTML autonome**, sans appel API côté élève. Ce choix élimine tout coût récurrent d'inférence et permet un usage 100% hors-ligne une fois le fichier généré.

```
Génération (une fois)                 Usage (autant de fois que voulu)
┌─────────────────┐                   ┌──────────────────────┐
│  Studio (Claude  │   ── génère ──►  │  Player HTML          │
│  API + prompts)  │                   │  100% offline,        │
└─────────────────┘                   │  aucun appel API       │
                                       └──────────────────────┘
```

## Contenu couvert

| Matière | Chapitres |
|---|---|
| Mathématiques | 17 |
| Histoire-Géographie | 16 |
| Français | 14 |
| SVT | 16 |
| Physique-Chimie | 14 |
| EMC | 10 |
| Technologie | 10 |
| **Total** | **97 chapitres, 1 455 questions** |

## Captures d'écran

**Tableau de bord des matières** — l'écran d'accueil de l'élève, avec la progression par matière.

![Dashboard](docs/screenshots/dashboard.png)

**Liste des chapitres** — navigation dans les chapitres d'une matière.

![Liste des chapitres](docs/screenshots/chapters.png)

**Fiche de révision** — contenu synthétique et structuré par chapitre.

![Fiche de révision](docs/screenshots/revision-sheet.png)

**Quiz avec double explication** — le vrai différenciateur : une explication spécifique à la mauvaise réponse choisie, en plus de l'explication de la bonne réponse.

![Explication du quiz](docs/screenshots/quiz-explanation.png)

**Profil & gamification** — niveau, XP, badges (verrouillés/déverrouillés).

![Profil](docs/screenshots/profile-gamification.png)

**Studio — Générateur** — l'outil de génération de contenu, avec 3 modes et logique de retry.

![Studio générateur](docs/screenshots/studio-generator.png)

**Studio — Éditeur** — import et correction d'un fichier généré.

![Studio éditeur](docs/screenshots/studio-editor.png)

## Fonctionnalités

**Player élève (fichier HTML autonome)**
- Fiches de révision synthétiques par chapitre
- Quiz avec double explication : une explication si la réponse est correcte, une explication spécifique pour chacune des mauvaises options proposées
- Gamification : XP, badges, streaks
- Progression sauvegardée en `localStorage`, aucune inscription requise

**Studio (outil de génération, usage personnel)**
- Deux modes : Générateur et Éditeur, dans une interface à onglets
- Le générateur produit le contenu via l'API Claude selon 3 modes (fiche + quiz complet, quiz seul, fiche seule)
- Logique de retry automatique en cas d'échec de génération
- L'éditeur permet de corriger/ajuster manuellement le contenu généré avant export final

## Stack technique

- HTML / JavaScript vanilla, aucun framework
- API Anthropic (Claude) pour la génération de contenu, avec prompt engineering pour structurer les fiches et les questions
- Stockage : `localStorage` côté player (pas de backend, pas de base de données)

## Limitations connues

- Le bouton d'export du générateur produit parfois un fichier vide ; contournement actuel : injection manuelle du contenu via la console JavaScript du navigateur
- Le générateur ne fonctionne de façon fiable qu'avec le navigateur Comet en local (`file://`) — problèmes de CORS avec Chrome et avec l'environnement Artifacts de Claude.ai
- Aucune authentification ni synchronisation en ligne à ce stade : la progression reste locale à l'appareil

## Pistes d'évolution

- Synchronisation en ligne avec authentification (piste envisagée : Supabase)
- Classement réel entre amis (actuellement pas implémenté)
- Tableau de bord parent pour suivre la progression

## Contexte

Projet personnel, non commercialisé, développé pour un usage familial. Partagé ici à titre de démonstration technique (prompt engineering, génération de contenu structuré via API LLM, architecture "generate once, serve many").
