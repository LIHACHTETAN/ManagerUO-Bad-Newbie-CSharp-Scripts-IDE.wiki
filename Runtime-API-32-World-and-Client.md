# Runtime API — Мир и клиент

**Категория Runtime:** Світ і клієнт · **Элементов:** 13

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Репутация и отношения](Runtime-API-31-Notoriety-and-Relations) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Списки и глобальные значения →](Runtime-API-33-Lists-and-Globals)

## Команды раздела

- [`GetMultiAllParts`](#api-getmultiallparts) — `Function`
- [`GetMultiPartsAtPosition`](#api-getmultipartsatposition) — `Function`
- [`GetMultis`](#api-getmultis) — `Function`
- [`GetWorldCell`](#api-getworldcell) — `Function`
- [`GetWorldItems`](#api-getworlditems) — `Function`
- [`UO.ActivateHandle`](#api-uo-activatehandle) — `Command`
- [`UO.GetMultiAllParts`](#api-uo-getmultiallparts) — `Function`
- [`UO.GetMultiPartsAtPosition`](#api-uo-getmultipartsatposition) — `Function`
- [`UO.GetMultis`](#api-uo-getmultis) — `Function`
- [`UO.GetWorldCell`](#api-uo-getworldcell) — `Function`
- [`UO.GetWorldItems`](#api-uo-getworlditems) — `Function`
- [`UO.IsWorldCellPassable`](#api-uo-isworldcellpassable) — `Function`
- [`UO.UseWorldObject`](#api-uo-useworldobject) — `Command`

<a id="api-getmultiallparts"></a>
### `GetMultiAllParts`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetMultiAllParts(MultiID: Variant) -> Variant
```

**Описание**

GetMultiAllParts — function, зареєстрований поточним runtime InjectionScript. Параметри: MultiID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetMultiAllParts"]; ARGUMENT -&gt; position 1 MultiID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `MultiID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 MultiID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetMultiAllParts(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetMultiAllParts"]`
- `ARGUMENT -> position 1 MultiID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetContent`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetContent(containerId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent(containerId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent(containerId: Int32)`
- `RESULT -> new InjectionValue(bridge.GetContent(Arg(0)).Select(id => new InjectionValue(id)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetContent(Arg(0)).Select(id => new InjectionValue(id)).ToArray());`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getmultipartsatposition"></a>
### `GetMultiPartsAtPosition`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetMultiPartsAtPosition(X: Variant, Y: Variant) -> Variant
```

**Описание**

GetMultiPartsAtPosition — function, зареєстрований поточним runtime InjectionScript. Параметри: X: Variant, Y: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetMultiPartsAtPosition"]; ARGUMENT -&gt; position 1 X; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `X` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 X; read by Arg |
| `Y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 Y; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetMultiPartsAtPosition(UO.GetX(self), UO.GetY(self))
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetMultiPartsAtPosition"]`
- `ARGUMENT -> position 1 X; read by Arg`
- `ARGUMENT -> position 2 Y; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetWorldItems`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetWorldItems()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems()`
- `BRIDGE CONTRACT -> IApiBridge.GetX`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetX(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetY`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetY(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY(id: Int32)`
- `RESULT -> new InjectionValue(bridge.GetWorldItems().Where(id => bridge.GetX(id) == Arg(0) && bridge.GetY(id) == Arg(1)).Select(id => new InjectionValue(id)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetWorldItems().Where(id => bridge.GetX(id) == Arg(0) && bridge.GetY(id) == Arg(1)).Select(id => new InjectionValue(id)).ToArray());`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getmultis"></a>
### `GetMultis`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetMultis() -> Variant
```

**Описание**

GetMultis — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetMultis"]; BRIDGE CONTRACT -&gt; IApiBridge.GetWorldItems.


**Пример Yoko Script**

```vb
VAR value = UO.GetMultis()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetMultis"]`
- `BRIDGE CONTRACT -> IApiBridge.GetWorldItems`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetWorldItems()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems()`
- `BRIDGE CONTRACT -> IApiBridge.IsHouse`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.IsHouse(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse(id: Int32)`
- `RESULT -> new InjectionValue(bridge.GetWorldItems().Where(id => bridge.IsHouse(id) != 0).Select(id => new InjectionValue(id)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetWorldItems().Where(id => bridge.IsHouse(id) != 0).Select(id => new InjectionValue(id)).ToArray());`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getworldcell"></a>
### `GetWorldCell`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetWorldCell(x: Variant, y: Variant) -> Variant
GetWorldCell(x: Variant, y: Variant, map: Variant) -> Variant
```

**Описание**

GetWorldCell — function, зареєстрований поточним runtime InjectionScript. Параметри: x: Variant, y: Variant, map: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `x` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant |
| `y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant |
| `map` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 3 map; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetWorldCell(UO.GetX(self), UO.GetY(self), 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `ARGUMENT CONTRACT -> position 1 x; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 y; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetWorldCell(x: InjectionValue, y: InjectionValue)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`
- `ARGUMENT CONTRACT -> position 3 map; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetWorldCell(x: InjectionValue, y: InjectionValue, map: InjectionValue)`

</details>

---

<a id="api-getworlditems"></a>
### `GetWorldItems`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetWorldItems() -> Variant
```

**Описание**

GetWorldItems — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetWorldItems"]; BRIDGE CONTRACT -&gt; IApiBridge.GetWorldItems.


**Пример Yoko Script**

```vb
VAR value = UO.GetWorldItems()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetWorldItems"]`
- `BRIDGE CONTRACT -> IApiBridge.GetWorldItems`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetWorldItems()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems()`
- `RESULT -> new InjectionValue(bridge.GetWorldItems().Select(serial => new InjectionValue(serial)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetWorldItems().Select(serial => new InjectionValue(serial)).ToArray());`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-activatehandle"></a>
### `UO.ActivateHandle`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ActivateHandle()
```

**Описание**

UO.ActivateHandle — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.ActivateHandle; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.ActivateHandle(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.ActivateHandle().


**Пример Yoko Script**

```vb
UO.ActivateHandle()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.ActivateHandle`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.ActivateHandle()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ActivateHandle()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateHandle()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateHandle()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getmultiallparts"></a>
### `UO.GetMultiAllParts`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetMultiAllParts(MultiID: Variant) -> Variant
```

**Описание**

GetMultiAllParts — function, зареєстрований поточним runtime InjectionScript. Параметри: MultiID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetMultiAllParts"]; ARGUMENT -&gt; position 1 MultiID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `MultiID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 MultiID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetMultiAllParts(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetMultiAllParts"]`
- `ARGUMENT -> position 1 MultiID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetContent`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetContent(containerId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent(containerId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent(containerId: Int32)`
- `RESULT -> new InjectionValue(bridge.GetContent(Arg(0)).Select(id => new InjectionValue(id)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetContent(Arg(0)).Select(id => new InjectionValue(id)).ToArray());`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getmultipartsatposition"></a>
### `UO.GetMultiPartsAtPosition`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetMultiPartsAtPosition(X: Variant, Y: Variant) -> Variant
```

**Описание**

GetMultiPartsAtPosition — function, зареєстрований поточним runtime InjectionScript. Параметри: X: Variant, Y: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetMultiPartsAtPosition"]; ARGUMENT -&gt; position 1 X; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `X` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 X; read by Arg |
| `Y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 Y; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetMultiPartsAtPosition(UO.GetX(self), UO.GetY(self))
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetMultiPartsAtPosition"]`
- `ARGUMENT -> position 1 X; read by Arg`
- `ARGUMENT -> position 2 Y; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetWorldItems`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetWorldItems()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems()`
- `BRIDGE CONTRACT -> IApiBridge.GetX`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetX(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetY`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetY(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY(id: Int32)`
- `RESULT -> new InjectionValue(bridge.GetWorldItems().Where(id => bridge.GetX(id) == Arg(0) && bridge.GetY(id) == Arg(1)).Select(id => new InjectionValue(id)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetWorldItems().Where(id => bridge.GetX(id) == Arg(0) && bridge.GetY(id) == Arg(1)).Select(id => new InjectionValue(id)).ToArray());`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getmultis"></a>
### `UO.GetMultis`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetMultis() -> Variant
```

**Описание**

GetMultis — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetMultis"]; BRIDGE CONTRACT -&gt; IApiBridge.GetWorldItems.


**Пример Yoko Script**

```vb
VAR value = UO.GetMultis()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetMultis"]`
- `BRIDGE CONTRACT -> IApiBridge.GetWorldItems`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetWorldItems()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems()`
- `BRIDGE CONTRACT -> IApiBridge.IsHouse`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.IsHouse(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse(id: Int32)`
- `RESULT -> new InjectionValue(bridge.GetWorldItems().Where(id => bridge.IsHouse(id) != 0).Select(id => new InjectionValue(id)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetWorldItems().Where(id => bridge.IsHouse(id) != 0).Select(id => new InjectionValue(id)).ToArray());`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getworldcell"></a>
### `UO.GetWorldCell`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetWorldCell(x: Variant, y: Variant) -> Variant
UO.GetWorldCell(x: Variant, y: Variant, map: Variant) -> Variant
```

**Описание**

GetWorldCell — function, зареєстрований поточним runtime InjectionScript. Параметри: x: Variant, y: Variant, map: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `x` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant |
| `y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant |
| `map` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 3 map; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetWorldCell(UO.GetX(self), UO.GetY(self), 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetWorldCell`
- `ARGUMENT CONTRACT -> position 1 x; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 y; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetWorldCell(x: InjectionValue, y: InjectionValue)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`
- `ARGUMENT CONTRACT -> position 3 map; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetWorldCell(x: InjectionValue, y: InjectionValue, map: InjectionValue)`

</details>

---

<a id="api-uo-getworlditems"></a>
### `UO.GetWorldItems`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetWorldItems() -> Variant
```

**Описание**

GetWorldItems — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetWorldItems"]; BRIDGE CONTRACT -&gt; IApiBridge.GetWorldItems.


**Пример Yoko Script**

```vb
VAR value = UO.GetWorldItems()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetWorldItems"]`
- `BRIDGE CONTRACT -> IApiBridge.GetWorldItems`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetWorldItems()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems()`
- `RESULT -> new InjectionValue(bridge.GetWorldItems().Select(serial => new InjectionValue(serial)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetWorldItems().Select(serial => new InjectionValue(serial)).ToArray());`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-isworldcellpassable"></a>
### `UO.IsWorldCellPassable`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IsWorldCellPassable(CurrX: Variant, CurrY: Variant, CurrZ: Variant, DestX: Variant, DestY: Variant, DestZ: Variant, WorldNum: Variant) -> Variant
```

**Описание**

UO.IsWorldCellPassable — function, зареєстрований поточним runtime InjectionScript. Параметри: CurrX: Variant, CurrY: Variant, CurrZ: Variant, DestX: Variant, DestY: Variant, DestZ: Variant, WorldNum: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["IsWorldCellPassable"]; ARGUMENT -&gt; position 1 CurrX; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `CurrX` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 CurrX; read by Arg |
| `CurrY` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 CurrY; read by Arg |
| `CurrZ` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 3 CurrZ; read by Arg |
| `DestX` | `Variant` | да | — | backpack \| ground \| self \| saved object name \| hexadecimal or decimal serial \| -1 | ARGUMENT -&gt; position 4 DestX; read by Arg |
| `DestY` | `Variant` | да | — | backpack \| ground \| self \| saved object name \| hexadecimal or decimal serial \| -1 | ARGUMENT -&gt; position 5 DestY; read by Arg |
| `DestZ` | `Variant` | да | — | backpack \| ground \| self \| saved object name \| hexadecimal or decimal serial \| -1 | IGNORED ARGUMENT -&gt; position 6 DestZ; accepted by this overload but not consumed by its current runtime branch |
| `WorldNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 7 WorldNum; read by Arg |

**Пример Yoko Script**

```vb
VAR success = UO.IsWorldCellPassable(1, 1, 1, backpack, backpack, backpack, 1)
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
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["IsWorldCellPassable"]`
- `ARGUMENT -> position 1 CurrX; read by Arg`
- `ARGUMENT -> position 2 CurrY; read by Arg`
- `ARGUMENT -> position 3 CurrZ; read by Arg`
- `ARGUMENT -> position 4 DestX; read by Arg`
- `ARGUMENT -> position 5 DestY; read by Arg`
- `ARGUMENT -> position 7 WorldNum; read by Arg`
- `IGNORED ARGUMENT -> position 6 DestZ; accepted by this overload but not consumed by its current runtime branch`
- `BRIDGE CONTRACT -> IApiBridge.CheckWorldStep`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.CheckWorldStep(currentX: Int32, currentY: Int32, currentZ: Int32, destinationX: Int32, destinationY: Int32, map: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckWorldStep(currentX: Int32, currentY: Int32, currentZ: Int32, destinationX: Int32, destinationY: Int32, map: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckWorldStep(currentX: Int32, currentY: Int32, currentZ: Int32, destinationX: Int32, destinationY: Int32, map: Int32)`
- `RESULT -> new InjectionValue(step.Select(value => new InjectionValue(value)).ToArray())`
- `BRANCH LOGIC -> { int[] step = bridge.CheckWorldStep(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(6)); return new InjectionValue(step.Select(value => new InjectionValue(value)).ToArray()); }`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-useworldobject"></a>
### `UO.UseWorldObject`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.UseWorldObject(serialOrName: Variant)
```

**Описание**

UO.UseWorldObject — command, зареєстрований поточним runtime InjectionScript. Параметри: serialOrName: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.UserObject; ARGUMENT CONTRACT -&gt; position 1 serialOrName; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.UserObject.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `serialOrName` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 serialOrName; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
UO.UseWorldObject('savedObject')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.UserObject`
- `ARGUMENT CONTRACT -> position 1 serialOrName; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.UserObject`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

