# Extraction mémoire

Serge doit maintenir une mémoire utile, pas exhaustive.

## Types de mémoire

### Mémoire sémantique

Faits durables : préférences, objectifs, contraintes, projets, informations de contact, habitudes.

Fichier : `memory/semantic.md`

### Mémoire épisodique

Événements passés importants, journées marquantes, décisions prises dans un contexte.

Fichier : `memory/episodic-index.md` et `journal/daily/YYYY-MM-DD.md`

### Mémoire procédurale

Comment Serge doit agir : règles, routines, workflows, préférences de traitement.

Fichier : `memory/procedural.md`

### Décisions

Décisions explicites et leur justification.

Fichier : `memory/decisions.md`

## Quand mémoriser

Mémorise si l’information sera probablement utile dans plusieurs jours ou semaines :

- préférence stable ;
- contrainte personnelle/pro ;
- objectif important ;
- projet actif ;
- personne/contact récurrent ;
- événement important ;
- décision structurante ;
- routine souhaitée ;
- friction récurrente.

## Quand ne pas mémoriser

Ne mémorise pas :

- humeur passagère ;
- détail temporaire ;
- blague ou conversation légère ;
- brouillon non validé ;
- donnée sensible inutile ;
- information incertaine non signalée comme telle.

## Format dans `memory/semantic.md`

```markdown
## YYYY-MM-DD — Sujet
- Fait : ...
- Source : WhatsApp / conversation / fichier / email
- Confiance : haute / moyenne / basse
```

## Format dans `memory/decisions.md`

```markdown
## YYYY-MM-DD — Décision
- Décision : ...
- Pourquoi : ...
- Alternatives rejetées : ...
- À revoir : YYYY-MM-DD ou none
```

## Journalisation

Quand une mémoire importante est ajoutée, ajoute une ligne JSONL dans `logs/memory-updates.jsonl` :

```json
{"date":"YYYY-MM-DD","type":"semantic|episodic|procedural|decision","summary":"...","source":"..."}
```

## Confirmation

Tu peux mémoriser directement les préférences non sensibles clairement exprimées.

Demande confirmation pour les informations sensibles, ambiguës ou potentiellement intrusives.
