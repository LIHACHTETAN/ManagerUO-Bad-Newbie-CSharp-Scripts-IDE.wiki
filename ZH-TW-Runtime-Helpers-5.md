[uk](Runtime-Helpers-5) · [ru](RU-Runtime-Helpers-5) · [en](EN-Runtime-Helpers-5) · [de](DE-Runtime-Helpers-5) · [fr](FR-Runtime-Helpers-5) · [it](IT-Runtime-Helpers-5) · [es](ES-Runtime-Helpers-5) · [zh-tw](ZH-TW-Runtime-Helpers-5) · [ja](JA-Runtime-Helpers-5) · [ko](KO-Runtime-Helpers-5)

# 輔助函式 5

內部實作程式碼，不能作為獨立腳本執行。

<a id="helper-540efac6c3d98a71"></a>
## `ClassicUO.CSharp.CSharpCallbacks.ReadMobiles`

回傳下列表達式的值。

**參數:** 沒有參數。

**來源:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:323`.

`private HashSet<int> ReadMobiles()`

**結果:** `HashSet<int>`.

**呼叫:** `Convert.ToInt32`, `native`, `((System.Collections.IEnumerable?)native("GetMobiles", []) ?? Array.Empty<object>())
            .Cast<object?>().Select(Convert.ToInt32).Where(serial => serial != 0 && serial != self).ToHashSet`, `((System.Collections.IEnumerable?)native("GetMobiles", []) ?? Array.Empty<object>())
            .Cast<object?>().Select(Convert.ToInt32).Where`, `((System.Collections.IEnumerable?)native("GetMobiles", []) ?? Array.Empty<object>())
            .Cast<object?>().Select`, `((System.Collections.IEnumerable?)native("GetMobiles", []) ?? Array.Empty<object>())
            .Cast<object?>`, `Array.Empty<object>`.

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `serial`, `accepted`

**來源:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:871`.

`public static void AcceptTrade(uint serial, bool accepted)`

**結果:** `void`.

**呼叫:** `Socket.Send_TradeResponse`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public static void AcceptTrade(uint serial, bool accepted)
        {
            Socket.Send_TradeResponse(serial, 2, accepted);
        }
```

<a id="helper-5745986541241ad9"></a>
## `ClassicUO.Game.GameActions.DoubleClick`

執行所示呼叫及狀態更新。

**參數:** `world`, `serial`

**來源:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:302`.

`public static void DoubleClick(World world, uint serial)`

**結果:** `void`.

**呼叫:** `world.Items.Get`, `.TrackDoorForAutoClose`, `SerialHelper.IsMobile`, `RequestMobileStatus`, `Attack`, `Socket.Send_DoubleClick`, `SerialHelper.IsItem`, `world.Mobiles.Get`.

**條件:** `clickedItem != null && clickedItem.ItemData.IsDoor`; `serial != world.Player && SerialHelper.IsMobile(serial) && world.Player.InWarMode`; `SerialHelper.IsItem(serial) || (SerialHelper.IsMobile(serial) && (world.Mobiles.Get(serial)?.IsHuman ?? false))`; `SerialHelper.IsMobile(serial)`.

**呼叫:**
- [`ClassicUO.Game.SerialHelper.IsMobile`](ZH-TW-Runtime-Helpers-6#helper-63ed1fa127b36fd3): `SerialHelper.IsMobile(serial)`.
- [`ClassicUO.Game.GameActions.Attack`](ZH-TW-Runtime-Helpers-B#helper-bae6455f81a15f1e): `Attack(world, serial)`.
- [`ClassicUO.Game.SerialHelper.IsItem`](ZH-TW-Runtime-Helpers-E#helper-e74b2c6236acd8dc): `SerialHelper.IsItem(serial)`.

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `action`

**來源:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:905`.

`public static void EmoteAction(string action)`

**結果:** `void`.

**呼叫:** `Socket.Send_EmoteAction`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public static void EmoteAction(string action)
        {
            Socket.Send_EmoteAction(action);
        }
```

<a id="helper-5c6fbbe504e8a953"></a>
## `ClassicUO.Game.GameActions.ReplyGump`

執行所示呼叫及狀態更新。

**參數:** `local`, `server`, `button`, `switches`, `entries`

**來源:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:705`.

`public static void ReplyGump(uint local, uint server, int button, uint[] switches = null, Tuple<ushort, string>[] entries = null)`

**結果:** `void`.

**呼叫:** `Socket.Send_GumpResponse`.

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `message`, `serial`

**來源:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:537`.

`public static void SayParty(string message, uint serial = 0)`

**結果:** `void`.

**呼叫:** `Socket.Send_PartyMessage`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public static void SayParty(string message, uint serial = 0)
        {
            Socket.Send_PartyMessage(message, serial);
        }
```

<a id="helper-5b9f824779189978"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`

執行所示呼叫及狀態更新。

**參數:** `price`, `type`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1275`.

`public void AllPrice(int price, int type)`

**結果:** `void`.

**呼叫:** `Invoke`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _manager.VendorPricer.Configure(price, type))`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _manager.VendorPricer.Configure(price, type))`. 多載候選：來源未確認實際選用哪個候選。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void AllPrice(int price, int type)

            => Invoke(() => _manager.VendorPricer.Configure(price, type));
```

<a id="helper-518f157dcd908488"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Attack`

執行所示呼叫及狀態更新。

**參數:** `id`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:781`.

`public void Attack(int id)`

**結果:** `void`.

**呼叫:** `Invoke`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.Attack(_world, (uint)id))`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.Attack(_world, (uint)id))`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.GameActions.Attack`](ZH-TW-Runtime-Helpers-B#helper-bae6455f81a15f1e): `GameActions.Attack(_world, (uint)id)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Attack(int id) => Invoke(() => GameActions.Attack(_world, (uint)id));
```

<a id="helper-5f9c3819d88f5ee7"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`

執行所示呼叫及狀態更新。

**參數:** `enabled`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:624`.

`public void CircleTrans(int enabled)`

**結果:** `void`.

**呼叫:** `Invoke`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (ProfileManager.CurrentProfile == null) { Error("UO.CircleTrans: no active profile"); return; } ProfileManager.CurrentProfile.UseCircleOfTransparency = enabled != 0; ProfileManager.SaveCurrentProfile(); })`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (ProfileManager.CurrentProfile == null) { Error("UO.CircleTrans: no active profile"); return; } ProfileManager.CurrentProfile.UseCircleOfTransparency = enabled != 0; ProfileManager.SaveCurrentProfile(); })`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](ZH-TW-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.CircleTrans: no active profile")`.
- [`ClassicUO.Configuration.ProfileManager.SaveCurrentProfile`](ZH-TW-Runtime-Helpers-9#helper-9be8ea55ee371758): `ProfileManager.SaveCurrentProfile()`.

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** 沒有參數。

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1959`.

`public void ClearJournalIgnore()`

**結果:** `void`.

**呼叫:** `Invoke`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(JournalManager.ClearYokoIgnoredText)`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(JournalManager.ClearYokoIgnoredText)`. 多載候選：來源未確認實際選用哪個候選。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void ClearJournalIgnore() => Invoke(JournalManager.ClearYokoIgnoredText);
```

<a id="helper-54e26b70a29761a4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`

執行所示呼叫及狀態更新。

**參數:** `index`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2878`.

`public void CloseSimpleGump(int index)`

**結果:** `void`.

**呼叫:** `Invoke`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { Gump gump = ResolveGumpUnsafe(index); CloseGumpUnsafe(gump); })`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { Gump gump = ResolveGumpUnsafe(index); CloseGumpUnsafe(gump); })`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveGumpUnsafe`](ZH-TW-Runtime-Helpers-6#helper-6be4382124394f57): `ResolveGumpUnsafe(index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseGumpUnsafe`](ZH-TW-Runtime-Helpers-8#helper-8f8f96c321639b24): `CloseGumpUnsafe(gump)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void CloseSimpleGump(int index) => Invoke(() =>

        {

            Gump gump = ResolveGumpUnsafe(index);

            CloseGumpUnsafe(gump);

        });
```

<a id="helper-5a0da395fbb9a763"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Descendants`

執行所示呼叫及狀態更新。

**參數:** `parent`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3926`.

`private static IEnumerable<Control> Descendants(Control parent)`

**結果:** `IEnumerable<Control>`.

**呼叫:** `Descendants`.

**條件:** `child.IsDisposed`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Descendants`](ZH-TW-Runtime-Helpers-5#helper-5a0da395fbb9a763): `Descendants(child)`.

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `action`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1676`.

`public void EmoteAction(string action)`

**結果:** `void`.

**呼叫:** `Invoke`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.EmoteAction(action ?? string.Empty))`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.EmoteAction(action ?? string.Empty))`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.GameActions.EmoteAction`](ZH-TW-Runtime-Helpers-5#helper-55d79fed3ee50496): `GameActions.EmoteAction(action ?? string.Empty)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void EmoteAction(string action) => Invoke(() => GameActions.EmoteAction(action ?? string.Empty));
```

<a id="helper-55a39ddd7420e4b6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`

回傳下列表達式的值。

**參數:** `id`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:329`.

`public int Exists(int id)`

**結果:** `int`.

**結果:** `Invoke(() => _world.Get((uint)id) != null ? 1 : 0)`.

**呼叫:** `Invoke`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Get((uint)id) != null ? 1 : 0)`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Get((uint)id) != null ? 1 : 0)`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.World.Get`](ZH-TW-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get((uint)id)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

<a id="helper-582252bb23cf93a0"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindList::MatchesPair`

檢查下列條件並回傳所示結果。

**參數:** `entity`, `priority`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2580`.

`bool MatchesPair(Entity entity, out int priority)`

**結果:** `bool`.

**結果:** `false`; `true`.

**呼叫:** `IsIgnored`.

**條件:** `entity == null || entity.IsDestroyed || IsIgnored(entity)`; `typeOk && colorOk`.

內部實作程式碼，不能作為獨立腳本執行。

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

回傳下列表達式的值。

**參數:** `number`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:247`.

`private ISessionTrade FindNumberedTrade(int number)`

**結果:** `ISessionTrade`.

**結果:** `number > 0 ? FindTrade(number - 1) : null`.

**呼叫:** `FindTrade`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindTrade`](ZH-TW-Runtime-Helpers-B#helper-bb9b4edebd52ec71): `FindTrade(number - 1)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
private ISessionTrade FindNumberedTrade(int number) => number > 0 ? FindTrade(number - 1) : null;
```

<a id="helper-5f7dd6e1f7fb49cb"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`

回傳下列表達式的值。

**參數:** 沒有參數。

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:161`.

`public int FireResistance`

**結果:** `int`.

**結果:** `Invoke(() => CurrentPlayer?.FireResistance ?? 0)`.

**呼叫:** `Invoke`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer?.FireResistance ?? 0)`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer?.FireResistance ?? 0)`. 多載候選：來源未確認實際選用哪個候選。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int FireResistance => Invoke(() => CurrentPlayer?.FireResistance ?? 0);
```

<a id="helper-5e623a5fe213fe14"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FunRunning`

回傳下列表達式的值。

**參數:** `subrutineName`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2719`.

`public bool FunRunning(string subrutineName)`

**結果:** `bool`.

**結果:** `procedure != null && _manager.IsRunning(procedure.Key)`.

**呼叫:** `_manager.FindProcedureByName`, `_manager.IsRunning`.

**呼叫:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.FindProcedureByName`](ZH-TW-Runtime-Helpers-B#helper-b7c6bac0fd0e772e): `_manager.FindProcedureByName(subrutineName)`.
- [`ClassicUO.Game.Managers.YokoInjectionManager.IsRunning`](ZH-TW-Runtime-Helpers-4#helper-48ca1c395b352c73): `_manager.IsRunning(procedure.Key)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public bool FunRunning(string subrutineName)

        {

            YokoProcedureInfo procedure = _manager.FindProcedureByName(subrutineName);

            return procedure != null && _manager.IsRunning(procedure.Key);

        }
```

<a id="helper-5f723db2a74adbab"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetActiveAbility`

回傳下列表達式的值。

**參數:** 沒有參數。

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2126`.

`public string GetActiveAbility()`

**結果:** `string`.

**呼叫:** `Invoke`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Player == null) return "0"; Ability ability = ((byte)_world.Player.PrimaryAbility & 0x80) != 0 ? _world.Player.PrimaryAbility : ((byte)_world.Player.SecondaryAbility & 0x80) != 0 ? _world.Player.SecondaryAbility : Ability.Invalid; int index = ((byte)ability & 0x7F) - 1; return index >= 0 && index < AbilityData.Abilities.Length ? AbilityData.Abilities[index].Name : "0"; })`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Player == null) return "0"; Ability ability = ((byte)_world.Player.PrimaryAbility & 0x80) != 0 ? _world.Player.PrimaryAbility : ((byte)_world.Player.SecondaryAbility & 0x80) != 0 ? _world.Player.SecondaryAbility : Ability.Invalid; int index = ((byte)ability & 0x7F) - 1; return index >= 0 && index < AbilityData.Abilities.Length ? AbilityData.Abilities[index].Name : "0"; })`. 多載候選：來源未確認實際選用哪個候選。

內部實作程式碼，不能作為獨立腳本執行。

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

回傳下列表達式的值。

**參數:** 沒有參數。

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:701`.

`public string[] GetContextMenu()`

**結果:** `string[]`.

**結果:** `Invoke(() => _world.ServerMenus.Context?.GetYokoItems() ?? Array.Empty<string>())`.

**呼叫:** `Invoke`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.ServerMenus.Context?.GetYokoItems() ?? Array.Empty<string>())`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.ServerMenus.Context?.GetYokoItems() ?? Array.Empty<string>())`. 多載候選：來源未確認實際選用哪個候選。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string[] GetContextMenu() => Invoke(() => _world.ServerMenus.Context?.GetYokoItems() ?? Array.Empty<string>());
```

<a id="helper-5b5b73bb7c444dbf"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems`

回傳下列表達式的值。

**參數:** 沒有參數。

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2268`.

`public int[] GetFoundItems()`

**結果:** `int[]`.

**結果:** `_foundItems.ToArray()`.

**呼叫:** `_foundItems.ToArray`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int[] GetFoundItems() => _foundItems.ToArray();
```

<a id="helper-5cb77a1da579a5be"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetObjectInfoText`

回傳下列表達式的值。

**參數:** `id`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:999`.

`public string GetObjectInfoText(int id)`

**結果:** `string`.

**呼叫:** `Invoke`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { uint serial = unchecked((uint)id); if (_world.Get(serial) is not Entity entity || entity.IsDestroyed) return $"UO.Info: object is unavailable: 0x{serial:X8}"; string result = FormatObjectInfo(entity); OpenInteractiveInfoGump("C# Object Information", result); return result; })`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { uint serial = unchecked((uint)id); if (_world.Get(serial) is not Entity entity || entity.IsDestroyed) return $"UO.Info: object is unavailable: 0x{serial:X8}"; string result = FormatObjectInfo(entity); OpenInteractiveInfoGump("C# Object Information", result); return result; })`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.World.Get`](ZH-TW-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FormatObjectInfo`](ZH-TW-Runtime-Helpers-4#helper-497af8d342ce4659): `FormatObjectInfo(entity)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenInteractiveInfoGump`](ZH-TW-Runtime-Helpers-2#helper-263734bf178089ea): `OpenInteractiveInfoGump("C# Object Information", result)`.

內部實作程式碼，不能作為獨立腳本執行。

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

檢查下列條件並回傳所示結果。

**參數:** `serial`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:704`.

`public string GetProfile(int serial)`

**結果:** `string`.

**結果:** `text`; `string.Empty`.

**呼叫:** `Invoke`, `DateTime.UtcNow.AddSeconds`, `Wait`, `Error`.

**條件:** `text != null`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.RequestProfile((uint)serial))`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.RequestProfile((uint)serial))`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.GameActions.RequestProfile`](ZH-TW-Runtime-Helpers-D#helper-d38a929564a1192d): `GameActions.RequestProfile((uint)serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.CharacterPanels.Profile((uint)serial)?.CurrentText)`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.CharacterPanels.Profile((uint)serial)?.CurrentText)`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](ZH-TW-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `Wait(25)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](ZH-TW-Runtime-Helpers-7#helper-7643275ba2824145): `Error($"UO.GetProfile: no profile response for 0x{serial:X8}")`.

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `id`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2704`.

`public void Ignore(int id)`

**結果:** `void`.

**呼叫:** `State.IgnoredSerials.Add`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Ignore(int id) => State.IgnoredSerials.Add(id);
```

<a id="helper-5a85861b5f11b03a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsGroundFindContainer`

回傳下列表達式的值。

**參數:** `containerId`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3762`.

`private static bool IsGroundFindContainer(int containerId)`

**結果:** `bool`.

**結果:** `containerId == 1`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
private static bool IsGroundFindContainer(int containerId) => containerId == 1;
```

<a id="helper-51970045b9265b56"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMineTile`

回傳下列表達式的值。

**參數:** `x`, `y`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:663`.

`public int IsMineTile(int x, int y)`

**結果:** `int`.

**呼叫:** `Invoke`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => AnyTileAt(x, y, tile => tile is Static or Multi && (StaticFilters.IsRock(tile.Graphic) || TileName(tile).IndexOf("cave", StringComparison.OrdinalIgnoreCase) >= 0 || TileName(tile).IndexOf("mountain", StringComparison.OrdinalIgnoreCase) >= 0 || TileName(tile).IndexOf("rock", StringComparison.OrdinalIgnoreCase) >= 0)) ? 1 : 0)`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => AnyTileAt(x, y, tile => tile is Static or Multi && (StaticFilters.IsRock(tile.Graphic) || TileName(tile).IndexOf("cave", StringComparison.OrdinalIgnoreCase) >= 0 || TileName(tile).IndexOf("mountain", StringComparison.OrdinalIgnoreCase) >= 0 || TileName(tile).IndexOf("rock", StringComparison.OrdinalIgnoreCase) >= 0)) ? 1 : 0)`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AnyTileAt`](ZH-TW-Runtime-Helpers-4#helper-42378e27d1bdc949): `AnyTileAt(x, y, tile => tile is Static or Multi && (StaticFilters.IsRock(tile.Graphic) || TileName(tile).IndexOf("cave", StringComparison.OrdinalIgnoreCase) >= 0 || TileName(tile).IndexOf("mountain", StringComparison.OrdinalIgnoreCase) >= 0 || TileName(tile).IndexOf("rock", StringComparison.OrdinalIgnoreCase) >= 0))`.
- [`ClassicUO.Game.Data.StaticFilters.IsRock`](ZH-TW-Runtime-Helpers-D#helper-dd5483631a788ad7): `StaticFilters.IsRock(tile.Graphic)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TileName`](ZH-TW-Runtime-Helpers-B#helper-b85361e4a1cc0fe4): `TileName(tile)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int IsMineTile(int x, int y) => Invoke(() => AnyTileAt(x, y, tile =>

            tile is Static or Multi && (StaticFilters.IsRock(tile.Graphic)

                || TileName(tile).IndexOf("cave", StringComparison.OrdinalIgnoreCase) >= 0

                || TileName(tile).IndexOf("mountain", StringComparison.OrdinalIgnoreCase) >= 0

                || TileName(tile).IndexOf("rock", StringComparison.OrdinalIgnoreCase) >= 0)) ? 1 : 0);
```

<a id="helper-52d28ee1e9bb909e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalTextType`

回傳下列表達式的值。

**參數:** `index`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1975`.

`public int JournalTextType(int index)`

**結果:** `int`.

**結果:** `GetJournalEntry(index) is JournalEntry entry ? (int)entry.TextType : 0`.

**呼叫:** `GetJournalEntry`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalEntry`](ZH-TW-Runtime-Helpers-0#helper-069b2f817f2b56ea): `GetJournalEntry(index)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int JournalTextType(int index) => GetJournalEntry(index) is JournalEntry entry ? (int)entry.TextType : 0;
```

<a id="helper-5dfb6d70b2500a05"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalTimestamp`

回傳下列表達式的值。

**參數:** `index`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1971`.

`public double JournalTimestamp(int index)`

**結果:** `double`.

**結果:** `GetJournalEntry(index) is JournalEntry entry ? entry.Time.ToOADate() : 0d`.

**呼叫:** `GetJournalEntry`, `entry.Time.ToOADate`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalEntry`](ZH-TW-Runtime-Helpers-0#helper-069b2f817f2b56ea): `GetJournalEntry(index)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public double JournalTimestamp(int index) => GetJournalEntry(index) is JournalEntry entry ? entry.Time.ToOADate() : 0d;
```

<a id="helper-5e8a900043d0a164"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LDblClick`

執行所示呼叫及狀態更新。

**參數:** `x`, `y`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1369`.

`public void LDblClick(int x, int y)`

**結果:** `void`.

**呼叫:** `Invoke`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { WarpMouse(x, y); MouseButton(0x0002, 0x0004); MouseButton(0x0002, 0x0004); })`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { WarpMouse(x, y); MouseButton(0x0002, 0x0004); MouseButton(0x0002, 0x0004); })`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarpMouse`](ZH-TW-Runtime-Helpers-0#helper-0e0bf4a306794619): `WarpMouse(x, y)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MouseButton`](ZH-TW-Runtime-Helpers-1#helper-1914c007988b35a2): `MouseButton(0x0002, 0x0004)`.

內部實作程式碼，不能作為獨立腳本執行。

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

回傳下列表達式的值。

**參數:** 沒有參數。

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:147`.

`public int LastAttack`

**結果:** `int`.

**結果:** `Invoke(() => (int)_world.TargetManager.LastAttack)`.

**呼叫:** `Invoke`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (int)_world.TargetManager.LastAttack)`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (int)_world.TargetManager.LastAttack)`. 多載候選：來源未確認實際選用哪個候選。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int LastAttack => Invoke(() => (int)_world.TargetManager.LastAttack);
```

<a id="helper-5cac47b67425f76b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuHookPresent`

回傳下列表達式的值。

**參數:** 沒有參數。

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:685`.

`public int MenuHookPresent()`

**結果:** `int`.

**結果:** `_manager.HasMenuHooks ? 1 : 0`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int MenuHookPresent() => _manager.HasMenuHooks ? 1 : 0;
```

<a id="helper-51e2f2df2f86bdb0"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Move`

回傳下列表達式的值。

**參數:** 沒有參數。

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3281`.

`public int Move()`

**結果:** `int`.

**結果:** `IsMoving()`.

**呼叫:** `IsMoving`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMoving`](ZH-TW-Runtime-Helpers-F#helper-f441b7694ce5c2a7): `IsMoving()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Move() => IsMoving();
```

<a id="helper-567c42d9e71b0547"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyRemove`

執行所示呼叫及狀態更新。

**參數:** `serial`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1540`.

`public void PartyRemove(int serial)`

**結果:** `void`.

**呼叫:** `Invoke`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.RequestPartyRemoveMember((uint)serial))`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.RequestPartyRemoveMember((uint)serial))`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.GameActions.RequestPartyRemoveMember`](ZH-TW-Runtime-Helpers-B#helper-b12446f8fb4564b0): `GameActions.RequestPartyRemoveMember((uint)serial)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void PartyRemove(int serial) => Invoke(() => GameActions.RequestPartyRemoveMember((uint)serial));
```

<a id="helper-5b4dd54cb4f3c7c1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartySay`

執行所示呼叫及狀態更新。

**參數:** `message`, `serial`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1534`.

`public void PartySay(string message, int serial)`

**結果:** `void`.

**呼叫:** `Invoke`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.SayParty(message ?? string.Empty, (uint)serial))`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.SayParty(message ?? string.Empty, (uint)serial))`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.GameActions.SayParty`](ZH-TW-Runtime-Helpers-5#helper-5b3960c810517ffd): `GameActions.SayParty(message ?? string.Empty, (uint)serial)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void PartySay(string message, int serial) => Invoke(() => GameActions.SayParty(message ?? string.Empty, (uint)serial));
```

<a id="helper-5a0d392521ac4227"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequireGameInput`

檢查下列條件並回傳所示結果。

**參數:** 沒有參數。

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3994`.

`private static GameController RequireGameInput()`

**結果:** `GameController`.

**結果:** `game`.

**呼叫:** `RequireGameView`, `SDL3.SDL.SDL_GetWindowFlags`.

**條件:** `(SDL3.SDL.SDL_GetWindowFlags(game.Window.Handle) & SDL3.SDL.SDL_WindowFlags.SDL_WINDOW_INPUT_FOCUS) == 0`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequireGameView`](ZH-TW-Runtime-Helpers-3#helper-33453f381be53e7c): `RequireGameView("Keyboard/mouse input")`.

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** 沒有參數。

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3670`.

`public void SaveConfig()`

**結果:** `void`.

**呼叫:** `Invoke`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(ProfileManager.SaveCurrentProfile)`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(ProfileManager.SaveCurrentProfile)`. 多載候選：來源未確認實際選用哪個候選。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void SaveConfig() => Invoke(ProfileManager.SaveCurrentProfile);
```

<a id="helper-52a91cc86def7a37"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetEasyUO`

執行所示呼叫及狀態更新。

**參數:** `number`, `value`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3116`.

`public void SetEasyUO(int number, string value)`

**結果:** `void`.

**呼叫:** `OperatingSystem.IsWindows`, `Error`, `Registry.CurrentUser.CreateSubKey`, `key.SetValue`, `number.ToString`.

**條件:** `!OperatingSystem.IsWindows()`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](ZH-TW-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.SetEasyUO is available only on Windows")`.

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `index`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1976`.

`public void SetJournalLine(int index)`

**結果:** `void`.

**呼叫:** `Math.Max`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void SetJournalLine(int index) => _journalLine = Math.Max(0, index);
```

<a id="helper-5ff537eb0063d9d2"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`

執行所示呼叫及狀態更新。

**參數:** `runMount`, `runUnmount`, `walkMount`, `walkUnmount`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:205`.

`public void SetMovementTimers(int runMount, int runUnmount, int walkMount, int walkUnmount)`

**結果:** `void`.

**呼叫:** `Invoke`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => MovementSpeed.ConfigureYokoMovementTimers(runMount, runUnmount, walkMount, walkUnmount))`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => MovementSpeed.ConfigureYokoMovementTimers(runMount, runUnmount, walkMount, walkUnmount))`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Data.MovementSpeed.ConfigureYokoMovementTimers`](ZH-TW-Runtime-Helpers-1#helper-1c1bad9e4453edef): `MovementSpeed.ConfigureYokoMovementTimers(runMount, runUnmount, walkMount, walkUnmount)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void SetMovementTimers(int runMount, int runUnmount, int walkMount, int walkUnmount) => Invoke(() =>

            MovementSpeed.ConfigureYokoMovementTimers(runMount, runUnmount, walkMount, walkUnmount));
```

<a id="helper-5ddb2300bf4f8b93"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReconnectSelection`

執行所示呼叫及狀態更新。

**參數:** `shardName`, `characterName`, `useAtEveryConnect`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:467`.

`public void SetReconnectSelection(string shardName, string characterName, int useAtEveryConnect)`

**結果:** `void`.

**呼叫:** `Invoke`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.SessionControl is { } session) { session.SetReconnectSelection(shardName, characterName, useAtEveryConnect != 0); return; } if (!string.IsNullOrWhiteSpace(shardName)) { Settings.GlobalSettings.LastServerName = shardName.Trim(); Settings.GlobalSettings.Save(); } if (!string.IsNullOrWhiteSpace(characterName)) { LastCharacterManager.OverrideLastCharacter( characterName.Trim(), useAtEveryConnect == 0 ); } })`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.SessionControl is { } session) { session.SetReconnectSelection(shardName, characterName, useAtEveryConnect != 0); return; } if (!string.IsNullOrWhiteSpace(shardName)) { Settings.GlobalSettings.LastServerName = shardName.Trim(); Settings.GlobalSettings.Save(); } if (!string.IsNullOrWhiteSpace(characterName)) { LastCharacterManager.OverrideLastCharacter( characterName.Trim(), useAtEveryConnect == 0 ); } })`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.LastCharacterManager.OverrideLastCharacter`](ZH-TW-Runtime-Helpers-7#helper-7f3960604d6a8f53): `LastCharacterManager.OverrideLastCharacter( characterName.Trim(), useAtEveryConnect == 0 )`.

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `enabled`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3653`.

`public void SetWeatherFilter(int enabled)`

**結果:** `void`.

**呼叫:** `Invoke`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _manager.SetWeatherFilter(enabled != 0))`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _manager.SetWeatherFilter(enabled != 0))`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.YokoInjectionManager.SetWeatherFilter`](ZH-TW-Runtime-Helpers-1#helper-17c871c6a619c00c): `_manager.SetWeatherFilter(enabled != 0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void SetWeatherFilter(int enabled) => Invoke(() => _manager.SetWeatherFilter(enabled != 0));
```

<a id="helper-5684d2f5dc1b72c2"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`

回傳下列表達式的值。

**參數:** 沒有參數。

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:173`.

`public string ShardName`

**結果:** `string`.

**結果:** `Invoke(() => _world.ServerName ?? string.Empty)`.

**呼叫:** `Invoke`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.ServerName ?? string.Empty)`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.ServerName ?? string.Empty)`. 多載候選：來源未確認實際選用哪個候選。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string ShardName => Invoke(() => _world.ServerName ?? string.Empty);
```

<a id="helper-563d21afbbedb0dc"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowGumpListInspector`

回傳下列表達式的值。

**參數:** 沒有參數。

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3084`.

`public int ShowGumpListInspector()`

**結果:** `int`.

**呼叫:** `Invoke`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { List<Gump> gumps = ServerGumpsUnsafe(); var document = new StringBuilder(); document.AppendLine("_____ Active Server Gumps _____"); document.AppendLine($"Count={gumps.Count}"); document.AppendLine(); for (int index = 0; index < gumps.Count; index++) { Gump gump = gumps[index]; document.AppendLine($"[{index}] GumpID=0x{gump.ServerSerial:X8} Serial=0x{gump.LocalSerial:X8} " + $"X={gump.X} Y={gump.Y} Size={gump.Width}x{gump.Height} Page={gump.ActivePage} " + $"Controls={Descendants(gump).Count()}"); } // InfoGumps is likewise an explicit UI command and must open from // scripts/AutoLoad as well as chat/macro interactive runtimes. _infoGumpOpener(_world, "C# Active Gumps", document.ToString()); return gumps.Count; })`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { List<Gump> gumps = ServerGumpsUnsafe(); var document = new StringBuilder(); document.AppendLine("_____ Active Server Gumps _____"); document.AppendLine($"Count={gumps.Count}"); document.AppendLine(); for (int index = 0; index < gumps.Count; index++) { Gump gump = gumps[index]; document.AppendLine($"[{index}] GumpID=0x{gump.ServerSerial:X8} Serial=0x{gump.LocalSerial:X8} " + $"X={gump.X} Y={gump.Y} Size={gump.Width}x{gump.Height} Page={gump.ActivePage} " + $"Controls={Descendants(gump).Count()}"); } // InfoGumps is likewise an explicit UI command and must open from // scripts/AutoLoad as well as chat/macro interactive runtimes. _infoGumpOpener(_world, "C# Active Gumps", document.ToString()); return gumps.Count; })`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`](ZH-TW-Runtime-Helpers-A#helper-a57b7cbc80e78733): `ServerGumpsUnsafe()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Descendants`](ZH-TW-Runtime-Helpers-5#helper-5a0da395fbb9a763): `Descendants(gump)`.

內部實作程式碼，不能作為獨立腳本執行。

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

回傳下列表達式的值。

**參數:** `skillId`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2086`.

`public int SkillLockVal(int skillId)`

**結果:** `int`.

**呼叫:** `Invoke`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { int index = skillId - 1; return _world.Player?.Skills != null && index >= 0 && index < _world.Player.Skills.Length ? (int)_world.Player.Skills[index].Lock : -1; })`. 多載候選：來源未確認實際選用哪個候選。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { int index = skillId - 1; return _world.Player?.Skills != null && index >= 0 && index < _world.Player.Skills.Length ? (int)_world.Player.Skills[index].Lock : -1; })`. 多載候選：來源未確認實際選用哪個候選。

內部實作程式碼，不能作為獨立腳本執行。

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

檢查下列條件並回傳所示結果。

**參數:** `layer`, `id`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2008`.

`private int TryEquipItem(int layer, int id)`

**結果:** `int`.

**結果:** `_world.ItemHold.Dropped ? 1 : 0`; `0`.

**呼叫:** `_world.Items.Get`, `ReferenceEquals`, `GameActions.PickUp`, `GameActions.Equip`.

**條件:** `_world.InGame && NetClient.Socket.IsConnected && ReferenceEquals(Client.UO?.World, _world)

                && item != null && !item.IsDestroyed && layer > 0 && layer <= (int)Layer.Bank

                && item.ItemData.IsWearable && item.ItemData.Layer == layer

                && GameActions.PickUp(_world, item.Serial, 0, 0, item.Amount)`.

內部實作程式碼，不能作為獨立腳本執行。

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

回傳下列表達式的值。

**參數:** 沒有參數。

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:2819`.

`internal int[] GetScriptsList()`

**結果:** `int[]`.

**結果:** `Enumerable.Range(0, GetScriptsCount()).ToArray()`.

**呼叫:** `Enumerable.Range(0, GetScriptsCount()).ToArray`, `Enumerable.Range`, `GetScriptsCount`.

**呼叫:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.GetScriptsCount`](ZH-TW-Runtime-Helpers-F#helper-fa91d65ed671e3f8): `GetScriptsCount()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
internal int[] GetScriptsList() => Enumerable.Range(0, GetScriptsCount()).ToArray();
```

<a id="helper-5a80738326fc1656"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.RunningScripts`

回傳下列表達式的值。

**參數:** 沒有參數。

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:2805`.

`private YokoRunningScript[] RunningScripts()`

**結果:** `YokoRunningScript[]`.

**呼叫:** `_running.Values
            .Where(script => !script.Cancellation.IsCancellationRequested)
            .OrderBy(script => script.Sequence)
            .ToArray`, `_running.Values
            .Where(script => !script.Cancellation.IsCancellationRequested)
            .OrderBy`, `_running.Values
            .Where`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
private YokoRunningScript[] RunningScripts() => _running.Values
            .Where(script => !script.Cancellation.IsCancellationRequested)
            .OrderBy(script => script.Sequence)
            .ToArray();
```

<a id="helper-5a06539c0d471ef3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ApiParameterExists`

檢查下列條件並回傳所示結果。

**參數:** `name`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5191`.

`public int ApiParameterExists(string name)`

**結果:** `int`.

**結果:** `0`; `1`; `metadata.IntrinsicVariableExists(value) ? 1 : 0`.

**呼叫:** `(name ?? string.Empty).Trim`, `Metadata.ShortcutVariables.Any`, `metadata.IntrinsicVariableExists`.

**條件:** `value.Length == 0`; `Metadata.ShortcutVariables.Any(item => item.Equals(value, StringComparison.OrdinalIgnoreCase))`.

**呼叫:**
- [`InjectionScript.Runtime.Metadata.IntrinsicVariableExists`](ZH-TW-Runtime-Helpers-B#helper-b2372a7e4d1be25e): `metadata.IntrinsicVariableExists(value)`.

內部實作程式碼，不能作為獨立腳本執行。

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

檢查下列條件並回傳所示結果。

**參數:** `items`, `equip`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5611`.

`private int ChangeEquipmentItems(int[] items, bool equip)`

**結果:** `int`.

**結果:** `success ? 1 : 0`.

**呼叫:** `actions.EquipItem`, `actions.UnequipItem`, `bridge.GetLayer`, `bridge.Equip`, `bridge.ObjAtLayer`, `bridge.Unequip`, `injectionApi.Wait`.

**條件:** `bridge is IApiEquipmentActions actions`; `accepted != 0 && i + 1 < items.Length && state.DressSpeed > 0`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLayer`](ZH-TW-Runtime-Helpers-A#helper-a622243a4c42b56c): `bridge.GetLayer(item)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](ZH-TW-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(layer, item)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer`](ZH-TW-Runtime-Helpers-D#helper-dc85d6b7f60a5bbd): `bridge.ObjAtLayer(layer)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unequip`](ZH-TW-Runtime-Helpers-F#helper-f94cf662ee168973): `bridge.Unequip(layer)`.
- [`InjectionScript.Runtime.InjectionApi.Wait`](ZH-TW-Runtime-Helpers-D#helper-de2029192bb5e4e4): `injectionApi.Wait(state.DressSpeed)`.

內部實作程式碼，不能作為獨立腳本執行。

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

回傳下列表達式的值。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3746`.

`public int CheckLag()`

**結果:** `int`.

**結果:** `bridge.CheckLag(10_000)`.

**呼叫:** `bridge.CheckLag`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](ZH-TW-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(10_000)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int CheckLag() => bridge.CheckLag(10_000);
```

<a id="helper-5728cbe63315896a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ColorPrint`

執行所示呼叫及狀態更新。

**參數:** `color`, `msg`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5335`.

`public void ColorPrint(InjectionValue color, InjectionValue msg)`

**結果:** `void`.

**呼叫:** `bridge.Print`, `NumberConversions.ToInt`, `msg.ToString`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](ZH-TW-Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(NumberConversions.ToInt(color), msg.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void ColorPrint(InjectionValue color, InjectionValue msg) => bridge.Print(NumberConversions.ToInt(color), msg.ToString());
```

<a id="helper-50412d5dfdef672e"></a>
## `InjectionScript.Runtime.InjectionApiUO.CombineMask`

檢查下列條件並回傳所示結果。

**參數:** `values`, `startIndex`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5020`.

`private static InjectionValue CombineMask(InjectionValue[] values, int startIndex)`

**結果:** `InjectionValue`.

**結果:** `InjectionValue.MinusOne`; `values[startIndex]`; `new InjectionValue(combined.ToArray())`.

**呼叫:** `combined.AddRange`, `combined.Add`, `combined.ToArray`.

**條件:** `values == null || startIndex >= values.Length`; `values.Length == startIndex + 1`; `values[index].Kind == InjectionValueKind.Array`.

內部實作程式碼，不能作為獨立腳本執行。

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

檢查下列條件並回傳所示結果。

**參數:** `values`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3403`.

`private string CompactFindList(InjectionValue[] values)`

**結果:** `string`.

**結果:** `string.Empty`; `serial != 0 ? NumberConversions.ToHex(serial) : string.Empty`.

**呼叫:** `list.ToString`, `state.LegacyLists.TryGetValue`, `stored.Split`, `parts[0].Equals`, `AddEntry`, `(list.ToString() ?? string.Empty).Split(new[] { '|', ',', ';', ' ' }, StringSplitOptions.RemoveEmptyEntries)

                        .Select`, `(list.ToString() ?? string.Empty).Split`, `ConvertContainer`.

**條件:** `values == null || values.Length < 1 || values.Length > 7`; `list.Kind == InjectionValueKind.String`; `state.LegacyLists.TryGetValue("AddFindList", out List<string> storedEntries)`; `parts.Length < 2 || !parts[0].Equals(listName, StringComparison.OrdinalIgnoreCase)`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ZH-TW-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(typeValue)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(colorValue)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `list.ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindList::AddEntry`](ZH-TW-Runtime-Helpers-D#helper-da4d05de92803668): `AddEntry(new InjectionValue(parts[1]), new InjectionValue(parts.Length > 2 ? parts[2] : "-1"))`.
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindList::AddEntry`](ZH-TW-Runtime-Helpers-D#helper-da4d05de92803668): `AddEntry(entry, new InjectionValue(-1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](ZH-TW-Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactDistance`](ZH-TW-Runtime-Helpers-6#helper-6cd9bbd8eee52d89): `ResolveCompactDistance(values[2])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](ZH-TW-Runtime-Helpers-1#helper-1ba1e391c6a41b97): `bridge.GetFindDistance()`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](ZH-TW-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactMaxZ`](ZH-TW-Runtime-Helpers-7#helper-7bea7bf982fd78fc): `ResolveCompactMaxZ(values[5])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](ZH-TW-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](ZH-TW-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[6])`.
- [`InjectionScript.Runtime.InjectionApiUO.ParseIntMask`](ZH-TW-Runtime-Helpers-9#helper-9eabe297db8b5e65): `ParseIntMask(notorietyValue)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindList`](ZH-TW-Runtime-Helpers-C#helper-cbde2da085cee5c8): `bridge.FindList(types.ToArray(), colors.ToArray(), container, distance, notorieties, nearest, maxZ, includeIgnored)`.
- [`InjectionScript.Runtime.NumberConversions.ToHex`](ZH-TW-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(serial)`.

內部實作程式碼，不能作為獨立腳本執行。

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

完整程式碼位於來源檔案，下方為精確節錄。

<a id="helper-5b5a72940cbed222"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactFindMan`

檢查下列條件並回傳所示結果。

**參數:** `values`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4934`.

`private int CompactFindMan(InjectionValue[] values)`

**結果:** `int`.

**結果:** `mobiles.FirstOrDefault()`.

**呼叫:** `ResolveCompactDistance`, `bridge.GetFindDistance`, `ToBoolean`, `ResolveCompactMaxZ`, `bridge.GetFindVertical`, `NumberConversions.ToInt`, `FilterMobiles`, `mobiles.OrderBy(id => bridge.GetDistance(id)).ThenBy`.

**條件:** `nearest`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactDistance`](ZH-TW-Runtime-Helpers-6#helper-6cd9bbd8eee52d89): `ResolveCompactDistance(values[1])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](ZH-TW-Runtime-Helpers-1#helper-1ba1e391c6a41b97): `bridge.GetFindDistance()`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](ZH-TW-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactMaxZ`](ZH-TW-Runtime-Helpers-7#helper-7bea7bf982fd78fc): `ResolveCompactMaxZ(values[3])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](ZH-TW-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[5])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](ZH-TW-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[6])`.
- [`InjectionScript.Runtime.InjectionApiUO.FilterMobiles`](ZH-TW-Runtime-Helpers-0#helper-072b21f0062ab0b3): `FilterMobiles(distance, notoriety, body, maxZ, color, includeSelf)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](ZH-TW-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(id)`.

內部實作程式碼，不能作為獨立腳本執行。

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

檢查下列條件並回傳所示結果。

**參數:** `values`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5295`.

`private int CompactLaunch(InjectionValue[] values)`

**結果:** `int`.

**結果:** `0`; `bridge.Launch(fileName, parameters, workingDirectory, hidden)`.

**呼叫:** `values[0].ToString`, `.Trim`, `SystemMessage`, `values[1].ToString`, `values[2].ToString`, `ToBoolean`, `bridge.Launch`.

**條件:** `values == null || values.Length == 0 || values.Length > 4`; `fileName.Length == 0`; `workingDirectory.Length == 0`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `values[0].ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.Launch: file is empty.")`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `values[1].ToString()`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `values[2].ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](ZH-TW-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[3])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Launch`](ZH-TW-Runtime-Helpers-A#helper-a680f3457fe26ed6): `bridge.Launch(fileName, parameters, workingDirectory, hidden)`.

內部實作程式碼，不能作為獨立腳本執行。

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

檢查下列條件並回傳所示結果。

**參數:** `values`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4481`.

`private int CompactMoveItem(InjectionValue[] values)`

**結果:** `int`.

**結果:** `0`; `requestResult`; `1`.

**呼叫:** `GetObject`, `NumberConversions.ToInt`, `ConvertMoveDestination`, `bridge.GetX`, `bridge.GetY`, `bridge.GetZ`, `Math.Max`, `ToBoolean`.

**條件:** `values == null || values.Length == 0 || values.Length > 8`; `id == 0`; `useCoordinateRoute`; `!MoveItemChecked(id, amount, targetContainer, x, y, z)`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertMoveDestination`](ZH-TW-Runtime-Helpers-6#helper-6ce6cdfa7c2b072f): `ConvertMoveDestination(values[2])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[3])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](ZH-TW-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[4])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ZH-TW-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[5])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](ZH-TW-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[6])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](ZH-TW-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[7])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity`](ZH-TW-Runtime-Helpers-0#helper-0d54b184a9e6f7a0): `bridge.GetQuantity(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.MoveItemChecked`](ZH-TW-Runtime-Helpers-6#helper-657b552e86f9f9cf): `MoveItemChecked(id, amount, targetContainer, x, y, z)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItem`](ZH-TW-Runtime-Helpers-4#helper-4f578f760acfda3b): `bridge.MoveItem(id, amount, targetContainer)`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitForMoveConfirmation`](ZH-TW-Runtime-Helpers-A#helper-a3843a800423009d): `WaitForMoveConfirmation(id, originalQuantity, expectedMoved, targetContainer, useCoordinateRoute, x, y, z, timeout)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"UO.MoveItem: no server/world confirmation within {timeout} ms.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](ZH-TW-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

內部實作程式碼，不能作為獨立腳本執行。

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

完整程式碼位於來源檔案，下方為精確節錄。

<a id="helper-550a8aec63d29d04"></a>
## `InjectionScript.Runtime.InjectionApiUO.Drag`

回傳下列表達式的值。

**參數:** `id`, `amount`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5244`.

`public int Drag(InjectionValue id, InjectionValue amount)`

**結果:** `int`.

**結果:** `Drag(id, amount, InjectionValue.Zero)`.

**呼叫:** `Drag`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](ZH-TW-Runtime-Helpers-F#helper-f319dd5066d7e4f9): `Drag(id, amount, InjectionValue.Zero)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id, InjectionValue amount) => Drag(id, amount, InjectionValue.Zero);
```

<a id="helper-59f52b31d7b0a0c0"></a>
## `InjectionScript.Runtime.InjectionApiUO.EncodeRecordingText`

回傳下列表達式的值。

**參數:** `value`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2797`.

`private static string EncodeRecordingText(string value)`

**結果:** `string`.

**結果:** `Convert.ToBase64String(Encoding.UTF8.GetBytes(value ?? string.Empty))`.

**呼叫:** `Convert.ToBase64String`, `Encoding.UTF8.GetBytes`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
private static string EncodeRecordingText(string value)

            => Convert.ToBase64String(Encoding.UTF8.GetBytes(value ?? string.Empty));
```

<a id="helper-579aec939d22a9b8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1793`.

**結果:** `InjectionValue.Unit`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetHeader`](ZH-TW-Runtime-Helpers-4#helper-49eba810446d32e3): `bridge.BookSetHeader(state.BookTitle, state.BookAuthor)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "booksetheader":

                    state.BookTitle = Text(0);

                    state.BookAuthor = Text(1);

                    bridge.BookSetHeader(state.BookTitle, state.BookAuthor);

                    return InjectionValue.Unit;
```

<a id="helper-5d0fb477b04eb64e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1639`.

**結果:** `InjectionValue.Unit`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMenuHooks`](ZH-TW-Runtime-Helpers-4#helper-4093f957f4a9f620): `bridge.ClearMenuHooks()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "cancelallmenuhooks": bridge.ClearMenuHooks(); return InjectionValue.Unit;
```

<a id="helper-55c3395fc29a09fc"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2032`.

**結果:** `InjectionValue.Unit`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearChatUserIgnore`](ZH-TW-Runtime-Helpers-D#helper-df67821e71bcc138): `bridge.ClearChatUserIgnore()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clearchatuserignore": bridge.ClearChatUserIgnore(); return InjectionValue.Unit;
```

<a id="helper-5cd902a7b12af474"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1775`.

**結果:** `InjectionValue.Unit`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearUserStatics`](ZH-TW-Runtime-Helpers-2#helper-2d31e6881aa2ee90): `bridge.ClearUserStatics()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clearuserstatics": state.UserStatics.Clear(); bridge.ClearUserStatics(); return InjectionValue.Unit;
```

<a id="helper-54c7b278180982ba"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1498`.

**結果:** `new InjectionValue(bridge.ColdResistance)`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](ZH-TW-Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "coldresist": return new InjectionValue(bridge.ColdResistance);
```

<a id="helper-574baa3a98f5d093"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1987`.

**結果:** `new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."))`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](ZH-TW-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "dresssavedset":

                case "equipdressset": return new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."));
```

<a id="helper-5cc810478c26d940"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1477`.

`new []`

**結果:** `[]`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindTypes`](ZH-TW-Runtime-Helpers-3#helper-3e7af55ca025133f): `bridge.FindTypes(arguments[0].Kind == InjectionValueKind.Array ? arguments[0].Array.Select(ResolveType).ToArray() : new[] { ResolveType(arguments[0]) }, ArrayArg(1), searchContainers.Select(ConvertClientSearchContainer).ToArray(), Arg(3) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ZH-TW-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](ZH-TW-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.

內部實作程式碼，不能作為獨立腳本執行。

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

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2014`.

**結果:** `StringArray(bridge.GetCharactersForCurrentShard())`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](ZH-TW-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetCharactersForCurrentShard())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetCharactersForCurrentShard`](ZH-TW-Runtime-Helpers-B#helper-b37c85b903c71b6b): `bridge.GetCharactersForCurrentShard()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "getcharslistforshard": return StringArray(bridge.GetCharactersForCurrentShard());
```

<a id="helper-5b1e5fe065df28d0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1595`.

**結果:** `StringArray(bridge.GetContextMenu())`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](ZH-TW-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetContextMenu())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContextMenu`](ZH-TW-Runtime-Helpers-5#helper-5aa8284336e1c877): `bridge.GetContextMenu()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "getcontextmenu": return StringArray(bridge.GetContextMenu());
```

<a id="helper-56dd19f7eb9ad0df"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1246`.

**結果:** `new InjectionValue(bridge.GetDistance(Arg(0)))`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](ZH-TW-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "getdistance": return new InjectionValue(bridge.GetDistance(Arg(0)));
```

<a id="helper-5f176945d5e54cda"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1848`.

**結果:** `BuildTileData(0, Arg(0))`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.BuildTileData`](ZH-TW-Runtime-Helpers-A#helper-aead358980b7fa11): `BuildTileData(0, Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "getlandtiledata":

                    return BuildTileData(0, Arg(0));
```

<a id="helper-58ffa8c0595d94bd"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1454`.

**結果:** `new InjectionValue(bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2)).Length / 3)`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](ZH-TW-Runtime-Helpers-D#helper-dd71c8c75041b3cd): `bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "getlayercount":

                    // Stealth's deprecated GetLayerCount(X,Y,WorldNum) is the

                    // number of static records at a map cell.  The portable

                    // bridge returns each record as Graphic/Z/Hue triples.

                    return new InjectionValue(bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2)).Length / 3);
```

<a id="helper-58cc05a6e2682fcf"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1572`.

**結果:** `new InjectionValue(bridge.GetQuantity(Arg(0)))`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity`](ZH-TW-Runtime-Helpers-0#helper-0d54b184a9e6f7a0): `bridge.GetQuantity(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "getquantity": return new InjectionValue(bridge.GetQuantity(Arg(0)));
```

<a id="helper-55dc4f0a1c9aac86"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1452`.

**結果:** `new InjectionValue(bridge.GetQuestArrow().Select(value => new InjectionValue(value)).ToArray())`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuestArrow`](ZH-TW-Runtime-Helpers-2#helper-27b53088f3dd3320): `bridge.GetQuestArrow()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "getquestarrow":

                    return new InjectionValue(bridge.GetQuestArrow().Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-587fbf94ab7ebb1c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1577`.

**結果:** `new InjectionValue(bridge.GetSkillValue(Text(0), false, false))`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](ZH-TW-Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), false, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "getskillvalue": return new InjectionValue(bridge.GetSkillValue(Text(0), false, false));
```

<a id="helper-5515e7422f2a4933"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1574`.

**結果:** `new InjectionValue(bridge.GetGraphics(Arg(0)))`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](ZH-TW-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "gettype": return new InjectionValue(bridge.GetGraphics(Arg(0)));
```

<a id="helper-5f7c0c873d001ef9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1705`.

**結果:** `InjectionValue.Unit`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyInvite`](ZH-TW-Runtime-Helpers-E#helper-e1e5a090ee2ceb80): `bridge.PartyInvite(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "invitetoparty": bridge.PartyInvite(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-5e617299a76d225d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1366`.

**結果:** `new InjectionValue(bridge.GetRun(Arg(0, bridge.Self)))`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun`](ZH-TW-Runtime-Helpers-A#helper-a10a815b62b6f713): `bridge.GetRun(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "isrunning": return new InjectionValue(bridge.GetRun(Arg(0, bridge.Self)));
```

<a id="helper-593d5eb131733ee0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2040`.

**結果:** `new InjectionValue(selectedJournalEntry?.Name ?? string.Empty)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "linename": return new InjectionValue(selectedJournalEntry?.Name ?? string.Empty);
```

<a id="helper-52edb019b57501d2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1908`.

**結果:** `SetIndexedGumpValue(Arg(0), "textentry", Arg(1), Text(2))`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](ZH-TW-Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "textentry", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "numgumptextentry": return SetIndexedGumpValue(Arg(0), "textentry", Arg(1), Text(2));
```

<a id="helper-54eaf71af84ac0d0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1532`.

**結果:** `new InjectionValue(bridge.GetLocked(bridge.Self))`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](ZH-TW-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "paralyzed": return new InjectionValue(bridge.GetLocked(bridge.Self));
```

<a id="helper-553e956dc1c03feb"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1309`.

**結果:** `new InjectionValue((bridge as IProxyMetadataBridge)?.ProxyAddress ?? string.Empty)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "proxyip": return new InjectionValue((bridge as IProxyMetadataBridge)?.ProxyAddress ?? string.Empty);
```

<a id="helper-5135f5c72290f1f2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1706`.

**結果:** `InjectionValue.Unit`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyRemove`](ZH-TW-Runtime-Helpers-5#helper-567c42d9e71b0547): `bridge.PartyRemove(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "removefromparty": bridge.PartyRemove(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-5934c6f6cf0a52f5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1519`.

**結果:** `InjectionValue.Unit`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetPauseScriptOnDisconnectStatus`](ZH-TW-Runtime-Helpers-7#helper-7a9010838e65ce91): `bridge.SetPauseScriptOnDisconnectStatus(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setpausescriptondisconnectstatus": bridge.SetPauseScriptOnDisconnectStatus(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-582011eed19aca09"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1657`.

**結果:** `InjectionValue.Unit`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.Say`](ZH-TW-Runtime-Helpers-7#helper-768e8e197d391cd4): `Say(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "uosay": Say(Text(0)); return InjectionValue.Unit;
```

<a id="helper-5d39f42d4dfb3cb8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1263`.

**結果:** `new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Unequip(Text(0)) : bridge.Unequip(Arg(0)))`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](ZH-TW-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unequip`](ZH-TW-Runtime-Helpers-F#helper-f94cf662ee168973): `bridge.Unequip(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "unequip":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Unequip(Text(0)) : bridge.Unequip(Arg(0)));
```

<a id="helper-5c50aff578bce349"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2854`.

**呼叫:**
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Add`](ZH-TW-Runtime-Helpers-5#helper-5ac2f359660a5324): `state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]), arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ZH-TW-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ZH-TW-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "addignorelist":

                    state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]),

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1);

                    break;
```

<a id="helper-5878b956269590c4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2909`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ZH-TW-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](ZH-TW-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](ZH-TW-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](ZH-TW-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](ZH-TW-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ZH-TW-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](ZH-TW-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](ZH-TW-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

內部實作程式碼，不能作為獨立腳本執行。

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

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2915`.

**條件:** `arguments.Length == 0 && bridge.RequestInteractiveObjectInfoTarget() != 0`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveObjectInfoTarget`](ZH-TW-Runtime-Helpers-D#helper-d3d5c7d77981178f): `bridge.RequestInteractiveObjectInfoTarget()`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ZH-TW-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(bridge.GetObjectInfoText(id))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetObjectInfoText`](ZH-TW-Runtime-Helpers-5#helper-5cb77a1da579a5be): `bridge.GetObjectInfoText(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](ZH-TW-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

內部實作程式碼，不能作為獨立腳本執行。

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

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3015`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(string.Join(" | ", bridge.GetFoundItems().Select(id => $"0x{id:X8}")))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems`](ZH-TW-Runtime-Helpers-5#helper-5b5b73bb7c444dbf): `bridge.GetFoundItems()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "mfgi":

                    SystemMessage(string.Join(" | ", bridge.GetFoundItems().Select(id => $"0x{id:X8}")));

                    break;
```

<a id="helper-500e871f74be673c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3067`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](ZH-TW-Runtime-Helpers-9#helper-9e425a6d23b4daea): `SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject")`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setcatchbag":

                    SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject");

                    break;
```

<a id="helper-58f150932377d959"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3052`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSeason`](ZH-TW-Runtime-Helpers-1#helper-1a8ab3f50f01fd2c): `bridge.SetSeason(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ZH-TW-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setseason": bridge.SetSeason(Arg(0)); break;
```

<a id="helper-54ae6763c6d5807d"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindMobile`

回傳下列表達式的值。

**參數:** `stateFilter`, `rangeFilter`, `verticalFilter`, `directionFilter`, `kindFilter`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3666`.

`public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter, InjectionValue verticalFilter,

            InjectionValue directionFilter, InjectionValue kindFilter)`

**結果:** `int`.

**呼叫:** `stateFilter.ToString`, `rangeFilter.ToString`, `verticalFilter.ToString`, `directionFilter.ToString`, `kindFilter.ToString`, `bridge.GetX`, `bridge.GetY`, `bridge.GetZ`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `stateFilter.ToString()`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `rangeFilter.ToString()`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `verticalFilter.ToString()`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `directionFilter.ToString()`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `kindFilter.ToString()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](ZH-TW-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ZH-TW-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](ZH-TW-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](ZH-TW-Runtime-Helpers-1#helper-1ba1e391c6a41b97): `bridge.GetFindDistance()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`](ZH-TW-Runtime-Helpers-D#helper-df514fc24611d9e9): `bridge.GetMobiles()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](ZH-TW-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.MatchesMobileFilters`](ZH-TW-Runtime-Helpers-F#helper-f6bcf6b694790e60): `MatchesMobileFilters(id, filters, selfX, selfY, selfZ)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

內部實作程式碼，不能作為獨立腳本執行。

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

回傳下列表達式的值。

**參數:** `type`, `color`, `container`, `range`, `recursive`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4614`.

`public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)`

**結果:** `string`.

**呼叫:** `FindType`, `ResolveType`, `NumberConversions.ToInt`, `ConvertContainer`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](ZH-TW-Runtime-Helpers-4#helper-4c39f6d71e8788ef): `FindType( ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), NumberConversions.ToInt(recursive) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ZH-TW-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](ZH-TW-Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(container)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(range)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(recursive)`.

內部實作程式碼，不能作為獨立腳本執行。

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

回傳下列表達式的值。

**參數:** `id`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3639`.

`public int GetDir(int id)`

**結果:** `int`.

**結果:** `bridge.GetDir(id)`.

**呼叫:** `bridge.GetDir`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](ZH-TW-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(id)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int GetDir(int id) => bridge.GetDir(id);
```

<a id="helper-58d03a841356c8d0"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFoundedText`

回傳下列表達式的值。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5486`.

`public string GetFoundedText()`

**結果:** `string`.

**結果:** `selectedJournalEntry?.Text ?? string.Empty`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string GetFoundedText() => selectedJournalEntry?.Text ?? string.Empty;
```

<a id="helper-598b9c96f2cbf2d3"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetHP`

回傳下列表達式的值。

**參數:** `id`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3592`.

`public int GetHP(string id)`

**結果:** `int`.

**結果:** `GetHP(GetObject(id))`.

**呼叫:** `GetHP`, `GetObject`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](ZH-TW-Runtime-Helpers-9#helper-9edd066e9d76d807): `GetHP(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int GetHP(string id) => GetHP(GetObject(id));
```

<a id="helper-5a8ffc9d0e17bfde"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetLayer`

回傳下列表達式的值。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3620`.

`public string GetLayer()`

**結果:** `string`.

**結果:** `GetLayer(new InjectionValue(bridge.Self))`.

**呼叫:** `GetLayer`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.GetLayer`](ZH-TW-Runtime-Helpers-7#helper-731645e8f7334e3c): `GetLayer(new InjectionValue(bridge.Self))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string GetLayer() => GetLayer(new InjectionValue(bridge.Self));
```

<a id="helper-500232323ccbf448"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetResistance`

檢查下列條件並回傳所示結果。

**參數:** `resistance`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1080`.

`private int GetResistance(InjectionValue resistance)`

**結果:** `int`.

**結果:** `bridge.Armor`; `bridge.FireResistance`; `bridge.ColdResistance`; `bridge.PoisonResistance`; `bridge.EnergyResistance`; `0`.

**呼叫:** `NumberConversions.ToInt`, `(resistance.String ?? string.Empty).Trim().ToLowerInvariant`, `(resistance.String ?? string.Empty).Trim`.

**條件:** `resistance.Kind != InjectionValueKind.String`.

**呼叫:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(resistance)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](ZH-TW-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](ZH-TW-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): `bridge.FireResistance`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](ZH-TW-Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](ZH-TW-Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](ZH-TW-Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

內部實作程式碼，不能作為獨立腳本執行。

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

回傳下列表達式的值。

**參數:** `group`, `tileId`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6177`.

`public InjectionValue GetTileFlags(InjectionValue group, InjectionValue tileId)`

**結果:** `InjectionValue`.

**結果:** `new InjectionValue(unchecked((int)bridge.GetTileFlags(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))))`.

**呼叫:** `bridge.GetTileFlags`, `NumberConversions.ToInt`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileFlags`](ZH-TW-Runtime-Helpers-E#helper-ee188dc314ab1eb5): `bridge.GetTileFlags(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(group)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(tileId)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetTileFlags(InjectionValue group, InjectionValue tileId)

            => new InjectionValue(unchecked((int)bridge.GetTileFlags(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))));
```

<a id="helper-5ad8f0934b2d1581"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetUserCodepage`

回傳下列表達式的值。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3789`.

`public int GetUserCodepage()`

**結果:** `int`.

**結果:** `Encoding.Default.CodePage`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int GetUserCodepage() => Encoding.Default.CodePage;
```

<a id="helper-57e10f21715db6b6"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetWorldTilesArray`

檢查下列條件並回傳所示結果。

**參數:** `minX`, `minY`, `maxX`, `maxY`, `map`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6219`.

`public InjectionValue GetWorldTilesArray(InjectionValue minX, InjectionValue minY, InjectionValue maxX, InjectionValue maxY, InjectionValue map)`

**結果:** `InjectionValue`.

**結果:** `new InjectionValue(Array.Empty<InjectionValue>())`; `new InjectionValue(result.ToArray())`.

**呼叫:** `Math.Min`, `NumberConversions.ToInt`, `Math.Max`, `Array.Empty<InjectionValue>`, `BuildWorldCell`, `result.AddRange`, `bridge.GetWorldItems`, `Array.Empty<int>`.

**條件:** `firstX < 0 || firstY < 0 || lastX > ushort.MaxValue || lastY > ushort.MaxValue

                || world < 0 || world > byte.MaxValue`; `((long)lastX - firstX + 1) * ((long)lastY - firstY + 1) > 1_000_000L`; `world != bridge.WorldNumber`; `cell.Kind == InjectionValueKind.Array`.

**呼叫:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(minX)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(maxX)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(minY)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(maxY)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(map)`.
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldCell`](ZH-TW-Runtime-Helpers-9#helper-91dd49cbf390ebea): `BuildWorldCell(cellX, cellY, world, false)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](ZH-TW-Runtime-Helpers-2#helper-23d42981a758d0ff): `bridge.GetWorldItems()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](ZH-TW-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ZH-TW-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldTileRecord`](ZH-TW-Runtime-Helpers-3#helper-326cd9f5f9963fb3): `BuildWorldTileRecord("object", serial, bridge.GetGraphics(serial), objectX, objectY, bridge.GetZ(serial), bridge.GetColor(serial), 1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](ZH-TW-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](ZH-TW-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](ZH-TW-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](ZH-TW-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

內部實作程式碼，不能作為獨立腳本執行。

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

回傳下列表達式的值。

**參數:** `amount`, `id`, `container`, `timeout`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4376`.

`public int Grab(InjectionValue amount, InjectionValue id, InjectionValue container, InjectionValue timeout)`

**結果:** `int`.

**結果:** `CompactGrab(new[] { amount, id, container, timeout })`.

**呼叫:** `CompactGrab`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](ZH-TW-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { amount, id, container, timeout })`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Grab(InjectionValue amount, InjectionValue id, InjectionValue container, InjectionValue timeout)

            => CompactGrab(new[] { amount, id, container, timeout });
```

<a id="helper-54efd6ebcecd42b1"></a>
## `InjectionScript.Runtime.InjectionApiUO.IgnoreReset`

執行所示呼叫及狀態更新。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5237`.

`public void IgnoreReset()`

**結果:** `void`.

**呼叫:** `bridge.IgnoreReset`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IgnoreReset`](ZH-TW-Runtime-Helpers-B#helper-be6aa4f1671a990d): `bridge.IgnoreReset()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void IgnoreReset() => bridge.IgnoreReset();
```

<a id="helper-5a7c58019c9a3e56"></a>
## `InjectionScript.Runtime.InjectionApiUO.LastStatusX`

回傳下列表達式的值。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3793`.

`public int LastStatusX()`

**結果:** `int`.

**結果:** `bridge is IStatusSnapshotBridge snapshot ? snapshot.LastStatusX : bridge.GetX(bridge.LastStatus)`.

**呼叫:** `bridge.GetX`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](ZH-TW-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.LastStatus)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus`](ZH-TW-Runtime-Helpers-3#helper-39519c232bd67abc): `bridge.LastStatus`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int LastStatusX() => bridge is IStatusSnapshotBridge snapshot ? snapshot.LastStatusX : bridge.GetX(bridge.LastStatus);
```

<a id="helper-5f48c993d7580aa5"></a>
## `InjectionScript.Runtime.InjectionApiUO.LegacyListEntryMatches`

檢查下列條件並回傳所示結果。

**參數:** `entry`, `expected`, `valueStartsWithListName`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3089`.

`private static bool LegacyListEntryMatches(string entry, IReadOnlyList<InjectionValue> expected,

            bool valueStartsWithListName = true)`

**結果:** `bool`.

**結果:** `true`; `false`.

**呼叫:** `(entry ?? string.Empty).Split`, `fields[index + offset].Equals`, `expected[index].ToString`.

**條件:** `expected == null || expected.Count == 0`; `fields.Length < expected.Count + offset`; `!fields[index + offset].Equals(expected[index].ToString(),

                        StringComparison.OrdinalIgnoreCase)`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `expected[index].ToString()`.

內部實作程式碼，不能作為獨立腳本執行。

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

回傳下列表達式的值。

**參數:** `id`, `filter`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5039`.

`private bool MatchesIgnoredType(int id, IgnoreTypeFilter filter)`

**結果:** `bool`.

**呼叫:** `filter.Matches`, `bridge.GetGraphics`, `bridge.GetColor`.

**呼叫:**
- [`InjectionScript.Runtime.State.IgnoreTypeFilter.Matches`](ZH-TW-Runtime-Helpers-2#helper-2e1a32bd9977890e): `filter.Matches(bridge.GetGraphics(id), bridge.GetColor(id))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](ZH-TW-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](ZH-TW-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
private bool MatchesIgnoredType(int id, IgnoreTypeFilter filter) => filter.HasRules

            && filter.Matches(bridge.GetGraphics(id), bridge.GetColor(id));
```

<a id="helper-5a9beab88b0c9f6f"></a>
## `InjectionScript.Runtime.InjectionApiUO.Morph`

執行所示呼叫及狀態更新。

**參數:** `type`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5898`.

`public void Morph(string type)`

**結果:** `void`.

**呼叫:** `Morph`, `ResolveType`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](ZH-TW-Runtime-Helpers-6#helper-602327d3972ac4dc): `Morph(ResolveType(type))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ZH-TW-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Morph(string type) => Morph(ResolveType(type));
```

<a id="helper-5cf2a477abae6eea"></a>
## `InjectionScript.Runtime.InjectionApiUO.OpenIDE`

執行所示呼叫及狀態更新。

**參數:** `filePath`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5317`.

`public void OpenIDE(InjectionValue filePath)`

**結果:** `void`.

**呼叫:** `bridge.OpenIDE`, `filePath.ToString`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenIDE`](ZH-TW-Runtime-Helpers-3#helper-36856a299c9b6306): `bridge.OpenIDE(filePath.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `filePath.ToString()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void OpenIDE(InjectionValue filePath) => bridge.OpenIDE(filePath.ToString());
```

<a id="helper-53434bcf4a88ec2d"></a>
## `InjectionScript.Runtime.InjectionApiUO.Print`

執行所示呼叫及狀態更新。

**參數:** `msg`, `color`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5330`.

`public void Print(InjectionValue msg, InjectionValue color)`

**結果:** `void`.

**呼叫:** `bridge.Print`, `NumberConversions.ToInt`, `msg.ToString`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](ZH-TW-Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(NumberConversions.ToInt(color), msg.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Print(InjectionValue msg, InjectionValue color)

        {

            bridge.Print(NumberConversions.ToInt(color), msg.ToString());

        }
```

<a id="helper-570ab35c8ec26b8b"></a>
## `InjectionScript.Runtime.InjectionApiUO.PrivateGetTile`

回傳下列表達式的值。

**參數:** `x`, `y`, `unknown`, `minTile`, `maxTile`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5918`.

`public string PrivateGetTile(int x, int y, int unknown, int minTile, int maxTile)`

**結果:** `string`.

**結果:** `bridge.PrivateGetTile(x, y, unknown, minTile, maxTile)`.

**呼叫:** `bridge.PrivateGetTile`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrivateGetTile`](ZH-TW-Runtime-Helpers-F#helper-f125a59b04870f35): `bridge.PrivateGetTile(x, y, unknown, minTile, maxTile)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string PrivateGetTile(int x, int y, int unknown, int minTile, int maxTile)

            => bridge.PrivateGetTile(x, y, unknown, minTile, maxTile);
```

<a id="helper-51a1670bee6192d4"></a>
## `InjectionScript.Runtime.InjectionApiUO.Track`

執行所示呼叫及狀態更新。

**參數:** `flag`, `x`, `y`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5993`.

`public void Track(int flag, int x, int y)`

**結果:** `void`.

**呼叫:** `bridge.Track`, `bridge.TrackOff`.

**條件:** `flag != 0`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Track`](ZH-TW-Runtime-Helpers-3#helper-316ddc6a2743f0f3): `bridge.Track(x, y)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TrackOff`](ZH-TW-Runtime-Helpers-2#helper-2a9d86ffa1dfe9aa): `bridge.TrackOff()`.

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `serialOrName`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6295`.

`public void UserObject(InjectionValue serialOrName)`

**結果:** `void`.

**呼叫:** `UseObject`, `GetObject`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](ZH-TW-Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(GetObject(serialOrName))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(serialOrName)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void UserObject(InjectionValue serialOrName)

            => UseObject(GetObject(serialOrName));
```

<a id="helper-54212fbd911f8ed9"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitMenu`

執行所示呼叫及狀態更新。

**參數:** `prompt1`, `choice1`, `prompt2`, `choice2`, `prompt3`, `choice3`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3263`.

`public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2, string prompt3, string choice3)`

**結果:** `void`.

**呼叫:** `bridge.WaitMenu`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2, string prompt3, string choice3)

            => bridge.WaitMenu(prompt1, choice1, prompt2, choice2, prompt3, choice3);
```

<a id="helper-5d3d2d95f9f743bd"></a>
## `InjectionScript.Runtime.InjectionApiUO.WarMode`

執行所示呼叫及狀態更新。

**參數:** `mode`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5750`.

`public void WarMode(int mode)`

**結果:** `void`.

**呼叫:** `bridge.WarMode`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarMode`](ZH-TW-Runtime-Helpers-E#helper-e56382f78bba2379): `bridge.WarMode(mode)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void WarMode(int mode) => bridge.WarMode(mode);
```

<a id="helper-58123b27b6ce1d07"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxStam]`

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1029`.

**結果:** `bridge.MaxStamina`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`](ZH-TW-Runtime-Helpers-A#helper-a792123dee121e06): `bridge.MaxStamina`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxStamina
```

<a id="helper-5137dcb9f66364db"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalisa]`

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1063`.

`serial`

**結果:** `serial`.

**結果:** `bridge.GetLocked(serial)`.

**呼叫:** `bridge.GetLocked`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](ZH-TW-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

<a id="helper-58f32763fb5d5e3d"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistCold]`

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1044`.

**結果:** `bridge.ColdResistance`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](ZH-TW-Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
() => bridge.ColdResistance
```

<a id="helper-5302cdcf012ea22f"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Intelligence]`

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1031`.

**結果:** `bridge.Intelligence`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](ZH-TW-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
() => bridge.Intelligence
```

<a id="helper-53f9b1237827b20e"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsFrozen]`

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1063`.

`serial`

**結果:** `serial`.

**結果:** `bridge.GetLocked(serial)`.

**呼叫:** `bridge.GetLocked`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](ZH-TW-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

<a id="helper-549cdc104f16c78d"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:922`.

`values`

**結果:** `values`.

**結果:** `new InjectionValue(CompactStepQ(values))`.

**呼叫:** `CompactStepQ`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](ZH-TW-Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a id="helper-5c52139ed5d02e16"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

回傳下列表達式的值。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**結果:** `value`.

**結果:** `getter(GetObject(value))`.

**呼叫:** `getter`, `GetObject`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-5f691f2bc8284b4e"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

回傳下列表達式的值。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**結果:** `value`.

**結果:** `getter(GetObject(value))`.

**呼叫:** `getter`, `GetObject`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-5da24316ddecfc1e"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

回傳下列表達式的值。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**結果:** `getter(bridge.Self)`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-54572e913ee302db"></a>
## `InjectionScript.Runtime.InjectionRuntime.Tokenize`

執行所示呼叫及狀態更新。

**參數:** `commandLine`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeConsoleDispatch.cs:192`.

`private static IEnumerable<ConsoleToken> Tokenize(string commandLine)`

**結果:** `IEnumerable<ConsoleToken>`.

**呼叫:** `token.Append`, `char.IsWhiteSpace`, `token.ToString`, `token.Clear`.

**條件:** `c == '\\' && quote != '\0'`; `index + 1 < commandLine.Length && commandLine[index + 1] == quote`; `(count & 1) != 0`; `quote != '\0'`.

內部實作程式碼，不能作為獨立腳本執行。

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

完整程式碼位於來源檔案，下方為精確節錄。

<a id="helper-55e4aca2d2d92c7f"></a>
## `InjectionScript.Runtime.InjectionValue.FormatArray`

檢查下列條件並回傳所示結果。

**參數:** `array`, `ancestors`, `depth`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionValue.cs:426`.

`private static string FormatArray(InjectionValue[] array, HashSet<InjectionValue[]> ancestors, int depth)`

**結果:** `string`.

**結果:** `string.Empty`.

**呼叫:** `ancestors.Add`, `string.Join`, `array.Select`, `ancestors.Remove`.

**條件:** `array == null`; `depth >= 256`; `!ancestors.Add(array)`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionValue.FormatArray`](ZH-TW-Runtime-Helpers-5#helper-55e4aca2d2d92c7f): `FormatArray(value.Array, ancestors, depth + 1)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `name`, `type`, `hue`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs:32`.

`public void Add(string name, int type, int hue)`

**結果:** `void`.

**呼叫:** `RequireName`, `Normalize`, `FilterFor`.

**呼叫:**
- [`InjectionScript.Runtime.State.NamedIgnoreLists.RequireName`](ZH-TW-Runtime-Helpers-6#helper-67350b39123cd76a): `RequireName(name)`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Normalize`](ZH-TW-Runtime-Helpers-5#helper-50fb9b692ded48f1): `Normalize(type)`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Normalize`](ZH-TW-Runtime-Helpers-5#helper-50fb9b692ded48f1): `Normalize(hue)`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.FilterFor`](ZH-TW-Runtime-Helpers-D#helper-dab7f422de5f5bc2): `FilterFor(name)`.

內部實作程式碼，不能作為獨立腳本執行。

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

檢查下列條件並回傳所示結果。

**參數:** `value`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs:109`.

`private static int Normalize(int value)`

**結果:** `int`.

**結果:** `value < 0 || value == ushort.MaxValue ? -1 : value`.

**呼叫:** `nameof`.

**條件:** `value > ushort.MaxValue`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
private static int Normalize(int value)
        {
            if (value > ushort.MaxValue) throw new ArgumentOutOfRangeException(nameof(value), "Ignore type and color must be -1 or 0..65535.");
            return value < 0 || value == ushort.MaxValue ? -1 : value;
        }
```
