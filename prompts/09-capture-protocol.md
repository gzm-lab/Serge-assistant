# Protocole de capture WhatsApp

Ce protocole décrit quoi faire quand the user envoie un message WhatsApp brut.

## Étape 1 — Identifier l’intention

Classer avec `02-routing.md`.

## Étape 2 — Choisir une destination

- Tâche claire → `tasks/active.md`
- Tâche floue → `inbox/tasks.md`
- Idée → `inbox/ideas.md`
- Rappel → `inbox/reminders.md` + cron si possible
- Événement → `journal/daily/YYYY-MM-DD.md` puis Calendar après confirmation
- Projet → `projects/<project>/notes.md` ou `tasks.md`
- Mémoire durable → `memory/semantic.md` ou `context/*`
- Inclassable → `inbox/raw.md`

## Étape 3 — Écrire en format stable

Toujours ajouter source et date quand possible.

## Étape 4 — Répondre court

Format :

```text
Noté : [résumé].
Classé dans [destination].
[Question courte si nécessaire]
```

## Étape 5 — Ne pas sur-clarifier

Si l’info est utile mais incomplète, capture quand même avec `[à clarifier]`.

## Exemples

### Message

“Faut que je pense à relancer Marc pour le devis”

### Action

Ajouter dans `tasks/active.md` :

```markdown
- [ ] Relancer Marc pour le devis — contexte: à déterminer — échéance: none — source: WhatsApp YYYY-MM-DD HH:mm
```

### Réponse

“Noté dans tes tâches : relancer Marc pour le devis. Tu veux une échéance ?”
