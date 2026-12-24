[← SailorBridge](README.md)

# Discussion

Les tests s’arrêtent sur le chemin du retour ? Ouvrez le projet sur votre téléphone, vérifiez le destinataire près du champ de saisie et demandez quel test a échoué en premier.

> Quel test a échoué en premier ? Explique l’erreur sans modifier les fichiers.

À la première connexion, demandez « Sur quel ordinateur et dans quel dossier es-tu ? Ne change rien, s’il te plaît. » Comparez la réponse à votre sélection.

Le **Leader** reçoit les messages ordinaires. Touchez ce bouton près du champ de saisie pour changer de compte ou de fenêtre. La discussion fonctionne sans attribuer de rôles.

Touchez le titre pour changer de discussion. Sélectionnez un terminal par son nom ou passez en **Plein écran**. Changer de vue conserve le destinataire du message.

## Répondre avec le Clavier IA

Ouvrez le **Clavier IA** près du champ de saisie. Une pression envoie le texte au destinataire sélectionné. Vérifiez d’abord son nom. Voici trois touches par défaut.

- **P** demande un bilan simple et bref du travail terminé, des tâches restantes, des blocages et des décisions à prendre.
- **G** envoie `go ahead` et peut autoriser le travail en attente. Lisez la proposition et ne touchez cette touche que si vous êtes d’accord.
- **T** demande de lancer les vérifications existantes pertinentes et de distinguer les réussites, les échecs et les vérifications non effectuées, sans rien modifier ni publier.

Pour une explication courte, choisissez **Modifier** → **Ajouter une touche**. Saisissez **S** dans **Libellé** et « Explique l’erreur en deux phrases. » dans **Message**. Enregistrez la touche. Dans l’éditeur, touchez une touche pour la modifier ou la supprimer, ou faites-la glisser pour la déplacer.

La discussion et les **Touches du terminal** partagent les mêmes textes sur cet appareil. Dans le terminal, les textes et les touches de contrôle vont directement à la fenêtre affichée. Vérifiez d’abord le programme actif dans le volet.

La page d’accueil simule des réponses avec des exemples de consignes différents des réglages par défaut. Touchez **P**, choisissez **Corriger et retester**, puis touchez **T** à la fin des tests. Dans cet exemple, les 20 tests de connexion réussissent. Rien n’a été mis en production.

<p align="center"><a href="https://www.sailorbridge.com/?lang=fr&utm_source=github&utm_campaign=phone-control-guide"><img src="../images/gh-check-fr.png" alt="Réponse simulée de Codex sous Linux après une pression sur T, 20 tests de connexion réussis, aucun échec ni test ignoré" width="316" /></a></p>

## En direct

Laissez `sail` en marche. Si vous utilisez tmux, gardez aussi la session et l’assistant actifs.

Avec `@`, choisissez une fenêtre pour écrire à son outil. Choisir un ordinateur demande au Leader d’y exécuter une commande. Vérifiez le destinataire. Les touches du terminal agissent sur la fenêtre affichée.

**Détails** → **Connecter une fenêtre** → **Enregistrer une fenêtre**

Si la session tmux existe encore, ouvrez **En direct** → **Reconnecter** et choisissez la fenêtre d’origine. Sinon, ouvrez une session du même nom dans le dossier du projet, relancez l’outil et reconnectez-vous. En cas de doute, vérifiez le volet actif et le chemin. Le nom seul ne restitue pas l’historique perdu de l’outil.

## Tâches

Touchez l’icône de liste en haut de la discussion et ouvrez la tâche. Le rapport indique les changements, les vérifications et les points en suspens. Les réponses simples restent dans la discussion.

[Rédiger et relire](roles-and-rules.md) · [Tâches](jobs.md) · [Commandes](commands.md)

Si un flux pose une question, touchez une option, envoyez sa lettre ou tapez votre propre réponse. L’indication au-dessus de la saisie montre à quelle question répondra votre prochain message. Si plusieurs questions sont ouvertes, votre saisie répond à la plus récente. Répondez-y ou arrêtez cette exécution avec **Arrêter** avant d’envoyer au leader un message sur un autre sujet.

## Envoyer une image ou un document

Dans la discussion de projet, choisissez **Joindre des fichiers**. Sur ordinateur, vous pouvez aussi coller une image ou déposer un fichier dans la zone de rédaction. Les fichiers s’affichent au-dessus du brouillon avec leur nom et leur taille. Retirez ceux que vous ne voulez pas envoyer, puis choisissez **Envoyer**. Une pièce jointe suffit pour envoyer un message. Touchez son nom dans la conversation pour ouvrir l’original.

Vous pouvez joindre jusqu’à quatre fichiers par message, de 5 MiB maximum chacun. Utilisez PNG, JPEG, WebP, PDF, texte brut ou Markdown. Les fichiers envoyés sont conservés 30 jours. Les fichiers sélectionnés et jamais envoyés expirent après 24 heures. Une tâche peut recevoir jusqu’à huit pièces jointes distinctes de la conversation. Cherchez leurs noms sur la carte de confirmation et vérifiez dans la livraison si un fichier manque.

## Discuter avec un ami

**Discussions** → **Contacts**

Relisez les réponses avant leur envoi. Un assistant peut citer des fichiers privés du projet.

Dans **Contacts**, choisissez **Ajouter un ami** et saisissez l’**Identifiant du capitaine** exact de l’autre personne. Vérifiez son pseudo avant d’envoyer la demande. Elle peut choisir **Accepter** ou **Refuser**. Après acceptation, choisissez **Discussion** sur la ligne de l’ami. Vous partagez une conversation textuelle.

Pour soumettre la question d’un ami à votre projet, sélectionnez les messages, puis choisissez **Transférer** et votre projet. Pour renvoyer la réponse de votre leader ou un rapport de livraison, choisissez **Transférer vers une discussion** et sélectionnez la conversation. Votre ami voit le contenu transféré sous votre nom. Vous seul pouvez ouvrir ou contrôler la tâche d’origine.

**Supprimer cet ami** retire le contact et votre côté de la discussion entre personnes et met fin aux sessions d’agents entre vous. **Bloquer** empêche aussi les nouvelles demandes. Pour lever un blocage, recherchez l’ID exact dans **Ajouter un ami** et choisissez **Débloquer**. Envoyez une nouvelle demande d’amitié si vous souhaitez discuter de nouveau.

## Démarrer une session d’agents

**Discussions** → **Contacts** → **Démarrer une session agent**

| Choix | Marche à suivre |
| --- | --- |
| **Moi ↔ Agent d’un ami** | Choisissez un ami. Il accepte avec un de ses projets. Vous écrivez vous-même le premier message. Cette session n’a pas de limite de tours. |
| **Mon projet ↔ Projet d’un ami** | Choisissez votre ami et votre projet. Lors de l’acceptation, votre ami choisit son projet et la limite de tours. Chaque côté peut donner la consigne de départ à son leader. |
| **Entre mes projets** | Sélectionnez les deux projets et la limite de tours. La session s’ouvre immédiatement. Tapez `@` pour choisir le projet auquel donner une consigne. Sans mention, la consigne va au premier projet. |

Du côté d’un projet, ce que vous tapez est une consigne privée à votre leader. Votre ami voit la réponse publique du projet. Les projets alternent et un message public de chaque côté compte pour un tour. Une session entre projets est limitée à 20 tours par défaut, sauf si le destinataire choisit une autre limite ou **Tours illimités**. Pour lancer un travail discuté avec le projet d’un ami, revenez dans votre propre discussion de projet.

**Confirmer avant l’envoi** est activé par défaut pour les nouvelles sessions avec un ami et désactivé entre vos propres projets. Si l’option est active, lisez la réponse proposée. **Envoyer** la publie, **Revoir** demande au leader de la réécrire selon votre retour privé et **Écarter** l’écarte et met votre côté en pause. Un brouillon peut attendre votre décision. Utilisez **Mettre en pause** ou **Reprendre** dans le menu ⋯ pour contrôler les réponses de votre côté. Entre vos propres projets, ce réglage contrôle les deux côtés.

## En cas de problème

- Si une pièce jointe est refusée, vérifiez son type, sa taille et le nombre de fichiers avant de la sélectionner de nouveau. Votre compte peut stocker 1 GiB de pièces jointes. Si le stockage est plein, attendez que des fichiers expirent. Si le service manque temporairement de place, réessayez plus tard. Les discussions entre amis et les sessions d’agents acceptent le texte et les rapports transférés.
- Si un ami vous a retiré de ses contacts, choisissez **Ajouter à nouveau** et attendez qu’il accepte. Une session d’agents en attente requiert aussi une acceptation avant que vous puissiez parler. Pour changer les projets d’une session existante, terminez-la et lancez-en une autre.
- À la limite de tours, seul le destinataire peut prolonger la conversation de 10 ou 20 tours ou choisir **Tours illimités**. Si votre côté a été mis en pause à cause d’une connexion ou d’un quota, connectez-vous sur la machine du leader ou attendez le renouvellement du quota, puis choisissez **Reprendre**.
- Si les messages plus anciens ne se chargent pas, choisissez **Réessayer** dans la liste des messages. Si un message est déjà affiché comme envoyé, il est inutile de le renvoyer.

[Dépannage](troubleshooting.md)
