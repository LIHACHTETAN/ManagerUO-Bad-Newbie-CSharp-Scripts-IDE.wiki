# Runtime API — Навыки

**Категория Runtime:** Навички · **Элементов:** 13

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Речь в игровом мире](Runtime-API-17-World-Speech) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Настройки движения →](Runtime-API-19-Movement-Settings)

## Команды раздела

- [`GetSkillCap`](#api-getskillcap) — `Function`
- [`GetSkillCurrentValue`](#api-getskillcurrentvalue) — `Function`
- [`GetSkillLockState`](#api-getskilllockstate) — `Function`
- [`GetSkillValue`](#api-getskillvalue) — `Function`
- [`UO.GetSkillCap`](#api-uo-getskillcap) — `Function`
- [`UO.GetSkillCurrentValue`](#api-uo-getskillcurrentvalue) — `Function`
- [`UO.GetSkillLockState`](#api-uo-getskilllockstate) — `Function`
- [`UO.GetSkillValue`](#api-uo-getskillvalue) — `Function`
- [`UO.SetSkillLockState`](#api-uo-setskilllockstate) — `Function`
- [`UO.SkillLockState`](#api-uo-skilllockstate) — `Function`
- [`UO.SkillVal`](#api-uo-skillval) — `Function`
- [`UO.TicksSkill`](#api-uo-ticksskill) — `Function`
- [`UO.UseSkill`](#api-uo-useskill) — `Function`

<a id="api-getskillcap"></a>
### `GetSkillCap`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetSkillCap(SkillName: Variant) -> Variant
```

**Описание**

GetSkillCap — function, зареєстрований поточним runtime InjectionScript. Параметри: SkillName: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetSkillCap"]; ARGUMENT -&gt; position 1 SkillName; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `SkillName` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 SkillName; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.GetSkillCap('Hiding')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetSkillCap"]`
- `ARGUMENT -> position 1 SkillName; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.GetSkillValue`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetSkillValue(name: String, current: Boolean, cap: Boolean)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue(name: String, current: Boolean, cap: Boolean)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue(name: String, current: Boolean, cap: Boolean)`
- `RESULT -> new InjectionValue(bridge.GetSkillValue(Text(0), false, true))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetSkillValue(Text(0), false, true));`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-getskillcurrentvalue"></a>
### `GetSkillCurrentValue`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetSkillCurrentValue(SkillName: Variant) -> Variant
```

**Описание**

GetSkillCurrentValue — function, зареєстрований поточним runtime InjectionScript. Параметри: SkillName: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetSkillCurrentValue"]; ARGUMENT -&gt; position 1 SkillName; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `SkillName` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 SkillName; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.GetSkillCurrentValue('Hiding')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetSkillCurrentValue"]`
- `ARGUMENT -> position 1 SkillName; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.GetSkillValue`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetSkillValue(name: String, current: Boolean, cap: Boolean)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue(name: String, current: Boolean, cap: Boolean)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue(name: String, current: Boolean, cap: Boolean)`
- `RESULT -> new InjectionValue(bridge.GetSkillValue(Text(0), true, false))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetSkillValue(Text(0), true, false));`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-getskilllockstate"></a>
### `GetSkillLockState`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetSkillLockState(SkillName: Variant) -> Variant
```

**Описание**

GetSkillLockState — function, зареєстрований поточним runtime InjectionScript. Параметри: SkillName: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetSkillLockState"]; ARGUMENT -&gt; position 1 SkillName; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `SkillName` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 SkillName; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.GetSkillLockState('Hiding')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetSkillLockState"]`
- `ARGUMENT -> position 1 SkillName; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.GetSkillLockState`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetSkillLockState(name: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillLockState(name: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillLockState(name: String)`
- `RESULT -> new InjectionValue(bridge.GetSkillLockState(Text(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetSkillLockState(Text(0)));`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-getskillvalue"></a>
### `GetSkillValue`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetSkillValue(SkillName: Variant) -> Variant
```

**Описание**

GetSkillValue — function, зареєстрований поточним runtime InjectionScript. Параметри: SkillName: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetSkillValue"]; ARGUMENT -&gt; position 1 SkillName; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `SkillName` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 SkillName; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.GetSkillValue('Hiding')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetSkillValue"]`
- `ARGUMENT -> position 1 SkillName; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.GetSkillValue`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetSkillValue(name: String, current: Boolean, cap: Boolean)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue(name: String, current: Boolean, cap: Boolean)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue(name: String, current: Boolean, cap: Boolean)`
- `RESULT -> new InjectionValue(bridge.GetSkillValue(Text(0), false, false))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetSkillValue(Text(0), false, false));`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-getskillcap"></a>
### `UO.GetSkillCap`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetSkillCap(SkillName: Variant) -> Variant
```

**Описание**

GetSkillCap — function, зареєстрований поточним runtime InjectionScript. Параметри: SkillName: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetSkillCap"]; ARGUMENT -&gt; position 1 SkillName; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `SkillName` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 SkillName; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.GetSkillCap('Hiding')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetSkillCap"]`
- `ARGUMENT -> position 1 SkillName; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.GetSkillValue`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetSkillValue(name: String, current: Boolean, cap: Boolean)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue(name: String, current: Boolean, cap: Boolean)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue(name: String, current: Boolean, cap: Boolean)`
- `RESULT -> new InjectionValue(bridge.GetSkillValue(Text(0), false, true))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetSkillValue(Text(0), false, true));`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-getskillcurrentvalue"></a>
### `UO.GetSkillCurrentValue`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetSkillCurrentValue(SkillName: Variant) -> Variant
```

**Описание**

GetSkillCurrentValue — function, зареєстрований поточним runtime InjectionScript. Параметри: SkillName: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetSkillCurrentValue"]; ARGUMENT -&gt; position 1 SkillName; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `SkillName` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 SkillName; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.GetSkillCurrentValue('Hiding')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetSkillCurrentValue"]`
- `ARGUMENT -> position 1 SkillName; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.GetSkillValue`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetSkillValue(name: String, current: Boolean, cap: Boolean)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue(name: String, current: Boolean, cap: Boolean)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue(name: String, current: Boolean, cap: Boolean)`
- `RESULT -> new InjectionValue(bridge.GetSkillValue(Text(0), true, false))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetSkillValue(Text(0), true, false));`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-getskilllockstate"></a>
### `UO.GetSkillLockState`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetSkillLockState(SkillName: Variant) -> Variant
```

**Описание**

GetSkillLockState — function, зареєстрований поточним runtime InjectionScript. Параметри: SkillName: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetSkillLockState"]; ARGUMENT -&gt; position 1 SkillName; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `SkillName` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 SkillName; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.GetSkillLockState('Hiding')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetSkillLockState"]`
- `ARGUMENT -> position 1 SkillName; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.GetSkillLockState`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetSkillLockState(name: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillLockState(name: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillLockState(name: String)`
- `RESULT -> new InjectionValue(bridge.GetSkillLockState(Text(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetSkillLockState(Text(0)));`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-getskillvalue"></a>
### `UO.GetSkillValue`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetSkillValue(SkillName: Variant) -> Variant
```

**Описание**

GetSkillValue — function, зареєстрований поточним runtime InjectionScript. Параметри: SkillName: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetSkillValue"]; ARGUMENT -&gt; position 1 SkillName; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `SkillName` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 SkillName; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.GetSkillValue('Hiding')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetSkillValue"]`
- `ARGUMENT -> position 1 SkillName; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.GetSkillValue`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetSkillValue(name: String, current: Boolean, cap: Boolean)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue(name: String, current: Boolean, cap: Boolean)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue(name: String, current: Boolean, cap: Boolean)`
- `RESULT -> new InjectionValue(bridge.GetSkillValue(Text(0), false, false))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetSkillValue(Text(0), false, false));`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-setskilllockstate"></a>
### `UO.SetSkillLockState`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetSkillLockState(SkillName: Variant, skillState: Variant) -> Variant
```

**Описание**

UO.SetSkillLockState — function, зареєстрований поточним runtime InjectionScript. Параметри: SkillName: Variant, skillState: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["SetSkillLockState"]; ARGUMENT -&gt; position 1 SkillName; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `SkillName` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 SkillName; read by Text |
| `skillState` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 skillState; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.SetSkillLockState('Hiding', 'Hiding')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["SetSkillLockState"]`
- `ARGUMENT -> position 1 SkillName; read by Text`
- `ARGUMENT -> position 2 skillState; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.SetSkillLockState`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SetSkillLockState(name: String, state: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSkillLockState(name: String, state: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSkillLockState(name: String, state: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.SetSkillLockState(Text(0), Arg(1)); return InjectionValue.Unit;`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-skilllockstate"></a>
### `UO.SkillLockState`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SkillLockState(SkillName: Variant, skillState: Variant) -> Variant
```

**Описание**

UO.SkillLockState — function, зареєстрований поточним runtime InjectionScript. Параметри: SkillName: Variant, skillState: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["SkillLockState"]; ARGUMENT -&gt; position 1 SkillName; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `SkillName` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 SkillName; read by Text |
| `skillState` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 skillState; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.SkillLockState('Hiding', 'Hiding')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["SkillLockState"]`
- `ARGUMENT -> position 1 SkillName; read by Text`
- `ARGUMENT -> position 2 skillState; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.SetSkillLockState`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SetSkillLockState(name: String, state: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSkillLockState(name: String, state: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSkillLockState(name: String, state: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.SetSkillLockState(Text(0), Arg(1)); return InjectionValue.Unit;`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-skillval"></a>
### `UO.SkillVal`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SkillVal(skillName: String) -> Integer
```

**Описание**

UO.SkillVal — function, зареєстрований поточним runtime InjectionScript. Параметри: skillName: String. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.SkillVal; ARGUMENT CONTRACT -&gt; position 1 skillName; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.SkillVal(skillName: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `skillName` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 skillName; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.SkillVal('Hiding')
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.SkillVal`
- `ARGUMENT CONTRACT -> position 1 skillName; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.SkillVal(skillName: String)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SkillVal(skillId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SkillVal(skillId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SkillVal(skillId: Int32)`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-ticksskill"></a>
### `UO.TicksSkill`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.TicksSkill() -> Integer
```

**Описание**

UO.TicksSkill — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.TicksSkill; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.TicksSkill(); DATA -&gt; script arguments -&gt; ClassicUO GameActions/client state -&gt; server packet or local client action.


**Пример Yoko Script**

```vb
VAR value = UO.TicksSkill()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.TicksSkill`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.TicksSkill()`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-useskill"></a>
### `UO.UseSkill`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.UseSkill(skillName: String) -> Integer
UO.UseSkill(SkillName: Variant) -> Variant
UO.UseSkill(skillName: Variant, target: Variant) -> Integer
```

**Описание**

UO.UseSkill — function, зареєстрований поточним runtime InjectionScript. Параметри: skillName: Variant, target: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.UseSkill; ARGUMENT CONTRACT -&gt; position 1 skillName; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 target; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `skillName` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 skillName; consumed by the registered native delegate in its declared positional order as String |
| `target` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 2 target; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR text = UO.UseSkill('Hiding', self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.UseSkill`
- `ARGUMENT CONTRACT -> position 1 skillName; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.UseSkill(skillName: String)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.UseSkill(skillId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseSkill(skillId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseSkill(skillId: Int32)`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["UseSkill"]`
- `ARGUMENT -> position 1 SkillName; read by Arg`
- `ARGUMENT -> position 1 SkillName; read by Text`
- `ARGUMENT -> position 1 SkillName; read by arguments[]`
- `BRIDGE CONTRACT -> IApiBridge.UseSkill`
- `CALL -> InjectionApiUO.UseSkill`
- `RESULT -> new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? UseSkill(Text(0)) : bridge.UseSkill(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? UseSkill(Text(0)) : bridge.UseSkill(Arg(0)));`
- `ARGUMENT CONTRACT -> position 1 skillName; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 target; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.UseSkill(skillName: InjectionValue, target: InjectionValue)`

</details>

---

