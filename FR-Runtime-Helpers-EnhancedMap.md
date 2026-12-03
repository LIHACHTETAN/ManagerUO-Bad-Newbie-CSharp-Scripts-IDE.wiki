[Українська](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/Runtime-Helpers-EnhancedMap) · [English](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/EN-Runtime-Helpers-EnhancedMap) · [Deutsch](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/DE-Runtime-Helpers-EnhancedMap) · [Français](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/FR-Runtime-Helpers-EnhancedMap) · [Italiano](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/IT-Runtime-Helpers-EnhancedMap) · [Español](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/ES-Runtime-Helpers-EnhancedMap) · [繁體中文](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/ZH-TW-Runtime-Helpers-EnhancedMap) · [日本語](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/JA-Runtime-Helpers-EnhancedMap) · [한국어](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/KO-Runtime-Helpers-EnhancedMap) · [Русский](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/RU-Runtime-Helpers-EnhancedMap)

# Routines internes de Manager et d’EnhancedMap

Ces routines s’exécutent dans Manager, Full Client et le service local de cartographie. Dans les scripts .csx, utilisez les commandes UO publiques. Pour le débogage, vérifiez l’action, les arguments et le résultat à chaque niveau de la chaîne d’appels.

Dans le manuel hors ligne, consultez `Runtime-Call-Flow.md` pour la chaîne d’appels et `Settings-Enhanced-Map.md` pour les réglages de la carte.

[Lire la chaîne d’appels](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/FR-Runtime-Call-Flow)

<a id="map-profile-save"></a>

## `MapRelayProfileStore.SaveAsync`

**Rôle.** Enregistre les profils EnhancedMap, la sélection du personnage et le mot de passe modifié en une seule écriture des réglages.

**Arguments.** `owner` désigne le profil de personnage, `expectedRevision` la version ouverte des réglages, `profiles` la liste, `selected` le profil choisi, `editedPassword` le nouveau mot de passe ou `null` et `token` l’annulation.

**Résultat.** `Task<MapRelayProfilesSnapshot>` renvoie la nouvelle version, la sélection et les profils sans le mot de passe. Une donnée invalide, une version périmée ou une annulation avant l’écriture laisse l’ancien profil et son mot de passe accessibles.

**Appels internes.** `Validate` et `EnhancedMapRelayProtocol.Login` vérifient les données. `LockAsync` et `Read` contrôlent la version. Le coffre prépare le nouveau mot de passe, `CommitAsync` remplace le fichier et `DeleteUnneededCredential` retire l’ancien mot de passe après l’écriture.

<a id="map-request"></a>

## `ManagerForm.HandleMapRelayAsync`

**Rôle.** Reçoit une action du panneau EnhancedMap et l’achemine vers la session du personnage ou le service local.

**Arguments.** `payload` contient l’action et ses champs, `requestedBy` identifie la fenêtre Manager et `focusTimestamp` indique l’instant où elle a reçu le focus.

**Résultat.** Une demande d’état renvoie la version des profils et l’état de la carte. Si `knownProfilesRevision` correspond, la liste des profils peut être `null` et le panneau réutilise sa liste actuelle.

**Appels internes.** `RelayProfiles.LoadForDisplay` lit les profils pour l’affichage. `SaveAsync` enregistre les modifications. `SendRelayAsync` ou `OfflineRelay(owner).Handle` transmet l’action, puis `AssembleRelayAsync` assemble les pages de réponse.

<a id="map-state"></a>

## `MapRelaySession.Observe`

**Rôle.** Fige l’état de la carte pour permettre de lire ses pages à la suite.

**Arguments.** `request` contient un `ObservationId` facultatif et des positions distinctes pour les participants, repères, messages et alertes. Les positions commencent à 0 pour la première page.

**Résultat.** `SessionMapRelayReply` renvoie la page, l’identifiant d’observation et les totaux. Les requêtes suivantes reprennent cet identifiant pour lire le même état figé.

**Appels internes.** `sharedProxy.Snapshot` ou `BrokerSnapshot` fournit l’état de départ. `Skip` et `Take` sélectionnent les quatre portions de page à partir de leurs positions.

<a id="map-broker"></a>

## `SharedMapRelayBroker.RunAsync`

**Rôle.** Maintient la connexion EnhancedMap commune aux instances locales de Manager et de Full Client.

**Arguments.** `pipeName` nomme le canal local, `stopping` arrête le service, `idleTimeout` fixe le délai sans client et `vaultFactory` fournit le coffre d’identifiants.

**Résultat.** La `Task` se termine à l’arrêt du service. Le premier retour sur un nouveau canal contient tout l’état. Avec `AcceptUnchangedState`, une demande ultérieure sans commande peut recevoir `State = null` si l’état correspond au précédent pour ce canal.

**Appels internes.** `ReadAsync<Request>` lit la demande, `MapRelaySession.Handle` transmet la commande, `BrokerSnapshot` capture l’état et `WriteAsync<Response>` envoie la réponse.

<a id="map-frame"></a>

## `MapRelayReplyBudget.Fit`

**Rôle.** Ajuste une page EnhancedMap à la limite IPC et conserve les positions de reprise.

**Arguments.** `reply` contient l’état EnhancedMap et, pour une lecture paginée, `MapRelayPage`.

**Résultat.** Renvoie un `SessionReply` dont le contenu encodé tient dans 512 Kio. Les sections sont réduites si nécessaire. Si même la page minimale est trop grande, la routine lève `InvalidDataException` et les positions restent inchangées.

**Appels internes.** `SessionProtocol.PrepareMapReply` sérialise la réponse et vérifie sa taille. `MeasureFrameSize` aide à choisir la section à réduire. `WriteFrameAsync` peut réutiliser les octets préparés pour la réponse directe ou l’enveloppe de transport.
