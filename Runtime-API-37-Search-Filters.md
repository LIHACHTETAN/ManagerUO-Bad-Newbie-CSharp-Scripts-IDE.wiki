# Runtime API — Фильтры поиска

**Категория Runtime:** Фільтри пошуку · **Элементов:** 16

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Файлы](Runtime-API-36-Files) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Характеристики персонажа →](Runtime-API-38-Character-Stats)

## Команды раздела

- [`GetIgnoreList`](#api-getignorelist) — `Function`
- [`UO.AddChatUserIgnore`](#api-uo-addchatuserignore) — `Function`
- [`UO.AddGumpIgnoreByID`](#api-uo-addgumpignorebyid) — `Function`
- [`UO.AddGumpIgnoreBySerial`](#api-uo-addgumpignorebyserial) — `Function`
- [`UO.AddIgnoreList`](#api-uo-addignorelist) — `Command`
- [`UO.AddJournalIgnore`](#api-uo-addjournalignore) — `Function`
- [`UO.ClearChatUserIgnore`](#api-uo-clearchatuserignore) — `Function`
- [`UO.ClearGumpsIgnore`](#api-uo-cleargumpsignore) — `Function`
- [`UO.ClearIgnoreList`](#api-uo-clearignorelist) — `Command`
- [`UO.ClearJournalIgnore`](#api-uo-clearjournalignore) — `Function`
- [`UO.DeleteIgnoreList`](#api-uo-deleteignorelist) — `Command`
- [`UO.GetIgnoreList`](#api-uo-getignorelist) — `Function`
- [`UO.Ignore`](#api-uo-ignore) — `Command`
- [`UO.IgnoreOff`](#api-uo-ignoreoff) — `Function`
- [`UO.IgnoreReset`](#api-uo-ignorereset) — `Command`
- [`UO.SelectIgnoreList`](#api-uo-selectignorelist) — `Command`

<a id="api-getignorelist"></a>
### `GetIgnoreList`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetIgnoreList() -> Variant
```

**Описание**

GetIgnoreList — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetIgnoreList"]; BRIDGE CONTRACT -&gt; IApiBridge.GetIgnoreList.


**Пример Yoko Script**

```vb
VAR value = UO.GetIgnoreList()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetIgnoreList"]`
- `BRIDGE CONTRACT -> IApiBridge.GetIgnoreList`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetIgnoreList()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList()`
- `RESULT -> new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray());`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-addchatuserignore"></a>
### `UO.AddChatUserIgnore`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.AddChatUserIgnore(UserName: Variant) -> Variant
```

**Описание**

UO.AddChatUserIgnore — function, зареєстрований поточним runtime InjectionScript. Параметри: UserName: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["AddChatUserIgnore"]; ARGUMENT -&gt; position 1 UserName; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `UserName` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 UserName; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.AddChatUserIgnore('savedObject')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["AddChatUserIgnore"]`
- `ARGUMENT -> position 1 UserName; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.AddChatUserIgnore`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.AddChatUserIgnore(name: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddChatUserIgnore(name: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddChatUserIgnore(name: String)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.AddChatUserIgnore(Text(0)); return InjectionValue.Unit;`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-addgumpignorebyid"></a>
### `UO.AddGumpIgnoreByID`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.AddGumpIgnoreByID(ID: Variant) -> Variant
```

**Описание**

UO.AddGumpIgnoreByID — function, зареєстрований поточним runtime InjectionScript. Параметри: ID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["AddGumpIgnoreByID"]; ARGUMENT -&gt; position 1 ID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ID; read by Arg |

**Пример Yoko Script**

```vb
VAR serial = UO.AddGumpIgnoreByID(self)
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
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["AddGumpIgnoreByID"]`
- `ARGUMENT -> position 1 ID; read by Arg`
- `STATE -> InjectionApiState.IgnoredGumpIds`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> state.IgnoredGumpIds.Add(Arg(0)); return InjectionValue.Unit;`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-addgumpignorebyserial"></a>
### `UO.AddGumpIgnoreBySerial`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.AddGumpIgnoreBySerial(Serial: Variant) -> Variant
```

**Описание**

UO.AddGumpIgnoreBySerial — function, зареєстрований поточним runtime InjectionScript. Параметри: Serial: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["AddGumpIgnoreBySerial"]; ARGUMENT -&gt; position 1 Serial; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Serial` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 Serial; read by Arg |

**Пример Yoko Script**

```vb
VAR serial = UO.AddGumpIgnoreBySerial(self)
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
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["AddGumpIgnoreBySerial"]`
- `ARGUMENT -> position 1 Serial; read by Arg`
- `STATE -> InjectionApiState.IgnoredGumpSerials`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> state.IgnoredGumpSerials.Add(Arg(0)); return InjectionValue.Unit;`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-addignorelist"></a>
### `UO.AddIgnoreList`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.AddIgnoreList(list: Variant, type: Variant)
UO.AddIgnoreList(list: Variant, type: Variant, color: Variant)
```

**Описание**

UO.AddIgnoreList — command, зареєстрований поточним runtime InjectionScript. Параметри: list: Variant, type: Variant, color: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["AddIgnoreList"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `list` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 list: consumed by the AddIgnoreList branch |
| `type` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 2 type: consumed by the AddIgnoreList branch |
| `color` | `Variant` | нет | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT -&gt; position 3 color: consumed by the AddIgnoreList branch |

**Пример Yoko Script**

```vb
UO.AddIgnoreList(1, 0x0F43, -1)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["AddIgnoreList"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 list: consumed by the AddIgnoreList branch`
- `ARGUMENT -> position 2 type: consumed by the AddIgnoreList branch`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`
- `ARGUMENT -> position 3 color: consumed by the AddIgnoreList branch`

</details>

---

<a id="api-uo-addjournalignore"></a>
### `UO.AddJournalIgnore`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.AddJournalIgnore(Str: Variant) -> Variant
```

**Описание**

UO.AddJournalIgnore — function, зареєстрований поточним runtime InjectionScript. Параметри: Str: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["AddJournalIgnore"]; ARGUMENT -&gt; position 1 Str; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Str` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 Str; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.AddJournalIgnore(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["AddJournalIgnore"]`
- `ARGUMENT -> position 1 Str; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.AddJournalIgnore`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.AddJournalIgnore(text: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddJournalIgnore(text: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddJournalIgnore(text: String)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.AddJournalIgnore(Text(0)); return InjectionValue.Unit;`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-clearchatuserignore"></a>
### `UO.ClearChatUserIgnore`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ClearChatUserIgnore() -> Variant
```

**Описание**

UO.ClearChatUserIgnore — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ClearChatUserIgnore"]; BRIDGE CONTRACT -&gt; IApiBridge.ClearChatUserIgnore.


**Пример Yoko Script**

```vb
VAR value = UO.ClearChatUserIgnore()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ClearChatUserIgnore"]`
- `BRIDGE CONTRACT -> IApiBridge.ClearChatUserIgnore`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ClearChatUserIgnore()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearChatUserIgnore()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearChatUserIgnore()`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.ClearChatUserIgnore(); return InjectionValue.Unit;`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-cleargumpsignore"></a>
### `UO.ClearGumpsIgnore`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ClearGumpsIgnore() -> Variant
```

**Описание**

UO.ClearGumpsIgnore — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ClearGumpsIgnore"]; STATE -&gt; InjectionApiState.IgnoredGumpIds.


**Пример Yoko Script**

```vb
VAR value = UO.ClearGumpsIgnore()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ClearGumpsIgnore"]`
- `STATE -> InjectionApiState.IgnoredGumpIds`
- `STATE -> InjectionApiState.IgnoredGumpSerials`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> state.IgnoredGumpIds.Clear(); state.IgnoredGumpSerials.Clear(); return InjectionValue.Unit;`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-clearignorelist"></a>
### `UO.ClearIgnoreList`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ClearIgnoreList()
UO.ClearIgnoreList(list: Variant)
```

**Описание**

UO.ClearIgnoreList — command, зареєстрований поточним runtime InjectionScript. Параметри: list: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["ClearIgnoreList"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `list` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 list: consumed by the ClearIgnoreList branch |

**Пример Yoko Script**

```vb
UO.ClearIgnoreList(1)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["ClearIgnoreList"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`
- `ARGUMENT -> position 1 list: consumed by the ClearIgnoreList branch`

</details>

---

<a id="api-uo-clearjournalignore"></a>
### `UO.ClearJournalIgnore`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ClearJournalIgnore() -> Variant
```

**Описание**

UO.ClearJournalIgnore — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ClearJournalIgnore"]; BRIDGE CONTRACT -&gt; IApiBridge.ClearJournalIgnore.


**Пример Yoko Script**

```vb
VAR value = UO.ClearJournalIgnore()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ClearJournalIgnore"]`
- `BRIDGE CONTRACT -> IApiBridge.ClearJournalIgnore`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ClearJournalIgnore()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearJournalIgnore()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearJournalIgnore()`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.ClearJournalIgnore(); return InjectionValue.Unit;`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-deleteignorelist"></a>
### `UO.DeleteIgnoreList`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.DeleteIgnoreList(list: Variant)
UO.DeleteIgnoreList(list: Variant, type: Variant)
UO.DeleteIgnoreList(list: Variant, type: Variant, color: Variant)
```

**Описание**

UO.DeleteIgnoreList — command, зареєстрований поточним runtime InjectionScript. Параметри: list: Variant, type: Variant, color: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["DeleteIgnoreList"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `list` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 list: consumed by the DeleteIgnoreList branch |
| `type` | `Variant` | нет | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 2 type: consumed by the DeleteIgnoreList branch |
| `color` | `Variant` | нет | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT -&gt; position 3 color: consumed by the DeleteIgnoreList branch |

**Пример Yoko Script**

```vb
UO.DeleteIgnoreList(1, 0x0F43, -1)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["DeleteIgnoreList"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 list: consumed by the DeleteIgnoreList branch`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`
- `ARGUMENT -> position 2 type: consumed by the DeleteIgnoreList branch`
- `ARGUMENT -> position 3 color: consumed by the DeleteIgnoreList branch`

</details>

---

<a id="api-uo-getignorelist"></a>
### `UO.GetIgnoreList`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetIgnoreList() -> Variant
```

**Описание**

GetIgnoreList — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetIgnoreList"]; BRIDGE CONTRACT -&gt; IApiBridge.GetIgnoreList.


**Пример Yoko Script**

```vb
VAR value = UO.GetIgnoreList()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetIgnoreList"]`
- `BRIDGE CONTRACT -> IApiBridge.GetIgnoreList`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetIgnoreList()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList()`
- `RESULT -> new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray());`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-ignore"></a>
### `UO.Ignore`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Unit | Variant`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Ignore(id: Integer)
UO.Ignore(id: String)
UO.Ignore(id: Variant, stateValue: Variant)
UO.Ignore(ObjID: Variant) -> Variant
```

**Описание**

UO.Ignore — command, зареєстрований поточним runtime InjectionScript. Параметри: id: Variant, stateValue: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Ignore; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 stateValue; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Integer |
| `stateValue` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 2 stateValue; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
UO.Ignore(self, all)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Ignore`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Ignore(id: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Ignore(id: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Ignore(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Ignore(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Ignore(id: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Ignore"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.Ignore`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.Ignore(Arg(0)); return InjectionValue.Unit;`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 stateValue; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Ignore(id: InjectionValue, stateValue: InjectionValue)`

</details>

---

<a id="api-uo-ignoreoff"></a>
### `UO.IgnoreOff`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IgnoreOff(ObjID: Variant) -> Variant
```

**Описание**

UO.IgnoreOff — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["IgnoreOff"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.IgnoreOff(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["IgnoreOff"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.Unignore`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Unignore(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unignore(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unignore(id: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.Unignore(Arg(0)); return InjectionValue.Unit;`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-ignorereset"></a>
### `UO.IgnoreReset`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IgnoreReset()
```

**Описание**

UO.IgnoreReset — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.IgnoreReset; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.IgnoreReset(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.IgnoreReset().


**Пример Yoko Script**

```vb
UO.IgnoreReset()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.IgnoreReset`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.IgnoreReset()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.IgnoreReset()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IgnoreReset()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IgnoreReset()`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-selectignorelist"></a>
### `UO.SelectIgnoreList`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SelectIgnoreList(list: Variant)
```

**Описание**

UO.SelectIgnoreList — command, зареєстрований поточним runtime InjectionScript. Параметри: list: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["SelectIgnoreList"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `list` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 list: consumed by the SelectIgnoreList branch |

**Пример Yoko Script**

```vb
UO.SelectIgnoreList(1)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["SelectIgnoreList"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 list: consumed by the SelectIgnoreList branch`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

