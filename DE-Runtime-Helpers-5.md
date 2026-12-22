[Українська](Runtime-Helpers-5) · [Русский](RU-Runtime-Helpers-5) · [English](EN-Runtime-Helpers-5) · [Deutsch](DE-Runtime-Helpers-5) · [Français](FR-Runtime-Helpers-5) · [Italiano](IT-Runtime-Helpers-5) · [Español](ES-Runtime-Helpers-5) · [繁體中文](ZH-TW-Runtime-Helpers-5) · [日本語](JA-Runtime-Helpers-5) · [한국어](KO-Runtime-Helpers-5)

# Hilfsfunktionen 5

Interner Implementierungscode; kein eigenständiges Skript.

<a id="helper-540efac6c3d98a71"></a>
## `ClassicUO.CSharp.CSharpCallbacks.ReadMobiles`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:370`.

`private HashSet<int> ReadMobiles()`

**Ergebnis:** `HashSet<int>`.

**Aufrufe:**

- `Convert.ToInt32`
- `native`
- `((System.Collections.IEnumerable?)native("GetMobiles", []) ?? Array.Empty<object>())
            .Cast<object?>().Select(Convert.ToInt32).Where(serial => serial != 0 && serial != self).ToHashSet`
- `((System.Collections.IEnumerable?)native("GetMobiles", []) ?? Array.Empty<object>())
            .Cast<object?>().Select(Convert.ToInt32).Where`
- `((System.Collections.IEnumerable?)native("GetMobiles", []) ?? Array.Empty<object>())
            .Cast<object?>().Select`
- `((System.Collections.IEnumerable?)native("GetMobiles", []) ?? Array.Empty<object>())
            .Cast<object?>`
- `Array.Empty<object>`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `uint serial, bool accepted`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:907`.

`public static void AcceptTrade(uint serial, bool accepted)`

**Ergebnis:** `void`.

**Aufrufe:**

- `Socket.Send_TradeResponse`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public static void AcceptTrade(uint serial, bool accepted)
        {
            Socket.Send_TradeResponse(serial, 2, accepted);
        }
```


<a id="helper-5745986541241ad9"></a>
## `ClassicUO.Game.GameActions.DoubleClick`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `World world, uint serial`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:296`.

`public static void DoubleClick(World world, uint serial)`

**Ergebnis:** `void`.

**Bedingungen:**

- `clickedItem != null && clickedItem.ItemData.IsDoor`
- `serial != world.Player && SerialHelper.IsMobile(serial) && world.Player.InWarMode`
- `SerialHelper.IsItem(serial) || (SerialHelper.IsMobile(serial) && (world.Mobiles.Get(serial)?.IsHuman ?? false))`
- `SerialHelper.IsMobile(serial)`

**Aufrufe:**

- `world.Items.Get`
- `.TrackDoorForAutoClose`
- [`SerialHelper.IsMobile`](DE-Runtime-Helpers-6#helper-63ed1fa127b36fd3)
- [`RequestMobileStatus`](DE-Runtime-Helpers-2#helper-2c1203a400624258)
- [`Attack`](DE-Runtime-Helpers-B#helper-bae6455f81a15f1e)
- `Socket.Send_DoubleClick`
- [`SerialHelper.IsItem`](DE-Runtime-Helpers-E#helper-e74b2c6236acd8dc)
- `world.Mobiles.Get`

Interner Implementierungscode; kein eigenständiges Skript.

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
                world.BadNewbieCastBars.ObserveItemUse(clickedItem);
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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string action`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:941`.

`public static void EmoteAction(string action)`

**Ergebnis:** `void`.

**Aufrufe:**

- `Socket.Send_EmoteAction`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public static void EmoteAction(string action)
        {
            Socket.Send_EmoteAction(action);
        }
```


<a id="helper-5c6fbbe504e8a953"></a>
## `ClassicUO.Game.GameActions.ReplyGump`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `uint local, uint server, int button, uint[] switches = null, Tuple<ushort, string>[] entries = null`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:741`.

`public static void ReplyGump(uint local, uint server, int button, uint[] switches = null, Tuple<ushort, string>[] entries = null)`

**Ergebnis:** `void`.

**Aufrufe:**

- `Socket.Send_GumpResponse`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string message, uint serial = 0`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:569`.

`public static void SayParty(string message, uint serial = 0)`

**Ergebnis:** `void`.

**Aufrufe:**

- `Socket.Send_PartyMessage`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public static void SayParty(string message, uint serial = 0)
        {
            Socket.Send_PartyMessage(message, serial);
        }
```


<a id="helper-5b9f824779189978"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int price, int type`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1592`.

`public void AllPrice(int price, int type)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_manager.VendorPricer.Configure`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void AllPrice(int price, int type)

            => Invoke(() => _manager.VendorPricer.Configure(price, type));
```


<a id="helper-518f157dcd908488"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Attack`

Eine Skriptanforderung öffnet keine GUI-Bestätigung für kriminelle Handlungen. LastAttack/NewTargetSystemSerial werden aktualisiert und die Angriffsanforderung gesendet; der Server bestimmt Annahme und Folgen. Manuelle GUI-Angriffe behalten ihre konfigurierte Bestätigung.

**Parameter:** `int id`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:837`.

`public void Attack(int id)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.Attack`](DE-Runtime-Helpers-B#helper-bae6455f81a15f1e)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Attack(int id) => Invoke(() => GameActions.Attack(_world, (uint)id));
```


<a id="helper-5f9c3819d88f5ee7"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int enabled`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:656`.

`public void CircleTrans(int enabled)`

**Ergebnis:** `void`.

**Bedingungen:**

- `ProfileManager.CurrentProfile == null`

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`Error`](DE-Runtime-Helpers-7#helper-7643275ba2824145)
- [`ProfileManager.SaveCurrentProfile`](DE-Runtime-Helpers-9#helper-9be8ea55ee371758)

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2338`.

`public void ClearJournalIgnore()`

**Ergebnis:** `void`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void ClearJournalIgnore() => Invoke(_world.Journal.ClearBadNewbieIgnoredText);
```


<a id="helper-54e26b70a29761a4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int index`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3304`.

`public void CloseSimpleGump(int index)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`ResolveGumpUnsafe`](DE-Runtime-Helpers-6#helper-6be4382124394f57)
- [`CloseGumpUnsafe`](DE-Runtime-Helpers-8#helper-8f8f96c321639b24)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void CloseSimpleGump(int index) => Invoke(() =>

        {

            Gump gump = ResolveGumpUnsafe(index);

            CloseGumpUnsafe(gump);

        });
```


<a id="helper-5a0da395fbb9a763"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Descendants`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Control parent`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4548`.

`private static IEnumerable<Control> Descendants(Control parent)`

**Ergebnis:** `IEnumerable<Control>`.

**Bedingungen:**

- `child.IsDisposed`

**Aufrufe:**

- [`Descendants`](DE-Runtime-Helpers-5#helper-5a0da395fbb9a763)

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string action`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2081`.

`public void EmoteAction(string action)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.EmoteAction`](DE-Runtime-Helpers-5#helper-55d79fed3ee50496)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void EmoteAction(string action) => Invoke(() => GameActions.EmoteAction(action ?? string.Empty));
```


<a id="helper-55a39ddd7420e4b6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int id`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:367`.

`public int Exists(int id)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```


<a id="helper-582252bb23cf93a0"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindList::MatchesPair`

Prüft die folgenden Bedingungen und liefert das gezeigte Ergebnis.

**Parameter:** `entity`, `priority`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2980`.

`bool MatchesPair(Entity entity, out int priority)`

**Ergebnis:** `bool`.

**Ergebnis:** `false`; `true`.

**Aufrufe:** [`IsIgnored`](DE-Runtime-Helpers-C#helper-c1b48f77d1413e6a).

**Bedingungen:** `entity == null || entity.IsDestroyed || IsIgnored(entity)`; `typeOk && colorOk`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int number`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:285`.

`private ISessionTrade FindNumberedTrade(int number)`

**Ergebnis:** `ISessionTrade`.

**Aufrufe:**

- [`FindTrade`](DE-Runtime-Helpers-B#helper-bb9b4edebd52ec71)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private ISessionTrade FindNumberedTrade(int number) => number > 0 ? FindTrade(number - 1) : null;
```


<a id="helper-5f7dd6e1f7fb49cb"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:193`.

`public int FireResistance`

**Ergebnis:** `int`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int FireResistance => Invoke(() => CurrentPlayer?.FireResistance ?? 0);
```


<a id="helper-5e623a5fe213fe14"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FunRunning`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string subrutineName`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3142`.

`public bool FunRunning(string subrutineName)`

**Ergebnis:** `bool`.

**Aufrufe:**

- `_manager.FindProcedureByName`
- `_manager.IsRunning`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public bool FunRunning(string subrutineName)

        {

            BadNewbieProcedureInfo procedure = _manager.FindProcedureByName(subrutineName);

            return procedure != null && _manager.IsRunning(procedure.Key);

        }
```


<a id="helper-5f723db2a74adbab"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetActiveAbility`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2505`.

`public string GetActiveAbility()`

**Ergebnis:** `string`.

**Bedingungen:**

- `_world.Player == null`

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:738`.

`public string[] GetContextMenu()`

**Ergebnis:** `string[]`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `.GetBadNewbieItems`
- `Array.Empty<string>`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string[] GetContextMenu() => Invoke(() => _world.ServerMenus.Context?.GetBadNewbieItems() ?? Array.Empty<string>());
```


<a id="helper-5b5b73bb7c444dbf"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2647`.

`public int[] GetFoundItems()`

**Ergebnis:** `int[]`.

**Aufrufe:**

- `_foundItems.ToArray`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int[] GetFoundItems() => _foundItems.ToArray();
```


<a id="helper-5cb77a1da579a5be"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetObjectInfoText`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int id`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1106`.

`public string GetObjectInfoText(int id)`

**Ergebnis:** `string`.

**Bedingungen:**

- `_world.Get(serial) is not Entity entity || entity.IsDestroyed`

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`
- [`FormatObjectInfo`](DE-Runtime-Helpers-4#helper-497af8d342ce4659)
- [`OpenInteractiveInfoGump`](DE-Runtime-Helpers-2#helper-263734bf178089ea)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetObjectInfoText(int id) => Invoke(() =>
        {
            uint serial = unchecked((uint)id);
            if (_world.Get(serial) is not Entity entity || entity.IsDestroyed)
                return ReportUnavailableInfo($"UO.Info: object is unavailable: 0x{serial:X8}");

            string result = FormatObjectInfo(entity);
            OpenInteractiveInfoGump("C# Object Information", result);
            return result;
        });
```


<a id="helper-5990082e102ee666"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetProfile`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int serial`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:741`.

`public string GetProfile(int serial)`

**Ergebnis:** `string`.

**Bedingungen:**

- `text != null`

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.RequestProfile`](DE-Runtime-Helpers-D#helper-d38a929564a1192d)
- `DateTime.UtcNow.AddSeconds`
- `_world.CharacterPanels.Profile`
- [`Wait`](DE-Runtime-Helpers-1#helper-1cb3a0d87fe32793)
- [`Error`](DE-Runtime-Helpers-7#helper-7643275ba2824145)

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int id`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3127`.

`public void Ignore(int id)`

**Ergebnis:** `void`.

**Aufrufe:**

- `State.IgnoredSerials.Add`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Ignore(int id) => State.IgnoredSerials.Add(id);
```


<a id="helper-5a85861b5f11b03a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsGroundFindContainer`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int containerId`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4375`.

`private static bool IsGroundFindContainer(int containerId)`

**Ergebnis:** `bool`.

**Aufrufe:**

—

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private static bool IsGroundFindContainer(int containerId) => containerId == 1;
```


<a id="helper-51970045b9265b56"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMineTile`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int x, int y`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:695`.

`public int IsMineTile(int x, int y)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`AnyTileAt`](DE-Runtime-Helpers-4#helper-42378e27d1bdc949)
- [`StaticFilters.IsRock`](DE-Runtime-Helpers-D#helper-dd5483631a788ad7)
- `TileName(tile).IndexOf`
- [`TileName`](DE-Runtime-Helpers-B#helper-b85361e4a1cc0fe4)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int IsMineTile(int x, int y) => Invoke(() => AnyTileAt(x, y, tile =>

            tile is Static or Multi && (StaticFilters.IsRock(tile.Graphic)

                || TileName(tile).IndexOf("cave", StringComparison.OrdinalIgnoreCase) >= 0

                || TileName(tile).IndexOf("mountain", StringComparison.OrdinalIgnoreCase) >= 0

                || TileName(tile).IndexOf("rock", StringComparison.OrdinalIgnoreCase) >= 0)) ? 1 : 0);
```


<a id="helper-52d28ee1e9bb909e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalTextType`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int index`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2354`.

`public int JournalTextType(int index)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`GetJournalEntry`](DE-Runtime-Helpers-0#helper-069b2f817f2b56ea)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int JournalTextType(int index) => GetJournalEntry(index) is JournalEntry entry ? (int)entry.TextType : 0;
```


<a id="helper-5dfb6d70b2500a05"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalTimestamp`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int index`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2350`.

`public double JournalTimestamp(int index)`

**Ergebnis:** `double`.

**Aufrufe:**

- [`GetJournalEntry`](DE-Runtime-Helpers-0#helper-069b2f817f2b56ea)
- `entry.Time.ToOADate`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public double JournalTimestamp(int index) => GetJournalEntry(index) is JournalEntry entry ? entry.Time.ToOADate() : 0d;
```


<a id="helper-5e8a900043d0a164"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LDblClick`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int x, int y`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1686`.

`public void LDblClick(int x, int y)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`WarpMouse`](DE-Runtime-Helpers-0#helper-0e0bf4a306794619)
- [`MouseButton`](DE-Runtime-Helpers-1#helper-1914c007988b35a2)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void LDblClick(int x, int y) => RunWindowAction(new(DetachedRendererAction.LeftDoubleClick, x, y), () =>
        {
            WarpMouse(x, y);
            MouseButton(0x0002, 0x0004);
            MouseButton(0x0002, 0x0004);
        });
```


<a id="helper-51dabedd8620f36b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastAttack`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:179`.

`public int LastAttack`

**Ergebnis:** `int`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int LastAttack => Invoke(() => (int)_world.TargetManager.LastAttack);
```


<a id="helper-5cac47b67425f76b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuHookPresent`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:718`.

`public int MenuHookPresent()`

**Ergebnis:** `int`.

**Aufrufe:**

—

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int MenuHookPresent() => _manager.HasMenuHooks ? 1 : 0;
```


<a id="helper-51e2f2df2f86bdb0"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Move`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3797`.

`public int Move()`

**Ergebnis:** `int`.

**Aufrufe:**

- [`IsMoving`](DE-Runtime-Helpers-F#helper-f441b7694ce5c2a7)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Move() => IsMoving();
```


<a id="helper-567c42d9e71b0547"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyRemove`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int serial`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1885`.

`public void PartyRemove(int serial)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.RequestPartyRemoveMember`](DE-Runtime-Helpers-B#helper-b12446f8fb4564b0)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void PartyRemove(int serial) => Invoke(() => GameActions.RequestPartyRemoveMember((uint)serial));
```


<a id="helper-5b4dd54cb4f3c7c1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartySay`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string message, int serial`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1879`.

`public void PartySay(string message, int serial)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.SayParty`](DE-Runtime-Helpers-5#helper-5b3960c810517ffd)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void PartySay(string message, int serial) => Invoke(() => GameActions.SayParty(message ?? string.Empty, (uint)serial));
```


<a id="helper-5a0d392521ac4227"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequireGameInput`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4646`.

`private static GameController RequireGameInput()`

**Ergebnis:** `GameController`.

**Bedingungen:**

- `(SDL3.SDL.SDL_GetWindowFlags(game.Window.Handle) & SDL3.SDL.SDL_WindowFlags.SDL_WINDOW_INPUT_FOCUS) == 0`

**Aufrufe:**

- [`RequireGameView`](DE-Runtime-Helpers-3#helper-33453f381be53e7c)
- `SDL3.SDL.SDL_GetWindowFlags`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4278`.

`public void SaveConfig()`

**Ergebnis:** `void`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void SaveConfig() => Invoke(ProfileManager.SaveCurrentProfile);
```


<a id="helper-52a91cc86def7a37"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetEasyUO`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int number, string value`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3588`.

`public void SetEasyUO(int number, string value)`

**Ergebnis:** `void`.

**Bedingungen:**

- `!OperatingSystem.IsWindows()`

**Aufrufe:**

- `OperatingSystem.IsWindows`
- [`Error`](DE-Runtime-Helpers-7#helper-7643275ba2824145)
- `Registry.CurrentUser.CreateSubKey`
- `key.SetValue`
- `number.ToString`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int index`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2355`.

`public void SetJournalLine(int index)`

**Ergebnis:** `void`.

**Aufrufe:**

- `Math.Max`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void SetJournalLine(int index)
        {
            _journalLine = Math.Max(0, index);
            JournalManager.SignalScriptJournalChange();
        }
```


<a id="helper-5ff537eb0063d9d2"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int runMount, int runUnmount, int walkMount, int walkUnmount`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:237`.

`public void SetMovementTimers(int runMount, int runUnmount, int walkMount, int walkUnmount)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`MovementSpeed.ConfigureBadNewbieMovementTimers`](DE-Runtime-Helpers-1#helper-1c1bad9e4453edef)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void SetMovementTimers(int runMount, int runUnmount, int walkMount, int walkUnmount)
        {
            State.RunMountTimer = runMount; State.RunUnmountTimer = runUnmount;
            State.WalkMountTimer = walkMount; State.WalkUnmountTimer = walkUnmount;
        }
```


<a id="helper-5ddb2300bf4f8b93"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReconnectSelection`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string shardName, string characterName, int useAtEveryConnect`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:501`.

`public void SetReconnectSelection(string shardName, string characterName, int useAtEveryConnect)`

**Ergebnis:** `void`.

**Bedingungen:**

- `_world.SessionControl is { } session`
- `!string.IsNullOrWhiteSpace(shardName)`
- `!string.IsNullOrWhiteSpace(characterName)`

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `session.SetReconnectSelection`
- `string.IsNullOrWhiteSpace`
- `shardName.Trim`
- `Settings.GlobalSettings.Save`
- [`LastCharacterManager.OverrideLastCharacter`](DE-Runtime-Helpers-7#helper-7f3960604d6a8f53)
- `characterName.Trim`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int enabled`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4247`.

`public void SetWeatherFilter(int enabled)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_manager.SetWeatherFilter`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void SetWeatherFilter(int enabled) => Invoke(() => _manager.SetWeatherFilter(enabled != 0));
```


<a id="helper-5684d2f5dc1b72c2"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:205`.

`public string ShardName`

**Ergebnis:** `string`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string ShardName => Invoke(() => _world.ServerName ?? string.Empty);
```


<a id="helper-563d21afbbedb0dc"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowGumpListInspector`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3487`.

`public int ShowGumpListInspector()`

**Ergebnis:** `int`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`OpenInteractiveInfoGump`](DE-Runtime-Helpers-2#helper-263734bf178089ea)
- [`InspectableGumpsUnsafe`](DE-Runtime-Helpers-8#helper-8a234afbec298db8)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int ShowGumpListInspector() => Invoke(() =>
        {
            List<Gump> gumps = InspectableGumpsUnsafe();
            string document = BuildGumpListInspector(gumps);
            OpenInteractiveInfoGump("C# Active Gumps", document);
            return gumps.Count;
        });
```


<a id="helper-53ae71b856587264"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SkillLockVal`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int skillId`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2465`.

`public int SkillLockVal(int skillId)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int layer, int id`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2387`.

`private int TryEquipItem(int layer, int id)`

**Ergebnis:** `int`.

**Bedingungen:**

- `_world.InGame && NetClient.Socket.IsConnected && ReferenceEquals(Client.UO?.World, _world)

                && item != null && !item.IsDestroyed && layer > 0 && layer <= (int)Layer.Bank

                && item.ItemData.IsWearable && item.ItemData.Layer == layer

                && GameActions.PickUp(_world, item.Serial, 0, 0, item.Amount)`

**Aufrufe:**

- `_world.Items.Get`
- `ReferenceEquals`
- `GameActions.PickUp`
- `GameActions.Equip`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private int TryEquipItem(int layer, int id)
        {
            Item item = _world.Items.Get((uint)id);
            if (_world.InGame && NetClient.Socket.IsConnected && ReferenceEquals(Client.UO?.World, _world)
                && item != null && !item.IsDestroyed && layer > 0 && layer <= (int)Layer.Bank
                && item.ItemData.IsWearable && item.ItemData.Layer == layer
                && GameActions.PickUp(_world, item.Serial, 0, 0, item.Amount, ignoreDistanceCheck: State.IgnoreDistanceCheck))
            {
                GameActions.Equip(_world);
                return _world.ItemHold.Dropped ? 1 : 0;
            }
            return 0;
        }
```


<a id="helper-5ef2394042950642"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.GetScriptsList`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3199`.

`internal int[] GetScriptsList()`

**Ergebnis:** `int[]`.

**Aufrufe:**

- `Enumerable.Range(0, GetScriptsCount()).ToArray`
- `Enumerable.Range`
- [`GetScriptsCount`](DE-Runtime-Helpers-F#helper-fa91d65ed671e3f8)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
internal int[] GetScriptsList() => Enumerable.Range(0, GetScriptsCount()).ToArray();
```


<a id="helper-5a80738326fc1656"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.RunningScripts`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3185`.

`private BadNewbieRunningScript[] RunningScripts()`

**Ergebnis:** `BadNewbieRunningScript[]`.

**Aufrufe:**

- `_running.Values

            .Where(script => !script.Cancellation.IsCancellationRequested)

            .OrderBy(script => script.Sequence)

            .ToArray`
- `_running.Values

            .Where(script => !script.Cancellation.IsCancellationRequested)

            .OrderBy`
- `_running.Values

            .Where`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private BadNewbieRunningScript[] RunningScripts() => _running.Values

            .Where(script => !script.Cancellation.IsCancellationRequested)

            .OrderBy(script => script.Sequence)

            .ToArray();
```


<a id="helper-5a06539c0d471ef3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ApiParameterExists`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string name`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5443`.

`public int ApiParameterExists(string name)`

**Ergebnis:** `int`.

**Bedingungen:**

- `value.Length == 0`
- `Metadata.ShortcutVariables.Any(item => item.Equals(value, StringComparison.OrdinalIgnoreCase))`

**Aufrufe:**

- `(name ?? string.Empty).Trim`
- `Metadata.ShortcutVariables.Any`
- `item.Equals`
- `metadata.IntrinsicVariableExists`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int[] items, bool equip`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5863`.

`private int ChangeEquipmentItems(int[] items, bool equip)`

**Ergebnis:** `int`.

**Bedingungen:**

- `bridge is IApiEquipmentActions actions`
- `accepted != 0 && i + 1 < items.Length && state.DressSpeed > 0`

**Aufrufe:**

- `actions.EquipItem`
- `actions.UnequipItem`
- [`bridge.GetLayer`](DE-Runtime-Helpers-A#helper-a622243a4c42b56c)
- [`bridge.Equip`](DE-Runtime-Helpers-8#helper-8fc98d218995ad68)
- [`bridge.ObjAtLayer`](DE-Runtime-Helpers-D#helper-dc85d6b7f60a5bbd)
- [`bridge.Unequip`](DE-Runtime-Helpers-F#helper-f94cf662ee168973)
- `injectionApi.Wait`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3962`.

`public int CheckLag()`

**Ergebnis:** `int`.

**Aufrufe:**

- [`bridge.CheckLag`](DE-Runtime-Helpers-C#helper-c0511d537dcbec22)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int CheckLag() => bridge.CheckLag(10_000);
```


<a id="helper-5728cbe63315896a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ColorPrint`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue color, InjectionValue msg`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5587`.

`public void ColorPrint(InjectionValue color, InjectionValue msg)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`bridge.Print`](DE-Runtime-Helpers-4#helper-41a6467268a37a5e) ([2](DE-Runtime-Helpers-C#helper-c717484eee38f833))
- [`NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](DE-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- `msg.ToString`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void ColorPrint(InjectionValue color, InjectionValue msg) => bridge.Print(NumberConversions.ToInt(color), msg.ToString());
```


<a id="helper-50412d5dfdef672e"></a>
## `InjectionScript.Runtime.InjectionApiUO.CombineMask`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue[] values, int startIndex`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5272`.

`private static InjectionValue CombineMask(InjectionValue[] values, int startIndex)`

**Ergebnis:** `InjectionValue`.

**Bedingungen:**

- `values == null || startIndex >= values.Length`
- `values.Length == startIndex + 1`
- `values[index].Kind == InjectionValueKind.Array`

**Aufrufe:**

- `combined.AddRange`
- `combined.Add`
- `combined.ToArray`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue[] values`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3641`.

`private string CompactFindList(InjectionValue[] values)`

**Ergebnis:** `string`.

**Bedingungen:**

- `values == null || values.Length < 1 || values.Length > 7`
- `list.Kind == InjectionValueKind.String`
- `state.LegacyLists.TryGetValue("AddFindList", out List<string> storedEntries)`
- `parts.Length < 2 || !parts[0].Equals(listName, StringComparison.OrdinalIgnoreCase)`

**Aufrufe:**

- `types.Add`
- [`ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4) ([2](DE-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1))
- `colors.Add`
- [`NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](DE-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- `list.ToString`
- `state.LegacyLists.TryGetValue`
- `stored.Split`
- `parts[0].Equals`
- `AddEntry`
- `(list.ToString() ?? string.Empty).Split(new[] { '|', ',', ';', ' ' }, StringSplitOptions.RemoveEmptyEntries)

                        .Select`
- `(list.ToString() ?? string.Empty).Split`
- `ConvertContainer`
- `ResolveCompactDistance`
- `bridge.GetFindDistance`
- `ToBoolean`
- `ResolveCompactMaxZ`
- `bridge.GetFindVertical`
- `ParseIntMask(notorietyValue).ToArray`
- `ParseIntMask`
- `bridge.FindList`
- `types.ToArray`
- `colors.ToArray`
- `NumberConversions.ToHex`

Der vollständige Code steht in der Quelldatei; es folgen genaue Auszüge.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private string CompactFindList(InjectionValue[] values)
        {
            if (values == null || values.Length < 1 || values.Length > 7)
                throw new NativeSubrutineException("UO.FindList expects list[,container[,distance[,notoriety[,nearest[,maxZ[,includeIgnored]]]]]].");

            InjectionValue list = values[0];
            var types = new List<int>();
            var colors = new List<int>();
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
            int maxZ = values.Length > 5 ? ResolveCompactMaxZ(values[5]) : bridge.GetFindVertical();
            bool includeIgnored = values.Length > 6 && ToBoolean(values[6]);
            int[] notorieties = ParseIntMask(notorietyValue).ToArray();

            int serial = bridge.FindList(types.ToArray(), colors.ToArray(), container, distance,
                notorieties, nearest, maxZ, includeIgnored);
            return serial != 0 ? NumberConversions.ToHex(serial) : string.Empty;
        }
```


<a id="helper-5b5a72940cbed222"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactFindMan`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue[] values`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5185`.

`private int CompactFindMan(InjectionValue[] values)`

**Ergebnis:** `int`.

**Bedingungen:**

- `nearest`

**Aufrufe:**

- [`ResolveCompactDistance`](DE-Runtime-Helpers-6#helper-6cd9bbd8eee52d89)
- [`bridge.GetFindDistance`](DE-Runtime-Helpers-1#helper-1ba1e391c6a41b97)
- [`ToBoolean`](DE-Runtime-Helpers-D#helper-d641fd02d4c58eac)
- [`ResolveCompactMaxZ`](DE-Runtime-Helpers-7#helper-7bea7bf982fd78fc)
- [`bridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276)
- [`NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](DE-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`FilterMobiles`](DE-Runtime-Helpers-0#helper-072b21f0062ab0b3)
- `mobiles.OrderBy(id => bridge.GetDistance(id)).ThenBy`
- `mobiles.OrderBy`
- [`bridge.GetDistance`](DE-Runtime-Helpers-4#helper-49a0c99032e6375c)
- `mobiles.FirstOrDefault`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue[] values`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5547`.

`private int CompactLaunch(InjectionValue[] values)`

**Ergebnis:** `int`.

**Bedingungen:**

- `values == null || values.Length == 0 || values.Length > 4`
- `fileName.Length == 0`
- `workingDirectory.Length == 0`

**Aufrufe:**

- `values[0].ToString`
- `.Trim`
- [`SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97)
- `values[1].ToString`
- `values[2].ToString`
- [`ToBoolean`](DE-Runtime-Helpers-D#helper-d641fd02d4c58eac)
- [`bridge.Launch`](DE-Runtime-Helpers-A#helper-a680f3457fe26ed6)

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue[] values`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4696`.

`private int CompactMoveItem(InjectionValue[] values)`

**Ergebnis:** `int`.

**Bedingungen:**

- `values == null || values.Length == 0 || values.Length > 8`
- `id == 0`
- `useCoordinateRoute`
- `!MoveItemChecked(id, amount, targetContainer, x, y, z)`

**Aufrufe:**

- [`GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](DE-Runtime-Helpers-9#helper-93966f714d89546d))
- [`NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](DE-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`ConvertMoveDestination`](DE-Runtime-Helpers-6#helper-6ce6cdfa7c2b072f)
- [`bridge.GetX`](DE-Runtime-Helpers-0#helper-0bb775bdf7647217)
- [`bridge.GetY`](DE-Runtime-Helpers-F#helper-fdb81d8563a74fac)
- [`bridge.GetZ`](DE-Runtime-Helpers-2#helper-281c6b26a9278cf2)
- `Math.Max`
- [`ToBoolean`](DE-Runtime-Helpers-D#helper-d641fd02d4c58eac)
- [`bridge.GetQuantity`](DE-Runtime-Helpers-0#helper-0d54b184a9e6f7a0)
- `Math.Min`
- [`MoveItemChecked`](DE-Runtime-Helpers-6#helper-657b552e86f9f9cf)
- [`bridge.MoveItem`](DE-Runtime-Helpers-1#helper-1e5a8dcf2f65926e) ([2](DE-Runtime-Helpers-4#helper-4f578f760acfda3b))
- [`WaitForMoveConfirmation`](DE-Runtime-Helpers-A#helper-a3843a800423009d)
- [`SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97)

Der vollständige Code steht in der Quelldatei; es folgen genaue Auszüge.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private int CompactMoveItem(InjectionValue[] values)
        {
            if (values == null || values.Length == 0 || values.Length > 8)
                throw new NativeSubrutineException("UO.MoveItem expects 1..8 arguments: item, amount, container, x, y, z, timeout, waitConfirmation.");

            int id = GetObject(values[0]);
            if (id == 0)
                return 0;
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

            if (WaitForMoveConfirmation(id, originalQuantity, expectedMoved, targetContainer,
                    useCoordinateRoute, x, y, z, timeout))
                return 1;

            SystemMessage($"UO.MoveItem: no server/world confirmation within {timeout} ms.");
            return 0;
        }
```


<a id="helper-550a8aec63d29d04"></a>
## `InjectionScript.Runtime.InjectionApiUO.Drag`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue id, InjectionValue amount`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5496`.

`public int Drag(InjectionValue id, InjectionValue amount)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`Drag`](DE-Runtime-Helpers-0#helper-0022a330bcac4c5c) ([2](DE-Runtime-Helpers-1#helper-17fa6cdb215a19e2) · [3](DE-Runtime-Helpers-5#helper-550a8aec63d29d04) · [4](DE-Runtime-Helpers-F#helper-f319dd5066d7e4f9))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id, InjectionValue amount) => Drag(id, amount, InjectionValue.Zero);
```


<a id="helper-59f52b31d7b0a0c0"></a>
## `InjectionScript.Runtime.InjectionApiUO.EncodeRecordingText`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string value`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2945`.

`private static string EncodeRecordingText(string value)`

**Ergebnis:** `string`.

**Aufrufe:**

- `Convert.ToBase64String`
- `Encoding.UTF8.GetBytes`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private static string EncodeRecordingText(string value)

            => Convert.ToBase64String(Encoding.UTF8.GetBytes(value ?? string.Empty));
```


<a id="helper-579aec939d22a9b8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1874`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetHeader`](DE-Runtime-Helpers-4#helper-49eba810446d32e3): `bridge.BookSetHeader(state.BookTitle, state.BookAuthor)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "booksetheader":

                    state.BookTitle = Text(0);

                    state.BookAuthor = Text(1);

                    bridge.BookSetHeader(state.BookTitle, state.BookAuthor);

                    return InjectionValue.Unit;
```

<a id="helper-5d0fb477b04eb64e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1717`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMenuHooks`](DE-Runtime-Helpers-4#helper-4093f957f4a9f620): `bridge.ClearMenuHooks()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "cancelallmenuhooks": bridge.ClearMenuHooks(); return InjectionValue.Unit;
```

<a id="helper-55c3395fc29a09fc"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2121`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearChatUserIgnore`](DE-Runtime-Helpers-D#helper-df67821e71bcc138): `bridge.ClearChatUserIgnore()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clearchatuserignore": bridge.ClearChatUserIgnore(); return InjectionValue.Unit;
```

<a id="helper-5cd902a7b12af474"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1856`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearUserStatics`](DE-Runtime-Helpers-2#helper-2d31e6881aa2ee90): `bridge.ClearUserStatics()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clearuserstatics": state.UserStatics.Clear(); bridge.ClearUserStatics(); return InjectionValue.Unit;
```

<a id="helper-54c7b278180982ba"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1576`.

**Ergebnis:** `new InjectionValue(bridge.ColdResistance)`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](DE-Runtime-Helpers-7#helper-7be00ad6a37ef491): [`bridge.ColdResistance`](DE-Runtime-Helpers-7#helper-7be00ad6a37ef491).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "coldresist": return new InjectionValue(bridge.ColdResistance);
```

<a id="helper-574baa3a98f5d093"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2074`.

**Ergebnis:** `new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."))`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](DE-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "dresssavedset":

                case "equipdressset": return new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."));
```

<a id="helper-5cc810478c26d940"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1553`.

`new []`

**Ergebnis:** `[]`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindTypes`](DE-Runtime-Helpers-3#helper-3e7af55ca025133f): `bridge.FindTypes(arguments[0].Kind == InjectionValueKind.Array ? arguments[0].Array.Select(ResolveType).ToArray() : new[] { ResolveType(arguments[0]) }, ArrayArg(1), searchContainers.Select(ConvertClientSearchContainer).ToArray(), Arg(3) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](DE-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2101`.

**Ergebnis:** `StringArray(bridge.GetCharactersForCurrentShard())`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](DE-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetCharactersForCurrentShard())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetCharactersForCurrentShard`](DE-Runtime-Helpers-B#helper-b37c85b903c71b6b): `bridge.GetCharactersForCurrentShard()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getcharslistforshard": return StringArray(bridge.GetCharactersForCurrentShard());
```

<a id="helper-5b1e5fe065df28d0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1673`.

**Ergebnis:** `StringArray(bridge.GetContextMenu())`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](DE-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetContextMenu())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContextMenu`](DE-Runtime-Helpers-5#helper-5aa8284336e1c877): `bridge.GetContextMenu()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getcontextmenu": return StringArray(bridge.GetContextMenu());
```

<a id="helper-56dd19f7eb9ad0df"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1322`.

**Ergebnis:** `new InjectionValue(bridge.GetDistance(Arg(0)))`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](DE-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getdistance": return new InjectionValue(bridge.GetDistance(Arg(0)));
```

<a id="helper-5f176945d5e54cda"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1933`.

**Ergebnis:** `BuildTileData(0, Arg(0))`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.BuildTileData`](DE-Runtime-Helpers-A#helper-aead358980b7fa11): `BuildTileData(0, Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getlandtiledata":

                    return BuildTileData(0, Arg(0));
```

<a id="helper-58ffa8c0595d94bd"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1530`.

**Ergebnis:** `new InjectionValue(bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2)).Length / 3)`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](DE-Runtime-Helpers-D#helper-dd71c8c75041b3cd): `bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getlayercount":

                    // Stealth's deprecated GetLayerCount(X,Y,WorldNum) is the

                    // number of static records at a map cell.  The portable

                    // bridge returns each record as Graphic/Z/Hue triples.

                    return new InjectionValue(bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2)).Length / 3);
```

<a id="helper-58cc05a6e2682fcf"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1650`.

**Ergebnis:** `new InjectionValue(bridge.GetQuantity(Arg(0)))`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity`](DE-Runtime-Helpers-0#helper-0d54b184a9e6f7a0): `bridge.GetQuantity(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getquantity": return new InjectionValue(bridge.GetQuantity(Arg(0)));
```

<a id="helper-55dc4f0a1c9aac86"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1528`.

**Ergebnis:** `new InjectionValue(bridge.GetQuestArrow().Select(value => new InjectionValue(value)).ToArray())`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuestArrow`](DE-Runtime-Helpers-2#helper-27b53088f3dd3320): `bridge.GetQuestArrow()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getquestarrow":

                    return new InjectionValue(bridge.GetQuestArrow().Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-587fbf94ab7ebb1c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1655`.

**Ergebnis:** `new InjectionValue(bridge.GetSkillValue(Text(0), false, false))`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](DE-Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), false, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getskillvalue": return new InjectionValue(bridge.GetSkillValue(Text(0), false, false));
```

<a id="helper-5515e7422f2a4933"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1652`.

**Ergebnis:** `new InjectionValue(bridge.GetGraphics(Arg(0)))`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](DE-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "gettype": return new InjectionValue(bridge.GetGraphics(Arg(0)));
```

<a id="helper-5f7c0c873d001ef9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1786`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyInvite`](DE-Runtime-Helpers-E#helper-e1e5a090ee2ceb80): `bridge.PartyInvite(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "invitetoparty": bridge.PartyInvite(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-5e617299a76d225d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1442`.

**Ergebnis:** `new InjectionValue(bridge.GetRun(Arg(0, bridge.Self)))`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun`](DE-Runtime-Helpers-A#helper-a10a815b62b6f713): `bridge.GetRun(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "isrunning": return new InjectionValue(bridge.GetRun(Arg(0, bridge.Self)));
```

<a id="helper-593d5eb131733ee0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2129`.

**Ergebnis:** `new InjectionValue(selectedJournalEntry?.Name ?? string.Empty)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "linename": return new InjectionValue(selectedJournalEntry?.Name ?? string.Empty);
```

<a id="helper-52edb019b57501d2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1995`.

**Ergebnis:** `SetIndexedGumpValue(Arg(0), "textentry", Arg(1), Text(2))`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](DE-Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "textentry", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "numgumptextentry": return SetIndexedGumpValue(Arg(0), "textentry", Arg(1), Text(2));
```

<a id="helper-54eaf71af84ac0d0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1610`.

**Ergebnis:** `new InjectionValue(bridge.GetLocked(bridge.Self))`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](DE-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "paralyzed": return new InjectionValue(bridge.GetLocked(bridge.Self));
```

<a id="helper-553e956dc1c03feb"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1385`.

**Ergebnis:** `new InjectionValue((bridge as IProxyMetadataBridge)?.ProxyAddress ?? string.Empty)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "proxyip": return new InjectionValue((bridge as IProxyMetadataBridge)?.ProxyAddress ?? string.Empty);
```

<a id="helper-5135f5c72290f1f2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1787`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyRemove`](DE-Runtime-Helpers-5#helper-567c42d9e71b0547): `bridge.PartyRemove(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "removefromparty": bridge.PartyRemove(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-5934c6f6cf0a52f5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1597`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetPauseScriptOnDisconnectStatus`](DE-Runtime-Helpers-7#helper-7a9010838e65ce91): `bridge.SetPauseScriptOnDisconnectStatus(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "setpausescriptondisconnectstatus": bridge.SetPauseScriptOnDisconnectStatus(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-582011eed19aca09"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1735`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.Say`](DE-Runtime-Helpers-7#helper-768e8e197d391cd4): `Say(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "uosay": Say(Text(0)); return InjectionValue.Unit;
```

<a id="helper-5d39f42d4dfb3cb8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1339`.

**Ergebnis:** `new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Unequip(Text(0)) : bridge.Unequip(Arg(0)))`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](DE-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unequip`](DE-Runtime-Helpers-F#helper-f94cf662ee168973): `bridge.Unequip(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "unequip":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Unequip(Text(0)) : bridge.Unequip(Arg(0)));
```

<a id="helper-5c50aff578bce349"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3002`.

**Aufrufe:**
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Add`](DE-Runtime-Helpers-5#helper-5ac2f359660a5324): `state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]), arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](DE-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "addignorelist":

                    state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]),

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1);

                    break;
```

<a id="helper-5878b956269590c4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3057`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](DE-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](DE-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](DE-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](DE-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](DE-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](DE-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](DE-Runtime-Helpers-6#helper-66c382322d6c1cea): [`bridge.LastTarget`](DE-Runtime-Helpers-6#helper-66c382322d6c1cea).

Interner Implementierungscode; kein eigenständiges Skript.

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

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3063`.

**Bedingungen:** `arguments.Length == 0 && bridge.RequestInteractiveObjectInfoTarget() != 0`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveObjectInfoTarget`](DE-Runtime-Helpers-D#helper-d3d5c7d77981178f): `bridge.RequestInteractiveObjectInfoTarget()`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(bridge.GetObjectInfoText(id))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetObjectInfoText`](DE-Runtime-Helpers-5#helper-5cb77a1da579a5be): `bridge.GetObjectInfoText(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](DE-Runtime-Helpers-6#helper-66c382322d6c1cea): [`bridge.LastTarget`](DE-Runtime-Helpers-6#helper-66c382322d6c1cea).

Interner Implementierungscode; kein eigenständiges Skript.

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

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3167`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(string.Join(" | ", bridge.GetFoundItems().Select(id => $"0x{id:X8}")))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems`](DE-Runtime-Helpers-5#helper-5b5b73bb7c444dbf): `bridge.GetFoundItems()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "mfgi":

                    SystemMessage(string.Join(" | ", bridge.GetFoundItems().Select(id => $"0x{id:X8}")));

                    break;
```

<a id="helper-500e871f74be673c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3219`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](DE-Runtime-Helpers-9#helper-9e425a6d23b4daea): `SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject")`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "setcatchbag":

                    SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject");

                    break;
```

<a id="helper-58f150932377d959"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3204`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSeason`](DE-Runtime-Helpers-1#helper-1a8ab3f50f01fd2c): `bridge.SetSeason(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "setseason": bridge.SetSeason(Arg(0)); break;
```

<a id="helper-54ae6763c6d5807d"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindMobile`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `stateFilter`, `rangeFilter`, `verticalFilter`, `directionFilter`, `kindFilter`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3882`.

`public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter, InjectionValue verticalFilter,

            InjectionValue directionFilter, InjectionValue kindFilter)`

**Ergebnis:** `int`.

**Aufrufe:** `stateFilter.ToString`, `rangeFilter.ToString`, `verticalFilter.ToString`, `directionFilter.ToString`, `kindFilter.ToString`, [`bridge.GetX`](DE-Runtime-Helpers-0#helper-0bb775bdf7647217), [`bridge.GetY`](DE-Runtime-Helpers-F#helper-fdb81d8563a74fac), [`bridge.GetZ`](DE-Runtime-Helpers-2#helper-281c6b26a9278cf2).

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `stateFilter.ToString()`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `rangeFilter.ToString()`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `verticalFilter.ToString()`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `directionFilter.ToString()`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `kindFilter.ToString()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](DE-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](DE-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](DE-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](DE-Runtime-Helpers-1#helper-1ba1e391c6a41b97): `bridge.GetFindDistance()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`](DE-Runtime-Helpers-D#helper-df514fc24611d9e9): `bridge.GetMobiles()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](DE-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.MatchesMobileFilters`](DE-Runtime-Helpers-F#helper-f6bcf6b694790e60): `MatchesMobileFilters(id, filters, selfX, selfY, selfZ)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541).

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4829`.

`public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)`

**Ergebnis:** `string`.

**Aufrufe:**

- [`FindType`](DE-Runtime-Helpers-0#helper-0bcf4904598b7439) ([2](DE-Runtime-Helpers-2#helper-2ab81841a345092b) · [3](DE-Runtime-Helpers-3#helper-380ec0ced0eb342f) · [4](DE-Runtime-Helpers-4#helper-4c39f6d71e8788ef) · [5](DE-Runtime-Helpers-5#helper-5bf18893f49e3e3e) · [6](DE-Runtime-Helpers-7#helper-7de8216d2a645787) · [7](DE-Runtime-Helpers-8#helper-8060738c230a8785) · [8](DE-Runtime-Helpers-8#helper-8df9db3f1df05390))
- [`ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4) ([2](DE-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1))
- [`NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](DE-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`ConvertContainer`](DE-Runtime-Helpers-B#helper-b322c83a37aeac47) ([2](DE-Runtime-Helpers-E#helper-e8f71ea40db7e56e))

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3855`.

`public int GetDir(int id)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`bridge.GetDir`](DE-Runtime-Helpers-B#helper-b88c5366091aa999)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetDir(int id) => bridge.GetDir(id);
```


<a id="helper-58d03a841356c8d0"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFoundedText`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5738`.

`public string GetFoundedText()`

**Ergebnis:** `string`.

**Aufrufe:**

—

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetFoundedText() => selectedJournalEntry?.Text ?? string.Empty;
```


<a id="helper-598b9c96f2cbf2d3"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetHP`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3808`.

`public int GetHP(string id)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`GetHP`](DE-Runtime-Helpers-5#helper-598b9c96f2cbf2d3) ([2](DE-Runtime-Helpers-9#helper-9edd066e9d76d807) · [3](DE-Runtime-Helpers-B#helper-b164bb20724f34d7))
- [`GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](DE-Runtime-Helpers-9#helper-93966f714d89546d))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetHP(string id) => GetHP(GetObject(id));
```


<a id="helper-5a8ffc9d0e17bfde"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetLayer`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3836`.

`public string GetLayer()`

**Ergebnis:** `string`.

**Aufrufe:**

- [`GetLayer`](DE-Runtime-Helpers-5#helper-5a8ffc9d0e17bfde) ([2](DE-Runtime-Helpers-7#helper-731645e8f7334e3c))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetLayer() => GetLayer(new InjectionValue(bridge.Self));
```


<a id="helper-500232323ccbf448"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetResistance`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue resistance`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1159`.

`private int GetResistance(InjectionValue resistance)`

**Ergebnis:** `int`.

**Bedingungen:**

- `resistance.Kind != InjectionValueKind.String`

**Aufrufe:**

- [`NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](DE-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- `(resistance.String ?? string.Empty).Trim().ToLowerInvariant`
- `(resistance.String ?? string.Empty).Trim`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue group, InjectionValue tileId`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6429`.

`public InjectionValue GetTileFlags(InjectionValue group, InjectionValue tileId)`

**Ergebnis:** `InjectionValue`.

**Aufrufe:**

- [`bridge.GetTileFlags`](DE-Runtime-Helpers-E#helper-ee188dc314ab1eb5)
- [`NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](DE-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetTileFlags(InjectionValue group, InjectionValue tileId)

            => new InjectionValue(unchecked((int)bridge.GetTileFlags(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))));
```


<a id="helper-5ad8f0934b2d1581"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetUserCodepage`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4005`.

`public int GetUserCodepage()`

**Ergebnis:** `int`.

**Aufrufe:**

—

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetUserCodepage() => Encoding.Default.CodePage;
```


<a id="helper-57e10f21715db6b6"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetWorldTilesArray`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue minX, InjectionValue minY, InjectionValue maxX, InjectionValue maxY, InjectionValue map`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6471`.

`public InjectionValue GetWorldTilesArray(InjectionValue minX, InjectionValue minY, InjectionValue maxX, InjectionValue maxY, InjectionValue map)`

**Ergebnis:** `InjectionValue`.

**Bedingungen:**

- `firstX < 0 || firstY < 0 || lastX > ushort.MaxValue || lastY > ushort.MaxValue

                || world < 0 || world > byte.MaxValue`
- `((long)lastX - firstX + 1) * ((long)lastY - firstY + 1) > 1_000_000L`
- `world != bridge.WorldNumber`
- `cell.Kind == InjectionValueKind.Array`

**Aufrufe:**

- `Math.Min`
- [`NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](DE-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- `Math.Max`
- `Array.Empty<InjectionValue>`
- [`BuildWorldCell`](DE-Runtime-Helpers-9#helper-91dd49cbf390ebea)
- `result.AddRange`
- [`bridge.GetWorldItems`](DE-Runtime-Helpers-2#helper-23d42981a758d0ff)
- `Array.Empty<int>`
- [`bridge.GetX`](DE-Runtime-Helpers-0#helper-0bb775bdf7647217)
- [`bridge.GetY`](DE-Runtime-Helpers-F#helper-fdb81d8563a74fac)
- `result.Add`
- [`BuildWorldTileRecord`](DE-Runtime-Helpers-3#helper-326cd9f5f9963fb3)
- [`bridge.GetGraphics`](DE-Runtime-Helpers-2#helper-25bd7917ecaf6417)
- [`bridge.GetZ`](DE-Runtime-Helpers-2#helper-281c6b26a9278cf2)
- [`bridge.GetColor`](DE-Runtime-Helpers-1#helper-1ed7aa08d9d714bb)
- `result.ToArray`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue amount, InjectionValue id, InjectionValue container, InjectionValue timeout`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4591`.

`public int Grab(InjectionValue amount, InjectionValue id, InjectionValue container, InjectionValue timeout)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`CompactGrab`](DE-Runtime-Helpers-9#helper-9a437a5b5760ecd5)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Grab(InjectionValue amount, InjectionValue id, InjectionValue container, InjectionValue timeout)

            => CompactGrab(new[] { amount, id, container, timeout });
```


<a id="helper-54efd6ebcecd42b1"></a>
## `InjectionScript.Runtime.InjectionApiUO.IgnoreReset`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5489`.

`public void IgnoreReset()`

**Ergebnis:** `void`.

**Aufrufe:**

- [`bridge.IgnoreReset`](DE-Runtime-Helpers-B#helper-be6aa4f1671a990d)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void IgnoreReset() => bridge.IgnoreReset();
```


<a id="helper-5a7c58019c9a3e56"></a>
## `InjectionScript.Runtime.InjectionApiUO.LastStatusX`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4009`.

`public int LastStatusX()`

**Ergebnis:** `int`.

**Aufrufe:**

- [`bridge.GetX`](DE-Runtime-Helpers-0#helper-0bb775bdf7647217)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int LastStatusX() => bridge is IStatusSnapshotBridge snapshot ? snapshot.LastStatusX : bridge.GetX(bridge.LastStatus);
```


<a id="helper-5f48c993d7580aa5"></a>
## `InjectionScript.Runtime.InjectionApiUO.LegacyListEntryMatches`

Prüft die folgenden Bedingungen und liefert das gezeigte Ergebnis.

**Parameter:** `entry`, `expected`, `valueStartsWithListName`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3236`.

`private static bool LegacyListEntryMatches(string entry, IReadOnlyList<InjectionValue> expected,

            bool valueStartsWithListName = true)`

**Ergebnis:** `bool`.

**Ergebnis:** `true`; `false`.

**Aufrufe:** `(entry ?? string.Empty).Split`, `fields[index + offset].Equals`, `expected[index].ToString`.

**Bedingungen:** `expected == null || expected.Count == 0`; `fields.Length < expected.Count + offset`; `!fields[index + offset].Equals(expected[index].ToString(),

                        StringComparison.OrdinalIgnoreCase)`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `expected[index].ToString()`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int id, IgnoreTypeFilter filter`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5291`.

`private bool MatchesIgnoredType(int id, IgnoreTypeFilter filter)`

**Ergebnis:** `bool`.

**Aufrufe:**

- `filter.Matches`
- [`bridge.GetGraphics`](DE-Runtime-Helpers-2#helper-25bd7917ecaf6417)
- [`bridge.GetColor`](DE-Runtime-Helpers-1#helper-1ed7aa08d9d714bb)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private bool MatchesIgnoredType(int id, IgnoreTypeFilter filter) => filter.HasRules

            && filter.Matches(bridge.GetGraphics(id), bridge.GetColor(id));
```


<a id="helper-5a9beab88b0c9f6f"></a>
## `InjectionScript.Runtime.InjectionApiUO.Morph`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string type`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6150`.

`public void Morph(string type)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`Morph`](DE-Runtime-Helpers-5#helper-5a9beab88b0c9f6f) ([2](DE-Runtime-Helpers-6#helper-602327d3972ac4dc))
- [`ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4) ([2](DE-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Morph(string type) => Morph(ResolveType(type));
```


<a id="helper-5cf2a477abae6eea"></a>
## `InjectionScript.Runtime.InjectionApiUO.OpenIDE`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue filePath`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5569`.

`public void OpenIDE(InjectionValue filePath)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`bridge.OpenIDE`](DE-Runtime-Helpers-3#helper-36856a299c9b6306)
- `filePath.ToString`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void OpenIDE(InjectionValue filePath) => bridge.OpenIDE(filePath.ToString());
```


<a id="helper-53434bcf4a88ec2d"></a>
## `InjectionScript.Runtime.InjectionApiUO.Print`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue msg, InjectionValue color`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5582`.

`public void Print(InjectionValue msg, InjectionValue color)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`bridge.Print`](DE-Runtime-Helpers-4#helper-41a6467268a37a5e) ([2](DE-Runtime-Helpers-C#helper-c717484eee38f833))
- [`NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](DE-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- `msg.ToString`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Print(InjectionValue msg, InjectionValue color)

        {

            bridge.Print(NumberConversions.ToInt(color), msg.ToString());

        }
```


<a id="helper-570ab35c8ec26b8b"></a>
## `InjectionScript.Runtime.InjectionApiUO.PrivateGetTile`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int x, int y, int unknown, int minTile, int maxTile`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6170`.

`public string PrivateGetTile(int x, int y, int unknown, int minTile, int maxTile)`

**Ergebnis:** `string`.

**Aufrufe:**

- [`bridge.PrivateGetTile`](DE-Runtime-Helpers-F#helper-f125a59b04870f35)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string PrivateGetTile(int x, int y, int unknown, int minTile, int maxTile)

            => bridge.PrivateGetTile(x, y, unknown, minTile, maxTile);
```


<a id="helper-51a1670bee6192d4"></a>
## `InjectionScript.Runtime.InjectionApiUO.Track`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int flag, int x, int y`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6245`.

`public void Track(int flag, int x, int y)`

**Ergebnis:** `void`.

**Bedingungen:**

- `flag != 0`

**Aufrufe:**

- [`bridge.Track`](DE-Runtime-Helpers-3#helper-316ddc6a2743f0f3)
- [`bridge.TrackOff`](DE-Runtime-Helpers-2#helper-2a9d86ffa1dfe9aa)

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue serialOrName`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6547`.

`public void UserObject(InjectionValue serialOrName)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`UseObject`](DE-Runtime-Helpers-6#helper-61f77dc98822ac2d) ([2](DE-Runtime-Helpers-9#helper-90cb4c05306cf655))
- [`GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](DE-Runtime-Helpers-9#helper-93966f714d89546d))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void UserObject(InjectionValue serialOrName)

            => UseObject(GetObject(serialOrName));
```


<a id="helper-54212fbd911f8ed9"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitMenu`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string prompt1, string choice1, string prompt2, string choice2, string prompt3, string choice3`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3488`.

`public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2, string prompt3, string choice3)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`bridge.WaitMenu`](DE-Runtime-Helpers-4#helper-4f492f6405e8fa07)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2, string prompt3, string choice3)

            => bridge.WaitMenu(prompt1, choice1, prompt2, choice2, prompt3, choice3);
```


<a id="helper-5d3d2d95f9f743bd"></a>
## `InjectionScript.Runtime.InjectionApiUO.WarMode`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int mode`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6002`.

`public void WarMode(int mode)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`bridge.WarMode`](DE-Runtime-Helpers-0#helper-082bc053fa3c8409) ([2](DE-Runtime-Helpers-E#helper-e56382f78bba2379))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void WarMode(int mode) => bridge.WarMode(mode);
```


<a id="helper-58123b27b6ce1d07"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxStam]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1108`.

**Ergebnis:** `bridge.MaxStamina`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`](DE-Runtime-Helpers-A#helper-a792123dee121e06): [`bridge.MaxStamina`](DE-Runtime-Helpers-A#helper-a792123dee121e06).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxStamina
```

<a id="helper-5137dcb9f66364db"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalisa]`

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

<a id="helper-58f32763fb5d5e3d"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistCold]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1123`.

**Ergebnis:** `bridge.ColdResistance`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](DE-Runtime-Helpers-7#helper-7be00ad6a37ef491): [`bridge.ColdResistance`](DE-Runtime-Helpers-7#helper-7be00ad6a37ef491).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.ColdResistance
```

<a id="helper-5302cdcf012ea22f"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Intelligence]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1031`.

**Ergebnis:** `bridge.Intelligence`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](DE-Runtime-Helpers-0#helper-0a24187e0c144474): [`bridge.Intelligence`](DE-Runtime-Helpers-0#helper-0a24187e0c144474).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.Intelligence
```

<a id="helper-53f9b1237827b20e"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsFrozen]`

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

<a id="helper-549cdc104f16c78d"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:981`.

`values`

**Ergebnis:** `values`.

**Ergebnis:** `new InjectionValue(CompactStepQ(values))`.

**Aufrufe:** [`CompactStepQ`](DE-Runtime-Helpers-3#helper-333d17afc18c5d7b).

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](DE-Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a id="helper-5c52139ed5d02e16"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1092`.

`value`

**Ergebnis:** `value`.

**Ergebnis:** `getter(GetObject(value))`.

**Aufrufe:** `getter`, [`GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](DE-Runtime-Helpers-9#helper-93966f714d89546d)).

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-5f691f2bc8284b4e"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1092`.

`value`

**Ergebnis:** `value`.

**Ergebnis:** `getter(GetObject(value))`.

**Aufrufe:** `getter`, [`GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](DE-Runtime-Helpers-9#helper-93966f714d89546d)).

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-5da24316ddecfc1e"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1086`.

**Ergebnis:** `getter(bridge.Self)`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-54572e913ee302db"></a>
## `InjectionScript.Runtime.InjectionRuntime.Tokenize`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string commandLine`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeConsoleDispatch.cs:335`.

`private static IEnumerable<ConsoleToken> Tokenize(string commandLine)`

**Ergebnis:** `IEnumerable<ConsoleToken>`.

**Bedingungen:**

- `c == '\\' && quote != '\0'`
- `index + 1 < commandLine.Length && commandLine[index + 1] == quote`
- `(count & 1) != 0`
- `quote != '\0'`

**Aufrufe:**

- `token.Append`
- `char.IsWhiteSpace`
- `token.ToString`
- `token.Clear`

Der vollständige Code steht in der Quelldatei; es folgen genaue Auszüge.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private static IEnumerable<ConsoleToken> Tokenize(string commandLine)
        {
            var token = new StringBuilder();
            char quote = '\0';
            bool started = false, quoted = false;
            commandLine = commandLine ?? string.Empty;
            for (int index = 0; index < commandLine.Length; index++)
            {
// …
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
                started = true;
                token.Append(c);
            }
            if (quote != '\0')
                throw new NativeSubrutineException("Unterminated quote in UO.Exec command.");
            if (started)
                yield return new ConsoleToken(token.ToString(), quoted);
        }
```


<a id="helper-55e4aca2d2d92c7f"></a>
## `InjectionScript.Runtime.InjectionValue.FormatArray`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue[] array, HashSet<InjectionValue[]> ancestors, int depth`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionValue.cs:426`.

`private static string FormatArray(InjectionValue[] array, HashSet<InjectionValue[]> ancestors, int depth)`

**Ergebnis:** `string`.

**Bedingungen:**

- `array == null`
- `depth >= 256`
- `!ancestors.Add(array)`

**Aufrufe:**

- `ancestors.Add`
- `string.Join`
- `array.Select`
- [`FormatArray`](DE-Runtime-Helpers-5#helper-55e4aca2d2d92c7f)
- `value.ToString`
- `ancestors.Remove`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string name, int type, int hue`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs:32`.

`public void Add(string name, int type, int hue)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`RequireName`](DE-Runtime-Helpers-6#helper-67350b39123cd76a)
- [`Normalize`](DE-Runtime-Helpers-5#helper-50fb9b692ded48f1)
- [`FilterFor`](DE-Runtime-Helpers-D#helper-dab7f422de5f5bc2)

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int value`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs:109`.

`private static int Normalize(int value)`

**Ergebnis:** `int`.

**Bedingungen:**

- `value > ushort.MaxValue`

**Aufrufe:**

- `nameof`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private static int Normalize(int value)
        {
            if (value > ushort.MaxValue) throw new ArgumentOutOfRangeException(nameof(value), "Ignore type and color must be -1 or 0..65535.");
            return value < 0 || value == ushort.MaxValue ? -1 : value;
        }
```
