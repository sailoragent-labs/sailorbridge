[← SailorBridge](README.md)

# Flux et événements planifiés

Vous faites la même vérification chaque vendredi ? Cherchez d’abord un flux adapté dans le projet, puis programmez le message qui le lance.

**Détails** → **Personnaliser le projet** → **Flux du projet**

Un flux donne à votre projet une méthode réutilisable pour accomplir une tâche. Il a un nom que vous pouvez taper dans la discussion, ainsi que des étapes et des options enregistrées pour ce projet. Un événement planifié envoie un message à la discussion de projet à l’heure de votre choix. Le message peut poser une question au leader ou lancer un flux.

## Trouver et lancer un flux

Tapez `/` pour voir les raccourcis activés comme `/agent` et `/write-review`. Choisissez **Toutes les commandes** ou continuez à taper le nom.

Quand vous envoyez une commande de flux en arrière-plan, le **Leader** s’appuie normalement sur la conversation pour rédiger la consigne et mettre la tâche en file. Si **Démarrer directement** est activé pour ce flux, votre texte sert de consigne et la tâche entre immédiatement en file. Cette option est désactivée par défaut pour les flux intégrés en arrière-plan. Quand le leader propose une tâche de lui-même, choisissez **Oui, Fais-le** pour la lancer.

| Flux intégré | Quand l’utiliser et résultat obtenu |
| --- | --- |
| `/ask` | Précisez une décision. Répondez à une question à la fois pour obtenir un récapitulatif des exigences. |
| `/plan` | Planifiez un travail en plusieurs tâches. Lisez le plan et le lot proposé, puis choisissez **Tout mettre en attente**, **Modifier le plan** ou **Pas maintenant**. Le plan est lui-même une tâche que vous pouvez suivre. |
| `/agent` | Confiez un travail répétitif ou long à un exécutant. Un exécutant l’exécute et transmet le résultat sans tour de revue. |
| `/write-review` | Confiez une mise en œuvre au projet et indiquez comment la vérifier. Un rédacteur fait le travail, les vérifications s’exécutent et le rédacteur et le relecteur examinent le résultat. |
| `/write-flow` et `/edit-flow` | Décrivez une tâche reproductible pour créer un flux ou expliquez comment modifier un flux existant. Le résultat est enregistré pour votre projet. |

## Rédiger et relire

Pour une relecture indépendante, ouvrez **Rédiger et relire** dans la discussion. Choisissez qui rédige et qui relit, par exemple une autre fenêtre ou une autre famille de modèles compatible. Enregistrez si nécessaire. Ces rôles valent pour tout le projet, même sur plusieurs ordinateurs.

Vérifiez la destination et touchez **Préparer la demande**. Relisez la demande avant l’envoi, qui peut autoriser l’exécution immédiatement.

[Rédiger et relire](roles-and-rules.md)

## Écrire ou modifier un flux de projet

1. `/write-flow Liste seulement les fichiers Markdown modifiés.`
2. Si le rédacteur a besoin d’une décision, répondez à sa question dans la discussion. Une fois le flux écrit et vérifié, la discussion affiche le nom sous lequel il a été enregistré. Choisissez **Voir le flux** pour lire sa description, ses étapes et ses options. Son nom est maintenant disponible dans le menu **Toutes les commandes**.
3. Pour modifier le flux, choisissez **Modifier dans le chat** ou envoyez `/edit-flow <name> <change>`. Indiquez ce qui doit changer et ce qui doit rester. Modifier un flux personnalisé remplace la version du projet. Modifier un flux intégré crée un flux personnalisé sous un autre nom. Consultez la livraison pour connaître les valeurs effectives des options et les éventuelles règles d’étape supprimées.

Vous pouvez aussi modifier les options d’un flux sur sa page de détails. S’il suit des consignes enregistrées, vous pouvez les y modifier pour la prochaine exécution. Désactivez **Activé** pour retirer le flux du menu du projet pour les nouvelles exécutions. Les tâches en file et en cours peuvent se terminer. Les deux commandes d’écriture de flux restent disponibles.

## Planifier un message

1. **Détails** → **Personnaliser le projet** → **Événements planifiés** → **+**

   > Résume les tâches en attente.

2. Sélectionnez **Fréquence**. Choisissez **Une fois** pour une date et une heure locales futures, **Chaque jour** pour une heure chaque jour ou **Jours ouvrés** pour le lundi au vendredi. Avec **Toutes les quelques minutes**, réglez **Intervalle (minutes)** de 5 à 720. Utilisez **De** et **À** pour limiter l’exécution à une partie de la journée.
3. Vérifiez **Fuseau horaire**, réglé au départ sur celui de votre navigateur, puis enregistrez. La liste affiche la première ligne du message et la prochaine heure d’exécution. Créer l’événement autorise le message. À l’heure prévue, il apparaît dans la discussion sous votre nom, avec la mention **Planifié**. Chaque déclenchement utilise un tour complet du leader.

Les heures suivent le fuseau horaire choisi. Si un changement d’heure fait sauter une heure planifiée, l’événement utilise la prochaine heure valide. Si l’horloge répète cette heure, il utilise la première occurrence. Un événement à intervalle avec une plage horaire ignore les occurrences hors de cette plage.

Ouvrez l’événement pour modifier son message ou son horaire. L’enregistrement recalcule la prochaine exécution. Désactivez l’événement pour arrêter les futurs messages, puis réactivez-le quand vous voulez qu’il reprenne. Il reprend à partir de cette réactivation. Après une interruption du service de planification, seule la dernière occurrence manquée est envoyée. Cherchez un événement par son texte ou son numéro exact, par exemple `#6`. Utilisez **Terminé** pour retrouver un événement ponctuel terminé.

## En cas de problème

- Un projet peut avoir 30 flux personnalisés. À la limite, supprimez un flux personnalisé devenu inutile avant d’en créer un autre. Si le nom est déjà utilisé, modifiez ce flux ou choisissez un nouveau nom. Si la modification indique qu’une règle d’étape supprimée est trop longue pour la livraison, raccourcissez ou déplacez la règle sur la page du flux et réessayez.
- Un projet peut avoir jusqu’à 20 événements planifiés. À la limite, supprimez-en un avant d’en ajouter un autre. Si un événement ponctuel a déjà été exécuté, créez-en un nouveau pour le répéter. Utilisez une heure future et un intervalle dans la plage indiquée.
- Si un message planifié désigne un flux manquant ou désactivé ou un élément numéroté introuvable, cette occurrence est passée. Corrigez le message ou activez le flux avant la prochaine occurrence. Si un flux interactif planifié signale qu’un autre est déjà en cours, il attend un déclenchement ultérieur.
