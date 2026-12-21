[← SailorBridge](README.md)

# Commandes

Pourquoi une tâche est-elle encore en attente ? Posez la question dans la discussion du projet avec `/job` suivi du numéro de la tâche. Tapez `/` pour voir les raccourcis activés comme `/agent` et `/write-review`. Choisissez **Toutes les commandes** ou continuez à taper le nom.

| Quoi taper | Ce qui se passe |
| --- | --- |
| `/job #12 Qu’est-ce qui bloque ?` | Le **Leader** reçoit la tâche 12 et votre question. |
| `/event #6 Passe aux jours ouvrés.` | Le **Leader** reçoit l’événement planifié 6 et la modification demandée. |
| `/memory #3 Quand cela s’applique-t-il ?` | Le **Leader** reçoit l’entrée de mémoire 3 et votre question. |
| `/do Quelle est la branche active ?` | Le **Leader** accomplit le travail pendant cet échange et donne le résultat, y compris ce qu’il n’a pas pu faire. |
| `/account` | Ajouter, consulter, retirer ou restaurer des comptes de moteur sur une machine |
| `/clear` | Efface la discussion en connexion directe. Si le Leader est dans tmux, transmet `/clear` à l’outil. |

Avec `@`, choisissez une fenêtre pour écrire à son outil. Choisir un ordinateur demande au Leader d’y exécuter une commande. Vérifiez le destinataire. Les touches du terminal agissent sur la fenêtre affichée.

## Lancer un flux par son nom

| Commande | Ce que vous obtenez |
| --- | --- |
| `/ask` | Une question à la fois, puis un récapitulatif des exigences dans la discussion. |
| `/plan` | Une tâche de planification. Lisez le plan et décidez si les tâches proposées doivent entrer en file. |
| `/agent` | Un exécutant accomplit le travail et transmet le résultat. |
| `/write-review` | Un rédacteur effectue le travail, exécute les vérifications et le révise selon les réglages de revue du flux. |
| `/write-flow` | Décrivez une tâche réutilisable. Quand la tâche réussit, le nouveau flux est enregistré dans ce projet. |
| `/edit-flow` | Donnez le nom du flux et le changement. Une modification réussie remplace un flux personnalisé. Modifier un flux intégré en crée un personnalisé sous un autre nom. |

[Flux et événements planifiés](flows-and-scheduled-events.md)

## Instructions signées pour les actions protégées

SailorBridge signe automatiquement les messages que vous envoyez à votre projet, notamment les commandes de flux comme `/agent` et les instructions privées à votre projet dans une session d’agents. Les réponses et les approbations sur les cartes, y compris celles de tâches et de commandes, ainsi que les instructions enregistrées dans les événements planifiés sont aussi signées. Les actions **Refaire** et **Continuer** sont aussi signées lorsqu’elles sont disponibles pour une tâche.

Avec `sail exec`, c’est la machine associée qui envoie la commande à une autre machine du projet qui signe la demande. Une conversation avec un ami relève de la discussion ordinaire. Les messages transférés et les réponses des agents peuvent servir de contexte.

Avant d’utiliser une instruction protégée, la machine qui la reçoit vérifie qu’elle provient d’un appareil autorisé pour le compte et qu’elle correspond au projet et à l’action prévues. Pour une approbation de commande, elle vérifie aussi la carte, la commande et la cible. Si une signature requise est absente, a expiré, contredit une approbation plus récente ou ne correspond pas à l’action, la machine refuse l’action. Un message de projet que la machine ne peut pas vous attribuer ne peut pas autoriser de travail.

Dans **Sécurité**, ouvrez **Événements de sécurité récents** pour consulter l’avis **Une machine n’a pas pu vérifier le contenu** et voir les actions concernées. Relisez et renvoyez l’instruction refusée ou relancez la tâche. Si une réponse n’a pas été utilisée, actualisez la carte et répondez de nouveau. Si une approbation de commande a été refusée, vérifiez la commande et approuvez-la sur une carte à jour. Si un événement planifié a été ignoré, vérifiez-le et enregistrez-le de nouveau. Si `sail exec` signale un échec de vérification, la commande distante n’a pas été exécutée.

## Associer, vérifier ou retirer une machine

| Commande de terminal | Quand l’utiliser |
| --- | --- |
| `sail login` | La commande d’installation l’exécute pour vous. Relancez-la pour obtenir un nouveau code d’appariement ou rétablir le service à la même adresse avec les identifiants existants. |
| `sail host status` | Vérifiez l’association, la connexion, le service, la version et l’emplacement du journal. Ajoutez `--trust` pour voir l’empreinte enregistrée de la clé du serveur. |
| `sail --version` | Affiche la version installée. |
| `sail upgrade` | Cherche immédiatement une mise à jour. Le résultat indique si une nouvelle version a été installée, si la version était déjà à jour ou si la mise à jour a échoué. |
| `sail host service status` | Vérifiez le service en arrière-plan. Utilisez `sail host service install`, `sail host service restart` ou `sail host service stop` pour l’installer, le redémarrer ou l’arrêter. |
| `sail host run` | Exécutez le service de la machine au premier plan quand aucune autre instance ne tourne. |
| `sail confirm` | Dans **Confirmez que c’est vous**, obtenez un code de connexion à usage unique depuis le terminal d’une machine associée. |
| `sail recover` | Dans **Mot de passe oublié ?**, obtenez votre ID du capitaine et un code de récupération du mot de passe à usage unique depuis le terminal d’une machine associée. |
| `sail uninstall` | Supprimez SailorBridge et ses données locales, dont ses copies de travail et journaux. Vos répertoires de projets et connexions aux moteurs sont conservés. |

Pour les connexions aux moteurs, `sail account list` indique ce que la machine reconnaît. Utilisez `sail account add <name> <directory>` pour enregistrer un répertoire de connexion, `sail account remove <name>` pour retirer un enregistrement ou ignorer une connexion par défaut et `sail account restore <provider>` pour reconnaître de nouveau une connexion par défaut ignorée. Pour un point de terminaison compatible, `sail account create <provider>` écrit un modèle de paramètres dans `~/.sailorbridge/`, que `sail uninstall` supprime. [Configurer un compte GLM, DeepSeek ou Kimi à partir d’un modèle](engine-accounts-and-pacing.md#configurer-un-compte-glm-deepseek-ou-kimi-à-partir-dun-modèle)

## Utiliser les éléments numérotés du projet

Dans un terminal sur une machine associée, exécutez les commandes suivantes dans le répertoire de projet configuré pour le projet. Utilisez les numéros de votre projet. Par exemple, la tâche affichée comme `#12` dans la discussion s’écrit `12` dans une commande de terminal.

| Action | Commandes à exécuter dans votre terminal |
| --- | --- |
| Trouver une tâche | `sail job list` liste les tâches ouvertes. Ajoutez `--all` pour inclure les tâches terminées. `sail job get 12` affiche la tâche 12. Ajoutez `--json` pour tous les détails. |
| Arrêter ou supprimer une tâche | `sail job stop 12` arrête la tâche. `sail job delete 12` supprime l’enregistrement d’une tâche terminée. |
| Trouver un événement | `sail event list` liste les événements activés qui doivent encore s’exécuter. Ajoutez `--all` pour inclure les événements désactivés ou terminés. `sail event get 6` affiche le message et l’horaire. |
| Supprimer un événement | `sail event delete 6` supprime l’événement planifié. |
| Supprimer une entrée de mémoire | `sail memory delete 3` supprime définitivement une entrée. Pour supprimer une entrée verrouillée, utilisez **Mémoire du projet** dans l’application. |

Les commandes ci-dessous nécessitent une session active du **Leader** ou une tâche. Depuis votre terminal, elles renvoient `local_team_context_missing` même dans le répertoire du projet. Demandez ce dont vous avez besoin au **Leader** dans la discussion de projet. Pour agir vous-même sur un élément existant, ouvrez **Liste des tâches**, **Événements planifiés** ou **Mémoire du projet** dans l’application. Les exécutants ont accès aux tâches et aux événements en lecture seule.

| Qui l’exécute | Action et commandes |
| --- | --- |
| **Leader** | `sail job create <flow> "<task>"` met un flux en arrière-plan en file. `sail job edit 12 "<revised task>"` modifie une tâche ouverte. `sail job retry 12` reprend le travail admissible sous le même numéro. |
| **Leader** | `sail event create "Résume les tâches en attente." --weekdays 09:00` planifie un message de discussion de projet dans le fuseau horaire de la machine. Les autres horaires utilisent `--once`, `--daily` ou `--every`. Utilisez `--tz` pour préciser un fuseau. `sail event edit 6 --disable` met l’événement en pause. |
| **Leader** ou exécutant | `sail memory list` liste les entrées. `sail memory titles` liste les titres. `sail memory search "README"` renvoie jusqu’à 10 résultats. `sail memory get 3` lit l’entrée. |
| **Leader** ou exécutant | `sail memory create "<title>" "<body>"` enregistre un fait ou propose une correction sous le même titre. `sail memory edit 3 "<body>"` modifie une entrée. `sail memory conflicts` liste les conflits non résolus. |
| **Leader** | `sail memory resolve <id> --value "<correct text>"` résout un conflit à partir de son ID. Une entrée verrouillée nécessite votre décision dans **Mémoire du projet**. |
| **Leader** ou exécutant | `sail memory list --tidy` liste les candidats et leurs versions. `sail memory review 3 --rev <version>` marque une entrée à conserver. `sail memory merge` accepte plusieurs arguments `--entry <id>:<version>`, ainsi que `--title` et `--body`. |

Si une commande signale une décision en attente, vérifiez la valeur actuelle dans la réponse avant de considérer que le changement a pris effet.

## Exécuter une commande localement ou sur une autre machine du projet

Pour une commande locale, `sail run git status` envoie le résultat à votre terminal. Pour une commande longue et non interactive, ajoutez `--fold` avant la commande. Vous recevez le résultat, les dernières lignes de sortie et le chemin du journal complet. Pour une fenêtre tmux locale, `sail tmux read <window>` affiche son texte. `sail tmux send <window> "<text>"` remplit la saisie. Envoyez `sail tmux send <window> --key Enter` pour valider la saisie.

Pour exécuter une commande sur une autre machine qui vous appartient dans le même projet, partez du répertoire du projet et remplacez `build-machine` par le nom de la machine cible. Par exemple, `sail exec build-machine git status --short` s’exécute dans le répertoire de ce projet sur la cible. Le code de sortie et les 40 dernières lignes des sorties combinées, jusqu’à 16 KiB, reviennent dans votre terminal. Utilisez `--json` avant le nom de la machine pour obtenir un résultat JSON unique.

Le délai par défaut est de 5 minutes. Pour le changer, placez `--timeout` et un nombre positif de secondes avant le nom de la machine. Une machine émettrice peut attendre le résultat de 8 commandes au maximum. Ctrl-C arrête l’attente dans votre terminal. La commande distante peut continuer.

## En cas de problème

- Si un raccourci numéroté est introuvable, ouvrez **Liste des tâches**, **Événements planifiés** ou **Mémoire du projet** pour ce projet. Vérifiez le numéro et incluez `#` dans la discussion.
- Si `sail exec` ne peut pas identifier le projet, passez à l’un des répertoires de projet indiqués. Si la cible est hors ligne ou ne prend plus de travail, réessayez une fois qu’elle est en ligne et accepte du travail. Une cible en ligne a jusqu’à 10 minutes pour prendre une commande en file. Si elle passe hors ligne avant de la prendre, la commande attend 60 secondes sa reconnexion. Si la cible disparaît après le démarrage, vérifiez ce que la commande a fait avant de la relancer.
