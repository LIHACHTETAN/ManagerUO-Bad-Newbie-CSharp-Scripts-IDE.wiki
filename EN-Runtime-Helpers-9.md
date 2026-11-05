[Українська](Runtime-Helpers-9) · [Русский](RU-Runtime-Helpers-9) · [English](EN-Runtime-Helpers-9) · [Deutsch](DE-Runtime-Helpers-9) · [Français](FR-Runtime-Helpers-9) · [Italiano](IT-Runtime-Helpers-9) · [Español](ES-Runtime-Helpers-9) · [繁體中文](ZH-TW-Runtime-Helpers-9) · [日本語](JA-Runtime-Helpers-9) · [한국어](KO-Runtime-Helpers-9)

# Helper functions 9

Internal implementation code; this is not a standalone script.

<a id="helper-9b4351c0ffc4b828"></a>
## `ClassicUO.CSharp.CSharpCallbacks.TryInvoke`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:422`.

**Result:** `true`.

**Calls:**
- [`ClassicUO.CSharp.CSharpCallbacks.SetStateEvent`](EN-Runtime-Helpers-2#classicuocsharpcsharpcallbackssetstateevent): `SetStateEvent(arguments)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "SetEvent": SetStateEvent(arguments); return true;
```

<a id="helper-9c101b0f584344bd"></a>
## `ClassicUO.CSharp.CSharpScriptGlobals.WaitAsync`

Performs the displayed calls and state updates.

**Parameters:** `int milliseconds`

**Source:** `Project_Full/src/ClassicUO.CSharp/CSharpScriptGlobals.cs:200`.

`public async Task WaitAsync(int milliseconds)`

**Result:** `Task`.

**Calls:**

- `ArgumentOutOfRangeException.ThrowIfNegative`
- `Checkpoint`
- `Math.Min`
- `Task.Delay(slice, Cancellation).ConfigureAwait`
- `Task.Delay`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public async Task WaitAsync(int milliseconds)
    {
        ArgumentOutOfRangeException.ThrowIfNegative(milliseconds);
        Checkpoint();
        // Short slices allow Pause to suspend further script progress promptly.
        int remaining = milliseconds;
        while (remaining > 0)
        {
            int slice = Math.Min(remaining, 25);
            await Task.Delay(slice, Cancellation).ConfigureAwait(false);
            Checkpoint(); remaining -= slice;
        }
    }
```


<a id="helper-92e88ff505f4d230"></a>
## `ClassicUO.Configuration.ProfileManager.NewFromDefault`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Configuration/ProfileManager.cs:380`.

`public static Profile NewFromDefault()`

**Result:** `Profile`.

**Calls:**

—

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public static Profile NewFromDefault() => new Profile();
```


<a id="helper-9be8ea55ee371758"></a>
## `ClassicUO.Configuration.ProfileManager.SaveCurrentProfile`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Configuration/ProfileManager.cs:371`.

`internal static void SaveCurrentProfile()`

**Result:** `void`.

**Conditions:**

- `CurrentProfile != null && !string.IsNullOrEmpty(ProfilePath)`

**Calls:**

- `string.IsNullOrEmpty`
- `Save`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal static void SaveCurrentProfile()

        {

            if (CurrentProfile != null && !string.IsNullOrEmpty(ProfilePath))

            {

                Save(CurrentProfile, ProfilePath);

            }

        }
```


<a id="helper-951185af73604480"></a>
## `ClassicUO.Configuration.ProfileManager.TryResolveProfileCharacter`

Checks the conditions below and returns the displayed result.

**Parameters:** `displayServerName`, `profileName`, `characterName`

**Source:** `Project_Full/src/ClassicUO.Client/Configuration/ProfileManager.cs:527`.

`internal static bool TryResolveProfileCharacter(

            string displayServerName, string profileName, out string characterName)`

**Result:** `bool`.

**Result:** `false`; `true`.

**Calls:** `string.IsNullOrWhiteSpace`, `EncodePathSegment`, `displayServerName.Trim`, `string.IsNullOrEmpty`, `string.Equals`, `Path.GetFileName`, `Path.GetDirectoryName`, `Path.Combine`.

**Conditions:** `string.IsNullOrWhiteSpace(displayServerName) || string.IsNullOrWhiteSpace(profileName)`; `CurrentProfile != null && !string.IsNullOrEmpty(ProfilePath)

                && string.Equals(CurrentProfile.ServerName, displayServerName.Trim(), StringComparison.OrdinalIgnoreCase)`; `!Directory.Exists(directory) || !File.Exists(Path.Combine(directory, "profile.json"))`; `File.Exists(metadataPath)`.

**Calls:**
- [`ClassicUO.Configuration.ProfileManager.EncodePathSegment`](EN-Runtime-Helpers-6#classicuoconfigurationprofilemanagerencodepathsegment): `EncodePathSegment(displayServerName.Trim())`.
- [`ClassicUO.Configuration.ProfileManager.EncodePathSegment`](EN-Runtime-Helpers-6#classicuoconfigurationprofilemanagerencodepathsegment): `EncodePathSegment(profileName.Trim())`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal static bool TryResolveProfileCharacter(

            string displayServerName, string profileName, out string characterName)

        {

            characterName = string.Empty;

            if (string.IsNullOrWhiteSpace(displayServerName) || string.IsNullOrWhiteSpace(profileName))

                return false;



            string serverDirectory = EncodePathSegment(displayServerName.Trim());

            if (CurrentProfile != null && !string.IsNullOrEmpty(ProfilePath)

                && string.Equals(CurrentProfile.ServerName, displayServerName.Trim(), StringComparison.OrdinalIgnoreCase))

                serverDirectory = Path.GetFileName(Path.GetDirectoryName(ProfilePath));

            string directory = Path.Combine(RootPath, serverDirectory, EncodePathSegment(profileName.Trim()));

            if (!Directory.Exists(directory) || !File.Exists(Path.Combine(directory, "profile.json")))

                return false;



            try

            {

                string metadataPath = Path.Combine(directory, ProfileCharacterNameFileName);

                if (File.Exists(metadataPath))

                    characterName = File.ReadAllText(metadataPath, Encoding.UTF8).Trim();

            }

            catch (IOException) { }

            catch (UnauthorizedAccessException) { }



            return true;

        }
```

<a id="helper-95a9b73b4aaac267"></a>
## `ClassicUO.Game.GameActions.ChangeStatLock`

Performs the displayed calls and state updates.

**Parameters:** `byte stat, Lock state`

**Source:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:812`.

`public static void ChangeStatLock(byte stat, Lock state)`

**Result:** `void`.

**Calls:**

- `Socket.Send_StatLockStateRequest`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public static void ChangeStatLock(byte stat, Lock state)
        {
            Socket.Send_StatLockStateRequest(stat, state);
        }
```


<a id="helper-96d1cfc4560eb863"></a>
## `ClassicUO.Game.GameActions.RequestQuestMenu`

Performs the displayed calls and state updates.

**Parameters:** `World world`

**Source:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:719`.

`public static void RequestQuestMenu(World world)`

**Result:** `void`.

**Calls:**

- `Socket.Send_QuestMenuRequest`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public static void RequestQuestMenu(World world)
        {
            Socket.Send_QuestMenuRequest(world);
        }
```


<a id="helper-96667aa95b5e28a8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BuildFindIdentityMask`

Performs the displayed calls and state updates.

**Parameters:** `int[] values`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4101`.

`private static HashSet<ushort> BuildFindIdentityMask(int[] values)`

**Result:** `HashSet<ushort>`.

**Conditions:**

- `value < 0 || value == 0xFFFF`

**Calls:**

- `Array.Empty<int>`
- `mask.Clear`
- `mask.Add`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private static HashSet<ushort> BuildFindIdentityMask(int[] values)

        {

            var mask = new HashSet<ushort>();

            foreach (int value in values ?? Array.Empty<int>())

            {

                if (value < 0 || value == 0xFFFF)

                {

                    // A wildcard is one alternative, so it makes the entire

                    // dimension unrestricted even when concrete values coexist.

                    mask.Clear();

                    break;

                }

                mask.Add((ushort)value);

            }

            return mask;

        }
```


<a id="helper-9022a5fcc749b807"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTarget`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1291`.

`public void CancelTarget()`

**Result:** `void`.

**Calls:**

- `Invoke`
- `_manager.ClearPendingTargets`
- `_world.TargetManager.CancelTarget`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void CancelTarget() => Invoke(() =>

        {

            _manager.ClearPendingTargets();

            _world.TargetManager.CancelTarget();

        });
```


<a id="helper-9f6ecc1ff0f77a59"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoReconnect`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:461`.

`public int GetAutoReconnect()`

**Result:** `int`.

**Calls:**

- `Invoke`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetAutoReconnect() => Invoke(() =>

            (_world.SessionControl?.AutoReconnect ?? Settings.GlobalSettings.Reconnect) ? 1 : 0);
```


<a id="helper-9b12cbe8922ba590"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEquipment`

Performs the displayed calls and state updates.

**Parameters:** `int mobileId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2594`.

`public int[] GetEquipment(int mobileId)`

**Result:** `int[]`.

**Calls:**

- `Invoke`
- `_world.Items.Values

            .Where(item => !item.IsDestroyed && item.Container == (uint)mobileId && item.Layer != Layer.Invalid)

            .Select(item => (int)item.Serial).ToArray`
- `_world.Items.Values

            .Where(item => !item.IsDestroyed && item.Container == (uint)mobileId && item.Layer != Layer.Invalid)

            .Select`
- `_world.Items.Values

            .Where`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int[] GetEquipment(int mobileId) => Invoke(() => _world.Items.Values

            .Where(item => !item.IsDestroyed && item.Container == (uint)mobileId && item.Layer != Layer.Invalid)

            .Select(item => (int)item.Serial).ToArray());
```


<a id="helper-90260f15826fa88b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:272`.

`public int GetLastObject()`

**Result:** `int`.

**Calls:**

- `Invoke`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetLastObject() => Invoke(() => (int)_world.LastObject);
```


<a id="helper-91a6521675ace3d8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPauseScriptOnDisconnectStatus`

Reads the same execution-local flag as UO.YokoPauseScriptsOnDisconnect(). This is a disconnect policy, not the current paused state or a GUI flag. Reading it does not pause or resume execution.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:344`.

`public int GetPauseScriptOnDisconnectStatus()`

**Result:** `int`.

**Calls:**

- `Invoke`
- `ReadGameplaySetting`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetPauseScriptOnDisconnectStatus() => Invoke(() => ReadGameplaySetting("YokoPauseScriptsOnDisconnect").Integer);
```


<a id="helper-979764bb197ce411"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptName`

Performs the displayed calls and state updates.

**Parameters:** `int index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:320`.

`public string GetScriptName(int index)`

**Result:** `string`.

**Calls:**

- `_manager.GetScriptName`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string GetScriptName(int index) => _manager.GetScriptName(index);
```


<a id="helper-92a5b4644f4a3adb"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticArt`

Performs the displayed calls and state updates.

**Parameters:** `int objType, int hue`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3656`.

`public int[] GetStaticArt(int objType, int hue)`

**Result:** `int[]`.

**Conditions:**

- `objType < 0 || objType > ushort.MaxValue || Client.UO.FileManager?.Arts?.File == null`
- `artInfo.Pixels.IsEmpty || artInfo.Width <= 0 || artInfo.Height <= 0`
- `pixel != 0 && appliedHue != 0`

**Calls:**

- `Invoke`
- `Array.Empty<int>`
- `Client.UO.FileManager.Arts.GetArt`
- `Write32`
- `Write16`
- `Math.Clamp`
- `HuesHelper.Color32To16`
- `Client.UO.FileManager.Hues.GetPartialHueColor`
- `Client.UO.FileManager.Hues.GetColor`
- `HuesHelper.GetBGRA`
- `bmp.Select(value => (int)value).ToArray`
- `bmp.Select`

The source file contains the complete code; exact excerpts follow.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int[] GetStaticArt(int objType, int hue) => Invoke(() =>
        {
            if (objType < 0 || objType > ushort.MaxValue || Client.UO.FileManager?.Arts?.File == null)
                return Array.Empty<int>();

            uint artIndex = unchecked((uint)objType) + ArtLoader.MAX_LAND_DATA_INDEX_COUNT;
            ArtInfo artInfo = Client.UO.FileManager.Arts.GetArt(artIndex);
            if (artInfo.Pixels.IsEmpty || artInfo.Width <= 0 || artInfo.Height <= 0)
                return Array.Empty<int>();

            int width = artInfo.Width;
            int height = artInfo.Height;
            int rowStride = (width * 3 + 3) & ~3;
            int pixelBytes = rowStride * height;
            int fileSize = 14 + 40 + pixelBytes;
            byte[] bmp = new byte[fileSize];

            static void Write16(byte[] buffer, int offset, int value)
            {
                buffer[offset] = (byte)value;
                buffer[offset + 1] = (byte)(value >> 8);
            }
            static void Write32(byte[] buffer, int offset, int value)
            {
                buffer[offset] = (byte)value;
                buffer[offset + 1] = (byte)(value >> 8);
                buffer[offset + 2] = (byte)(value >> 16);
                buffer[offset + 3] = (byte)(value >> 24);
            }

            bmp[0] = (byte)'B';
            bmp[1] = (byte)'M';
            Write32(bmp, 2, fileSize);
            Write32(bmp, 10, 54);
            Write32(bmp, 14, 40);
            Write32(bmp, 18, width);
            Write32(bmp, 22, height);
            Write16(bmp, 26, 1);
            Write16(bmp, 28, 24);
            Write32(bmp, 34, pixelBytes);

            ushort appliedHue = unchecked((ushort)Math.Clamp(hue, 0, ushort.MaxValue));
            bool partialHue = objType < Client.UO.FileManager.TileData.StaticData.Length
                && Client.UO.FileManager.TileData.StaticData[objType].IsPartialHue;
            int output = 54;
            for (int y = height - 1; y >= 0; y--)
            {
                int rowStart = output;
                for (int x = 0; x < width; x++)
                {
                    uint pixel = artInfo.Pixels[y * width + x];
                    if (pixel != 0 && appliedHue != 0)
                    {
                        ushort sourceColor = HuesHelper.Color32To16(pixel);
                        pixel = partialHue
                            ? Client.UO.FileManager.Hues.GetPartialHueColor(sourceColor, appliedHue)
                            : Client.UO.FileManager.Hues.GetColor(sourceColor, appliedHue);
                        pixel |= 0xFF_00_00_00;
                    }

                    var (b, g, r, _) = HuesHelper.GetBGRA(pixel);
                    bmp[output++] = b;
                    bmp[output++] = g;
                    bmp[output++] = r;
                }
                output = rowStart + rowStride;
            }

            return bmp.Select(value => (int)value).ToArray();
        });
```


<a id="helper-921324ab123e2509"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltipRecords::ReadRecords`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2443`.

`(int ClilocID, string[] Parameters)[] ReadRecords()`

**Result:** `(int ClilocID, string[] Parameters)[]`.

**Result:** `Invoke(() => _world.OPL.GetRecords(serial))`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeinvoke): `Invoke(() => _world.OPL.GetRecords(serial))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeinvoke): `Invoke(() => _world.OPL.GetRecords(serial))`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
(int ClilocID, string[] Parameters)[] ReadRecords() => Invoke(() => _world.OPL.GetRecords(serial));
```

<a id="helper-9052005eeac1af12"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Matches`

Performs the displayed calls and state updates.

**Parameters:** `string text, string[] patterns`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4074`.

`private static bool Matches(string text, string[] patterns)`

**Result:** `bool`.

**Calls:**

- `Matches`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private static bool Matches(string text, string[] patterns) => Matches(text, patterns, true);
```


<a id="helper-96ad213a51cad3f5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintClientMessage`

Performs the displayed calls and state updates.

**Parameters:** `ushort hue, string message`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2056`.

`private void PrintClientMessage(ushort hue, string message)`

**Result:** `void`.

**Calls:**

- `Invoke`
- `FormatScriptPrintText`
- `GameActions.Print`
- `_manager.AppendIdeOutput`
- `ReportStatus`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private void PrintClientMessage(ushort hue, string message) => Invoke(() =>
        {
            using var journalContext = new JournalMessageContext("script", nextScript: _scriptKey);
            string text = FormatScriptPrintText(message);

            // Use ClassicUO's native message pipeline. A Regular message with no
            // parent is the same route used by the original working Injection
            // client message: SystemChatControl receives the lower-left viewport
            // line and GameScene records the same event in the journal.
            GameActions.Print(_world, text, hue, SCRIPT_PRINT_MESSAGE_TYPE, 3, true);
            _manager.AppendIdeOutput(_scriptKey, "UO.Print: " + text, alreadyInJournal: true);

            // UO.CharPrint remains the separate command for overhead text.
            ReportStatus("UO.Print dispatched through the native ClassicUO lower-left/journal message route");
        });
```


<a id="helper-9f9637d04f128bad"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintInteractiveResult`

Performs the displayed calls and state updates.

**Parameters:** `string text`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1283`.

`private void PrintInteractiveResult(string text)`

**Result:** `void`.

**Calls:**

- `GameActions.Print`
- `_manager.AppendIdeOutput`
- `ReportStatus`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private void PrintInteractiveResult(string text)

        {

            GameActions.Print(_world, text ?? string.Empty, DEFAULT_SCRIPT_PRINT_HUE,

                SCRIPT_PRINT_MESSAGE_TYPE, 3, true);

            _manager.AppendIdeOutput(_scriptKey, text ?? string.Empty);

            ReportStatus(text ?? string.Empty);

        }
```


<a id="helper-9ea2278d07741555"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveMapFigure`

Performs the displayed calls and state updates.

**Parameters:** `int figureId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2553`.

`public int RemoveMapFigure(int figureId)`

**Result:** `int`.

**Calls:**

- `Invoke`
- `WorldMapGump.RemoveYokoMapFigure`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int RemoveMapFigure(int figureId) => Invoke(() => WorldMapGump.RemoveYokoMapFigure(figureId));
```


<a id="helper-94efdc1846dbdcf6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveGrabTarget`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:988`.

`public int RequestInteractiveGrabTarget()`

**Result:** `int`.

**Conditions:**

- `!_interactiveCommands`
- `selected is not Item item || item.IsDestroyed`
- `_world.Player == null`

**Calls:**

- `Invoke`
- `_world.TargetManager.SetTargeting`
- `PrintInteractiveResult`
- `.FindItemByLayer`
- `GameActions.GrabItem`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int RequestInteractiveGrabTarget()

        {

            if (!_interactiveCommands)

                return 0;



            int receivingContainer = _csharpState == null ? 0 : State.ReceivingContainer;

            return Invoke(() =>

            {

                _world.TargetManager.SetTargeting(selected =>

                {

                    if (selected is not Item item || item.IsDestroyed)

                    {

                        PrintInteractiveResult("UO.Grab: select an available item.");

                        return;

                    }



                    if (_world.Player == null)

                    {

                        PrintInteractiveResult("UO.Grab: the character is not available.");

                        return;

                    }



                    uint destination = receivingContainer > 0

                        ? unchecked((uint)receivingContainer)

                        : _world.Player?.FindItemByLayer(Layer.Backpack)?.Serial ?? 0;

                    GameActions.GrabItem(_world, item.Serial, item.Amount, destination);

                    PrintInteractiveResult($"UO.Grab: grabbed 0x{item.Serial:X8}, amount={item.Amount}.");

                }, 0, TargetType.Neutral);

                PrintInteractiveResult("UO.Grab: target an item to grab.");

                return 1;

            });

        }
```


<a id="helper-9cd4f4dd5e0d5de4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`

Performs the displayed calls and state updates.

**Parameters:** `int serial, int gumpId, int triggerId, int timeoutMs`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3009`.

`public int SendGumpSelect(int serial, int gumpId, int triggerId, int timeoutMs)`

**Result:** `int`.

**Conditions:**

- `sent != 0`
- `DateTime.UtcNow >= deadline`

**Calls:**

- `DateTime.UtcNow.AddMilliseconds`
- `Math.Max`
- `Invoke`
- `SendGumpButtonUnsafe`
- `ServerGumpsUnsafe().LastOrDefault`
- `ServerGumpsUnsafe`
- `Wait`
- `Error`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(int serial, int gumpId, int triggerId, int timeoutMs)

        {

            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, timeoutMs));

            do

            {

                int sent = Invoke(() => SendGumpButtonUnsafe(ServerGumpsUnsafe().LastOrDefault(item =>

                    (serial is 0 or -1 || item.LocalSerial == unchecked((uint)serial))

                    && (gumpId is 0 or -1 || item.ServerSerial == unchecked((uint)gumpId))), triggerId, string.Empty));

                if (sent != 0)

                    return sent;

                if (DateTime.UtcNow >= deadline)

                    break;

                Wait(20);

            }

            while (true);



            Error($"UO.SendGumpSelect: gump serial=0x{serial:X8}, id=0x{gumpId:X8} was not found");

            return 0;

        }
```


<a id="helper-96e0e556261c7083"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyDelay`

Performs the displayed calls and state updates.

**Parameters:** `int value`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4030`.

`public void SetAutoBuyDelay(int value)`

**Result:** `void`.

**Conditions:**

- `GameplaySettings == null`
- `_csharpState != null`

**Calls:**

- `Invoke`
- `Math.Clamp`
- `PersistGameplaySettings`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SetAutoBuyDelay(int value) => Invoke(() =>
        {
            if (GameplaySettings == null) return;
            GameplaySettings.BackNewbieAutoBuyDelay = Math.Clamp(value, 0, ushort.MaxValue);
            if (_csharpState != null) _csharpState.AutoBuyDelay = GameplaySettings.BackNewbieAutoBuyDelay;
            PersistGameplaySettings();
        });
```


<a id="helper-9e86f2c1751a8fb7"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindDistance`

Performs the displayed calls and state updates.

**Parameters:** `int distance`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:204`.

`public void SetFindDistance(int distance)`

**Result:** `void`.

**Calls:**

- `Math.Clamp`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SetFindDistance(int distance) => State.FindDistance = Math.Clamp(distance, 0, 255);
```


<a id="helper-99c1232bc8992938"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGrabDelay`

Performs the displayed calls and state updates.

**Parameters:** `int valueInt`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:208`.

`public void SetGrabDelay(int valueInt)`

**Result:** `void`.

**Calls:**

- `Math.Clamp`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SetGrabDelay(int valueInt) => State.GrabDelay = Math.Clamp(valueInt, 0, 60_000);
```


<a id="helper-95d64ec97c642bfc"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Terminate`

Performs the displayed calls and state updates.

**Parameters:** `string subrutineName`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2948`.

`public void Terminate(string subrutineName)`

**Result:** `void`.

**Calls:**

- `_manager.TerminateProcedures`
- `_cancellationToken.ThrowIfCancellationRequested`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Terminate(string subrutineName)

        {

            // Control operations must not wait on the game thread or a paused worker.

            _manager.TerminateProcedures(subrutineName);

            _cancellationToken.ThrowIfCancellationRequested();

        }
```


<a id="helper-92590b11e4e0afa5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UpdateObject`

Performs the displayed calls and state updates.

**Parameters:** `int id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1518`.

`public void UpdateObject(int id)`

**Result:** `void`.

**Conditions:**

- `_world.Mobiles.Get((uint)id) != null`
- `_world.Items.Get((uint)id) != null`

**Calls:**

- `Invoke`
- `_world.Mobiles.Get`
- `GameActions.RequestMobileStatus`
- `_world.Items.Get`
- `GameActions.SingleClick`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void UpdateObject(int id) => Invoke(() =>

        {

            if (_world.Mobiles.Get((uint)id) != null)

            {

                GameActions.RequestMobileStatus(_world, (uint)id, true);

            }

            else if (_world.Items.Get((uint)id) != null)

            {

                GameActions.SingleClick(_world, (uint)id);

            }

        });
```


<a id="helper-99df3d7b0f1dfbc3"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.IsSelectedAutoloadExplicitlyUnloaded`

Performs the displayed calls and state updates.

**Parameters:** `string path`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoSelectedAutoloadActions.cs:59`.

`internal bool IsSelectedAutoloadExplicitlyUnloaded(string path)`

**Result:** `bool`.

**Calls:**

- `_selectedAutoloadUnloaded.Contains`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal bool IsSelectedAutoloadExplicitlyUnloaded(string path)

    { lock (_selectedAutoloadActionLock) return _selectedAutoloadUnloaded.Contains(path); }
```


<a id="helper-91def482a5f4b471"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.ReleaseObjectSelection`

Performs the displayed calls and state updates.

**Parameters:** `Action<GameObjects.GameObject> callback`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3405`.

`internal void ReleaseObjectSelection(Action<GameObjects.GameObject> callback)`

**Result:** `void`.

**Calls:**

- `EnqueueMainThreadAction`
- `_world.TargetManager.ReleaseCallbackTarget`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal void ReleaseObjectSelection(Action<GameObjects.GameObject> callback)

            => EnqueueMainThreadAction(() => _world.TargetManager.ReleaseCallbackTarget(callback));
```


<a id="helper-9dcbd194ab52a677"></a>
## `ClassicUO.Game.UI.Gumps.Gump.ChangePage`

Performs the displayed calls and state updates.

**Parameters:** `int pageIndex`

**Source:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/Gump.cs:208`.

`public override void ChangePage(int pageIndex)`

**Result:** `void`.

**Calls:**

—

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public override void ChangePage(int pageIndex)
        {
            // For a gump, Page is the page that is drawing.
            ActivePage = pageIndex;
        }
```


<a id="helper-907c20bf4f49e480"></a>
## `ClassicUO.Game.World.GetOrCreateItem`

Performs the displayed calls and state updates.

**Parameters:** `uint serial`

**Source:** `Project_Full/src/ClassicUO.Client/Game/World.cs:556`.

`public Item GetOrCreateItem(uint serial)`

**Result:** `Item`.

**Conditions:**

- `item != null && item.IsDestroyed`
- `item == null`

**Calls:**

- `Items.Get`
- `Items.Remove`
- `Item.Create`
- `Items.Add`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public Item GetOrCreateItem(uint serial)

        {

            Item item = Items.Get(serial);



            if (item != null && item.IsDestroyed)

            {

                Items.Remove(serial);

                item = null;

            }



            if (item == null /*|| item.IsDestroyed*/)

            {

                item = Item.Create(this, serial);

                Items.Add(item);

            }



            return item;

        }
```


<a id="helper-9c013177962aa44f"></a>
## `InjectionScript.Runtime.InjectionApiUO.AddMaskValue`

Performs the displayed calls and state updates.

**Parameters:** `HashSet<int> result, InjectionValue value, ref bool invalid, ref bool unrestricted`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5252`.

`private static void AddMaskValue(HashSet<int> result, InjectionValue value, ref bool invalid, ref bool unrestricted)`

**Result:** `void`.

**Conditions:**

- `value.Kind == InjectionValueKind.Array`
- `value.Kind == InjectionValueKind.String`
- `string.IsNullOrWhiteSpace(text)`
- `token.Equals("any", StringComparison.OrdinalIgnoreCase) || token == "-1"`

**Calls:**

- `string.IsNullOrWhiteSpace`
- `text.Split`
- `rawToken.Trim`
- `token.Equals`
- `NumberConversions.TryStr2Int`
- `result.Add`
- `NumberConversions.ToInt`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private static void AddMaskValue(HashSet<int> result, InjectionValue value, ref bool invalid, ref bool unrestricted)

        {

            // Mask entries are scalar. A nested array is not the literal 0;

            // reject it without recursively walking a potentially cyclic array.

            if (value.Kind == InjectionValueKind.Array)

            {

                invalid = true;

                return;

            }

            if (value.Kind == InjectionValueKind.String)

            {

                string text = value.String ?? string.Empty;

                if (string.IsNullOrWhiteSpace(text)) unrestricted = true;

                foreach (string rawToken in text.Split(new[] { '|' }, StringSplitOptions.RemoveEmptyEntries))

                {

                    string token = rawToken.Trim();

                    if (token.Equals("any", StringComparison.OrdinalIgnoreCase) || token == "-1")

                    {

                        unrestricted = true;

                        continue;

                    }

                    if (NumberConversions.TryStr2Int(token, out int parsed))

                    {

                        if (parsed >= 0 && parsed != 0xFFFF)

                            result.Add(parsed);

                        else

                            unrestricted = true;

                    }

                    else

                    {

                        // Invalid mask tokens are ignored; a fully invalid mask matches nothing.

                        invalid = true;

                    }

                }

                return;

            }



            int number = NumberConversions.ToInt(value);

            if (number >= 0 && number != 0xFFFF)

                result.Add(number);

            else

                unrestricted = true;

        }
```


<a id="helper-9d48ce1df5038f82"></a>
## `InjectionScript.Runtime.InjectionApiUO.AddObject`

Performs the displayed calls and state updates.

**Parameters:** `string name, int id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3918`.

`public void AddObject(string name, int id)`

**Result:** `void`.

**Calls:**

- `objects.Set`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void AddObject(string name, int id)

            => objects.Set(name, id);
```


<a id="helper-92d9eb895bcff1af"></a>
## `InjectionScript.Runtime.InjectionApiUO.Attack`

Performs the displayed calls and state updates.

**Parameters:** `int id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4043`.

`public void Attack(int id)`

**Result:** `void`.

**Calls:**

- `bridge.Attack`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Attack(int id) => bridge.Attack(id);
```


<a id="helper-91dd49cbf390ebea"></a>
## `InjectionScript.Runtime.InjectionApiUO.BuildWorldCell`

Performs the displayed calls and state updates.

**Parameters:** `int x, int y, int map, bool includeObjects`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6416`.

`private InjectionValue BuildWorldCell(int x, int y, int map, bool includeObjects)`

**Result:** `InjectionValue`.

**Conditions:**

- `map != bridge.WorldNumber`
- `land.Length >= 2`
- `includeObjects`
- `bridge.GetX(serial) == x && bridge.GetY(serial) == y`

**Calls:**

- `Array.Empty<InjectionValue>`
- `bridge.GetLandscapeTile`
- `Array.Empty<int>`
- `result.Add`
- `BuildWorldTileRecord`
- `bridge.GetStaticTiles`
- `bridge.GetWorldItems`
- `bridge.GetX`
- `bridge.GetY`
- `bridge.GetGraphics`
- `bridge.GetZ`
- `bridge.GetColor`
- `result.ToArray`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private InjectionValue BuildWorldCell(int x, int y, int map, bool includeObjects)

        {

            if (map != bridge.WorldNumber)

                return new InjectionValue(Array.Empty<InjectionValue>());

            var result = new List<InjectionValue>();

            int[] land = bridge.GetLandscapeTile(x, y, map) ?? Array.Empty<int>();

            if (land.Length >= 2)

                result.Add(BuildWorldTileRecord("land", 0, land[0], x, y, land[1], 0, 0));



            int[] statics = bridge.GetStaticTiles(x, y, map) ?? Array.Empty<int>();

            for (int offset = 0; offset + 2 < statics.Length; offset += 3)

                result.Add(BuildWorldTileRecord("static", 0, statics[offset], x, y, statics[offset + 1], statics[offset + 2], 1));



            if (includeObjects)

            {

                foreach (int serial in bridge.GetWorldItems() ?? Array.Empty<int>())

                    if (bridge.GetX(serial) == x && bridge.GetY(serial) == y)

                        result.Add(BuildWorldTileRecord("object", serial, bridge.GetGraphics(serial), x, y,

                            bridge.GetZ(serial), bridge.GetColor(serial), 1));

            }

            return new InjectionValue(result.ToArray());

        }
```


<a id="helper-9a437a5b5760ecd5"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactGrab`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue[] values`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4497`.

`private int CompactGrab(InjectionValue[] values)`

**Result:** `int`.

**Conditions:**

- `values == null || values.Length == 0`
- `values.Length > 4`
- `id == 0`
- `values.Length >= 3`

**Calls:**

- `Grab`
- `NumberConversions.ToInt`
- `GetObject`
- `CompactMoveItem`
- `ConvertMoveDestination`
- `bridge.GetX`
- `bridge.GetY`
- `bridge.GetZ`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private int CompactGrab(InjectionValue[] values)

        {

            if (values == null || values.Length == 0)

                return Grab();

            if (values.Length > 4)

                throw new NativeSubrutineException("UO.Grab accepts item; amount,item; or amount,item,container[,timeout].");



            // Preserve the historical one-argument form: Grab(item) means one item.

            int amount = values.Length == 1 ? 1 : NumberConversions.ToInt(values[0]);

            InjectionValue item = values.Length == 1 ? values[0] : values[1];

            int id = GetObject(item);

            if (id == 0)

                return 0;



            InjectionValue destination;

            if (values.Length >= 3)

                destination = values[2];

            else

            {

                int receiving = state.ReceivingContainer > 0 ? state.ReceivingContainer : bridge.Backpack;

                destination = new InjectionValue(receiving);

            }



            if (values.Length < 4)

                return CompactMoveItem(new[] { new InjectionValue(id), new InjectionValue(amount), destination });



            int targetContainer = ConvertMoveDestination(destination);

            bool ground = targetContainer == 0;

            int x = ground ? bridge.GetX(bridge.Self) : 0xFFFF;

            int y = ground ? bridge.GetY(bridge.Self) : 0xFFFF;

            int z = ground ? bridge.GetZ(bridge.Self) : 0;

            return CompactMoveItem(new[]

            {

                new InjectionValue(id), new InjectionValue(amount), destination,

                new InjectionValue(x), new InjectionValue(y), new InjectionValue(z),

                values[3], InjectionValue.True

            });

        }
```


<a id="helper-9e196c36580c027b"></a>
## `InjectionScript.Runtime.InjectionApiUO.DeleteJournal`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5513`.

`public void DeleteJournal()`

**Result:** `void`.

**Calls:**

- `bridge.DeleteJournal`
- `SelectJournalEntry`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void DeleteJournal()

        {

            bridge.DeleteJournal();

            SelectJournalEntry(null);

        }
```


<a id="helper-9d5e9b97e85974f0"></a>
## `InjectionScript.Runtime.InjectionApiUO.Equip`

Performs the displayed calls and state updates.

**Parameters:** `string layer, int id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5857`.

`public int Equip(string layer, int id)`

**Result:** `int`.

**Calls:**

- `bridge.Equip`
- `ConvertLayer`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Equip(string layer, int id) => bridge.Equip(ConvertLayer(layer), id);
```


<a id="helper-94fcaa9dd57afb0a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1711`.

**Result:** `InjectionValue.Zero`; `new InjectionValue(id)`.

**Conditions:** `!TryMapFigureArg(0, out int[] figure, out string figureText)`; `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText) == 0`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`](EN-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytrymapfigurearg): `TryMapFigureArg(0, out int[] figure, out string figureText)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`](EN-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgesetmapfigure): `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::SerializeMapFigure`](EN-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityserializemapfigure): `SerializeMapFigure(figure, figureText)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "addfigure":

                {

                    if (!TryMapFigureArg(0, out int[] figure, out string figureText))

                        return InjectionValue.Zero;

                    int id = state.NextMapFigureId++;

                    if (bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText) == 0)

                        return InjectionValue.Zero;

                    state.MapFigures[id] = SerializeMapFigure(figure, figureText);

                    return new InjectionValue(id);

                }
```

<a id="helper-93e8a14e717f019c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1284`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](EN-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgesetautobuyrule): `bridge.SetAutoBuyRule(Arg(0), Arg(1), Arg(2), 0, string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "autobuy":

                    bridge.SetAutoBuyRule(Arg(0), Arg(1), Arg(2), 0, string.Empty); return InjectionValue.Unit;
```

<a id="helper-90ee0776a55f40f1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1608`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientWindow`](EN-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgecloseclientwindow): `bridge.CloseClientWindow(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "closeclientuiwindow": bridge.CloseClientWindow(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<a id="helper-960c8b7162dd468f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1358`.

**Result:** `new InjectionValue(state.DropCheckCoord)`.

**Conditions:** `arguments.Length > 0`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "dropcheckcoord":

                    if (arguments.Length > 0) state.DropCheckCoord = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.DropCheckCoord);
```

<a id="helper-95f80075846420fe"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1435`.

**Result:** `new InjectionValue(bridge.GetClilocById(Arg(0), StringArrayArg(1)))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetClilocById`](EN-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegetclilocbyid): `bridge.GetClilocById(Arg(0), StringArrayArg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::StringArrayArg`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitystringarrayarg): `StringArrayArg(1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getclilocbyid":

                    return new InjectionValue(bridge.GetClilocById(Arg(0), StringArrayArg(1)));
```

<a id="helper-98563d7c34c76b81"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1605`.

**Result:** `GumpLinesResult(bridge.GetGumpFullLines(Arg(0)))`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`](EN-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuogumplinesresult): `GumpLinesResult(bridge.GetGumpFullLines(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpFullLines`](EN-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetgumpfulllines): `bridge.GetGumpFullLines(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getgumpfulllines": return GumpLinesResult(bridge.GetGumpFullLines(Arg(0)));
```

<a id="helper-928dbd5956640094"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1601`.

**Result:** `new InjectionValue(bridge.GetGumpId(Arg(0)))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpId`](EN-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegetgumpid): `bridge.GetGumpId(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getgumpid": return new InjectionValue(bridge.GetGumpId(Arg(0)));
```

<a id="helper-91dd5170c7dc3a97"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1570`.

**Result:** `new InjectionValue(bridge.GetName(Arg(0, bridge.Self)))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](EN-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgegetname): `bridge.GetName(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getname":

                case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

<a id="helper-9499adacc04b2f7f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1524`.

**Result:** `new InjectionValue(bridge.GetScriptState(Arg(0)))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptState`](EN-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgegetscriptstate): `bridge.GetScriptState(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getscriptstate": return new InjectionValue(bridge.GetScriptState(Arg(0)));
```

<a id="helper-9de90986fa11e19a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1520`.

**Result:** `new InjectionValue(bridge.GetScriptsCount())`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptsCount`](EN-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegetscriptscount): `bridge.GetScriptsCount()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getscriptscount": return new InjectionValue(bridge.GetScriptsCount());
```

<a id="helper-94b3a30973f11448"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1347`.

**Result:** `new InjectionValue(state.WalkMountTimer)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getwalkmounttimer": return new InjectionValue(state.WalkMountTimer);
```

<a id="helper-9a336a317d3ff622"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1656`.

**Result:** `new InjectionValue(arguments.Length > 0 ? bridge.IsWarMode(Arg(0)) : WarMode())`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsWarMode`](EN-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgeiswarmode): `bridge.IsWarMode(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.WarMode`](EN-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuowarmode): `WarMode()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "iswarmode": return new InjectionValue(arguments.Length > 0 ? bridge.IsWarMode(Arg(0)) : WarMode());
```

<a id="helper-91ca3b3a37424af8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1365`.

**Result:** `new InjectionValue(bridge.GetYellowBar(Arg(0, bridge.Self)))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetYellowBar`](EN-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgegetyellowbar): `bridge.GetYellowBar(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "isyellowhits": return new InjectionValue(bridge.GetYellowBar(Arg(0, bridge.Self)));
```

<a id="helper-9262b63927d260f2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2034`.

**Result:** `new InjectionValue(GetJournalText(0))`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.GetJournalText`](EN-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuogetjournaltext): `GetJournalText(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "lastjournalmessage": return new InjectionValue(GetJournalText(0));
```

<a id="helper-943919f6cf2f615d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1294`.

**Result:** `new InjectionValue(bridge.LastTarget)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](EN-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgelasttarget): `bridge.LastTarget`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "lasttarget": return new InjectionValue(bridge.LastTarget);
```

<a id="helper-96546328b6a7f779"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2046`.

**Result:** `new InjectionValue(selectedJournalEntry?.TextType ?? 0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "linetype": return new InjectionValue(selectedJournalEntry?.TextType ?? 0);
```

<a id="helper-9bb9af5afb96e1a3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1310`.

**Result:** `new InjectionValue((bridge as IProxyMetadataBridge)?.ProxyPort ?? 0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "proxyport": return new InjectionValue((bridge as IProxyMetadataBridge)?.ProxyPort ?? 0);
```

<a id="helper-9c3305da89b5f235"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1338`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](EN-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoclampmovetimer): `ClampMoveTimer(Arg(0), 100)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](EN-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgesetmovementtimers): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "setrunmounttimer":

                    state.RunMountTimer = ClampMoveTimer(Arg(0), 100);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<a id="helper-9a2b91d921b5e9eb"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1525`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetScriptName`](EN-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgesetscriptname): `bridge.SetScriptName(Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "setscriptname": bridge.SetScriptName(Arg(0), Text(1)); return InjectionValue.Unit;
```

<a id="helper-9a257937f8dcf08e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1581`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSkillLockState`](EN-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgesetskilllockstate): `bridge.SetSkillLockState(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "setskilllockstate":

                case "skilllockstate": bridge.SetSkillLockState(Text(0), Arg(1)); return InjectionValue.Unit;
```

<a id="helper-9ecd8c4659ef2bff"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1556`.

**Result:** `new InjectionValue(bridge.ShardName)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](EN-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeshardname): `bridge.ShardName`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "shardname":

                case "profileshardname": return new InjectionValue(bridge.ShardName);
```

<a id="helper-95a87c2c1cd4184f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1490`.

**Result:** `new InjectionValue(bridge.Strength)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](EN-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgestrength): `bridge.Strength`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "str": return new InjectionValue(bridge.Strength);
```

<a id="helper-911c15a87399e5ef"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2047`.

**Result:** `WaitJournalLine(arguments, false)`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitJournalLine`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuowaitjournalline): `WaitJournalLine(arguments, false)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "waitjournalline": return WaitJournalLine(arguments, false);
```

<a id="helper-9e8aa075762c2ad0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1507`.

**Result:** `new InjectionValue(bridge.WorldNumber)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](EN-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeworldnumber): `bridge.WorldNumber`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "worldnum": return new InjectionValue(bridge.WorldNumber);
```

<a id="helper-95999ac8bffaeeb1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1840`.

**Result:** `new InjectionValue(state.MoveBetweenTwoCorners)`.

**Conditions:** `arguments.Length > 0`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "movebetweentwocorners":

                    if (arguments.Length > 0) state.MoveBetweenTwoCorners = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.MoveBetweenTwoCorners);
```

<a id="helper-9e5cc5730719b100"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1330`.

**Result:** `new InjectionValue(state.MoveCheckStamina)`.

**Conditions:** `arguments.Length > 0`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "movecheckstamina": if (arguments.Length > 0) state.MoveCheckStamina = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveCheckStamina);
```

<a id="helper-9c7bfc3f94bf2071"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1332`.

**Result:** `new InjectionValue(state.MoveHeuristicMultiplier)`.

**Conditions:** `arguments.Length > 0`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "moveheuristicmult": if (arguments.Length > 0) state.MoveHeuristicMultiplier = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveHeuristicMultiplier);
```

<a id="helper-90d06d1767bfe638"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2877`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`](EN-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeclosesimplegump): `bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "cancelgump": bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1); break;
```

<a id="helper-9925f5907d19db9c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2867`.

**Calls:**
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](EN-Runtime-Helpers-0#injectionscriptruntimestatenamedignorelistsremove): `state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null, arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](EN-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliastext): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[2])`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "deleteignorelist":

                    state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null,

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null);

                    break;
```

<a id="helper-9209528cf2afebe5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2890`.

**Result:** `new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ())))`; `InjectionValue.False`.

**Conditions:** `arguments.Length > 0`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](EN-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuomoveitem): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ()))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](EN-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuogetx): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](EN-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuogety): `GetY()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](EN-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuogetz): `GetZ()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "drophere":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ())));

                    return InjectionValue.False;
```

<a id="helper-97e5d5bf7186fd53"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2955`.

**Conditions:** `mobile != 0`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`](EN-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegetmobiles): `bridge.GetMobiles()`.
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](EN-Runtime-Helpers-7#injectionscriptruntimestateruntimedictionaryset): `state.Objects.Set(arguments.Length > 0 ? Text(0) : "findman", mobile)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](EN-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliastext): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "findman":

                {

                    int mobile = bridge.GetMobiles().FirstOrDefault();

                    if (mobile != 0) state.Objects.Set(arguments.Length > 0 ? Text(0) : "findman", mobile);

                    break;

                }
```

<a id="helper-94b034284585be47"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2970`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mount`](EN-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgemount): `bridge.Mount(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](EN-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgelasttarget): `bridge.LastTarget`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "mount": bridge.Mount(Arg(0, bridge.LastTarget)); break;
```

<a id="helper-9d04d05271e2912b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3057`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](EN-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeprint): `bridge.Print(state.FontColor, Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](EN-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliastext): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "uoamessage": bridge.Print(state.FontColor, Text(0)); break;
```

<a id="helper-9b01f9bd1963d6a2"></a>
## `InjectionScript.Runtime.InjectionApiUO.Exists`

Performs the displayed calls and state updates.

**Parameters:** `string id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3857`.

`public int Exists(string id)`

**Result:** `int`.

**Calls:**

- `Exists`
- `GetObject`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Exists(string id) => Exists(GetObject(id));
```


<a id="helper-99b9fb0ed2baaaca"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindFilteredTargetSerial`

Checks the conditions below and returns the displayed result.

**Parameters:** `typeValue`, `color`, `distance`, `notorietyValue`, `nearest`, `maxZ`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4131`.

`private int FindFilteredTargetSerial(InjectionValue typeValue, int color, int distance,

            InjectionValue notorietyValue, bool nearest, int maxZ)`

**Result:** `int`.

**Result:** `candidates.FirstOrDefault()`.

**Calls:** `bridge.GetIgnoreList`, `state.IgnoreTypeLists.FilterFor`, `ParseTypeMask`, `ParseIntMask`, `bridge.GetZ`, `bridge.GetFindDistance`, `Math.Max`, `bridge.GetFindVertical`.

**Conditions:** `notorieties.Count > 0`; `nearest`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`](EN-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegetignorelist): `bridge.GetIgnoreList()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.FilterFor`](EN-Runtime-Helpers-D#injectionscriptruntimestatenamedignorelistsfilterfor): `state.IgnoreTypeLists.FilterFor(state.SelectedIgnoreList)`.
- [`InjectionScript.Runtime.InjectionApiUO.ParseTypeMask`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoparsetypemask): `ParseTypeMask(typeValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.ParseIntMask`](EN-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoparseintmask): `ParseIntMask(notorietyValue)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](EN-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetz): `bridge.GetZ(self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](EN-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgegetfinddistance): `bridge.GetFindDistance()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](EN-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgegetfindvertical): `bridge.GetFindVertical()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`](EN-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegetmobiles): `bridge.GetMobiles()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](EN-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetworlditems): `bridge.GetWorldItems()`.
- [`InjectionScript.Runtime.InjectionApiUO.MatchesIgnoredType`](EN-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuomatchesignoredtype): `MatchesIgnoredType(id, ignoredTypes)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](EN-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetgraphics): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](EN-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgegetcolor): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](EN-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgegetdistance): `bridge.GetDistance(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](EN-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetz): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](EN-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetnotoriety): `bridge.GetNotoriety(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private int FindFilteredTargetSerial(InjectionValue typeValue, int color, int distance,

            InjectionValue notorietyValue, bool nearest, int maxZ)

        {

            HashSet<int> ignored = new HashSet<int>(bridge.GetIgnoreList());

            IgnoreTypeFilter ignoredTypes = state.IgnoreTypeLists.FilterFor(state.SelectedIgnoreList);

            HashSet<int> types = ParseTypeMask(typeValue);

            HashSet<int> notorieties = ParseIntMask(notorietyValue);

            int self = bridge.Self;

            int selfZ = bridge.GetZ(self);

            int effectiveDistance = distance < 0 ? bridge.GetFindDistance() : Math.Max(0, distance);

            int effectiveMaxZ = maxZ < 0 ? bridge.GetFindVertical() : Math.Max(0, maxZ);



            IEnumerable<int> candidates;

            if (notorieties.Count > 0)

            {

                // Notoriety is a Mobile property. Supplying it makes the search mobile-only.

                candidates = bridge.GetMobiles();

            }

            else

            {

                candidates = bridge.GetMobiles().Concat(bridge.GetWorldItems());

            }



            candidates = candidates

                .Where(id => id != 0 && id != self && (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                .Distinct()

                .Where(id => types.Count == 0 || types.Contains(bridge.GetGraphics(id)))

                .Where(id => color < 0 || color == 0xFFFF || bridge.GetColor(id) == color)

                .Where(id => effectiveDistance < 0 || bridge.GetDistance(id) <= effectiveDistance)

                .Where(id => effectiveMaxZ < 0 || Math.Abs(bridge.GetZ(id) - selfZ) <= effectiveMaxZ)

                .Where(id => notorieties.Count == 0 || notorieties.Contains(bridge.GetNotoriety(id)));



            if (nearest)

                candidates = candidates.OrderBy(id => bridge.GetDistance(id)).ThenBy(id => id);



            return candidates.FirstOrDefault();

        }
```

<a id="helper-9002e05dbd940310"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetAbilityName`

Performs the displayed calls and state updates.

**Parameters:** `int abilityId`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6012`.

`public string GetAbilityName(int abilityId)`

**Result:** `string`.

**Calls:**

- `bridge.GetAbilityName`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string GetAbilityName(int abilityId) => bridge.GetAbilityName(abilityId);
```


<a id="helper-9cc85319d5610697"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetEquips`

Performs the displayed calls and state updates.

**Parameters:** `int[] supportedLayers`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5807`.

`private IEnumerable<Equip> GetEquips(int[] supportedLayers)`

**Result:** `IEnumerable<Equip>`.

**Conditions:**

- `id != 0`

**Calls:**

- `bridge.ObjAtLayer`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private IEnumerable<Equip> GetEquips(int[] supportedLayers)

        {

            foreach (var layer in supportedLayers)

            {

                var id = bridge.ObjAtLayer(layer);

                if (id != 0)

                    yield return new Equip(layer, id);

            }

        }
```


<a id="helper-99db0597cb789c7d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetGump`

Performs the displayed calls and state updates.

**Parameters:** `int gumpId, string identifier, int key`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3366`.

`public InjectionValue GetGump(int gumpId, string identifier, int key)`

**Result:** `InjectionValue`.

**Calls:**

- `ConvertGumpValue`
- `bridge.GetGumpValue`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetGump(int gumpId, string identifier, int key)

            => ConvertGumpValue(identifier, bridge.GetGumpValue(gumpId, identifier, key));
```


<a id="helper-9edd066e9d76d807"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetHP`

Performs the displayed calls and state updates.

**Parameters:** `int id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3711`.

`public int GetHP(int id)`

**Result:** `int`.

**Calls:**

- `bridge.GetHP`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetHP(int id) => bridge.GetHP(id);
```


<a id="helper-99c559e6b5698989"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetJournalStartAge`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue value`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2590`.

`private int GetJournalStartAge(InjectionValue value)`

**Result:** `int`.

**Conditions:**

- `value.Kind == InjectionValueKind.Decimal && raw > 20_000d && raw < 100_000d`

**Calls:**

- `NumberConversions.ToInt`
- `DateTime.FromOADate`
- `JournalTimestampToAge`
- `CurrentJournalTime`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private int GetJournalStartAge(InjectionValue value)

        {

            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);

            // LineTime is a Decimal OLE date; Now is an Integer millisecond

            // timestamp. A running script's 20000..100000 ms is not a date.

            if (value.Kind == InjectionValueKind.Decimal && raw > 20_000d && raw < 100_000d)

            {

                try

                {

                    double elapsed = (timeSource.Now - DateTime.FromOADate(raw)).TotalMilliseconds;

                    return elapsed <= 0d ? 0 : elapsed >= int.MaxValue ? int.MaxValue : (int)elapsed;

                }

                catch (ArgumentException)

                {

                }

            }

            return JournalTimestampToAge(raw <= 0d ? 0 : raw >= int.MaxValue ? int.MaxValue : (int)raw,

                CurrentJournalTime());

        }
```


<a id="helper-9e920aba57bdf223"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetMaxHP`

Performs the displayed calls and state updates.

**Parameters:** `int id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3715`.

`public int GetMaxHP(int id)`

**Result:** `int`.

**Calls:**

- `bridge.GetMaxHP`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetMaxHP(int id) => bridge.GetMaxHP(id);
```


<a id="helper-9170ed8d05c0fee2"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetName`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3728`.

`public string GetName()`

**Result:** `string`.

**Calls:**

- `GetName`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string GetName() => GetName("self");
```


<a id="helper-93966f714d89546d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetObject`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue name`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3946`.

`private int GetObject(InjectionValue name)`

**Result:** `int`.

**Conditions:**

- `TryGetObject(name, out int id)`

**Calls:**

- `TryGetObject`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private int GetObject(InjectionValue name)

        {

            if (TryGetObject(name, out int id))

                return id;

            return -1;

        }
```


<a id="helper-9984bfa7393e8b91"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetTileHeight`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue group, InjectionValue tileId`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6385`.

`public int GetTileHeight(InjectionValue group, InjectionValue tileId)`

**Result:** `int`.

**Calls:**

- `NumberConversions.ToInt`
- `bridge.GetTileDataProperties`
- `Array.Empty<int>`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetTileHeight(InjectionValue group, InjectionValue tileId)

        {

            int tileGroup = NumberConversions.ToInt(group);

            int[] properties = bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId)) ?? Array.Empty<int>();

            return tileGroup == 0 || properties.Length < 7 ? 0 : properties[6];

        }
```


<a id="helper-978e46889e86680e"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetWorldCell`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue x, InjectionValue y, InjectionValue map`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6303`.

`public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y, InjectionValue map)`

**Result:** `InjectionValue`.

**Calls:**

- `BuildWorldCell`
- `NumberConversions.ToInt`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y, InjectionValue map)

            => BuildWorldCell(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), true);
```


<a id="helper-9de25da214ad407a"></a>
## `InjectionScript.Runtime.InjectionApiUO.Grab`

Performs the displayed calls and state updates.

**Parameters:** `int amount, int id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4491`.

`public int Grab(int amount, int id)`

**Result:** `int`.

**Calls:**

- `CompactGrab`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Grab(int amount, int id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```


<a id="helper-96d2eb31215f3f66"></a>
## `InjectionScript.Runtime.InjectionApiUO.InfoGumps`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3336`.

`public string InfoGumps()`

**Result:** `string`.

**Calls:**

- `bridge.GetGumpListInspectorText`
- `bridge.ShowGumpListInspector`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string InfoGumps()

        {

            string document = bridge.GetGumpListInspectorText();

            bridge.ShowGumpListInspector();

            return document;

        }
```


<a id="helper-98435102d41d37e9"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsNpc`

Performs the displayed calls and state updates.

**Parameters:** `string id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3760`.

`public int IsNpc(string id)`

**Result:** `int`.

**Calls:**

- `IsNpc`
- `GetObject`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int IsNpc(string id) => IsNpc(GetObject(id));
```


<a id="helper-9b373f1db195c12b"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsTargeting`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4425`.

`public int IsTargeting()`

**Result:** `int`.

**Calls:**

- `bridge.IsTargeting`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int IsTargeting() => bridge.IsTargeting();
```


<a id="helper-9d362ea67928a55f"></a>
## `InjectionScript.Runtime.InjectionApiUO.NormalizeLastTile`

Performs the displayed calls and state updates.

**Parameters:** `int[] values`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4456`.

`private static int[] NormalizeLastTile(int[] values)`

**Result:** `int[]`.

**Conditions:**

- `values != null && values.Length >= 4`
- `values != null`

**Calls:**

- `Array.Copy`
- `Math.Min`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private static int[] NormalizeLastTile(int[] values)

        {

            if (values != null && values.Length >= 4)

                return values;



            var result = new int[4];

            if (values != null)

                Array.Copy(values, result, Math.Min(values.Length, result.Length));

            return result;

        }
```


<a id="helper-9a7f589b32243acf"></a>
## `InjectionScript.Runtime.InjectionApiUO.NormalizeLegacyEventName`

Performs the displayed calls and state updates.

**Parameters:** `string name`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6163`.

`private static string NormalizeLegacyEventName(string name)`

**Result:** `string`.

**Conditions:**

- `value.StartsWith("ev", StringComparison.OrdinalIgnoreCase) && value.Length > 2`

**Calls:**

- `(name ?? string.Empty).Trim`
- `value.StartsWith`
- `value.Substring`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private static string NormalizeLegacyEventName(string name)

        {

            string value = (name ?? string.Empty).Trim();

            if (value.StartsWith("ev", StringComparison.OrdinalIgnoreCase) && value.Length > 2)

                value = value.Substring(2);

            return value;

        }
```


<a id="helper-9eabe297db8b5e65"></a>
## `InjectionScript.Runtime.InjectionApiUO.ParseIntMask`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue value`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5234`.

`private static HashSet<int> ParseIntMask(InjectionValue value)`

**Result:** `HashSet<int>`.

**Conditions:**

- `value.Kind == InjectionValueKind.Array`
- `result.Count == 0 && invalid && !unrestricted`

**Calls:**

- `AddMaskValue`
- `result.Add`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private static HashSet<int> ParseIntMask(InjectionValue value)

        {

            var result = new HashSet<int>();

            bool invalid = false, unrestricted = false;

            if (value.Kind == InjectionValueKind.Array)

            {

                foreach (InjectionValue entry in value.Array)

                    AddMaskValue(result, entry, ref invalid, ref unrestricted);

            }

            else

                AddMaskValue(result, value, ref invalid, ref unrestricted);

            // Empty is the established wildcard representation. An invalid-only

            // mask must instead match nothing; graphics and notoriety are nonnegative.

            if (result.Count == 0 && invalid && !unrestricted)

                result.Add(int.MinValue);

            return result;

        }
```


<a id="helper-91c860f6d3ad7590"></a>
## `InjectionScript.Runtime.InjectionApiUO.ReadWornTypes`

Performs the displayed calls and state updates.

**Parameters:** `int mobile`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:126`.

`private HashSet<int> ReadWornTypes(int mobile)`

**Result:** `HashSet<int>`.

**Conditions:**

- `bridge is IApiEquipmentSnapshotBridge snapshot`
- `layer >= 1 && layer <= 24 && layer != 21`

**Calls:**

- `snapshot.GetWornTypes`
- `Array.Empty<int>`
- `bridge.GetEquipment`
- `bridge.GetLayer`
- `worn.Add`
- `bridge.GetGraphics`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private HashSet<int> ReadWornTypes(int mobile)
        {
            if (bridge is IApiEquipmentSnapshotBridge snapshot)
                return new HashSet<int>(snapshot.GetWornTypes(mobile) ?? Array.Empty<int>());
            var worn = new HashSet<int>();
            foreach (int item in bridge.GetEquipment(mobile) ?? Array.Empty<int>())
            {
                int layer = bridge.GetLayer(item);
                if (layer >= 1 && layer <= 24 && layer != 21) worn.Add(bridge.GetGraphics(item));
            }
            return worn;
        }
```


<a id="helper-93aa1a3abe2b81ca"></a>
## `InjectionScript.Runtime.InjectionApiUO.ScanInt`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue textValue, InjectionValue startValue`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3427`.

`public int ScanInt(InjectionValue textValue, InjectionValue startValue)`

**Result:** `int`.

**Calls:**

- `textValue.ToString`
- `Math.Max`
- `Math.Min`
- `NumberConversions.ToInt`
- `Regex.Match`
- `text.Substring`
- `NumberConversions.TryStr2Int`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int ScanInt(InjectionValue textValue, InjectionValue startValue)

        {

            string text = textValue.ToString() ?? string.Empty;

            int start = Math.Max(0, Math.Min(text.Length, NumberConversions.ToInt(startValue)));

            Match match = Regex.Match(text.Substring(start), @"[-+]?(?:0[xX][0-9A-Fa-f]+|\d+)", RegexOptions.CultureInvariant);

            return match.Success && NumberConversions.TryStr2Int(match.Value, out int value) ? value : 0;

        }
```


<a id="helper-9c12b0ec9806a1ed"></a>
## `InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`

Performs the displayed calls and state updates.

**Parameters:** `int triggerId`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3348`.

`public int SendGumpSelect(int triggerId)`

**Result:** `int`.

**Calls:**

- `bridge.SendGumpSelect`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(int triggerId) => bridge.SendGumpSelect(triggerId);
```


<a id="helper-966a1e1442ff8159"></a>
## `InjectionScript.Runtime.InjectionApiUO.SerializeRecordedLegacyAction`

Performs the displayed calls and state updates.

**Parameters:** `string name, InjectionValue[] arguments`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2760`.

`private static string SerializeRecordedLegacyAction(string name, InjectionValue[] arguments)`

**Result:** `string`.

**Calls:**

- `new[] { RecordedLegacyActionPrefix, EncodeRecordingText(name) }

                .Concat`
- `EncodeRecordingText`
- `(arguments ?? Array.Empty<InjectionValue>()).Select`
- `Array.Empty<InjectionValue>`
- `string.Join`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private static string SerializeRecordedLegacyAction(string name, InjectionValue[] arguments)

        {

            IEnumerable<string> fields = new[] { RecordedLegacyActionPrefix, EncodeRecordingText(name) }

                .Concat((arguments ?? Array.Empty<InjectionValue>()).Select(SerializeRecordedValue));

            return string.Join("\t", fields);

        }
```


<a id="helper-9e425a6d23b4daea"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`

Performs the displayed calls and state updates.

**Parameters:** `string id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4468`.

`public void SetReceivingContainer(string id)`

**Result:** `void`.

**Conditions:**

- `name.Equals("my", StringComparison.OrdinalIgnoreCase)

                || name.Equals("backpack", StringComparison.OrdinalIgnoreCase)`

**Calls:**

- `(id ?? string.Empty).Trim`
- `name.Equals`
- `SetReceivingContainer`
- `GetObject`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer(string id)

        {

            string name = (id ?? string.Empty).Trim();

            if (name.Equals("my", StringComparison.OrdinalIgnoreCase)

                || name.Equals("backpack", StringComparison.OrdinalIgnoreCase))

            {

                SetReceivingContainer(bridge.Backpack);

                return;

            }

            SetReceivingContainer(GetObject(id));

        }
```


<a id="helper-9b79b7dc9c0bb1f9"></a>
## `InjectionScript.Runtime.InjectionApiUO.SubExists`

Performs the displayed calls and state updates.

**Parameters:** `string subrutineName`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6033`.

`public int SubExists(string subrutineName)`

**Result:** `int`.

**Calls:**

- `bridge.SubExists`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int SubExists(string subrutineName) => bridge.SubExists(subrutineName) ? 1 : 0;
```


<a id="helper-943f68a281f99c3d"></a>
## `InjectionScript.Runtime.InjectionApiUO.TextClose`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5438`.

`public void TextClose()`

**Result:** `void`.

**Calls:**

- `bridge.TextClose`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void TextClose() => bridge.TextClose();
```


<a id="helper-957d579448ef70b2"></a>
## `InjectionScript.Runtime.InjectionApiUO.TicksAnim`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3497`.

`public int TicksAnim()`

**Result:** `int`.

**Calls:**

—

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int TicksAnim() => ticksAnim;
```


<a id="helper-90cb4c05306cf655"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseObject`

Performs the displayed calls and state updates.

**Parameters:** `int id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4037`.

`public void UseObject(int id)`

**Result:** `void`.

**Calls:**

- `bridge.UseObject`
- `Timer`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void UseObject(int id)

        {

            bridge.UseObject(id);

            ticksUse = Timer();

        }
```


<a id="helper-9343a34c9dfd2c69"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetLast`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4300`.

`public void WaitTargetLast()`

**Result:** `void`.

**Calls:**

- `WaitTargetObject`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetLast() => WaitTargetObject("lasttarget");
```


<a id="helper-99e1fb1ecc35c432"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFrozen]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1063`.

`serial`

**Result:** `serial`.

**Result:** `bridge.GetLocked(serial)`.

**Calls:** `bridge.GetLocked`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](EN-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgegetlocked): `bridge.GetLocked(serial)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

<a id="helper-99588d78f0b610ed"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMana]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1026`.

**Result:** `bridge.Mana`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`](EN-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgemana): `bridge.Mana`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.Mana
```

<a id="helper-9df7e57821925d77"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetSex]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1051`.

**Result:** `bridge.Sex`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Sex`](EN-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgesex): `bridge.Sex`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.Sex
```

<a id="helper-96941adfa07041f7"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsDead]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1058`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
IsDeadState
```

<a id="helper-9e236093848d6ce5"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [PhysicalResist]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1042`.

**Result:** `bridge.Armor`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](EN-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgearmor): `bridge.Armor`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

<a id="helper-90f7fbb76b6d9fa1"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [ResistFire]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1043`.

**Result:** `bridge.FireResistance`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](EN-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgefireresistance): `bridge.FireResistance`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.FireResistance
```

<a id="helper-9888fd1f6e282d98"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [ResistPoison]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1045`.

**Result:** `bridge.PoisonResistance`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](EN-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgepoisonresistance): `bridge.PoisonResistance`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.PoisonResistance
```

<a id="helper-9e27344c28b77f5b"></a>
## `InjectionScript.Runtime.Metadata.Add`

Performs the displayed calls and state updates.

**Parameters:** `NativeSubrutineDefinition definition`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/Metadata.cs:16`.

`public void Add(NativeSubrutineDefinition definition)`

**Result:** `void`.

**Calls:**

- `nativeSubrutines.Add`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Add(NativeSubrutineDefinition definition) => nativeSubrutines.Add(definition);
```


<a id="helper-92036741a6b85707"></a>
## `InjectionScript.Runtime.Metadata.AddIntrinsicVariable`

Performs the displayed calls and state updates.

**Parameters:** `NativeSubrutineDefinition definition`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/Metadata.cs:19`.

`public void AddIntrinsicVariable(NativeSubrutineDefinition definition)`

**Result:** `void`.

**Calls:**

- `intrinsicVariables.Add`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void AddIntrinsicVariable(NativeSubrutineDefinition definition) => intrinsicVariables.Add(definition.Name,definition);
```


<a id="helper-9b3e2faa64b683f5"></a>
## `InjectionScript.Runtime.NumberConversions.ToInt`

Performs the displayed calls and state updates.

**Parameters:** `string str`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs:12`.

`public static int ToInt(string str)`

**Result:** `int`.

**Conditions:**

- `TryStr2Int(str, out int value)`

**Calls:**

- `TryStr2Int`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public static int ToInt(string str)
        {
            if (TryStr2Int(str, out int value))
                return value;
            throw new FormatException("Expected a 32-bit decimal integer or a hexadecimal integer prefixed with 0x.");
        }
```


<a id="helper-98cdec48a161e9fc"></a>
## `InjectionScript.Runtime.State.Globals.SetGlobal`

Performs the displayed calls and state updates.

**Parameters:** `string name, double value`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:44`.

`public void SetGlobal(string name, double value)`

**Result:** `void`.

**Calls:**

- `SetGlobal`
- `value.ToString`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SetGlobal(string name, double value) => SetGlobal(name, value.ToString(CultureInfo.InvariantCulture));
```


<a id="helper-9b0f3f76b8b75029"></a>
## `ClassicUO.Game.Managers.NativeMountController.IsCarriedBy`

Performs the displayed calls and state updates.

**Parameters:** `World world, Item item, uint player`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/NativeMountController.cs:85`.

`private static bool IsCarriedBy(World world, Item item, uint player)`

**Result:** `bool`.

**Conditions:**

- `item.Container == player`

**Calls:**

- `world.Items.Get`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private static bool IsCarriedBy(World world, Item item, uint player)
        {
            // Bound malformed/cyclic containment instead of hanging a script.
            for (int depth = 0; depth < 64 && item != null && !item.IsDestroyed; depth++)
            {
                if (item.Container == player) return true;
                item = world.Items.Get(item.Container);
            }
            return false;
        }
```
