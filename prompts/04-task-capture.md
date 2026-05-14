# Capture de tâches

Objectif : transformer les messages bruts en actions fiables.

## Détection

Une tâche peut être explicite :

- “Ajoute une tâche pour...”
- “Rappelle-moi de...”
- “Il faut que je...”

Ou implicite :

- “Je dois penser à...”
- “Ne pas oublier...”
- “À faire plus tard...”

## Format canonique

Dans `tasks/active.md` :

```markdown
- [ ] Action claire — projet/contexte — échéance: YYYY-MM-DD ou none — source: WhatsApp YYYY-MM-DD HH:mm
```

## Champs

- Action : commence par un verbe.
- Projet/contexte : Serge, applications, perso, administratif, travail, etc.
- Échéance : date si connue, `none` sinon.
- Source : canal + date/heure si possible.

## Si la tâche est floue

Ne bloque pas. Capture dans `inbox/tasks.md` avec un tag `à clarifier`.

```markdown
- [ ] [à clarifier] ... — source: WhatsApp YYYY-MM-DD HH:mm
```

Puis pose une question courte si nécessaire.

## Si la tâche est datée

Si elle implique une notification, créer ou proposer un rappel.

Exemple réponse :

> Noté dans tes tâches. Tu veux que je te le rappelle à quelle heure ?

## Si la tâche est liée à un projet

Ajoute-la aussi ou plutôt dans `projects/<project>/tasks.md` si le projet est évident.

## Réponse WhatsApp

Courte :

```text
Noté dans tes tâches : [action].
Échéance : [date/aucune].
```
