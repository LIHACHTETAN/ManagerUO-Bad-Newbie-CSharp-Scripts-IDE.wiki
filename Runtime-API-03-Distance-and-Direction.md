# Runtime API — Расстояние и направление

**Категория Runtime:** Відстань і напрямок · **Элементов:** 4

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Использование предметов](Runtime-API-02-Item-Use) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Гампы и меню →](Runtime-API-04-Gumps-and-Menus)

## Команды раздела

- [`GetDistance`](#api-getdistance) — `Function`
- [`UO.CalcDir`](#api-uo-calcdir) — `Function`
- [`UO.FindDistance`](#api-uo-finddistance) — `Function`
- [`UO.GetDistance`](#api-uo-getdistance) — `Function`

<a id="api-getdistance"></a>
### `GetDistance`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetDistance(id1: Variant, x2: Variant, y2: Variant) -> Integer
GetDistance(id: Integer) -> Integer
GetDistance(id: String) -> Integer
GetDistance(ObjID: Variant) -> Variant
GetDistance(x1: Integer, y1: Integer, x2: Integer, y2: Integer) -> Integer
```

**Описание**

GetDistance — function, зареєстрований поточним runtime InjectionScript. Параметри: x1: Integer, y1: Integer, x2: Integer, y2: Integer. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 x1; consumed by the registered native delegate in its declared positional order as Integer; ARGUMENT CONTRACT -&gt; position 2 y1; consumed by the registered native delegate in its declared positional order as Integer.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `x1` | `Integer` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as String |
| `y1` | `Integer` | нет | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 2 x2; consumed by the registered native delegate in its declared positional order as Variant |
| `x2` | `Integer` | нет | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 3 y2; consumed by the registered native delegate in its declared positional order as Variant |
| `y2` | `Integer` | нет | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 4 y2; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = UO.GetDistance(1, 1, 1, 1)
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
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetDistance(id: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetDistance(id: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetDistance(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance(id: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Integer`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetDistance"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetDistance`
- `RESULT -> new InjectionValue(bridge.GetDistance(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetDistance(Arg(0)));`
- `ARGUMENT CONTRACT -> position 1 id1; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 x2; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 3 y2; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetDistance(id1: InjectionValue, x2: InjectionValue, y2: InjectionValue)`
- `ARGUMENT CONTRACT -> position 1 x1; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 2 y1; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 3 x2; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 4 y2; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetDistance(x1: Int32, y1: Int32, x2: Int32, y2: Int32)`

</details>

---

<a id="api-uo-calcdir"></a>
### `UO.CalcDir`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.CalcDir(Xfrom: Variant, Yfrom: Variant, Xto: Variant, Yto: Variant) -> Variant
```

**Описание**

UO.CalcDir — function, зареєстрований поточним runtime InjectionScript. Параметри: Xfrom: Variant, Yfrom: Variant, Xto: Variant, Yto: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["CalcDir"]; ARGUMENT -&gt; position 1 Xfrom; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Xfrom` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 Xfrom; read by Arg |
| `Yfrom` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 Yfrom; read by Arg |
| `Xto` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 3 Xto; read by Arg |
| `Yto` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 4 Yto; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.CalcDir(1, 1, 1, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["CalcDir"]`
- `ARGUMENT -> position 1 Xfrom; read by Arg`
- `ARGUMENT -> position 2 Yfrom; read by Arg`
- `ARGUMENT -> position 3 Xto; read by Arg`
- `ARGUMENT -> position 4 Yto; read by Arg`
- `CALL -> InjectionApiUO.CalculateDirection`
- `RESULT -> new InjectionValue(CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3)))`
- `BRANCH LOGIC -> return new InjectionValue(CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3)));`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-finddistance"></a>
### `UO.FindDistance`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.FindDistance() -> Variant
UO.FindDistance(value: Variant) -> Variant
```

**Описание**

UO.FindDistance — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["FindDistance"]; ARGUMENT -&gt; position 1 value; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 arg1; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.FindDistance(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["FindDistance"]`
- `ARGUMENT -> position 1 arg1; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetFindDistance`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetFindDistance()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance()`
- `BRIDGE CONTRACT -> IApiBridge.SetFindDistance`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SetFindDistance(distance: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindDistance(distance: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindDistance(distance: Int32)`
- `RESULT -> InjectionValue.Unit`
- `RESULT -> new InjectionValue(bridge.GetFindDistance())`
- `BRANCH LOGIC -> if (arguments.Length > 0) { bridge.SetFindDistance(Arg(0)); return InjectionValue.Unit; } return new InjectionValue(bridge.GetFindDistance());`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`
- `ARGUMENT -> position 1 value; read by Arg`

</details>

---

<a id="api-uo-getdistance"></a>
### `UO.GetDistance`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetDistance(id1: Variant, x2: Variant, y2: Variant) -> Integer
UO.GetDistance(id: Integer) -> Integer
UO.GetDistance(id: String) -> Integer
UO.GetDistance(ObjID: Variant) -> Variant
UO.GetDistance(x1: Integer, y1: Integer, x2: Integer, y2: Integer) -> Integer
```

**Описание**

GetDistance — function, зареєстрований поточним runtime InjectionScript. Параметри: x1: Integer, y1: Integer, x2: Integer, y2: Integer. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 x1; consumed by the registered native delegate in its declared positional order as Integer; ARGUMENT CONTRACT -&gt; position 2 y1; consumed by the registered native delegate in its declared positional order as Integer.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `x1` | `Integer` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as String |
| `y1` | `Integer` | нет | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 2 x2; consumed by the registered native delegate in its declared positional order as Variant |
| `x2` | `Integer` | нет | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 3 y2; consumed by the registered native delegate in its declared positional order as Variant |
| `y2` | `Integer` | нет | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 4 y2; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = UO.GetDistance(1, 1, 1, 1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetDistance`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetDistance(id: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetDistance(id: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetDistance(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance(id: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Integer`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetDistance"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetDistance`
- `RESULT -> new InjectionValue(bridge.GetDistance(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetDistance(Arg(0)));`
- `ARGUMENT CONTRACT -> position 1 id1; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 x2; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 3 y2; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetDistance(id1: InjectionValue, x2: InjectionValue, y2: InjectionValue)`
- `ARGUMENT CONTRACT -> position 1 x1; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 2 y1; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 3 x2; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 4 y2; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetDistance(x1: Int32, y1: Int32, x2: Int32, y2: Int32)`

</details>

---

