# Runtime API — Перемещение предметов

**Категория Runtime:** Переміщення предметів · **Элементов:** 6

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Сопротивления](Runtime-API-21-Resistances) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Сообщения клиента →](Runtime-API-23-Client-Messages)

## Команды раздела

- [`UO.Drop`](#api-uo-drop) — `Function`
- [`UO.DropCheckCoord`](#api-uo-dropcheckcoord) — `Function`
- [`UO.DropDelay`](#api-uo-dropdelay) — `Function`
- [`UO.DropHere`](#api-uo-drophere) — `Function`
- [`UO.DropItem`](#api-uo-dropitem) — `Function`
- [`UO.Grab`](#api-uo-grab) — `Function`

<a id="api-uo-drop"></a>
### `UO.Drop`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Drop(object: Variant) -> Integer
UO.Drop(object: Variant, count: Variant) -> Integer
UO.Drop(object: Variant, count: Variant, destination: Variant) -> Integer
UO.Drop(ObjID: Variant, Count: Variant, X: Variant, Y: Variant, Z: Variant) -> Variant
```

**Описание**

UO.Drop — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant, Count: Variant, X: Variant, Y: Variant, Z: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["Drop"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 object: consumed by the Drop branch |
| `Count` | `Variant` | нет | — | non-negative integer; 0 has command-specific meaning documented in its description | ARGUMENT -&gt; position 2 count: consumed by the Drop branch |
| `X` | `Variant` | нет | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 3 destination: consumed by the Drop branch |
| `Y` | `Variant` | нет | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 4 Y; read by Arg |
| `Z` | `Variant` | нет | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 5 Z; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.Drop(self, 1, UO.GetX(self), UO.GetY(self), UO.GetZ(self))
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["Drop"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Boolean success/failure value`
- `ARGUMENT -> position 1 object: consumed by the Drop branch`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT -> position 2 count: consumed by the Drop branch`
- `ARGUMENT -> position 3 destination: consumed by the Drop branch`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Drop"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `ARGUMENT -> position 2 Count; read by Arg`
- `ARGUMENT -> position 3 X; read by Arg`
- `ARGUMENT -> position 4 Y; read by Arg`
- `ARGUMENT -> position 5 Z; read by Arg`
- `CALL -> InjectionApiUO.MoveItemChecked`
- `RESULT -> new InjectionValue(MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4)) ? 1 : 0)`
- `BRANCH LOGIC -> return new InjectionValue(MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4)) ? 1 : 0);`

</details>

---

<a id="api-uo-dropcheckcoord"></a>
### `UO.DropCheckCoord`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.DropCheckCoord() -> Variant
UO.DropCheckCoord(value: Variant) -> Variant
```

**Описание**

UO.DropCheckCoord — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["DropCheckCoord"]; ARGUMENT -&gt; position 1 value; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | ARGUMENT -&gt; position 1 arg1; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.DropCheckCoord(TRUE)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["DropCheckCoord"]`
- `ARGUMENT -> position 1 arg1; read by Arg`
- `STATE -> InjectionApiState.DropCheckCoord`
- `RESULT -> new InjectionValue(state.DropCheckCoord)`
- `BRANCH LOGIC -> if (arguments.Length > 0) state.DropCheckCoord = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.DropCheckCoord);`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT -> position 1 value; read by Arg`

</details>

---

<a id="api-uo-dropdelay"></a>
### `UO.DropDelay`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.DropDelay() -> Variant
UO.DropDelay(value: Variant) -> Variant
```

**Описание**

UO.DropDelay — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["DropDelay"]; ARGUMENT -&gt; position 1 value; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 arg1; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.DropDelay(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["DropDelay"]`
- `ARGUMENT -> position 1 arg1; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetDropDelay`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetDropDelay()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDropDelay()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDropDelay()`
- `BRIDGE CONTRACT -> IApiBridge.SetDropDelay`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SetDropDelay(value: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetDropDelay(value: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetDropDelay(value: Int32)`
- `RESULT -> InjectionValue.Unit`
- `RESULT -> new InjectionValue(bridge.GetDropDelay())`
- `BRANCH LOGIC -> if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; } return new InjectionValue(bridge.GetDropDelay());`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `ARGUMENT -> position 1 value; read by Arg`

</details>

---

<a id="api-uo-drophere"></a>
### `UO.DropHere`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.DropHere(object: Variant) -> Integer
```

**Описание**

UO.DropHere — function, зареєстрований поточним runtime InjectionScript. Параметри: object: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["DropHere"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `object` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 object: consumed by the DropHere branch |

**Пример Yoko Script**

```vb
VAR value = UO.DropHere(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["DropHere"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Boolean success/failure value`
- `ARGUMENT -> position 1 object: consumed by the DropHere branch`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-dropitem"></a>
### `UO.DropItem`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.DropItem(MoveIntoID: Variant, X: Variant, Y: Variant, Z: Variant) -> Variant
```

**Описание**

UO.DropItem — function, зареєстрований поточним runtime InjectionScript. Параметри: MoveIntoID: Variant, X: Variant, Y: Variant, Z: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["DropItem"]; ARGUMENT -&gt; position 1 MoveIntoID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `MoveIntoID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 MoveIntoID; read by Arg |
| `X` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 X; read by Arg |
| `Y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 3 Y; read by Arg |
| `Z` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 4 Z; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.DropItem(self, UO.GetX(self), UO.GetY(self), UO.GetZ(self))
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["DropItem"]`
- `ARGUMENT -> position 1 MoveIntoID; read by Arg`
- `ARGUMENT -> position 2 X; read by Arg`
- `ARGUMENT -> position 3 Y; read by Arg`
- `ARGUMENT -> position 4 Z; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.DropDraggedItem`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.DropDraggedItem(targetContainerId: Int32, x: Int32, y: Int32, z: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DropDraggedItem(targetContainerId: Int32, x: Int32, y: Int32, z: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DropDraggedItem(targetContainerId: Int32, x: Int32, y: Int32, z: Int32)`
- `RESULT -> new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)));`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-grab"></a>
### `UO.Grab`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Grab(amount: Integer, id: Integer) -> Integer
UO.Grab(amount: Integer, id: String) -> Integer
UO.Grab(amount: String, id: String) -> Integer
UO.Grab(Count: Variant, ObjID: Variant) -> Variant
```

**Описание**

UO.Grab — function, зареєстрований поточним runtime InjectionScript. Параметри: Count: Variant, ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["Grab"]; ARGUMENT -&gt; position 1 Count; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Count` | `Variant` | да | — | non-negative integer; 0 has command-specific meaning documented in its description | ARGUMENT CONTRACT -&gt; position 1 amount; consumed by the registered native delegate in its declared positional order as Integer |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 2 id; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = UO.Grab(1, self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Grab`
- `ARGUMENT CONTRACT -> position 1 amount; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 2 id; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Grab(amount: Int32, id: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Grab(amount: String, id: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Grab(amount: Int32, id: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Grab(amount: Int32, id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Grab(amount: Int32, id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Grab(amount: Int32, id: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT CONTRACT -> position 2 id; consumed by the registered native delegate in its declared positional order as String`
- `ARGUMENT CONTRACT -> position 1 amount; consumed by the registered native delegate in its declared positional order as String`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Grab"]`
- `ARGUMENT -> position 1 Count; read by Arg`
- `ARGUMENT -> position 1 Count; read by Arg(conditional index)`
- `ARGUMENT -> position 2 ObjID; read by Arg(conditional index)`
- `BRIDGE CONTRACT -> IApiBridge.Grab`
- `RESULT -> new InjectionValue(bridge.Grab(arguments.Length > 1 ? Arg(0) : 1, Arg(arguments.Length > 1 ? 1 : 0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Grab(arguments.Length > 1 ? Arg(0) : 1, Arg(arguments.Length > 1 ? 1 : 0)));`

</details>

---

