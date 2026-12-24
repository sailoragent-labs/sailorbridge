# Recevoir une première réponse sur le téléphone

Avant de partir, vérifiez que votre téléphone joint le bon projet. Un seul ordinateur suffit. Vous pouvez discuter sans configurer de rôles ni de flux.

[SailorBridge](README.md) · [Installer sur le téléphone](install-the-app.md) · [En cas de blocage](troubleshooting.md)

[English](../../AGENTS.md) · [简体中文](../zh-CN/AGENTS.md) · [日本語](../ja/AGENTS.md) · [한국어](../ko/AGENTS.md) · [Deutsch](../de/AGENTS.md) · [Français](AGENTS.md) · [Español](../es/AGENTS.md) · [Português (BR)](../pt-BR/AGENTS.md) · [Bahasa Indonesia](../id/AGENTS.md) · [हिन्दी](../hi/AGENTS.md)

## Connecter une machine

1. Utilisez un Mac ou un ordinateur Linux que vous contrôlez, avec Git installé. À l’[inscription](https://app.sailorbridge.com/register?utm_source=github&utm_campaign=phone-control-guide), choisissez un identifiant numérique de capitaine gratuit et disponible. Connectez-vous aussi sur le téléphone avant de partir.
2. Ouvrez la [page d’association](https://app.sailorbridge.com/hosts/pairing) sur l’ordinateur. Copiez la commande d’installation dans son terminal et lancez-la. Saisissez sur la page les huit caractères affichés et choisissez **Associer**.
3. Vérifiez le nom et le système, puis lisez l’avertissement. Les assistants peuvent modifier les fichiers avec les droits de l’utilisateur qui lance `sail`. Si tout vous convient, choisissez **Approuver la machine**. Attendez que le client se connecte et vérifiez l’état **En ligne** sous **Machines**.

Gardez l’ordinateur éveillé et connecté, avec `sail` en marche.

## Démarrer un projet

Choisissez **Démarrer un projet**, puis l’une de ces deux possibilités sur cet ordinateur.

- Choisissez une fenêtre tmux dont le volet actif exécute Codex, Claude Code, Antigravity CLI, OpenCode ou GitHub Copilot CLI. SailorBridge reprend la session sans choisir de modèle ni vérifier le quota. Pour une nouvelle session, lancez `tmux new -s shop` dans le dossier du projet, ouvrez-y par exemple OpenCode et actualisez la liste.
  Vérifiez le volet actif et son dossier. Laissez tmux et l’assistant ouverts.
- Pour un accès direct, choisissez **Démarrer depuis un dossier** avec un compte Claude Code, Codex ou Antigravity CLI (AGY) déjà connecté sur cet ordinateur. Choisissez un dossier récent ou saisissez le chemin complet indiqué par `pwd` dans ce dossier.

## Première réponse

Vérifiez le nom du projet et touchez **Démarrer la discussion**. Sur le téléphone, ouvrez le projet dans **Discussions** et envoyez un simple message.

> Sur quel ordinateur et dans quel dossier es-tu ? Ne change rien, s’il te plaît.

Comparez le nom reçu à celui affiché dans **Machines** et le chemin au résultat de `pwd` dans le dossier voulu. En cas d’écart, vérifiez le destinataire et le dossier avant de confier une tâche.

Si vous avez choisi une fenêtre tmux, la première réponse confirme la connexion. Si elle tarde, cherchez une demande d’autorisation dans **En direct**. N’autorisez que les opérations que vous comprenez.

## En cas de blocage

Code expiré ? Lancez `sail login`. Hors ligne ? Vérifiez la connexion sur l’ordinateur avec `sail host status`.

[Machines](machines.md) · [Discussions · tmux](chat.md) · [Dépannage](troubleshooting.md)
