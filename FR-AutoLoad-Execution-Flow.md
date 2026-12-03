# Démarrage d’AutoLoad et des scripts C# ordinaires

Manager et Full Client exécutent les scripts C# dans la session du personnage concerné. Ces méthodes internes assurent la sélection AutoLoad, la préparation du fichier et le traitement des commandes. L’acceptation autorise le début du traitement. Le résultat arrive à sa fin.

| Méthode interne | Rôle | Entrées | Résultat | Appels |
| --- | --- | --- | --- | --- |
| `CaptureAutoloadControls` | Rassemble l’état des commandes AutoLoad. | Profil du personnage et action AutoLoad en cours. | Liste des fichiers, chemin sélectionné, état, message et numéro d’action. | `GetAutoloadFileNames`, `SelectKnownAutoloadFileName` |
| `TrySetSelectedAutoloadFile` | Sélectionne un fichier AutoLoad existant et enregistre la modification du profil. | Nom du fichier et autorisation d’utiliser le choix par défaut. | Vrai si le choix est accepté, même si le fichier était déjà sélectionné. | `OnSelectedAutoloadSelectionChanged`, `ProfileManager.SaveCurrentProfile` |
| `RequestSelectedAutoloadAction` | Demande un chargement, un rechargement ou un déchargement. | Action, indicateur de démarrage et rappel de fin facultatif. | Acceptation de la demande. Le rappel reçoit le résultat et le message. | `RequestIdeFileRemoval`, `ReadSelectedAutoloadForAction` |
| `ReadSavedLaunchSourceAsync` | Lit le code enregistré ou réutilise le texte d’une version vérifiée. | Chemin complet et jeton d’annulation. | Texte source et marque de version si le système de fichiers la fournit. | `FileContentHash.CaptureStamp` |
| `GetLaunchProcedures` | Repère les procédures, vérifie les dépendances et prépare le lancement. | Code source, chemins, données de session et nom facultatif de procédure. | Procédures trouvées et, si possible, état de lancement réutilisable. | `CSharpLaunchCatalogue.DependenciesAreCurrent`, `CSharpScriptEngine.PrepareSubmissionLaunchAsync`, `DiscoverProcedures` |
| `ReloadFileCore` | Actualise les procédures d’un script ordinaire après lecture ou édition. | Chemin, texte facultatif de l’éditeur et numéro de demande. | Procédures actualisées ou erreur de lecture. | `ReadSavedLaunchSourceAsync`, `GetLaunchProcedures`, `QueueLaunchPreparation` |
| `RunChatCommandCore` | Analyse une commande de chat. `UO.Method(...)` évite la recherche dans le fichier AutoLoad sélectionné. | Texte de commande et demande de lancement facultative. | Indique si la commande a été acceptée ou traitée. | `ParseChatCommand`, `ExecuteInlineScriptCommand`, `QueueSelectedAutoloadCommand` |
| `BeginSelectedAutoloadPreparation` | Lie la préparation à la sélection AutoLoad courante. | Numéro d’action, jeton de session et jeton parent facultatif. | Source d’annulation reliée aux jetons transmis. | `CancellationTokenSource.CreateLinkedTokenSource` |

Le fichier est relu si son identité ou sa date de modification change. Les dépendances sont vérifiées séparément. Changer la sélection AutoLoad annule la préparation devenue inutile. Un script en cours conserve son code. Un déchargement ou un rechargement explicite arrête les procédures du fichier sélectionné.

[Règles de lancement AutoLoad](FR-AutoLoad-and-Macros#autoload-launch-rules) · [Exécution des commandes du moteur](FR-Runtime-Call-Flow)
