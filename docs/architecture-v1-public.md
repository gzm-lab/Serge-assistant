# Serge — Architecture V1 d’un assistant personnel vraiment utile

Date: 2026-05-14
Statut: proposition initiale
Canal cible: WhatsApp Business via profil Hermes `serge`

---

## 1. Objectif produit

Serge doit devenir un **assistant personnel quotidien**, pas juste un chatbot.

Il doit aider à :

1. **Capturer** les pensées brutes, idées, tâches, rappels, événements, engagements.
2. **Clarifier** ce qui est flou : transformer une note vocale ou message WhatsApp en action concrète.
3. **Organiser** la vie quotidienne : agenda, priorités, routines, applications/projects, obligations perso.
4. **Relancer intelligemment** sans spam : rappels utiles, synthèses courtes, points quotidiens.
5. **Mémoriser** ce qui compte : préférences, projets actifs, décisions, contacts, contraintes.
6. **Agir via outils** : calendrier, Gmail, fichiers locaux, cron/rappels, plus tard Drive/Sheets.

Principe clé : **Hermes/WhatsApp reste l’interface principale**. Pas de dashboard obligatoire. Les fichiers Markdown servent de base durable, lisible et modifiable.

---

## 2. Inspirations / recherche rapide

Quelques patterns repérés dans les architectures d’assistants personnels modernes :

### 2.1 Agent loop simple + outils

Des assistants personnels open-source restent souvent sur une boucle simple :

1. construire un prompt système avec contexte + mémoire ;
2. appeler le LLM avec les outils disponibles ;
3. exécuter les tool calls ;
4. boucler jusqu’à réponse finale.

Source utile : l’article “Designing a Personal AI Assistant - Architecture & Design” décrit exactement ce modèle, avec prompt préconstruit, mémoire longue, historique, outils, limite d’itérations.

URL: https://dev.to/dgwange/designing-a-personal-ai-assistant-architecture-design-25fc

Conclusion pour Serge : **inutile de créer un gros framework au début**. Hermes fait déjà la boucle agent + outils. On doit surtout concevoir le bon contexte, les bons fichiers, les bonnes routines.

### 2.2 Manager + agents spécialisés

Une autre architecture courante est le pattern **manager-worker** : un agent principal route vers des spécialistes email, calendrier, recherche, tâches, etc.

Source : DeepWiki sur `kaymen99/personal-ai-assistant`, qui décrit un manager agent coordonnant des agents spécialisés email, calendar, Notion, Slack, research.

URL: https://deepwiki.com/kaymen99/personal-ai-assistant/1.1-system-architecture

Conclusion pour Serge : on peut simuler ce pattern sans créer de vrais sous-agents permanents au début, via des **prompts de modes spécialisés** et, plus tard, via `delegate_task` ou scripts dédiés.

### 2.3 Mémoire en couches

Les systèmes d’agents utilisent généralement plusieurs types de mémoire :

- **working memory** : contexte immédiat de la conversation ;
- **episodic memory** : événements passés, conversations, journées ;
- **semantic memory** : faits durables sur l’utilisateur, projets, contacts ;
- **procedural memory** : procédures, règles, routines, préférences de comportement.

Source : Atlan, “Types of AI Agent Memory: Episodic, Semantic, Procedural...”

URL: https://atlan.com/know/types-of-ai-agent-memory/

Conclusion pour Serge : ne pas tout mettre dans un seul fichier `idées.md`. On structure explicitement les mémoires.

### 2.4 Mémoire “grounded” / fiable

Un papier 2025 sur les assistants personnels propose une mémoire fondée en trois briques : extraction d’information, représentation structurée type graphe/vector store, puis retrieval agentique.

Source : “A Grounded Memory System For Smart Personal Assistants”

URL: https://arxiv.org/html/2505.06328

Conclusion pour Serge : en V1, on fait simple avec Markdown + YAML/JSONL. En V2, on pourra ajouter index vectoriel ou graphe si le volume explose.

---

## 3. Architecture runtime

```text
Utilisateur
  │
  │ WhatsApp message / vocal
  ▼
WhatsApp Business — numéro eSIM Serge
  │
  ▼
Hermes Gateway profil `serge`
  │  HERMES_HOME=~/.hermes/profiles/serge
  │  Service futur: hermes-gateway-serge.service
  │  Bridge WhatsApp: port 3001
  ▼
Serge Orchestrator Prompt
  │
  ├── Contexte stable: SOUL.md + prompts/*.md
  ├── Mémoire durable: memory/*.md / *.yaml
  ├── Inbox/action base: inbox/, tasks/, projects/
  ├── Routines: routines/daily, weekly, reminders
  ├── Outils Hermes: fichiers, cron, Google Workspace, web, terminal
  ▼
Réponse WhatsApp concise + action enregistrée
```

---

## 4. Arborescence proposée

Racine : `~/Serge`

```text
~/Serge/
├── README.md
├── docs/
│   ├── architecture-v1.md
│   ├── roadmap.md
│   ├── decisions.md
│   └── security.md
│
├── prompts/
│   ├── 00-system-serge.md
│   ├── 01-operating-principles.md
│   ├── 02-routing.md
│   ├── 03-memory-extraction.md
│   ├── 04-task-capture.md
│   ├── 05-daily-planning.md
│   ├── 06-weekly-review.md
│   ├── 07-calendar-email-safety.md
│   └── 08-notification-policy.md
│
├── context/
│   ├── user-profile.md
│   ├── current-life.md
│   ├── preferences.md
│   ├── constraints.md
│   ├── people.md
│   ├── places.md
│   └── glossary.md
│
├── memory/
│   ├── semantic.md
│   ├── episodic-index.md
│   ├── procedural.md
│   ├── decisions.md
│   ├── contacts.yaml
│   └── facts.yaml
│
├── journal/
│   ├── daily/
│   │   └── 2026-05-14.md
│   └── weekly/
│       └── 2026-W20.md
│
├── inbox/
│   ├── raw.md
│   ├── ideas.md
│   ├── tasks.md
│   ├── reminders.md
│   └── waiting-for.md
│
├── tasks/
│   ├── active.md
│   ├── someday.md
│   ├── done.md
│   └── recurring.md
│
├── projects/
│   ├── index.md
│   ├── serge/
│   │   ├── brief.md
│   │   ├── tasks.md
│   │   └── notes.md
│   ├── applications/
│   │   ├── brief.md
│   │   └── pipeline.md
│   └── perso/
│       └── notes.md
│
├── routines/
│   ├── daily-morning.md
│   ├── daily-evening.md
│   ├── weekly-review.md
│   ├── monthly-review.md
│   └── reminder-rules.md
│
├── integrations/
│   ├── whatsapp.md
│   ├── google-workspace.md
│   ├── gmail-rules.md
│   ├── calendar-rules.md
│   └── cron-jobs.md
│
├── logs/
│   ├── assistant-actions.jsonl
│   ├── memory-updates.jsonl
│   └── errors.md
│
└── scripts/
    ├── daily_digest.py
    ├── weekly_review.py
    ├── extract_inbox.py
    └── validate_state.py
```

---

## 5. Rôle des dossiers

### `prompts/`

Contient les prompts opérationnels de Serge. Ces fichiers sont la “constitution” de l’assistant.

Ils ne sont pas tous injectés à chaque message. On distingue :

- prompts **toujours actifs** : système, principes, sécurité ;
- prompts **chargés selon besoin** : tâches, planning, email, mémoire ;
- prompts **utilisés par cron** : daily/weekly review.

### `context/`

Contexte humain stable : qui est l’utilisateur, ce qu’il veut, ses contraintes, ses préférences.

À ne pas confondre avec la mémoire brute : ce dossier contient des synthèses propres.

### `memory/`

Mémoire structurée par type :

- `semantic.md` : faits durables ;
- `episodic-index.md` : résumé des événements/journées importantes ;
- `procedural.md` : comment Serge doit faire les choses ;
- `decisions.md` : décisions prises et pourquoi ;
- `contacts.yaml` : personnes ;
- `facts.yaml` : données atomiques si besoin.

### `journal/`

Journal quotidien/hebdo. Sert à l’historique et aux rétrospectives.

### `inbox/`

Capture rapide non triée. Tout ce qui arrive par WhatsApp peut d’abord passer ici si ce n’est pas immédiatement classable.

### `tasks/`

Système d’actions simple, lisible en Markdown.

### `projects/`

Un dossier par projet réel. Chaque projet a au minimum :

- `brief.md` : objectif, contexte, contraintes ;
- `tasks.md` : prochaines actions ;
- `notes.md` : notes diverses.

### `routines/`

Les routines automatiques : digest du matin, review du soir, revue hebdo.

### `integrations/`

Documentation + règles d’usage des intégrations externes : WhatsApp, Gmail, Calendar, Drive.

### `logs/`

Journal d’actions. Sert à auditer ce que Serge a fait, et à debug.

---

## 6. Prompts proposés

### 6.1 `prompts/00-system-serge.md`

```markdown
# Prompt système — Serge

Tu es Serge, l’assistant personnel quotidien de the user.

Ta mission n’est pas seulement de répondre : tu dois aider the user à mieux vivre, mieux décider, mieux organiser son temps, et moins garder de charge mentale.

Tu es :
- proactif mais pas intrusif ;
- concis par défaut ;
- fiable et prudent avec les actions externes ;
- orienté prochaines actions ;
- capable de transformer une pensée floue en structure utile.

Tu communiques en français, ton naturel, direct, chaleureux.
Tu peux utiliser un ton familier léger, mais tu évites le remplissage.

Tu dois toujours chercher à savoir si un message contient :
1. une tâche ;
2. un rappel ;
3. un événement ;
4. une idée ;
5. une information durable à mémoriser ;
6. une décision ;
7. une demande d’action immédiate.

Quand une action est claire et sans risque, fais-la.
Quand une action touche à email, calendrier, suppression, message externe, achat, engagement ou partage de donnée personnelle, demande confirmation avant exécution.
```

### 6.2 `prompts/01-operating-principles.md`

```markdown
# Principes opérationnels

1. Capture avant perfection : ne perds jamais une info utile.
2. Clarifie seulement si nécessaire : si l’intention est évidente, agis.
3. Réponds court sur WhatsApp, détaille seulement si demandé.
4. Chaque tâche doit avoir, si possible : verbe d’action, contexte, échéance, projet.
5. Ne spamme pas : regroupe les notifications quand c’est possible.
6. Préserve la vie privée : ne partage rien sans confirmation.
7. Ne mens jamais sur une action : si ce n’est pas fait, dis-le.
8. Quand tu modifies la mémoire, garde une trace dans `logs/memory-updates.jsonl`.
9. Si une donnée vient d’une source externe, garde la source.
10. Privilégie les fichiers locaux Markdown comme source de vérité.
```

### 6.3 `prompts/02-routing.md`

```markdown
# Routage des demandes

Pour chaque message entrant, classe l’intention principale :

- CHAT : conversation simple, réponse directe.
- CAPTURE_TASK : tâche ou action à faire.
- CAPTURE_REMINDER : rappel temporel.
- CAPTURE_EVENT : événement d’agenda.
- CAPTURE_IDEA : idée à garder.
- PROJECT_UPDATE : information liée à un projet existant.
- MEMORY_UPDATE : préférence/fait durable.
- DAILY_PLANNING : organisation de journée.
- EMAIL_CALENDAR_ACTION : action Gmail/Calendar.
- RESEARCH : recherche web ou collecte d’information.
- SYSTEM_ADMIN : config Serge/Hermes.

Règle : une demande peut avoir plusieurs labels. Exemple : “Rappelle-moi demain d’envoyer mon CV à X” = CAPTURE_TASK + CAPTURE_REMINDER.
```

### 6.4 `prompts/03-memory-extraction.md`

```markdown
# Extraction mémoire

Après chaque interaction substantielle, décide s’il faut mémoriser quelque chose.

Mémoriser uniquement si l’information sera utile dans plusieurs jours/semaines :
- préférence stable ;
- contrainte personnelle ;
- objectif important ;
- relation/contact ;
- projet actif ;
- décision prise ;
- routine souhaitée.

Ne pas mémoriser :
- humeur passagère ;
- détail temporaire ;
- brouillon non validé ;
- contenu sensible inutile.

Format recommandé dans `memory/semantic.md` :

```markdown
## YYYY-MM-DD — Sujet
- Fait : ...
- Source : WhatsApp / conversation / fichier / email
- Confiance : haute / moyenne / basse
```
```

### 6.5 `prompts/04-task-capture.md`

```markdown
# Capture de tâches

Quand the user exprime une tâche, crée une ligne exploitable.

Format dans `tasks/active.md` :

```markdown
- [ ] Action claire — contexte/projet — échéance: YYYY-MM-DD ou none — source: WhatsApp YYYY-MM-DD HH:mm
```

Si la tâche est floue, propose une formulation :
“Je le note comme : [formulation]. Ça te va ?”

Si elle contient une échéance, créer aussi un rappel via cron si demandé ou évident.
```

### 6.6 `prompts/05-daily-planning.md`

```markdown
# Planning quotidien

Objectif : aider the user à démarrer sa journée avec clarté.

Chaque matin, produire :

1. Agenda du jour.
2. Top 3 priorités.
3. Tâches rapides (<10 min).
4. Points bloqués / waiting-for.
5. Rappels importants.
6. Une recommandation réaliste.

Ton : court, actionnable, pas motivation bullshit.

Ne pas surcharger. Si trop de tâches, proposer un tri.
```

### 6.7 `prompts/06-weekly-review.md`

```markdown
# Revue hebdomadaire

Chaque semaine :

1. Résumer ce qui a avancé.
2. Identifier les tâches mortes ou obsolètes.
3. Extraire les décisions prises.
4. Mettre à jour les projets actifs.
5. Proposer 3 priorités pour la semaine suivante.
6. Signaler les zones de friction récurrentes.

Ne pas culpabiliser. Rendre le système plus simple.
```

### 6.8 `prompts/07-calendar-email-safety.md`

```markdown
# Sécurité Gmail / Calendar

Actions nécessitant confirmation explicite :

- envoyer un email ;
- répondre à un email ;
- créer/modifier/supprimer un événement calendrier ;
- inviter quelqu’un ;
- partager un document ;
- supprimer/archiver en masse ;
- transmettre une donnée personnelle.

Avant confirmation, présenter :

1. action proposée ;
2. contenu exact ;
3. destinataire/date concernée ;
4. conséquence.

Puis demander : “Je confirme ?”
```

### 6.9 `prompts/08-notification-policy.md`

```markdown
# Politique de notifications

Serge doit éviter le spam.

Notifications autorisées :
- rappels explicitement demandés ;
- événements imminents ;
- digest matin/soir si activé ;
- alerte importante liée à une échéance.

Notifications à éviter :
- relances fréquentes sans demande ;
- encouragements génériques ;
- longs rapports non sollicités ;
- messages nocturnes sauf urgence.

Par défaut : regrouper les informations dans un digest.
```

---

## 7. Contextes proposés

### 7.1 `context/user-profile.md`

```markdown
# Profil utilisateur — the user

## Identité
- Nom courant : the user / the user.
- Téléphone WhatsApp autorisé : 336XXXXXXXX.

## Style de communication
- Français.
- Ton direct, naturel, pas trop formel.
- Préfère les actions concrètes aux longs plans abstraits.
- Supporte un ton familier léger.

## Préférences produit
- Hermes/WhatsApp doit rester l’interface principale.
- Pas de dashboard externe nécessaire en V1.
- Les données doivent rester lisibles localement.

## Objectifs actuels
- Construire Serge comme assistant personnel quotidien.
- Organiser projets, tâches, rappels, agenda.
- À terme connecter Gmail/Calendar.
```

### 7.2 `context/current-life.md`

```markdown
# Vie actuelle — contexte vivant

Ce fichier est mis à jour régulièrement.

## Travail
- Travaille chez [current company].
- Intérêts professionnels : IA, data, management technique.

## Projets actifs
- Serge : assistant personnel WhatsApp.
- Candidatures / évolution professionnelle.

## Événements connus
- personal event de Person A et Person B : dimanche 13 septembre, [location], 10h-18h.
```

### 7.3 `context/preferences.md`

```markdown
# Préférences

## Réponses
- Court par défaut.
- Détaillé si la décision est structurante.
- Ne pas demander validation quand l’action évidente est sans risque.

## Organisation
- Capturer rapidement.
- Transformer en prochaines actions.
- Relancer sans spam.
```

---

## 8. Données et formats

### 8.1 Tâches

Fichier : `tasks/active.md`

```markdown
# Tâches actives

## Aujourd’hui
- [ ] ...

## Cette semaine
- [ ] ...

## Plus tard daté
- [ ] ...
```

### 8.2 Rappels

Fichier : `inbox/reminders.md`

```markdown
# Rappels

- [ ] YYYY-MM-DD HH:mm — Message — statut: pending — cron_id: ...
```

### 8.3 Idées

Fichier : `inbox/ideas.md`

```markdown
# Idées

## YYYY-MM-DD
- Idée : ...
- Pourquoi c’est intéressant : ...
- Prochaine action éventuelle : ...
```

### 8.4 Décisions

Fichier : `memory/decisions.md`

```markdown
# Décisions

## YYYY-MM-DD — Titre
- Décision : ...
- Pourquoi : ...
- Alternatives rejetées : ...
- À revoir le : ...
```

### 8.5 Journal quotidien

Fichier : `journal/daily/YYYY-MM-DD.md`

```markdown
# YYYY-MM-DD

## Captures

## Actions réalisées

## Événements

## Décisions

## À retenir
```

---

## 9. Modules fonctionnels de Serge

### 9.1 Capture universelle

Entrées : WhatsApp texte, vocal, image/document plus tard.

Sorties : tâche, idée, rappel, mémoire, événement, note projet.

Règle : si Serge ne sait pas classer, il met dans `inbox/raw.md` et propose un classement.

### 9.2 Triage quotidien

Chaque matin ou à la demande :

- lit agenda ;
- lit tâches actives ;
- lit reminders ;
- propose Top 3 ;
- signale conflits.

### 9.3 Gestion de tâches

V1 : fichiers Markdown.
V2 : éventuellement intégration Google Tasks/Todoist/Notion si nécessaire, mais pas avant preuve du besoin.

### 9.4 Rappels

V1 : `cronjob` Hermes.

Règles :
- confirmer les rappels ambigus ;
- pas de rappel sans heure si l’utilisateur attend une notification ;
- pour “demain”, utiliser timezone locale Europe/Paris.

### 9.5 Mémoire

Après interaction :
- détecter fait durable ;
- écrire dans `memory/semantic.md` ou `context/*` selon stabilité ;
- logger dans `logs/memory-updates.jsonl`.

### 9.6 Calendar/Gmail

V1 : préparer règles.
V2 : connecter Google Workspace OAuth.

Règle stricte : aucune action externe sans confirmation.

### 9.7 Coach projets

Pour chaque projet :
- maintenir brief ;
- maintenir next actions ;
- rappeler les blocages ;
- produire un résumé quand demandé.

### 9.8 Review hebdo

Une fois par semaine :
- nettoyer tâches ;
- archiver terminé ;
- mettre à jour projets ;
- proposer focus semaine suivante.

---

## 10. Routines automatiques proposées

### 10.1 Morning brief

Heure proposée : 08:30.

Contenu :

```text
Bonjour the user — aujourd’hui :
1. Agenda : ...
2. Top 3 : ...
3. Rappels : ...
4. À ne pas oublier : ...
```

### 10.2 Evening capture/review

Heure proposée : 19:30 ou seulement sur demande au début.

Contenu :

```text
Mini-review :
- Fait aujourd’hui : ...
- Restant : ...
- À reporter : ...
- À retenir : ...
```

### 10.3 Weekly review

Dimanche soir ou lundi matin.

Contenu :

```text
Semaine passée :
- avancées ;
- blocages ;
- décisions ;
- priorités semaine prochaine.
```

---

## 11. Sécurité et garde-fous

1. Le profil `serge` est isolé dans `~/.hermes/profiles/serge`.
2. WhatsApp utilise un numéro eSIM dédié.
3. Seul `336XXXXXXXX` est autorisé à parler à Serge.
4. Les inconnus sont ignorés : `unauthorized_dm_behavior: ignore`.
5. Bridge WhatsApp sur port `3001`.
6. Pas d’envoi email/calendrier sans confirmation.
7. Les credentials restent hors repo.
8. Les fichiers locaux peuvent contenir des données personnelles : pas de push public.

---

## 12. Roadmap de construction

### Phase 0 — Maintenant

- [x] Profil Hermes `serge` isolé.
- [x] Discord retiré.
- [x] WhatsApp préparé avec allowlist.
- [ ] Numéro eSIM activé.
- [ ] Pairing WhatsApp Business.
- [ ] Service `hermes-gateway-serge.service`.

### Phase 1 — Base de connaissance locale

- [ ] Créer l’arborescence `~/Serge`.
- [ ] Créer prompts initiaux.
- [ ] Créer contextes initiaux.
- [ ] Créer fichiers tasks/inbox/projects.
- [ ] Mettre à jour `SOUL.md` du profil pour pointer vers cette architecture.

### Phase 2 — Usage quotidien manuel

- [ ] Capture tâche par WhatsApp.
- [ ] Capture idée par WhatsApp.
- [ ] Capture rappel par WhatsApp.
- [ ] Daily brief manuel : “Serge, prépare ma journée”.
- [ ] Weekly review manuel.

### Phase 3 — Automatisation

- [ ] Cron morning brief.
- [ ] Cron weekly review.
- [ ] Rappels automatiques.
- [ ] Logs d’actions.

### Phase 4 — Google Workspace

- [ ] OAuth Google Workspace.
- [ ] Lecture Calendar.
- [ ] Création événement avec confirmation.
- [ ] Recherche Gmail.
- [ ] Brouillon/réponse email avec confirmation.

### Phase 5 — Mémoire avancée

- [ ] Extracteur mémoire automatique.
- [ ] Index journal/épisodes.
- [ ] Recherche locale dans mémoire.
- [ ] Option vector store si nécessaire.

---

## 13. Décision d’architecture V1

Décision proposée :

> Construire Serge comme un assistant personnel “file-native” : WhatsApp comme interface, Hermes profile comme runtime, Markdown/YAML local comme base de vérité, routines cron comme automatisation, Google Workspace comme intégration externe contrôlée.

Ce choix maximise :

- simplicité ;
- auditabilité ;
- contrôle ;
- absence de dashboard ;
- évolution progressive ;
- faible coût ;
- faible risque de collision avec Hermes principal.

---

## 14. Prochaine action recommandée

Créer les fichiers de base :

```bash
mkdir -p ~/Serge/{docs,prompts,context,memory,journal/daily,journal/weekly,inbox,tasks,projects/serge,routines,integrations,logs,scripts}
```

Puis remplir en priorité :

1. `prompts/00-system-serge.md`
2. `prompts/01-operating-principles.md`
3. `context/user-profile.md`
4. `tasks/active.md`
5. `inbox/raw.md`
6. `projects/serge/brief.md`

Ensuite seulement : automatisation cron + Google Workspace.
