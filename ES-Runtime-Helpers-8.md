[Українська](Runtime-Helpers-8) · [Русский](RU-Runtime-Helpers-8) · [English](EN-Runtime-Helpers-8) · [Deutsch](DE-Runtime-Helpers-8) · [Français](FR-Runtime-Helpers-8) · [Italiano](IT-Runtime-Helpers-8) · [Español](ES-Runtime-Helpers-8) · [繁體中文](ZH-TW-Runtime-Helpers-8) · [日本語](JA-Runtime-Helpers-8) · [한국어](KO-Runtime-Helpers-8)

# Funciones auxiliares 8

Código interno de implementación; no es un script independiente.

<a id="helper-8072c760856f7bb8"></a>
## `ClassicUO.CSharp.CSharpCallbacks.Exists`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string name`

**Origen:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:138`.

`public bool Exists(string name)`

**Resultado:** `bool`.

**Llamadas:**

- [`Verify`](ES-Runtime-Helpers-1#helper-10c404164737c275)
- `routines.ContainsKey`
- `(name ?? "").Trim`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public bool Exists(string name) { Verify(); lock (sync) return routines.ContainsKey((name ?? "").Trim()); }
```


<a id="helper-89cbe387e77a228d"></a>
## `ClassicUO.Game.GameActions.Print`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `World world, string message, ushort hue = 946, MessageType type = MessageType.Regular, byte font = 3, bool unicode = true`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:494`.

`public static void Print(World world, string message, ushort hue = 946, MessageType type = MessageType.Regular, byte font = 3, bool unicode = true)`

**Resultado:** `void`.

**Llamadas:**

- [`Print`](ES-Runtime-Helpers-4#helper-44b170b4329ed744) ([2](ES-Runtime-Helpers-8#helper-89cbe387e77a228d))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public static void Print(World world, string message, ushort hue = 946, MessageType type = MessageType.Regular, byte font = 3, bool unicode = true)
        {
            using var journalOrigin = CreateLocalPrintJournalContext();
            PrintToViewport(world, message, hue, type, font, unicode);
        }
```


<a id="helper-874ad1f13e963f10"></a>
## `ClassicUO.Game.GameActions.Rename`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `uint serial, string name`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:853`.

`public static void Rename(uint serial, string name)`

**Resultado:** `void`.

**Llamadas:**

- `Socket.Send_RenameRequest`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public static void Rename(uint serial, string name)
        {
            Socket.Send_RenameRequest(serial, name);
        }
```


<a id="helper-86bd223c571d45dd"></a>
## `ClassicUO.Game.GameActions.RequestPartyAccept`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `uint serial`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:574`.

`public static void RequestPartyAccept(uint serial)`

**Resultado:** `void`.

**Llamadas:**

- `Socket.Send_PartyAccept`
- `UIManager.GetGump<PartyInviteGump>`
- `.Dispose`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public static void RequestPartyAccept(uint serial)
        {
            Socket.Send_PartyAccept(serial);

            UIManager.GetGump<PartyInviteGump>()?.Dispose();
        }
```


<a id="helper-847707134f53f931"></a>
## `ClassicUO.Game.GameActions.ShouldTrackLocalViewportLine`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `MessageType type`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:401`.

`internal static bool ShouldTrackLocalViewportLine(MessageType type)`

**Resultado:** `bool`.

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal static bool ShouldTrackLocalViewportLine(MessageType type) =>
            type == MessageType.Regular || type == MessageType.System;
```


<a id="helper-8ecb763de5c4133f"></a>
## `ClassicUO.Game.GameActions.ToggleWarMode`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `PlayerMobile player`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:25`.

`public static void ToggleWarMode(PlayerMobile player)`

**Resultado:** `void`.

**Llamadas:**

- [`RequestWarMode`](ES-Runtime-Helpers-C#helper-ce847b2c49c17f73)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public static void ToggleWarMode(PlayerMobile player)
        {
            RequestWarMode(player, !player.InWarMode);
        }
```


<a id="helper-81fd871a61dae74c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:180`.

`public int Backpack`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `player.FindItemByLayer`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Backpack => Invoke(() => _world.Player is { IsDestroyed: false } player

            ? unchecked((int)(player.FindItemByLayer(Layer.Backpack)?.Serial ?? 0)) : 0);
```


<a id="helper-8cd1cf66093f5349"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string profileName, string shardName, string characterName`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:549`.

`public int ChangeProfileSelection(string profileName, string shardName, string characterName)`

**Resultado:** `int`.

**Condiciones:**

- `_world.SessionControl != null`
- `NetClient.Socket.IsConnected || NetClient.Socket.IsConnecting || _world.InGame`
- `_manager.RunningScriptCount > 1`
- `string.IsNullOrWhiteSpace(profileName)`

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`ReportStatus`](ES-Runtime-Helpers-4#helper-4ae64a5b7df51418)
- `string.IsNullOrWhiteSpace`
- `shardName.Trim`
- [`ProfileManager.TryResolveProfileCharacter`](ES-Runtime-Helpers-9#helper-951185af73604480)
- `profileName.Trim`
- `characterName.Trim`
- [`ProfileManager.SaveCurrentProfile`](ES-Runtime-Helpers-9#helper-9be8ea55ee371758)
- [`ProfileManager.UnLoadProfile`](ES-Runtime-Helpers-D#helper-db1e8278040d6340)
- `Settings.GlobalSettings.Save`
- [`LastCharacterManager.OverrideLastCharacter`](ES-Runtime-Helpers-7#helper-7f3960604d6a8f53)

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:957`.

`public int ClientTargetResponsePresent()`

**Resultado:** `int`.

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int ClientTargetResponsePresent() => _clientTargetResponsePresent ? 1 : 0;
```


<a id="helper-8f8f96c321639b24"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseGumpUnsafe`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Gump gump`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3310`.

`private void CloseGumpUnsafe(Gump gump)`

**Resultado:** `void`.

**Condiciones:**

- `gump?.CanCloseWithRightClick == true`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private void CloseGumpUnsafe(Gump gump)
        {
            if (gump?.CanCloseWithRightClick == true)
                DisposeServerGump(gump);
        }
```


<a id="helper-8fc98d218995ad68"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int layer, int id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2365`.

`public int Equip(int layer, int id)`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`TryEquipItem`](ES-Runtime-Helpers-5#helper-51e67633f2526e12)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Equip(int layer, int id) => Invoke(() => TryEquipItem(layer, id));
```


<a id="helper-8487d2f608321491"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEasyUO`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int number`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3577`.

`public string GetEasyUO(int number)`

**Resultado:** `string`.

**Condiciones:**

- `!OperatingSystem.IsWindows()`

**Llamadas:**

- `OperatingSystem.IsWindows`
- `Registry.CurrentUser.OpenSubKey`
- `.GetValue`
- `number.ToString`
- `.ToString`

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:305`.

`public int GetLastContainer()`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetLastContainer() => Invoke(() => (int)_world.LastContainer);
```


<a id="helper-85a5bc26826c730b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:361`.

`public string GetName(int id)`

**Resultado:** `string`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```


<a id="helper-81fff8c572040f2d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptsList`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:351`.

`public int[] GetScriptsList()`

**Resultado:** `int[]`.

**Llamadas:**

- `_manager.GetScriptsList`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int[] GetScriptsList() => _manager.GetScriptsList();
```


<a id="helper-8dde0acad3ce0eab"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatJoin`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string channel`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1907`.

`public void GlobalChatJoin(string channel)`

**Resultado:** `void`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `NetClient.Socket.Send_ChatJoinCommand`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void GlobalChatJoin(string channel) => Invoke(() => NetClient.Socket.Send_ChatJoinCommand(channel ?? string.Empty));
```


<a id="helper-812e9f307547c72b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InJournalEx`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string pattern, int limit, bool ignoreCase`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2280`.

`public int InJournalEx(string pattern, int limit, bool ignoreCase)`

**Resultado:** `int`.

**Llamadas:**

- [`FindJournal`](ES-Runtime-Helpers-A#helper-abbe6621ced40f26)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int InJournalEx(string pattern, int limit, bool ignoreCase)

            => FindJournal(pattern, null, null, limit, false, ignoreCase);
```


<a id="helper-88b67d2b832dbfba"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsContainer`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:278`.

`public int IsContainer(int id)`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int IsContainer(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.ItemData.IsContainer == true ? 1 : 0);
```


<a id="helper-83a7a9a92f5dce8e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:283`.

`public int IsHouse(int id)`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int IsHouse(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.IsMulti == true ? 1 : 0);
```


<a id="helper-8578db0117182c4c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTreeTile`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int x, int y`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:700`.

`public int IsTreeTile(int x, int y)`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`AnyTileAt`](ES-Runtime-Helpers-4#helper-42378e27d1bdc949)
- [`StaticFilters.IsTree`](ES-Runtime-Helpers-1#helper-1abf1140c6ee4ffe)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int IsTreeTile(int x, int y) => Invoke(() => AnyTileAt(x, y, tile =>

            tile is Static or Multi && StaticFilters.IsTree(tile.Graphic, out _)) ? 1 : 0);
```


<a id="helper-873267b0dfd86703"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsWarMode`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2443`.

`public int IsWarMode(int id)`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int IsWarMode(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.InWarMode == true ? 1 : 0);
```


<a id="helper-8ebb5cf079577d68"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindMobile`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Mobile mobile, HashSet<ushort> wantedTypes, HashSet<ushort> wantedColors, int range, IgnoreTypeFilter ignoredTypes`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4421`.

`private bool MatchesFindMobile(Mobile mobile, HashSet<ushort> wantedTypes, HashSet<ushort> wantedColors, int range, IgnoreTypeFilter ignoredTypes)`

**Resultado:** `bool`.

**Llamadas:**

- [`IsSelfMobile`](ES-Runtime-Helpers-F#helper-f9c40f5c90b53d69)
- [`MatchesFindIdentity`](ES-Runtime-Helpers-B#helper-bb55b71da8d952dc) ([2](ES-Runtime-Helpers-E#helper-e34580175037abcd))
- [`MatchesFindMobileRange`](ES-Runtime-Helpers-0#helper-03f0f9154f071a35)

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int id, int delay`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1641`.

`public void OpenContainer(int id, int delay)`

**Resultado:** `void`.

**Condiciones:**

- `delay > 0`

**Llamadas:**

- [`UseObject`](ES-Runtime-Helpers-7#helper-712e0fa86f80746d)
- [`Wait`](ES-Runtime-Helpers-1#helper-1cb3a0d87fe32793)

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `text`, `textColorRgb`, `backgroundColorRgb`, `fontSize`, `fontName`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2253`.

`public void PrintFormattedJournal(string text, int textColorRgb, int backgroundColorRgb,

            int fontSize, string fontName)`

**Resultado:** `void`.

**Llamadas:** [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49)).

**Llamadas:**

- [`ClassicUO.Game.GameActions.Print`](ES-Runtime-Helpers-8#helper-89cbe387e77a228d): `GameActions.Print(_world, text, hue, SCRIPT_PRINT_MESSAGE_TYPE, uoFont, true)`.

Código interno de implementación; no es un script independiente.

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
            _manager.SetStatus($"UO.AddToSystemJournalEx formatted journal line: {effectiveFontName} "
                + $"{effectivePointSize}pt, background {background}", _scriptKey, alreadyInJournal: true);
        });
```

<a id="helper-86693446ce07994f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RenameMobile`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int mobileId, string name`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:329`.

`public void RenameMobile(int mobileId, string name)`

**Resultado:** `void`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.Rename`](ES-Runtime-Helpers-8#helper-874ad1f13e963f10)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void RenameMobile(int mobileId, string name) => Invoke(() => GameActions.Rename((uint)mobileId, name ?? string.Empty));
```


<a id="helper-8bbd2de8d27cc8d9"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Salute`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1741`.

`public void Salute()`

**Resultado:** `void`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.EmoteAction`](ES-Runtime-Helpers-5#helper-55d79fed3ee50496)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Salute() => Invoke(() => GameActions.EmoteAction("salute"));
```


<a id="helper-8bd8b705484ddc52"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Say`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string message`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1726`.

`public void Say(string message)`

**Resultado:** `void`.

**Llamadas:**

- [`SendServerSpeech`](ES-Runtime-Helpers-6#helper-602536a93282a34d)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Say(string message) => SendServerSpeech("UO.Say", message);
```


<a id="helper-8489c61cbb8d66e4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int triggerId`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3177`.

`public int SendGumpSelect(int triggerId)`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `ServerGumpsUnsafe().LastOrDefault`
- [`ServerGumpsUnsafe`](ES-Runtime-Helpers-A#helper-a57b7cbc80e78733)
- [`SendGumpButtonUnsafe`](ES-Runtime-Helpers-C#helper-ca8591b9bc40b00a)

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int distance`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:232`.

`public void SetFindVertical(int distance)`

**Resultado:** `void`.

**Llamadas:**

- `Math.Clamp`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetFindVertical(int distance) => State.FindVertical = Math.Clamp(distance, 0, 120);
```


<a id="helper-8b45c5b28accf6aa"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int index, string text`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2360`.

`public void SetJournalLine(int index, string text)`

**Resultado:** `void`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GetJournalEntryUnsafe`](ES-Runtime-Helpers-0#helper-0c71644120c75598)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetJournalLine(int index, string text) => Invoke(() =>
        {
            _world.Journal.ReplaceText(GetJournalEntryUnsafe(index), text);
        });
```


<a id="helper-86f8746f23acdc2f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSpeechFilter`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int enabled`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4246`.

`public void SetSpeechFilter(int enabled)`

**Resultado:** `void`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_manager.SetSpeechFilter`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetSpeechFilter(int enabled) => Invoke(() => _manager.SetSpeechFilter(enabled != 0));
```


<a id="helper-8632242dbf20d835"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:881`.

`public void WaitTargetObject(int id)`

**Resultado:** `void`.

**Llamadas:**

- `_manager.QueueTarget`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(int id) => _manager.QueueTarget((uint)id, _cancellationToken);
```


<a id="helper-89798e431c178be2"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.ClearPendingTargets`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3773`.

`internal void ClearPendingTargets()`

**Resultado:** `void`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal void ClearPendingTargets()
        {
            lock (_pendingTargetLock)
                _pendingTargets.Clear();
        }
```


<a id="helper-890007b3eb93b72b"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.GetScriptName`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int index`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3191`.

`internal string GetScriptName(int index)`

**Resultado:** `string`.

**Llamadas:**

- [`ElementAt`](ES-Runtime-Helpers-A#helper-ab38093cb8f57230)
- [`RunningScripts`](ES-Runtime-Helpers-5#helper-5a80738326fc1656)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal string GetScriptName(int index) => ElementAt(RunningScripts(), index)?.Name ?? string.Empty;
```


<a id="helper-8b322215ccfd5280"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.RequestedAutoloadPath`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:4050`.

`private string RequestedAutoloadPath()`

**Resultado:** `string`.

**Llamadas:**

- `string.IsNullOrWhiteSpace`
- `Path.GetFullPath`
- `Path.Combine`
- `Path.GetFileName`
- `requested.Trim`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private string RequestedAutoloadPath()

        {

            string requested = ProfileManager.CurrentProfile?.BadNewbieAutoloadFile;

            return string.IsNullOrWhiteSpace(requested) ? SelectedAutoloadPath

                : Path.GetFullPath(Path.Combine(AutoloadPath, Path.GetFileName(requested.Trim())));

        }
```


<a id="helper-805ba208dabe069d"></a>
## `ClassicUO.Game.Map.Map.GetUsedChunks`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Map/Map.cs:278`.

`public IEnumerable<Chunk> GetUsedChunks()`

**Resultado:** `IEnumerable<Chunk>`.

**Llamadas:**

- `GetChunk`

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `long before, long after`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/SystemChatControl.cs:458`.

`internal static bool NeedsDirectViewportFallback(long before, long after)`

**Resultado:** `bool`.

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal static bool NeedsDirectViewportFallback(long before, long after) => before == after;
```


<a id="helper-80b4cf5425c285da"></a>
## `InjectionScript.Runtime.FollowStopCondition.Parse`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue value, bool coordinateGoal = false`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/FollowStopCondition.cs:69`.

`public static FollowStopCondition[] Parse(InjectionValue value, bool coordinateGoal = false)`

**Resultado:** `FollowStopCondition[]`.

**Condiciones:**

- `value.Kind != InjectionValueKind.Array`
- `row.Kind != InjectionValueKind.Array || row.Array.Length != 3
                    || row.Array[0].Kind != InjectionValueKind.String || row.Array[1].Kind != InjectionValueKind.String
                    || !Fields.TryGetValue((row.Array[0].String ?? string.Empty).Trim(), out FollowStopField field)`
- `threshold.Kind != InjectionValueKind.Integer && threshold.Kind != InjectionValueKind.Decimal`
- `double.IsNaN(number) || double.IsInfinity(number)`

**Llamadas:**

- `Fields.TryGetValue`
- `(row.Array[0].String ?? string.Empty).Trim`
- `row.Array[1].String.Trim`
- `double.IsNaN`
- `double.IsInfinity`

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string value`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs:46`.

`private static int GetWordCount(string value)`

**Resultado:** `int`.

**Llamadas:**

- [`GetWordCount`](ES-Runtime-Helpers-8#helper-8114e5dcdc5389d5) ([2](ES-Runtime-Helpers-F#helper-f9e5e3193e9db113))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private static int GetWordCount(string value) => GetWordCount(value," ");
```


<a id="helper-812cbe9bfc200785"></a>
## `InjectionScript.Runtime.InjectionApiUO.AddObject`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string name`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4019`.

`public void AddObject(string name)`

**Resultado:** `void`.

**Llamadas:**

- [`SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97)
- [`bridge.AddObject`](ES-Runtime-Helpers-B#helper-bae4387b6e5cc548)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void AddObject(string name)

        {

            SystemMessage($"What is {name}");

            bridge.AddObject(name);

        }
```


<a id="helper-893dcbb12d3c5ddf"></a>
## `InjectionScript.Runtime.InjectionApiUO.ConColor`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue color`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6223`.

`public void ConColor(InjectionValue color)`

**Resultado:** `void`.

**Llamadas:**

- [`NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ES-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void ConColor(InjectionValue color)

        {

            systemMessageColor = NumberConversions.ToInt(color);

        }
```


<a id="helper-86286c7d9d442e61"></a>
## `InjectionScript.Runtime.InjectionApiUO.Count`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue type, InjectionValue color`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5462`.

`public int Count(InjectionValue type, InjectionValue color)`

**Resultado:** `int`.

**Llamadas:**

- [`Count`](ES-Runtime-Helpers-3#helper-3a9452d01780895a) ([2](ES-Runtime-Helpers-6#helper-65026387df1d63d1) · [3](ES-Runtime-Helpers-7#helper-73a4608ab82c8f8d) · [4](ES-Runtime-Helpers-8#helper-86286c7d9d442e61))
- [`ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4) ([2](ES-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1))
- [`NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ES-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Count(InjectionValue type, InjectionValue color) 

            => Count(ResolveType(type), NumberConversions.ToInt(color), 0);
```


<a id="helper-8d396f97bf6e0f77"></a>
## `InjectionScript.Runtime.InjectionApiUO.CurrentJournalTime`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5747`.

`private int CurrentJournalTime()`

**Resultado:** `int`.

**Condiciones:**

- `milliseconds <= 0d`

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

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

Devuelve el valor de la expresión siguiente.

**Parámetros:** `fields`, `figureText`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1298`.

`string SerializeMapFigure(int[] fields, string figureText)`

**Resultado:** `string`.

**Resultado:** `string.Join("|", fields.Select(value => value.ToString(CultureInfo.InvariantCulture))) + "|" + (figureText ?? string.Empty)`.

**Llamadas:** `string.Join`, `fields.Select`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
string SerializeMapFigure(int[] fields, string figureText)

                => string.Join("|", fields.Select(value => value.ToString(CultureInfo.InvariantCulture))) + "|" + (figureText ?? string.Empty);
```

<a id="helper-8a41c22f02754ec9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1716`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelWaitTarget`](ES-Runtime-Helpers-D#helper-d2b93e82972cdefd): `bridge.CancelWaitTarget()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "cancelwaittarget": bridge.CancelWaitTarget(); return InjectionValue.Unit;
```

<a id="helper-80a2a28531973060"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1898`.

**Resultado:** `new InjectionValue(bridge.CheckLag(Arg(0, 10_000)))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](ES-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(Arg(0, 10_000))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, 10_000)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "checklag": return new InjectionValue(bridge.CheckLag(Arg(0, 10_000)));
```

<a id="helper-8c66bd14721298cc"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1901`.

**Resultado:** `InjectionValue.Unit`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clearbadobjectlist": state.BadObjects.Clear(); return InjectionValue.Unit;
```

<a id="helper-87168b9cbcf46ef5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1366`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearAutoShopRules`](ES-Runtime-Helpers-C#helper-c1920a4db418e1d5): `bridge.ClearAutoShopRules()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clearshoplist":

                    bridge.ClearAutoShopRules(); return InjectionValue.Unit;
```

<a id="helper-80310dd9ab0dcfee"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1721`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget`](ES-Runtime-Helpers-2#helper-2468e7f368bf3a7c): `bridge.RequestClientTarget(false)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clientrequestobjecttarget": bridge.RequestClientTarget(false); return InjectionValue.Unit;
```

<a id="helper-85822abf6387f354"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1685`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientGump`](ES-Runtime-Helpers-F#helper-fe5fbb7fdda432f9): `bridge.CloseClientGump(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "closeclientgump": bridge.CloseClientGump(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-80c5f9c3300a8c95"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1314`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**

- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](ES-Runtime-Helpers-7#helper-7ea4efb7a9a3052c): `bridge.TextPrint(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "fillinfowindow": bridge.TextPrint(Text(0)); return InjectionValue.Unit;
```

<a id="helper-8f87827c430449b2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1447`.

**Resultado:** `new InjectionValue(arguments.Length > 0 ? bridge.GetDexterity(Arg(0)) : bridge.Dexterity)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDexterity`](ES-Runtime-Helpers-1#helper-12bac4ff36dd5626): `bridge.GetDexterity(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](ES-Runtime-Helpers-F#helper-f76f5f03e7989549): [`bridge.Dexterity`](ES-Runtime-Helpers-F#helper-f76f5f03e7989549).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getdex": return new InjectionValue(arguments.Length > 0 ? bridge.GetDexterity(Arg(0)) : bridge.Dexterity);
```

<a id="helper-8eba7024948fb4b2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1970`.

**Resultado:** `new InjectionValue(Array.Empty<InjectionValue>())`.

**Condiciones:** `bridge is IApiGumpAccess reader`; `snapshot == null || state.IgnoredGumpIds.Contains(snapshot.Id) || state.IgnoredGumpSerials.Contains(snapshot.Serial)`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpId`](ES-Runtime-Helpers-F#helper-f0d69cebbaf39a63): `bridge.GetGumpId(index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpSerial`](ES-Runtime-Helpers-6#helper-6fdb3556f671bdc9): `bridge.GetGumpSerial(index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpTextLines`](ES-Runtime-Helpers-B#helper-be77d177108fe6c2): `bridge.GetGumpTextLines(index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpButtonsDescription`](ES-Runtime-Helpers-3#helper-352001114b04db6b): `bridge.GetGumpButtonsDescription(index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpFullLines`](ES-Runtime-Helpers-B#helper-b325a22fb70e6175): `bridge.GetGumpFullLines(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](ES-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(snapshot.Text)`.
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](ES-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(snapshot.Buttons)`.
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](ES-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(snapshot.Controls)`.

Código interno de implementación; no es un script independiente.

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

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1450`.

**Resultado:** `new InjectionValue(arguments.Length > 0 ? bridge.GetMana(Arg(0)) : bridge.Mana)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMana`](ES-Runtime-Helpers-1#helper-155ae2b4d7d0e9b1): `bridge.GetMana(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`](ES-Runtime-Helpers-3#helper-3233fd8bd13bf59f): [`bridge.Mana`](ES-Runtime-Helpers-3#helper-3233fd8bd13bf59f).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getmana": return new InjectionValue(arguments.Length > 0 ? bridge.GetMana(Arg(0)) : bridge.Mana);
```

<a id="helper-8a6f53c3b388b9ba"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1428`.

**Resultado:** `new InjectionValue(state.WalkUnmountTimer)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getwalkunmounttimer": return new InjectionValue(state.WalkUnmountTimer);
```

<a id="helper-8a3e7a99e0656c67"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2130`.

**Resultado:** `new InjectionValue(selectedJournalEntry?.Font ?? 0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "linetextfont": return new InjectionValue(selectedJournalEntry?.Font ?? 0);
```

<a id="helper-8e3b20d44576e177"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1791`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyCanLoot`](ES-Runtime-Helpers-1#helper-1f2ec060ab360d7d): `bridge.PartyCanLoot(Arg(0) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "partycanlootme": bridge.PartyCanLoot(Arg(0) != 0); return InjectionValue.Unit;
```

<a id="helper-8773db800170fd7c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1780`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**

- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

[`PartySay`](ES-Runtime-Helpers-5#helper-5b4dd54cb4f3c7c1)

```csharp INTERNALIMPLEMENTATION
case "partyprivatemessageto":
                    int recipient = Arg(0);
                    if (recipient <= 0)
                        throw new NativeSubrutineException("UO.PartyPrivateMessageTo requires a valid recipient serial.");
                    bridge.PartySay(Text(1), recipient);
                    return InjectionValue.Unit;
```

<a id="helper-8747d5e23e05a90a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1346`.

**Resultado:** `new InjectionValue(bridge.PlayWav(Text(0)))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlayWav`](ES-Runtime-Helpers-C#helper-c05195e3122cc807): `bridge.PlayWav(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "playwav": return new InjectionValue(bridge.PlayWav(Text(0)));
```

<a id="helper-89f6b9c79991faa6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1765`.

**Resultado:** `new InjectionValue(0)`; `new InjectionValue(bridge.Step(Arg(0) & 7, Arg(1) != 0))`.

**Condiciones:** `state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0`; `state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina`; `state.MoveOpenDoor != 0`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](ES-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`](ES-Runtime-Helpers-D#helper-ddf8ee58689cc375): `bridge.OpenDoor()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step`](ES-Runtime-Helpers-C#helper-c70034395d6b6275): `bridge.Step(Arg(0) & 7, Arg(1) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](ES-Runtime-Helpers-E#helper-eb1c328eaa78d880): [`bridge.Stamina`](ES-Runtime-Helpers-E#helper-eb1c328eaa78d880).

Código interno de implementación; no es un script independiente.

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

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1606`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopAllScripts`](ES-Runtime-Helpers-2#helper-26c16927859ea765): `bridge.StopAllScripts()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "stopallscripts": bridge.StopAllScripts(); return InjectionValue.Unit;
```

<a id="helper-8c27fea0507cb4b8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1730`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToTile`](ES-Runtime-Helpers-7#helper-78aa6e9faffa305f): `bridge.TargetToTile(0, Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "targettoxyz":

                    bridge.TargetToTile(0, Arg(0), Arg(1), Arg(2)); return InjectionValue.Unit;
```

<a id="helper-8bc5c88d4cb43eac"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1802`.

**Resultado:** `InjectionValue.False`; `InjectionValue.True`.

**Condiciones:** `!state.MapFigures.ContainsKey(id) || !TryMapFigureArg(1, out int[] figure, out string figureText)`; `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText) == 0`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`](ES-Runtime-Helpers-3#helper-35cf24539e81de11): `TryMapFigureArg(1, out int[] figure, out string figureText)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`](ES-Runtime-Helpers-7#helper-75867d3798246055): `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::SerializeMapFigure`](ES-Runtime-Helpers-8#helper-82885928c6e118ce): `SerializeMapFigure(figure, figureText)`.

Código interno de implementación; no es un script independiente.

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

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1327`.

**Resultado:** `new InjectionValue(bridge.UseType(ResolveType(arguments[0]), arguments.Length > 1 ? Arg(1) : -1))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseType`](ES-Runtime-Helpers-4#helper-4cef1158a04f6ad1): `bridge.UseType(ResolveType(arguments[0]), arguments.Length > 1 ? Arg(1) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "usetype": return new InjectionValue(bridge.UseType(ResolveType(arguments[0]), arguments.Length > 1 ? Arg(1) : -1));
```

<a id="helper-867410bb7b937c11"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1334`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ES-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(arguments)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "waitgump": CompactWaitGump(arguments); return InjectionValue.Unit;
```

<a id="helper-87940edd095a8ce0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1348`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](ES-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "waittargetobject": WaitTargetObject(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-8cca1ac7e21731cf"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2999`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.AddType`](ES-Runtime-Helpers-F#helper-f2ebe165524baff7): `AddType(arguments)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "addtype":

                    AddType(arguments);

                    break;
```

<a id="helper-89671fd2258300b2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3113`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, state.FontColor)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "fontcolor": state.FontColor = Arg(0, state.FontColor); break;
```

<a id="helper-84049abe4c67622d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3176`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](ES-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Neck")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "removeneckless": Unequip("Neck"); break;
```

<a id="helper-82c664293d06153a"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindMobile`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3871`.

`public int FindMobile()`

**Resultado:** `int`.

**Llamadas:**

- [`FindMobile`](ES-Runtime-Helpers-3#helper-37310f1df27789e1) ([2](ES-Runtime-Helpers-5#helper-54ae6763c6d5807d) · [3](ES-Runtime-Helpers-8#helper-82c664293d06153a) · [4](ES-Runtime-Helpers-A#helper-ab6c551967ac809e) · [5](ES-Runtime-Helpers-C#helper-c40cf04bc1df54c0) · [6](ES-Runtime-Helpers-D#helper-d9141fe30e2b7e6a))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int FindMobile() => FindMobile(new InjectionValue("all"), new InjectionValue("all"),

            new InjectionValue("all"), new InjectionValue("all"));
```


<a id="helper-8060738c230a8785"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue type, InjectionValue color, InjectionValue container`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4815`.

`public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)`

**Resultado:** `string`.

**Llamadas:**

- [`FindType`](ES-Runtime-Helpers-0#helper-0bcf4904598b7439) ([2](ES-Runtime-Helpers-2#helper-2ab81841a345092b) · [3](ES-Runtime-Helpers-3#helper-380ec0ced0eb342f) · [4](ES-Runtime-Helpers-4#helper-4c39f6d71e8788ef) · [5](ES-Runtime-Helpers-5#helper-5bf18893f49e3e3e) · [6](ES-Runtime-Helpers-7#helper-7de8216d2a645787) · [7](ES-Runtime-Helpers-8#helper-8060738c230a8785) · [8](ES-Runtime-Helpers-8#helper-8df9db3f1df05390))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)

            => FindType(type, color, container, new InjectionValue(-1));
```


<a id="helper-8df9db3f1df05390"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int type`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4801`.

`public string FindType(int type)`

**Resultado:** `string`.

**Llamadas:**

- [`FindType`](ES-Runtime-Helpers-0#helper-0bcf4904598b7439) ([2](ES-Runtime-Helpers-2#helper-2ab81841a345092b) · [3](ES-Runtime-Helpers-3#helper-380ec0ced0eb342f) · [4](ES-Runtime-Helpers-4#helper-4c39f6d71e8788ef) · [5](ES-Runtime-Helpers-5#helper-5bf18893f49e3e3e) · [6](ES-Runtime-Helpers-7#helper-7de8216d2a645787) · [7](ES-Runtime-Helpers-8#helper-8060738c230a8785) · [8](ES-Runtime-Helpers-8#helper-8df9db3f1df05390))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string FindType(int type)

            => FindType(type, -1, -1);
```


<a id="helper-8ed60f2ac11541bb"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetDistance`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int x1, int y1, int x2, int y2`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3790`.

`public int GetDistance(int x1, int y1, int x2, int y2)`

**Resultado:** `int`.

**Llamadas:**

- `Math.Abs`
- `Math.Max`

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string identifier`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3458`.

`public InjectionValue GetGump(string identifier)`

**Resultado:** `InjectionValue`.

**Llamadas:**

- [`LastGump`](ES-Runtime-Helpers-4#helper-401e20bd202fb9a7) ([2](ES-Runtime-Helpers-7#helper-7961ca739090ec56))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetGump(string identifier) => LastGump(identifier, -1);
```


<a id="helper-8148f73a535b4d61"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetStatus`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4142`.

`public void GetStatus(string id)`

**Resultado:** `void`.

**Llamadas:**

- [`GetStatus`](ES-Runtime-Helpers-8#helper-8148f73a535b4d61) ([2](ES-Runtime-Helpers-F#helper-f77c0bca38007aa5))
- [`GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](ES-Runtime-Helpers-9#helper-93966f714d89546d))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void GetStatus(string id) => GetStatus(GetObject(id));
```


<a id="helper-83a282b59164d61f"></a>
## `InjectionScript.Runtime.InjectionApiUO.JournalColor`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int index`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5664`.

`public string JournalColor(int index)`

**Resultado:** `string`.

**Llamadas:**

- [`bridge.JournalColor`](ES-Runtime-Helpers-D#helper-d9a8be7a6f1f9354)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string JournalColor(int index) => bridge.JournalColor(index);
```


<a id="helper-868ad4e4b2e9184f"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveItem`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4687`.

`public int MoveItem(InjectionValue id)`

**Resultado:** `int`.

**Llamadas:**

- [`CompactMoveItem`](ES-Runtime-Helpers-5#helper-5dc3c3d9f535fb63)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id)

            => CompactMoveItem(new[] { id });
```


<a id="helper-8a3ec2864d6ecb61"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveItem`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue id, InjectionValue amount, InjectionValue targetContainer`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4691`.

`public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer)`

**Resultado:** `int`.

**Llamadas:**

- [`CompactMoveItem`](ES-Runtime-Helpers-5#helper-5dc3c3d9f535fb63)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer)

            => CompactMoveItem(new[] { id, amount, targetContainer });
```


<a id="helper-85d4ef8753484605"></a>
## `InjectionScript.Runtime.InjectionApiUO.ParseTypeMask::ResolveEntry`

Analiza o resuelve el argumento según las reglas mostradas en el código.

**Parámetros:** `entry`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5312`.

`InjectionValue ResolveEntry(InjectionValue entry)`

**Resultado:** `InjectionValue`.

**Resultado:** `entry`; `new InjectionValue(string.Join("|", parts))`.

**Llamadas:** `(entry.String ?? string.Empty).Split`, `state.Types.TryGet`, `graphic.ToString`, `string.Join`.

**Condiciones:** `entry.Kind != InjectionValueKind.String`; `state.Types.TryGet(parts[i], out int graphic)`.

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int key`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5525`.

`public void Press(int key)`

**Resultado:** `void`.

**Llamadas:**

- [`KeyPress`](ES-Runtime-Helpers-4#helper-40017d6d528c3ba6) ([2](ES-Runtime-Helpers-B#helper-bf13ca12b8aed727) · [3](ES-Runtime-Helpers-E#helper-e08ad21e0d20a63d))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Press(int key) => KeyPress(key);
```


<a id="helper-8f96978554de3410"></a>
## `InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue gumpIndex, InjectionValue triggerId`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3444`.

`public int SendGumpSelect(InjectionValue gumpIndex, InjectionValue triggerId)`

**Resultado:** `int`.

**Llamadas:**

- [`bridge.SendGumpSelect`](ES-Runtime-Helpers-1#helper-1e8f154c5b817182) ([2](ES-Runtime-Helpers-7#helper-7f6262f238ee69ed) · [3](ES-Runtime-Helpers-8#helper-8489c61cbb8d66e4) · [4](ES-Runtime-Helpers-9#helper-9cd4f4dd5e0d5de4))
- [`NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ES-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(InjectionValue gumpIndex, InjectionValue triggerId)

            => bridge.SendGumpSelect(NumberConversions.ToInt(gumpIndex), NumberConversions.ToInt(triggerId));
```


<a id="helper-89796c5f99edc758"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4564`.

`public void SetReceivingContainer()`

**Resultado:** `void`.

**Llamadas:**

- [`UnsetReceivingContainer`](ES-Runtime-Helpers-6#helper-6e1579df57826268)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer() => UnsetReceivingContainer();
```


<a id="helper-8413268c9ac41c6f"></a>
## `InjectionScript.Runtime.InjectionApiUO.TicksSkill`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3596`.

`public int TicksSkill()`

**Resultado:** `int`.

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int TicksSkill() => ticksSkill;
```


<a id="helper-852f23a33a98af54"></a>
## `InjectionScript.Runtime.InjectionApiUO.TicksUse`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3595`.

`public int TicksUse()`

**Resultado:** `int`.

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int TicksUse() => ticksUse;
```


<a id="helper-8d9d6e46aa94a6d8"></a>
## `InjectionScript.Runtime.InjectionApiUO.Track`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue flagRaw, InjectionValue x, InjectionValue y`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6242`.

`public void Track(InjectionValue flagRaw, InjectionValue x, InjectionValue y)`

**Resultado:** `void`.

**Llamadas:**

- [`Track`](ES-Runtime-Helpers-5#helper-51a1670bee6192d4) ([2](ES-Runtime-Helpers-6#helper-6cbc3862ce739a06) · [3](ES-Runtime-Helpers-8#helper-8d9d6e46aa94a6d8) · [4](ES-Runtime-Helpers-C#helper-cfd336780e1cc50d))
- [`NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ES-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Track(InjectionValue flagRaw, InjectionValue x, InjectionValue y)

            => Track(NumberConversions.ToInt(flagRaw), NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```


<a id="helper-8a0726e6499cc3df"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseType`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string type, string color`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4187`.

`public int UseType(string type, string color)`

**Resultado:** `int`.

**Llamadas:**

- [`UseType`](ES-Runtime-Helpers-4#helper-4664712bde2ea54b) ([2](ES-Runtime-Helpers-6#helper-6a4068436c7d1372) · [3](ES-Runtime-Helpers-8#helper-8a0726e6499cc3df) · [4](ES-Runtime-Helpers-C#helper-cad298ba9bb0c0ae) · [5](ES-Runtime-Helpers-D#helper-d554c24c718b2f64) · [6](ES-Runtime-Helpers-F#helper-f2568455b9f36ecf))
- [`ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4) ([2](ES-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1))
- [`NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ES-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int UseType(string type, string color) => UseType(ResolveType(type), NumberConversions.ToInt(color));
```


<a id="helper-8cc3fe90ea182ad3"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue id, InjectionValue type, InjectionValue color`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4459`.

`public void WaitTargetObjectType(InjectionValue id, InjectionValue type, InjectionValue color)`

**Resultado:** `void`.

**Condiciones:**

- `first <= 0 || second <= 0`

**Llamadas:**

- [`GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](ES-Runtime-Helpers-9#helper-93966f714d89546d))
- [`bridge.FindType`](ES-Runtime-Helpers-0#helper-045e1b40d9b8d484)
- [`ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4) ([2](ES-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1))
- [`NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ES-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97)
- [`bridge.CancelNextTarget`](ES-Runtime-Helpers-1#helper-144c9f8a441eb698)
- [`bridge.WaitTargetObject`](ES-Runtime-Helpers-8#helper-8632242dbf20d835) ([2](ES-Runtime-Helpers-F#helper-f8090edc466b00b8))

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue selector`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4399`.

`public void WaitTargetTile(InjectionValue selector)`

**Resultado:** `void`.

**Condiciones:**

- `!name.Equals("lasttile", StringComparison.OrdinalIgnoreCase)`
- `tile.Length < 4`

**Llamadas:**

- `(selector.String ?? string.Empty).Trim`
- `name.Equals`
- [`bridge.LastTile`](ES-Runtime-Helpers-6#helper-6b1024548571bd2e)
- `Array.Empty<int>`
- [`SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97)
- [`bridge.CancelNextTarget`](ES-Runtime-Helpers-1#helper-144c9f8a441eb698)
- [`bridge.WaitTargetTile`](ES-Runtime-Helpers-0#helper-0272bb374f8ce9dc)
- [`Timer`](ES-Runtime-Helpers-D#helper-da88028ce0608a94)

Código interno de implementación; no es un script independiente.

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

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4927`.

`values`

**Resultado:** `values`.

**Resultado:** `new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))`.

**Llamadas:** [`FindAnyType`](ES-Runtime-Helpers-4#helper-4fd7b8a00bff2d01), [`CombineMask`](ES-Runtime-Helpers-5#helper-50412d5dfdef672e).

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](ES-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](ES-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a id="helper-8cb3f404e4bef89a"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDexterity]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1032`.

**Resultado:** `bridge.Dexterity`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](ES-Runtime-Helpers-F#helper-f76f5f03e7989549): [`bridge.Dexterity`](ES-Runtime-Helpers-F#helper-f76f5f03e7989549).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.Dexterity
```

<a id="helper-80b49df5e3c4b298"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFollowers]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1048`.

**Resultado:** `bridge.Followers`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](ES-Runtime-Helpers-E#helper-ed45f403e8e17b24): [`bridge.Followers`](ES-Runtime-Helpers-E#helper-ed45f403e8e17b24).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.Followers
```

<a id="helper-8e30cdfdb2e0e596"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [ResistPhysical]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1042`.

**Resultado:** `bridge.Armor`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](ES-Runtime-Helpers-0#helper-0594a655f2413d4d): [`bridge.Armor`](ES-Runtime-Helpers-0#helper-0594a655f2413d4d).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

<a id="helper-8da1f65e2c8e3fd4"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1086`.

**Resultado:** `getter(bridge.Self)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-8711857b1baa1674"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1092`.

`value`

**Resultado:** `value`.

**Resultado:** `getter(GetObject(value))`.

**Llamadas:** `getter`, [`GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](ES-Runtime-Helpers-9#helper-93966f714d89546d)).

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-8994a76aa8e65e79"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1086`.

**Resultado:** `getter(bridge.Self)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-8e4e8203568b126e"></a>
## `InjectionScript.Runtime.State.Globals.SetGlobal`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string name, int value`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:43`.

`public void SetGlobal(string name, int value)`

**Resultado:** `void`.

**Llamadas:**

- [`SetGlobal`](ES-Runtime-Helpers-8#helper-8e4e8203568b126e) ([2](ES-Runtime-Helpers-9#helper-98cdec48a161e9fc) · [3](ES-Runtime-Helpers-E#helper-e96b85587a5d39f9))
- `value.ToString`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetGlobal(string name, int value) => SetGlobal(name, value.ToString(CultureInfo.InvariantCulture));
```


<a id="helper-8a234afbec298db8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InspectableGumpsUnsafe`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4538`.

`private List<Gump> InspectableGumpsUnsafe()`

**Resultado:** `List<Gump>`.

**Llamadas:**

- `UIManager.Gumps.Where(g => ReferenceEquals(g.World, _world)

                && !g.IsDisposed && g.IsVisible && g is not BadNewbieInfoGump)

                .Reverse().Select(g => (Gump)g.SessionState ?? g).Distinct().ToList`
- `UIManager.Gumps.Where(g => ReferenceEquals(g.World, _world)

                && !g.IsDisposed && g.IsVisible && g is not BadNewbieInfoGump)

                .Reverse().Select(g => (Gump)g.SessionState ?? g).Distinct`
- `UIManager.Gumps.Where(g => ReferenceEquals(g.World, _world)

                && !g.IsDisposed && g.IsVisible && g is not BadNewbieInfoGump)

                .Reverse().Select`
- `UIManager.Gumps.Where(g => ReferenceEquals(g.World, _world)

                && !g.IsDisposed && g.IsVisible && g is not BadNewbieInfoGump)

                .Reverse`
- `UIManager.Gumps.Where`
- `ReferenceEquals`
- `ServerGumpsUnsafe().Where(g => !visible.Contains(g)).Concat(visible).ToList`
- `ServerGumpsUnsafe().Where(g => !visible.Contains(g)).Concat`
- `ServerGumpsUnsafe().Where`
- `ServerGumpsUnsafe`
- `visible.Contains`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private List<Gump> InspectableGumpsUnsafe()

        {

            // Inspector windows must not inspect themselves. Use session-owned

            // records for server dialogs and the actual controls for local UI.

            List<Gump> visible = UIManager.Gumps.Where(g => ReferenceEquals(g.World, _world)

                && !g.IsDisposed && g.IsVisible && g is not BadNewbieInfoGump)

                .Reverse().Select(g => (Gump)g.SessionState ?? g).Distinct().ToList();

            return ServerGumpsUnsafe().Where(g => !visible.Contains(g)).Concat(visible).ToList();

        }
```
