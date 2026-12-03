[Українська](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/Runtime-Helpers-EnhancedMap) · [English](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/EN-Runtime-Helpers-EnhancedMap) · [Deutsch](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/DE-Runtime-Helpers-EnhancedMap) · [Français](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/FR-Runtime-Helpers-EnhancedMap) · [Italiano](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/IT-Runtime-Helpers-EnhancedMap) · [Español](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/ES-Runtime-Helpers-EnhancedMap) · [繁體中文](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/ZH-TW-Runtime-Helpers-EnhancedMap) · [日本語](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/JA-Runtime-Helpers-EnhancedMap) · [한국어](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/KO-Runtime-Helpers-EnhancedMap) · [Русский](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/RU-Runtime-Helpers-EnhancedMap)

# Manager and EnhancedMap internal routines

These routines run inside Manager, Full Client and the local map service. Use public UO commands in .csx scripts. When debugging, check the action, arguments and result at each level of the call chain.

In the offline manual, open `Runtime-Call-Flow.md` for the call chain and `Settings-Enhanced-Map.md` for map settings.

[How to read the call chain](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/EN-Runtime-Call-Flow)

<a id="map-profile-save"></a>

## `MapRelayProfileStore.SaveAsync`

**Purpose.** Saves EnhancedMap profiles, the character’s selection and an edited password in one settings write.

**Arguments.** `owner` identifies the character profile, `expectedRevision` is the open settings revision, `profiles` is the list, `selected` is the chosen profile, `editedPassword` is the new password or `null`, and `token` controls cancellation.

**Result.** `Task<MapRelayProfilesSnapshot>` returns the new revision, selection and profiles without the password. Invalid input, a stale revision or cancellation before the write preserves access to the prior profile and password.

**Internal calls.** `Validate` and `EnhancedMapRelayProtocol.Login` validate input. `LockAsync` and `Read` check the revision. The vault stages the new password, `CommitAsync` replaces the file and `DeleteUnneededCredential` removes the prior password after the write.

<a id="map-request"></a>

## `ManagerForm.HandleMapRelayAsync`

**Purpose.** Accepts an action from the EnhancedMap panel and routes it to the character session or the local service.

**Arguments.** `payload` contains the action and its fields, `requestedBy` identifies the Manager window, and `focusTimestamp` records when it received focus.

**Result.** A state request returns the profiles revision and map state. When `knownProfilesRevision` matches, the profiles list can be `null` and the panel reuses its current list.

**Internal calls.** `RelayProfiles.LoadForDisplay` reads profiles for display. `SaveAsync` saves edits. `SendRelayAsync` or `OfflineRelay(owner).Handle` sends the action, and `AssembleRelayAsync` assembles the reply pages.

<a id="map-state"></a>

## `MapRelaySession.Observe`

**Purpose.** Freezes map state so its pages can be read in sequence.

**Arguments.** `request` contains an optional `ObservationId` and separate offsets for participants, labels, messages and alerts. The first page starts at offsets of 0.

**Result.** `SessionMapRelayReply` returns the page, observation ID and total counts. Later requests reuse that ID to read the same snapshot.

**Internal calls.** `sharedProxy.Snapshot` or `BrokerSnapshot` supplies the source state. `Skip` and `Take` select the four page sections from their offsets.

<a id="map-broker"></a>

## `SharedMapRelayBroker.RunAsync`

**Purpose.** Maintains the shared EnhancedMap connection for local Manager and Full Client peers.

**Arguments.** `pipeName` names the local pipe, `stopping` cancels the service, `idleTimeout` controls the wait without peers, and `vaultFactory` supplies a credential vault.

**Result.** The `Task` completes when the service stops. The first reply on a new pipe carries full state. A peer with `AcceptUnchangedState` can receive `State = null` for a later request without a command when its previous state still matches.

**Internal calls.** `ReadAsync<Request>` reads the request, `MapRelaySession.Handle` dispatches a command, `BrokerSnapshot` captures the state, and `WriteAsync<Response>` sends the reply.

<a id="map-frame"></a>

## `MapRelayReplyBudget.Fit`

**Purpose.** Fits an EnhancedMap page into the IPC size limit while keeping its continuation positions.

**Arguments.** `reply` contains EnhancedMap state and, for paged reads, `MapRelayPage`.

**Result.** Returns a `SessionReply` whose encoded payload fits within 512 KiB. It shrinks sections when needed. If the minimum page is still too large, it throws `InvalidDataException` and offsets stay in place.

**Internal calls.** `SessionProtocol.PrepareMapReply` serializes and checks the size. `MeasureFrameSize` helps choose the section to shrink. `WriteFrameAsync` can reuse the prepared bytes for a direct reply or transport envelope.
