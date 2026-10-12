[uk](Runtime-Helpers-4) · [ru](RU-Runtime-Helpers-4) · [en](EN-Runtime-Helpers-4) · [de](DE-Runtime-Helpers-4) · [fr](FR-Runtime-Helpers-4) · [it](IT-Runtime-Helpers-4) · [es](ES-Runtime-Helpers-4) · [zh-tw](ZH-TW-Runtime-Helpers-4) · [ja](JA-Runtime-Helpers-4) · [ko](KO-Runtime-Helpers-4)

# Fonctions auxiliaires 4

Code interne de l’implémentation ; ce n’est pas un script autonome.

<a id="helper-4e1b1aa3fcc543de"></a>
## `ClassicUO.CSharp.CSharpCallbacks.EventName`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `value`

**Source:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:330`.

`private static string EventName(object? value)`

**Résultat:** `string`.

**Résultat:** `name.StartsWith("ev", StringComparison.OrdinalIgnoreCase) ? name[2..] : name`.

**Appels:** `(Convert.ToString(value) ?? "").Trim`, `Convert.ToString`, `name.StartsWith`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private static string EventName(object? value)
    {
        string name = (Convert.ToString(value) ?? "").Trim();
        return name.StartsWith("ev", StringComparison.OrdinalIgnoreCase) ? name[2..] : name;
    }
```

<a id="helper-44b170b4329ed744"></a>
## `ClassicUO.Game.GameActions.Print`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `world`, `entity`, `message`, `hue`, `type`, `font`, `unicode`

**Source:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:510`.

`public static void Print(
            World world,
            Entity entity,
            string message,
            ushort hue = 946,
            MessageType type = MessageType.Regular,
            byte font = 3,
            bool unicode = true
        )`

**Résultat:** `void`.

**Appels:** `NormalizeLocalDisplayFont`, `world.MessageManager.HandleMessage`.

**Appels:**
- [`ClassicUO.Game.GameActions.NormalizeLocalDisplayFont`](FR-Runtime-Helpers-D#helper-de5905c7df93a0ae): `NormalizeLocalDisplayFont(message, ref font, ref unicode)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `isLootable`

**Source:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:569`.

`public static void RequestPartyLootState(bool isLootable)`

**Résultat:** `void`.

**Appels:** `Socket.Send_PartyChangeLootTypeRequest`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public static void RequestPartyLootState(bool isLootable)
        {
            Socket.Send_PartyChangeLootTypeRequest(isLootable);
        }
```

<a id="helper-4b7402d2aadcd519"></a>
## `ClassicUO.Game.GameActions.UseSkill`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:822`.

`public static void UseSkill(int index)`

**Résultat:** `void`.

**Appels:** `Socket.Send_UseSkill`.

**Conditions:** `index >= 0`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `enabled`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:586`.

`public void AlwaysRun(int enabled)`

**Résultat:** `void`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (ProfileManager.CurrentProfile == null) { Error("UO.AlwaysRun: no active profile"); return; } ProfileManager.CurrentProfile.AlwaysRun = enabled != 0; ProfileManager.SaveCurrentProfile(); })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (ProfileManager.CurrentProfile == null) { Error("UO.AlwaysRun: no active profile"); return; } ProfileManager.CurrentProfile.AlwaysRun = enabled != 0; ProfileManager.SaveCurrentProfile(); })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](FR-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.AlwaysRun: no active profile")`.
- [`ClassicUO.Configuration.ProfileManager.SaveCurrentProfile`](FR-Runtime-Helpers-9#helper-9be8ea55ee371758): `ProfileManager.SaveCurrentProfile()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `x`, `y`, `predicate`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3882`.

`private bool AnyTileAt(int x, int y, Func<GameObject, bool> predicate)`

**Résultat:** `bool`.

**Résultat:** `false`; `true`.

**Appels:** `_world.Map.GetTile`, `predicate`.

**Conditions:** `_world.Map == null`; `predicate(tile)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1788`.

`public void BookClearText()`

**Résultat:** `void`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ISessionBook book = GetOpenBook(); if (book == null) { Error("UO.BookClearText: no open book."); return; } if (!book.YokoTryClearText()) Error("UO.BookClearText: the open book is read-only."); })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ISessionBook book = GetOpenBook(); if (book == null) { Error("UO.BookClearText: no open book."); return; } if (!book.YokoTryClearText()) Error("UO.BookClearText: the open book is read-only."); })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetOpenBook`](FR-Runtime-Helpers-0#helper-04a957769c196b55): `GetOpenBook()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](FR-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.BookClearText: no open book.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](FR-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.BookClearText: the open book is read-only.")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `title`, `author`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1767`.

`public void BookSetHeader(string title, string author)`

**Résultat:** `void`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ISessionBook book = GetOpenBook(); if (book == null) { Error("UO.BookSetHeader: no open book."); return; } if (!book.YokoTrySetHeader(title, author)) Error("UO.BookSetHeader: the open book is read-only or cannot be edited."); })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ISessionBook book = GetOpenBook(); if (book == null) { Error("UO.BookSetHeader: no open book."); return; } if (!book.YokoTrySetHeader(title, author)) Error("UO.BookSetHeader: the open book is read-only or cannot be edited."); })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetOpenBook`](FR-Runtime-Helpers-0#helper-04a957769c196b55): `GetOpenBook()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](FR-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.BookSetHeader: no open book.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](FR-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.BookSetHeader: the open book is read-only or cannot be edited.")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:622`.

`public int CanChangeName(int id)`

**Résultat:** `int`.

**Résultat:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsRenamable == true ? 1 : 0)`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsRenamable == true ? 1 : 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsRenamable == true ? 1 : 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.World.Get`](FR-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int CanChangeName(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsRenamable == true ? 1 : 0);
```

<a id="helper-475068583e9a6c9f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTrade`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `tradeNumber`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:272`.

`public int CancelTrade(int tradeNumber)`

**Résultat:** `int`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ISessionTrade gump = FindNumberedTrade(tradeNumber); if (gump == null) return 0; // The session trade owns cancellation, independently of its view. gump.Dispose(); return 1; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ISessionTrade gump = FindNumberedTrade(tradeNumber); if (gump == null) return 0; // The session trade owns cancellation, independently of its view. gump.Dispose(); return 1; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindNumberedTrade`](FR-Runtime-Helpers-5#helper-5bafb347c49475d6): `FindNumberedTrade(tradeNumber)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:694`.

`public void ClearMenuHooks()`

**Résultat:** `void`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(_manager.ClearMenuHooks)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(_manager.ClearMenuHooks)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void ClearMenuHooks() => Invoke(_manager.ClearMenuHooks);
```

<a id="helper-40ed9d7a0d4279ba"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientWindow::MatchesType`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `gump`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2865`.

`bool MatchesType(Gump gump)`

**Résultat:** `bool`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `group`, `value`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3499`.

`public string[] ConvertTileFlags(int group, long value)`

**Résultat:** `string[]`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (group != 1 && group != 2) return Array.Empty<string>(); ulong flags = unchecked((ulong)value); return Enum.GetValues<TileFlag>() .Where(flag => flag != 0 && (flags & (ulong)flag) == (ulong)flag) .Select(flag => flag.ToString()) .ToArray(); })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (group != 1 && group != 2) return Array.Empty<string>(); ulong flags = unchecked((ulong)value); return Enum.GetValues<TileFlag>() .Where(flag => flag != 0 && (flags & (ulong)flag) == (ulong)flag) .Select(flag => flag.ToString()) .ToArray(); })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `enabled`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3280`.

`public void EnableMove(bool enabled)`

**Résultat:** `void`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void EnableMove(bool enabled) => State.MoveEnabled = enabled;
```

<a id="helper-43e7c07e39ca820d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindAtCoord`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `x`, `y`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2671`.

`public int FindAtCoord(int x, int y)`

**Résultat:** `int`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ResetFindResults(); IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList); if (_world.Player == null || _world.Player.IsDestroyed || (uint)x > ushort.MaxValue || (uint)y > ushort.MaxValue) return 0; foreach (Item item in _world.Items.Values) { // Contained/equipped items store gump or equipment coordinates, // which must never match a query for a world cell. if (item.OnGround && !item.IsDestroyed && item.X == x && item.Y == y && !State.IgnoredSerials.Contains(unchecked((int)item.Serial)) && !ignoredTypes.Matches(item.Graphic, item.Hue)) RegisterFound(item); } foreach (Mobile mobile in _world.Mobiles.Values) { if (!mobile.IsDestroyed && mobile.X == x && mobile.Y == y && !State.IgnoredSerials.Contains(unchecked((int)mobile.Serial)) && !ignoredTypes.Matches(mobile.Graphic, mobile.Hue)) RegisterFound(mobile); } return _findItem; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ResetFindResults(); IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList); if (_world.Player == null || _world.Player.IsDestroyed || (uint)x > ushort.MaxValue || (uint)y > ushort.MaxValue) return 0; foreach (Item item in _world.Items.Values) { // Contained/equipped items store gump or equipment coordinates, // which must never match a query for a world cell. if (item.OnGround && !item.IsDestroyed && item.X == x && item.Y == y && !State.IgnoredSerials.Contains(unchecked((int)item.Serial)) && !ignoredTypes.Matches(item.Graphic, item.Hue)) RegisterFound(item); } foreach (Mobile mobile in _world.Mobiles.Values) { if (!mobile.IsDestroyed && mobile.X == x && mobile.Y == y && !State.IgnoredSerials.Contains(unchecked((int)mobile.Serial)) && !ignoredTypes.Matches(mobile.Graphic, mobile.Hue)) RegisterFound(mobile); } return _findItem; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResetFindResults`](FR-Runtime-Helpers-D#helper-de55ff118ec40d75): `ResetFindResults()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](FR-Runtime-Helpers-B#helper-b4cf216551555e4d): `RegisterFound(item)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](FR-Runtime-Helpers-2#helper-227b0c9a630ec160): `RegisterFound(item)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](FR-Runtime-Helpers-B#helper-b4cf216551555e4d): `RegisterFound(mobile)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](FR-Runtime-Helpers-2#helper-227b0c9a630ec160): `RegisterFound(mobile)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `entity`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1033`.

`private static string FormatObjectInfo(Entity entity)`

**Résultat:** `string`.

**Appels:** `entity.GetType`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:227`.

`public int GetDistance(int id)`

**Résultat:** `int`.

**Résultat:** `WithEntity(id, e => e.Distance)`.

**Appels:** `WithEntity`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WithEntity`](FR-Runtime-Helpers-0#helper-06e8b3836a504850): `WithEntity(id, e => e.Distance)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetDistance(int id) => WithEntity(id, e => e.Distance);
```

<a id="helper-47e84a41a8f0c276"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:201`.

`public int GetFindVertical()`

**Résultat:** `int`.

**Résultat:** `State.FindVertical`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetFindVertical() => State.FindVertical;
```

<a id="helper-4f25c3323732446c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeContainer`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `tradeNumber`, `containerNumber`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:249`.

`public int GetTradeContainer(int tradeNumber, int containerNumber)`

**Résultat:** `int`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ISessionTrade gump = FindNumberedTrade(tradeNumber); return containerNumber == 1 ? (int)(gump?.ID1 ?? 0) : containerNumber == 2 ? (int)(gump?.ID2 ?? 0) : 0; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ISessionTrade gump = FindNumberedTrade(tradeNumber); return containerNumber == 1 ? (int)(gump?.ID1 ?? 0) : containerNumber == 2 ? (int)(gump?.ID2 ?? 0) : 0; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindNumberedTrade`](FR-Runtime-Helpers-5#helper-5bafb347c49475d6): `FindNumberedTrade(tradeNumber)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:620`.

`public int GetYellowBar(int id)`

**Résultat:** `int`.

**Résultat:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsYellowHits == true ? 1 : 0)`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsYellowHits == true ? 1 : 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsYellowHits == true ? 1 : 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.World.Get`](FR-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetYellowBar(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsYellowHits == true ? 1 : 0);
```

<a id="helper-4279efbf302dcf28"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:582`.

`public int Hidden(int id)`

**Résultat:** `int`.

**Résultat:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0)`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.World.Get`](FR-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Hidden(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0);
```

<a id="helper-44f3cc04fa63cc80"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsActiveSpell`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `spellId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2467`.

`public int IsActiveSpell(int spellId)`

**Résultat:** `int`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => spellId > 0 && spellId <= ushort.MaxValue && _world.ActiveSpellIcons.IsActive((ushort)spellId) ? 1 : 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => spellId > 0 && spellId <= ushort.MaxValue && _world.ActiveSpellIcons.IsActive((ushort)spellId) ? 1 : 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int IsActiveSpell(int spellId) => Invoke(() =>

            spellId > 0 && spellId <= ushort.MaxValue && _world.ActiveSpellIcons.IsActive((ushort)spellId) ? 1 : 0);
```

<a id="helper-4f578f760acfda3b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItem`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `id`, `amount`, `targetContainerId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1140`.

`public int MoveItem(int id, int amount, int targetContainerId)`

**Résultat:** `int`.

**Résultat:** `moved ? 1 : 0`.

**Appels:** `Invoke`, `Wait`.

**Conditions:** `moved && State.GrabDelay > 0`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { // Keep the implicit grab-bag default for bridge callers, but never // silently redirect an explicitly requested missing destination. int destination = targetContainerId; if (destination == 0) destination = (int)(ProfileManager.CurrentProfile?.GrabBagSerial ?? 0); if (destination == 0) destination = (int)(_world.Player?.FindItemByLayer(Layer.Backpack)?.Serial ?? 0); return destination != 0 && TryMoveItemRequest(id, amount, destination, -1, -1, 0); })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { // Keep the implicit grab-bag default for bridge callers, but never // silently redirect an explicitly requested missing destination. int destination = targetContainerId; if (destination == 0) destination = (int)(ProfileManager.CurrentProfile?.GrabBagSerial ?? 0); if (destination == 0) destination = (int)(_world.Player?.FindItemByLayer(Layer.Backpack)?.Serial ?? 0); return destination != 0 && TryMoveItemRequest(id, amount, destination, -1, -1, 0); })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TryMoveItemRequest`](FR-Runtime-Helpers-6#helper-6b38f21c5f61455d): `TryMoveItemRequest(id, amount, destination, -1, -1, 0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](FR-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `Wait(State.GrabDelay)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `layer`, `mobileId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:268`.

`public int ObjAtLayerEx(int layer, int mobileId)`

**Résultat:** `int`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => layer > (int)Layer.Invalid && layer <= (int)Layer.Bank ? (int)((_world.Get(unchecked((uint)mobileId)) as Mobile)?.FindItemByLayer((Layer)layer)?.Serial ?? 0) : 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => layer > (int)Layer.Invalid && layer <= (int)Layer.Bank ? (int)((_world.Get(unchecked((uint)mobileId)) as Mobile)?.FindItemByLayer((Layer)layer)?.Serial ?? 0) : 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.World.Get`](FR-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)mobileId))`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int ObjAtLayerEx(int layer, int mobileId) => Invoke(() =>

            layer > (int)Layer.Invalid && layer <= (int)Layer.Bank

                ? (int)((_world.Get(unchecked((uint)mobileId)) as Mobile)?.FindItemByLayer((Layer)layer)?.Serial ?? 0)

                : 0);
```

<a id="helper-4dd2b45d8ec7b8b8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyDeclineInvite`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1549`.

`public void PartyDeclineInvite()`

**Résultat:** `void`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Party.Inviter == 0) return; NetClient.Socket.Send_PartyDecline(_world.Party.Inviter); _world.Party.Inviter = 0; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Party.Inviter == 0) return; NetClient.Socket.Send_PartyDecline(_world.Party.Inviter); _world.Party.Inviter = 0; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `msg`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1826`.

`public void Print(string msg)`

**Résultat:** `void`.

**Appels:** `PrintClientMessage`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintClientMessage`](FR-Runtime-Helpers-9#helper-96ad213a51cad3f5): `PrintClientMessage(DEFAULT_SCRIPT_PRINT_HUE, msg)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Print(string msg) => PrintClientMessage(DEFAULT_SCRIPT_PRINT_HUE, msg);
```

<a id="helper-4ae64a5b7df51418"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReportStatus`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `text`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:126`.

`private void ReportStatus(string text)`

**Résultat:** `void`.

**Appels:** `_manager.SetStatus`.

**Appels:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.SetStatus`](FR-Runtime-Helpers-6#helper-6b9eab740c7de9ea): `_manager.SetStatus(text, _scriptKey)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private void ReportStatus(string text) => _manager.SetStatus(text, _scriptKey);
```

<a id="helper-40bf33ad295e7cf3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SkillBaseVal`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `skillId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2079`.

`public int SkillBaseVal(int skillId)`

**Résultat:** `int`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { int index = skillId - 1; return _world.Player?.Skills != null && index >= 0 && index < _world.Player.Skills.Length ? _world.Player.Skills[index].BaseFixed : 0; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { int index = skillId - 1; return _world.Player?.Skills != null && index >= 0 && index < _world.Player.Skills.Length ? _world.Player.Skills[index].BaseFixed : 0; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `skillId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2072`.

`public int SkillVal(int skillId)`

**Résultat:** `int`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { int index = skillId - 1; return _world.Player?.Skills != null && index >= 0 && index < _world.Player.Skills.Length ? _world.Player.Skills[index].ValueFixed : 0; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { int index = skillId - 1; return _world.Player?.Skills != null && index >= 0 && index < _world.Player.Skills.Length ? _world.Player.Skills[index].ValueFixed : 0; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1797`.

`public void TextClear()`

**Résultat:** `void`.

**Appels:** `_textWindow.Clear`, `Invoke`.

**Conditions:** `_textWindowOpen`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => YokoTextWindowGump.Show(_world, _textWindow))`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => YokoTextWindowGump.Show(_world, _textWindow))`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.UI.Gumps.YokoTextWindowGump.Show`](FR-Runtime-Helpers-3#helper-30ca52745a44fe4b): `YokoTextWindowGump.Show(_world, _textWindow)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1444`.

`public void UseSecondaryAbility()`

**Résultat:** `void`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.UseSecondaryAbility(_world))`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.UseSecondaryAbility(_world))`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.GameActions.UseSecondaryAbility`](FR-Runtime-Helpers-B#helper-b9fcdf6fcf0df505): `GameActions.UseSecondaryAbility(_world)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void UseSecondaryAbility() => Invoke(() => GameActions.UseSecondaryAbility(_world));
```

<a id="helper-4cef1158a04f6ad1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseType`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `type`, `color`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:817`.

`public int UseType(int type, int color)`

**Résultat:** `int`.

**Résultat:** `id`.

**Appels:** `FindType`, `UseObject`.

**Conditions:** `id != 0`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](FR-Runtime-Helpers-0#helper-045e1b40d9b8d484): `FindType(type, color, -1, State.FindDistance, true)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](FR-Runtime-Helpers-7#helper-712e0fa86f80746d): `UseObject(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `parameters`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3126`.

`public void WaitMenu(params string[] parameters)`

**Résultat:** `void`.

**Appels:** `_manager.AddMenuHook`.

**Conditions:** `parameters == null`.

**Appels:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.AddMenuHook`](FR-Runtime-Helpers-0#helper-0ce17ebbc2147ae8): `_manager.AddMenuHook(parameters[i], parameters[i + 1], false)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:171`.

`public int WorldNumber`

**Résultat:** `int`.

**Résultat:** `Invoke(() => _world.MapIndex)`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.MapIndex)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.MapIndex)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int WorldNumber => Invoke(() => _world.MapIndex);
```

<a id="helper-4c86e11fb38a9bef"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.AddUserStatic`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `id`, `graphic`, `x`, `y`, `z`, `hue`, `map`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:783`.

`internal void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map)`

**Résultat:** `void`.

**Appels:** `Math.Clamp`.

**Conditions:** `id <= 0 || graphic < 0 || graphic > ushort.MaxValue || x < 0 || x > ushort.MaxValue
                || y < 0 || y > ushort.MaxValue || map < 0 || map > byte.MaxValue`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `selector`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoGumpAutomation.cs:75`.

`internal void ClearGumpAutomation(string selector = null)`

**Résultat:** `void`.

**Appels:** `_gumpAutoControls.RemoveAll`, `_gumpAutoButtons.RemoveAll`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:2813`.

`internal int GetScriptState(int index)`

**Résultat:** `int`.

**Résultat:** `script == null ? 0 : script.IsPaused ? 2 : 1`.

**Appels:** `ElementAt`, `RunningScripts`.

**Appels:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.ElementAt`](FR-Runtime-Helpers-A#helper-ab38093cb8f57230): `ElementAt(RunningScripts(), index)`.
- [`ClassicUO.Game.Managers.YokoInjectionManager.RunningScripts`](FR-Runtime-Helpers-5#helper-5a80738326fc1656): `RunningScripts()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
internal int GetScriptState(int index)
        {
            YokoRunningScript script = ElementAt(RunningScripts(), index);
            return script == null ? 0 : script.IsPaused ? 2 : 1;
        }
```

<a id="helper-48ca1c395b352c73"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.IsRunning`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `key`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:2149`.

`public bool IsRunning(string key)`

**Résultat:** `bool`.

**Appels:** `FindProcedure`, `_running.TryGetValue`.

**Appels:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.FindProcedure`](FR-Runtime-Helpers-D#helper-d3eae68c6c4c13a8): `FindProcedure(key)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/Gump.cs:53`.

`public override void Dispose()`

**Résultat:** `void`.

**Appels:** `state.Dispose`, `World.Items.Get`, `base.Dispose`.

**Conditions:** `SessionState is { } state`; `it != null && it.Opened`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `value`, `wordIndex`, `delimiter`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs:42`.

`private static string GetWord(string value,int wordIndex,string delimiter)`

**Résultat:** `string`.

**Résultat:** `wordIndex>=0&&wordIndex<words.Length?words[wordIndex]:string.Empty`.

**Appels:** `SplitWords`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApi.SplitWords`](FR-Runtime-Helpers-6#helper-64929a41121b2aea): `SplitWords(value,delimiter)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private static string GetWord(string value,int wordIndex,string delimiter)
        {
            var words=SplitWords(value,delimiter);return wordIndex>=0&&wordIndex<words.Length?words[wordIndex]:string.Empty;
        }
```

<a id="helper-4166d51365284e2d"></a>
## `InjectionScript.Runtime.InjectionApiUO.CharPrint`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `color`, `msg`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5337`.

`public void CharPrint(int color, string msg)`

**Résultat:** `void`.

**Appels:** `CharPrint`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](FR-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(bridge.Self, color, msg)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int color, string msg) => CharPrint(bridge.Self, color, msg);
```

<a id="helper-49dc839cfccb5dba"></a>
## `InjectionScript.Runtime.InjectionApiUO.Click`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `name`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3916`.

`public void Click(InjectionValue name)`

**Résultat:** `void`.

**Appels:** `ObjectChecked`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ObjectChecked`](FR-Runtime-Helpers-E#helper-e3fd377b33eb7902): `ObjectChecked(name, id => Click(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.Click`](FR-Runtime-Helpers-C#helper-c3c0e744ec0ddecc): `Click(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Click(InjectionValue name) => ObjectChecked(name, id => Click(id));
```

<a id="helper-4dcd733ce7a28781"></a>
## `InjectionScript.Runtime.InjectionApiUO.CollectGumpButtons`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `values`, `buttons`, `depth`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3129`.

`private static void CollectGumpButtons(InjectionValue[] values, List<int> buttons, int depth = 0)`

**Résultat:** `void`.

**Appels:** `CollectGumpButtons`, `value.String.Contains`, `value.String.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                        .Select(part => new InjectionValue(part.Trim())).ToArray`, `value.String.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                        .Select`, `value.String.Split`, `buttons.Add`, `NumberConversions.ToInt`.

**Conditions:** `depth > 32`; `value.Kind == InjectionValueKind.Array`; `value.Kind == InjectionValueKind.String && (value.String.Contains('|') || value.String.Contains(','))`; `buttons.Count > 256`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.CollectGumpButtons`](FR-Runtime-Helpers-4#helper-4dcd733ce7a28781): `CollectGumpButtons(value.Array, buttons, depth + 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.CollectGumpButtons`](FR-Runtime-Helpers-4#helper-4dcd733ce7a28781): `CollectGumpButtons(value.String.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries) .Select(part => new InjectionValue(part.Trim())).ToArray(), buttons, depth + 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `name`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3623`.

`public string ContainerOf(InjectionValue name)`

**Résultat:** `string`.

**Résultat:** `"0xFFFFFFFF"`; `$"0x{containerId:X8}"`; `"0x00000000"`.

**Appels:** `TryGetObject`, `bridge.ContainerOf`.

**Conditions:** `TryGetObject(name, out int id)`; `containerId < 0`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](FR-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(name, out int id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf`](FR-Runtime-Helpers-6#helper-63d13feedcdef39f): `bridge.ContainerOf(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1784`.

**Résultat:** `new InjectionValue(liveText)`; `new InjectionValue(page < state.BookPages.Count ? state.BookPages[page] : string.Empty)`.

**Conditions:** `!string.IsNullOrEmpty(liveText)`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookGetPageText`](FR-Runtime-Helpers-B#helper-b3e14f363e684ee9): `bridge.BookGetPageText(pageNumber)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1996`.

**Résultat:** `new InjectionValue(bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty))`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](FR-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "changeprofile":

                    return new InjectionValue(bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty));
```

<a id="helper-496cd933fe013ff9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1385`.

**Résultat:** `new InjectionValue(bridge.FindQuantity())`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindQuantity`](FR-Runtime-Helpers-D#helper-d1fd026ba4599c59): `bridge.FindQuantity()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "findquantity": return new InjectionValue(bridge.FindQuantity());
```

<a id="helper-4b08700f5a626ef4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1540`.

**Résultat:** `new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray())`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`](FR-Runtime-Helpers-F#helper-f63415c959555d7e): `bridge.GetIgnoreList()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getignorelist":

                    return new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-423bfec096c42647"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1874`.

**Résultat:** `new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)))`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](FR-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](FR-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(Arg(0))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](FR-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(Arg(0))`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getplayerstatustext": return new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)));
```

<a id="helper-41bd3a14bc8cc243"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1579`.

**Résultat:** `new InjectionValue(bridge.GetSkillValue(Text(0), false, true))`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](FR-Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), false, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getskillcap": return new InjectionValue(bridge.GetSkillValue(Text(0), false, true));
```

<a id="helper-413947896508f798"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1583`.

**Résultat:** `new InjectionValue(bridge.GetStatLockState(Arg(0)))`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStatLockState`](FR-Runtime-Helpers-F#helper-f0be3ce657e88344): `bridge.GetStatLockState(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getstatlockstate": return new InjectionValue(bridge.GetStatLockState(Arg(0)));
```

<a id="helper-4d5a2ca7814a1250"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1428`.

`new []`

**Résultat:** `[]`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltipRecords`](FR-Runtime-Helpers-F#helper-f1fa2dac15e6c48d): `bridge.GetTooltipRecords(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1678`.

**Résultat:** `InjectionValue.Unit`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HelpRequest`](FR-Runtime-Helpers-F#helper-fd3c134a852fbffb): `bridge.HelpRequest()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "helprequest": bridge.HelpRequest(); return InjectionValue.Unit;
```

<a id="helper-4f9734a5644faf2e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1249`.

**Résultat:** `new InjectionValue(bridge.IsNpc(Arg(0)))`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsNpc`](FR-Runtime-Helpers-0#helper-00a76c3e63d68c20): `bridge.IsNpc(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "isnpc": return new InjectionValue(bridge.IsNpc(Arg(0)));
```

<a id="helper-4229dc78479af25d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1298`.

**Résultat:** `new InjectionValue(bridge.LastStatus)`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus`](FR-Runtime-Helpers-3#helper-39519c232bd67abc): `bridge.LastStatus`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "laststatus": return new InjectionValue(bridge.LastStatus);
```

<a id="helper-4af8e6f6754d7046"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1552`.

**Résultat:** `new InjectionValue(bridge.CanChangeName(Arg(0)))`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName`](FR-Runtime-Helpers-4#helper-44335a6fff696da5): `bridge.CanChangeName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "mobilecanberenamed": return new InjectionValue(bridge.CanChangeName(Arg(0)));
```

<a id="helper-4bd96a4eb4b62879"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1624`.

**Résultat:** `new InjectionValue(bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7)))`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItems`](FR-Runtime-Helpers-7#helper-7261a5608a571268): `bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(5)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(6)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(7)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "moveitems": return new InjectionValue(bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7)));
```

<a id="helper-4716b8fce85d4337"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1505`.

**Résultat:** `new InjectionValue(bridge.Race)`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Race`](FR-Runtime-Helpers-7#helper-7b5a3501085f9747): `bridge.Race`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "race": return new InjectionValue(bridge.Race);
```

<a id="helper-4fdf839bc9bfac86"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1768`.

`(removed) RemoveUserStatic(id)`

**Résultat:** `(removed)`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveUserStatic`](FR-Runtime-Helpers-3#helper-317327557b75a109): `bridge.RemoveUserStatic(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1586`.

**Résultat:** `InjectionValue.Unit`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestStats`](FR-Runtime-Helpers-C#helper-c9d10f51d414e453): `bridge.RequestStats(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "requeststats": bridge.RequestStats(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-4467855f6896290e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1979`.

**Résultat:** `InjectionValue.Unit`.

**Conditions:** `string.IsNullOrWhiteSpace(Text(1))`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](FR-Runtime-Helpers-F#helper-f1e1a34fe9b9b2fe): `SetEvent(arguments[0], InjectionValue.False)`.
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](FR-Runtime-Helpers-B#helper-bdda263848663aa6): `SetEvent(arguments[0], InjectionValue.True, InjectionValue.True, arguments[1])`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1680`.

**Résultat:** `InjectionValue.Unit`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UsePrimaryAbility`](FR-Runtime-Helpers-3#helper-300738f8b2e1d3f3): `bridge.UsePrimaryAbility()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "useprimaryability": bridge.UsePrimaryAbility(); return InjectionValue.Unit;
```

<a id="helper-4b1bdd32ce5382e1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1555`.

**Résultat:** `new InjectionValue(bridge.UseVirtue(Text(0)))`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseVirtue`](FR-Runtime-Helpers-F#helper-fc4696da57854248): `bridge.UseVirtue(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "usevirtue": return new InjectionValue(bridge.UseVirtue(Text(0)));
```

<a id="helper-42d052e9ec1072e3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3076`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "boxhack":

                case "fixtalk":

                case "fixwalk":

                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");

                    break;
```

<a id="helper-44f2ee4f5c0a76b4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2878`.

**Conditions:** `arguments.Length == 0`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.IgnoreReset`](FR-Runtime-Helpers-5#helper-54efd6ebcecd42b1): `IgnoreReset()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Clear`](FR-Runtime-Helpers-F#helper-f3810679ce130441): `state.IgnoreTypeLists.Clear()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](FR-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](FR-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3066`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.Say`](FR-Runtime-Helpers-7#helper-768e8e197d391cd4): `Say(arguments.Length > 0 ? arguments[0].ToString() : string.Empty)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "sayu": Say(arguments.Length > 0 ? arguments[0].ToString() : string.Empty); break;
```

<a id="helper-4d33b58c3cd2975f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2904`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(string.Join(" | ", bridge.GetShopList()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](FR-Runtime-Helpers-B#helper-b861abcc841afd40): `bridge.GetShopList()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "shop": SystemMessage(string.Join(" | ", bridge.GetShopList())); break;
```

<a id="helper-42d2b3d13c72f52c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3070`.

**Conditions:** `arguments.Length > 0`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](FR-Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject(arguments[0].ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.CancelTarget`](FR-Runtime-Helpers-1#helper-114c01138961e82b): `CancelTarget()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "target":

                    if (arguments.Length > 0) WaitTargetObject(arguments[0].ToString());

                    else CancelTarget();

                    break;
```

<a id="helper-4fd7b8a00bff2d01"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindAnyType`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `distanceValue`, `typeMask`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5042`.

`private int FindAnyType(InjectionValue distanceValue, InjectionValue typeMask)`

**Résultat:** `int`.

**Résultat:** `0`.

**Appels:** `ResolveCompactDistance`, `ParseTypeMask`, `bridge.GetIgnoreList`, `state.IgnoreTypeLists.FilterFor`, `bridge.GetMobiles()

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

**Conditions:** `types.Count == 0`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactDistance`](FR-Runtime-Helpers-6#helper-6cd9bbd8eee52d89): `ResolveCompactDistance(distanceValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.ParseTypeMask`](FR-Runtime-Helpers-F#helper-fa5b876104294249): `ParseTypeMask(typeMask)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`](FR-Runtime-Helpers-F#helper-f63415c959555d7e): `bridge.GetIgnoreList()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.FilterFor`](FR-Runtime-Helpers-D#helper-dab7f422de5f5bc2): `state.IgnoreTypeLists.FilterFor(state.SelectedIgnoreList)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`](FR-Runtime-Helpers-D#helper-df514fc24611d9e9): `bridge.GetMobiles()`.
- [`InjectionScript.Runtime.InjectionApiUO.MatchesIgnoredType`](FR-Runtime-Helpers-5#helper-54cfac5d381f68bc): `MatchesIgnoredType(id, ignoredTypes)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](FR-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](FR-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5178`.

`public int FindCount()`

**Résultat:** `int`.

**Résultat:** `bridge.FindCount()`.

**Appels:** `bridge.FindCount`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindCount`](FR-Runtime-Helpers-7#helper-79059a23d493a690): `bridge.FindCount()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int FindCount() => bridge.FindCount();
```

<a id="helper-4c39f6d71e8788ef"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `type`, `color`, `containerId`, `range`, `recursive`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4622`.

`public string FindType(int type, int color, int containerId, int range, bool recursive)`

**Résultat:** `string`.

**Résultat:** `string.Empty`; `NumberConversions.ToHex(result)`.

**Appels:** `bridge.FindType`, `NumberConversions.ToHex`.

**Conditions:** `result == 0`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](FR-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(type, color, containerId, range, recursive)`.
- [`InjectionScript.Runtime.NumberConversions.ToHex`](FR-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(result)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3619`.

`public string GetColor(InjectionValue id)`

**Résultat:** `string`.

**Résultat:** `NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)))`.

**Appels:** `NumberConversions.ToHex`, `bridge.GetColor`, `GetObject`.

**Appels:**
- [`InjectionScript.Runtime.NumberConversions.ToHex`](FR-Runtime-Helpers-6#helper-622a4c7af2221548): `NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](FR-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
```

<a id="helper-46bac35298d35e8b"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetDistance`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `id1`, `x2`, `y2`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3582`.

`public int GetDistance(InjectionValue id1, InjectionValue x2, InjectionValue y2)`

**Résultat:** `int`.

**Résultat:** `GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2))`.

**Appels:** `GetObject`, `bridge.GetX`, `bridge.GetY`, `GetDistance`, `NumberConversions.ToInt`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](FR-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(obj1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](FR-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(obj1)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetDistance`](FR-Runtime-Helpers-8#helper-8ed60f2ac11541bb): `GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x2)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(y2)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `gumpId`, `identifier`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3235`.

`public InjectionValue GetGump(int gumpId, string identifier)`

**Résultat:** `InjectionValue`.

**Résultat:** `GetGump(gumpId, identifier, -1)`.

**Appels:** `GetGump`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGump`](FR-Runtime-Helpers-9#helper-99db0597cb789c7d): `GetGump(gumpId, identifier, -1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetGump(int gumpId, string identifier) => GetGump(gumpId, identifier, -1);
```

<a id="helper-44f0788249c91f56"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetLocked`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3782`.

`public int GetLocked(InjectionValue id)`

**Résultat:** `int`.

**Résultat:** `bridge.GetLocked(GetObject(id))`.

**Appels:** `bridge.GetLocked`, `GetObject`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](FR-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetLocked(InjectionValue id) => bridge.GetLocked(GetObject(id));
```

<a id="helper-46d993294172dfa2"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `x`, `y`, `map`, `index`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6205`.

`public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue index)`

**Résultat:** `InjectionValue`.

**Résultat:** `new InjectionValue(Array.Empty<InjectionValue>())`.

**Appels:** `NumberConversions.ToInt`, `bridge.GetStaticTiles`, `Array.Empty<int>`, `Array.Empty<InjectionValue>`, `BuildWorldTileRecord`.

**Conditions:** `tileIndex < 0 || tileIndex >= statics.Length / 3`.

**Appels:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(y)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](FR-Runtime-Helpers-D#helper-dd71c8c75041b3cd): `bridge.GetStaticTiles(cellX, cellY, NumberConversions.ToInt(map))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(map)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldTileRecord`](FR-Runtime-Helpers-3#helper-326cd9f5f9963fb3): `BuildWorldTileRecord("static", 0, statics[offset], cellX, cellY, statics[offset + 1], statics[offset + 2], 1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `x`, `y`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6182`.

`public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y)`

**Résultat:** `InjectionValue`.

**Résultat:** `GetWorldCell(x, y, new InjectionValue(bridge.WorldNumber))`.

**Appels:** `GetWorldCell`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.GetWorldCell`](FR-Runtime-Helpers-9#helper-978e46889e86680e): `GetWorldCell(x, y, new InjectionValue(bridge.WorldNumber))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](FR-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y)

            => GetWorldCell(x, y, new InjectionValue(bridge.WorldNumber));
```

<a id="helper-40017d6d528c3ba6"></a>
## `InjectionScript.Runtime.InjectionApiUO.KeyPress`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `key`, `count`, `delay`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5278`.

`public void KeyPress(int key, int count, int delay)`

**Résultat:** `void`.

**Appels:** `bridge.KeyPress`, `bridge.Wait`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.KeyPress`](FR-Runtime-Helpers-F#helper-f2bbd82ff5829c85): `bridge.KeyPress(key)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](FR-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(delay)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `identifier`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3231`.

`public InjectionValue LastGump(string identifier)`

**Résultat:** `InjectionValue`.

**Résultat:** `LastGump(identifier, -1)`.

**Appels:** `LastGump`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](FR-Runtime-Helpers-7#helper-7961ca739090ec56): `LastGump(identifier, -1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public InjectionValue LastGump(string identifier) => LastGump(identifier, -1);
```

<a id="helper-401eee3cd0f92b94"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveItem`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `id`, `amount`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4474`.

`public int MoveItem(InjectionValue id, InjectionValue amount)`

**Résultat:** `int`.

**Résultat:** `CompactMoveItem(new[] { id, amount })`.

**Appels:** `CompactMoveItem`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](FR-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id, amount })`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount)

            => CompactMoveItem(new[] { id, amount });
```

<a id="helper-420f7647ab5de84e"></a>
## `InjectionScript.Runtime.InjectionApiUO.OpenContainer`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `id`, `timeout`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3931`.

`public void OpenContainer(InjectionValue id, InjectionValue timeout)`

**Résultat:** `void`.

**Appels:** `bridge.OpenContainer`, `GetObject`, `NumberConversions.ToInt`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenContainer`](FR-Runtime-Helpers-8#helper-84a5017954c13902): `bridge.OpenContainer(GetObject(id), NumberConversions.ToInt(timeout))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void OpenContainer(InjectionValue id, InjectionValue timeout) => bridge.OpenContainer(GetObject(id), NumberConversions.ToInt(timeout));
```

<a id="helper-49017d38d65f4f75"></a>
## `InjectionScript.Runtime.InjectionApiUO.Press`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `key`, `count`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5274`.

`public void Press(int key, int count)`

**Résultat:** `void`.

**Appels:** `KeyPress`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](FR-Runtime-Helpers-E#helper-e08ad21e0d20a63d): `KeyPress(key, count)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Press(int key, int count) => KeyPress(key, count);
```

<a id="helper-4c2c34ebac4ab5a7"></a>
## `InjectionScript.Runtime.InjectionApiUO.Print`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `msg`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5326`.

`public void Print(InjectionValue msg)`

**Résultat:** `void`.

**Appels:** `bridge.Print`, `msg.ToString`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](FR-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print(msg.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Print(InjectionValue msg)

        {

            bridge.Print(msg.ToString());

        }
```

<a id="helper-4c8b1074e87c7147"></a>
## `InjectionScript.Runtime.InjectionApiUO.ServerPrint`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `message`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5323`.

`public void ServerPrint(string message)`

**Résultat:** `void`.

**Appels:** `bridge.ServerPrint`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint`](FR-Runtime-Helpers-A#helper-a346bde8beea23df): `bridge.ServerPrint(message)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void ServerPrint(string message) => bridge.ServerPrint(message);
```

<a id="helper-4024f7cce074d2cc"></a>
## `InjectionScript.Runtime.InjectionApiUO.Set`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `name`, `value`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3537`.

`public void Set(string name, int value)`

**Résultat:** `void`.

**Appels:** `name.Equals`, `bridge.SetFindDistance`, `bridge.SetGrabDelay`.

**Conditions:** `name.Equals("finddistance", StringComparison.OrdinalIgnoreCase)`; `name.Equals("grabdelay", StringComparison.OrdinalIgnoreCase)`; `name.Equals("equipfordress", StringComparison.OrdinalIgnoreCase)`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindDistance`](FR-Runtime-Helpers-9#helper-9e86f2c1751a8fb7): `bridge.SetFindDistance(value)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGrabDelay`](FR-Runtime-Helpers-9#helper-99c1232bc8992938): `bridge.SetGrabDelay(value)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `index`, `identifier`, `id`, `value`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2517`.

`private InjectionValue SetIndexedGumpValue(int index, string identifier, int id, string value)`

**Résultat:** `InjectionValue`.

**Appels:** `access.SetGumpValueAtIndex`, `bridge.TrySetGumpValue`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TrySetGumpValue`](FR-Runtime-Helpers-A#helper-aafcb33b7ea9e8f8): `bridge.TrySetGumpValue(index, identifier, id, value)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private InjectionValue SetIndexedGumpValue(int index, string identifier, int id, string value)

            => (bridge is IApiGumpAccess access ? access.SetGumpValueAtIndex(index, identifier, id, value)

                : bridge.TrySetGumpValue(index, identifier, id, value)) != 0 ? InjectionValue.True : InjectionValue.False;
```

<a id="helper-4dc7a96757270342"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetMulPath`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `pathValue`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6336`.

`public void SetMulPath(InjectionValue pathValue)`

**Résultat:** `void`.

**Appels:** `pathValue.ToString`.

**Appels:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `pathValue.ToString()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void SetMulPath(InjectionValue pathValue) => mulPath = pathValue.ToString() ?? string.Empty;
```

<a id="helper-41d6f60b1ca1b7a9"></a>
## `InjectionScript.Runtime.InjectionApiUO.TicksDead`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3360`.

`public int TicksDead()`

**Résultat:** `int`.

**Résultat:** `ticksDead`.

**Appels:** `bridge.Dead`, `Timer`.

**Conditions:** `bridge.Dead() != 0 && ticksDead == 0`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](FR-Runtime-Helpers-C#helper-c9210c4308db32c5): `bridge.Dead()`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](FR-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3288`.

`public int TradeCount()`

**Résultat:** `int`.

**Résultat:** `bridge.TradeCount()`.

**Appels:** `bridge.TradeCount`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCount`](FR-Runtime-Helpers-0#helper-097b3d17d421b097): `bridge.TradeCount()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int TradeCount() => bridge.TradeCount();
```

<a id="helper-4b34b4cd7f79f627"></a>
## `InjectionScript.Runtime.InjectionApiUO.TriggerWaitAction`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `skillNameOrObjectId`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5556`.

`private void TriggerWaitAction(InjectionValue skillNameOrObjectId)`

**Résultat:** `void`.

**Appels:** `Math.Abs`, `.Trim`, `ConvertSkillName`, `UseSkillCore`, `TryGetObject`, `UseObject`.

**Conditions:** `skillNameOrObjectId.Kind == InjectionValueKind.Integer && skillNameOrObjectId.Integer == 0`; `skillNameOrObjectId.Kind == InjectionValueKind.Decimal && Math.Abs(skillNameOrObjectId.Decimal) < double.Epsilon`; `skillNameOrObjectId.Kind == InjectionValueKind.String`; `value.Length == 0 || value == "0"`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ConvertSkillName`](FR-Runtime-Helpers-A#helper-ab22aefe4ec5e8b7): `ConvertSkillName(value)`.
- [`InjectionScript.Runtime.InjectionApiUO.UseSkillCore`](FR-Runtime-Helpers-F#helper-fdd3c128357cc5f2): `UseSkillCore(value)`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](FR-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(skillNameOrObjectId, out int objectId)`.
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](FR-Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(objectId)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `name`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5601`.

`public void UnsetDress(string name)`

**Résultat:** `void`.

**Appels:** `dressSets.Remove`, `SystemMessage`.

**Appels:**
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](FR-Runtime-Helpers-C#helper-c398e54996674988): `dressSets.Remove(name)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Dress set removed.")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void UnsetDress(string name)

        {

            dressSets.Remove(name);

            SystemMessage("Dress set removed.");

        }
```

<a id="helper-44a32e59a82edc3f"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseAbility`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `abilityId`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5892`.

`public int UseAbility(int abilityId)`

**Résultat:** `int`.

**Résultat:** `bridge.UseAbility(abilityId)`.

**Appels:** `bridge.UseAbility`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`](FR-Runtime-Helpers-6#helper-64cbbf3b72112897): `bridge.UseAbility(abilityId)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int UseAbility(int abilityId) => bridge.UseAbility(abilityId);
```

<a id="helper-488264956963e523"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseSkillAtTarget`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `skillName`, `target`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5773`.

`public int UseSkillAtTarget(InjectionValue skillName, InjectionValue target)`

**Résultat:** `int`.

**Résultat:** `0`; `1`.

**Appels:** `ConvertSkillName`, `skillName.ToString`, `SystemMessage`, `GetObject`, `WaitTargetObject`, `bridge.UseSkill`, `bridge.CancelTarget`, `Timer`.

**Conditions:** `!skillId.HasValue`; `targetSerial <= 0`; `accepted == 0`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ConvertSkillName`](FR-Runtime-Helpers-A#helper-ab22aefe4ec5e8b7): `ConvertSkillName(skillName.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `skillName.ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Unknown action skill name")`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(target)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.UseSkill: invalid target.")`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](FR-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(targetSerial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseSkill`](FR-Runtime-Helpers-D#helper-de012349ac43ec5f): `bridge.UseSkill(skillId.Value)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTarget`](FR-Runtime-Helpers-9#helper-9022a5fcc749b807): `bridge.CancelTarget()`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](FR-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `type`, `color`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3973`.

`public int UseType(string type, int color)`

**Résultat:** `int`.

**Résultat:** `UseType(ResolveType(type), color)`.

**Appels:** `UseType`, `ResolveType`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](FR-Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(ResolveType(type), color)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int UseType(string type, int color) => UseType(ResolveType(type), color);
```

<a id="helper-4765b1a464e17a90"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `id`, `type`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4241`.

`public void WaitTargetObjectType(InjectionValue id, InjectionValue type)`

**Résultat:** `void`.

**Appels:** `WaitTargetObjectType`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType`](FR-Runtime-Helpers-8#helper-8cc3fe90ea182ad3): `WaitTargetObjectType(id, type, new InjectionValue(-1))`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObjectType(InjectionValue id, InjectionValue type)

            => WaitTargetObjectType(id, type, new InjectionValue(-1));
```

<a id="helper-4cb2d937f897bccb"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetType`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `type`, `color`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4216`.

`public void WaitTargetType(int type, int color)`

**Résultat:** `void`.

**Appels:** `bridge.FindType`, `SystemMessage`, `bridge.CancelNextTarget`, `bridge.WaitTargetObject`.

**Conditions:** `item <= 0`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](FR-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(type, color, bridge.Backpack, -1, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No item found. Next target request will be canceled")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelNextTarget`](FR-Runtime-Helpers-1#helper-144c9f8a441eb698): `bridge.CancelNextTarget()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](FR-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(item)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](FR-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `delay`, `menuCount`, `blockMenu`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3311`.

`public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu)`

**Résultat:** `int`.

**Résultat:** `WaitingForMenu(delay, menuCount, blockMenu, new InjectionValue(string.Empty), InjectionValue.Zero)`.

**Appels:** `WaitingForMenu`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](FR-Runtime-Helpers-6#helper-60bebe6b17e89fb4): `WaitingForMenu(delay, menuCount, blockMenu, new InjectionValue(string.Empty), InjectionValue.Zero)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu) => WaitingForMenu(delay, menuCount, blockMenu, new InjectionValue(string.Empty), InjectionValue.Zero);
```

<a id="helper-4dcc541a5551130a"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [AddUserStatic]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:815`.

`values`

**Résultat:** `values`.

**Appels:** `AddUserStatic`, `NumberConversions.ToInt`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.AddUserStatic`](FR-Runtime-Helpers-2#helper-2a732a826c4f3400): `AddUserStatic( NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5]))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[2])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[3])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[4])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[5])`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(AddUserStatic(

                    NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]),

                    NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5])))
```

<a id="helper-40c20bfd791b7655"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [ClearClassMask]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:38`.

`args`

**Résultat:** `args`.

**Résultat:** `new InjectionValue(ClearClassMask(ReadClassName(args[0])))`.

**Appels:** `ClearClassMask`, `ReadClassName`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ClearClassMask`](FR-Runtime-Helpers-0#helper-05e4c63b67c51d20): `ClearClassMask(ReadClassName(args[0]))`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadClassName`](FR-Runtime-Helpers-F#helper-f745a2499208f808): `ReadClassName(args[0])`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(ClearClassMask(ReadClassName(args[0])))
```

<a id="helper-4bfb8e5a4900a6cd"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [FindType]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:418`.

`values`

**Résultat:** `values`.

**Résultat:** `CompactFindTypeExtended(values)`.

**Appels:** `CompactFindTypeExtended`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](FR-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a id="helper-431cdec450491481"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Frozen]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1063`.

`serial`

**Résultat:** `serial`.

**Résultat:** `bridge.GetLocked(serial)`.

**Appels:** `bridge.GetLocked`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](FR-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

<a id="helper-417c2f66cdb83cef"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetNotoriety]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1057`.

**Résultat:** `bridge.GetNotoriety(bridge.Self)`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](FR-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetNotoriety(bridge.Self)
```

<a id="helper-4dfec3eef4a41a42"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalyzed]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1063`.

`serial`

**Résultat:** `serial`.

**Résultat:** `bridge.GetLocked(serial)`.

**Appels:** `bridge.GetLocked`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](FR-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

<a id="helper-4d4178d005117dde"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPoisonResist]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1045`.

**Résultat:** `bridge.PoisonResistance`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](FR-Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.PoisonResistance
```

<a id="helper-4469d9c3922925cf"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsHidden]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1061`.

`serial`

**Résultat:** `serial`.

**Résultat:** `bridge.Hidden(serial)`.

**Appels:** `bridge.Hidden`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](FR-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(serial)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Hidden(serial)
```

<a id="helper-48cbd977f7ddfd97"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:754`.

`values`

**Résultat:** `values`.

**Résultat:** ``.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](FR-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a id="helper-459ab911d199795e"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Z]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1055`.

**Résultat:** `bridge.GetZ(bridge.Self)`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](FR-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetZ(bridge.Self)
```

<a id="helper-4f59834924636595"></a>
## `InjectionScript.Runtime.InjectionRuntime.TryHandleLegacyConsoleCommand`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `command`, `args`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeConsoleDispatch.cs:43`.

`private bool TryHandleLegacyConsoleCommand(string command, string[] args)`

**Résultat:** `bool`.

**Résultat:** `true`; `false`.

**Appels:** `command.ToLowerInvariant`, `bridge.RequestInteractiveHideTarget`, `bridge.ClientHide`, `ToConsoleValue`, `Api.UO.UseSkillAtTarget`, `Api.UO.UseSkill`, `Api.UO.MoveItem`, `Api.UO.GetX`.

**Conditions:** `args.Length > 1`; `args.Length != 0`; `args.Length < 1 || args.Length > 2`; `args.Length == 0`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveHideTarget`](FR-Runtime-Helpers-B#helper-bfd98aef92996327): `bridge.RequestInteractiveHideTarget()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`](FR-Runtime-Helpers-2#helper-207c56325672a43e): `bridge.ClientHide(ToConsoleValue(args[0]).Integer)`.
- [`InjectionScript.Runtime.InjectionRuntime.ToConsoleValue`](FR-Runtime-Helpers-C#helper-c19541b157b986d7): `ToConsoleValue(args[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.UseSkillAtTarget`](FR-Runtime-Helpers-4#helper-488264956963e523): `Api.UO.UseSkillAtTarget(new InjectionValue("Poisoning"), new InjectionValue(args[0]))`.
- [`InjectionScript.Runtime.InjectionApiUO.UseSkill`](FR-Runtime-Helpers-3#helper-3ebd18055033b48c): `Api.UO.UseSkill("Poisoning")`.
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](FR-Runtime-Helpers-C#helper-c6ff602978ef5c0f): `Api.UO.MoveItem(item, new InjectionValue(0), new InjectionValue("ground"), new InjectionValue(Api.UO.GetX()), new InjectionValue(Api.UO.GetY()), new InjectionValue(Api.UO.GetZ()))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](FR-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `Api.UO.GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](FR-Runtime-Helpers-2#helper-20df63e0a5a77e91): `Api.UO.GetY()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](FR-Runtime-Helpers-7#helper-7c2c437d03dd3523): `Api.UO.GetZ()`.
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](FR-Runtime-Helpers-9#helper-9e425a6d23b4daea): `Api.UO.SetReceivingContainer(args.Length > 0 ? args[0] : "lastobject")`.
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](FR-Runtime-Helpers-6#helper-6e1579df57826268): `Api.UO.UnsetReceivingContainer()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveGrabTarget`](FR-Runtime-Helpers-9#helper-94efdc1846dbdcf6): `bridge.RequestInteractiveGrabTarget()`.
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](FR-Runtime-Helpers-2#helper-2a5f4d88b41ec552): `Api.UO.Grab(1, args[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](FR-Runtime-Helpers-2#helper-2a5f4d88b41ec552): `Api.UO.Grab(NumberConversions.ToInt(args[0]), args[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(args[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](FR-Runtime-Helpers-7#helper-747b55d2b75aa6dd): `Api.UO.Grab(new InjectionValue(args[0]), new InjectionValue(args[1]), new InjectionValue(args[2]))`.
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](FR-Runtime-Helpers-5#helper-567496b6d9607570): `Api.UO.Grab(new InjectionValue(args[0]), new InjectionValue(args[1]), new InjectionValue(args[2]), new InjectionValue(args[3]))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetLast`](FR-Runtime-Helpers-E#helper-eda7eea71c434f7f): `bridge.TargetLast()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AttackLast`](FR-Runtime-Helpers-3#helper-3762872d9bf17b0c): `bridge.AttackLast()`.
- [`InjectionScript.Runtime.InjectionApiUO.UnsetArm`](FR-Runtime-Helpers-E#helper-e9e9969b9c5d6118): `Api.UO.UnsetArm(args.Length > 0 ? args[0] : "default")`.
- [`InjectionScript.Runtime.InjectionApiUO.UnsetDress`](FR-Runtime-Helpers-4#helper-49cbd857b7f6fb4b): `Api.UO.UnsetDress(args.Length > 0 ? args[0] : "default")`.
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](FR-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Api.UO.Unequip("Hat")`.
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](FR-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Api.UO.Unequip("Ring")`.
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](FR-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Api.UO.Unequip("Ear")`.
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](FR-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Api.UO.Unequip("Neck")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](FR-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print(Api.UO.GetProfile(new InjectionValue(args.Length > 0 ? args[0] : "lasttarget")))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](FR-Runtime-Helpers-B#helper-b2188aa159bbcf8f): `Api.UO.GetProfile(new InjectionValue(args.Length > 0 ? args[0] : "lasttarget"))`.
- [`InjectionScript.Runtime.InjectionApiUO.UseFromGround`](FR-Runtime-Helpers-E#helper-e10d286d9d9c23d5): `Api.UO.UseFromGround(ToConsoleValue(args[0]), ToConsoleValue(args[1]))`.
- [`InjectionScript.Runtime.InjectionRuntime.ToConsoleValue`](FR-Runtime-Helpers-C#helper-c19541b157b986d7): `ToConsoleValue(args[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.UseFromGround`](FR-Runtime-Helpers-7#helper-7c3322fdf58085fd): `Api.UO.UseFromGround(ToConsoleValue(args[0]))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](FR-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print("ClassicUO — Bad Newbie & C# Scripts IDE")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](FR-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print("Native UO commands are available through UO.Exec and UO.*. Use C# scripts in Autoload.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](FR-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print($"{command}: obsolete native-client patch; ClassicUO does not require it.")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Le fichier source contient le code complet ; les extraits exacts suivent.
