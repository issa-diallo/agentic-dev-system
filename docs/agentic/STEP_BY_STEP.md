# Suivre un ticket étape par étape

Envoyez une commande `$start-ticket … --step …` à l’agent dans la conversation.
Chaque invocation s’arrête après l’étape demandée et vous donne son verdict,
la preuve à consulter et la commande suivante si elle est applicable.

## Avant de commencer

Ouvrez le dépôt du ticket dans un client compatible, avec la méthode Agentic
chargée et une [version du skill](../../skills/start-ticket/SKILL.md) qui accepte
`--step`. Vérifiez les accès au ticket et aux agents requis, puis suivez
[l’onboarding](ONBOARDING.md) pour un premier développement. Pour livrer sur GitHub,
le compte personnel doit être connecté à `gh` et autorisé à publier dans le dépôt.

## Exemple d’une facture payée

Le [ticket d’exemple](TICKETS.md#exemple--interdire-la-modification-dune-facture-payée)
demande de refuser un changement du libellé d’une facture payée. Le refus doit
être visible et le libellé conservé après rechargement. Remplacez l’URL fictive
ci-dessous par celle de votre ticket et gardez la même URL pour les six commandes.

| Commande à envoyer | Qui agit et résultat à examiner | Quand poursuivre |
| --- | --- | --- |
| `$start-ticket https://github.com/organisation/facturation/issues/123 --step prepare` | L’orchestrateur prépare les critères, le plan, les tests prévus et PR_SPLIT si requis. Il indique la branche et le worktree retenus. | PREPARE PASS et PR_SPLIT PASS si requis. Répondez si une décision indispensable bloque le plan. |
| `$start-ticket https://github.com/organisation/facturation/issues/123 --step write-tests` | L’auteur des tests couvre le refus visible et le libellé conservé. Examinez les tests et leur résultat initial s’ils sont exécutables. | Les tests sont transmis à l’implementer. Pour une modification documentaire sans test métier à écrire, l’étape consigne un N/A motivé. |
| `$start-ticket https://github.com/organisation/facturation/issues/123 --step implement` | L’implementer ajoute le contrôle en préservant les tests transmis. Examinez le diff et le handoff Execute. | Execute accepté sur le worktree prévu. |
| `$start-ticket https://github.com/organisation/facturation/issues/123 --step verify` | L’orchestrateur prépare au besoin le commit candidat local et exécute les contrôles du plan. Examinez les résultats et la révision vérifiée. | Verify PASS sur la révision courante. |
| `$start-ticket https://github.com/organisation/facturation/issues/123 --step review` | Un reviewer indépendant examine le diff et les preuves Verify. Lisez son verdict et les corrections éventuelles. | Review favorable et actuelle, sans finding majeur ou critique ouvert. |
| `$start-ticket https://github.com/organisation/facturation/issues/123 --step ship` | L’orchestrateur publie ou retrouve la PR. Il contrôle le périmètre, la CI, les critères du ticket et l’avis final Lead Tech sur la révision livrée. | `READY_FOR_HUMAN` après les contrôles requis. Vous décidez ensuite d’autoriser la fusion ou de demander une correction. |

## Reprendre dans une autre session

Rouvrez le même dépôt et envoyez la prochaine commande avec la même URL. L’agent
retrouve le plan, le worktree et les preuves locales toujours valides. Si vous
demandez `review` avant un Verify PASS, ou si la révision a changé depuis Verify,
l’agent s’arrête et vous indique la commande `--step verify` à lancer. Si SHIP
avait déjà ouvert la PR, relancez `--step ship` pour retrouver cette PR et reprendre
ses contrôles, par exemple après la fin de la CI.

Pour laisser l’agent enchaîner les étapes, envoyez `$start-ticket <URL>`.
L’option `--guided` ajoute des explications au fil du parcours. Les contrôles et
les autorisations du [workflow](WORKFLOW.md) s’appliquent dans chaque parcours.
