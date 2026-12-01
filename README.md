# Agentic Dev System

Une méthode de développement pour Codex, Claude Code et les CLI compatibles. Elle
vous aide à cadrer un ticket, à déléguer sa réalisation et à vérifier le résultat
par des tests et une revue indépendante avant de livrer une pull request.

## Prérequis

- Bash, Git et Python 3, ainsi qu’un dépôt Git local.
- Codex installé et connecté pour le parcours ci-dessous.
- Pour livrer sur GitHub, la CLI `gh` connectée avec votre compte personnel et
  les droits de publication sur le dépôt.

## Installer la méthode

Dans le terminal, remplacez `~/mon-projet` par le chemin vers la racine du dépôt cible.

~~~bash
git clone https://github.com/issa-diallo/agentic-dev-system.git ~/agentic-dev-system
cd ~/mon-projet
bash ~/agentic-dev-system/install-agentic.sh .
~~~

L’installation place la méthode dans `.agentic-local/`, exclu de Git.

## Lancer un premier ticket

Ouvrez une nouvelle session Codex dans le dépôt cible. Envoyez ce message dans la
conversation.

~~~text
agentic ?
~~~

Si Codex répond « Agentic Dev System prêt à commencer. », envoyez ensuite la
commande suivante avec l’URL d’un ticket de ce dépôt.

~~~text
$start-ticket https://github.com/organisation/depot/issues/123
~~~

Si le raccourci `$start-ticket` est indisponible, demandez à Codex de lire
`.agentic-local/skills/start-ticket/SKILL.md` et de traiter cette URL. Lors du
premier développement, l’agent vous guide dans la configuration. Lorsqu’une PR
est prête, `READY_FOR_HUMAN` vous indique qu’elle attend votre validation.

Ajoutez `--guided` pour suivre l’avancement ou utilisez le [guide pas à pas](docs/agentic/STEP_BY_STEP.md)
pour lancer chaque étape à votre rythme.

## Comprendre le workflow

![Agentic Dev System, du ticket à la fusion. Depuis l’URL donnée avec $start-ticket, l’orchestrateur retrouve les règles du dépôt et l’état du ticket, cadre les critères et les tests avant le code et découpe le travail à raison d’une capacité par PR. Tests et code sont réunis dans un worktree isolé. Verify produit les preuves et un reviewer indépendant examine le diff. En SHIP, le diff est contrôlé contre le plan, puis la CI et l’avis Lead Tech ouvrent READY_FOR_HUMAN. Le développeur autorise la fusion ou demande une correction, qui relance BUILD et ses contrôles. Fusion autorisée et nettoyage mènent à DONE.](docs/agentic/workflow.svg)

[Agrandir l’illustration](docs/agentic/workflow.svg) · [Lire le workflow](docs/agentic/WORKFLOW.md)

## Documentation et aide

- [Dépannage de l’installation](docs/agentic/INSTALL.md#diagnostic-et-rollback) · [Activation de la méthode dans Codex](docs/agentic/LOCAL.md#activation-permanente-avec-codex-nu).
- [Configuration du premier lancement](docs/agentic/ONBOARDING.md) · [Délégation](docs/agentic/DELEGATION.md) · [Revues correctives facultatives](docs/agentic/REVIEW_CYCLE.md).
- [Routage des skills](docs/agentic/SKILL_ROUTING.md) · [Catalogue des skills](docs/agentic/SKILL_CATALOG.md).
- [Index de la méthode](docs/agentic/README.md).
  Les modèles V1 Research/Design/Plan restent utilisables pour reprendre une
  mission et sont facultatifs pour une nouvelle mission.
