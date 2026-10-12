[uk](Runtime-Helpers-0) · [ru](RU-Runtime-Helpers-0) · [en](EN-Runtime-Helpers-0) · [de](DE-Runtime-Helpers-0) · [fr](FR-Runtime-Helpers-0) · [it](IT-Runtime-Helpers-0) · [es](ES-Runtime-Helpers-0) · [zh-tw](ZH-TW-Runtime-Helpers-0) · [ja](JA-Runtime-Helpers-0) · [ko](KO-Runtime-Helpers-0)

# Hilfsfunktionen 0

Interner Implementierungscode; kein eigenständiges Skript.

<a id="helper-0594a655f2413d4d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:158`.

`public int Armor`

**Ergebnis:** `int`.

**Ergebnis:** `Invoke(() => CurrentPlayer?.PhysicalResistance ?? 0)`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer?.PhysicalResistance ?? 0)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer?.PhysicalResistance ?? 0)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Armor => Invoke(() => CurrentPlayer?.PhysicalResistance ?? 0);
```

<a id="helper-0c15188c1ae2b350"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetText`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `text`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1781`.

`public void BookSetText(string text)`

**Ergebnis:** `void`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ISessionBook book = GetOpenBook(); if (book == null) { Error("UO.BookSetText: no open book."); return; } if (!book.YokoTrySetText(text)) Error("UO.BookSetText: read-only book or text exceeds the book page/line limits."); })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ISessionBook book = GetOpenBook(); if (book == null) { Error("UO.BookSetText: no open book."); return; } if (!book.YokoTrySetText(text)) Error("UO.BookSetText: read-only book or text exceeds the book page/line limits."); })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetOpenBook`](DE-Runtime-Helpers-0#helper-04a957769c196b55): `GetOpenBook()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](DE-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.BookSetText: no open book.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](DE-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.BookSetText: read-only book or text exceeds the book page/line limits.")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void BookSetText(string text) => Invoke(() =>

        {

            ISessionBook book = GetOpenBook();

            if (book == null) { Error("UO.BookSetText: no open book."); return; }

            if (!book.YokoTrySetText(text))

                Error("UO.BookSetText: read-only book or text exceeds the book page/line limits.");

        });
```

<a id="helper-0b7b94537669ae8f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConnectClient`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:382`.

`public void ConnectClient()`

**Ergebnis:** `void`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.SessionControl is { } session) { session.RequestConnect(); return; } if (NetClient.Socket.IsConnected || NetClient.Socket.IsConnecting) return; LoginScene loginScene = Client.Game.GetScene<LoginScene>(); if (loginScene == null) { GameScene gameScene = Client.Game.GetScene<GameScene>(); if (gameScene != null) { // This API normally runs from YokoScripts.Update inside // GameScene.Update. Replacing the scene reentrantly would // clear the world underneath the remainder of that frame. gameScene.RequestReconnectPreservingYoko(); return; } loginScene = new LoginScene(_world); Client.Game.SetScene(loginScene); } string account = !string.IsNullOrEmpty(LoginScene.Account) ? LoginScene.Account : Settings.GlobalSettings.Username; string password = LoginScene.ResolveReconnectPassword(account); // UO.Connect means reconnect the current character, including the // remembered shard/character selection, even when global automatic // reconnect is disabled. loginScene.Reconnect = true; loginScene.Connect( account, password ); })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.SessionControl is { } session) { session.RequestConnect(); return; } if (NetClient.Socket.IsConnected || NetClient.Socket.IsConnecting) return; LoginScene loginScene = Client.Game.GetScene<LoginScene>(); if (loginScene == null) { GameScene gameScene = Client.Game.GetScene<GameScene>(); if (gameScene != null) { // This API normally runs from YokoScripts.Update inside // GameScene.Update. Replacing the scene reentrantly would // clear the world underneath the remainder of that frame. gameScene.RequestReconnectPreservingYoko(); return; } loginScene = new LoginScene(_world); Client.Game.SetScene(loginScene); } string account = !string.IsNullOrEmpty(LoginScene.Account) ? LoginScene.Account : Settings.GlobalSettings.Username; string password = LoginScene.ResolveReconnectPassword(account); // UO.Connect means reconnect the current character, including the // remembered shard/character selection, even when global automatic // reconnect is disabled. loginScene.Reconnect = true; loginScene.Connect( account, password ); })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Scenes.LoginScene.ResolveReconnectPassword`](DE-Runtime-Helpers-3#helper-3d478c40d0adc9f0): `LoginScene.ResolveReconnectPassword(account)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void ConnectClient() => Invoke(() =>

        {

            if (_world.SessionControl is { } session)

            {

                session.RequestConnect();

                return;

            }

            if (NetClient.Socket.IsConnected || NetClient.Socket.IsConnecting)

                return;



            LoginScene loginScene = Client.Game.GetScene<LoginScene>();



            if (loginScene == null)

            {

                GameScene gameScene = Client.Game.GetScene<GameScene>();

                if (gameScene != null)

                {

                    // This API normally runs from YokoScripts.Update inside

                    // GameScene.Update. Replacing the scene reentrantly would

                    // clear the world underneath the remainder of that frame.

                    gameScene.RequestReconnectPreservingYoko();

                    return;

                }



                loginScene = new LoginScene(_world);

                Client.Game.SetScene(loginScene);

            }



            string account = !string.IsNullOrEmpty(LoginScene.Account)

                ? LoginScene.Account

                : Settings.GlobalSettings.Username;

            string password = LoginScene.ResolveReconnectPassword(account);



            // UO.Connect means reconnect the current character, including the

            // remembered shard/character selection, even when global automatic

            // reconnect is disabled.

            loginScene.Reconnect = true;

            loginScene.Connect(

                account,

                password

            );

        });
```

<a id="helper-03791d9cd245078e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:182`.

`public string CurrentProfilePath`

**Ergebnis:** `string`.

**Ergebnis:** `ProfileManager.ProfilePath ?? string.Empty`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string CurrentProfilePath => ProfileManager.ProfilePath ?? string.Empty;
```

<a id="helper-000a66f823614c20"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DeleteJournal`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `text`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1931`.

`public void DeleteJournal(string text)`

**Ergebnis:** `void`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { string[] patterns = SplitPatterns(text); for (int i = JournalManager.Entries.Count - 1; i >= 0; --i) { if (Matches(JournalManager.Entries[i].Text, patterns)) { JournalManager.Entries.RemoveAt(i); } } _journalLine = Math.Min(_journalLine, JournalManager.Entries.Count); _journalMatchCount = 0; _lastJournalMatch = null; })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { string[] patterns = SplitPatterns(text); for (int i = JournalManager.Entries.Count - 1; i >= 0; --i) { if (Matches(JournalManager.Entries[i].Text, patterns)) { JournalManager.Entries.RemoveAt(i); } } _journalLine = Math.Min(_journalLine, JournalManager.Entries.Count); _journalMatchCount = 0; _lastJournalMatch = null; })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SplitPatterns`](DE-Runtime-Helpers-7#helper-754697a929f033e8): `SplitPatterns(text)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Matches`](DE-Runtime-Helpers-9#helper-9052005eeac1af12): `Matches(JournalManager.Entries[i].Text, patterns)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void DeleteJournal(string text) => Invoke(() =>

        {

            string[] patterns = SplitPatterns(text);

            for (int i = JournalManager.Entries.Count - 1; i >= 0; --i)

            {

                if (Matches(JournalManager.Entries[i].Text, patterns))

                {

                    JournalManager.Entries.RemoveAt(i);

                }

            }

            _journalLine = Math.Min(_journalLine, JournalManager.Entries.Count);

            _journalMatchCount = 0;

            _lastJournalMatch = null;

        });
```

<a id="helper-045e1b40d9b8d484"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `type`, `color`, `containerId`, `range`, `recursive`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2469`.

`public int FindType(int type, int color, int containerId, int range, bool recursive)`

**Ergebnis:** `int`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ResetFindResults(); IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList); int effectiveRange = ResolveFindRange(range); foreach (Item item in _world.Items.Values) { if (!MatchesFindIdentity(item, type, color, ignoredTypes) || !MatchesFindContainer(item, containerId, effectiveRange, recursive)) { continue; } RegisterFound(item); } // Mobiles (players, NPCs and monsters) live in World.Mobiles rather // than World.Items. The UO API treats a mobile as a ground/world object, // so include it whenever FindType searches the ground. if (IsGroundFindContainer(containerId)) { foreach (Mobile mobile in _world.Mobiles.Values) { if (!MatchesFindMobile(mobile, type, color, effectiveRange, ignoredTypes)) { continue; } RegisterFound(mobile); } } return _findItem; })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ResetFindResults(); IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList); int effectiveRange = ResolveFindRange(range); foreach (Item item in _world.Items.Values) { if (!MatchesFindIdentity(item, type, color, ignoredTypes) || !MatchesFindContainer(item, containerId, effectiveRange, recursive)) { continue; } RegisterFound(item); } // Mobiles (players, NPCs and monsters) live in World.Mobiles rather // than World.Items. The UO API treats a mobile as a ground/world object, // so include it whenever FindType searches the ground. if (IsGroundFindContainer(containerId)) { foreach (Mobile mobile in _world.Mobiles.Values) { if (!MatchesFindMobile(mobile, type, color, effectiveRange, ignoredTypes)) { continue; } RegisterFound(mobile); } } return _findItem; })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResetFindResults`](DE-Runtime-Helpers-D#helper-de55ff118ec40d75): `ResetFindResults()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveFindRange`](DE-Runtime-Helpers-A#helper-aa4f8d1550616c58): `ResolveFindRange(range)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindIdentity`](DE-Runtime-Helpers-E#helper-e34580175037abcd): `MatchesFindIdentity(item, type, color, ignoredTypes)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindIdentity`](DE-Runtime-Helpers-B#helper-bb55b71da8d952dc): `MatchesFindIdentity(item, type, color, ignoredTypes)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](DE-Runtime-Helpers-B#helper-b4cf216551555e4d): `RegisterFound(item)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](DE-Runtime-Helpers-2#helper-227b0c9a630ec160): `RegisterFound(item)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsGroundFindContainer`](DE-Runtime-Helpers-5#helper-5a85861b5f11b03a): `IsGroundFindContainer(containerId)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindMobile`](DE-Runtime-Helpers-0#helper-087a9041e28ceb07): `MatchesFindMobile(mobile, type, color, effectiveRange, ignoredTypes)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindMobile`](DE-Runtime-Helpers-8#helper-8ebb5cf079577d68): `MatchesFindMobile(mobile, type, color, effectiveRange, ignoredTypes)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](DE-Runtime-Helpers-B#helper-b4cf216551555e4d): `RegisterFound(mobile)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](DE-Runtime-Helpers-2#helper-227b0c9a630ec160): `RegisterFound(mobile)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int FindType(int type, int color, int containerId, int range, bool recursive)

        {

            return Invoke(() =>

            {

                ResetFindResults();

                IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);

                int effectiveRange = ResolveFindRange(range);



                foreach (Item item in _world.Items.Values)

                {

                    if (!MatchesFindIdentity(item, type, color, ignoredTypes)

                        || !MatchesFindContainer(item, containerId, effectiveRange, recursive))

                    {

                        continue;

                    }



                    RegisterFound(item);

                }



                // Mobiles (players, NPCs and monsters) live in World.Mobiles rather

                // than World.Items. The UO API treats a mobile as a ground/world object,

                // so include it whenever FindType searches the ground.

                if (IsGroundFindContainer(containerId))

                {

                    foreach (Mobile mobile in _world.Mobiles.Values)

                    {

                        if (!MatchesFindMobile(mobile, type, color, effectiveRange, ignoredTypes))

                        {

                            continue;

                        }



                        RegisterFound(mobile);

                    }

                }



                return _findItem;

            });

        }
```

<a id="helper-0b4808ae21b970c2"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerAddress`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:177`.

`public string GameServerAddress`

**Ergebnis:** `string`.

**Ergebnis:** `Settings.GlobalSettings.IP ?? string.Empty`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GameServerAddress => Settings.GlobalSettings.IP ?? string.Empty;
```

<a id="helper-069b2f817f2b56ea"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalEntry`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `index`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3740`.

`private JournalEntry GetJournalEntry(int index)`

**Ergebnis:** `JournalEntry`.

**Ergebnis:** `Invoke(() => GetJournalEntryUnsafe(index))`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GetJournalEntryUnsafe(index))`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GetJournalEntryUnsafe(index))`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalEntryUnsafe`](DE-Runtime-Helpers-0#helper-0c71644120c75598): `GetJournalEntryUnsafe(index)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private JournalEntry GetJournalEntry(int index) => Invoke(() => GetJournalEntryUnsafe(index));
```

<a id="helper-0c71644120c75598"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalEntryUnsafe`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `index`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3741`.

`private static JournalEntry GetJournalEntryUnsafe(int index)`

**Ergebnis:** `JournalEntry`.

**Ergebnis:** `actualIndex >= 0 && actualIndex < JournalManager.Entries.Count ? JournalManager.Entries[actualIndex] : null`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private static JournalEntry GetJournalEntryUnsafe(int index)

        {

            int actualIndex = JournalManager.Entries.Count - 1 - index;

            return actualIndex >= 0 && actualIndex < JournalManager.Entries.Count ? JournalManager.Entries[actualIndex] : null;

        }
```

<a id="helper-007451697e3063b0"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `caption`, `extended`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:686`.

`public string[] GetMenuItems(string caption, bool extended)`

**Ergebnis:** `string[]`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { SessionMenu menu = _world.ServerMenus.Snapshot().LastOrDefault(value => !value.IsDisposed && value.YokoCaption.IndexOf(caption ?? string.Empty, StringComparison.OrdinalIgnoreCase) >= 0); return menu == null ? Array.Empty<string>() : extended ? menu.GetYokoItemsEx() : menu.GetYokoItems(); })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { SessionMenu menu = _world.ServerMenus.Snapshot().LastOrDefault(value => !value.IsDisposed && value.YokoCaption.IndexOf(caption ?? string.Empty, StringComparison.OrdinalIgnoreCase) >= 0); return menu == null ? Array.Empty<string>() : extended ? menu.GetYokoItemsEx() : menu.GetYokoItems(); })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string[] GetMenuItems(string caption, bool extended) => Invoke(() =>

        {

            SessionMenu menu = _world.ServerMenus.Snapshot().LastOrDefault(value => !value.IsDisposed

                && value.YokoCaption.IndexOf(caption ?? string.Empty, StringComparison.OrdinalIgnoreCase) >= 0);

            return menu == null ? Array.Empty<string>() : extended ? menu.GetYokoItemsEx() : menu.GetYokoItems();

        });
```

<a id="helper-04a957769c196b55"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetOpenBook`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1765`.

`private ISessionBook GetOpenBook()`

**Ergebnis:** `ISessionBook`.

**Ergebnis:** `_world.Books.Last`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private ISessionBook GetOpenBook() => _world.Books.Last;
```

<a id="helper-0d54b184a9e6f7a0"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `id`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:328`.

`public int GetQuantity(int id)`

**Ergebnis:** `int`.

**Ergebnis:** `Invoke(() => _world.Items.Get((uint)id) is Item item && !item.IsDestroyed ? item.Amount : 0)`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Items.Get((uint)id) is Item item && !item.IsDestroyed ? item.Amount : 0)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Items.Get((uint)id) is Item item && !item.IsDestroyed ? item.Amount : 0)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetQuantity(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item && !item.IsDestroyed ? item.Amount : 0);
```

<a id="helper-08e7ede148fd8f33"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStrength`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `id`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:230`.

`public int GetStrength(int id)`

**Ergebnis:** `int`.

**Ergebnis:** `Invoke(() => _world.Player is { IsDestroyed: false } player && player.Serial == unchecked((uint)id) ? player.Strength : 0)`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Player is { IsDestroyed: false } player && player.Serial == unchecked((uint)id) ? player.Strength : 0)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Player is { IsDestroyed: false } player && player.Serial == unchecked((uint)id) ? player.Strength : 0)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetStrength(int id) => Invoke(() => _world.Player is { IsDestroyed: false } player && player.Serial == unchecked((uint)id) ? player.Strength : 0);
```

<a id="helper-0a6d6b7119f461ab"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponent`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `tradeNumber`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:256`.

`public int GetTradeOpponent(int tradeNumber)`

**Ergebnis:** `int`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ISessionTrade gump = FindNumberedTrade(tradeNumber); return (int)(gump?.LocalSerial ?? 0); })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ISessionTrade gump = FindNumberedTrade(tradeNumber); return (int)(gump?.LocalSerial ?? 0); })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindNumberedTrade`](DE-Runtime-Helpers-5#helper-5bafb347c49475d6): `FindNumberedTrade(tradeNumber)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetTradeOpponent(int tradeNumber) => Invoke(() =>

        {

            ISessionTrade gump = FindNumberedTrade(tradeNumber);

            return (int)(gump?.LocalSerial ?? 0);

        });
```

<a id="helper-0bb775bdf7647217"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `id`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:224`.

`public int GetX(int id)`

**Ergebnis:** `int`.

**Ergebnis:** `WithEntity(id, e => e.X)`.

**Aufrufe:** `WithEntity`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WithEntity`](DE-Runtime-Helpers-0#helper-06e8b3836a504850): `WithEntity(id, e => e.X)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetX(int id) => WithEntity(id, e => e.X);
```

<a id="helper-0ff8fdf48bbec27a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HttpRequest`

Prüft die folgenden Bedingungen und liefert das gezeigte Ergebnis.

**Parameter:** `method`, `url`, `body`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1565`.

`public string[] HttpRequest(string method, string url, string body)`

**Ergebnis:** `string[]`.

**Ergebnis:** `new[] { string.Empty, string.Empty, "0", string.Empty }`.

**Aufrufe:** `CancellationTokenSource.CreateLinkedTokenSource`, `lifetime.CancelAfter`, `string.Equals`, `_httpClient.Send`, `response.Content.ReadAsByteArrayAsync(lifetime.Token)

                    .GetAwaiter().GetResult`, `response.Content.ReadAsByteArrayAsync(lifetime.Token)

                    .GetAwaiter`, `response.Content.ReadAsByteArrayAsync`, `string.IsNullOrWhiteSpace`.

**Bedingungen:** `request.Method == HttpMethod.Post`; `!string.IsNullOrWhiteSpace(charset)`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](DE-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.HTTP: " + ex.Message)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string[] HttpRequest(string method, string url, string body)

        {

            try

            {

                // ResponseHeadersRead ends HttpClient's own timeout at the headers.

                // Keep one deadline over both the request and the response body.

                using var lifetime = CancellationTokenSource.CreateLinkedTokenSource(_cancellationToken);

                lifetime.CancelAfter(_httpClient.Timeout);

                using var request = new HttpRequestMessage(

                    string.Equals(method, "POST", StringComparison.OrdinalIgnoreCase) ? HttpMethod.Post : HttpMethod.Get,

                    url);

                if (request.Method == HttpMethod.Post)

                    request.Content = new StringContent(body ?? string.Empty);

                using HttpResponseMessage response = _httpClient.Send(request,

                    HttpCompletionOption.ResponseHeadersRead, lifetime.Token);



                byte[] responseBytes = response.Content.ReadAsByteArrayAsync(lifetime.Token)

                    .GetAwaiter().GetResult();

                Encoding encoding = Encoding.UTF8;

                string charset = response.Content.Headers.ContentType?.CharSet;

                if (!string.IsNullOrWhiteSpace(charset))

                {

                    charset = charset.Trim().Trim('\"');

                    try { encoding = Encoding.GetEncoding(charset); }

                    catch (ArgumentException) { encoding = Encoding.UTF8; }

                }

                string responseBody = encoding.GetString(responseBytes);

                string headers = string.Join("\r\n", response.Headers.Concat(response.Content.Headers)

                    .Select(pair => pair.Key + ": " + string.Join(", ", pair.Value)));

                return new[]

                {

                    responseBody,

                    headers,

                    ((int)response.StatusCode).ToString(CultureInfo.InvariantCulture),

                    Convert.ToBase64String(responseBytes)

                };

            }

            catch (OperationCanceledException) when (_cancellationToken.IsCancellationRequested)

            {

                throw;

            }

            catch (Exception ex)

            {

                Error("UO.HTTP: " + ex.Message);

                return new[] { string.Empty, string.Empty, "0", string.Empty };

            }

        }
```

<a id="helper-0a24187e0c144474"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`

Liest den aktuellen Charakterwert aus dem lokalen Clientmodell.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:151`.

`public int Intelligence`

**Ergebnis:** `int`.

**Ergebnis:** `Invoke(() => _world.Player is { IsDestroyed: false } player ? player.Intelligence : 0)`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Player is { IsDestroyed: false } player ? player.Intelligence : 0)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Player is { IsDestroyed: false } player ? player.Intelligence : 0)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Intelligence => Invoke(() => _world.Player is { IsDestroyed: false } player ? player.Intelligence : 0);
```

<a id="helper-0593190361cf805b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsGumpCanBeClosed`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `index`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2816`.

`public int IsGumpCanBeClosed(int index)`

**Ergebnis:** `int`.

**Ergebnis:** `Invoke(() => ServerGumpsUnsafe().ElementAtOrDefault(index)?.CanCloseWithRightClick == true ? 1 : 0)`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => ServerGumpsUnsafe().ElementAtOrDefault(index)?.CanCloseWithRightClick == true ? 1 : 0)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => ServerGumpsUnsafe().ElementAtOrDefault(index)?.CanCloseWithRightClick == true ? 1 : 0)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`](DE-Runtime-Helpers-A#helper-a57b7cbc80e78733): `ServerGumpsUnsafe()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int IsGumpCanBeClosed(int index) => Invoke(() => ServerGumpsUnsafe().ElementAtOrDefault(index)?.CanCloseWithRightClick == true ? 1 : 0);
```

<a id="helper-00a76c3e63d68c20"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsNpc`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `id`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:326`.

`public int IsNpc(int id)`

**Ergebnis:** `int`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Mobiles.Get(unchecked((uint)id)) is Mobile mobile && !mobile.IsDestroyed ? 1 : 0)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Mobiles.Get(unchecked((uint)id)) is Mobile mobile && !mobile.IsDestroyed ? 1 : 0)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int IsNpc(int id) => Invoke(() =>

            _world.Mobiles.Get(unchecked((uint)id)) is Mobile mobile && !mobile.IsDestroyed ? 1 : 0);
```

<a id="helper-087a9041e28ceb07"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindMobile`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `mobile`, `type`, `color`, `range`, `ignoredTypes`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3801`.

`private bool MatchesFindMobile(Mobile mobile, int type, int color, int range, IgnoreTypeFilter ignoredTypes)`

**Ergebnis:** `bool`.

**Aufrufe:** `IsSelfMobile`, `MatchesFindIdentity`, `MatchesFindMobileRange`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsSelfMobile`](DE-Runtime-Helpers-F#helper-f9c40f5c90b53d69): `IsSelfMobile(mobile)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindIdentity`](DE-Runtime-Helpers-E#helper-e34580175037abcd): `MatchesFindIdentity(mobile, type, color, ignoredTypes)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindIdentity`](DE-Runtime-Helpers-B#helper-bb55b71da8d952dc): `MatchesFindIdentity(mobile, type, color, ignoredTypes)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindMobileRange`](DE-Runtime-Helpers-0#helper-03f0f9154f071a35): `MatchesFindMobileRange(mobile, range)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private bool MatchesFindMobile(Mobile mobile, int type, int color, int range, IgnoreTypeFilter ignoredTypes)

        {

            return !IsSelfMobile(mobile)

                && MatchesFindIdentity(mobile, type, color, ignoredTypes)

                && MatchesFindMobileRange(mobile, range);

        }
```

<a id="helper-03f0f9154f071a35"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindMobileRange`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `mobile`, `range`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3821`.

`private bool MatchesFindMobileRange(Mobile mobile, int range)`

**Ergebnis:** `bool`.

**Aufrufe:** `Math.Abs`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private bool MatchesFindMobileRange(Mobile mobile, int range)

        {

            return mobile.Distance <= range

                && (_world.Player == null || Math.Abs(mobile.Z - _world.Player.Z) <= State.FindVertical);

        }
```

<a id="helper-076caedfd3dc2711"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuPresent`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:684`.

`public int MenuPresent()`

**Ergebnis:** `int`.

**Ergebnis:** `WaitingMenu()`.

**Aufrufe:** `WaitingMenu`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitingMenu`](DE-Runtime-Helpers-A#helper-aaf35b54c1fdea1d): `WaitingMenu()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int MenuPresent() => WaitingMenu();
```

<a id="helper-09f03662cd669bce"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `id`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:583`.

`public int Poisoned(int id)`

**Ergebnis:** `int`.

**Ergebnis:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsPoisoned == true ? 1 : 0)`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsPoisoned == true ? 1 : 0)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsPoisoned == true ? 1 : 0)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.World.Get`](DE-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Poisoned(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsPoisoned == true ? 1 : 0);
```

<a id="helper-0d14971c426ae35a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFoundSerial`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `serial`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3841`.

`private void RegisterFoundSerial(int serial)`

**Ergebnis:** `void`.

**Aufrufe:** `_foundItems.Add`.

**Bedingungen:** `_findItem == 0`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private void RegisterFoundSerial(int serial)

        {

            _foundItems.Add(serial);

            if (_findItem == 0)

            {

                _findItem = serial;

            }

        }
```

<a id="helper-0b4cbedf06f0c46b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResetProfile`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3665`.

`public void ResetProfile()`

**Ergebnis:** `void`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (!ProfileManager.ResetCurrentProfileToDefault()) Error("UO.ResetProfile: no active profile to reset."); })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (!ProfileManager.ResetCurrentProfileToDefault()) Error("UO.ResetProfile: no active profile to reset."); })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Configuration.ProfileManager.ResetCurrentProfileToDefault`](DE-Runtime-Helpers-1#helper-1cb203460cdf50e4): `ProfileManager.ResetCurrentProfileToDefault()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](DE-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.ResetProfile: no active profile to reset.")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void ResetProfile() => Invoke(() =>

        {

            if (!ProfileManager.ResetCurrentProfileToDefault())

                Error("UO.ResetProfile: no active profile to reset.");

        });
```

<a id="helper-0582d841b89f6032"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductVersion`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:181`.

`public string RuntimeProductVersion`

**Ergebnis:** `string`.

**Ergebnis:** `YokoScriptEditorGump.PRODUCT_VERSION`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string RuntimeProductVersion => YokoScriptEditorGump.PRODUCT_VERSION;
```

<a id="helper-02c417b4faec279a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoShopRule`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `rules`, `buy`, `type`, `color`, `quantity`, `maxPrice`, `name`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3595`.

`private static void SetAutoShopRule(List<BackNewbieItemRule> rules, bool buy, int type, int color,

            int quantity, int maxPrice, string name)`

**Ergebnis:** `void`.

**Aufrufe:** `rules.FirstOrDefault`, `rules.Remove`, `rules.Contains`, `rules.Add`, `string.IsNullOrWhiteSpace`, `name.Trim`, `Math.Min`, `Math.Max`.

**Bedingungen:** `rules == null || type < 0 || type > ushort.MaxValue`; `quantity <= 0`; `existing != null`; `!rules.Contains(existing)`.

**Aufrufe:**
- [`ClassicUO.Configuration.BackNewbieRuleLists.BelongsTo`](DE-Runtime-Helpers-2#helper-2418e6bc305a9571): `BackNewbieRuleLists.BelongsTo(rule, BackNewbieRuleLists.DefaultId)`.
- [`ClassicUO.Configuration.ProfileManager.SaveCurrentProfile`](DE-Runtime-Helpers-9#helper-9be8ea55ee371758): `ProfileManager.SaveCurrentProfile()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private static void SetAutoShopRule(List<BackNewbieItemRule> rules, bool buy, int type, int color,

            int quantity, int maxPrice, string name)

        {

            if (rules == null || type < 0 || type > ushort.MaxValue)

                return;

            bool anyHue = color < 0 || color == ushort.MaxValue;

            BackNewbieItemRule existing = rules.FirstOrDefault(rule => BackNewbieRuleLists.BelongsTo(rule, BackNewbieRuleLists.DefaultId)

                && rule.Graphic == (ushort)type

                && rule.AnyHue == anyHue && (anyHue || rule.Hue == (ushort)color));

            if (quantity <= 0)

            {

                if (existing != null) rules.Remove(existing);

            }

            else

            {

                existing ??= new BackNewbieItemRule();

                if (!rules.Contains(existing)) rules.Add(existing);

                existing.Name = string.IsNullOrWhiteSpace(name) ? $"Graphic 0x{type:X4}" : name.Trim();

                existing.Graphic = (ushort)type;

                existing.Hue = anyHue ? (ushort)0 : (ushort)color;

                existing.AnyHue = anyHue;

                existing.Amount = (ushort)Math.Min(ushort.MaxValue, quantity);

                existing.MaxPrice = (uint)Math.Max(0, maxPrice);

                existing.MatchName = name?.Trim() ?? string.Empty;

                existing.Enabled = true;

            }

            Profile profile = ProfileManager.CurrentProfile;

            if (profile != null)

            {

                if (buy) profile.BackNewbieAutoBuyEnabled = rules.Count > 0;

                else profile.BackNewbieAutoSellEnabled = rules.Count > 0;

                UIManager.GetGump<OptionsGump>()?.SetBackNewbieAutomationEnabled(

                    buy ? BackNewbieAutomationType.AutoBuy : BackNewbieAutomationType.AutoSell, rules.Count > 0);

                ProfileManager.SaveCurrentProfile();

            }

        }
```

<a id="helper-0ef80484f0dfc9e0"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetStatLockState`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `stat`, `state`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2116`.

`public void SetStatLockState(int stat, int state)`

**Ergebnis:** `void`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Player == null || stat < 0 || stat > 2 || state < 0 || state > 2) return; Lock value = (Lock)state; GameActions.ChangeStatLock((byte)stat, value); if (stat == 0) _world.Player.StrLock = value; else if (stat == 1) _world.Player.DexLock = value; else _world.Player.IntLock = value; })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Player == null || stat < 0 || stat > 2 || state < 0 || state > 2) return; Lock value = (Lock)state; GameActions.ChangeStatLock((byte)stat, value); if (stat == 0) _world.Player.StrLock = value; else if (stat == 1) _world.Player.DexLock = value; else _world.Player.IntLock = value; })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.GameActions.ChangeStatLock`](DE-Runtime-Helpers-9#helper-95a9b73b4aaac267): `GameActions.ChangeStatLock((byte)stat, value)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void SetStatLockState(int stat, int state) => Invoke(() =>

        {

            if (_world.Player == null || stat < 0 || stat > 2 || state < 0 || state > 2) return;

            Lock value = (Lock)state;

            GameActions.ChangeStatLock((byte)stat, value);

            if (stat == 0) _world.Player.StrLock = value;

            else if (stat == 1) _world.Player.DexLock = value;

            else _world.Player.IntLock = value;

        });
```

<a id="helper-0dc4740f8b32d2ac"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StepQueued`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `direction`, `running`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3196`.

`public int StepQueued(int direction, bool running)`

**Ergebnis:** `int`.

**Ergebnis:** `result == STEP_QUEUE_OVERFLOW ? STEP_QUEUE_GENERAL_ERROR : result`.

**Aufrufe:** `QueueStep`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.QueueStep`](DE-Runtime-Helpers-E#helper-e59b2390859af562): `QueueStep(direction, running, false)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int StepQueued(int direction, bool running)

        {

            int result = QueueStep(direction, running, false).Result;

            return result == STEP_QUEUE_OVERFLOW ? STEP_QUEUE_GENERAL_ERROR : result;

        }
```

<a id="helper-0f2495420db3eec3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopScript`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `index`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:319`.

`public void StopScript(int index)`

**Ergebnis:** `void`.

**Aufrufe:** `_manager.StopScript`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.StopScript`](DE-Runtime-Helpers-E#helper-ef1cca823c0c7569): `_manager.StopScript(index)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void StopScript(int index) => _manager.StopScript(index);
```

<a id="helper-097b3d17d421b097"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCount`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:635`.

`public int TradeCount()`

**Ergebnis:** `int`.

**Ergebnis:** `Invoke(() => _world.Trades.Snapshot().Length)`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Trades.Snapshot().Length)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Trades.Snapshot().Length)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int TradeCount() => Invoke(() => _world.Trades.Snapshot().Length);
```

<a id="helper-0272bb374f8ce9dc"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetTile`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `type`, `x`, `y`, `z`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:831`.

`public void WaitTargetTile(int type, int x, int y, int z)`

**Ergebnis:** `void`.

**Aufrufe:** `_manager.QueueTargetTile`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.QueueTargetTile`](DE-Runtime-Helpers-2#helper-2fc583c0add334f2): `_manager.QueueTargetTile((ushort)type, (ushort)x, (ushort)y, (short)z, _cancellationToken)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetTile(int type, int x, int y, int z) => _manager.QueueTargetTile((ushort)type, (ushort)x, (ushort)y, (short)z, _cancellationToken);
```

<a id="helper-082bc053fa3c8409"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarMode`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2063`.

`public int WarMode()`

**Ergebnis:** `int`.

**Ergebnis:** `Invoke(() => _world.Player?.InWarMode == true ? 1 : 0)`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Player?.InWarMode == true ? 1 : 0)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Player?.InWarMode == true ? 1 : 0)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int WarMode() => Invoke(() => _world.Player?.InWarMode == true ? 1 : 0);
```

<a id="helper-0e0bf4a306794619"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarpMouse`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `x`, `y`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3986`.

`private static void WarpMouse(int x, int y)`

**Ergebnis:** `void`.

**Aufrufe:** `RequireGameInput`, `SDL3.SDL.SDL_WarpMouseInWindow`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequireGameInput`](DE-Runtime-Helpers-5#helper-5a0d392521ac4227): `RequireGameInput()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private static void WarpMouse(int x, int y)

        {

            GameController game = RequireGameInput();

            Mouse.Position = new Point(x, y);

            SDL3.SDL.SDL_WarpMouseInWindow(game.Window.Handle, x, y);

        }
```

<a id="helper-06e8b3836a504850"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WithEntity`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `id`, `selector`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4015`.

`private int WithEntity(int id, Func<Entity, int> selector)`

**Ergebnis:** `int`.

**Ergebnis:** `Invoke(() => _world.Get((uint)id) is Entity entity ? selector(entity) : 0)`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Get((uint)id) is Entity entity ? selector(entity) : 0)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Get((uint)id) is Entity entity ? selector(entity) : 0)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.World.Get`](DE-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get((uint)id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private int WithEntity(int id, Func<Entity, int> selector) => Invoke(() => _world.Get((uint)id) is Entity entity ? selector(entity) : 0);
```

<a id="helper-0ce17ebbc2147ae8"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.AddMenuHook`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `caption`, `item`, `persistent`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:949`.

`internal void AddMenuHook(string caption, string item, bool persistent)`

**Ergebnis:** `void`.

**Aufrufe:** `_menuHooks.Add`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
internal void AddMenuHook(string caption, string item, bool persistent)
        {
            lock (_menuHooksLock)
            {
                _menuHooks.Add(new YokoMenuHook
                {
                    Caption = caption ?? string.Empty,
                    Item = item ?? string.Empty,
                    Persistent = persistent
                });
            }
        }
```

<a id="helper-0b04464a550f85ad"></a>
## `InjectionScript.Runtime.InjectionApiUO.ApiNameExists`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `name`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5181`.

`public int ApiNameExists(string name)`

**Ergebnis:** `int`.

**Aufrufe:** `NormalizeApiName`, `metadata.NativeSubrutines.Any`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeApiName`](DE-Runtime-Helpers-6#helper-64f147eab42c6214): `NormalizeApiName(name)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int ApiNameExists(string name)

        {

            string normalized = NormalizeApiName(name);

            return metadata.NativeSubrutines.Any(definition =>

                definition.Name.Equals(normalized, StringComparison.OrdinalIgnoreCase)) ? 1 : 0;

        }
```

<a id="helper-03658929093ca8af"></a>
## `InjectionScript.Runtime.InjectionApiUO.CastCore`

Prüft die folgenden Bedingungen und liefert das gezeigte Ergebnis.

**Parameter:** `spellName`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5843`.

`private bool CastCore(string spellName)`

**Ergebnis:** `bool`.

**Ergebnis:** `false`; `true`.

**Aufrufe:** `ConvertSpellName`, `SystemMessage`, `bridge.Cast`, `Timer`.

**Bedingungen:** `!spellId.HasValue`; `bridge.Cast(spellId.Value) == 0`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.ConvertSpellName`](DE-Runtime-Helpers-7#helper-7443d91d56d78e93): `ConvertSpellName(spellName)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Unknown spell name")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Cast`](DE-Runtime-Helpers-3#helper-3ca1db594292222e): `bridge.Cast(spellId.Value)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](DE-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private bool CastCore(string spellName)

        {

            var spellId = ConvertSpellName(spellName);

            if (!spellId.HasValue)

            {

                SystemMessage("Unknown spell name");

                return false;

            }

            if (bridge.Cast(spellId.Value) == 0)

                return false;

            ticksSpell = Timer();



            return true;

        }
```

<a id="helper-05e4c63b67c51d20"></a>
## `InjectionScript.Runtime.InjectionApiUO.ClearClassMask`

Prüft die folgenden Bedingungen und liefert das gezeigte Ergebnis.

**Parameter:** `name`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:87`.

`private int ClearClassMask(string name)`

**Ergebnis:** `int`.

**Ergebnis:** `classRules.Remove(name) ? 1 : 0`; `count`.

**Aufrufe:** `classRules.Remove`, `classRules.Clear`.

**Bedingungen:** `name != null`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private int ClearClassMask(string name)
        {
            lock (classRulesSync)
            {
                if (name != null) return classRules.Remove(name) ? 1 : 0;
                int count = classRules.Count;
                classRules.Clear();
                return count;
            }
        }
```

<a id="helper-0b7f8cba9a736891"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`

Prüft die folgenden Bedingungen und liefert das gezeigte Ergebnis.

**Parameter:** `values`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4767`.

`private InjectionValue CompactFindTypeExtended(InjectionValue[] values)`

**Ergebnis:** `InjectionValue`.

**Ergebnis:** `new InjectionValue(string.Empty)`; `serial == 0 ? new InjectionValue(string.Empty) : new InjectionValue(NumberConversions.ToHex(serial))`.

**Aufrufe:** `ResolveType`, `NumberConversions.ToInt`, `ConvertContainer`, `ResolveCompactDistance`, `ToBoolean`, `ResolveCompactMaxZ`, `ParseIntMask`, `bridge.GetIgnoreList`.

**Bedingungen:** `values == null || values.Length < 7 || values.Length > 14`; `mobileOnly && itemOnly`; `!itemOnly && container <= 1`; `!mobileOnly && notorieties.Count == 0`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](DE-Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(values[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactDistance`](DE-Runtime-Helpers-6#helper-6cd9bbd8eee52d89): `ResolveCompactDistance(values[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](DE-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[5])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactMaxZ`](DE-Runtime-Helpers-7#helper-7bea7bf982fd78fc): `ResolveCompactMaxZ(values[6])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](DE-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[7])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](DE-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[8])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](DE-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[9])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](DE-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[10])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](DE-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[11])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](DE-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[12])`.
- [`InjectionScript.Runtime.InjectionApiUO.ParseIntMask`](DE-Runtime-Helpers-9#helper-9eabe297db8b5e65): `ParseIntMask(notoriety)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`](DE-Runtime-Helpers-F#helper-f63415c959555d7e): `bridge.GetIgnoreList()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.FilterFor`](DE-Runtime-Helpers-D#helper-dab7f422de5f5bc2): `state.IgnoreTypeLists.FilterFor(state.SelectedIgnoreList)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](DE-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.FilterMobiles`](DE-Runtime-Helpers-0#helper-072b21f0062ab0b3): `FilterMobiles(distance, notoriety, new InjectionValue(type), maxZ, color, includeSelf, includeIgnored, aliveOnly, visibleOnly, nameMask)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent`](DE-Runtime-Helpers-2#helper-27a18aa011b7f9f7): `bridge.GetContent(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](DE-Runtime-Helpers-2#helper-23d42981a758d0ff): `bridge.GetWorldItems()`.
- [`InjectionScript.Runtime.InjectionApiUO.MatchesIgnoredType`](DE-Runtime-Helpers-5#helper-54cfac5d381f68bc): `MatchesIgnoredType(id, ignoredTypes)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](DE-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](DE-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](DE-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(container > 1 ? container : id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](DE-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(container > 1 ? container : id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsVisible`](DE-Runtime-Helpers-C#helper-c82fb3eb29d3bb12): `bridge.IsVisible(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.MatchesTextMask`](DE-Runtime-Helpers-2#helper-26e1d6fa19b455f0): `MatchesTextMask(bridge.GetName(id), nameMask)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](DE-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToHex`](DE-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private InjectionValue CompactFindTypeExtended(InjectionValue[] values)
        {
            if (values == null || values.Length < 7 || values.Length > 14)
                throw new NativeSubrutineException("UO.FindType extended route expects 7..14 arguments.");

            int type = ResolveType(values[0]);
            int color = NumberConversions.ToInt(values[1]);
            int container = ConvertContainer(values[2]);
            int distance = ResolveCompactDistance(values[3]);
            InjectionValue notoriety = values[4];
// …
            if (mobileOnly && itemOnly)
                return new InjectionValue(string.Empty);
// …
            if (!itemOnly && container <= 1)
// …
            if (!mobileOnly && notorieties.Count == 0)
// …
            if (nearest)
// …
            return serial == 0 ? new InjectionValue(string.Empty) : new InjectionValue(NumberConversions.ToHex(serial));
// …
```

Der vollständige Code steht in der Quelldatei; es folgen genaue Auszüge.

<a id="helper-0d76122aea36d629"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactInJournal`

Prüft die folgenden Bedingungen und liefert das gezeigte Ergebnis.

**Parameter:** `values`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5357`.

`private int CompactInJournal(InjectionValue[] values)`

**Ergebnis:** `int`.

**Ergebnis:** `result`.

**Aufrufe:** `values[0].ToString`, `NumberConversions.ToInt`, `CurrentJournalTime`, `JournalTimestampToAge`, `ToBoolean`, `bridge.InJournalFiltered`, `SelectJournalSearchResult`.

**Bedingungen:** `values == null || values.Length < 3 || values.Length > 7`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `values[0].ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.CurrentJournalTime`](DE-Runtime-Helpers-8#helper-8d396f97bf6e0f77): `CurrentJournalTime()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[3])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[4])`.
- [`InjectionScript.Runtime.InjectionApiUO.JournalTimestampToAge`](DE-Runtime-Helpers-E#helper-ef32ac7f2a10870a): `JournalTimestampToAge(startTime, now)`.
- [`InjectionScript.Runtime.InjectionApiUO.JournalTimestampToAge`](DE-Runtime-Helpers-E#helper-ef32ac7f2a10870a): `JournalTimestampToAge(endTime, now)`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](DE-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[5])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](DE-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[6])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InJournalFiltered`](DE-Runtime-Helpers-B#helper-bd3eee5b2b7c4963): `bridge.InJournalFiltered(pattern, serial, color, startAge, endAge, newestOnly, caseSensitive)`.
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalSearchResult`](DE-Runtime-Helpers-3#helper-38b2c70842d3db41): `SelectJournalSearchResult(result, pattern, !caseSensitive)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private int CompactInJournal(InjectionValue[] values)

        {

            if (values == null || values.Length < 3 || values.Length > 7)

                throw new NativeSubrutineException("UO.InJournal compact form expects pattern, serial, color[, startTime[, endTime[, newestOnly[, caseSensitive]]]].");



            string pattern = values[0].ToString() ?? string.Empty;

            int serial = NumberConversions.ToInt(values[1]);

            int color = NumberConversions.ToInt(values[2]);

            int now = CurrentJournalTime();

            int startTime = values.Length > 3 ? NumberConversions.ToInt(values[3]) : 0;

            int endTime = values.Length > 4 ? NumberConversions.ToInt(values[4]) : 0;

            bool hasTimeRange = startTime > 0 || endTime > 0;

            int startAge = hasTimeRange ? JournalTimestampToAge(startTime, now) : 0;

            int endAge = endTime > 0 ? JournalTimestampToAge(endTime, now) : 0;

            bool newestOnly = values.Length > 5 && ToBoolean(values[5]);

            bool caseSensitive = values.Length > 6 && ToBoolean(values[6]);



            int result = bridge.InJournalFiltered(pattern, serial, color, startAge, endAge, newestOnly, caseSensitive);

            SelectJournalSearchResult(result, pattern, !caseSensitive);

            return result;

        }
```

<a id="helper-073c12548d615b55"></a>
## `InjectionScript.Runtime.InjectionApiUO.Dead`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3758`.

`public int Dead()`

**Ergebnis:** `int`.

**Ergebnis:** `bridge.Dead()`.

**Aufrufe:** `bridge.Dead`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](DE-Runtime-Helpers-C#helper-c9210c4308db32c5): `bridge.Dead()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Dead() => bridge.Dead();
```

<a id="helper-0022a330bcac4c5c"></a>
## `InjectionScript.Runtime.InjectionApiUO.Drag`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5243`.

`public int Drag(InjectionValue id)`

**Ergebnis:** `int`.

**Ergebnis:** `Drag(id, InjectionValue.Zero, InjectionValue.Zero)`.

**Aufrufe:** `Drag`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](DE-Runtime-Helpers-F#helper-f319dd5066d7e4f9): `Drag(id, InjectionValue.Zero, InjectionValue.Zero)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id) => Drag(id, InjectionValue.Zero, InjectionValue.Zero);
```

<a id="helper-09b9a361f969b594"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::StealthContainer`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `index`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1221`.

`int StealthContainer(int index)`

**Ergebnis:** `int`.

**Ergebnis:** `ConvertClientSearchContainer(arguments[index])`.

**Aufrufe:** `ConvertClientSearchContainer`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.ConvertClientSearchContainer`](DE-Runtime-Helpers-1#helper-17cb9f44b932707e): `ConvertClientSearchContainer(arguments[index])`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
int StealthContainer(int index)

            {

                return ConvertClientSearchContainer(arguments[index]);

            }
```

<a id="helper-09563d39850bb9de"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2031`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddChatUserIgnore`](DE-Runtime-Helpers-6#helper-6aed3108867cf0c8): `bridge.AddChatUserIgnore(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "addchatuserignore": bridge.AddChatUserIgnore(Text(0)); return InjectionValue.Unit;
```

<a id="helper-00bbd67be8deef42"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2029`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddJournalIgnore`](DE-Runtime-Helpers-1#helper-18f04ebe48a83b58): `bridge.AddJournalIgnore(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "addjournalignore": bridge.AddJournalIgnore(Text(0)); return InjectionValue.Unit;
```

<a id="helper-062ccd5908b91ff8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2027`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.DeleteJournal`](DE-Runtime-Helpers-9#helper-9e196c36580c027b): `DeleteJournal()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clearjournal": DeleteJournal(); return InjectionValue.Unit;
```

<a id="helper-03a6165886209873"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1645`.

**Ergebnis:** `new InjectionValue(bridge.ClientTargetResponsePresent())`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponsePresent`](DE-Runtime-Helpers-8#helper-8f06eadea671866c): `bridge.ClientTargetResponsePresent()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clienttargetresponsepresent": return new InjectionValue(bridge.ClientTargetResponsePresent());
```

<a id="helper-0fe7128190519bb8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1551`.

**Ergebnis:** `new InjectionValue(bridge.ConfirmTrade(Arg(0)))`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConfirmTrade`](DE-Runtime-Helpers-6#helper-62e3ccc8649eaeef): `bridge.ConfirmTrade(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "confirmtrade": return new InjectionValue(bridge.ConfirmTrade(Arg(0)));
```

<a id="helper-06397325882cc544"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1300`.

**Ergebnis:** `new InjectionValue(state.ConnectedTime == default(DateTime) ? 0d : state.ConnectedTime.ToOADate())`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`](DE-Runtime-Helpers-0#helper-08d0c1fed024f5dd): `UpdateConnectionState()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "connectedtime":

                    UpdateConnectionState();

                    return new InjectionValue(state.ConnectedTime == default(DateTime) ? 0d : state.ConnectedTime.ToOADate());
```

<a id="helper-065d99dba11b5a67"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1446`.

**Ergebnis:** `new InjectionValue(flag)).ToArray())`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConvertTileFlags`](DE-Runtime-Helpers-4#helper-4f3ffd1ca16b0ca3): `bridge.ConvertTileFlags(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "convertintegertoflags":

                    return new InjectionValue(bridge.ConvertTileFlags(Arg(0), Arg(1))

                        .Select(flag => new InjectionValue(flag)).ToArray());
```

<a id="helper-01a1be0f4a8d445a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1998`.

**Ergebnis:** `new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter))`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](DE-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<a id="helper-053f9cb9ebb8f14b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1378`.

**Ergebnis:** `new InjectionValue(bridge.FindItem)`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindItem`](DE-Runtime-Helpers-7#helper-7a3c45512ac91231): `bridge.FindItem`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "finditem": return new InjectionValue(bridge.FindItem);
```

<a id="helper-05c7e88d15fedf6b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1510`.

**Ergebnis:** `new InjectionValue(bridge.GetAltName(Arg(0)))`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAltName`](DE-Runtime-Helpers-2#helper-2fc6d2aa3b88d988): `bridge.GetAltName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getaltname": return new InjectionValue(bridge.GetAltName(Arg(0)));
```

<a id="helper-02a5ab52bd6b37e4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2015`.

**Ergebnis:** `StringArray(bridge.GetBuffBarInfo())`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](DE-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetBuffBarInfo())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetBuffBarInfo`](DE-Runtime-Helpers-3#helper-37c73cf1b3760623): `bridge.GetBuffBarInfo()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getbuffbarinfo": return StringArray(bridge.GetBuffBarInfo());
```

<a id="helper-06d02ec5b669d141"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1852`.

`new []`

**Ergebnis:** `[]`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](DE-Runtime-Helpers-F#helper-fdd414f5fdb81c43): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(5)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getlandtilesarray":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, false);
```

<a id="helper-036932991082b973"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1461`.

**Ergebnis:** `new InjectionValue(0)`; `new InjectionValue(step.Length > 1 ? step[1] : Arg(5))`.

**Bedingungen:** `bridge.IsOnline() == 0 || Arg(4) != bridge.WorldNumber`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](DE-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(4)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckWorldStep`](DE-Runtime-Helpers-3#helper-3c55a22e7586f433): `bridge.CheckWorldStep(Arg(0), Arg(1), Arg(5), Arg(2), Arg(3), Arg(4))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(5)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](DE-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getnextstepz":

                {

                    if (bridge.IsOnline() == 0 || Arg(4) != bridge.WorldNumber)

                        return new InjectionValue(0);

                    int[] step = bridge.CheckWorldStep(Arg(0), Arg(1), Arg(5), Arg(2), Arg(3), Arg(4));

                    return new InjectionValue(step.Length > 1 ? step[1] : Arg(5));

                }
```

<a id="helper-084436625bc54921"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1843`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.BuildPortablePath`](DE-Runtime-Helpers-B#helper-be0df3cfc7b5aefb): `BuildPortablePath(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self), Arg(0), Arg(1), bridge.GetZ(bridge.Self), bridge.WorldNumber, Arg(3), 255, Arg(2) != 0, false)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](DE-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](DE-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](DE-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](DE-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getpatharray":

                    return BuildPortablePath(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self),

                        Arg(0), Arg(1), bridge.GetZ(bridge.Self), bridge.WorldNumber, Arg(3), 255, Arg(2) != 0, false);
```

<a id="helper-033adff8e390a04d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1368`.

**Ergebnis:** `new InjectionValue(arguments.Length > 0 ? bridge.GetStrength(Arg(0)) : bridge.Strength)`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStrength`](DE-Runtime-Helpers-0#helper-08e7ede148fd8f33): `bridge.GetStrength(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](DE-Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getstr": return new InjectionValue(arguments.Length > 0 ? bridge.GetStrength(Arg(0)) : bridge.Strength);
```

<a id="helper-054b00a5265161b6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1377`.

**Ergebnis:** `ReadGoldValue()`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.ReadGoldValue`](DE-Runtime-Helpers-A#helper-a0aed13176f44d44): `ReadGoldValue()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "gold": return ReadGoldValue();
```

<a id="helper-0852acc1d32907ac"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1602`.

**Ergebnis:** `new InjectionValue(bridge.IsGumpCanBeClosed(Arg(0)))`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsGumpCanBeClosed`](DE-Runtime-Helpers-0#helper-0593190361cf805b): `bridge.IsGumpCanBeClosed(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "isgumpcanbeclosed": return new InjectionValue(bridge.IsGumpCanBeClosed(Arg(0)));
```

<a id="helper-002b01986a2e192e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1512`.

**Ergebnis:** `new InjectionValue(bridge.IsMovable(Arg(0)))`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMovable`](DE-Runtime-Helpers-A#helper-afe81d0015a0c741): `bridge.IsMovable(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "ismovable": return new InjectionValue(bridge.IsMovable(Arg(0)));
```

<a id="helper-0ccdc1949a57d12c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1514`.

**Ergebnis:** `new InjectionValue(bridge.IsTrade())`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTrade`](DE-Runtime-Helpers-E#helper-eff247e972bae18d): `bridge.IsTrade()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "istrade": return new InjectionValue(bridge.IsTrade());
```

<a id="helper-02bd12984c988caf"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1531`.

**Ergebnis:** `new InjectionValue(bridge.GetLastContainer())`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastContainer`](DE-Runtime-Helpers-8#helper-812b8fce4650610a): `bridge.GetLastContainer()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "lastcontainer": return new InjectionValue(bridge.GetLastContainer());
```

<a id="helper-0255997a1657c575"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2045`.

**Ergebnis:** `new InjectionValue(selectedJournalEntry?.Timestamp ?? 0d)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "linetime": return new InjectionValue(selectedJournalEntry?.Timestamp ?? 0d);
```

<a id="helper-0f0f8a149464c280"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1589`.

**Ergebnis:** `new InjectionValue(bridge.MenuHookPresent())`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuHookPresent`](DE-Runtime-Helpers-5#helper-5cac47b67425f76b): `bridge.MenuHookPresent()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "menuhookpresent": return new InjectionValue(bridge.MenuHookPresent());
```

<a id="helper-02edaf3c1614fe51"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1535`.

**Ergebnis:** `new InjectionValue(ReadPredictedCoordinate(2))`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](DE-Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(2)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "predictedz": return new InjectionValue(ReadPredictedCoordinate(2));
```

<a id="helper-06692ce79f3865ba"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1553`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RenameMobile`](DE-Runtime-Helpers-8#helper-86693446ce07994f): `bridge.RenameMobile(Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "renamemobile": bridge.RenameMobile(Arg(0), Text(1)); return InjectionValue.Unit;
```

<a id="helper-08fc82ffa4885afa"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1641`.

**Ergebnis:** `new InjectionValue(IsTargeting())`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.IsTargeting`](DE-Runtime-Helpers-9#helper-9b373f1db195c12b): `IsTargeting()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "targetpresent": return new InjectionValue(IsTargeting());
```

<a id="helper-019826e0e763b75a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1331`.

**Ergebnis:** `new InjectionValue(state.MoveExitOnDisconnect)`.

**Bedingungen:** `arguments.Length > 0`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "moveexitondisconnect": if (arguments.Length > 0) state.MoveExitOnDisconnect = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveExitOnDisconnect);
```

<a id="helper-02921e12b30a84e0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1333`.

**Ergebnis:** `new InjectionValue(state.MoveOpenDoor)`.

**Bedingungen:** `arguments.Length > 0`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "moveopendoor": if (arguments.Length > 0) state.MoveOpenDoor = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveOpenDoor);
```

<a id="helper-0e870fcf2f8238aa"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1336`.

**Ergebnis:** `new InjectionValue(state.MoveTurnCost)`.

**Bedingungen:** `arguments.Length > 0`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "moveturncost": if (arguments.Length > 0) state.MoveTurnCost = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveTurnCost);
```

<a id="helper-0a3dd67c724297a1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2898`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](DE-Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](DE-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(4)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "buy":

                    bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty);

                    break;
```

<a id="helper-0b81f3e8d845601e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2872`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveOff`](DE-Runtime-Helpers-E#helper-ea8c1cf03da978bf): `MoveOff()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "cancelmove": MoveOff(); break;
```

<a id="helper-0801ea8753b9905a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3076`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "boxhack":

                case "fixtalk":

                case "fixwalk":

                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");

                    break;
```

<a id="helper-06d9ae6e2892a47c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3076`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "boxhack":

                case "fixtalk":

                case "fixwalk":

                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");

                    break;
```

<a id="helper-05c2dd646293f10e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2923`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"0x{bridge.GetColor(Arg(0, bridge.LastTarget)):X4}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](DE-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](DE-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "infocolor": SystemMessage($"0x{bridge.GetColor(Arg(0, bridge.LastTarget)):X4}"); break;
```

<a id="helper-06f9a7d81282d353"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2978`.

**Bedingungen:** `createdSerial == 0`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1, 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(2, 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(3, 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(4, bridge.GetX(bridge.Self))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](DE-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(5, bridge.GetY(bridge.Self))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](DE-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](DE-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a id="helper-0bcf51482e4989b8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3023`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](DE-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Hat")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "removehat": Unequip("Hat"); break;
```

<a id="helper-0e597eef8a2f6657"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3026`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](DE-Runtime-Helpers-B#helper-b2188aa159bbcf8f): `GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget"))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "reqprofile":

                    SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")));

                    break;
```

<a id="helper-00ae4218cfb47a48"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3075`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductName`](DE-Runtime-Helpers-A#helper-a0531e710e3c33a8): `bridge.RuntimeProductName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductVersion`](DE-Runtime-Helpers-0#helper-0582d841b89f6032): `bridge.RuntimeProductVersion`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "version": SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}"); break;
```

<a id="helper-072b21f0062ab0b3"></a>
## `InjectionScript.Runtime.InjectionApiUO.FilterMobiles`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `distance`, `notoriety`, `body`, `maxZ`, `color`, `includeSelf`, `includeIgnored`, `aliveOnly`, `visibleOnly`, `nameMask`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4983`.

`private IEnumerable<int> FilterMobiles(int distance, InjectionValue notoriety, InjectionValue body,

            int maxZ, int color, bool includeSelf, bool includeIgnored = false, bool aliveOnly = false,

            bool visibleOnly = false, InjectionValue nameMask = default(InjectionValue))`

**Ergebnis:** `IEnumerable<int>`.

**Aufrufe:** `bridge.GetIgnoreList`, `state.IgnoreTypeLists.FilterFor`, `ParseIntMask`, `ParseTypeMask`, `bridge.GetZ`, `bridge.GetFindDistance`, `Math.Max`, `bridge.GetFindVertical`.

**Bedingungen:** `(!includeSelf && id == self) || ignored.Contains(id) || MatchesIgnoredType(id, ignoredTypes)`; `effectiveDistance >= 0 && bridge.GetDistance(id) > effectiveDistance`; `effectiveMaxZ >= 0 && Math.Abs(bridge.GetZ(id) - selfZ) > effectiveMaxZ`; `notorieties.Count > 0 && !notorieties.Contains(bridge.GetNotoriety(id))`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`](DE-Runtime-Helpers-F#helper-f63415c959555d7e): `bridge.GetIgnoreList()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.FilterFor`](DE-Runtime-Helpers-D#helper-dab7f422de5f5bc2): `state.IgnoreTypeLists.FilterFor(state.SelectedIgnoreList)`.
- [`InjectionScript.Runtime.InjectionApiUO.ParseIntMask`](DE-Runtime-Helpers-9#helper-9eabe297db8b5e65): `ParseIntMask(notoriety)`.
- [`InjectionScript.Runtime.InjectionApiUO.ParseTypeMask`](DE-Runtime-Helpers-F#helper-fa5b876104294249): `ParseTypeMask(body)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](DE-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](DE-Runtime-Helpers-1#helper-1ba1e391c6a41b97): `bridge.GetFindDistance()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`](DE-Runtime-Helpers-D#helper-df514fc24611d9e9): `bridge.GetMobiles()`.
- [`InjectionScript.Runtime.InjectionApiUO.MatchesIgnoredType`](DE-Runtime-Helpers-5#helper-54cfac5d381f68bc): `MatchesIgnoredType(id, ignoredTypes)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](DE-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](DE-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](DE-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](DE-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](DE-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsDead`](DE-Runtime-Helpers-C#helper-cb32827cbd39bb26): `bridge.IsDead(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsVisible`](DE-Runtime-Helpers-C#helper-c82fb3eb29d3bb12): `bridge.IsVisible(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.MatchesTextMask`](DE-Runtime-Helpers-2#helper-26e1d6fa19b455f0): `MatchesTextMask(bridge.GetName(id), nameMask)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](DE-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private IEnumerable<int> FilterMobiles(int distance, InjectionValue notoriety, InjectionValue body,

            int maxZ, int color, bool includeSelf, bool includeIgnored = false, bool aliveOnly = false,

            bool visibleOnly = false, InjectionValue nameMask = default(InjectionValue))

        {

            HashSet<int> ignored = includeIgnored ? new HashSet<int>() : new HashSet<int>(bridge.GetIgnoreList());

            IgnoreTypeFilter ignoredTypes = includeIgnored ? IgnoreTypeFilter.Empty : state.IgnoreTypeLists.FilterFor(state.SelectedIgnoreList);

            HashSet<int> notorieties = ParseIntMask(notoriety);

            HashSet<int> bodies = ParseTypeMask(body);

            int self = bridge.Self;

            int selfZ = bridge.GetZ(self);

            int effectiveDistance = distance < 0 ? bridge.GetFindDistance() : Math.Max(0, distance);

            int effectiveMaxZ = maxZ < 0 ? bridge.GetFindVertical() : Math.Max(0, maxZ);



            foreach (int id in bridge.GetMobiles())

            {

                if ((!includeSelf && id == self) || ignored.Contains(id) || MatchesIgnoredType(id, ignoredTypes))

                    continue;

                if (effectiveDistance >= 0 && bridge.GetDistance(id) > effectiveDistance)

                    continue;

                if (effectiveMaxZ >= 0 && Math.Abs(bridge.GetZ(id) - selfZ) > effectiveMaxZ)

                    continue;

                if (notorieties.Count > 0 && !notorieties.Contains(bridge.GetNotoriety(id)))

                    continue;

                if (bodies.Count > 0 && !bodies.Contains(bridge.GetGraphics(id)))

                    continue;

                if (color >= 0 && color != 0xFFFF && bridge.GetColor(id) != color)

                    continue;

                if (aliveOnly && bridge.IsDead(id) != 0)

                    continue;

                if (visibleOnly && bridge.IsVisible(id) == 0)

                    continue;

                if (!MatchesTextMask(bridge.GetName(id), nameMask))

                    continue;

                yield return id;

            }

        }
```

<a id="helper-0bcf4904598b7439"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `type`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4584`.

`public string FindType(InjectionValue type)`

**Ergebnis:** `string`.

**Ergebnis:** `FindType(ResolveType(type))`.

**Aufrufe:** `FindType`, `ResolveType`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](DE-Runtime-Helpers-8#helper-8df9db3f1df05390): `FindType(ResolveType(type))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type)

            => FindType(ResolveType(type));
```

<a id="helper-0185522eca3ac0ef"></a>
## `InjectionScript.Runtime.InjectionApiUO.GListClear`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3282`.

`public void GListClear()`

**Ergebnis:** `void`.

**Aufrufe:** `globalList.Clear`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void GListClear() => globalList.Clear();
```

<a id="helper-07e0ea2a2ee1cbee"></a>
## `InjectionScript.Runtime.InjectionApiUO.GListGet`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `nameValue`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3276`.

`public InjectionValue GListGet(InjectionValue nameValue)`

**Ergebnis:** `InjectionValue`.

**Ergebnis:** `index >= 0 ? globalList[index].Value : InjectionValue.Zero`.

**Aufrufe:** `nameValue.ToString`, `globalList.FindIndex`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `nameValue.ToString()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GListGet(InjectionValue nameValue)

        {

            string name = nameValue.ToString();

            int index = globalList.FindIndex(pair => pair.Key.Equals(name, StringComparison.OrdinalIgnoreCase));

            return index >= 0 ? globalList[index].Value : InjectionValue.Zero;

        }
```

<a id="helper-0e5061fdd3cabbf7"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetAbilityID`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `abilityName`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5893`.

`public int GetAbilityID(string abilityName)`

**Ergebnis:** `int`.

**Ergebnis:** `bridge.ResolveAbility(abilityName)`.

**Aufrufe:** `bridge.ResolveAbility`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveAbility`](DE-Runtime-Helpers-3#helper-3d375a1f8be97ca8): `bridge.ResolveAbility(abilityName)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetAbilityID(string abilityName) => bridge.ResolveAbility(abilityName);
```

<a id="helper-04f42cc1669b6a15"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetDirection`

Prüft die folgenden Bedingungen und liefert das gezeigte Ergebnis.

**Parameter:** `currentX`, `currentY`, `targetX`, `targetY`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3458`.

`private int GetDirection(int currentX, int currentY, int targetX, int targetY)`

**Ergebnis:** `int`.

**Ergebnis:** `6`; `2`; `4`; `0`; `5`; `1`.

**Bedingungen:** `targetX < currentX && targetY == currentY`; `targetX > currentX && targetY == currentY`; `targetX == currentX && targetY > currentY`; `targetX == currentX && targetY < currentY`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private int GetDirection(int currentX, int currentY, int targetX, int targetY)

        {

            if (targetX < currentX && targetY == currentY)

                return 6;

            else if (targetX > currentX && targetY == currentY)

                return 2;

            else if (targetX == currentX && targetY > currentY)

                return 4;

            else if (targetX == currentX && targetY < currentY)

                return 0;

            else if (targetX < currentX && targetY > currentY)

                return 5;

            else if (targetX > currentX && targetY < currentY)

                return 1;

            else if (targetX < currentX && targetY < currentY)

                return 7;

            else if (targetX > currentX && targetY > currentY)

                return 3;



            // The only remaining case is an already reached destination. Returning

            // north is harmless and keeps legacy callers from receiving a misleading

            // unsupported-route failure for valid coordinates.

            return 0;

        }
```

<a id="helper-04a2b27154ce40ba"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetDistance`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `x`, `y`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3573`.

`public int GetDistance(int x, int y)`

**Ergebnis:** `int`.

**Ergebnis:** `GetDistance(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), x, y)`.

**Aufrufe:** `GetDistance`, `bridge.GetX`, `bridge.GetY`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.GetDistance`](DE-Runtime-Helpers-8#helper-8ed60f2ac11541bb): `GetDistance(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), x, y)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](DE-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](DE-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetDistance(int x, int y) => GetDistance(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), x, y);
```

<a id="helper-06acf6150c9a526d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetJournalText`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `index`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5406`.

`public string GetJournalText(int index)`

**Ergebnis:** `string`.

**Ergebnis:** `selectedJournalEntry?.Text ?? string.Empty`.

**Aufrufe:** `SelectJournalEntry`, `ReadJournalSnapshot`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`](DE-Runtime-Helpers-F#helper-f235666fb4823fd4): `SelectJournalEntry(ReadJournalSnapshot(index))`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadJournalSnapshot`](DE-Runtime-Helpers-F#helper-f57873b3e2886c31): `ReadJournalSnapshot(index)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetJournalText(int index)

        {

            SelectJournalEntry(ReadJournalSnapshot(index));

            return selectedJournalEntry?.Text ?? string.Empty;

        }
```

<a id="helper-0218717cf47a5805"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetQuantity`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3736`.

`public int GetQuantity(string id)`

**Ergebnis:** `int`.

**Ergebnis:** `GetQuantity(GetObject(id))`.

**Aufrufe:** `GetQuantity`, `GetObject`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.GetQuantity`](DE-Runtime-Helpers-D#helper-db36dc7962fed657): `GetQuantity(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetQuantity(string id) => GetQuantity(GetObject(id));
```

<a id="helper-07f22fdbc32123e6"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetSerial`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3741`.

`public string GetSerial()`

**Ergebnis:** `string`.

**Ergebnis:** `NumberConversions.ToHex(bridge.Self)`.

**Aufrufe:** `NumberConversions.ToHex`.

**Aufrufe:**
- [`InjectionScript.Runtime.NumberConversions.ToHex`](DE-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetSerial() => NumberConversions.ToHex(bridge.Self);
```

<a id="helper-0c0c22656f1f763f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetStaticTiles`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `x`, `y`, `map`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6175`.

`public InjectionValue GetStaticTiles(InjectionValue x, InjectionValue y, InjectionValue map)`

**Ergebnis:** `InjectionValue`.

**Ergebnis:** `ToArray(bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)))`.

**Aufrufe:** `ToArray`, `bridge.GetStaticTiles`, `NumberConversions.ToInt`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.ToArray`](DE-Runtime-Helpers-C#helper-c195d1df47f93812): `ToArray(bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](DE-Runtime-Helpers-D#helper-dd71c8c75041b3cd): `bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(y)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(map)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetStaticTiles(InjectionValue x, InjectionValue y, InjectionValue map)

            => ToArray(bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

<a id="helper-0ffacfc2b4f045e4"></a>
## `InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`

Prüft die folgenden Bedingungen und liefert das gezeigte Ergebnis.

**Parameter:** `lines`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2521`.

`private InjectionValue GumpLinesResult(string[] lines)`

**Ergebnis:** `InjectionValue`.

**Ergebnis:** `StringArray(lines)`.

**Aufrufe:** `Array.Empty<string>`, `bridge.TextPrint`, `bridge.TextOpen`, `StringArray`.

**Bedingungen:** `lines == null`; `state.SilentMode == 0 && lines.Length > 0`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](DE-Runtime-Helpers-7#helper-7ea4efb7a9a3052c): `bridge.TextPrint(line ?? string.Empty)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](DE-Runtime-Helpers-1#helper-1a586c0558acf8ce): `bridge.TextOpen()`.
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](DE-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(lines)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private InjectionValue GumpLinesResult(string[] lines)

        {

            if (lines == null)

                lines = Array.Empty<string>();



            if (state.SilentMode == 0 && lines.Length > 0)

            {

                foreach (string line in lines)

                    bridge.TextPrint(line ?? string.Empty);

                bridge.TextOpen();

            }



            return StringArray(lines);

        }
```

<a id="helper-09adaceb2be61ed2"></a>
## `InjectionScript.Runtime.InjectionApiUO.InJournal`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `pattern`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5343`.

`public int InJournal(string pattern)`

**Ergebnis:** `int`.

**Ergebnis:** `InJournalCore(pattern, -1, ignoreCase: false)`.

**Aufrufe:** `InJournalCore`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournalCore`](DE-Runtime-Helpers-B#helper-be348883783d5ef9): `InJournalCore(pattern, -1, ignoreCase: false)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int InJournal(string pattern)

            => InJournalCore(pattern, -1, ignoreCase: false);
```

<a id="helper-0c02891ca0c0f4fa"></a>
## `InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `pattern`, `startTime`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5378`.

`public int InJournalBetweenTimes(string pattern, int startTime)`

**Ergebnis:** `int`.

**Ergebnis:** `InJournalBetweenTimesCore(pattern, startTime, CurrentJournalTime(), -1, ignoreCase: false)`.

**Aufrufe:** `InJournalBetweenTimesCore`, `CurrentJournalTime`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimesCore`](DE-Runtime-Helpers-B#helper-baa8378f0b60387c): `InJournalBetweenTimesCore(pattern, startTime, CurrentJournalTime(), -1, ignoreCase: false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CurrentJournalTime`](DE-Runtime-Helpers-8#helper-8d396f97bf6e0f77): `CurrentJournalTime()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int InJournalBetweenTimes(string pattern, int startTime)

            => InJournalBetweenTimesCore(pattern, startTime, CurrentJournalTime(), -1, ignoreCase: false);
```

<a id="helper-0c35a47d75a68f4f"></a>
## `InjectionScript.Runtime.InjectionApiUO.JournalTimer`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `index`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5413`.

`public int JournalTimer(int index)`

**Ergebnis:** `int`.

**Ergebnis:** `JournalEntryTime(index)`.

**Aufrufe:** `JournalEntryTime`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.JournalEntryTime`](DE-Runtime-Helpers-6#helper-6f9bab2b0df7c587): `JournalEntryTime(index)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int JournalTimer(int index) => JournalEntryTime(index);
```

<a id="helper-0153fb60b97570b9"></a>
## `InjectionScript.Runtime.InjectionApiUO.Msg`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `message`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5322`.

`public void Msg(string message)`

**Ergebnis:** `void`.

**Aufrufe:** `bridge.ServerPrint`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint`](DE-Runtime-Helpers-A#helper-a346bde8beea23df): `bridge.ServerPrint(message)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Msg(string message) => bridge.ServerPrint(message);
```

<a id="helper-0c56c2e0e2c64b21"></a>
## `InjectionScript.Runtime.InjectionApiUO.PlayWav`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `file`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5290`.

`public int PlayWav(string file)`

**Ergebnis:** `int`.

**Ergebnis:** `bridge.PlayWav(file)`.

**Aufrufe:** `bridge.PlayWav`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlayWav`](DE-Runtime-Helpers-C#helper-c05195e3122cc807): `bridge.PlayWav(file)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int PlayWav(string file) => bridge.PlayWav(file);
```

<a id="helper-0feaad28418eed56"></a>
## `InjectionScript.Runtime.InjectionApiUO.Poisoned`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3770`.

`public int Poisoned(InjectionValue id)`

**Ergebnis:** `int`.

**Ergebnis:** `bridge.Poisoned(GetObject(id))`.

**Aufrufe:** `bridge.Poisoned`, `GetObject`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](DE-Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Poisoned(InjectionValue id) => bridge.Poisoned(GetObject(id));
```

<a id="helper-02c64c37bac8c5c8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`

Prüft die folgenden Bedingungen und liefert das gezeigte Ergebnis.

**Parameter:** `component`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1108`.

`private int ReadPredictedCoordinate(int component)`

**Ergebnis:** `int`.

**Ergebnis:** `predicted.PredictedX`; `predicted.PredictedY`; `predicted.PredictedZ`; `predicted.PredictedDirection`; `bridge.GetX(self)`; `bridge.GetY(self)`.

**Aufrufe:** `bridge.GetX`, `bridge.GetY`, `bridge.GetZ`, `bridge.GetDir`, `nameof`.

**Bedingungen:** `bridge is IPredictedMovementBridge predicted`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](DE-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](DE-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](DE-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](DE-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private int ReadPredictedCoordinate(int component)

        {

            if (bridge is IPredictedMovementBridge predicted)

            {

                switch (component)

                {

                    case 0: return predicted.PredictedX;

                    case 1: return predicted.PredictedY;

                    case 2: return predicted.PredictedZ;

                    case 3: return predicted.PredictedDirection;

                }

            }

            else

            {

                // Compatibility with external bridges predating queued reads.

                int self = bridge.Self;

                switch (component)

                {

                    case 0: return bridge.GetX(self);

                    case 1: return bridge.GetY(self);

                    case 2: return bridge.GetZ(self);

                    case 3: return bridge.GetDir(self);

                }

            }

            throw new ArgumentOutOfRangeException(nameof(component));

        }
```

<a id="helper-00f440995d134e92"></a>
## `InjectionScript.Runtime.InjectionApiUO.SelectGump`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3227`.

`public void SelectGump(InjectionValue id)`

**Ergebnis:** `void`.

**Aufrufe:** `bridge.SelectGump`, `NumberConversions.ToInt`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump`](DE-Runtime-Helpers-7#helper-75060c8b443810f6): `bridge.SelectGump(NumberConversions.ToInt(id))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void SelectGump(InjectionValue id) => bridge.SelectGump(NumberConversions.ToInt(id));
```

<a id="helper-0a794b39fdce483e"></a>
## `InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `serial`, `gumpId`, `triggerId`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3221`.

`public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId)`

**Ergebnis:** `int`.

**Ergebnis:** `bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId))`.

**Aufrufe:** `bridge.SendGumpSelect`, `NumberConversions.ToInt`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`](DE-Runtime-Helpers-1#helper-1e8f154c5b817182): `bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(serial)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(gumpId)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(triggerId)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId)

            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId));
```

<a id="helper-0001c359ff180853"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetShowZ`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `stateValue`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6337`.

`public void SetShowZ(InjectionValue stateValue)`

**Ergebnis:** `void`.

**Aufrufe:** `NumberConversions.ToInt`.

**Aufrufe:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(stateValue)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void SetShowZ(InjectionValue stateValue) => showZ = NumberConversions.ToInt(stateValue) != 0 ? 1 : 0;
```

<a id="helper-0b33b8a261f4e332"></a>
## `InjectionScript.Runtime.InjectionApiUO.Target`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `targetKey`, `target`, `targetType`, `type`, `x`, `y`, `z`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4277`.

`public void Target(

            InjectionValue targetKey,

            InjectionValue target,

            InjectionValue targetType,

            InjectionValue type,

            InjectionValue x,

            InjectionValue y,

            InjectionValue z

        )`

**Ergebnis:** `void`.

**Aufrufe:** `NumberConversions.ToInt`, `selector.Equals`, `TryGetObject`, `bridge.Target`, `ResolveType`.

**Bedingungen:** `targetTypeValue == 0 && !selector.Equals("ground", StringComparison.OrdinalIgnoreCase)`.

**Aufrufe:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(targetType)`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](DE-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(target, out serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Target`](DE-Runtime-Helpers-A#helper-a8684079cf6de9b7): `bridge.Target ( NumberConversions.ToInt(targetKey), serial, targetTypeValue, ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z) )`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(targetKey)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(y)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(z)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Target

        (

            InjectionValue targetKey,

            InjectionValue target,

            InjectionValue targetType,

            InjectionValue type,

            InjectionValue x,

            InjectionValue y,

            InjectionValue z

        )

        {

            int targetTypeValue = NumberConversions.ToInt(targetType);

            string selector = target.Kind == InjectionValueKind.String ? target.String : string.Empty;

            int serial = 0;



            if (targetTypeValue == 0 && !selector.Equals("ground", StringComparison.OrdinalIgnoreCase))

                TryGetObject(target, out serial);



            bridge.Target

            (

                NumberConversions.ToInt(targetKey),

                serial,

                targetTypeValue,

                ResolveType(type),

                NumberConversions.ToInt(x),

                NumberConversions.ToInt(y),

                NumberConversions.ToInt(z)

            );

        }
```

<a id="helper-0673761e99013dfe"></a>
## `InjectionScript.Runtime.InjectionApiUO.TerminateAll`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5913`.

`public void TerminateAll()`

**Ergebnis:** `void`.

**Aufrufe:** `bridge.Terminate`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Terminate`](DE-Runtime-Helpers-9#helper-95d64ec97c642bfc): `bridge.Terminate("all")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void TerminateAll() => bridge.Terminate("all");
```

<a id="helper-009cc8c5e186a5b0"></a>
## `InjectionScript.Runtime.InjectionApiUO.TextClear`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5319`.

`public void TextClear()`

**Ergebnis:** `void`.

**Aufrufe:** `bridge.TextClear`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](DE-Runtime-Helpers-4#helper-488d2e1c9f8a315a): `bridge.TextClear()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void TextClear() => bridge.TextClear();
```

<a id="helper-0f7ee75cbf4705e0"></a>
## `InjectionScript.Runtime.InjectionApiUO.TicksSpell`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3359`.

`public int TicksSpell()`

**Ergebnis:** `int`.

**Ergebnis:** `ticksSpell`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int TicksSpell() => ticksSpell;
```

<a id="helper-08d0c1fed024f5dd"></a>
## `InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2452`.

`private void UpdateConnectionState()`

**Ergebnis:** `void`.

**Aufrufe:** `connectionTimes.GetConnectionTimes`, `bridge.IsOnline`.

**Bedingungen:** `bridge is IApiConnectionTimesBridge connectionTimes`; `state.LastConnectionState == online`; `online != 0`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](DE-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private void UpdateConnectionState()

        {

            if (bridge is IApiConnectionTimesBridge connectionTimes)

            {

                // Never infer a session event from a script's first observation.

                // A pause can span both disconnect and login without an offline query.

                ApiConnectionTimes times = connectionTimes.GetConnectionTimes();

                state.ConnectedTime = times.Connected;

                state.DisconnectedTime = times.Disconnected;

                return;

            }



            // Compatibility for external hosts without session-owned timestamps.

            int online = bridge.IsOnline() != 0 ? 1 : 0;

            if (state.LastConnectionState == online)

                return;

            state.LastConnectionState = online;

            if (online != 0) state.ConnectedTime = timeSource.Now;

            else state.DisconnectedTime = timeSource.Now;

        }
```

<a id="helper-0d345d055a27ec35"></a>
## `InjectionScript.Runtime.InjectionApiUO.UpdateObject`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3934`.

`public void UpdateObject(InjectionValue id)`

**Ergebnis:** `void`.

**Aufrufe:** `bridge.UpdateObject`, `GetObject`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UpdateObject`](DE-Runtime-Helpers-9#helper-92590b11e4e0afa5): `bridge.UpdateObject(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void UpdateObject(InjectionValue id) => bridge.UpdateObject(GetObject(id));
```

<a id="helper-07761552562c6d2e"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4170`.

`public void WaitTargetObject(int id)`

**Ergebnis:** `void`.

**Aufrufe:** `bridge.WaitTargetObject`, `Timer`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](DE-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](DE-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(int id)

        {

            bridge.WaitTargetObject(id);

            ticksTarget = Timer();

        }
```

<a id="helper-0ea55e88db2a87cd"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetType`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `type`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4212`.

`public void WaitTargetType(InjectionValue type)`

**Ergebnis:** `void`.

**Aufrufe:** `WaitTargetType`, `ResolveType`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetType`](DE-Runtime-Helpers-4#helper-4cb2d937f897bccb): `WaitTargetType(ResolveType(type), -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetType(InjectionValue type) => WaitTargetType(ResolveType(type), -1);
```

<a id="helper-0b888612bd2babbf"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitWithEvents`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `milliseconds`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6082`.

`private void WaitWithEvents(int milliseconds)`

**Ergebnis:** `void`.

**Aufrufe:** `Math.Max`, `injectionApi.Wait`, `DispatchLegacyEvents`, `Math.Min`.

**Bedingungen:** `remaining == 0`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApi.Wait`](DE-Runtime-Helpers-D#helper-de2029192bb5e4e4): `injectionApi.Wait(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.DispatchLegacyEvents`](DE-Runtime-Helpers-C#helper-cb2465bf4d86e068): `DispatchLegacyEvents()`.
- [`InjectionScript.Runtime.InjectionApi.Wait`](DE-Runtime-Helpers-D#helper-de2029192bb5e4e4): `injectionApi.Wait(slice)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private void WaitWithEvents(int milliseconds)

        {

            int remaining = Math.Max(0, milliseconds);

            if (remaining == 0)

            {

                injectionApi.Wait(0);

                DispatchLegacyEvents();

                return;

            }



            while (remaining > 0)

            {

                int slice = Math.Min(remaining, 25);

                injectionApi.Wait(slice);

                remaining -= slice;

                DispatchLegacyEvents();

            }

        }
```

<a id="helper-01fb22d147b142b3"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [FindList]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:304`.

`values`

**Ergebnis:** `values`.

**Ergebnis:** `new InjectionValue(CompactFindList(values))`.

**Aufrufe:** `CompactFindList`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindList`](DE-Runtime-Helpers-5#helper-55ef4e16209080a1): `CompactFindList(values)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindList(values))
```

<a id="helper-0105e30390d979e5"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [FollowersMax]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1049`.

**Ergebnis:** `bridge.FollowersMax`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](DE-Runtime-Helpers-1#helper-1c8085a541f4961e): `bridge.FollowersMax`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.FollowersMax
```

<a id="helper-09d7118f6bce9dfb"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetEnergyResist]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1046`.

**Ergebnis:** `bridge.EnergyResistance`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](DE-Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.EnergyResistance
```

<a id="helper-0d404dcbaea10516"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxMana]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1027`.

**Ergebnis:** `bridge.MaxMana`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxMana`](DE-Runtime-Helpers-7#helper-761d2d1a6c5d63f8): `bridge.MaxMana`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxMana
```

<a id="helper-022aa6993b293706"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetRace]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1050`.

**Ergebnis:** `bridge.Race`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Race`](DE-Runtime-Helpers-7#helper-7b5a3501085f9747): `bridge.Race`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.Race
```

<a id="helper-0410b28080c2b41c"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStrength]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1030`.

**Ergebnis:** `bridge.Strength`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](DE-Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.Strength
```

<a id="helper-0655e39bb02ac95f"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [MaxStamina]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1029`.

**Ergebnis:** `bridge.MaxStamina`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`](DE-Runtime-Helpers-A#helper-a792123dee121e06): `bridge.MaxStamina`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxStamina
```

<a id="helper-045fc96bd5074114"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Ergebnis:** `getter(bridge.Self)`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-00d4e9f87cda2172"></a>
## `InjectionScript.Runtime.InjectionRuntime.IsRemainderTextCommand`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `command`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeConsoleDispatch.cs:262`.

`private static bool IsRemainderTextCommand(string command)`

**Ergebnis:** `bool`.

**Aufrufe:** `command.Equals`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private static bool IsRemainderTextCommand(string command) =>
            command.Equals("Msg", StringComparison.OrdinalIgnoreCase)
            || command.Equals("Say", StringComparison.OrdinalIgnoreCase)
            || command.Equals("Print", StringComparison.OrdinalIgnoreCase)
            || command.Equals("ConsolePrint", StringComparison.OrdinalIgnoreCase)
            || command.Equals("TextPrint", StringComparison.OrdinalIgnoreCase);
```

<a id="helper-0b3f76ceeb560c2f"></a>
## `InjectionScript.Runtime.NativeSubrutineDefinition.Call`

Prüft die folgenden Bedingungen und liefert das gezeigte Ergebnis.

**Parameter:** `argumentValues`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeSubrutineDefinition.cs:312`.

`public InjectionValue Call(InjectionValue[] argumentValues)`

**Ergebnis:** `InjectionValue`.

**Ergebnis:** `variadicSubrutine(argumentValues)`; `injVal`; `new InjectionValue(returnValue, subrutine.Method.ReturnType)`.

**Aufrufe:** `variadicSubrutine`, `argumentValues[i].ConvertTo`, `subrutine.DynamicInvoke`, `ExceptionDispatchInfo.Capture(ex.InnerException).Throw`, `ExceptionDispatchInfo.Capture`.

**Bedingungen:** `argumentValues.Length != parameterKinds.Length`; `variadicSubrutine != null`; `returnValue is InjectionValue injVal`; `ex.InnerException is OperationCanceledException`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionValue.ConvertTo`](DE-Runtime-Helpers-D#helper-d49ac42dff61a3a7): `argumentValues[i].ConvertTo(parameterKinds[i])`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue Call(InjectionValue[] argumentValues)

        {

            if (argumentValues.Length != parameterKinds.Length)

                throw new NativeSubrutineException($"Mismatch of argument ({argumentValues.Length}) and parameters ({parameterKinds.Length}) count and parameters for {Name}.");



            if (variadicSubrutine != null)

                return variadicSubrutine(argumentValues);



            object[] args = new object[argumentValues.Length];

            for (int i = 0; i < argumentValues.Length; i++)

                args[i] = argumentValues[i].ConvertTo(parameterKinds[i]);



            try

            {

                var returnValue = subrutine.DynamicInvoke(args);

                if (returnValue is InjectionValue injVal)

                    return injVal;



                return new InjectionValue(returnValue, subrutine.Method.ReturnType);

            }

            catch (TargetInvocationException ex)

            {

                if (ex.InnerException is OperationCanceledException)

                    ExceptionDispatchInfo.Capture(ex.InnerException).Throw();

                if (ex.InnerException != null)

                    throw new NativeSubrutineException(ex.InnerException.Message, ex.InnerException);

                else

                    throw;

            }

        }
```

<a id="helper-01fdb791c0805bea"></a>
## `InjectionScript.Runtime.State.NamedIgnoreLists.Remove`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `name`, `type`, `hue`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs:44`.

`public void Remove(string name, int? type = null, int? hue = null)`

**Ergebnis:** `void`.

**Aufrufe:** `RequireName`, `Normalize`, `lists.Remove`, `lists.TryGetValue`, `filter.Rules.Where`.

**Bedingungen:** `type.HasValue`; `hue.HasValue`; `!type.HasValue`; `lists.TryGetValue(name, out var filter)`.

**Aufrufe:**
- [`InjectionScript.Runtime.State.NamedIgnoreLists.RequireName`](DE-Runtime-Helpers-6#helper-67350b39123cd76a): `RequireName(name)`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Normalize`](DE-Runtime-Helpers-5#helper-50fb9b692ded48f1): `Normalize(type.Value)`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Normalize`](DE-Runtime-Helpers-5#helper-50fb9b692ded48f1): `Normalize(hue.Value)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Remove(string name, int? type = null, int? hue = null)
        {
            name = RequireName(name);
            if (type.HasValue) type = Normalize(type.Value);
            if (hue.HasValue) hue = Normalize(hue.Value);
            lock (sync)
            {
                if (!type.HasValue) lists.Remove(name);
                else if (lists.TryGetValue(name, out var filter))
                    lists[name] = new IgnoreTypeFilter(filter.Rules.Where(rule => rule.Type != type.Value
                        || hue.HasValue && rule.Hue != hue.Value));
            }
        }
```
