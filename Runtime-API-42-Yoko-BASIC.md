# Runtime API — Yoko BASIC

**Категория Runtime:** Yoko BASIC · **Элементов:** 20

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Слои и экипировка](Runtime-API-41-Layers-and-Equipment) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index)

## Команды раздела

- [`ArrayContains`](#api-arraycontains) — `Function`
- [`BasicMod`](#api-basicmod) — `Function`
- [`BasicXor`](#api-basicxor) — `Function`
- [`GetArrayLength`](#api-getarraylength) — `Function`
- [`GetLandTilesArray`](#api-getlandtilesarray) — `Function`
- [`GetLandTilesArrayEx`](#api-getlandtilesarrayex) — `Function`
- [`GetPathArray`](#api-getpatharray) — `Function`
- [`GetPathArray3D`](#api-getpatharray3d) — `Function`
- [`GetStaticTilesArray`](#api-getstatictilesarray) — `Function`
- [`GetStaticTilesArrayEx`](#api-getstatictilesarrayex) — `Function`
- [`GetWorldTilesArray`](#api-getworldtilesarray) — `Function`
- [`UO.FindTypesArrayEx`](#api-uo-findtypesarrayex) — `Function`
- [`UO.GetArrayLength`](#api-uo-getarraylength) — `Function`
- [`UO.GetLandTilesArray`](#api-uo-getlandtilesarray) — `Function`
- [`UO.GetLandTilesArrayEx`](#api-uo-getlandtilesarrayex) — `Function`
- [`UO.GetPathArray`](#api-uo-getpatharray) — `Function`
- [`UO.GetPathArray3D`](#api-uo-getpatharray3d) — `Function`
- [`UO.GetStaticTilesArray`](#api-uo-getstatictilesarray) — `Function`
- [`UO.GetStaticTilesArrayEx`](#api-uo-getstatictilesarrayex) — `Function`
- [`UO.GetWorldTilesArray`](#api-uo-getworldtilesarray) — `Function`

<a id="api-arraycontains"></a>
### `ArrayContains`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
ArrayContains(array: Variant, pattern: Variant) -> Integer
```

**Описание**

ArrayContains — function, зареєстрований поточним runtime InjectionScript. Параметри: array: Variant, pattern: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi.ArrayContains; ARGUMENT CONTRACT -&gt; position 1 array; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 pattern; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `array` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 array; consumed by the registered native delegate in its declared positional order as Variant |
| `pattern` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 2 pattern; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR values = ArrayContains(1, 1)
IF GetArrayLength(values) > 0 THEN
    FOR index = 0 TO GetArrayLength(values) - 1
        UO.Print(CStr(values[index]))
    NEXT
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.ArrayContains`
- `ARGUMENT CONTRACT -> position 1 array; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 pattern; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.ArrayContains(array: InjectionValue, pattern: InjectionValue)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-basicmod"></a>
### `BasicMod`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
BasicMod(numerator: Integer, denominator: Integer) -> Integer
```

**Описание**

BasicMod — function, зареєстрований поточним runtime InjectionScript. Параметри: numerator: Integer, denominator: Integer. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi.BasicMod; ARGUMENT CONTRACT -&gt; position 1 numerator; consumed by the registered native delegate in its declared positional order as Integer; ARGUMENT CONTRACT -&gt; position 2 denominator; consumed by the registered native delegate in its declared positional order as Integer.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `numerator` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 1 numerator; consumed by the registered native delegate in its declared positional order as Integer |
| `denominator` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 2 denominator; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR value = BasicMod(1, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.BasicMod`
- `ARGUMENT CONTRACT -> position 1 numerator; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 2 denominator; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.BasicMod(numerator: Int32, denominator: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-basicxor"></a>
### `BasicXor`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
BasicXor(left: Variant, right: Variant) -> Integer
```

**Описание**

BasicXor — function, зареєстрований поточним runtime InjectionScript. Параметри: left: Variant, right: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi.BasicXor; ARGUMENT CONTRACT -&gt; position 1 left; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 right; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `left` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 left; consumed by the registered native delegate in its declared positional order as Variant |
| `right` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 2 right; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = BasicXor(1, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.BasicXor`
- `ARGUMENT CONTRACT -> position 1 left; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 right; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.BasicXor(left: InjectionValue, right: InjectionValue)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getarraylength"></a>
### `GetArrayLength`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetArrayLength(arg: Variant) -> Variant
```

**Описание**

GetArrayLength — function, зареєстрований поточним runtime InjectionScript. Параметри: arg: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InternalSubrutines.GetArrayLength; ARGUMENT CONTRACT -&gt; position 1 arg; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InternalSubrutines.GetArrayLength.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `arg` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 arg; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetArrayLength(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InternalSubrutines.GetArrayLength`
- `ARGUMENT CONTRACT -> position 1 arg; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InternalSubrutines.GetArrayLength`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getlandtilesarray"></a>
### `GetLandTilesArray`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetLandTilesArray(Xmin: Variant, Ymin: Variant, Xmax: Variant, Ymax: Variant, WorldNum: Variant, TileType: Variant) -> Variant
```

**Описание**

GetLandTilesArray — function, зареєстрований поточним runtime InjectionScript. Параметри: Xmin: Variant, Ymin: Variant, Xmax: Variant, Ymax: Variant, WorldNum: Variant, TileType: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetLandTilesArray"]; ARGUMENT -&gt; position 1 Xmin; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Xmin` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 Xmin; read by Arg |
| `Ymin` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 Ymin; read by Arg |
| `Xmax` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 3 Xmax; read by Arg |
| `Ymax` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 4 Ymax; read by Arg |
| `WorldNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 5 WorldNum; read by Arg |
| `TileType` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 6 TileType; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetLandTilesArray(1, 1, 1, 1, 1, 0x0F43)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetLandTilesArray"]`
- `ARGUMENT -> position 1 Xmin; read by Arg`
- `ARGUMENT -> position 2 Ymin; read by Arg`
- `ARGUMENT -> position 3 Xmax; read by Arg`
- `ARGUMENT -> position 4 Ymax; read by Arg`
- `ARGUMENT -> position 5 WorldNum; read by Arg`
- `ARGUMENT -> position 6 TileType; read by Arg`
- `CALL -> InjectionApiUO.FindPortableTiles`
- `RESULT -> FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, false)`
- `BRANCH LOGIC -> return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, false);`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-getlandtilesarrayex"></a>
### `GetLandTilesArrayEx`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetLandTilesArrayEx(Xmin: Variant, Ymin: Variant, Xmax: Variant, Ymax: Variant, WorldNum: Variant, TileTypes: Variant) -> Variant
```

**Описание**

GetLandTilesArrayEx — function, зареєстрований поточним runtime InjectionScript. Параметри: Xmin: Variant, Ymin: Variant, Xmax: Variant, Ymax: Variant, WorldNum: Variant, TileTypes: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetLandTilesArrayEx"]; ARGUMENT -&gt; position 1 Xmin; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Xmin` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 Xmin; read by Arg |
| `Ymin` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 Ymin; read by Arg |
| `Xmax` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 3 Xmax; read by Arg |
| `Ymax` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 4 Ymax; read by Arg |
| `WorldNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 5 WorldNum; read by Arg |
| `TileTypes` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 6 TileTypes; read by ArrayArg |

**Пример Yoko Script**

```vb
VAR value = UO.GetLandTilesArrayEx(1, 1, 1, 1, 1, 0x0F43)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetLandTilesArrayEx"]`
- `ARGUMENT -> position 1 Xmin; read by Arg`
- `ARGUMENT -> position 2 Ymin; read by Arg`
- `ARGUMENT -> position 3 Xmax; read by Arg`
- `ARGUMENT -> position 4 Ymax; read by Arg`
- `ARGUMENT -> position 5 WorldNum; read by Arg`
- `ARGUMENT -> position 6 TileTypes; read by ArrayArg`
- `CALL -> InjectionApiUO.FindPortableTiles`
- `RESULT -> FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), false)`
- `BRANCH LOGIC -> return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), false);`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-getpatharray"></a>
### `GetPathArray`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetPathArray(Xdst: Variant, Ydst: Variant, Optimized: Variant, Accuracy: Variant) -> Variant
```

**Описание**

GetPathArray — function, зареєстрований поточним runtime InjectionScript. Параметри: Xdst: Variant, Ydst: Variant, Optimized: Variant, Accuracy: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetPathArray"]; ARGUMENT -&gt; position 1 Xdst; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Xdst` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 Xdst; read by Arg |
| `Ydst` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 Ydst; read by Arg |
| `Optimized` | `Variant` | да | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | IGNORED ARGUMENT -&gt; position 3 Optimized; accepted by this overload but not consumed by its current runtime branch |
| `Accuracy` | `Variant` | да | — | non-negative tile distance; 0 means exact position where supported | ARGUMENT -&gt; position 4 Accuracy; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetPathArray(UO.GetX(self), UO.GetY(self), TRUE, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetPathArray"]`
- `ARGUMENT -> position 1 Xdst; read by Arg`
- `ARGUMENT -> position 2 Ydst; read by Arg`
- `ARGUMENT -> position 4 Accuracy; read by Arg`
- `IGNORED ARGUMENT -> position 3 Optimized; accepted by this overload but not consumed by its current runtime branch`
- `BRIDGE CONTRACT -> IApiBridge.GetX`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetX(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetY`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetY(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetZ`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetZ(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `BRIDGE CONTRACT -> IApiBridge.WorldNumber`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.WorldNumber: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_WorldNumber()`
- `CALL -> InjectionApiUO.BuildPortablePath`
- `RESULT -> BuildPortablePath(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self), Arg(0), Arg(1), bridge.GetZ(bridge.Self), bridge.WorldNumber, Arg(3))`
- `BRANCH LOGIC -> return BuildPortablePath(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self), Arg(0), Arg(1), bridge.GetZ(bridge.Self), bridge.WorldNumber, Arg(3));`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-getpatharray3d"></a>
### `GetPathArray3D`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetPathArray3D(StartX: Variant, StartY: Variant, StartZ: Variant, FinishX: Variant, FinishY: Variant, FinishZ: Variant, WorldNum: Variant, AccuracyXY: Variant, AccuracyZ: Variant, Run: Variant) -> Variant
```

**Описание**

GetPathArray3D — function, зареєстрований поточним runtime InjectionScript. Параметри: StartX: Variant, StartY: Variant, StartZ: Variant, FinishX: Variant, FinishY: Variant, FinishZ: Variant, WorldNum: Variant, AccuracyXY: Variant, AccuracyZ: Variant, Run: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetPathArray3D"]; ARGUMENT -&gt; position 1 StartX; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `StartX` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 StartX; read by Arg |
| `StartY` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 StartY; read by Arg |
| `StartZ` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 3 StartZ; read by Arg |
| `FinishX` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 4 FinishX; read by Arg |
| `FinishY` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 5 FinishY; read by Arg |
| `FinishZ` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 6 FinishZ; read by Arg |
| `WorldNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 7 WorldNum; read by Arg |
| `AccuracyXY` | `Variant` | да | — | non-negative tile distance; 0 means exact position where supported | ARGUMENT -&gt; position 8 AccuracyXY; read by Arg |
| `AccuracyZ` | `Variant` | да | — | non-negative tile distance; 0 means exact position where supported | IGNORED ARGUMENT -&gt; position 9 AccuracyZ; accepted by this overload but not consumed by its current runtime branch |
| `Run` | `Variant` | да | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | IGNORED ARGUMENT -&gt; position 10 Run; accepted by this overload but not consumed by its current runtime branch |

**Пример Yoko Script**

```vb
VAR value = UO.GetPathArray3D(1, 1, 1, 1, 1, 1, 1, 1, 1, TRUE)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetPathArray3D"]`
- `ARGUMENT -> position 1 StartX; read by Arg`
- `ARGUMENT -> position 2 StartY; read by Arg`
- `ARGUMENT -> position 3 StartZ; read by Arg`
- `ARGUMENT -> position 4 FinishX; read by Arg`
- `ARGUMENT -> position 5 FinishY; read by Arg`
- `ARGUMENT -> position 6 FinishZ; read by Arg`
- `ARGUMENT -> position 7 WorldNum; read by Arg`
- `ARGUMENT -> position 8 AccuracyXY; read by Arg`
- `IGNORED ARGUMENT -> position 9 AccuracyZ; accepted by this overload but not consumed by its current runtime branch`
- `IGNORED ARGUMENT -> position 10 Run; accepted by this overload but not consumed by its current runtime branch`
- `CALL -> InjectionApiUO.BuildPortablePath`
- `RESULT -> BuildPortablePath(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7))`
- `BRANCH LOGIC -> return BuildPortablePath(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7));`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-getstatictilesarray"></a>
### `GetStaticTilesArray`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetStaticTilesArray(Xmin: Variant, Ymin: Variant, Xmax: Variant, Ymax: Variant, WorldNum: Variant, TileType: Variant) -> Variant
```

**Описание**

GetStaticTilesArray — function, зареєстрований поточним runtime InjectionScript. Параметри: Xmin: Variant, Ymin: Variant, Xmax: Variant, Ymax: Variant, WorldNum: Variant, TileType: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetStaticTilesArray"]; ARGUMENT -&gt; position 1 Xmin; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Xmin` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 Xmin; read by Arg |
| `Ymin` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 Ymin; read by Arg |
| `Xmax` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 3 Xmax; read by Arg |
| `Ymax` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 4 Ymax; read by Arg |
| `WorldNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 5 WorldNum; read by Arg |
| `TileType` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 6 TileType; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetStaticTilesArray(1, 1, 1, 1, 1, 0x0F43)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetStaticTilesArray"]`
- `ARGUMENT -> position 1 Xmin; read by Arg`
- `ARGUMENT -> position 2 Ymin; read by Arg`
- `ARGUMENT -> position 3 Xmax; read by Arg`
- `ARGUMENT -> position 4 Ymax; read by Arg`
- `ARGUMENT -> position 5 WorldNum; read by Arg`
- `ARGUMENT -> position 6 TileType; read by Arg`
- `CALL -> InjectionApiUO.FindPortableTiles`
- `RESULT -> FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, true)`
- `BRANCH LOGIC -> return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, true);`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-getstatictilesarrayex"></a>
### `GetStaticTilesArrayEx`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetStaticTilesArrayEx(Xmin: Variant, Ymin: Variant, Xmax: Variant, Ymax: Variant, WorldNum: Variant, TileTypes: Variant) -> Variant
```

**Описание**

GetStaticTilesArrayEx — function, зареєстрований поточним runtime InjectionScript. Параметри: Xmin: Variant, Ymin: Variant, Xmax: Variant, Ymax: Variant, WorldNum: Variant, TileTypes: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetStaticTilesArrayEx"]; ARGUMENT -&gt; position 1 Xmin; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Xmin` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 Xmin; read by Arg |
| `Ymin` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 Ymin; read by Arg |
| `Xmax` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 3 Xmax; read by Arg |
| `Ymax` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 4 Ymax; read by Arg |
| `WorldNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 5 WorldNum; read by Arg |
| `TileTypes` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 6 TileTypes; read by ArrayArg |

**Пример Yoko Script**

```vb
VAR value = UO.GetStaticTilesArrayEx(1, 1, 1, 1, 1, 0x0F43)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetStaticTilesArrayEx"]`
- `ARGUMENT -> position 1 Xmin; read by Arg`
- `ARGUMENT -> position 2 Ymin; read by Arg`
- `ARGUMENT -> position 3 Xmax; read by Arg`
- `ARGUMENT -> position 4 Ymax; read by Arg`
- `ARGUMENT -> position 5 WorldNum; read by Arg`
- `ARGUMENT -> position 6 TileTypes; read by ArrayArg`
- `CALL -> InjectionApiUO.FindPortableTiles`
- `RESULT -> FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), true)`
- `BRANCH LOGIC -> return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), true);`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-getworldtilesarray"></a>
### `GetWorldTilesArray`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetWorldTilesArray(minX: Variant, minY: Variant, maxX: Variant, maxY: Variant, map: Variant) -> Variant
```

**Описание**

GetWorldTilesArray — function, зареєстрований поточним runtime InjectionScript. Параметри: minX: Variant, minY: Variant, maxX: Variant, maxY: Variant, map: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 minX; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 minY; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `minX` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 minX; consumed by the registered native delegate in its declared positional order as Variant |
| `minY` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 2 minY; consumed by the registered native delegate in its declared positional order as Variant |
| `maxX` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 3 maxX; consumed by the registered native delegate in its declared positional order as Variant |
| `maxY` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 4 maxY; consumed by the registered native delegate in its declared positional order as Variant |
| `map` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 5 map; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetWorldTilesArray(1, 1, 1, 1, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `ARGUMENT CONTRACT -> position 1 minX; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 minY; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 3 maxX; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 4 maxY; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 5 map; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetWorldTilesArray(minX: InjectionValue, minY: InjectionValue, maxX: InjectionValue, maxY: InjectionValue, map: InjectionValue)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-findtypesarrayex"></a>
### `UO.FindTypesArrayEx`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.FindTypesArrayEx(ObjTypes: Variant, Colors: Variant, Containers: Variant, InSub: Variant) -> Variant
```

**Описание**

UO.FindTypesArrayEx — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjTypes: Variant, Colors: Variant, Containers: Variant, InSub: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["FindTypesArrayEx"]; ARGUMENT -&gt; position 1 ObjTypes; read by ArrayArg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjTypes` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 1 ObjTypes; read by ArrayArg |
| `Colors` | `Variant` | да | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT -&gt; position 2 Colors; read by ArrayArg |
| `Containers` | `Variant` | да | — | backpack \| ground \| self \| saved object name \| hexadecimal or decimal serial \| -1 | ARGUMENT -&gt; position 3 Containers; read by ArrayArg |
| `InSub` | `Variant` | да | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | ARGUMENT -&gt; position 4 InSub; read by Arg |

**Пример Yoko Script**

```vb
VAR serial = UO.FindTypesArrayEx(0x0F43, -1, backpack, TRUE)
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
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["FindTypesArrayEx"]`
- `ARGUMENT -> position 1 ObjTypes; read by ArrayArg`
- `ARGUMENT -> position 2 Colors; read by ArrayArg`
- `ARGUMENT -> position 3 Containers; read by ArrayArg`
- `ARGUMENT -> position 4 InSub; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.FindTypes`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.FindTypes(types: Int32[], colors: Int32[], containers: Int32[], recursive: Boolean)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindTypes(types: Int32[], colors: Int32[], containers: Int32[], recursive: Boolean)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindTypes(types: Int32[], colors: Int32[], containers: Int32[], recursive: Boolean)`
- `RESULT -> new InjectionValue(bridge.FindTypes(ArrayArg(0), ArrayArg(1), ArrayArg(2).Select(value => value == -1 ? 1 : value).ToArray(), Arg(3) != 0))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.FindTypes(ArrayArg(0), ArrayArg(1), ArrayArg(2).Select(value => value == -1 ? 1 : value).ToArray(), Arg(3) != 0));`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-getarraylength"></a>
### `UO.GetArrayLength`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetArrayLength(arg: Variant) -> Variant
```

**Описание**

GetArrayLength — function, зареєстрований поточним runtime InjectionScript. Параметри: arg: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InternalSubrutines.GetArrayLength; ARGUMENT CONTRACT -&gt; position 1 arg; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InternalSubrutines.GetArrayLength.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `arg` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 arg; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetArrayLength(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InternalSubrutines.GetArrayLength`
- `ARGUMENT CONTRACT -> position 1 arg; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InternalSubrutines.GetArrayLength`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getlandtilesarray"></a>
### `UO.GetLandTilesArray`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetLandTilesArray(Xmin: Variant, Ymin: Variant, Xmax: Variant, Ymax: Variant, WorldNum: Variant, TileType: Variant) -> Variant
```

**Описание**

GetLandTilesArray — function, зареєстрований поточним runtime InjectionScript. Параметри: Xmin: Variant, Ymin: Variant, Xmax: Variant, Ymax: Variant, WorldNum: Variant, TileType: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetLandTilesArray"]; ARGUMENT -&gt; position 1 Xmin; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Xmin` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 Xmin; read by Arg |
| `Ymin` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 Ymin; read by Arg |
| `Xmax` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 3 Xmax; read by Arg |
| `Ymax` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 4 Ymax; read by Arg |
| `WorldNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 5 WorldNum; read by Arg |
| `TileType` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 6 TileType; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetLandTilesArray(1, 1, 1, 1, 1, 0x0F43)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetLandTilesArray"]`
- `ARGUMENT -> position 1 Xmin; read by Arg`
- `ARGUMENT -> position 2 Ymin; read by Arg`
- `ARGUMENT -> position 3 Xmax; read by Arg`
- `ARGUMENT -> position 4 Ymax; read by Arg`
- `ARGUMENT -> position 5 WorldNum; read by Arg`
- `ARGUMENT -> position 6 TileType; read by Arg`
- `CALL -> InjectionApiUO.FindPortableTiles`
- `RESULT -> FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, false)`
- `BRANCH LOGIC -> return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, false);`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-getlandtilesarrayex"></a>
### `UO.GetLandTilesArrayEx`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetLandTilesArrayEx(Xmin: Variant, Ymin: Variant, Xmax: Variant, Ymax: Variant, WorldNum: Variant, TileTypes: Variant) -> Variant
```

**Описание**

GetLandTilesArrayEx — function, зареєстрований поточним runtime InjectionScript. Параметри: Xmin: Variant, Ymin: Variant, Xmax: Variant, Ymax: Variant, WorldNum: Variant, TileTypes: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetLandTilesArrayEx"]; ARGUMENT -&gt; position 1 Xmin; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Xmin` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 Xmin; read by Arg |
| `Ymin` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 Ymin; read by Arg |
| `Xmax` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 3 Xmax; read by Arg |
| `Ymax` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 4 Ymax; read by Arg |
| `WorldNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 5 WorldNum; read by Arg |
| `TileTypes` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 6 TileTypes; read by ArrayArg |

**Пример Yoko Script**

```vb
VAR value = UO.GetLandTilesArrayEx(1, 1, 1, 1, 1, 0x0F43)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetLandTilesArrayEx"]`
- `ARGUMENT -> position 1 Xmin; read by Arg`
- `ARGUMENT -> position 2 Ymin; read by Arg`
- `ARGUMENT -> position 3 Xmax; read by Arg`
- `ARGUMENT -> position 4 Ymax; read by Arg`
- `ARGUMENT -> position 5 WorldNum; read by Arg`
- `ARGUMENT -> position 6 TileTypes; read by ArrayArg`
- `CALL -> InjectionApiUO.FindPortableTiles`
- `RESULT -> FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), false)`
- `BRANCH LOGIC -> return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), false);`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-getpatharray"></a>
### `UO.GetPathArray`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetPathArray(Xdst: Variant, Ydst: Variant, Optimized: Variant, Accuracy: Variant) -> Variant
```

**Описание**

GetPathArray — function, зареєстрований поточним runtime InjectionScript. Параметри: Xdst: Variant, Ydst: Variant, Optimized: Variant, Accuracy: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetPathArray"]; ARGUMENT -&gt; position 1 Xdst; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Xdst` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 Xdst; read by Arg |
| `Ydst` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 Ydst; read by Arg |
| `Optimized` | `Variant` | да | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | IGNORED ARGUMENT -&gt; position 3 Optimized; accepted by this overload but not consumed by its current runtime branch |
| `Accuracy` | `Variant` | да | — | non-negative tile distance; 0 means exact position where supported | ARGUMENT -&gt; position 4 Accuracy; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetPathArray(UO.GetX(self), UO.GetY(self), TRUE, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetPathArray"]`
- `ARGUMENT -> position 1 Xdst; read by Arg`
- `ARGUMENT -> position 2 Ydst; read by Arg`
- `ARGUMENT -> position 4 Accuracy; read by Arg`
- `IGNORED ARGUMENT -> position 3 Optimized; accepted by this overload but not consumed by its current runtime branch`
- `BRIDGE CONTRACT -> IApiBridge.GetX`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetX(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetY`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetY(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetZ`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetZ(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `BRIDGE CONTRACT -> IApiBridge.WorldNumber`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.WorldNumber: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_WorldNumber()`
- `CALL -> InjectionApiUO.BuildPortablePath`
- `RESULT -> BuildPortablePath(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self), Arg(0), Arg(1), bridge.GetZ(bridge.Self), bridge.WorldNumber, Arg(3))`
- `BRANCH LOGIC -> return BuildPortablePath(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self), Arg(0), Arg(1), bridge.GetZ(bridge.Self), bridge.WorldNumber, Arg(3));`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-getpatharray3d"></a>
### `UO.GetPathArray3D`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetPathArray3D(StartX: Variant, StartY: Variant, StartZ: Variant, FinishX: Variant, FinishY: Variant, FinishZ: Variant, WorldNum: Variant, AccuracyXY: Variant, AccuracyZ: Variant, Run: Variant) -> Variant
```

**Описание**

GetPathArray3D — function, зареєстрований поточним runtime InjectionScript. Параметри: StartX: Variant, StartY: Variant, StartZ: Variant, FinishX: Variant, FinishY: Variant, FinishZ: Variant, WorldNum: Variant, AccuracyXY: Variant, AccuracyZ: Variant, Run: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetPathArray3D"]; ARGUMENT -&gt; position 1 StartX; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `StartX` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 StartX; read by Arg |
| `StartY` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 StartY; read by Arg |
| `StartZ` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 3 StartZ; read by Arg |
| `FinishX` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 4 FinishX; read by Arg |
| `FinishY` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 5 FinishY; read by Arg |
| `FinishZ` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 6 FinishZ; read by Arg |
| `WorldNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 7 WorldNum; read by Arg |
| `AccuracyXY` | `Variant` | да | — | non-negative tile distance; 0 means exact position where supported | ARGUMENT -&gt; position 8 AccuracyXY; read by Arg |
| `AccuracyZ` | `Variant` | да | — | non-negative tile distance; 0 means exact position where supported | IGNORED ARGUMENT -&gt; position 9 AccuracyZ; accepted by this overload but not consumed by its current runtime branch |
| `Run` | `Variant` | да | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | IGNORED ARGUMENT -&gt; position 10 Run; accepted by this overload but not consumed by its current runtime branch |

**Пример Yoko Script**

```vb
VAR value = UO.GetPathArray3D(1, 1, 1, 1, 1, 1, 1, 1, 1, TRUE)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetPathArray3D"]`
- `ARGUMENT -> position 1 StartX; read by Arg`
- `ARGUMENT -> position 2 StartY; read by Arg`
- `ARGUMENT -> position 3 StartZ; read by Arg`
- `ARGUMENT -> position 4 FinishX; read by Arg`
- `ARGUMENT -> position 5 FinishY; read by Arg`
- `ARGUMENT -> position 6 FinishZ; read by Arg`
- `ARGUMENT -> position 7 WorldNum; read by Arg`
- `ARGUMENT -> position 8 AccuracyXY; read by Arg`
- `IGNORED ARGUMENT -> position 9 AccuracyZ; accepted by this overload but not consumed by its current runtime branch`
- `IGNORED ARGUMENT -> position 10 Run; accepted by this overload but not consumed by its current runtime branch`
- `CALL -> InjectionApiUO.BuildPortablePath`
- `RESULT -> BuildPortablePath(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7))`
- `BRANCH LOGIC -> return BuildPortablePath(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7));`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-getstatictilesarray"></a>
### `UO.GetStaticTilesArray`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetStaticTilesArray(Xmin: Variant, Ymin: Variant, Xmax: Variant, Ymax: Variant, WorldNum: Variant, TileType: Variant) -> Variant
```

**Описание**

GetStaticTilesArray — function, зареєстрований поточним runtime InjectionScript. Параметри: Xmin: Variant, Ymin: Variant, Xmax: Variant, Ymax: Variant, WorldNum: Variant, TileType: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetStaticTilesArray"]; ARGUMENT -&gt; position 1 Xmin; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Xmin` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 Xmin; read by Arg |
| `Ymin` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 Ymin; read by Arg |
| `Xmax` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 3 Xmax; read by Arg |
| `Ymax` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 4 Ymax; read by Arg |
| `WorldNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 5 WorldNum; read by Arg |
| `TileType` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 6 TileType; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetStaticTilesArray(1, 1, 1, 1, 1, 0x0F43)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetStaticTilesArray"]`
- `ARGUMENT -> position 1 Xmin; read by Arg`
- `ARGUMENT -> position 2 Ymin; read by Arg`
- `ARGUMENT -> position 3 Xmax; read by Arg`
- `ARGUMENT -> position 4 Ymax; read by Arg`
- `ARGUMENT -> position 5 WorldNum; read by Arg`
- `ARGUMENT -> position 6 TileType; read by Arg`
- `CALL -> InjectionApiUO.FindPortableTiles`
- `RESULT -> FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, true)`
- `BRANCH LOGIC -> return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, true);`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-getstatictilesarrayex"></a>
### `UO.GetStaticTilesArrayEx`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetStaticTilesArrayEx(Xmin: Variant, Ymin: Variant, Xmax: Variant, Ymax: Variant, WorldNum: Variant, TileTypes: Variant) -> Variant
```

**Описание**

GetStaticTilesArrayEx — function, зареєстрований поточним runtime InjectionScript. Параметри: Xmin: Variant, Ymin: Variant, Xmax: Variant, Ymax: Variant, WorldNum: Variant, TileTypes: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetStaticTilesArrayEx"]; ARGUMENT -&gt; position 1 Xmin; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Xmin` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 Xmin; read by Arg |
| `Ymin` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 Ymin; read by Arg |
| `Xmax` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 3 Xmax; read by Arg |
| `Ymax` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 4 Ymax; read by Arg |
| `WorldNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 5 WorldNum; read by Arg |
| `TileTypes` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 6 TileTypes; read by ArrayArg |

**Пример Yoko Script**

```vb
VAR value = UO.GetStaticTilesArrayEx(1, 1, 1, 1, 1, 0x0F43)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetStaticTilesArrayEx"]`
- `ARGUMENT -> position 1 Xmin; read by Arg`
- `ARGUMENT -> position 2 Ymin; read by Arg`
- `ARGUMENT -> position 3 Xmax; read by Arg`
- `ARGUMENT -> position 4 Ymax; read by Arg`
- `ARGUMENT -> position 5 WorldNum; read by Arg`
- `ARGUMENT -> position 6 TileTypes; read by ArrayArg`
- `CALL -> InjectionApiUO.FindPortableTiles`
- `RESULT -> FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), true)`
- `BRANCH LOGIC -> return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), true);`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-getworldtilesarray"></a>
### `UO.GetWorldTilesArray`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetWorldTilesArray(minX: Variant, minY: Variant, maxX: Variant, maxY: Variant, map: Variant) -> Variant
```

**Описание**

GetWorldTilesArray — function, зареєстрований поточним runtime InjectionScript. Параметри: minX: Variant, minY: Variant, maxX: Variant, maxY: Variant, map: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 minX; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 minY; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `minX` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 minX; consumed by the registered native delegate in its declared positional order as Variant |
| `minY` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 2 minY; consumed by the registered native delegate in its declared positional order as Variant |
| `maxX` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 3 maxX; consumed by the registered native delegate in its declared positional order as Variant |
| `maxY` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 4 maxY; consumed by the registered native delegate in its declared positional order as Variant |
| `map` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 5 map; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetWorldTilesArray(1, 1, 1, 1, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetWorldTilesArray`
- `ARGUMENT CONTRACT -> position 1 minX; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 minY; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 3 maxX; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 4 maxY; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 5 map; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetWorldTilesArray(minX: InjectionValue, minY: InjectionValue, maxX: InjectionValue, maxY: InjectionValue, map: InjectionValue)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

