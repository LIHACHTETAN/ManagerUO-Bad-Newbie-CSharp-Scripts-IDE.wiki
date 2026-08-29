# Runtime API — Гампы и меню

**Категория Runtime:** Ґампи й меню · **Элементов:** 55

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Расстояние и направление](Runtime-API-03-Distance-and-Direction) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Сохранённые объекты →](Runtime-API-05-Stored-Objects)

## Команды раздела

- [`GetGump`](#api-getgump) — `Function`
- [`GetGumpButtonsDescription`](#api-getgumpbuttonsdescription) — `Function`
- [`GetGumpCount`](#api-getgumpcount) — `Function`
- [`GetGumpFullLines`](#api-getgumpfulllines) — `Function`
- [`GetGumpID`](#api-getgumpid) — `Function`
- [`GetGumpInfo`](#api-getgumpinfo) — `Function`
- [`GetGumpsCount`](#api-getgumpscount) — `Function`
- [`GetGumpSerial`](#api-getgumpserial) — `Function`
- [`GetGumpShortLines`](#api-getgumpshortlines) — `Function`
- [`GetLastMenuItems`](#api-getlastmenuitems) — `Function`
- [`GetMenuItems`](#api-getmenuitems) — `Function`
- [`GetMenuItemsEx`](#api-getmenuitemsex) — `Function`
- [`UO.AutoMenu`](#api-uo-automenu) — `Command`
- [`UO.CancelAllMenuHooks`](#api-uo-cancelallmenuhooks) — `Function`
- [`UO.CancelGump`](#api-uo-cancelgump) — `Command`
- [`UO.CancelMenu`](#api-uo-cancelmenu) — `Command`
- [`UO.CloseClientGump`](#api-uo-closeclientgump) — `Function`
- [`UO.CloseMenu`](#api-uo-closemenu) — `Function`
- [`UO.CloseSimpleGump`](#api-uo-closesimplegump) — `Function`
- [`UO.GetGump`](#api-uo-getgump) — `Function`
- [`UO.GetGumpButtonsDescription`](#api-uo-getgumpbuttonsdescription) — `Function`
- [`UO.GetGumpCount`](#api-uo-getgumpcount) — `Function`
- [`UO.GetGumpFullLines`](#api-uo-getgumpfulllines) — `Function`
- [`UO.GetGumpID`](#api-uo-getgumpid) — `Function`
- [`UO.GetGumpInfo`](#api-uo-getgumpinfo) — `Function`
- [`UO.GetGumpsCount`](#api-uo-getgumpscount) — `Function`
- [`UO.GetGumpSerial`](#api-uo-getgumpserial) — `Function`
- [`UO.GetGumpShortLines`](#api-uo-getgumpshortlines) — `Function`
- [`UO.GetLastMenuItems`](#api-uo-getlastmenuitems) — `Function`
- [`UO.GetMenuItems`](#api-uo-getmenuitems) — `Function`
- [`UO.GetMenuItemsEx`](#api-uo-getmenuitemsex) — `Function`
- [`UO.GumpAutoCheckBox`](#api-uo-gumpautocheckbox) — `Function`
- [`UO.GumpAutoRadiobutton`](#api-uo-gumpautoradiobutton) — `Function`
- [`UO.GumpExists`](#api-uo-gumpexists) — `Function`
- [`UO.GumpObject`](#api-uo-gumpobject) — `Command`
- [`UO.InfoGump`](#api-uo-infogump) — `Command`
- [`UO.InfoGumps`](#api-uo-infogumps) — `Command`
- [`UO.IsGump`](#api-uo-isgump) — `Function`
- [`UO.IsGumpCanBeClosed`](#api-uo-isgumpcanbeclosed) — `Function`
- [`UO.LastGump`](#api-uo-lastgump) — `Function`
- [`UO.MenuHookPresent`](#api-uo-menuhookpresent) — `Function`
- [`UO.MenuPresent`](#api-uo-menupresent) — `Function`
- [`UO.NumGumpButton`](#api-uo-numgumpbutton) — `Function`
- [`UO.NumGumpCheckBox`](#api-uo-numgumpcheckbox) — `Function`
- [`UO.NumGumpRadiobutton`](#api-uo-numgumpradiobutton) — `Function`
- [`UO.ReqVirtuesGump`](#api-uo-reqvirtuesgump) — `Function`
- [`UO.SelectGump`](#api-uo-selectgump) — `Command`
- [`UO.SendGumpSelect`](#api-uo-sendgumpselect) — `Command`
- [`UO.SetGump`](#api-uo-setgump) — `Command`
- [`UO.WaitGump`](#api-uo-waitgump) — `Function`
- [`UO.WaitGumpCheck`](#api-uo-waitgumpcheck) — `Command`
- [`UO.WaitGumpEntry`](#api-uo-waitgumpentry) — `Command`
- [`UO.WaitingForMenu`](#api-uo-waitingformenu) — `Command`
- [`UO.WaitingMenu`](#api-uo-waitingmenu) — `Function`
- [`UO.WaitMenu`](#api-uo-waitmenu) — `Command`

<a id="api-getgump"></a>
### `GetGump`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetGump(gumpId: Integer, identifier: String) -> Variant
GetGump(gumpId: Integer, identifier: String, key: Integer) -> Variant
GetGump(identifier: String) -> Variant
GetGump(identifier: String, key: Integer) -> Variant
```

**Описание**

GetGump — function, зареєстрований поточним runtime InjectionScript. Параметри: gumpId: Integer, identifier: String, key: Integer. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 gumpId; consumed by the registered native delegate in its declared positional order as Integer; ARGUMENT CONTRACT -&gt; position 2 identifier; consumed by the registered native delegate in its declared positional order as String.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `gumpId` | `Integer` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 identifier; consumed by the registered native delegate in its declared positional order as String |
| `identifier` | `String` | нет | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 2 key; consumed by the registered native delegate in its declared positional order as Integer |
| `key` | `Integer` | нет | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 3 key; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = UO.GetGump(self, 'value', 1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `ARGUMENT CONTRACT -> position 1 identifier; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetGump(identifier: String)`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `ARGUMENT CONTRACT -> position 2 key; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetGump(identifier: String, key: Int32)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetGump(gumpId: Int32, identifier: String)`
- `ARGUMENT CONTRACT -> position 1 gumpId; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 2 identifier; consumed by the registered native delegate in its declared positional order as String`
- `ARGUMENT CONTRACT -> position 3 key; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetGump(gumpId: Int32, identifier: String, key: Int32)`

</details>

---

<a id="api-getgumpbuttonsdescription"></a>
### `GetGumpButtonsDescription`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetGumpButtonsDescription(GumpIndex: Variant) -> Variant
```

**Описание**

GetGumpButtonsDescription — function, зареєстрований поточним runtime InjectionScript. Параметри: GumpIndex: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetGumpButtonsDescription"]; ARGUMENT -&gt; position 1 GumpIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `GumpIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 GumpIndex; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetGumpButtonsDescription(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetGumpButtonsDescription"]`
- `ARGUMENT -> position 1 GumpIndex; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetGumpButtonsDescription`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetGumpButtonsDescription(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpButtonsDescription(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpButtonsDescription(index: Int32)`
- `CALL -> InjectionApiUO.StringArray`
- `RESULT -> StringArray(bridge.GetGumpButtonsDescription(Arg(0)))`
- `BRANCH LOGIC -> return StringArray(bridge.GetGumpButtonsDescription(Arg(0)));`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-getgumpcount"></a>
### `GetGumpCount`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetGumpCount() -> Integer
```

**Описание**

GetGumpCount — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetGumpCount(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.GetGumpCount().


**Пример Yoko Script**

```vb
VAR value = UO.GetGumpCount()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetGumpCount()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetGumpCount()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount()`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-getgumpfulllines"></a>
### `GetGumpFullLines`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetGumpFullLines(GumpIndex: Variant) -> Variant
```

**Описание**

GetGumpFullLines — function, зареєстрований поточним runtime InjectionScript. Параметри: GumpIndex: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetGumpFullLines"]; ARGUMENT -&gt; position 1 GumpIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `GumpIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 GumpIndex; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetGumpFullLines(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetGumpFullLines"]`
- `ARGUMENT -> position 1 GumpIndex; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetGumpFullLines`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetGumpFullLines(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpFullLines(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpFullLines(index: Int32)`
- `CALL -> InjectionApiUO.StringArray`
- `RESULT -> StringArray(bridge.GetGumpFullLines(Arg(0)))`
- `BRANCH LOGIC -> return StringArray(bridge.GetGumpFullLines(Arg(0)));`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-getgumpid"></a>
### `GetGumpID`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetGumpID(GumpIndex: Variant) -> Variant
```

**Описание**

GetGumpID — function, зареєстрований поточним runtime InjectionScript. Параметри: GumpIndex: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetGumpID"]; ARGUMENT -&gt; position 1 GumpIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `GumpIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 GumpIndex; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetGumpID(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetGumpID"]`
- `ARGUMENT -> position 1 GumpIndex; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetGumpId`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetGumpId(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpId(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpId(index: Int32)`
- `RESULT -> new InjectionValue(bridge.GetGumpId(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetGumpId(Arg(0)));`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-getgumpinfo"></a>
### `GetGumpInfo`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetGumpInfo(GumpIndex: Variant) -> Variant
```

**Описание**

GetGumpInfo — function, зареєстрований поточним runtime InjectionScript. Параметри: GumpIndex: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetGumpInfo"]; ARGUMENT -&gt; position 1 GumpIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `GumpIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 GumpIndex; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetGumpInfo(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetGumpInfo"]`
- `ARGUMENT -> position 1 GumpIndex; read by Arg`
- `STATE -> InjectionApiState.IgnoredGumpIds`
- `STATE -> InjectionApiState.IgnoredGumpSerials`
- `BRIDGE CONTRACT -> IApiBridge.GetGumpButtonsDescription`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetGumpButtonsDescription(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpButtonsDescription(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpButtonsDescription(index: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetGumpFullLines`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetGumpFullLines(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpFullLines(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpFullLines(index: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetGumpId`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetGumpId(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpId(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpId(index: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetGumpSerial`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetGumpSerial(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpSerial(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpSerial(index: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetGumpTextLines`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetGumpTextLines(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpTextLines(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpTextLines(index: Int32)`
- `CALL -> InjectionApiUO.StringArray`
- `RESULT -> new InjectionValue(Array.Empty<InjectionValue>())`
- `RESULT -> new InjectionValue(new[] { new InjectionValue(serial), new InjectionValue(id), StringArray(bridge.GetGumpTextLines(index)), StringArray(bridge.GetGumpButtonsDescription(index)), StringArray(bridge.GetGumpFullLines(index)) })`
- `BRANCH LOGIC -> { int index = Arg(0); int serial = bridge.GetGumpSerial(index); int id = bridge.GetGumpId(index); if (state.IgnoredGumpIds.Contains(id) || state.IgnoredGumpSerials.Contains(serial)) return new InjectionValue(Array.Empty<InjectionValue>()); return new InjectionValue(new[] { new InjectionValue(serial), new InjectionValue(id), StringArray(bridge.GetGumpTextLines(index)), StringArray(bridge.GetGumpButtonsDescription(i...`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-getgumpscount"></a>
### `GetGumpsCount`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetGumpsCount() -> Variant
```

**Описание**

GetGumpsCount — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetGumpsCount"]; BRIDGE CONTRACT -&gt; IApiBridge.GetGumpCount.


**Пример Yoko Script**

```vb
VAR value = UO.GetGumpsCount()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetGumpsCount"]`
- `BRIDGE CONTRACT -> IApiBridge.GetGumpCount`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetGumpCount()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount()`
- `RESULT -> new InjectionValue(bridge.GetGumpCount())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetGumpCount());`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-getgumpserial"></a>
### `GetGumpSerial`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetGumpSerial(GumpIndex: Variant) -> Variant
```

**Описание**

GetGumpSerial — function, зареєстрований поточним runtime InjectionScript. Параметри: GumpIndex: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetGumpSerial"]; ARGUMENT -&gt; position 1 GumpIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `GumpIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 GumpIndex; read by Arg |

**Пример Yoko Script**

```vb
VAR serial = UO.GetGumpSerial(1)
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetGumpSerial"]`
- `ARGUMENT -> position 1 GumpIndex; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetGumpSerial`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetGumpSerial(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpSerial(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpSerial(index: Int32)`
- `RESULT -> new InjectionValue(bridge.GetGumpSerial(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetGumpSerial(Arg(0)));`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-getgumpshortlines"></a>
### `GetGumpShortLines`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetGumpShortLines(GumpIndex: Variant) -> Variant
```

**Описание**

GetGumpShortLines — function, зареєстрований поточним runtime InjectionScript. Параметри: GumpIndex: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetGumpShortLines"]; ARGUMENT -&gt; position 1 GumpIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `GumpIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 GumpIndex; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetGumpShortLines(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetGumpShortLines"]`
- `ARGUMENT -> position 1 GumpIndex; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetGumpShortLines`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetGumpShortLines(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpShortLines(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpShortLines(index: Int32)`
- `CALL -> InjectionApiUO.StringArray`
- `RESULT -> StringArray(bridge.GetGumpShortLines(Arg(0)))`
- `BRANCH LOGIC -> return StringArray(bridge.GetGumpShortLines(Arg(0)));`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-getlastmenuitems"></a>
### `GetLastMenuItems`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetLastMenuItems() -> Variant
```

**Описание**

GetLastMenuItems — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetLastMenuItems"]; BRIDGE CONTRACT -&gt; IApiBridge.GetLastMenuItems.


**Пример Yoko Script**

```vb
VAR value = UO.GetLastMenuItems()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetLastMenuItems"]`
- `BRIDGE CONTRACT -> IApiBridge.GetLastMenuItems`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetLastMenuItems()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuItems()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuItems()`
- `CALL -> InjectionApiUO.StringArray`
- `RESULT -> StringArray(bridge.GetLastMenuItems())`
- `BRANCH LOGIC -> return StringArray(bridge.GetLastMenuItems());`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-getmenuitems"></a>
### `GetMenuItems`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetMenuItems(Caption: Variant) -> Variant
```

**Описание**

GetMenuItems — function, зареєстрований поточним runtime InjectionScript. Параметри: Caption: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetMenuItems"]; ARGUMENT -&gt; position 1 Caption; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Caption` | `Variant` | да | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | ARGUMENT -&gt; position 1 Caption; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.GetMenuItems(TRUE)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetMenuItems"]`
- `ARGUMENT -> position 1 Caption; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.GetMenuItems`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetMenuItems(caption: String, extended: Boolean)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems(caption: String, extended: Boolean)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems(caption: String, extended: Boolean)`
- `CALL -> InjectionApiUO.StringArray`
- `RESULT -> StringArray(bridge.GetMenuItems(Text(0), false))`
- `BRANCH LOGIC -> return StringArray(bridge.GetMenuItems(Text(0), false));`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-getmenuitemsex"></a>
### `GetMenuItemsEx`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetMenuItemsEx(Caption: Variant) -> Variant
```

**Описание**

GetMenuItemsEx — function, зареєстрований поточним runtime InjectionScript. Параметри: Caption: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetMenuItemsEx"]; ARGUMENT -&gt; position 1 Caption; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Caption` | `Variant` | да | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | ARGUMENT -&gt; position 1 Caption; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.GetMenuItemsEx(TRUE)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetMenuItemsEx"]`
- `ARGUMENT -> position 1 Caption; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.GetMenuItems`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetMenuItems(caption: String, extended: Boolean)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems(caption: String, extended: Boolean)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems(caption: String, extended: Boolean)`
- `CALL -> InjectionApiUO.StringArray`
- `RESULT -> StringArray(bridge.GetMenuItems(Text(0), true))`
- `BRANCH LOGIC -> return StringArray(bridge.GetMenuItems(Text(0), true));`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-automenu"></a>
### `UO.AutoMenu`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.AutoMenu(prompt: Variant, choice: Variant)
```

**Описание**

UO.AutoMenu — command, зареєстрований поточним runtime InjectionScript. Параметри: prompt: Variant, choice: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["AutoMenu"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `prompt` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 prompt: consumed by the AutoMenu branch |
| `choice` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 choice: consumed by the AutoMenu branch |

**Пример Yoko Script**

```vb
UO.AutoMenu(1, 1)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["AutoMenu"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 prompt: consumed by the AutoMenu branch`
- `ARGUMENT -> position 2 choice: consumed by the AutoMenu branch`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-cancelallmenuhooks"></a>
### `UO.CancelAllMenuHooks`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.CancelAllMenuHooks() -> Variant
```

**Описание**

UO.CancelAllMenuHooks — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["CancelAllMenuHooks"]; BRIDGE CONTRACT -&gt; IApiBridge.ClearMenuHooks.


**Пример Yoko Script**

```vb
VAR success = UO.CancelAllMenuHooks()
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["CancelAllMenuHooks"]`
- `BRIDGE CONTRACT -> IApiBridge.ClearMenuHooks`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ClearMenuHooks()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMenuHooks()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMenuHooks()`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.ClearMenuHooks(); return InjectionValue.Unit;`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-cancelgump"></a>
### `UO.CancelGump`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.CancelGump()
UO.CancelGump(gumpId: Variant)
```

**Описание**

UO.CancelGump — command, зареєстрований поточним runtime InjectionScript. Параметри: gumpId: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["CancelGump"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `gumpId` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 gumpId: consumed by the CancelGump branch |

**Пример Yoko Script**

```vb
UO.CancelGump(self)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["CancelGump"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `ARGUMENT -> position 1 gumpId: consumed by the CancelGump branch`

</details>

---

<a id="api-uo-cancelmenu"></a>
### `UO.CancelMenu`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.CancelMenu()
```

**Описание**

UO.CancelMenu — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["CancelMenu"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.


**Пример Yoko Script**

```vb
UO.CancelMenu()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["CancelMenu"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-closeclientgump"></a>
### `UO.CloseClientGump`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.CloseClientGump(ID: Variant) -> Variant
```

**Описание**

UO.CloseClientGump — function, зареєстрований поточним runtime InjectionScript. Параметри: ID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["CloseClientGump"]; ARGUMENT -&gt; position 1 ID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ID; read by Arg |

**Пример Yoko Script**

```vb
VAR serial = UO.CloseClientGump(self)
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["CloseClientGump"]`
- `ARGUMENT -> position 1 ID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.CloseClientGump`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.CloseClientGump(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientGump(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientGump(id: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.CloseClientGump(Arg(0)); return InjectionValue.Unit;`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-closemenu"></a>
### `UO.CloseMenu`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.CloseMenu() -> Variant
```

**Описание**

UO.CloseMenu — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["CloseMenu"]; BRIDGE CONTRACT -&gt; IApiBridge.CloseMenu.


**Пример Yoko Script**

```vb
VAR value = UO.CloseMenu()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["CloseMenu"]`
- `BRIDGE CONTRACT -> IApiBridge.CloseMenu`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.CloseMenu()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseMenu()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseMenu()`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.CloseMenu(); return InjectionValue.Unit;`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-closesimplegump"></a>
### `UO.CloseSimpleGump`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.CloseSimpleGump(GumpIndex: Variant) -> Variant
```

**Описание**

UO.CloseSimpleGump — function, зареєстрований поточним runtime InjectionScript. Параметри: GumpIndex: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["CloseSimpleGump"]; ARGUMENT -&gt; position 1 GumpIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `GumpIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 GumpIndex; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.CloseSimpleGump(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["CloseSimpleGump"]`
- `ARGUMENT -> position 1 GumpIndex; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.CloseSimpleGump`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.CloseSimpleGump(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump(index: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.CloseSimpleGump(Arg(0)); return InjectionValue.Unit;`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-getgump"></a>
### `UO.GetGump`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetGump(gumpId: Integer, identifier: String) -> Variant
UO.GetGump(gumpId: Integer, identifier: String, key: Integer) -> Variant
UO.GetGump(identifier: String) -> Variant
UO.GetGump(identifier: String, key: Integer) -> Variant
```

**Описание**

GetGump — function, зареєстрований поточним runtime InjectionScript. Параметри: gumpId: Integer, identifier: String, key: Integer. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 gumpId; consumed by the registered native delegate in its declared positional order as Integer; ARGUMENT CONTRACT -&gt; position 2 identifier; consumed by the registered native delegate in its declared positional order as String.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `gumpId` | `Integer` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 identifier; consumed by the registered native delegate in its declared positional order as String |
| `identifier` | `String` | нет | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 2 key; consumed by the registered native delegate in its declared positional order as Integer |
| `key` | `Integer` | нет | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 3 key; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = UO.GetGump(self, 'value', 1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetGump`
- `ARGUMENT CONTRACT -> position 1 identifier; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetGump(identifier: String)`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `ARGUMENT CONTRACT -> position 2 key; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetGump(identifier: String, key: Int32)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetGump(gumpId: Int32, identifier: String)`
- `ARGUMENT CONTRACT -> position 1 gumpId; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 2 identifier; consumed by the registered native delegate in its declared positional order as String`
- `ARGUMENT CONTRACT -> position 3 key; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetGump(gumpId: Int32, identifier: String, key: Int32)`

</details>

---

<a id="api-uo-getgumpbuttonsdescription"></a>
### `UO.GetGumpButtonsDescription`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetGumpButtonsDescription(GumpIndex: Variant) -> Variant
```

**Описание**

GetGumpButtonsDescription — function, зареєстрований поточним runtime InjectionScript. Параметри: GumpIndex: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetGumpButtonsDescription"]; ARGUMENT -&gt; position 1 GumpIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `GumpIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 GumpIndex; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetGumpButtonsDescription(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetGumpButtonsDescription"]`
- `ARGUMENT -> position 1 GumpIndex; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetGumpButtonsDescription`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetGumpButtonsDescription(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpButtonsDescription(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpButtonsDescription(index: Int32)`
- `CALL -> InjectionApiUO.StringArray`
- `RESULT -> StringArray(bridge.GetGumpButtonsDescription(Arg(0)))`
- `BRANCH LOGIC -> return StringArray(bridge.GetGumpButtonsDescription(Arg(0)));`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-getgumpcount"></a>
### `UO.GetGumpCount`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetGumpCount() -> Integer
```

**Описание**

GetGumpCount — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetGumpCount(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.GetGumpCount().


**Пример Yoko Script**

```vb
VAR value = UO.GetGumpCount()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetGumpCount`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetGumpCount()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetGumpCount()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount()`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-getgumpfulllines"></a>
### `UO.GetGumpFullLines`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetGumpFullLines(GumpIndex: Variant) -> Variant
```

**Описание**

GetGumpFullLines — function, зареєстрований поточним runtime InjectionScript. Параметри: GumpIndex: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetGumpFullLines"]; ARGUMENT -&gt; position 1 GumpIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `GumpIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 GumpIndex; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetGumpFullLines(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetGumpFullLines"]`
- `ARGUMENT -> position 1 GumpIndex; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetGumpFullLines`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetGumpFullLines(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpFullLines(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpFullLines(index: Int32)`
- `CALL -> InjectionApiUO.StringArray`
- `RESULT -> StringArray(bridge.GetGumpFullLines(Arg(0)))`
- `BRANCH LOGIC -> return StringArray(bridge.GetGumpFullLines(Arg(0)));`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-getgumpid"></a>
### `UO.GetGumpID`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetGumpID(GumpIndex: Variant) -> Variant
```

**Описание**

GetGumpID — function, зареєстрований поточним runtime InjectionScript. Параметри: GumpIndex: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetGumpID"]; ARGUMENT -&gt; position 1 GumpIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `GumpIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 GumpIndex; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetGumpID(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetGumpID"]`
- `ARGUMENT -> position 1 GumpIndex; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetGumpId`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetGumpId(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpId(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpId(index: Int32)`
- `RESULT -> new InjectionValue(bridge.GetGumpId(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetGumpId(Arg(0)));`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-getgumpinfo"></a>
### `UO.GetGumpInfo`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetGumpInfo(GumpIndex: Variant) -> Variant
```

**Описание**

GetGumpInfo — function, зареєстрований поточним runtime InjectionScript. Параметри: GumpIndex: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetGumpInfo"]; ARGUMENT -&gt; position 1 GumpIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `GumpIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 GumpIndex; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetGumpInfo(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetGumpInfo"]`
- `ARGUMENT -> position 1 GumpIndex; read by Arg`
- `STATE -> InjectionApiState.IgnoredGumpIds`
- `STATE -> InjectionApiState.IgnoredGumpSerials`
- `BRIDGE CONTRACT -> IApiBridge.GetGumpButtonsDescription`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetGumpButtonsDescription(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpButtonsDescription(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpButtonsDescription(index: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetGumpFullLines`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetGumpFullLines(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpFullLines(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpFullLines(index: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetGumpId`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetGumpId(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpId(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpId(index: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetGumpSerial`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetGumpSerial(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpSerial(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpSerial(index: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetGumpTextLines`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetGumpTextLines(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpTextLines(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpTextLines(index: Int32)`
- `CALL -> InjectionApiUO.StringArray`
- `RESULT -> new InjectionValue(Array.Empty<InjectionValue>())`
- `RESULT -> new InjectionValue(new[] { new InjectionValue(serial), new InjectionValue(id), StringArray(bridge.GetGumpTextLines(index)), StringArray(bridge.GetGumpButtonsDescription(index)), StringArray(bridge.GetGumpFullLines(index)) })`
- `BRANCH LOGIC -> { int index = Arg(0); int serial = bridge.GetGumpSerial(index); int id = bridge.GetGumpId(index); if (state.IgnoredGumpIds.Contains(id) || state.IgnoredGumpSerials.Contains(serial)) return new InjectionValue(Array.Empty<InjectionValue>()); return new InjectionValue(new[] { new InjectionValue(serial), new InjectionValue(id), StringArray(bridge.GetGumpTextLines(index)), StringArray(bridge.GetGumpButtonsDescription(i...`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-getgumpscount"></a>
### `UO.GetGumpsCount`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetGumpsCount() -> Variant
```

**Описание**

GetGumpsCount — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetGumpsCount"]; BRIDGE CONTRACT -&gt; IApiBridge.GetGumpCount.


**Пример Yoko Script**

```vb
VAR value = UO.GetGumpsCount()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetGumpsCount"]`
- `BRIDGE CONTRACT -> IApiBridge.GetGumpCount`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetGumpCount()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount()`
- `RESULT -> new InjectionValue(bridge.GetGumpCount())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetGumpCount());`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-getgumpserial"></a>
### `UO.GetGumpSerial`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetGumpSerial(GumpIndex: Variant) -> Variant
```

**Описание**

GetGumpSerial — function, зареєстрований поточним runtime InjectionScript. Параметри: GumpIndex: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetGumpSerial"]; ARGUMENT -&gt; position 1 GumpIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `GumpIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 GumpIndex; read by Arg |

**Пример Yoko Script**

```vb
VAR serial = UO.GetGumpSerial(1)
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetGumpSerial"]`
- `ARGUMENT -> position 1 GumpIndex; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetGumpSerial`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetGumpSerial(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpSerial(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpSerial(index: Int32)`
- `RESULT -> new InjectionValue(bridge.GetGumpSerial(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetGumpSerial(Arg(0)));`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-getgumpshortlines"></a>
### `UO.GetGumpShortLines`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetGumpShortLines(GumpIndex: Variant) -> Variant
```

**Описание**

GetGumpShortLines — function, зареєстрований поточним runtime InjectionScript. Параметри: GumpIndex: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetGumpShortLines"]; ARGUMENT -&gt; position 1 GumpIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `GumpIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 GumpIndex; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetGumpShortLines(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetGumpShortLines"]`
- `ARGUMENT -> position 1 GumpIndex; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetGumpShortLines`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetGumpShortLines(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpShortLines(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpShortLines(index: Int32)`
- `CALL -> InjectionApiUO.StringArray`
- `RESULT -> StringArray(bridge.GetGumpShortLines(Arg(0)))`
- `BRANCH LOGIC -> return StringArray(bridge.GetGumpShortLines(Arg(0)));`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-getlastmenuitems"></a>
### `UO.GetLastMenuItems`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetLastMenuItems() -> Variant
```

**Описание**

GetLastMenuItems — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetLastMenuItems"]; BRIDGE CONTRACT -&gt; IApiBridge.GetLastMenuItems.


**Пример Yoko Script**

```vb
VAR value = UO.GetLastMenuItems()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetLastMenuItems"]`
- `BRIDGE CONTRACT -> IApiBridge.GetLastMenuItems`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetLastMenuItems()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuItems()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuItems()`
- `CALL -> InjectionApiUO.StringArray`
- `RESULT -> StringArray(bridge.GetLastMenuItems())`
- `BRANCH LOGIC -> return StringArray(bridge.GetLastMenuItems());`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-getmenuitems"></a>
### `UO.GetMenuItems`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetMenuItems(Caption: Variant) -> Variant
```

**Описание**

GetMenuItems — function, зареєстрований поточним runtime InjectionScript. Параметри: Caption: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetMenuItems"]; ARGUMENT -&gt; position 1 Caption; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Caption` | `Variant` | да | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | ARGUMENT -&gt; position 1 Caption; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.GetMenuItems(TRUE)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetMenuItems"]`
- `ARGUMENT -> position 1 Caption; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.GetMenuItems`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetMenuItems(caption: String, extended: Boolean)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems(caption: String, extended: Boolean)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems(caption: String, extended: Boolean)`
- `CALL -> InjectionApiUO.StringArray`
- `RESULT -> StringArray(bridge.GetMenuItems(Text(0), false))`
- `BRANCH LOGIC -> return StringArray(bridge.GetMenuItems(Text(0), false));`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-getmenuitemsex"></a>
### `UO.GetMenuItemsEx`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetMenuItemsEx(Caption: Variant) -> Variant
```

**Описание**

GetMenuItemsEx — function, зареєстрований поточним runtime InjectionScript. Параметри: Caption: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetMenuItemsEx"]; ARGUMENT -&gt; position 1 Caption; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Caption` | `Variant` | да | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | ARGUMENT -&gt; position 1 Caption; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.GetMenuItemsEx(TRUE)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetMenuItemsEx"]`
- `ARGUMENT -> position 1 Caption; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.GetMenuItems`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetMenuItems(caption: String, extended: Boolean)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems(caption: String, extended: Boolean)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems(caption: String, extended: Boolean)`
- `CALL -> InjectionApiUO.StringArray`
- `RESULT -> StringArray(bridge.GetMenuItems(Text(0), true))`
- `BRANCH LOGIC -> return StringArray(bridge.GetMenuItems(Text(0), true));`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-gumpautocheckbox"></a>
### `UO.GumpAutoCheckBox`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GumpAutoCheckBox(CheckBoxID: Variant, Value: Variant) -> Variant
```

**Описание**

UO.GumpAutoCheckBox — function, зареєстрований поточним runtime InjectionScript. Параметри: CheckBoxID: Variant, Value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GumpAutoCheckBox"]; ARGUMENT -&gt; position 1 CheckBoxID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `CheckBoxID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 CheckBoxID; read by Arg |
| `Value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 Value; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.GumpAutoCheckBox(self, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GumpAutoCheckBox"]`
- `ARGUMENT -> position 1 CheckBoxID; read by Arg`
- `ARGUMENT -> position 2 Value; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.SetGumpValue`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SetGumpValue(gumpId: Int32, identifier: String, key: Int32, state: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue(gumpId: Int32, identifier: String, key: Int32, state: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue(gumpId: Int32, identifier: String, key: Int32, state: String)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.SetGumpValue(-1, "checkbox", Arg(0), Text(1)); return InjectionValue.Unit;`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-gumpautoradiobutton"></a>
### `UO.GumpAutoRadiobutton`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GumpAutoRadiobutton(RadiobuttonID: Variant, Value: Variant) -> Variant
```

**Описание**

UO.GumpAutoRadiobutton — function, зареєстрований поточним runtime InjectionScript. Параметри: RadiobuttonID: Variant, Value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GumpAutoRadiobutton"]; ARGUMENT -&gt; position 1 RadiobuttonID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `RadiobuttonID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 RadiobuttonID; read by Arg |
| `Value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 Value; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.GumpAutoRadiobutton(self, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GumpAutoRadiobutton"]`
- `ARGUMENT -> position 1 RadiobuttonID; read by Arg`
- `ARGUMENT -> position 2 Value; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.SetGumpValue`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SetGumpValue(gumpId: Int32, identifier: String, key: Int32, state: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue(gumpId: Int32, identifier: String, key: Int32, state: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue(gumpId: Int32, identifier: String, key: Int32, state: String)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.SetGumpValue(-1, "radio", Arg(0), Text(1)); return InjectionValue.Unit;`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-gumpexists"></a>
### `UO.GumpExists`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GumpExists(firstId: Variant, secondId: Variant) -> Integer
UO.GumpExists(id: Variant) -> Integer
```

**Описание**

UO.GumpExists — function, зареєстрований поточним runtime InjectionScript. Параметри: firstId: Variant, secondId: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.GumpExists; ARGUMENT CONTRACT -&gt; position 1 firstId; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 secondId; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `firstId` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant |
| `secondId` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 2 secondId; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR serial = UO.GumpExists(self, self)
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GumpExists`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GumpExists(id: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GumpExists(firstId: Int32, secondId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GumpExists(firstId: Int32, secondId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GumpExists(firstId: Int32, secondId: Int32)`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`
- `ARGUMENT CONTRACT -> position 1 firstId; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 secondId; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GumpExists(firstId: InjectionValue, secondId: InjectionValue)`

</details>

---

<a id="api-uo-gumpobject"></a>
### `UO.GumpObject`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GumpObject(gumpId: Variant)
```

**Описание**

UO.GumpObject — command, зареєстрований поточним runtime InjectionScript. Параметри: gumpId: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["GumpObject"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `gumpId` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 gumpId: consumed by the GumpObject branch |

**Пример Yoko Script**

```vb
UO.GumpObject(self)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["GumpObject"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 gumpId: consumed by the GumpObject branch`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-infogump"></a>
### `UO.InfoGump`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.InfoGump()
UO.InfoGump(gumpId: Variant)
```

**Описание**

UO.InfoGump — command, зареєстрований поточним runtime InjectionScript. Параметри: gumpId: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["InfoGump"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `gumpId` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 gumpId: consumed by the InfoGump branch |

**Пример Yoko Script**

```vb
UO.InfoGump(self)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["InfoGump"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `ARGUMENT -> position 1 gumpId: consumed by the InfoGump branch`

</details>

---

<a id="api-uo-infogumps"></a>
### `UO.InfoGumps`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.InfoGumps()
UO.InfoGumps(gumpId: Variant)
```

**Описание**

UO.InfoGumps — command, зареєстрований поточним runtime InjectionScript. Параметри: gumpId: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["InfoGumps"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `gumpId` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 gumpId: consumed by the InfoGumps branch |

**Пример Yoko Script**

```vb
UO.InfoGumps(self)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["InfoGumps"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `ARGUMENT -> position 1 gumpId: consumed by the InfoGumps branch`

</details>

---

<a id="api-uo-isgump"></a>
### `UO.IsGump`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IsGump() -> Variant
```

**Описание**

UO.IsGump — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["IsGump"]; BRIDGE CONTRACT -&gt; IApiBridge.GetGumpCount.


**Пример Yoko Script**

```vb
VAR success = UO.IsGump()
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["IsGump"]`
- `BRIDGE CONTRACT -> IApiBridge.GetGumpCount`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetGumpCount()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount()`
- `RESULT -> new InjectionValue(bridge.GetGumpCount() > 0 ? 1 : 0)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetGumpCount() > 0 ? 1 : 0);`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-isgumpcanbeclosed"></a>
### `UO.IsGumpCanBeClosed`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IsGumpCanBeClosed(GumpIndex: Variant) -> Variant
```

**Описание**

UO.IsGumpCanBeClosed — function, зареєстрований поточним runtime InjectionScript. Параметри: GumpIndex: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["IsGumpCanBeClosed"]; ARGUMENT -&gt; position 1 GumpIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `GumpIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 GumpIndex; read by Arg |

**Пример Yoko Script**

```vb
VAR success = UO.IsGumpCanBeClosed(1)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["IsGumpCanBeClosed"]`
- `ARGUMENT -> position 1 GumpIndex; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.IsGumpCanBeClosed`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.IsGumpCanBeClosed(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsGumpCanBeClosed(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsGumpCanBeClosed(index: Int32)`
- `RESULT -> new InjectionValue(bridge.IsGumpCanBeClosed(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.IsGumpCanBeClosed(Arg(0)));`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-lastgump"></a>
### `UO.LastGump`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.LastGump(identifier: String) -> Variant
UO.LastGump(identifier: String, key: Integer) -> Variant
```

**Описание**

UO.LastGump — function, зареєстрований поточним runtime InjectionScript. Параметри: identifier: String, key: Integer. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.LastGump; ARGUMENT CONTRACT -&gt; position 1 identifier; consumed by the registered native delegate in its declared positional order as String; ARGUMENT CONTRACT -&gt; position 2 key; consumed by the registered native delegate in its declared positional order as Integer.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `identifier` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 identifier; consumed by the registered native delegate in its declared positional order as String |
| `key` | `Integer` | нет | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 2 key; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = UO.LastGump('value', 1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.LastGump`
- `ARGUMENT CONTRACT -> position 1 identifier; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.LastGump(identifier: String)`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `ARGUMENT CONTRACT -> position 2 key; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.LastGump(identifier: String, key: Int32)`

</details>

---

<a id="api-uo-menuhookpresent"></a>
### `UO.MenuHookPresent`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.MenuHookPresent() -> Variant
```

**Описание**

UO.MenuHookPresent — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["MenuHookPresent"]; BRIDGE CONTRACT -&gt; IApiBridge.MenuHookPresent.


**Пример Yoko Script**

```vb
VAR value = UO.MenuHookPresent()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["MenuHookPresent"]`
- `BRIDGE CONTRACT -> IApiBridge.MenuHookPresent`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.MenuHookPresent()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuHookPresent()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuHookPresent()`
- `RESULT -> new InjectionValue(bridge.MenuHookPresent())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.MenuHookPresent());`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-menupresent"></a>
### `UO.MenuPresent`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.MenuPresent() -> Variant
```

**Описание**

UO.MenuPresent — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["MenuPresent"]; BRIDGE CONTRACT -&gt; IApiBridge.MenuPresent.


**Пример Yoko Script**

```vb
VAR value = UO.MenuPresent()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["MenuPresent"]`
- `BRIDGE CONTRACT -> IApiBridge.MenuPresent`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.MenuPresent()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuPresent()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuPresent()`
- `RESULT -> new InjectionValue(bridge.MenuPresent())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.MenuPresent());`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-numgumpbutton"></a>
### `UO.NumGumpButton`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.NumGumpButton(GumpIndex: Variant, Value: Variant) -> Variant
```

**Описание**

UO.NumGumpButton — function, зареєстрований поточним runtime InjectionScript. Параметри: GumpIndex: Variant, Value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["NumGumpButton"]; ARGUMENT -&gt; position 1 GumpIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `GumpIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 GumpIndex; read by Arg |
| `Value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 Value; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.NumGumpButton(1, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["NumGumpButton"]`
- `ARGUMENT -> position 1 GumpIndex; read by Arg`
- `ARGUMENT -> position 2 Value; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.SelectGump`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SelectGump(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.SendGumpSelect`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SendGumpSelect(triggerId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect(triggerId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect(triggerId: Int32)`
- `RESULT -> InjectionValue.True`
- `BRANCH LOGIC -> bridge.SelectGump(Arg(0)); bridge.SendGumpSelect(Arg(1)); return InjectionValue.True;`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-numgumpcheckbox"></a>
### `UO.NumGumpCheckBox`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.NumGumpCheckBox(GumpIndex: Variant, CBID: Variant, Value: Variant) -> Variant
```

**Описание**

UO.NumGumpCheckBox — function, зареєстрований поточним runtime InjectionScript. Параметри: GumpIndex: Variant, CBID: Variant, Value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["NumGumpCheckBox"]; ARGUMENT -&gt; position 1 GumpIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `GumpIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 GumpIndex; read by Arg |
| `CBID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 2 CBID; read by Arg |
| `Value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 3 Value; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.NumGumpCheckBox(1, self, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["NumGumpCheckBox"]`
- `ARGUMENT -> position 1 GumpIndex; read by Arg`
- `ARGUMENT -> position 2 CBID; read by Arg`
- `ARGUMENT -> position 3 Value; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.SelectGump`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SelectGump(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.SetGumpValue`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SetGumpValue(gumpId: Int32, identifier: String, key: Int32, state: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue(gumpId: Int32, identifier: String, key: Int32, state: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue(gumpId: Int32, identifier: String, key: Int32, state: String)`
- `RESULT -> InjectionValue.True`
- `BRANCH LOGIC -> bridge.SelectGump(Arg(0)); bridge.SetGumpValue(Arg(0), "checkbox", Arg(1), Text(2)); return InjectionValue.True;`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-numgumpradiobutton"></a>
### `UO.NumGumpRadiobutton`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.NumGumpRadiobutton(GumpIndex: Variant, RadiobuttonID: Variant, Value: Variant) -> Variant
```

**Описание**

UO.NumGumpRadiobutton — function, зареєстрований поточним runtime InjectionScript. Параметри: GumpIndex: Variant, RadiobuttonID: Variant, Value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["NumGumpRadiobutton"]; ARGUMENT -&gt; position 1 GumpIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `GumpIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 GumpIndex; read by Arg |
| `RadiobuttonID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 2 RadiobuttonID; read by Arg |
| `Value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 3 Value; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.NumGumpRadiobutton(1, self, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["NumGumpRadiobutton"]`
- `ARGUMENT -> position 1 GumpIndex; read by Arg`
- `ARGUMENT -> position 2 RadiobuttonID; read by Arg`
- `ARGUMENT -> position 3 Value; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.SelectGump`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SelectGump(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.SetGumpValue`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SetGumpValue(gumpId: Int32, identifier: String, key: Int32, state: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue(gumpId: Int32, identifier: String, key: Int32, state: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue(gumpId: Int32, identifier: String, key: Int32, state: String)`
- `RESULT -> InjectionValue.True`
- `BRANCH LOGIC -> bridge.SelectGump(Arg(0)); bridge.SetGumpValue(Arg(0), "radio", Arg(1), Text(2)); return InjectionValue.True;`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-reqvirtuesgump"></a>
### `UO.ReqVirtuesGump`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ReqVirtuesGump() -> Variant
```

**Описание**

UO.ReqVirtuesGump — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ReqVirtuesGump"]; BRIDGE CONTRACT -&gt; IApiBridge.RequestVirtuesGump.


**Пример Yoko Script**

```vb
VAR value = UO.ReqVirtuesGump()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ReqVirtuesGump"]`
- `BRIDGE CONTRACT -> IApiBridge.RequestVirtuesGump`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.RequestVirtuesGump()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestVirtuesGump()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestVirtuesGump()`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.RequestVirtuesGump(); return InjectionValue.Unit;`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-selectgump"></a>
### `UO.SelectGump`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SelectGump(id: Variant)
```

**Описание**

UO.SelectGump — command, зареєстрований поточним runtime InjectionScript. Параметри: id: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.SelectGump; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.SelectGump(id: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR serial = UO.SelectGump(self)
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.SelectGump`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.SelectGump(id: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SelectGump(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump(id: Int32)`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-sendgumpselect"></a>
### `UO.SendGumpSelect`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SendGumpSelect(triggerId: Integer)
UO.SendGumpSelect(triggerId: String)
```

**Описание**

UO.SendGumpSelect — command, зареєстрований поточним runtime InjectionScript. Параметри: triggerId: Integer. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.SendGumpSelect; ARGUMENT CONTRACT -&gt; position 1 triggerId; consumed by the registered native delegate in its declared positional order as Integer; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.SendGumpSelect(triggerId: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `triggerId` | `Integer` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 triggerId; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
UO.SendGumpSelect(self)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`
- `ARGUMENT CONTRACT -> position 1 triggerId; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.SendGumpSelect(triggerId: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.SendGumpSelect(triggerId: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SendGumpSelect(triggerId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect(triggerId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect(triggerId: Int32)`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `ARGUMENT CONTRACT -> position 1 triggerId; consumed by the registered native delegate in its declared positional order as String`

</details>

---

<a id="api-uo-setgump"></a>
### `UO.SetGump`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetGump(gumpId: Variant, identifier: Variant, key: Variant, stateValue: Variant)
UO.SetGump(identifier: Variant, key: Variant, stateValue: Variant)
```

**Описание**

UO.SetGump — command, зареєстрований поточним runtime InjectionScript. Параметри: gumpId: Variant, identifier: Variant, key: Variant, stateValue: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.SetGump; ARGUMENT CONTRACT -&gt; position 1 gumpId; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 identifier; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `gumpId` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 identifier; consumed by the registered native delegate in its declared positional order as Variant |
| `identifier` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 2 key; consumed by the registered native delegate in its declared positional order as Variant |
| `key` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 3 stateValue; consumed by the registered native delegate in its declared positional order as Variant |
| `stateValue` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 4 stateValue; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
UO.SetGump(self, 1, 1, all)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.SetGump`
- `ARGUMENT CONTRACT -> position 1 identifier; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 key; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 3 stateValue; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.SetGump(identifier: InjectionValue, key: InjectionValue, stateValue: InjectionValue)`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`
- `ARGUMENT CONTRACT -> position 1 gumpId; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 identifier; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 3 key; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 4 stateValue; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.SetGump(gumpId: InjectionValue, identifier: InjectionValue, key: InjectionValue, stateValue: InjectionValue)`

</details>

---

<a id="api-uo-waitgump"></a>
### `UO.WaitGump`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Unit | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.WaitGump(triggerId: Integer)
UO.WaitGump(triggerId: String)
UO.WaitGump(triggerId: Variant) -> Variant
```

**Описание**

UO.WaitGump — function, зареєстрований поточним runtime InjectionScript. Параметри: triggerId: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["WaitGump"]; ARGUMENT -&gt; position 1 Value; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `triggerId` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 triggerId; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
UO.WaitGump(self)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.WaitGump`
- `ARGUMENT CONTRACT -> position 1 triggerId; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitGump(triggerId: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitGump(triggerId: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.WaitGump(triggerId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitGump(triggerId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitGump(triggerId: Int32)`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `ARGUMENT CONTRACT -> position 1 triggerId; consumed by the registered native delegate in its declared positional order as String`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["WaitGump"]`
- `ARGUMENT -> position 1 Value; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.WaitGump`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.WaitGump(Arg(0)); return InjectionValue.Unit;`

</details>

---

<a id="api-uo-waitgumpcheck"></a>
### `UO.WaitGumpCheck`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.WaitGumpCheck(index: Variant, state: Variant)
UO.WaitGumpCheck(index: Variant, state: Variant, index2: Variant, state2: Variant)
UO.WaitGumpCheck(index: Variant, state: Variant, index2: Variant, state2: Variant, index3: Variant, state3: Variant)
```

**Описание**

UO.WaitGumpCheck — command, зареєстрований поточним runtime InjectionScript. Параметри: index: Variant, state: Variant, index2: Variant, state2: Variant, index3: Variant, state3: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["WaitGumpCheck"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `index` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 index: consumed by the WaitGumpCheck branch |
| `state` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 state: consumed by the WaitGumpCheck branch |
| `index2` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 3 index2: consumed by the WaitGumpCheck branch |
| `state2` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 4 state2: consumed by the WaitGumpCheck branch |
| `index3` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 5 index3: consumed by the WaitGumpCheck branch |
| `state3` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 6 state3: consumed by the WaitGumpCheck branch |

**Пример Yoko Script**

```vb
UO.WaitGumpCheck(1, all, 1, all, 1, all)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["WaitGumpCheck"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 index: consumed by the WaitGumpCheck branch`
- `ARGUMENT -> position 2 state: consumed by the WaitGumpCheck branch`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `ARGUMENT -> position 3 index2: consumed by the WaitGumpCheck branch`
- `ARGUMENT -> position 4 state2: consumed by the WaitGumpCheck branch`
- `ARGUMENT -> position 5 index3: consumed by the WaitGumpCheck branch`
- `ARGUMENT -> position 6 state3: consumed by the WaitGumpCheck branch`

</details>

---

<a id="api-uo-waitgumpentry"></a>
### `UO.WaitGumpEntry`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.WaitGumpEntry(index: Variant, text: Variant)
UO.WaitGumpEntry(index: Variant, text: Variant, index2: Variant, text2: Variant)
UO.WaitGumpEntry(index: Variant, text: Variant, index2: Variant, text2: Variant, index3: Variant, text3: Variant)
```

**Описание**

UO.WaitGumpEntry — command, зареєстрований поточним runtime InjectionScript. Параметри: index: Variant, text: Variant, index2: Variant, text2: Variant, index3: Variant, text3: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["WaitGumpEntry"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `index` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 index: consumed by the WaitGumpEntry branch |
| `text` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 text: consumed by the WaitGumpEntry branch |
| `index2` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 3 index2: consumed by the WaitGumpEntry branch |
| `text2` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 4 text2: consumed by the WaitGumpEntry branch |
| `index3` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 5 index3: consumed by the WaitGumpEntry branch |
| `text3` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 6 text3: consumed by the WaitGumpEntry branch |

**Пример Yoko Script**

```vb
UO.WaitGumpEntry(1, 'Completed', 1, 'Completed', 1, 'Completed')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["WaitGumpEntry"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 index: consumed by the WaitGumpEntry branch`
- `ARGUMENT -> position 2 text: consumed by the WaitGumpEntry branch`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `ARGUMENT -> position 3 index2: consumed by the WaitGumpEntry branch`
- `ARGUMENT -> position 4 text2: consumed by the WaitGumpEntry branch`
- `ARGUMENT -> position 5 index3: consumed by the WaitGumpEntry branch`
- `ARGUMENT -> position 6 text3: consumed by the WaitGumpEntry branch`

</details>

---

<a id="api-uo-waitingformenu"></a>
### `UO.WaitingForMenu`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.WaitingForMenu(delay: Variant)
UO.WaitingForMenu(delay: Variant, ignoreCount: Variant)
UO.WaitingForMenu(delay: Variant, ignoreCount: Variant, block: Variant)
UO.WaitingForMenu(delay: Variant, ignoreCount: Variant, block: Variant, name: Variant)
UO.WaitingForMenu(delayValue: Variant, ignoreCount: Variant, block: Variant, name: Variant, skillOrSerial: Variant)
```

**Описание**

UO.WaitingForMenu — command, зареєстрований поточним runtime InjectionScript. Параметри: delayValue: Variant, ignoreCount: Variant, block: Variant, name: Variant, skillOrSerial: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.WaitingForMenu; ARGUMENT CONTRACT -&gt; position 1 delayValue; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 ignoreCount; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `delayValue` | `Variant` | да | — | non-negative milliseconds; 3000 = 3 seconds | ARGUMENT CONTRACT -&gt; position 1 delay; consumed by the registered native delegate in its declared positional order as Variant |
| `ignoreCount` | `Variant` | нет | — | non-negative integer; 0 has command-specific meaning documented in its description | ARGUMENT CONTRACT -&gt; position 2 ignoreCount; consumed by the registered native delegate in its declared positional order as Variant |
| `block` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 3 block; consumed by the registered native delegate in its declared positional order as Variant |
| `name` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 4 name; consumed by the registered native delegate in its declared positional order as Variant |
| `skillOrSerial` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 5 skillOrSerial; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
UO.WaitingForMenu(3000, 1, 1, 'savedObject', self)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`
- `ARGUMENT CONTRACT -> position 1 delay; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitingForMenu(delay: InjectionValue)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT CONTRACT -> position 2 ignoreCount; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitingForMenu(delay: InjectionValue, ignoreCount: InjectionValue)`
- `ARGUMENT CONTRACT -> position 3 block; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitingForMenu(delay: InjectionValue, ignoreCount: InjectionValue, block: InjectionValue)`
- `ARGUMENT CONTRACT -> position 4 name; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitingForMenu(delay: InjectionValue, ignoreCount: InjectionValue, block: InjectionValue, name: InjectionValue)`
- `ARGUMENT CONTRACT -> position 1 delayValue; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 5 skillOrSerial; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitingForMenu(delayValue: InjectionValue, ignoreCount: InjectionValue, block: InjectionValue, name: InjectionValue, skillOrSerial: InjectionValue)`

</details>

---

<a id="api-uo-waitingmenu"></a>
### `UO.WaitingMenu`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.WaitingMenu() -> Integer
```

**Описание**

UO.WaitingMenu — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.WaitingMenu; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.WaitingMenu(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.WaitingMenu().


**Пример Yoko Script**

```vb
VAR value = UO.WaitingMenu()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.WaitingMenu`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitingMenu()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.WaitingMenu()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitingMenu()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitingMenu()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-waitmenu"></a>
### `UO.WaitMenu`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Unit | Variant`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.WaitMenu(MenuCaption: Variant, ElementCaption: Variant) -> Variant
UO.WaitMenu(prompt1: String, choice1: String, prompt2: String, choice2: String)
UO.WaitMenu(prompt1: String, choice1: String, prompt2: String, choice2: String, prompt3: String, choice3: String)
UO.WaitMenu(prompt: String, choice: String)
```

**Описание**

UO.WaitMenu — command, зареєстрований поточним runtime InjectionScript. Параметри: prompt1: String, choice1: String, prompt2: String, choice2: String, prompt3: String, choice3: String. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.WaitMenu; ARGUMENT CONTRACT -&gt; position 1 prompt1; consumed by the registered native delegate in its declared positional order as String; ARGUMENT CONTRACT -&gt; position 2 choice1; consumed by the registered native delegate in its declared positional order as String.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `prompt1` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 prompt; consumed by the registered native delegate in its declared positional order as String |
| `choice1` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 2 choice; consumed by the registered native delegate in its declared positional order as String |
| `prompt2` | `String` | нет | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 3 prompt2; consumed by the registered native delegate in its declared positional order as String |
| `choice2` | `String` | нет | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 4 choice2; consumed by the registered native delegate in its declared positional order as String |
| `prompt3` | `String` | нет | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 5 prompt3; consumed by the registered native delegate in its declared positional order as String |
| `choice3` | `String` | нет | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 6 choice3; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
UO.WaitMenu('value', 'value', 'value', 'value', 'value', 'value')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.WaitMenu`
- `ARGUMENT CONTRACT -> position 1 prompt; consumed by the registered native delegate in its declared positional order as String`
- `ARGUMENT CONTRACT -> position 2 choice; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitMenu(prompt: String, choice: String)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.WaitMenu(parameters: String[])`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitMenu(parameters: String[])`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitMenu(parameters: String[])`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["WaitMenu"]`
- `ARGUMENT -> position 1 MenuCaption; read from the complete arguments collection by the selected helper`
- `ARGUMENT -> position 2 ElementCaption; read from the complete arguments collection by the selected helper`
- `BRIDGE CONTRACT -> IApiBridge.WaitMenu`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.WaitMenu(arguments.Select(value => value.ToString()).ToArray()); return InjectionValue.Unit;`
- `ARGUMENT CONTRACT -> position 1 prompt1; consumed by the registered native delegate in its declared positional order as String`
- `ARGUMENT CONTRACT -> position 2 choice1; consumed by the registered native delegate in its declared positional order as String`
- `ARGUMENT CONTRACT -> position 3 prompt2; consumed by the registered native delegate in its declared positional order as String`
- `ARGUMENT CONTRACT -> position 4 choice2; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitMenu(prompt1: String, choice1: String, prompt2: String, choice2: String)`
- `ARGUMENT CONTRACT -> position 5 prompt3; consumed by the registered native delegate in its declared positional order as String`
- `ARGUMENT CONTRACT -> position 6 choice3; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitMenu(prompt1: String, choice1: String, prompt2: String, choice2: String, prompt3: String, choice3: String)`

</details>

---

