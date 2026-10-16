[Українська](Runtime-Helpers-8) · [Русский](RU-Runtime-Helpers-8) · [English](EN-Runtime-Helpers-8) · [Deutsch](DE-Runtime-Helpers-8) · [Français](FR-Runtime-Helpers-8) · [Italiano](IT-Runtime-Helpers-8) · [Español](ES-Runtime-Helpers-8) · [繁體中文](ZH-TW-Runtime-Helpers-8) · [日本語](JA-Runtime-Helpers-8) · [한국어](KO-Runtime-Helpers-8)

# Helper functions 8

Internal implementation code; this is not a standalone script.

<a id="helper-8072c760856f7bb8"></a>
## `ClassicUO.CSharp.CSharpCallbacks.Exists`

Returns the value of the expression below.

**Parameters:** `name`

**Source:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:136`.

`public bool Exists(string name)`

**Result:** `bool`.

**Result:** `routines.ContainsKey((name ?? "").Trim())`.

**Calls:** `Verify`, `routines.ContainsKey`, `(name ?? "").Trim`.

**Calls:**
- [`ClassicUO.CSharp.CSharpCallbacks.Verify`](EN-Runtime-Helpers-1#helper-10c404164737c275): `Verify()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public bool Exists(string name) { Verify(); lock (sync) return routines.ContainsKey((name ?? "").Trim()); }
```

<a id="helper-89cbe387e77a228d"></a>
## `ClassicUO.Game.GameActions.Print`

Performs the displayed calls and state updates.

**Parameters:** `world`, `message`, `hue`, `type`, `font`, `unicode`

**Source:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:481`.

`public static void Print(World world, string message, ushort hue = 946, MessageType type = MessageType.Regular, byte font = 3, bool unicode = true)`

**Result:** `void`.

**Calls:** `NormalizeLocalDisplayFont`, `ShouldTrackLocalViewportLine`, `Print`, `SystemChatControl.NeedsDirectViewportFallback`, `systemChat.AddLineIfSequenceUnchanged`.

**Conditions:** `systemChat != null && !systemChat.IsDisposed
                && SystemChatControl.NeedsDirectViewportFallback(messageSequence, systemChat.MessageSequence)`.

**Calls:**
- [`ClassicUO.Game.GameActions.NormalizeLocalDisplayFont`](EN-Runtime-Helpers-D#helper-de5905c7df93a0ae): `NormalizeLocalDisplayFont(message, ref font, ref unicode)`.
- [`ClassicUO.Game.GameActions.ShouldTrackLocalViewportLine`](EN-Runtime-Helpers-8#helper-847707134f53f931): `ShouldTrackLocalViewportLine(type)`.
- [`ClassicUO.Game.GameActions.Print`](EN-Runtime-Helpers-4#helper-44b170b4329ed744): `Print ( world, null, message, hue, type, font, unicode )`.
- [`ClassicUO.Game.UI.Gumps.SystemChatControl.NeedsDirectViewportFallback`](EN-Runtime-Helpers-8#helper-8218ada616e64555): `SystemChatControl.NeedsDirectViewportFallback(messageSequence, systemChat.MessageSequence)`.

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `serial`, `name`

**Source:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:817`.

`public static void Rename(uint serial, string name)`

**Result:** `void`.

**Calls:** `Socket.Send_RenameRequest`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public static void Rename(uint serial, string name)
        {
            Socket.Send_RenameRequest(serial, name);
        }
```

<a id="helper-86bd223c571d45dd"></a>
## `ClassicUO.Game.GameActions.RequestPartyAccept`

Performs the displayed calls and state updates.

**Parameters:** `serial`

**Source:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:542`.

`public static void RequestPartyAccept(uint serial)`

**Result:** `void`.

**Calls:** `Socket.Send_PartyAccept`, `UIManager.GetGump<PartyInviteGump>`, `.Dispose`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public static void RequestPartyAccept(uint serial)
        {
            Socket.Send_PartyAccept(serial);

            UIManager.GetGump<PartyInviteGump>()?.Dispose();
        }
```

<a id="helper-847707134f53f931"></a>
## `ClassicUO.Game.GameActions.ShouldTrackLocalViewportLine`

Returns the value of the expression below.

**Parameters:** `type`

**Source:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:388`.

`internal static bool ShouldTrackLocalViewportLine(MessageType type)`

**Result:** `bool`.

**Result:** `type == MessageType.Regular || type == MessageType.System`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal static bool ShouldTrackLocalViewportLine(MessageType type) =>
            type == MessageType.Regular || type == MessageType.System;
```

<a id="helper-8ecb763de5c4133f"></a>
## `ClassicUO.Game.GameActions.ToggleWarMode`

Performs the displayed calls and state updates.

**Parameters:** `player`

**Source:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:25`.

`public static void ToggleWarMode(PlayerMobile player)`

**Result:** `void`.

**Calls:** `RequestWarMode`.

**Calls:**
- [`ClassicUO.Game.GameActions.RequestWarMode`](EN-Runtime-Helpers-C#helper-ce847b2c49c17f73): `RequestWarMode(player, !player.InWarMode)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public static void ToggleWarMode(PlayerMobile player)
        {
            RequestWarMode(player, !player.InWarMode);
        }
```

<a id="helper-81fd871a61dae74c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`

Reads the current character value from the local client model.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:153`.

`public int Backpack`

**Result:** `int`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Player is { IsDestroyed: false } player ? unchecked((int)(player.FindItemByLayer(Layer.Backpack)?.Serial ?? 0)) : 0)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Player is { IsDestroyed: false } player ? unchecked((int)(player.FindItemByLayer(Layer.Backpack)?.Serial ?? 0)) : 0)`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Backpack => Invoke(() => _world.Player is { IsDestroyed: false } player

            ? unchecked((int)(player.FindItemByLayer(Layer.Backpack)?.Serial ?? 0)) : 0);
```

<a id="helper-8cd1cf66093f5349"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`

Returns the value of the expression below.

**Parameters:** `profileName`, `shardName`, `characterName`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:520`.

`public int ChangeProfileSelection(string profileName, string shardName, string characterName)`

**Result:** `int`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.SessionControl != null) { ReportStatus("Choose another profile in ClassicUO Manager. A running session keeps its own profile."); return -2; } if (NetClient.Socket.IsConnected || NetClient.Socket.IsConnecting || _world.InGame) return -2; if (_manager.RunningScriptCount > 1) return -3; if (string.IsNullOrWhiteSpace(profileName)) return -4; string targetShard = !string.IsNullOrWhiteSpace(shardName) ? shardName.Trim() : !string.IsNullOrWhiteSpace(ProfileManager.CurrentProfile?.ServerName) ? ProfileManager.CurrentProfile.ServerName : !string.IsNullOrWhiteSpace(_world.ServerName) && _world.ServerName != "_" ? _world.ServerName : Settings.GlobalSettings.LastServerName; if (string.IsNullOrWhiteSpace(targetShard)) return -4; if (!ProfileManager.TryResolveProfileCharacter(targetShard, profileName.Trim(), out string storedCharacter)) return -4; string targetCharacter = !string.IsNullOrWhiteSpace(characterName) ? characterName.Trim() : storedCharacter; ProfileManager.SaveCurrentProfile(); ProfileManager.UnLoadProfile(); Settings.GlobalSettings.LastServerName = targetShard; Settings.GlobalSettings.Save(); if (!string.IsNullOrWhiteSpace(targetCharacter)) LastCharacterManager.OverrideLastCharacter(targetCharacter, false); return 0; })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.SessionControl != null) { ReportStatus("Choose another profile in ClassicUO Manager. A running session keeps its own profile."); return -2; } if (NetClient.Socket.IsConnected || NetClient.Socket.IsConnecting || _world.InGame) return -2; if (_manager.RunningScriptCount > 1) return -3; if (string.IsNullOrWhiteSpace(profileName)) return -4; string targetShard = !string.IsNullOrWhiteSpace(shardName) ? shardName.Trim() : !string.IsNullOrWhiteSpace(ProfileManager.CurrentProfile?.ServerName) ? ProfileManager.CurrentProfile.ServerName : !string.IsNullOrWhiteSpace(_world.ServerName) && _world.ServerName != "_" ? _world.ServerName : Settings.GlobalSettings.LastServerName; if (string.IsNullOrWhiteSpace(targetShard)) return -4; if (!ProfileManager.TryResolveProfileCharacter(targetShard, profileName.Trim(), out string storedCharacter)) return -4; string targetCharacter = !string.IsNullOrWhiteSpace(characterName) ? characterName.Trim() : storedCharacter; ProfileManager.SaveCurrentProfile(); ProfileManager.UnLoadProfile(); Settings.GlobalSettings.LastServerName = targetShard; Settings.GlobalSettings.Save(); if (!string.IsNullOrWhiteSpace(targetCharacter)) LastCharacterManager.OverrideLastCharacter(targetCharacter, false); return 0; })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReportStatus`](EN-Runtime-Helpers-4#helper-4ae64a5b7df51418): `ReportStatus("Choose another profile in ClassicUO Manager. A running session keeps its own profile.")`.
- [`ClassicUO.Configuration.ProfileManager.TryResolveProfileCharacter`](EN-Runtime-Helpers-9#helper-951185af73604480): `ProfileManager.TryResolveProfileCharacter(targetShard, profileName.Trim(), out string storedCharacter)`.
- [`ClassicUO.Configuration.ProfileManager.SaveCurrentProfile`](EN-Runtime-Helpers-9#helper-9be8ea55ee371758): `ProfileManager.SaveCurrentProfile()`.
- [`ClassicUO.Configuration.ProfileManager.UnLoadProfile`](EN-Runtime-Helpers-D#helper-db1e8278040d6340): `ProfileManager.UnLoadProfile()`.
- [`ClassicUO.Game.Managers.LastCharacterManager.OverrideLastCharacter`](EN-Runtime-Helpers-7#helper-7f3960604d6a8f53): `LastCharacterManager.OverrideLastCharacter(targetCharacter, false)`.

Internal implementation code; this is not a standalone script.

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

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:930`.

`public int ClientTargetResponsePresent()`

**Result:** `int`.

**Result:** `_clientTargetResponsePresent ? 1 : 0`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int ClientTargetResponsePresent() => _clientTargetResponsePresent ? 1 : 0;
```

<a id="helper-8f8f96c321639b24"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseGumpUnsafe`

Performs the displayed calls and state updates.

**Parameters:** `gump`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3089`.

`private void CloseGumpUnsafe(Gump gump)`

**Result:** `void`.

**Calls:** `gump.Dispose`, `ReferenceEquals`.

**Conditions:** `gump?.CanCloseWithRightClick == true`; `ReferenceEquals(_selectedServerGump, gump)`.

**Calls:**
- [`ClassicUO.Game.UI.Gumps.Gump.Dispose`](EN-Runtime-Helpers-4#helper-457dcf1a45c0dae1): `gump.Dispose()`.

Internal implementation code; this is not a standalone script.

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

Returns the value of the expression below.

**Parameters:** `layer`, `id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2191`.

`public int Equip(int layer, int id)`

**Result:** `int`.

**Result:** `Invoke(() => TryEquipItem(layer, id))`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => TryEquipItem(layer, id))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => TryEquipItem(layer, id))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TryEquipItem`](EN-Runtime-Helpers-5#helper-51e67633f2526e12): `TryEquipItem(layer, id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Equip(int layer, int id) => Invoke(() => TryEquipItem(layer, id));
```

<a id="helper-8487d2f608321491"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEasyUO`

Checks the conditions below and returns the displayed result.

**Parameters:** `number`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3351`.

`public string GetEasyUO(int number)`

**Result:** `string`.

**Result:** `string.Empty`.

**Calls:** `OperatingSystem.IsWindows`, `Registry.CurrentUser.OpenSubKey`, `.GetValue`, `number.ToString`, `.ToString`.

**Conditions:** `!OperatingSystem.IsWindows()`.

Internal implementation code; this is not a standalone script.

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

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:272`.

`public int GetLastContainer()`

**Result:** `int`.

**Result:** `Invoke(() => (int)_world.LastContainer)`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (int)_world.LastContainer)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (int)_world.LastContainer)`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetLastContainer() => Invoke(() => (int)_world.LastContainer);
```

<a id="helper-85a5bc26826c730b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`

Returns the value of the expression below.

**Parameters:** `id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:328`.

`public string GetName(int id)`

**Result:** `string`.

**Result:** `Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty)`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.World.Get`](EN-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get((uint)id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

<a id="helper-81fff8c572040f2d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptsList`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:318`.

`public int[] GetScriptsList()`

**Result:** `int[]`.

**Result:** `_manager.GetScriptsList()`.

**Calls:** `_manager.GetScriptsList`.

**Calls:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.GetScriptsList`](EN-Runtime-Helpers-5#helper-5ef2394042950642): `_manager.GetScriptsList()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int[] GetScriptsList() => _manager.GetScriptsList();
```

<a id="helper-8dde0acad3ce0eab"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatJoin`

Performs the displayed calls and state updates.

**Parameters:** `channel`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1729`.

`public void GlobalChatJoin(string channel)`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => NetClient.Socket.Send_ChatJoinCommand(channel ?? string.Empty))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => NetClient.Socket.Send_ChatJoinCommand(channel ?? string.Empty))`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void GlobalChatJoin(string channel) => Invoke(() => NetClient.Socket.Send_ChatJoinCommand(channel ?? string.Empty));
```

<a id="helper-812e9f307547c72b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InJournalEx`

Returns the value of the expression below.

**Parameters:** `pattern`, `limit`, `ignoreCase`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2094`.

`public int InJournalEx(string pattern, int limit, bool ignoreCase)`

**Result:** `int`.

**Result:** `FindJournal(pattern, null, null, limit, false, ignoreCase)`.

**Calls:** `FindJournal`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int InJournalEx(string pattern, int limit, bool ignoreCase)

            => FindJournal(pattern, null, null, limit, false, ignoreCase);
```

<a id="helper-88b67d2b832dbfba"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsContainer`

Returns the value of the expression below.

**Parameters:** `id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:245`.

`public int IsContainer(int id)`

**Result:** `int`.

**Result:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.ItemData.IsContainer == true ? 1 : 0)`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.ItemData.IsContainer == true ? 1 : 0)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.ItemData.IsContainer == true ? 1 : 0)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.World.Get`](EN-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int IsContainer(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.ItemData.IsContainer == true ? 1 : 0);
```

<a id="helper-83a7a9a92f5dce8e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse`

Returns the value of the expression below.

**Parameters:** `id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:250`.

`public int IsHouse(int id)`

**Result:** `int`.

**Result:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.IsMulti == true ? 1 : 0)`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.IsMulti == true ? 1 : 0)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.IsMulti == true ? 1 : 0)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.World.Get`](EN-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int IsHouse(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.IsMulti == true ? 1 : 0);
```

<a id="helper-8578db0117182c4c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTreeTile`

Returns the value of the expression below.

**Parameters:** `x`, `y`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:673`.

`public int IsTreeTile(int x, int y)`

**Result:** `int`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => AnyTileAt(x, y, tile => tile is Static or Multi && StaticFilters.IsTree(tile.Graphic, out _)) ? 1 : 0)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => AnyTileAt(x, y, tile => tile is Static or Multi && StaticFilters.IsTree(tile.Graphic, out _)) ? 1 : 0)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AnyTileAt`](EN-Runtime-Helpers-4#helper-42378e27d1bdc949): `AnyTileAt(x, y, tile => tile is Static or Multi && StaticFilters.IsTree(tile.Graphic, out _))`.
- [`ClassicUO.Game.Data.StaticFilters.IsTree`](EN-Runtime-Helpers-1#helper-1abf1140c6ee4ffe): `StaticFilters.IsTree(tile.Graphic, out _)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int IsTreeTile(int x, int y) => Invoke(() => AnyTileAt(x, y, tile =>

            tile is Static or Multi && StaticFilters.IsTree(tile.Graphic, out _)) ? 1 : 0);
```

<a id="helper-873267b0dfd86703"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsWarMode`

Returns the value of the expression below.

**Parameters:** `id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2269`.

`public int IsWarMode(int id)`

**Result:** `int`.

**Result:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.InWarMode == true ? 1 : 0)`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.InWarMode == true ? 1 : 0)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.InWarMode == true ? 1 : 0)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.World.Get`](EN-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int IsWarMode(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.InWarMode == true ? 1 : 0);
```

<a id="helper-8ebb5cf079577d68"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindMobile`

Returns the value of the expression below.

**Parameters:** `mobile`, `wantedTypes`, `wantedColors`, `range`, `ignoredTypes`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4054`.

`private bool MatchesFindMobile(Mobile mobile, HashSet<ushort> wantedTypes, HashSet<ushort> wantedColors, int range, IgnoreTypeFilter ignoredTypes)`

**Result:** `bool`.

**Calls:** `IsSelfMobile`, `MatchesFindIdentity`, `MatchesFindMobileRange`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsSelfMobile`](EN-Runtime-Helpers-F#helper-f9c40f5c90b53d69): `IsSelfMobile(mobile)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindIdentity`](EN-Runtime-Helpers-E#helper-e34580175037abcd): `MatchesFindIdentity(mobile, wantedTypes, wantedColors, ignoredTypes)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindIdentity`](EN-Runtime-Helpers-B#helper-bb55b71da8d952dc): `MatchesFindIdentity(mobile, wantedTypes, wantedColors, ignoredTypes)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindMobileRange`](EN-Runtime-Helpers-0#helper-03f0f9154f071a35): `MatchesFindMobileRange(mobile, range)`.

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `id`, `delay`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1491`.

`public void OpenContainer(int id, int delay)`

**Result:** `void`.

**Calls:** `UseObject`, `Wait`.

**Conditions:** `delay > 0`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](EN-Runtime-Helpers-7#helper-712e0fa86f80746d): `UseObject(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](EN-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `Wait(delay)`.

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `text`, `textColorRgb`, `backgroundColorRgb`, `fontSize`, `fontName`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1862`.

`public void PrintFormattedJournal(string text, int textColorRgb, int backgroundColorRgb,

            int fontSize, string fontName)`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { using var journalContext = new JournalMessageContext("script"); text ??= string.Empty; int effectivePointSize = Math.Clamp(fontSize <= 0 ? 10 : fontSize, 4, 72); string effectiveFontName = string.IsNullOrWhiteSpace(fontName) ? "Consolas" : fontName.Trim(); uint textArgb = 0xFF000000u | (unchecked((uint)textColorRgb) & 0x00FFFFFFu); ushort hue = ClientFontManager.FindNearestUoHue(textArgb); // ClassicUO's in-world system chat uses UO font IDs rather than arbitrary // desktop point sizes. Map the requested point size to a stable UO font // index while retaining the exact Stealth formatting request in IDE output. byte uoFont = (byte)Math.Clamp((effectivePointSize + 1) / 3, 0, byte.MaxValue); GameActions.Print(_world, text, hue, SCRIPT_PRINT_MESSAGE_TYPE, uoFont, true); string background = backgroundColorRgb < 0 ? "default" : $"#{(unchecked((uint)backgroundColorRgb) & 0x00FFFFFFu):X6}"; _manager.AppendIdeOutput(_scriptKey, $"UO.AddToSystemJournalEx [text=#{(textArgb & 0x00FFFFFFu):X6}; bg={background}; " + $"font='{effectiveFontName}' {effectivePointSize}pt; uoFont={uoFont}; hue=0x{hue:X4}] {text}"); ReportStatus($"UO.AddToSystemJournalEx formatted journal line: {effectiveFontName} " + $"{effectivePointSize}pt, background {background}"); })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { using var journalContext = new JournalMessageContext("script"); text ??= string.Empty; int effectivePointSize = Math.Clamp(fontSize <= 0 ? 10 : fontSize, 4, 72); string effectiveFontName = string.IsNullOrWhiteSpace(fontName) ? "Consolas" : fontName.Trim(); uint textArgb = 0xFF000000u | (unchecked((uint)textColorRgb) & 0x00FFFFFFu); ushort hue = ClientFontManager.FindNearestUoHue(textArgb); // ClassicUO's in-world system chat uses UO font IDs rather than arbitrary // desktop point sizes. Map the requested point size to a stable UO font // index while retaining the exact Stealth formatting request in IDE output. byte uoFont = (byte)Math.Clamp((effectivePointSize + 1) / 3, 0, byte.MaxValue); GameActions.Print(_world, text, hue, SCRIPT_PRINT_MESSAGE_TYPE, uoFont, true); string background = backgroundColorRgb < 0 ? "default" : $"#{(unchecked((uint)backgroundColorRgb) & 0x00FFFFFFu):X6}"; _manager.AppendIdeOutput(_scriptKey, $"UO.AddToSystemJournalEx [text=#{(textArgb & 0x00FFFFFFu):X6}; bg={background}; " + $"font='{effectiveFontName}' {effectivePointSize}pt; uoFont={uoFont}; hue=0x{hue:X4}] {text}"); ReportStatus($"UO.AddToSystemJournalEx formatted journal line: {effectiveFontName} " + $"{effectivePointSize}pt, background {background}"); })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.GameActions.Print`](EN-Runtime-Helpers-8#helper-89cbe387e77a228d): `GameActions.Print(_world, text, hue, SCRIPT_PRINT_MESSAGE_TYPE, uoFont, true)`.
- [`ClassicUO.Game.Managers.YokoInjectionManager.AppendIdeOutput`](EN-Runtime-Helpers-7#helper-702ffdfad01fe639): `_manager.AppendIdeOutput(_scriptKey, $"UO.AddToSystemJournalEx [text=#{(textArgb & 0x00FFFFFFu):X6}; bg={background}; " + $"font='{effectiveFontName}' {effectivePointSize}pt; uoFont={uoFont}; hue=0x{hue:X4}] {text}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReportStatus`](EN-Runtime-Helpers-4#helper-4ae64a5b7df51418): `ReportStatus($"UO.AddToSystemJournalEx formatted journal line: {effectiveFontName} " + $"{effectivePointSize}pt, background {background}")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void PrintFormattedJournal(string text, int textColorRgb, int backgroundColorRgb,

            int fontSize, string fontName) => Invoke(() =>

        {

            using var journalContext = new JournalMessageContext("script");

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

                + $"font='{effectiveFontName}' {effectivePointSize}pt; uoFont={uoFont}; hue=0x{hue:X4}] {text}");

            ReportStatus($"UO.AddToSystemJournalEx formatted journal line: {effectiveFontName} "

                + $"{effectivePointSize}pt, background {background}");

        });
```

<a id="helper-86693446ce07994f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RenameMobile`

Performs the displayed calls and state updates.

**Parameters:** `mobileId`, `name`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:296`.

`public void RenameMobile(int mobileId, string name)`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.Rename((uint)mobileId, name ?? string.Empty))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.Rename((uint)mobileId, name ?? string.Empty))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.GameActions.Rename`](EN-Runtime-Helpers-8#helper-874ad1f13e963f10): `GameActions.Rename((uint)mobileId, name ?? string.Empty)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void RenameMobile(int mobileId, string name) => Invoke(() => GameActions.Rename((uint)mobileId, name ?? string.Empty));
```

<a id="helper-8bbd2de8d27cc8d9"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Salute`

Performs the displayed calls and state updates.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1578`.

`public void Salute()`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.EmoteAction("salute"))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.EmoteAction("salute"))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.GameActions.EmoteAction`](EN-Runtime-Helpers-5#helper-55d79fed3ee50496): `GameActions.EmoteAction("salute")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Salute() => Invoke(() => GameActions.EmoteAction("salute"));
```

<a id="helper-8bd8b705484ddc52"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Say`

Performs the displayed calls and state updates.

**Parameters:** `message`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1563`.

`public void Say(string message)`

**Result:** `void`.

**Calls:** `SendServerSpeech`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendServerSpeech`](EN-Runtime-Helpers-6#helper-602536a93282a34d): `SendServerSpeech("UO.Say", message)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Say(string message) => SendServerSpeech("UO.Say", message);
```

<a id="helper-8489c61cbb8d66e4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`

Returns the value of the expression below.

**Parameters:** `triggerId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2959`.

`public int SendGumpSelect(int triggerId)`

**Result:** `int`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { Gump gump = _selectedServerGump != null && !_selectedServerGump.IsDisposed ? _selectedServerGump : ServerGumpsUnsafe().LastOrDefault(); return SendGumpButtonUnsafe(gump, triggerId, "no active server gump"); })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { Gump gump = _selectedServerGump != null && !_selectedServerGump.IsDisposed ? _selectedServerGump : ServerGumpsUnsafe().LastOrDefault(); return SendGumpButtonUnsafe(gump, triggerId, "no active server gump"); })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`](EN-Runtime-Helpers-A#helper-a57b7cbc80e78733): `ServerGumpsUnsafe()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpButtonUnsafe`](EN-Runtime-Helpers-C#helper-ca8591b9bc40b00a): `SendGumpButtonUnsafe(gump, triggerId, "no active server gump")`.

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `distance`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:205`.

`public void SetFindVertical(int distance)`

**Result:** `void`.

**Calls:** `Math.Clamp`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SetFindVertical(int distance) => State.FindVertical = Math.Clamp(distance, 0, 120);
```

<a id="helper-8b45c5b28accf6aa"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`

Performs the displayed calls and state updates.

**Parameters:** `index`, `text`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2182`.

`public void SetJournalLine(int index, string text)`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { JournalEntry entry = GetJournalEntryUnsafe(index); if (entry != null) { entry.Text = text ?? string.Empty; } })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { JournalEntry entry = GetJournalEntryUnsafe(index); if (entry != null) { entry.Text = text ?? string.Empty; } })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalEntryUnsafe`](EN-Runtime-Helpers-0#helper-0c71644120c75598): `GetJournalEntryUnsafe(index)`.

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `enabled`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3898`.

`public void SetSpeechFilter(int enabled)`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _manager.SetSpeechFilter(enabled != 0))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _manager.SetSpeechFilter(enabled != 0))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.YokoInjectionManager.SetSpeechFilter`](EN-Runtime-Helpers-B#helper-bb0e3bc7e2a8da7d): `_manager.SetSpeechFilter(enabled != 0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SetSpeechFilter(int enabled) => Invoke(() => _manager.SetSpeechFilter(enabled != 0));
```

<a id="helper-8632242dbf20d835"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`

Performs the displayed calls and state updates.

**Parameters:** `id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:846`.

`public void WaitTargetObject(int id)`

**Result:** `void`.

**Calls:** `_manager.QueueTarget`.

**Calls:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.QueueTarget`](EN-Runtime-Helpers-7#helper-7f8e9cdda7f8f815): `_manager.QueueTarget((uint)id, _cancellationToken)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(int id) => _manager.QueueTarget((uint)id, _cancellationToken);
```

<a id="helper-89798e431c178be2"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.ClearPendingTargets`

Performs the displayed calls and state updates.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3305`.

`internal void ClearPendingTargets()`

**Result:** `void`.

**Calls:** `_pendingTargets.TryDequeue`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal void ClearPendingTargets()
        {
            lock (_pendingTargetLock)
                while (_pendingTargets.TryDequeue(out _)) { }
        }
```

<a id="helper-890007b3eb93b72b"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.GetScriptName`

Returns the value of the expression below.

**Parameters:** `index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:2811`.

`internal string GetScriptName(int index)`

**Result:** `string`.

**Result:** `ElementAt(RunningScripts(), index)?.Name ?? string.Empty`.

**Calls:** `ElementAt`, `RunningScripts`.

**Calls:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.ElementAt`](EN-Runtime-Helpers-A#helper-ab38093cb8f57230): `ElementAt(RunningScripts(), index)`.
- [`ClassicUO.Game.Managers.YokoInjectionManager.RunningScripts`](EN-Runtime-Helpers-5#helper-5a80738326fc1656): `RunningScripts()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal string GetScriptName(int index) => ElementAt(RunningScripts(), index)?.Name ?? string.Empty;
```

<a id="helper-8b322215ccfd5280"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.RequestedAutoloadPath`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3545`.

`private string RequestedAutoloadPath()`

**Result:** `string`.

**Calls:** `string.IsNullOrWhiteSpace`, `Path.GetFullPath`, `Path.Combine`, `Path.GetFileName`, `requested.Trim`.

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Map/Map.cs:251`.

`public IEnumerable<Chunk> GetUsedChunks()`

**Result:** `IEnumerable<Chunk>`.

**Calls:** `GetChunk`.

Internal implementation code; this is not a standalone script.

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

Returns the value of the expression below.

**Parameters:** `before`, `after`

**Source:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/SystemChatControl.cs:458`.

`internal static bool NeedsDirectViewportFallback(long before, long after)`

**Result:** `bool`.

**Result:** `before == after`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal static bool NeedsDirectViewportFallback(long before, long after) => before == after;
```

<a id="helper-80b4cf5425c285da"></a>
## `InjectionScript.Runtime.FollowStopCondition.Parse`

Parses or resolves the argument using the rules shown in the code.

**Parameters:** `value`, `coordinateGoal`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/FollowStopCondition.cs:64`.

`public static FollowStopCondition[] Parse(InjectionValue value, bool coordinateGoal = false)`

**Result:** `FollowStopCondition[]`.

**Result:** `result`.

**Calls:** `Fields.TryGetValue`, `(row.Array[0].String ?? string.Empty).Trim`, `row.Array[1].String.Trim`, `double.IsNaN`, `double.IsInfinity`.

**Conditions:** `value.Kind != InjectionValueKind.Array`; `row.Kind != InjectionValueKind.Array || row.Array.Length != 3
                    || row.Array[0].Kind != InjectionValueKind.String || row.Array[1].Kind != InjectionValueKind.String
                    || !Fields.TryGetValue((row.Array[0].String ?? string.Empty).Trim(), out FollowStopField field)`; `threshold.Kind != InjectionValueKind.Integer && threshold.Kind != InjectionValueKind.Decimal`; `double.IsNaN(number) || double.IsInfinity(number)`.

Internal implementation code; this is not a standalone script.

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

Returns the value of the expression below.

**Parameters:** `value`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs:46`.

`private static int GetWordCount(string value)`

**Result:** `int`.

**Result:** `GetWordCount(value," ")`.

**Calls:** `GetWordCount`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApi.GetWordCount`](EN-Runtime-Helpers-F#helper-f9e5e3193e9db113): `GetWordCount(value," ")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private static int GetWordCount(string value) => GetWordCount(value," ");
```

<a id="helper-812cbe9bfc200785"></a>
## `InjectionScript.Runtime.InjectionApiUO.AddObject`

Performs the displayed calls and state updates.

**Parameters:** `name`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3903`.

`public void AddObject(string name)`

**Result:** `void`.

**Calls:** `SystemMessage`, `bridge.AddObject`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"What is {name}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddObject`](EN-Runtime-Helpers-B#helper-bae4387b6e5cc548): `bridge.AddObject(name)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void AddObject(string name)

        {

            SystemMessage($"What is {name}");

            bridge.AddObject(name);

        }
```

<a id="helper-893dcbb12d3c5ddf"></a>
## `InjectionScript.Runtime.InjectionApiUO.ConColor`

Performs the displayed calls and state updates.

**Parameters:** `color`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6071`.

`public void ConColor(InjectionValue color)`

**Result:** `void`.

**Calls:** `NumberConversions.ToInt`.

**Calls:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void ConColor(InjectionValue color)

        {

            systemMessageColor = NumberConversions.ToInt(color);

        }
```

<a id="helper-86286c7d9d442e61"></a>
## `InjectionScript.Runtime.InjectionApiUO.Count`

Returns the value of the expression below.

**Parameters:** `type`, `color`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5310`.

`public int Count(InjectionValue type, InjectionValue color)`

**Result:** `int`.

**Result:** `Count(ResolveType(type), NumberConversions.ToInt(color), 0)`.

**Calls:** `Count`, `ResolveType`, `NumberConversions.ToInt`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.Count`](EN-Runtime-Helpers-7#helper-73a4608ab82c8f8d): `Count(ResolveType(type), NumberConversions.ToInt(color), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Count(InjectionValue type, InjectionValue color) 

            => Count(ResolveType(type), NumberConversions.ToInt(color), 0);
```

<a id="helper-8d396f97bf6e0f77"></a>
## `InjectionScript.Runtime.InjectionApiUO.CurrentJournalTime`

Checks the conditions below and returns the displayed result.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5595`.

`private int CurrentJournalTime()`

**Result:** `int`.

**Result:** `0`; `milliseconds >= int.MaxValue ? int.MaxValue : (int)milliseconds`.

**Conditions:** `milliseconds <= 0d`.

Internal implementation code; this is not a standalone script.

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

Returns the value of the expression below.

**Parameters:** `fields`, `figureText`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1219`.

`string SerializeMapFigure(int[] fields, string figureText)`

**Result:** `string`.

**Result:** `string.Join("|", fields.Select(value => value.ToString(CultureInfo.InvariantCulture))) + "|" + (figureText ?? string.Empty)`.

**Calls:** `string.Join`, `fields.Select`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
string SerializeMapFigure(int[] fields, string figureText)

                => string.Join("|", fields.Select(value => value.ToString(CultureInfo.InvariantCulture))) + "|" + (figureText ?? string.Empty);
```

<a id="helper-8a41c22f02754ec9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1638`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelWaitTarget`](EN-Runtime-Helpers-D#helper-d2b93e82972cdefd): `bridge.CancelWaitTarget()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "cancelwaittarget": bridge.CancelWaitTarget(); return InjectionValue.Unit;
```

<a id="helper-80a2a28531973060"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1817`.

**Result:** `new InjectionValue(bridge.CheckLag(Arg(0, 10_000)))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](EN-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(Arg(0, 10_000))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, 10_000)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "checklag": return new InjectionValue(bridge.CheckLag(Arg(0, 10_000)));
```

<a id="helper-8c66bd14721298cc"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1820`.

**Result:** `InjectionValue.Unit`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "clearbadobjectlist": state.BadObjects.Clear(); return InjectionValue.Unit;
```

<a id="helper-87168b9cbcf46ef5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1290`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearAutoShopRules`](EN-Runtime-Helpers-C#helper-c1920a4db418e1d5): `bridge.ClearAutoShopRules()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "clearshoplist":

                    bridge.ClearAutoShopRules(); return InjectionValue.Unit;
```

<a id="helper-80310dd9ab0dcfee"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1643`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget`](EN-Runtime-Helpers-2#helper-2468e7f368bf3a7c): `bridge.RequestClientTarget(false)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "clientrequestobjecttarget": bridge.RequestClientTarget(false); return InjectionValue.Unit;
```

<a id="helper-85822abf6387f354"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1607`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientGump`](EN-Runtime-Helpers-F#helper-fe5fbb7fdda432f9): `bridge.CloseClientGump(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "closeclientgump": bridge.CloseClientGump(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-80c5f9c3300a8c95"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1235`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](EN-Runtime-Helpers-7#helper-7ea4efb7a9a3052c): `bridge.TextPrint(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](EN-Runtime-Helpers-1#helper-1a586c0558acf8ce): `bridge.TextOpen()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "fillinfowindow":

                    bridge.TextPrint(Text(0));

                    bridge.TextOpen();

                    return InjectionValue.Unit;
```

<a id="helper-8f87827c430449b2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1371`.

**Result:** `new InjectionValue(arguments.Length > 0 ? bridge.GetDexterity(Arg(0)) : bridge.Dexterity)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDexterity`](EN-Runtime-Helpers-1#helper-12bac4ff36dd5626): `bridge.GetDexterity(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](EN-Runtime-Helpers-F#helper-f76f5f03e7989549): `bridge.Dexterity`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getdex": return new InjectionValue(arguments.Length > 0 ? bridge.GetDexterity(Arg(0)) : bridge.Dexterity);
```

<a id="helper-8eba7024948fb4b2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1883`.

**Result:** `new InjectionValue(Array.Empty<InjectionValue>())`.

**Conditions:** `bridge is IApiGumpAccess reader`; `snapshot == null || state.IgnoredGumpIds.Contains(snapshot.Id) || state.IgnoredGumpSerials.Contains(snapshot.Serial)`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpId`](EN-Runtime-Helpers-F#helper-f0d69cebbaf39a63): `bridge.GetGumpId(index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpSerial`](EN-Runtime-Helpers-6#helper-6fdb3556f671bdc9): `bridge.GetGumpSerial(index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpTextLines`](EN-Runtime-Helpers-B#helper-be77d177108fe6c2): `bridge.GetGumpTextLines(index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpButtonsDescription`](EN-Runtime-Helpers-3#helper-352001114b04db6b): `bridge.GetGumpButtonsDescription(index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpFullLines`](EN-Runtime-Helpers-B#helper-b325a22fb70e6175): `bridge.GetGumpFullLines(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](EN-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(snapshot.Text)`.
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](EN-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(snapshot.Buttons)`.
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](EN-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(snapshot.Controls)`.

Internal implementation code; this is not a standalone script.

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

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1374`.

**Result:** `new InjectionValue(arguments.Length > 0 ? bridge.GetMana(Arg(0)) : bridge.Mana)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMana`](EN-Runtime-Helpers-1#helper-155ae2b4d7d0e9b1): `bridge.GetMana(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`](EN-Runtime-Helpers-3#helper-3233fd8bd13bf59f): `bridge.Mana`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getmana": return new InjectionValue(arguments.Length > 0 ? bridge.GetMana(Arg(0)) : bridge.Mana);
```

<a id="helper-8a6f53c3b388b9ba"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1352`.

**Result:** `new InjectionValue(state.WalkUnmountTimer)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getwalkunmounttimer": return new InjectionValue(state.WalkUnmountTimer);
```

<a id="helper-8a3e7a99e0656c67"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2041`.

**Result:** `new InjectionValue(selectedJournalEntry?.Font ?? 0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "linetextfont": return new InjectionValue(selectedJournalEntry?.Font ?? 0);
```

<a id="helper-8e3b20d44576e177"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1710`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyCanLoot`](EN-Runtime-Helpers-1#helper-1f2ec060ab360d7d): `bridge.PartyCanLoot(Arg(0) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "partycanlootme": bridge.PartyCanLoot(Arg(0) != 0); return InjectionValue.Unit;
```

<a id="helper-8773db800170fd7c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1704`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartySay`](EN-Runtime-Helpers-5#helper-5b4dd54cb4f3c7c1): `bridge.PartySay(Text(1), Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "partyprivatemessageto": bridge.PartySay(Text(1), Arg(0)); return InjectionValue.Unit;
```

<a id="helper-8747d5e23e05a90a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1270`.

**Result:** `new InjectionValue(bridge.PlayWav(Text(0)))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlayWav`](EN-Runtime-Helpers-C#helper-c05195e3122cc807): `bridge.PlayWav(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "playwav": return new InjectionValue(bridge.PlayWav(Text(0)));
```

<a id="helper-89f6b9c79991faa6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1689`.

**Result:** `new InjectionValue(0)`; `new InjectionValue(bridge.Step(Arg(0) & 7, Arg(1) != 0))`.

**Conditions:** `state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0`; `state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina`; `state.MoveOpenDoor != 0`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](EN-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`](EN-Runtime-Helpers-D#helper-ddf8ee58689cc375): `bridge.OpenDoor()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step`](EN-Runtime-Helpers-C#helper-c70034395d6b6275): `bridge.Step(Arg(0) & 7, Arg(1) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](EN-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

Internal implementation code; this is not a standalone script.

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

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1528`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopAllScripts`](EN-Runtime-Helpers-2#helper-26c16927859ea765): `bridge.StopAllScripts()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "stopallscripts": bridge.StopAllScripts(); return InjectionValue.Unit;
```

<a id="helper-8c27fea0507cb4b8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1652`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToTile`](EN-Runtime-Helpers-7#helper-78aa6e9faffa305f): `bridge.TargetToTile(0, Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "targettoxyz":

                    bridge.TargetToTile(0, Arg(0), Arg(1), Arg(2)); return InjectionValue.Unit;
```

<a id="helper-8bc5c88d4cb43eac"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1721`.

**Result:** `InjectionValue.False`; `InjectionValue.True`.

**Conditions:** `!state.MapFigures.ContainsKey(id) || !TryMapFigureArg(1, out int[] figure, out string figureText)`; `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText) == 0`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`](EN-Runtime-Helpers-3#helper-35cf24539e81de11): `TryMapFigureArg(1, out int[] figure, out string figureText)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`](EN-Runtime-Helpers-7#helper-75867d3798246055): `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::SerializeMapFigure`](EN-Runtime-Helpers-8#helper-82885928c6e118ce): `SerializeMapFigure(figure, figureText)`.

Internal implementation code; this is not a standalone script.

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

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1251`.

**Result:** `new InjectionValue(bridge.UseType(ResolveType(arguments[0]), arguments.Length > 1 ? Arg(1) : -1))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseType`](EN-Runtime-Helpers-4#helper-4cef1158a04f6ad1): `bridge.UseType(ResolveType(arguments[0]), arguments.Length > 1 ? Arg(1) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "usetype": return new InjectionValue(bridge.UseType(ResolveType(arguments[0]), arguments.Length > 1 ? Arg(1) : -1));
```

<a id="helper-867410bb7b937c11"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1258`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](EN-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(arguments)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "waitgump": CompactWaitGump(arguments); return InjectionValue.Unit;
```

<a id="helper-87940edd095a8ce0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1272`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](EN-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "waittargetobject": WaitTargetObject(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-8cca1ac7e21731cf"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2851`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.AddType`](EN-Runtime-Helpers-F#helper-f2ebe165524baff7): `AddType(arguments)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "addtype":

                    AddType(arguments);

                    break;
```

<a id="helper-89671fd2258300b2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2961`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, state.FontColor)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "fontcolor": state.FontColor = Arg(0, state.FontColor); break;
```

<a id="helper-84049abe4c67622d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3024`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](EN-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Neck")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "removeneckless": Unequip("Neck"); break;
```

<a id="helper-82c664293d06153a"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindMobile`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3755`.

`public int FindMobile()`

**Result:** `int`.

**Calls:** `FindMobile`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](EN-Runtime-Helpers-3#helper-37310f1df27789e1): `FindMobile(new InjectionValue("all"), new InjectionValue("all"), new InjectionValue("all"), new InjectionValue("all"))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int FindMobile() => FindMobile(new InjectionValue("all"), new InjectionValue("all"),

            new InjectionValue("all"), new InjectionValue("all"));
```

<a id="helper-8060738c230a8785"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

Returns the value of the expression below.

**Parameters:** `type`, `color`, `container`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4700`.

`public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)`

**Result:** `string`.

**Result:** `FindType(type, color, container, new InjectionValue(-1))`.

**Calls:** `FindType`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](EN-Runtime-Helpers-2#helper-2ab81841a345092b): `FindType(type, color, container, new InjectionValue(-1))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)

            => FindType(type, color, container, new InjectionValue(-1));
```

<a id="helper-8df9db3f1df05390"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

Returns the value of the expression below.

**Parameters:** `type`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4686`.

`public string FindType(int type)`

**Result:** `string`.

**Result:** `FindType(type, -1, -1)`.

**Calls:** `FindType`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](EN-Runtime-Helpers-3#helper-380ec0ced0eb342f): `FindType(type, -1, -1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string FindType(int type)

            => FindType(type, -1, -1);
```

<a id="helper-8ed60f2ac11541bb"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetDistance`

Returns the value of the expression below.

**Parameters:** `x1`, `y1`, `x2`, `y2`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3674`.

`public int GetDistance(int x1, int y1, int x2, int y2)`

**Result:** `int`.

**Result:** `Math.Max(dx, dy)`.

**Calls:** `Math.Abs`, `Math.Max`.

Internal implementation code; this is not a standalone script.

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

Returns the value of the expression below.

**Parameters:** `identifier`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3333`.

`public InjectionValue GetGump(string identifier)`

**Result:** `InjectionValue`.

**Result:** `LastGump(identifier, -1)`.

**Calls:** `LastGump`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](EN-Runtime-Helpers-7#helper-7961ca739090ec56): `LastGump(identifier, -1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetGump(string identifier) => LastGump(identifier, -1);
```

<a id="helper-8148f73a535b4d61"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetStatus`

Performs the displayed calls and state updates.

**Parameters:** `id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4026`.

`public void GetStatus(string id)`

**Result:** `void`.

**Calls:** `GetStatus`, `GetObject`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStatus`](EN-Runtime-Helpers-F#helper-f77c0bca38007aa5): `GetStatus(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void GetStatus(string id) => GetStatus(GetObject(id));
```

<a id="helper-83a282b59164d61f"></a>
## `InjectionScript.Runtime.InjectionApiUO.JournalColor`

Returns the value of the expression below.

**Parameters:** `index`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5512`.

`public string JournalColor(int index)`

**Result:** `string`.

**Result:** `bridge.JournalColor(index)`.

**Calls:** `bridge.JournalColor`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalColor`](EN-Runtime-Helpers-D#helper-d9a8be7a6f1f9354): `bridge.JournalColor(index)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string JournalColor(int index) => bridge.JournalColor(index);
```

<a id="helper-868ad4e4b2e9184f"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveItem`

Returns the value of the expression below.

**Parameters:** `id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4572`.

`public int MoveItem(InjectionValue id)`

**Result:** `int`.

**Result:** `CompactMoveItem(new[] { id })`.

**Calls:** `CompactMoveItem`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](EN-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id })`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id)

            => CompactMoveItem(new[] { id });
```

<a id="helper-8a3ec2864d6ecb61"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveItem`

Returns the value of the expression below.

**Parameters:** `id`, `amount`, `targetContainer`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4576`.

`public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer)`

**Result:** `int`.

**Result:** `CompactMoveItem(new[] { id, amount, targetContainer })`.

**Calls:** `CompactMoveItem`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](EN-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id, amount, targetContainer })`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer)

            => CompactMoveItem(new[] { id, amount, targetContainer });
```

<a id="helper-85d4ef8753484605"></a>
## `InjectionScript.Runtime.InjectionApiUO.ParseTypeMask::ResolveEntry`

Parses or resolves the argument using the rules shown in the code.

**Parameters:** `entry`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5060`.

`InjectionValue ResolveEntry(InjectionValue entry)`

**Result:** `InjectionValue`.

**Result:** `entry`; `new InjectionValue(string.Join("|", parts))`.

**Calls:** `(entry.String ?? string.Empty).Split`, `state.Types.TryGet`, `graphic.ToString`, `string.Join`.

**Conditions:** `entry.Kind != InjectionValueKind.String`; `state.Types.TryGet(parts[i], out int graphic)`.

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `key`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5373`.

`public void Press(int key)`

**Result:** `void`.

**Calls:** `KeyPress`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](EN-Runtime-Helpers-B#helper-bf13ca12b8aed727): `KeyPress(key)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Press(int key) => KeyPress(key);
```

<a id="helper-8f96978554de3410"></a>
## `InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`

Returns the value of the expression below.

**Parameters:** `gumpIndex`, `triggerId`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3319`.

`public int SendGumpSelect(InjectionValue gumpIndex, InjectionValue triggerId)`

**Result:** `int`.

**Result:** `bridge.SendGumpSelect(NumberConversions.ToInt(gumpIndex), NumberConversions.ToInt(triggerId))`.

**Calls:** `bridge.SendGumpSelect`, `NumberConversions.ToInt`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`](EN-Runtime-Helpers-7#helper-7f6262f238ee69ed): `bridge.SendGumpSelect(NumberConversions.ToInt(gumpIndex), NumberConversions.ToInt(triggerId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(gumpIndex)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(triggerId)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(InjectionValue gumpIndex, InjectionValue triggerId)

            => bridge.SendGumpSelect(NumberConversions.ToInt(gumpIndex), NumberConversions.ToInt(triggerId));
```

<a id="helper-89796c5f99edc758"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`

Performs the displayed calls and state updates.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4449`.

`public void SetReceivingContainer()`

**Result:** `void`.

**Calls:** `UnsetReceivingContainer`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](EN-Runtime-Helpers-6#helper-6e1579df57826268): `UnsetReceivingContainer()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer() => UnsetReceivingContainer();
```

<a id="helper-8413268c9ac41c6f"></a>
## `InjectionScript.Runtime.InjectionApiUO.TicksSkill`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3458`.

`public int TicksSkill()`

**Result:** `int`.

**Result:** `ticksSkill`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int TicksSkill() => ticksSkill;
```

<a id="helper-852f23a33a98af54"></a>
## `InjectionScript.Runtime.InjectionApiUO.TicksUse`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3457`.

`public int TicksUse()`

**Result:** `int`.

**Result:** `ticksUse`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int TicksUse() => ticksUse;
```

<a id="helper-8d9d6e46aa94a6d8"></a>
## `InjectionScript.Runtime.InjectionApiUO.Track`

Performs the displayed calls and state updates.

**Parameters:** `flagRaw`, `x`, `y`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6090`.

`public void Track(InjectionValue flagRaw, InjectionValue x, InjectionValue y)`

**Result:** `void`.

**Calls:** `Track`, `NumberConversions.ToInt`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.Track`](EN-Runtime-Helpers-5#helper-51a1670bee6192d4): `Track(NumberConversions.ToInt(flagRaw), NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(flagRaw)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(y)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Track(InjectionValue flagRaw, InjectionValue x, InjectionValue y)

            => Track(NumberConversions.ToInt(flagRaw), NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<a id="helper-8a0726e6499cc3df"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseType`

Returns the value of the expression below.

**Parameters:** `type`, `color`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4071`.

`public int UseType(string type, string color)`

**Result:** `int`.

**Result:** `UseType(ResolveType(type), NumberConversions.ToInt(color))`.

**Calls:** `UseType`, `ResolveType`, `NumberConversions.ToInt`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](EN-Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(ResolveType(type), NumberConversions.ToInt(color))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(color)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int UseType(string type, string color) => UseType(ResolveType(type), NumberConversions.ToInt(color));
```

<a id="helper-8cc3fe90ea182ad3"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType`

Performs the displayed calls and state updates.

**Parameters:** `id`, `type`, `color`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4343`.

`public void WaitTargetObjectType(InjectionValue id, InjectionValue type, InjectionValue color)`

**Result:** `void`.

**Calls:** `GetObject`, `bridge.FindType`, `ResolveType`, `NumberConversions.ToInt`, `SystemMessage`, `bridge.CancelNextTarget`, `bridge.WaitTargetObject`.

**Conditions:** `first <= 0 || second <= 0`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](EN-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.WaitTargetObjectType: object or ground item not found")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelNextTarget`](EN-Runtime-Helpers-1#helper-144c9f8a441eb698): `bridge.CancelNextTarget()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](EN-Runtime-Helpers-F#helper-f8090edc466b00b8): `bridge.WaitTargetObject(first, second)`.

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `selector`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4283`.

`public void WaitTargetTile(InjectionValue selector)`

**Result:** `void`.

**Calls:** `(selector.String ?? string.Empty).Trim`, `name.Equals`, `bridge.LastTile`, `Array.Empty<int>`, `SystemMessage`, `bridge.CancelNextTarget`, `bridge.WaitTargetTile`, `Timer`.

**Conditions:** `!name.Equals("lasttile", StringComparison.OrdinalIgnoreCase)`; `tile.Length < 4`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile`](EN-Runtime-Helpers-6#helper-6b1024548571bd2e): `bridge.LastTile()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.WaitTargetTile: lasttile is unavailable; next target request canceled.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelNextTarget`](EN-Runtime-Helpers-1#helper-144c9f8a441eb698): `bridge.CancelNextTarget()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetTile`](EN-Runtime-Helpers-0#helper-0272bb374f8ce9dc): `bridge.WaitTargetTile(tile[0], tile[1], tile[2], tile[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](EN-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Internal implementation code; this is not a standalone script.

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

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4712`.

`values`

**Result:** `values`.

**Result:** `new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))`.

**Calls:** `FindAnyType`, `CombineMask`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](EN-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](EN-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a id="helper-8cb3f404e4bef89a"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDexterity]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1032`.

**Result:** `bridge.Dexterity`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](EN-Runtime-Helpers-F#helper-f76f5f03e7989549): `bridge.Dexterity`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.Dexterity
```

<a id="helper-80b49df5e3c4b298"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFollowers]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1048`.

**Result:** `bridge.Followers`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](EN-Runtime-Helpers-E#helper-ed45f403e8e17b24): `bridge.Followers`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.Followers
```

<a id="helper-8e30cdfdb2e0e596"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [ResistPhysical]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1042`.

**Result:** `bridge.Armor`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](EN-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

<a id="helper-8da1f65e2c8e3fd4"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Result:** `getter(bridge.Self)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-8711857b1baa1674"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**Result:** `value`.

**Result:** `getter(GetObject(value))`.

**Calls:** `getter`, `GetObject`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-8994a76aa8e65e79"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Result:** `getter(bridge.Self)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-8e4e8203568b126e"></a>
## `InjectionScript.Runtime.State.Globals.SetGlobal`

Performs the displayed calls and state updates.

**Parameters:** `string name, int value`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:43`.

`public void SetGlobal(string name, int value)`

**Result:** `void`.

**Calls:**

- `SetGlobal`
- `value.ToString`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SetGlobal(string name, int value) => SetGlobal(name, value.ToString(CultureInfo.InvariantCulture));
```

<a id="helper-8a234afbec298db8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InspectableGumpsUnsafe`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4185`.

`private List<Gump> InspectableGumpsUnsafe()`

**Result:** `List<Gump>`.

**Calls:**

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

Internal implementation code; this is not a standalone script.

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
