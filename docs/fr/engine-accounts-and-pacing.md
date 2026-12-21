[← SailorBridge](README.md)

# Quota et comptes

Vous souhaitez garder une partie de votre forfait pour ce soir ? Ouvrez **Discussions** → **Quota** pour comparer vos comptes.

Vérifiez le compte, l’ordinateur, les quotas à court terme et à la semaine, l’heure du relevé et celle du renouvellement. Un compte activé peut avoir épuisé son quota.

Seuls les comptes compatibles sans interface graphique peuvent afficher le quota restant, la prochaine réinitialisation et le **Seuil de réserve**. Fixez une réserve sur le compte que vous utiliserez. Les quotas ne se cumulent pas et ne se transfèrent pas.

Une fenêtre tmux enregistrée conserve l’outil et la connexion du volet actif. SailorBridge n’y choisit pas de modèle et n’en vérifie pas le quota. Consultez la consommation dans l’outil.

## Trouver ou ajouter un compte

Assistant absent ? Connectez-vous sur cet ordinateur et vérifiez les comptes avec `sail account list`. Pour OpenCode, lancez-le dans tmux et actualisez la liste des fenêtres.

- Claude Code — `claude --version` · `claude auth login`
- Codex — `codex --version` · `codex login`
- Antigravity CLI (AGY) — `agy login`

Pour ajouter une autre connexion, connectez-vous au moteur dans un répertoire de compte distinct. Exécutez `sail account add <name> <directory>` avec ce répertoire et un nom de 1 à 64 caractères, unique sur la machine, sans espaces ni barres obliques. Par exemple, si votre deuxième connexion se trouve à cet emplacement, exécutez `sail account add work "$HOME/codex-work"`. Le prochain relevé de quota la détectera sans redémarrage.

## Utiliser un point de terminaison compatible avec Claude

Pour un fournisseur comme DeepSeek ou GLM, configurez un répertoire de compte Claude Code distinct sur votre machine. Dans son fichier `settings.json`, définissez l’URL de base du fournisseur dans `env.ANTHROPIC_BASE_URL` et son identifiant dans `env.ANTHROPIC_API_KEY` ou `env.ANTHROPIC_AUTH_TOKEN`. Dans le même objet, définissez `ANTHROPIC_MODEL` dans `env` avec le nom du modèle du fournisseur. Vous pouvez définir des correspondances distinctes pour les familles Opus, Sonnet et Haiku avec `ANTHROPIC_DEFAULT_OPUS_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL` et `ANTHROPIC_DEFAULT_HAIKU_MODEL`.

Exécutez-y `sail account add <name> <directory>` avec le nom et le chemin choisis. Le compte passe par Claude Code. Ouvrez **Modèles disponibles** pour voir les noms de modèles lus dans le répertoire. Les modèles du point de terminaison utilisent ces correspondances et n’ont pas de réglage d’effort. Les détails de la tâche indiquent le modèle effectivement utilisé.

## Configurer un compte GLM, DeepSeek ou Kimi à partir d’un modèle

`sail account create` écrit un fichier local de paramètres Claude Code contenant le point de terminaison du fournisseur, les modèles proposés pour les niveaux élevé, intermédiaire et bas, et une valeur fictive à remplacer par la clé. La commande ne demande, ne lit ni n’envoie votre clé, et n’enregistre pas le compte.

Pour configurer GLM, exécutez la commande suivante sur la machine où vous voulez utiliser le compte.

```sh
sail account create glm
```

Ouvrez le fichier dans un éditeur de texte tel que `nano`.

```sh
nano ~/.sailorbridge/account-templates/glm/settings.json
```

Remplacez `REPLACE_WITH_YOUR_API_KEY` par votre propre clé GLM, gardez les guillemets et enregistrez le fichier. Enregistrez le répertoire sous le nom de votre choix. Cet exemple utilise `glm`. Le nom doit être unique sur cette machine et compter de 1 à 64 caractères, sans caractères d’espacement ni `/`.

```sh
sail account add glm ~/.sailorbridge/account-templates/glm
sail account list
```

Pour DeepSeek ou Kimi, commencez par la commande de votre fournisseur. Ouvrez le fichier `settings.json` au chemin affiché et remplacez la valeur fictive par la clé de votre fournisseur. Utilisez la commande `sail account add` affichée avec le nom de votre choix, puis vérifiez `sail account list`.

| Commande de génération du modèle | Point de terminaison dans le fichier | Modèles proposés à l’écran |
| --- | --- | --- |
| `sail account create deepseek` | `https://api.deepseek.com/anthropic` | Le niveau élevé utilise `deepseek-v4-pro`. Les niveaux intermédiaire et bas partagent `deepseek-flash`. |
| `sail account create kimi` | `https://api.kimi.com/coding/` | Utilisez une clé Kimi Coding Plan. Les trois niveaux utilisent `k3.1-pro[1m]`. |

MiniMax exige `--region international` ou `--region china`. GLM, DeepSeek et Kimi refusent `--region`.

## Consulter le quota et en garder une partie pour vous

Ouvrez le compte dans **Comptes**. Consultez ensemble **Quota**, **Réinitialisation** et **Relevé**. Un relevé d’abonnement peut afficher une fenêtre de cinq heures, une fenêtre hebdomadaire ou une allocation hebdomadaire pour un modèle précis. Codex indique son quota hebdomadaire standard. Lire le quota ne consomme aucun jeton de modèle. Si un nouveau relevé échoue, un relevé réussi datant d’au plus une heure peut encore s’afficher, marqué comme ancien. Si le relevé manque, une raison est indiquée et le compte peut tout de même rester admissible au travail.

- **Utilisable** contrôle les nouvelles affectations à ce compte dans tous vos projets. Si vous désactivez l’option, le travail déjà lancé peut se terminer.
- **Seuil de réserve** réserve un pourcentage à votre propre usage. Réglez-le de 0 % à 100 % par pas de 5. S’il reste au plus ce pourcentage dans une fenêtre de plus d’un jour, les exécutants et le **Leader** cessent d’utiliser ce compte. Les fenêtres courtes utilisent la totalité de leur allocation.
- Pour un compte suivi par dépense, réglez **Plafond mensuel** sur le maximum que cette machine peut dépenser au cours d’un mois calendaire. Cela s’applique par exemple à DeepSeek. GLM fournit son propre relevé de quota. Une fois le plafond atteint, les nouveaux travaux attendent jusqu’à minuit UTC le premier jour du mois suivant, sauf si vous relevez le plafond. Une étape déjà en cours peut se terminer au-delà du plafond. Si vous enregistrez le même compte sur plusieurs machines, chacune mesure ses propres dépenses. Si **Coût indisponible** apparaît, vous voyez le nombre de jetons et le plafond ne peut pas s’appliquer.
- Les **Crédits de réinitialisation** apparaissent quand Claude ou Codex en signale. Ouvrez un crédit, vérifiez ce qu’il réinitialise et quand il expire, puis choisissez **Utiliser** et confirmez. **Utiliser un crédit** dans la liste des comptes utilise le crédit admissible qui expire en premier. La machine qui détient le compte exécute la réinitialisation. Vérifiez le résultat avant d’utiliser un autre crédit.

## Rôles du projet

**Détails** → **Personnaliser le projet** → **Rôles du projet**

Le **Leader** reçoit les messages ordinaires. Touchez ce bouton près du champ de saisie pour changer de compte ou de fenêtre. La discussion fonctionne sans attribuer de rôles.

[Rédiger et relire](roles-and-rules.md)

## Régler la cadence des nouveaux travaux

**Moi** → **Mode de Cadence**

**Selon le Quota** — Attend quand un compte atteint son seuil de cadence.

Choisissez **Sans Limite** pour permettre à tous vos projets de prendre de nouvelles tâches sans attendre à cause de ce seuil de cadence. Les réserves des comptes et les fenêtres épuisées continuent de s’appliquer. Si un compte est sélectionné pour le **Leader** dans l’un de vos projets et qu’il reste moins de 10 % dans une fenêtre couvrant tout le compte, les exécutants le réservent à la discussion. Vous pouvez revenir à **Selon le Quota** sur la même page.

## En cas de problème

- Si le fichier modèle existe déjà, la commande refuse de le remplacer et affiche son chemin. Modifiez ce fichier et enregistrez son répertoire.
- Si la commande refuse un répertoire, vérifiez le chemin affiché. Le répertoire doit appartenir à votre utilisateur et avoir le mode `0700` afin que vous seul puissiez y accéder. Corrigez le propriétaire et les droits, puis relancez la commande de création.
- `sail uninstall` supprime `~/.sailorbridge/`, dont ces fichiers de paramètres. Conservez donc une copie de votre clé ailleurs.
- Si l’enregistrement échoue, suivez la commande de connexion affichée par le terminal pour le répertoire fourni. Celui-ci doit désigner un seul moteur. Utilisez `sail account list` pour vérifier le nom. Pour retirer un enregistrement ou ignorer une connexion par défaut, exécutez `sail account remove <name>`. Les identifiants locaux sont conservés. Pour reconnaître de nouveau une connexion par défaut, exécutez `sail account restore claude` ou `sail account restore codex`, ou ouvrez **Connexions ignorées** sur la machine et choisissez **Restaurer**.
- Pour **Session expirée**, reconnectez-vous sur la machine indiquée. Pour **Session à renouveler**, la machine tente de renouveler la connexion. Pour **Réseau indisponible**, vérifiez la connexion de la machine. Si le fournisseur limite les requêtes ou est indisponible, une nouvelle tentative est faite après un délai. Si le compte indique **Modèles Pas Encore Lus** dans le sélecteur de modèles, attendez un relevé ou choisissez un compte avec un modèle détecté.
- Ouvrez **Liste des tâches** et lisez **Pourquoi elle ne tourne pas**. Une attente liée à la cadence indique une estimation. Vous pouvez attendre ou confirmer **Passer Sans Limite** pour tous les projets. Une tâche dont les comptes utilisables sont à court de quota attend sur la même machine et vérifie à nouveau à l’heure affichée. Elle reprend automatiquement une fois le compte reconnecté ou le quota rétabli.
