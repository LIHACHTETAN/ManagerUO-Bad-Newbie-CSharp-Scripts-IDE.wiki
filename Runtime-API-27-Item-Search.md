# Runtime API — Поиск предметов

**Категория Runtime:** Пошук предметів · **Элементов:** 16

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Поиск персонажей](Runtime-API-26-Mobile-Search) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Флаги состояния →](Runtime-API-28-State-Flags)

## Команды раздела

- [`GetFindedList`](#api-getfindedlist) — `Function`
- [`UO.AddFindList`](#api-uo-addfindlist) — `Command`
- [`UO.ClearFindList`](#api-uo-clearfindlist) — `Command`
- [`UO.DeleteFindList`](#api-uo-deletefindlist) — `Command`
- [`UO.FindAtCoord`](#api-uo-findatcoord) — `Function`
- [`UO.FindCount`](#api-uo-findcount) — `Function`
- [`UO.FindFullQuantity`](#api-uo-findfullquantity) — `Function`
- [`UO.FindList`](#api-uo-findlist) — `Function`
- [`UO.FindMan`](#api-uo-findman) — `Command`
- [`UO.FindNotoriety`](#api-uo-findnotoriety) — `Function`
- [`UO.FindQuantity`](#api-uo-findquantity) — `Function`
- [`UO.FindType`](#api-uo-findtype) — `Function`
- [`UO.FindTypeEx`](#api-uo-findtypeex) — `Function`
- [`UO.FindVertical`](#api-uo-findvertical) — `Function`
- [`UO.GetFindedList`](#api-uo-getfindedlist) — `Function`
- [`UO.InfoFindList`](#api-uo-infofindlist) — `Command`

<a id="api-getfindedlist"></a>
### `GetFindedList`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetFindedList(UserList: Variant) -> Variant
```

**Описание**

GetFindedList — function, зареєстрований поточним runtime InjectionScript. Параметри: UserList: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetFindedList"]; IGNORED ARGUMENT -&gt; position 1 UserList; accepted by this overload but not consumed by its current runtime branch.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `UserList` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | IGNORED ARGUMENT -&gt; position 1 UserList; accepted by this overload but not consumed by its current runtime branch |

**Пример Yoko Script**

```vb
VAR value = UO.GetFindedList(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetFindedList"]`
- `IGNORED ARGUMENT -> position 1 UserList; accepted by this overload but not consumed by its current runtime branch`
- `BRIDGE CONTRACT -> IApiBridge.GetFoundItems`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetFoundItems()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems()`
- `RESULT -> new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray());`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-addfindlist"></a>
### `UO.AddFindList`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.AddFindList(list: Variant, type: Variant)
UO.AddFindList(list: Variant, type: Variant, color: Variant)
```

**Описание**

UO.AddFindList — command, зареєстрований поточним runtime InjectionScript. Параметри: list: Variant, type: Variant, color: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["AddFindList"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `list` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 list: consumed by the AddFindList branch |
| `type` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 2 type: consumed by the AddFindList branch |
| `color` | `Variant` | нет | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT -&gt; position 3 color: consumed by the AddFindList branch |

**Пример Yoko Script**

```vb
UO.AddFindList(1, 0x0F43, -1)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["AddFindList"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 list: consumed by the AddFindList branch`
- `ARGUMENT -> position 2 type: consumed by the AddFindList branch`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`
- `ARGUMENT -> position 3 color: consumed by the AddFindList branch`

</details>

---

<a id="api-uo-clearfindlist"></a>
### `UO.ClearFindList`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ClearFindList()
UO.ClearFindList(list: Variant)
```

**Описание**

UO.ClearFindList — command, зареєстрований поточним runtime InjectionScript. Параметри: list: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["ClearFindList"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `list` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 list: consumed by the ClearFindList branch |

**Пример Yoko Script**

```vb
UO.ClearFindList(1)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["ClearFindList"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`
- `ARGUMENT -> position 1 list: consumed by the ClearFindList branch`

</details>

---

<a id="api-uo-deletefindlist"></a>
### `UO.DeleteFindList`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.DeleteFindList(list: Variant)
UO.DeleteFindList(list: Variant, type: Variant)
UO.DeleteFindList(list: Variant, type: Variant, color: Variant)
```

**Описание**

UO.DeleteFindList — command, зареєстрований поточним runtime InjectionScript. Параметри: list: Variant, type: Variant, color: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["DeleteFindList"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `list` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 list: consumed by the DeleteFindList branch |
| `type` | `Variant` | нет | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 2 type: consumed by the DeleteFindList branch |
| `color` | `Variant` | нет | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT -&gt; position 3 color: consumed by the DeleteFindList branch |

**Пример Yoko Script**

```vb
UO.DeleteFindList(1, 0x0F43, -1)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["DeleteFindList"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 list: consumed by the DeleteFindList branch`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`
- `ARGUMENT -> position 2 type: consumed by the DeleteFindList branch`
- `ARGUMENT -> position 3 color: consumed by the DeleteFindList branch`

</details>

---

<a id="api-uo-findatcoord"></a>
### `UO.FindAtCoord`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.FindAtCoord(X: Variant, Y: Variant) -> Variant
```

**Описание**

UO.FindAtCoord — function, зареєстрований поточним runtime InjectionScript. Параметри: X: Variant, Y: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["FindAtCoord"]; ARGUMENT -&gt; position 1 X; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `X` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 X; read by Arg |
| `Y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 Y; read by Arg |

**Пример Yoko Script**

```vb
VAR serial = UO.FindAtCoord(UO.GetX(self), UO.GetY(self))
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
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["FindAtCoord"]`
- `ARGUMENT -> position 1 X; read by Arg`
- `ARGUMENT -> position 2 Y; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.FindAtCoord`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.FindAtCoord(x: Int32, y: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindAtCoord(x: Int32, y: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindAtCoord(x: Int32, y: Int32)`
- `RESULT -> new InjectionValue(bridge.FindAtCoord(Arg(0), Arg(1)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.FindAtCoord(Arg(0), Arg(1)));`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-findcount"></a>
### `UO.FindCount`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.FindCount() -> Integer
UO.FindCount(ignoredParam1: Integer) -> Integer
UO.FindCount(ignoredParam1: Integer, ignoredParam2: Integer) -> Integer
UO.FindCount(ignoredParam1: Integer, ignoredParam2: Integer, ignoredParam3: Integer) -> Integer
UO.FindCount(ignoredParam1: String) -> Integer
UO.FindCount(ignoredParam1: String, ignoredParam2: String) -> Integer
UO.FindCount(ignoredParam1: String, ignoredParam2: String, ignoredParam3: String) -> Integer
```

**Описание**

UO.FindCount — function, зареєстрований поточним runtime InjectionScript. Параметри: ignoredParam1: Integer, ignoredParam2: Integer, ignoredParam3: Integer. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.&lt;Register&gt;b__29_15; ARGUMENT CONTRACT -&gt; position 1 ignoredParam1; consumed by the registered native delegate in its declared positional order as Integer; ARGUMENT CONTRACT -&gt; position 2 ignoredParam2; consumed by the registered native delegate in its declared positional order as Integer.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ignoredParam1` | `Integer` | нет | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 1 ignoredParam1; consumed by the registered native delegate in its declared positional order as String |
| `ignoredParam2` | `Integer` | нет | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 2 ignoredParam2; consumed by the registered native delegate in its declared positional order as String |
| `ignoredParam3` | `Integer` | нет | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 3 ignoredParam3; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.FindCount(1, 1, 1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.FindCount`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.FindCount()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.FindCount()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindCount()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindCount()`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.<Register>b__29_10`
- `ARGUMENT CONTRACT -> position 1 ignoredParam1; consumed by the registered native delegate in its declared positional order as String`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.<Register>b__29_13`
- `ARGUMENT CONTRACT -> position 1 ignoredParam1; consumed by the registered native delegate in its declared positional order as Integer`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.<Register>b__29_11`
- `ARGUMENT CONTRACT -> position 2 ignoredParam2; consumed by the registered native delegate in its declared positional order as String`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.<Register>b__29_14`
- `ARGUMENT CONTRACT -> position 2 ignoredParam2; consumed by the registered native delegate in its declared positional order as Integer`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.<Register>b__29_12`
- `ARGUMENT CONTRACT -> position 3 ignoredParam3; consumed by the registered native delegate in its declared positional order as String`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.<Register>b__29_15`
- `ARGUMENT CONTRACT -> position 3 ignoredParam3; consumed by the registered native delegate in its declared positional order as Integer`

</details>

---

<a id="api-uo-findfullquantity"></a>
### `UO.FindFullQuantity`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.FindFullQuantity() -> Variant
```

**Описание**

UO.FindFullQuantity — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["FindFullQuantity"]; BRIDGE CONTRACT -&gt; IApiBridge.FindFullQuantity.


**Пример Yoko Script**

```vb
VAR value = UO.FindFullQuantity()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["FindFullQuantity"]`
- `BRIDGE CONTRACT -> IApiBridge.FindFullQuantity`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.FindFullQuantity()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindFullQuantity()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindFullQuantity()`
- `RESULT -> new InjectionValue(bridge.FindFullQuantity())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.FindFullQuantity());`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-findlist"></a>
### `UO.FindList`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.FindList(list: Variant) -> String
UO.FindList(list: Variant, container: Variant) -> String
UO.FindList(list: Variant, container: Variant, distance: Variant) -> String
UO.FindList(list: Variant, container: Variant, distance: Variant, notoriety: Variant) -> String
UO.FindList(list: Variant, container: Variant, distance: Variant, notoriety: Variant, nearest: Variant) -> String
```

**Описание**

UO.FindList — function, зареєстрований поточним runtime InjectionScript. Параметри: list: Variant, container: Variant, distance: Variant, notoriety: Variant, nearest: Variant. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.FindList; ARGUMENT CONTRACT -&gt; position 1 list; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 container; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `list` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 list; consumed by the registered native delegate in its declared positional order as Variant |
| `container` | `Variant` | нет | — | backpack \| ground \| self \| saved object name \| hexadecimal or decimal serial \| -1 | ARGUMENT CONTRACT -&gt; position 2 container; consumed by the registered native delegate in its declared positional order as Variant |
| `distance` | `Variant` | нет | — | non-negative tile distance; 0 means exact position where supported | ARGUMENT CONTRACT -&gt; position 3 distance; consumed by the registered native delegate in its declared positional order as Variant |
| `notoriety` | `Variant` | нет | — | 0=Unknown \| 1=Innocent/blue \| 2=Ally/green \| 3=Attackable/grey \| 4=Criminal/grey \| 5=Enemy/orange \| 6=Murderer/red \| 7=Invulnerable/yellow | ARGUMENT CONTRACT -&gt; position 4 notoriety; consumed by the registered native delegate in its declared positional order as Variant |
| `nearest` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 5 nearest; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR serial = UO.FindList(1, backpack, -1, 1, 1)
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.FindList`
- `ARGUMENT CONTRACT -> position 1 list; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.FindList(list: InjectionValue)`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`
- `ARGUMENT CONTRACT -> position 2 container; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.FindList(list: InjectionValue, container: InjectionValue)`
- `ARGUMENT CONTRACT -> position 3 distance; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.FindList(list: InjectionValue, container: InjectionValue, distance: InjectionValue)`
- `ARGUMENT CONTRACT -> position 4 notoriety; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.FindList(list: InjectionValue, container: InjectionValue, distance: InjectionValue, notoriety: InjectionValue)`
- `ARGUMENT CONTRACT -> position 5 nearest; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.FindList(list: InjectionValue, container: InjectionValue, distance: InjectionValue, notoriety: InjectionValue, nearest: InjectionValue)`

</details>

---

<a id="api-uo-findman"></a>
### `UO.FindMan`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.FindMan()
UO.FindMan(savedName: Variant)
```

**Описание**

UO.FindMan — command, зареєстрований поточним runtime InjectionScript. Параметри: savedName: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["FindMan"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `savedName` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 savedName: consumed by the FindMan branch |

**Пример Yoko Script**

```vb
VAR serial = UO.FindMan('savedObject')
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
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["FindMan"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`
- `ARGUMENT -> position 1 savedName: consumed by the FindMan branch`

</details>

---

<a id="api-uo-findnotoriety"></a>
### `UO.FindNotoriety`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.FindNotoriety(ObjType: Variant, Notoriety: Variant) -> Variant
```

**Описание**

UO.FindNotoriety — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjType: Variant, Notoriety: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["FindNotoriety"]; ARGUMENT -&gt; position 1 ObjType; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjType` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 1 ObjType; read by Arg |
| `Notoriety` | `Variant` | да | — | 0=Unknown \| 1=Innocent/blue \| 2=Ally/green \| 3=Attackable/grey \| 4=Criminal/grey \| 5=Enemy/orange \| 6=Murderer/red \| 7=Invulnerable/yellow | ARGUMENT -&gt; position 2 Notoriety; read by Arg |

**Пример Yoko Script**

```vb
VAR serial = UO.FindNotoriety(0x0F43, 1)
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
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["FindNotoriety"]`
- `ARGUMENT -> position 1 ObjType; read by Arg`
- `ARGUMENT -> position 2 Notoriety; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.FindNotoriety`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.FindNotoriety(type: Int32, notoriety: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindNotoriety(type: Int32, notoriety: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindNotoriety(type: Int32, notoriety: Int32)`
- `RESULT -> new InjectionValue(bridge.FindNotoriety(Arg(0), Arg(1)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.FindNotoriety(Arg(0), Arg(1)));`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-findquantity"></a>
### `UO.FindQuantity`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.FindQuantity() -> Variant
```

**Описание**

UO.FindQuantity — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["FindQuantity"]; BRIDGE CONTRACT -&gt; IApiBridge.FindQuantity.


**Пример Yoko Script**

```vb
VAR value = UO.FindQuantity()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["FindQuantity"]`
- `BRIDGE CONTRACT -> IApiBridge.FindQuantity`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.FindQuantity()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindQuantity()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindQuantity()`
- `RESULT -> new InjectionValue(bridge.FindQuantity())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.FindQuantity());`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-findtype"></a>
### `UO.FindType`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.FindType(type: Variant) -> String
UO.FindType(type: Variant, color: Variant) -> String
UO.FindType(type: Variant, color: Variant, container: Variant) -> String
UO.FindType(type: Variant, color: Variant, container: Variant, range: Variant) -> String
UO.FindType(type: Variant, color: Variant, container: Variant, range: Variant, recursive: Variant) -> String
```

**Описание**

UO.FindType — function, зареєстрований поточним runtime InjectionScript. Параметри: type: Variant, color: Variant, container: Variant, range: Variant, recursive: Variant. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.FindType; ARGUMENT CONTRACT -&gt; position 1 type; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 color; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `type` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT CONTRACT -&gt; position 1 type; consumed by the registered native delegate in its declared positional order as Variant |
| `color` | `Variant` | нет | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT CONTRACT -&gt; position 2 color; consumed by the registered native delegate in its declared positional order as Variant |
| `container` | `Variant` | нет | — | backpack \| ground \| self \| saved object name \| hexadecimal or decimal serial \| -1 | ARGUMENT CONTRACT -&gt; position 3 container; consumed by the registered native delegate in its declared positional order as Variant |
| `range` | `Variant` | нет | — | non-negative tile distance; 0 means exact position where supported | ARGUMENT CONTRACT -&gt; position 4 range; consumed by the registered native delegate in its declared positional order as Variant |
| `recursive` | `Variant` | нет | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | ARGUMENT CONTRACT -&gt; position 5 recursive; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR axe = UO.FindType(0x0F43, -1, backpack, -1, TRUE)
IF axe <> 0 THEN
    UO.Print('Object found: ' + CStr(axe))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.FindType`
- `ARGUMENT CONTRACT -> position 1 type; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.FindType(type: InjectionValue)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.FindType(type: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.FindType(type: Int32, color: Int32, containerId: Int32, range: Int32, recursive: Boolean)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType(type: Int32, color: Int32, containerId: Int32, range: Int32, recursive: Boolean)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType(type: Int32, color: Int32, containerId: Int32, range: Int32, recursive: Boolean)`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`
- `ARGUMENT CONTRACT -> position 2 color; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.FindType(type: InjectionValue, color: InjectionValue)`
- `ARGUMENT CONTRACT -> position 3 container; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.FindType(type: InjectionValue, color: InjectionValue, container: InjectionValue)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.FindType(type: Int32, color: Int32, containerId: Int32)`
- `ARGUMENT CONTRACT -> position 4 range; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.FindType(type: InjectionValue, color: InjectionValue, container: InjectionValue, range: InjectionValue)`
- `ARGUMENT CONTRACT -> position 5 recursive; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.FindType(type: InjectionValue, color: InjectionValue, container: InjectionValue, range: InjectionValue, recursive: InjectionValue)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.FindType(type: Int32, color: Int32, containerId: Int32, range: Int32, recursive: Boolean)`

</details>

---

<a id="api-uo-findtypeex"></a>
### `UO.FindTypeEx`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.FindTypeEx(ObjType: Variant, Color: Variant, Container: Variant, InSub: Variant) -> Variant
```

**Описание**

UO.FindTypeEx — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjType: Variant, Color: Variant, Container: Variant, InSub: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["FindTypeEx"]; ARGUMENT -&gt; position 1 ObjType; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjType` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 1 ObjType; read by Arg |
| `Color` | `Variant` | да | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT -&gt; position 2 Color; read by Arg |
| `Container` | `Variant` | да | — | backpack \| ground \| self \| saved object name \| hexadecimal or decimal serial \| -1 | ARGUMENT -&gt; position 3 Container; read by StealthContainer |
| `InSub` | `Variant` | да | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | ARGUMENT -&gt; position 4 InSub; read by Arg |

**Пример Yoko Script**

```vb
VAR serial = UO.FindTypeEx(0x0F43, -1, backpack, TRUE)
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
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["FindTypeEx"]`
- `ARGUMENT -> position 1 ObjType; read by Arg`
- `ARGUMENT -> position 2 Color; read by Arg`
- `ARGUMENT -> position 3 Container; read by StealthContainer`
- `ARGUMENT -> position 4 InSub; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.FindType`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.FindType(type: Int32, color: Int32, containerId: Int32, range: Int32, recursive: Boolean)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType(type: Int32, color: Int32, containerId: Int32, range: Int32, recursive: Boolean)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType(type: Int32, color: Int32, containerId: Int32, range: Int32, recursive: Boolean)`
- `RESULT -> new InjectionValue(bridge.FindType(Arg(0), Arg(1), StealthContainer(2), -1, Arg(3) != 0))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.FindType(Arg(0), Arg(1), StealthContainer(2), -1, Arg(3) != 0));`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-findvertical"></a>
### `UO.FindVertical`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.FindVertical() -> Variant
UO.FindVertical(value: Variant) -> Variant
```

**Описание**

UO.FindVertical — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["FindVertical"]; ARGUMENT -&gt; position 1 value; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 arg1; read by Arg |

**Пример Yoko Script**

```vb
VAR serial = UO.FindVertical(1)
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
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["FindVertical"]`
- `ARGUMENT -> position 1 arg1; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetFindVertical`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetFindVertical()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical()`
- `BRIDGE CONTRACT -> IApiBridge.SetFindVertical`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SetFindVertical(distance: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindVertical(distance: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindVertical(distance: Int32)`
- `RESULT -> InjectionValue.Unit`
- `RESULT -> new InjectionValue(bridge.GetFindVertical())`
- `BRANCH LOGIC -> if (arguments.Length > 0) { bridge.SetFindVertical(Arg(0)); return InjectionValue.Unit; } return new InjectionValue(bridge.GetFindVertical());`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`
- `ARGUMENT -> position 1 value; read by Arg`

</details>

---

<a id="api-uo-getfindedlist"></a>
### `UO.GetFindedList`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetFindedList(UserList: Variant) -> Variant
```

**Описание**

GetFindedList — function, зареєстрований поточним runtime InjectionScript. Параметри: UserList: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetFindedList"]; IGNORED ARGUMENT -&gt; position 1 UserList; accepted by this overload but not consumed by its current runtime branch.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `UserList` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | IGNORED ARGUMENT -&gt; position 1 UserList; accepted by this overload but not consumed by its current runtime branch |

**Пример Yoko Script**

```vb
VAR value = UO.GetFindedList(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetFindedList"]`
- `IGNORED ARGUMENT -> position 1 UserList; accepted by this overload but not consumed by its current runtime branch`
- `BRIDGE CONTRACT -> IApiBridge.GetFoundItems`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetFoundItems()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems()`
- `RESULT -> new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray());`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-infofindlist"></a>
### `UO.InfoFindList`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.InfoFindList()
```

**Описание**

UO.InfoFindList — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["InfoFindList"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.


**Пример Yoko Script**

```vb
UO.InfoFindList()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["InfoFindList"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

