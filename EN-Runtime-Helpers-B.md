[Українська](Runtime-Helpers-B) · [Русский](RU-Runtime-Helpers-B) · [English](EN-Runtime-Helpers-B) · [Deutsch](DE-Runtime-Helpers-B) · [Français](FR-Runtime-Helpers-B) · [Italiano](IT-Runtime-Helpers-B) · [Español](ES-Runtime-Helpers-B) · [繁體中文](ZH-TW-Runtime-Helpers-B) · [日本語](JA-Runtime-Helpers-B) · [한국어](KO-Runtime-Helpers-B)

# Helper functions B

Internal implementation code; this is not a standalone script.

<a id="helper-bd8a0688d674ff72"></a>
## `ClassicUO.CSharp.CSharpCallbacks.CommandWords`

Performs the displayed calls and state updates.

**Parameters:** `string command`

**Source:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:505`.

`private static string[] CommandWords(string command)`

**Result:** `string[]`.

**Conditions:**

- `quote != '\0'`
- `letter == quote`
- `letter is '\'' or '"'`
- `char.IsWhiteSpace(letter)`

**Calls:**

- `word.Append`
- `char.IsWhiteSpace`
- `words.Add`
- `word.ToString`
- `word.Clear`
- `words.ToArray`

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `string name`

**Source:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:170`.

`public bool IsRunning(string name)`

**Result:** `bool`.

**Calls:**

- [`Verify`](EN-Runtime-Helpers-1#helper-10c404164737c275)
- `active.Any`
- `call.Name.Equals`
- `(name ?? "").Trim`

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `World world, uint serial`

**Source:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:264`.

`public static void Attack(World world, uint serial)`

**Result:** `void`.

**Conditions:**

- `ScriptGameActionContext.For(world) == null && ProfileManager.CurrentProfile.EnabledCriminalActionQuery`
- `m != null && (world.Player.NotorietyFlag == NotorietyFlag.Innocent || world.Player.NotorietyFlag == NotorietyFlag.Ally) && m.NotorietyFlag == NotorietyFlag.Innocent && m != world.Player`
- `s`

**Calls:**

- `ScriptGameActionContext.For`
- `world.Mobiles.Get`
- `Socket.Send_AttackRequest`
- `UIManager.Add`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public static void Attack(World world, uint serial)
        {
            if (ScriptGameActionContext.For(world) == null && ProfileManager.CurrentProfile.EnabledCriminalActionQuery)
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

Performs the displayed calls and state updates.

**Parameters:** `PlayerMobile player`

**Source:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:591`.

`public static void RequestPartyQuit(PlayerMobile player)`

**Result:** `void`.

**Calls:**

- `Socket.Send_PartyRemoveRequest`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public static void RequestPartyQuit(PlayerMobile player)
        {
            Socket.Send_PartyRemoveRequest(player.Serial);
        }
```


<a id="helper-b12446f8fb4564b0"></a>
## `ClassicUO.Game.GameActions.RequestPartyRemoveMember`

Performs the displayed calls and state updates.

**Parameters:** `uint serial`

**Source:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:586`.

`public static void RequestPartyRemoveMember(uint serial)`

**Result:** `void`.

**Calls:**

- `Socket.Send_PartyRemoveRequest`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public static void RequestPartyRemoveMember(uint serial)
        {
            Socket.Send_PartyRemoveRequest(serial);
        }
```


<a id="helper-b9fcdf6fcf0df505"></a>
## `ClassicUO.Game.GameActions.UseSecondaryAbility`

Performs the displayed calls and state updates.

**Parameters:** `World world`

**Source:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:993`.

`public static void UseSecondaryAbility(World world)`

**Result:** `void`.

**Conditions:**

- `world?.Player == null`
- `((byte) ability & 0x80) == 0`

**Calls:**

- [`SendAbility`](EN-Runtime-Helpers-D#helper-d40a88a7d6ca9cc8)

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `int gumpId, int buttonId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3437`.

`public int ActivateGumpButton(int gumpId, int buttonId)`

**Result:** `int`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`ActivateGumpButtonUnsafe`](EN-Runtime-Helpers-B#helper-b00305a3a7205adf)
- [`ResolveGumpUnsafe`](EN-Runtime-Helpers-6#helper-6be4382124394f57)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int ActivateGumpButton(int gumpId, int buttonId)

            => Invoke(() => ActivateGumpButtonUnsafe(ResolveGumpUnsafe(gumpId), buttonId));
```


<a id="helper-b00305a3a7205adf"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateGumpButtonUnsafe`

Performs the displayed calls and state updates.

**Parameters:** `Gump gump, int buttonId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3443`.

`private static int ActivateGumpButtonUnsafe(Gump gump, int buttonId)`

**Result:** `int`.

**Conditions:**

- `gump == null`
- `gump is SessionServerGump logical`
- `field == null || logical.IsDisposed`
- `field.Action == ButtonAction.SwitchPage`

**Calls:**

- `logical.Fields.FirstOrDefault`
- `logical.ChangePage`
- `logical.OnButtonClick`
- `Descendants(gump).OfType<Button>()

                .FirstOrDefault`
- `Descendants(gump).OfType<Button>`
- `Descendants`
- `gump.ChangePage`
- `gump.OnButtonClick`

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `string name`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:756`.

`public void AddObject(string name)`

**Result:** `void`.

**Conditions:**

- `string.IsNullOrWhiteSpace(name) || _csharpState == null`
- `result is Entity entity`
- `result != null`

**Calls:**

- `string.IsNullOrWhiteSpace`
- [`Error`](EN-Runtime-Helpers-7#helper-7643275ba2824145)
- `State.Objects.Remove`
- [`SelectObject`](EN-Runtime-Helpers-D#helper-d44a4e220647ecf6)
- `State.Objects.Set`
- [`ReportStatus`](EN-Runtime-Helpers-4#helper-4ae64a5b7df51418)

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `int page`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2193`.

`public string BookGetPageText(int page)`

**Result:** `string`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GetOpenBook`](EN-Runtime-Helpers-0#helper-04a957769c196b55)
- `.BadNewbieGetPageText`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string BookGetPageText(int page) => Invoke(() => GetOpenBook()?.BadNewbieGetPageText(page) ?? string.Empty);
```


<a id="helper-bbd923faacaec229"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrintEx`

Performs the displayed calls and state updates.

**Parameters:** `int id, int color, int font, string msg`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2236`.

`public void CharPrintEx(int id, int color, int font, string msg)`

**Result:** `void`.

**Conditions:**

- `target == null || target.IsDestroyed || string.IsNullOrEmpty(msg)`

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`
- `string.IsNullOrEmpty`
- [`ReportStatus`](EN-Runtime-Helpers-4#helper-4ae64a5b7df51418)
- `Math.Clamp`
- [`GameActions.Print`](EN-Runtime-Helpers-4#helper-44b170b4329ed744) ([2](EN-Runtime-Helpers-8#helper-89cbe387e77a228d))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void CharPrintEx(int id, int color, int font, string msg) => Invoke(() =>
        {
            using var journalContext = new JournalMessageContext("script", nextScript: _scriptKey);
            Entity target = _world.Get(unchecked((uint)id));
            if (target == null || target.IsDestroyed || string.IsNullOrEmpty(msg))
            {
                ReportStatus($"UO.ClientPrintEx target is unavailable: 0x{(uint)id:X8}");
                return;
            }

            byte selectedFont = (byte)Math.Clamp(font, byte.MinValue, byte.MaxValue);
            GameActions.Print(_world, target, msg, unchecked((ushort)color),
                GameActions.LOCAL_OVERHEAD_MESSAGE_TYPE, selectedFont, true);
            _manager.SetStatus($"UO.ClientPrintEx delivered over 0x{(uint)id:X8} with font {selectedFont}",
                _scriptKey, alreadyInJournal: true);
        });
```


<a id="helper-b5c773b691289aa8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Count`

Performs the displayed calls and state updates.

**Parameters:** `int type, int color, int containerId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3122`.

`public int Count(int type, int color, int containerId)`

**Result:** `int`.

**Calls:**

- [`FindType`](EN-Runtime-Helpers-0#helper-045e1b40d9b8d484)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Count(int type, int color, int containerId)

        {

            FindType(type, color, containerId, State.FindDistance, true);

            return _findFullQuantity;

        }
```


<a id="helper-bb9b4edebd52ec71"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindTrade`

Performs the displayed calls and state updates.

**Parameters:** `int index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:284`.

`private ISessionTrade FindTrade(int index)`

**Result:** `ISessionTrade`.

**Calls:**

- `_world.Trades.Snapshot().ElementAtOrDefault`
- `_world.Trades.Snapshot`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private ISessionTrade FindTrade(int index) => index < 0 ? null : _world.Trades.Snapshot().ElementAtOrDefault(index);
```


<a id="helper-b4d930f8bd468b22"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAbilityName`

Performs the displayed calls and state updates.

**Parameters:** `int abilityId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2598`.

`public string GetAbilityName(int abilityId)`

**Result:** `string`.

**Calls:**

—

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string GetAbilityName(int abilityId) => abilityId >= 1 && abilityId <= AbilityData.Abilities.Length

            ? AbilityData.Abilities[abilityId - 1].Name

            : string.Empty;
```


<a id="helper-b37c85b903c71b6b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetCharactersForCurrentShard`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:522`.

`public string[] GetCharactersForCurrentShard()`

**Result:** `string[]`.

**Conditions:**

- `_world.SessionControl is { } session`
- `known.Length != 0`
- `loginScene?.Characters != null`
- `current.Length != 0`

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `string.IsNullOrEmpty`
- `_world.ResolveProfileServerName`
- [`LastCharacterManager.GetKnownCharacters`](EN-Runtime-Helpers-C#helper-c5df56a27bac5392)
- `.GetScene<LoginScene>`
- `loginScene.Characters

                    .Where(name => !string.IsNullOrWhiteSpace(name))

                    .ToArray`
- `loginScene.Characters

                    .Where`
- `string.IsNullOrWhiteSpace`
- `Array.Empty<string>`

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `int id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3150`.

`public int GetDir(int id)`

**Result:** `int`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```


<a id="helper-b325a22fb70e6175"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpFullLines`

Performs the displayed calls and state updates.

**Parameters:** `int index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3252`.

`public string[] GetGumpFullLines(int index)`

**Result:** `string[]`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `ServerGumpsUnsafe().ElementAtOrDefault`
- [`ServerGumpsUnsafe`](EN-Runtime-Helpers-A#helper-a57b7cbc80e78733)
- `Array.Empty<string>`
- `Descendants(gump).Select(DescribeControl).ToArray`
- `Descendants(gump).Select`
- [`Descendants`](EN-Runtime-Helpers-5#helper-5a0da395fbb9a763)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string[] GetGumpFullLines(int index) => Invoke(() =>

        {

            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);

            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(DescribeControl).ToArray();

        });
```


<a id="helper-be77d177108fe6c2"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpTextLines`

Performs the displayed calls and state updates.

**Parameters:** `int index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3240`.

`public string[] GetGumpTextLines(int index)`

**Result:** `string[]`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `ServerGumpsUnsafe().ElementAtOrDefault`
- [`ServerGumpsUnsafe`](EN-Runtime-Helpers-A#helper-a57b7cbc80e78733)
- `Array.Empty<string>`
- `Descendants(gump).Select(GetControlText).Where(text => !string.IsNullOrWhiteSpace(text)).ToArray`
- `Descendants(gump).Select(GetControlText).Where`
- `Descendants(gump).Select`
- [`Descendants`](EN-Runtime-Helpers-5#helper-5a0da395fbb9a763)
- `string.IsNullOrWhiteSpace`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string[] GetGumpTextLines(int index) => Invoke(() =>

        {

            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);

            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(GetControlText).Where(text => !string.IsNullOrWhiteSpace(text)).ToArray();

        });
```


<a id="helper-b1dc7714eb69ca02"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuIdentity`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:708`.

`public string GetLastMenuIdentity()`

**Result:** `string`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string GetLastMenuIdentity() => Invoke(() => _world.ServerMenus.Latest?.BadNewbieIdentity ?? string.Empty);
```


<a id="helper-bf70d11a7da50361"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxMana`

Performs the displayed calls and state updates.

**Parameters:** `int id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:273`.

`public int GetMaxMana(int id)`

**Result:** `int`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetMaxMana(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.ManaMax ?? 0);
```


<a id="helper-b43c0e81f545fcfc"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMultiAllParts`

Performs the displayed calls and state updates.

**Parameters:** `int multiId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2709`.

`public int[][] GetMultiAllParts(int multiId)`

**Result:** `int[][]`.

**Conditions:**

- `!_world.HouseManager.TryGetHouse(unchecked((uint)multiId), out House house)`

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.HouseManager.TryGetHouse`
- `Array.Empty<int[]>`
- `house.Components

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

                .ToArray`
- `house.Components

                .Where(component => component != null && !component.IsDestroyed)

                .Select`
- `house.Components

                .Where`

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4160`.

`public string[] GetShopList()`

**Result:** `string[]`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `.GetItems`
- `UIManager.Gumps.OfType<ShopGump>().LastOrDefault`
- `UIManager.Gumps.OfType<ShopGump>`
- `.GetBadNewbieShopItems`
- `Array.Empty<string>`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string[] GetShopList() => Invoke(() => _world.Shops.Last?.GetItems()

            ?? UIManager.Gumps.OfType<ShopGump>().LastOrDefault(g => g.World == _world && !g.IsDisposed && g.ShopState == null)?.GetBadNewbieShopItems() ?? Array.Empty<string>());
```


<a id="helper-b47b0bdf8849fe10"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillLockState`

Performs the displayed calls and state updates.

**Parameters:** `string name`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2480`.

`public int GetSkillLockState(string name)`

**Result:** `int`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`FindSkillUnsafe`](EN-Runtime-Helpers-A#helper-ab512bc96574676c)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetSkillLockState(string name) => Invoke(() => FindSkillUnsafe(name) is Skill skill ? (int)skill.Lock : -1);
```


<a id="helper-bb0f8ec9e3c6066a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStamina`

Performs the displayed calls and state updates.

**Parameters:** `int id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:271`.

`public int GetStamina(int id)`

**Result:** `int`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetStamina(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Stamina ?? 0);
```


<a id="helper-bf63232c3c816c67"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Gold`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:189`.

`public int Gold`

**Result:** `int`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Gold => Invoke(() => (int)(CurrentPlayer?.Gold ?? 0));
```


<a id="helper-be6aa4f1671a990d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IgnoreReset`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3129`.

`public void IgnoreReset()`

**Result:** `void`.

**Calls:**

- `State.IgnoredSerials.Clear`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void IgnoreReset() => State.IgnoredSerials.Clear();
```


<a id="helper-bd3eee5b2b7c4963"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InJournalFiltered`

Performs the displayed calls and state updates.

**Parameters:** `string pattern, int serial, int color, int startTime, int endTime, bool newestOnly, bool caseSensitive`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2282`.

`public int InJournalFiltered(string pattern, int serial, int color, int startTime, int endTime, bool newestOnly, bool caseSensitive)`

**Result:** `int`.

**Conditions:**

- `startTime > 0 || endTime > 0`

**Calls:**

- `now.AddMilliseconds`
- `Math.Max`
- `Math.Min`
- [`FindJournal`](EN-Runtime-Helpers-A#helper-abbe6621ced40f26)

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `int index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2349`.

`public int JournalMessageType(int index)`

**Result:** `int`.

**Calls:**

- [`GetJournalEntry`](EN-Runtime-Helpers-0#helper-069b2f817f2b56ea)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int JournalMessageType(int index) => GetJournalEntry(index) is JournalEntry entry ? (int)entry.MessageType : 0;
```


<a id="helper-b344f7e45cbbfa56"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalName`

Performs the displayed calls and state updates.

**Parameters:** `int index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2346`.

`public string JournalName(int index)`

**Result:** `string`.

**Calls:**

- [`GetJournalEntry`](EN-Runtime-Helpers-0#helper-069b2f817f2b56ea)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string JournalName(int index) => GetJournalEntry(index)?.Name ?? string.Empty;
```


<a id="helper-bb55b71da8d952dc"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindIdentity`

Performs the displayed calls and state updates.

**Parameters:** `Entity gameObject, HashSet<ushort> wantedTypes, HashSet<ushort> wantedColors, IgnoreTypeFilter ignoredTypes`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4404`.

`private bool MatchesFindIdentity(Entity gameObject, HashSet<ushort> wantedTypes, HashSet<ushort> wantedColors, IgnoreTypeFilter ignoredTypes)`

**Result:** `bool`.

**Calls:**

- `State.IgnoredSerials.Contains`
- `ignoredTypes.Matches`
- `wantedTypes.Contains`
- `wantedColors.Contains`

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `Item item`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4440`.

`private void RegisterFound(Item item)`

**Result:** `void`.

**Calls:**

- `Math.Max`
- [`RegisterFoundSerial`](EN-Runtime-Helpers-0#helper-0d14971c426ae35a)

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1961`.

`public int RequestInteractiveHideTarget()`

**Result:** `int`.

**Conditions:**

- `selected is not Entity entity || entity.IsDestroyed`
- `entity.Serial == _world.Player?.Serial`

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`PrintInteractiveResult`](EN-Runtime-Helpers-9#helper-9f9637d04f128bad)
- [`HideLocally`](EN-Runtime-Helpers-D#helper-df164d5e0cb24e0a)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int RequestInteractiveHideTarget()
        {
            return Invoke(() =>
            {
                _world.TargetManager.SetHideTargeting(selected =>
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
                });
                PrintInteractiveResult("UO.Hide: target an item or mobile to hide locally.");
                return 1;
            });
        }
```


<a id="helper-b083f7323bfa4e89"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveClassicUOAbilityId`

Performs the displayed calls and state updates.

**Parameters:** `string abilityNameOrId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2577`.

`internal static int ResolveClassicUOAbilityId(string abilityNameOrId)`

**Result:** `int`.

**Conditions:**

- `int.TryParse(requested, NumberStyles.Integer, CultureInfo.InvariantCulture, out int numericId)`
- `normalized.Length == 0`
- `NormalizeAbilityName(AbilityData.Abilities[index].Name) == normalized

                    || NormalizeAbilityName(((Ability)(index + 1)).ToString()) == normalized`

**Calls:**

- `(abilityNameOrId ?? string.Empty).Trim`
- `int.TryParse`
- [`NormalizeAbilityName`](EN-Runtime-Helpers-2#helper-204cdca54887a032)
- `((Ability)(index + 1)).ToString`

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `int gumpId = -1`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3479`.

`public int ShowGumpInspector(int gumpId = -1)`

**Result:** `int`.

**Conditions:**

- `!found && _interactiveCommands`

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `TryBuildGumpInspectorUnsafe`
- [`OpenInteractiveInfoGump`](EN-Runtime-Helpers-2#helper-263734bf178089ea)
- [`Error`](EN-Runtime-Helpers-7#helper-7643275ba2824145)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int ShowGumpInspector(int gumpId = -1) => Invoke(() =>

        {

            bool found = TryBuildGumpInspectorUnsafe(gumpId, out string title, out string document);

            OpenInteractiveInfoGump(found ? title : "C# Gump Inspector", document);

            if (!found && _interactiveCommands) Error(document);

            return found ? 1 : 0;

        });
```


<a id="helper-b1efd5ddca8003bd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowJournal`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2060`.

`public void ShowJournal()`

**Result:** `void`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.OpenJournal`](EN-Runtime-Helpers-A#helper-a054860957a21000)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void ShowJournal() => Invoke(() =>
        {
            if (_world.SessionControl != null)
                _world.PresentDetachedJournal?.Invoke();
            else
                GameActions.OpenJournal(_world);
        });
```


<a id="helper-b85361e4a1cc0fe4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TileName`

Performs the displayed calls and state updates.

**Parameters:** `GameObject tile`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4506`.

`private static string TileName(GameObject tile)`

**Result:** `string`.

**Conditions:**

- `tile is Land land`

**Calls:**

—

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private static string TileName(GameObject tile)
        {
            if (tile is Land land)
                return land.TileData.Name ?? string.Empty;
            return tile.Graphic < Client.UO.FileManager.TileData.StaticCount
                ? Client.UO.FileManager.TileData.GetStatic(tile.Graphic).Name ?? string.Empty
                : string.Empty;
        }
```


<a id="helper-b22f68177b160b13"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ToggleFly`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1776`.

`public void ToggleFly()`

**Result:** `void`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `NetClient.Socket.Send_ToggleGargoyleFlying`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void ToggleFly() => Invoke(() => NetClient.Socket.Send_ToggleGargoyleFlying());
```


<a id="helper-b3fbce0c537d7d22"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TryOpenDoorForStep`

Performs the displayed calls and state updates.

**Parameters:** `int direction`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1743`.

`public int TryOpenDoorForStep(int direction)`

**Result:** `int`.

**Conditions:**

- `_world.Player == null || direction < 0 || direction > 7`

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Player.TryOpenDoor`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int TryOpenDoorForStep(int direction) => Invoke(() =>
        {
            if (_world.Player == null || direction < 0 || direction > 7)
                return 0;
            using var movement = _world.Player.Pathfinder.BindScriptMovement(State);
            return _world.Player.TryOpenDoor((Direction)direction, true) ? 1 : 0;
        });
```


<a id="helper-ba8d744b2c98ef05"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Weight`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:187`.

`public int Weight`

**Result:** `int`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Weight => Invoke(() => CurrentPlayer?.Weight ?? 0);
```


<a id="helper-b14eb7df0de254df"></a>
## `ClassicUO.Game.Managers.ClientLanguageManager.TranslateUi`

Performs the displayed calls and state updates.

**Parameters:** `string text`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClientLanguageManager.cs:137`.

`internal static string TranslateUi(string text)`

**Result:** `string`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal static string TranslateUi(string text)
            => TranslateUi(text, _uiTranslations);
```


<a id="helper-b74ee01e27f6f947"></a>
## `ClassicUO.Game.Managers.JournalManager.SetBadNewbieHistoryLimit`

Performs the displayed calls and state updates.

**Parameters:** `length`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/JournalManager.cs:93`.

`internal void SetBadNewbieHistoryLimit(int length)`

**Result:** `void`.

**Calls:**

- `Math.Clamp`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal void SetBadNewbieHistoryLimit(int length)
        {
            int limit = Math.Clamp(length, 1, Constants.MAX_JOURNAL_HISTORY_COUNT);
            if (limit == HistoryLimit) return;
            LimitHistory(limit);
            DisplayFiltersChanged?.Invoke(this, EventArgs.Empty);
        }
```


<a id="helper-bcf0e6fb88b3884f"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.BeginScriptControlledDisconnect`


This helper was removed. Reconnection preparation now runs through [`PrepareForReconnect`](EN-Runtime-Helpers-D#helper-d9d955156b40a8e3).

<a id="helper-b7c6bac0fd0e772e"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.FindProcedureByName`

Performs the displayed calls and state updates.

**Parameters:** `string name`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:4002`.

`internal BadNewbieProcedureInfo FindProcedureByName(string name)`

**Result:** `BadNewbieProcedureInfo`.

**Conditions:**

- `string.IsNullOrWhiteSpace(name)`
- `_proceduresByKey.TryGetValue(name, out BadNewbieProcedureInfo qualified)`
- `!string.IsNullOrWhiteSpace(selectedPath)`
- `TryGetSelectedAutoloadActionProcedures(fullPath, out var freshDeclarations)`

**Calls:**

- `string.IsNullOrWhiteSpace`
- [`RequestedAutoloadPath`](EN-Runtime-Helpers-8#helper-8b322215ccfd5280)
- `_proceduresByKey.TryGetValue`
- `_procedures.Where(p => p.Name.Equals(name, StringComparison.OrdinalIgnoreCase)).ToArray`
- `_procedures.Where`
- `p.Name.Equals`
- `Path.GetFullPath`
- [`TryGetSelectedAutoloadActionProcedures`](EN-Runtime-Helpers-B#helper-b2dd4f315fce00a9)
- `freshDeclarations.Where(p =>

                        p.Name.Equals(name, StringComparison.OrdinalIgnoreCase)).ToArray`
- `freshDeclarations.Where`
- `IsSelectedAutoloadExplicitlyUnloaded`
- `matches.Any`
- `string.Equals`
- `matches.Where`
- `IsTopLevelAutoloadFile`
- `loadedFiles.Contains`
- `matches.Where(p => string.Equals(

                    Path.GetFullPath(p.FilePath), fullPath, StringComparison.OrdinalIgnoreCase)).ToArray`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal BadNewbieProcedureInfo FindProcedureByName(string name)
        {
            if (string.IsNullOrWhiteSpace(name)) return null;
            // Named calls follow the character selection. Explicit keys can
            // still address an editor document by its file and procedure name.
            string selectedPath = RequestedAutoloadPath();
            BadNewbieProcedureInfo[] matches;
            HashSet<string> loadedFiles;
            lock (_proceduresLock)
            {
                if (_proceduresByKey.TryGetValue(name, out BadNewbieProcedureInfo qualified))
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
                    BadNewbieProcedureInfo[] fresh = freshDeclarations.Where(p =>
                        p.Name.Equals(name, StringComparison.OrdinalIgnoreCase)).ToArray();
                    if (fresh.Length != 0) return fresh.Length == 1
                        && !IsSelectedAutoloadExplicitlyUnloaded(fullPath) ? fresh[0] : null;
                    if (matches.Any(p => string.Equals(Path.GetFullPath(p.FilePath),
                            fullPath, StringComparison.OrdinalIgnoreCase)))
                        return null;
                }
                BadNewbieProcedureInfo[] selected = matches.Where(p => string.Equals(
                    Path.GetFullPath(p.FilePath), fullPath, StringComparison.OrdinalIgnoreCase)).ToArray();
                if (selected.Length != 0) return selected.Length == 1
                    && !IsSelectedAutoloadExplicitlyUnloaded(fullPath) ? selected[0] : null;
                // A cached declaration from another top-level file does not
                // become the selected AutoLoad when its own file is unloaded.
                matches = matches.Where(p => !IsTopLevelAutoloadFile(p.FilePath)
                    || loadedFiles.Contains(Path.GetFullPath(p.FilePath))).ToArray();
            }
            // Unique separately loaded helpers remain callable. Ambiguous names
            // need an explicit key; never choose an arbitrary sorted backup.
            return matches.Length == 1 && !IsSelectedAutoloadExplicitlyUnloaded(Path.GetFullPath(matches[0].FilePath))
                ? matches[0] : null;
        }
```


<a id="helper-b3579f711f0e277c"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.IsTopLevelAutoloadFile`

Performs the displayed calls and state updates.

**Parameters:** `string filePath`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:4057`.

`private bool IsTopLevelAutoloadFile(string filePath)`

**Result:** `bool`.

**Calls:**

- `string.Equals`
- `Path.GetDirectoryName`
- `Path.GetFullPath`
- `Path.TrimEndingDirectorySeparator`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private bool IsTopLevelAutoloadFile(string filePath) => string.Equals(

            Path.GetDirectoryName(Path.GetFullPath(filePath)),

            Path.TrimEndingDirectorySeparator(Path.GetFullPath(AutoloadPath)),

            StringComparison.OrdinalIgnoreCase);
```


<a id="helper-ba5b7bfcb8eb48ba"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.SetScriptName`

Performs the displayed calls and state updates.

**Parameters:** `int index, string value`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3210`.

`internal void SetScriptName(int index, string value)`

**Result:** `void`.

**Conditions:**

- `script != null && !string.Equals(script.Name, nextName, StringComparison.Ordinal)`

**Calls:**

- [`ElementAt`](EN-Runtime-Helpers-A#helper-ab38093cb8f57230)
- [`RunningScripts`](EN-Runtime-Helpers-5#helper-5a80738326fc1656)
- `string.Equals`
- [`MarkRuntimeStateChanged`](EN-Runtime-Helpers-7#helper-7beb168b26946777)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal void SetScriptName(int index, string value)

        {

            BadNewbieRunningScript script = ElementAt(RunningScripts(), index);

            string nextName = value ?? string.Empty;

            if (script != null && !string.Equals(script.Name, nextName, StringComparison.Ordinal))

            {

                script.Name = nextName;

                MarkRuntimeStateChanged();

            }

        }
```


<a id="helper-bb0e3bc7e2a8da7d"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.SetSpeechFilter`

Performs the displayed calls and state updates.

**Parameters:** `bool enabled`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:923`.

`internal void SetSpeechFilter(bool enabled)`

**Result:** `void`.

**Calls:**

—

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal void SetSpeechFilter(bool enabled) => _speechFilterEnabled = enabled;
```


<a id="helper-b93a6abc5227fa4f"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.StartScript`

Performs the displayed calls and state updates.

**Parameters:** `string scriptPath`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3258`.

`internal int StartScript(string scriptPath)`

**Result:** `int`.

**Conditions:**

- `string.IsNullOrWhiteSpace(scriptPath)`
- `!File.Exists(fullPath)`
- `procedure == null || !RunProcedure(procedure, Array.Empty<string>())`

**Calls:**

- `string.IsNullOrWhiteSpace`
- `Path.IsPathRooted`
- `Path.GetFullPath`
- `Path.Combine`
- `File.Exists`
- [`ReadScriptContent`](EN-Runtime-Helpers-A#helper-afccc9448a0390f7)
- [`SelectFileEntryPoint`](EN-Runtime-Helpers-F#helper-fd8feb842e687aea)
- [`DiscoverProcedures`](EN-Runtime-Helpers-2#helper-294ea44b4633c832)
- `Path.GetFileName`
- `RunProcedure`
- `Array.Empty<string>`
- [`GetScriptsCount`](EN-Runtime-Helpers-F#helper-fa91d65ed671e3f8)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal int StartScript(string scriptPath)
        {
            if (string.IsNullOrWhiteSpace(scriptPath)) return 0xFFFF;
            string fullPath;
            try { fullPath = Path.GetFullPath(Path.IsPathRooted(scriptPath)
                ? scriptPath : Path.Combine(AutoloadPath, scriptPath)); }
            catch { return 0xFFFF; }

            var launch = BeginLaunchRequest(Path.GetRelativePath(AutoloadPath, fullPath) + "::Main", filePath: fullPath);
            try
            {
                if (!File.Exists(fullPath) || !IsLaunchRequestActive(launch)) return 0xFFFF;
                string content = ReadScriptContent(fullPath);
                var procedures = DiscoverProcedures(content, fullPath, Path.GetFileName(fullPath));
                PublishLaunchValidationProblems(launch, procedures);
                BadNewbieProcedureInfo procedure = SelectFileEntryPoint(procedures, fullPath);
                if (procedure == null || !RunProcedure(procedure, Array.Empty<string>(), request: launch)) return 0xFFFF;
                return GetScriptsCount();
            }
            catch { return 0xFFFF; }
            finally { EndLaunchRequest(launch); }
        }
```


<a id="helper-b2dd4f315fce00a9"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.TryGetSelectedAutoloadActionProcedures`

Performs the displayed calls and state updates.

**Parameters:** `string path, out IReadOnlyList<BadNewbieProcedureInfo> procedures`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieSelectedAutoloadActions.cs:72`.

`internal bool TryGetSelectedAutoloadActionProcedures(string path, out IReadOnlyList<BadNewbieProcedureInfo> procedures)`

**Result:** `bool`.

**Calls:**

- `string.Equals`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal bool TryGetSelectedAutoloadActionProcedures(string path, out IReadOnlyList<BadNewbieProcedureInfo> procedures)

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
## `ClassicUO.Game.UI.Gumps.BadNewbieScriptEditorGump.Open`

Performs the displayed calls and state updates.

**Parameters:** `World world, string filePath = null`

**Source:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/BadNewbieScriptEditorGump.cs:14`.

`internal static BadNewbieTheiaIdeGump Open(World world, string filePath = null)`

**Result:** `BadNewbieTheiaIdeGump`.

**Calls:**

- `BadNewbieTheiaIdeGump.Open`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal static BadNewbieTheiaIdeGump Open(World world, string filePath = null)
        {
            if (string.IsNullOrWhiteSpace(filePath) && world?.BadNewbieScripts is { HasDetachedAutoload: true } scripts)
            {
                scripts.RequestDetachedEditor();
                return null;
            }
            return BadNewbieTheiaIdeGump.Open(world, filePath);
        }
```


<a id="helper-be2e98974c040621"></a>
## `InjectionScript.Runtime.InjectionApiUO.AlwaysRun`

Performs the displayed calls and state updates.

**Parameters:** `int enabled`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3989`.

`public void AlwaysRun(int enabled)`

**Result:** `void`.

**Calls:**

- [`bridge.AlwaysRun`](EN-Runtime-Helpers-4#helper-47521b8be5519992) ([2](EN-Runtime-Helpers-A#helper-a4c9a7424f4cc4c4))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void AlwaysRun(int enabled) => bridge.AlwaysRun(enabled);
```


<a id="helper-be0df3cfc7b5aefb"></a>
## `InjectionScript.Runtime.InjectionApiUO.BuildPortablePath`

Checks coordinates, map and range. Builds a route from valid steps, applying exclusions for cells, objects and directed edges. Performs checks in slices on the game thread when required.

**Parameters**

`startX`, `startY`, `startZ`, `finishX`, `finishY`, `finishZ`, `map`, `accuracy`, `accuracyZ`, `optimized`, `run`, `maxSteps`, `maxDistance`, `avoidMobiles`, `avoidStatics`, `allowDoors`, `allowDiagonal`, `deniedSteps`

**Result**

The complete route as `[x, y, z]` points including the start, or an empty array.

**Source**

`Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2418`

**Calls**

- `PortablePathSearch.ValidPoint`
- `ReadPathQueryMobilePositions`
- `ScriptPathObstacles.Create`
- `PortablePathSearch.Find`
- `ExecutePathQuerySlice`
- `CheckStep`
- `CheckScheduledPathStep / bridge.CheckWorldStep`

Internal implementation

```csharp INTERNALIMPLEMENTATION
private InjectionValue BuildPortablePath(int startX, int startY, int startZ, int finishX, int finishY, int finishZ,
    int map, int accuracy, int accuracyZ = 255, bool optimized = true, bool run = false,
    int maxSteps = 0, int maxDistance = 0, bool avoidMobiles = false, bool avoidStatics = false,
    bool allowDoors = false, bool allowDiagonal = true,
    HashSet<(int X, int Y, int Z, int NextX, int NextY)> deniedSteps = null)
{
    if (!PortablePathSearch.ValidPoint(startX, startY, startZ)
        || !PortablePathSearch.ValidPoint(finishX, finishY, finishZ) || map < 0 || map > byte.MaxValue)
        return new InjectionValue(Array.Empty<InjectionValue>());
    if (map != bridge.WorldNumber) return new InjectionValue(Array.Empty<InjectionValue>());
    int safeAccuracy = Math.Max(0, Math.Min(20, accuracy));
    int safeAccuracyZ = Math.Max(0, Math.Min(255, accuracyZ));
    int requestedDistance = Math.Max(Math.Abs(finishX - startX), Math.Abs(finishY - startY));
    if (state.LimitMove > 0 && requestedDistance > state.LimitMove)
        return new InjectionValue(Array.Empty<InjectionValue>());
    if (maxDistance > 0 && requestedDistance > maxDistance)
        return new InjectionValue(Array.Empty<InjectionValue>());

    var pathQueryBridge = bridge as IApiPathQueryBatchBridge;
    HashSet<(int, int)> occupiedByMobiles = null;
    if (avoidMobiles)
    {
        if (pathQueryBridge != null)
            occupiedByMobiles = pathQueryBridge.ReadPathQueryMobilePositions();
        else
        {
            int self = bridge.Self;
            occupiedByMobiles = new HashSet<(int, int)>();
            foreach (int id in bridge.GetMobiles())
                if (id != self) occupiedByMobiles.Add((bridge.GetX(id), bridge.GetY(id)));
        }
    }

    Func<int, int, bool> forbidden = null;
    if (state.BadLocations.Count != 0 || state.BadObjects.Count != 0)
    {
        if (bridge is IApiPathQueryScheduler snapshotScheduler)
            snapshotScheduler.ExecutePathQuerySlice(() => forbidden = ScriptPathObstacles.Create(state, bridge));
        else forbidden = ScriptPathObstacles.Create(state, bridge);
    }

    bool BlockedDestination(int x, int y) =>
        forbidden?.Invoke(x, y) == true || occupiedByMobiles?.Contains((x, y)) == true;

    // Every arrival must go through CheckStep. A fixed exclusion at an exact
    // goal makes the search fruitless unless the start already meets the goal.
    if (safeAccuracy == 0 && (requestedDistance != 0 || Math.Abs(finishZ - startZ) > safeAccuracyZ)
        && BlockedDestination(finishX, finishY))
        return new InjectionValue(Array.Empty<InjectionValue>());

    var staticCells = avoidStatics ? new Dictionary<(int, int), bool>() : null;
    var doorCells = allowDoors ? new Dictionary<(int, int, int), bool>() : null;
    int? CheckStep(int x, int y, int z, int nextX, int nextY, Span<short> cardinalHeights)
    {
        if (BlockedDestination(nextX, nextY) || deniedSteps?.Contains((x, y, z, nextX, nextY)) == true)
            return null;
        if (forbidden != null && x != nextX && y != nextY)
        {
            int blockedSides = (forbidden(x, nextY) ? 1 : 0) + (forbidden(nextX, y) ? 1 : 0);
            if (blockedSides == 1 && state.MoveThroughCorner == 0
                || blockedSides == 2 && state.MoveBetweenTwoCorners == 0) return null;
        }
        bool doorAtCell = false;
        if (allowDoors && !doorCells.TryGetValue((nextX, nextY, z), out doorAtCell))
        {
            doorAtCell = bridge.HasDoorAt(nextX, nextY, z, map) != 0;
            doorCells[(nextX, nextY, z)] = doorAtCell;
        }
        if (avoidStatics)
        {
            if (!staticCells.TryGetValue((nextX, nextY), out bool hasStatics))
            {
                hasStatics = bridge.GetStaticTiles(nextX, nextY, map).Length > 0;
                staticCells[(nextX, nextY)] = hasStatics;
            }
            if (hasStatics && !doorAtCell) return null;
        }

        int? stepZ;
        if (pathQueryBridge != null)
            stepZ = pathQueryBridge.CheckScheduledPathStep(x, y, z, nextX, nextY, map, cardinalHeights);
        else
        {
            int[] step = bridge.CheckWorldStep(x, y, z, nextX, nextY, map);
            stepZ = step.Length == 0 || step[0] == 0 ? null : step.Length > 1 ? step[1] : z;
        }

        // Closed-door routes are tentative. Movement opens and rechecks them.
        return stepZ ?? (doorAtCell ? z : (int?)null);
    }

    var points = PortablePathSearch.Find(startX, startY, startZ, finishX, finishY, finishZ,
        safeAccuracy, safeAccuracyZ, maxSteps, allowDiagonal && (optimized || run),
        CheckStep, () => bridge.Wait(0), slice =>
        {
            if (bridge is IApiPathQueryScheduler scheduler) scheduler.ExecutePathQuerySlice(slice);
            else slice();
        });
    return new InjectionValue(points.Select(point => new InjectionValue(new[] {
        new InjectionValue(point.X), new InjectionValue(point.Y), new InjectionValue(point.Z) })).ToArray());
}
```

<a id="helper-b956df90f4c1f5ef"></a>
## `InjectionScript.Runtime.InjectionApiUO.CallSub`

Performs the displayed calls and state updates.

**Parameters:** `string subrutineName`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6168`.

`public void CallSub(string subrutineName)`

**Result:** `void`.

**Calls:**

- [`bridge.Exec`](EN-Runtime-Helpers-6#helper-69fd37d20bf83ac7)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void CallSub(string subrutineName) => bridge.Exec(subrutineName);
```


<a id="helper-b40f5eed552902c1"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue[] values`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2336`.

`private int CompactMoveXYZ(InjectionValue[] values)`

**Result:** `int`.

**Conditions:**

- `values == null || values.Length < 6 || values.Length > 10`

**Calls:**

- `Math.Max`
- [`NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](EN-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`ToBoolean`](EN-Runtime-Helpers-D#helper-d641fd02d4c58eac)
- [`MoveToCanonical`](EN-Runtime-Helpers-7#helper-7749288b170cd1b5)

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `string id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6625`.

`private int ConvertContainer(string id)`

**Result:** `int`.

**Conditions:**

- `NumberConversions.TryStr2Int(id, out int numeric) && numeric == 0`
- `id.Equals("my", StringComparison.OrdinalIgnoreCase)`
- `id.Equals("ground", StringComparison.OrdinalIgnoreCase)`

**Calls:**

- [`NumberConversions.TryStr2Int`](EN-Runtime-Helpers-F#helper-f7c6a60c5d22cc91)
- `id.Equals`
- [`GetObject`](EN-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](EN-Runtime-Helpers-9#helper-93966f714d89546d))

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `string identifier, string value`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3467`.

`private static InjectionValue ConvertGumpValue(string identifier, string value)`

**Result:** `InjectionValue`.

**Calls:**

- `(identifier ?? string.Empty).ToLowerInvariant`
- [`NumberConversions.TryStr2Int`](EN-Runtime-Helpers-F#helper-f7c6a60c5d22cc91)

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5848`.

`public int Disarm()`

**Result:** `int`.

**Calls:**

- [`Unequip`](EN-Runtime-Helpers-6#helper-656f4979bb61a402) ([2](EN-Runtime-Helpers-A#helper-a5cd17d603d3b216))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Disarm()

            => Unequip(weaponLayers, "Weapons disarmed.");
```


<a id="helper-b3be775c9379309e"></a>
## `InjectionScript.Runtime.InjectionApiUO.Dress`

Performs the displayed calls and state updates.

**Parameters:** `string name`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5858`.

`public void Dress(string name)`

**Result:** `void`.

**Calls:**

- [`Equip`](EN-Runtime-Helpers-2#helper-22a9a43fecdb5dc9) ([2](EN-Runtime-Helpers-9#helper-9d5e9b97e85974f0) · [3](EN-Runtime-Helpers-F#helper-fc00d50d9cab870e))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Dress(string name)

            => Equip(name, dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.");
```


<a id="helper-b2e2c2aba8883238"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1887`.

`new []`

**Result:** `[]`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetText`](EN-Runtime-Helpers-0#helper-0c15188c1ae2b350): `bridge.BookSetText(bookText)`.

Internal implementation code; this is not a standalone script.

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

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1737`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Bow`](EN-Runtime-Helpers-7#helper-7e1c42317e683b25): `bridge.Bow()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "bow": bridge.Bow(); return InjectionValue.Unit;
```

<a id="helper-b325dfd5b1521cd1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1648`.

**Result:** `new InjectionValue(bridge.GetName(Arg(0, bridge.Self)))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](EN-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getname":

                case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

<a id="helper-b4d790a925d5619c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2000`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReplyServerPrompt`](EN-Runtime-Helpers-F#helper-fa1dd6bd15c9fbeb): `bridge.ReplyServerPrompt(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "consoleentryreply":

                case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

<a id="helper-b32bf6513d81c2d9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2103`.

**Result:** `new InjectionValue(DecodeEasyUoId(Text(0)))`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.DecodeEasyUoId`](EN-Runtime-Helpers-7#helper-7e2f3bcc3adc75c3): `DecodeEasyUoId(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "euo2id":

                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

<a id="helper-ba1c72b51005fa6e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1462`.

**Result:** `new InjectionValue(bridge.FindFullQuantity())`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindFullQuantity`](EN-Runtime-Helpers-E#helper-ed35e022d34774c5): `bridge.FindFullQuantity()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "findfullquantity": return new InjectionValue(bridge.FindFullQuantity());
```

<a id="helper-b50592c00ec700c3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1384`.

**Result:** `new InjectionValue(bridge.GameServerAddress)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerAddress`](EN-Runtime-Helpers-0#helper-0b4808ae21b970c2): [`bridge.GameServerAddress`](EN-Runtime-Helpers-0#helper-0b4808ae21b970c2).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "gameserveripstring": return new InjectionValue(bridge.GameServerAddress);
```

<a id="helper-b1d6f5673537865d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1471`.

**Result:** `new InjectionValue(Array.Empty<InjectionValue>())`; `new InjectionValue(items.Select(serial => new InjectionValue(serial)).ToArray())`.

**Conditions:** `selection.Kind == InjectionValueKind.String`; `selection.Kind != InjectionValueKind.Integer && selection.Kind != InjectionValueKind.Decimal`; `container < 0 || container == 0 && !ground && !explicitZero`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](EN-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(text, out int literal)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(text)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEquipment`](EN-Runtime-Helpers-9#helper-9b12cbe8922ba590): `bridge.GetEquipment(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent`](EN-Runtime-Helpers-2#helper-27a18aa011b7f9f7): `bridge.GetContent(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](EN-Runtime-Helpers-8#helper-81fd871a61dae74c): [`bridge.Backpack`](EN-Runtime-Helpers-8#helper-81fd871a61dae74c).

Internal implementation code; this is not a standalone script.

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

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1962`.

**Result:** `new InjectionValue(bridge.GetWorldItems().Where(id => bridge.IsHouse(id) != 0).Select(id => new InjectionValue(id)).ToArray())`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](EN-Runtime-Helpers-2#helper-23d42981a758d0ff): `bridge.GetWorldItems()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse`](EN-Runtime-Helpers-8#helper-83a7a9a92f5dce8e): `bridge.IsHouse(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getmultis":

                    return new InjectionValue(bridge.GetWorldItems().Where(id => bridge.IsHouse(id) != 0).Select(id => new InjectionValue(id)).ToArray());
```

<a id="helper-bcd5ce84ba1f03d7"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1949`.

**Result:** `new InjectionValue(bridge.GetStaticArt(ResolveType(arguments[0]), Arg(1)).Select(value => new InjectionValue(value)).ToArray())`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticArt`](EN-Runtime-Helpers-9#helper-92a5b4644f4a3adb): `bridge.GetStaticArt(ResolveType(arguments[0]), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getstaticart":

                    return new InjectionValue(bridge.GetStaticArt(ResolveType(arguments[0]), Arg(1)).Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-b926ee20c50367db"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1641`.

**Result:** `new InjectionValue(bridge.GetY(Arg(0, bridge.Self)))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](EN-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "gety": return new InjectionValue(bridge.GetY(Arg(0, bridge.Self)));
```

<a id="helper-b811916c34614a7a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1998`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`](EN-Runtime-Helpers-D#helper-dd5498a9e1de6347): `QueueGumpControl("textentry", Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "gumpautotextentry": QueueGumpControl("textentry", Arg(0), Text(1)); return InjectionValue.Unit;
```

<a id="helper-bb547dc37a78e6a8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2128`.

**Result:** `new InjectionValue(selectedJournalEntry?.Serial ?? 0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "lineid": return new InjectionValue(selectedJournalEntry?.Serial ?? 0);
```

<a id="helper-b3399a6a704b1b77"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1738`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Salute`](EN-Runtime-Helpers-8#helper-8bbd2de8d27cc8d9): `bridge.Salute()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "salute": bridge.Salute(); return InjectionValue.Unit;
```

<a id="helper-b560dc2de798ee58"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1429`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](EN-Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 400)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](EN-Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "setwalkunmounttimer":

                    state.WalkUnmountTimer = ClampMoveTimer(Arg(0), 400);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<a id="helper-b581b36419b1652e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2046`.

**Result:** `InjectionValue.Unit`.

**Conditions:** `found != 0`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](EN-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(arguments[1]), -1, 0, -1, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](EN-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](EN-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(found)`.

Internal implementation code; this is not a standalone script.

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

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1736`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Say`](EN-Runtime-Helpers-F#helper-f3521d4999bb4b41): `bridge.Say(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "uosaycolor": bridge.Say(Text(0), Arg(1)); return InjectionValue.Unit;
```

<a id="helper-b7165142cbef3cf4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1999`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](EN-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "textentry", -1, Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "waittextentry": bridge.SetGumpValue(-1, "textentry", -1, Text(0)); return InjectionValue.Unit;
```

<a id="helper-ba6cdab40135092c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`

Checks the conditions below and returns the displayed result.

**Parameters:** `key`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2980`.

`List<string> LegacyList(string key)`

**Result:** `List<string>`.

**Result:** `list`.

**Calls:** `state.LegacyLists.TryGetValue`.

**Conditions:** `!state.LegacyLists.TryGetValue(key, out List<string> list)`.

Internal implementation code; this is not a standalone script.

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

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2992`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](EN-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](EN-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Internal implementation code; this is not a standalone script.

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

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2992`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](EN-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](EN-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Internal implementation code; this is not a standalone script.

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

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3021`.

**Conditions:** `arguments.Length >= 2`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](EN-Runtime-Helpers-6#helper-62800ff204dc86e1): `bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](EN-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](EN-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[1].ToString()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "automenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true);

                    break;
```

<a id="helper-b444e90bbe174b77"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3103`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EmoteAction`](EN-Runtime-Helpers-5#helper-51064afdc3c824fd): `bridge.EmoteAction(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](EN-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "emoteaction": bridge.EmoteAction(Text(0)); break;
```

<a id="helper-b8c13070340c2688"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3208`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step`](EN-Runtime-Helpers-C#helper-c70034395d6b6275): `bridge.Step(Arg(0) & 7, arguments.Length > 1 && Arg(1) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "specmove": bridge.Step(Arg(0) & 7, arguments.Length > 1 && Arg(1) != 0); break;
```

<a id="helper-b7ec0a930ff0afa7"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3210`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](EN-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](EN-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "waitgumpcheck":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1));

                    break;
```

<a id="helper-ba1d4031a6773bc6"></a>
## `InjectionScript.Runtime.InjectionApiUO.Flying`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3993`.

`public int Flying()`

**Result:** `int`.

**Calls:**

- [`bridge.Flying`](EN-Runtime-Helpers-E#helper-eb9172be848e2db4)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Flying() => bridge.Flying(bridge.Self);
```


<a id="helper-b164bb20724f34d7"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetHP`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3807`.

`public int GetHP()`

**Result:** `int`.

**Calls:**

- [`GetHP`](EN-Runtime-Helpers-5#helper-598b9c96f2cbf2d3) ([2](EN-Runtime-Helpers-9#helper-9edd066e9d76d807) · [3](EN-Runtime-Helpers-B#helper-b164bb20724f34d7))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetHP() => GetHP("self");
```


<a id="helper-bcc512da59f1e98f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetMaxHP`

Performs the displayed calls and state updates.

**Parameters:** `string id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3812`.

`public int GetMaxHP(string id)`

**Result:** `int`.

**Calls:**

- [`GetMaxHP`](EN-Runtime-Helpers-9#helper-9e920aba57bdf223) ([2](EN-Runtime-Helpers-B#helper-bcc512da59f1e98f) · [3](EN-Runtime-Helpers-E#helper-ebc128cac63c03e4))
- [`GetObject`](EN-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](EN-Runtime-Helpers-9#helper-93966f714d89546d))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetMaxHP(string id) => GetMaxHP(GetObject(id));
```


<a id="helper-b0effe3373382b8d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetName`

Performs the displayed calls and state updates.

**Parameters:** `string id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3827`.

`public string GetName(string id)`

**Result:** `string`.

**Calls:**

- [`GetName`](EN-Runtime-Helpers-9#helper-9170ed8d05c0fee2) ([2](EN-Runtime-Helpers-B#helper-b0effe3373382b8d) · [3](EN-Runtime-Helpers-C#helper-c7c70e739cf45b1d))
- [`GetObject`](EN-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](EN-Runtime-Helpers-9#helper-93966f714d89546d))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string GetName(string id) => GetName(GetObject(id));
```


<a id="helper-b2188aa159bbcf8f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetProfile`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue serial`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3633`.

`public string GetProfile(InjectionValue serial)`

**Result:** `string`.

**Calls:**

- [`bridge.GetProfile`](EN-Runtime-Helpers-5#helper-5990082e102ee666)
- [`GetObject`](EN-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](EN-Runtime-Helpers-9#helper-93966f714d89546d))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string GetProfile(InjectionValue serial) => bridge.GetProfile(GetObject(serial));
```


<a id="helper-b08929da7711b8ca"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetRun`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3992`.

`public int GetRun(InjectionValue id)`

**Result:** `int`.

**Calls:**

- [`bridge.GetRun`](EN-Runtime-Helpers-A#helper-a10a815b62b6f713)
- [`GetObject`](EN-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](EN-Runtime-Helpers-9#helper-93966f714d89546d))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetRun(InjectionValue id) => bridge.GetRun(GetObject(id));
```


<a id="helper-b775a713963ea1f5"></a>
## `InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`

Performs the displayed calls and state updates.

**Parameters:** `string pattern, int startTime, int endTime`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5632`.

`public int InJournalBetweenTimes(string pattern, int startTime, int endTime)`

**Result:** `int`.

**Calls:**

- [`InJournalBetweenTimesCore`](EN-Runtime-Helpers-B#helper-baa8378f0b60387c)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int InJournalBetweenTimes(string pattern, int startTime, int endTime)

            => InJournalBetweenTimesCore(pattern, startTime, endTime, -1, ignoreCase: false);
```


<a id="helper-baa8378f0b60387c"></a>
## `InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimesCore`

Performs the displayed calls and state updates.

**Parameters:** `string pattern, int startTime, int endTime, int limit, bool ignoreCase`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5638`.

`private int InJournalBetweenTimesCore(string pattern, int startTime, int endTime, int limit, bool ignoreCase)`

**Result:** `int`.

**Calls:**

- [`CurrentJournalTime`](EN-Runtime-Helpers-8#helper-8d396f97bf6e0f77)
- [`JournalTimestampToAge`](EN-Runtime-Helpers-E#helper-ef32ac7f2a10870a)
- [`bridge.InJournalBetweenTimesEx`](EN-Runtime-Helpers-1#helper-111895a252780729)
- [`SelectJournalSearchResult`](EN-Runtime-Helpers-3#helper-38b2c70842d3db41)

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `string pattern, int limit, bool ignoreCase`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5602`.

`private int InJournalCore(string pattern, int limit, bool ignoreCase)`

**Result:** `int`.

**Calls:**

- [`bridge.InJournalEx`](EN-Runtime-Helpers-8#helper-812e9f307547c72b)
- [`SelectJournalSearchResult`](EN-Runtime-Helpers-3#helper-38b2c70842d3db41)

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3412`.

`public string InfoGump()`

**Result:** `string`.

**Calls:**

- `bridge.GetGumpInspectorText`
- [`bridge.ShowGumpInspector`](EN-Runtime-Helpers-B#helper-b1c7dda230ac9f72)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string InfoGump()

        {

            string document = bridge.GetGumpInspectorText(-1);

            bridge.ShowGumpInspector(-1);

            return document;

        }
```


<a id="helper-bf13ca12b8aed727"></a>
## `InjectionScript.Runtime.InjectionApiUO.KeyPress`

Performs the displayed calls and state updates.

**Parameters:** `int key`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5528`.

`public void KeyPress(int key)`

**Result:** `void`.

**Calls:**

- [`KeyPress`](EN-Runtime-Helpers-4#helper-40017d6d528c3ba6) ([2](EN-Runtime-Helpers-B#helper-bf13ca12b8aed727) · [3](EN-Runtime-Helpers-E#helper-e08ad21e0d20a63d))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key) => KeyPress(key, 1);
```


<a id="helper-b2a0be5ea5699171"></a>
## `InjectionScript.Runtime.InjectionApiUO.LClick`

Performs the displayed calls and state updates.

**Parameters:** `int x, int y`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5491`.

`public void LClick(int x, int y)`

**Result:** `void`.

**Calls:**

- [`bridge.LClick`](EN-Runtime-Helpers-E#helper-ee3bc2e231659a50)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void LClick(int x, int y) => bridge.LClick(x, y);
```


<a id="helper-bf2a627e05e1d679"></a>
## `InjectionScript.Runtime.InjectionApiUO.LDblClick`

Performs the displayed calls and state updates.

**Parameters:** `int x, int y`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5493`.

`public void LDblClick(int x, int y)`

**Result:** `void`.

**Calls:**

- [`bridge.LDblClick`](EN-Runtime-Helpers-5#helper-5e8a900043d0a164)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void LDblClick(int x, int y) => bridge.LDblClick(x, y);
```


<a id="helper-b61438d97552e9e3"></a>
## `InjectionScript.Runtime.InjectionApiUO.LastStatusY`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4010`.

`public int LastStatusY()`

**Result:** `int`.

**Calls:**

- [`bridge.GetY`](EN-Runtime-Helpers-F#helper-fdb81d8563a74fac)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int LastStatusY() => bridge is IStatusSnapshotBridge snapshot ? snapshot.LastStatusY : bridge.GetY(bridge.LastStatus);
```


<a id="helper-b5e0620052939f11"></a>
## `InjectionScript.Runtime.InjectionApiUO.OpenIDE`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5568`.

`public void OpenIDE()`

**Result:** `void`.

**Calls:**

- [`bridge.OpenIDE`](EN-Runtime-Helpers-3#helper-36856a299c9b6306)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void OpenIDE() => bridge.OpenIDE(string.Empty);
```


<a id="helper-b7d1434bbe1d3ee1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ResolveType`

Performs the displayed calls and state updates.

**Parameters:** `string type`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4152`.

`private int ResolveType(string type)`

**Result:** `int`.

**Calls:**

- [`ResolveType`](EN-Runtime-Helpers-3#helper-315706dd791672f4) ([2](EN-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private int ResolveType(string type) => ResolveType(new InjectionValue(type));
```


<a id="helper-bdda263848663aa6"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetEvent`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue nameValue, InjectionValue stateValue, InjectionValue repeatValue, InjectionValue subNameValue`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6265`.

`public void SetEvent(InjectionValue nameValue, InjectionValue stateValue, InjectionValue repeatValue, InjectionValue subNameValue)`

**Result:** `void`.

**Conditions:**

- `string.IsNullOrEmpty(name)`
- `!enabled`
- `!IsSupportedLegacyEventName(name)`

**Calls:**

- [`NormalizeLegacyEventName`](EN-Runtime-Helpers-9#helper-9a7f589b32243acf)
- `nameValue.ToString`
- `string.IsNullOrEmpty`
- [`NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](EN-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- `legacyEvents.Remove`
- [`IsSupportedLegacyEventName`](EN-Runtime-Helpers-F#helper-faeff96fcf78e8f0)
- [`SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97)
- [`NormalizeLegacyEventHandler`](EN-Runtime-Helpers-3#helper-32a7e0e316faee7b)
- `subNameValue.ToString`
- [`CaptureLegacyEventSnapshot`](EN-Runtime-Helpers-D#helper-ddfeb819996655c4)

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `string msg`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5577`.

`public void SystemMessage(string msg)`

**Result:** `void`.

**Calls:**

- [`bridge.Print`](EN-Runtime-Helpers-4#helper-41a6467268a37a5e) ([2](EN-Runtime-Helpers-C#helper-c717484eee38f833))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SystemMessage(string msg) => bridge.Print(systemMessageColor, msg);
```


<a id="helper-b83d8e306a5bf074"></a>
## `InjectionScript.Runtime.InjectionApiUO.Target`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue targetKey, InjectionValue target`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4472`.

`public void Target(InjectionValue targetKey, InjectionValue target)`

**Result:** `void`.

**Conditions:**

- `selector.Equals("lasttile", StringComparison.OrdinalIgnoreCase)`
- `tile.Length >= 4`
- `TryGetObject(target, out int serial)`

**Calls:**

- [`NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](EN-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- `selector.Equals`
- [`bridge.LastTile`](EN-Runtime-Helpers-6#helper-6b1024548571bd2e)
- `Array.Empty<int>`
- [`bridge.Target`](EN-Runtime-Helpers-A#helper-a8684079cf6de9b7)
- [`SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97)
- [`TryGetObject`](EN-Runtime-Helpers-D#helper-d0dfc6c856a680b7) ([2](EN-Runtime-Helpers-F#helper-f5c47458d1e7c6ae))

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `string id1, string id2`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4391`.

`public void WaitTargetObject(string id1, string id2)`

**Result:** `void`.

**Calls:**

- [`WaitTargetObject`](EN-Runtime-Helpers-0#helper-07761552562c6d2e) ([2](EN-Runtime-Helpers-2#helper-2ffb92e92dd69aeb) · [3](EN-Runtime-Helpers-7#helper-781ec0078ea6e9dd) · [4](EN-Runtime-Helpers-B#helper-bc82b8d5576134d1))
- [`GetObject`](EN-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](EN-Runtime-Helpers-9#helper-93966f714d89546d))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(string id1, string id2) => WaitTargetObject(GetObject(id1), GetObject(id2));
```


<a id="helper-b15f43fecd5b6920"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetType`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue type, InjectionValue color`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4429`.

`public void WaitTargetType(InjectionValue type, InjectionValue color)`

**Result:** `void`.

**Calls:**

- [`WaitTargetType`](EN-Runtime-Helpers-0#helper-0ea55e88db2a87cd) ([2](EN-Runtime-Helpers-4#helper-4cb2d937f897bccb) · [3](EN-Runtime-Helpers-B#helper-b15f43fecd5b6920))
- [`ResolveType`](EN-Runtime-Helpers-3#helper-315706dd791672f4) ([2](EN-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1))
- [`NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](EN-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetType(InjectionValue type, InjectionValue color)

            => WaitTargetType(ResolveType(type), NumberConversions.ToInt(color));
```


<a id="helper-b0630efda832f0ad"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [ClearClassMask]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:35`.

`args`

**Result:** `args`.

**Result:** `new InjectionValue(ClearClassMask(null))`.

**Calls:** [`ClearClassMask`](EN-Runtime-Helpers-0#helper-05e4c63b67c51d20).

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ClearClassMask`](EN-Runtime-Helpers-0#helper-05e4c63b67c51d20): `ClearClassMask(null)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(ClearClassMask(null))
```

<a id="helper-b1b92b1fab6922d0"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [FindType]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:401`.

`values`

**Result:** `values`.

**Result:** `new InjectionValue(FindType(values[0], values[1], values[2], values[3], values[4]))`.

**Calls:** [`FindType`](EN-Runtime-Helpers-0#helper-0bcf4904598b7439) ([2](EN-Runtime-Helpers-2#helper-2ab81841a345092b) · [3](EN-Runtime-Helpers-3#helper-380ec0ced0eb342f) · [4](EN-Runtime-Helpers-4#helper-4c39f6d71e8788ef) · [5](EN-Runtime-Helpers-5#helper-5bf18893f49e3e3e) · [6](EN-Runtime-Helpers-7#helper-7de8216d2a645787) · [7](EN-Runtime-Helpers-8#helper-8060738c230a8785) · [8](EN-Runtime-Helpers-8#helper-8df9db3f1df05390)).

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](EN-Runtime-Helpers-5#helper-5bf18893f49e3e3e): `FindType(values[0], values[1], values[2], values[3], values[4])`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values =>

                new InjectionValue(FindType(values[0], values[1], values[2], values[3], values[4]))
```

<a id="helper-bb89b2640c01fb68"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFireResist]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1122`.

**Result:** `bridge.FireResistance`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](EN-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): [`bridge.FireResistance`](EN-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.FireResistance
```

<a id="helper-be8376b48fd93853"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPhysicalResist]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1042`.

**Result:** `bridge.Armor`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](EN-Runtime-Helpers-0#helper-0594a655f2413d4d): [`bridge.Armor`](EN-Runtime-Helpers-0#helper-0594a655f2413d4d).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

<a id="helper-ba55d768f289fa3b"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsAlive]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1138`.

`serial`

**Result:** `serial`.

**Result:** `serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0`.

**Calls:** [`bridge.Exists`](EN-Runtime-Helpers-5#helper-55a39ddd7420e4b6), `IsDeadState`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](EN-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](EN-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

<a id="helper-bb8ce0ee4e4aaca7"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:561`.

`values`

**Result:** `values`.

**Result:** `new InjectionValue(CompactMoveItem(values))`.

**Calls:** [`CompactMoveItem`](EN-Runtime-Helpers-5#helper-5dc3c3d9f535fb63).

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](EN-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<a id="helper-bb7dda23b47abaf0"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:954`.

`values`

**Result:** `values`.

**Result:** `new InjectionValue(CompactMoveXYZ(values))`.

**Calls:** [`CompactMoveXYZ`](EN-Runtime-Helpers-B#helper-b40f5eed552902c1).

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](EN-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a id="helper-bd5c7087ebd39f47"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [Snap]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:738`.

`values`

**Result:** `values`.

**Result:** `new InjectionValue(Snap(values[0].ToString(), NumberConversions.ToInt(values[1]), ToBoolean(values[2])))`.

**Calls:** [`Snap`](EN-Runtime-Helpers-7#helper-73e809a5f83cd494) ([2](EN-Runtime-Helpers-7#helper-7a14a2c9e3eca7f4) · [3](EN-Runtime-Helpers-D#helper-dc807891033dd955) · [4](EN-Runtime-Helpers-D#helper-df92ca5d6a13eed2)), `values[0].ToString`, [`NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](EN-Runtime-Helpers-9#helper-9b3e2faa64b683f5)), [`ToBoolean`](EN-Runtime-Helpers-D#helper-d641fd02d4c58eac).

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](EN-Runtime-Helpers-7#helper-7a14a2c9e3eca7f4): `Snap(values[0].ToString(), NumberConversions.ToInt(values[1]), ToBoolean(values[2]))`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](EN-Runtime-Helpers-6#helper-62aab63838058ca3): `values[0].ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](EN-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[2])`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(Snap(values[0].ToString(), NumberConversions.ToInt(values[1]), ToBoolean(values[2])))
```

<a id="helper-bcd8eec7928b096b"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1092`.

`value`

**Result:** `value`.

**Result:** `getter(GetObject(value))`.

**Calls:** `getter`, [`GetObject`](EN-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](EN-Runtime-Helpers-9#helper-93966f714d89546d)).

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-b3451cd307baea21"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1086`.

**Result:** `getter(bridge.Self)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-b2372a7e4d1be25e"></a>
## `InjectionScript.Runtime.Metadata.IntrinsicVariableExists`

Performs the displayed calls and state updates.

**Parameters:** `string name`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/Metadata.cs:24`.

`public bool IntrinsicVariableExists(string name)`

**Result:** `bool`.

**Calls:**

- `intrinsicVariables.ContainsKey`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public bool IntrinsicVariableExists(string name) => intrinsicVariables.ContainsKey(name);
```


<a id="helper-b3a51ac22c8b06b3"></a>
## `InjectionScript.Runtime.PortablePathSearch.ValidPoint`

Performs the displayed calls and state updates.

**Parameters:** `int x, int y, int z`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/PortablePathSearch.cs:18`.

`internal static bool ValidPoint(int x, int y, int z)`

**Result:** `bool`.

**Calls:**

—

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal static bool ValidPoint(int x, int y, int z)

            => x >= 0 && x <= ushort.MaxValue && y >= 0 && y <= ushort.MaxValue

                && z >= sbyte.MinValue && z <= sbyte.MaxValue;
```


<a id="helper-b9c7e63ea67407ee"></a>
## `InjectionScript.Runtime.State.SharedGlobalStore.WithLock`

Performs the displayed calls and state updates.

**Parameters:** `Func<T> action`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:132`.

`private T WithLock<T>(Func<T> action)`

**Result:** `T`.

**Conditions:**

- `!acquired`
- `acquired`

**Calls:**

- `mutex.WaitOne`
- `TimeSpan.FromSeconds`
- `action`
- `mutex.ReleaseMutex`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private T WithLock<T>(Func<T> action)

        {

            using var mutex = new Mutex(false, mutexName);

            bool acquired = false;

            try

            {

                try { acquired = mutex.WaitOne(TimeSpan.FromSeconds(10)); }

                catch (AbandonedMutexException) { acquired = true; }

                if (!acquired) throw new TimeoutException("The shared C# global store is busy.");

                return action();

            }

            finally { if (acquired) mutex.ReleaseMutex(); }

        }
```
