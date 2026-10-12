[uk](Runtime-Helpers-9) · [ru](RU-Runtime-Helpers-9) · [en](EN-Runtime-Helpers-9) · [de](DE-Runtime-Helpers-9) · [fr](FR-Runtime-Helpers-9) · [it](IT-Runtime-Helpers-9) · [es](ES-Runtime-Helpers-9) · [zh-tw](ZH-TW-Runtime-Helpers-9) · [ja](JA-Runtime-Helpers-9) · [ko](KO-Runtime-Helpers-9)

# Допоміжні функції 9

Внутрішній код реалізації, не самостійний скрипт.

<a id="helper-9b4351c0ffc4b828"></a>
## `ClassicUO.CSharp.CSharpCallbacks.TryInvoke`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:422`.

**Результат:** `true`.

**Виклики:**
- [`ClassicUO.CSharp.CSharpCallbacks.SetStateEvent`](Runtime-Helpers-2#helper-2ae3bca7309bde4e): `SetStateEvent(arguments)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "SetEvent": SetStateEvent(arguments); return true;
```

<a id="helper-9c101b0f584344bd"></a>
## `ClassicUO.CSharp.CSharpScriptGlobals.WaitAsync`

Виконує показані виклики та оновлення стану.

**Параметри:** `milliseconds`

**Джерело:** `Project_Full/src/ClassicUO.CSharp/CSharpScriptGlobals.cs:200`.

`public async Task WaitAsync(int milliseconds)`

**Результат:** `Task`.

**Виклики:** `ArgumentOutOfRangeException.ThrowIfNegative`, `Checkpoint`, `Math.Min`, `Task.Delay(slice, Cancellation).ConfigureAwait`, `Task.Delay`.

**Виклики:**
- [`ClassicUO.CSharp.CSharpScriptGlobals.Checkpoint`](Runtime-Helpers-C#helper-c49046fb0849f0a1): `Checkpoint()`.

Внутрішній код реалізації, не самостійний скрипт.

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

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Configuration/ProfileManager.cs:370`.

`public static Profile NewFromDefault()`

**Результат:** `Profile`.

**Результат:** `new Profile()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public static Profile NewFromDefault() => new Profile();
```

<a id="helper-9be8ea55ee371758"></a>
## `ClassicUO.Configuration.ProfileManager.SaveCurrentProfile`

Виконує показані виклики та оновлення стану.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Configuration/ProfileManager.cs:361`.

`internal static void SaveCurrentProfile()`

**Результат:** `void`.

**Виклики:** `string.IsNullOrEmpty`, `Save`.

**Умови:** `CurrentProfile != null && !string.IsNullOrEmpty(ProfilePath)`.

Внутрішній код реалізації, не самостійний скрипт.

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

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `displayServerName`, `profileName`, `characterName`

**Джерело:** `Project_Full/src/ClassicUO.Client/Configuration/ProfileManager.cs:527`.

`internal static bool TryResolveProfileCharacter(

            string displayServerName, string profileName, out string characterName)`

**Результат:** `bool`.

**Результат:** `false`; `true`.

**Виклики:** `string.IsNullOrWhiteSpace`, `EncodePathSegment`, `displayServerName.Trim`, `string.IsNullOrEmpty`, `string.Equals`, `Path.GetFileName`, `Path.GetDirectoryName`, `Path.Combine`.

**Умови:** `string.IsNullOrWhiteSpace(displayServerName) || string.IsNullOrWhiteSpace(profileName)`; `CurrentProfile != null && !string.IsNullOrEmpty(ProfilePath)

                && string.Equals(CurrentProfile.ServerName, displayServerName.Trim(), StringComparison.OrdinalIgnoreCase)`; `!Directory.Exists(directory) || !File.Exists(Path.Combine(directory, "profile.json"))`; `File.Exists(metadataPath)`.

**Виклики:**
- [`ClassicUO.Configuration.ProfileManager.EncodePathSegment`](Runtime-Helpers-6#helper-6490cb9fa0e2ade4): `EncodePathSegment(displayServerName.Trim())`.
- [`ClassicUO.Configuration.ProfileManager.EncodePathSegment`](Runtime-Helpers-6#helper-6490cb9fa0e2ade4): `EncodePathSegment(profileName.Trim())`.

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `stat`, `state`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:812`.

`public static void ChangeStatLock(byte stat, Lock state)`

**Результат:** `void`.

**Виклики:** `Socket.Send_StatLockStateRequest`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public static void ChangeStatLock(byte stat, Lock state)
        {
            Socket.Send_StatLockStateRequest(stat, state);
        }
```

<a id="helper-96d1cfc4560eb863"></a>
## `ClassicUO.Game.GameActions.RequestQuestMenu`

Виконує показані виклики та оновлення стану.

**Параметри:** `world`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:719`.

`public static void RequestQuestMenu(World world)`

**Результат:** `void`.

**Виклики:** `Socket.Send_QuestMenuRequest`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public static void RequestQuestMenu(World world)
        {
            Socket.Send_QuestMenuRequest(world);
        }
```

<a id="helper-96667aa95b5e28a8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BuildFindIdentityMask`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `values`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3774`.

`private static HashSet<ushort> BuildFindIdentityMask(int[] values)`

**Результат:** `HashSet<ushort>`.

**Результат:** `mask`.

**Виклики:** `Array.Empty<int>`, `mask.Clear`, `mask.Add`.

**Умови:** `value < 0 || value == 0xFFFF`.

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1120`.

`public void CancelTarget()`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { _manager.ClearPendingTargets(); _world.TargetManager.CancelTarget(); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { _manager.ClearPendingTargets(); _world.TargetManager.CancelTarget(); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.YokoInjectionManager.ClearPendingTargets`](Runtime-Helpers-8#helper-89798e431c178be2): `_manager.ClearPendingTargets()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void CancelTarget() => Invoke(() =>

        {

            _manager.ClearPendingTargets();

            _world.TargetManager.CancelTarget();

        });
```

<a id="helper-9f6ecc1ff0f77a59"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoReconnect`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:455`.

`public int GetAutoReconnect()`

**Результат:** `int`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.SessionControl?.AutoReconnect ?? Settings.GlobalSettings.Reconnect) ? 1 : 0)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.SessionControl?.AutoReconnect ?? Settings.GlobalSettings.Reconnect) ? 1 : 0)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetAutoReconnect() => Invoke(() =>

            (_world.SessionControl?.AutoReconnect ?? Settings.GlobalSettings.Reconnect) ? 1 : 0);
```

<a id="helper-9b12cbe8922ba590"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEquipment`

Повертає значення виразу нижче.

**Параметри:** `mobileId`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2367`.

`public int[] GetEquipment(int mobileId)`

**Результат:** `int[]`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Items.Values .Where(item => !item.IsDestroyed && item.Container == (uint)mobileId && item.Layer != Layer.Invalid) .Select(item => (int)item.Serial).ToArray())`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Items.Values .Where(item => !item.IsDestroyed && item.Container == (uint)mobileId && item.Layer != Layer.Invalid) .Select(item => (int)item.Serial).ToArray())`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int[] GetEquipment(int mobileId) => Invoke(() => _world.Items.Values

            .Where(item => !item.IsDestroyed && item.Container == (uint)mobileId && item.Layer != Layer.Invalid)

            .Select(item => (int)item.Serial).ToArray());
```

<a id="helper-90260f15826fa88b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:266`.

`public int GetLastObject()`

**Результат:** `int`.

**Результат:** `Invoke(() => (int)_world.LastObject)`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (int)_world.LastObject)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (int)_world.LastObject)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetLastObject() => Invoke(() => (int)_world.LastObject);
```

<a id="helper-91a6521675ace3d8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPauseScriptOnDisconnectStatus`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:310`.

`public int GetPauseScriptOnDisconnectStatus()`

**Результат:** `int`.

**Результат:** `_manager.PauseScriptsOnDisconnect ? 1 : 0`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetPauseScriptOnDisconnectStatus() => _manager.PauseScriptsOnDisconnect ? 1 : 0;
```

<a id="helper-979764bb197ce411"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptName`

Повертає значення виразу нижче.

**Параметри:** `index`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:314`.

`public string GetScriptName(int index)`

**Результат:** `string`.

**Результат:** `_manager.GetScriptName(index)`.

**Виклики:** `_manager.GetScriptName`.

**Виклики:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.GetScriptName`](Runtime-Helpers-8#helper-890007b3eb93b72b): `_manager.GetScriptName(index)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetScriptName(int index) => _manager.GetScriptName(index);
```

<a id="helper-92a5b4644f4a3adb"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticArt`

Повертає значення виразу нижче.

**Параметри:** `objType`, `hue`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3329`.

`public int[] GetStaticArt(int objType, int hue)`

**Результат:** `int[]`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (objType < 0 || objType > ushort.MaxValue || Client.UO.FileManager?.Arts?.File == null) return Array.Empty<int>(); uint artIndex = unchecked((uint)objType) + ArtLoader.MAX_LAND_DATA_INDEX_COUNT; ArtInfo artInfo = Client.UO.FileManager.Arts.GetArt(artIndex); if (artInfo.Pixels.IsEmpty || artInfo.Width <= 0 || artInfo.Height <= 0) return Array.Empty<int>(); int width = artInfo.Width; int height = artInfo.Height; int rowStride = (width * 3 + 3) & ~3; int pixelBytes = rowStride * height; int fileSize = 14 + 40 + pixelBytes; byte[] bmp = new byte[fileSize]; static void Write16(byte[] buffer, int offset, int value) { buffer[offset] = (byte)value; buffer[offset + 1] = (byte)(value >> 8); } static void Write32(byte[] buffer, int offset, int value) { buffer[offset] = (byte)value; buffer[offset + 1] = (byte)(value >> 8); buffer[offset + 2] = (byte)(value >> 16); buffer[offset + 3] = (byte)(value >> 24); } bmp[0] = (byte)'B'; bmp[1] = (byte)'M'; Write32(bmp, 2, fileSize); Write32(bmp, 10, 54); Write32(bmp, 14, 40); Write32(bmp, 18, width); Write32(bmp, 22, height); Write16(bmp, 26, 1); Write16(bmp, 28, 24); Write32(bmp, 34, pixelBytes); ushort appliedHue = unchecked((ushort)Math.Clamp(hue, 0, ushort.MaxValue)); bool partialHue = objType < Client.UO.FileManager.TileData.StaticData.Length && Client.UO.FileManager.TileData.StaticData[objType].IsPartialHue; int output = 54; for (int y = height - 1; y >= 0; y--) { int rowStart = output; for (int x = 0; x < width; x++) { uint pixel = artInfo.Pixels[y * width + x]; if (pixel != 0 && appliedHue != 0) { ushort sourceColor = HuesHelper.Color32To16(pixel); pixel = partialHue ? Client.UO.FileManager.Hues.GetPartialHueColor(sourceColor, appliedHue) : Client.UO.FileManager.Hues.GetColor(sourceColor, appliedHue); pixel |= 0xFF_00_00_00; } var (b, g, r, _) = HuesHelper.GetBGRA(pixel); bmp[output++] = b; bmp[output++] = g; bmp[output++] = r; } output = rowStart + rowStride; } return bmp.Select(value => (int)value).ToArray(); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (objType < 0 || objType > ushort.MaxValue || Client.UO.FileManager?.Arts?.File == null) return Array.Empty<int>(); uint artIndex = unchecked((uint)objType) + ArtLoader.MAX_LAND_DATA_INDEX_COUNT; ArtInfo artInfo = Client.UO.FileManager.Arts.GetArt(artIndex); if (artInfo.Pixels.IsEmpty || artInfo.Width <= 0 || artInfo.Height <= 0) return Array.Empty<int>(); int width = artInfo.Width; int height = artInfo.Height; int rowStride = (width * 3 + 3) & ~3; int pixelBytes = rowStride * height; int fileSize = 14 + 40 + pixelBytes; byte[] bmp = new byte[fileSize]; static void Write16(byte[] buffer, int offset, int value) { buffer[offset] = (byte)value; buffer[offset + 1] = (byte)(value >> 8); } static void Write32(byte[] buffer, int offset, int value) { buffer[offset] = (byte)value; buffer[offset + 1] = (byte)(value >> 8); buffer[offset + 2] = (byte)(value >> 16); buffer[offset + 3] = (byte)(value >> 24); } bmp[0] = (byte)'B'; bmp[1] = (byte)'M'; Write32(bmp, 2, fileSize); Write32(bmp, 10, 54); Write32(bmp, 14, 40); Write32(bmp, 18, width); Write32(bmp, 22, height); Write16(bmp, 26, 1); Write16(bmp, 28, 24); Write32(bmp, 34, pixelBytes); ushort appliedHue = unchecked((ushort)Math.Clamp(hue, 0, ushort.MaxValue)); bool partialHue = objType < Client.UO.FileManager.TileData.StaticData.Length && Client.UO.FileManager.TileData.StaticData[objType].IsPartialHue; int output = 54; for (int y = height - 1; y >= 0; y--) { int rowStart = output; for (int x = 0; x < width; x++) { uint pixel = artInfo.Pixels[y * width + x]; if (pixel != 0 && appliedHue != 0) { ushort sourceColor = HuesHelper.Color32To16(pixel); pixel = partialHue ? Client.UO.FileManager.Hues.GetPartialHueColor(sourceColor, appliedHue) : Client.UO.FileManager.Hues.GetColor(sourceColor, appliedHue); pixel |= 0xFF_00_00_00; } var (b, g, r, _) = HuesHelper.GetBGRA(pixel); bmp[output++] = b; bmp[output++] = g; bmp[output++] = r; } output = rowStart + rowStride; } return bmp.Select(value => (int)value).ToArray(); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticArt::Write32`](Runtime-Helpers-7#helper-75e15a29cf70d31f): `Write32(bmp, 2, fileSize)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticArt::Write32`](Runtime-Helpers-7#helper-75e15a29cf70d31f): `Write32(bmp, 10, 54)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticArt::Write32`](Runtime-Helpers-7#helper-75e15a29cf70d31f): `Write32(bmp, 14, 40)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticArt::Write32`](Runtime-Helpers-7#helper-75e15a29cf70d31f): `Write32(bmp, 18, width)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticArt::Write32`](Runtime-Helpers-7#helper-75e15a29cf70d31f): `Write32(bmp, 22, height)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticArt::Write16`](Runtime-Helpers-6#helper-616d12b4b218ed3e): `Write16(bmp, 26, 1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticArt::Write16`](Runtime-Helpers-6#helper-616d12b4b218ed3e): `Write16(bmp, 28, 24)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticArt::Write32`](Runtime-Helpers-7#helper-75e15a29cf70d31f): `Write32(bmp, 34, pixelBytes)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int[] GetStaticArt(int objType, int hue) => Invoke(() =>
        {
            if (objType < 0 || objType > ushort.MaxValue || Client.UO.FileManager?.Arts?.File == null)
                return Array.Empty<int>();

            uint artIndex = unchecked((uint)objType) + ArtLoader.MAX_LAND_DATA_INDEX_COUNT;
            ArtInfo artInfo = Client.UO.FileManager.Arts.GetArt(artIndex);
            if (artInfo.Pixels.IsEmpty || artInfo.Width <= 0 || artInfo.Height <= 0)
                return Array.Empty<int>();

// …
                    if (pixel != 0 && appliedHue != 0)
// …
            return bmp.Select(value => (int)value).ToArray();
// …
```

Повний код зберігається у файлі джерела; нижче наведено точні фрагменти.

<a id="helper-921324ab123e2509"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltipRecords::ReadRecords`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2443`.

`(int ClilocID, string[] Parameters)[] ReadRecords()`

**Результат:** `(int ClilocID, string[] Parameters)[]`.

**Результат:** `Invoke(() => _world.OPL.GetRecords(serial))`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.OPL.GetRecords(serial))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.OPL.GetRecords(serial))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
(int ClilocID, string[] Parameters)[] ReadRecords() => Invoke(() => _world.OPL.GetRecords(serial));
```

<a id="helper-9052005eeac1af12"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Matches`

Повертає значення виразу нижче.

**Параметри:** `text`, `patterns`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3747`.

`private static bool Matches(string text, string[] patterns)`

**Результат:** `bool`.

**Результат:** `Matches(text, patterns, true)`.

**Виклики:** `Matches`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private static bool Matches(string text, string[] patterns) => Matches(text, patterns, true);
```

<a id="helper-96ad213a51cad3f5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintClientMessage`

Виконує показані виклики та оновлення стану.

**Параметри:** `hue`, `message`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1829`.

`private void PrintClientMessage(ushort hue, string message)`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { using var journalContext = new JournalMessageContext("script"); string text = FormatScriptPrintText(message); // Use ClassicUO's native message pipeline. A Regular message with no // parent is the same route used by the original working Injection // client message: SystemChatControl receives the lower-left viewport // line and GameScene records the same event in the journal. GameActions.Print(_world, text, hue, SCRIPT_PRINT_MESSAGE_TYPE, 3, true); _manager.AppendIdeOutput(_scriptKey, "UO.Print: " + text); // UO.CharPrint remains the separate command for overhead text. ReportStatus("UO.Print dispatched through the native ClassicUO lower-left/journal message route"); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { using var journalContext = new JournalMessageContext("script"); string text = FormatScriptPrintText(message); // Use ClassicUO's native message pipeline. A Regular message with no // parent is the same route used by the original working Injection // client message: SystemChatControl receives the lower-left viewport // line and GameScene records the same event in the journal. GameActions.Print(_world, text, hue, SCRIPT_PRINT_MESSAGE_TYPE, 3, true); _manager.AppendIdeOutput(_scriptKey, "UO.Print: " + text); // UO.CharPrint remains the separate command for overhead text. ReportStatus("UO.Print dispatched through the native ClassicUO lower-left/journal message route"); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FormatScriptPrintText`](Runtime-Helpers-C#helper-c9d14589ade89e8a): `FormatScriptPrintText(message)`.
- [`ClassicUO.Game.GameActions.Print`](Runtime-Helpers-8#helper-89cbe387e77a228d): `GameActions.Print(_world, text, hue, SCRIPT_PRINT_MESSAGE_TYPE, 3, true)`.
- [`ClassicUO.Game.Managers.YokoInjectionManager.AppendIdeOutput`](Runtime-Helpers-7#helper-702ffdfad01fe639): `_manager.AppendIdeOutput(_scriptKey, "UO.Print: " + text)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReportStatus`](Runtime-Helpers-4#helper-4ae64a5b7df51418): `ReportStatus("UO.Print dispatched through the native ClassicUO lower-left/journal message route")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private void PrintClientMessage(ushort hue, string message) => Invoke(() =>

        {

            using var journalContext = new JournalMessageContext("script");

            string text = FormatScriptPrintText(message);



            // Use ClassicUO's native message pipeline. A Regular message with no

            // parent is the same route used by the original working Injection

            // client message: SystemChatControl receives the lower-left viewport

            // line and GameScene records the same event in the journal.

            GameActions.Print(_world, text, hue, SCRIPT_PRINT_MESSAGE_TYPE, 3, true);

            _manager.AppendIdeOutput(_scriptKey, "UO.Print: " + text);



            // UO.CharPrint remains the separate command for overhead text.

            ReportStatus("UO.Print dispatched through the native ClassicUO lower-left/journal message route");

        });
```

<a id="helper-9f9637d04f128bad"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintInteractiveResult`

Виконує показані виклики та оновлення стану.

**Параметри:** `text`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1112`.

`private void PrintInteractiveResult(string text)`

**Результат:** `void`.

**Виклики:** `GameActions.Print`, `_manager.AppendIdeOutput`, `ReportStatus`.

**Виклики:**
- [`ClassicUO.Game.GameActions.Print`](Runtime-Helpers-8#helper-89cbe387e77a228d): `GameActions.Print(_world, text ?? string.Empty, DEFAULT_SCRIPT_PRINT_HUE, SCRIPT_PRINT_MESSAGE_TYPE, 3, true)`.
- [`ClassicUO.Game.Managers.YokoInjectionManager.AppendIdeOutput`](Runtime-Helpers-7#helper-702ffdfad01fe639): `_manager.AppendIdeOutput(_scriptKey, text ?? string.Empty)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReportStatus`](Runtime-Helpers-4#helper-4ae64a5b7df51418): `ReportStatus(text ?? string.Empty)`.

Внутрішній код реалізації, не самостійний скрипт.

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

Повертає значення виразу нижче.

**Параметри:** `figureId`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2326`.

`public int RemoveMapFigure(int figureId)`

**Результат:** `int`.

**Результат:** `Invoke(() => WorldMapGump.RemoveYokoMapFigure(figureId))`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => WorldMapGump.RemoveYokoMapFigure(figureId))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => WorldMapGump.RemoveYokoMapFigure(figureId))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.UI.Gumps.WorldMapGump.RemoveYokoMapFigure`](Runtime-Helpers-3#helper-3fa4f449936d4630): `WorldMapGump.RemoveYokoMapFigure(figureId)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int RemoveMapFigure(int figureId) => Invoke(() => WorldMapGump.RemoveYokoMapFigure(figureId));
```

<a id="helper-94efdc1846dbdcf6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveGrabTarget`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:966`.

`public int RequestInteractiveGrabTarget()`

**Результат:** `int`.

**Результат:** `0`.

**Виклики:** `Invoke`.

**Умови:** `!_interactiveCommands`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { _world.TargetManager.SetTargeting(selected => { if (selected is not Item item || item.IsDestroyed) { PrintInteractiveResult("UO.Grab: select an available item."); return; } if (_world.Player == null) { PrintInteractiveResult("UO.Grab: the character is not available."); return; } uint destination = receivingContainer > 0 ? unchecked((uint)receivingContainer) : _world.Player?.FindItemByLayer(Layer.Backpack)?.Serial ?? 0; GameActions.GrabItem(_world, item.Serial, item.Amount, destination); PrintInteractiveResult($"UO.Grab: grabbed 0x{item.Serial:X8}, amount={item.Amount}."); }, 0, TargetType.Neutral); PrintInteractiveResult("UO.Grab: target an item to grab."); return 1; })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { _world.TargetManager.SetTargeting(selected => { if (selected is not Item item || item.IsDestroyed) { PrintInteractiveResult("UO.Grab: select an available item."); return; } if (_world.Player == null) { PrintInteractiveResult("UO.Grab: the character is not available."); return; } uint destination = receivingContainer > 0 ? unchecked((uint)receivingContainer) : _world.Player?.FindItemByLayer(Layer.Backpack)?.Serial ?? 0; GameActions.GrabItem(_world, item.Serial, item.Amount, destination); PrintInteractiveResult($"UO.Grab: grabbed 0x{item.Serial:X8}, amount={item.Amount}."); }, 0, TargetType.Neutral); PrintInteractiveResult("UO.Grab: target an item to grab."); return 1; })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintInteractiveResult`](Runtime-Helpers-9#helper-9f9637d04f128bad): `PrintInteractiveResult("UO.Grab: select an available item.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintInteractiveResult`](Runtime-Helpers-9#helper-9f9637d04f128bad): `PrintInteractiveResult("UO.Grab: the character is not available.")`.
- [`ClassicUO.Game.GameActions.GrabItem`](Runtime-Helpers-A#helper-a0b2a53a82852969): `GameActions.GrabItem(_world, item.Serial, item.Amount, destination)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintInteractiveResult`](Runtime-Helpers-9#helper-9f9637d04f128bad): `PrintInteractiveResult($"UO.Grab: grabbed 0x{item.Serial:X8}, amount={item.Amount}.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintInteractiveResult`](Runtime-Helpers-9#helper-9f9637d04f128bad): `PrintInteractiveResult("UO.Grab: target an item to grab.")`.

Внутрішній код реалізації, не самостійний скрипт.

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

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `serial`, `gumpId`, `triggerId`, `timeoutMs`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2770`.

`public int SendGumpSelect(int serial, int gumpId, int triggerId, int timeoutMs)`

**Результат:** `int`.

**Результат:** `sent`; `0`.

**Виклики:** `DateTime.UtcNow.AddMilliseconds`, `Math.Max`, `Invoke`, `Wait`, `Error`.

**Умови:** `sent != 0`; `DateTime.UtcNow >= deadline`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => SendGumpButtonUnsafe(ServerGumpsUnsafe().LastOrDefault(item => (serial is 0 or -1 || item.LocalSerial == unchecked((uint)serial)) && (gumpId is 0 or -1 || item.ServerSerial == unchecked((uint)gumpId))), triggerId, string.Empty))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => SendGumpButtonUnsafe(ServerGumpsUnsafe().LastOrDefault(item => (serial is 0 or -1 || item.LocalSerial == unchecked((uint)serial)) && (gumpId is 0 or -1 || item.ServerSerial == unchecked((uint)gumpId))), triggerId, string.Empty))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpButtonUnsafe`](Runtime-Helpers-C#helper-ca8591b9bc40b00a): `SendGumpButtonUnsafe(ServerGumpsUnsafe().LastOrDefault(item => (serial is 0 or -1 || item.LocalSerial == unchecked((uint)serial)) && (gumpId is 0 or -1 || item.ServerSerial == unchecked((uint)gumpId))), triggerId, string.Empty)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`](Runtime-Helpers-A#helper-a57b7cbc80e78733): `ServerGumpsUnsafe()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](Runtime-Helpers-1#helper-1cb3a0d87fe32793): `Wait(20)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](Runtime-Helpers-7#helper-7643275ba2824145): `Error($"UO.SendGumpSelect: gump serial=0x{serial:X8}, id=0x{gumpId:X8} was not found")`.

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `value`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3632`.

`public void SetAutoBuyDelay(int value)`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (ProfileManager.CurrentProfile == null) return; ProfileManager.CurrentProfile.BackNewbieAutoBuyDelay = Math.Clamp(value, 0, ushort.MaxValue); ProfileManager.SaveCurrentProfile(); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (ProfileManager.CurrentProfile == null) return; ProfileManager.CurrentProfile.BackNewbieAutoBuyDelay = Math.Clamp(value, 0, ushort.MaxValue); ProfileManager.SaveCurrentProfile(); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Configuration.ProfileManager.SaveCurrentProfile`](Runtime-Helpers-9#helper-9be8ea55ee371758): `ProfileManager.SaveCurrentProfile()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetAutoBuyDelay(int value) => Invoke(() =>

        {

            if (ProfileManager.CurrentProfile == null) return;

            ProfileManager.CurrentProfile.BackNewbieAutoBuyDelay = Math.Clamp(value, 0, ushort.MaxValue);

            ProfileManager.SaveCurrentProfile();

        });
```

<a id="helper-9e86f2c1751a8fb7"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindDistance`

Виконує показані виклики та оновлення стану.

**Параметри:** `distance`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:198`.

`public void SetFindDistance(int distance)`

**Результат:** `void`.

**Виклики:** `Math.Clamp`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetFindDistance(int distance) => State.FindDistance = Math.Clamp(distance, 0, 255);
```

<a id="helper-99c1232bc8992938"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGrabDelay`

Виконує показані виклики та оновлення стану.

**Параметри:** `valueInt`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:202`.

`public void SetGrabDelay(int valueInt)`

**Результат:** `void`.

**Виклики:** `Math.Clamp`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetGrabDelay(int valueInt) => State.GrabDelay = Math.Clamp(valueInt, 0, 60_000);
```

<a id="helper-95d64ec97c642bfc"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Terminate`

Виконує показані виклики та оновлення стану.

**Параметри:** `subrutineName`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2709`.

`public void Terminate(string subrutineName)`

**Результат:** `void`.

**Виклики:** `_manager.TerminateProcedures`, `_cancellationToken.ThrowIfCancellationRequested`.

**Виклики:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.TerminateProcedures`](Runtime-Helpers-2#helper-21fbe6e486bed445): `_manager.TerminateProcedures(subrutineName)`.

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `id`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1347`.

`public void UpdateObject(int id)`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Mobiles.Get((uint)id) != null) { GameActions.RequestMobileStatus(_world, (uint)id, true); } else if (_world.Items.Get((uint)id) != null) { GameActions.SingleClick(_world, (uint)id); } })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Mobiles.Get((uint)id) != null) { GameActions.RequestMobileStatus(_world, (uint)id, true); } else if (_world.Items.Get((uint)id) != null) { GameActions.SingleClick(_world, (uint)id); } })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.GameActions.RequestMobileStatus`](Runtime-Helpers-2#helper-2c1203a400624258): `GameActions.RequestMobileStatus(_world, (uint)id, true)`.
- [`ClassicUO.Game.GameActions.SingleClick`](Runtime-Helpers-A#helper-a2baa8413e188c1e): `GameActions.SingleClick(_world, (uint)id)`.

Внутрішній код реалізації, не самостійний скрипт.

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

Повертає значення виразу нижче.

**Параметри:** `path`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoSelectedAutoloadActions.cs:59`.

`internal bool IsSelectedAutoloadExplicitlyUnloaded(string path)`

**Результат:** `bool`.

**Результат:** `_selectedAutoloadUnloaded.Contains(path)`.

**Виклики:** `_selectedAutoloadUnloaded.Contains`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
internal bool IsSelectedAutoloadExplicitlyUnloaded(string path)

    { lock (_selectedAutoloadActionLock) return _selectedAutoloadUnloaded.Contains(path); }
```

<a id="helper-91def482a5f4b471"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.ReleaseObjectSelection`

Виконує показані виклики та оновлення стану.

**Параметри:** `callback`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3403`.

`internal void ReleaseObjectSelection(Action<GameObjects.GameObject> callback)`

**Результат:** `void`.

**Виклики:** `EnqueueMainThreadAction`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
internal void ReleaseObjectSelection(Action<GameObjects.GameObject> callback)
            => EnqueueMainThreadAction(() => _world.TargetManager.ReleaseCallbackTarget(callback));
```

<a id="helper-9dcbd194ab52a677"></a>
## `ClassicUO.Game.UI.Gumps.Gump.ChangePage`

Виконує показані виклики та оновлення стану.

**Параметри:** `pageIndex`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/Gump.cs:208`.

`public override void ChangePage(int pageIndex)`

**Результат:** `void`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public override void ChangePage(int pageIndex)
        {
            // For a gump, Page is the page that is drawing.
            ActivePage = pageIndex;
        }
```

<a id="helper-907c20bf4f49e480"></a>
## `ClassicUO.Game.World.GetOrCreateItem`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `serial`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/World.cs:556`.

`public Item GetOrCreateItem(uint serial)`

**Результат:** `Item`.

**Результат:** `item`.

**Виклики:** `Items.Get`, `Items.Remove`, `Item.Create`, `Items.Add`.

**Умови:** `item != null && item.IsDestroyed`; `item == null`.

**Виклики:**
- [`ClassicUO.Game.GameObjects.Item.Create`](Runtime-Helpers-D#helper-dcef976fcc085178): `Item.Create(this, serial)`.

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `result`, `value`, `invalid`, `unrestricted`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5134`.

`private static void AddMaskValue(HashSet<int> result, InjectionValue value, ref bool invalid, ref bool unrestricted)`

**Результат:** `void`.

**Виклики:** `string.IsNullOrWhiteSpace`, `text.Split`, `rawToken.Trim`, `token.Equals`, `NumberConversions.TryStr2Int`, `result.Add`, `NumberConversions.ToInt`.

**Умови:** `value.Kind == InjectionValueKind.Array`; `value.Kind == InjectionValueKind.String`; `string.IsNullOrWhiteSpace(text)`; `token.Equals("any", StringComparison.OrdinalIgnoreCase) || token == "-1"`.

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `name`, `id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3800`.

`public void AddObject(string name, int id)`

**Результат:** `void`.

**Виклики:** `objects.Set`.

**Виклики:**
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](Runtime-Helpers-7#helper-7a1287893d4f497e): `objects.Set(name, id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void AddObject(string name, int id)

            => objects.Set(name, id);
```

<a id="helper-92d9eb895bcff1af"></a>
## `InjectionScript.Runtime.InjectionApiUO.Attack`

Виконує показані виклики та оновлення стану.

**Параметри:** `id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3925`.

`public void Attack(int id)`

**Результат:** `void`.

**Виклики:** `bridge.Attack`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Attack`](Runtime-Helpers-5#helper-518f157dcd908488): `bridge.Attack(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Attack(int id) => bridge.Attack(id);
```

<a id="helper-91dd49cbf390ebea"></a>
## `InjectionScript.Runtime.InjectionApiUO.BuildWorldCell`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `x`, `y`, `map`, `includeObjects`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6298`.

`private InjectionValue BuildWorldCell(int x, int y, int map, bool includeObjects)`

**Результат:** `InjectionValue`.

**Результат:** `new InjectionValue(Array.Empty<InjectionValue>())`; `new InjectionValue(result.ToArray())`.

**Виклики:** `Array.Empty<InjectionValue>`, `bridge.GetLandscapeTile`, `Array.Empty<int>`, `result.Add`, `BuildWorldTileRecord`, `bridge.GetStaticTiles`, `bridge.GetWorldItems`, `bridge.GetX`.

**Умови:** `map != bridge.WorldNumber`; `land.Length >= 2`; `includeObjects`; `bridge.GetX(serial) == x && bridge.GetY(serial) == y`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile`](Runtime-Helpers-C#helper-cf7e778e683274b1): `bridge.GetLandscapeTile(x, y, map)`.
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldTileRecord`](Runtime-Helpers-3#helper-326cd9f5f9963fb3): `BuildWorldTileRecord("land", 0, land[0], x, y, land[1], 0, 0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](Runtime-Helpers-D#helper-dd71c8c75041b3cd): `bridge.GetStaticTiles(x, y, map)`.
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldTileRecord`](Runtime-Helpers-3#helper-326cd9f5f9963fb3): `BuildWorldTileRecord("static", 0, statics[offset], x, y, statics[offset + 1], statics[offset + 2], 1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](Runtime-Helpers-2#helper-23d42981a758d0ff): `bridge.GetWorldItems()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldTileRecord`](Runtime-Helpers-3#helper-326cd9f5f9963fb3): `BuildWorldTileRecord("object", serial, bridge.GetGraphics(serial), x, y, bridge.GetZ(serial), bridge.GetColor(serial), 1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

Внутрішній код реалізації, не самостійний скрипт.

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

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `values`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4379`.

`private int CompactGrab(InjectionValue[] values)`

**Результат:** `int`.

**Результат:** `Grab()`; `0`; `CompactMoveItem(new[] { new InjectionValue(id), new InjectionValue(amount), destination })`.

**Виклики:** `Grab`, `NumberConversions.ToInt`, `GetObject`, `CompactMoveItem`, `ConvertMoveDestination`, `bridge.GetX`, `bridge.GetY`, `bridge.GetZ`.

**Умови:** `values == null || values.Length == 0`; `values.Length > 4`; `id == 0`; `values.Length >= 3`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](Runtime-Helpers-1#helper-1f5633265a73bcf9): `Grab()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(item)`.
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { new InjectionValue(id), new InjectionValue(amount), destination })`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertMoveDestination`](Runtime-Helpers-6#helper-6ce6cdfa7c2b072f): `ConvertMoveDestination(destination)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { new InjectionValue(id), new InjectionValue(amount), destination, new InjectionValue(x), new InjectionValue(y), new InjectionValue(z), values[3], InjectionValue.True })`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5395`.

`public void DeleteJournal()`

**Результат:** `void`.

**Виклики:** `bridge.DeleteJournal`, `SelectJournalEntry`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DeleteJournal`](Runtime-Helpers-F#helper-fda6a446931d9cc3): `bridge.DeleteJournal()`.
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`](Runtime-Helpers-F#helper-f235666fb4823fd4): `SelectJournalEntry(null)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void DeleteJournal()

        {

            bridge.DeleteJournal();

            SelectJournalEntry(null);

        }
```

<a id="helper-9d5e9b97e85974f0"></a>
## `InjectionScript.Runtime.InjectionApiUO.Equip`

Повертає значення виразу нижче.

**Параметри:** `layer`, `id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5739`.

`public int Equip(string layer, int id)`

**Результат:** `int`.

**Результат:** `bridge.Equip(ConvertLayer(layer), id)`.

**Виклики:** `bridge.Equip`, `ConvertLayer`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(ConvertLayer(layer), id)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](Runtime-Helpers-6#helper-690790caec713dac): `ConvertLayer(layer)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Equip(string layer, int id) => bridge.Equip(ConvertLayer(layer), id);
```

<a id="helper-94fcaa9dd57afb0a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1711`.

**Результат:** `InjectionValue.Zero`; `new InjectionValue(id)`.

**Умови:** `!TryMapFigureArg(0, out int[] figure, out string figureText)`; `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText) == 0`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`](Runtime-Helpers-3#helper-35cf24539e81de11): `TryMapFigureArg(0, out int[] figure, out string figureText)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`](Runtime-Helpers-7#helper-75867d3798246055): `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::SerializeMapFigure`](Runtime-Helpers-8#helper-82885928c6e118ce): `SerializeMapFigure(figure, figureText)`.

Внутрішній код реалізації, не самостійний скрипт.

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

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1284`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), Arg(1), Arg(2), 0, string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "autobuy":

                    bridge.SetAutoBuyRule(Arg(0), Arg(1), Arg(2), 0, string.Empty); return InjectionValue.Unit;
```

<a id="helper-90ee0776a55f40f1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1608`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientWindow`](Runtime-Helpers-6#helper-6b064fd7a70d83c1): `bridge.CloseClientWindow(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "closeclientuiwindow": bridge.CloseClientWindow(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<a id="helper-960c8b7162dd468f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1358`.

**Результат:** `new InjectionValue(state.DropCheckCoord)`.

**Умови:** `arguments.Length > 0`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "dropcheckcoord":

                    if (arguments.Length > 0) state.DropCheckCoord = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.DropCheckCoord);
```

<a id="helper-95f80075846420fe"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1435`.

**Результат:** `new InjectionValue(bridge.GetClilocById(Arg(0), StringArrayArg(1)))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetClilocById`](Runtime-Helpers-D#helper-d453afc01b0c4f48): `bridge.GetClilocById(Arg(0), StringArrayArg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::StringArrayArg`](Runtime-Helpers-F#helper-f89f9eff6553a20c): `StringArrayArg(1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getclilocbyid":

                    return new InjectionValue(bridge.GetClilocById(Arg(0), StringArrayArg(1)));
```

<a id="helper-98563d7c34c76b81"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1605`.

**Результат:** `GumpLinesResult(bridge.GetGumpFullLines(Arg(0)))`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`](Runtime-Helpers-0#helper-0ffacfc2b4f045e4): `GumpLinesResult(bridge.GetGumpFullLines(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpFullLines`](Runtime-Helpers-B#helper-b325a22fb70e6175): `bridge.GetGumpFullLines(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getgumpfulllines": return GumpLinesResult(bridge.GetGumpFullLines(Arg(0)));
```

<a id="helper-928dbd5956640094"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1601`.

**Результат:** `new InjectionValue(bridge.GetGumpId(Arg(0)))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpId`](Runtime-Helpers-F#helper-f0d69cebbaf39a63): `bridge.GetGumpId(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getgumpid": return new InjectionValue(bridge.GetGumpId(Arg(0)));
```

<a id="helper-91dd5170c7dc3a97"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1570`.

**Результат:** `new InjectionValue(bridge.GetName(Arg(0, bridge.Self)))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getname":

                case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

<a id="helper-9499adacc04b2f7f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1524`.

**Результат:** `new InjectionValue(bridge.GetScriptState(Arg(0)))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptState`](Runtime-Helpers-A#helper-ad680e5140d33730): `bridge.GetScriptState(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getscriptstate": return new InjectionValue(bridge.GetScriptState(Arg(0)));
```

<a id="helper-9de90986fa11e19a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1520`.

**Результат:** `new InjectionValue(bridge.GetScriptsCount())`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptsCount`](Runtime-Helpers-D#helper-d51576b6e7175e89): `bridge.GetScriptsCount()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getscriptscount": return new InjectionValue(bridge.GetScriptsCount());
```

<a id="helper-94b3a30973f11448"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1347`.

**Результат:** `new InjectionValue(state.WalkMountTimer)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getwalkmounttimer": return new InjectionValue(state.WalkMountTimer);
```

<a id="helper-9a336a317d3ff622"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1656`.

**Результат:** `new InjectionValue(arguments.Length > 0 ? bridge.IsWarMode(Arg(0)) : WarMode())`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsWarMode`](Runtime-Helpers-8#helper-873267b0dfd86703): `bridge.IsWarMode(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.WarMode`](Runtime-Helpers-2#helper-2663962ee080d5f2): `WarMode()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "iswarmode": return new InjectionValue(arguments.Length > 0 ? bridge.IsWarMode(Arg(0)) : WarMode());
```

<a id="helper-91ca3b3a37424af8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1365`.

**Результат:** `new InjectionValue(bridge.GetYellowBar(Arg(0, bridge.Self)))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetYellowBar`](Runtime-Helpers-4#helper-4df1b57a54e32332): `bridge.GetYellowBar(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "isyellowhits": return new InjectionValue(bridge.GetYellowBar(Arg(0, bridge.Self)));
```

<a id="helper-9262b63927d260f2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2034`.

**Результат:** `new InjectionValue(GetJournalText(0))`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.GetJournalText`](Runtime-Helpers-0#helper-06acf6150c9a526d): `GetJournalText(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "lastjournalmessage": return new InjectionValue(GetJournalText(0));
```

<a id="helper-943919f6cf2f615d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1294`.

**Результат:** `new InjectionValue(bridge.LastTarget)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "lasttarget": return new InjectionValue(bridge.LastTarget);
```

<a id="helper-96546328b6a7f779"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2046`.

**Результат:** `new InjectionValue(selectedJournalEntry?.TextType ?? 0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "linetype": return new InjectionValue(selectedJournalEntry?.TextType ?? 0);
```

<a id="helper-9bb9af5afb96e1a3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1310`.

**Результат:** `new InjectionValue((bridge as IProxyMetadataBridge)?.ProxyPort ?? 0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "proxyport": return new InjectionValue((bridge as IProxyMetadataBridge)?.ProxyPort ?? 0);
```

<a id="helper-9c3305da89b5f235"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1338`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 100)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setrunmounttimer":

                    state.RunMountTimer = ClampMoveTimer(Arg(0), 100);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<a id="helper-9a2b91d921b5e9eb"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1525`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetScriptName`](Runtime-Helpers-1#helper-1c5a38d2cc7b62ef): `bridge.SetScriptName(Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setscriptname": bridge.SetScriptName(Arg(0), Text(1)); return InjectionValue.Unit;
```

<a id="helper-9a257937f8dcf08e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1581`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSkillLockState`](Runtime-Helpers-E#helper-ed1b5b511a5836cd): `bridge.SetSkillLockState(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setskilllockstate":

                case "skilllockstate": bridge.SetSkillLockState(Text(0), Arg(1)); return InjectionValue.Unit;
```

<a id="helper-9ecd8c4659ef2bff"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1556`.

**Результат:** `new InjectionValue(bridge.ShardName)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](Runtime-Helpers-5#helper-5684d2f5dc1b72c2): `bridge.ShardName`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "shardname":

                case "profileshardname": return new InjectionValue(bridge.ShardName);
```

<a id="helper-95a87c2c1cd4184f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1490`.

**Результат:** `new InjectionValue(bridge.Strength)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "str": return new InjectionValue(bridge.Strength);
```

<a id="helper-911c15a87399e5ef"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2047`.

**Результат:** `WaitJournalLine(arguments, false)`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitJournalLine`](Runtime-Helpers-A#helper-ac3cd057f080e6dd): `WaitJournalLine(arguments, false)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "waitjournalline": return WaitJournalLine(arguments, false);
```

<a id="helper-9e8aa075762c2ad0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1507`.

**Результат:** `new InjectionValue(bridge.WorldNumber)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "worldnum": return new InjectionValue(bridge.WorldNumber);
```

<a id="helper-95999ac8bffaeeb1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1840`.

**Результат:** `new InjectionValue(state.MoveBetweenTwoCorners)`.

**Умови:** `arguments.Length > 0`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "movebetweentwocorners":

                    if (arguments.Length > 0) state.MoveBetweenTwoCorners = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.MoveBetweenTwoCorners);
```

<a id="helper-9e5cc5730719b100"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1330`.

**Результат:** `new InjectionValue(state.MoveCheckStamina)`.

**Умови:** `arguments.Length > 0`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "movecheckstamina": if (arguments.Length > 0) state.MoveCheckStamina = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveCheckStamina);
```

<a id="helper-9c7bfc3f94bf2071"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1332`.

**Результат:** `new InjectionValue(state.MoveHeuristicMultiplier)`.

**Умови:** `arguments.Length > 0`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "moveheuristicmult": if (arguments.Length > 0) state.MoveHeuristicMultiplier = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveHeuristicMultiplier);
```

<a id="helper-90d06d1767bfe638"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2877`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`](Runtime-Helpers-5#helper-54e26b70a29761a4): `bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "cancelgump": bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1); break;
```

<a id="helper-9925f5907d19db9c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2867`.

**Виклики:**
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null, arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "deleteignorelist":

                    state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null,

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null);

                    break;
```

<a id="helper-9209528cf2afebe5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2890`.

**Результат:** `new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ())))`; `InjectionValue.False`.

**Умови:** `arguments.Length > 0`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](Runtime-Helpers-C#helper-c6ff602978ef5c0f): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ()))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](Runtime-Helpers-7#helper-7c2c437d03dd3523): `GetZ()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "drophere":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ())));

                    return InjectionValue.False;
```

<a id="helper-97e5d5bf7186fd53"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2955`.

**Умови:** `mobile != 0`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`](Runtime-Helpers-D#helper-df514fc24611d9e9): `bridge.GetMobiles()`.
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(arguments.Length > 0 ? Text(0) : "findman", mobile)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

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

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2970`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mount`](Runtime-Helpers-C#helper-c158e4d8b9491df4): `bridge.Mount(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "mount": bridge.Mount(Arg(0, bridge.LastTarget)); break;
```

<a id="helper-9d04d05271e2912b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3057`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(state.FontColor, Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "uoamessage": bridge.Print(state.FontColor, Text(0)); break;
```

<a id="helper-9b01f9bd1963d6a2"></a>
## `InjectionScript.Runtime.InjectionApiUO.Exists`

Повертає значення виразу нижче.

**Параметри:** `id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3739`.

`public int Exists(string id)`

**Результат:** `int`.

**Результат:** `Exists(GetObject(id))`.

**Виклики:** `Exists`, `GetObject`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.Exists`](Runtime-Helpers-6#helper-6fc26f41fe0801c4): `Exists(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Exists(string id) => Exists(GetObject(id));
```

<a id="helper-99b9fb0ed2baaaca"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindFilteredTargetSerial`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `typeValue`, `color`, `distance`, `notorietyValue`, `nearest`, `maxZ`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4131`.

`private int FindFilteredTargetSerial(InjectionValue typeValue, int color, int distance,

            InjectionValue notorietyValue, bool nearest, int maxZ)`

**Результат:** `int`.

**Результат:** `candidates.FirstOrDefault()`.

**Виклики:** `bridge.GetIgnoreList`, `state.IgnoreTypeLists.FilterFor`, `ParseTypeMask`, `ParseIntMask`, `bridge.GetZ`, `bridge.GetFindDistance`, `Math.Max`, `bridge.GetFindVertical`.

**Умови:** `notorieties.Count > 0`; `nearest`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`](Runtime-Helpers-F#helper-f63415c959555d7e): `bridge.GetIgnoreList()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.FilterFor`](Runtime-Helpers-D#helper-dab7f422de5f5bc2): `state.IgnoreTypeLists.FilterFor(state.SelectedIgnoreList)`.
- [`InjectionScript.Runtime.InjectionApiUO.ParseTypeMask`](Runtime-Helpers-F#helper-fa5b876104294249): `ParseTypeMask(typeValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.ParseIntMask`](Runtime-Helpers-9#helper-9eabe297db8b5e65): `ParseIntMask(notorietyValue)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](Runtime-Helpers-1#helper-1ba1e391c6a41b97): `bridge.GetFindDistance()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`](Runtime-Helpers-D#helper-df514fc24611d9e9): `bridge.GetMobiles()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](Runtime-Helpers-2#helper-23d42981a758d0ff): `bridge.GetWorldItems()`.
- [`InjectionScript.Runtime.InjectionApiUO.MatchesIgnoredType`](Runtime-Helpers-5#helper-54cfac5d381f68bc): `MatchesIgnoredType(id, ignoredTypes)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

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

Повертає значення виразу нижче.

**Параметри:** `abilityId`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5894`.

`public string GetAbilityName(int abilityId)`

**Результат:** `string`.

**Результат:** `bridge.GetAbilityName(abilityId)`.

**Виклики:** `bridge.GetAbilityName`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAbilityName`](Runtime-Helpers-B#helper-b4d930f8bd468b22): `bridge.GetAbilityName(abilityId)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetAbilityName(int abilityId) => bridge.GetAbilityName(abilityId);
```

<a id="helper-9cc85319d5610697"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetEquips`

Виконує показані виклики та оновлення стану.

**Параметри:** `supportedLayers`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5689`.

`private IEnumerable<Equip> GetEquips(int[] supportedLayers)`

**Результат:** `IEnumerable<Equip>`.

**Виклики:** `bridge.ObjAtLayer`.

**Умови:** `id != 0`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer`](Runtime-Helpers-D#helper-dc85d6b7f60a5bbd): `bridge.ObjAtLayer(layer)`.

Внутрішній код реалізації, не самостійний скрипт.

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

Повертає значення виразу нижче.

**Параметри:** `gumpId`, `identifier`, `key`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3236`.

`public InjectionValue GetGump(int gumpId, string identifier, int key)`

**Результат:** `InjectionValue`.

**Результат:** `ConvertGumpValue(identifier, bridge.GetGumpValue(gumpId, identifier, key))`.

**Виклики:** `ConvertGumpValue`, `bridge.GetGumpValue`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.ConvertGumpValue`](Runtime-Helpers-B#helper-b45c2c620d345f06): `ConvertGumpValue(identifier, bridge.GetGumpValue(gumpId, identifier, key))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpValue`](Runtime-Helpers-1#helper-194482a749b7eca4): `bridge.GetGumpValue(gumpId, identifier, key)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetGump(int gumpId, string identifier, int key)

            => ConvertGumpValue(identifier, bridge.GetGumpValue(gumpId, identifier, key));
```

<a id="helper-9edd066e9d76d807"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetHP`

Повертає значення виразу нижче.

**Параметри:** `id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3593`.

`public int GetHP(int id)`

**Результат:** `int`.

**Результат:** `bridge.GetHP(id)`.

**Виклики:** `bridge.GetHP`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetHP(int id) => bridge.GetHP(id);
```

<a id="helper-99c559e6b5698989"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetJournalStartAge`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `value`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2537`.

`private int GetJournalStartAge(InjectionValue value)`

**Результат:** `int`.

**Результат:** `elapsed <= 0d ? 0 : elapsed >= int.MaxValue ? int.MaxValue : (int)elapsed`.

**Виклики:** `NumberConversions.ToInt`, `DateTime.FromOADate`, `JournalTimestampToAge`, `CurrentJournalTime`.

**Умови:** `value.Kind == InjectionValueKind.Decimal && raw > 20_000d && raw < 100_000d`.

**Виклики:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.
- [`InjectionScript.Runtime.InjectionApiUO.JournalTimestampToAge`](Runtime-Helpers-E#helper-ef32ac7f2a10870a): `JournalTimestampToAge(raw <= 0d ? 0 : raw >= int.MaxValue ? int.MaxValue : (int)raw, CurrentJournalTime())`.
- [`InjectionScript.Runtime.InjectionApiUO.CurrentJournalTime`](Runtime-Helpers-8#helper-8d396f97bf6e0f77): `CurrentJournalTime()`.

Внутрішній код реалізації, не самостійний скрипт.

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

Повертає значення виразу нижче.

**Параметри:** `id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3597`.

`public int GetMaxHP(int id)`

**Результат:** `int`.

**Результат:** `bridge.GetMaxHP(id)`.

**Виклики:** `bridge.GetMaxHP`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetMaxHP(int id) => bridge.GetMaxHP(id);
```

<a id="helper-9170ed8d05c0fee2"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetName`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3610`.

`public string GetName()`

**Результат:** `string`.

**Результат:** `GetName("self")`.

**Виклики:** `GetName`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](Runtime-Helpers-B#helper-b0effe3373382b8d): `GetName("self")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetName() => GetName("self");
```

<a id="helper-93966f714d89546d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetObject`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `name`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3828`.

`private int GetObject(InjectionValue name)`

**Результат:** `int`.

**Результат:** `id`; `-1`.

**Виклики:** `TryGetObject`.

**Умови:** `TryGetObject(name, out int id)`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(name, out int id)`.

Внутрішній код реалізації, не самостійний скрипт.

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

Повертає значення виразу нижче.

**Параметри:** `group`, `tileId`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6267`.

`public int GetTileHeight(InjectionValue group, InjectionValue tileId)`

**Результат:** `int`.

**Результат:** `tileGroup == 0 || properties.Length < 7 ? 0 : properties[6]`.

**Виклики:** `NumberConversions.ToInt`, `bridge.GetTileDataProperties`, `Array.Empty<int>`.

**Виклики:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(group)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataProperties`](Runtime-Helpers-D#helper-dd27d1460f41acd4): `bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(tileId)`.

Внутрішній код реалізації, не самостійний скрипт.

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

Повертає значення виразу нижче.

**Параметри:** `x`, `y`, `map`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6185`.

`public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y, InjectionValue map)`

**Результат:** `InjectionValue`.

**Результат:** `BuildWorldCell(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), true)`.

**Виклики:** `BuildWorldCell`, `NumberConversions.ToInt`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldCell`](Runtime-Helpers-9#helper-91dd49cbf390ebea): `BuildWorldCell(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(y)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(map)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y, InjectionValue map)

            => BuildWorldCell(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), true);
```

<a id="helper-9de25da214ad407a"></a>
## `InjectionScript.Runtime.InjectionApiUO.Grab`

Повертає значення виразу нижче.

**Параметри:** `amount`, `id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4373`.

`public int Grab(int amount, int id)`

**Результат:** `int`.

**Результат:** `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

**Виклики:** `CompactGrab`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Grab(int amount, int id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```

<a id="helper-96d2eb31215f3f66"></a>
## `InjectionScript.Runtime.InjectionApiUO.InfoGumps`

Виконує показані виклики та оновлення стану.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3208`.

`public void InfoGumps()`

**Результат:** `void`.

**Виклики:** `bridge.ShowGumpListInspector`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowGumpListInspector`](Runtime-Helpers-5#helper-563d21afbbedb0dc): `bridge.ShowGumpListInspector()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void InfoGumps()

        {

            bridge.ShowGumpListInspector();

        }
```

<a id="helper-98435102d41d37e9"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsNpc`

Повертає значення виразу нижче.

**Параметри:** `id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3642`.

`public int IsNpc(string id)`

**Результат:** `int`.

**Результат:** `IsNpc(GetObject(id))`.

**Виклики:** `IsNpc`, `GetObject`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](Runtime-Helpers-1#helper-1c54dea33128cbd9): `IsNpc(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int IsNpc(string id) => IsNpc(GetObject(id));
```

<a id="helper-9b373f1db195c12b"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsTargeting`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4307`.

`public int IsTargeting()`

**Результат:** `int`.

**Результат:** `bridge.IsTargeting()`.

**Виклики:** `bridge.IsTargeting`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTargeting`](Runtime-Helpers-A#helper-a46e9004df627c9d): `bridge.IsTargeting()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int IsTargeting() => bridge.IsTargeting();
```

<a id="helper-9d362ea67928a55f"></a>
## `InjectionScript.Runtime.InjectionApiUO.NormalizeLastTile`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `values`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4338`.

`private static int[] NormalizeLastTile(int[] values)`

**Результат:** `int[]`.

**Результат:** `values`; `result`.

**Виклики:** `Array.Copy`, `Math.Min`.

**Умови:** `values != null && values.Length >= 4`; `values != null`.

Внутрішній код реалізації, не самостійний скрипт.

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

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `name`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6045`.

`private static string NormalizeLegacyEventName(string name)`

**Результат:** `string`.

**Результат:** `value`.

**Виклики:** `(name ?? string.Empty).Trim`, `value.StartsWith`, `value.Substring`.

**Умови:** `value.StartsWith("ev", StringComparison.OrdinalIgnoreCase) && value.Length > 2`.

Внутрішній код реалізації, не самостійний скрипт.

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

Розбирає або знаходить значення аргументу за правилами, показаними в коді.

**Параметри:** `value`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5116`.

`private static HashSet<int> ParseIntMask(InjectionValue value)`

**Результат:** `HashSet<int>`.

**Результат:** `result`.

**Виклики:** `AddMaskValue`, `result.Add`.

**Умови:** `value.Kind == InjectionValueKind.Array`; `result.Count == 0 && invalid && !unrestricted`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.AddMaskValue`](Runtime-Helpers-9#helper-9c013177962aa44f): `AddMaskValue(result, entry, ref invalid, ref unrestricted)`.
- [`InjectionScript.Runtime.InjectionApiUO.AddMaskValue`](Runtime-Helpers-9#helper-9c013177962aa44f): `AddMaskValue(result, value, ref invalid, ref unrestricted)`.

Внутрішній код реалізації, не самостійний скрипт.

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

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `mobile`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:126`.

`private HashSet<int> ReadWornTypes(int mobile)`

**Результат:** `HashSet<int>`.

**Результат:** `new HashSet<int>(snapshot.GetWornTypes(mobile) ?? Array.Empty<int>())`; `worn`.

**Виклики:** `snapshot.GetWornTypes`, `Array.Empty<int>`, `bridge.GetEquipment`, `bridge.GetLayer`, `worn.Add`, `bridge.GetGraphics`.

**Умови:** `bridge is IApiEquipmentSnapshotBridge snapshot`; `layer >= 1 && layer <= 24 && layer != 21`.

Внутрішній код реалізації, не самостійний скрипт.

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

Повертає значення виразу нижче.

**Параметри:** `textValue`, `startValue`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3297`.

`public int ScanInt(InjectionValue textValue, InjectionValue startValue)`

**Результат:** `int`.

**Результат:** `match.Success && NumberConversions.TryStr2Int(match.Value, out int value) ? value : 0`.

**Виклики:** `textValue.ToString`, `Math.Max`, `Math.Min`, `NumberConversions.ToInt`, `Regex.Match`, `text.Substring`, `NumberConversions.TryStr2Int`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `textValue.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(startValue)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(match.Value, out int value)`.

Внутрішній код реалізації, не самостійний скрипт.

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

Повертає значення виразу нижче.

**Параметри:** `triggerId`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3218`.

`public int SendGumpSelect(int triggerId)`

**Результат:** `int`.

**Результат:** `bridge.SendGumpSelect(triggerId)`.

**Виклики:** `bridge.SendGumpSelect`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`](Runtime-Helpers-8#helper-8489c61cbb8d66e4): `bridge.SendGumpSelect(triggerId)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(int triggerId) => bridge.SendGumpSelect(triggerId);
```

<a id="helper-966a1e1442ff8159"></a>
## `InjectionScript.Runtime.InjectionApiUO.SerializeRecordedLegacyAction`

Повертає значення виразу нижче.

**Параметри:** `name`, `arguments`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2706`.

`private static string SerializeRecordedLegacyAction(string name, InjectionValue[] arguments)`

**Результат:** `string`.

**Результат:** `string.Join("\t", fields)`.

**Виклики:** `new[] { RecordedLegacyActionPrefix, EncodeRecordingText(name) }

                .Concat`, `EncodeRecordingText`, `(arguments ?? Array.Empty<InjectionValue>()).Select`, `Array.Empty<InjectionValue>`, `string.Join`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.EncodeRecordingText`](Runtime-Helpers-5#helper-59f52b31d7b0a0c0): `EncodeRecordingText(name)`.

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4350`.

`public void SetReceivingContainer(string id)`

**Результат:** `void`.

**Виклики:** `(id ?? string.Empty).Trim`, `name.Equals`, `SetReceivingContainer`, `GetObject`.

**Умови:** `name.Equals("my", StringComparison.OrdinalIgnoreCase)

                || name.Equals("backpack", StringComparison.OrdinalIgnoreCase)`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](Runtime-Helpers-3#helper-3d8a5f52e74cacb2): `SetReceivingContainer(bridge.Backpack)`.
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](Runtime-Helpers-3#helper-3d8a5f52e74cacb2): `SetReceivingContainer(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Внутрішній код реалізації, не самостійний скрипт.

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

Повертає значення виразу нижче.

**Параметри:** `subrutineName`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5915`.

`public int SubExists(string subrutineName)`

**Результат:** `int`.

**Результат:** `bridge.SubExists(subrutineName) ? 1 : 0`.

**Виклики:** `bridge.SubExists`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SubExists`](Runtime-Helpers-2#helper-2b08de49206f3314): `bridge.SubExists(subrutineName)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int SubExists(string subrutineName) => bridge.SubExists(subrutineName) ? 1 : 0;
```

<a id="helper-943f68a281f99c3d"></a>
## `InjectionScript.Runtime.InjectionApiUO.TextClose`

Виконує показані виклики та оновлення стану.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5320`.

`public void TextClose()`

**Результат:** `void`.

**Виклики:** `bridge.TextClose`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClose`](Runtime-Helpers-C#helper-ca59d5df4fb0f279): `bridge.TextClose()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void TextClose() => bridge.TextClose();
```

<a id="helper-957d579448ef70b2"></a>
## `InjectionScript.Runtime.InjectionApiUO.TicksAnim`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3367`.

`public int TicksAnim()`

**Результат:** `int`.

**Результат:** `ticksAnim`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int TicksAnim() => ticksAnim;
```

<a id="helper-90cb4c05306cf655"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseObject`

Виконує показані виклики та оновлення стану.

**Параметри:** `id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3919`.

`public void UseObject(int id)`

**Результат:** `void`.

**Виклики:** `bridge.UseObject`, `Timer`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void UseObject(int id)

        {

            bridge.UseObject(id);

            ticksUse = Timer();

        }
```

<a id="helper-9343a34c9dfd2c69"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetLast`

Виконує показані виклики та оновлення стану.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4182`.

`public void WaitTargetLast()`

**Результат:** `void`.

**Виклики:** `WaitTargetObject`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject("lasttarget")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetLast() => WaitTargetObject("lasttarget");
```

<a id="helper-99e1fb1ecc35c432"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFrozen]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1063`.

`serial`

**Результат:** `serial`.

**Результат:** `bridge.GetLocked(serial)`.

**Виклики:** `bridge.GetLocked`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

<a id="helper-99588d78f0b610ed"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMana]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1026`.

**Результат:** `bridge.Mana`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`](Runtime-Helpers-3#helper-3233fd8bd13bf59f): `bridge.Mana`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Mana
```

<a id="helper-9df7e57821925d77"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetSex]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1051`.

**Результат:** `bridge.Sex`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Sex`](Runtime-Helpers-1#helper-1d76d6b205b0b213): `bridge.Sex`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Sex
```

<a id="helper-96941adfa07041f7"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsDead]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1058`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
IsDeadState
```

<a id="helper-9e236093848d6ce5"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [PhysicalResist]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1042`.

**Результат:** `bridge.Armor`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

<a id="helper-90f7fbb76b6d9fa1"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [ResistFire]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1043`.

**Результат:** `bridge.FireResistance`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): `bridge.FireResistance`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.FireResistance
```

<a id="helper-9888fd1f6e282d98"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [ResistPoison]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1045`.

**Результат:** `bridge.PoisonResistance`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.PoisonResistance
```

<a id="helper-9e27344c28b77f5b"></a>
## `InjectionScript.Runtime.Metadata.Add`

Виконує показані виклики та оновлення стану.

**Параметри:** `definition`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/Metadata.cs:16`.

`public void Add(NativeSubrutineDefinition definition)`

**Результат:** `void`.

**Виклики:** `nativeSubrutines.Add`.

**Виклики:**
- [`InjectionScript.Runtime.NativeSubrutineMetadata.Add`](Runtime-Helpers-1#helper-174f8bcec7d1d0b2): `nativeSubrutines.Add(definition)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Add(NativeSubrutineDefinition definition) => nativeSubrutines.Add(definition);
```

<a id="helper-92036741a6b85707"></a>
## `InjectionScript.Runtime.Metadata.AddIntrinsicVariable`

Виконує показані виклики та оновлення стану.

**Параметри:** `definition`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/Metadata.cs:19`.

`public void AddIntrinsicVariable(NativeSubrutineDefinition definition)`

**Результат:** `void`.

**Виклики:** `intrinsicVariables.Add`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void AddIntrinsicVariable(NativeSubrutineDefinition definition) => intrinsicVariables.Add(definition.Name,definition);
```

<a id="helper-9b3e2faa64b683f5"></a>
## `InjectionScript.Runtime.NumberConversions.ToInt`

Розбирає або знаходить значення аргументу за правилами, показаними в коді.

**Параметри:** `str`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs:12`.

`public static int ToInt(string str)`

**Результат:** `int`.

**Результат:** `value`.

**Виклики:** `TryStr2Int`.

**Умови:** `TryStr2Int(str, out int value)`.

**Виклики:**
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `TryStr2Int(str, out int value)`.

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `name`, `value`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:20`.

`public void SetGlobal(string name, double value)`

**Результат:** `void`.

**Виклики:** `SetGlobal`, `value.ToString`.

**Виклики:**
- [`InjectionScript.Runtime.State.Globals.SetGlobal`](Runtime-Helpers-E#helper-e96b85587a5d39f9): `SetGlobal(name, value.ToString())`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetGlobal(string name, double value) => SetGlobal(name, value.ToString());
```
