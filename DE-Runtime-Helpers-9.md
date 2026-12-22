[Українська](Runtime-Helpers-9) · [Русский](RU-Runtime-Helpers-9) · [English](EN-Runtime-Helpers-9) · [Deutsch](DE-Runtime-Helpers-9) · [Français](FR-Runtime-Helpers-9) · [Italiano](IT-Runtime-Helpers-9) · [Español](ES-Runtime-Helpers-9) · [繁體中文](ZH-TW-Runtime-Helpers-9) · [日本語](JA-Runtime-Helpers-9) · [한국어](KO-Runtime-Helpers-9)

# Hilfsfunktionen 9

Interner Implementierungscode; kein eigenständiges Skript.

<a id="helper-9b4351c0ffc4b828"></a>
## `ClassicUO.CSharp.CSharpCallbacks.TryInvoke`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:478`.

**Ergebnis:** `true`.

**Aufrufe:**
- [`ClassicUO.CSharp.CSharpCallbacks.SetStateEvent`](DE-Runtime-Helpers-2#helper-2ae3bca7309bde4e): `SetStateEvent(arguments)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "SetEvent": SetStateEvent(arguments); return true;
```

<a id="helper-9c101b0f584344bd"></a>
## `ClassicUO.CSharp.CSharpScriptGlobals.WaitAsync`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int milliseconds`

**Quelle:** `Project_Full/src/ClassicUO.CSharp/CSharpScriptGlobals.cs:307`.

`public async Task WaitAsync(int milliseconds)`

**Ergebnis:** `Task`.

**Aufrufe:**

- `ArgumentOutOfRangeException.ThrowIfNegative`
- [`Checkpoint`](DE-Runtime-Helpers-C#helper-c49046fb0849f0a1)
- `Math.Min`
- `Task.Delay(slice, Cancellation).ConfigureAwait`
- `Task.Delay`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public async Task WaitAsync(int milliseconds)
    {
        ArgumentOutOfRangeException.ThrowIfNegative(milliseconds);
        Checkpoint();
        // Slice for pause and callbacks, but count elapsed time so timer overshoot cannot accumulate.
        long deadline = Stopwatch.GetTimestamp() + (long)Math.Ceiling(milliseconds * (Stopwatch.Frequency / 1000d));
        long remaining;
        while ((remaining = deadline - Stopwatch.GetTimestamp()) > 0)
        {
            int slice = (int)Math.Min(25d, Math.Ceiling(remaining * (1000d / Stopwatch.Frequency)));
            await Task.Delay(slice, Cancellation).ConfigureAwait(false);
            long checkpointStart = Stopwatch.GetTimestamp();
            Checkpoint();
            // Time spent paused or servicing callbacks is outside the requested wait.
            deadline += Stopwatch.GetTimestamp() - checkpointStart;
        }
    }
```


<a id="helper-92e88ff505f4d230"></a>
## `ClassicUO.Configuration.ProfileManager.NewFromDefault`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Configuration/ProfileManager.cs:391`.

`public static Profile NewFromDefault()`

**Ergebnis:** `Profile`.

**Aufrufe:**

—

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public static Profile NewFromDefault() => new Profile();
```


<a id="helper-9be8ea55ee371758"></a>
## `ClassicUO.Configuration.ProfileManager.SaveCurrentProfile`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Configuration/ProfileManager.cs:382`.

`internal static void SaveCurrentProfile()`

**Ergebnis:** `void`.

**Bedingungen:**

- `CurrentProfile != null && !string.IsNullOrEmpty(ProfilePath)`

**Aufrufe:**

- `string.IsNullOrEmpty`
- `Save`

Interner Implementierungscode; kein eigenständiges Skript.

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

Prüft die folgenden Bedingungen und liefert das gezeigte Ergebnis.

**Parameter:** `displayServerName`, `profileName`, `characterName`

**Quelle:** `Project_Full/src/ClassicUO.Client/Configuration/ProfileManager.cs:536`.

`internal static bool TryResolveProfileCharacter(

            string displayServerName, string profileName, out string characterName)`

**Ergebnis:** `bool`.

**Ergebnis:** `false`; `true`.

**Aufrufe:** `string.IsNullOrWhiteSpace`, [`EncodePathSegment`](DE-Runtime-Helpers-6#helper-6490cb9fa0e2ade4), `displayServerName.Trim`, `string.IsNullOrEmpty`, `string.Equals`, `Path.GetFileName`, `Path.GetDirectoryName`, `Path.Combine`.

**Bedingungen:** `string.IsNullOrWhiteSpace(displayServerName) || string.IsNullOrWhiteSpace(profileName)`; `CurrentProfile != null && !string.IsNullOrEmpty(ProfilePath)

                && string.Equals(CurrentProfile.ServerName, displayServerName.Trim(), StringComparison.OrdinalIgnoreCase)`; `!Directory.Exists(directory) || !File.Exists(Path.Combine(directory, "profile.json"))`; `File.Exists(metadataPath)`.

**Aufrufe:**
- [`ClassicUO.Configuration.ProfileManager.EncodePathSegment`](DE-Runtime-Helpers-6#helper-6490cb9fa0e2ade4): `EncodePathSegment(displayServerName.Trim())`.
- [`ClassicUO.Configuration.ProfileManager.EncodePathSegment`](DE-Runtime-Helpers-6#helper-6490cb9fa0e2ade4): `EncodePathSegment(profileName.Trim())`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `byte stat, Lock state`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:848`.

`public static void ChangeStatLock(byte stat, Lock state)`

**Ergebnis:** `void`.

**Aufrufe:**

- `Socket.Send_StatLockStateRequest`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public static void ChangeStatLock(byte stat, Lock state)
        {
            Socket.Send_StatLockStateRequest(stat, state);
        }
```


<a id="helper-96d1cfc4560eb863"></a>
## `ClassicUO.Game.GameActions.RequestQuestMenu`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `World world`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:755`.

`public static void RequestQuestMenu(World world)`

**Ergebnis:** `void`.

**Aufrufe:**

- `Socket.Send_QuestMenuRequest`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public static void RequestQuestMenu(World world)
        {
            Socket.Send_QuestMenuRequest(world);
        }
```


<a id="helper-96667aa95b5e28a8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BuildFindIdentityMask`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int[] values`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4387`.

`private static HashSet<ushort> BuildFindIdentityMask(int[] values)`

**Ergebnis:** `HashSet<ushort>`.

**Bedingungen:**

- `value < 0 || value == 0xFFFF`

**Aufrufe:**

- `Array.Empty<int>`
- `mask.Clear`
- `mask.Add`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1430`.

`public void CancelTarget()`

**Ergebnis:** `void`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_manager.ClearPendingTargets`
- `_world.TargetManager.CancelTarget`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void CancelTarget() => Invoke(() =>

        {

            _manager.ClearPendingTargets();

            _world.TargetManager.CancelTarget();

        });
```


<a id="helper-9f6ecc1ff0f77a59"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoReconnect`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:489`.

`public int GetAutoReconnect()`

**Ergebnis:** `int`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetAutoReconnect() => Invoke(() =>

            (_world.SessionControl?.AutoReconnect ?? Settings.GlobalSettings.Reconnect) ? 1 : 0);
```


<a id="helper-9b12cbe8922ba590"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEquipment`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int mobileId`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2747`.

`public int[] GetEquipment(int mobileId)`

**Ergebnis:** `int[]`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Items.Values

            .Where(item => !item.IsDestroyed && item.Container == (uint)mobileId && item.Layer != Layer.Invalid)

            .Select(item => (int)item.Serial).ToArray`
- `_world.Items.Values

            .Where(item => !item.IsDestroyed && item.Container == (uint)mobileId && item.Layer != Layer.Invalid)

            .Select`
- `_world.Items.Values

            .Where`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int[] GetEquipment(int mobileId) => Invoke(() => _world.Items.Values

            .Where(item => !item.IsDestroyed && item.Container == (uint)mobileId && item.Layer != Layer.Invalid)

            .Select(item => (int)item.Serial).ToArray());
```


<a id="helper-90260f15826fa88b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:304`.

`public int GetLastObject()`

**Ergebnis:** `int`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetLastObject() => Invoke(() => (int)_world.LastObject);
```


<a id="helper-91a6521675ace3d8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPauseScriptOnDisconnectStatus`

Liest dasselbe lokale Ausführungsflag wie UO.PauseScriptsOnDisconnect(). Es beschreibt das Verhalten bei Verbindungsabbruch, nicht den aktuellen Pausenzustand oder ein GUI-Flag. Das Lesen pausiert oder startet nichts.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:348`.

`public int GetPauseScriptOnDisconnectStatus()`

**Ergebnis:** `int`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `ReadGameplaySetting`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetPauseScriptOnDisconnectStatus() => Invoke(() => ReadGameplaySetting("PauseScriptsOnDisconnect").Integer);
```


<a id="helper-979764bb197ce411"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptName`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int index`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:352`.

`public string GetScriptName(int index)`

**Ergebnis:** `string`.

**Aufrufe:**

- `_manager.GetScriptName`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetScriptName(int index) => _manager.GetScriptName(index);
```


<a id="helper-92a5b4644f4a3adb"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticArt`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int objType, int hue`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3897`.

`public int[] GetStaticArt(int objType, int hue)`

**Ergebnis:** `int[]`.

**Bedingungen:**

- `objType < 0 || objType > ushort.MaxValue || Client.UO.FileManager?.Arts?.File == null`
- `artInfo.Pixels.IsEmpty || artInfo.Width <= 0 || artInfo.Height <= 0`
- `pixel != 0 && appliedHue != 0`

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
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

Der vollständige Code steht in der Quelldatei; es folgen genaue Auszüge.

Interner Implementierungscode; kein eigenständiges Skript.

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
            bool partialHue = objType < Client.UO.FileManager.TileData.StaticCount
                && Client.UO.FileManager.TileData.GetStatic(objType).IsPartialHue;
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

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2823`.

`(int ClilocID, string[] Parameters)[] ReadRecords()`

**Ergebnis:** `(int ClilocID, string[] Parameters)[]`.

**Ergebnis:** `Invoke(() => _world.OPL.GetRecords(serial))`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.OPL.GetRecords(serial))`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.OPL.GetRecords(serial))`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
(int ClilocID, string[] Parameters)[] ReadRecords() => Invoke(() => _world.OPL.GetRecords(serial));
```

<a id="helper-9052005eeac1af12"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Matches`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string text, string[] patterns`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4360`.

`private static bool Matches(string text, string[] patterns)`

**Ergebnis:** `bool`.

**Aufrufe:**

- [`Matches`](DE-Runtime-Helpers-9#helper-9052005eeac1af12)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private static bool Matches(string text, string[] patterns) => Matches(text, patterns, true);
```


<a id="helper-96ad213a51cad3f5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintClientMessage`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `ushort hue, string message`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2218`.

`private void PrintClientMessage(ushort hue, string message)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`FormatScriptPrintText`](DE-Runtime-Helpers-C#helper-c9d14589ade89e8a)
- [`GameActions.Print`](DE-Runtime-Helpers-4#helper-44b170b4329ed744) ([2](DE-Runtime-Helpers-8#helper-89cbe387e77a228d))
- `_manager.AppendIdeOutput`

Interner Implementierungscode; kein eigenständiges Skript.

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
            _manager.SetStatus("UO.Print dispatched through the native ClassicUO lower-left/journal message route",
                _scriptKey, alreadyInJournal: true);
        });
```


<a id="helper-9f9637d04f128bad"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintInteractiveResult`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string text`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1421`.

`private void PrintInteractiveResult(string text)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`GameActions.Print`](DE-Runtime-Helpers-4#helper-44b170b4329ed744) ([2](DE-Runtime-Helpers-8#helper-89cbe387e77a228d))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private void PrintInteractiveResult(string text)
        {
            text ??= string.Empty;
            using var journalContext = new JournalMessageContext("script", nextScript: _scriptKey);
            GameActions.Print(_world, text, DEFAULT_SCRIPT_PRINT_HUE,
                SCRIPT_PRINT_MESSAGE_TYPE, 3, true);
            _manager.SetStatus(text, _scriptKey, alreadyInJournal: true);
        }
```


<a id="helper-9ea2278d07741555"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveMapFigure`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int figureId`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2706`.

`public int RemoveMapFigure(int figureId)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`WorldMapGump.RemoveBadNewbieMapFigure`](DE-Runtime-Helpers-3#helper-3fa4f449936d4630)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int RemoveMapFigure(int figureId) => Invoke(() => WorldMapGump.RemoveBadNewbieMapFigure(figureId));
```


<a id="helper-94efdc1846dbdcf6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveGrabTarget`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1066`.

`public int RequestInteractiveGrabTarget()`

**Ergebnis:** `int`.

**Bedingungen:**

- `!_interactiveCommands`
- `selected is not Item item || item.IsDestroyed`

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.TargetManager.SetTargeting`
- [`PrintInteractiveResult`](DE-Runtime-Helpers-9#helper-9f9637d04f128bad)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int RequestInteractiveGrabTarget()
        {
            if (!_interactiveCommands)
                return 0;

            int receivingContainer = _csharpState?.ReceivingContainer ?? 0;
            bool ignoreDistance = _csharpState?.IgnoreDistanceCheck ?? false;
            return Invoke(() =>
            {
                _world.TargetManager.SetTargeting(selected =>
                {
                    if (selected is not Item item || item.IsDestroyed)
                    {
                        PrintInteractiveResult("UO.Grab: select an available item.");
                        return;
                    }

                    if (CurrentPlayer is not { } player)
                    {
                        PrintInteractiveResult("UO.Grab: the character is not available.");
                        return;
                    }

                    int destination = receivingContainer > 0
                        ? receivingContainer
                        : (int)(player.FindItemByLayer(Layer.Backpack)?.Serial ?? 0);
                    if (destination == 0 || !TryMoveItemRequest(_world, (int)item.Serial, item.Amount,
                            destination, -1, -1, 0, ignoreDistanceCheck: ignoreDistance))
                    {
                        PrintInteractiveResult($"UO.Grab: could not move 0x{item.Serial:X8} to the receiving container.");
                        return;
                    }

                    PrintInteractiveResult($"UO.Grab: move requested for 0x{item.Serial:X8}, amount={item.Amount}.");
                }, 0, TargetType.Neutral);
                PrintInteractiveResult("UO.Grab: target an item to grab.");
                return 1;
            });
        }
```


<a id="helper-9cd4f4dd5e0d5de4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int serial, int gumpId, int triggerId, int timeoutMs`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3193`.

`public int SendGumpSelect(int serial, int gumpId, int triggerId, int timeoutMs)`

**Ergebnis:** `int`.

**Bedingungen:**

- `sent != 0`
- `DateTime.UtcNow >= deadline`

**Aufrufe:**

- `DateTime.UtcNow.AddMilliseconds`
- `Math.Max`
- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`SendGumpButtonUnsafe`](DE-Runtime-Helpers-C#helper-ca8591b9bc40b00a)
- `ServerGumpsUnsafe().LastOrDefault`
- [`ServerGumpsUnsafe`](DE-Runtime-Helpers-A#helper-a57b7cbc80e78733)
- [`Wait`](DE-Runtime-Helpers-1#helper-1cb3a0d87fe32793)
- [`Error`](DE-Runtime-Helpers-7#helper-7643275ba2824145)

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int value`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4224`.

`public void SetAutoBuyDelay(int value)`

**Ergebnis:** `void`.

**Bedingungen:**

- `GameplaySettings == null`
- `_csharpState != null`

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `Math.Clamp`
- `PersistGameplaySettings`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int distance`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:230`.

`public void SetFindDistance(int distance)`

**Ergebnis:** `void`.

**Aufrufe:**

- `Math.Clamp`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void SetFindDistance(int distance) => State.FindDistance = Math.Clamp(distance, 0, 255);
```


<a id="helper-99c1232bc8992938"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGrabDelay`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int valueInt`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:234`.

`public void SetGrabDelay(int valueInt)`

**Ergebnis:** `void`.

**Aufrufe:**

- `Math.Clamp`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void SetGrabDelay(int valueInt) => State.GrabDelay = Math.Clamp(valueInt, 0, 60_000);
```


<a id="helper-95d64ec97c642bfc"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Terminate`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string subrutineName`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3132`.

`public void Terminate(string subrutineName)`

**Ergebnis:** `void`.

**Aufrufe:**

- `_manager.TerminateProcedures`
- `_cancellationToken.ThrowIfCancellationRequested`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int id`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1664`.

`public void UpdateObject(int id)`

**Ergebnis:** `void`.

**Bedingungen:**

- `_world.Mobiles.Get((uint)id) != null`
- `_world.Items.Get((uint)id) != null`

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Mobiles.Get`
- [`GameActions.RequestMobileStatus`](DE-Runtime-Helpers-2#helper-2c1203a400624258)
- `_world.Items.Get`
- [`GameActions.SingleClick`](DE-Runtime-Helpers-A#helper-a2baa8413e188c1e)

Interner Implementierungscode; kein eigenständiges Skript.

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
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.IsSelectedAutoloadExplicitlyUnloaded`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string path`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieSelectedAutoloadActions.cs:62`.

`internal bool IsSelectedAutoloadExplicitlyUnloaded(string path)`

**Ergebnis:** `bool`.

**Aufrufe:**

- `_selectedAutoloadUnloaded.Contains`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
internal bool IsSelectedAutoloadExplicitlyUnloaded(string path)

    { lock (_selectedAutoloadActionLock) return _selectedAutoloadUnloaded.Contains(path); }
```


<a id="helper-91def482a5f4b471"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.ReleaseObjectSelection`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Action<GameObjects.GameObject> callback`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3899`.

`internal void ReleaseObjectSelection(Action<GameObjects.GameObject> callback)`

**Ergebnis:** `void`.

**Aufrufe:**

- `EnqueueMainThreadAction`
- `_world.TargetManager.ReleaseCallbackTarget`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
internal void ReleaseObjectSelection(Action<GameObjects.GameObject> callback)

            => EnqueueMainThreadAction(() => _world.TargetManager.ReleaseCallbackTarget(callback));
```


<a id="helper-9dcbd194ab52a677"></a>
## `ClassicUO.Game.UI.Gumps.Gump.ChangePage`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int pageIndex`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/Gump.cs:248`.

`public override void ChangePage(int pageIndex)`

**Ergebnis:** `void`.

**Aufrufe:**

—

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public override void ChangePage(int pageIndex)
        {
            // For a gump, Page is the page that is drawing.
            ActivePage = pageIndex;
        }
```


<a id="helper-907c20bf4f49e480"></a>
## `ClassicUO.Game.World.GetOrCreateItem`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `uint serial`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/World.cs:675`.

`public Item GetOrCreateItem(uint serial)`

**Ergebnis:** `Item`.

**Bedingungen:**

- `item != null && item.IsDestroyed`
- `item == null`

**Aufrufe:**

- `Items.Get`
- `Items.Remove`
- [`Item.Create`](DE-Runtime-Helpers-D#helper-dcef976fcc085178)
- `Items.Add`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `HashSet<int> result, InjectionValue value, ref bool invalid, ref bool unrestricted`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5386`.

`private static void AddMaskValue(HashSet<int> result, InjectionValue value, ref bool invalid, ref bool unrestricted)`

**Ergebnis:** `void`.

**Bedingungen:**

- `value.Kind == InjectionValueKind.Array`
- `value.Kind == InjectionValueKind.String`
- `string.IsNullOrWhiteSpace(text)`
- `token.Equals("any", StringComparison.OrdinalIgnoreCase) || token == "-1"`

**Aufrufe:**

- `string.IsNullOrWhiteSpace`
- `text.Split`
- `rawToken.Trim`
- `token.Equals`
- [`NumberConversions.TryStr2Int`](DE-Runtime-Helpers-F#helper-f7c6a60c5d22cc91)
- `result.Add`
- [`NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](DE-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string name, int id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4016`.

`public void AddObject(string name, int id)`

**Ergebnis:** `void`.

**Aufrufe:**

- `objects.Set`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void AddObject(string name, int id)

            => objects.Set(name, id);
```


<a id="helper-92d9eb895bcff1af"></a>
## `InjectionScript.Runtime.InjectionApiUO.Attack`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4141`.

`public void Attack(int id)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`bridge.Attack`](DE-Runtime-Helpers-5#helper-518f157dcd908488)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Attack(int id) => bridge.Attack(id);
```


<a id="helper-91dd49cbf390ebea"></a>
## `InjectionScript.Runtime.InjectionApiUO.BuildWorldCell`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int x, int y, int map, bool includeObjects`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6550`.

`private InjectionValue BuildWorldCell(int x, int y, int map, bool includeObjects)`

**Ergebnis:** `InjectionValue`.

**Bedingungen:**

- `map != bridge.WorldNumber`
- `land.Length >= 2`
- `includeObjects`
- `bridge.GetX(serial) == x && bridge.GetY(serial) == y`

**Aufrufe:**

- `Array.Empty<InjectionValue>`
- [`bridge.GetLandscapeTile`](DE-Runtime-Helpers-C#helper-cf7e778e683274b1)
- `Array.Empty<int>`
- `result.Add`
- [`BuildWorldTileRecord`](DE-Runtime-Helpers-3#helper-326cd9f5f9963fb3)
- [`bridge.GetStaticTiles`](DE-Runtime-Helpers-D#helper-dd71c8c75041b3cd)
- [`bridge.GetWorldItems`](DE-Runtime-Helpers-2#helper-23d42981a758d0ff)
- [`bridge.GetX`](DE-Runtime-Helpers-0#helper-0bb775bdf7647217)
- [`bridge.GetY`](DE-Runtime-Helpers-F#helper-fdb81d8563a74fac)
- [`bridge.GetGraphics`](DE-Runtime-Helpers-2#helper-25bd7917ecaf6417)
- [`bridge.GetZ`](DE-Runtime-Helpers-2#helper-281c6b26a9278cf2)
- [`bridge.GetColor`](DE-Runtime-Helpers-1#helper-1ed7aa08d9d714bb)
- `result.ToArray`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue[] values`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4594`.

`private int CompactGrab(InjectionValue[] values)`

**Ergebnis:** `int`.

**Bedingungen:**

- `values == null || values.Length == 0`
- `values.Length > 4`
- `id == 0`
- `values.Length >= 3`

**Aufrufe:**

- [`Grab`](DE-Runtime-Helpers-1#helper-1f5633265a73bcf9) ([2](DE-Runtime-Helpers-2#helper-2a5f4d88b41ec552) · [3](DE-Runtime-Helpers-5#helper-567496b6d9607570) · [4](DE-Runtime-Helpers-7#helper-788f5e1f7de35554) · [5](DE-Runtime-Helpers-7#helper-747b55d2b75aa6dd) · [6](DE-Runtime-Helpers-9#helper-9de25da214ad407a) · [7](DE-Runtime-Helpers-C#helper-cb7addcb2c79b773))
- [`NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](DE-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](DE-Runtime-Helpers-9#helper-93966f714d89546d))
- [`CompactMoveItem`](DE-Runtime-Helpers-5#helper-5dc3c3d9f535fb63)
- [`ConvertMoveDestination`](DE-Runtime-Helpers-6#helper-6ce6cdfa7c2b072f)
- [`bridge.GetX`](DE-Runtime-Helpers-0#helper-0bb775bdf7647217)
- [`bridge.GetY`](DE-Runtime-Helpers-F#helper-fdb81d8563a74fac)
- [`bridge.GetZ`](DE-Runtime-Helpers-2#helper-281c6b26a9278cf2)

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5647`.

`public void DeleteJournal()`

**Ergebnis:** `void`.

**Aufrufe:**

- [`bridge.DeleteJournal`](DE-Runtime-Helpers-0#helper-000a66f823614c20) ([2](DE-Runtime-Helpers-F#helper-fda6a446931d9cc3))
- [`SelectJournalEntry`](DE-Runtime-Helpers-F#helper-f235666fb4823fd4)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void DeleteJournal()

        {

            bridge.DeleteJournal();

            SelectJournalEntry(null);

        }
```


<a id="helper-9d5e9b97e85974f0"></a>
## `InjectionScript.Runtime.InjectionApiUO.Equip`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string layer, int id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5991`.

`public int Equip(string layer, int id)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`bridge.Equip`](DE-Runtime-Helpers-8#helper-8fc98d218995ad68)
- [`ConvertLayer`](DE-Runtime-Helpers-6#helper-690790caec713dac) ([2](DE-Runtime-Helpers-F#helper-f2f5e82fcd56a770))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Equip(string layer, int id) => bridge.Equip(ConvertLayer(layer), id);
```


<a id="helper-94fcaa9dd57afb0a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1792`.

**Ergebnis:** `InjectionValue.Zero`; `new InjectionValue(id)`.

**Bedingungen:** `!TryMapFigureArg(0, out int[] figure, out string figureText)`; `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText) == 0`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`](DE-Runtime-Helpers-3#helper-35cf24539e81de11): `TryMapFigureArg(0, out int[] figure, out string figureText)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`](DE-Runtime-Helpers-7#helper-75867d3798246055): `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::SerializeMapFigure`](DE-Runtime-Helpers-8#helper-82885928c6e118ce): `SerializeMapFigure(figure, figureText)`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1360`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](DE-Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), Arg(1), Arg(2), 0, string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "autobuy":

                    bridge.SetAutoBuyRule(Arg(0), Arg(1), Arg(2), 0, string.Empty); return InjectionValue.Unit;
```

<a id="helper-90ee0776a55f40f1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1686`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientWindow`](DE-Runtime-Helpers-6#helper-6b064fd7a70d83c1): `bridge.CloseClientWindow(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "closeclientuiwindow": bridge.CloseClientWindow(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<a id="helper-960c8b7162dd468f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1434`.

**Ergebnis:** `new InjectionValue(state.DropCheckCoord)`.

**Bedingungen:** `arguments.Length > 0`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "dropcheckcoord":

                    if (arguments.Length > 0) state.DropCheckCoord = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.DropCheckCoord);
```

<a id="helper-95f80075846420fe"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1511`.

**Ergebnis:** `new InjectionValue(bridge.GetClilocById(Arg(0), StringArrayArg(1)))`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetClilocById`](DE-Runtime-Helpers-D#helper-d453afc01b0c4f48): `bridge.GetClilocById(Arg(0), StringArrayArg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::StringArrayArg`](DE-Runtime-Helpers-F#helper-f89f9eff6553a20c): `StringArrayArg(1)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getclilocbyid":

                    return new InjectionValue(bridge.GetClilocById(Arg(0), StringArrayArg(1)));
```

<a id="helper-98563d7c34c76b81"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1683`.

**Ergebnis:** `GumpLinesResult(bridge.GetGumpFullLines(Arg(0)))`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`](DE-Runtime-Helpers-0#helper-0ffacfc2b4f045e4): `GumpLinesResult(bridge.GetGumpFullLines(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpFullLines`](DE-Runtime-Helpers-B#helper-b325a22fb70e6175): `bridge.GetGumpFullLines(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getgumpfulllines": return GumpLinesResult(bridge.GetGumpFullLines(Arg(0)));
```

<a id="helper-928dbd5956640094"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1679`.

**Ergebnis:** `new InjectionValue(bridge.GetGumpId(Arg(0)))`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpId`](DE-Runtime-Helpers-F#helper-f0d69cebbaf39a63): `bridge.GetGumpId(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getgumpid": return new InjectionValue(bridge.GetGumpId(Arg(0)));
```

<a id="helper-91dd5170c7dc3a97"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1648`.

**Ergebnis:** `new InjectionValue(bridge.GetName(Arg(0, bridge.Self)))`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](DE-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getname":

                case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

<a id="helper-9499adacc04b2f7f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1602`.

**Ergebnis:** `new InjectionValue(bridge.GetScriptState(Arg(0)))`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptState`](DE-Runtime-Helpers-A#helper-ad680e5140d33730): `bridge.GetScriptState(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getscriptstate": return new InjectionValue(bridge.GetScriptState(Arg(0)));
```

<a id="helper-9de90986fa11e19a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1598`.

**Ergebnis:** `new InjectionValue(bridge.GetScriptsCount())`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptsCount`](DE-Runtime-Helpers-D#helper-d51576b6e7175e89): `bridge.GetScriptsCount()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getscriptscount": return new InjectionValue(bridge.GetScriptsCount());
```

<a id="helper-94b3a30973f11448"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1423`.

**Ergebnis:** `new InjectionValue(state.WalkMountTimer)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getwalkmounttimer": return new InjectionValue(state.WalkMountTimer);
```

<a id="helper-9a336a317d3ff622"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1734`.

**Ergebnis:** `new InjectionValue(arguments.Length > 0 ? bridge.IsWarMode(Arg(0)) : WarMode())`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsWarMode`](DE-Runtime-Helpers-8#helper-873267b0dfd86703): `bridge.IsWarMode(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.WarMode`](DE-Runtime-Helpers-2#helper-2663962ee080d5f2): `WarMode()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "iswarmode": return new InjectionValue(arguments.Length > 0 ? bridge.IsWarMode(Arg(0)) : WarMode());
```

<a id="helper-91ca3b3a37424af8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1441`.

**Ergebnis:** `new InjectionValue(bridge.GetYellowBar(Arg(0, bridge.Self)))`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetYellowBar`](DE-Runtime-Helpers-4#helper-4df1b57a54e32332): `bridge.GetYellowBar(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "isyellowhits": return new InjectionValue(bridge.GetYellowBar(Arg(0, bridge.Self)));
```

<a id="helper-9262b63927d260f2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2123`.

**Ergebnis:** `new InjectionValue(GetJournalText(0))`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.GetJournalText`](DE-Runtime-Helpers-0#helper-06acf6150c9a526d): `GetJournalText(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "lastjournalmessage": return new InjectionValue(GetJournalText(0));
```

<a id="helper-943919f6cf2f615d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1370`.

**Ergebnis:** `new InjectionValue(bridge.LastTarget)`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](DE-Runtime-Helpers-6#helper-66c382322d6c1cea): [`bridge.LastTarget`](DE-Runtime-Helpers-6#helper-66c382322d6c1cea).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "lasttarget": return new InjectionValue(bridge.LastTarget);
```

<a id="helper-96546328b6a7f779"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2135`.

**Ergebnis:** `new InjectionValue(selectedJournalEntry?.TextType ?? 0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "linetype": return new InjectionValue(selectedJournalEntry?.TextType ?? 0);
```

<a id="helper-9bb9af5afb96e1a3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1386`.

**Ergebnis:** `new InjectionValue((bridge as IProxyMetadataBridge)?.ProxyPort ?? 0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "proxyport": return new InjectionValue((bridge as IProxyMetadataBridge)?.ProxyPort ?? 0);
```

<a id="helper-9c3305da89b5f235"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1414`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](DE-Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 100)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](DE-Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "setrunmounttimer":

                    state.RunMountTimer = ClampMoveTimer(Arg(0), 100);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<a id="helper-9a2b91d921b5e9eb"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1603`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetScriptName`](DE-Runtime-Helpers-1#helper-1c5a38d2cc7b62ef): `bridge.SetScriptName(Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "setscriptname": bridge.SetScriptName(Arg(0), Text(1)); return InjectionValue.Unit;
```

<a id="helper-9a257937f8dcf08e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1659`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSkillLockState`](DE-Runtime-Helpers-E#helper-ed1b5b511a5836cd): `bridge.SetSkillLockState(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "setskilllockstate":

                case "skilllockstate": bridge.SetSkillLockState(Text(0), Arg(1)); return InjectionValue.Unit;
```

<a id="helper-9ecd8c4659ef2bff"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1634`.

**Ergebnis:** `new InjectionValue(bridge.ShardName)`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](DE-Runtime-Helpers-5#helper-5684d2f5dc1b72c2): [`bridge.ShardName`](DE-Runtime-Helpers-5#helper-5684d2f5dc1b72c2).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "shardname":

                case "profileshardname": return new InjectionValue(bridge.ShardName);
```

<a id="helper-95a87c2c1cd4184f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1568`.

**Ergebnis:** `new InjectionValue(bridge.Strength)`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](DE-Runtime-Helpers-1#helper-126cfe9679ef7bc9): [`bridge.Strength`](DE-Runtime-Helpers-1#helper-126cfe9679ef7bc9).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "str": return new InjectionValue(bridge.Strength);
```

<a id="helper-911c15a87399e5ef"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2136`.

**Ergebnis:** `WaitJournalLine(arguments, false)`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitJournalLine`](DE-Runtime-Helpers-A#helper-ac3cd057f080e6dd): `WaitJournalLine(arguments, false)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "waitjournalline": return WaitJournalLine(arguments, false);
```

<a id="helper-9e8aa075762c2ad0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1585`.

**Ergebnis:** `new InjectionValue(bridge.WorldNumber)`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](DE-Runtime-Helpers-4#helper-420b99a36e4f00e2): [`bridge.WorldNumber`](DE-Runtime-Helpers-4#helper-420b99a36e4f00e2).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "worldnum": return new InjectionValue(bridge.WorldNumber);
```

<a id="helper-95999ac8bffaeeb1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1921`.

**Ergebnis:** `new InjectionValue(state.MoveBetweenTwoCorners)`.

**Bedingungen:** `arguments.Length > 0`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "movebetweentwocorners":

                    if (arguments.Length > 0) state.MoveBetweenTwoCorners = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.MoveBetweenTwoCorners);
```

<a id="helper-9e5cc5730719b100"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1406`.

**Ergebnis:** `new InjectionValue(state.MoveCheckStamina)`.

**Bedingungen:** `arguments.Length > 0`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "movecheckstamina": if (arguments.Length > 0) state.MoveCheckStamina = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveCheckStamina);
```

<a id="helper-9c7bfc3f94bf2071"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1408`.

**Ergebnis:** `new InjectionValue(state.MoveHeuristicMultiplier)`.

**Bedingungen:** `arguments.Length > 0`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "moveheuristicmult": if (arguments.Length > 0) state.MoveHeuristicMultiplier = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveHeuristicMultiplier);
```

<a id="helper-90d06d1767bfe638"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3025`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`](DE-Runtime-Helpers-5#helper-54e26b70a29761a4): `bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "cancelgump": bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1); break;
```

<a id="helper-9925f5907d19db9c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3015`.

**Aufrufe:**
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](DE-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null, arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](DE-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "deleteignorelist":

                    state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null,

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null);

                    break;
```

<a id="helper-9209528cf2afebe5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3038`.

**Ergebnis:** `new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ())))`; `InjectionValue.False`.

**Bedingungen:** `arguments.Length > 0`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](DE-Runtime-Helpers-C#helper-c6ff602978ef5c0f): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ()))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](DE-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](DE-Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](DE-Runtime-Helpers-7#helper-7c2c437d03dd3523): `GetZ()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "drophere":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ())));

                    return InjectionValue.False;
```

<a id="helper-97e5d5bf7186fd53"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3107`.

**Bedingungen:** `mobile != 0`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`](DE-Runtime-Helpers-D#helper-df514fc24611d9e9): `bridge.GetMobiles()`.
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](DE-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(arguments.Length > 0 ? Text(0) : "findman", mobile)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](DE-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3122`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mount`](DE-Runtime-Helpers-C#helper-c158e4d8b9491df4): `bridge.Mount(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](DE-Runtime-Helpers-6#helper-66c382322d6c1cea): [`bridge.LastTarget`](DE-Runtime-Helpers-6#helper-66c382322d6c1cea).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "mount": bridge.Mount(Arg(0, bridge.LastTarget)); break;
```

<a id="helper-9d04d05271e2912b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3209`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](DE-Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(state.FontColor, Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](DE-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "uoamessage": bridge.Print(state.FontColor, Text(0)); break;
```

<a id="helper-9b01f9bd1963d6a2"></a>
## `InjectionScript.Runtime.InjectionApiUO.Exists`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3955`.

`public int Exists(string id)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`Exists`](DE-Runtime-Helpers-6#helper-6fc26f41fe0801c4) ([2](DE-Runtime-Helpers-9#helper-9b01f9bd1963d6a2))
- [`GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](DE-Runtime-Helpers-9#helper-93966f714d89546d))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Exists(string id) => Exists(GetObject(id));
```


<a id="helper-99b9fb0ed2baaaca"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindFilteredTargetSerial`

Prüft die folgenden Bedingungen und liefert das gezeigte Ergebnis.

**Parameter:** `typeValue`, `color`, `distance`, `notorietyValue`, `nearest`, `maxZ`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4347`.

`private int FindFilteredTargetSerial(InjectionValue typeValue, int color, int distance,

            InjectionValue notorietyValue, bool nearest, int maxZ)`

**Ergebnis:** `int`.

**Ergebnis:** `candidates.FirstOrDefault()`.

**Aufrufe:** [`bridge.GetIgnoreList`](DE-Runtime-Helpers-F#helper-f63415c959555d7e), `state.IgnoreTypeLists.FilterFor`, [`ParseTypeMask`](DE-Runtime-Helpers-F#helper-fa5b876104294249), [`ParseIntMask`](DE-Runtime-Helpers-9#helper-9eabe297db8b5e65), [`bridge.GetZ`](DE-Runtime-Helpers-2#helper-281c6b26a9278cf2), [`bridge.GetFindDistance`](DE-Runtime-Helpers-1#helper-1ba1e391c6a41b97), `Math.Max`, [`bridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276).

**Bedingungen:** `notorieties.Count > 0`; `nearest`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`](DE-Runtime-Helpers-F#helper-f63415c959555d7e): `bridge.GetIgnoreList()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.FilterFor`](DE-Runtime-Helpers-D#helper-dab7f422de5f5bc2): `state.IgnoreTypeLists.FilterFor(state.SelectedIgnoreList)`.
- [`InjectionScript.Runtime.InjectionApiUO.ParseTypeMask`](DE-Runtime-Helpers-F#helper-fa5b876104294249): `ParseTypeMask(typeValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.ParseIntMask`](DE-Runtime-Helpers-9#helper-9eabe297db8b5e65): `ParseIntMask(notorietyValue)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](DE-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](DE-Runtime-Helpers-1#helper-1ba1e391c6a41b97): `bridge.GetFindDistance()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`](DE-Runtime-Helpers-D#helper-df514fc24611d9e9): `bridge.GetMobiles()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](DE-Runtime-Helpers-2#helper-23d42981a758d0ff): `bridge.GetWorldItems()`.
- [`InjectionScript.Runtime.InjectionApiUO.MatchesIgnoredType`](DE-Runtime-Helpers-5#helper-54cfac5d381f68bc): `MatchesIgnoredType(id, ignoredTypes)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](DE-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](DE-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](DE-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](DE-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](DE-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541).

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int abilityId`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6146`.

`public string GetAbilityName(int abilityId)`

**Ergebnis:** `string`.

**Aufrufe:**

- [`bridge.GetAbilityName`](DE-Runtime-Helpers-B#helper-b4d930f8bd468b22)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetAbilityName(int abilityId) => bridge.GetAbilityName(abilityId);
```


<a id="helper-9cc85319d5610697"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetEquips`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int[] supportedLayers`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5941`.

`private IEnumerable<Equip> GetEquips(int[] supportedLayers)`

**Ergebnis:** `IEnumerable<Equip>`.

**Bedingungen:**

- `id != 0`

**Aufrufe:**

- [`bridge.ObjAtLayer`](DE-Runtime-Helpers-D#helper-dc85d6b7f60a5bbd)

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int gumpId, string identifier, int key`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3461`.

`public InjectionValue GetGump(int gumpId, string identifier, int key)`

**Ergebnis:** `InjectionValue`.

**Aufrufe:**

- [`ConvertGumpValue`](DE-Runtime-Helpers-B#helper-b45c2c620d345f06)
- [`bridge.GetGumpValue`](DE-Runtime-Helpers-1#helper-194482a749b7eca4)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetGump(int gumpId, string identifier, int key)

            => ConvertGumpValue(identifier, bridge.GetGumpValue(gumpId, identifier, key));
```


<a id="helper-9edd066e9d76d807"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetHP`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3809`.

`public int GetHP(int id)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`bridge.GetHP`](DE-Runtime-Helpers-7#helper-7b13f416bc6d88d7)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetHP(int id) => bridge.GetHP(id);
```


<a id="helper-99c559e6b5698989"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetJournalStartAge`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue value`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2687`.

`private int GetJournalStartAge(InjectionValue value)`

**Ergebnis:** `int`.

**Bedingungen:**

- `value.Kind == InjectionValueKind.Decimal && raw > 20_000d && raw < 100_000d`

**Aufrufe:**

- [`NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](DE-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- `DateTime.FromOADate`
- [`JournalTimestampToAge`](DE-Runtime-Helpers-E#helper-ef32ac7f2a10870a)
- [`CurrentJournalTime`](DE-Runtime-Helpers-8#helper-8d396f97bf6e0f77)

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3813`.

`public int GetMaxHP(int id)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`bridge.GetMaxHP`](DE-Runtime-Helpers-D#helper-d074ec26f30ffa73)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetMaxHP(int id) => bridge.GetMaxHP(id);
```


<a id="helper-9170ed8d05c0fee2"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetName`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3826`.

`public string GetName()`

**Ergebnis:** `string`.

**Aufrufe:**

- [`GetName`](DE-Runtime-Helpers-9#helper-9170ed8d05c0fee2) ([2](DE-Runtime-Helpers-B#helper-b0effe3373382b8d) · [3](DE-Runtime-Helpers-C#helper-c7c70e739cf45b1d))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetName() => GetName("self");
```


<a id="helper-93966f714d89546d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetObject`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue name`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4044`.

`private int GetObject(InjectionValue name)`

**Ergebnis:** `int`.

**Bedingungen:**

- `TryGetObject(name, out int id)`

**Aufrufe:**

- [`TryGetObject`](DE-Runtime-Helpers-D#helper-d0dfc6c856a680b7) ([2](DE-Runtime-Helpers-F#helper-f5c47458d1e7c6ae))

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue group, InjectionValue tileId`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6519`.

`public int GetTileHeight(InjectionValue group, InjectionValue tileId)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](DE-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`bridge.GetTileDataProperties`](DE-Runtime-Helpers-D#helper-dd27d1460f41acd4)
- `Array.Empty<int>`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue x, InjectionValue y, InjectionValue map`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6437`.

`public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y, InjectionValue map)`

**Ergebnis:** `InjectionValue`.

**Aufrufe:**

- [`BuildWorldCell`](DE-Runtime-Helpers-9#helper-91dd49cbf390ebea)
- [`NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](DE-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y, InjectionValue map)

            => BuildWorldCell(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), true);
```


<a id="helper-9de25da214ad407a"></a>
## `InjectionScript.Runtime.InjectionApiUO.Grab`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int amount, int id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4588`.

`public int Grab(int amount, int id)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`CompactGrab`](DE-Runtime-Helpers-9#helper-9a437a5b5760ecd5)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Grab(int amount, int id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```


<a id="helper-96d2eb31215f3f66"></a>
## `InjectionScript.Runtime.InjectionApiUO.InfoGumps`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3431`.

`public string InfoGumps()`

**Ergebnis:** `string`.

**Aufrufe:**

- `bridge.GetGumpListInspectorText`
- [`bridge.ShowGumpListInspector`](DE-Runtime-Helpers-5#helper-563d21afbbedb0dc)

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3858`.

`public int IsNpc(string id)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`IsNpc`](DE-Runtime-Helpers-1#helper-1c54dea33128cbd9) ([2](DE-Runtime-Helpers-9#helper-98435102d41d37e9) · [3](DE-Runtime-Helpers-C#helper-cced734cec54aba1))
- [`GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](DE-Runtime-Helpers-9#helper-93966f714d89546d))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int IsNpc(string id) => IsNpc(GetObject(id));
```


<a id="helper-9b373f1db195c12b"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsTargeting`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4523`.

`public int IsTargeting()`

**Ergebnis:** `int`.

**Aufrufe:**

- [`bridge.IsTargeting`](DE-Runtime-Helpers-A#helper-a46e9004df627c9d)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int IsTargeting() => bridge.IsTargeting();
```


<a id="helper-9d362ea67928a55f"></a>
## `InjectionScript.Runtime.InjectionApiUO.NormalizeLastTile`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int[] values`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4553`.

`private static int[] NormalizeLastTile(int[] values)`

**Ergebnis:** `int[]`.

**Bedingungen:**

- `values != null && values.Length >= 4`
- `values != null`

**Aufrufe:**

- `Array.Copy`
- `Math.Min`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string name`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6297`.

`private static string NormalizeLegacyEventName(string name)`

**Ergebnis:** `string`.

**Bedingungen:**

- `value.StartsWith("ev", StringComparison.OrdinalIgnoreCase) && value.Length > 2`

**Aufrufe:**

- `(name ?? string.Empty).Trim`
- `value.StartsWith`
- `value.Substring`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue value`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5368`.

`private static HashSet<int> ParseIntMask(InjectionValue value)`

**Ergebnis:** `HashSet<int>`.

**Bedingungen:**

- `value.Kind == InjectionValueKind.Array`
- `result.Count == 0 && invalid && !unrestricted`

**Aufrufe:**

- [`AddMaskValue`](DE-Runtime-Helpers-9#helper-9c013177962aa44f)
- `result.Add`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int mobile`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:126`.

`private HashSet<int> ReadWornTypes(int mobile)`

**Ergebnis:** `HashSet<int>`.

**Bedingungen:**

- `bridge is IApiEquipmentSnapshotBridge snapshot`
- `layer >= 1 && layer <= 24 && layer != 21`

**Aufrufe:**

- `snapshot.GetWornTypes`
- `Array.Empty<int>`
- [`bridge.GetEquipment`](DE-Runtime-Helpers-9#helper-9b12cbe8922ba590)
- [`bridge.GetLayer`](DE-Runtime-Helpers-A#helper-a622243a4c42b56c)
- `worn.Add`
- [`bridge.GetGraphics`](DE-Runtime-Helpers-2#helper-25bd7917ecaf6417)

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue textValue, InjectionValue startValue`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3522`.

`public int ScanInt(InjectionValue textValue, InjectionValue startValue)`

**Ergebnis:** `int`.

**Aufrufe:**

- `textValue.ToString`
- `Math.Max`
- `Math.Min`
- [`NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](DE-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- `Regex.Match`
- `text.Substring`
- [`NumberConversions.TryStr2Int`](DE-Runtime-Helpers-F#helper-f7c6a60c5d22cc91)

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int triggerId`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3443`.

`public int SendGumpSelect(int triggerId)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`bridge.SendGumpSelect`](DE-Runtime-Helpers-1#helper-1e8f154c5b817182) ([2](DE-Runtime-Helpers-7#helper-7f6262f238ee69ed) · [3](DE-Runtime-Helpers-8#helper-8489c61cbb8d66e4) · [4](DE-Runtime-Helpers-9#helper-9cd4f4dd5e0d5de4))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(int triggerId) => bridge.SendGumpSelect(triggerId);
```


<a id="helper-966a1e1442ff8159"></a>
## `InjectionScript.Runtime.InjectionApiUO.SerializeRecordedLegacyAction`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string name, InjectionValue[] arguments`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2854`.

`private static string SerializeRecordedLegacyAction(string name, InjectionValue[] arguments)`

**Ergebnis:** `string`.

**Aufrufe:**

- `new[] { RecordedLegacyActionPrefix, EncodeRecordingText(name) }

                .Concat`
- `EncodeRecordingText`
- `(arguments ?? Array.Empty<InjectionValue>()).Select`
- `Array.Empty<InjectionValue>`
- `string.Join`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4565`.

`public void SetReceivingContainer(string id)`

**Ergebnis:** `void`.

**Bedingungen:**

- `name.Equals("my", StringComparison.OrdinalIgnoreCase)

                || name.Equals("backpack", StringComparison.OrdinalIgnoreCase)`

**Aufrufe:**

- `(id ?? string.Empty).Trim`
- `name.Equals`
- [`SetReceivingContainer`](DE-Runtime-Helpers-3#helper-3d8a5f52e74cacb2) ([2](DE-Runtime-Helpers-8#helper-89796c5f99edc758) · [3](DE-Runtime-Helpers-9#helper-9e425a6d23b4daea))
- [`GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](DE-Runtime-Helpers-9#helper-93966f714d89546d))

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string subrutineName`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6167`.

`public int SubExists(string subrutineName)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`bridge.SubExists`](DE-Runtime-Helpers-2#helper-2b08de49206f3314)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int SubExists(string subrutineName) => bridge.SubExists(subrutineName) ? 1 : 0;
```


<a id="helper-943f68a281f99c3d"></a>
## `InjectionScript.Runtime.InjectionApiUO.TextClose`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5572`.

`public void TextClose()`

**Ergebnis:** `void`.

**Aufrufe:**

- [`bridge.TextClose`](DE-Runtime-Helpers-C#helper-ca59d5df4fb0f279)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void TextClose() => bridge.TextClose();
```


<a id="helper-957d579448ef70b2"></a>
## `InjectionScript.Runtime.InjectionApiUO.TicksAnim`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3605`.

`public int TicksAnim()`

**Ergebnis:** `int`.

**Aufrufe:**

—

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int TicksAnim() => ticksAnim;
```


<a id="helper-90cb4c05306cf655"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseObject`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4135`.

`public void UseObject(int id)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`bridge.UseObject`](DE-Runtime-Helpers-7#helper-712e0fa86f80746d)
- [`Timer`](DE-Runtime-Helpers-D#helper-da88028ce0608a94)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void UseObject(int id)

        {

            bridge.UseObject(id);

            ticksUse = Timer();

        }
```


<a id="helper-9343a34c9dfd2c69"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetLast`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4398`.

`public void WaitTargetLast()`

**Ergebnis:** `void`.

**Aufrufe:**

- [`WaitTargetObject`](DE-Runtime-Helpers-0#helper-07761552562c6d2e) ([2](DE-Runtime-Helpers-2#helper-2ffb92e92dd69aeb) · [3](DE-Runtime-Helpers-7#helper-781ec0078ea6e9dd) · [4](DE-Runtime-Helpers-B#helper-bc82b8d5576134d1))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetLast() => WaitTargetObject("lasttarget");
```


<a id="helper-99e1fb1ecc35c432"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFrozen]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1142`.

`serial`

**Ergebnis:** `serial`.

**Ergebnis:** `bridge.GetLocked(serial)`.

**Aufrufe:** [`bridge.GetLocked`](DE-Runtime-Helpers-7#helper-7a1aaaf8940159a3).

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](DE-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

<a id="helper-99588d78f0b610ed"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMana]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1026`.

**Ergebnis:** `bridge.Mana`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`](DE-Runtime-Helpers-3#helper-3233fd8bd13bf59f): [`bridge.Mana`](DE-Runtime-Helpers-3#helper-3233fd8bd13bf59f).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.Mana
```

<a id="helper-9df7e57821925d77"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetSex]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1130`.

**Ergebnis:** `bridge.Sex`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Sex`](DE-Runtime-Helpers-1#helper-1d76d6b205b0b213): [`bridge.Sex`](DE-Runtime-Helpers-1#helper-1d76d6b205b0b213).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.Sex
```

<a id="helper-96941adfa07041f7"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsDead]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1058`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
IsDeadState
```

<a id="helper-9e236093848d6ce5"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [PhysicalResist]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1042`.

**Ergebnis:** `bridge.Armor`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](DE-Runtime-Helpers-0#helper-0594a655f2413d4d): [`bridge.Armor`](DE-Runtime-Helpers-0#helper-0594a655f2413d4d).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

<a id="helper-90f7fbb76b6d9fa1"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [ResistFire]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1122`.

**Ergebnis:** `bridge.FireResistance`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](DE-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): [`bridge.FireResistance`](DE-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.FireResistance
```

<a id="helper-9888fd1f6e282d98"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [ResistPoison]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1124`.

**Ergebnis:** `bridge.PoisonResistance`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](DE-Runtime-Helpers-C#helper-c53f0f7e6b12691c): [`bridge.PoisonResistance`](DE-Runtime-Helpers-C#helper-c53f0f7e6b12691c).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.PoisonResistance
```

<a id="helper-9e27344c28b77f5b"></a>
## `InjectionScript.Runtime.Metadata.Add`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `NativeSubrutineDefinition definition`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/Metadata.cs:16`.

`public void Add(NativeSubrutineDefinition definition)`

**Ergebnis:** `void`.

**Aufrufe:**

- `nativeSubrutines.Add`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Add(NativeSubrutineDefinition definition) => nativeSubrutines.Add(definition);
```


<a id="helper-92036741a6b85707"></a>
## `InjectionScript.Runtime.Metadata.AddIntrinsicVariable`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `NativeSubrutineDefinition definition`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/Metadata.cs:19`.

`public void AddIntrinsicVariable(NativeSubrutineDefinition definition)`

**Ergebnis:** `void`.

**Aufrufe:**

- `intrinsicVariables.Add`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void AddIntrinsicVariable(NativeSubrutineDefinition definition) => intrinsicVariables.Add(definition.Name,definition);
```


<a id="helper-9b3e2faa64b683f5"></a>
## `InjectionScript.Runtime.NumberConversions.ToInt`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string str`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs:12`.

`public static int ToInt(string str)`

**Ergebnis:** `int`.

**Bedingungen:**

- `TryStr2Int(str, out int value)`

**Aufrufe:**

- [`TryStr2Int`](DE-Runtime-Helpers-F#helper-f7c6a60c5d22cc91)

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string name, double value`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:44`.

`public void SetGlobal(string name, double value)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`SetGlobal`](DE-Runtime-Helpers-8#helper-8e4e8203568b126e) ([2](DE-Runtime-Helpers-9#helper-98cdec48a161e9fc) · [3](DE-Runtime-Helpers-E#helper-e96b85587a5d39f9))
- `value.ToString`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void SetGlobal(string name, double value) => SetGlobal(name, value.ToString(CultureInfo.InvariantCulture));
```


<a id="helper-9b0f3f76b8b75029"></a>
## `ClassicUO.Game.Managers.NativeMountController.IsCarriedBy`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `World world, Item item, uint player`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/NativeMountController.cs:85`.

`private static bool IsCarriedBy(World world, Item item, uint player)`

**Ergebnis:** `bool`.

**Bedingungen:**

- `item.Container == player`

**Aufrufe:**

- `world.Items.Get`

Interner Implementierungscode; kein eigenständiges Skript.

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
