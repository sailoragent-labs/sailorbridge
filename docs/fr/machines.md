[English](../machines.md) · [简体中文](../zh-CN/machines.md) · [日本語](../ja/machines.md) · [한국어](../ko/machines.md) · [Deutsch](../de/machines.md) · [Français](machines.md) · [Español](../es/machines.md) · [Português (BR)](../pt-BR/machines.md) · [Bahasa Indonesia](../id/machines.md) · [हिन्दी](../hi/machines.md)

[← SailorBridge](README.md)

# Machines

Sur le point de partir ? Ouvrez **Machines** sur votre téléphone et vérifiez que l’ordinateur de votre assistant indique **En ligne**.

[Première réponse](AGENTS.md)

Gardez l’ordinateur éveillé et connecté, avec `sail` en marche.

## Installer et associer une machine

Git · `git --version`

1. Utilisez un Mac ou un ordinateur Linux que vous contrôlez, avec Git installé. À l’[inscription](https://app.sailorbridge.com/register?utm_source=github&utm_campaign=multi-machine-guide), choisissez un identifiant numérique de capitaine gratuit et disponible. Connectez-vous aussi sur le téléphone avant de partir.
2. Ouvrez la [page d’association](https://app.sailorbridge.com/hosts/pairing) sur l’ordinateur. Copiez la commande d’installation dans son terminal et lancez-la. Saisissez sur la page les huit caractères affichés et choisissez **Associer**.
3. Vérifiez le nom et le système, puis lisez l’avertissement. Les assistants peuvent modifier les fichiers avec les droits de l’utilisateur qui lance `sail`. Si tout vous convient, choisissez **Approuver la machine**. Attendez que le client se connecte et vérifiez l’état **En ligne** sous **Machines**.

[Guide d’isolation](https://www.sailorbridge.com/isolation.html)

## Vérifier une connexion ou associer d’autres machines

Ouvrez une machine dans **Machines** pour voir son nom, sa plateforme et les champs **Dernière connexion**, **Associée le** et **Version du client**. Vous pouvez modifier son nom pour mieux distinguer les machines. Sur la machine même, exécutez `sail host status` pour vérifier l’association, la connexion et l’état du service, et trouver le journal local.

[Deuxième ordinateur](teams.md)

## Mettre à jour ou réparer une installation

Les mises à jour automatiques sont activées par défaut. Après avoir vérifié une mise à jour, le service redémarre et reprend le travail local. Les étapes terminées sont conservées. Une étape locale interrompue peut être relancée. Pour une mise à jour manuelle, exécutez `sail upgrade` sur la machine. La commande indique si elle a installé une mise à jour, si la version était déjà à jour ou si une erreur s’est produite. Vérifiez la version installée avec `sail --version`.

Pour rétablir le service, exécutez `sail login`. À la même adresse, la commande réinstalle le service et le redémarre avec ses identifiants existants. Si ceux-ci sont refusés et que la machine est encore enregistrée, elle lance une association de réparation. Le navigateur affiche **Associer à nouveau une machine existante** et identifie la machine à remplacer. Vérifiez les détails et approuvez le nouveau code. La machine garde ses projets. Pour la récupération du mot de passe, la date d’association repart de la réception des nouveaux identifiants.

## Retirer une machine ou désinstaller SailorBridge

Pour cesser d’utiliser une machine sur votre compte, ouvrez le menu de sa ligne dans **Machines**, choisissez **Supprimer** et confirmez. Ses identifiants sont révoqués. Elle quitte ses projets et cesse de travailler à la réception de l’avis, immédiatement si elle est connectée ou à sa prochaine connexion. Ses copies de travail locales sont conservées. Pour l’utiliser de nouveau, exécutez-y `sail login`, approuvez la nouvelle association et ajoutez-la aux projets qui en ont besoin.

Pour retirer l’installation de l’ordinateur, sauvegardez d’abord les travaux dont vous avez besoin dans ses copies de travail SailorBridge. Exécutez `sail uninstall` sur cette machine. La commande arrête le service et supprime `sail`, la définition du service, l’entrée ajoutée au chemin du shell par l’installateur et tout le répertoire `~/.sailorbridge/`. Cela comprend les identifiants, les enregistrements de comptes, les journaux, l’historique local des discussions, les copies de travail et la copie de sauvegarde de `sail`. Vos répertoires de projets et de connexion aux moteurs sont conservés. Pour réinstaller, utilisez la commande de **Associer une nouvelle machine**.

## En cas de problème

- Si le code expire, exécutez `sail login` pour en obtenir un nouveau. Si la page affiche une autre machine, vérifiez le code d’appariement dans le terminal de la machine voulue, puis saisissez-le de nouveau. Après l’approbation, vous pouvez choisir **Annuler l'association** tant que la machine n’a pas récupéré ses identifiants. Si l’approbation a abouti mais que la machine ne s’est pas connectée après 10 minutes, exécutez `sail host status`, puis `sail login` pour la reconnecter.
- Si une machine se déconnecte de façon inattendue, vérifiez le réseau et le service avec `sail host status`. Le délai par défaut pour passer hors ligne est de 90 secondes. La notification ne s’affiche qu’après 10 minutes hors ligne et disparaît au retour de la machine.
- Si une mise à jour échoue, ouvrez la machine pour lire la raison et exécutez la commande de réparation affichée avec le compte utilisateur qui a installé `sail`. Si la sauvegarde locale est inutilisable, utilisez la commande d’installation de la page d’association.
- Si la machine signale un changement d’identité du serveur, elle refuse la connexion. Exécutez `sail host status --trust` sur la machine pour examiner l’empreinte enregistrée. Si le changement était prévu, exécutez `sail login`, vérifiez la nouvelle empreinte dans le terminal et approuvez une nouvelle association.
- Si `sail login` affiche `origin_mismatch`, suivez la procédure de désinstallation ci-dessus avant de changer d’adresse. Copiez ensuite la commande d’installation de la page **Machines** de l’application voulue. Des identifiants locaux d’association illisibles exigent aussi une désinstallation suivie d’une nouvelle association.
- Si `sail uninstall` indique que le service n’a pas pu confirmer le retrait, les fichiers locaux ont été supprimés. Ouvrez **Machines** et retirez-y l’entrée.
