[uk](Runtime-Helpers-1) · [ru](RU-Runtime-Helpers-1) · [en](EN-Runtime-Helpers-1) · [de](DE-Runtime-Helpers-1) · [fr](FR-Runtime-Helpers-1) · [it](IT-Runtime-Helpers-1) · [es](ES-Runtime-Helpers-1) · [zh-tw](ZH-TW-Runtime-Helpers-1) · [ja](JA-Runtime-Helpers-1) · [ko](KO-Runtime-Helpers-1)

# Fonctions auxiliaires 1

Code interne de l’implémentation ; ce n’est pas un script autonome.

<a id="helper-10c404164737c275"></a>
## `ClassicUO.CSharp.CSharpCallbacks.Verify`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:116`.

`internal void Verify()`

**Résultat:** `void`.

**Appels:** `token.ThrowIfCancellationRequested`, `Cancellation.ThrowIfCancellationRequested`, `CSharpExecutionScope.VerifyActive`.

**Conditions:** `IsDisposed`.

**Appels:**
- [`ClassicUO.CSharp.CSharpExecutionScope.VerifyActive`](FR-Runtime-Helpers-6#helper-649858299f5d1016): `CSharpExecutionScope.VerifyActive()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
internal void Verify()
    {
        token.ThrowIfCancellationRequested();
        Cancellation.ThrowIfCancellationRequested();
        if (IsDisposed) throw new OperationCanceledException("The C# callback execution has ended.", token);
        CSharpExecutionScope.VerifyActive();
    }
```

<a id="helper-1cb203460cdf50e4"></a>
## `ClassicUO.Configuration.ProfileManager.ResetCurrentProfileToDefault`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Configuration/ProfileManager.cs:372`.

`internal static bool ResetCurrentProfileToDefault()`

**Résultat:** `bool`.

**Résultat:** `false`; `true`.

**Appels:** `string.IsNullOrWhiteSpace`, `NewFromDefault`, `ValidateFields`, `SaveCurrentProfile`, `ClientFontManager.Invalidate`.

**Conditions:** `CurrentProfile == null || string.IsNullOrWhiteSpace(ProfilePath)`.

**Appels:**
- [`ClassicUO.Configuration.ProfileManager.NewFromDefault`](FR-Runtime-Helpers-9#helper-92e88ff505f4d230): `NewFromDefault()`.
- [`ClassicUO.Configuration.ProfileManager.ValidateFields`](FR-Runtime-Helpers-3#helper-349ecec66fbf14e9): `ValidateFields(reset)`.
- [`ClassicUO.Configuration.ProfileManager.SaveCurrentProfile`](FR-Runtime-Helpers-9#helper-9be8ea55ee371758): `SaveCurrentProfile()`.
- [`ClassicUO.Game.Managers.ClientFontManager.Invalidate`](FR-Runtime-Helpers-F#helper-f9404e7d91891691): `ClientFontManager.Invalidate()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
internal static bool ResetCurrentProfileToDefault()

        {

            if (CurrentProfile == null || string.IsNullOrWhiteSpace(ProfilePath))

                return false;



            string username = CurrentProfile.Username;

            string serverName = CurrentProfile.ServerName;

            string characterName = CurrentProfile.CharacterName;



            Profile reset = NewFromDefault();

            reset.Username = username;

            reset.ServerName = serverName;

            reset.CharacterName = characterName;

            ValidateFields(reset);



            CurrentProfile = reset;

            SaveCurrentProfile();

            ClientFontManager.Invalidate();

            return true;

        }
```

<a id="helper-1c1bad9e4453edef"></a>
## `ClassicUO.Game.Data.MovementSpeed.ConfigureYokoMovementTimers`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `runMount`, `runUnmount`, `walkMount`, `walkUnmount`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Data/MovementSpeed.cs:32`.

`internal static void ConfigureYokoMovementTimers(
            int runMount, int runUnmount, int walkMount, int walkUnmount)`

**Résultat:** `void`.

**Appels:** `Math.Clamp`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
internal static void ConfigureYokoMovementTimers(
            int runMount, int runUnmount, int walkMount, int walkUnmount)
        {
            // Script settings may slow movement down, never exceed the client's
            // standard cadence. Apply the floor here as well as in the runtime
            // so old settings and direct bridge calls cannot bypass it.
            _mountRunDelay = Math.Clamp(runMount, STEP_DELAY_MOUNT_RUN, 2000);
            _runDelay = Math.Clamp(runUnmount, STEP_DELAY_RUN, 2000);
            _mountWalkDelay = Math.Clamp(walkMount, STEP_DELAY_MOUNT_WALK, 2000);
            _walkDelay = Math.Clamp(walkUnmount, STEP_DELAY_WALK, 2000);
        }
```

<a id="helper-1abf1140c6ee4ffe"></a>
## `ClassicUO.Game.Data.StaticFilters.IsTree`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `g`, `index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Data/StaticFilters.cs:240`.

`public static bool IsTree(ushort g, out int index)`

**Résultat:** `bool`.

**Résultat:** `true`; `false`.

**Conditions:** `(flag & STATIC_TILES_FILTER_FLAGS.STFF_STUMP) != 0`; `(flag & STATIC_TILES_FILTER_FLAGS.STFF_STUMP_HATCHED) != 0`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
[MethodImpl(MethodImplOptions.AggressiveInlining)]
        public static bool IsTree(ushort g, out int index)
        {
            STATIC_TILES_FILTER_FLAGS flag = _filteredTiles[g];

            if ((flag & STATIC_TILES_FILTER_FLAGS.STFF_STUMP) != 0)
            {
                if ((flag & STATIC_TILES_FILTER_FLAGS.STFF_STUMP_HATCHED) != 0)
                {
                    index = 0;
                }
                else
                {
                    index = 1;
                }

                return true;
            }

            index = 0;

            return false;
        }
```

<a id="helper-18f04ebe48a83b58"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddJournalIgnore`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `text`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1958`.

`public void AddJournalIgnore(string text)`

**Résultat:** `void`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => JournalManager.AddYokoIgnoredText(text))`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => JournalManager.AddYokoIgnoredText(text))`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.JournalManager.AddYokoIgnoredText`](FR-Runtime-Helpers-F#helper-f8e91e23441f8b8c): `JournalManager.AddYokoIgnoredText(text)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void AddJournalIgnore(string text) => Invoke(() => JournalManager.AddYokoIgnoredText(text));
```

<a id="helper-144c9f8a441eb698"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelNextTarget`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1119`.

`public void CancelNextTarget()`

**Résultat:** `void`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _manager.CancelNextServerTarget(_cancellationToken))`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _manager.CancelNextServerTarget(_cancellationToken))`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.YokoInjectionManager.CancelNextServerTarget`](FR-Runtime-Helpers-D#helper-d514cf7bacd1662e): `_manager.CancelNextServerTarget(_cancellationToken)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void CancelNextTarget() => Invoke(() => _manager.CancelNextServerTarget(_cancellationToken));
```

<a id="helper-1fe5ea627519f4a1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearContextMenu`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:702`.

`public void ClearContextMenu()`

**Résultat:** `void`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.ServerMenus.Context?.Dispose())`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.ServerMenus.Context?.Dispose())`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void ClearContextMenu() => Invoke(() => _world.ServerMenus.Context?.Dispose());
```

<a id="helper-1c8085a541f4961e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:167`.

`public int FollowersMax`

**Résultat:** `int`.

**Résultat:** `Invoke(() => CurrentPlayer?.FollowersMax ?? 0)`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer?.FollowersMax ?? 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer?.FollowersMax ?? 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int FollowersMax => Invoke(() => CurrentPlayer?.FollowersMax ?? 0);
```

<a id="helper-1ed7aa08d9d714bb"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2728`.

`public int GetColor(int id)`

**Résultat:** `int`.

**Résultat:** `WithEntity(id, e => e.Hue)`.

**Appels:** `WithEntity`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WithEntity`](FR-Runtime-Helpers-0#helper-06e8b3836a504850): `WithEntity(id, e => e.Hue)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

<a id="helper-12bac4ff36dd5626"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDexterity`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:232`.

`public int GetDexterity(int id)`

**Résultat:** `int`.

**Résultat:** `Invoke(() => _world.Player is { IsDestroyed: false } player && player.Serial == unchecked((uint)id) ? player.Dexterity : 0)`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Player is { IsDestroyed: false } player && player.Serial == unchecked((uint)id) ? player.Dexterity : 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Player is { IsDestroyed: false } player && player.Serial == unchecked((uint)id) ? player.Dexterity : 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetDexterity(int id) => Invoke(() => _world.Player is { IsDestroyed: false } player && player.Serial == unchecked((uint)id) ? player.Dexterity : 0);
```

<a id="helper-1ba1e391c6a41b97"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:199`.

`public int GetFindDistance()`

**Résultat:** `int`.

**Résultat:** `State.FindDistance`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetFindDistance() => State.FindDistance;
```

<a id="helper-194482a749b7eca4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpValue`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `gumpId`, `identifier`, `key`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2916`.

`public string GetGumpValue(int gumpId, string identifier, int key)`

**Résultat:** `string`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { Gump gump = ResolveGumpUnsafe(gumpId); if (gump == null) { return string.Empty; } List<Control> controls = Descendants(gump).ToList(); List<Control> buttons = controls.Where(IsButtonControl).ToList(); List<string> texts = controls.Select(GetControlText).Where(text => text != null).ToList(); switch ((identifier ?? string.Empty).ToLowerInvariant()) { case "serial": return $"0x{gump.LocalSerial:X8}"; case "gumpid": return $"0x{gump.ServerSerial:X8}"; case "injid": return ServerGumpsUnsafe().IndexOf(gump).ToString(CultureInfo.InvariantCulture); case "replyed": return "0"; case "inclient": return gump.IsDisposed ? "0" : "1"; case "buttonlen": return buttons.Count.ToString(CultureInfo.InvariantCulture); case "button": return key >= 0 && key < buttons.Count ? ControlButtonId(buttons[key]).ToString(CultureInfo.InvariantCulture) : "0"; case "textlen": return texts.Count.ToString(CultureInfo.InvariantCulture); case "text": return key >= 0 && key < texts.Count ? texts[key] : string.Empty; case "objectcount": return controls.Count.ToString(CultureInfo.InvariantCulture); case "object": return key >= 0 && key < controls.Count ? ControlTypeName(controls[key]) : string.Empty; case "command": return key >= 0 && key < controls.Count ? DescribeControl(controls[key]) : string.Empty; default: return string.Empty; } })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { Gump gump = ResolveGumpUnsafe(gumpId); if (gump == null) { return string.Empty; } List<Control> controls = Descendants(gump).ToList(); List<Control> buttons = controls.Where(IsButtonControl).ToList(); List<string> texts = controls.Select(GetControlText).Where(text => text != null).ToList(); switch ((identifier ?? string.Empty).ToLowerInvariant()) { case "serial": return $"0x{gump.LocalSerial:X8}"; case "gumpid": return $"0x{gump.ServerSerial:X8}"; case "injid": return ServerGumpsUnsafe().IndexOf(gump).ToString(CultureInfo.InvariantCulture); case "replyed": return "0"; case "inclient": return gump.IsDisposed ? "0" : "1"; case "buttonlen": return buttons.Count.ToString(CultureInfo.InvariantCulture); case "button": return key >= 0 && key < buttons.Count ? ControlButtonId(buttons[key]).ToString(CultureInfo.InvariantCulture) : "0"; case "textlen": return texts.Count.ToString(CultureInfo.InvariantCulture); case "text": return key >= 0 && key < texts.Count ? texts[key] : string.Empty; case "objectcount": return controls.Count.ToString(CultureInfo.InvariantCulture); case "object": return key >= 0 && key < controls.Count ? ControlTypeName(controls[key]) : string.Empty; case "command": return key >= 0 && key < controls.Count ? DescribeControl(controls[key]) : string.Empty; default: return string.Empty; } })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveGumpUnsafe`](FR-Runtime-Helpers-6#helper-6be4382124394f57): `ResolveGumpUnsafe(gumpId)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Descendants`](FR-Runtime-Helpers-5#helper-5a0da395fbb9a763): `Descendants(gump)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`](FR-Runtime-Helpers-A#helper-a57b7cbc80e78733): `ServerGumpsUnsafe()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ControlButtonId`](FR-Runtime-Helpers-F#helper-f62f9b3c10eabcd4): `ControlButtonId(buttons[key])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ControlTypeName`](FR-Runtime-Helpers-A#helper-a14fab4d3fe06135): `ControlTypeName(controls[key])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DescribeControl`](FR-Runtime-Helpers-6#helper-6ddf430c0f72b0fb): `DescribeControl(controls[key])`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string GetGumpValue(int gumpId, string identifier, int key) => Invoke(() =>

        {

            Gump gump = ResolveGumpUnsafe(gumpId);

            if (gump == null)

            {

                return string.Empty;

            }



            List<Control> controls = Descendants(gump).ToList();

            List<Control> buttons = controls.Where(IsButtonControl).ToList();

            List<string> texts = controls.Select(GetControlText).Where(text => text != null).ToList();

            switch ((identifier ?? string.Empty).ToLowerInvariant())

            {

                case "serial": return $"0x{gump.LocalSerial:X8}";

                case "gumpid": return $"0x{gump.ServerSerial:X8}";

                case "injid": return ServerGumpsUnsafe().IndexOf(gump).ToString(CultureInfo.InvariantCulture);

                case "replyed": return "0";

                case "inclient": return gump.IsDisposed ? "0" : "1";

                case "buttonlen": return buttons.Count.ToString(CultureInfo.InvariantCulture);

                case "button": return key >= 0 && key < buttons.Count ? ControlButtonId(buttons[key]).ToString(CultureInfo.InvariantCulture) : "0";

                case "textlen": return texts.Count.ToString(CultureInfo.InvariantCulture);

                case "text": return key >= 0 && key < texts.Count ? texts[key] : string.Empty;

                case "objectcount": return controls.Count.ToString(CultureInfo.InvariantCulture);

                case "object": return key >= 0 && key < controls.Count ? ControlTypeName(controls[key]) : string.Empty;

                case "command": return key >= 0 && key < controls.Count ? DescribeControl(controls[key]) : string.Empty;

                default: return string.Empty;

            }

        });
```

<a id="helper-155ae2b4d7d0e9b1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMana`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:234`.

`public int GetMana(int id)`

**Résultat:** `int`.

**Résultat:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Mana ?? 0)`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Mana ?? 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Mana ?? 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.World.Get`](FR-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetMana(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Mana ?? 0);
```

<a id="helper-1d3bf3541ea9ea75"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatActiveChannel`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1560`.

`public string GlobalChatActiveChannel()`

**Résultat:** `string`.

**Résultat:** `Invoke(() => _world.ChatManager.CurrentChannelName ?? string.Empty)`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.ChatManager.CurrentChannelName ?? string.Empty)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.ChatManager.CurrentChannelName ?? string.Empty)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string GlobalChatActiveChannel() => Invoke(() => _world.ChatManager.CurrentChannelName ?? string.Empty);
```

<a id="helper-118ee599099eb245"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatChannels`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1561`.

`public string[] GlobalChatChannels()`

**Résultat:** `string[]`.

**Résultat:** `Invoke(() => _world.ChatManager.Channels.Keys.OrderBy(name => name).ToArray())`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.ChatManager.Channels.Keys.OrderBy(name => name).ToArray())`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.ChatManager.Channels.Keys.OrderBy(name => name).ToArray())`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string[] GlobalChatChannels() => Invoke(() => _world.ChatManager.Channels.Keys.OrderBy(name => name).ToArray());
```

<a id="helper-111895a252780729"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InJournalBetweenTimesEx`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `pattern`, `startTime`, `endTime`, `limit`, `ignoreCase`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1910`.

`public int InJournalBetweenTimesEx(string pattern, int startTime, int endTime, int limit, bool ignoreCase)`

**Résultat:** `int`.

**Résultat:** `FindJournal(pattern, start, end, limit, false, ignoreCase)`.

**Appels:** `now.AddMilliseconds`, `Math.Max`, `Math.Min`, `FindJournal`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int InJournalBetweenTimesEx(string pattern, int startTime, int endTime, int limit, bool ignoreCase)

        {

            DateTime now = DateTime.Now;

            DateTime start = now.AddMilliseconds(-Math.Max(startTime, endTime));

            DateTime end = now.AddMilliseconds(-Math.Min(startTime, endTime));

            return FindJournal(pattern, start, end, limit, false, ignoreCase);

        }
```

<a id="helper-1b2354c5dc859bf6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalSerialInt`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1966`.

`public int JournalSerialInt(int index)`

**Résultat:** `int`.

**Résultat:** `GetJournalEntry(index) is JournalEntry entry ? unchecked((int)entry.Serial) : 0`.

**Appels:** `GetJournalEntry`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalEntry`](FR-Runtime-Helpers-0#helper-069b2f817f2b56ea): `GetJournalEntry(index)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int JournalSerialInt(int index) => GetJournalEntry(index) is JournalEntry entry ? unchecked((int)entry.Serial) : 0;
```

<a id="helper-11649e9542d02552"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastMessage`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:597`.

`public string LastMessage()`

**Résultat:** `string`.

**Résultat:** `GetJournalText(0)`.

**Appels:** `GetJournalText`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalText`](FR-Runtime-Helpers-3#helper-335a7ffc7dec04ca): `GetJournalText(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string LastMessage() => GetJournalText(0);
```

<a id="helper-16b67e3d709cd26b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MakeStepByKey`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `key`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3133`.

`public void MakeStepByKey(int key)`

**Résultat:** `void`.

**Appels:** `Invoke`.

**Conditions:** `!State.MoveEnabled`; `direction.HasValue`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { _manager.StopFollowing(); _world.Player?.Walk(direction.Value, false); })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { _manager.StopFollowing(); _world.Player?.Walk(direction.Value, false); })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.YokoInjectionManager.StopFollowing`](FR-Runtime-Helpers-1#helper-1595c06522e71b22): `_manager.StopFollowing()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void MakeStepByKey(int key)

        {

            if (!State.MoveEnabled)

            {

                return;

            }



            Direction? direction = key switch

            {

                33 => (Direction)0,

                39 => (Direction)1,

                34 => (Direction)2,

                40 => (Direction)3,

                35 => (Direction)4,

                37 => (Direction)5,

                36 => (Direction)6,

                38 => (Direction)7,

                >= 0 and <= 7 => (Direction)key,

                _ => null

            };

            if (direction.HasValue)

            {

                Invoke(() =>

                {

                    _manager.StopFollowing();

                    _world.Player?.Walk(direction.Value, false);

                });

            }

        }
```

<a id="helper-10ed48eeedc92b9e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `delayMs`, `quantity`, `type`, `destination`, `x`, `y`, `z`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1272`.

`public void MassMove(int delayMs, int quantity, int type, int destination, int x, int y, int z)`

**Résultat:** `void`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _manager.MassMover.Configure(delayMs, quantity, type, destination, x, y, z))`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _manager.MassMover.Configure(delayMs, quantity, type, destination, x, y, z))`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void MassMove(int delayMs, int quantity, int type, int destination, int x, int y, int z)

            => Invoke(() => _manager.MassMover.Configure(delayMs, quantity, type, destination, x, y, z));
```

<a id="helper-1cd0af3bc01b64c1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Morph`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `type`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2135`.

`public void Morph(int type)`

**Résultat:** `void`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Player == null) { return; } if (_originalGraphic == 0) { _originalGraphic = _world.Player.Graphic; } _world.Player.Graphic = type == 0 ? _originalGraphic : (ushort)type; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Player == null) { return; } if (_originalGraphic == 0) { _originalGraphic = _world.Player.Graphic; } _world.Player.Graphic = type == 0 ? _originalGraphic : (ushort)type; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Morph(int type) => Invoke(() =>

        {

            if (_world.Player == null)

            {

                return;

            }

            if (_originalGraphic == 0)

            {

                _originalGraphic = _world.Player.Graphic;

            }

            _world.Player.Graphic = type == 0 ? _originalGraphic : (ushort)type;

        });
```

<a id="helper-1914c007988b35a2"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MouseButton`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `down`, `up`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4001`.

`private static void MouseButton(uint down, uint up)`

**Résultat:** `void`.

**Appels:** `mouse_event`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private static void MouseButton(uint down, uint up)

        {

            mouse_event(down, 0, 0, 0, UIntPtr.Zero);

            mouse_event(up, 0, 0, 0, UIntPtr.Zero);

        }
```

<a id="helper-1e5a8dcf2f65926e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItem`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `id`, `amount`, `targetContainerId`, `x`, `y`, `z`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1159`.

`public int MoveItem(int id, int amount, int targetContainerId, int x, int y, int z)`

**Résultat:** `int`.

**Résultat:** `moved ? 1 : 0`.

**Appels:** `Invoke`, `Wait`.

**Conditions:** `moved && State.GrabDelay > 0`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => TryMoveItemRequest(id, amount, targetContainerId, x, y, z))`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => TryMoveItemRequest(id, amount, targetContainerId, x, y, z))`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TryMoveItemRequest`](FR-Runtime-Helpers-6#helper-6b38f21c5f61455d): `TryMoveItemRequest(id, amount, targetContainerId, x, y, z)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](FR-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `Wait(State.GrabDelay)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(int id, int amount, int targetContainerId, int x, int y, int z)

        {

            bool moved = Invoke(() => TryMoveItemRequest(id, amount, targetContainerId, x, y, z));

            if (moved && State.GrabDelay > 0)

            {

                Wait(State.GrabDelay);

            }

            return moved ? 1 : 0;

        }
```

<a id="helper-1f2ec060ab360d7d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyCanLoot`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `enabled`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1555`.

`public void PartyCanLoot(bool enabled)`

**Résultat:** `void`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { _world.Party.CanLoot = enabled; GameActions.RequestPartyLootState(enabled); })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { _world.Party.CanLoot = enabled; GameActions.RequestPartyLootState(enabled); })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.GameActions.RequestPartyLootState`](FR-Runtime-Helpers-4#helper-4571d957b849e02a): `GameActions.RequestPartyLootState(enabled)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void PartyCanLoot(bool enabled) => Invoke(() =>

        {

            _world.Party.CanLoot = enabled;

            GameActions.RequestPartyLootState(enabled);

        });
```

<a id="helper-1e8f154c5b817182"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `serial`, `gumpId`, `triggerId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2767`.

`public int SendGumpSelect(int serial, int gumpId, int triggerId)`

**Résultat:** `int`.

**Résultat:** `SendGumpSelect(serial, gumpId, triggerId, 0)`.

**Appels:** `SendGumpSelect`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`](FR-Runtime-Helpers-9#helper-9cd4f4dd5e0d5de4): `SendGumpSelect(serial, gumpId, triggerId, 0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(int serial, int gumpId, int triggerId)

            => SendGumpSelect(serial, gumpId, triggerId, 0);
```

<a id="helper-152c5cffc72a9404"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetLight`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `light`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1670`.

`public void SetLight(int light)`

**Résultat:** `void`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { byte value = (byte)Math.Max(0, Math.Min(30, light)); _world.Light.Overall = _world.Light.RealOverall = value; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { byte value = (byte)Math.Max(0, Math.Min(30, light)); _world.Light.Overall = _world.Light.RealOverall = value; })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void SetLight(int light) => Invoke(() =>

        {

            byte value = (byte)Math.Max(0, Math.Min(30, light));

            _world.Light.Overall = _world.Light.RealOverall = value;

        });
```

<a id="helper-1c5a38d2cc7b62ef"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetScriptName`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `index`, `name`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:317`.

`public void SetScriptName(int index, string name)`

**Résultat:** `void`.

**Appels:** `_manager.SetScriptName`.

**Appels:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.SetScriptName`](FR-Runtime-Helpers-B#helper-ba5b7bfcb8eb48ba): `_manager.SetScriptName(index, name)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void SetScriptName(int index, string name) => _manager.SetScriptName(index, name);
```

<a id="helper-1a8ab3f50f01fd2c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSeason`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `season`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1669`.

`public void SetSeason(int season)`

**Résultat:** `void`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.ChangeSeason((Season)Math.Max(0, Math.Min(4, season)), -1))`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.ChangeSeason((Season)Math.Max(0, Math.Min(4, season)), -1))`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.World.ChangeSeason`](FR-Runtime-Helpers-6#helper-6083e6b415a34ec0): `_world.ChangeSeason((Season)Math.Max(0, Math.Min(4, season)), -1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void SetSeason(int season) => Invoke(() => _world.ChangeSeason((Season)Math.Max(0, Math.Min(4, season)), -1));
```

<a id="helper-1d76d6b205b0b213"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Sex`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:169`.

`public int Sex`

**Résultat:** `int`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer is { } player ? Math.Max(0, ((int)player.Race - 1) * 2) + (player.IsFemale ? 1 : 0) : 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer is { } player ? Math.Max(0, ((int)player.Race - 1) * 2) + (player.IsFemale ? 1 : 0) : 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Sex => Invoke(() => CurrentPlayer is { } player

            ? Math.Max(0, ((int)player.Race - 1) * 2) + (player.IsFemale ? 1 : 0) : 0);
```

<a id="helper-126cfe9679ef7bc9"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`

Lit la valeur actuelle du personnage dans le modèle local du client.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:150`.

`public int Strength`

**Résultat:** `int`.

**Résultat:** `Invoke(() => _world.Player is { IsDestroyed: false } player ? player.Strength : 0)`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Player is { IsDestroyed: false } player ? player.Strength : 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Player is { IsDestroyed: false } player ? player.Strength : 0)`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Strength => Invoke(() => _world.Player is { IsDestroyed: false } player ? player.Strength : 0);
```

<a id="helper-1a586c0558acf8ce"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1743`.

`public void TextOpen()`

**Résultat:** `void`.

**Appels:** `Invoke`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { YokoTextWindowGump.Show(_world, _textWindow); ReportStatus("UO.TextOpen: text window is visible"); })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { YokoTextWindowGump.Show(_world, _textWindow); ReportStatus("UO.TextOpen: text window is visible"); })`. Candidats de surcharge : la source ne confirme pas le candidat sélectionné.
- [`ClassicUO.Game.UI.Gumps.YokoTextWindowGump.Show`](FR-Runtime-Helpers-3#helper-30ca52745a44fe4b): `YokoTextWindowGump.Show(_world, _textWindow)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReportStatus`](FR-Runtime-Helpers-4#helper-4ae64a5b7df51418): `ReportStatus("UO.TextOpen: text window is visible")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void TextOpen()

        {

            _textWindowOpen = true;

            Invoke(() =>

            {

                YokoTextWindowGump.Show(_world, _textWindow);

                ReportStatus("UO.TextOpen: text window is visible");

            });

        }
```

<a id="helper-1cb3a0d87fe32793"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `ms`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:184`.

`public void Wait(int ms)`

**Résultat:** `void`.

**Appels:** `_cancellationToken.ThrowIfCancellationRequested`, `_cancellationToken.WaitHandle.WaitOne`.

**Conditions:** `ms <= 0`; `_cancellationToken.WaitHandle.WaitOne(ms)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Wait(int ms)

        {

            if (ms <= 0)

            {

                _cancellationToken.ThrowIfCancellationRequested();

                return;

            }



            if (_cancellationToken.WaitHandle.WaitOne(ms))

            {

                _cancellationToken.ThrowIfCancellationRequested();

            }

        }
```

<a id="helper-142772e6d71400c7"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.SetContextMenuHook`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `serial`, `entry`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:975`.

`internal void SetContextMenuHook(uint serial, int entry)`

**Résultat:** `void`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
internal void SetContextMenuHook(uint serial, int entry)
        {
            _contextMenuSerial = serial;
            _contextMenuEntry = entry;
        }
```

<a id="helper-17c871c6a619c00c"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.SetWeatherFilter`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `enabled`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:727`.

`internal void SetWeatherFilter(bool enabled)`

**Résultat:** `void`.

**Appels:** `_world.Weather.Reset`.

**Conditions:** `enabled`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
internal void SetWeatherFilter(bool enabled)
        {
            _weatherFilterEnabled = enabled;
            if (enabled) _world.Weather.Reset();
        }
```

<a id="helper-1383297b29b6b892"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.StopAll`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3154`.

`public void StopAll()`

**Résultat:** `void`.

**Appels:** `TerminateProcedures`.

**Appels:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.TerminateProcedures`](FR-Runtime-Helpers-2#helper-21fbe6e486bed445): `TerminateProcedures("all")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void StopAll()
        {
            TerminateProcedures("all");
        }
```

<a id="helper-1595c06522e71b22"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.StopFollowing`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:290`.

`internal void StopFollowing()`

**Résultat:** `void`.

**Appels:** `.Stop`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
internal void StopFollowing() => _follow?.Stop();
```

<a id="helper-114c01138961e82b"></a>
## `InjectionScript.Runtime.InjectionApiUO.CancelTarget`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4309`.

`public void CancelTarget()`

**Résultat:** `void`.

**Appels:** `bridge.GetWaitTargetQueue`, `bridge.IsTargeting`, `bridge.CancelTarget`, `SystemMessage`.

**Conditions:** `waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWaitTargetQueue`](FR-Runtime-Helpers-6#helper-645bfb722a27829f): `bridge.GetWaitTargetQueue()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTargeting`](FR-Runtime-Helpers-A#helper-a46e9004df627c9d): `bridge.IsTargeting()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTarget`](FR-Runtime-Helpers-9#helper-9022a5fcc749b807): `bridge.CancelTarget()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Targeting cancelled")`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Error: no target to cancel")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void CancelTarget()

        {

            var waitTargetQueue = bridge.GetWaitTargetQueue();

            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)

            {

                bridge.CancelTarget();

                SystemMessage("Targeting cancelled");

            }

            else

                SystemMessage("Error: no target to cancel");

        }
```

<a id="helper-17cb9f44b932707e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ConvertClientSearchContainer`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `value`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6385`.

`private int ConvertClientSearchContainer(InjectionValue value)`

**Résultat:** `int`.

**Résultat:** `1`; `-1`; `serial`; `container == 0 || container == -1 ? 1 : container`.

**Appels:** `value.String.Trim`, `name.Equals`, `NumberConversions.TryStr2Int`, `TryGetObject`, `NumberConversions.ToInt`.

**Conditions:** `value.Kind == InjectionValueKind.String`; `name.Equals("ground", StringComparison.OrdinalIgnoreCase)`; `name.Equals("my", StringComparison.OrdinalIgnoreCase)`; `!NumberConversions.TryStr2Int(name, out container)`.

**Appels:**
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](FR-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(name, out container)`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](FR-Runtime-Helpers-D#helper-d0dfc6c856a680b7): `TryGetObject(name, out int serial)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private int ConvertClientSearchContainer(InjectionValue value)

        {

            int container;

            if (value.Kind == InjectionValueKind.String)

            {

                string name = value.String.Trim();

                if (name.Equals("ground", StringComparison.OrdinalIgnoreCase)) return 1;

                if (name.Equals("my", StringComparison.OrdinalIgnoreCase)) return -1;

                if (!NumberConversions.TryStr2Int(name, out container))

                {

                    if (TryGetObject(name, out int serial)) return serial;

                    throw new NativeSubrutineException($"Unknown search container '{name}'. Use ground, backpack, an object name or a serial.");

                }

            }

            else container = NumberConversions.ToInt(value);

            // Ground() returns zero. Retain the historical Stealth -1 sentinel

            // as well, without changing compact APIs where -1 means inventory.

            return container == 0 || container == -1 ? 1 : container;

        }
```

<a id="helper-17fa6cdb215a19e2"></a>
## `InjectionScript.Runtime.InjectionApiUO.Drag`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `fromX`, `fromY`, `toX`, `toY`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5270`.

`public void Drag(int fromX, int fromY, int toX, int toY)`

**Résultat:** `void`.

**Appels:** `bridge.Drag`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Drag`](FR-Runtime-Helpers-A#helper-ae6f7f3f0ae62883): `bridge.Drag(fromX, fromY, toX, toY)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Drag(int fromX, int fromY, int toX, int toY) => bridge.Drag(fromX, fromY, toX, toY);
```

<a id="helper-13b8a975b4fcde7d"></a>
## `InjectionScript.Runtime.InjectionApiUO.EquipT`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `layer`, `type`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5717`.

`public void EquipT(InjectionValue layer, InjectionValue type)`

**Résultat:** `void`.

**Appels:** `bridge.FindType`, `ResolveType`, `SystemMessage`, `Equip`, `bridge.Equip`, `NumberConversions.ToInt`.

**Conditions:** `obj == 0`; `layer.Kind == InjectionValueKind.String`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](FR-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), -1, bridge.Backpack, -1, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No item found.")`.
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](FR-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(layer.String, obj)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](FR-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(NumberConversions.ToInt(layer), obj)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(layer)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](FR-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void EquipT(InjectionValue layer, InjectionValue type)

        {

            var obj = bridge.FindType(ResolveType(type), -1, bridge.Backpack, -1, true);

            if (obj == 0)

            {

                SystemMessage("No item found.");

                return;

            }



            if (layer.Kind == InjectionValueKind.String)

                Equip(layer.String, obj);

            else

                bridge.Equip(NumberConversions.ToInt(layer), obj);

        }
```

<a id="helper-1f0eda73e8f5ca13"></a>
## `InjectionScript.Runtime.InjectionApiUO.Equipt`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `layer`, `type`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5905`.

`public int Equipt(int layer, int type)`

**Résultat:** `int`.

**Résultat:** `item == 0 ? 0 : bridge.Equip(layer, item)`.

**Appels:** `bridge.FindType`, `bridge.Equip`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](FR-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(type, -1, bridge.Backpack, -1, true)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](FR-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(layer, item)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](FR-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Equipt(int layer, int type)

        {

            int item = bridge.FindType(type, -1, bridge.Backpack, -1, true);

            return item == 0 ? 0 : bridge.Equip(layer, item);

        }
```

<a id="helper-199391bf84b8bf39"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::MoveTo`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `x`, `y`, `z`, `accuracy`, `running`, `accuracyZ`, `optimized`, `stepCallback`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1225`.

`int MoveTo(int x, int y, int z, int accuracy, bool running, int accuracyZ = 255,

                bool optimized = true, string stepCallback = null)`

**Résultat:** `int`.

**Résultat:** `MoveToCanonical(x, y, z, accuracy, running, accuracyZ, optimized, stepCallback)`.

**Appels:** `MoveToCanonical`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveToCanonical`](FR-Runtime-Helpers-7#helper-7749288b170cd1b5): `MoveToCanonical(x, y, z, accuracy, running, accuracyZ, optimized, stepCallback)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
int MoveTo(int x, int y, int z, int accuracy, bool running, int accuracyZ = 255,

                bool optimized = true, string stepCallback = null)

                => MoveToCanonical(x, y, z, accuracy, running, accuracyZ, optimized, stepCallback);
```

<a id="helper-122de3509b6c7202"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1376`.

**Résultat:** `new InjectionValue(bridge.Armor)`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](FR-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "armor": return new InjectionValue(bridge.Armor);
```

<a id="helper-1e19e43953f9ca87"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1798`.

**Résultat:** `InjectionValue.Unit`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetPageText`](FR-Runtime-Helpers-7#helper-73460fb3f74c0e45): `bridge.BookSetPageText(page + 1, state.BookPages[page])`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "booksetpagetext":

                {

                    int page = Math.Max(0, Arg(0) - 1);

                    while (state.BookPages.Count <= page) state.BookPages.Add(string.Empty);

                    state.BookPages[page] = Text(1);

                    bridge.BookSetPageText(page + 1, state.BookPages[page]);

                    return InjectionValue.Unit;

                }
```

<a id="helper-14ef9787c740ea3e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1819`.

**Résultat:** `InjectionValue.Unit`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "clearbadlocationlist": state.BadLocations.Clear(); return InjectionValue.Unit;
```

<a id="helper-10fd624dfcfa2ea5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2030`.

**Résultat:** `InjectionValue.Unit`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearJournalIgnore`](FR-Runtime-Helpers-5#helper-51362c06d1211035): `bridge.ClearJournalIgnore()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "clearjournalignore": bridge.ClearJournalIgnore(); return InjectionValue.Unit;
```

<a id="helper-1a961101dc47b0c6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1544`.

**Résultat:** `InjectionValue.Unit`; `new InjectionValue(state.DressSpeed)`.

**Conditions:** `arguments.Length > 0`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.SetDressSpeed`](FR-Runtime-Helpers-C#helper-c1620738aec3f638): `SetDressSpeed(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "dressspeed":

                    if (arguments.Length > 0) { SetDressSpeed(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(state.DressSpeed);
```

<a id="helper-1e01ecd282c95acb"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1522`.

**Résultat:** `new InjectionValue(bridge.GetScriptName(Arg(0)))`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptName`](FR-Runtime-Helpers-9#helper-979764bb197ce411): `bridge.GetScriptName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getscriptname": return new InjectionValue(bridge.GetScriptName(Arg(0)));
```

<a id="helper-1cc8aa1bae70065b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1578`.

**Résultat:** `new InjectionValue(bridge.GetSkillValue(Text(0), true, false))`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](FR-Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), true, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getskillcurrentvalue": return new InjectionValue(bridge.GetSkillValue(Text(0), true, false));
```

<a id="helper-122342286e4d804c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1247`.

**Résultat:** `new InjectionValue(CompactGrab(arguments))`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](FR-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(arguments)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "grab": return new InjectionValue(CompactGrab(arguments));
```

<a id="helper-1da3669ea6f4da62"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1488`.

**Résultat:** `new InjectionValue(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "ground": return new InjectionValue(0);
```

<a id="helper-17577a5a2b5bfda3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1956`.

**Résultat:** `new InjectionValue(httpHeader)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "http_header": return new InjectionValue(httpHeader);
```

<a id="helper-1b6cddb396f31ce2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1504`.

**Résultat:** `new InjectionValue(bridge.IsFemale(Arg(0, bridge.Self)))`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsFemale`](FR-Runtime-Helpers-E#helper-e2579705171399fd): `bridge.IsFemale(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "isfemale": return new InjectionValue(bridge.IsFemale(Arg(0, bridge.Self)));
```

<a id="helper-1cbb65a27becb975"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1599`.

**Résultat:** `new InjectionValue(bridge.GetGumpCount() > 0 ? 1 : 0)`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount`](FR-Runtime-Helpers-6#helper-64621b9650b3e924): `bridge.GetGumpCount()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "isgump": return new InjectionValue(bridge.GetGumpCount() > 0 ? 1 : 0);
```

<a id="helper-14f65942d7eb6682"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1296`.

**Résultat:** `new InjectionValue(bridge.LastAttack)`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastAttack`](FR-Runtime-Helpers-5#helper-51dabedd8620f36b): `bridge.LastAttack`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "lastattack":

                case "wartargetid": return new InjectionValue(bridge.LastAttack);
```

<a id="helper-1d551c3e6f81d380"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1683`.

**Résultat:** `new InjectionValue(MoveTo(Arg(0), Arg(1), bridge.GetZ(bridge.Self), Arg(3), Arg(4) != 0, 255, Arg(2) != 0))`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::MoveTo`](FR-Runtime-Helpers-1#helper-199391bf84b8bf39): `MoveTo(Arg(0), Arg(1), bridge.GetZ(bridge.Self), Arg(3), Arg(4) != 0, 255, Arg(2) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](FR-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "movexy":

                    return new InjectionValue(MoveTo(Arg(0), Arg(1), bridge.GetZ(bridge.Self), Arg(3), Arg(4) != 0, 255, Arg(2) != 0));
```

<a id="helper-1e4971317e7327c9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1703`.

**Résultat:** `InjectionValue.Unit`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartySay`](FR-Runtime-Helpers-5#helper-5b4dd54cb4f3c7c1): `bridge.PartySay(Text(0), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "partysay": bridge.PartySay(Text(0), 0); return InjectionValue.Unit;
```

<a id="helper-1da96ec3e607319a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1860`.

**Résultat:** `new InjectionValue(bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2)).Select(value => new InjectionValue(value)).ToArray())`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](FR-Runtime-Helpers-D#helper-dd71c8c75041b3cd): `bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "readstaticsxy":

                    return new InjectionValue(bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2)).Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-1f983c64867d67ed"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1821`.

**Résultat:** `InjectionValue.Unit`.

**Conditions:** `x < 0 || x > ushort.MaxValue || y < 0 || y > ushort.MaxValue`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "setbadlocation":

                {

                    int x = Arg(0), y = Arg(1);

                    if (x < 0 || x > ushort.MaxValue || y < 0 || y > ushort.MaxValue)

                        throw new NativeSubrutineException("UO.SetBadLocation requires world X/Y in 0..65535.");

                    state.BadLocations.Add(x + "," + y);

                    return InjectionValue.Unit;

                }
```

<a id="helper-14d3025f2415c2b5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1989`.

**Résultat:** `InjectionValue.Unit`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.SetDress`](FR-Runtime-Helpers-C#helper-c9f216be81e799dd): `SetDress("__stealth_saved_set__")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "setdress": SetDress("__stealth_saved_set__"); return InjectionValue.Unit;
```

<a id="helper-1432cb2754bd1f7b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1990`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCheck`](FR-Runtime-Helpers-F#helper-fb1485e00b69450c): `bridge.TradeCheck(Arg(0), tradeSide - 1, 0, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "tradecheck":

                    // The compatibility reader uses participants 1/2; the legacy

                    // one/three-argument forms use checkbox indices 0/1.

                    int tradeSide = Arg(1);

                    return new InjectionValue(tradeSide is 1 or 2

                        ? bridge.TradeCheck(Arg(0), tradeSide - 1, 0, false) : 0);
```

<a id="helper-178059224763d02d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1334`.

**Résultat:** `new InjectionValue(state.MoveThroughCorner)`.

**Conditions:** `arguments.Length > 0`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "movethroughcorner": if (arguments.Length > 0) state.MoveThroughCorner = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveThroughCorner);
```

<a id="helper-1114d0aca126fde8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2844`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](FR-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<a id="helper-17111d5c209122e5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2844`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](FR-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<a id="helper-1387a61308ce822c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3019`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RenameMobile`](FR-Runtime-Helpers-8#helper-86693446ce07994f): `bridge.RenameMobile(Arg(0, bridge.LastTarget), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](FR-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](FR-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "rename": bridge.RenameMobile(Arg(0, bridge.LastTarget), Text(1)); break;
```

<a id="helper-1d212f3bf5c64e7c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3029`.

**Conditions:** `arguments.Length > 1`.

**Appels:**
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](FR-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](FR-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "setdefault":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    break;
```

<a id="helper-1eba0520ab4ebf71"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3053`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowJournal`](FR-Runtime-Helpers-B#helper-b1efd5ddca8003bd): `bridge.ShowJournal()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "showjournal": bridge.ShowJournal(); break;
```

<a id="helper-1a75130fcbd459ed"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3081`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "shutdownwindows":

                    throw new NativeSubrutineException("shutdownwindows is intentionally blocked: scripts may not shut down Windows.");
```

<a id="helper-1cab56e6adce20d0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3054`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](FR-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](FR-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "snoop": bridge.UseObject(Arg(0, bridge.LastTarget)); break;
```

<a id="helper-19d7a64d56d60a30"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3074`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](FR-Runtime-Helpers-6#helper-6e1579df57826268): `UnsetReceivingContainer()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "unsetcatchbag": UnsetReceivingContainer(); break;
```

<a id="helper-13f003c9fc271734"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3062`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](FR-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](FR-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "waitgumpentry":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1));

                    break;
```

<a id="helper-10f9deb95a1e9e5b"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `type`, `notoriety`, `distance`, `nearest`, `maxZ`, `color`, `includeSelf`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4974`.

`private int FindFilteredMobileSerial(int type, InjectionValue notoriety, int distance, bool nearest,

            int maxZ, int color, bool includeSelf)`

**Résultat:** `int`.

**Résultat:** `mobiles.FirstOrDefault()`.

**Appels:** `FilterMobiles`, `mobiles.OrderBy(id => bridge.GetDistance(id)).ThenBy`, `mobiles.OrderBy`, `mobiles.FirstOrDefault`.

**Conditions:** `nearest`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.FilterMobiles`](FR-Runtime-Helpers-0#helper-072b21f0062ab0b3): `FilterMobiles(distance, notoriety, new InjectionValue(type), maxZ, color, includeSelf)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](FR-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private int FindFilteredMobileSerial(int type, InjectionValue notoriety, int distance, bool nearest,

            int maxZ, int color, bool includeSelf)

        {

            IEnumerable<int> mobiles = FilterMobiles(distance, notoriety, new InjectionValue(type), maxZ, color, includeSelf);

            if (nearest)

                mobiles = mobiles.OrderBy(id => bridge.GetDistance(id)).ThenBy(id => id);

            return mobiles.FirstOrDefault();

        }
```

<a id="helper-149313f30e67ae7e"></a>
## `InjectionScript.Runtime.InjectionApiUO.GListPosName`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `index`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3284`.

`public string GListPosName(int index)`

**Résultat:** `string`.

**Résultat:** `index >= 0 && index < globalList.Count ? globalList[index].Key : string.Empty`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string GListPosName(int index) => index >= 0 && index < globalList.Count ? globalList[index].Key : string.Empty;
```

<a id="helper-1ec5610288d63166"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFoundedTextTimer`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5492`.

`public int GetFoundedTextTimer()`

**Résultat:** `int`.

**Résultat:** `selectedJournalEntry != null ? JournalEntryTime(selectedJournalEntry.Timestamp) : 0`.

**Appels:** `JournalEntryTime`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.JournalEntryTime`](FR-Runtime-Helpers-D#helper-dc5c2005cb4a8ac5): `JournalEntryTime(selectedJournalEntry.Timestamp)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetFoundedTextTimer() => selectedJournalEntry != null ? JournalEntryTime(selectedJournalEntry.Timestamp) : 0;
```

<a id="helper-152c28cc9470f65f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `x`, `y`, `index`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6202`.

`public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue index)`

**Résultat:** `InjectionValue`.

**Résultat:** `GetStaticTileAt(x, y, new InjectionValue(bridge.WorldNumber), index)`.

**Appels:** `GetStaticTileAt`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`](FR-Runtime-Helpers-4#helper-46d993294172dfa2): `GetStaticTileAt(x, y, new InjectionValue(bridge.WorldNumber), index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](FR-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue index)

            => GetStaticTileAt(x, y, new InjectionValue(bridge.WorldNumber), index);
```

<a id="helper-1f5633265a73bcf9"></a>
## `InjectionScript.Runtime.InjectionApiUO.Grab`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4369`.

`public int Grab()`

**Résultat:** `int`.

**Résultat:** `bridge.RequestInteractiveGrabTarget()`.

**Appels:** `bridge.RequestInteractiveGrabTarget`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveGrabTarget`](FR-Runtime-Helpers-9#helper-94efdc1846dbdcf6): `bridge.RequestInteractiveGrabTarget()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Grab() => bridge.RequestInteractiveGrabTarget();
```

<a id="helper-11ddd0f7e4a8abc0"></a>
## `InjectionScript.Runtime.InjectionApiUO.Hidden`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `idText`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3767`.

`public int Hidden(string idText)`

**Résultat:** `int`.

**Résultat:** `Hidden(GetObject(idText))`.

**Appels:** `Hidden`, `GetObject`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.Hidden`](FR-Runtime-Helpers-F#helper-fb1ebcc94971dab1): `Hidden(GetObject(idText))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(idText)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Hidden(string idText) => Hidden(GetObject(idText));
```

<a id="helper-1f4b2be49b03433e"></a>
## `InjectionScript.Runtime.InjectionApiUO.Hide`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3184`.

`public void Hide()`

**Résultat:** `void`.

**Appels:** `bridge.RequestInteractiveHideTarget`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveHideTarget`](FR-Runtime-Helpers-B#helper-bfd98aef92996327): `bridge.RequestInteractiveHideTarget()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Hide()

        {

            // Action command: the bridge owns UI/error reporting. A missing/non-interactive

            // target surface must not turn a void compatibility command into a script failure.

            bridge.RequestInteractiveHideTarget();

        }
```

<a id="helper-1e0b78a06ab57ff9"></a>
## `InjectionScript.Runtime.InjectionApiUO.Hide`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `serial`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3191`.

`public void Hide(InjectionValue serial)`

**Résultat:** `void`.

**Appels:** `bridge.ClientHide`, `NumberConversions.ToInt`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`](FR-Runtime-Helpers-2#helper-207c56325672a43e): `bridge.ClientHide(NumberConversions.ToInt(serial))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(serial)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Hide(InjectionValue serial)

        {

            bridge.ClientHide(NumberConversions.ToInt(serial));

        }
```

<a id="helper-19f8a4eace7437b6"></a>
## `InjectionScript.Runtime.InjectionApiUO.Int2Hex`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `value`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3787`.

`public string Int2Hex(InjectionValue value)`

**Résultat:** `string`.

**Résultat:** `NumberConversions.ToHex(NumberConversions.ToInt(value))`.

**Appels:** `NumberConversions.ToHex`, `NumberConversions.ToInt`.

**Appels:**
- [`InjectionScript.Runtime.NumberConversions.ToHex`](FR-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(NumberConversions.ToInt(value))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string Int2Hex(InjectionValue value) => NumberConversions.ToHex(NumberConversions.ToInt(value));
```

<a id="helper-1c54dea33128cbd9"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsNpc`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3643`.

`public int IsNpc(int id)`

**Résultat:** `int`.

**Résultat:** `bridge.IsNpc(id)`.

**Appels:** `bridge.IsNpc`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsNpc`](FR-Runtime-Helpers-0#helper-00a76c3e63d68c20): `bridge.IsNpc(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int IsNpc(int id) => bridge.IsNpc(id);
```

<a id="helper-174e3f1711c255a3"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsWaterTile`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `x`, `y`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3307`.

`public int IsWaterTile(InjectionValue x, InjectionValue y)`

**Résultat:** `int`.

**Résultat:** `bridge.IsWaterTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.

**Appels:** `bridge.IsWaterTile`, `NumberConversions.ToInt`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsWaterTile`](FR-Runtime-Helpers-7#helper-7c40fe2ad071ff48): `bridge.IsWaterTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(y)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int IsWaterTile(InjectionValue x, InjectionValue y) => bridge.IsWaterTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<a id="helper-14f838d465e5408e"></a>
## `InjectionScript.Runtime.InjectionApiUO.JournalSerial`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `index`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5411`.

`public string JournalSerial(int index)`

**Résultat:** `string`.

**Résultat:** `bridge.JournalSerial(index)`.

**Appels:** `bridge.JournalSerial`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalSerial`](FR-Runtime-Helpers-D#helper-d1c5e4d2e9f5248f): `bridge.JournalSerial(index)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string JournalSerial(int index) => bridge.JournalSerial(index);
```

<a id="helper-15518b60f8a79430"></a>
## `InjectionScript.Runtime.InjectionApiUO.LastTargetY`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3796`.

`public int LastTargetY()`

**Résultat:** `int`.

**Résultat:** `bridge is ITargetSnapshotBridge snapshot ? snapshot.LastTargetY : bridge.GetY(bridge.LastTarget)`.

**Appels:** `bridge.GetY`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](FR-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](FR-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int LastTargetY() => bridge is ITargetSnapshotBridge snapshot ? snapshot.LastTargetY : bridge.GetY(bridge.LastTarget);
```

<a id="helper-154b50b709d95991"></a>
## `InjectionScript.Runtime.InjectionApiUO.Move`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3529`.

`public int Move()`

**Résultat:** `int`.

**Résultat:** `result`.

**Appels:** `bridge.Move`, `Timer`.

**Conditions:** `result != 0`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Move`](FR-Runtime-Helpers-5#helper-51e2f2df2f86bdb0): `bridge.Move()`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](FR-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Move()

        {

            int result = bridge.Move();

            if (result != 0)

                ticksAnim = Timer();

            return result;

        }
```

<a id="helper-16d312481b015d81"></a>
## `InjectionScript.Runtime.InjectionApiUO.OpenContainer`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3930`.

`public void OpenContainer(InjectionValue id)`

**Résultat:** `void`.

**Appels:** `bridge.OpenContainer`, `GetObject`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenContainer`](FR-Runtime-Helpers-8#helper-84a5017954c13902): `bridge.OpenContainer(GetObject(id), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void OpenContainer(InjectionValue id) => bridge.OpenContainer(GetObject(id), 0);
```

<a id="helper-1c25310a89145870"></a>
## `InjectionScript.Runtime.InjectionApiUO.PMove`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `x`, `y`, `z`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3505`.

`public void PMove(int x, int y, int z)`

**Résultat:** `void`.

**Appels:** `PMove`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.PMove`](FR-Runtime-Helpers-B#helper-b8fb8f0fb20060e6): `PMove(x, y)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void PMove(int x, int y, int z) => PMove(x, y);
```

<a id="helper-13660913ea1708f6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ReceiveObjectName`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `id`, `timeout`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3929`.

`public void ReceiveObjectName(InjectionValue id, InjectionValue timeout)`

**Résultat:** `void`.

**Appels:** `bridge.ReceiveObjectName`, `GetObject`, `NumberConversions.ToInt`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReceiveObjectName`](FR-Runtime-Helpers-6#helper-6ede7c066513a832): `bridge.ReceiveObjectName(GetObject(id), NumberConversions.ToInt(timeout))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void ReceiveObjectName(InjectionValue id, InjectionValue timeout) => bridge.ReceiveObjectName(GetObject(id), NumberConversions.ToInt(timeout));
```

<a id="helper-1127a889e367028d"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`

Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.

**Paramètres:** `getter`, `names`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:981`.

`void AddInteger(Func<int> getter, params string[] names)`

**Résultat:** `void`.

**Appels:** `metadata.NativeSubrutineExists`, `metadata.Add`, `metadata.IntrinsicVariableExists`, `metadata.AddIntrinsicVariable`.

**Conditions:** `!metadata.NativeSubrutineExists(name, 0)`; `!metadata.IntrinsicVariableExists(name)`.

**Appels:**
- [`InjectionScript.Runtime.Metadata.NativeSubrutineExists`](FR-Runtime-Helpers-D#helper-d277bd32545f6cd4): `metadata.NativeSubrutineExists(name, 0)`.
- [`InjectionScript.Runtime.Metadata.Add`](FR-Runtime-Helpers-9#helper-9e27344c28b77f5b): `metadata.Add(new NativeSubrutineDefinition(name, getter))`.
- [`InjectionScript.Runtime.Metadata.IntrinsicVariableExists`](FR-Runtime-Helpers-B#helper-b2372a7e4d1be25e): `metadata.IntrinsicVariableExists(name)`.
- [`InjectionScript.Runtime.Metadata.AddIntrinsicVariable`](FR-Runtime-Helpers-9#helper-92036741a6b85707): `metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter))`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
void AddInteger(Func<int> getter, params string[] names)

            {

                foreach (string shortName in names)

                {

                    string name = "UO." + shortName;

                    if (!metadata.NativeSubrutineExists(name, 0))

                        metadata.Add(new NativeSubrutineDefinition(name, getter));

                    if (!metadata.IntrinsicVariableExists(name))

                        metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter));

                }

            }
```

<a id="helper-1b7ec99ebaac6a6e"></a>
## `InjectionScript.Runtime.InjectionApiUO.TicksTarget`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3366`.

`public int TicksTarget()`

**Résultat:** `int`.

**Résultat:** `ticksTarget`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int TicksTarget() => ticksTarget;
```

<a id="helper-1fe1ff4b641f859e"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseAbility`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `abilityName`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5886`.

`public int UseAbility(string abilityName)`

**Résultat:** `int`.

**Résultat:** `abilityId > 0 ? bridge.UseAbility(abilityId) : 0`.

**Appels:** `bridge.ResolveAbility`, `bridge.UseAbility`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveAbility`](FR-Runtime-Helpers-3#helper-3d375a1f8be97ca8): `bridge.ResolveAbility(abilityName)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`](FR-Runtime-Helpers-6#helper-64cbbf3b72112897): `bridge.UseAbility(abilityId)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int UseAbility(string abilityName)

        {

            int abilityId = bridge.ResolveAbility(abilityName);

            return abilityId > 0 ? bridge.UseAbility(abilityId) : 0;

        }
```

<a id="helper-1dd638591e5553ef"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitMenu`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `prompt`, `choice`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3259`.

`public void WaitMenu(string prompt, string choice)`

**Résultat:** `void`.

**Appels:** `bridge.WaitMenu`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt, string choice)

            => bridge.WaitMenu(prompt, choice);
```

<a id="helper-1d8ff5e268bceb82"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `delay`, `menuCount`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3310`.

`public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount)`

**Résultat:** `int`.

**Résultat:** `WaitingForMenu(delay, menuCount, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero)`.

**Appels:** `WaitingForMenu`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](FR-Runtime-Helpers-6#helper-60bebe6b17e89fb4): `WaitingForMenu(delay, menuCount, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount) => WaitingForMenu(delay, menuCount, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero);
```

<a id="helper-16bd62baa91c74d2"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `delay`, `menuCount`, `blockMenu`, `menuName`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3312`.

`public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu, InjectionValue menuName)`

**Résultat:** `int`.

**Résultat:** `WaitingForMenu(delay, menuCount, blockMenu, menuName, InjectionValue.Zero)`.

**Appels:** `WaitingForMenu`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](FR-Runtime-Helpers-6#helper-60bebe6b17e89fb4): `WaitingForMenu(delay, menuCount, blockMenu, menuName, InjectionValue.Zero)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu, InjectionValue menuName) => WaitingForMenu(delay, menuCount, blockMenu, menuName, InjectionValue.Zero);
```

<a id="helper-15de8bcbcf0cc470"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Dexterity]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1032`.

**Résultat:** `bridge.Dexterity`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](FR-Runtime-Helpers-F#helper-f76f5f03e7989549): `bridge.Dexterity`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.Dexterity
```

<a id="helper-121f7cf3eb269d76"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDead]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1058`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
IsDeadState
```

<a id="helper-12c2c25ce65e439f"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetLife]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1024`.

**Résultat:** `bridge.GetHP(bridge.Self)`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](FR-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetHP(bridge.Self)
```

<a id="helper-1e33f9c4cfea6f7f"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStam]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1028`.

**Résultat:** `bridge.Stamina`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](FR-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.Stamina
```

<a id="helper-17490af25722c9a0"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsParalyzed]`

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

<a id="helper-18776c6d5ec0923c"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsPoisoned]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1062`.

`serial`

**Résultat:** `serial`.

**Résultat:** `bridge.Poisoned(serial)`.

**Appels:** `bridge.Poisoned`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](FR-Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(serial)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Poisoned(serial)
```

<a id="helper-1fb103c9689c01b3"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Résultat:** `getter(bridge.Self)`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-13abd4598139e0b2"></a>
## `InjectionScript.Runtime.Metadata.TryGetNativeSubrutine`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `name`, `arguments`, `definition`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/Metadata.cs:20`.

`public bool TryGetNativeSubrutine(string name,IEnumerable<InjectionValue> arguments,out NativeSubrutineDefinition definition)`

**Résultat:** `bool`.

**Résultat:** `nativeSubrutines.TryGet(name,arguments,out definition)`.

**Appels:** `nativeSubrutines.TryGet`.

**Appels:**
- [`InjectionScript.Runtime.NativeSubrutineMetadata.TryGet`](FR-Runtime-Helpers-7#helper-7bf19327e53cb5e6): `nativeSubrutines.TryGet(name,arguments,out definition)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public bool TryGetNativeSubrutine(string name,IEnumerable<InjectionValue> arguments,out NativeSubrutineDefinition definition) => nativeSubrutines.TryGet(name,arguments,out definition);
```

<a id="helper-174f8bcec7d1d0b2"></a>
## `InjectionScript.Runtime.NativeSubrutineMetadata.Add`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `subrutineDef`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeSubrutineMetadata.cs:24`.

`public void Add(NativeSubrutineDefinition subrutineDef)`

**Résultat:** `void`.

**Appels:** `subrutines.Add`, `subrutineDef.GetSignature`, `byName.TryGetValue`, `byName.Add`, `arities.TryGetValue`, `arities.Add`, `overloads.Add`.

**Conditions:** `!byName.TryGetValue(subrutineDef.Name, out var arities)`; `!arities.TryGetValue(subrutineDef.ArgumentCount, out var overloads)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Add(NativeSubrutineDefinition subrutineDef)
        {
            subrutines.Add(subrutineDef.GetSignature(), subrutineDef);
            if (!byName.TryGetValue(subrutineDef.Name, out var arities))
                byName.Add(subrutineDef.Name, arities = new Dictionary<int, List<NativeSubrutineDefinition>>());
            if (!arities.TryGetValue(subrutineDef.ArgumentCount, out var overloads))
                arities.Add(subrutineDef.ArgumentCount, overloads = new List<NativeSubrutineDefinition>());
            overloads.Add(subrutineDef);
        }
```

<a id="helper-13a639ed21dbbdd3"></a>
## `InjectionScript.Runtime.State.RuntimeDictionary.TryGet`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `name`, `value`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/RuntimeDictionary.cs:80`.

`public bool TryGet(string name, out T value)`

**Résultat:** `bool`.

**Résultat:** `items.TryGetValue(name, out value)`.

**Appels:** `items.TryGetValue`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public bool TryGet(string name, out T value)

        {

            lock (itemsLock)

            {

                return items.TryGetValue(name, out value);

            }

        }
```
