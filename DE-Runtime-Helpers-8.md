[Українська](Runtime-Helpers-8) · [Русский](RU-Runtime-Helpers-8) · [English](EN-Runtime-Helpers-8) · [Deutsch](DE-Runtime-Helpers-8) · [Français](FR-Runtime-Helpers-8) · [Italiano](IT-Runtime-Helpers-8) · [Español](ES-Runtime-Helpers-8) · [繁體中文](ZH-TW-Runtime-Helpers-8) · [日本語](JA-Runtime-Helpers-8) · [한국어](KO-Runtime-Helpers-8)

# Hilfsfunktionen 8

Interner Implementierungscode; kein eigenständiges Skript.

<a id="helper-8072c760856f7bb8"></a>
## `ClassicUO.CSharp.CSharpCallbacks.Exists`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string name`

**Quelle:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:136`.

`public bool Exists(string name)`

**Ergebnis:** `bool`.

**Aufrufe:**

- `Verify`
- `routines.ContainsKey`
- `(name ?? "").Trim`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public bool Exists(string name) { Verify(); lock (sync) return routines.ContainsKey((name ?? "").Trim()); }
```


<a id="helper-89cbe387e77a228d"></a>
## `ClassicUO.Game.GameActions.Print`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `World world, string message, ushort hue = 946, MessageType type = MessageType.Regular, byte font = 3, bool unicode = true`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:481`.

`public static void Print(World world, string message, ushort hue = 946, MessageType type = MessageType.Regular, byte font = 3, bool unicode = true)`

**Ergebnis:** `void`.

**Bedingungen:**

- `systemChat != null && !systemChat.IsDisposed
                && SystemChatControl.NeedsDirectViewportFallback(messageSequence, systemChat.MessageSequence)`

**Aufrufe:**

- `NormalizeLocalDisplayFont`
- `ShouldTrackLocalViewportLine`
- `Print`
- `SystemChatControl.NeedsDirectViewportFallback`
- `systemChat.AddLineIfSequenceUnchanged`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public static void Print(World world, string message, ushort hue = 946, MessageType type = MessageType.Regular, byte font = 3, bool unicode = true)
        {
            NormalizeLocalDisplayFont(message, ref font, ref unicode);

            SystemChatControl systemChat = ShouldTrackLocalViewportLine(type) ? UIManager.SystemChat : null;
            long messageSequence = systemChat?.MessageSequence ?? -1;

            Print
            (
                world,
                null,
                message,
                hue,
                type,
                font,
                unicode
            );

            // MessageManager normally delivers local Regular/System lines
            // synchronously to SystemChatControl. If a profile/filter combination did not add the
            // line, put it directly into the same in-world viewport control.
            // The sequence check prevents duplicate lines on the normal route.
            if (systemChat != null && !systemChat.IsDisposed
                && SystemChatControl.NeedsDirectViewportFallback(messageSequence, systemChat.MessageSequence))
            {
                systemChat.AddLineIfSequenceUnchanged(messageSequence, message, font, hue, unicode);
            }
        }
```


<a id="helper-874ad1f13e963f10"></a>
## `ClassicUO.Game.GameActions.Rename`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `uint serial, string name`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:817`.

`public static void Rename(uint serial, string name)`

**Ergebnis:** `void`.

**Aufrufe:**

- `Socket.Send_RenameRequest`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public static void Rename(uint serial, string name)
        {
            Socket.Send_RenameRequest(serial, name);
        }
```


<a id="helper-86bd223c571d45dd"></a>
## `ClassicUO.Game.GameActions.RequestPartyAccept`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `uint serial`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:542`.

`public static void RequestPartyAccept(uint serial)`

**Ergebnis:** `void`.

**Aufrufe:**

- `Socket.Send_PartyAccept`
- `UIManager.GetGump<PartyInviteGump>`
- `.Dispose`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public static void RequestPartyAccept(uint serial)
        {
            Socket.Send_PartyAccept(serial);

            UIManager.GetGump<PartyInviteGump>()?.Dispose();
        }
```


<a id="helper-847707134f53f931"></a>
## `ClassicUO.Game.GameActions.ShouldTrackLocalViewportLine`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `MessageType type`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:388`.

`internal static bool ShouldTrackLocalViewportLine(MessageType type)`

**Ergebnis:** `bool`.

**Aufrufe:**

—

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
internal static bool ShouldTrackLocalViewportLine(MessageType type) =>
            type == MessageType.Regular || type == MessageType.System;
```


<a id="helper-8ecb763de5c4133f"></a>
## `ClassicUO.Game.GameActions.ToggleWarMode`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `PlayerMobile player`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:25`.

`public static void ToggleWarMode(PlayerMobile player)`

**Ergebnis:** `void`.

**Aufrufe:**

- `RequestWarMode`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public static void ToggleWarMode(PlayerMobile player)
        {
            RequestWarMode(player, !player.InWarMode);
        }
```


<a id="helper-81fd871a61dae74c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:154`.

`public int Backpack`

**Ergebnis:** `int`.

**Aufrufe:**

- `Invoke`
- `player.FindItemByLayer`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Backpack => Invoke(() => _world.Player is { IsDestroyed: false } player

            ? unchecked((int)(player.FindItemByLayer(Layer.Backpack)?.Serial ?? 0)) : 0);
```


<a id="helper-8cd1cf66093f5349"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string profileName, string shardName, string characterName`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:521`.

`public int ChangeProfileSelection(string profileName, string shardName, string characterName)`

**Ergebnis:** `int`.

**Bedingungen:**

- `_world.SessionControl != null`
- `NetClient.Socket.IsConnected || NetClient.Socket.IsConnecting || _world.InGame`
- `_manager.RunningScriptCount > 1`
- `string.IsNullOrWhiteSpace(profileName)`

**Aufrufe:**

- `Invoke`
- `ReportStatus`
- `string.IsNullOrWhiteSpace`
- `shardName.Trim`
- `ProfileManager.TryResolveProfileCharacter`
- `profileName.Trim`
- `characterName.Trim`
- `ProfileManager.SaveCurrentProfile`
- `ProfileManager.UnLoadProfile`
- `Settings.GlobalSettings.Save`
- `LastCharacterManager.OverrideLastCharacter`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int ChangeProfileSelection(string profileName, string shardName, string characterName) => Invoke(() =>

        {

            if (_world.SessionControl != null)

            {

                ReportStatus("Choose another profile in ClassicUO Manager. A running session keeps its own profile.");

                return -2;

            }

            if (NetClient.Socket.IsConnected || NetClient.Socket.IsConnecting || _world.InGame)

                return -2;

            if (_manager.RunningScriptCount > 1)

                return -3;

            if (string.IsNullOrWhiteSpace(profileName))

                return -4;



            string targetShard = !string.IsNullOrWhiteSpace(shardName)

                ? shardName.Trim()

                : !string.IsNullOrWhiteSpace(ProfileManager.CurrentProfile?.ServerName)

                    ? ProfileManager.CurrentProfile.ServerName

                    : !string.IsNullOrWhiteSpace(_world.ServerName) && _world.ServerName != "_"

                        ? _world.ServerName

                        : Settings.GlobalSettings.LastServerName;

            if (string.IsNullOrWhiteSpace(targetShard))

                return -4;



            if (!ProfileManager.TryResolveProfileCharacter(targetShard, profileName.Trim(), out string storedCharacter))

                return -4;



            string targetCharacter = !string.IsNullOrWhiteSpace(characterName)

                ? characterName.Trim()

                : storedCharacter;



            ProfileManager.SaveCurrentProfile();

            ProfileManager.UnLoadProfile();

            Settings.GlobalSettings.LastServerName = targetShard;

            Settings.GlobalSettings.Save();

            if (!string.IsNullOrWhiteSpace(targetCharacter))

                LastCharacterManager.OverrideLastCharacter(targetCharacter, false);

            return 0;

        });
```


<a id="helper-8f06eadea671866c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponsePresent`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:931`.

`public int ClientTargetResponsePresent()`

**Ergebnis:** `int`.

**Aufrufe:**

—

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int ClientTargetResponsePresent() => _clientTargetResponsePresent ? 1 : 0;
```


<a id="helper-8f8f96c321639b24"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseGumpUnsafe`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Gump gump`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3123`.

`private void CloseGumpUnsafe(Gump gump)`

**Ergebnis:** `void`.

**Bedingungen:**

- `gump?.CanCloseWithRightClick == true`
- `ReferenceEquals(_selectedServerGump, gump)`

**Aufrufe:**

- `gump.Dispose`
- `ReferenceEquals`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private void CloseGumpUnsafe(Gump gump)

        {

            if (gump?.CanCloseWithRightClick == true)

            {

                gump.Dispose();

                if (ReferenceEquals(_selectedServerGump, gump))

                    _selectedServerGump = null;

            }

        }
```


<a id="helper-8fc98d218995ad68"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int layer, int id`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2213`.

`public int Equip(int layer, int id)`

**Ergebnis:** `int`.

**Aufrufe:**

- `Invoke`
- `TryEquipItem`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Equip(int layer, int id) => Invoke(() => TryEquipItem(layer, id));
```


<a id="helper-8487d2f608321491"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEasyUO`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int number`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3380`.

`public string GetEasyUO(int number)`

**Ergebnis:** `string`.

**Bedingungen:**

- `!OperatingSystem.IsWindows()`

**Aufrufe:**

- `OperatingSystem.IsWindows`
- `Registry.CurrentUser.OpenSubKey`
- `.GetValue`
- `number.ToString`
- `.ToString`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetEasyUO(int number)

        {

            if (!OperatingSystem.IsWindows())

            {

                return string.Empty;

            }

            using RegistryKey key = Registry.CurrentUser.OpenSubKey(@"Software\EasyUO", false);

            return key?.GetValue(number.ToString(CultureInfo.InvariantCulture))?.ToString()

                ?? key?.GetValue("*" + number.ToString(CultureInfo.InvariantCulture))?.ToString()

                ?? string.Empty;

        }
```


<a id="helper-812b8fce4650610a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastContainer`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:273`.

`public int GetLastContainer()`

**Ergebnis:** `int`.

**Aufrufe:**

- `Invoke`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetLastContainer() => Invoke(() => (int)_world.LastContainer);
```


<a id="helper-85a5bc26826c730b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int id`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:329`.

`public string GetName(int id)`

**Ergebnis:** `string`.

**Aufrufe:**

- `Invoke`
- `_world.Get`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```


<a id="helper-81fff8c572040f2d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptsList`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:319`.

`public int[] GetScriptsList()`

**Ergebnis:** `int[]`.

**Aufrufe:**

- `_manager.GetScriptsList`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int[] GetScriptsList() => _manager.GetScriptsList();
```


<a id="helper-8dde0acad3ce0eab"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatJoin`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string channel`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1735`.

`public void GlobalChatJoin(string channel)`

**Ergebnis:** `void`.

**Aufrufe:**

- `Invoke`
- `NetClient.Socket.Send_ChatJoinCommand`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void GlobalChatJoin(string channel) => Invoke(() => NetClient.Socket.Send_ChatJoinCommand(channel ?? string.Empty));
```


<a id="helper-812e9f307547c72b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InJournalEx`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string pattern, int limit, bool ignoreCase`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2116`.

`public int InJournalEx(string pattern, int limit, bool ignoreCase)`

**Ergebnis:** `int`.

**Aufrufe:**

- `FindJournal`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int InJournalEx(string pattern, int limit, bool ignoreCase)

            => FindJournal(pattern, null, null, limit, false, ignoreCase);
```


<a id="helper-88b67d2b832dbfba"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsContainer`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int id`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:246`.

`public int IsContainer(int id)`

**Ergebnis:** `int`.

**Aufrufe:**

- `Invoke`
- `_world.Get`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int IsContainer(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.ItemData.IsContainer == true ? 1 : 0);
```


<a id="helper-83a7a9a92f5dce8e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int id`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:251`.

`public int IsHouse(int id)`

**Ergebnis:** `int`.

**Aufrufe:**

- `Invoke`
- `_world.Get`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int IsHouse(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.IsMulti == true ? 1 : 0);
```


<a id="helper-8578db0117182c4c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTreeTile`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int x, int y`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:674`.

`public int IsTreeTile(int x, int y)`

**Ergebnis:** `int`.

**Aufrufe:**

- `Invoke`
- `AnyTileAt`
- `StaticFilters.IsTree`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int IsTreeTile(int x, int y) => Invoke(() => AnyTileAt(x, y, tile =>

            tile is Static or Multi && StaticFilters.IsTree(tile.Graphic, out _)) ? 1 : 0);
```


<a id="helper-873267b0dfd86703"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsWarMode`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int id`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2291`.

`public int IsWarMode(int id)`

**Ergebnis:** `int`.

**Aufrufe:**

- `Invoke`
- `_world.Get`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int IsWarMode(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.InWarMode == true ? 1 : 0);
```


<a id="helper-8ebb5cf079577d68"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindMobile`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Mobile mobile, HashSet<ushort> wantedTypes, HashSet<ushort> wantedColors, int range, IgnoreTypeFilter ignoredTypes`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4135`.

`private bool MatchesFindMobile(Mobile mobile, HashSet<ushort> wantedTypes, HashSet<ushort> wantedColors, int range, IgnoreTypeFilter ignoredTypes)`

**Ergebnis:** `bool`.

**Aufrufe:**

- `IsSelfMobile`
- `MatchesFindIdentity`
- `MatchesFindMobileRange`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private bool MatchesFindMobile(Mobile mobile, HashSet<ushort> wantedTypes, HashSet<ushort> wantedColors, int range, IgnoreTypeFilter ignoredTypes)

        {

            return !IsSelfMobile(mobile)

                && MatchesFindIdentity(mobile, wantedTypes, wantedColors, ignoredTypes)

                && MatchesFindMobileRange(mobile, range);

        }
```


<a id="helper-84a5017954c13902"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenContainer`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int id, int delay`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1495`.

`public void OpenContainer(int id, int delay)`

**Ergebnis:** `void`.

**Bedingungen:**

- `delay > 0`

**Aufrufe:**

- `UseObject`
- `Wait`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void OpenContainer(int id, int delay)

        {

            UseObject(id);

            if (delay > 0)

            {

                Wait(delay);

            }

        }
```


<a id="helper-8981d83be496a9f8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintFormattedJournal`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `text`, `textColorRgb`, `backgroundColorRgb`, `fontSize`, `fontName`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1862`.

`public void PrintFormattedJournal(string text, int textColorRgb, int backgroundColorRgb,

            int fontSize, string fontName)`

**Ergebnis:** `void`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeinvoke): `Invoke(() => { using var journalContext = new JournalMessageContext("script"); text ??= string.Empty; int effectivePointSize = Math.Clamp(fontSize <= 0 ? 10 : fontSize, 4, 72); string effectiveFontName = string.IsNullOrWhiteSpace(fontName) ? "Consolas" : fontName.Trim(); uint textArgb = 0xFF000000u | (unchecked((uint)textColorRgb) & 0x00FFFFFFu); ushort hue = ClientFontManager.FindNearestUoHue(textArgb); // ClassicUO's in-world system chat uses UO font IDs rather than arbitrary // desktop point sizes. Map the requested point size to a stable UO font // index while retaining the exact Stealth formatting request in IDE output. byte uoFont = (byte)Math.Clamp((effectivePointSize + 1) / 3, 0, byte.MaxValue); GameActions.Print(_world, text, hue, SCRIPT_PRINT_MESSAGE_TYPE, uoFont, true); string background = backgroundColorRgb < 0 ? "default" : $"#{(unchecked((uint)backgroundColorRgb) & 0x00FFFFFFu):X6}"; _manager.AppendIdeOutput(_scriptKey, $"UO.AddToSystemJournalEx [text=#{(textArgb & 0x00FFFFFFu):X6}; bg={background}; " + $"font='{effectiveFontName}' {effectivePointSize}pt; uoFont={uoFont}; hue=0x{hue:X4}] {text}"); ReportStatus($"UO.AddToSystemJournalEx formatted journal line: {effectiveFontName} " + $"{effectivePointSize}pt, background {background}"); })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeinvoke): `Invoke(() => { using var journalContext = new JournalMessageContext("script"); text ??= string.Empty; int effectivePointSize = Math.Clamp(fontSize <= 0 ? 10 : fontSize, 4, 72); string effectiveFontName = string.IsNullOrWhiteSpace(fontName) ? "Consolas" : fontName.Trim(); uint textArgb = 0xFF000000u | (unchecked((uint)textColorRgb) & 0x00FFFFFFu); ushort hue = ClientFontManager.FindNearestUoHue(textArgb); // ClassicUO's in-world system chat uses UO font IDs rather than arbitrary // desktop point sizes. Map the requested point size to a stable UO font // index while retaining the exact Stealth formatting request in IDE output. byte uoFont = (byte)Math.Clamp((effectivePointSize + 1) / 3, 0, byte.MaxValue); GameActions.Print(_world, text, hue, SCRIPT_PRINT_MESSAGE_TYPE, uoFont, true); string background = backgroundColorRgb < 0 ? "default" : $"#{(unchecked((uint)backgroundColorRgb) & 0x00FFFFFFu):X6}"; _manager.AppendIdeOutput(_scriptKey, $"UO.AddToSystemJournalEx [text=#{(textArgb & 0x00FFFFFFu):X6}; bg={background}; " + $"font='{effectiveFontName}' {effectivePointSize}pt; uoFont={uoFont}; hue=0x{hue:X4}] {text}"); ReportStatus($"UO.AddToSystemJournalEx formatted journal line: {effectiveFontName} " + $"{effectivePointSize}pt, background {background}"); })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.GameActions.Print`](DE-Runtime-Helpers-8#classicuogamegameactionsprint): `GameActions.Print(_world, text, hue, SCRIPT_PRINT_MESSAGE_TYPE, uoFont, true)`.
- [`ClassicUO.Game.Managers.YokoInjectionManager.AppendIdeOutput`](DE-Runtime-Helpers-7#classicuogamemanagersyokoinjectionmanagerappendideoutput): `_manager.AppendIdeOutput(_scriptKey, $"UO.AddToSystemJournalEx [text=#{(textArgb & 0x00FFFFFFu):X6}; bg={background}; " + $"font='{effectiveFontName}' {effectivePointSize}pt; uoFont={uoFont}; hue=0x{hue:X4}] {text}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReportStatus`](DE-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgereportstatus): `ReportStatus($"UO.AddToSystemJournalEx formatted journal line: {effectiveFontName} " + $"{effectivePointSize}pt, background {background}")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void PrintFormattedJournal(string text, int textColorRgb, int backgroundColorRgb,
            int fontSize, string fontName) => Invoke(() =>
        {
            using var journalContext = new JournalMessageContext("script", nextScript: _scriptKey);
            text ??= string.Empty;
            int effectivePointSize = Math.Clamp(fontSize <= 0 ? 10 : fontSize, 4, 72);
            string effectiveFontName = string.IsNullOrWhiteSpace(fontName) ? "Consolas" : fontName.Trim();
            uint textArgb = 0xFF000000u | (unchecked((uint)textColorRgb) & 0x00FFFFFFu);
            ushort hue = ClientFontManager.FindNearestUoHue(textArgb);

            // ClassicUO's in-world system chat uses UO font IDs rather than arbitrary
            // desktop point sizes. Map the requested point size to a stable UO font
            // index while retaining the exact Stealth formatting request in IDE output.
            byte uoFont = (byte)Math.Clamp((effectivePointSize + 1) / 3, 0, byte.MaxValue);
            GameActions.Print(_world, text, hue, SCRIPT_PRINT_MESSAGE_TYPE, uoFont, true);

            string background = backgroundColorRgb < 0
                ? "default"
                : $"#{(unchecked((uint)backgroundColorRgb) & 0x00FFFFFFu):X6}";
            _manager.AppendIdeOutput(_scriptKey,
                $"UO.AddToSystemJournalEx [text=#{(textArgb & 0x00FFFFFFu):X6}; bg={background}; "
                + $"font='{effectiveFontName}' {effectivePointSize}pt; uoFont={uoFont}; hue=0x{hue:X4}] {text}", alreadyInJournal: true);
            ReportStatus($"UO.AddToSystemJournalEx formatted journal line: {effectiveFontName} "
                + $"{effectivePointSize}pt, background {background}");
        });
```

<a id="helper-86693446ce07994f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RenameMobile`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int mobileId, string name`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:297`.

`public void RenameMobile(int mobileId, string name)`

**Ergebnis:** `void`.

**Aufrufe:**

- `Invoke`
- `GameActions.Rename`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void RenameMobile(int mobileId, string name) => Invoke(() => GameActions.Rename((uint)mobileId, name ?? string.Empty));
```


<a id="helper-8bbd2de8d27cc8d9"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Salute`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1582`.

`public void Salute()`

**Ergebnis:** `void`.

**Aufrufe:**

- `Invoke`
- `GameActions.EmoteAction`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Salute() => Invoke(() => GameActions.EmoteAction("salute"));
```


<a id="helper-8bd8b705484ddc52"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Say`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string message`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1567`.

`public void Say(string message)`

**Ergebnis:** `void`.

**Aufrufe:**

- `SendServerSpeech`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Say(string message) => SendServerSpeech("UO.Say", message);
```


<a id="helper-8489c61cbb8d66e4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int triggerId`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2993`.

`public int SendGumpSelect(int triggerId)`

**Ergebnis:** `int`.

**Aufrufe:**

- `Invoke`
- `ServerGumpsUnsafe().LastOrDefault`
- `ServerGumpsUnsafe`
- `SendGumpButtonUnsafe`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(int triggerId) => Invoke(() =>

        {

            Gump gump = _selectedServerGump != null && !_selectedServerGump.IsDisposed

                ? _selectedServerGump : ServerGumpsUnsafe().LastOrDefault();

            return SendGumpButtonUnsafe(gump, triggerId, "no active server gump");

        });
```


<a id="helper-8a6e36f69d4d46ac"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindVertical`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int distance`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:206`.

`public void SetFindVertical(int distance)`

**Ergebnis:** `void`.

**Aufrufe:**

- `Math.Clamp`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void SetFindVertical(int distance) => State.FindVertical = Math.Clamp(distance, 0, 120);
```


<a id="helper-8b45c5b28accf6aa"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int index, string text`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2204`.

`public void SetJournalLine(int index, string text)`

**Ergebnis:** `void`.

**Bedingungen:**

- `entry != null`

**Aufrufe:**

- `Invoke`
- `GetJournalEntryUnsafe`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void SetJournalLine(int index, string text) => Invoke(() =>

        {

            JournalEntry entry = GetJournalEntryUnsafe(index);

            if (entry != null)

            {

                entry.Text = text ?? string.Empty;

            }

        });
```


<a id="helper-86f8746f23acdc2f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSpeechFilter`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int enabled`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3979`.

`public void SetSpeechFilter(int enabled)`

**Ergebnis:** `void`.

**Aufrufe:**

- `Invoke`
- `_manager.SetSpeechFilter`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void SetSpeechFilter(int enabled) => Invoke(() => _manager.SetSpeechFilter(enabled != 0));
```


<a id="helper-8632242dbf20d835"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int id`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:847`.

`public void WaitTargetObject(int id)`

**Ergebnis:** `void`.

**Aufrufe:**

- `_manager.QueueTarget`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(int id) => _manager.QueueTarget((uint)id, _cancellationToken);
```


<a id="helper-89798e431c178be2"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.ClearPendingTargets`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3305`.

`internal void ClearPendingTargets()`

**Ergebnis:** `void`.

**Aufrufe:**

- `_pendingTargets.TryDequeue`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
internal void ClearPendingTargets()

        {

            lock (_pendingTargetLock)

                while (_pendingTargets.TryDequeue(out _)) { }

        }
```


<a id="helper-890007b3eb93b72b"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.GetScriptName`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int index`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:2811`.

`internal string GetScriptName(int index)`

**Ergebnis:** `string`.

**Aufrufe:**

- `ElementAt`
- `RunningScripts`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
internal string GetScriptName(int index) => ElementAt(RunningScripts(), index)?.Name ?? string.Empty;
```


<a id="helper-8b322215ccfd5280"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.RequestedAutoloadPath`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3547`.

`private string RequestedAutoloadPath()`

**Ergebnis:** `string`.

**Aufrufe:**

- `string.IsNullOrWhiteSpace`
- `Path.GetFullPath`
- `Path.Combine`
- `Path.GetFileName`
- `requested.Trim`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private string RequestedAutoloadPath()

        {

            string requested = ProfileManager.CurrentProfile?.YokoAutoloadFile;

            return string.IsNullOrWhiteSpace(requested) ? SelectedAutoloadPath

                : Path.GetFullPath(Path.Combine(AutoloadPath, Path.GetFileName(requested.Trim())));

        }
```


<a id="helper-805ba208dabe069d"></a>
## `ClassicUO.Game.Map.Map.GetUsedChunks`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Map/Map.cs:251`.

`public IEnumerable<Chunk> GetUsedChunks()`

**Ergebnis:** `IEnumerable<Chunk>`.

**Aufrufe:**

- `GetChunk`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public IEnumerable<Chunk> GetUsedChunks()
        {
            foreach (int i in _usedIndices)
            {
                yield return GetChunk(i);
            }
        }
```


<a id="helper-8218ada616e64555"></a>
## `ClassicUO.Game.UI.Gumps.SystemChatControl.NeedsDirectViewportFallback`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `long before, long after`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/SystemChatControl.cs:458`.

`internal static bool NeedsDirectViewportFallback(long before, long after)`

**Ergebnis:** `bool`.

**Aufrufe:**

—

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
internal static bool NeedsDirectViewportFallback(long before, long after) => before == after;
```


<a id="helper-80b4cf5425c285da"></a>
## `InjectionScript.Runtime.FollowStopCondition.Parse`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue value, bool coordinateGoal = false`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/FollowStopCondition.cs:64`.

`public static FollowStopCondition[] Parse(InjectionValue value, bool coordinateGoal = false)`

**Ergebnis:** `FollowStopCondition[]`.

**Bedingungen:**

- `value.Kind != InjectionValueKind.Array`
- `row.Kind != InjectionValueKind.Array || row.Array.Length != 3
                    || row.Array[0].Kind != InjectionValueKind.String || row.Array[1].Kind != InjectionValueKind.String
                    || !Fields.TryGetValue((row.Array[0].String ?? string.Empty).Trim(), out FollowStopField field)`
- `threshold.Kind != InjectionValueKind.Integer && threshold.Kind != InjectionValueKind.Decimal`
- `double.IsNaN(number) || double.IsInfinity(number)`

**Aufrufe:**

- `Fields.TryGetValue`
- `(row.Array[0].String ?? string.Empty).Trim`
- `row.Array[1].String.Trim`
- `double.IsNaN`
- `double.IsInfinity`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public static FollowStopCondition[] Parse(InjectionValue value, bool coordinateGoal = false)
        {
            if (value.Kind != InjectionValueKind.Array)
                throw new StatementFailedException("Follow: conditions must be an array of [field, comparison, number] rows.");
            var result = new FollowStopCondition[value.Array.Length];
            for (int i = 0; i < result.Length; i++)
            {
                InjectionValue row = value.Array[i];
                if (row.Kind != InjectionValueKind.Array || row.Array.Length != 3
                    || row.Array[0].Kind != InjectionValueKind.String || row.Array[1].Kind != InjectionValueKind.String
                    || !Fields.TryGetValue((row.Array[0].String ?? string.Empty).Trim(), out FollowStopField field))
                    throw new StatementFailedException("Follow: each condition needs a supported field, comparison and numeric threshold.");
                FollowComparison comparison;
                switch (row.Array[1].String.Trim())
                {
                    case "=": comparison = FollowComparison.Equal; break;
                    case "<>": comparison = FollowComparison.NotEqual; break;
                    case "<": comparison = FollowComparison.Less; break;
                    case "<=": comparison = FollowComparison.LessOrEqual; break;
                    case ">": comparison = FollowComparison.Greater; break;
                    case ">=": comparison = FollowComparison.GreaterOrEqual; break;
                    default: throw new StatementFailedException("Follow: comparison must be =, <>, <, <=, > or >=.");
                }
                InjectionValue threshold = row.Array[2];
                if (threshold.Kind != InjectionValueKind.Integer && threshold.Kind != InjectionValueKind.Decimal)
                    throw new StatementFailedException("Follow: threshold must be a number (use 1/0 or true/false for flags).");
                double number = threshold.Kind == InjectionValueKind.Integer ? threshold.Integer : threshold.Decimal;
                if (double.IsNaN(number) || double.IsInfinity(number))
                    throw new StatementFailedException("Follow: threshold must be finite.");
                result[i] = new FollowStopCondition(field, comparison, number);
                if (coordinateGoal && result[i].RequiresMobile)
                    throw new StatementFailedException("Follow: target.* conditions require a character target; use distance, height, elapsed or self.* for coordinates.");
            }
            return result;
        }
```


<a id="helper-8114e5dcdc5389d5"></a>
## `InjectionScript.Runtime.InjectionApi.GetWordCount`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string value`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs:46`.

`private static int GetWordCount(string value)`

**Ergebnis:** `int`.

**Aufrufe:**

- `GetWordCount`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private static int GetWordCount(string value) => GetWordCount(value," ");
```


<a id="helper-812cbe9bfc200785"></a>
## `InjectionScript.Runtime.InjectionApiUO.AddObject`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string name`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3921`.

`public void AddObject(string name)`

**Ergebnis:** `void`.

**Aufrufe:**

- `SystemMessage`
- `bridge.AddObject`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void AddObject(string name)

        {

            SystemMessage($"What is {name}");

            bridge.AddObject(name);

        }
```


<a id="helper-893dcbb12d3c5ddf"></a>
## `InjectionScript.Runtime.InjectionApiUO.ConColor`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue color`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6089`.

`public void ConColor(InjectionValue color)`

**Ergebnis:** `void`.

**Aufrufe:**

- `NumberConversions.ToInt`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void ConColor(InjectionValue color)

        {

            systemMessageColor = NumberConversions.ToInt(color);

        }
```


<a id="helper-86286c7d9d442e61"></a>
## `InjectionScript.Runtime.InjectionApiUO.Count`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue type, InjectionValue color`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5328`.

`public int Count(InjectionValue type, InjectionValue color)`

**Ergebnis:** `int`.

**Aufrufe:**

- `Count`
- `ResolveType`
- `NumberConversions.ToInt`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Count(InjectionValue type, InjectionValue color) 

            => Count(ResolveType(type), NumberConversions.ToInt(color), 0);
```


<a id="helper-8d396f97bf6e0f77"></a>
## `InjectionScript.Runtime.InjectionApiUO.CurrentJournalTime`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5613`.

`private int CurrentJournalTime()`

**Ergebnis:** `int`.

**Bedingungen:**

- `milliseconds <= 0d`

**Aufrufe:**

—

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private int CurrentJournalTime()

        {

            double milliseconds = timeSource.SinceStart.TotalMilliseconds;

            if (milliseconds <= 0d)

                return 0;

            return milliseconds >= int.MaxValue ? int.MaxValue : (int)milliseconds;

        }
```


<a id="helper-82885928c6e118ce"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::SerializeMapFigure`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `fields`, `figureText`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1219`.

`string SerializeMapFigure(int[] fields, string figureText)`

**Ergebnis:** `string`.

**Ergebnis:** `string.Join("|", fields.Select(value => value.ToString(CultureInfo.InvariantCulture))) + "|" + (figureText ?? string.Empty)`.

**Aufrufe:** `string.Join`, `fields.Select`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
string SerializeMapFigure(int[] fields, string figureText)

                => string.Join("|", fields.Select(value => value.ToString(CultureInfo.InvariantCulture))) + "|" + (figureText ?? string.Empty);
```

<a id="helper-8a41c22f02754ec9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1638`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelWaitTarget`](DE-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgecancelwaittarget): `bridge.CancelWaitTarget()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "cancelwaittarget": bridge.CancelWaitTarget(); return InjectionValue.Unit;
```

<a id="helper-80a2a28531973060"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1817`.

**Ergebnis:** `new InjectionValue(bridge.CheckLag(Arg(0, 10_000)))`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](DE-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgechecklag): `bridge.CheckLag(Arg(0, 10_000))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0, 10_000)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "checklag": return new InjectionValue(bridge.CheckLag(Arg(0, 10_000)));
```

<a id="helper-8c66bd14721298cc"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1820`.

**Ergebnis:** `InjectionValue.Unit`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clearbadobjectlist": state.BadObjects.Clear(); return InjectionValue.Unit;
```

<a id="helper-87168b9cbcf46ef5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1290`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearAutoShopRules`](DE-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeclearautoshoprules): `bridge.ClearAutoShopRules()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clearshoplist":

                    bridge.ClearAutoShopRules(); return InjectionValue.Unit;
```

<a id="helper-80310dd9ab0dcfee"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1643`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget`](DE-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgerequestclienttarget): `bridge.RequestClientTarget(false)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clientrequestobjecttarget": bridge.RequestClientTarget(false); return InjectionValue.Unit;
```

<a id="helper-85822abf6387f354"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1607`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientGump`](DE-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgecloseclientgump): `bridge.CloseClientGump(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "closeclientgump": bridge.CloseClientGump(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-80c5f9c3300a8c95"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1235`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](DE-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgetextprint): `bridge.TextPrint(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](DE-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgetextopen): `bridge.TextOpen()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "fillinfowindow":

                    bridge.TextPrint(Text(0));

                    bridge.TextOpen();

                    return InjectionValue.Unit;
```

<a id="helper-8f87827c430449b2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1371`.

**Ergebnis:** `new InjectionValue(arguments.Length > 0 ? bridge.GetDexterity(Arg(0)) : bridge.Dexterity)`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDexterity`](DE-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgegetdexterity): `bridge.GetDexterity(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](DE-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgedexterity): `bridge.Dexterity`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getdex": return new InjectionValue(arguments.Length > 0 ? bridge.GetDexterity(Arg(0)) : bridge.Dexterity);
```

<a id="helper-8eba7024948fb4b2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1883`.

**Ergebnis:** `new InjectionValue(Array.Empty<InjectionValue>())`.

**Bedingungen:** `bridge is IApiGumpAccess reader`; `snapshot == null || state.IgnoredGumpIds.Contains(snapshot.Id) || state.IgnoredGumpSerials.Contains(snapshot.Serial)`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpId`](DE-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegetgumpid): `bridge.GetGumpId(index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpSerial`](DE-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgegetgumpserial): `bridge.GetGumpSerial(index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpTextLines`](DE-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetgumptextlines): `bridge.GetGumpTextLines(index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpButtonsDescription`](DE-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgegetgumpbuttonsdescription): `bridge.GetGumpButtonsDescription(index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpFullLines`](DE-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetgumpfulllines): `bridge.GetGumpFullLines(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](DE-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuostringarray): `StringArray(snapshot.Text)`.
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](DE-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuostringarray): `StringArray(snapshot.Buttons)`.
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](DE-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuostringarray): `StringArray(snapshot.Controls)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getgumpinfo":

                {

                    int index = Arg(0);

                    GumpSnapshot snapshot;

                    if (bridge is IApiGumpAccess reader)

                        snapshot = reader.ReadGump(index);

                    else

                    {

                        int id = bridge.GetGumpId(index);

                        snapshot = id == 0 ? null : new GumpSnapshot(bridge.GetGumpSerial(index), id,

                            bridge.GetGumpTextLines(index), bridge.GetGumpButtonsDescription(index), bridge.GetGumpFullLines(index));

                    }

                    if (snapshot == null || state.IgnoredGumpIds.Contains(snapshot.Id)

                        || state.IgnoredGumpSerials.Contains(snapshot.Serial))

                        return new InjectionValue(Array.Empty<InjectionValue>());

                    return new InjectionValue(new[]

                    {

                        new InjectionValue(snapshot.Serial), new InjectionValue(snapshot.Id), StringArray(snapshot.Text),

                        StringArray(snapshot.Buttons), StringArray(snapshot.Controls)

                    });

                }
```

<a id="helper-80354b79a52f9eac"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1374`.

**Ergebnis:** `new InjectionValue(arguments.Length > 0 ? bridge.GetMana(Arg(0)) : bridge.Mana)`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMana`](DE-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgegetmana): `bridge.GetMana(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`](DE-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgemana): `bridge.Mana`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getmana": return new InjectionValue(arguments.Length > 0 ? bridge.GetMana(Arg(0)) : bridge.Mana);
```

<a id="helper-8a6f53c3b388b9ba"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1352`.

**Ergebnis:** `new InjectionValue(state.WalkUnmountTimer)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getwalkunmounttimer": return new InjectionValue(state.WalkUnmountTimer);
```

<a id="helper-8a3e7a99e0656c67"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2041`.

**Ergebnis:** `new InjectionValue(selectedJournalEntry?.Font ?? 0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "linetextfont": return new InjectionValue(selectedJournalEntry?.Font ?? 0);
```

<a id="helper-8e3b20d44576e177"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1710`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyCanLoot`](DE-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgepartycanloot): `bridge.PartyCanLoot(Arg(0) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "partycanlootme": bridge.PartyCanLoot(Arg(0) != 0); return InjectionValue.Unit;
```

<a id="helper-8773db800170fd7c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1704`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartySay`](DE-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgepartysay): `bridge.PartySay(Text(1), Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "partyprivatemessageto": bridge.PartySay(Text(1), Arg(0)); return InjectionValue.Unit;
```

<a id="helper-8747d5e23e05a90a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1270`.

**Ergebnis:** `new InjectionValue(bridge.PlayWav(Text(0)))`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlayWav`](DE-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeplaywav): `bridge.PlayWav(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "playwav": return new InjectionValue(bridge.PlayWav(Text(0)));
```

<a id="helper-89f6b9c79991faa6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1689`.

**Ergebnis:** `new InjectionValue(0)`; `new InjectionValue(bridge.Step(Arg(0) & 7, Arg(1) != 0))`.

**Bedingungen:** `state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0`; `state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina`; `state.MoveOpenDoor != 0`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](DE-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeisonline): `bridge.IsOnline()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`](DE-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgeopendoor): `bridge.OpenDoor()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step`](DE-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgestep): `bridge.Step(Arg(0) & 7, Arg(1) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](DE-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgestamina): `bridge.Stamina`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "step":

                    if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)

                        return new InjectionValue(0);

                    if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)

                        return new InjectionValue(0);

                    if (state.MoveOpenDoor != 0)

                        bridge.OpenDoor();

                    return new InjectionValue(bridge.Step(Arg(0) & 7, Arg(1) != 0));
```

<a id="helper-80a311c6a670e078"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1528`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopAllScripts`](DE-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgestopallscripts): `bridge.StopAllScripts()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "stopallscripts": bridge.StopAllScripts(); return InjectionValue.Unit;
```

<a id="helper-8c27fea0507cb4b8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1652`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToTile`](DE-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgetargettotile): `bridge.TargetToTile(0, Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "targettoxyz":

                    bridge.TargetToTile(0, Arg(0), Arg(1), Arg(2)); return InjectionValue.Unit;
```

<a id="helper-8bc5c88d4cb43eac"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1721`.

**Ergebnis:** `InjectionValue.False`; `InjectionValue.True`.

**Bedingungen:** `!state.MapFigures.ContainsKey(id) || !TryMapFigureArg(1, out int[] figure, out string figureText)`; `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText) == 0`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`](DE-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytrymapfigurearg): `TryMapFigureArg(1, out int[] figure, out string figureText)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`](DE-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgesetmapfigure): `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::SerializeMapFigure`](DE-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityserializemapfigure): `SerializeMapFigure(figure, figureText)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "updatefigure":

                {

                    int id = Arg(0);

                    if (!state.MapFigures.ContainsKey(id) || !TryMapFigureArg(1, out int[] figure, out string figureText))

                        return InjectionValue.False;

                    if (bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText) == 0)

                        return InjectionValue.False;

                    state.MapFigures[id] = SerializeMapFigure(figure, figureText);

                    return InjectionValue.True;

                }
```

<a id="helper-810b98a09b752bc9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1251`.

**Ergebnis:** `new InjectionValue(bridge.UseType(ResolveType(arguments[0]), arguments.Length > 1 ? Arg(1) : -1))`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseType`](DE-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeusetype): `bridge.UseType(ResolveType(arguments[0]), arguments.Length > 1 ? Arg(1) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "usetype": return new InjectionValue(bridge.UseType(ResolveType(arguments[0]), arguments.Length > 1 ? Arg(1) : -1));
```

<a id="helper-867410bb7b937c11"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1258`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](DE-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuocompactwaitgump): `CompactWaitGump(arguments)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "waitgump": CompactWaitGump(arguments); return InjectionValue.Unit;
```

<a id="helper-87940edd095a8ce0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1272`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](DE-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuowaittargetobject): `WaitTargetObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "waittargetobject": WaitTargetObject(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-8cca1ac7e21731cf"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2851`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.AddType`](DE-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoaddtype): `AddType(arguments)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "addtype":

                    AddType(arguments);

                    break;
```

<a id="helper-89671fd2258300b2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2961`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0, state.FontColor)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "fontcolor": state.FontColor = Arg(0, state.FontColor); break;
```

<a id="helper-84049abe4c67622d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3024`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuounequip): `Unequip("Neck")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "removeneckless": Unequip("Neck"); break;
```

<a id="helper-82c664293d06153a"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindMobile`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3773`.

`public int FindMobile()`

**Ergebnis:** `int`.

**Aufrufe:**

- `FindMobile`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int FindMobile() => FindMobile(new InjectionValue("all"), new InjectionValue("all"),

            new InjectionValue("all"), new InjectionValue("all"));
```


<a id="helper-8060738c230a8785"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue type, InjectionValue color, InjectionValue container`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4718`.

`public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)`

**Ergebnis:** `string`.

**Aufrufe:**

- `FindType`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)

            => FindType(type, color, container, new InjectionValue(-1));
```


<a id="helper-8df9db3f1df05390"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int type`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4704`.

`public string FindType(int type)`

**Ergebnis:** `string`.

**Aufrufe:**

- `FindType`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string FindType(int type)

            => FindType(type, -1, -1);
```


<a id="helper-8ed60f2ac11541bb"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetDistance`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int x1, int y1, int x2, int y2`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3692`.

`public int GetDistance(int x1, int y1, int x2, int y2)`

**Ergebnis:** `int`.

**Aufrufe:**

- `Math.Abs`
- `Math.Max`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetDistance(int x1, int y1, int x2, int y2)

        {

            int dx = Math.Abs(x1 - x2);

            int dy = Math.Abs(y1 - y2);



            return Math.Max(dx, dy);

        }
```


<a id="helper-8899db8da108f8f7"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetGump`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string identifier`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3363`.

`public InjectionValue GetGump(string identifier)`

**Ergebnis:** `InjectionValue`.

**Aufrufe:**

- `LastGump`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetGump(string identifier) => LastGump(identifier, -1);
```


<a id="helper-8148f73a535b4d61"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetStatus`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4044`.

`public void GetStatus(string id)`

**Ergebnis:** `void`.

**Aufrufe:**

- `GetStatus`
- `GetObject`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void GetStatus(string id) => GetStatus(GetObject(id));
```


<a id="helper-83a282b59164d61f"></a>
## `InjectionScript.Runtime.InjectionApiUO.JournalColor`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int index`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5530`.

`public string JournalColor(int index)`

**Ergebnis:** `string`.

**Aufrufe:**

- `bridge.JournalColor`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string JournalColor(int index) => bridge.JournalColor(index);
```


<a id="helper-868ad4e4b2e9184f"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveItem`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4590`.

`public int MoveItem(InjectionValue id)`

**Ergebnis:** `int`.

**Aufrufe:**

- `CompactMoveItem`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id)

            => CompactMoveItem(new[] { id });
```


<a id="helper-8a3ec2864d6ecb61"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveItem`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue id, InjectionValue amount, InjectionValue targetContainer`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4594`.

`public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer)`

**Ergebnis:** `int`.

**Aufrufe:**

- `CompactMoveItem`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer)

            => CompactMoveItem(new[] { id, amount, targetContainer });
```


<a id="helper-85d4ef8753484605"></a>
## `InjectionScript.Runtime.InjectionApiUO.ParseTypeMask::ResolveEntry`

Analysiert oder ermittelt den Argumentwert nach den im Code gezeigten Regeln.

**Parameter:** `entry`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5060`.

`InjectionValue ResolveEntry(InjectionValue entry)`

**Ergebnis:** `InjectionValue`.

**Ergebnis:** `entry`; `new InjectionValue(string.Join("|", parts))`.

**Aufrufe:** `(entry.String ?? string.Empty).Split`, `state.Types.TryGet`, `graphic.ToString`, `string.Join`.

**Bedingungen:** `entry.Kind != InjectionValueKind.String`; `state.Types.TryGet(parts[i], out int graphic)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
InjectionValue ResolveEntry(InjectionValue entry)

            {

                if (entry.Kind != InjectionValueKind.String) return entry;

                string[] parts = (entry.String ?? string.Empty).Split('|');

                for (int i = 0; i < parts.Length; i++)

                    if (state.Types.TryGet(parts[i], out int graphic))

                        parts[i] = graphic.ToString(CultureInfo.InvariantCulture);

                return new InjectionValue(string.Join("|", parts));

            }
```

<a id="helper-86c1ba7c248bd5b3"></a>
## `InjectionScript.Runtime.InjectionApiUO.Press`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int key`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5391`.

`public void Press(int key)`

**Ergebnis:** `void`.

**Aufrufe:**

- `KeyPress`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Press(int key) => KeyPress(key);
```


<a id="helper-8f96978554de3410"></a>
## `InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue gumpIndex, InjectionValue triggerId`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3349`.

`public int SendGumpSelect(InjectionValue gumpIndex, InjectionValue triggerId)`

**Ergebnis:** `int`.

**Aufrufe:**

- `bridge.SendGumpSelect`
- `NumberConversions.ToInt`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(InjectionValue gumpIndex, InjectionValue triggerId)

            => bridge.SendGumpSelect(NumberConversions.ToInt(gumpIndex), NumberConversions.ToInt(triggerId));
```


<a id="helper-89796c5f99edc758"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4467`.

`public void SetReceivingContainer()`

**Ergebnis:** `void`.

**Aufrufe:**

- `UnsetReceivingContainer`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer() => UnsetReceivingContainer();
```


<a id="helper-8413268c9ac41c6f"></a>
## `InjectionScript.Runtime.InjectionApiUO.TicksSkill`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3488`.

`public int TicksSkill()`

**Ergebnis:** `int`.

**Aufrufe:**

—

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int TicksSkill() => ticksSkill;
```


<a id="helper-852f23a33a98af54"></a>
## `InjectionScript.Runtime.InjectionApiUO.TicksUse`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3487`.

`public int TicksUse()`

**Ergebnis:** `int`.

**Aufrufe:**

—

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int TicksUse() => ticksUse;
```


<a id="helper-8d9d6e46aa94a6d8"></a>
## `InjectionScript.Runtime.InjectionApiUO.Track`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue flagRaw, InjectionValue x, InjectionValue y`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6108`.

`public void Track(InjectionValue flagRaw, InjectionValue x, InjectionValue y)`

**Ergebnis:** `void`.

**Aufrufe:**

- `Track`
- `NumberConversions.ToInt`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Track(InjectionValue flagRaw, InjectionValue x, InjectionValue y)

            => Track(NumberConversions.ToInt(flagRaw), NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```


<a id="helper-8a0726e6499cc3df"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseType`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string type, string color`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4089`.

`public int UseType(string type, string color)`

**Ergebnis:** `int`.

**Aufrufe:**

- `UseType`
- `ResolveType`
- `NumberConversions.ToInt`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int UseType(string type, string color) => UseType(ResolveType(type), NumberConversions.ToInt(color));
```


<a id="helper-8cc3fe90ea182ad3"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue id, InjectionValue type, InjectionValue color`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4361`.

`public void WaitTargetObjectType(InjectionValue id, InjectionValue type, InjectionValue color)`

**Ergebnis:** `void`.

**Bedingungen:**

- `first <= 0 || second <= 0`

**Aufrufe:**

- `GetObject`
- `bridge.FindType`
- `ResolveType`
- `NumberConversions.ToInt`
- `SystemMessage`
- `bridge.CancelNextTarget`
- `bridge.WaitTargetObject`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObjectType(InjectionValue id, InjectionValue type, InjectionValue color)

        {

            int first = GetObject(id);

            int second = bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false);

            if (first <= 0 || second <= 0)

            {

                SystemMessage("UO.WaitTargetObjectType: object or ground item not found");

                bridge.CancelNextTarget();

                return;

            }

            bridge.WaitTargetObject(first, second);

        }
```


<a id="helper-8ab9f78c6f8a4f9f"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue selector`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4301`.

`public void WaitTargetTile(InjectionValue selector)`

**Ergebnis:** `void`.

**Bedingungen:**

- `!name.Equals("lasttile", StringComparison.OrdinalIgnoreCase)`
- `tile.Length < 4`

**Aufrufe:**

- `(selector.String ?? string.Empty).Trim`
- `name.Equals`
- `bridge.LastTile`
- `Array.Empty<int>`
- `SystemMessage`
- `bridge.CancelNextTarget`
- `bridge.WaitTargetTile`
- `Timer`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetTile(InjectionValue selector)

        {

            string name = selector.Kind == InjectionValueKind.String

                ? (selector.String ?? string.Empty).Trim()

                : string.Empty;

            if (!name.Equals("lasttile", StringComparison.OrdinalIgnoreCase))

                throw new NativeSubrutineException("UO.WaitTargetTile(one argument) accepts only 'lasttile'.");



            int[] tile = bridge.LastTile() ?? Array.Empty<int>();

            if (tile.Length < 4)

            {

                SystemMessage("UO.WaitTargetTile: lasttile is unavailable; next target request canceled.");

                bridge.CancelNextTarget();

                return;

            }

            bridge.WaitTargetTile(tile[0], tile[1], tile[2], tile[3]);

            ticksTarget = Timer();

        }
```


<a id="helper-8b48b6ab4fd845a9"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4712`.

`values`

**Ergebnis:** `values`.

**Ergebnis:** `new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))`.

**Aufrufe:** `FindAnyType`, `CombineMask`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuofindanytype): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuocombinemask): `CombineMask(values, 1)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a id="helper-8cb3f404e4bef89a"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDexterity]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1032`.

**Ergebnis:** `bridge.Dexterity`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](DE-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgedexterity): `bridge.Dexterity`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.Dexterity
```

<a id="helper-80b49df5e3c4b298"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFollowers]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1048`.

**Ergebnis:** `bridge.Followers`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](DE-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgefollowers): `bridge.Followers`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.Followers
```

<a id="helper-8e30cdfdb2e0e596"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [ResistPhysical]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1042`.

**Ergebnis:** `bridge.Armor`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](DE-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgearmor): `bridge.Armor`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

<a id="helper-8da1f65e2c8e3fd4"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Ergebnis:** `getter(bridge.Self)`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-8711857b1baa1674"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**Ergebnis:** `value`.

**Ergebnis:** `getter(GetObject(value))`.

**Aufrufe:** `getter`, `GetObject`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(value)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-8994a76aa8e65e79"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Ergebnis:** `getter(bridge.Self)`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-8e4e8203568b126e"></a>
## `InjectionScript.Runtime.State.Globals.SetGlobal`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string name, int value`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:43`.

`public void SetGlobal(string name, int value)`

**Ergebnis:** `void`.

**Aufrufe:**

- `SetGlobal`
- `value.ToString`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void SetGlobal(string name, int value) => SetGlobal(name, value.ToString(CultureInfo.InvariantCulture));
```


<a id="helper-8a234afbec298db8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InspectableGumpsUnsafe`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4252`.

`private List<Gump> InspectableGumpsUnsafe()`

**Ergebnis:** `List<Gump>`.

**Aufrufe:**

- `UIManager.Gumps.Where(g => ReferenceEquals(g.World, _world)

                && !g.IsDisposed && g.IsVisible && g is not YokoInfoGump)

                .Reverse().Select(g => (Gump)g.SessionState ?? g).Distinct().ToList`
- `UIManager.Gumps.Where(g => ReferenceEquals(g.World, _world)

                && !g.IsDisposed && g.IsVisible && g is not YokoInfoGump)

                .Reverse().Select(g => (Gump)g.SessionState ?? g).Distinct`
- `UIManager.Gumps.Where(g => ReferenceEquals(g.World, _world)

                && !g.IsDisposed && g.IsVisible && g is not YokoInfoGump)

                .Reverse().Select`
- `UIManager.Gumps.Where(g => ReferenceEquals(g.World, _world)

                && !g.IsDisposed && g.IsVisible && g is not YokoInfoGump)

                .Reverse`
- `UIManager.Gumps.Where`
- `ReferenceEquals`
- `ServerGumpsUnsafe().Where(g => !visible.Contains(g)).Concat(visible).ToList`
- `ServerGumpsUnsafe().Where(g => !visible.Contains(g)).Concat`
- `ServerGumpsUnsafe().Where`
- `ServerGumpsUnsafe`
- `visible.Contains`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private List<Gump> InspectableGumpsUnsafe()

        {

            // Inspector windows must not inspect themselves. Use session-owned

            // records for server dialogs and the actual controls for local UI.

            List<Gump> visible = UIManager.Gumps.Where(g => ReferenceEquals(g.World, _world)

                && !g.IsDisposed && g.IsVisible && g is not YokoInfoGump)

                .Reverse().Select(g => (Gump)g.SessionState ?? g).Distinct().ToList();

            return ServerGumpsUnsafe().Where(g => !visible.Contains(g)).Concat(visible).ToList();

        }
```
