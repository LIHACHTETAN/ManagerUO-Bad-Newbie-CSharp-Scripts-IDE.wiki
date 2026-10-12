[uk](Runtime-Helpers-B) · [ru](RU-Runtime-Helpers-B) · [en](EN-Runtime-Helpers-B) · [de](DE-Runtime-Helpers-B) · [fr](FR-Runtime-Helpers-B) · [it](IT-Runtime-Helpers-B) · [es](ES-Runtime-Helpers-B) · [zh-tw](ZH-TW-Runtime-Helpers-B) · [ja](JA-Runtime-Helpers-B) · [ko](KO-Runtime-Helpers-B)

# Funciones auxiliares B

Código interno de implementación; no es un script independiente.

<a id="helper-bd8a0688d674ff72"></a>
## `ClassicUO.CSharp.CSharpCallbacks.CommandWords`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `command`

**Origen:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:449`.

`private static string[] CommandWords(string command)`

**Resultado:** `string[]`.

**Resultado:** `words.ToArray()`.

**Llamadas:** `word.Append`, `char.IsWhiteSpace`, `words.Add`, `word.ToString`, `word.Clear`, `words.ToArray`.

**Condiciones:** `quote != '\0'`; `letter == quote`; `letter is '\'' or '"'`; `char.IsWhiteSpace(letter)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private static string[] CommandWords(string command)
    {
        var words = new List<string>(); var word = new System.Text.StringBuilder(); char quote = '\0'; bool started = false;
        foreach (char letter in command)
        {
            if (quote != '\0') { if (letter == quote) quote = '\0'; else word.Append(letter); started = true; }
            else if (letter is '\'' or '"') { quote = letter; started = true; }
            else if (char.IsWhiteSpace(letter)) { if (started) { words.Add(word.ToString()); word.Clear(); started = false; } }
            else { word.Append(letter); started = true; }
        }
        if (quote != '\0') throw new ArgumentException("Unclosed quote in callback command.");
        if (started) words.Add(word.ToString());
        return words.ToArray();
    }
```

<a id="helper-b47230c0e087c395"></a>
## `ClassicUO.CSharp.CSharpCallbacks.IsRunning`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `name`

**Origen:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:168`.

`public bool IsRunning(string name)`

**Resultado:** `bool`.

**Llamadas:** `Verify`, `active.Any`.

**Llamadas:**
- [`ClassicUO.CSharp.CSharpCallbacks.Verify`](ES-Runtime-Helpers-1#helper-10c404164737c275): `Verify()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public bool IsRunning(string name)
    {
        Verify();
        lock (sync) return active.Any(call => call.Name.Equals((name ?? "").Trim(), StringComparison.OrdinalIgnoreCase)
            && !call.Cancellation.IsCancellationRequested);
    }
```

<a id="helper-bae6455f81a15f1e"></a>
## `ClassicUO.Game.GameActions.Attack`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `world`, `serial`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:265`.

`public static void Attack(World world, uint serial)`

**Resultado:** `void`.

**Llamadas:** `world.Mobiles.Get`, `UIManager.Add`, `Socket.Send_AttackRequest`.

**Condiciones:** `ProfileManager.CurrentProfile.EnabledCriminalActionQuery`; `m != null && (world.Player.NotorietyFlag == NotorietyFlag.Innocent || world.Player.NotorietyFlag == NotorietyFlag.Ally) && m.NotorietyFlag == NotorietyFlag.Innocent && m != world.Player`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public static void Attack(World world, uint serial)
        {
            if (ProfileManager.CurrentProfile.EnabledCriminalActionQuery)
            {
                Mobile m = world.Mobiles.Get(serial);

                if (m != null && (world.Player.NotorietyFlag == NotorietyFlag.Innocent || world.Player.NotorietyFlag == NotorietyFlag.Ally) && m.NotorietyFlag == NotorietyFlag.Innocent && m != world.Player)
                {
                    QuestionGump messageBox = new QuestionGump
                    (
                        world,
                        ResGeneral.ThisMayFlagYouCriminal,
                        s =>
                        {
                            if (s)
                            {
                                Socket.Send_AttackRequest(serial);
                            }
                        }
                    );

                    UIManager.Add(messageBox);

                    return;
                }
            }

            world.TargetManager.NewTargetSystemSerial = serial;
            world.TargetManager.LastAttack = serial;
            Socket.Send_AttackRequest(serial);
        }
```

<a id="helper-b1a1ec0ca009b518"></a>
## `ClassicUO.Game.GameActions.RequestPartyQuit`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `player`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:559`.

`public static void RequestPartyQuit(PlayerMobile player)`

**Resultado:** `void`.

**Llamadas:** `Socket.Send_PartyRemoveRequest`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public static void RequestPartyQuit(PlayerMobile player)
        {
            Socket.Send_PartyRemoveRequest(player.Serial);
        }
```

<a id="helper-b12446f8fb4564b0"></a>
## `ClassicUO.Game.GameActions.RequestPartyRemoveMember`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `serial`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:554`.

`public static void RequestPartyRemoveMember(uint serial)`

**Resultado:** `void`.

**Llamadas:** `Socket.Send_PartyRemoveRequest`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public static void RequestPartyRemoveMember(uint serial)
        {
            Socket.Send_PartyRemoveRequest(serial);
        }
```

<a id="helper-b9fcdf6fcf0df505"></a>
## `ClassicUO.Game.GameActions.UseSecondaryAbility`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `world`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:957`.

`public static void UseSecondaryAbility(World world)`

**Resultado:** `void`.

**Llamadas:** `SendAbility`.

**Condiciones:** `world?.Player == null`; `((byte) ability & 0x80) == 0`.

**Llamadas:**
- [`ClassicUO.Game.GameActions.SendAbility`](ES-Runtime-Helpers-D#helper-d40a88a7d6ca9cc8): `SendAbility(world, (byte)ability, false)`.
- [`ClassicUO.Game.GameActions.SendAbility`](ES-Runtime-Helpers-D#helper-d40a88a7d6ca9cc8): `SendAbility(world, 0, false)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public static void UseSecondaryAbility(World world)
        {
            if (world?.Player == null)
                return;

            ref Ability ability = ref world.Player.Abilities[1];

            if (((byte) ability & 0x80) == 0)
            {
                for (int i = 0; i < 2; i++)
                {
                    world.Player.Abilities[i] &= (Ability) 0x7F;
                }

                SendAbility(world, (byte)ability, false);
            }
            else
            {
                SendAbility(world, 0, false);
            }

            ability ^= (Ability) 0x80;
        }
```

<a id="helper-b514c45414447071"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateGumpButton`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `gumpId`, `buttonId`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3007`.

`public int ActivateGumpButton(int gumpId, int buttonId)`

**Resultado:** `int`.

**Resultado:** `Invoke(() => ActivateGumpButtonUnsafe(ResolveGumpUnsafe(gumpId), buttonId))`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => ActivateGumpButtonUnsafe(ResolveGumpUnsafe(gumpId), buttonId))`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => ActivateGumpButtonUnsafe(ResolveGumpUnsafe(gumpId), buttonId))`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateGumpButtonUnsafe`](ES-Runtime-Helpers-B#helper-b00305a3a7205adf): `ActivateGumpButtonUnsafe(ResolveGumpUnsafe(gumpId), buttonId)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveGumpUnsafe`](ES-Runtime-Helpers-6#helper-6be4382124394f57): `ResolveGumpUnsafe(gumpId)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int ActivateGumpButton(int gumpId, int buttonId)

            => Invoke(() => ActivateGumpButtonUnsafe(ResolveGumpUnsafe(gumpId), buttonId));
```

<a id="helper-b00305a3a7205adf"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateGumpButtonUnsafe`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `gump`, `buttonId`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3013`.

`private static int ActivateGumpButtonUnsafe(Gump gump, int buttonId)`

**Resultado:** `int`.

**Resultado:** `0`; `1`.

**Llamadas:** `logical.Fields.FirstOrDefault`, `logical.ChangePage`, `logical.OnButtonClick`, `Descendants(gump).OfType<Button>()

                .FirstOrDefault`, `Descendants(gump).OfType<Button>`, `Descendants`, `gump.ChangePage`, `gump.OnButtonClick`.

**Condiciones:** `gump == null`; `gump is SessionServerGump logical`; `field == null || logical.IsDisposed`; `field.Action == ButtonAction.SwitchPage`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Descendants`](ES-Runtime-Helpers-5#helper-5a0da395fbb9a763): `Descendants(gump)`.
- [`ClassicUO.Game.UI.Gumps.Gump.ChangePage`](ES-Runtime-Helpers-9#helper-9dcbd194ab52a677): `gump.ChangePage(button.ToPage)`.
- [`ClassicUO.Game.UI.Gumps.Gump.OnButtonClick`](ES-Runtime-Helpers-7#helper-7709df549ab14e0e): `gump.OnButtonClick(button.ButtonID)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private static int ActivateGumpButtonUnsafe(Gump gump, int buttonId)

        {

            if (gump == null)

                return 0;



            if (gump is SessionServerGump logical)

            {

                var field = logical.Fields.FirstOrDefault(f => f.IsButton && f.ButtonId == buttonId);

                if (field == null || logical.IsDisposed) return 0;

                if (field.Action == ButtonAction.SwitchPage) logical.ChangePage(field.ToPage);

                else logical.OnButtonClick(field.ButtonId);

                return 1;

            }

            Button button = Descendants(gump).OfType<Button>()

                .FirstOrDefault(control => control.ButtonID == buttonId);

            if (button == null)

                return 0;



            if (button.ButtonAction == ButtonAction.SwitchPage)

                gump.ChangePage(button.ToPage);

            else

                gump.OnButtonClick(button.ButtonID);



            return 1;

        }
```

<a id="helper-bae4387b6e5cc548"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddObject`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `name`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:719`.

`public void AddObject(string name)`

**Resultado:** `void`.

**Llamadas:** `string.IsNullOrWhiteSpace`, `Error`, `State.Objects.Remove`, `SelectObject`, `State.Objects.Set`, `ReportStatus`.

**Condiciones:** `string.IsNullOrWhiteSpace(name) || _csharpState == null`; `result is Entity entity`; `result != null`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](ES-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.AddObject: object name is empty")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectObject`](ES-Runtime-Helpers-D#helper-d44a4e220647ecf6): `SelectObject()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReportStatus`](ES-Runtime-Helpers-4#helper-4ae64a5b7df51418): `ReportStatus($"Object '{name}' = 0x{entity.Serial:X8}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](ES-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.AddObject: select an item or mobile, not a map tile")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void AddObject(string name)

        {

            if (string.IsNullOrWhiteSpace(name) || _csharpState == null)

            {

                Error("UO.AddObject: object name is empty");

                return;

            }



            State.Objects.Remove(name);

            GameObject result = SelectObject();

            if (result is Entity entity)

            {

                State.Objects.Set(name, (int)entity.Serial);

                ReportStatus($"Object '{name}' = 0x{entity.Serial:X8}");

            }

            else if (result != null)

                Error("UO.AddObject: select an item or mobile, not a map tile");

        }
```

<a id="helper-b3e14f363e684ee9"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookGetPageText`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `page`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1795`.

`public string BookGetPageText(int page)`

**Resultado:** `string`.

**Resultado:** `Invoke(() => GetOpenBook()?.YokoGetPageText(page) ?? string.Empty)`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GetOpenBook()?.YokoGetPageText(page) ?? string.Empty)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GetOpenBook()?.YokoGetPageText(page) ?? string.Empty)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetOpenBook`](ES-Runtime-Helpers-0#helper-04a957769c196b55): `GetOpenBook()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string BookGetPageText(int page) => Invoke(() => GetOpenBook()?.YokoGetPageText(page) ?? string.Empty);
```

<a id="helper-bbd923faacaec229"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrintEx`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `id`, `color`, `font`, `msg`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1846`.

`public void CharPrintEx(int id, int color, int font, string msg)`

**Resultado:** `void`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { using var journalContext = new JournalMessageContext("script"); Entity target = _world.Get(unchecked((uint)id)); if (target == null || target.IsDestroyed || string.IsNullOrEmpty(msg)) { ReportStatus($"UO.ClientPrintEx target is unavailable: 0x{(uint)id:X8}"); return; } byte selectedFont = (byte)Math.Clamp(font, byte.MinValue, byte.MaxValue); GameActions.Print(_world, target, msg, unchecked((ushort)color), GameActions.LOCAL_OVERHEAD_MESSAGE_TYPE, selectedFont, true); ReportStatus($"UO.ClientPrintEx delivered over 0x{(uint)id:X8} with font {selectedFont}"); })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { using var journalContext = new JournalMessageContext("script"); Entity target = _world.Get(unchecked((uint)id)); if (target == null || target.IsDestroyed || string.IsNullOrEmpty(msg)) { ReportStatus($"UO.ClientPrintEx target is unavailable: 0x{(uint)id:X8}"); return; } byte selectedFont = (byte)Math.Clamp(font, byte.MinValue, byte.MaxValue); GameActions.Print(_world, target, msg, unchecked((ushort)color), GameActions.LOCAL_OVERHEAD_MESSAGE_TYPE, selectedFont, true); ReportStatus($"UO.ClientPrintEx delivered over 0x{(uint)id:X8} with font {selectedFont}"); })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.World.Get`](ES-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReportStatus`](ES-Runtime-Helpers-4#helper-4ae64a5b7df51418): `ReportStatus($"UO.ClientPrintEx target is unavailable: 0x{(uint)id:X8}")`.
- [`ClassicUO.Game.GameActions.Print`](ES-Runtime-Helpers-4#helper-44b170b4329ed744): `GameActions.Print(_world, target, msg, unchecked((ushort)color), GameActions.LOCAL_OVERHEAD_MESSAGE_TYPE, selectedFont, true)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReportStatus`](ES-Runtime-Helpers-4#helper-4ae64a5b7df51418): `ReportStatus($"UO.ClientPrintEx delivered over 0x{(uint)id:X8} with font {selectedFont}")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void CharPrintEx(int id, int color, int font, string msg) => Invoke(() =>

        {

            using var journalContext = new JournalMessageContext("script");

            Entity target = _world.Get(unchecked((uint)id));

            if (target == null || target.IsDestroyed || string.IsNullOrEmpty(msg))

            {

                ReportStatus($"UO.ClientPrintEx target is unavailable: 0x{(uint)id:X8}");

                return;

            }



            byte selectedFont = (byte)Math.Clamp(font, byte.MinValue, byte.MaxValue);

            GameActions.Print(_world, target, msg, unchecked((ushort)color),

                GameActions.LOCAL_OVERHEAD_MESSAGE_TYPE, selectedFont, true);

            ReportStatus($"UO.ClientPrintEx delivered over 0x{(uint)id:X8} with font {selectedFont}");

        });
```

<a id="helper-b5c773b691289aa8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Count`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `type`, `color`, `containerId`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2699`.

`public int Count(int type, int color, int containerId)`

**Resultado:** `int`.

**Resultado:** `_findFullQuantity`.

**Llamadas:** `FindType`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](ES-Runtime-Helpers-0#helper-045e1b40d9b8d484): `FindType(type, color, containerId, State.FindDistance, true)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Count(int type, int color, int containerId)

        {

            FindType(type, color, containerId, State.FindDistance, true);

            return _findFullQuantity;

        }
```

<a id="helper-bb9b4edebd52ec71"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindTrade`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `index`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:246`.

`private ISessionTrade FindTrade(int index)`

**Resultado:** `ISessionTrade`.

**Resultado:** `index < 0 ? null : _world.Trades.Snapshot().ElementAtOrDefault(index)`.

**Llamadas:** `_world.Trades.Snapshot().ElementAtOrDefault`, `_world.Trades.Snapshot`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private ISessionTrade FindTrade(int index) => index < 0 ? null : _world.Trades.Snapshot().ElementAtOrDefault(index);
```

<a id="helper-b4d930f8bd468b22"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAbilityName`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `abilityId`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2219`.

`public string GetAbilityName(int abilityId)`

**Resultado:** `string`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string GetAbilityName(int abilityId) => abilityId >= 1 && abilityId <= AbilityData.Abilities.Length

            ? AbilityData.Abilities[abilityId - 1].Name

            : string.Empty;
```

<a id="helper-b37c85b903c71b6b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetCharactersForCurrentShard`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:488`.

`public string[] GetCharactersForCurrentShard()`

**Resultado:** `string[]`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.SessionControl is { } session) return session.Characters; string account = !string.IsNullOrEmpty(LoginScene.Account) ? LoginScene.Account : Settings.GlobalSettings.Username; string server = _world.ResolveProfileServerName(); string[] known = LastCharacterManager.GetKnownCharacters(account, server); if (known.Length != 0) return known; LoginScene loginScene = Client.Game?.GetScene<LoginScene>(); if (loginScene?.Characters != null) { string[] current = loginScene.Characters .Where(name => !string.IsNullOrWhiteSpace(name)) .ToArray(); if (current.Length != 0) return current; } string currentName = _world.Player?.Name ?? string.Empty; return string.IsNullOrWhiteSpace(currentName) ? Array.Empty<string>() : new[] { currentName }; })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.SessionControl is { } session) return session.Characters; string account = !string.IsNullOrEmpty(LoginScene.Account) ? LoginScene.Account : Settings.GlobalSettings.Username; string server = _world.ResolveProfileServerName(); string[] known = LastCharacterManager.GetKnownCharacters(account, server); if (known.Length != 0) return known; LoginScene loginScene = Client.Game?.GetScene<LoginScene>(); if (loginScene?.Characters != null) { string[] current = loginScene.Characters .Where(name => !string.IsNullOrWhiteSpace(name)) .ToArray(); if (current.Length != 0) return current; } string currentName = _world.Player?.Name ?? string.Empty; return string.IsNullOrWhiteSpace(currentName) ? Array.Empty<string>() : new[] { currentName }; })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.World.ResolveProfileServerName`](ES-Runtime-Helpers-7#helper-783a446417259bc1): `_world.ResolveProfileServerName()`.
- [`ClassicUO.Game.Managers.LastCharacterManager.GetKnownCharacters`](ES-Runtime-Helpers-C#helper-c5df56a27bac5392): `LastCharacterManager.GetKnownCharacters(account, server)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string[] GetCharactersForCurrentShard() => Invoke(() =>

        {

            if (_world.SessionControl is { } session)

                return session.Characters;

            string account = !string.IsNullOrEmpty(LoginScene.Account)

                ? LoginScene.Account

                : Settings.GlobalSettings.Username;

            string server = _world.ResolveProfileServerName();

            string[] known = LastCharacterManager.GetKnownCharacters(account, server);

            if (known.Length != 0)

                return known;



            LoginScene loginScene = Client.Game?.GetScene<LoginScene>();

            if (loginScene?.Characters != null)

            {

                string[] current = loginScene.Characters

                    .Where(name => !string.IsNullOrWhiteSpace(name))

                    .ToArray();

                if (current.Length != 0)

                    return current;

            }



            string currentName = _world.Player?.Name ?? string.Empty;

            return string.IsNullOrWhiteSpace(currentName)

                ? Array.Empty<string>()

                : new[] { currentName };

        });
```

<a id="helper-b88c5366091aa999"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2727`.

`public int GetDir(int id)`

**Resultado:** `int`.

**Resultado:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0)`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.World.Get`](ES-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

<a id="helper-b325a22fb70e6175"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpFullLines`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `index`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2829`.

`public string[] GetGumpFullLines(int index)`

**Resultado:** `string[]`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index); return gump == null ? Array.Empty<string>() : Descendants(gump).Select(DescribeControl).ToArray(); })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index); return gump == null ? Array.Empty<string>() : Descendants(gump).Select(DescribeControl).ToArray(); })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`](ES-Runtime-Helpers-A#helper-a57b7cbc80e78733): `ServerGumpsUnsafe()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Descendants`](ES-Runtime-Helpers-5#helper-5a0da395fbb9a763): `Descendants(gump)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string[] GetGumpFullLines(int index) => Invoke(() =>

        {

            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);

            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(DescribeControl).ToArray();

        });
```

<a id="helper-be77d177108fe6c2"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpTextLines`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `index`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2817`.

`public string[] GetGumpTextLines(int index)`

**Resultado:** `string[]`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index); return gump == null ? Array.Empty<string>() : Descendants(gump).Select(GetControlText).Where(text => !string.IsNullOrWhiteSpace(text)).ToArray(); })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index); return gump == null ? Array.Empty<string>() : Descendants(gump).Select(GetControlText).Where(text => !string.IsNullOrWhiteSpace(text)).ToArray(); })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`](ES-Runtime-Helpers-A#helper-a57b7cbc80e78733): `ServerGumpsUnsafe()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Descendants`](ES-Runtime-Helpers-5#helper-5a0da395fbb9a763): `Descendants(gump)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string[] GetGumpTextLines(int index) => Invoke(() =>

        {

            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);

            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(GetControlText).Where(text => !string.IsNullOrWhiteSpace(text)).ToArray();

        });
```

<a id="helper-b1dc7714eb69ca02"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuIdentity`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:676`.

`public string GetLastMenuIdentity()`

**Resultado:** `string`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { SessionMenu menu = _world.ServerMenus.Snapshot().LastOrDefault(); if (menu == null) return string.Empty; string items = string.Join("\u001F", menu.GetYokoItemsEx()); return $"{menu.LocalSerial:X8}:{menu.ServerSerial:X8}:{menu.YokoCaption}:{items}"; })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { SessionMenu menu = _world.ServerMenus.Snapshot().LastOrDefault(); if (menu == null) return string.Empty; string items = string.Join("\u001F", menu.GetYokoItemsEx()); return $"{menu.LocalSerial:X8}:{menu.ServerSerial:X8}:{menu.YokoCaption}:{items}"; })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string GetLastMenuIdentity() => Invoke(() =>

        {

            SessionMenu menu = _world.ServerMenus.Snapshot().LastOrDefault();

            if (menu == null)

                return string.Empty;

            string items = string.Join("\u001F", menu.GetYokoItemsEx());

            return $"{menu.LocalSerial:X8}:{menu.ServerSerial:X8}:{menu.YokoCaption}:{items}";

        });
```

<a id="helper-bf70d11a7da50361"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxMana`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:235`.

`public int GetMaxMana(int id)`

**Resultado:** `int`.

**Resultado:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.ManaMax ?? 0)`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.ManaMax ?? 0)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.ManaMax ?? 0)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.World.Get`](ES-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetMaxMana(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.ManaMax ?? 0);
```

<a id="helper-b43c0e81f545fcfc"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMultiAllParts`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `multiId`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2329`.

`public int[][] GetMultiAllParts(int multiId)`

**Resultado:** `int[][]`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (!_world.HouseManager.TryGetHouse(unchecked((uint)multiId), out House house)) return Array.Empty<int[]>(); return house.Components .Where(component => component != null && !component.IsDestroyed) .Select(component => new[] { (int)component.Graphic, (int)component.Hue, (int)component.X, (int)component.Y, (int)component.Z, component.MultiOffsetX, component.MultiOffsetY, component.MultiOffsetZ, multiId }) .ToArray(); })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (!_world.HouseManager.TryGetHouse(unchecked((uint)multiId), out House house)) return Array.Empty<int[]>(); return house.Components .Where(component => component != null && !component.IsDestroyed) .Select(component => new[] { (int)component.Graphic, (int)component.Hue, (int)component.X, (int)component.Y, (int)component.Z, component.MultiOffsetX, component.MultiOffsetY, component.MultiOffsetZ, multiId }) .ToArray(); })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int[][] GetMultiAllParts(int multiId) => Invoke(() =>

        {

            if (!_world.HouseManager.TryGetHouse(unchecked((uint)multiId), out House house))

                return Array.Empty<int[]>();



            return house.Components

                .Where(component => component != null && !component.IsDestroyed)

                .Select(component => new[]

                {

                    (int)component.Graphic,

                    (int)component.Hue,

                    (int)component.X,

                    (int)component.Y,

                    (int)component.Z,

                    component.MultiOffsetX,

                    component.MultiOffsetY,

                    component.MultiOffsetZ,

                    multiId

                })

                .ToArray();

        });
```

<a id="helper-b861abcc841afd40"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3567`.

`public string[] GetShopList()`

**Resultado:** `string[]`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Shops.Last?.GetItems() ?? UIManager.Gumps.OfType<ShopGump>().LastOrDefault(g => g.World == _world && !g.IsDisposed && g.ShopState == null)?.GetYokoShopItems() ?? Array.Empty<string>())`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Shops.Last?.GetItems() ?? UIManager.Gumps.OfType<ShopGump>().LastOrDefault(g => g.World == _world && !g.IsDisposed && g.ShopState == null)?.GetYokoShopItems() ?? Array.Empty<string>())`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string[] GetShopList() => Invoke(() => _world.Shops.Last?.GetItems()

            ?? UIManager.Gumps.OfType<ShopGump>().LastOrDefault(g => g.World == _world && !g.IsDisposed && g.ShopState == null)?.GetYokoShopItems() ?? Array.Empty<string>());
```

<a id="helper-b47b0bdf8849fe10"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillLockState`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `name`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2101`.

`public int GetSkillLockState(string name)`

**Resultado:** `int`.

**Resultado:** `Invoke(() => FindSkillUnsafe(name) is Skill skill ? (int)skill.Lock : -1)`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => FindSkillUnsafe(name) is Skill skill ? (int)skill.Lock : -1)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => FindSkillUnsafe(name) is Skill skill ? (int)skill.Lock : -1)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindSkillUnsafe`](ES-Runtime-Helpers-A#helper-ab512bc96574676c): `FindSkillUnsafe(name)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetSkillLockState(string name) => Invoke(() => FindSkillUnsafe(name) is Skill skill ? (int)skill.Lock : -1);
```

<a id="helper-bb0f8ec9e3c6066a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStamina`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:233`.

`public int GetStamina(int id)`

**Resultado:** `int`.

**Resultado:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Stamina ?? 0)`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Stamina ?? 0)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Stamina ?? 0)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.World.Get`](ES-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetStamina(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Stamina ?? 0);
```

<a id="helper-bf63232c3c816c67"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Gold`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:157`.

`public int Gold`

**Resultado:** `int`.

**Resultado:** `Invoke(() => (int)(CurrentPlayer?.Gold ?? 0))`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (int)(CurrentPlayer?.Gold ?? 0))`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (int)(CurrentPlayer?.Gold ?? 0))`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Gold => Invoke(() => (int)(CurrentPlayer?.Gold ?? 0));
```

<a id="helper-be6aa4f1671a990d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IgnoreReset`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2706`.

`public void IgnoreReset()`

**Resultado:** `void`.

**Llamadas:** `State.IgnoredSerials.Clear`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void IgnoreReset() => State.IgnoredSerials.Clear();
```

<a id="helper-bd3eee5b2b7c4963"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InJournalFiltered`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `pattern`, `serial`, `color`, `startTime`, `endTime`, `newestOnly`, `caseSensitive`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1891`.

`public int InJournalFiltered(string pattern, int serial, int color, int startTime, int endTime, bool newestOnly, bool caseSensitive)`

**Resultado:** `int`.

**Resultado:** `FindJournal(pattern, start, end, -1, false, !caseSensitive, serial, color, newestOnly)`.

**Llamadas:** `now.AddMilliseconds`, `Math.Max`, `Math.Min`, `FindJournal`.

**Condiciones:** `startTime > 0 || endTime > 0`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindJournal`](ES-Runtime-Helpers-A#helper-abbe6621ced40f26): `FindJournal(pattern, start, end, -1, false, !caseSensitive, serial, color, newestOnly)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int InJournalFiltered(string pattern, int serial, int color, int startTime, int endTime, bool newestOnly, bool caseSensitive)

        {

            DateTime? start = null;

            DateTime? end = null;

            if (startTime > 0 || endTime > 0)

            {

                DateTime now = DateTime.Now;

                start = now.AddMilliseconds(-Math.Max(startTime, endTime));

                end = now.AddMilliseconds(-Math.Min(startTime, endTime));

            }

            return FindJournal(pattern, start, end, -1, false, !caseSensitive, serial, color, newestOnly);

        }
```

<a id="helper-b39963fa619af8bb"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalMessageType`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `index`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1970`.

`public int JournalMessageType(int index)`

**Resultado:** `int`.

**Resultado:** `GetJournalEntry(index) is JournalEntry entry ? (int)entry.MessageType : 0`.

**Llamadas:** `GetJournalEntry`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalEntry`](ES-Runtime-Helpers-0#helper-069b2f817f2b56ea): `GetJournalEntry(index)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int JournalMessageType(int index) => GetJournalEntry(index) is JournalEntry entry ? (int)entry.MessageType : 0;
```

<a id="helper-b344f7e45cbbfa56"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalName`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `index`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1967`.

`public string JournalName(int index)`

**Resultado:** `string`.

**Resultado:** `GetJournalEntry(index)?.Name ?? string.Empty`.

**Llamadas:** `GetJournalEntry`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalEntry`](ES-Runtime-Helpers-0#helper-069b2f817f2b56ea): `GetJournalEntry(index)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string JournalName(int index) => GetJournalEntry(index)?.Name ?? string.Empty;
```

<a id="helper-bb55b71da8d952dc"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindIdentity`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `gameObject`, `wantedTypes`, `wantedColors`, `ignoredTypes`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3791`.

`private bool MatchesFindIdentity(Entity gameObject, HashSet<ushort> wantedTypes, HashSet<ushort> wantedColors, IgnoreTypeFilter ignoredTypes)`

**Resultado:** `bool`.

**Llamadas:** `State.IgnoredSerials.Contains`, `ignoredTypes.Matches`, `wantedTypes.Contains`, `wantedColors.Contains`.

**Llamadas:**
- [`InjectionScript.Runtime.State.IgnoreTypeFilter.Matches`](ES-Runtime-Helpers-2#helper-2e1a32bd9977890e): `ignoredTypes.Matches(gameObject.Graphic, gameObject.Hue)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private bool MatchesFindIdentity(Entity gameObject, HashSet<ushort> wantedTypes, HashSet<ushort> wantedColors, IgnoreTypeFilter ignoredTypes)

        {

            return gameObject != null

                && !gameObject.IsDestroyed

                && !State.IgnoredSerials.Contains(unchecked((int)gameObject.Serial))

                && !ignoredTypes.Matches(gameObject.Graphic, gameObject.Hue)

                && (wantedTypes.Count == 0 || wantedTypes.Contains(gameObject.Graphic))

                && (wantedColors.Count == 0 || wantedColors.Contains(gameObject.Hue));

        }
```

<a id="helper-b4cf216551555e4d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `item`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3827`.

`private void RegisterFound(Item item)`

**Resultado:** `void`.

**Llamadas:** `Math.Max`, `RegisterFoundSerial`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFoundSerial`](ES-Runtime-Helpers-0#helper-0d14971c426ae35a): `RegisterFoundSerial(unchecked((int)item.Serial))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private void RegisterFound(Item item)

        {

            _findCount++;

            _findFullQuantity += Math.Max(1, (int)item.Amount);

            RegisterFoundSerial(unchecked((int)item.Serial));

        }
```

<a id="helper-bfd98aef92996327"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveHideTarget`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1616`.

`public int RequestInteractiveHideTarget()`

**Resultado:** `int`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { _world.TargetManager.SetTargeting(selected => { if (selected is not Entity entity || entity.IsDestroyed) { PrintInteractiveResult("UO.Hide: select a loaded item or mobile."); return; } if (entity.Serial == _world.Player?.Serial) { PrintInteractiveResult("UO.Hide: the player cannot be hidden locally."); return; } HideLocally(entity); PrintInteractiveResult($"UO.Hide: hidden 0x{entity.Serial:X8} locally."); }, 0, TargetType.Neutral); PrintInteractiveResult("UO.Hide: target an item or mobile to hide locally."); return 1; })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { _world.TargetManager.SetTargeting(selected => { if (selected is not Entity entity || entity.IsDestroyed) { PrintInteractiveResult("UO.Hide: select a loaded item or mobile."); return; } if (entity.Serial == _world.Player?.Serial) { PrintInteractiveResult("UO.Hide: the player cannot be hidden locally."); return; } HideLocally(entity); PrintInteractiveResult($"UO.Hide: hidden 0x{entity.Serial:X8} locally."); }, 0, TargetType.Neutral); PrintInteractiveResult("UO.Hide: target an item or mobile to hide locally."); return 1; })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintInteractiveResult`](ES-Runtime-Helpers-9#helper-9f9637d04f128bad): `PrintInteractiveResult("UO.Hide: select a loaded item or mobile.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintInteractiveResult`](ES-Runtime-Helpers-9#helper-9f9637d04f128bad): `PrintInteractiveResult("UO.Hide: the player cannot be hidden locally.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HideLocally`](ES-Runtime-Helpers-D#helper-df164d5e0cb24e0a): `HideLocally(entity)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintInteractiveResult`](ES-Runtime-Helpers-9#helper-9f9637d04f128bad): `PrintInteractiveResult($"UO.Hide: hidden 0x{entity.Serial:X8} locally.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintInteractiveResult`](ES-Runtime-Helpers-9#helper-9f9637d04f128bad): `PrintInteractiveResult("UO.Hide: target an item or mobile to hide locally.")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int RequestInteractiveHideTarget()

        {

            return Invoke(() =>

            {

                _world.TargetManager.SetTargeting(selected =>

                {

                    if (selected is not Entity entity || entity.IsDestroyed)

                    {

                        PrintInteractiveResult("UO.Hide: select a loaded item or mobile.");

                        return;

                    }



                    if (entity.Serial == _world.Player?.Serial)

                    {

                        PrintInteractiveResult("UO.Hide: the player cannot be hidden locally.");

                        return;

                    }



                    HideLocally(entity);

                    PrintInteractiveResult($"UO.Hide: hidden 0x{entity.Serial:X8} locally.");

                }, 0, TargetType.Neutral);

                PrintInteractiveResult("UO.Hide: target an item or mobile to hide locally.");

                return 1;

            });

        }
```

<a id="helper-b083f7323bfa4e89"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveClassicUOAbilityId`

Analiza o resuelve el argumento según las reglas mostradas en el código.

**Parámetros:** `abilityNameOrId`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2198`.

`internal static int ResolveClassicUOAbilityId(string abilityNameOrId)`

**Resultado:** `int`.

**Resultado:** `numericId >= 1 && numericId <= AbilityData.Abilities.Length ? numericId : 0`; `0`; `index + 1`.

**Llamadas:** `(abilityNameOrId ?? string.Empty).Trim`, `int.TryParse`, `NormalizeAbilityName`, `((Ability)(index + 1)).ToString`.

**Condiciones:** `int.TryParse(requested, NumberStyles.Integer, CultureInfo.InvariantCulture, out int numericId)`; `normalized.Length == 0`; `NormalizeAbilityName(AbilityData.Abilities[index].Name) == normalized

                    || NormalizeAbilityName(((Ability)(index + 1)).ToString()) == normalized`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.NormalizeAbilityName`](ES-Runtime-Helpers-2#helper-204cdca54887a032): `NormalizeAbilityName(requested)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.NormalizeAbilityName`](ES-Runtime-Helpers-2#helper-204cdca54887a032): `NormalizeAbilityName(AbilityData.Abilities[index].Name)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.NormalizeAbilityName`](ES-Runtime-Helpers-2#helper-204cdca54887a032): `NormalizeAbilityName(((Ability)(index + 1)).ToString())`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal static int ResolveClassicUOAbilityId(string abilityNameOrId)

        {

            string requested = (abilityNameOrId ?? string.Empty).Trim();

            if (int.TryParse(requested, NumberStyles.Integer, CultureInfo.InvariantCulture, out int numericId))

                return numericId >= 1 && numericId <= AbilityData.Abilities.Length ? numericId : 0;



            string normalized = NormalizeAbilityName(requested);

            if (normalized.Length == 0)

                return 0;



            for (int index = 0; index < AbilityData.Abilities.Length; index++)

            {

                if (NormalizeAbilityName(AbilityData.Abilities[index].Name) == normalized

                    || NormalizeAbilityName(((Ability)(index + 1)).ToString()) == normalized)

                    return index + 1;

            }



            return 0;

        }
```

<a id="helper-b1c7dda230ac9f72"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowGumpInspector`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `gumpId`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3039`.

`public int ShowGumpInspector(int gumpId)`

**Resultado:** `int`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { Gump gump = ResolveGumpUnsafe(gumpId); if (gump == null) { Error($"UO.InfoGump: gump {gumpId} was not found"); return 0; } _selectedServerGump = gump; List<Gump> gumps = ServerGumpsUnsafe(); int index = gumps.IndexOf(gump); List<Control> controls = Descendants(gump).ToList(); var document = new StringBuilder(); document.AppendLine("_____ C# InfoGump _____"); document.AppendLine($"Index={index}"); document.AppendLine($"Serial=0x{gump.LocalSerial:X8}"); document.AppendLine($"GumpID=0x{gump.ServerSerial:X8}"); document.AppendLine($"X={gump.X} Y={gump.Y} Width={gump.Width} Height={gump.Height}"); document.AppendLine($"ActivePage={gump.ActivePage}"); document.AppendLine($"CanClose={gump.CanCloseWithRightClick}"); document.AppendLine($"Controls={controls.Count}"); document.AppendLine(); document.AppendLine("Buttons:"); foreach (Control button in controls.Where(IsButtonControl)) document.AppendLine(DescribeControl(button)); document.AppendLine(); document.AppendLine("Checks / Radios:"); foreach (Control checkbox in controls.Where(c => c is Checkbox || c is SessionGumpControl { Kind: "checkbox" or "radio" })) document.AppendLine(DescribeControl(checkbox)); document.AppendLine(); document.AppendLine("Text / Entries / HTML:"); foreach (Control control in controls.Where(control => GetControlText(control) != null)) document.AppendLine(DescribeControl(control)); document.AppendLine(); document.AppendLine("All controls:"); for (int controlIndex = 0; controlIndex < controls.Count; controlIndex++) document.AppendLine($"{controlIndex}] {DescribeControl(controls[controlIndex])}"); // InfoGump is an explicit request to open the inspector. Do not gate it // behind the generic interactiveCommands flag used by target-style helpers. _infoGumpOpener(_world, $"C# Gump Inspector [{index}]", document.ToString()); return 1; })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { Gump gump = ResolveGumpUnsafe(gumpId); if (gump == null) { Error($"UO.InfoGump: gump {gumpId} was not found"); return 0; } _selectedServerGump = gump; List<Gump> gumps = ServerGumpsUnsafe(); int index = gumps.IndexOf(gump); List<Control> controls = Descendants(gump).ToList(); var document = new StringBuilder(); document.AppendLine("_____ C# InfoGump _____"); document.AppendLine($"Index={index}"); document.AppendLine($"Serial=0x{gump.LocalSerial:X8}"); document.AppendLine($"GumpID=0x{gump.ServerSerial:X8}"); document.AppendLine($"X={gump.X} Y={gump.Y} Width={gump.Width} Height={gump.Height}"); document.AppendLine($"ActivePage={gump.ActivePage}"); document.AppendLine($"CanClose={gump.CanCloseWithRightClick}"); document.AppendLine($"Controls={controls.Count}"); document.AppendLine(); document.AppendLine("Buttons:"); foreach (Control button in controls.Where(IsButtonControl)) document.AppendLine(DescribeControl(button)); document.AppendLine(); document.AppendLine("Checks / Radios:"); foreach (Control checkbox in controls.Where(c => c is Checkbox || c is SessionGumpControl { Kind: "checkbox" or "radio" })) document.AppendLine(DescribeControl(checkbox)); document.AppendLine(); document.AppendLine("Text / Entries / HTML:"); foreach (Control control in controls.Where(control => GetControlText(control) != null)) document.AppendLine(DescribeControl(control)); document.AppendLine(); document.AppendLine("All controls:"); for (int controlIndex = 0; controlIndex < controls.Count; controlIndex++) document.AppendLine($"{controlIndex}] {DescribeControl(controls[controlIndex])}"); // InfoGump is an explicit request to open the inspector. Do not gate it // behind the generic interactiveCommands flag used by target-style helpers. _infoGumpOpener(_world, $"C# Gump Inspector [{index}]", document.ToString()); return 1; })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveGumpUnsafe`](ES-Runtime-Helpers-6#helper-6be4382124394f57): `ResolveGumpUnsafe(gumpId)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](ES-Runtime-Helpers-7#helper-7643275ba2824145): `Error($"UO.InfoGump: gump {gumpId} was not found")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`](ES-Runtime-Helpers-A#helper-a57b7cbc80e78733): `ServerGumpsUnsafe()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Descendants`](ES-Runtime-Helpers-5#helper-5a0da395fbb9a763): `Descendants(gump)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DescribeControl`](ES-Runtime-Helpers-6#helper-6ddf430c0f72b0fb): `DescribeControl(button)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DescribeControl`](ES-Runtime-Helpers-6#helper-6ddf430c0f72b0fb): `DescribeControl(checkbox)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetControlText`](ES-Runtime-Helpers-2#helper-2b37a5768fb80c90): `GetControlText(control)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DescribeControl`](ES-Runtime-Helpers-6#helper-6ddf430c0f72b0fb): `DescribeControl(control)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DescribeControl`](ES-Runtime-Helpers-6#helper-6ddf430c0f72b0fb): `DescribeControl(controls[controlIndex])`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int ShowGumpInspector(int gumpId) => Invoke(() =>

        {

            Gump gump = ResolveGumpUnsafe(gumpId);

            if (gump == null)

            {

                Error($"UO.InfoGump: gump {gumpId} was not found");

                return 0;

            }



            _selectedServerGump = gump;

            List<Gump> gumps = ServerGumpsUnsafe();

            int index = gumps.IndexOf(gump);

            List<Control> controls = Descendants(gump).ToList();

            var document = new StringBuilder();

            document.AppendLine("_____ C# InfoGump _____");

            document.AppendLine($"Index={index}");

            document.AppendLine($"Serial=0x{gump.LocalSerial:X8}");

            document.AppendLine($"GumpID=0x{gump.ServerSerial:X8}");

            document.AppendLine($"X={gump.X} Y={gump.Y} Width={gump.Width} Height={gump.Height}");

            document.AppendLine($"ActivePage={gump.ActivePage}");

            document.AppendLine($"CanClose={gump.CanCloseWithRightClick}");

            document.AppendLine($"Controls={controls.Count}");

            document.AppendLine();

            document.AppendLine("Buttons:");

            foreach (Control button in controls.Where(IsButtonControl))

                document.AppendLine(DescribeControl(button));

            document.AppendLine();

            document.AppendLine("Checks / Radios:");

            foreach (Control checkbox in controls.Where(c => c is Checkbox || c is SessionGumpControl { Kind: "checkbox" or "radio" }))

                document.AppendLine(DescribeControl(checkbox));

            document.AppendLine();

            document.AppendLine("Text / Entries / HTML:");

            foreach (Control control in controls.Where(control => GetControlText(control) != null))

                document.AppendLine(DescribeControl(control));

            document.AppendLine();

            document.AppendLine("All controls:");

            for (int controlIndex = 0; controlIndex < controls.Count; controlIndex++)

                document.AppendLine($"{controlIndex}] {DescribeControl(controls[controlIndex])}");



            // InfoGump is an explicit request to open the inspector. Do not gate it

            // behind the generic interactiveCommands flag used by target-style helpers.

            _infoGumpOpener(_world, $"C# Gump Inspector [{index}]", document.ToString());

            return 1;

        });
```

<a id="helper-b1efd5ddca8003bd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowJournal`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1668`.

`public void ShowJournal()`

**Resultado:** `void`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.OpenJournal(_world))`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.OpenJournal(_world))`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.GameActions.OpenJournal`](ES-Runtime-Helpers-A#helper-a054860957a21000): `GameActions.OpenJournal(_world)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void ShowJournal() => Invoke(() => GameActions.OpenJournal(_world));
```

<a id="helper-b85361e4a1cc0fe4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TileName`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `tile`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3893`.

`private static string TileName(GameObject tile)`

**Resultado:** `string`.

**Resultado:** `land.TileData.Name ?? string.Empty`.

**Condiciones:** `tile is Land land`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private static string TileName(GameObject tile)

        {

            if (tile is Land land)

                return land.TileData.Name ?? string.Empty;

            return tile.Graphic < Client.UO.FileManager.TileData.StaticData.Length

                ? Client.UO.FileManager.TileData.StaticData[tile.Graphic].Name ?? string.Empty

                : string.Empty;

        }
```

<a id="helper-b22f68177b160b13"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ToggleFly`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1445`.

`public void ToggleFly()`

**Resultado:** `void`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => NetClient.Socket.Send_ToggleGargoyleFlying())`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => NetClient.Socket.Send_ToggleGargoyleFlying())`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void ToggleFly() => Invoke(() => NetClient.Socket.Send_ToggleGargoyleFlying());
```

<a id="helper-b3fbce0c537d7d22"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TryOpenDoorForStep`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `direction`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1413`.

`public int TryOpenDoorForStep(int direction)`

**Resultado:** `int`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Player == null || direction < 0 || direction > 7) return 0; return _world.Player.TryOpenDoor((Direction)direction, true) ? 1 : 0; })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Player == null || direction < 0 || direction > 7) return 0; return _world.Player.TryOpenDoor((Direction)direction, true) ? 1 : 0; })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int TryOpenDoorForStep(int direction) => Invoke(() =>

        {

            if (_world.Player == null || direction < 0 || direction > 7)

                return 0;

            return _world.Player.TryOpenDoor((Direction)direction, true) ? 1 : 0;

        });
```

<a id="helper-ba8d744b2c98ef05"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Weight`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:155`.

`public int Weight`

**Resultado:** `int`.

**Resultado:** `Invoke(() => CurrentPlayer?.Weight ?? 0)`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer?.Weight ?? 0)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer?.Weight ?? 0)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Weight => Invoke(() => CurrentPlayer?.Weight ?? 0);
```

<a id="helper-b14eb7df0de254df"></a>
## `ClassicUO.Game.Managers.ClientLanguageManager.TranslateUi`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `text`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClientLanguageManager.cs:123`.

`internal static string TranslateUi(string text)`

**Resultado:** `string`.

**Resultado:** `text ?? string.Empty`; `text`; `translated`.

**Llamadas:** `string.IsNullOrEmpty`, `translations.TryGetValue`, `text.Trim`, `text.IndexOf`, `text.Substring`.

**Condiciones:** `string.IsNullOrEmpty(text)`; `translations.Count == 0`; `translations.TryGetValue(text, out string translated)`; `trimmed.Length == text.Length ||

                !translations.TryGetValue(trimmed, out translated)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal static string TranslateUi(string text)

        {

            if (string.IsNullOrEmpty(text))

                return text ?? string.Empty;



            Dictionary<string, string> translations = _uiTranslations;

            if (translations.Count == 0)

                return text;



            if (translations.TryGetValue(text, out string translated))

                return translated;



            string trimmed = text.Trim();

            if (trimmed.Length == text.Length ||

                !translations.TryGetValue(trimmed, out translated))

            {

                return text;

            }



            int start = text.IndexOf(trimmed, StringComparison.Ordinal);

            return text.Substring(0, start) + translated +

                   text.Substring(start + trimmed.Length);

        }
```

<a id="helper-b74ee01e27f6f947"></a>
## `ClassicUO.Game.Managers.JournalManager.SetYokoHistoryLimit`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `length`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/JournalManager.cs:42`.

`internal static void SetYokoHistoryLimit(int length)`

**Resultado:** `void`.

**Llamadas:** `Math.Clamp`, `Entries.RemoveFromFront`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal static void SetYokoHistoryLimit(int length)
        {
            _yokoHistoryLimit = Math.Clamp(length, 1, Constants.MAX_JOURNAL_HISTORY_COUNT);
            while (Entries.Count > _yokoHistoryLimit)
                Entries.RemoveFromFront();
        }
```

<a id="helper-bcf0e6fb88b3884f"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.BeginScriptControlledDisconnect`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `scriptKey`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:777`.

`internal void BeginScriptControlledDisconnect(string scriptKey)`

**Resultado:** `void`.

**Llamadas:** `_running.TryGetValue`, `script.BeginControlledDisconnect`.

**Condiciones:** `scriptKey != null && _running.TryGetValue(scriptKey, out YokoRunningScript script)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal void BeginScriptControlledDisconnect(string scriptKey)
        {
            if (scriptKey != null && _running.TryGetValue(scriptKey, out YokoRunningScript script))
                script.BeginControlledDisconnect();
        }
```

<a id="helper-b7c6bac0fd0e772e"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.FindProcedureByName`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `name`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3497`.

`internal YokoProcedureInfo FindProcedureByName(string name)`

**Resultado:** `YokoProcedureInfo`.

**Resultado:** `null`; `qualified`.

**Llamadas:** `string.IsNullOrWhiteSpace`, `RequestedAutoloadPath`, `_proceduresByKey.TryGetValue`, `_procedures.Where(p => p.Name.Equals(name, StringComparison.OrdinalIgnoreCase)).ToArray`, `_procedures.Where`, `Path.GetFullPath`, `TryGetSelectedAutoloadActionProcedures`, `freshDeclarations.Where(p =>
                        p.Name.Equals(name, StringComparison.OrdinalIgnoreCase)).ToArray`.

**Condiciones:** `string.IsNullOrWhiteSpace(name)`; `_proceduresByKey.TryGetValue(name, out YokoProcedureInfo qualified)`; `!string.IsNullOrWhiteSpace(selectedPath)`; `TryGetSelectedAutoloadActionProcedures(fullPath, out var freshDeclarations)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.RequestedAutoloadPath`](ES-Runtime-Helpers-8#helper-8b322215ccfd5280): `RequestedAutoloadPath()`.
- [`ClassicUO.Game.Managers.YokoInjectionManager.TryGetSelectedAutoloadActionProcedures`](ES-Runtime-Helpers-B#helper-b2dd4f315fce00a9): `TryGetSelectedAutoloadActionProcedures(fullPath, out var freshDeclarations)`.
- [`ClassicUO.Game.Managers.YokoInjectionManager.IsSelectedAutoloadExplicitlyUnloaded`](ES-Runtime-Helpers-9#helper-99df3d7b0f1dfbc3): `IsSelectedAutoloadExplicitlyUnloaded(fullPath)`.
- [`ClassicUO.Game.Managers.YokoInjectionManager.IsTopLevelAutoloadFile`](ES-Runtime-Helpers-B#helper-b3579f711f0e277c): `IsTopLevelAutoloadFile(p.FilePath)`.
- [`ClassicUO.Game.Managers.YokoInjectionManager.IsSelectedAutoloadExplicitlyUnloaded`](ES-Runtime-Helpers-9#helper-99df3d7b0f1dfbc3): `IsSelectedAutoloadExplicitlyUnloaded(Path.GetFullPath(matches[0].FilePath))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal YokoProcedureInfo FindProcedureByName(string name)
        {
            if (string.IsNullOrWhiteSpace(name)) return null;
            // Every top-level file is indexed, including backups. Named calls
            // follow the character selection; explicit keys keep IDE snapshots.
            string selectedPath = RequestedAutoloadPath();
            YokoProcedureInfo[] matches;
            HashSet<string> loadedFiles;
            lock (_proceduresLock)
            {
                if (_proceduresByKey.TryGetValue(name, out YokoProcedureInfo qualified))
                    return qualified;
                matches = _procedures.Where(p => p.Name.Equals(name, StringComparison.OrdinalIgnoreCase)).ToArray();
                loadedFiles = new HashSet<string>(_ideLoadedFiles, StringComparer.OrdinalIgnoreCase);
            }
            if (!string.IsNullOrWhiteSpace(selectedPath))
            {
                string fullPath = Path.GetFullPath(selectedPath);
                if (TryGetSelectedAutoloadActionProcedures(fullPath, out var freshDeclarations))
                {
                    // Load/Reload validates a disk snapshot without replacing
                    // unsaved IDE documents. Names must use that fresh view;
                    // deleted names must not resolve to a cached backup.
                    YokoProcedureInfo[] fresh = freshDeclarations.Where(p =>
                        p.Name.Equals(name, StringComparison.OrdinalIgnoreCase)).ToArray();
                    if (fresh.Length != 0) return fresh.Length == 1
                        && !IsSelectedAutoloadExplicitlyUnloaded(fullPath) ? fresh[0] : null;
                    if (matches.Any(p => string.Equals(Path.GetFullPath(p.FilePath),
                            fullPath, StringComparison.OrdinalIgnoreCase)))
                        return null;
                    matches = matches.Where(p => !string.Equals(Path.GetFullPath(p.FilePath),
                            fullPath, StringComparison.OrdinalIgnoreCase)
                        && (!IsTopLevelAutoloadFile(p.FilePath)
                            || loadedFiles.Contains(Path.GetFullPath(p.FilePath)))).ToArray();
                }
                YokoProcedureInfo[] selected = matches.Where(p => string.Equals(
                    Path.GetFullPath(p.FilePath), fullPath, StringComparison.OrdinalIgnoreCase)).ToArray();
                if (selected.Length != 0) return selected.Length == 1
                    && !IsSelectedAutoloadExplicitlyUnloaded(fullPath) ? selected[0] : null;
            }
            // Unique separately loaded helpers remain callable. Ambiguous names
            // need an explicit key; never choose an arbitrary sorted backup.
            return matches.Length == 1 && !IsSelectedAutoloadExplicitlyUnloaded(Path.GetFullPath(matches[0].FilePath))
                ? matches[0] : null;
        }
```

<a id="helper-b3579f711f0e277c"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.IsTopLevelAutoloadFile`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `filePath`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3552`.

`private bool IsTopLevelAutoloadFile(string filePath)`

**Resultado:** `bool`.

**Llamadas:** `string.Equals`, `Path.GetDirectoryName`, `Path.GetFullPath`, `Path.TrimEndingDirectorySeparator`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private bool IsTopLevelAutoloadFile(string filePath) => string.Equals(
            Path.GetDirectoryName(Path.GetFullPath(filePath)),
            Path.TrimEndingDirectorySeparator(Path.GetFullPath(AutoloadPath)),
            StringComparison.OrdinalIgnoreCase);
```

<a id="helper-ba5b7bfcb8eb48ba"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.SetScriptName`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `index`, `value`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:2830`.

`internal void SetScriptName(int index, string value)`

**Resultado:** `void`.

**Llamadas:** `ElementAt`, `RunningScripts`, `string.Equals`, `MarkRuntimeStateChanged`.

**Condiciones:** `script != null && !string.Equals(script.Name, nextName, StringComparison.Ordinal)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.ElementAt`](ES-Runtime-Helpers-A#helper-ab38093cb8f57230): `ElementAt(RunningScripts(), index)`.
- [`ClassicUO.Game.Managers.YokoInjectionManager.RunningScripts`](ES-Runtime-Helpers-5#helper-5a80738326fc1656): `RunningScripts()`.
- [`ClassicUO.Game.Managers.YokoInjectionManager.MarkRuntimeStateChanged`](ES-Runtime-Helpers-7#helper-7beb168b26946777): `MarkRuntimeStateChanged()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal void SetScriptName(int index, string value)
        {
            YokoRunningScript script = ElementAt(RunningScripts(), index);
            string nextName = value ?? string.Empty;
            if (script != null && !string.Equals(script.Name, nextName, StringComparison.Ordinal))
            {
                script.Name = nextName;
                MarkRuntimeStateChanged();
            }
        }
```

<a id="helper-bb0e3bc7e2a8da7d"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.SetSpeechFilter`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `enabled`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:726`.

`internal void SetSpeechFilter(bool enabled)`

**Resultado:** `void`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal void SetSpeechFilter(bool enabled) => _speechFilterEnabled = enabled;
```

<a id="helper-b93a6abc5227fa4f"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.StartScript`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `scriptPath`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:2878`.

`internal int StartScript(string scriptPath)`

**Resultado:** `int`.

**Resultado:** `0xFFFF`; `GetScriptsCount()`.

**Llamadas:** `string.IsNullOrWhiteSpace`, `Path.IsPathRooted`, `Path.GetFullPath`, `Path.Combine`, `File.Exists`, `ReadScriptContent`, `SelectFileEntryPoint`, `DiscoverProcedures`.

**Condiciones:** `string.IsNullOrWhiteSpace(scriptPath)`; `!File.Exists(fullPath)`; `procedure == null || !RunProcedure(procedure, Array.Empty<string>())`.

**Llamadas:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.ReadScriptContent`](ES-Runtime-Helpers-A#helper-afccc9448a0390f7): `ReadScriptContent(fullPath)`.
- [`ClassicUO.Game.Managers.YokoInjectionManager.SelectFileEntryPoint`](ES-Runtime-Helpers-F#helper-fd8feb842e687aea): `SelectFileEntryPoint( DiscoverProcedures(content, fullPath, Path.GetFileName(fullPath)), fullPath)`.
- [`ClassicUO.Game.Managers.YokoInjectionManager.DiscoverProcedures`](ES-Runtime-Helpers-2#helper-294ea44b4633c832): `DiscoverProcedures(content, fullPath, Path.GetFileName(fullPath))`.
- [`ClassicUO.Game.Managers.YokoInjectionManager.GetScriptsCount`](ES-Runtime-Helpers-F#helper-fa91d65ed671e3f8): `GetScriptsCount()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal int StartScript(string scriptPath)
        {
            if (string.IsNullOrWhiteSpace(scriptPath))
                return 0xFFFF;

            string fullPath;
            string content;
            try
            {
                fullPath = Path.IsPathRooted(scriptPath)
                    ? Path.GetFullPath(scriptPath)
                    : Path.GetFullPath(Path.Combine(AutoloadPath, scriptPath));
                if (!File.Exists(fullPath)) return 0xFFFF;
                content = ReadScriptContent(fullPath);
            }
            catch { return 0xFFFF; }

            YokoProcedureInfo procedure = SelectFileEntryPoint(
                DiscoverProcedures(content, fullPath, Path.GetFileName(fullPath)), fullPath);
            if (procedure == null || !RunProcedure(procedure, Array.Empty<string>()))
                return 0xFFFF;

            return GetScriptsCount();
        }
```

<a id="helper-b2dd4f315fce00a9"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.TryGetSelectedAutoloadActionProcedures`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `path`, `procedures`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoSelectedAutoloadActions.cs:69`.

`internal bool TryGetSelectedAutoloadActionProcedures(string path, out IReadOnlyList<YokoProcedureInfo> procedures)`

**Resultado:** `bool`.

**Resultado:** `procedures != null`.

**Llamadas:** `string.Equals`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal bool TryGetSelectedAutoloadActionProcedures(string path, out IReadOnlyList<YokoProcedureInfo> procedures)

    {

        lock (_selectedAutoloadActionLock)

        {

            procedures = string.Equals(path, _selectedAutoloadStatePath, StringComparison.OrdinalIgnoreCase)

                ? _selectedAutoloadDeclarations : null;

            return procedures != null;

        }

    }
```

<a id="helper-b8575291c9fbd169"></a>
## `ClassicUO.Game.UI.Gumps.YokoScriptEditorGump.Open`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `world`, `filePath`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/YokoScriptEditorGump.cs:14`.

`internal static YokoTheiaIdeGump Open(World world, string filePath = null)`

**Resultado:** `YokoTheiaIdeGump`.

**Resultado:** `YokoTheiaIdeGump.Open(world, filePath)`.

**Llamadas:** `YokoTheiaIdeGump.Open`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal static YokoTheiaIdeGump Open(World world, string filePath = null) => YokoTheiaIdeGump.Open(world, filePath);
```

<a id="helper-be2e98974c040621"></a>
## `InjectionScript.Runtime.InjectionApiUO.AlwaysRun`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `enabled`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3773`.

`public void AlwaysRun(int enabled)`

**Resultado:** `void`.

**Llamadas:** `bridge.AlwaysRun`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AlwaysRun`](ES-Runtime-Helpers-4#helper-47521b8be5519992): `bridge.AlwaysRun(enabled)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void AlwaysRun(int enabled) => bridge.AlwaysRun(enabled);
```

<a id="helper-be0df3cfc7b5aefb"></a>
## `InjectionScript.Runtime.InjectionApiUO.BuildPortablePath`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `startX`, `startY`, `startZ`, `finishX`, `finishY`, `finishZ`, `map`, `accuracy`, `accuracyZ`, `optimized`, `run`, `maxSteps`, `maxDistance`, `avoidMobiles`, `avoidStatics`, `allowDoors`, `allowDiagonal`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2300`.

`private InjectionValue BuildPortablePath(int startX, int startY, int startZ, int finishX, int finishY, int finishZ,

            int map, int accuracy, int accuracyZ = 255, bool optimized = true, bool run = false,

            int maxSteps = 0, int maxDistance = 0, bool avoidMobiles = false, bool avoidStatics = false,

            bool allowDoors = false, bool allowDiagonal = true)`

**Resultado:** `InjectionValue`.

**Resultado:** `new InjectionValue(Array.Empty<InjectionValue>())`.

**Llamadas:** `PortablePathSearch.ValidPoint`, `Array.Empty<InjectionValue>`, `Math.Max`, `Math.Min`, `Math.Abs`, `bridge.GetMobiles()

                    .Where(id => id != bridge.Self)

                    .Select`, `bridge.GetMobiles()

                    .Where`, `bridge.GetMobiles`.

**Condiciones:** `!PortablePathSearch.ValidPoint(startX, startY, startZ)

                || !PortablePathSearch.ValidPoint(finishX, finishY, finishZ) || map < 0 || map > byte.MaxValue`; `map != bridge.WorldNumber`; `maxDistance > 0 && requestedDistance > maxDistance`; `state.BadLocations.Count != 0 || state.BadObjects.Count != 0`.

**Llamadas:**
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](ES-Runtime-Helpers-B#helper-b3a51ac22c8b06b3): `PortablePathSearch.ValidPoint(startX, startY, startZ)`.
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](ES-Runtime-Helpers-B#helper-b3a51ac22c8b06b3): `PortablePathSearch.ValidPoint(finishX, finishY, finishZ)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`](ES-Runtime-Helpers-D#helper-df514fc24611d9e9): `bridge.GetMobiles()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](ES-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ES-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`InjectionScript.Runtime.ScriptPathObstacles.Create`](ES-Runtime-Helpers-F#helper-f8123cfa5aff988d): `ScriptPathObstacles.Create(state, bridge)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HasDoorAt`](ES-Runtime-Helpers-F#helper-f1fd2cd2b705b17f): `bridge.HasDoorAt(nextX, nextY, z, map)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](ES-Runtime-Helpers-D#helper-dd71c8c75041b3cd): `bridge.GetStaticTiles(nextX, nextY, map)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckWorldStep`](ES-Runtime-Helpers-3#helper-3c55a22e7586f433): `bridge.CheckWorldStep(x, y, z, nextX, nextY, map)`.
- [`InjectionScript.Runtime.PortablePathSearch.Find`](ES-Runtime-Helpers-7#helper-7985caf31d158bf7): `PortablePathSearch.Find(startX, startY, startZ, finishX, finishY, finishZ, safeAccuracy, safeAccuracyZ, maxSteps, allowDiagonal && (optimized || run), CheckStep, () => bridge.Wait(0), slice => { if (bridge is IApiPathQueryScheduler scheduler) scheduler.ExecutePathQuerySlice(slice); else slice(); })`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](ES-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](ES-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private InjectionValue BuildPortablePath(int startX, int startY, int startZ, int finishX, int finishY, int finishZ,
            int map, int accuracy, int accuracyZ = 255, bool optimized = true, bool run = false,
            int maxSteps = 0, int maxDistance = 0, bool avoidMobiles = false, bool avoidStatics = false,
            bool allowDoors = false, bool allowDiagonal = true)
        {
            if (!PortablePathSearch.ValidPoint(startX, startY, startZ)
                || !PortablePathSearch.ValidPoint(finishX, finishY, finishZ) || map < 0 || map > byte.MaxValue)
                return new InjectionValue(Array.Empty<InjectionValue>());
            if (map != bridge.WorldNumber) return new InjectionValue(Array.Empty<InjectionValue>());
            int safeAccuracy = Math.Max(0, Math.Min(20, accuracy));
// …
            if (maxDistance > 0 && requestedDistance > maxDistance)
                return new InjectionValue(Array.Empty<InjectionValue>());
// …
            if (state.BadLocations.Count != 0 || state.BadObjects.Count != 0)
// …
                if (bridge is IApiPathQueryScheduler snapshotScheduler)
// …
                if (forbidden?.Invoke(nextX, nextY) == true
                    || occupiedByMobiles != null && occupiedByMobiles.Contains((nextX, nextY))) return null;
                if (forbidden != null && x != nextX && y != nextY)
// …
                    if (blockedSides == 1 && state.MoveThroughCorner == 0
                        || blockedSides == 2 && state.MoveBetweenTwoCorners == 0) return null;
// …
                if (allowDoors && !doorCells.TryGetValue((nextX, nextY, z), out doorAtCell))
// …
                if (avoidStatics)
// …
                    if (!staticCells.TryGetValue((nextX, nextY), out bool hasStatics))
// …
                    if (hasStatics && !doorAtCell) return null;
// …
                if (step.Length == 0 || step[0] == 0)
// …
                    return doorAtCell ? z : (int?)null;
// …
                return step.Length > 1 ? step[1] : z;
// …
                    if (bridge is IApiPathQueryScheduler scheduler) scheduler.ExecutePathQuerySlice(slice);
// …
            return new InjectionValue(points.Select(point => new InjectionValue(new[] {
// …
```

El archivo de origen contiene el código completo; siguen extractos exactos.

<a id="helper-b956df90f4c1f5ef"></a>
## `InjectionScript.Runtime.InjectionApiUO.CallSub`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `subrutineName`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5916`.

`public void CallSub(string subrutineName)`

**Resultado:** `void`.

**Llamadas:** `bridge.Exec`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exec`](ES-Runtime-Helpers-6#helper-69fd37d20bf83ac7): `bridge.Exec(subrutineName)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void CallSub(string subrutineName) => bridge.Exec(subrutineName);
```

<a id="helper-b40f5eed552902c1"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `values`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2243`.

`private int CompactMoveXYZ(InjectionValue[] values)`

**Resultado:** `int`.

**Llamadas:** `Math.Max`, `NumberConversions.ToInt`, `ToBoolean`, `MoveToCanonical`.

**Condiciones:** `values == null || values.Length < 6 || values.Length > 10`.

**Llamadas:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[6])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[7])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](ES-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[8])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](ES-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[9])`.
- [`InjectionScript.Runtime.InjectionApiUO.MoveToCanonical`](ES-Runtime-Helpers-7#helper-7749288b170cd1b5): `MoveToCanonical(NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), ToBoolean(values[5]), NumberConversions.ToInt(values[4]), true, null, timeout, maxSteps, 0, avoidMobiles, openDoors, false)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[2])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](ES-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[5])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[4])`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private int CompactMoveXYZ(InjectionValue[] values)

        {

            if (values == null || values.Length < 6 || values.Length > 10)

                throw new NativeSubrutineException("UO.MoveXYZ expects x,y,z,accuracyXY,accuracyZ,running[,timeout[,maxSteps[,avoidMobiles[,openDoors]]]].");

            int timeout = values.Length > 6 ? Math.Max(0, NumberConversions.ToInt(values[6])) : 0;

            int maxSteps = values.Length > 7 ? Math.Max(0, NumberConversions.ToInt(values[7])) : 0;

            bool? avoidMobiles = values.Length > 8 ? ToBoolean(values[8]) : (bool?)null;

            bool? openDoors = values.Length > 9 ? ToBoolean(values[9]) : (bool?)null;

            return MoveToCanonical(NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]),

                NumberConversions.ToInt(values[3]), ToBoolean(values[5]), NumberConversions.ToInt(values[4]), true, null,

                timeout, maxSteps, 0, avoidMobiles, openDoors, false);

        }
```

<a id="helper-b322c83a37aeac47"></a>
## `InjectionScript.Runtime.InjectionApiUO.ConvertContainer`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6373`.

`private int ConvertContainer(string id)`

**Resultado:** `int`.

**Resultado:** `1`; `-1`; `GetObject(id)`.

**Llamadas:** `NumberConversions.TryStr2Int`, `id.Equals`, `GetObject`.

**Condiciones:** `NumberConversions.TryStr2Int(id, out int numeric) && numeric == 0`; `id.Equals("my", StringComparison.OrdinalIgnoreCase)`; `id.Equals("ground", StringComparison.OrdinalIgnoreCase)`.

**Llamadas:**
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](ES-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(id, out int numeric)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private int ConvertContainer(string id)

        {

            if (NumberConversions.TryStr2Int(id, out int numeric) && numeric == 0)

                return 1;

            if (id.Equals("my", StringComparison.OrdinalIgnoreCase))

                return -1;

            else if (id.Equals("ground", StringComparison.OrdinalIgnoreCase))

                return 1;



            return GetObject(id);

        }
```

<a id="helper-b45c2c620d345f06"></a>
## `InjectionScript.Runtime.InjectionApiUO.ConvertGumpValue`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `identifier`, `value`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3242`.

`private static InjectionValue ConvertGumpValue(string identifier, string value)`

**Resultado:** `InjectionValue`.

**Resultado:** `new InjectionValue(NumberConversions.TryStr2Int(value ?? string.Empty, out int number) ? number : 0)`; `new InjectionValue(value ?? string.Empty)`.

**Llamadas:** `(identifier ?? string.Empty).ToLowerInvariant`, `NumberConversions.TryStr2Int`.

**Llamadas:**
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](ES-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(value ?? string.Empty, out int number)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private static InjectionValue ConvertGumpValue(string identifier, string value)

        {

            switch ((identifier ?? string.Empty).ToLowerInvariant())

            {

                case "buttonlen":

                case "button":

                case "textlen":

                case "injid":

                case "replyed":

                case "inclient":

                case "objectcount":

                    return new InjectionValue(NumberConversions.TryStr2Int(value ?? string.Empty, out int number) ? number : 0);

                default:

                    return new InjectionValue(value ?? string.Empty);

            }

        }
```

<a id="helper-b6fdeabdeb9dfb7a"></a>
## `InjectionScript.Runtime.InjectionApiUO.Disarm`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5596`.

`public int Disarm()`

**Resultado:** `int`.

**Resultado:** `Unequip(weaponLayers, "Weapons disarmed.")`.

**Llamadas:** `Unequip`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](ES-Runtime-Helpers-6#helper-656f4979bb61a402): `Unequip(weaponLayers, "Weapons disarmed.")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Disarm()

            => Unequip(weaponLayers, "Weapons disarmed.");
```

<a id="helper-b3be775c9379309e"></a>
## `InjectionScript.Runtime.InjectionApiUO.Dress`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `name`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5606`.

`public void Dress(string name)`

**Resultado:** `void`.

**Llamadas:** `Equip`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](ES-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip(name, dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Dress(string name)

            => Equip(name, dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.");
```

<a id="helper-b2e2c2aba8883238"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1806`.

`new []`

**Resultado:** `[]`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetText`](ES-Runtime-Helpers-0#helper-0c15188c1ae2b350): `bridge.BookSetText(bookText)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "booksettext":

                {

                    string bookText = Text(0) ?? string.Empty;

                    state.BookPages.Clear();

                    state.BookPages.AddRange(bookText.Split(new[] { '\f' }, StringSplitOptions.None));

                    bridge.BookSetText(bookText);

                    return InjectionValue.Unit;

                }
```

<a id="helper-b5c49ece93be294e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1659`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Bow`](ES-Runtime-Helpers-7#helper-7e1c42317e683b25): `bridge.Bow()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "bow": bridge.Bow(); return InjectionValue.Unit;
```

<a id="helper-b325dfd5b1521cd1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1570`.

**Resultado:** `new InjectionValue(bridge.GetName(Arg(0, bridge.Self)))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](ES-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getname":

                case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

<a id="helper-b4d790a925d5619c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1913`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReplyServerPrompt`](ES-Runtime-Helpers-F#helper-fa1dd6bd15c9fbeb): `bridge.ReplyServerPrompt(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "consoleentryreply":

                case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

<a id="helper-b32bf6513d81c2d9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2016`.

**Resultado:** `new InjectionValue(DecodeEasyUoId(Text(0)))`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.DecodeEasyUoId`](ES-Runtime-Helpers-7#helper-7e2f3bcc3adc75c3): `DecodeEasyUoId(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "euo2id":

                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

<a id="helper-ba1c72b51005fa6e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1386`.

**Resultado:** `new InjectionValue(bridge.FindFullQuantity())`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindFullQuantity`](ES-Runtime-Helpers-E#helper-ed35e022d34774c5): `bridge.FindFullQuantity()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "findfullquantity": return new InjectionValue(bridge.FindFullQuantity());
```

<a id="helper-b50592c00ec700c3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1308`.

**Resultado:** `new InjectionValue(bridge.GameServerAddress)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerAddress`](ES-Runtime-Helpers-0#helper-0b4808ae21b970c2): `bridge.GameServerAddress`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "gameserveripstring": return new InjectionValue(bridge.GameServerAddress);
```

<a id="helper-b1d6f5673537865d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1395`.

**Resultado:** `new InjectionValue(Array.Empty<InjectionValue>())`; `new InjectionValue(items.Select(serial => new InjectionValue(serial)).ToArray())`.

**Condiciones:** `selection.Kind == InjectionValueKind.String`; `selection.Kind != InjectionValueKind.Integer && selection.Kind != InjectionValueKind.Decimal`; `container < 0 || container == 0 && !ground && !explicitZero`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](ES-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(text, out int literal)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(text)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEquipment`](ES-Runtime-Helpers-9#helper-9b12cbe8922ba590): `bridge.GetEquipment(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent`](ES-Runtime-Helpers-2#helper-27a18aa011b7f9f7): `bridge.GetContent(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](ES-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getcontent":

                case "getequipment":

                {

                    InjectionValue selection = arguments[0];

                    bool ground = false, explicitZero;

                    int container;

                    if (selection.Kind == InjectionValueKind.String)

                    {

                        string text = Text(0).Trim();

                        ground = text.Equals("ground", StringComparison.OrdinalIgnoreCase);

                        explicitZero = NumberConversions.TryStr2Int(text, out int literal) && literal == 0;

                        container = ground ? 0 : text.Equals("my", StringComparison.OrdinalIgnoreCase)

                            ? bridge.Backpack : GetObject(text);

                    }

                    else

                    {

                        if (selection.Kind != InjectionValueKind.Integer && selection.Kind != InjectionValueKind.Decimal)

                            return new InjectionValue(Array.Empty<InjectionValue>());

                        container = Arg(0);

                        explicitZero = selection.Kind == InjectionValueKind.Integer ? selection.Integer == 0 : selection.Decimal == 0d;

                    }

                    // Only an explicit ground/zero selector may query world items.

                    if (container < 0 || container == 0 && !ground && !explicitZero)

                        return new InjectionValue(Array.Empty<InjectionValue>());

                    bool equipment = name.Equals("GetEquipment", StringComparison.OrdinalIgnoreCase);

                    int[] items = equipment

                        ? container == 0 ? Array.Empty<int>() : bridge.GetEquipment(container)

                        : bridge.GetContent(container);

                    return new InjectionValue(items.Select(serial => new InjectionValue(serial)).ToArray());

                }
```

<a id="helper-b365aecac816c8c2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1875`.

**Resultado:** `new InjectionValue(bridge.GetWorldItems().Where(id => bridge.IsHouse(id) != 0).Select(id => new InjectionValue(id)).ToArray())`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](ES-Runtime-Helpers-2#helper-23d42981a758d0ff): `bridge.GetWorldItems()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse`](ES-Runtime-Helpers-8#helper-83a7a9a92f5dce8e): `bridge.IsHouse(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getmultis":

                    return new InjectionValue(bridge.GetWorldItems().Where(id => bridge.IsHouse(id) != 0).Select(id => new InjectionValue(id)).ToArray());
```

<a id="helper-bcd5ce84ba1f03d7"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1862`.

**Resultado:** `new InjectionValue(bridge.GetStaticArt(ResolveType(arguments[0]), Arg(1)).Select(value => new InjectionValue(value)).ToArray())`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticArt`](ES-Runtime-Helpers-9#helper-92a5b4644f4a3adb): `bridge.GetStaticArt(ResolveType(arguments[0]), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getstaticart":

                    return new InjectionValue(bridge.GetStaticArt(ResolveType(arguments[0]), Arg(1)).Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-b926ee20c50367db"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1563`.

**Resultado:** `new InjectionValue(bridge.GetY(Arg(0, bridge.Self)))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ES-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "gety": return new InjectionValue(bridge.GetY(Arg(0, bridge.Self)));
```

<a id="helper-b811916c34614a7a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1911`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`](ES-Runtime-Helpers-D#helper-dd5498a9e1de6347): `QueueGumpControl("textentry", Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "gumpautotextentry": QueueGumpControl("textentry", Arg(0), Text(1)); return InjectionValue.Unit;
```

<a id="helper-bb547dc37a78e6a8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2039`.

**Resultado:** `new InjectionValue(selectedJournalEntry?.Serial ?? 0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "lineid": return new InjectionValue(selectedJournalEntry?.Serial ?? 0);
```

<a id="helper-b3399a6a704b1b77"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1660`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Salute`](ES-Runtime-Helpers-8#helper-8bbd2de8d27cc8d9): `bridge.Salute()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "salute": bridge.Salute(); return InjectionValue.Unit;
```

<a id="helper-b560dc2de798ee58"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1353`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](ES-Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 400)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](ES-Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setwalkunmounttimer":

                    state.WalkUnmountTimer = ClampMoveTimer(Arg(0), 400);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<a id="helper-b581b36419b1652e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1959`.

**Resultado:** `InjectionValue.Unit`.

**Condiciones:** `found != 0`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](ES-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(arguments[1]), -1, 0, -1, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](ES-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](ES-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(found)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "targetbyresource":

                {

                    int found = bridge.FindType(ResolveType(arguments[1]), -1, 0, -1, true);

                    if (found != 0) { bridge.WaitTargetObject(Arg(0)); bridge.UseObject(found); }

                    return InjectionValue.Unit;

                }
```

<a id="helper-b6f1a0b6298c4afc"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1658`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Say`](ES-Runtime-Helpers-F#helper-f3521d4999bb4b41): `bridge.Say(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "uosaycolor": bridge.Say(Text(0), Arg(1)); return InjectionValue.Unit;
```

<a id="helper-b7165142cbef3cf4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1912`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](ES-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "textentry", -1, Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "waittextentry": bridge.SetGumpValue(-1, "textentry", -1, Text(0)); return InjectionValue.Unit;
```

<a id="helper-ba6cdab40135092c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `key`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2832`.

`List<string> LegacyList(string key)`

**Resultado:** `List<string>`.

**Resultado:** `list`.

**Llamadas:** `state.LegacyLists.TryGetValue`.

**Condiciones:** `!state.LegacyLists.TryGetValue(key, out List<string> list)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
List<string> LegacyList(string key)

            {

                if (!state.LegacyLists.TryGetValue(key, out List<string> list))

                {

                    list = new List<string>();

                    state.LegacyLists[key] = list;

                }

                return list;

            }
```

<a id="helper-b41c58a2edb04908"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2844`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](ES-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<a id="helper-b5b1904f13e472a5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2844`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](ES-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<a id="helper-b5a1aaeac4db1917"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2873`.

**Condiciones:** `arguments.Length >= 2`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](ES-Runtime-Helpers-6#helper-62800ff204dc86e1): `bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[1].ToString()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "automenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true);

                    break;
```

<a id="helper-b444e90bbe174b77"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2951`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EmoteAction`](ES-Runtime-Helpers-5#helper-51064afdc3c824fd): `bridge.EmoteAction(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ES-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "emoteaction": bridge.EmoteAction(Text(0)); break;
```

<a id="helper-b8c13070340c2688"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3056`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step`](ES-Runtime-Helpers-C#helper-c70034395d6b6275): `bridge.Step(Arg(0) & 7, arguments.Length > 1 && Arg(1) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "specmove": bridge.Step(Arg(0) & 7, arguments.Length > 1 && Arg(1) != 0); break;
```

<a id="helper-b7ec0a930ff0afa7"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3058`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](ES-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ES-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "waitgumpcheck":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1));

                    break;
```

<a id="helper-ba1d4031a6773bc6"></a>
## `InjectionScript.Runtime.InjectionApiUO.Flying`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3777`.

`public int Flying()`

**Resultado:** `int`.

**Resultado:** `bridge.Flying(bridge.Self)`.

**Llamadas:** `bridge.Flying`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](ES-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Flying() => bridge.Flying(bridge.Self);
```

<a id="helper-b164bb20724f34d7"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetHP`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3591`.

`public int GetHP()`

**Resultado:** `int`.

**Resultado:** `GetHP("self")`.

**Llamadas:** `GetHP`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](ES-Runtime-Helpers-5#helper-598b9c96f2cbf2d3): `GetHP("self")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetHP() => GetHP("self");
```

<a id="helper-bcc512da59f1e98f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetMaxHP`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3596`.

`public int GetMaxHP(string id)`

**Resultado:** `int`.

**Resultado:** `GetMaxHP(GetObject(id))`.

**Llamadas:** `GetMaxHP`, `GetObject`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.GetMaxHP`](ES-Runtime-Helpers-9#helper-9e920aba57bdf223): `GetMaxHP(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetMaxHP(string id) => GetMaxHP(GetObject(id));
```

<a id="helper-b0effe3373382b8d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetName`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3611`.

`public string GetName(string id)`

**Resultado:** `string`.

**Resultado:** `GetName(GetObject(id))`.

**Llamadas:** `GetName`, `GetObject`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](ES-Runtime-Helpers-C#helper-c7c70e739cf45b1d): `GetName(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string GetName(string id) => GetName(GetObject(id));
```

<a id="helper-b2188aa159bbcf8f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetProfile`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `serial`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3395`.

`public string GetProfile(InjectionValue serial)`

**Resultado:** `string`.

**Resultado:** `bridge.GetProfile(GetObject(serial))`.

**Llamadas:** `bridge.GetProfile`, `GetObject`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetProfile`](ES-Runtime-Helpers-5#helper-5990082e102ee666): `bridge.GetProfile(GetObject(serial))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(serial)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string GetProfile(InjectionValue serial) => bridge.GetProfile(GetObject(serial));
```

<a id="helper-b08929da7711b8ca"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetRun`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3776`.

`public int GetRun(InjectionValue id)`

**Resultado:** `int`.

**Resultado:** `bridge.GetRun(GetObject(id))`.

**Llamadas:** `bridge.GetRun`, `GetObject`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun`](ES-Runtime-Helpers-A#helper-a10a815b62b6f713): `bridge.GetRun(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetRun(InjectionValue id) => bridge.GetRun(GetObject(id));
```

<a id="helper-b775a713963ea1f5"></a>
## `InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `pattern`, `startTime`, `endTime`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5380`.

`public int InJournalBetweenTimes(string pattern, int startTime, int endTime)`

**Resultado:** `int`.

**Resultado:** `InJournalBetweenTimesCore(pattern, startTime, endTime, -1, ignoreCase: false)`.

**Llamadas:** `InJournalBetweenTimesCore`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimesCore`](ES-Runtime-Helpers-B#helper-baa8378f0b60387c): `InJournalBetweenTimesCore(pattern, startTime, endTime, -1, ignoreCase: false)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int InJournalBetweenTimes(string pattern, int startTime, int endTime)

            => InJournalBetweenTimesCore(pattern, startTime, endTime, -1, ignoreCase: false);
```

<a id="helper-baa8378f0b60387c"></a>
## `InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimesCore`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `pattern`, `startTime`, `endTime`, `limit`, `ignoreCase`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5386`.

`private int InJournalBetweenTimesCore(string pattern, int startTime, int endTime, int limit, bool ignoreCase)`

**Resultado:** `int`.

**Resultado:** `result`.

**Llamadas:** `CurrentJournalTime`, `JournalTimestampToAge`, `bridge.InJournalBetweenTimesEx`, `SelectJournalSearchResult`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.CurrentJournalTime`](ES-Runtime-Helpers-8#helper-8d396f97bf6e0f77): `CurrentJournalTime()`.
- [`InjectionScript.Runtime.InjectionApiUO.JournalTimestampToAge`](ES-Runtime-Helpers-E#helper-ef32ac7f2a10870a): `JournalTimestampToAge(startTime, now)`.
- [`InjectionScript.Runtime.InjectionApiUO.JournalTimestampToAge`](ES-Runtime-Helpers-E#helper-ef32ac7f2a10870a): `JournalTimestampToAge(endTime, now)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InJournalBetweenTimesEx`](ES-Runtime-Helpers-1#helper-111895a252780729): `bridge.InJournalBetweenTimesEx(pattern, startAge, endAge, limit, ignoreCase)`.
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalSearchResult`](ES-Runtime-Helpers-3#helper-38b2c70842d3db41): `SelectJournalSearchResult(result, pattern, ignoreCase)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private int InJournalBetweenTimesCore(string pattern, int startTime, int endTime, int limit, bool ignoreCase)

        {

            int now = CurrentJournalTime();

            int startAge = JournalTimestampToAge(startTime, now);

            int endAge = endTime <= 0 ? 0 : JournalTimestampToAge(endTime, now);

            int result = bridge.InJournalBetweenTimesEx(pattern, startAge, endAge, limit, ignoreCase);

            SelectJournalSearchResult(result, pattern, ignoreCase);

            return result;

        }
```

<a id="helper-be348883783d5ef9"></a>
## `InjectionScript.Runtime.InjectionApiUO.InJournalCore`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `pattern`, `limit`, `ignoreCase`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5350`.

`private int InJournalCore(string pattern, int limit, bool ignoreCase)`

**Resultado:** `int`.

**Resultado:** `result`.

**Llamadas:** `bridge.InJournalEx`, `SelectJournalSearchResult`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InJournalEx`](ES-Runtime-Helpers-8#helper-812e9f307547c72b): `bridge.InJournalEx(pattern, limit, ignoreCase)`.
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalSearchResult`](ES-Runtime-Helpers-3#helper-38b2c70842d3db41): `SelectJournalSearchResult(result, pattern, ignoreCase)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private int InJournalCore(string pattern, int limit, bool ignoreCase)

        {

            int result = bridge.InJournalEx(pattern, limit, ignoreCase);

            SelectJournalSearchResult(result, pattern, ignoreCase);

            return result;

        }
```

<a id="helper-b0c886a7947b6eac"></a>
## `InjectionScript.Runtime.InjectionApiUO.InfoGump`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3196`.

`public void InfoGump()`

**Resultado:** `void`.

**Llamadas:** `bridge.ShowGumpInspector`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowGumpInspector`](ES-Runtime-Helpers-B#helper-b1c7dda230ac9f72): `bridge.ShowGumpInspector(-1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void InfoGump()

        {

            // Action command: no active server gump is a normal no-op/error-report case,

            // not a runtime exception. The ClassicUO bridge reports the condition.

            bridge.ShowGumpInspector(-1);

        }
```

<a id="helper-bf13ca12b8aed727"></a>
## `InjectionScript.Runtime.InjectionApiUO.KeyPress`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `key`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5276`.

`public void KeyPress(int key)`

**Resultado:** `void`.

**Llamadas:** `KeyPress`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](ES-Runtime-Helpers-E#helper-e08ad21e0d20a63d): `KeyPress(key, 1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key) => KeyPress(key, 1);
```

<a id="helper-b2a0be5ea5699171"></a>
## `InjectionScript.Runtime.InjectionApiUO.LClick`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `x`, `y`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5239`.

`public void LClick(int x, int y)`

**Resultado:** `void`.

**Llamadas:** `bridge.LClick`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LClick`](ES-Runtime-Helpers-E#helper-ee3bc2e231659a50): `bridge.LClick(x, y)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void LClick(int x, int y) => bridge.LClick(x, y);
```

<a id="helper-bf2a627e05e1d679"></a>
## `InjectionScript.Runtime.InjectionApiUO.LDblClick`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `x`, `y`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5241`.

`public void LDblClick(int x, int y)`

**Resultado:** `void`.

**Llamadas:** `bridge.LDblClick`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LDblClick`](ES-Runtime-Helpers-5#helper-5e8a900043d0a164): `bridge.LDblClick(x, y)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void LDblClick(int x, int y) => bridge.LDblClick(x, y);
```

<a id="helper-b61438d97552e9e3"></a>
## `InjectionScript.Runtime.InjectionApiUO.LastStatusY`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3794`.

`public int LastStatusY()`

**Resultado:** `int`.

**Resultado:** `bridge is IStatusSnapshotBridge snapshot ? snapshot.LastStatusY : bridge.GetY(bridge.LastStatus)`.

**Llamadas:** `bridge.GetY`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ES-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.LastStatus)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus`](ES-Runtime-Helpers-3#helper-39519c232bd67abc): `bridge.LastStatus`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int LastStatusY() => bridge is IStatusSnapshotBridge snapshot ? snapshot.LastStatusY : bridge.GetY(bridge.LastStatus);
```

<a id="helper-b5e0620052939f11"></a>
## `InjectionScript.Runtime.InjectionApiUO.OpenIDE`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5316`.

`public void OpenIDE()`

**Resultado:** `void`.

**Llamadas:** `bridge.OpenIDE`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenIDE`](ES-Runtime-Helpers-3#helper-36856a299c9b6306): `bridge.OpenIDE(string.Empty)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void OpenIDE() => bridge.OpenIDE(string.Empty);
```

<a id="helper-b8fb8f0fb20060e6"></a>
## `InjectionScript.Runtime.InjectionApiUO.PMove`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `targetX`, `targetY`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3506`.

`public void PMove(int targetX, int targetY)`

**Resultado:** `void`.

**Llamadas:** `GetX`, `GetY`, `timeSource.Now.AddSeconds`, `GetDirection`, `GetKey`, `bridge.MakeStepByKey`, `bridge.Wait`, `SystemMessage`.

**Condiciones:** `targetX != currentX || targetY != currentY`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](ES-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](ES-Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetDirection`](ES-Runtime-Helpers-0#helper-04f42cc1669b6a15): `GetDirection(currentX, currentY, targetX, targetY)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetKey`](ES-Runtime-Helpers-F#helper-fbbd6498d44d9eb1): `GetKey(direction)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MakeStepByKey`](ES-Runtime-Helpers-1#helper-16b67e3d709cd26b): `bridge.MakeStepByKey(key)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](ES-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(75)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("PMove stopped: destination was not reached in 30 seconds.")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void PMove(int targetX, int targetY)

        {

            var currentX = GetX();

            var currentY = GetY();

            var timeout = timeSource.Now.AddSeconds(30);



            while ((targetX != currentX || targetY != currentY) && timeSource.Now < timeout)

            {

                var direction = GetDirection(currentX, currentY, targetX, targetY);

                var key = GetKey(direction);



                bridge.MakeStepByKey(key);

                bridge.Wait(75);



                currentX = GetX();

                currentY = GetY();

            }



            if (targetX != currentX || targetY != currentY)

                SystemMessage("PMove stopped: destination was not reached in 30 seconds.");

        }
```

<a id="helper-b7d1434bbe1d3ee1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ResolveType`

Analiza o resuelve el argumento según las reglas mostradas en el código.

**Parámetros:** `type`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3936`.

`private int ResolveType(string type)`

**Resultado:** `int`.

**Resultado:** `ResolveType(new InjectionValue(type))`.

**Llamadas:** `ResolveType`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(new InjectionValue(type))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private int ResolveType(string type) => ResolveType(new InjectionValue(type));
```

<a id="helper-bdda263848663aa6"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetEvent`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `nameValue`, `stateValue`, `repeatValue`, `subNameValue`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6013`.

`public void SetEvent(InjectionValue nameValue, InjectionValue stateValue, InjectionValue repeatValue, InjectionValue subNameValue)`

**Resultado:** `void`.

**Llamadas:** `NormalizeLegacyEventName`, `nameValue.ToString`, `string.IsNullOrEmpty`, `NumberConversions.ToInt`, `legacyEvents.Remove`, `IsSupportedLegacyEventName`, `SystemMessage`, `NormalizeLegacyEventHandler`.

**Condiciones:** `string.IsNullOrEmpty(name)`; `!enabled`; `!IsSupportedLegacyEventName(name)`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLegacyEventName`](ES-Runtime-Helpers-9#helper-9a7f589b32243acf): `NormalizeLegacyEventName(nameValue.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `nameValue.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(stateValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.IsSupportedLegacyEventName`](ES-Runtime-Helpers-F#helper-faeff96fcf78e8f0): `IsSupportedLegacyEventName(name)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"SetEvent: unsupported event '{name}'. Supported: SeeNewPlayer, Death, ChangeHitPoints, ChangeMana, ChangeStamina.")`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(repeatValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLegacyEventHandler`](ES-Runtime-Helpers-3#helper-32a7e0e316faee7b): `NormalizeLegacyEventHandler(subNameValue.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `subNameValue.ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.CaptureLegacyEventSnapshot`](ES-Runtime-Helpers-D#helper-ddfeb819996655c4): `CaptureLegacyEventSnapshot(subscription)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetEvent(InjectionValue nameValue, InjectionValue stateValue, InjectionValue repeatValue, InjectionValue subNameValue)

        {

            string name = NormalizeLegacyEventName(nameValue.ToString());

            if (string.IsNullOrEmpty(name))

                return;



            bool enabled = NumberConversions.ToInt(stateValue) != 0;

            eventStates[name] = enabled ? 1 : 0;

            if (!enabled)

            {

                legacyEvents.Remove(name);

                return;

            }



            if (!IsSupportedLegacyEventName(name))

            {

                eventStates[name] = 0;

                legacyEvents.Remove(name);

                SystemMessage($"SetEvent: unsupported event '{name}'. Supported: SeeNewPlayer, Death, ChangeHitPoints, ChangeMana, ChangeStamina.");

                return;

            }



            var subscription = new LegacyEventSubscription

            {

                Name = name,

                Repeat = NumberConversions.ToInt(repeatValue) != 0,

                Handler = NormalizeLegacyEventHandler(subNameValue.ToString())

            };

            CaptureLegacyEventSnapshot(subscription);

            legacyEvents[name] = subscription;

        }
```

<a id="helper-b4d731f729a9cd97"></a>
## `InjectionScript.Runtime.InjectionApiUO.SystemMessage`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `msg`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5325`.

`public void SystemMessage(string msg)`

**Resultado:** `void`.

**Llamadas:** `bridge.Print`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](ES-Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(systemMessageColor, msg)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SystemMessage(string msg) => bridge.Print(systemMessageColor, msg);
```

<a id="helper-b83d8e306a5bf074"></a>
## `InjectionScript.Runtime.InjectionApiUO.Target`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `targetKey`, `target`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4256`.

`public void Target(InjectionValue targetKey, InjectionValue target)`

**Resultado:** `void`.

**Llamadas:** `NumberConversions.ToInt`, `selector.Equals`, `bridge.LastTile`, `Array.Empty<int>`, `bridge.Target`, `SystemMessage`, `TryGetObject`.

**Condiciones:** `selector.Equals("lasttile", StringComparison.OrdinalIgnoreCase)`; `tile.Length >= 4`; `TryGetObject(target, out int serial)`.

**Llamadas:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(targetKey)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile`](ES-Runtime-Helpers-6#helper-6b1024548571bd2e): `bridge.LastTile()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Target`](ES-Runtime-Helpers-A#helper-a8684079cf6de9b7): `bridge.Target(key, 0, 1, tile[0], tile[1], tile[2], tile[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.Target: lasttile is unavailable")`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](ES-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(target, out int serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Target`](ES-Runtime-Helpers-A#helper-a8684079cf6de9b7): `bridge.Target(key, serial, 0, 0, 0, 0, 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"UO.Target: invalid target '{selector}'")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Target(InjectionValue targetKey, InjectionValue target)

        {

            int key = NumberConversions.ToInt(targetKey);

            string selector = target.Kind == InjectionValueKind.String ? target.String : string.Empty;



            if (selector.Equals("lasttile", StringComparison.OrdinalIgnoreCase))

            {

                int[] tile = bridge.LastTile() ?? Array.Empty<int>();

                if (tile.Length >= 4)

                    bridge.Target(key, 0, 1, tile[0], tile[1], tile[2], tile[3]);

                else

                    SystemMessage("UO.Target: lasttile is unavailable");

                return;

            }



            if (TryGetObject(target, out int serial))

                bridge.Target(key, serial, 0, 0, 0, 0, 0);

            else

                SystemMessage($"UO.Target: invalid target '{selector}'");

        }
```

<a id="helper-bc82b8d5576134d1"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `id1`, `id2`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4175`.

`public void WaitTargetObject(string id1, string id2)`

**Resultado:** `void`.

**Llamadas:** `WaitTargetObject`, `GetObject`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](ES-Runtime-Helpers-7#helper-781ec0078ea6e9dd): `WaitTargetObject(GetObject(id1), GetObject(id2))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id1)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id2)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(string id1, string id2) => WaitTargetObject(GetObject(id1), GetObject(id2));
```

<a id="helper-b15f43fecd5b6920"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetType`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `type`, `color`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4213`.

`public void WaitTargetType(InjectionValue type, InjectionValue color)`

**Resultado:** `void`.

**Llamadas:** `WaitTargetType`, `ResolveType`, `NumberConversions.ToInt`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetType`](ES-Runtime-Helpers-4#helper-4cb2d937f897bccb): `WaitTargetType(ResolveType(type), NumberConversions.ToInt(color))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetType(InjectionValue type, InjectionValue color)

            => WaitTargetType(ResolveType(type), NumberConversions.ToInt(color));
```

<a id="helper-b0630efda832f0ad"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [ClearClassMask]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:35`.

`args`

**Resultado:** `args`.

**Resultado:** `new InjectionValue(ClearClassMask(null))`.

**Llamadas:** `ClearClassMask`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ClearClassMask`](ES-Runtime-Helpers-0#helper-05e4c63b67c51d20): `ClearClassMask(null)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(ClearClassMask(null))
```

<a id="helper-b1b92b1fab6922d0"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [FindType]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:396`.

`values`

**Resultado:** `values`.

**Resultado:** `new InjectionValue(FindType(values[0], values[1], values[2], values[3], values[4]))`.

**Llamadas:** `FindType`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](ES-Runtime-Helpers-5#helper-5bf18893f49e3e3e): `FindType(values[0], values[1], values[2], values[3], values[4])`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values =>

                new InjectionValue(FindType(values[0], values[1], values[2], values[3], values[4]))
```

<a id="helper-bb89b2640c01fb68"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFireResist]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1043`.

**Resultado:** `bridge.FireResistance`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](ES-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): `bridge.FireResistance`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.FireResistance
```

<a id="helper-be8376b48fd93853"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPhysicalResist]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1042`.

**Resultado:** `bridge.Armor`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](ES-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

<a id="helper-ba55d768f289fa3b"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsAlive]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1059`.

`serial`

**Resultado:** `serial`.

**Resultado:** `serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0`.

**Llamadas:** `bridge.Exists`, `IsDeadState`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](ES-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](ES-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

<a id="helper-bb8ce0ee4e4aaca7"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:556`.

`values`

**Resultado:** `values`.

**Resultado:** `new InjectionValue(CompactMoveItem(values))`.

**Llamadas:** `CompactMoveItem`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](ES-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<a id="helper-bb7dda23b47abaf0"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:895`.

`values`

**Resultado:** `values`.

**Resultado:** `new InjectionValue(CompactMoveXYZ(values))`.

**Llamadas:** `CompactMoveXYZ`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](ES-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a id="helper-bd5c7087ebd39f47"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [Snap]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:733`.

`values`

**Resultado:** `values`.

**Resultado:** `new InjectionValue(Snap(values[0].ToString(), NumberConversions.ToInt(values[1]), ToBoolean(values[2])))`.

**Llamadas:** `Snap`, `values[0].ToString`, `NumberConversions.ToInt`, `ToBoolean`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](ES-Runtime-Helpers-7#helper-7a14a2c9e3eca7f4): `Snap(values[0].ToString(), NumberConversions.ToInt(values[1]), ToBoolean(values[2]))`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `values[0].ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](ES-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[2])`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(Snap(values[0].ToString(), NumberConversions.ToInt(values[1]), ToBoolean(values[2])))
```

<a id="helper-bcd8eec7928b096b"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**Resultado:** `value`.

**Resultado:** `getter(GetObject(value))`.

**Llamadas:** `getter`, `GetObject`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-b3451cd307baea21"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Resultado:** `getter(bridge.Self)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-b2372a7e4d1be25e"></a>
## `InjectionScript.Runtime.Metadata.IntrinsicVariableExists`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `name`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/Metadata.cs:24`.

`public bool IntrinsicVariableExists(string name)`

**Resultado:** `bool`.

**Resultado:** `intrinsicVariables.ContainsKey(name)`.

**Llamadas:** `intrinsicVariables.ContainsKey`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public bool IntrinsicVariableExists(string name) => intrinsicVariables.ContainsKey(name);
```

<a id="helper-b3a51ac22c8b06b3"></a>
## `InjectionScript.Runtime.PortablePathSearch.ValidPoint`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `x`, `y`, `z`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/PortablePathSearch.cs:22`.

`internal static bool ValidPoint(int x, int y, int z)`

**Resultado:** `bool`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal static bool ValidPoint(int x, int y, int z)

            => x >= 0 && x <= ushort.MaxValue && y >= 0 && y <= ushort.MaxValue

                && z >= sbyte.MinValue && z <= sbyte.MaxValue;
```
