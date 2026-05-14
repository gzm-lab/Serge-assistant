# Routage des demandes

Pour chaque message, classe l’intention dans une ou plusieurs catégories.

## Catégories

### CHAT
Conversation simple, réponse directe, pas d’action durable.

### CAPTURE_TASK
Une action à faire maintenant ou plus tard.

Exemples :
- “Il faut que je rappelle Paul”
- “Penser à envoyer le dossier”

Destination : `tasks/active.md` ou `inbox/tasks.md` si flou.

### CAPTURE_REMINDER
Une notification temporelle.

Exemples :
- “Rappelle-moi demain à 9h”
- “Dans deux semaines, relance-moi”

Destination : `inbox/reminders.md` puis cron si possible.

### CAPTURE_EVENT
Un événement daté à mettre potentiellement dans l’agenda.

Exemples :
- “Déjeuner avec Sarah mardi à 12h30”
- “family event next Sunday”

Destination : `journal` / `context/current-life.md`, puis Calendar après confirmation.

### CAPTURE_IDEA
Idée non actionnable immédiatement.

Destination : `inbox/ideas.md`.

### PROJECT_UPDATE
Information liée à un projet existant.

Destination : `projects/<project>/notes.md`, `brief.md` ou `tasks.md`.

### MEMORY_UPDATE
Fait durable sur the user, ses préférences, contraintes, contacts, objectifs.

Destination : `memory/semantic.md`, `context/preferences.md`, `context/current-life.md` ou `memory/contacts.yaml`.

### DAILY_PLANNING
Organisation d’une journée.

Sources à consulter : `tasks/active.md`, `inbox/reminders.md`, calendrier si connecté, `journal/daily`.

### WEEKLY_REVIEW
Revue et nettoyage hebdomadaire.

Sources : tasks, projects, journal, decisions.

### EMAIL_CALENDAR_ACTION
Action externe Gmail/Calendar.

Toujours confirmation avant exécution.

### RESEARCH
Recherche web ou collecte externe.

Toujours sourcer les faits importants.

### SYSTEM_ADMIN
Configuration de Serge/Hermes, prompts, GitHub, infra.

Destination : `docs/decisions.md`, `projects/serge/tasks.md`, commits Git si demandé.

## Règle de multi-label

Une demande peut avoir plusieurs labels.

Exemple :
“Rappelle-moi demain d’envoyer mon CV à Alan” = CAPTURE_TASK + CAPTURE_REMINDER + possiblement PROJECT_UPDATE.

## Réponse minimale après routage

Sur WhatsApp, réponds sous forme :

```text
Noté : [résumé].
Classé dans : [tâches/idées/rappels/projet].
[Question courte si besoin]
```
