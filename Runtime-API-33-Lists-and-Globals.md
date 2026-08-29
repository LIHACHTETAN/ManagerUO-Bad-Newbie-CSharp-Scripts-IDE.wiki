# Runtime API — Списки и глобальные значения

**Категория Runtime:** Списки й глобальні значення · **Элементов:** 12

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Мир и клиент](Runtime-API-32-World-and-Client) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Тайлы и статика →](Runtime-API-34-Tiles-and-Statics)

## Команды раздела

- [`GetGlobal`](#api-getglobal) — `Function`
- [`UO.ClearBadLocationList`](#api-uo-clearbadlocationlist) — `Function`
- [`UO.ClearBadObjectList`](#api-uo-clearbadobjectlist) — `Function`
- [`UO.GetGlobal`](#api-uo-getglobal) — `Function`
- [`UO.GListClear`](#api-uo-glistclear) — `Command`
- [`UO.GListGet`](#api-uo-glistget) — `Function`
- [`UO.GListPosName`](#api-uo-glistposname) — `Function`
- [`UO.GListPosValue`](#api-uo-glistposvalue) — `Function`
- [`UO.GListSet`](#api-uo-glistset) — `Command`
- [`UO.GListSize`](#api-uo-glistsize) — `Function`
- [`UO.PartyMembersList`](#api-uo-partymemberslist) — `Function`
- [`UO.SetGlobal`](#api-uo-setglobal) — `Function`

<a id="api-getglobal"></a>
### `GetGlobal`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: String | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetGlobal(GlobalRegion: Variant, VarName: Variant) -> Variant
GetGlobal(name: String) -> String
```

**Описание**

GetGlobal — function, зареєстрований поточним runtime InjectionScript. Параметри: GlobalRegion: Variant, VarName: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetGlobal"]; ARGUMENT -&gt; position 1 GlobalRegion; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `GlobalRegion` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as String |
| `VarName` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 VarName; read by Text |

**Пример Yoko Script**

```vb
VAR text = UO.GetGlobal(1, 'savedObject')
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
- `ARGUMENT CONTRACT -> position 1 name; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetGlobal"]`
- `ARGUMENT -> position 1 GlobalRegion; read by Text`
- `ARGUMENT -> position 2 VarName; read by Text`
- `STATE -> InjectionApiState.GlobalVariables`
- `RESULT -> new InjectionValue(state.GlobalVariables.TryGetValue(Text(0) + "\u001F" + Text(1), out string globalValue) ? globalValue : string.Empty)`
- `BRANCH LOGIC -> return new InjectionValue(state.GlobalVariables.TryGetValue(Text(0) + "\u001F" + Text(1), out string globalValue) ? globalValue : string.Empty);`

</details>

---

<a id="api-uo-clearbadlocationlist"></a>
### `UO.ClearBadLocationList`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ClearBadLocationList() -> Variant
```

**Описание**

UO.ClearBadLocationList — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ClearBadLocationList"]; STATE -&gt; InjectionApiState.BadLocations.


**Пример Yoko Script**

```vb
VAR value = UO.ClearBadLocationList()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ClearBadLocationList"]`
- `STATE -> InjectionApiState.BadLocations`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> state.BadLocations.Clear(); return InjectionValue.Unit;`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-clearbadobjectlist"></a>
### `UO.ClearBadObjectList`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ClearBadObjectList() -> Variant
```

**Описание**

UO.ClearBadObjectList — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ClearBadObjectList"]; STATE -&gt; InjectionApiState.BadObjects.


**Пример Yoko Script**

```vb
VAR value = UO.ClearBadObjectList()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ClearBadObjectList"]`
- `STATE -> InjectionApiState.BadObjects`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> state.BadObjects.Clear(); return InjectionValue.Unit;`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-getglobal"></a>
### `UO.GetGlobal`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: String | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetGlobal(GlobalRegion: Variant, VarName: Variant) -> Variant
UO.GetGlobal(name: String) -> String
```

**Описание**

GetGlobal — function, зареєстрований поточним runtime InjectionScript. Параметри: GlobalRegion: Variant, VarName: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetGlobal"]; ARGUMENT -&gt; position 1 GlobalRegion; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `GlobalRegion` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as String |
| `VarName` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 VarName; read by Text |

**Пример Yoko Script**

```vb
VAR text = UO.GetGlobal(1, 'savedObject')
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.State.Globals.GetGlobal`
- `ARGUMENT CONTRACT -> position 1 name; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.State.Globals.GetGlobal`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetGlobal"]`
- `ARGUMENT -> position 1 GlobalRegion; read by Text`
- `ARGUMENT -> position 2 VarName; read by Text`
- `STATE -> InjectionApiState.GlobalVariables`
- `RESULT -> new InjectionValue(state.GlobalVariables.TryGetValue(Text(0) + "\u001F" + Text(1), out string globalValue) ? globalValue : string.Empty)`
- `BRANCH LOGIC -> return new InjectionValue(state.GlobalVariables.TryGetValue(Text(0) + "\u001F" + Text(1), out string globalValue) ? globalValue : string.Empty);`

</details>

---

<a id="api-uo-glistclear"></a>
### `UO.GListClear`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GListClear()
```

**Описание**

UO.GListClear — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.GListClear; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GListClear(); DATA -&gt; InjectionScript runtime state and the persistent Yoko character/profile store.


**Пример Yoko Script**

```vb
UO.GListClear()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GListClear`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GListClear()`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-glistget"></a>
### `UO.GListGet`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GListGet(nameValue: Variant) -> Variant
```

**Описание**

UO.GListGet — function, зареєстрований поточним runtime InjectionScript. Параметри: nameValue: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.GListGet; ARGUMENT CONTRACT -&gt; position 1 nameValue; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GListGet(nameValue: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `nameValue` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 nameValue; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GListGet('savedObject')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GListGet`
- `ARGUMENT CONTRACT -> position 1 nameValue; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GListGet(nameValue: InjectionValue)`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-glistposname"></a>
### `UO.GListPosName`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GListPosName(index: Integer) -> String
```

**Описание**

UO.GListPosName — function, зареєстрований поточним runtime InjectionScript. Параметри: index: Integer. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.GListPosName; ARGUMENT CONTRACT -&gt; position 1 index; consumed by the registered native delegate in its declared positional order as Integer; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GListPosName(index: Int32).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `index` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 1 index; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = UO.GListPosName(1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GListPosName`
- `ARGUMENT CONTRACT -> position 1 index; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GListPosName(index: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-glistposvalue"></a>
### `UO.GListPosValue`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GListPosValue(index: Integer) -> Variant
```

**Описание**

UO.GListPosValue — function, зареєстрований поточним runtime InjectionScript. Параметри: index: Integer. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.GListPosValue; ARGUMENT CONTRACT -&gt; position 1 index; consumed by the registered native delegate in its declared positional order as Integer; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GListPosValue(index: Int32).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `index` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 1 index; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR value = UO.GListPosValue(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GListPosValue`
- `ARGUMENT CONTRACT -> position 1 index; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GListPosValue(index: Int32)`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-glistset"></a>
### `UO.GListSet`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GListSet(nameValue: Variant, value: Variant)
```

**Описание**

UO.GListSet — command, зареєстрований поточним runtime InjectionScript. Параметри: nameValue: Variant, value: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.GListSet; ARGUMENT CONTRACT -&gt; position 1 nameValue; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 value; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `nameValue` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 nameValue; consumed by the registered native delegate in its declared positional order as Variant |
| `value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 2 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
UO.GListSet('savedObject', 1)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GListSet`
- `ARGUMENT CONTRACT -> position 1 nameValue; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GListSet(nameValue: InjectionValue, value: InjectionValue)`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-glistsize"></a>
### `UO.GListSize`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GListSize() -> Integer
```

**Описание**

UO.GListSize — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.GListSize; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GListSize(); DATA -&gt; InjectionScript runtime state and the persistent Yoko character/profile store.


**Пример Yoko Script**

```vb
VAR value = UO.GListSize()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GListSize`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GListSize()`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-partymemberslist"></a>
### `UO.PartyMembersList`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.PartyMembersList() -> Variant
```

**Описание**

UO.PartyMembersList — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["PartyMembersList"]; BRIDGE CONTRACT -&gt; IApiBridge.PartyMembersList.


**Пример Yoko Script**

```vb
VAR value = UO.PartyMembersList()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["PartyMembersList"]`
- `BRIDGE CONTRACT -> IApiBridge.PartyMembersList`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.PartyMembersList()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyMembersList()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyMembersList()`
- `RESULT -> new InjectionValue(bridge.PartyMembersList().Select(serial => new InjectionValue(serial)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.PartyMembersList().Select(serial => new InjectionValue(serial)).ToArray());`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-setglobal"></a>
### `UO.SetGlobal`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Unit | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetGlobal(GlobalRegion: Variant, VarName: Variant, VarValue: Variant) -> Variant
UO.SetGlobal(name: String, value: Decimal)
UO.SetGlobal(name: String, value: Integer)
UO.SetGlobal(name: String, value: String)
```

**Описание**

UO.SetGlobal — function, зареєстрований поточним runtime InjectionScript. Параметри: GlobalRegion: Variant, VarName: Variant, VarValue: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["SetGlobal"]; ARGUMENT -&gt; position 1 GlobalRegion; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `GlobalRegion` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as String |
| `VarName` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 2 value; consumed by the registered native delegate in its declared positional order as String |
| `VarValue` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 3 VarValue; read by Text |

**Пример Yoko Script**

```vb
VAR text = UO.SetGlobal(1, 'savedObject', 1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.State.Globals.SetGlobal`
- `ARGUMENT CONTRACT -> position 1 name; consumed by the registered native delegate in its declared positional order as String`
- `ARGUMENT CONTRACT -> position 2 value; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.State.Globals.SetGlobal`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`
- `ARGUMENT CONTRACT -> position 2 value; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 2 value; consumed by the registered native delegate in its declared positional order as Decimal`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["SetGlobal"]`
- `ARGUMENT -> position 1 GlobalRegion; read by Text`
- `ARGUMENT -> position 2 VarName; read by Text`
- `ARGUMENT -> position 3 VarValue; read by Text`
- `STATE -> InjectionApiState.GlobalVariables`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> state.GlobalVariables[Text(0) + "\u001F" + Text(1)] = Text(2); return InjectionValue.Unit;`

</details>

---

