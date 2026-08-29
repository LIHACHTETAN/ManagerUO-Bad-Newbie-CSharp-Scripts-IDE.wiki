# Runtime API — Предметы

**Категория Runtime:** Предмети · **Элементов:** 23

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Флаги состояния](Runtime-API-28-State-Flags) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Прицел и цели →](Runtime-API-30-Targeting)

## Команды раздела

- [`GetFoundItems`](#api-getfounditems) — `Function`
- [`GetSerial`](#api-getserial) — `Function`
- [`GetType`](#api-gettype) — `Function`
- [`GetWordCount`](#api-getwordcount) — `Function`
- [`UO.AddType`](#api-uo-addtype) — `Command`
- [`UO.Count`](#api-uo-count) — `Function`
- [`UO.CountEx`](#api-uo-countex) — `Function`
- [`UO.CountGround`](#api-uo-countground) — `Function`
- [`UO.DeleteObject`](#api-uo-deleteobject) — `Command`
- [`UO.DragItem`](#api-uo-dragitem) — `Function`
- [`UO.EUO2Type`](#api-uo-euo2type) — `Function`
- [`UO.GetFoundItems`](#api-uo-getfounditems) — `Function`
- [`UO.GetSerial`](#api-uo-getserial) — `Function`
- [`UO.GetType`](#api-uo-gettype) — `Function`
- [`UO.GetWordCount`](#api-uo-getwordcount) — `Function`
- [`UO.IsObjectExists`](#api-uo-isobjectexists) — `Function`
- [`UO.LastObject`](#api-uo-lastobject) — `Function`
- [`UO.LineCount`](#api-uo-linecount) — `Function`
- [`UO.LineMsgType`](#api-uo-linemsgtype) — `Function`
- [`UO.LineType`](#api-uo-linetype) — `Function`
- [`UO.MakeFakeItem`](#api-uo-makefakeitem) — `Command`
- [`UO.ReceiveObjectName`](#api-uo-receiveobjectname) — `Command`
- [`UO.SetBadObject`](#api-uo-setbadobject) — `Function`

<a id="api-getfounditems"></a>
### `GetFoundItems`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetFoundItems() -> Variant
```

**Описание**

GetFoundItems — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetFoundItems"]; BRIDGE CONTRACT -&gt; IApiBridge.GetFoundItems.


**Пример Yoko Script**

```vb
VAR value = UO.GetFoundItems()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetFoundItems"]`
- `BRIDGE CONTRACT -> IApiBridge.GetFoundItems`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetFoundItems()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems()`
- `RESULT -> new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray());`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-getserial"></a>
### `GetSerial`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetSerial(id: String) -> String
```

**Описание**

GetSerial — function, зареєстрований поточним runtime InjectionScript. Параметри: id: String. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetSerial(id: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `String` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.GetSerial(self)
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
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetSerial(id: String)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-gettype"></a>
### `GetType`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetType(ObjID: Variant) -> Variant
```

**Описание**

GetType — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetType"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetType(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetType"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetGraphics`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetGraphics(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics(id: Int32)`
- `RESULT -> new InjectionValue(bridge.GetGraphics(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetGraphics(Arg(0)));`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getwordcount"></a>
### `GetWordCount`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetWordCount(value: String) -> Integer
GetWordCount(value: String, delimiter: String) -> Integer
```

**Описание**

GetWordCount — function, зареєстрований поточним runtime InjectionScript. Параметри: value: String, delimiter: String. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi.GetWordCount; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as String; ARGUMENT CONTRACT -&gt; position 2 delimiter; consumed by the registered native delegate in its declared positional order as String.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as String |
| `delimiter` | `String` | нет | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 2 delimiter; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.GetWordCount('value', 'value')
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.GetWordCount`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.GetWordCount(value: String)`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`
- `ARGUMENT CONTRACT -> position 2 delimiter; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.GetWordCount(value: String, delimiter: String)`

</details>

---

<a id="api-uo-addtype"></a>
### `UO.AddType`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.AddType(name: Variant)
UO.AddType(name: Variant, type: Variant)
```

**Описание**

UO.AddType — command, зареєстрований поточним runtime InjectionScript. Параметри: name: Variant, type: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["AddType"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `name` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 name: consumed by the AddType branch |
| `type` | `Variant` | нет | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 2 type: consumed by the AddType branch |

**Пример Yoko Script**

```vb
UO.AddType('savedObject', 0x0F43)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["AddType"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 name: consumed by the AddType branch`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`
- `ARGUMENT -> position 2 type: consumed by the AddType branch`

</details>

---

<a id="api-uo-count"></a>
### `UO.Count`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Count(type: Variant) -> Integer
UO.Count(type: Variant, color: Variant) -> Integer
UO.Count(type: Variant, color: Variant, container: Variant) -> Integer
```

**Описание**

UO.Count — function, зареєстрований поточним runtime InjectionScript. Параметри: type: Variant, color: Variant, container: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Count; ARGUMENT CONTRACT -&gt; position 1 type; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 color; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `type` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT CONTRACT -&gt; position 1 type; consumed by the registered native delegate in its declared positional order as Variant |
| `color` | `Variant` | нет | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT CONTRACT -&gt; position 2 color; consumed by the registered native delegate in its declared positional order as Variant |
| `container` | `Variant` | нет | — | backpack \| ground \| self \| saved object name \| hexadecimal or decimal serial \| -1 | ARGUMENT CONTRACT -&gt; position 3 container; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.Count(0x0F43, -1, backpack)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Count`
- `ARGUMENT CONTRACT -> position 1 type; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Count(type: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Count(type: Int32, color: Int32, containerId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Count(type: Int32, color: Int32, containerId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Count(type: Int32, color: Int32, containerId: Int32)`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`
- `ARGUMENT CONTRACT -> position 2 color; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Count(type: InjectionValue, color: InjectionValue)`
- `ARGUMENT CONTRACT -> position 3 container; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Count(type: InjectionValue, color: InjectionValue, container: InjectionValue)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Count(type: Int32, color: Int32, container: Int32)`

</details>

---

<a id="api-uo-countex"></a>
### `UO.CountEx`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.CountEx(ObjType: Variant, Color: Variant, Container: Variant) -> Variant
```

**Описание**

UO.CountEx — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjType: Variant, Color: Variant, Container: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["CountEx"]; ARGUMENT -&gt; position 1 ObjType; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjType` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 1 ObjType; read by Arg |
| `Color` | `Variant` | да | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT -&gt; position 2 Color; read by Arg |
| `Container` | `Variant` | да | — | backpack \| ground \| self \| saved object name \| hexadecimal or decimal serial \| -1 | ARGUMENT -&gt; position 3 Container; read by StealthContainer |

**Пример Yoko Script**

```vb
VAR value = UO.CountEx(0x0F43, -1, backpack)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["CountEx"]`
- `ARGUMENT -> position 1 ObjType; read by Arg`
- `ARGUMENT -> position 2 Color; read by Arg`
- `ARGUMENT -> position 3 Container; read by StealthContainer`
- `BRIDGE CONTRACT -> IApiBridge.FindFullQuantity`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.FindFullQuantity()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindFullQuantity()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindFullQuantity()`
- `BRIDGE CONTRACT -> IApiBridge.FindType`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.FindType(type: Int32, color: Int32, containerId: Int32, range: Int32, recursive: Boolean)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType(type: Int32, color: Int32, containerId: Int32, range: Int32, recursive: Boolean)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType(type: Int32, color: Int32, containerId: Int32, range: Int32, recursive: Boolean)`
- `RESULT -> new InjectionValue(bridge.FindFullQuantity())`
- `BRANCH LOGIC -> bridge.FindType(Arg(0), Arg(1), StealthContainer(2), -1, false); return new InjectionValue(bridge.FindFullQuantity());`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-countground"></a>
### `UO.CountGround`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.CountGround(type: Variant) -> Integer
UO.CountGround(type: Variant, color: Variant) -> Integer
```

**Описание**

UO.CountGround — function, зареєстрований поточним runtime InjectionScript. Параметри: type: Variant, color: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.CountGround; ARGUMENT CONTRACT -&gt; position 1 type; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 color; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `type` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT CONTRACT -&gt; position 1 type; consumed by the registered native delegate in its declared positional order as Variant |
| `color` | `Variant` | нет | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT CONTRACT -&gt; position 2 color; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.CountGround(0x0F43, -1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.CountGround`
- `ARGUMENT CONTRACT -> position 1 type; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.CountGround(type: InjectionValue)`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`
- `ARGUMENT CONTRACT -> position 2 color; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.CountGround(type: InjectionValue, color: InjectionValue)`

</details>

---

<a id="api-uo-deleteobject"></a>
### `UO.DeleteObject`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.DeleteObject(name: String)
```

**Описание**

UO.DeleteObject — command, зареєстрований поточним runtime InjectionScript. Параметри: name: String. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.DeleteObject; ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.DeleteObject(name: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `name` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
UO.DeleteObject('savedObject')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.DeleteObject`
- `ARGUMENT CONTRACT -> position 1 name; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.DeleteObject(name: String)`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-dragitem"></a>
### `UO.DragItem`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.DragItem(ObjID: Variant, Count: Variant) -> Variant
```

**Описание**

UO.DragItem — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant, Count: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["DragItem"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |
| `Count` | `Variant` | да | — | non-negative integer; 0 has command-specific meaning documented in its description | ARGUMENT -&gt; position 2 Count; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.DragItem(self, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["DragItem"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `ARGUMENT -> position 2 Count; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.DragItem`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.DragItem(id: Int32, amount: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DragItem(id: Int32, amount: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DragItem(id: Int32, amount: Int32)`
- `RESULT -> new InjectionValue(bridge.DragItem(Arg(0), Arg(1)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.DragItem(Arg(0), Arg(1)));`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-euo2type"></a>
### `UO.EUO2Type`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.EUO2Type(EUO: Variant) -> Variant
```

**Описание**

UO.EUO2Type — function, зареєстрований поточним runtime InjectionScript. Параметри: EUO: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["EUO2Type"]; ARGUMENT -&gt; position 1 EUO; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `EUO` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 EUO; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.EUO2Type(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["EUO2Type"]`
- `ARGUMENT -> position 1 EUO; read by Text`
- `CALL -> InjectionApiUO.DecodeEasyUoId`
- `RESULT -> new InjectionValue(DecodeEasyUoId(Text(0)))`
- `BRANCH LOGIC -> return new InjectionValue(DecodeEasyUoId(Text(0)));`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getfounditems"></a>
### `UO.GetFoundItems`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetFoundItems() -> Variant
```

**Описание**

GetFoundItems — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetFoundItems"]; BRIDGE CONTRACT -&gt; IApiBridge.GetFoundItems.


**Пример Yoko Script**

```vb
VAR value = UO.GetFoundItems()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetFoundItems"]`
- `BRIDGE CONTRACT -> IApiBridge.GetFoundItems`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetFoundItems()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems()`
- `RESULT -> new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray());`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-getserial"></a>
### `UO.GetSerial`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetSerial(id: String) -> String
```

**Описание**

GetSerial — function, зареєстрований поточним runtime InjectionScript. Параметри: id: String. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetSerial(id: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `String` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.GetSerial(self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetSerial`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetSerial(id: String)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-gettype"></a>
### `UO.GetType`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetType(ObjID: Variant) -> Variant
```

**Описание**

GetType — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetType"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetType(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetType"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetGraphics`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetGraphics(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics(id: Int32)`
- `RESULT -> new InjectionValue(bridge.GetGraphics(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetGraphics(Arg(0)));`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getwordcount"></a>
### `UO.GetWordCount`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetWordCount(value: String) -> Integer
UO.GetWordCount(value: String, delimiter: String) -> Integer
```

**Описание**

GetWordCount — function, зареєстрований поточним runtime InjectionScript. Параметри: value: String, delimiter: String. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi.GetWordCount; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as String; ARGUMENT CONTRACT -&gt; position 2 delimiter; consumed by the registered native delegate in its declared positional order as String.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as String |
| `delimiter` | `String` | нет | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 2 delimiter; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.GetWordCount('value', 'value')
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.GetWordCount`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.GetWordCount(value: String)`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`
- `ARGUMENT CONTRACT -> position 2 delimiter; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.GetWordCount(value: String, delimiter: String)`

</details>

---

<a id="api-uo-isobjectexists"></a>
### `UO.IsObjectExists`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IsObjectExists(ObjID: Variant) -> Variant
```

**Описание**

UO.IsObjectExists — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["IsObjectExists"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR success = UO.IsObjectExists(self)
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
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["IsObjectExists"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.Exists`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Exists(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists(id: Int32)`
- `RESULT -> new InjectionValue(bridge.Exists(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Exists(Arg(0)));`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-lastobject"></a>
### `UO.LastObject`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.LastObject() -> Variant
```

**Описание**

UO.LastObject — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["LastObject"]; BRIDGE CONTRACT -&gt; IApiBridge.GetLastObject.


**Пример Yoko Script**

```vb
VAR value = UO.LastObject()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["LastObject"]`
- `BRIDGE CONTRACT -> IApiBridge.GetLastObject`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetLastObject()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject()`
- `RESULT -> new InjectionValue(bridge.GetLastObject())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetLastObject());`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-linecount"></a>
### `UO.LineCount`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.LineCount() -> Variant
```

**Описание**

UO.LineCount — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["LineCount"]; BRIDGE CONTRACT -&gt; IApiBridge.JournalMatchCount.


**Пример Yoko Script**

```vb
VAR value = UO.LineCount()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["LineCount"]`
- `BRIDGE CONTRACT -> IApiBridge.JournalMatchCount`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.JournalMatchCount()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalMatchCount()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalMatchCount()`
- `RESULT -> new InjectionValue(bridge.JournalMatchCount())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.JournalMatchCount());`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-linemsgtype"></a>
### `UO.LineMsgType`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.LineMsgType() -> Variant
```

**Описание**

UO.LineMsgType — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["LineMsgType"]; BRIDGE CONTRACT -&gt; IApiBridge.JournalMessageType.


**Пример Yoko Script**

```vb
VAR value = UO.LineMsgType()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["LineMsgType"]`
- `BRIDGE CONTRACT -> IApiBridge.JournalMessageType`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.JournalMessageType(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalMessageType(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalMessageType(index: Int32)`
- `RESULT -> new InjectionValue(foundedTextIndex >= 0 ? bridge.JournalMessageType(foundedTextIndex) : 0)`
- `BRANCH LOGIC -> return new InjectionValue(foundedTextIndex >= 0 ? bridge.JournalMessageType(foundedTextIndex) : 0);`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-linetype"></a>
### `UO.LineType`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.LineType() -> Variant
```

**Описание**

UO.LineType — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["LineType"]; BRIDGE CONTRACT -&gt; IApiBridge.JournalTextType.


**Пример Yoko Script**

```vb
VAR value = UO.LineType()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["LineType"]`
- `BRIDGE CONTRACT -> IApiBridge.JournalTextType`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.JournalTextType(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalTextType(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalTextType(index: Int32)`
- `RESULT -> new InjectionValue(foundedTextIndex >= 0 ? bridge.JournalTextType(foundedTextIndex) : 0)`
- `BRANCH LOGIC -> return new InjectionValue(foundedTextIndex >= 0 ? bridge.JournalTextType(foundedTextIndex) : 0);`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-makefakeitem"></a>
### `UO.MakeFakeItem`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.MakeFakeItem(type: Variant)
UO.MakeFakeItem(type: Variant, serial: Variant)
UO.MakeFakeItem(type: Variant, serial: Variant, count: Variant)
UO.MakeFakeItem(type: Variant, serial: Variant, count: Variant, color: Variant)
UO.MakeFakeItem(type: Variant, serial: Variant, count: Variant, color: Variant, x: Variant)
UO.MakeFakeItem(type: Variant, serial: Variant, count: Variant, color: Variant, x: Variant, y: Variant)
```

**Описание**

UO.MakeFakeItem — command, зареєстрований поточним runtime InjectionScript. Параметри: type: Variant, serial: Variant, count: Variant, color: Variant, x: Variant, y: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["MakeFakeItem"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `type` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 1 type: consumed by the MakeFakeItem branch |
| `serial` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 2 serial: consumed by the MakeFakeItem branch |
| `count` | `Variant` | нет | — | non-negative integer; 0 has command-specific meaning documented in its description | ARGUMENT -&gt; position 3 count: consumed by the MakeFakeItem branch |
| `color` | `Variant` | нет | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT -&gt; position 4 color: consumed by the MakeFakeItem branch |
| `x` | `Variant` | нет | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 5 x: consumed by the MakeFakeItem branch |
| `y` | `Variant` | нет | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 6 y: consumed by the MakeFakeItem branch |

**Пример Yoko Script**

```vb
VAR serial = UO.MakeFakeItem(0x0F43, self, 1, -1, UO.GetX(self), UO.GetY(self))
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["MakeFakeItem"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 type: consumed by the MakeFakeItem branch`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`
- `ARGUMENT -> position 2 serial: consumed by the MakeFakeItem branch`
- `ARGUMENT -> position 3 count: consumed by the MakeFakeItem branch`
- `ARGUMENT -> position 4 color: consumed by the MakeFakeItem branch`
- `ARGUMENT -> position 5 x: consumed by the MakeFakeItem branch`
- `ARGUMENT -> position 6 y: consumed by the MakeFakeItem branch`

</details>

---

<a id="api-uo-receiveobjectname"></a>
### `UO.ReceiveObjectName`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ReceiveObjectName(id: Variant)
UO.ReceiveObjectName(id: Variant, timeout: Variant)
```

**Описание**

UO.ReceiveObjectName — command, зареєстрований поточним runtime InjectionScript. Параметри: id: Variant, timeout: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.ReceiveObjectName; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 timeout; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant |
| `timeout` | `Variant` | нет | — | non-negative milliseconds; 3000 = 3 seconds | ARGUMENT CONTRACT -&gt; position 2 timeout; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR serial = UO.ReceiveObjectName(self, 3000)
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.ReceiveObjectName`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.ReceiveObjectName(id: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ReceiveObjectName(id: Int32, delay: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReceiveObjectName(id: Int32, delay: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReceiveObjectName(id: Int32, delay: Int32)`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`
- `ARGUMENT CONTRACT -> position 2 timeout; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.ReceiveObjectName(id: InjectionValue, timeout: InjectionValue)`

</details>

---

<a id="api-uo-setbadobject"></a>
### `UO.SetBadObject`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetBadObject(ObjType: Variant, Color: Variant, Radius: Variant) -> Variant
```

**Описание**

UO.SetBadObject — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjType: Variant, Color: Variant, Radius: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["SetBadObject"]; ARGUMENT -&gt; position 1 ObjType; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjType` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 1 ObjType; read by Arg |
| `Color` | `Variant` | да | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT -&gt; position 2 Color; read by Arg |
| `Radius` | `Variant` | да | — | non-negative tile distance; 0 means exact position where supported | ARGUMENT -&gt; position 3 Radius; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.SetBadObject(0x0F43, -1, -1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["SetBadObject"]`
- `ARGUMENT -> position 1 ObjType; read by Arg`
- `ARGUMENT -> position 2 Color; read by Arg`
- `ARGUMENT -> position 3 Radius; read by Arg`
- `STATE -> InjectionApiState.BadObjects`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> state.BadObjects.Add(Arg(0) + "," + Arg(1) + "," + Arg(2)); return InjectionValue.Unit;`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

