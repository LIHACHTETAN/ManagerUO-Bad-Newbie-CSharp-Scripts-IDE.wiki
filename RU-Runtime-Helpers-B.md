[Українська](Runtime-Helpers-B) · [Русский](RU-Runtime-Helpers-B) · [English](EN-Runtime-Helpers-B) · [Deutsch](DE-Runtime-Helpers-B) · [Français](FR-Runtime-Helpers-B) · [Italiano](IT-Runtime-Helpers-B) · [Español](ES-Runtime-Helpers-B) · [繁體中文](ZH-TW-Runtime-Helpers-B) · [日本語](JA-Runtime-Helpers-B) · [한국어](KO-Runtime-Helpers-B)

# Вспомогательные функции B

Внутренний код реализации, не самостоятельный скрипт.

<a id="helper-bd8a0688d674ff72"></a>
## `ClassicUO.CSharp.CSharpCallbacks.CommandWords`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string command`

**Источник:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:449`.

`private static string[] CommandWords(string command)`

**Результат:** `string[]`.

**Условия:**

- `quote != '\0'`
- `letter == quote`
- `letter is '\'' or '"'`
- `char.IsWhiteSpace(letter)`

**Вызовы:**

- `word.Append`
- `char.IsWhiteSpace`
- `words.Add`
- `word.ToString`
- `word.Clear`
- `words.ToArray`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string name`

**Источник:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:168`.

`public bool IsRunning(string name)`

**Результат:** `bool`.

**Вызовы:**

- `Verify`
- `active.Any`
- `call.Name.Equals`
- `(name ?? "").Trim`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `World world, uint serial`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:265`.

`public static void Attack(World world, uint serial)`

**Результат:** `void`.

**Условия:**

- `ScriptGameActionContext.For(world) == null && ProfileManager.CurrentProfile.EnabledCriminalActionQuery`
- `m != null && (world.Player.NotorietyFlag == NotorietyFlag.Innocent || world.Player.NotorietyFlag == NotorietyFlag.Ally) && m.NotorietyFlag == NotorietyFlag.Innocent && m != world.Player`
- `s`

**Вызовы:**

- `ScriptGameActionContext.For`
- `world.Mobiles.Get`
- `Socket.Send_AttackRequest`
- `UIManager.Add`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `PlayerMobile player`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:559`.

`public static void RequestPartyQuit(PlayerMobile player)`

**Результат:** `void`.

**Вызовы:**

- `Socket.Send_PartyRemoveRequest`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public static void RequestPartyQuit(PlayerMobile player)
        {
            Socket.Send_PartyRemoveRequest(player.Serial);
        }
```


<a id="helper-b12446f8fb4564b0"></a>
## `ClassicUO.Game.GameActions.RequestPartyRemoveMember`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `uint serial`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:554`.

`public static void RequestPartyRemoveMember(uint serial)`

**Результат:** `void`.

**Вызовы:**

- `Socket.Send_PartyRemoveRequest`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public static void RequestPartyRemoveMember(uint serial)
        {
            Socket.Send_PartyRemoveRequest(serial);
        }
```


<a id="helper-b9fcdf6fcf0df505"></a>
## `ClassicUO.Game.GameActions.UseSecondaryAbility`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `World world`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:957`.

`public static void UseSecondaryAbility(World world)`

**Результат:** `void`.

**Условия:**

- `world?.Player == null`
- `((byte) ability & 0x80) == 0`

**Вызовы:**

- `SendAbility`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int gumpId, int buttonId`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3246`.

`public int ActivateGumpButton(int gumpId, int buttonId)`

**Результат:** `int`.

**Вызовы:**

- `Invoke`
- `ActivateGumpButtonUnsafe`
- `ResolveGumpUnsafe`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int ActivateGumpButton(int gumpId, int buttonId)

            => Invoke(() => ActivateGumpButtonUnsafe(ResolveGumpUnsafe(gumpId), buttonId));
```


<a id="helper-b00305a3a7205adf"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateGumpButtonUnsafe`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Gump gump, int buttonId`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3252`.

`private static int ActivateGumpButtonUnsafe(Gump gump, int buttonId)`

**Результат:** `int`.

**Условия:**

- `gump == null`
- `gump is SessionServerGump logical`
- `field == null || logical.IsDisposed`
- `field.Action == ButtonAction.SwitchPage`

**Вызовы:**

- `logical.Fields.FirstOrDefault`
- `logical.ChangePage`
- `logical.OnButtonClick`
- `Descendants(gump).OfType<Button>()

                .FirstOrDefault`
- `Descendants(gump).OfType<Button>`
- `Descendants`
- `gump.ChangePage`
- `gump.OnButtonClick`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string name`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:725`.

`public void AddObject(string name)`

**Результат:** `void`.

**Условия:**

- `string.IsNullOrWhiteSpace(name) || _csharpState == null`
- `result is Entity entity`
- `result != null`

**Вызовы:**

- `string.IsNullOrWhiteSpace`
- `Error`
- `State.Objects.Remove`
- `SelectObject`
- `State.Objects.Set`
- `ReportStatus`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int page`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2022`.

`public string BookGetPageText(int page)`

**Результат:** `string`.

**Вызовы:**

- `Invoke`
- `GetOpenBook`
- `.YokoGetPageText`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string BookGetPageText(int page) => Invoke(() => GetOpenBook()?.YokoGetPageText(page) ?? string.Empty);
```


<a id="helper-bbd923faacaec229"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrintEx`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int id, int color, int font, string msg`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2073`.

`public void CharPrintEx(int id, int color, int font, string msg)`

**Результат:** `void`.

**Условия:**

- `target == null || target.IsDestroyed || string.IsNullOrEmpty(msg)`

**Вызовы:**

- `Invoke`
- `_world.Get`
- `string.IsNullOrEmpty`
- `ReportStatus`
- `Math.Clamp`
- `GameActions.Print`

Внутренний код реализации, не самостоятельный скрипт.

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
            ReportStatus($"UO.ClientPrintEx delivered over 0x{(uint)id:X8} with font {selectedFont}");
        });
```


<a id="helper-b5c773b691289aa8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Count`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int type, int color, int containerId`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2938`.

`public int Count(int type, int color, int containerId)`

**Результат:** `int`.

**Вызовы:**

- `FindType`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Count(int type, int color, int containerId)

        {

            FindType(type, color, containerId, State.FindDistance, true);

            return _findFullQuantity;

        }
```


<a id="helper-bb9b4edebd52ec71"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindTrade`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int index`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:252`.

`private ISessionTrade FindTrade(int index)`

**Результат:** `ISessionTrade`.

**Вызовы:**

- `_world.Trades.Snapshot().ElementAtOrDefault`
- `_world.Trades.Snapshot`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private ISessionTrade FindTrade(int index) => index < 0 ? null : _world.Trades.Snapshot().ElementAtOrDefault(index);
```


<a id="helper-b4d930f8bd468b22"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAbilityName`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int abilityId`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2446`.

`public string GetAbilityName(int abilityId)`

**Результат:** `string`.

**Вызовы:**

—

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetAbilityName(int abilityId) => abilityId >= 1 && abilityId <= AbilityData.Abilities.Length

            ? AbilityData.Abilities[abilityId - 1].Name

            : string.Empty;
```


<a id="helper-b37c85b903c71b6b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetCharactersForCurrentShard`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:494`.

`public string[] GetCharactersForCurrentShard()`

**Результат:** `string[]`.

**Условия:**

- `_world.SessionControl is { } session`
- `known.Length != 0`
- `loginScene?.Characters != null`
- `current.Length != 0`

**Вызовы:**

- `Invoke`
- `string.IsNullOrEmpty`
- `_world.ResolveProfileServerName`
- `LastCharacterManager.GetKnownCharacters`
- `.GetScene<LoginScene>`
- `loginScene.Characters

                    .Where(name => !string.IsNullOrWhiteSpace(name))

                    .ToArray`
- `loginScene.Characters

                    .Where`
- `string.IsNullOrWhiteSpace`
- `Array.Empty<string>`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int id`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2966`.

`public int GetDir(int id)`

**Результат:** `int`.

**Вызовы:**

- `Invoke`
- `_world.Get`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```


<a id="helper-b325a22fb70e6175"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpFullLines`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int index`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3068`.

`public string[] GetGumpFullLines(int index)`

**Результат:** `string[]`.

**Вызовы:**

- `Invoke`
- `ServerGumpsUnsafe().ElementAtOrDefault`
- `ServerGumpsUnsafe`
- `Array.Empty<string>`
- `Descendants(gump).Select(DescribeControl).ToArray`
- `Descendants(gump).Select`
- `Descendants`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string[] GetGumpFullLines(int index) => Invoke(() =>

        {

            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);

            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(DescribeControl).ToArray();

        });
```


<a id="helper-be77d177108fe6c2"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpTextLines`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int index`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3056`.

`public string[] GetGumpTextLines(int index)`

**Результат:** `string[]`.

**Вызовы:**

- `Invoke`
- `ServerGumpsUnsafe().ElementAtOrDefault`
- `ServerGumpsUnsafe`
- `Array.Empty<string>`
- `Descendants(gump).Select(GetControlText).Where(text => !string.IsNullOrWhiteSpace(text)).ToArray`
- `Descendants(gump).Select(GetControlText).Where`
- `Descendants(gump).Select`
- `Descendants`
- `string.IsNullOrWhiteSpace`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string[] GetGumpTextLines(int index) => Invoke(() =>

        {

            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);

            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(GetControlText).Where(text => !string.IsNullOrWhiteSpace(text)).ToArray();

        });
```


<a id="helper-b1dc7714eb69ca02"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuIdentity`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:682`.

`public string GetLastMenuIdentity()`

**Результат:** `string`.

**Условия:**

- `menu == null`

**Вызовы:**

- `Invoke`
- `_world.ServerMenus.Snapshot().LastOrDefault`
- `_world.ServerMenus.Snapshot`
- `string.Join`
- `menu.GetYokoItemsEx`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int id`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:241`.

`public int GetMaxMana(int id)`

**Результат:** `int`.

**Вызовы:**

- `Invoke`
- `_world.Get`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetMaxMana(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.ManaMax ?? 0);
```


<a id="helper-b43c0e81f545fcfc"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMultiAllParts`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int multiId`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2556`.

`public int[][] GetMultiAllParts(int multiId)`

**Результат:** `int[][]`.

**Условия:**

- `!_world.HouseManager.TryGetHouse(unchecked((uint)multiId), out House house)`

**Вызовы:**

- `Invoke`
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

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3894`.

`public string[] GetShopList()`

**Результат:** `string[]`.

**Вызовы:**

- `Invoke`
- `.GetItems`
- `UIManager.Gumps.OfType<ShopGump>().LastOrDefault`
- `UIManager.Gumps.OfType<ShopGump>`
- `.GetYokoShopItems`
- `Array.Empty<string>`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string[] GetShopList() => Invoke(() => _world.Shops.Last?.GetItems()

            ?? UIManager.Gumps.OfType<ShopGump>().LastOrDefault(g => g.World == _world && !g.IsDisposed && g.ShopState == null)?.GetYokoShopItems() ?? Array.Empty<string>());
```


<a id="helper-b47b0bdf8849fe10"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillLockState`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string name`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2328`.

`public int GetSkillLockState(string name)`

**Результат:** `int`.

**Вызовы:**

- `Invoke`
- `FindSkillUnsafe`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetSkillLockState(string name) => Invoke(() => FindSkillUnsafe(name) is Skill skill ? (int)skill.Lock : -1);
```


<a id="helper-bb0f8ec9e3c6066a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStamina`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int id`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:239`.

`public int GetStamina(int id)`

**Результат:** `int`.

**Вызовы:**

- `Invoke`
- `_world.Get`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetStamina(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Stamina ?? 0);
```


<a id="helper-bf63232c3c816c67"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Gold`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:163`.

`public int Gold`

**Результат:** `int`.

**Вызовы:**

- `Invoke`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Gold => Invoke(() => (int)(CurrentPlayer?.Gold ?? 0));
```


<a id="helper-be6aa4f1671a990d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IgnoreReset`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2945`.

`public void IgnoreReset()`

**Результат:** `void`.

**Вызовы:**

- `State.IgnoredSerials.Clear`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void IgnoreReset() => State.IgnoredSerials.Clear();
```


<a id="helper-bd3eee5b2b7c4963"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InJournalFiltered`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string pattern, int serial, int color, int startTime, int endTime, bool newestOnly, bool caseSensitive`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2118`.

`public int InJournalFiltered(string pattern, int serial, int color, int startTime, int endTime, bool newestOnly, bool caseSensitive)`

**Результат:** `int`.

**Условия:**

- `startTime > 0 || endTime > 0`

**Вызовы:**

- `now.AddMilliseconds`
- `Math.Max`
- `Math.Min`
- `FindJournal`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int index`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2197`.

`public int JournalMessageType(int index)`

**Результат:** `int`.

**Вызовы:**

- `GetJournalEntry`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int JournalMessageType(int index) => GetJournalEntry(index) is JournalEntry entry ? (int)entry.MessageType : 0;
```


<a id="helper-b344f7e45cbbfa56"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalName`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int index`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2194`.

`public string JournalName(int index)`

**Результат:** `string`.

**Вызовы:**

- `GetJournalEntry`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string JournalName(int index) => GetJournalEntry(index)?.Name ?? string.Empty;
```


<a id="helper-bb55b71da8d952dc"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindIdentity`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Entity gameObject, HashSet<ushort> wantedTypes, HashSet<ushort> wantedColors, IgnoreTypeFilter ignoredTypes`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4118`.

`private bool MatchesFindIdentity(Entity gameObject, HashSet<ushort> wantedTypes, HashSet<ushort> wantedColors, IgnoreTypeFilter ignoredTypes)`

**Результат:** `bool`.

**Вызовы:**

- `State.IgnoredSerials.Contains`
- `ignoredTypes.Matches`
- `wantedTypes.Contains`
- `wantedColors.Contains`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Item item`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4154`.

`private void RegisterFound(Item item)`

**Результат:** `void`.

**Вызовы:**

- `Math.Max`
- `RegisterFoundSerial`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1789`.

`public int RequestInteractiveHideTarget()`

**Результат:** `int`.

**Условия:**

- `selected is not Entity entity || entity.IsDestroyed`
- `entity.Serial == _world.Player?.Serial`

**Вызовы:**

- `Invoke`
- `_world.TargetManager.SetTargeting`
- `PrintInteractiveResult`
- `HideLocally`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string abilityNameOrId`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2425`.

`internal static int ResolveClassicUOAbilityId(string abilityNameOrId)`

**Результат:** `int`.

**Условия:**

- `int.TryParse(requested, NumberStyles.Integer, CultureInfo.InvariantCulture, out int numericId)`
- `normalized.Length == 0`
- `NormalizeAbilityName(AbilityData.Abilities[index].Name) == normalized

                    || NormalizeAbilityName(((Ability)(index + 1)).ToString()) == normalized`

**Вызовы:**

- `(abilityNameOrId ?? string.Empty).Trim`
- `int.TryParse`
- `NormalizeAbilityName`
- `((Ability)(index + 1)).ToString`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int gumpId = -1`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3283`.

`public int ShowGumpInspector(int gumpId = -1)`

**Результат:** `int`.

**Условия:**

- `!found && _interactiveCommands`

**Вызовы:**

- `Invoke`
- `TryBuildGumpInspectorUnsafe`
- `OpenInteractiveInfoGump`
- `Error`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1895`.

`public void ShowJournal()`

**Результат:** `void`.

**Вызовы:**

- `Invoke`
- `GameActions.OpenJournal`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void ShowJournal() => Invoke(() => GameActions.OpenJournal(_world));
```


<a id="helper-b85361e4a1cc0fe4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TileName`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `GameObject tile`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4220`.

`private static string TileName(GameObject tile)`

**Результат:** `string`.

**Условия:**

- `tile is Land land`

**Вызовы:**

—

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1616`.

`public void ToggleFly()`

**Результат:** `void`.

**Вызовы:**

- `Invoke`
- `NetClient.Socket.Send_ToggleGargoyleFlying`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void ToggleFly() => Invoke(() => NetClient.Socket.Send_ToggleGargoyleFlying());
```


<a id="helper-b3fbce0c537d7d22"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TryOpenDoorForStep`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int direction`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1584`.

`public int TryOpenDoorForStep(int direction)`

**Результат:** `int`.

**Условия:**

- `_world.Player == null || direction < 0 || direction > 7`

**Вызовы:**

- `Invoke`
- `_world.Player.TryOpenDoor`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:161`.

`public int Weight`

**Результат:** `int`.

**Вызовы:**

- `Invoke`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Weight => Invoke(() => CurrentPlayer?.Weight ?? 0);
```


<a id="helper-b14eb7df0de254df"></a>
## `ClassicUO.Game.Managers.ClientLanguageManager.TranslateUi`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string text`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClientLanguageManager.cs:123`.

`internal static string TranslateUi(string text)`

**Результат:** `string`.

**Условия:**

- `string.IsNullOrEmpty(text)`
- `translations.Count == 0`
- `translations.TryGetValue(text, out string translated)`
- `trimmed.Length == text.Length ||

                !translations.TryGetValue(trimmed, out translated)`

**Вызовы:**

- `string.IsNullOrEmpty`
- `translations.TryGetValue`
- `text.Trim`
- `text.IndexOf`
- `text.Substring`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int length`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/JournalManager.cs:42`.

`internal static void SetYokoHistoryLimit(int length)`

**Результат:** `void`.

**Вызовы:**

- `Math.Clamp`
- `Entries.RemoveFromFront`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string scriptKey`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:777`.

`internal void BeginScriptControlledDisconnect(string scriptKey)`

**Результат:** `void`.

**Условия:**

- `scriptKey != null && _running.TryGetValue(scriptKey, out YokoRunningScript script)`

**Вызовы:**

- `_running.TryGetValue`
- `script.BeginControlledDisconnect`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
internal void BeginScriptControlledDisconnect(string scriptKey)

        {

            if (scriptKey != null && _running.TryGetValue(scriptKey, out YokoRunningScript script))

                script.BeginControlledDisconnect();

        }
```


<a id="helper-b7c6bac0fd0e772e"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.FindProcedureByName`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string name`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3499`.

`internal YokoProcedureInfo FindProcedureByName(string name)`

**Результат:** `YokoProcedureInfo`.

**Условия:**

- `string.IsNullOrWhiteSpace(name)`
- `_proceduresByKey.TryGetValue(name, out YokoProcedureInfo qualified)`
- `!string.IsNullOrWhiteSpace(selectedPath)`
- `TryGetSelectedAutoloadActionProcedures(fullPath, out var freshDeclarations)`

**Вызовы:**

- `string.IsNullOrWhiteSpace`
- `RequestedAutoloadPath`
- `_proceduresByKey.TryGetValue`
- `_procedures.Where(p => p.Name.Equals(name, StringComparison.OrdinalIgnoreCase)).ToArray`
- `_procedures.Where`
- `p.Name.Equals`
- `Path.GetFullPath`
- `TryGetSelectedAutoloadActionProcedures`
- `freshDeclarations.Where(p =>

                        p.Name.Equals(name, StringComparison.OrdinalIgnoreCase)).ToArray`
- `freshDeclarations.Where`
- `IsSelectedAutoloadExplicitlyUnloaded`
- `matches.Any`
- `string.Equals`
- `matches.Where(p => !string.Equals(Path.GetFullPath(p.FilePath),

                            fullPath, StringComparison.OrdinalIgnoreCase)

                        && (!IsTopLevelAutoloadFile(p.FilePath)

                            || loadedFiles.Contains(Path.GetFullPath(p.FilePath)))).ToArray`
- `matches.Where`
- `IsTopLevelAutoloadFile`
- `loadedFiles.Contains`
- `matches.Where(p => string.Equals(

                    Path.GetFullPath(p.FilePath), fullPath, StringComparison.OrdinalIgnoreCase)).ToArray`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string filePath`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3554`.

`private bool IsTopLevelAutoloadFile(string filePath)`

**Результат:** `bool`.

**Вызовы:**

- `string.Equals`
- `Path.GetDirectoryName`
- `Path.GetFullPath`
- `Path.TrimEndingDirectorySeparator`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private bool IsTopLevelAutoloadFile(string filePath) => string.Equals(

            Path.GetDirectoryName(Path.GetFullPath(filePath)),

            Path.TrimEndingDirectorySeparator(Path.GetFullPath(AutoloadPath)),

            StringComparison.OrdinalIgnoreCase);
```


<a id="helper-ba5b7bfcb8eb48ba"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.SetScriptName`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int index, string value`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:2830`.

`internal void SetScriptName(int index, string value)`

**Результат:** `void`.

**Условия:**

- `script != null && !string.Equals(script.Name, nextName, StringComparison.Ordinal)`

**Вызовы:**

- `ElementAt`
- `RunningScripts`
- `string.Equals`
- `MarkRuntimeStateChanged`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `bool enabled`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:726`.

`internal void SetSpeechFilter(bool enabled)`

**Результат:** `void`.

**Вызовы:**

—

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
internal void SetSpeechFilter(bool enabled) => _speechFilterEnabled = enabled;
```


<a id="helper-b93a6abc5227fa4f"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.StartScript`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string scriptPath`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:2878`.

`internal int StartScript(string scriptPath)`

**Результат:** `int`.

**Условия:**

- `string.IsNullOrWhiteSpace(scriptPath)`
- `!File.Exists(fullPath)`
- `procedure == null || !RunProcedure(procedure, Array.Empty<string>())`

**Вызовы:**

- `string.IsNullOrWhiteSpace`
- `Path.IsPathRooted`
- `Path.GetFullPath`
- `Path.Combine`
- `File.Exists`
- `ReadScriptContent`
- `SelectFileEntryPoint`
- `DiscoverProcedures`
- `Path.GetFileName`
- `RunProcedure`
- `Array.Empty<string>`
- `GetScriptsCount`

Внутренний код реализации, не самостоятельный скрипт.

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
                YokoProcedureInfo procedure = SelectFileEntryPoint(procedures, fullPath);
                if (procedure == null || !RunProcedure(procedure, Array.Empty<string>(), request: launch)) return 0xFFFF;
                return GetScriptsCount();
            }
            catch { return 0xFFFF; }
            finally { EndLaunchRequest(launch); }
        }
```


<a id="helper-b2dd4f315fce00a9"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.TryGetSelectedAutoloadActionProcedures`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string path, out IReadOnlyList<YokoProcedureInfo> procedures`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoSelectedAutoloadActions.cs:69`.

`internal bool TryGetSelectedAutoloadActionProcedures(string path, out IReadOnlyList<YokoProcedureInfo> procedures)`

**Результат:** `bool`.

**Вызовы:**

- `string.Equals`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `World world, string filePath = null`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/YokoScriptEditorGump.cs:14`.

`internal static YokoTheiaIdeGump Open(World world, string filePath = null)`

**Результат:** `YokoTheiaIdeGump`.

**Вызовы:**

- `YokoTheiaIdeGump.Open`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
internal static YokoTheiaIdeGump Open(World world, string filePath = null) => YokoTheiaIdeGump.Open(world, filePath);
```


<a id="helper-be2e98974c040621"></a>
## `InjectionScript.Runtime.InjectionApiUO.AlwaysRun`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int enabled`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3891`.

`public void AlwaysRun(int enabled)`

**Результат:** `void`.

**Вызовы:**

- `bridge.AlwaysRun`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void AlwaysRun(int enabled) => bridge.AlwaysRun(enabled);
```


<a id="helper-be0df3cfc7b5aefb"></a>
## `InjectionScript.Runtime.InjectionApiUO.BuildPortablePath`

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `startX`, `startY`, `startZ`, `finishX`, `finishY`, `finishZ`, `map`, `accuracy`, `accuracyZ`, `optimized`, `run`, `maxSteps`, `maxDistance`, `avoidMobiles`, `avoidStatics`, `allowDoors`, `allowDiagonal`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2300`.

`private InjectionValue BuildPortablePath(int startX, int startY, int startZ, int finishX, int finishY, int finishZ,

            int map, int accuracy, int accuracyZ = 255, bool optimized = true, bool run = false,

            int maxSteps = 0, int maxDistance = 0, bool avoidMobiles = false, bool avoidStatics = false,

            bool allowDoors = false, bool allowDiagonal = true)`

**Результат:** `InjectionValue`.

**Результат:** `new InjectionValue(Array.Empty<InjectionValue>())`.

**Вызовы:** `PortablePathSearch.ValidPoint`, `Array.Empty<InjectionValue>`, `Math.Max`, `Math.Min`, `Math.Abs`, `bridge.GetMobiles()

                    .Where(id => id != bridge.Self)

                    .Select`, `bridge.GetMobiles()

                    .Where`, `bridge.GetMobiles`.

**Условия:** `!PortablePathSearch.ValidPoint(startX, startY, startZ)

                || !PortablePathSearch.ValidPoint(finishX, finishY, finishZ) || map < 0 || map > byte.MaxValue`; `map != bridge.WorldNumber`; `maxDistance > 0 && requestedDistance > maxDistance`; `state.BadLocations.Count != 0 || state.BadObjects.Count != 0`.

**Вызовы:**
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](RU-Runtime-Helpers-B#injectionscriptruntimeportablepathsearchvalidpoint): `PortablePathSearch.ValidPoint(startX, startY, startZ)`.
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](RU-Runtime-Helpers-B#injectionscriptruntimeportablepathsearchvalidpoint): `PortablePathSearch.ValidPoint(finishX, finishY, finishZ)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`](RU-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegetmobiles): `bridge.GetMobiles()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](RU-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetx): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](RU-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegety): `bridge.GetY(id)`.
- [`InjectionScript.Runtime.ScriptPathObstacles.Create`](RU-Runtime-Helpers-F#injectionscriptruntimescriptpathobstaclescreate): `ScriptPathObstacles.Create(state, bridge)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HasDoorAt`](RU-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgehasdoorat): `bridge.HasDoorAt(nextX, nextY, z, map)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](RU-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegetstatictiles): `bridge.GetStaticTiles(nextX, nextY, map)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckWorldStep`](RU-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgecheckworldstep): `bridge.CheckWorldStep(x, y, z, nextX, nextY, map)`.
- [`InjectionScript.Runtime.PortablePathSearch.Find`](RU-Runtime-Helpers-7#injectionscriptruntimeportablepathsearchfind): `PortablePathSearch.Find(startX, startY, startZ, finishX, finishY, finishZ, safeAccuracy, safeAccuracyZ, maxSteps, allowDiagonal && (optimized || run), CheckStep, () => bridge.Wait(0), slice => { if (bridge is IApiPathQueryScheduler scheduler) scheduler.ExecutePathQuerySlice(slice); else slice(); })`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](RU-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgewait): `bridge.Wait(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](RU-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeworldnumber): `bridge.WorldNumber`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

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

Полный код сохранён в файле источника; ниже приведены точные фрагменты.

<a id="helper-b956df90f4c1f5ef"></a>
## `InjectionScript.Runtime.InjectionApiUO.CallSub`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string subrutineName`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6034`.

`public void CallSub(string subrutineName)`

**Результат:** `void`.

**Вызовы:**

- `bridge.Exec`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void CallSub(string subrutineName) => bridge.Exec(subrutineName);
```


<a id="helper-b40f5eed552902c1"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `InjectionValue[] values`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2294`.

`private int CompactMoveXYZ(InjectionValue[] values)`

**Результат:** `int`.

**Условия:**

- `values == null || values.Length < 6 || values.Length > 10`

**Вызовы:**

- `Math.Max`
- `NumberConversions.ToInt`
- `ToBoolean`
- `MoveToCanonical`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6491`.

`private int ConvertContainer(string id)`

**Результат:** `int`.

**Условия:**

- `NumberConversions.TryStr2Int(id, out int numeric) && numeric == 0`
- `id.Equals("my", StringComparison.OrdinalIgnoreCase)`
- `id.Equals("ground", StringComparison.OrdinalIgnoreCase)`

**Вызовы:**

- `NumberConversions.TryStr2Int`
- `id.Equals`
- `GetObject`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string identifier, string value`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3372`.

`private static InjectionValue ConvertGumpValue(string identifier, string value)`

**Результат:** `InjectionValue`.

**Вызовы:**

- `(identifier ?? string.Empty).ToLowerInvariant`
- `NumberConversions.TryStr2Int`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5714`.

`public int Disarm()`

**Результат:** `int`.

**Вызовы:**

- `Unequip`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Disarm()

            => Unequip(weaponLayers, "Weapons disarmed.");
```


<a id="helper-b3be775c9379309e"></a>
## `InjectionScript.Runtime.InjectionApiUO.Dress`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string name`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5724`.

`public void Dress(string name)`

**Результат:** `void`.

**Вызовы:**

- `Equip`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void Dress(string name)

            => Equip(name, dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.");
```


<a id="helper-b2e2c2aba8883238"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1806`.

`new []`

**Результат:** `[]`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetText`](RU-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgebooksettext): `bridge.BookSetText(bookText)`.

Внутренний код реализации, не самостоятельный скрипт.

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

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1659`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Bow`](RU-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgebow): `bridge.Bow()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "bow": bridge.Bow(); return InjectionValue.Unit;
```

<a id="helper-b325dfd5b1521cd1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1570`.

**Результат:** `new InjectionValue(bridge.GetName(Arg(0, bridge.Self)))`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](RU-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgegetname): `bridge.GetName(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getname":

                case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

<a id="helper-b4d790a925d5619c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1913`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReplyServerPrompt`](RU-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgereplyserverprompt): `bridge.ReplyServerPrompt(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "consoleentryreply":

                case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

<a id="helper-b32bf6513d81c2d9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2016`.

**Результат:** `new InjectionValue(DecodeEasyUoId(Text(0)))`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.DecodeEasyUoId`](RU-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuodecodeeasyuoid): `DecodeEasyUoId(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "euo2id":

                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

<a id="helper-ba1c72b51005fa6e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1386`.

**Результат:** `new InjectionValue(bridge.FindFullQuantity())`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindFullQuantity`](RU-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgefindfullquantity): `bridge.FindFullQuantity()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "findfullquantity": return new InjectionValue(bridge.FindFullQuantity());
```

<a id="helper-b50592c00ec700c3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1308`.

**Результат:** `new InjectionValue(bridge.GameServerAddress)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerAddress`](RU-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegameserveraddress): `bridge.GameServerAddress`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "gameserveripstring": return new InjectionValue(bridge.GameServerAddress);
```

<a id="helper-b1d6f5673537865d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1395`.

**Результат:** `new InjectionValue(Array.Empty<InjectionValue>())`; `new InjectionValue(items.Select(serial => new InjectionValue(serial)).ToArray())`.

**Условия:** `selection.Kind == InjectionValueKind.String`; `selection.Kind != InjectionValueKind.Integer && selection.Kind != InjectionValueKind.Decimal`; `container < 0 || container == 0 && !ground && !explicitZero`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](RU-Runtime-Helpers-F#injectionscriptruntimenumberconversionstrystr2int): `NumberConversions.TryStr2Int(text, out int literal)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuogetobject): `GetObject(text)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEquipment`](RU-Runtime-Helpers-9#classicuogamemanagersclassicuoinjectionapibridgegetequipment): `bridge.GetEquipment(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent`](RU-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetcontent): `bridge.GetContent(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](RU-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgebackpack): `bridge.Backpack`.

Внутренний код реализации, не самостоятельный скрипт.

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

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1875`.

**Результат:** `new InjectionValue(bridge.GetWorldItems().Where(id => bridge.IsHouse(id) != 0).Select(id => new InjectionValue(id)).ToArray())`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](RU-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetworlditems): `bridge.GetWorldItems()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse`](RU-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgeishouse): `bridge.IsHouse(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getmultis":

                    return new InjectionValue(bridge.GetWorldItems().Where(id => bridge.IsHouse(id) != 0).Select(id => new InjectionValue(id)).ToArray());
```

<a id="helper-bcd5ce84ba1f03d7"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1862`.

**Результат:** `new InjectionValue(bridge.GetStaticArt(ResolveType(arguments[0]), Arg(1)).Select(value => new InjectionValue(value)).ToArray())`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticArt`](RU-Runtime-Helpers-9#classicuogamemanagersclassicuoinjectionapibridgegetstaticart): `bridge.GetStaticArt(ResolveType(arguments[0]), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getstaticart":

                    return new InjectionValue(bridge.GetStaticArt(ResolveType(arguments[0]), Arg(1)).Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-b926ee20c50367db"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1563`.

**Результат:** `new InjectionValue(bridge.GetY(Arg(0, bridge.Self)))`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](RU-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegety): `bridge.GetY(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "gety": return new InjectionValue(bridge.GetY(Arg(0, bridge.Self)));
```

<a id="helper-b811916c34614a7a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1911`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`](RU-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoqueuegumpcontrol): `QueueGumpControl("textentry", Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(1)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "gumpautotextentry": QueueGumpControl("textentry", Arg(0), Text(1)); return InjectionValue.Unit;
```

<a id="helper-bb547dc37a78e6a8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2039`.

**Результат:** `new InjectionValue(selectedJournalEntry?.Serial ?? 0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "lineid": return new InjectionValue(selectedJournalEntry?.Serial ?? 0);
```

<a id="helper-b3399a6a704b1b77"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1660`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Salute`](RU-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgesalute): `bridge.Salute()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "salute": bridge.Salute(); return InjectionValue.Unit;
```

<a id="helper-b560dc2de798ee58"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1353`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](RU-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoclampmovetimer): `ClampMoveTimer(Arg(0), 400)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](RU-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgesetmovementtimers): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "setwalkunmounttimer":

                    state.WalkUnmountTimer = ClampMoveTimer(Arg(0), 400);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<a id="helper-b581b36419b1652e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1959`.

**Результат:** `InjectionValue.Unit`.

**Условия:** `found != 0`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](RU-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgefindtype): `bridge.FindType(ResolveType(arguments[1]), -1, 0, -1, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[1])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](RU-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgewaittargetobject): `bridge.WaitTargetObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](RU-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeuseobject): `bridge.UseObject(found)`.

Внутренний код реализации, не самостоятельный скрипт.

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

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1658`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Say`](RU-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgesay): `bridge.Say(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "uosaycolor": bridge.Say(Text(0), Arg(1)); return InjectionValue.Unit;
```

<a id="helper-b7165142cbef3cf4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1912`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](RU-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgesetgumpvalue): `bridge.SetGumpValue(-1, "textentry", -1, Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "waittextentry": bridge.SetGumpValue(-1, "textentry", -1, Text(0)); return InjectionValue.Unit;
```

<a id="helper-ba6cdab40135092c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `key`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2832`.

`List<string> LegacyList(string key)`

**Результат:** `List<string>`.

**Результат:** `list`.

**Вызовы:** `state.LegacyLists.TryGetValue`.

**Условия:** `!state.LegacyLists.TryGetValue(key, out List<string> list)`.

Внутренний код реализации, не самостоятельный скрипт.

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

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2844`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](RU-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliaslegacylist): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `value.ToString()`.

Внутренний код реализации, не самостоятельный скрипт.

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

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2844`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](RU-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliaslegacylist): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `value.ToString()`.

Внутренний код реализации, не самостоятельный скрипт.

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

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2873`.

**Условия:** `arguments.Length >= 2`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](RU-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgeaddmenuhook): `bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `arguments[0].ToString()`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `arguments[1].ToString()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "automenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true);

                    break;
```

<a id="helper-b444e90bbe174b77"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2951`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EmoteAction`](RU-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeemoteaction): `bridge.EmoteAction(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](RU-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliastext): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "emoteaction": bridge.EmoteAction(Text(0)); break;
```

<a id="helper-b8c13070340c2688"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3056`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step`](RU-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgestep): `bridge.Step(Arg(0) & 7, arguments.Length > 1 && Arg(1) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(1)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "specmove": bridge.Step(Arg(0) & 7, arguments.Length > 1 && Arg(1) != 0); break;
```

<a id="helper-b7ec0a930ff0afa7"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3058`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](RU-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgesetgumpvalue): `bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](RU-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliastext): `Text(index + 1)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "waitgumpcheck":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1));

                    break;
```

<a id="helper-ba1d4031a6773bc6"></a>
## `InjectionScript.Runtime.InjectionApiUO.Flying`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3895`.

`public int Flying()`

**Результат:** `int`.

**Вызовы:**

- `bridge.Flying`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Flying() => bridge.Flying(bridge.Self);
```


<a id="helper-b164bb20724f34d7"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetHP`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3709`.

`public int GetHP()`

**Результат:** `int`.

**Вызовы:**

- `GetHP`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetHP() => GetHP("self");
```


<a id="helper-bcc512da59f1e98f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetMaxHP`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3714`.

`public int GetMaxHP(string id)`

**Результат:** `int`.

**Вызовы:**

- `GetMaxHP`
- `GetObject`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetMaxHP(string id) => GetMaxHP(GetObject(id));
```


<a id="helper-b0effe3373382b8d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetName`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3729`.

`public string GetName(string id)`

**Результат:** `string`.

**Вызовы:**

- `GetName`
- `GetObject`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetName(string id) => GetName(GetObject(id));
```


<a id="helper-b2188aa159bbcf8f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetProfile`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `InjectionValue serial`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3525`.

`public string GetProfile(InjectionValue serial)`

**Результат:** `string`.

**Вызовы:**

- `bridge.GetProfile`
- `GetObject`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetProfile(InjectionValue serial) => bridge.GetProfile(GetObject(serial));
```


<a id="helper-b08929da7711b8ca"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetRun`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `InjectionValue id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3894`.

`public int GetRun(InjectionValue id)`

**Результат:** `int`.

**Вызовы:**

- `bridge.GetRun`
- `GetObject`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetRun(InjectionValue id) => bridge.GetRun(GetObject(id));
```


<a id="helper-b775a713963ea1f5"></a>
## `InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string pattern, int startTime, int endTime`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5498`.

`public int InJournalBetweenTimes(string pattern, int startTime, int endTime)`

**Результат:** `int`.

**Вызовы:**

- `InJournalBetweenTimesCore`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int InJournalBetweenTimes(string pattern, int startTime, int endTime)

            => InJournalBetweenTimesCore(pattern, startTime, endTime, -1, ignoreCase: false);
```


<a id="helper-baa8378f0b60387c"></a>
## `InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimesCore`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string pattern, int startTime, int endTime, int limit, bool ignoreCase`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5504`.

`private int InJournalBetweenTimesCore(string pattern, int startTime, int endTime, int limit, bool ignoreCase)`

**Результат:** `int`.

**Вызовы:**

- `CurrentJournalTime`
- `JournalTimestampToAge`
- `bridge.InJournalBetweenTimesEx`
- `SelectJournalSearchResult`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string pattern, int limit, bool ignoreCase`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5468`.

`private int InJournalCore(string pattern, int limit, bool ignoreCase)`

**Результат:** `int`.

**Вызовы:**

- `bridge.InJournalEx`
- `SelectJournalSearchResult`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3317`.

`public string InfoGump()`

**Результат:** `string`.

**Вызовы:**

- `bridge.GetGumpInspectorText`
- `bridge.ShowGumpInspector`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int key`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5394`.

`public void KeyPress(int key)`

**Результат:** `void`.

**Вызовы:**

- `KeyPress`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key) => KeyPress(key, 1);
```


<a id="helper-b2a0be5ea5699171"></a>
## `InjectionScript.Runtime.InjectionApiUO.LClick`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int x, int y`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5357`.

`public void LClick(int x, int y)`

**Результат:** `void`.

**Вызовы:**

- `bridge.LClick`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void LClick(int x, int y) => bridge.LClick(x, y);
```


<a id="helper-bf2a627e05e1d679"></a>
## `InjectionScript.Runtime.InjectionApiUO.LDblClick`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int x, int y`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5359`.

`public void LDblClick(int x, int y)`

**Результат:** `void`.

**Вызовы:**

- `bridge.LDblClick`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void LDblClick(int x, int y) => bridge.LDblClick(x, y);
```


<a id="helper-b61438d97552e9e3"></a>
## `InjectionScript.Runtime.InjectionApiUO.LastStatusY`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3912`.

`public int LastStatusY()`

**Результат:** `int`.

**Вызовы:**

- `bridge.GetY`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int LastStatusY() => bridge is IStatusSnapshotBridge snapshot ? snapshot.LastStatusY : bridge.GetY(bridge.LastStatus);
```


<a id="helper-b5e0620052939f11"></a>
## `InjectionScript.Runtime.InjectionApiUO.OpenIDE`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5434`.

`public void OpenIDE()`

**Результат:** `void`.

**Вызовы:**

- `bridge.OpenIDE`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void OpenIDE() => bridge.OpenIDE(string.Empty);
```


<a id="helper-b8fb8f0fb20060e6"></a>
## `InjectionScript.Runtime.InjectionApiUO.PMove`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int targetX, int targetY`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3640`.

`public void PMove(int targetX, int targetY)`

**Результат:** `void`.

**Условия:**

- `MoveToCanonical(targetX, targetY, bridge.GetZ(bridge.Self), 0, false) == 0`

**Вызовы:**

- `MoveToCanonical`
- `bridge.GetZ`
- `SystemMessage`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void PMove(int targetX, int targetY)

        {

            if (MoveToCanonical(targetX, targetY, bridge.GetZ(bridge.Self), 0, false) == 0)

                SystemMessage("PMove stopped: destination is unreachable or exceeds UO.LimitMove().");

        }
```


<a id="helper-b7d1434bbe1d3ee1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ResolveType`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string type`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4054`.

`private int ResolveType(string type)`

**Результат:** `int`.

**Вызовы:**

- `ResolveType`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private int ResolveType(string type) => ResolveType(new InjectionValue(type));
```


<a id="helper-bdda263848663aa6"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetEvent`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `InjectionValue nameValue, InjectionValue stateValue, InjectionValue repeatValue, InjectionValue subNameValue`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6131`.

`public void SetEvent(InjectionValue nameValue, InjectionValue stateValue, InjectionValue repeatValue, InjectionValue subNameValue)`

**Результат:** `void`.

**Условия:**

- `string.IsNullOrEmpty(name)`
- `!enabled`
- `!IsSupportedLegacyEventName(name)`

**Вызовы:**

- `NormalizeLegacyEventName`
- `nameValue.ToString`
- `string.IsNullOrEmpty`
- `NumberConversions.ToInt`
- `legacyEvents.Remove`
- `IsSupportedLegacyEventName`
- `SystemMessage`
- `NormalizeLegacyEventHandler`
- `subNameValue.ToString`
- `CaptureLegacyEventSnapshot`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string msg`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5443`.

`public void SystemMessage(string msg)`

**Результат:** `void`.

**Вызовы:**

- `bridge.Print`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void SystemMessage(string msg) => bridge.Print(systemMessageColor, msg);
```


<a id="helper-b83d8e306a5bf074"></a>
## `InjectionScript.Runtime.InjectionApiUO.Target`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `InjectionValue targetKey, InjectionValue target`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4374`.

`public void Target(InjectionValue targetKey, InjectionValue target)`

**Результат:** `void`.

**Условия:**

- `selector.Equals("lasttile", StringComparison.OrdinalIgnoreCase)`
- `tile.Length >= 4`
- `TryGetObject(target, out int serial)`

**Вызовы:**

- `NumberConversions.ToInt`
- `selector.Equals`
- `bridge.LastTile`
- `Array.Empty<int>`
- `bridge.Target`
- `SystemMessage`
- `TryGetObject`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string id1, string id2`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4293`.

`public void WaitTargetObject(string id1, string id2)`

**Результат:** `void`.

**Вызовы:**

- `WaitTargetObject`
- `GetObject`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(string id1, string id2) => WaitTargetObject(GetObject(id1), GetObject(id2));
```


<a id="helper-b15f43fecd5b6920"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetType`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `InjectionValue type, InjectionValue color`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4331`.

`public void WaitTargetType(InjectionValue type, InjectionValue color)`

**Результат:** `void`.

**Вызовы:**

- `WaitTargetType`
- `ResolveType`
- `NumberConversions.ToInt`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetType(InjectionValue type, InjectionValue color)

            => WaitTargetType(ResolveType(type), NumberConversions.ToInt(color));
```


<a id="helper-b0630efda832f0ad"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [ClearClassMask]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:35`.

`args`

**Результат:** `args`.

**Результат:** `new InjectionValue(ClearClassMask(null))`.

**Вызовы:** `ClearClassMask`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ClearClassMask`](RU-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoclearclassmask): `ClearClassMask(null)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(ClearClassMask(null))
```

<a id="helper-b1b92b1fab6922d0"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [FindType]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:396`.

`values`

**Результат:** `values`.

**Результат:** `new InjectionValue(FindType(values[0], values[1], values[2], values[3], values[4]))`.

**Вызовы:** `FindType`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](RU-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuofindtype): `FindType(values[0], values[1], values[2], values[3], values[4])`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values =>

                new InjectionValue(FindType(values[0], values[1], values[2], values[3], values[4]))
```

<a id="helper-bb89b2640c01fb68"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFireResist]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1043`.

**Результат:** `bridge.FireResistance`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](RU-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgefireresistance): `bridge.FireResistance`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.FireResistance
```

<a id="helper-be8376b48fd93853"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPhysicalResist]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1042`.

**Результат:** `bridge.Armor`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](RU-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgearmor): `bridge.Armor`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

<a id="helper-ba55d768f289fa3b"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsAlive]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1059`.

`serial`

**Результат:** `serial`.

**Результат:** `serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0`.

**Вызовы:** `bridge.Exists`, `IsDeadState`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](RU-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeexists): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](RU-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoregistercharactergetteraliasesisdeadstate): `IsDeadState(serial)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

<a id="helper-bb8ce0ee4e4aaca7"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:556`.

`values`

**Результат:** `values`.

**Результат:** `new InjectionValue(CompactMoveItem(values))`.

**Вызовы:** `CompactMoveItem`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](RU-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuocompactmoveitem): `CompactMoveItem(values)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<a id="helper-bb7dda23b47abaf0"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:895`.

`values`

**Результат:** `values`.

**Результат:** `new InjectionValue(CompactMoveXYZ(values))`.

**Вызовы:** `CompactMoveXYZ`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](RU-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuocompactmovexyz): `CompactMoveXYZ(values)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a id="helper-bd5c7087ebd39f47"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [Snap]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:733`.

`values`

**Результат:** `values`.

**Результат:** `new InjectionValue(Snap(values[0].ToString(), NumberConversions.ToInt(values[1]), ToBoolean(values[2])))`.

**Вызовы:** `Snap`, `values[0].ToString`, `NumberConversions.ToInt`, `ToBoolean`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](RU-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuosnap-1): `Snap(values[0].ToString(), NumberConversions.ToInt(values[1]), ToBoolean(values[2]))`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `values[0].ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](RU-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuotoboolean): `ToBoolean(values[2])`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(Snap(values[0].ToString(), NumberConversions.ToInt(values[1]), ToBoolean(values[2])))
```

<a id="helper-bcd8eec7928b096b"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**Результат:** `value`.

**Результат:** `getter(GetObject(value))`.

**Вызовы:** `getter`, `GetObject`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(value)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-b3451cd307baea21"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Результат:** `getter(bridge.Self)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-b2372a7e4d1be25e"></a>
## `InjectionScript.Runtime.Metadata.IntrinsicVariableExists`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string name`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/Metadata.cs:24`.

`public bool IntrinsicVariableExists(string name)`

**Результат:** `bool`.

**Вызовы:**

- `intrinsicVariables.ContainsKey`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public bool IntrinsicVariableExists(string name) => intrinsicVariables.ContainsKey(name);
```


<a id="helper-b3a51ac22c8b06b3"></a>
## `InjectionScript.Runtime.PortablePathSearch.ValidPoint`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int x, int y, int z`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/PortablePathSearch.cs:21`.

`internal static bool ValidPoint(int x, int y, int z)`

**Результат:** `bool`.

**Вызовы:**

—

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
internal static bool ValidPoint(int x, int y, int z)

            => x >= 0 && x <= ushort.MaxValue && y >= 0 && y <= ushort.MaxValue

                && z >= sbyte.MinValue && z <= sbyte.MaxValue;
```


<a id="helper-b9c7e63ea67407ee"></a>
## `InjectionScript.Runtime.State.SharedGlobalStore.WithLock`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Func<T> action`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:132`.

`private T WithLock<T>(Func<T> action)`

**Результат:** `T`.

**Условия:**

- `!acquired`
- `acquired`

**Вызовы:**

- `mutex.WaitOne`
- `TimeSpan.FromSeconds`
- `action`
- `mutex.ReleaseMutex`

Внутренний код реализации, не самостоятельный скрипт.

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
