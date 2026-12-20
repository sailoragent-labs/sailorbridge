[English](../troubleshooting.md) · [简体中文](../zh-CN/troubleshooting.md) · [日本語](../ja/troubleshooting.md) · [한국어](../ko/troubleshooting.md) · [Deutsch](../de/troubleshooting.md) · [Français](troubleshooting.md) · [Español](../es/troubleshooting.md) · [Português (BR)](../pt-BR/troubleshooting.md) · [Bahasa Indonesia](../id/troubleshooting.md) · [हिन्दी](../hi/troubleshooting.md)

[← SailorBridge](README.md)

# Dépannage

Code expiré ? Lancez `sail login`. Hors ligne ? Vérifiez la connexion sur l’ordinateur avec `sail host status`.

Vérifiez l’ordinateur et le dossier dans la réponse. La première réponse dans cette discussion confirme la connexion à tmux. Si elle tarde, cherchez une demande d’autorisation dans **En direct**. N’autorisez que les opérations que vous comprenez.

Si la fenêtre a été fermée, rouvrez une session tmux du même nom dans le dossier du projet et relancez l’outil. Essayez **En direct** → **Reconnecter**. En présence de plusieurs volets, vérifiez le chemin. Le nom seul ne restitue pas la conversation de l’outil.

Assistant absent ? Connectez-vous sur cet ordinateur et vérifiez les comptes avec `sail account list`. Pour OpenCode, lancez-le dans tmux et actualisez la liste des fenêtres.

**Discussions** → **Quota**

Vérifiez le compte, l’ordinateur, les quotas à court terme et à la semaine, l’heure du relevé et celle du renouvellement. Un compte activé peut avoir épuisé son quota.

[Première réponse](AGENTS.md) · [Machines](machines.md) · [Quota et comptes](engine-accounts-and-pacing.md)

## Retrouver l’accès à votre compte

| Ce que vous voyez | Marche à suivre |
| --- | --- |
| Votre ID du capitaine est pris ou les inscriptions sont complètes pour aujourd’hui | Essayez un autre ID disponible. Si la limite quotidienne d’inscriptions gratuites est atteinte, revenez demain. Pour un ID payant, utilisez le **Lien d'activation** d’origine pour terminer l’inscription. |
| **Confirmez que c’est vous** après la saisie du mot de passe | Utilisez votre application d’authentification, exécutez `sail confirm` sur une machine associée et saisissez le code affiché, ou confirmez le nombre affiché dans un navigateur reconnu si l’option est proposée. Utilisez la demande de connexion la plus récente. Si elle expire, reconnectez-vous. |
| Trop d’échecs de connexion ou code d’authentification réutilisé | Après 5 échecs en 15 minutes, le verrouillage par défaut dure 15 minutes. Attendez le délai affiché. Si un code d’authentification a déjà servi, attendez le suivant. |
| Vous avez oublié votre mot de passe ou le code de récupération a expiré | Exécutez `sail recover` dans un terminal sur une machine associée. Choisissez **Mot de passe oublié ?** et saisissez l’ID du capitaine et le code à 8 caractères affichés. Le code dure 10 minutes et ne sert qu’une fois. Un nouveau code de la même machine remplace l’ancien. Si les identifiants de la machine sont refusés, essayez une autre machine associée. Sans machine associée utilisable, inscrivez-vous avec un nouvel ID. |
| **Récupération du compte en attente** | Une machine associée depuis moins de 72 heures impose une attente de 72 heures, y compris après une réparation ayant remplacé ses identifiants. Pour une association plus ancienne, si la validation en deux étapes est active depuis au moins 72 heures, il faut le code d’authentification pour une récupération immédiate. Sans ce code, envoyez la demande avec un délai de 72 heures. Attendez l’heure affichée. Si vous n’avez pas demandé la récupération, choisissez **Annuler cette récupération** sur un appareil connecté. |

## Machines

- Si le code d’appariement expire, exécutez `sail login` pour en obtenir un nouveau. Saisissez-le dans **Associer une nouvelle machine**, choisissez **Associer**, puis vérifiez le nom et les détails de la machine affichée. Lors de la première association, lisez et acceptez l’avis, puis choisissez **Approuver la machine** et attendez qu’elle se connecte.
- Si la machine ne s’est pas connectée au bout de 10 minutes, exécutez `sail host status`. La commande affiche l’état du service et le chemin du journal. À la même adresse, exécutez `sail login` pour rétablir le service. Avec `origin_mismatch`, si vous comptez changer d’adresse, `sail uninstall` supprime les données locales de SailorBridge, dont les copies de travail des tâches. Exécutez ensuite la commande d’installation de la page **Machines** de l’application voulue et associez la machine de nouveau.
- Si une mise à jour échoue, ouvrez la machine dans **Machines** pour consulter la raison et suivre la commande de réparation affichée. Si le téléchargement a échoué, réessayez plus tard avec `sail upgrade`. Si l’écriture a échoué, vérifiez l’espace disque et utilisez le compte qui a installé `sail`.

## Obtenir une réponse dans la discussion

- Si la machine du **Leader** est hors ligne, la discussion de projet conserve votre message et le transmet quand la machine se reconnecte. Si le projet n’a pas de machine utilisable, ajoutez-en une et renvoyez le message.
- Si le moteur demande une connexion, connectez-vous sur la machine indiquée. Si tous les comptes utilisables par le **Leader** ont épuisé leur quota, renvoyez le message après la réinitialisation. Si un modèle est refusé, suivez les instructions de mise à jour du moteur et réessayez, ou choisissez un compte et un modèle disponibles. [Comptes des moteurs et cadence](engine-accounts-and-pacing.md)
- Si votre message a répondu à une question au lieu d’atteindre le **Leader**, répondez à la question ouverte ou choisissez **Arrêter** sur sa carte. Envoyez ensuite le message. Si une carte de confirmation a été remplacée ou a déjà reçu une réponse, consultez la dernière carte ou la tâche avant d’agir.
- Si un fichier est refusé, utilisez la discussion de projet et envoyez au plus 4 pièces jointes par message, de 5 MiB au maximum chacune. Les formats pris en charge sont PNG, JPEG, WebP, PDF, texte brut et Markdown. Sélectionnez de nouveau une pièce jointe indisponible. Un fichier téléversé mais non envoyé expire après 24 heures. À la limite de 1 GiB par compte, attendez de récupérer de la place quand les fichiers envoyés expirent après 30 jours. Si un message est trop volumineux, divisez-le en messages de 64 KiB au plus.
- Dans une session d’agents, si le compte doit se reconnecter ou manque de quota, réglez d’abord ce problème, puis choisissez **Reprendre**. Si une session entre projets atteint sa limite de tours, le destinataire peut l’étendre de 10 ou 20 tours ou choisir **Tours illimités**. L’auteur de la demande attend le destinataire. [Discussion](chat.md)

## Comprendre pourquoi une tâche attend

Ouvrez la tâche dans **Liste des tâches**. Lisez **Pourquoi elle ne tourne pas** avant de décider de relancer quoi que ce soit.

| Ce qui retient la tâche | Marche à suivre |
| --- | --- |
| La distribution ou cette tâche est en pause | Utilisez **Reprendre la distribution** pour le projet ou **Reprendre** pour la tâche seule. |
| Les machines sont occupées, le projet a atteint sa limite de tâches ou votre offre sa limite d’agents | Le travail démarre quand une place se libère. Consultez **Tâches simultanées** pour le projet ou **Limite de simultanéité** dans **Abonnement** pour votre compte. |
| Rédiger et relire | Pour une relecture indépendante, ouvrez **Rédiger et relire** dans la discussion. Choisissez qui rédige et qui relit, par exemple une autre fenêtre ou une autre famille de modèles compatible. Enregistrez si nécessaire. Ces rôles valent pour tout le projet, même sur plusieurs ordinateurs. |
| La machine a atteint le seuil de cadence ou épuisé le quota | Attendez le délai estimé affiché. Pour une attente due à la cadence, **Passer Sans Limite** modifie le réglage pour tous vos projets après confirmation. Si le quota est épuisé, la tâche vérifie de nouveau et reprend sur la même machine quand le quota revient. |
| La tâche attend une réponse ou un prérequis | Choisissez **Répondre** si la question vous est destinée. Après 5 minutes d’attente, la tâche libère sa place. Une fois la réponse donnée, elle reprend quand sa machine d’origine est libre. Pour un prérequis, ouvrez la tâche dont le numéro est affiché et consultez son résultat. |
| Une machine a refusé la tâche ou a cessé de se signaler | Lisez la raison sous la tâche. Une autre machine admissible peut prendre une tâche refusée. Si toutes les candidates ont refusé, ouvrez **Note de la machine** pour connaître leurs raisons. Si la machine qui travaillait a perdu sa connexion, elle peut reprendre si elle revient la première. Après 30 minutes sans renouvellement de la prise en charge, une autre machine peut repartir du début. |
| **Inachevé** ou **Échec** | Ouvrez **Rapport de livraison** pour voir la dernière étape, la raison et le travail conservé. Corrigez le problème signalé. Utilisez **Continuer** si l’option est proposée pour reprendre la même tâche sur le travail conservé, ou **Refaire** pour recommencer. Si l’envoi a échoué, le rapport donne la branche, le commit et la commande d’envoi pour le travail conservé localement. |

## Corriger une commande, un horaire ou une entrée de mémoire

Tapez `/` pour voir les raccourcis activés comme `/agent` et `/write-review`. Choisissez **Toutes les commandes** ou continuez à taper le nom.

[Commandes](commands.md) · [Mémoire du projet](team-memory.md) · [Flux et événements planifiés](flows-and-scheduled-events.md)

- Si un événement planifié est refusé, choisissez une heure future pour un événement ponctuel ou un intervalle de 5 à 720 minutes pour un événement récurrent. Un projet peut avoir jusqu’à 20 événements. Supprimez un événement inutile pour faire de la place. Recréez un événement ponctuel terminé pour le relancer. Si un événement fait référence à un flux désactivé ou à un numéro manquant, corrigez le message pour la prochaine exécution. [Flux et événements planifiés](flows-and-scheduled-events.md)
- Si une modification de la mémoire est refusée, ouvrez **Mémoire du projet**. Vous pouvez y modifier une entrée verrouillée. Si quelqu’un l’a modifiée avant vous, lisez le contenu le plus récent avant d’enregistrer. Si tout l’espace d’épinglage est utilisé, désépinglez ou raccourcissez une entrée avant d’en épingler une autre. [Mémoire de projet](team-memory.md)

## Vérifier un paiement qui n’a pas abouti

Si le paiement est en attente, revenez à l’achat d’origine et vérifiez son état avant de payer de nouveau. Pour **Paiement échoué** sur un abonnement, **Modifier le Moyen de Paiement et Régler le Solde** ouvre la page de paiement du montant restant. [Offres et facturation](plans-and-billing.md)

## Aide

Les signalements sont publics. Omettez les données confidentielles, codes d’association, informations de paiement et code privé. Pour le compte ou la facturation, contactez l’assistance en privé.

[Signaler un bug en anglais](https://github.com/sailoragent-labs/sailorbridge/issues/new?template=bug_report.yml) · [Signaler un bug en chinois simplifié](https://github.com/sailoragent-labs/sailorbridge/issues/new?template=bug_report_zh.yml) · [Faire une suggestion dans la langue de votre choix](https://github.com/sailoragent-labs/sailorbridge/issues/new?template=suggestion.yml)

[Signaler un problème de sécurité en privé](../../SECURITY.md) · [Contacter l’assistance en privé pour un compte ou un paiement](https://www.sailorbridge.com/contact)
