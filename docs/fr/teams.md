[← SailorBridge](README.md)

# Projets

Le lien de connexion échoue seulement sous Linux ? Demandez à Codex sur Mac ce qui a changé, puis à Claude Code sur le serveur de vérifier ce cas dans la même discussion de projet. Aucune connexion SSH entre ordinateurs n’est nécessaire.

Ouvrez un projet existant dans **Discussions**. Pour en créer un autre, touchez **+** en haut de la liste.

[Première réponse](AGENTS.md)

Choisissez **Démarrer un projet**. Si OpenCode ou un autre outil en ligne de commande tourne dans tmux, sélectionnez sa fenêtre pour garder l’outil et son dossier.

Pour un accès direct, choisissez **Démarrer depuis un dossier** avec un compte Claude Code, Codex ou Antigravity CLI (AGY) déjà connecté sur cet ordinateur. Choisissez un dossier récent ou saisissez le chemin complet indiqué par `pwd` dans ce dossier.

## Deuxième ordinateur

Sur chaque ordinateur ajouté, sélectionnez le dossier local du projet. Les adresses Git d’un même dépôt peuvent varier d’un ordinateur à l’autre. Les identifiants restent sur chaque machine.

Dans la même discussion, ouvrez **Détails** → **Ajouter un ordinateur à ce projet**. Sélectionnez ou associez le second ordinateur. Choisissez sa fenêtre active, vérifiez son dossier et confirmez. Avec **Ajouter uniquement l’ordinateur**, vérifiez le chemin local.

La nouvelle fenêtre s’utilise d’abord manuellement avec `@`. Préparez les fichiers et les accès Git sur chaque ordinateur. Partager la discussion ne clone aucun dépôt et ne synchronise ni fichiers ni versions.

Demandez à chaque assistant le nom de l’ordinateur, le dossier, la branche et le commit. Vérifiez que les deux copies contiennent la modification avant de comparer les résultats. Gardez les deux ordinateurs éveillés et connectés avec `sail` en marche.

[Machines](machines.md)

## Destination

**Détails** → **Personnaliser le projet** → **Destination**

Le formulaire d’un nouveau projet présélectionne **Branche**. Vérifiez puis fusionnez vous-même la branche de chaque tâche. **Auto-fusion** tente de mettre à jour la branche principale distante. Vérifiez la branche ou le commit local dans le rapport.

Le réglage prend effet à la prochaine tâche prise en charge. Si l’envoi échoue, les changements restent sur cet ordinateur. Lisez le rapport avant de réessayer.

**Tâches** → **Rapport de livraison**

[Tâches](jobs.md) · [Rédiger et relire](roles-and-rules.md) · [Discussions · tmux](chat.md)

## Distribution

**Détails** → **Personnaliser le projet** → **Rôles du projet**

- Dans **Rôles du projet**, **Distribution** contrôle les nouvelles tâches. Choisissez **En pause** pour retenir les tâches en file pendant que les tâches actives se poursuivent. Choisissez **Normale** pour permettre aux machines de reprendre les tâches en file d’attente.

**Personnaliser les paramètres des tâches**

- **Tâches simultanées** est réglé par défaut sur **Illimité**, ce qui applique la limite de simultanéité du compte. Choisissez **Fixer un nombre** pour limiter les tâches actives de ce projet. Une limite abaissée prend effet au fur et à mesure que les tâches actives se terminent.
