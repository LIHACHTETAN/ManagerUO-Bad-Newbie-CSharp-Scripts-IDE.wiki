[uk](Runtime-Helpers-5) · [ru](RU-Runtime-Helpers-5) · [en](EN-Runtime-Helpers-5) · [de](DE-Runtime-Helpers-5) · [fr](FR-Runtime-Helpers-5) · [it](IT-Runtime-Helpers-5) · [es](ES-Runtime-Helpers-5) · [zh-tw](ZH-TW-Runtime-Helpers-5) · [ja](JA-Runtime-Helpers-5) · [ko](KO-Runtime-Helpers-5)

# Допоміжні функції 5

Внутрішній код реалізації, не самостійний скрипт.

<a id="helper-540efac6c3d98a71"></a>
## `ClassicUO.CSharp.CSharpCallbacks.ReadMobiles`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:323`.

`private HashSet<int> ReadMobiles()`

**Результат:** `HashSet<int>`.

**Виклики:** `Convert.ToInt32`, `native`, `((System.Collections.IEnumerable?)native("GetMobiles", []) ?? Array.Empty<object>())
            .Cast<object?>().Select(Convert.ToInt32).Where(serial => serial != 0 && serial != self).ToHashSet`, `((System.Collections.IEnumerable?)native("GetMobiles", []) ?? Array.Empty<object>())
            .Cast<object?>().Select(Convert.ToInt32).Where`, `((System.Collections.IEnumerable?)native("GetMobiles", []) ?? Array.Empty<object>())
            .Cast<object?>().Select`, `((System.Collections.IEnumerable?)native("GetMobiles", []) ?? Array.Empty<object>())
            .Cast<object?>`, `Array.Empty<object>`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private HashSet<int> ReadMobiles()
    {
        int self = Convert.ToInt32(native("Self", []));
        return ((System.Collections.IEnumerable?)native("GetMobiles", []) ?? Array.Empty<object>())
            .Cast<object?>().Select(Convert.ToInt32).Where(serial => serial != 0 && serial != self).ToHashSet();
    }
```

<a id="helper-5679cb0a82d26ca2"></a>
## `ClassicUO.Game.GameActions.AcceptTrade`

Виконує показані виклики та оновлення стану.

**Параметри:** `serial`, `accepted`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:871`.

`public static void AcceptTrade(uint serial, bool accepted)`

**Результат:** `void`.

**Виклики:** `Socket.Send_TradeResponse`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public static void AcceptTrade(uint serial, bool accepted)
        {
            Socket.Send_TradeResponse(serial, 2, accepted);
        }
```

<a id="helper-5745986541241ad9"></a>
## `ClassicUO.Game.GameActions.DoubleClick`

Виконує показані виклики та оновлення стану.

**Параметри:** `world`, `serial`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:302`.

`public static void DoubleClick(World world, uint serial)`

**Результат:** `void`.

**Виклики:** `world.Items.Get`, `.TrackDoorForAutoClose`, `SerialHelper.IsMobile`, `RequestMobileStatus`, `Attack`, `Socket.Send_DoubleClick`, `SerialHelper.IsItem`, `world.Mobiles.Get`.

**Умови:** `clickedItem != null && clickedItem.ItemData.IsDoor`; `serial != world.Player && SerialHelper.IsMobile(serial) && world.Player.InWarMode`; `SerialHelper.IsItem(serial) || (SerialHelper.IsMobile(serial) && (world.Mobiles.Get(serial)?.IsHuman ?? false))`; `SerialHelper.IsMobile(serial)`.

**Виклики:**
- [`ClassicUO.Game.SerialHelper.IsMobile`](Runtime-Helpers-6#helper-63ed1fa127b36fd3): `SerialHelper.IsMobile(serial)`.
- [`ClassicUO.Game.GameActions.Attack`](Runtime-Helpers-B#helper-bae6455f81a15f1e): `Attack(world, serial)`.
- [`ClassicUO.Game.SerialHelper.IsItem`](Runtime-Helpers-E#helper-e74b2c6236acd8dc): `SerialHelper.IsItem(serial)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public static void DoubleClick(World world, uint serial)
        {
            Item clickedItem = world.Items.Get(serial);

            if (clickedItem != null && clickedItem.ItemData.IsDoor)
                world.Player?.TrackDoorForAutoClose(clickedItem);

            if (serial != world.Player && SerialHelper.IsMobile(serial) && world.Player.InWarMode)
            {
                RequestMobileStatus(world,serial);
                Attack(world, serial);
            }
            else
            {   
                Socket.Send_DoubleClick(serial);
            }

            if (SerialHelper.IsItem(serial) || (SerialHelper.IsMobile(serial) && (world.Mobiles.Get(serial)?.IsHuman ?? false)))
            {
                if (SerialHelper.IsMobile(serial))
                {
                    world.TargetManager.NewTargetSystemSerial = serial;
                }
                world.LastObject = serial;
            }
            else
            {
                world.LastObject = 0;
            }
        }
```

<a id="helper-55d79fed3ee50496"></a>
## `ClassicUO.Game.GameActions.EmoteAction`

Виконує показані виклики та оновлення стану.

**Параметри:** `action`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:905`.

`public static void EmoteAction(string action)`

**Результат:** `void`.

**Виклики:** `Socket.Send_EmoteAction`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public static void EmoteAction(string action)
        {
            Socket.Send_EmoteAction(action);
        }
```

<a id="helper-5c6fbbe504e8a953"></a>
## `ClassicUO.Game.GameActions.ReplyGump`

Виконує показані виклики та оновлення стану.

**Параметри:** `local`, `server`, `button`, `switches`, `entries`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:705`.

`public static void ReplyGump(uint local, uint server, int button, uint[] switches = null, Tuple<ushort, string>[] entries = null)`

**Результат:** `void`.

**Виклики:** `Socket.Send_GumpResponse`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public static void ReplyGump(uint local, uint server, int button, uint[] switches = null, Tuple<ushort, string>[] entries = null)
        {
            Socket.Send_GumpResponse(local,
                                     server,
                                     button,
                                     switches,
                                     entries);
        }
```

<a id="helper-5b3960c810517ffd"></a>
## `ClassicUO.Game.GameActions.SayParty`

Виконує показані виклики та оновлення стану.

**Параметри:** `message`, `serial`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:537`.

`public static void SayParty(string message, uint serial = 0)`

**Результат:** `void`.

**Виклики:** `Socket.Send_PartyMessage`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public static void SayParty(string message, uint serial = 0)
        {
            Socket.Send_PartyMessage(message, serial);
        }
```

<a id="helper-5b9f824779189978"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`

Виконує показані виклики та оновлення стану.

**Параметри:** `price`, `type`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1275`.

`public void AllPrice(int price, int type)`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _manager.VendorPricer.Configure(price, type))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _manager.VendorPricer.Configure(price, type))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void AllPrice(int price, int type)

            => Invoke(() => _manager.VendorPricer.Configure(price, type));
```

<a id="helper-518f157dcd908488"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Attack`

Виконує показані виклики та оновлення стану.

**Параметри:** `id`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:781`.

`public void Attack(int id)`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.Attack(_world, (uint)id))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.Attack(_world, (uint)id))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.GameActions.Attack`](Runtime-Helpers-B#helper-bae6455f81a15f1e): `GameActions.Attack(_world, (uint)id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Attack(int id) => Invoke(() => GameActions.Attack(_world, (uint)id));
```

<a id="helper-5f9c3819d88f5ee7"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`

Виконує показані виклики та оновлення стану.

**Параметри:** `enabled`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:624`.

`public void CircleTrans(int enabled)`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (ProfileManager.CurrentProfile == null) { Error("UO.CircleTrans: no active profile"); return; } ProfileManager.CurrentProfile.UseCircleOfTransparency = enabled != 0; ProfileManager.SaveCurrentProfile(); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (ProfileManager.CurrentProfile == null) { Error("UO.CircleTrans: no active profile"); return; } ProfileManager.CurrentProfile.UseCircleOfTransparency = enabled != 0; ProfileManager.SaveCurrentProfile(); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.CircleTrans: no active profile")`.
- [`ClassicUO.Configuration.ProfileManager.SaveCurrentProfile`](Runtime-Helpers-9#helper-9be8ea55ee371758): `ProfileManager.SaveCurrentProfile()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void CircleTrans(int enabled) => Invoke(() =>

        {

            if (ProfileManager.CurrentProfile == null)

            {

                Error("UO.CircleTrans: no active profile");

                return;

            }

            ProfileManager.CurrentProfile.UseCircleOfTransparency = enabled != 0;

            ProfileManager.SaveCurrentProfile();

        });
```

<a id="helper-51362c06d1211035"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearJournalIgnore`

Виконує показані виклики та оновлення стану.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1959`.

`public void ClearJournalIgnore()`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(JournalManager.ClearYokoIgnoredText)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(JournalManager.ClearYokoIgnoredText)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void ClearJournalIgnore() => Invoke(JournalManager.ClearYokoIgnoredText);
```

<a id="helper-54e26b70a29761a4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`

Виконує показані виклики та оновлення стану.

**Параметри:** `index`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2878`.

`public void CloseSimpleGump(int index)`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { Gump gump = ResolveGumpUnsafe(index); CloseGumpUnsafe(gump); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { Gump gump = ResolveGumpUnsafe(index); CloseGumpUnsafe(gump); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveGumpUnsafe`](Runtime-Helpers-6#helper-6be4382124394f57): `ResolveGumpUnsafe(index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseGumpUnsafe`](Runtime-Helpers-8#helper-8f8f96c321639b24): `CloseGumpUnsafe(gump)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void CloseSimpleGump(int index) => Invoke(() =>

        {

            Gump gump = ResolveGumpUnsafe(index);

            CloseGumpUnsafe(gump);

        });
```

<a id="helper-5a0da395fbb9a763"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Descendants`

Виконує показані виклики та оновлення стану.

**Параметри:** `parent`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3926`.

`private static IEnumerable<Control> Descendants(Control parent)`

**Результат:** `IEnumerable<Control>`.

**Виклики:** `Descendants`.

**Умови:** `child.IsDisposed`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Descendants`](Runtime-Helpers-5#helper-5a0da395fbb9a763): `Descendants(child)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private static IEnumerable<Control> Descendants(Control parent)

        {

            foreach (Control child in parent.Children)

            {

                if (child.IsDisposed) continue;

                yield return child;

                foreach (Control descendant in Descendants(child))

                {

                    yield return descendant;

                }

            }

        }
```

<a id="helper-51064afdc3c824fd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EmoteAction`

Виконує показані виклики та оновлення стану.

**Параметри:** `action`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1676`.

`public void EmoteAction(string action)`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.EmoteAction(action ?? string.Empty))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.EmoteAction(action ?? string.Empty))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.GameActions.EmoteAction`](Runtime-Helpers-5#helper-55d79fed3ee50496): `GameActions.EmoteAction(action ?? string.Empty)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void EmoteAction(string action) => Invoke(() => GameActions.EmoteAction(action ?? string.Empty));
```

<a id="helper-55a39ddd7420e4b6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`

Повертає значення виразу нижче.

**Параметри:** `id`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:329`.

`public int Exists(int id)`

**Результат:** `int`.

**Результат:** `Invoke(() => _world.Get((uint)id) != null ? 1 : 0)`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Get((uint)id) != null ? 1 : 0)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Get((uint)id) != null ? 1 : 0)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.World.Get`](Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get((uint)id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

<a id="helper-582252bb23cf93a0"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindList::MatchesPair`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `entity`, `priority`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2580`.

`bool MatchesPair(Entity entity, out int priority)`

**Результат:** `bool`.

**Результат:** `false`; `true`.

**Виклики:** `IsIgnored`.

**Умови:** `entity == null || entity.IsDestroyed || IsIgnored(entity)`; `typeOk && colorOk`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
bool MatchesPair(Entity entity, out int priority)

                {

                    priority = int.MaxValue;

                    if (entity == null || entity.IsDestroyed || IsIgnored(entity))

                        return false;

                    for (int index = 0; index < pairCount; index++)

                    {

                        int wantedType = index < requestedTypes.Length ? requestedTypes[index] : -1;

                        int wantedColor = index < requestedColors.Length ? requestedColors[index] : -1;

                        bool typeOk = wantedType < 0 || wantedType == 0xFFFF || entity.Graphic == (ushort)wantedType;

                        bool colorOk = wantedColor < 0 || wantedColor == 0xFFFF || entity.Hue == (ushort)wantedColor;

                        if (typeOk && colorOk)

                        {

                            priority = index;

                            return true;

                        }

                    }

                    return false;

                }
```

<a id="helper-5bafb347c49475d6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindNumberedTrade`

Повертає значення виразу нижче.

**Параметри:** `number`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:247`.

`private ISessionTrade FindNumberedTrade(int number)`

**Результат:** `ISessionTrade`.

**Результат:** `number > 0 ? FindTrade(number - 1) : null`.

**Виклики:** `FindTrade`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindTrade`](Runtime-Helpers-B#helper-bb9b4edebd52ec71): `FindTrade(number - 1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private ISessionTrade FindNumberedTrade(int number) => number > 0 ? FindTrade(number - 1) : null;
```

<a id="helper-5f7dd6e1f7fb49cb"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:161`.

`public int FireResistance`

**Результат:** `int`.

**Результат:** `Invoke(() => CurrentPlayer?.FireResistance ?? 0)`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer?.FireResistance ?? 0)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer?.FireResistance ?? 0)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int FireResistance => Invoke(() => CurrentPlayer?.FireResistance ?? 0);
```

<a id="helper-5e623a5fe213fe14"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FunRunning`

Повертає значення виразу нижче.

**Параметри:** `subrutineName`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2719`.

`public bool FunRunning(string subrutineName)`

**Результат:** `bool`.

**Результат:** `procedure != null && _manager.IsRunning(procedure.Key)`.

**Виклики:** `_manager.FindProcedureByName`, `_manager.IsRunning`.

**Виклики:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.FindProcedureByName`](Runtime-Helpers-B#helper-b7c6bac0fd0e772e): `_manager.FindProcedureByName(subrutineName)`.
- [`ClassicUO.Game.Managers.YokoInjectionManager.IsRunning`](Runtime-Helpers-4#helper-48ca1c395b352c73): `_manager.IsRunning(procedure.Key)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public bool FunRunning(string subrutineName)

        {

            YokoProcedureInfo procedure = _manager.FindProcedureByName(subrutineName);

            return procedure != null && _manager.IsRunning(procedure.Key);

        }
```

<a id="helper-5f723db2a74adbab"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetActiveAbility`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2126`.

`public string GetActiveAbility()`

**Результат:** `string`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Player == null) return "0"; Ability ability = ((byte)_world.Player.PrimaryAbility & 0x80) != 0 ? _world.Player.PrimaryAbility : ((byte)_world.Player.SecondaryAbility & 0x80) != 0 ? _world.Player.SecondaryAbility : Ability.Invalid; int index = ((byte)ability & 0x7F) - 1; return index >= 0 && index < AbilityData.Abilities.Length ? AbilityData.Abilities[index].Name : "0"; })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Player == null) return "0"; Ability ability = ((byte)_world.Player.PrimaryAbility & 0x80) != 0 ? _world.Player.PrimaryAbility : ((byte)_world.Player.SecondaryAbility & 0x80) != 0 ? _world.Player.SecondaryAbility : Ability.Invalid; int index = ((byte)ability & 0x7F) - 1; return index >= 0 && index < AbilityData.Abilities.Length ? AbilityData.Abilities[index].Name : "0"; })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetActiveAbility() => Invoke(() =>

        {

            if (_world.Player == null) return "0";

            Ability ability = ((byte)_world.Player.PrimaryAbility & 0x80) != 0

                ? _world.Player.PrimaryAbility

                : ((byte)_world.Player.SecondaryAbility & 0x80) != 0 ? _world.Player.SecondaryAbility : Ability.Invalid;

            int index = ((byte)ability & 0x7F) - 1;

            return index >= 0 && index < AbilityData.Abilities.Length ? AbilityData.Abilities[index].Name : "0";

        });
```

<a id="helper-5aa8284336e1c877"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContextMenu`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:701`.

`public string[] GetContextMenu()`

**Результат:** `string[]`.

**Результат:** `Invoke(() => _world.ServerMenus.Context?.GetYokoItems() ?? Array.Empty<string>())`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.ServerMenus.Context?.GetYokoItems() ?? Array.Empty<string>())`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.ServerMenus.Context?.GetYokoItems() ?? Array.Empty<string>())`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string[] GetContextMenu() => Invoke(() => _world.ServerMenus.Context?.GetYokoItems() ?? Array.Empty<string>());
```

<a id="helper-5b5b73bb7c444dbf"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2268`.

`public int[] GetFoundItems()`

**Результат:** `int[]`.

**Результат:** `_foundItems.ToArray()`.

**Виклики:** `_foundItems.ToArray`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int[] GetFoundItems() => _foundItems.ToArray();
```

<a id="helper-5cb77a1da579a5be"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetObjectInfoText`

Повертає значення виразу нижче.

**Параметри:** `id`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:999`.

`public string GetObjectInfoText(int id)`

**Результат:** `string`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { uint serial = unchecked((uint)id); if (_world.Get(serial) is not Entity entity || entity.IsDestroyed) return $"UO.Info: object is unavailable: 0x{serial:X8}"; string result = FormatObjectInfo(entity); OpenInteractiveInfoGump("C# Object Information", result); return result; })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { uint serial = unchecked((uint)id); if (_world.Get(serial) is not Entity entity || entity.IsDestroyed) return $"UO.Info: object is unavailable: 0x{serial:X8}"; string result = FormatObjectInfo(entity); OpenInteractiveInfoGump("C# Object Information", result); return result; })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.World.Get`](Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FormatObjectInfo`](Runtime-Helpers-4#helper-497af8d342ce4659): `FormatObjectInfo(entity)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenInteractiveInfoGump`](Runtime-Helpers-2#helper-263734bf178089ea): `OpenInteractiveInfoGump("C# Object Information", result)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetObjectInfoText(int id) => Invoke(() =>

        {

            uint serial = unchecked((uint)id);

            if (_world.Get(serial) is not Entity entity || entity.IsDestroyed)

                return $"UO.Info: object is unavailable: 0x{serial:X8}";



            string result = FormatObjectInfo(entity);

            OpenInteractiveInfoGump("C# Object Information", result);

            return result;

        });
```

<a id="helper-5990082e102ee666"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetProfile`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `serial`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:704`.

`public string GetProfile(int serial)`

**Результат:** `string`.

**Результат:** `text`; `string.Empty`.

**Виклики:** `Invoke`, `DateTime.UtcNow.AddSeconds`, `Wait`, `Error`.

**Умови:** `text != null`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.RequestProfile((uint)serial))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.RequestProfile((uint)serial))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.GameActions.RequestProfile`](Runtime-Helpers-D#helper-d38a929564a1192d): `GameActions.RequestProfile((uint)serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.CharacterPanels.Profile((uint)serial)?.CurrentText)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.CharacterPanels.Profile((uint)serial)?.CurrentText)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](Runtime-Helpers-1#helper-1cb3a0d87fe32793): `Wait(25)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](Runtime-Helpers-7#helper-7643275ba2824145): `Error($"UO.GetProfile: no profile response for 0x{serial:X8}")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetProfile(int serial)

        {

            Invoke(() => GameActions.RequestProfile((uint)serial));

            DateTime deadline = DateTime.UtcNow.AddSeconds(3);

            while (DateTime.UtcNow < deadline)

            {

                string text = Invoke(() => _world.CharacterPanels.Profile((uint)serial)?.CurrentText);

                if (text != null)

                    return text;

                Wait(25);

            }

            Error($"UO.GetProfile: no profile response for 0x{serial:X8}");

            return string.Empty;

        }
```

<a id="helper-5126554ba770d524"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Ignore`

Виконує показані виклики та оновлення стану.

**Параметри:** `id`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2704`.

`public void Ignore(int id)`

**Результат:** `void`.

**Виклики:** `State.IgnoredSerials.Add`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Ignore(int id) => State.IgnoredSerials.Add(id);
```

<a id="helper-5a85861b5f11b03a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsGroundFindContainer`

Повертає значення виразу нижче.

**Параметри:** `containerId`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3762`.

`private static bool IsGroundFindContainer(int containerId)`

**Результат:** `bool`.

**Результат:** `containerId == 1`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private static bool IsGroundFindContainer(int containerId) => containerId == 1;
```

<a id="helper-51970045b9265b56"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMineTile`

Повертає значення виразу нижче.

**Параметри:** `x`, `y`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:663`.

`public int IsMineTile(int x, int y)`

**Результат:** `int`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => AnyTileAt(x, y, tile => tile is Static or Multi && (StaticFilters.IsRock(tile.Graphic) || TileName(tile).IndexOf("cave", StringComparison.OrdinalIgnoreCase) >= 0 || TileName(tile).IndexOf("mountain", StringComparison.OrdinalIgnoreCase) >= 0 || TileName(tile).IndexOf("rock", StringComparison.OrdinalIgnoreCase) >= 0)) ? 1 : 0)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => AnyTileAt(x, y, tile => tile is Static or Multi && (StaticFilters.IsRock(tile.Graphic) || TileName(tile).IndexOf("cave", StringComparison.OrdinalIgnoreCase) >= 0 || TileName(tile).IndexOf("mountain", StringComparison.OrdinalIgnoreCase) >= 0 || TileName(tile).IndexOf("rock", StringComparison.OrdinalIgnoreCase) >= 0)) ? 1 : 0)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AnyTileAt`](Runtime-Helpers-4#helper-42378e27d1bdc949): `AnyTileAt(x, y, tile => tile is Static or Multi && (StaticFilters.IsRock(tile.Graphic) || TileName(tile).IndexOf("cave", StringComparison.OrdinalIgnoreCase) >= 0 || TileName(tile).IndexOf("mountain", StringComparison.OrdinalIgnoreCase) >= 0 || TileName(tile).IndexOf("rock", StringComparison.OrdinalIgnoreCase) >= 0))`.
- [`ClassicUO.Game.Data.StaticFilters.IsRock`](Runtime-Helpers-D#helper-dd5483631a788ad7): `StaticFilters.IsRock(tile.Graphic)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TileName`](Runtime-Helpers-B#helper-b85361e4a1cc0fe4): `TileName(tile)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int IsMineTile(int x, int y) => Invoke(() => AnyTileAt(x, y, tile =>

            tile is Static or Multi && (StaticFilters.IsRock(tile.Graphic)

                || TileName(tile).IndexOf("cave", StringComparison.OrdinalIgnoreCase) >= 0

                || TileName(tile).IndexOf("mountain", StringComparison.OrdinalIgnoreCase) >= 0

                || TileName(tile).IndexOf("rock", StringComparison.OrdinalIgnoreCase) >= 0)) ? 1 : 0);
```

<a id="helper-52d28ee1e9bb909e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalTextType`

Повертає значення виразу нижче.

**Параметри:** `index`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1975`.

`public int JournalTextType(int index)`

**Результат:** `int`.

**Результат:** `GetJournalEntry(index) is JournalEntry entry ? (int)entry.TextType : 0`.

**Виклики:** `GetJournalEntry`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalEntry`](Runtime-Helpers-0#helper-069b2f817f2b56ea): `GetJournalEntry(index)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int JournalTextType(int index) => GetJournalEntry(index) is JournalEntry entry ? (int)entry.TextType : 0;
```

<a id="helper-5dfb6d70b2500a05"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalTimestamp`

Повертає значення виразу нижче.

**Параметри:** `index`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1971`.

`public double JournalTimestamp(int index)`

**Результат:** `double`.

**Результат:** `GetJournalEntry(index) is JournalEntry entry ? entry.Time.ToOADate() : 0d`.

**Виклики:** `GetJournalEntry`, `entry.Time.ToOADate`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalEntry`](Runtime-Helpers-0#helper-069b2f817f2b56ea): `GetJournalEntry(index)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public double JournalTimestamp(int index) => GetJournalEntry(index) is JournalEntry entry ? entry.Time.ToOADate() : 0d;
```

<a id="helper-5e8a900043d0a164"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LDblClick`

Виконує показані виклики та оновлення стану.

**Параметри:** `x`, `y`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1369`.

`public void LDblClick(int x, int y)`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { WarpMouse(x, y); MouseButton(0x0002, 0x0004); MouseButton(0x0002, 0x0004); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { WarpMouse(x, y); MouseButton(0x0002, 0x0004); MouseButton(0x0002, 0x0004); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarpMouse`](Runtime-Helpers-0#helper-0e0bf4a306794619): `WarpMouse(x, y)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MouseButton`](Runtime-Helpers-1#helper-1914c007988b35a2): `MouseButton(0x0002, 0x0004)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void LDblClick(int x, int y) => Invoke(() =>

        {

            WarpMouse(x, y);

            MouseButton(0x0002, 0x0004);

            MouseButton(0x0002, 0x0004);

        });
```

<a id="helper-51dabedd8620f36b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastAttack`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:147`.

`public int LastAttack`

**Результат:** `int`.

**Результат:** `Invoke(() => (int)_world.TargetManager.LastAttack)`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (int)_world.TargetManager.LastAttack)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (int)_world.TargetManager.LastAttack)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int LastAttack => Invoke(() => (int)_world.TargetManager.LastAttack);
```

<a id="helper-5cac47b67425f76b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuHookPresent`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:685`.

`public int MenuHookPresent()`

**Результат:** `int`.

**Результат:** `_manager.HasMenuHooks ? 1 : 0`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int MenuHookPresent() => _manager.HasMenuHooks ? 1 : 0;
```

<a id="helper-51e2f2df2f86bdb0"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Move`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3281`.

`public int Move()`

**Результат:** `int`.

**Результат:** `IsMoving()`.

**Виклики:** `IsMoving`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMoving`](Runtime-Helpers-F#helper-f441b7694ce5c2a7): `IsMoving()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Move() => IsMoving();
```

<a id="helper-567c42d9e71b0547"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyRemove`

Виконує показані виклики та оновлення стану.

**Параметри:** `serial`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1540`.

`public void PartyRemove(int serial)`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.RequestPartyRemoveMember((uint)serial))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.RequestPartyRemoveMember((uint)serial))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.GameActions.RequestPartyRemoveMember`](Runtime-Helpers-B#helper-b12446f8fb4564b0): `GameActions.RequestPartyRemoveMember((uint)serial)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void PartyRemove(int serial) => Invoke(() => GameActions.RequestPartyRemoveMember((uint)serial));
```

<a id="helper-5b4dd54cb4f3c7c1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartySay`

Виконує показані виклики та оновлення стану.

**Параметри:** `message`, `serial`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1534`.

`public void PartySay(string message, int serial)`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.SayParty(message ?? string.Empty, (uint)serial))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.SayParty(message ?? string.Empty, (uint)serial))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.GameActions.SayParty`](Runtime-Helpers-5#helper-5b3960c810517ffd): `GameActions.SayParty(message ?? string.Empty, (uint)serial)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void PartySay(string message, int serial) => Invoke(() => GameActions.SayParty(message ?? string.Empty, (uint)serial));
```

<a id="helper-5a0d392521ac4227"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequireGameInput`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3994`.

`private static GameController RequireGameInput()`

**Результат:** `GameController`.

**Результат:** `game`.

**Виклики:** `RequireGameView`, `SDL3.SDL.SDL_GetWindowFlags`.

**Умови:** `(SDL3.SDL.SDL_GetWindowFlags(game.Window.Handle) & SDL3.SDL.SDL_WindowFlags.SDL_WINDOW_INPUT_FOCUS) == 0`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequireGameView`](Runtime-Helpers-3#helper-33453f381be53e7c): `RequireGameView("Keyboard/mouse input")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private static GameController RequireGameInput()

        {

            var game = RequireGameView("Keyboard/mouse input");

            if ((SDL3.SDL.SDL_GetWindowFlags(game.Window.Handle) & SDL3.SDL.SDL_WindowFlags.SDL_WINDOW_INPUT_FOCUS) == 0)

                throw new InvalidOperationException("Keyboard/mouse input requires the graphical ClassicUO window to have focus.");

            return game;

        }
```

<a id="helper-5a556197256f5342"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveConfig`

Виконує показані виклики та оновлення стану.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3670`.

`public void SaveConfig()`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(ProfileManager.SaveCurrentProfile)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(ProfileManager.SaveCurrentProfile)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SaveConfig() => Invoke(ProfileManager.SaveCurrentProfile);
```

<a id="helper-52a91cc86def7a37"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetEasyUO`

Виконує показані виклики та оновлення стану.

**Параметри:** `number`, `value`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3116`.

`public void SetEasyUO(int number, string value)`

**Результат:** `void`.

**Виклики:** `OperatingSystem.IsWindows`, `Error`, `Registry.CurrentUser.CreateSubKey`, `key.SetValue`, `number.ToString`.

**Умови:** `!OperatingSystem.IsWindows()`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.SetEasyUO is available only on Windows")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetEasyUO(int number, string value)

        {

            if (!OperatingSystem.IsWindows())

            {

                Error("UO.SetEasyUO is available only on Windows");

                return;

            }

            using RegistryKey key = Registry.CurrentUser.CreateSubKey(@"Software\EasyUO", true);

            key.SetValue(number.ToString(CultureInfo.InvariantCulture), value ?? string.Empty, RegistryValueKind.String);

        }
```

<a id="helper-58d3c68d5de2b9af"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`

Виконує показані виклики та оновлення стану.

**Параметри:** `index`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1976`.

`public void SetJournalLine(int index)`

**Результат:** `void`.

**Виклики:** `Math.Max`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetJournalLine(int index) => _journalLine = Math.Max(0, index);
```

<a id="helper-5ff537eb0063d9d2"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`

Виконує показані виклики та оновлення стану.

**Параметри:** `runMount`, `runUnmount`, `walkMount`, `walkUnmount`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:205`.

`public void SetMovementTimers(int runMount, int runUnmount, int walkMount, int walkUnmount)`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => MovementSpeed.ConfigureYokoMovementTimers(runMount, runUnmount, walkMount, walkUnmount))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => MovementSpeed.ConfigureYokoMovementTimers(runMount, runUnmount, walkMount, walkUnmount))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Data.MovementSpeed.ConfigureYokoMovementTimers`](Runtime-Helpers-1#helper-1c1bad9e4453edef): `MovementSpeed.ConfigureYokoMovementTimers(runMount, runUnmount, walkMount, walkUnmount)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetMovementTimers(int runMount, int runUnmount, int walkMount, int walkUnmount) => Invoke(() =>

            MovementSpeed.ConfigureYokoMovementTimers(runMount, runUnmount, walkMount, walkUnmount));
```

<a id="helper-5ddb2300bf4f8b93"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReconnectSelection`

Виконує показані виклики та оновлення стану.

**Параметри:** `shardName`, `characterName`, `useAtEveryConnect`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:467`.

`public void SetReconnectSelection(string shardName, string characterName, int useAtEveryConnect)`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.SessionControl is { } session) { session.SetReconnectSelection(shardName, characterName, useAtEveryConnect != 0); return; } if (!string.IsNullOrWhiteSpace(shardName)) { Settings.GlobalSettings.LastServerName = shardName.Trim(); Settings.GlobalSettings.Save(); } if (!string.IsNullOrWhiteSpace(characterName)) { LastCharacterManager.OverrideLastCharacter( characterName.Trim(), useAtEveryConnect == 0 ); } })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.SessionControl is { } session) { session.SetReconnectSelection(shardName, characterName, useAtEveryConnect != 0); return; } if (!string.IsNullOrWhiteSpace(shardName)) { Settings.GlobalSettings.LastServerName = shardName.Trim(); Settings.GlobalSettings.Save(); } if (!string.IsNullOrWhiteSpace(characterName)) { LastCharacterManager.OverrideLastCharacter( characterName.Trim(), useAtEveryConnect == 0 ); } })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.LastCharacterManager.OverrideLastCharacter`](Runtime-Helpers-7#helper-7f3960604d6a8f53): `LastCharacterManager.OverrideLastCharacter( characterName.Trim(), useAtEveryConnect == 0 )`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetReconnectSelection(string shardName, string characterName, int useAtEveryConnect) => Invoke(() =>

        {

            if (_world.SessionControl is { } session)

            {

                session.SetReconnectSelection(shardName, characterName, useAtEveryConnect != 0);

                return;

            }

            if (!string.IsNullOrWhiteSpace(shardName))

            {

                Settings.GlobalSettings.LastServerName = shardName.Trim();

                Settings.GlobalSettings.Save();

            }



            if (!string.IsNullOrWhiteSpace(characterName))

            {

                LastCharacterManager.OverrideLastCharacter(

                    characterName.Trim(),

                    useAtEveryConnect == 0

                );

            }

        });
```

<a id="helper-5b46c764fe89922a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetWeatherFilter`

Виконує показані виклики та оновлення стану.

**Параметри:** `enabled`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3653`.

`public void SetWeatherFilter(int enabled)`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _manager.SetWeatherFilter(enabled != 0))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _manager.SetWeatherFilter(enabled != 0))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.YokoInjectionManager.SetWeatherFilter`](Runtime-Helpers-1#helper-17c871c6a619c00c): `_manager.SetWeatherFilter(enabled != 0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetWeatherFilter(int enabled) => Invoke(() => _manager.SetWeatherFilter(enabled != 0));
```

<a id="helper-5684d2f5dc1b72c2"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:173`.

`public string ShardName`

**Результат:** `string`.

**Результат:** `Invoke(() => _world.ServerName ?? string.Empty)`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.ServerName ?? string.Empty)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.ServerName ?? string.Empty)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string ShardName => Invoke(() => _world.ServerName ?? string.Empty);
```

<a id="helper-563d21afbbedb0dc"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowGumpListInspector`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3084`.

`public int ShowGumpListInspector()`

**Результат:** `int`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { List<Gump> gumps = ServerGumpsUnsafe(); var document = new StringBuilder(); document.AppendLine("_____ Active Server Gumps _____"); document.AppendLine($"Count={gumps.Count}"); document.AppendLine(); for (int index = 0; index < gumps.Count; index++) { Gump gump = gumps[index]; document.AppendLine($"[{index}] GumpID=0x{gump.ServerSerial:X8} Serial=0x{gump.LocalSerial:X8} " + $"X={gump.X} Y={gump.Y} Size={gump.Width}x{gump.Height} Page={gump.ActivePage} " + $"Controls={Descendants(gump).Count()}"); } // InfoGumps is likewise an explicit UI command and must open from // scripts/AutoLoad as well as chat/macro interactive runtimes. _infoGumpOpener(_world, "C# Active Gumps", document.ToString()); return gumps.Count; })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { List<Gump> gumps = ServerGumpsUnsafe(); var document = new StringBuilder(); document.AppendLine("_____ Active Server Gumps _____"); document.AppendLine($"Count={gumps.Count}"); document.AppendLine(); for (int index = 0; index < gumps.Count; index++) { Gump gump = gumps[index]; document.AppendLine($"[{index}] GumpID=0x{gump.ServerSerial:X8} Serial=0x{gump.LocalSerial:X8} " + $"X={gump.X} Y={gump.Y} Size={gump.Width}x{gump.Height} Page={gump.ActivePage} " + $"Controls={Descendants(gump).Count()}"); } // InfoGumps is likewise an explicit UI command and must open from // scripts/AutoLoad as well as chat/macro interactive runtimes. _infoGumpOpener(_world, "C# Active Gumps", document.ToString()); return gumps.Count; })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`](Runtime-Helpers-A#helper-a57b7cbc80e78733): `ServerGumpsUnsafe()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Descendants`](Runtime-Helpers-5#helper-5a0da395fbb9a763): `Descendants(gump)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int ShowGumpListInspector() => Invoke(() =>

        {

            List<Gump> gumps = ServerGumpsUnsafe();

            var document = new StringBuilder();

            document.AppendLine("_____ Active Server Gumps _____");

            document.AppendLine($"Count={gumps.Count}");

            document.AppendLine();



            for (int index = 0; index < gumps.Count; index++)

            {

                Gump gump = gumps[index];

                document.AppendLine($"[{index}] GumpID=0x{gump.ServerSerial:X8} Serial=0x{gump.LocalSerial:X8} "

                    + $"X={gump.X} Y={gump.Y} Size={gump.Width}x{gump.Height} Page={gump.ActivePage} "

                    + $"Controls={Descendants(gump).Count()}");

            }



            // InfoGumps is likewise an explicit UI command and must open from

            // scripts/AutoLoad as well as chat/macro interactive runtimes.

            _infoGumpOpener(_world, "C# Active Gumps", document.ToString());

            return gumps.Count;

        });
```

<a id="helper-53ae71b856587264"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SkillLockVal`

Повертає значення виразу нижче.

**Параметри:** `skillId`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2086`.

`public int SkillLockVal(int skillId)`

**Результат:** `int`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { int index = skillId - 1; return _world.Player?.Skills != null && index >= 0 && index < _world.Player.Skills.Length ? (int)_world.Player.Skills[index].Lock : -1; })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { int index = skillId - 1; return _world.Player?.Skills != null && index >= 0 && index < _world.Player.Skills.Length ? (int)_world.Player.Skills[index].Lock : -1; })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int SkillLockVal(int skillId) => Invoke(() =>

        {

            int index = skillId - 1;

            return _world.Player?.Skills != null && index >= 0 && index < _world.Player.Skills.Length

                ? (int)_world.Player.Skills[index].Lock

                : -1;

        });
```

<a id="helper-51e67633f2526e12"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TryEquipItem`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `layer`, `id`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2008`.

`private int TryEquipItem(int layer, int id)`

**Результат:** `int`.

**Результат:** `_world.ItemHold.Dropped ? 1 : 0`; `0`.

**Виклики:** `_world.Items.Get`, `ReferenceEquals`, `GameActions.PickUp`, `GameActions.Equip`.

**Умови:** `_world.InGame && NetClient.Socket.IsConnected && ReferenceEquals(Client.UO?.World, _world)

                && item != null && !item.IsDestroyed && layer > 0 && layer <= (int)Layer.Bank

                && item.ItemData.IsWearable && item.ItemData.Layer == layer

                && GameActions.PickUp(_world, item.Serial, 0, 0, item.Amount)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private int TryEquipItem(int layer, int id)

        {

            Item item = _world.Items.Get((uint)id);

            if (_world.InGame && NetClient.Socket.IsConnected && ReferenceEquals(Client.UO?.World, _world)

                && item != null && !item.IsDestroyed && layer > 0 && layer <= (int)Layer.Bank

                && item.ItemData.IsWearable && item.ItemData.Layer == layer

                && GameActions.PickUp(_world, item.Serial, 0, 0, item.Amount))

            {

                GameActions.Equip(_world);

                return _world.ItemHold.Dropped ? 1 : 0;

            }

            return 0;

        }
```

<a id="helper-5ef2394042950642"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.GetScriptsList`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:2819`.

`internal int[] GetScriptsList()`

**Результат:** `int[]`.

**Результат:** `Enumerable.Range(0, GetScriptsCount()).ToArray()`.

**Виклики:** `Enumerable.Range(0, GetScriptsCount()).ToArray`, `Enumerable.Range`, `GetScriptsCount`.

**Виклики:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.GetScriptsCount`](Runtime-Helpers-F#helper-fa91d65ed671e3f8): `GetScriptsCount()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
internal int[] GetScriptsList() => Enumerable.Range(0, GetScriptsCount()).ToArray();
```

<a id="helper-5a80738326fc1656"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.RunningScripts`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:2805`.

`private YokoRunningScript[] RunningScripts()`

**Результат:** `YokoRunningScript[]`.

**Виклики:** `_running.Values
            .Where(script => !script.Cancellation.IsCancellationRequested)
            .OrderBy(script => script.Sequence)
            .ToArray`, `_running.Values
            .Where(script => !script.Cancellation.IsCancellationRequested)
            .OrderBy`, `_running.Values
            .Where`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private YokoRunningScript[] RunningScripts() => _running.Values
            .Where(script => !script.Cancellation.IsCancellationRequested)
            .OrderBy(script => script.Sequence)
            .ToArray();
```

<a id="helper-5a06539c0d471ef3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ApiParameterExists`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `name`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5191`.

`public int ApiParameterExists(string name)`

**Результат:** `int`.

**Результат:** `0`; `1`; `metadata.IntrinsicVariableExists(value) ? 1 : 0`.

**Виклики:** `(name ?? string.Empty).Trim`, `Metadata.ShortcutVariables.Any`, `metadata.IntrinsicVariableExists`.

**Умови:** `value.Length == 0`; `Metadata.ShortcutVariables.Any(item => item.Equals(value, StringComparison.OrdinalIgnoreCase))`.

**Виклики:**
- [`InjectionScript.Runtime.Metadata.IntrinsicVariableExists`](Runtime-Helpers-B#helper-b2372a7e4d1be25e): `metadata.IntrinsicVariableExists(value)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int ApiParameterExists(string name)

        {

            string value = (name ?? string.Empty).Trim();

            if (value.Length == 0)

                return 0;



            if (Metadata.ShortcutVariables.Any(item => item.Equals(value, StringComparison.OrdinalIgnoreCase)))

                return 1;



            return metadata.IntrinsicVariableExists(value) ? 1 : 0;

        }
```

<a id="helper-5f5c00389279fed9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ChangeEquipmentItems`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `items`, `equip`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5611`.

`private int ChangeEquipmentItems(int[] items, bool equip)`

**Результат:** `int`.

**Результат:** `success ? 1 : 0`.

**Виклики:** `actions.EquipItem`, `actions.UnequipItem`, `bridge.GetLayer`, `bridge.Equip`, `bridge.ObjAtLayer`, `bridge.Unequip`, `injectionApi.Wait`.

**Умови:** `bridge is IApiEquipmentActions actions`; `accepted != 0 && i + 1 < items.Length && state.DressSpeed > 0`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLayer`](Runtime-Helpers-A#helper-a622243a4c42b56c): `bridge.GetLayer(item)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(layer, item)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer`](Runtime-Helpers-D#helper-dc85d6b7f60a5bbd): `bridge.ObjAtLayer(layer)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unequip`](Runtime-Helpers-F#helper-f94cf662ee168973): `bridge.Unequip(layer)`.
- [`InjectionScript.Runtime.InjectionApi.Wait`](Runtime-Helpers-D#helper-de2029192bb5e4e4): `injectionApi.Wait(state.DressSpeed)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private int ChangeEquipmentItems(int[] items, bool equip)

        {

            bool success = true;

            for (int i = 0; i < items.Length; i++)

            {

                int item = items[i];

                int accepted;

                if (bridge is IApiEquipmentActions actions)

                    accepted = equip ? actions.EquipItem(item) : actions.UnequipItem(item);

                else

                {

                    int layer = bridge.GetLayer(item);

                    accepted = layer <= 0 ? 0 : equip ? bridge.Equip(layer, item)

                        : bridge.ObjAtLayer(layer) == item ? bridge.Unequip(layer) : 0;

                }

                success &= accepted != 0;

                if (accepted != 0 && i + 1 < items.Length && state.DressSpeed > 0)

                    injectionApi.Wait(state.DressSpeed);

            }

            return success ? 1 : 0;

        }
```

<a id="helper-5b8ef4d5ca9a4cd5"></a>
## `InjectionScript.Runtime.InjectionApiUO.CheckLag`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3746`.

`public int CheckLag()`

**Результат:** `int`.

**Результат:** `bridge.CheckLag(10_000)`.

**Виклики:** `bridge.CheckLag`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(10_000)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int CheckLag() => bridge.CheckLag(10_000);
```

<a id="helper-5728cbe63315896a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ColorPrint`

Виконує показані виклики та оновлення стану.

**Параметри:** `color`, `msg`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5335`.

`public void ColorPrint(InjectionValue color, InjectionValue msg)`

**Результат:** `void`.

**Виклики:** `bridge.Print`, `NumberConversions.ToInt`, `msg.ToString`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(NumberConversions.ToInt(color), msg.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void ColorPrint(InjectionValue color, InjectionValue msg) => bridge.Print(NumberConversions.ToInt(color), msg.ToString());
```

<a id="helper-50412d5dfdef672e"></a>
## `InjectionScript.Runtime.InjectionApiUO.CombineMask`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `values`, `startIndex`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5020`.

`private static InjectionValue CombineMask(InjectionValue[] values, int startIndex)`

**Результат:** `InjectionValue`.

**Результат:** `InjectionValue.MinusOne`; `values[startIndex]`; `new InjectionValue(combined.ToArray())`.

**Виклики:** `combined.AddRange`, `combined.Add`, `combined.ToArray`.

**Умови:** `values == null || startIndex >= values.Length`; `values.Length == startIndex + 1`; `values[index].Kind == InjectionValueKind.Array`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private static InjectionValue CombineMask(InjectionValue[] values, int startIndex)

        {

            if (values == null || startIndex >= values.Length)

                return InjectionValue.MinusOne;

            if (values.Length == startIndex + 1)

                return values[startIndex];

            // Each variadic argument can itself be a flat mask array. Keep its

            // entries; wrapping arrays inside another array converted them to 0.

            var combined = new List<InjectionValue>();

            for (int index = startIndex; index < values.Length; index++)

            {

                if (values[index].Kind == InjectionValueKind.Array)

                    combined.AddRange(values[index].Array);

                else

                    combined.Add(values[index]);

            }

            return new InjectionValue(combined.ToArray());

        }
```

<a id="helper-55ef4e16209080a1"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactFindList`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `values`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3403`.

`private string CompactFindList(InjectionValue[] values)`

**Результат:** `string`.

**Результат:** `string.Empty`; `serial != 0 ? NumberConversions.ToHex(serial) : string.Empty`.

**Виклики:** `list.ToString`, `state.LegacyLists.TryGetValue`, `stored.Split`, `parts[0].Equals`, `AddEntry`, `(list.ToString() ?? string.Empty).Split(new[] { '|', ',', ';', ' ' }, StringSplitOptions.RemoveEmptyEntries)

                        .Select`, `(list.ToString() ?? string.Empty).Split`, `ConvertContainer`.

**Умови:** `values == null || values.Length < 1 || values.Length > 7`; `list.Kind == InjectionValueKind.String`; `state.LegacyLists.TryGetValue("AddFindList", out List<string> storedEntries)`; `parts.Length < 2 || !parts[0].Equals(listName, StringComparison.OrdinalIgnoreCase)`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(typeValue)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(colorValue)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `list.ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindList::AddEntry`](Runtime-Helpers-D#helper-da4d05de92803668): `AddEntry(new InjectionValue(parts[1]), new InjectionValue(parts.Length > 2 ? parts[2] : "-1"))`.
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindList::AddEntry`](Runtime-Helpers-D#helper-da4d05de92803668): `AddEntry(entry, new InjectionValue(-1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactDistance`](Runtime-Helpers-6#helper-6cd9bbd8eee52d89): `ResolveCompactDistance(values[2])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](Runtime-Helpers-1#helper-1ba1e391c6a41b97): `bridge.GetFindDistance()`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactMaxZ`](Runtime-Helpers-7#helper-7bea7bf982fd78fc): `ResolveCompactMaxZ(values[5])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[6])`.
- [`InjectionScript.Runtime.InjectionApiUO.ParseIntMask`](Runtime-Helpers-9#helper-9eabe297db8b5e65): `ParseIntMask(notorietyValue)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindList`](Runtime-Helpers-C#helper-cbde2da085cee5c8): `bridge.FindList(types.ToArray(), colors.ToArray(), container, distance, notorieties, nearest, maxZ, includeIgnored)`.
- [`InjectionScript.Runtime.NumberConversions.ToHex`](Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(serial)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private string CompactFindList(InjectionValue[] values)
        {
            if (values == null || values.Length < 1 || values.Length > 7)
                throw new NativeSubrutineException("UO.FindList expects list[,container[,distance[,notoriety[,nearest[,maxZ[,includeIgnored]]]]]].");

            InjectionValue list = values[0];
            var types = new List<int>();
            var colors = new List<int>();
            void AddEntry(InjectionValue typeValue, InjectionValue colorValue)
            {
// …
            if (list.Kind == InjectionValueKind.String)
// …
                if (state.LegacyLists.TryGetValue("AddFindList", out List<string> storedEntries))
// …
                        if (parts.Length < 2 || !parts[0].Equals(listName, StringComparison.OrdinalIgnoreCase))
// …
            if (!namedListResolved)
// …
            if (types.Count == 0)
                return string.Empty;
// …
            return serial != 0 ? NumberConversions.ToHex(serial) : string.Empty;
// …
```

Повний код зберігається у файлі джерела; нижче наведено точні фрагменти.

<a id="helper-5b5a72940cbed222"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactFindMan`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `values`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4934`.

`private int CompactFindMan(InjectionValue[] values)`

**Результат:** `int`.

**Результат:** `mobiles.FirstOrDefault()`.

**Виклики:** `ResolveCompactDistance`, `bridge.GetFindDistance`, `ToBoolean`, `ResolveCompactMaxZ`, `bridge.GetFindVertical`, `NumberConversions.ToInt`, `FilterMobiles`, `mobiles.OrderBy(id => bridge.GetDistance(id)).ThenBy`.

**Умови:** `nearest`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactDistance`](Runtime-Helpers-6#helper-6cd9bbd8eee52d89): `ResolveCompactDistance(values[1])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](Runtime-Helpers-1#helper-1ba1e391c6a41b97): `bridge.GetFindDistance()`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactMaxZ`](Runtime-Helpers-7#helper-7bea7bf982fd78fc): `ResolveCompactMaxZ(values[3])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[5])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[6])`.
- [`InjectionScript.Runtime.InjectionApiUO.FilterMobiles`](Runtime-Helpers-0#helper-072b21f0062ab0b3): `FilterMobiles(distance, notoriety, body, maxZ, color, includeSelf)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private int CompactFindMan(InjectionValue[] values)

        {

            InjectionValue notoriety = values[0];

            int distance = values.Length > 1 ? ResolveCompactDistance(values[1]) : bridge.GetFindDistance();

            bool nearest = values.Length <= 2 || ToBoolean(values[2]);

            int maxZ = values.Length > 3 ? ResolveCompactMaxZ(values[3]) : bridge.GetFindVertical();

            InjectionValue body = values.Length > 4 ? values[4] : InjectionValue.MinusOne;

            int color = values.Length > 5 ? NumberConversions.ToInt(values[5]) : -1;

            bool includeSelf = values.Length > 6 && ToBoolean(values[6]);



            IEnumerable<int> mobiles = FilterMobiles(distance, notoriety, body, maxZ, color, includeSelf);

            if (nearest)

                mobiles = mobiles.OrderBy(id => bridge.GetDistance(id)).ThenBy(id => id);

            return mobiles.FirstOrDefault();

        }
```

<a id="helper-53221c21b967e319"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactLaunch`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `values`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5295`.

`private int CompactLaunch(InjectionValue[] values)`

**Результат:** `int`.

**Результат:** `0`; `bridge.Launch(fileName, parameters, workingDirectory, hidden)`.

**Виклики:** `values[0].ToString`, `.Trim`, `SystemMessage`, `values[1].ToString`, `values[2].ToString`, `ToBoolean`, `bridge.Launch`.

**Умови:** `values == null || values.Length == 0 || values.Length > 4`; `fileName.Length == 0`; `workingDirectory.Length == 0`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `values[0].ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.Launch: file is empty.")`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `values[1].ToString()`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `values[2].ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[3])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Launch`](Runtime-Helpers-A#helper-a680f3457fe26ed6): `bridge.Launch(fileName, parameters, workingDirectory, hidden)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private int CompactLaunch(InjectionValue[] values)

        {

            if (values == null || values.Length == 0 || values.Length > 4)

                throw new NativeSubrutineException("UO.Launch expects file[, parameters[, workingDirectory[, hidden]]].");



            string fileName = values[0].ToString()?.Trim() ?? string.Empty;

            if (fileName.Length == 0)

            {

                SystemMessage("UO.Launch: file is empty.");

                return 0;

            }



            string parameters = values.Length > 1 ? values[1].ToString() ?? string.Empty : string.Empty;

            string workingDirectory = values.Length > 2 ? values[2].ToString()?.Trim() ?? string.Empty : string.Empty;

            if (workingDirectory.Length == 0)

                workingDirectory = paths.ScriptPath;

            bool hidden = values.Length > 3 && ToBoolean(values[3]);

            return bridge.Launch(fileName, parameters, workingDirectory, hidden);

        }
```

<a id="helper-5dc3c3d9f535fb63"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `values`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4481`.

`private int CompactMoveItem(InjectionValue[] values)`

**Результат:** `int`.

**Результат:** `0`; `requestResult`; `1`.

**Виклики:** `GetObject`, `NumberConversions.ToInt`, `ConvertMoveDestination`, `bridge.GetX`, `bridge.GetY`, `bridge.GetZ`, `Math.Max`, `ToBoolean`.

**Умови:** `values == null || values.Length == 0 || values.Length > 8`; `id == 0`; `useCoordinateRoute`; `!MoveItemChecked(id, amount, targetContainer, x, y, z)`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertMoveDestination`](Runtime-Helpers-6#helper-6ce6cdfa7c2b072f): `ConvertMoveDestination(values[2])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[3])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[4])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[5])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[6])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[7])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity`](Runtime-Helpers-0#helper-0d54b184a9e6f7a0): `bridge.GetQuantity(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.MoveItemChecked`](Runtime-Helpers-6#helper-657b552e86f9f9cf): `MoveItemChecked(id, amount, targetContainer, x, y, z)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItem`](Runtime-Helpers-4#helper-4f578f760acfda3b): `bridge.MoveItem(id, amount, targetContainer)`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitForMoveConfirmation`](Runtime-Helpers-A#helper-a3843a800423009d): `WaitForMoveConfirmation(id, originalQuantity, expectedMoved, targetContainer, useCoordinateRoute, x, y, z, timeout)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"UO.MoveItem: no server/world confirmation within {timeout} ms.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private int CompactMoveItem(InjectionValue[] values)
        {
            if (values == null || values.Length == 0 || values.Length > 8)
                throw new NativeSubrutineException("UO.MoveItem expects 1..8 arguments: item, amount, container, x, y, z, timeout, waitConfirmation.");

            int id = GetObject(values[0]);
            if (id == 0)
                return 0;

            int amount = values.Length > 1 ? NumberConversions.ToInt(values[1]) : 0;
// …
            if (useCoordinateRoute)
// …
                if (!MoveItemChecked(id, amount, targetContainer, x, y, z))
                    return 0;
// …
                if (requestResult == 0)
                    return 0;
// …
            if (!waitConfirmation)
                return requestResult;
// …
            if (WaitForMoveConfirmation(id, originalQuantity, expectedMoved, targetContainer,
// …
                return 1;
// …
            return 0;
// …
```

Повний код зберігається у файлі джерела; нижче наведено точні фрагменти.

<a id="helper-550a8aec63d29d04"></a>
## `InjectionScript.Runtime.InjectionApiUO.Drag`

Повертає значення виразу нижче.

**Параметри:** `id`, `amount`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5244`.

`public int Drag(InjectionValue id, InjectionValue amount)`

**Результат:** `int`.

**Результат:** `Drag(id, amount, InjectionValue.Zero)`.

**Виклики:** `Drag`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](Runtime-Helpers-F#helper-f319dd5066d7e4f9): `Drag(id, amount, InjectionValue.Zero)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id, InjectionValue amount) => Drag(id, amount, InjectionValue.Zero);
```

<a id="helper-59f52b31d7b0a0c0"></a>
## `InjectionScript.Runtime.InjectionApiUO.EncodeRecordingText`

Повертає значення виразу нижче.

**Параметри:** `value`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2797`.

`private static string EncodeRecordingText(string value)`

**Результат:** `string`.

**Результат:** `Convert.ToBase64String(Encoding.UTF8.GetBytes(value ?? string.Empty))`.

**Виклики:** `Convert.ToBase64String`, `Encoding.UTF8.GetBytes`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private static string EncodeRecordingText(string value)

            => Convert.ToBase64String(Encoding.UTF8.GetBytes(value ?? string.Empty));
```

<a id="helper-579aec939d22a9b8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1793`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetHeader`](Runtime-Helpers-4#helper-49eba810446d32e3): `bridge.BookSetHeader(state.BookTitle, state.BookAuthor)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "booksetheader":

                    state.BookTitle = Text(0);

                    state.BookAuthor = Text(1);

                    bridge.BookSetHeader(state.BookTitle, state.BookAuthor);

                    return InjectionValue.Unit;
```

<a id="helper-5d0fb477b04eb64e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1639`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMenuHooks`](Runtime-Helpers-4#helper-4093f957f4a9f620): `bridge.ClearMenuHooks()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "cancelallmenuhooks": bridge.ClearMenuHooks(); return InjectionValue.Unit;
```

<a id="helper-55c3395fc29a09fc"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2032`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearChatUserIgnore`](Runtime-Helpers-D#helper-df67821e71bcc138): `bridge.ClearChatUserIgnore()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "clearchatuserignore": bridge.ClearChatUserIgnore(); return InjectionValue.Unit;
```

<a id="helper-5cd902a7b12af474"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1775`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearUserStatics`](Runtime-Helpers-2#helper-2d31e6881aa2ee90): `bridge.ClearUserStatics()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "clearuserstatics": state.UserStatics.Clear(); bridge.ClearUserStatics(); return InjectionValue.Unit;
```

<a id="helper-54c7b278180982ba"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1498`.

**Результат:** `new InjectionValue(bridge.ColdResistance)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "coldresist": return new InjectionValue(bridge.ColdResistance);
```

<a id="helper-574baa3a98f5d093"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1987`.

**Результат:** `new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."))`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "dresssavedset":

                case "equipdressset": return new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."));
```

<a id="helper-5cc810478c26d940"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1477`.

`new []`

**Результат:** `[]`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindTypes`](Runtime-Helpers-3#helper-3e7af55ca025133f): `bridge.FindTypes(arguments[0].Kind == InjectionValueKind.Array ? arguments[0].Array.Select(ResolveType).ToArray() : new[] { ResolveType(arguments[0]) }, ArrayArg(1), searchContainers.Select(ConvertClientSearchContainer).ToArray(), Arg(3) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "findtypesarrayex":

                    InjectionValue[] searchContainers = arguments[2].Kind == InjectionValueKind.Array

                        ? arguments[2].Array : new[] { arguments[2] };

                    return new InjectionValue(bridge.FindTypes(arguments[0].Kind == InjectionValueKind.Array

                        ? arguments[0].Array.Select(ResolveType).ToArray() : new[] { ResolveType(arguments[0]) }, ArrayArg(1),

                        searchContainers.Select(ConvertClientSearchContainer).ToArray(), Arg(3) != 0));
```

<a id="helper-5f02184f796848f3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2014`.

**Результат:** `StringArray(bridge.GetCharactersForCurrentShard())`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetCharactersForCurrentShard())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetCharactersForCurrentShard`](Runtime-Helpers-B#helper-b37c85b903c71b6b): `bridge.GetCharactersForCurrentShard()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getcharslistforshard": return StringArray(bridge.GetCharactersForCurrentShard());
```

<a id="helper-5b1e5fe065df28d0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1595`.

**Результат:** `StringArray(bridge.GetContextMenu())`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetContextMenu())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContextMenu`](Runtime-Helpers-5#helper-5aa8284336e1c877): `bridge.GetContextMenu()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getcontextmenu": return StringArray(bridge.GetContextMenu());
```

<a id="helper-56dd19f7eb9ad0df"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1246`.

**Результат:** `new InjectionValue(bridge.GetDistance(Arg(0)))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getdistance": return new InjectionValue(bridge.GetDistance(Arg(0)));
```

<a id="helper-5f176945d5e54cda"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1848`.

**Результат:** `BuildTileData(0, Arg(0))`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.BuildTileData`](Runtime-Helpers-A#helper-aead358980b7fa11): `BuildTileData(0, Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getlandtiledata":

                    return BuildTileData(0, Arg(0));
```

<a id="helper-58ffa8c0595d94bd"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1454`.

**Результат:** `new InjectionValue(bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2)).Length / 3)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](Runtime-Helpers-D#helper-dd71c8c75041b3cd): `bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getlayercount":

                    // Stealth's deprecated GetLayerCount(X,Y,WorldNum) is the

                    // number of static records at a map cell.  The portable

                    // bridge returns each record as Graphic/Z/Hue triples.

                    return new InjectionValue(bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2)).Length / 3);
```

<a id="helper-58cc05a6e2682fcf"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1572`.

**Результат:** `new InjectionValue(bridge.GetQuantity(Arg(0)))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity`](Runtime-Helpers-0#helper-0d54b184a9e6f7a0): `bridge.GetQuantity(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getquantity": return new InjectionValue(bridge.GetQuantity(Arg(0)));
```

<a id="helper-55dc4f0a1c9aac86"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1452`.

**Результат:** `new InjectionValue(bridge.GetQuestArrow().Select(value => new InjectionValue(value)).ToArray())`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuestArrow`](Runtime-Helpers-2#helper-27b53088f3dd3320): `bridge.GetQuestArrow()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getquestarrow":

                    return new InjectionValue(bridge.GetQuestArrow().Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-587fbf94ab7ebb1c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1577`.

**Результат:** `new InjectionValue(bridge.GetSkillValue(Text(0), false, false))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), false, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getskillvalue": return new InjectionValue(bridge.GetSkillValue(Text(0), false, false));
```

<a id="helper-5515e7422f2a4933"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1574`.

**Результат:** `new InjectionValue(bridge.GetGraphics(Arg(0)))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "gettype": return new InjectionValue(bridge.GetGraphics(Arg(0)));
```

<a id="helper-5f7c0c873d001ef9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1705`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyInvite`](Runtime-Helpers-E#helper-e1e5a090ee2ceb80): `bridge.PartyInvite(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "invitetoparty": bridge.PartyInvite(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-5e617299a76d225d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1366`.

**Результат:** `new InjectionValue(bridge.GetRun(Arg(0, bridge.Self)))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun`](Runtime-Helpers-A#helper-a10a815b62b6f713): `bridge.GetRun(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "isrunning": return new InjectionValue(bridge.GetRun(Arg(0, bridge.Self)));
```

<a id="helper-593d5eb131733ee0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2040`.

**Результат:** `new InjectionValue(selectedJournalEntry?.Name ?? string.Empty)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "linename": return new InjectionValue(selectedJournalEntry?.Name ?? string.Empty);
```

<a id="helper-52edb019b57501d2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1908`.

**Результат:** `SetIndexedGumpValue(Arg(0), "textentry", Arg(1), Text(2))`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "textentry", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "numgumptextentry": return SetIndexedGumpValue(Arg(0), "textentry", Arg(1), Text(2));
```

<a id="helper-54eaf71af84ac0d0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1532`.

**Результат:** `new InjectionValue(bridge.GetLocked(bridge.Self))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "paralyzed": return new InjectionValue(bridge.GetLocked(bridge.Self));
```

<a id="helper-553e956dc1c03feb"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1309`.

**Результат:** `new InjectionValue((bridge as IProxyMetadataBridge)?.ProxyAddress ?? string.Empty)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "proxyip": return new InjectionValue((bridge as IProxyMetadataBridge)?.ProxyAddress ?? string.Empty);
```

<a id="helper-5135f5c72290f1f2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1706`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyRemove`](Runtime-Helpers-5#helper-567c42d9e71b0547): `bridge.PartyRemove(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "removefromparty": bridge.PartyRemove(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-5934c6f6cf0a52f5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1519`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetPauseScriptOnDisconnectStatus`](Runtime-Helpers-7#helper-7a9010838e65ce91): `bridge.SetPauseScriptOnDisconnectStatus(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setpausescriptondisconnectstatus": bridge.SetPauseScriptOnDisconnectStatus(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-582011eed19aca09"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1657`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.Say`](Runtime-Helpers-7#helper-768e8e197d391cd4): `Say(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "uosay": Say(Text(0)); return InjectionValue.Unit;
```

<a id="helper-5d39f42d4dfb3cb8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1263`.

**Результат:** `new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Unequip(Text(0)) : bridge.Unequip(Arg(0)))`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unequip`](Runtime-Helpers-F#helper-f94cf662ee168973): `bridge.Unequip(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "unequip":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Unequip(Text(0)) : bridge.Unequip(Arg(0)));
```

<a id="helper-5c50aff578bce349"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2854`.

**Виклики:**
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Add`](Runtime-Helpers-5#helper-5ac2f359660a5324): `state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]), arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "addignorelist":

                    state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]),

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1);

                    break;
```

<a id="helper-5878b956269590c4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2909`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "dump":

                {

                    int id = Arg(0, bridge.LastTarget);

                    SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}");

                    break;

                }
```

<a id="helper-54cae32392deeaea"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2915`.

**Умови:** `arguments.Length == 0 && bridge.RequestInteractiveObjectInfoTarget() != 0`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveObjectInfoTarget`](Runtime-Helpers-D#helper-d3d5c7d77981178f): `bridge.RequestInteractiveObjectInfoTarget()`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(bridge.GetObjectInfoText(id))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetObjectInfoText`](Runtime-Helpers-5#helper-5cb77a1da579a5be): `bridge.GetObjectInfoText(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "info":

                {

                    if (arguments.Length == 0 && bridge.RequestInteractiveObjectInfoTarget() != 0)

                        break;

                    int id = Arg(0, bridge.LastTarget);

                    SystemMessage(bridge.GetObjectInfoText(id));

                    break;

                }
```

<a id="helper-545117d72a8959d0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3015`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(string.Join(" | ", bridge.GetFoundItems().Select(id => $"0x{id:X8}")))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems`](Runtime-Helpers-5#helper-5b5b73bb7c444dbf): `bridge.GetFoundItems()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "mfgi":

                    SystemMessage(string.Join(" | ", bridge.GetFoundItems().Select(id => $"0x{id:X8}")));

                    break;
```

<a id="helper-500e871f74be673c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3067`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](Runtime-Helpers-9#helper-9e425a6d23b4daea): `SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject")`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setcatchbag":

                    SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject");

                    break;
```

<a id="helper-58f150932377d959"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3052`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSeason`](Runtime-Helpers-1#helper-1a8ab3f50f01fd2c): `bridge.SetSeason(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setseason": bridge.SetSeason(Arg(0)); break;
```

<a id="helper-54ae6763c6d5807d"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindMobile`

Повертає значення виразу нижче.

**Параметри:** `stateFilter`, `rangeFilter`, `verticalFilter`, `directionFilter`, `kindFilter`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3666`.

`public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter, InjectionValue verticalFilter,

            InjectionValue directionFilter, InjectionValue kindFilter)`

**Результат:** `int`.

**Виклики:** `stateFilter.ToString`, `rangeFilter.ToString`, `verticalFilter.ToString`, `directionFilter.ToString`, `kindFilter.ToString`, `bridge.GetX`, `bridge.GetY`, `bridge.GetZ`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `stateFilter.ToString()`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `rangeFilter.ToString()`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `verticalFilter.ToString()`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `directionFilter.ToString()`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `kindFilter.ToString()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](Runtime-Helpers-1#helper-1ba1e391c6a41b97): `bridge.GetFindDistance()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`](Runtime-Helpers-D#helper-df514fc24611d9e9): `bridge.GetMobiles()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.MatchesMobileFilters`](Runtime-Helpers-F#helper-f6bcf6b694790e60): `MatchesMobileFilters(id, filters, selfX, selfY, selfZ)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter, InjectionValue verticalFilter,

            InjectionValue directionFilter, InjectionValue kindFilter)

        {

            string[] filters = { stateFilter.ToString(), rangeFilter.ToString(), verticalFilter.ToString(),

                directionFilter.ToString(), kindFilter.ToString() };

            int selfX = bridge.GetX(bridge.Self);

            int selfY = bridge.GetY(bridge.Self);

            int selfZ = bridge.GetZ(bridge.Self);

            int maximum = Math.Max(1, bridge.GetFindDistance());

            return bridge.GetMobiles()

                .Where(id => id != bridge.Self && bridge.GetDistance(id) <= maximum)

                .Where(id => MatchesMobileFilters(id, filters, selfX, selfY, selfZ))

                .OrderBy(id => bridge.GetDistance(id))

                .ThenBy(id => id)

                .FirstOrDefault();

        }
```

<a id="helper-5bf18893f49e3e3e"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

Повертає значення виразу нижче.

**Параметри:** `type`, `color`, `container`, `range`, `recursive`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4614`.

`public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)`

**Результат:** `string`.

**Виклики:** `FindType`, `ResolveType`, `NumberConversions.ToInt`, `ConvertContainer`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](Runtime-Helpers-4#helper-4c39f6d71e8788ef): `FindType( ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), NumberConversions.ToInt(recursive) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(container)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(range)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(recursive)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)

            => FindType(

                ResolveType(type),

                NumberConversions.ToInt(color),

                ConvertContainer(container),

                NumberConversions.ToInt(range),

                NumberConversions.ToInt(recursive) != 0);
```

<a id="helper-524e6476c4489f1e"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetDir`

Повертає значення виразу нижче.

**Параметри:** `id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3639`.

`public int GetDir(int id)`

**Результат:** `int`.

**Результат:** `bridge.GetDir(id)`.

**Виклики:** `bridge.GetDir`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetDir(int id) => bridge.GetDir(id);
```

<a id="helper-58d03a841356c8d0"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFoundedText`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5486`.

`public string GetFoundedText()`

**Результат:** `string`.

**Результат:** `selectedJournalEntry?.Text ?? string.Empty`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetFoundedText() => selectedJournalEntry?.Text ?? string.Empty;
```

<a id="helper-598b9c96f2cbf2d3"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetHP`

Повертає значення виразу нижче.

**Параметри:** `id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3592`.

`public int GetHP(string id)`

**Результат:** `int`.

**Результат:** `GetHP(GetObject(id))`.

**Виклики:** `GetHP`, `GetObject`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](Runtime-Helpers-9#helper-9edd066e9d76d807): `GetHP(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetHP(string id) => GetHP(GetObject(id));
```

<a id="helper-5a8ffc9d0e17bfde"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetLayer`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3620`.

`public string GetLayer()`

**Результат:** `string`.

**Результат:** `GetLayer(new InjectionValue(bridge.Self))`.

**Виклики:** `GetLayer`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.GetLayer`](Runtime-Helpers-7#helper-731645e8f7334e3c): `GetLayer(new InjectionValue(bridge.Self))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetLayer() => GetLayer(new InjectionValue(bridge.Self));
```

<a id="helper-500232323ccbf448"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetResistance`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `resistance`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1080`.

`private int GetResistance(InjectionValue resistance)`

**Результат:** `int`.

**Результат:** `bridge.Armor`; `bridge.FireResistance`; `bridge.ColdResistance`; `bridge.PoisonResistance`; `bridge.EnergyResistance`; `0`.

**Виклики:** `NumberConversions.ToInt`, `(resistance.String ?? string.Empty).Trim().ToLowerInvariant`, `(resistance.String ?? string.Empty).Trim`.

**Умови:** `resistance.Kind != InjectionValueKind.String`.

**Виклики:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(resistance)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): `bridge.FireResistance`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private int GetResistance(InjectionValue resistance)

        {

            if (resistance.Kind != InjectionValueKind.String)

            {

                switch (NumberConversions.ToInt(resistance))

                {

                    case 0: return bridge.Armor;

                    case 1: return bridge.FireResistance;

                    case 2: return bridge.ColdResistance;

                    case 3: return bridge.PoisonResistance;

                    case 4: return bridge.EnergyResistance;

                    default: return 0;

                }

            }



            switch ((resistance.String ?? string.Empty).Trim().ToLowerInvariant())

            {

                case "physical":

                case "phys":

                case "armor": return bridge.Armor;

                case "fire": return bridge.FireResistance;

                case "cold": return bridge.ColdResistance;

                case "poison": return bridge.PoisonResistance;

                case "energy": return bridge.EnergyResistance;

                default: return 0;

            }

        }
```

<a id="helper-5d7a996621ce497d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetTileFlags`

Повертає значення виразу нижче.

**Параметри:** `group`, `tileId`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6177`.

`public InjectionValue GetTileFlags(InjectionValue group, InjectionValue tileId)`

**Результат:** `InjectionValue`.

**Результат:** `new InjectionValue(unchecked((int)bridge.GetTileFlags(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))))`.

**Виклики:** `bridge.GetTileFlags`, `NumberConversions.ToInt`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileFlags`](Runtime-Helpers-E#helper-ee188dc314ab1eb5): `bridge.GetTileFlags(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(group)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(tileId)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetTileFlags(InjectionValue group, InjectionValue tileId)

            => new InjectionValue(unchecked((int)bridge.GetTileFlags(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))));
```

<a id="helper-5ad8f0934b2d1581"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetUserCodepage`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3789`.

`public int GetUserCodepage()`

**Результат:** `int`.

**Результат:** `Encoding.Default.CodePage`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetUserCodepage() => Encoding.Default.CodePage;
```

<a id="helper-57e10f21715db6b6"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetWorldTilesArray`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `minX`, `minY`, `maxX`, `maxY`, `map`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6219`.

`public InjectionValue GetWorldTilesArray(InjectionValue minX, InjectionValue minY, InjectionValue maxX, InjectionValue maxY, InjectionValue map)`

**Результат:** `InjectionValue`.

**Результат:** `new InjectionValue(Array.Empty<InjectionValue>())`; `new InjectionValue(result.ToArray())`.

**Виклики:** `Math.Min`, `NumberConversions.ToInt`, `Math.Max`, `Array.Empty<InjectionValue>`, `BuildWorldCell`, `result.AddRange`, `bridge.GetWorldItems`, `Array.Empty<int>`.

**Умови:** `firstX < 0 || firstY < 0 || lastX > ushort.MaxValue || lastY > ushort.MaxValue

                || world < 0 || world > byte.MaxValue`; `((long)lastX - firstX + 1) * ((long)lastY - firstY + 1) > 1_000_000L`; `world != bridge.WorldNumber`; `cell.Kind == InjectionValueKind.Array`.

**Виклики:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(minX)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(maxX)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(minY)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(maxY)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(map)`.
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldCell`](Runtime-Helpers-9#helper-91dd49cbf390ebea): `BuildWorldCell(cellX, cellY, world, false)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](Runtime-Helpers-2#helper-23d42981a758d0ff): `bridge.GetWorldItems()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldTileRecord`](Runtime-Helpers-3#helper-326cd9f5f9963fb3): `BuildWorldTileRecord("object", serial, bridge.GetGraphics(serial), objectX, objectY, bridge.GetZ(serial), bridge.GetColor(serial), 1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWorldTilesArray(InjectionValue minX, InjectionValue minY, InjectionValue maxX, InjectionValue maxY, InjectionValue map)

        {

            int firstX = Math.Min(NumberConversions.ToInt(minX), NumberConversions.ToInt(maxX));

            int lastX = Math.Max(NumberConversions.ToInt(minX), NumberConversions.ToInt(maxX));

            int firstY = Math.Min(NumberConversions.ToInt(minY), NumberConversions.ToInt(maxY));

            int lastY = Math.Max(NumberConversions.ToInt(minY), NumberConversions.ToInt(maxY));

            int world = NumberConversions.ToInt(map);

            if (firstX < 0 || firstY < 0 || lastX > ushort.MaxValue || lastY > ushort.MaxValue

                || world < 0 || world > byte.MaxValue)

                throw new NativeSubrutineException("World tile coordinates must be 0..65535 and the map must be 0..255.");

            if (((long)lastX - firstX + 1) * ((long)lastY - firstY + 1) > 1_000_000L)

                throw new NativeSubrutineException("World tile array is limited to 1,000,000 cells per call.");

            // Live world items have no per-result map field. Never combine the

            // current world's items with a request for a different map, or scan

            // every cell only to report the same unloaded-map failure repeatedly.

            if (world != bridge.WorldNumber)

                return new InjectionValue(Array.Empty<InjectionValue>());



            var result = new List<InjectionValue>();

            for (int cellX = firstX; cellX <= lastX; cellX++)

            for (int cellY = firstY; cellY <= lastY; cellY++)

            {

                InjectionValue cell = BuildWorldCell(cellX, cellY, world, false);

                if (cell.Kind == InjectionValueKind.Array)

                    result.AddRange(cell.Array);

            }



            foreach (int serial in bridge.GetWorldItems() ?? Array.Empty<int>())

            {

                int objectX = bridge.GetX(serial);

                int objectY = bridge.GetY(serial);

                if (objectX >= firstX && objectX <= lastX && objectY >= firstY && objectY <= lastY)

                    result.Add(BuildWorldTileRecord("object", serial, bridge.GetGraphics(serial), objectX, objectY,

                        bridge.GetZ(serial), bridge.GetColor(serial), 1));

            }

            return new InjectionValue(result.ToArray());

        }
```

<a id="helper-567496b6d9607570"></a>
## `InjectionScript.Runtime.InjectionApiUO.Grab`

Повертає значення виразу нижче.

**Параметри:** `amount`, `id`, `container`, `timeout`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4376`.

`public int Grab(InjectionValue amount, InjectionValue id, InjectionValue container, InjectionValue timeout)`

**Результат:** `int`.

**Результат:** `CompactGrab(new[] { amount, id, container, timeout })`.

**Виклики:** `CompactGrab`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { amount, id, container, timeout })`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Grab(InjectionValue amount, InjectionValue id, InjectionValue container, InjectionValue timeout)

            => CompactGrab(new[] { amount, id, container, timeout });
```

<a id="helper-54efd6ebcecd42b1"></a>
## `InjectionScript.Runtime.InjectionApiUO.IgnoreReset`

Виконує показані виклики та оновлення стану.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5237`.

`public void IgnoreReset()`

**Результат:** `void`.

**Виклики:** `bridge.IgnoreReset`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IgnoreReset`](Runtime-Helpers-B#helper-be6aa4f1671a990d): `bridge.IgnoreReset()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void IgnoreReset() => bridge.IgnoreReset();
```

<a id="helper-5a7c58019c9a3e56"></a>
## `InjectionScript.Runtime.InjectionApiUO.LastStatusX`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3793`.

`public int LastStatusX()`

**Результат:** `int`.

**Результат:** `bridge is IStatusSnapshotBridge snapshot ? snapshot.LastStatusX : bridge.GetX(bridge.LastStatus)`.

**Виклики:** `bridge.GetX`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.LastStatus)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus`](Runtime-Helpers-3#helper-39519c232bd67abc): `bridge.LastStatus`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int LastStatusX() => bridge is IStatusSnapshotBridge snapshot ? snapshot.LastStatusX : bridge.GetX(bridge.LastStatus);
```

<a id="helper-5f48c993d7580aa5"></a>
## `InjectionScript.Runtime.InjectionApiUO.LegacyListEntryMatches`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `entry`, `expected`, `valueStartsWithListName`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3089`.

`private static bool LegacyListEntryMatches(string entry, IReadOnlyList<InjectionValue> expected,

            bool valueStartsWithListName = true)`

**Результат:** `bool`.

**Результат:** `true`; `false`.

**Виклики:** `(entry ?? string.Empty).Split`, `fields[index + offset].Equals`, `expected[index].ToString`.

**Умови:** `expected == null || expected.Count == 0`; `fields.Length < expected.Count + offset`; `!fields[index + offset].Equals(expected[index].ToString(),

                        StringComparison.OrdinalIgnoreCase)`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `expected[index].ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private static bool LegacyListEntryMatches(string entry, IReadOnlyList<InjectionValue> expected,

            bool valueStartsWithListName = true)

        {

            string[] fields = (entry ?? string.Empty).Split('|');

            if (expected == null || expected.Count == 0)

                return true;

            int offset = valueStartsWithListName ? 0 : 1;

            if (fields.Length < expected.Count + offset)

                return false;

            for (int index = 0; index < expected.Count; index++)

                if (!fields[index + offset].Equals(expected[index].ToString(),

                        StringComparison.OrdinalIgnoreCase))

                    return false;

            return true;

        }
```

<a id="helper-54cfac5d381f68bc"></a>
## `InjectionScript.Runtime.InjectionApiUO.MatchesIgnoredType`

Повертає значення виразу нижче.

**Параметри:** `id`, `filter`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5039`.

`private bool MatchesIgnoredType(int id, IgnoreTypeFilter filter)`

**Результат:** `bool`.

**Виклики:** `filter.Matches`, `bridge.GetGraphics`, `bridge.GetColor`.

**Виклики:**
- [`InjectionScript.Runtime.State.IgnoreTypeFilter.Matches`](Runtime-Helpers-2#helper-2e1a32bd9977890e): `filter.Matches(bridge.GetGraphics(id), bridge.GetColor(id))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private bool MatchesIgnoredType(int id, IgnoreTypeFilter filter) => filter.HasRules

            && filter.Matches(bridge.GetGraphics(id), bridge.GetColor(id));
```

<a id="helper-5a9beab88b0c9f6f"></a>
## `InjectionScript.Runtime.InjectionApiUO.Morph`

Виконує показані виклики та оновлення стану.

**Параметри:** `type`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5898`.

`public void Morph(string type)`

**Результат:** `void`.

**Виклики:** `Morph`, `ResolveType`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](Runtime-Helpers-6#helper-602327d3972ac4dc): `Morph(ResolveType(type))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Morph(string type) => Morph(ResolveType(type));
```

<a id="helper-5cf2a477abae6eea"></a>
## `InjectionScript.Runtime.InjectionApiUO.OpenIDE`

Виконує показані виклики та оновлення стану.

**Параметри:** `filePath`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5317`.

`public void OpenIDE(InjectionValue filePath)`

**Результат:** `void`.

**Виклики:** `bridge.OpenIDE`, `filePath.ToString`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenIDE`](Runtime-Helpers-3#helper-36856a299c9b6306): `bridge.OpenIDE(filePath.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `filePath.ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void OpenIDE(InjectionValue filePath) => bridge.OpenIDE(filePath.ToString());
```

<a id="helper-53434bcf4a88ec2d"></a>
## `InjectionScript.Runtime.InjectionApiUO.Print`

Виконує показані виклики та оновлення стану.

**Параметри:** `msg`, `color`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5330`.

`public void Print(InjectionValue msg, InjectionValue color)`

**Результат:** `void`.

**Виклики:** `bridge.Print`, `NumberConversions.ToInt`, `msg.ToString`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(NumberConversions.ToInt(color), msg.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Print(InjectionValue msg, InjectionValue color)

        {

            bridge.Print(NumberConversions.ToInt(color), msg.ToString());

        }
```

<a id="helper-570ab35c8ec26b8b"></a>
## `InjectionScript.Runtime.InjectionApiUO.PrivateGetTile`

Повертає значення виразу нижче.

**Параметри:** `x`, `y`, `unknown`, `minTile`, `maxTile`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5918`.

`public string PrivateGetTile(int x, int y, int unknown, int minTile, int maxTile)`

**Результат:** `string`.

**Результат:** `bridge.PrivateGetTile(x, y, unknown, minTile, maxTile)`.

**Виклики:** `bridge.PrivateGetTile`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrivateGetTile`](Runtime-Helpers-F#helper-f125a59b04870f35): `bridge.PrivateGetTile(x, y, unknown, minTile, maxTile)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string PrivateGetTile(int x, int y, int unknown, int minTile, int maxTile)

            => bridge.PrivateGetTile(x, y, unknown, minTile, maxTile);
```

<a id="helper-51a1670bee6192d4"></a>
## `InjectionScript.Runtime.InjectionApiUO.Track`

Виконує показані виклики та оновлення стану.

**Параметри:** `flag`, `x`, `y`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5993`.

`public void Track(int flag, int x, int y)`

**Результат:** `void`.

**Виклики:** `bridge.Track`, `bridge.TrackOff`.

**Умови:** `flag != 0`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Track`](Runtime-Helpers-3#helper-316ddc6a2743f0f3): `bridge.Track(x, y)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TrackOff`](Runtime-Helpers-2#helper-2a9d86ffa1dfe9aa): `bridge.TrackOff()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Track(int flag, int x, int y)

        {

            if (flag != 0)

                bridge.Track(x, y);

            else

                bridge.TrackOff();

        }
```

<a id="helper-52925042db245568"></a>
## `InjectionScript.Runtime.InjectionApiUO.UserObject`

Виконує показані виклики та оновлення стану.

**Параметри:** `serialOrName`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6295`.

`public void UserObject(InjectionValue serialOrName)`

**Результат:** `void`.

**Виклики:** `UseObject`, `GetObject`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(GetObject(serialOrName))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(serialOrName)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void UserObject(InjectionValue serialOrName)

            => UseObject(GetObject(serialOrName));
```

<a id="helper-54212fbd911f8ed9"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitMenu`

Виконує показані виклики та оновлення стану.

**Параметри:** `prompt1`, `choice1`, `prompt2`, `choice2`, `prompt3`, `choice3`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3263`.

`public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2, string prompt3, string choice3)`

**Результат:** `void`.

**Виклики:** `bridge.WaitMenu`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2, string prompt3, string choice3)

            => bridge.WaitMenu(prompt1, choice1, prompt2, choice2, prompt3, choice3);
```

<a id="helper-5d3d2d95f9f743bd"></a>
## `InjectionScript.Runtime.InjectionApiUO.WarMode`

Виконує показані виклики та оновлення стану.

**Параметри:** `mode`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5750`.

`public void WarMode(int mode)`

**Результат:** `void`.

**Виклики:** `bridge.WarMode`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarMode`](Runtime-Helpers-E#helper-e56382f78bba2379): `bridge.WarMode(mode)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WarMode(int mode) => bridge.WarMode(mode);
```

<a id="helper-58123b27b6ce1d07"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxStam]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1029`.

**Результат:** `bridge.MaxStamina`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`](Runtime-Helpers-A#helper-a792123dee121e06): `bridge.MaxStamina`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxStamina
```

<a id="helper-5137dcb9f66364db"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalisa]`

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

<a id="helper-58f32763fb5d5e3d"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistCold]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1044`.

**Результат:** `bridge.ColdResistance`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.ColdResistance
```

<a id="helper-5302cdcf012ea22f"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Intelligence]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1031`.

**Результат:** `bridge.Intelligence`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Intelligence
```

<a id="helper-53f9b1237827b20e"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsFrozen]`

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

<a id="helper-549cdc104f16c78d"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:922`.

`values`

**Результат:** `values`.

**Результат:** `new InjectionValue(CompactStepQ(values))`.

**Виклики:** `CompactStepQ`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a id="helper-5c52139ed5d02e16"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**Результат:** `value`.

**Результат:** `getter(GetObject(value))`.

**Виклики:** `getter`, `GetObject`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-5f691f2bc8284b4e"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**Результат:** `value`.

**Результат:** `getter(GetObject(value))`.

**Виклики:** `getter`, `GetObject`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-5da24316ddecfc1e"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Результат:** `getter(bridge.Self)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-54572e913ee302db"></a>
## `InjectionScript.Runtime.InjectionRuntime.Tokenize`

Виконує показані виклики та оновлення стану.

**Параметри:** `commandLine`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeConsoleDispatch.cs:192`.

`private static IEnumerable<ConsoleToken> Tokenize(string commandLine)`

**Результат:** `IEnumerable<ConsoleToken>`.

**Виклики:** `token.Append`, `char.IsWhiteSpace`, `token.ToString`, `token.Clear`.

**Умови:** `c == '\\' && quote != '\0'`; `index + 1 < commandLine.Length && commandLine[index + 1] == quote`; `(count & 1) != 0`; `quote != '\0'`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private static IEnumerable<ConsoleToken> Tokenize(string commandLine)
        {
            var token = new StringBuilder();
            char quote = '\0';
            bool started = false, quoted = false;
            commandLine = commandLine ?? string.Empty;
            for (int index = 0; index < commandLine.Length; index++)
            {
                char c = commandLine[index];
                if (c == '\\' && quote != '\0')
// …
                    if (index + 1 < commandLine.Length && commandLine[index + 1] == quote)
// …
                        if ((count & 1) != 0) { token.Append(quote); index++; }
// …
                if (quote != '\0')
// …
                    if (c == quote)
// …
                        if (index + 1 < commandLine.Length && commandLine[index + 1] == quote)
// …
                if (c == '\'' || c == '"')
// …
                if (char.IsWhiteSpace(c))
// …
                    if (started)
// …
                        yield return new ConsoleToken(token.ToString(), quoted);
// …
            if (quote != '\0')
                throw new NativeSubrutineException("Unterminated quote in UO.Exec command.");
            if (started)
                yield return new ConsoleToken(token.ToString(), quoted);
// …
```

Повний код зберігається у файлі джерела; нижче наведено точні фрагменти.

<a id="helper-55e4aca2d2d92c7f"></a>
## `InjectionScript.Runtime.InjectionValue.FormatArray`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `array`, `ancestors`, `depth`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionValue.cs:426`.

`private static string FormatArray(InjectionValue[] array, HashSet<InjectionValue[]> ancestors, int depth)`

**Результат:** `string`.

**Результат:** `string.Empty`.

**Виклики:** `ancestors.Add`, `string.Join`, `array.Select`, `ancestors.Remove`.

**Умови:** `array == null`; `depth >= 256`; `!ancestors.Add(array)`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionValue.FormatArray`](Runtime-Helpers-5#helper-55e4aca2d2d92c7f): `FormatArray(value.Array, ancestors, depth + 1)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private static string FormatArray(InjectionValue[] array, HashSet<InjectionValue[]> ancestors, int depth)

        {

            if (array == null) return string.Empty;

            if (depth >= 256)

                throw new NativeSubrutineException("Array text exceeds the maximum nesting depth of 256.");

            if (!ancestors.Add(array))

                throw new NativeSubrutineException("Cannot convert a cyclic array to text.");

            try

            {

                return string.Join("|", array.Select(value => value.Kind == InjectionValueKind.Array

                    ? FormatArray(value.Array, ancestors, depth + 1) : value.ToString()));

            }

            finally { ancestors.Remove(array); }

        }
```

<a id="helper-5ac2f359660a5324"></a>
## `InjectionScript.Runtime.State.NamedIgnoreLists.Add`

Виконує показані виклики та оновлення стану.

**Параметри:** `name`, `type`, `hue`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs:32`.

`public void Add(string name, int type, int hue)`

**Результат:** `void`.

**Виклики:** `RequireName`, `Normalize`, `FilterFor`.

**Виклики:**
- [`InjectionScript.Runtime.State.NamedIgnoreLists.RequireName`](Runtime-Helpers-6#helper-67350b39123cd76a): `RequireName(name)`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Normalize`](Runtime-Helpers-5#helper-50fb9b692ded48f1): `Normalize(type)`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Normalize`](Runtime-Helpers-5#helper-50fb9b692ded48f1): `Normalize(hue)`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.FilterFor`](Runtime-Helpers-D#helper-dab7f422de5f5bc2): `FilterFor(name)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Add(string name, int type, int hue)
        {
            name = RequireName(name);
            type = Normalize(type);
            hue = Normalize(hue);
            lock (sync)
            {
                var rules = new HashSet<(int Type, int Hue)>(FilterFor(name).Rules) { (type, hue) };
                lists[name] = new IgnoreTypeFilter(rules);
            }
        }
```

<a id="helper-50fb9b692ded48f1"></a>
## `InjectionScript.Runtime.State.NamedIgnoreLists.Normalize`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `value`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs:109`.

`private static int Normalize(int value)`

**Результат:** `int`.

**Результат:** `value < 0 || value == ushort.MaxValue ? -1 : value`.

**Виклики:** `nameof`.

**Умови:** `value > ushort.MaxValue`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private static int Normalize(int value)
        {
            if (value > ushort.MaxValue) throw new ArgumentOutOfRangeException(nameof(value), "Ignore type and color must be -1 or 0..65535.");
            return value < 0 || value == ushort.MaxValue ? -1 : value;
        }
```
