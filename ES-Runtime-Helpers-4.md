[uk](Runtime-Helpers-4) · [ru](RU-Runtime-Helpers-4) · [en](EN-Runtime-Helpers-4) · [de](DE-Runtime-Helpers-4) · [fr](FR-Runtime-Helpers-4) · [it](IT-Runtime-Helpers-4) · [es](ES-Runtime-Helpers-4) · [zh-tw](ZH-TW-Runtime-Helpers-4) · [ja](JA-Runtime-Helpers-4) · [ko](KO-Runtime-Helpers-4)

# Funciones auxiliares 4

Código interno de implementación; no es un script independiente.

<a id="helper-4e1b1aa3fcc543de"></a>
## `ClassicUO.CSharp.CSharpCallbacks.EventName`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `value`

**Origen:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:330`.

`private static string EventName(object? value)`

**Resultado:** `string`.

**Resultado:** `name.StartsWith("ev", StringComparison.OrdinalIgnoreCase) ? name[2..] : name`.

**Llamadas:** `(Convert.ToString(value) ?? "").Trim`, `Convert.ToString`, `name.StartsWith`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private static string EventName(object? value)
    {
        string name = (Convert.ToString(value) ?? "").Trim();
        return name.StartsWith("ev", StringComparison.OrdinalIgnoreCase) ? name[2..] : name;
    }
```

<a id="helper-44b170b4329ed744"></a>
## `ClassicUO.Game.GameActions.Print`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `world`, `entity`, `message`, `hue`, `type`, `font`, `unicode`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:510`.

`public static void Print(
            World world,
            Entity entity,
            string message,
            ushort hue = 946,
            MessageType type = MessageType.Regular,
            byte font = 3,
            bool unicode = true
        )`

**Resultado:** `void`.

**Llamadas:** `NormalizeLocalDisplayFont`, `world.MessageManager.HandleMessage`.

**Llamadas:**
- [`ClassicUO.Game.GameActions.NormalizeLocalDisplayFont`](ES-Runtime-Helpers-D#helper-de5905c7df93a0ae): `NormalizeLocalDisplayFont(message, ref font, ref unicode)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public static void Print
        (
            World world,
            Entity entity,
            string message,
            ushort hue = 946,
            MessageType type = MessageType.Regular,
            byte font = 3,
            bool unicode = true
        )
        {
            NormalizeLocalDisplayFont(message, ref font, ref unicode);

            world.MessageManager.HandleMessage
            (
                entity,
                message,
                entity != null ? entity.Name : "System",
                hue,
                type,
                font,
                entity == null ? TextType.SYSTEM : TextType.OBJECT,
                unicode,
                Settings.GlobalSettings.Language
            );
        }
```

<a id="helper-4571d957b849e02a"></a>
## `ClassicUO.Game.GameActions.RequestPartyLootState`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `isLootable`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:569`.

`public static void RequestPartyLootState(bool isLootable)`

**Resultado:** `void`.

**Llamadas:** `Socket.Send_PartyChangeLootTypeRequest`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public static void RequestPartyLootState(bool isLootable)
        {
            Socket.Send_PartyChangeLootTypeRequest(isLootable);
        }
```

<a id="helper-4b7402d2aadcd519"></a>
## `ClassicUO.Game.GameActions.UseSkill`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `index`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:822`.

`public static void UseSkill(int index)`

**Resultado:** `void`.

**Llamadas:** `Socket.Send_UseSkill`.

**Condiciones:** `index >= 0`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public static void UseSkill(int index)
        {
            if (index >= 0)
            {
                LastSkillIndex = index;
                Socket.Send_UseSkill(index);
            }
        }
```

<a id="helper-47521b8be5519992"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AlwaysRun`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `enabled`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:586`.

`public void AlwaysRun(int enabled)`

**Resultado:** `void`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (ProfileManager.CurrentProfile == null) { Error("UO.AlwaysRun: no active profile"); return; } ProfileManager.CurrentProfile.AlwaysRun = enabled != 0; ProfileManager.SaveCurrentProfile(); })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (ProfileManager.CurrentProfile == null) { Error("UO.AlwaysRun: no active profile"); return; } ProfileManager.CurrentProfile.AlwaysRun = enabled != 0; ProfileManager.SaveCurrentProfile(); })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](ES-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.AlwaysRun: no active profile")`.
- [`ClassicUO.Configuration.ProfileManager.SaveCurrentProfile`](ES-Runtime-Helpers-9#helper-9be8ea55ee371758): `ProfileManager.SaveCurrentProfile()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void AlwaysRun(int enabled) => Invoke(() =>

        {

            if (ProfileManager.CurrentProfile == null)

            {

                Error("UO.AlwaysRun: no active profile");

                return;

            }



            ProfileManager.CurrentProfile.AlwaysRun = enabled != 0;

            ProfileManager.SaveCurrentProfile();

        });
```

<a id="helper-42378e27d1bdc949"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AnyTileAt`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `x`, `y`, `predicate`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3882`.

`private bool AnyTileAt(int x, int y, Func<GameObject, bool> predicate)`

**Resultado:** `bool`.

**Resultado:** `false`; `true`.

**Llamadas:** `_world.Map.GetTile`, `predicate`.

**Condiciones:** `_world.Map == null`; `predicate(tile)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private bool AnyTileAt(int x, int y, Func<GameObject, bool> predicate)

        {

            if (_world.Map == null)

                return false;

            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)

            {

                if (predicate(tile))

                    return true;

            }

            return false;

        }
```

<a id="helper-4db928076a593dac"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookClearText`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1788`.

`public void BookClearText()`

**Resultado:** `void`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ISessionBook book = GetOpenBook(); if (book == null) { Error("UO.BookClearText: no open book."); return; } if (!book.YokoTryClearText()) Error("UO.BookClearText: the open book is read-only."); })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ISessionBook book = GetOpenBook(); if (book == null) { Error("UO.BookClearText: no open book."); return; } if (!book.YokoTryClearText()) Error("UO.BookClearText: the open book is read-only."); })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetOpenBook`](ES-Runtime-Helpers-0#helper-04a957769c196b55): `GetOpenBook()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](ES-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.BookClearText: no open book.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](ES-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.BookClearText: the open book is read-only.")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void BookClearText() => Invoke(() =>

        {

            ISessionBook book = GetOpenBook();

            if (book == null) { Error("UO.BookClearText: no open book."); return; }

            if (!book.YokoTryClearText())

                Error("UO.BookClearText: the open book is read-only.");

        });
```

<a id="helper-49eba810446d32e3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetHeader`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `title`, `author`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1767`.

`public void BookSetHeader(string title, string author)`

**Resultado:** `void`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ISessionBook book = GetOpenBook(); if (book == null) { Error("UO.BookSetHeader: no open book."); return; } if (!book.YokoTrySetHeader(title, author)) Error("UO.BookSetHeader: the open book is read-only or cannot be edited."); })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ISessionBook book = GetOpenBook(); if (book == null) { Error("UO.BookSetHeader: no open book."); return; } if (!book.YokoTrySetHeader(title, author)) Error("UO.BookSetHeader: the open book is read-only or cannot be edited."); })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetOpenBook`](ES-Runtime-Helpers-0#helper-04a957769c196b55): `GetOpenBook()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](ES-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.BookSetHeader: no open book.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](ES-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.BookSetHeader: the open book is read-only or cannot be edited.")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void BookSetHeader(string title, string author) => Invoke(() =>

        {

            ISessionBook book = GetOpenBook();

            if (book == null) { Error("UO.BookSetHeader: no open book."); return; }

            if (!book.YokoTrySetHeader(title, author))

                Error("UO.BookSetHeader: the open book is read-only or cannot be edited.");

        });
```

<a id="helper-44335a6fff696da5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:622`.

`public int CanChangeName(int id)`

**Resultado:** `int`.

**Resultado:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsRenamable == true ? 1 : 0)`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsRenamable == true ? 1 : 0)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsRenamable == true ? 1 : 0)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.World.Get`](ES-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int CanChangeName(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsRenamable == true ? 1 : 0);
```

<a id="helper-475068583e9a6c9f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTrade`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `tradeNumber`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:272`.

`public int CancelTrade(int tradeNumber)`

**Resultado:** `int`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ISessionTrade gump = FindNumberedTrade(tradeNumber); if (gump == null) return 0; // The session trade owns cancellation, independently of its view. gump.Dispose(); return 1; })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ISessionTrade gump = FindNumberedTrade(tradeNumber); if (gump == null) return 0; // The session trade owns cancellation, independently of its view. gump.Dispose(); return 1; })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindNumberedTrade`](ES-Runtime-Helpers-5#helper-5bafb347c49475d6): `FindNumberedTrade(tradeNumber)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int CancelTrade(int tradeNumber) => Invoke(() =>

        {

            ISessionTrade gump = FindNumberedTrade(tradeNumber);

            if (gump == null) return 0;

            // The session trade owns cancellation, independently of its view.

            gump.Dispose();

            return 1;

        });
```

<a id="helper-4093f957f4a9f620"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMenuHooks`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:694`.

`public void ClearMenuHooks()`

**Resultado:** `void`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(_manager.ClearMenuHooks)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(_manager.ClearMenuHooks)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void ClearMenuHooks() => Invoke(_manager.ClearMenuHooks);
```

<a id="helper-40ed9d7a0d4279ba"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientWindow::MatchesType`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `gump`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2865`.

`bool MatchesType(Gump gump)`

**Resultado:** `bool`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
bool MatchesType(Gump gump) => uiWindowType switch

            {

                0 => gump is PaperDollGump,

                1 => gump is StatusGumpBase,

                2 => gump is ProfileGump,

                3 => gump is ContainerGump,

                _ => false

            };
```

<a id="helper-4f3ffd1ca16b0ca3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConvertTileFlags`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `group`, `value`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3499`.

`public string[] ConvertTileFlags(int group, long value)`

**Resultado:** `string[]`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (group != 1 && group != 2) return Array.Empty<string>(); ulong flags = unchecked((ulong)value); return Enum.GetValues<TileFlag>() .Where(flag => flag != 0 && (flags & (ulong)flag) == (ulong)flag) .Select(flag => flag.ToString()) .ToArray(); })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (group != 1 && group != 2) return Array.Empty<string>(); ulong flags = unchecked((ulong)value); return Enum.GetValues<TileFlag>() .Where(flag => flag != 0 && (flags & (ulong)flag) == (ulong)flag) .Select(flag => flag.ToString()) .ToArray(); })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string[] ConvertTileFlags(int group, long value) => Invoke(() =>

        {

            if (group != 1 && group != 2) return Array.Empty<string>();

            ulong flags = unchecked((ulong)value);

            return Enum.GetValues<TileFlag>()

                .Where(flag => flag != 0 && (flags & (ulong)flag) == (ulong)flag)

                .Select(flag => flag.ToString())

                .ToArray();

        });
```

<a id="helper-4522f6fec946a11c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnableMove`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `enabled`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3280`.

`public void EnableMove(bool enabled)`

**Resultado:** `void`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void EnableMove(bool enabled) => State.MoveEnabled = enabled;
```

<a id="helper-43e7c07e39ca820d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindAtCoord`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `x`, `y`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2671`.

`public int FindAtCoord(int x, int y)`

**Resultado:** `int`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ResetFindResults(); IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList); if (_world.Player == null || _world.Player.IsDestroyed || (uint)x > ushort.MaxValue || (uint)y > ushort.MaxValue) return 0; foreach (Item item in _world.Items.Values) { // Contained/equipped items store gump or equipment coordinates, // which must never match a query for a world cell. if (item.OnGround && !item.IsDestroyed && item.X == x && item.Y == y && !State.IgnoredSerials.Contains(unchecked((int)item.Serial)) && !ignoredTypes.Matches(item.Graphic, item.Hue)) RegisterFound(item); } foreach (Mobile mobile in _world.Mobiles.Values) { if (!mobile.IsDestroyed && mobile.X == x && mobile.Y == y && !State.IgnoredSerials.Contains(unchecked((int)mobile.Serial)) && !ignoredTypes.Matches(mobile.Graphic, mobile.Hue)) RegisterFound(mobile); } return _findItem; })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ResetFindResults(); IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList); if (_world.Player == null || _world.Player.IsDestroyed || (uint)x > ushort.MaxValue || (uint)y > ushort.MaxValue) return 0; foreach (Item item in _world.Items.Values) { // Contained/equipped items store gump or equipment coordinates, // which must never match a query for a world cell. if (item.OnGround && !item.IsDestroyed && item.X == x && item.Y == y && !State.IgnoredSerials.Contains(unchecked((int)item.Serial)) && !ignoredTypes.Matches(item.Graphic, item.Hue)) RegisterFound(item); } foreach (Mobile mobile in _world.Mobiles.Values) { if (!mobile.IsDestroyed && mobile.X == x && mobile.Y == y && !State.IgnoredSerials.Contains(unchecked((int)mobile.Serial)) && !ignoredTypes.Matches(mobile.Graphic, mobile.Hue)) RegisterFound(mobile); } return _findItem; })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResetFindResults`](ES-Runtime-Helpers-D#helper-de55ff118ec40d75): `ResetFindResults()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](ES-Runtime-Helpers-B#helper-b4cf216551555e4d): `RegisterFound(item)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](ES-Runtime-Helpers-2#helper-227b0c9a630ec160): `RegisterFound(item)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](ES-Runtime-Helpers-B#helper-b4cf216551555e4d): `RegisterFound(mobile)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](ES-Runtime-Helpers-2#helper-227b0c9a630ec160): `RegisterFound(mobile)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int FindAtCoord(int x, int y)

        {

            return Invoke(() =>

            {

                ResetFindResults();

                IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);

                if (_world.Player == null || _world.Player.IsDestroyed

                    || (uint)x > ushort.MaxValue || (uint)y > ushort.MaxValue)

                    return 0;



                foreach (Item item in _world.Items.Values)

                {

                    // Contained/equipped items store gump or equipment coordinates,

                    // which must never match a query for a world cell.

                    if (item.OnGround && !item.IsDestroyed && item.X == x && item.Y == y

                        && !State.IgnoredSerials.Contains(unchecked((int)item.Serial)) && !ignoredTypes.Matches(item.Graphic, item.Hue))

                        RegisterFound(item);

                }

                foreach (Mobile mobile in _world.Mobiles.Values)

                {

                    if (!mobile.IsDestroyed && mobile.X == x && mobile.Y == y

                        && !State.IgnoredSerials.Contains(unchecked((int)mobile.Serial)) && !ignoredTypes.Matches(mobile.Graphic, mobile.Hue))

                        RegisterFound(mobile);

                }

                return _findItem;

            });

        }
```

<a id="helper-497af8d342ce4659"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FormatObjectInfo`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `entity`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1033`.

`private static string FormatObjectInfo(Entity entity)`

**Resultado:** `string`.

**Llamadas:** `entity.GetType`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private static string FormatObjectInfo(Entity entity)

        {

            string common = $"ObjectType={entity.GetType().Name}\n"

                + $"ID/Serial=0x{entity.Serial:X8}\n"

                + $"Graphic/Type=0x{entity.Graphic:X4} ({entity.Graphic})\n"

                + $"Hue/Colour=0x{entity.Hue:X4} ({entity.Hue})\n"

                + $"Name={entity.Name ?? string.Empty}\n"

                + $"X={entity.X} Y={entity.Y} Z={entity.Z}\n"

                + $"PriorityZ={entity.PriorityZ}\n"

                + $"Distance={entity.Distance}\n"

                + $"AllowedToDraw={entity.AllowedToDraw}\n"

                + $"AlphaHue={entity.AlphaHue}\n"

                + $"Flags={entity.Flags}";

            return entity switch

            {

                Item item => common

                    + $"\nHP={item.Hits}/{item.HitsMax}"

                    + $"\nQuantity/Amount={item.Amount}"

                    + $"\nContainer=0x{item.Container:X8} ({item.Container})"

                    + $"\nLayer={item.Layer}"

                    + $"\nPrice={item.Price}"

                    + $"\nDirection={item.Direction}"

                    + $"\nIsCoins={item.IsCoin}"

                    + $"\nIsMulti={item.IsMulti}"

                    + $"\nMultiGraphic=0x{item.MultiGraphic:X4}"

                    + $"\nMovable={((item.Flags & Flags.Movable) != 0)}",

                Mobile mobile => common

                    + $"\nTitle={mobile.Title ?? string.Empty}"

                    + $"\nHP={mobile.Hits}/{mobile.HitsMax}"

                    + $"\nMana={mobile.Mana}/{mobile.ManaMax}"

                    + $"\nStamina={mobile.Stamina}/{mobile.StaminaMax}"

                    + $"\nNotoriety={mobile.NotorietyFlag}"

                    + $"\nSpeedMode={mobile.SpeedMode}"

                    + $"\nRace={mobile.Race}"

                    + $"\nDirection={mobile.Direction}"

                    + $"\nIsRenamable={mobile.IsRenamable}"

                    + $"\nIsDead={mobile.IsDead}"

                    + $"\nIsHidden={mobile.IsHidden}"

                    + $"\nIsDrivingBoat={mobile.IsDrivingBoat}"

                    + $"\nIsMounted={mobile.IsMounted}",

                _ => common

            };

        }
```

<a id="helper-49a0c99032e6375c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:227`.

`public int GetDistance(int id)`

**Resultado:** `int`.

**Resultado:** `WithEntity(id, e => e.Distance)`.

**Llamadas:** `WithEntity`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WithEntity`](ES-Runtime-Helpers-0#helper-06e8b3836a504850): `WithEntity(id, e => e.Distance)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetDistance(int id) => WithEntity(id, e => e.Distance);
```

<a id="helper-47e84a41a8f0c276"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:201`.

`public int GetFindVertical()`

**Resultado:** `int`.

**Resultado:** `State.FindVertical`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetFindVertical() => State.FindVertical;
```

<a id="helper-4f25c3323732446c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeContainer`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `tradeNumber`, `containerNumber`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:249`.

`public int GetTradeContainer(int tradeNumber, int containerNumber)`

**Resultado:** `int`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ISessionTrade gump = FindNumberedTrade(tradeNumber); return containerNumber == 1 ? (int)(gump?.ID1 ?? 0) : containerNumber == 2 ? (int)(gump?.ID2 ?? 0) : 0; })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ISessionTrade gump = FindNumberedTrade(tradeNumber); return containerNumber == 1 ? (int)(gump?.ID1 ?? 0) : containerNumber == 2 ? (int)(gump?.ID2 ?? 0) : 0; })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindNumberedTrade`](ES-Runtime-Helpers-5#helper-5bafb347c49475d6): `FindNumberedTrade(tradeNumber)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetTradeContainer(int tradeNumber, int containerNumber) => Invoke(() =>

        {

            ISessionTrade gump = FindNumberedTrade(tradeNumber);

            return containerNumber == 1 ? (int)(gump?.ID1 ?? 0)

                : containerNumber == 2 ? (int)(gump?.ID2 ?? 0)

                : 0;

        });
```

<a id="helper-4df1b57a54e32332"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetYellowBar`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:620`.

`public int GetYellowBar(int id)`

**Resultado:** `int`.

**Resultado:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsYellowHits == true ? 1 : 0)`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsYellowHits == true ? 1 : 0)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsYellowHits == true ? 1 : 0)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.World.Get`](ES-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetYellowBar(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsYellowHits == true ? 1 : 0);
```

<a id="helper-4279efbf302dcf28"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:582`.

`public int Hidden(int id)`

**Resultado:** `int`.

**Resultado:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0)`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.World.Get`](ES-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Hidden(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0);
```

<a id="helper-44f3cc04fa63cc80"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsActiveSpell`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `spellId`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2467`.

`public int IsActiveSpell(int spellId)`

**Resultado:** `int`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => spellId > 0 && spellId <= ushort.MaxValue && _world.ActiveSpellIcons.IsActive((ushort)spellId) ? 1 : 0)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => spellId > 0 && spellId <= ushort.MaxValue && _world.ActiveSpellIcons.IsActive((ushort)spellId) ? 1 : 0)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int IsActiveSpell(int spellId) => Invoke(() =>

            spellId > 0 && spellId <= ushort.MaxValue && _world.ActiveSpellIcons.IsActive((ushort)spellId) ? 1 : 0);
```

<a id="helper-4f578f760acfda3b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItem`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `id`, `amount`, `targetContainerId`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1140`.

`public int MoveItem(int id, int amount, int targetContainerId)`

**Resultado:** `int`.

**Resultado:** `moved ? 1 : 0`.

**Llamadas:** `Invoke`, `Wait`.

**Condiciones:** `moved && State.GrabDelay > 0`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { // Keep the implicit grab-bag default for bridge callers, but never // silently redirect an explicitly requested missing destination. int destination = targetContainerId; if (destination == 0) destination = (int)(ProfileManager.CurrentProfile?.GrabBagSerial ?? 0); if (destination == 0) destination = (int)(_world.Player?.FindItemByLayer(Layer.Backpack)?.Serial ?? 0); return destination != 0 && TryMoveItemRequest(id, amount, destination, -1, -1, 0); })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { // Keep the implicit grab-bag default for bridge callers, but never // silently redirect an explicitly requested missing destination. int destination = targetContainerId; if (destination == 0) destination = (int)(ProfileManager.CurrentProfile?.GrabBagSerial ?? 0); if (destination == 0) destination = (int)(_world.Player?.FindItemByLayer(Layer.Backpack)?.Serial ?? 0); return destination != 0 && TryMoveItemRequest(id, amount, destination, -1, -1, 0); })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TryMoveItemRequest`](ES-Runtime-Helpers-6#helper-6b38f21c5f61455d): `TryMoveItemRequest(id, amount, destination, -1, -1, 0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](ES-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `Wait(State.GrabDelay)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(int id, int amount, int targetContainerId)

        {

            bool moved = Invoke(() =>

            {

                // Keep the implicit grab-bag default for bridge callers, but never

                // silently redirect an explicitly requested missing destination.

                int destination = targetContainerId;

                if (destination == 0)

                    destination = (int)(ProfileManager.CurrentProfile?.GrabBagSerial ?? 0);

                if (destination == 0)

                    destination = (int)(_world.Player?.FindItemByLayer(Layer.Backpack)?.Serial ?? 0);

                return destination != 0 && TryMoveItemRequest(id, amount, destination, -1, -1, 0);

            });

            if (moved && State.GrabDelay > 0)

            {

                Wait(State.GrabDelay);

            }

            return moved ? 1 : 0;

        }
```

<a id="helper-4c0cced5e4e97076"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayerEx`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `layer`, `mobileId`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:268`.

`public int ObjAtLayerEx(int layer, int mobileId)`

**Resultado:** `int`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => layer > (int)Layer.Invalid && layer <= (int)Layer.Bank ? (int)((_world.Get(unchecked((uint)mobileId)) as Mobile)?.FindItemByLayer((Layer)layer)?.Serial ?? 0) : 0)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => layer > (int)Layer.Invalid && layer <= (int)Layer.Bank ? (int)((_world.Get(unchecked((uint)mobileId)) as Mobile)?.FindItemByLayer((Layer)layer)?.Serial ?? 0) : 0)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.World.Get`](ES-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)mobileId))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int ObjAtLayerEx(int layer, int mobileId) => Invoke(() =>

            layer > (int)Layer.Invalid && layer <= (int)Layer.Bank

                ? (int)((_world.Get(unchecked((uint)mobileId)) as Mobile)?.FindItemByLayer((Layer)layer)?.Serial ?? 0)

                : 0);
```

<a id="helper-4dd2b45d8ec7b8b8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyDeclineInvite`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1549`.

`public void PartyDeclineInvite()`

**Resultado:** `void`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Party.Inviter == 0) return; NetClient.Socket.Send_PartyDecline(_world.Party.Inviter); _world.Party.Inviter = 0; })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Party.Inviter == 0) return; NetClient.Socket.Send_PartyDecline(_world.Party.Inviter); _world.Party.Inviter = 0; })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void PartyDeclineInvite() => Invoke(() =>

        {

            if (_world.Party.Inviter == 0) return;

            NetClient.Socket.Send_PartyDecline(_world.Party.Inviter);

            _world.Party.Inviter = 0;

        });
```

<a id="helper-41a6467268a37a5e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `msg`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1826`.

`public void Print(string msg)`

**Resultado:** `void`.

**Llamadas:** `PrintClientMessage`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintClientMessage`](ES-Runtime-Helpers-9#helper-96ad213a51cad3f5): `PrintClientMessage(DEFAULT_SCRIPT_PRINT_HUE, msg)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Print(string msg) => PrintClientMessage(DEFAULT_SCRIPT_PRINT_HUE, msg);
```

<a id="helper-4ae64a5b7df51418"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReportStatus`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `text`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:126`.

`private void ReportStatus(string text)`

**Resultado:** `void`.

**Llamadas:** `_manager.SetStatus`.

**Llamadas:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.SetStatus`](ES-Runtime-Helpers-6#helper-6b9eab740c7de9ea): `_manager.SetStatus(text, _scriptKey)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private void ReportStatus(string text) => _manager.SetStatus(text, _scriptKey);
```

<a id="helper-40bf33ad295e7cf3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SkillBaseVal`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `skillId`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2079`.

`public int SkillBaseVal(int skillId)`

**Resultado:** `int`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { int index = skillId - 1; return _world.Player?.Skills != null && index >= 0 && index < _world.Player.Skills.Length ? _world.Player.Skills[index].BaseFixed : 0; })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { int index = skillId - 1; return _world.Player?.Skills != null && index >= 0 && index < _world.Player.Skills.Length ? _world.Player.Skills[index].BaseFixed : 0; })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int SkillBaseVal(int skillId) => Invoke(() =>

        {

            int index = skillId - 1;

            return _world.Player?.Skills != null && index >= 0 && index < _world.Player.Skills.Length

                ? _world.Player.Skills[index].BaseFixed

                : 0;

        });
```

<a id="helper-46786296a80d20dd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SkillVal`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `skillId`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2072`.

`public int SkillVal(int skillId)`

**Resultado:** `int`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { int index = skillId - 1; return _world.Player?.Skills != null && index >= 0 && index < _world.Player.Skills.Length ? _world.Player.Skills[index].ValueFixed : 0; })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { int index = skillId - 1; return _world.Player?.Skills != null && index >= 0 && index < _world.Player.Skills.Length ? _world.Player.Skills[index].ValueFixed : 0; })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int SkillVal(int skillId) => Invoke(() =>

        {

            int index = skillId - 1;

            return _world.Player?.Skills != null && index >= 0 && index < _world.Player.Skills.Length

                ? _world.Player.Skills[index].ValueFixed

                : 0;

        });
```

<a id="helper-488d2e1c9f8a315a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1797`.

`public void TextClear()`

**Resultado:** `void`.

**Llamadas:** `_textWindow.Clear`, `Invoke`.

**Condiciones:** `_textWindowOpen`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => YokoTextWindowGump.Show(_world, _textWindow))`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => YokoTextWindowGump.Show(_world, _textWindow))`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.UI.Gumps.YokoTextWindowGump.Show`](ES-Runtime-Helpers-3#helper-30ca52745a44fe4b): `YokoTextWindowGump.Show(_world, _textWindow)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void TextClear()

        {

            _textWindow.Clear();

            if (_textWindowOpen)

                Invoke(() => YokoTextWindowGump.Show(_world, _textWindow));

        }
```

<a id="helper-4686b5dd3eb62057"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseSecondaryAbility`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1444`.

`public void UseSecondaryAbility()`

**Resultado:** `void`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.UseSecondaryAbility(_world))`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.UseSecondaryAbility(_world))`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.GameActions.UseSecondaryAbility`](ES-Runtime-Helpers-B#helper-b9fcdf6fcf0df505): `GameActions.UseSecondaryAbility(_world)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void UseSecondaryAbility() => Invoke(() => GameActions.UseSecondaryAbility(_world));
```

<a id="helper-4cef1158a04f6ad1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseType`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `type`, `color`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:817`.

`public int UseType(int type, int color)`

**Resultado:** `int`.

**Resultado:** `id`.

**Llamadas:** `FindType`, `UseObject`.

**Condiciones:** `id != 0`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](ES-Runtime-Helpers-0#helper-045e1b40d9b8d484): `FindType(type, color, -1, State.FindDistance, true)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](ES-Runtime-Helpers-7#helper-712e0fa86f80746d): `UseObject(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int UseType(int type, int color)

        {

            int id = FindType(type, color, -1, State.FindDistance, true);

            if (id != 0)

                UseObject(id);

            return id;

        }
```

<a id="helper-4f492f6405e8fa07"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitMenu`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `parameters`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3126`.

`public void WaitMenu(params string[] parameters)`

**Resultado:** `void`.

**Llamadas:** `_manager.AddMenuHook`.

**Condiciones:** `parameters == null`.

**Llamadas:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.AddMenuHook`](ES-Runtime-Helpers-0#helper-0ce17ebbc2147ae8): `_manager.AddMenuHook(parameters[i], parameters[i + 1], false)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(params string[] parameters)

        {

            if (parameters == null)

                return;

            for (int i = 0; i + 1 < parameters.Length; i += 2)

                _manager.AddMenuHook(parameters[i], parameters[i + 1], false);

        }
```

<a id="helper-420b99a36e4f00e2"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:171`.

`public int WorldNumber`

**Resultado:** `int`.

**Resultado:** `Invoke(() => _world.MapIndex)`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.MapIndex)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.MapIndex)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int WorldNumber => Invoke(() => _world.MapIndex);
```

<a id="helper-4c86e11fb38a9bef"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.AddUserStatic`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `id`, `graphic`, `x`, `y`, `z`, `hue`, `map`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:783`.

`internal void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map)`

**Resultado:** `void`.

**Llamadas:** `Math.Clamp`.

**Condiciones:** `id <= 0 || graphic < 0 || graphic > ushort.MaxValue || x < 0 || x > ushort.MaxValue
                || y < 0 || y > ushort.MaxValue || map < 0 || map > byte.MaxValue`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map)
        {
            if (id <= 0 || graphic < 0 || graphic > ushort.MaxValue || x < 0 || x > ushort.MaxValue
                || y < 0 || y > ushort.MaxValue || map < 0 || map > byte.MaxValue)
                return;
            _userStatics[id] = new UserStaticInfo(id, (ushort)graphic, (ushort)x, (ushort)y,
                (sbyte)Math.Clamp(z, sbyte.MinValue, sbyte.MaxValue), (ushort)Math.Clamp(hue, 0, ushort.MaxValue), (byte)map);
        }
```

<a id="helper-42ecb33ecbdede57"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.ClearGumpAutomation`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `selector`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoGumpAutomation.cs:75`.

`internal void ClearGumpAutomation(string selector = null)`

**Resultado:** `void`.

**Llamadas:** `_gumpAutoControls.RemoveAll`, `_gumpAutoButtons.RemoveAll`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal void ClearGumpAutomation(string selector = null)

        {

            lock (_gumpAutomationLock)

            {

                _gumpAutoControls.RemoveAll(h => selector == null || MatchesProcedureSelector(selector, h.ScriptKey));

                _gumpAutoButtons.RemoveAll(h => selector == null || MatchesProcedureSelector(selector, h.ScriptKey));

            }

        }
```

<a id="helper-43cc0afe706581d3"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.GetScriptState`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `index`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:2813`.

`internal int GetScriptState(int index)`

**Resultado:** `int`.

**Resultado:** `script == null ? 0 : script.IsPaused ? 2 : 1`.

**Llamadas:** `ElementAt`, `RunningScripts`.

**Llamadas:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.ElementAt`](ES-Runtime-Helpers-A#helper-ab38093cb8f57230): `ElementAt(RunningScripts(), index)`.
- [`ClassicUO.Game.Managers.YokoInjectionManager.RunningScripts`](ES-Runtime-Helpers-5#helper-5a80738326fc1656): `RunningScripts()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal int GetScriptState(int index)
        {
            YokoRunningScript script = ElementAt(RunningScripts(), index);
            return script == null ? 0 : script.IsPaused ? 2 : 1;
        }
```

<a id="helper-48ca1c395b352c73"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.IsRunning`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `key`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:2149`.

`public bool IsRunning(string key)`

**Resultado:** `bool`.

**Llamadas:** `FindProcedure`, `_running.TryGetValue`.

**Llamadas:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.FindProcedure`](ES-Runtime-Helpers-D#helper-d3eae68c6c4c13a8): `FindProcedure(key)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public bool IsRunning(string key)
        {
            YokoProcedureInfo procedure = FindProcedure(key);
            return procedure != null
                && _running.TryGetValue(procedure.Key, out YokoRunningScript script)
                && !script.Cancellation.IsCancellationRequested;
        }
```

<a id="helper-457dcf1a45c0dae1"></a>
## `ClassicUO.Game.UI.Gumps.Gump.Dispose`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/Gump.cs:53`.

`public override void Dispose()`

**Resultado:** `void`.

**Llamadas:** `state.Dispose`, `World.Items.Get`, `base.Dispose`.

**Condiciones:** `SessionState is { } state`; `it != null && it.Opened`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public override void Dispose()
        {
            if (SessionState is { } state)
            {
                state.Dispose();
                return;
            }
            Item it = World.Items.Get(LocalSerial);

            if (it != null && it.Opened)
            {
                it.Opened = false;
            }

            base.Dispose();
        }
```

<a id="helper-43a601d890170d61"></a>
## `InjectionScript.Runtime.InjectionApi.GetWord`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `value`, `wordIndex`, `delimiter`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs:42`.

`private static string GetWord(string value,int wordIndex,string delimiter)`

**Resultado:** `string`.

**Resultado:** `wordIndex>=0&&wordIndex<words.Length?words[wordIndex]:string.Empty`.

**Llamadas:** `SplitWords`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApi.SplitWords`](ES-Runtime-Helpers-6#helper-64929a41121b2aea): `SplitWords(value,delimiter)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private static string GetWord(string value,int wordIndex,string delimiter)
        {
            var words=SplitWords(value,delimiter);return wordIndex>=0&&wordIndex<words.Length?words[wordIndex]:string.Empty;
        }
```

<a id="helper-4166d51365284e2d"></a>
## `InjectionScript.Runtime.InjectionApiUO.CharPrint`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `color`, `msg`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5337`.

`public void CharPrint(int color, string msg)`

**Resultado:** `void`.

**Llamadas:** `CharPrint`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](ES-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(bridge.Self, color, msg)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int color, string msg) => CharPrint(bridge.Self, color, msg);
```

<a id="helper-49dc839cfccb5dba"></a>
## `InjectionScript.Runtime.InjectionApiUO.Click`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `name`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3916`.

`public void Click(InjectionValue name)`

**Resultado:** `void`.

**Llamadas:** `ObjectChecked`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ObjectChecked`](ES-Runtime-Helpers-E#helper-e3fd377b33eb7902): `ObjectChecked(name, id => Click(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.Click`](ES-Runtime-Helpers-C#helper-c3c0e744ec0ddecc): `Click(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Click(InjectionValue name) => ObjectChecked(name, id => Click(id));
```

<a id="helper-4dcd733ce7a28781"></a>
## `InjectionScript.Runtime.InjectionApiUO.CollectGumpButtons`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `values`, `buttons`, `depth`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3129`.

`private static void CollectGumpButtons(InjectionValue[] values, List<int> buttons, int depth = 0)`

**Resultado:** `void`.

**Llamadas:** `CollectGumpButtons`, `value.String.Contains`, `value.String.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                        .Select(part => new InjectionValue(part.Trim())).ToArray`, `value.String.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                        .Select`, `value.String.Split`, `buttons.Add`, `NumberConversions.ToInt`.

**Condiciones:** `depth > 32`; `value.Kind == InjectionValueKind.Array`; `value.Kind == InjectionValueKind.String && (value.String.Contains('|') || value.String.Contains(','))`; `buttons.Count > 256`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.CollectGumpButtons`](ES-Runtime-Helpers-4#helper-4dcd733ce7a28781): `CollectGumpButtons(value.Array, buttons, depth + 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.CollectGumpButtons`](ES-Runtime-Helpers-4#helper-4dcd733ce7a28781): `CollectGumpButtons(value.String.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries) .Select(part => new InjectionValue(part.Trim())).ToArray(), buttons, depth + 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private static void CollectGumpButtons(InjectionValue[] values, List<int> buttons, int depth = 0)

        {

            if (depth > 32) throw new NativeSubrutineException("UO.WaitGump button arrays are nested too deeply.");

            foreach (InjectionValue value in values)

            {

                if (value.Kind == InjectionValueKind.Array) CollectGumpButtons(value.Array, buttons, depth + 1);

                else if (value.Kind == InjectionValueKind.String && (value.String.Contains('|') || value.String.Contains(',')))

                    CollectGumpButtons(value.String.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                        .Select(part => new InjectionValue(part.Trim())).ToArray(), buttons, depth + 1);

                else buttons.Add(NumberConversions.ToInt(value));

                if (buttons.Count > 256) throw new NativeSubrutineException("UO.WaitGump accepts at most 256 buttons.");

            }

        }
```

<a id="helper-41e73c232bfdd3f0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ContainerOf`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `name`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3623`.

`public string ContainerOf(InjectionValue name)`

**Resultado:** `string`.

**Resultado:** `"0xFFFFFFFF"`; `$"0x{containerId:X8}"`; `"0x00000000"`.

**Llamadas:** `TryGetObject`, `bridge.ContainerOf`.

**Condiciones:** `TryGetObject(name, out int id)`; `containerId < 0`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](ES-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(name, out int id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf`](ES-Runtime-Helpers-6#helper-63d13feedcdef39f): `bridge.ContainerOf(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string ContainerOf(InjectionValue name)

        {

            if (TryGetObject(name, out int id))

            {

                var containerId = bridge.ContainerOf(id);

                if (containerId < 0)

                    return "0xFFFFFFFF";



                return $"0x{containerId:X8}";

            }



            return "0x00000000";

        }
```

<a id="helper-465000504b0a8abf"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1784`.

**Resultado:** `new InjectionValue(liveText)`; `new InjectionValue(page < state.BookPages.Count ? state.BookPages[page] : string.Empty)`.

**Condiciones:** `!string.IsNullOrEmpty(liveText)`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookGetPageText`](ES-Runtime-Helpers-B#helper-b3e14f363e684ee9): `bridge.BookGetPageText(pageNumber)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "bookgetpagetext":

                {

                    int pageNumber = Math.Max(1, Arg(0));

                    string liveText = bridge.BookGetPageText(pageNumber);

                    if (!string.IsNullOrEmpty(liveText))

                        return new InjectionValue(liveText);

                    int page = pageNumber - 1;

                    return new InjectionValue(page < state.BookPages.Count ? state.BookPages[page] : string.Empty);

                }
```

<a id="helper-48e2e9ffdaced83c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1996`.

**Resultado:** `new InjectionValue(bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](ES-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "changeprofile":

                    return new InjectionValue(bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty));
```

<a id="helper-496cd933fe013ff9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1385`.

**Resultado:** `new InjectionValue(bridge.FindQuantity())`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindQuantity`](ES-Runtime-Helpers-D#helper-d1fd026ba4599c59): `bridge.FindQuantity()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "findquantity": return new InjectionValue(bridge.FindQuantity());
```

<a id="helper-4b08700f5a626ef4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1540`.

**Resultado:** `new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray())`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`](ES-Runtime-Helpers-F#helper-f63415c959555d7e): `bridge.GetIgnoreList()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getignorelist":

                    return new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-423bfec096c42647"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1874`.

**Resultado:** `new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](ES-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](ES-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(Arg(0))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](ES-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(Arg(0))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getplayerstatustext": return new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)));
```

<a id="helper-41bd3a14bc8cc243"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1579`.

**Resultado:** `new InjectionValue(bridge.GetSkillValue(Text(0), false, true))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](ES-Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), false, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getskillcap": return new InjectionValue(bridge.GetSkillValue(Text(0), false, true));
```

<a id="helper-413947896508f798"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1583`.

**Resultado:** `new InjectionValue(bridge.GetStatLockState(Arg(0)))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStatLockState`](ES-Runtime-Helpers-F#helper-f0be3ce657e88344): `bridge.GetStatLockState(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getstatlockstate": return new InjectionValue(bridge.GetStatLockState(Arg(0)));
```

<a id="helper-4d5a2ca7814a1250"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1428`.

`new []`

**Resultado:** `[]`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltipRecords`](ES-Runtime-Helpers-F#helper-f1fa2dac15e6c48d): `bridge.GetTooltipRecords(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "gettooltiprec":

                    return new InjectionValue(bridge.GetTooltipRecords(Arg(0)).Select(entry =>

                        new InjectionValue(new[]

                        {

                            new InjectionValue(entry.ClilocID),

                            new InjectionValue(entry.Parameters.Select(value => new InjectionValue(value)).ToArray())

                        })).ToArray());
```

<a id="helper-4f826a5e374c9f15"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1678`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HelpRequest`](ES-Runtime-Helpers-F#helper-fd3c134a852fbffb): `bridge.HelpRequest()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "helprequest": bridge.HelpRequest(); return InjectionValue.Unit;
```

<a id="helper-4f9734a5644faf2e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1249`.

**Resultado:** `new InjectionValue(bridge.IsNpc(Arg(0)))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsNpc`](ES-Runtime-Helpers-0#helper-00a76c3e63d68c20): `bridge.IsNpc(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "isnpc": return new InjectionValue(bridge.IsNpc(Arg(0)));
```

<a id="helper-4229dc78479af25d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1298`.

**Resultado:** `new InjectionValue(bridge.LastStatus)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus`](ES-Runtime-Helpers-3#helper-39519c232bd67abc): `bridge.LastStatus`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "laststatus": return new InjectionValue(bridge.LastStatus);
```

<a id="helper-4af8e6f6754d7046"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1552`.

**Resultado:** `new InjectionValue(bridge.CanChangeName(Arg(0)))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName`](ES-Runtime-Helpers-4#helper-44335a6fff696da5): `bridge.CanChangeName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "mobilecanberenamed": return new InjectionValue(bridge.CanChangeName(Arg(0)));
```

<a id="helper-4bd96a4eb4b62879"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1624`.

**Resultado:** `new InjectionValue(bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7)))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItems`](ES-Runtime-Helpers-7#helper-7261a5608a571268): `bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(5)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(6)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(7)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "moveitems": return new InjectionValue(bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7)));
```

<a id="helper-4716b8fce85d4337"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1505`.

**Resultado:** `new InjectionValue(bridge.Race)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Race`](ES-Runtime-Helpers-7#helper-7b5a3501085f9747): `bridge.Race`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "race": return new InjectionValue(bridge.Race);
```

<a id="helper-4fdf839bc9bfac86"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1768`.

`(removed) RemoveUserStatic(id)`

**Resultado:** `(removed)`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveUserStatic`](ES-Runtime-Helpers-3#helper-317327557b75a109): `bridge.RemoveUserStatic(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "removeuserstatic":

                {

                    int id = Arg(0);

                    bool removed = state.UserStatics.Remove(id);

                    if (removed) bridge.RemoveUserStatic(id);

                    return new InjectionValue(removed ? 1 : 0);

                }
```

<a id="helper-4a108fd7c54cfdd3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1586`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestStats`](ES-Runtime-Helpers-C#helper-c9d10f51d414e453): `bridge.RequestStats(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "requeststats": bridge.RequestStats(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-4467855f6896290e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1979`.

**Resultado:** `InjectionValue.Unit`.

**Condiciones:** `string.IsNullOrWhiteSpace(Text(1))`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](ES-Runtime-Helpers-F#helper-f1e1a34fe9b9b2fe): `SetEvent(arguments[0], InjectionValue.False)`.
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](ES-Runtime-Helpers-B#helper-bdda263848663aa6): `SetEvent(arguments[0], InjectionValue.True, InjectionValue.True, arguments[1])`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "seteventproc":

                {

                    if (string.IsNullOrWhiteSpace(Text(1)))

                        SetEvent(arguments[0], InjectionValue.False);

                    else

                        SetEvent(arguments[0], InjectionValue.True, InjectionValue.True, arguments[1]);

                    return InjectionValue.Unit;

                }
```

<a id="helper-47b70857e0a94d46"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1680`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UsePrimaryAbility`](ES-Runtime-Helpers-3#helper-300738f8b2e1d3f3): `bridge.UsePrimaryAbility()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "useprimaryability": bridge.UsePrimaryAbility(); return InjectionValue.Unit;
```

<a id="helper-4b1bdd32ce5382e1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1555`.

**Resultado:** `new InjectionValue(bridge.UseVirtue(Text(0)))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseVirtue`](ES-Runtime-Helpers-F#helper-fc4696da57854248): `bridge.UseVirtue(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "usevirtue": return new InjectionValue(bridge.UseVirtue(Text(0)));
```

<a id="helper-42d052e9ec1072e3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3076`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "boxhack":

                case "fixtalk":

                case "fixwalk":

                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");

                    break;
```

<a id="helper-44f2ee4f5c0a76b4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2878`.

**Condiciones:** `arguments.Length == 0`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.IgnoreReset`](ES-Runtime-Helpers-5#helper-54efd6ebcecd42b1): `IgnoreReset()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Clear`](ES-Runtime-Helpers-F#helper-f3810679ce130441): `state.IgnoreTypeLists.Clear()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](ES-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ES-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clearignorelist":

                    if (arguments.Length == 0)

                    {

                        IgnoreReset();

                        state.IgnoreTypeLists.Clear();

                    }

                    else

                        state.IgnoreTypeLists.Remove(Text(0));

                    break;
```

<a id="helper-42b888ecdbe82df7"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3066`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.Say`](ES-Runtime-Helpers-7#helper-768e8e197d391cd4): `Say(arguments.Length > 0 ? arguments[0].ToString() : string.Empty)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "sayu": Say(arguments.Length > 0 ? arguments[0].ToString() : string.Empty); break;
```

<a id="helper-4d33b58c3cd2975f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2904`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(string.Join(" | ", bridge.GetShopList()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](ES-Runtime-Helpers-B#helper-b861abcc841afd40): `bridge.GetShopList()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "shop": SystemMessage(string.Join(" | ", bridge.GetShopList())); break;
```

<a id="helper-42d2b3d13c72f52c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3070`.

**Condiciones:** `arguments.Length > 0`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](ES-Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject(arguments[0].ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.CancelTarget`](ES-Runtime-Helpers-1#helper-114c01138961e82b): `CancelTarget()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "target":

                    if (arguments.Length > 0) WaitTargetObject(arguments[0].ToString());

                    else CancelTarget();

                    break;
```

<a id="helper-4fd7b8a00bff2d01"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindAnyType`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `distanceValue`, `typeMask`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5042`.

`private int FindAnyType(InjectionValue distanceValue, InjectionValue typeMask)`

**Resultado:** `int`.

**Resultado:** `0`.

**Llamadas:** `ResolveCompactDistance`, `ParseTypeMask`, `bridge.GetIgnoreList`, `state.IgnoreTypeLists.FilterFor`, `bridge.GetMobiles()

                .Where(id => (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                .Where(id => distance < 0 || bridge.GetDistance(id) <= distance)

                .Where(id => types.Contains(bridge.GetGraphics(id)))

                .OrderBy(id => bridge.GetDistance(id)).ThenBy(id => id)

                .FirstOrDefault`, `bridge.GetMobiles()

                .Where(id => (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                .Where(id => distance < 0 || bridge.GetDistance(id) <= distance)

                .Where(id => types.Contains(bridge.GetGraphics(id)))

                .OrderBy(id => bridge.GetDistance(id)).ThenBy`, `bridge.GetMobiles()

                .Where(id => (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                .Where(id => distance < 0 || bridge.GetDistance(id) <= distance)

                .Where(id => types.Contains(bridge.GetGraphics(id)))

                .OrderBy`, `bridge.GetMobiles()

                .Where(id => (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                .Where(id => distance < 0 || bridge.GetDistance(id) <= distance)

                .Where`.

**Condiciones:** `types.Count == 0`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactDistance`](ES-Runtime-Helpers-6#helper-6cd9bbd8eee52d89): `ResolveCompactDistance(distanceValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.ParseTypeMask`](ES-Runtime-Helpers-F#helper-fa5b876104294249): `ParseTypeMask(typeMask)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`](ES-Runtime-Helpers-F#helper-f63415c959555d7e): `bridge.GetIgnoreList()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.FilterFor`](ES-Runtime-Helpers-D#helper-dab7f422de5f5bc2): `state.IgnoreTypeLists.FilterFor(state.SelectedIgnoreList)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`](ES-Runtime-Helpers-D#helper-df514fc24611d9e9): `bridge.GetMobiles()`.
- [`InjectionScript.Runtime.InjectionApiUO.MatchesIgnoredType`](ES-Runtime-Helpers-5#helper-54cfac5d381f68bc): `MatchesIgnoredType(id, ignoredTypes)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](ES-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](ES-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private int FindAnyType(InjectionValue distanceValue, InjectionValue typeMask)

        {

            int distance = ResolveCompactDistance(distanceValue);

            HashSet<int> types = ParseTypeMask(typeMask);

            if (types.Count == 0)

                return 0;

            var ignored = new HashSet<int>(bridge.GetIgnoreList());

            IgnoreTypeFilter ignoredTypes = state.IgnoreTypeLists.FilterFor(state.SelectedIgnoreList);

            return bridge.GetMobiles()

                .Where(id => (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                .Where(id => distance < 0 || bridge.GetDistance(id) <= distance)

                .Where(id => types.Contains(bridge.GetGraphics(id)))

                .OrderBy(id => bridge.GetDistance(id)).ThenBy(id => id)

                .FirstOrDefault();

        }
```

<a id="helper-49efc3e18f25c476"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindCount`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5178`.

`public int FindCount()`

**Resultado:** `int`.

**Resultado:** `bridge.FindCount()`.

**Llamadas:** `bridge.FindCount`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindCount`](ES-Runtime-Helpers-7#helper-79059a23d493a690): `bridge.FindCount()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int FindCount() => bridge.FindCount();
```

<a id="helper-4c39f6d71e8788ef"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `type`, `color`, `containerId`, `range`, `recursive`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4622`.

`public string FindType(int type, int color, int containerId, int range, bool recursive)`

**Resultado:** `string`.

**Resultado:** `string.Empty`; `NumberConversions.ToHex(result)`.

**Llamadas:** `bridge.FindType`, `NumberConversions.ToHex`.

**Condiciones:** `result == 0`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](ES-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(type, color, containerId, range, recursive)`.
- [`InjectionScript.Runtime.NumberConversions.ToHex`](ES-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(result)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string FindType(int type, int color, int containerId, int range, bool recursive)

        {

            var result = bridge.FindType(type, color, containerId, range, recursive);

            if (result == 0)

                return string.Empty;



            return NumberConversions.ToHex(result);

        }
```

<a id="helper-49b7f200a40f5edb"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetColor`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3619`.

`public string GetColor(InjectionValue id)`

**Resultado:** `string`.

**Resultado:** `NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)))`.

**Llamadas:** `NumberConversions.ToHex`, `bridge.GetColor`, `GetObject`.

**Llamadas:**
- [`InjectionScript.Runtime.NumberConversions.ToHex`](ES-Runtime-Helpers-6#helper-622a4c7af2221548): `NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](ES-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
```

<a id="helper-46bac35298d35e8b"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetDistance`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `id1`, `x2`, `y2`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3582`.

`public int GetDistance(InjectionValue id1, InjectionValue x2, InjectionValue y2)`

**Resultado:** `int`.

**Resultado:** `GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2))`.

**Llamadas:** `GetObject`, `bridge.GetX`, `bridge.GetY`, `GetDistance`, `NumberConversions.ToInt`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](ES-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(obj1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ES-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(obj1)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetDistance`](ES-Runtime-Helpers-8#helper-8ed60f2ac11541bb): `GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x2)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(y2)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetDistance(InjectionValue id1, InjectionValue x2, InjectionValue y2)

        {

            var obj1 = GetObject(id1);

            int x1 = bridge.GetX(obj1);

            int y1 = bridge.GetY(obj1);



            return GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2));

        }
```

<a id="helper-40b8dec6b6ee1ad5"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetGump`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `gumpId`, `identifier`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3235`.

`public InjectionValue GetGump(int gumpId, string identifier)`

**Resultado:** `InjectionValue`.

**Resultado:** `GetGump(gumpId, identifier, -1)`.

**Llamadas:** `GetGump`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGump`](ES-Runtime-Helpers-9#helper-99db0597cb789c7d): `GetGump(gumpId, identifier, -1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetGump(int gumpId, string identifier) => GetGump(gumpId, identifier, -1);
```

<a id="helper-44f0788249c91f56"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetLocked`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3782`.

`public int GetLocked(InjectionValue id)`

**Resultado:** `int`.

**Resultado:** `bridge.GetLocked(GetObject(id))`.

**Llamadas:** `bridge.GetLocked`, `GetObject`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](ES-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetLocked(InjectionValue id) => bridge.GetLocked(GetObject(id));
```

<a id="helper-46d993294172dfa2"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `x`, `y`, `map`, `index`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6205`.

`public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue index)`

**Resultado:** `InjectionValue`.

**Resultado:** `new InjectionValue(Array.Empty<InjectionValue>())`.

**Llamadas:** `NumberConversions.ToInt`, `bridge.GetStaticTiles`, `Array.Empty<int>`, `Array.Empty<InjectionValue>`, `BuildWorldTileRecord`.

**Condiciones:** `tileIndex < 0 || tileIndex >= statics.Length / 3`.

**Llamadas:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(y)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](ES-Runtime-Helpers-D#helper-dd71c8c75041b3cd): `bridge.GetStaticTiles(cellX, cellY, NumberConversions.ToInt(map))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(map)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldTileRecord`](ES-Runtime-Helpers-3#helper-326cd9f5f9963fb3): `BuildWorldTileRecord("static", 0, statics[offset], cellX, cellY, statics[offset + 1], statics[offset + 2], 1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue index)

        {

            int cellX = NumberConversions.ToInt(x);

            int cellY = NumberConversions.ToInt(y);

            int[] statics = bridge.GetStaticTiles(cellX, cellY, NumberConversions.ToInt(map)) ?? Array.Empty<int>();

            int tileIndex = NumberConversions.ToInt(index);

            if (tileIndex < 0 || tileIndex >= statics.Length / 3)

                return new InjectionValue(Array.Empty<InjectionValue>());

            int offset = tileIndex * 3;

            return offset + 2 < statics.Length

                ? BuildWorldTileRecord("static", 0, statics[offset], cellX, cellY, statics[offset + 1], statics[offset + 2], 1)

                : new InjectionValue(Array.Empty<InjectionValue>());

        }
```

<a id="helper-4c708c8122e53c45"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetWorldCell`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `x`, `y`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6182`.

`public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y)`

**Resultado:** `InjectionValue`.

**Resultado:** `GetWorldCell(x, y, new InjectionValue(bridge.WorldNumber))`.

**Llamadas:** `GetWorldCell`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.GetWorldCell`](ES-Runtime-Helpers-9#helper-978e46889e86680e): `GetWorldCell(x, y, new InjectionValue(bridge.WorldNumber))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](ES-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y)

            => GetWorldCell(x, y, new InjectionValue(bridge.WorldNumber));
```

<a id="helper-40017d6d528c3ba6"></a>
## `InjectionScript.Runtime.InjectionApiUO.KeyPress`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `key`, `count`, `delay`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5278`.

`public void KeyPress(int key, int count, int delay)`

**Resultado:** `void`.

**Llamadas:** `bridge.KeyPress`, `bridge.Wait`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.KeyPress`](ES-Runtime-Helpers-F#helper-f2bbd82ff5829c85): `bridge.KeyPress(key)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](ES-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(delay)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key, int count, int delay)

        {

            while (count > 0)

            {

                bridge.KeyPress(key);

                bridge.Wait(delay);

                count--;

            }

        }
```

<a id="helper-401e20bd202fb9a7"></a>
## `InjectionScript.Runtime.InjectionApiUO.LastGump`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `identifier`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3231`.

`public InjectionValue LastGump(string identifier)`

**Resultado:** `InjectionValue`.

**Resultado:** `LastGump(identifier, -1)`.

**Llamadas:** `LastGump`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](ES-Runtime-Helpers-7#helper-7961ca739090ec56): `LastGump(identifier, -1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public InjectionValue LastGump(string identifier) => LastGump(identifier, -1);
```

<a id="helper-401eee3cd0f92b94"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveItem`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `id`, `amount`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4474`.

`public int MoveItem(InjectionValue id, InjectionValue amount)`

**Resultado:** `int`.

**Resultado:** `CompactMoveItem(new[] { id, amount })`.

**Llamadas:** `CompactMoveItem`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](ES-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id, amount })`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount)

            => CompactMoveItem(new[] { id, amount });
```

<a id="helper-420f7647ab5de84e"></a>
## `InjectionScript.Runtime.InjectionApiUO.OpenContainer`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `id`, `timeout`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3931`.

`public void OpenContainer(InjectionValue id, InjectionValue timeout)`

**Resultado:** `void`.

**Llamadas:** `bridge.OpenContainer`, `GetObject`, `NumberConversions.ToInt`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenContainer`](ES-Runtime-Helpers-8#helper-84a5017954c13902): `bridge.OpenContainer(GetObject(id), NumberConversions.ToInt(timeout))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void OpenContainer(InjectionValue id, InjectionValue timeout) => bridge.OpenContainer(GetObject(id), NumberConversions.ToInt(timeout));
```

<a id="helper-49017d38d65f4f75"></a>
## `InjectionScript.Runtime.InjectionApiUO.Press`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `key`, `count`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5274`.

`public void Press(int key, int count)`

**Resultado:** `void`.

**Llamadas:** `KeyPress`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](ES-Runtime-Helpers-E#helper-e08ad21e0d20a63d): `KeyPress(key, count)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Press(int key, int count) => KeyPress(key, count);
```

<a id="helper-4c2c34ebac4ab5a7"></a>
## `InjectionScript.Runtime.InjectionApiUO.Print`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `msg`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5326`.

`public void Print(InjectionValue msg)`

**Resultado:** `void`.

**Llamadas:** `bridge.Print`, `msg.ToString`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](ES-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print(msg.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Print(InjectionValue msg)

        {

            bridge.Print(msg.ToString());

        }
```

<a id="helper-4c8b1074e87c7147"></a>
## `InjectionScript.Runtime.InjectionApiUO.ServerPrint`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `message`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5323`.

`public void ServerPrint(string message)`

**Resultado:** `void`.

**Llamadas:** `bridge.ServerPrint`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint`](ES-Runtime-Helpers-A#helper-a346bde8beea23df): `bridge.ServerPrint(message)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void ServerPrint(string message) => bridge.ServerPrint(message);
```

<a id="helper-4024f7cce074d2cc"></a>
## `InjectionScript.Runtime.InjectionApiUO.Set`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `name`, `value`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3537`.

`public void Set(string name, int value)`

**Resultado:** `void`.

**Llamadas:** `name.Equals`, `bridge.SetFindDistance`, `bridge.SetGrabDelay`.

**Condiciones:** `name.Equals("finddistance", StringComparison.OrdinalIgnoreCase)`; `name.Equals("grabdelay", StringComparison.OrdinalIgnoreCase)`; `name.Equals("equipfordress", StringComparison.OrdinalIgnoreCase)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindDistance`](ES-Runtime-Helpers-9#helper-9e86f2c1751a8fb7): `bridge.SetFindDistance(value)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGrabDelay`](ES-Runtime-Helpers-9#helper-99c1232bc8992938): `bridge.SetGrabDelay(value)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Set(string name, int value)

        {

            if (name.Equals("finddistance", StringComparison.OrdinalIgnoreCase))

            {

                bridge.SetFindDistance(value);

            }

            else if (name.Equals("grabdelay", StringComparison.OrdinalIgnoreCase))

            {

                bridge.SetGrabDelay(value);

            }

            else if (name.Equals("equipfordress", StringComparison.OrdinalIgnoreCase))

            {

                state.UseEquipForDress = value;

            }

        }
```

<a id="helper-4a1554e8782dbe71"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `index`, `identifier`, `id`, `value`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2517`.

`private InjectionValue SetIndexedGumpValue(int index, string identifier, int id, string value)`

**Resultado:** `InjectionValue`.

**Llamadas:** `access.SetGumpValueAtIndex`, `bridge.TrySetGumpValue`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TrySetGumpValue`](ES-Runtime-Helpers-A#helper-aafcb33b7ea9e8f8): `bridge.TrySetGumpValue(index, identifier, id, value)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private InjectionValue SetIndexedGumpValue(int index, string identifier, int id, string value)

            => (bridge is IApiGumpAccess access ? access.SetGumpValueAtIndex(index, identifier, id, value)

                : bridge.TrySetGumpValue(index, identifier, id, value)) != 0 ? InjectionValue.True : InjectionValue.False;
```

<a id="helper-4dc7a96757270342"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetMulPath`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `pathValue`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6336`.

`public void SetMulPath(InjectionValue pathValue)`

**Resultado:** `void`.

**Llamadas:** `pathValue.ToString`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `pathValue.ToString()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetMulPath(InjectionValue pathValue) => mulPath = pathValue.ToString() ?? string.Empty;
```

<a id="helper-41d6f60b1ca1b7a9"></a>
## `InjectionScript.Runtime.InjectionApiUO.TicksDead`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3360`.

`public int TicksDead()`

**Resultado:** `int`.

**Resultado:** `ticksDead`.

**Llamadas:** `bridge.Dead`, `Timer`.

**Condiciones:** `bridge.Dead() != 0 && ticksDead == 0`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](ES-Runtime-Helpers-C#helper-c9210c4308db32c5): `bridge.Dead()`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](ES-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int TicksDead()

        {

            if (bridge.Dead() != 0 && ticksDead == 0)

                ticksDead = Timer();

            return ticksDead;

        }
```

<a id="helper-4e892098d58c7d3b"></a>
## `InjectionScript.Runtime.InjectionApiUO.TradeCount`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3288`.

`public int TradeCount()`

**Resultado:** `int`.

**Resultado:** `bridge.TradeCount()`.

**Llamadas:** `bridge.TradeCount`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCount`](ES-Runtime-Helpers-0#helper-097b3d17d421b097): `bridge.TradeCount()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int TradeCount() => bridge.TradeCount();
```

<a id="helper-4b34b4cd7f79f627"></a>
## `InjectionScript.Runtime.InjectionApiUO.TriggerWaitAction`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `skillNameOrObjectId`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5556`.

`private void TriggerWaitAction(InjectionValue skillNameOrObjectId)`

**Resultado:** `void`.

**Llamadas:** `Math.Abs`, `.Trim`, `ConvertSkillName`, `UseSkillCore`, `TryGetObject`, `UseObject`.

**Condiciones:** `skillNameOrObjectId.Kind == InjectionValueKind.Integer && skillNameOrObjectId.Integer == 0`; `skillNameOrObjectId.Kind == InjectionValueKind.Decimal && Math.Abs(skillNameOrObjectId.Decimal) < double.Epsilon`; `skillNameOrObjectId.Kind == InjectionValueKind.String`; `value.Length == 0 || value == "0"`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ConvertSkillName`](ES-Runtime-Helpers-A#helper-ab22aefe4ec5e8b7): `ConvertSkillName(value)`.
- [`InjectionScript.Runtime.InjectionApiUO.UseSkillCore`](ES-Runtime-Helpers-F#helper-fdd3c128357cc5f2): `UseSkillCore(value)`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](ES-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(skillNameOrObjectId, out int objectId)`.
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](ES-Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(objectId)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private void TriggerWaitAction(InjectionValue skillNameOrObjectId)

        {

            if (skillNameOrObjectId.Kind == InjectionValueKind.Integer && skillNameOrObjectId.Integer == 0)

                return;

            if (skillNameOrObjectId.Kind == InjectionValueKind.Decimal && Math.Abs(skillNameOrObjectId.Decimal) < double.Epsilon)

                return;



            if (skillNameOrObjectId.Kind == InjectionValueKind.String)

            {

                string value = skillNameOrObjectId.String?.Trim() ?? string.Empty;

                if (value.Length == 0 || value == "0")

                    return;



                // The native API accepts either a skill name or an object ID in this slot.

                // Prefer a real skill name; otherwise resolve aliases/hex/serial values as objects.

                if (ConvertSkillName(value).HasValue)

                {

                    UseSkillCore(value);

                    return;

                }

            }



            if (TryGetObject(skillNameOrObjectId, out int objectId) && objectId > 0)

                UseObject(objectId);

        }
```

<a id="helper-49cbd857b7f6fb4b"></a>
## `InjectionScript.Runtime.InjectionApiUO.UnsetDress`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `name`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5601`.

`public void UnsetDress(string name)`

**Resultado:** `void`.

**Llamadas:** `dressSets.Remove`, `SystemMessage`.

**Llamadas:**
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](ES-Runtime-Helpers-C#helper-c398e54996674988): `dressSets.Remove(name)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Dress set removed.")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void UnsetDress(string name)

        {

            dressSets.Remove(name);

            SystemMessage("Dress set removed.");

        }
```

<a id="helper-44a32e59a82edc3f"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseAbility`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `abilityId`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5892`.

`public int UseAbility(int abilityId)`

**Resultado:** `int`.

**Resultado:** `bridge.UseAbility(abilityId)`.

**Llamadas:** `bridge.UseAbility`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`](ES-Runtime-Helpers-6#helper-64cbbf3b72112897): `bridge.UseAbility(abilityId)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int UseAbility(int abilityId) => bridge.UseAbility(abilityId);
```

<a id="helper-488264956963e523"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseSkillAtTarget`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `skillName`, `target`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5773`.

`public int UseSkillAtTarget(InjectionValue skillName, InjectionValue target)`

**Resultado:** `int`.

**Resultado:** `0`; `1`.

**Llamadas:** `ConvertSkillName`, `skillName.ToString`, `SystemMessage`, `GetObject`, `WaitTargetObject`, `bridge.UseSkill`, `bridge.CancelTarget`, `Timer`.

**Condiciones:** `!skillId.HasValue`; `targetSerial <= 0`; `accepted == 0`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ConvertSkillName`](ES-Runtime-Helpers-A#helper-ab22aefe4ec5e8b7): `ConvertSkillName(skillName.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `skillName.ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Unknown action skill name")`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(target)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.UseSkill: invalid target.")`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](ES-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(targetSerial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseSkill`](ES-Runtime-Helpers-D#helper-de012349ac43ec5f): `bridge.UseSkill(skillId.Value)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTarget`](ES-Runtime-Helpers-9#helper-9022a5fcc749b807): `bridge.CancelTarget()`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](ES-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int UseSkillAtTarget(InjectionValue skillName, InjectionValue target)

        {

            int? skillId = ConvertSkillName(skillName.ToString());

            if (!skillId.HasValue)

            {

                SystemMessage("Unknown action skill name");

                return 0;

            }



            int targetSerial = GetObject(target);

            if (targetSerial <= 0)

            {

                SystemMessage("UO.UseSkill: invalid target.");

                return 0;

            }



            // Target must be trapped before the skill packet/request is emitted.

            WaitTargetObject(targetSerial);

            int accepted = bridge.UseSkill(skillId.Value);

            if (accepted == 0)

            {

                bridge.CancelTarget();

                return 0;

            }

            ticksSkill = Timer();

            return 1;

        }
```

<a id="helper-4664712bde2ea54b"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseType`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `type`, `color`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3973`.

`public int UseType(string type, int color)`

**Resultado:** `int`.

**Resultado:** `UseType(ResolveType(type), color)`.

**Llamadas:** `UseType`, `ResolveType`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](ES-Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(ResolveType(type), color)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int UseType(string type, int color) => UseType(ResolveType(type), color);
```

<a id="helper-4765b1a464e17a90"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `id`, `type`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4241`.

`public void WaitTargetObjectType(InjectionValue id, InjectionValue type)`

**Resultado:** `void`.

**Llamadas:** `WaitTargetObjectType`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType`](ES-Runtime-Helpers-8#helper-8cc3fe90ea182ad3): `WaitTargetObjectType(id, type, new InjectionValue(-1))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObjectType(InjectionValue id, InjectionValue type)

            => WaitTargetObjectType(id, type, new InjectionValue(-1));
```

<a id="helper-4cb2d937f897bccb"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetType`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `type`, `color`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4216`.

`public void WaitTargetType(int type, int color)`

**Resultado:** `void`.

**Llamadas:** `bridge.FindType`, `SystemMessage`, `bridge.CancelNextTarget`, `bridge.WaitTargetObject`.

**Condiciones:** `item <= 0`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](ES-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(type, color, bridge.Backpack, -1, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No item found. Next target request will be canceled")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelNextTarget`](ES-Runtime-Helpers-1#helper-144c9f8a441eb698): `bridge.CancelNextTarget()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](ES-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(item)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](ES-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetType(int type, int color)

        {

            var item = bridge.FindType(type, color, bridge.Backpack, -1, true);

            if (item <= 0)

            {

                SystemMessage("No item found. Next target request will be canceled");

                bridge.CancelNextTarget();

            }

            else

                bridge.WaitTargetObject(item);

        }
```

<a id="helper-4e33d14c3de6e531"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `delay`, `menuCount`, `blockMenu`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3311`.

`public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu)`

**Resultado:** `int`.

**Resultado:** `WaitingForMenu(delay, menuCount, blockMenu, new InjectionValue(string.Empty), InjectionValue.Zero)`.

**Llamadas:** `WaitingForMenu`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](ES-Runtime-Helpers-6#helper-60bebe6b17e89fb4): `WaitingForMenu(delay, menuCount, blockMenu, new InjectionValue(string.Empty), InjectionValue.Zero)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu) => WaitingForMenu(delay, menuCount, blockMenu, new InjectionValue(string.Empty), InjectionValue.Zero);
```

<a id="helper-4dcc541a5551130a"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [AddUserStatic]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:815`.

`values`

**Resultado:** `values`.

**Llamadas:** `AddUserStatic`, `NumberConversions.ToInt`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.AddUserStatic`](ES-Runtime-Helpers-2#helper-2a732a826c4f3400): `AddUserStatic( NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5]))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[2])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[3])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[4])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[5])`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(AddUserStatic(

                    NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]),

                    NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5])))
```

<a id="helper-40c20bfd791b7655"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [ClearClassMask]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:38`.

`args`

**Resultado:** `args`.

**Resultado:** `new InjectionValue(ClearClassMask(ReadClassName(args[0])))`.

**Llamadas:** `ClearClassMask`, `ReadClassName`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ClearClassMask`](ES-Runtime-Helpers-0#helper-05e4c63b67c51d20): `ClearClassMask(ReadClassName(args[0]))`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadClassName`](ES-Runtime-Helpers-F#helper-f745a2499208f808): `ReadClassName(args[0])`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(ClearClassMask(ReadClassName(args[0])))
```

<a id="helper-4bfb8e5a4900a6cd"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [FindType]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:418`.

`values`

**Resultado:** `values`.

**Resultado:** `CompactFindTypeExtended(values)`.

**Llamadas:** `CompactFindTypeExtended`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](ES-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a id="helper-431cdec450491481"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Frozen]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1063`.

`serial`

**Resultado:** `serial`.

**Resultado:** `bridge.GetLocked(serial)`.

**Llamadas:** `bridge.GetLocked`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](ES-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

<a id="helper-417c2f66cdb83cef"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetNotoriety]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1057`.

**Resultado:** `bridge.GetNotoriety(bridge.Self)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](ES-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetNotoriety(bridge.Self)
```

<a id="helper-4dfec3eef4a41a42"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalyzed]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1063`.

`serial`

**Resultado:** `serial`.

**Resultado:** `bridge.GetLocked(serial)`.

**Llamadas:** `bridge.GetLocked`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](ES-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

<a id="helper-4d4178d005117dde"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPoisonResist]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1045`.

**Resultado:** `bridge.PoisonResistance`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](ES-Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.PoisonResistance
```

<a id="helper-4469d9c3922925cf"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsHidden]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1061`.

`serial`

**Resultado:** `serial`.

**Resultado:** `bridge.Hidden(serial)`.

**Llamadas:** `bridge.Hidden`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](ES-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(serial)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Hidden(serial)
```

<a id="helper-48cbd977f7ddfd97"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:754`.

`values`

**Resultado:** `values`.

**Resultado:** ``.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ES-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a id="helper-459ab911d199795e"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Z]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1055`.

**Resultado:** `bridge.GetZ(bridge.Self)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](ES-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetZ(bridge.Self)
```

<a id="helper-4f59834924636595"></a>
## `InjectionScript.Runtime.InjectionRuntime.TryHandleLegacyConsoleCommand`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `command`, `args`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeConsoleDispatch.cs:43`.

`private bool TryHandleLegacyConsoleCommand(string command, string[] args)`

**Resultado:** `bool`.

**Resultado:** `true`; `false`.

**Llamadas:** `command.ToLowerInvariant`, `bridge.RequestInteractiveHideTarget`, `bridge.ClientHide`, `ToConsoleValue`, `Api.UO.UseSkillAtTarget`, `Api.UO.UseSkill`, `Api.UO.MoveItem`, `Api.UO.GetX`.

**Condiciones:** `args.Length > 1`; `args.Length != 0`; `args.Length < 1 || args.Length > 2`; `args.Length == 0`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveHideTarget`](ES-Runtime-Helpers-B#helper-bfd98aef92996327): `bridge.RequestInteractiveHideTarget()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`](ES-Runtime-Helpers-2#helper-207c56325672a43e): `bridge.ClientHide(ToConsoleValue(args[0]).Integer)`.
- [`InjectionScript.Runtime.InjectionRuntime.ToConsoleValue`](ES-Runtime-Helpers-C#helper-c19541b157b986d7): `ToConsoleValue(args[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.UseSkillAtTarget`](ES-Runtime-Helpers-4#helper-488264956963e523): `Api.UO.UseSkillAtTarget(new InjectionValue("Poisoning"), new InjectionValue(args[0]))`.
- [`InjectionScript.Runtime.InjectionApiUO.UseSkill`](ES-Runtime-Helpers-3#helper-3ebd18055033b48c): `Api.UO.UseSkill("Poisoning")`.
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](ES-Runtime-Helpers-C#helper-c6ff602978ef5c0f): `Api.UO.MoveItem(item, new InjectionValue(0), new InjectionValue("ground"), new InjectionValue(Api.UO.GetX()), new InjectionValue(Api.UO.GetY()), new InjectionValue(Api.UO.GetZ()))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](ES-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `Api.UO.GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](ES-Runtime-Helpers-2#helper-20df63e0a5a77e91): `Api.UO.GetY()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](ES-Runtime-Helpers-7#helper-7c2c437d03dd3523): `Api.UO.GetZ()`.
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](ES-Runtime-Helpers-9#helper-9e425a6d23b4daea): `Api.UO.SetReceivingContainer(args.Length > 0 ? args[0] : "lastobject")`.
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](ES-Runtime-Helpers-6#helper-6e1579df57826268): `Api.UO.UnsetReceivingContainer()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveGrabTarget`](ES-Runtime-Helpers-9#helper-94efdc1846dbdcf6): `bridge.RequestInteractiveGrabTarget()`.
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](ES-Runtime-Helpers-2#helper-2a5f4d88b41ec552): `Api.UO.Grab(1, args[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](ES-Runtime-Helpers-2#helper-2a5f4d88b41ec552): `Api.UO.Grab(NumberConversions.ToInt(args[0]), args[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(args[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](ES-Runtime-Helpers-7#helper-747b55d2b75aa6dd): `Api.UO.Grab(new InjectionValue(args[0]), new InjectionValue(args[1]), new InjectionValue(args[2]))`.
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](ES-Runtime-Helpers-5#helper-567496b6d9607570): `Api.UO.Grab(new InjectionValue(args[0]), new InjectionValue(args[1]), new InjectionValue(args[2]), new InjectionValue(args[3]))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetLast`](ES-Runtime-Helpers-E#helper-eda7eea71c434f7f): `bridge.TargetLast()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AttackLast`](ES-Runtime-Helpers-3#helper-3762872d9bf17b0c): `bridge.AttackLast()`.
- [`InjectionScript.Runtime.InjectionApiUO.UnsetArm`](ES-Runtime-Helpers-E#helper-e9e9969b9c5d6118): `Api.UO.UnsetArm(args.Length > 0 ? args[0] : "default")`.
- [`InjectionScript.Runtime.InjectionApiUO.UnsetDress`](ES-Runtime-Helpers-4#helper-49cbd857b7f6fb4b): `Api.UO.UnsetDress(args.Length > 0 ? args[0] : "default")`.
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](ES-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Api.UO.Unequip("Hat")`.
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](ES-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Api.UO.Unequip("Ring")`.
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](ES-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Api.UO.Unequip("Ear")`.
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](ES-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Api.UO.Unequip("Neck")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](ES-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print(Api.UO.GetProfile(new InjectionValue(args.Length > 0 ? args[0] : "lasttarget")))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](ES-Runtime-Helpers-B#helper-b2188aa159bbcf8f): `Api.UO.GetProfile(new InjectionValue(args.Length > 0 ? args[0] : "lasttarget"))`.
- [`InjectionScript.Runtime.InjectionApiUO.UseFromGround`](ES-Runtime-Helpers-E#helper-e10d286d9d9c23d5): `Api.UO.UseFromGround(ToConsoleValue(args[0]), ToConsoleValue(args[1]))`.
- [`InjectionScript.Runtime.InjectionRuntime.ToConsoleValue`](ES-Runtime-Helpers-C#helper-c19541b157b986d7): `ToConsoleValue(args[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.UseFromGround`](ES-Runtime-Helpers-7#helper-7c3322fdf58085fd): `Api.UO.UseFromGround(ToConsoleValue(args[0]))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](ES-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print("ClassicUO — Bad Newbie & C# Scripts IDE")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](ES-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print("Native UO commands are available through UO.Exec and UO.*. Use C# scripts in Autoload.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](ES-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print($"{command}: obsolete native-client patch; ClassicUO does not require it.")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private bool TryHandleLegacyConsoleCommand(string command, string[] args)
        {
            string name = command.ToLowerInvariant();
            // Reject extra arguments before side effects. These legacy handlers
            // otherwise read only their first argument and silently discard the rest.
            switch (name)
            {
                case "poison": case "drophere": case "setcatchbag":
                case "unsetarm": case "unsetdress": case "reqprofile":
                    if (args.Length > 1)
                        throw new NativeSubrutineException($"Usage: {command} [value]");
// …
                    if (args.Length != 0)
                        throw new NativeSubrutineException($"Usage: {command}");
// …
                    if (args.Length < 1 || args.Length > 2)
                        throw new NativeSubrutineException("Usage: usefromground type [color]");
// …
                    if (args.Length > 1)
                        throw new NativeSubrutineException("Usage: hide [serial]");
                    if (args.Length == 0)
// …
                    return true;
// …
                    if (args.Length > 0)
// …
                    return true;
// …
                    return true;
// …
                    return true;
// …
                    return true;
// …
                    if (args.Length == 0)
// …
                        if (bridge.RequestInteractiveGrabTarget() == 0)
                            throw new NativeSubrutineException("grab without an object is available only as an interactive game-window command.");
// …
                    else if (args.Length == 1)
// …
                    else if (args.Length == 2)
// …
                    else if (args.Length == 3)
// …
                    else if (args.Length == 4)
// …
                        throw new NativeSubrutineException("Usage: grab [object] or grab amount object [container [timeout]]");
// …
                    return true;
// …
                    if (args.Length != 0)
                        throw new NativeSubrutineException("Usage: lasttarget");
// …
                    return true;
// …
                    if (args.Length != 0)
                        throw new NativeSubrutineException("Usage: attacklast");
// …
                    return true;
// …
```

El archivo de origen contiene el código completo; siguen extractos exactos.
