# Runtime API — Способности оружия

**Категория Runtime:** Здібності зброї · **Элементов:** 11

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Сохранённые объекты](Runtime-API-05-Stored-Objects) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Идентификация →](Runtime-API-07-Identification)

## Команды раздела

- [`GetAbilityID`](#api-getabilityid) — `Function`
- [`GetAbilityName`](#api-getabilityname) — `Function`
- [`GetActiveAbility`](#api-getactiveability) — `Function`
- [`GetWeaponAbilities`](#api-getweaponabilities) — `Function`
- [`UO.GetAbilityID`](#api-uo-getabilityid) — `Function`
- [`UO.GetAbilityName`](#api-uo-getabilityname) — `Function`
- [`UO.GetActiveAbility`](#api-uo-getactiveability) — `Function`
- [`UO.GetWeaponAbilities`](#api-uo-getweaponabilities) — `Function`
- [`UO.UseAbility`](#api-uo-useability) — `Function`
- [`UO.UsePrimaryAbility`](#api-uo-useprimaryability) — `Function`
- [`UO.UseSecondaryAbility`](#api-uo-usesecondaryability) — `Function`

<a id="api-getabilityid"></a>
### `GetAbilityID`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetAbilityID(abilityName: String) -> Integer
```

**Описание**

GetAbilityID — function, зареєстрований поточним runtime InjectionScript. Параметри: abilityName: String. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 abilityName; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetAbilityID(abilityName: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `abilityName` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 abilityName; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.GetAbilityID('Armor Ignore')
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
- `ARGUMENT CONTRACT -> position 1 abilityName; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetAbilityID(abilityName: String)`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-getabilityname"></a>
### `GetAbilityName`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetAbilityName(abilityId: Integer) -> String
```

**Описание**

GetAbilityName — function, зареєстрований поточним runtime InjectionScript. Параметри: abilityId: Integer. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 abilityId; consumed by the registered native delegate in its declared positional order as Integer; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetAbilityName(abilityId: Int32).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `abilityId` | `Integer` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 abilityId; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = UO.GetAbilityName(self)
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
- `ARGUMENT CONTRACT -> position 1 abilityId; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetAbilityName(abilityId: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetAbilityName(abilityId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAbilityName(abilityId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAbilityName(abilityId: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-getactiveability"></a>
### `GetActiveAbility`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetActiveAbility() -> Variant
```

**Описание**

GetActiveAbility — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetActiveAbility"]; BRIDGE CONTRACT -&gt; IApiBridge.GetActiveAbility.


**Пример Yoko Script**

```vb
VAR value = UO.GetActiveAbility()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetActiveAbility"]`
- `BRIDGE CONTRACT -> IApiBridge.GetActiveAbility`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetActiveAbility()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetActiveAbility()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetActiveAbility()`
- `RESULT -> new InjectionValue(bridge.GetActiveAbility())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetActiveAbility());`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-getweaponabilities"></a>
### `GetWeaponAbilities`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetWeaponAbilities() -> Variant
```

**Описание**

GetWeaponAbilities — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetWeaponAbilities(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.GetWeaponAbilities().


**Пример Yoko Script**

```vb
VAR value = UO.GetWeaponAbilities()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetWeaponAbilities()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetWeaponAbilities()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWeaponAbilities()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWeaponAbilities()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getabilityid"></a>
### `UO.GetAbilityID`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetAbilityID(abilityName: String) -> Integer
```

**Описание**

GetAbilityID — function, зареєстрований поточним runtime InjectionScript. Параметри: abilityName: String. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 abilityName; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetAbilityID(abilityName: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `abilityName` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 abilityName; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.GetAbilityID('Armor Ignore')
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetAbilityID`
- `ARGUMENT CONTRACT -> position 1 abilityName; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetAbilityID(abilityName: String)`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-getabilityname"></a>
### `UO.GetAbilityName`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetAbilityName(abilityId: Integer) -> String
```

**Описание**

GetAbilityName — function, зареєстрований поточним runtime InjectionScript. Параметри: abilityId: Integer. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 abilityId; consumed by the registered native delegate in its declared positional order as Integer; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetAbilityName(abilityId: Int32).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `abilityId` | `Integer` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 abilityId; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = UO.GetAbilityName(self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetAbilityName`
- `ARGUMENT CONTRACT -> position 1 abilityId; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetAbilityName(abilityId: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetAbilityName(abilityId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAbilityName(abilityId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAbilityName(abilityId: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-getactiveability"></a>
### `UO.GetActiveAbility`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetActiveAbility() -> Variant
```

**Описание**

GetActiveAbility — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetActiveAbility"]; BRIDGE CONTRACT -&gt; IApiBridge.GetActiveAbility.


**Пример Yoko Script**

```vb
VAR value = UO.GetActiveAbility()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetActiveAbility"]`
- `BRIDGE CONTRACT -> IApiBridge.GetActiveAbility`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetActiveAbility()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetActiveAbility()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetActiveAbility()`
- `RESULT -> new InjectionValue(bridge.GetActiveAbility())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetActiveAbility());`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-getweaponabilities"></a>
### `UO.GetWeaponAbilities`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetWeaponAbilities() -> Variant
```

**Описание**

GetWeaponAbilities — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetWeaponAbilities(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.GetWeaponAbilities().


**Пример Yoko Script**

```vb
VAR value = UO.GetWeaponAbilities()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetWeaponAbilities`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetWeaponAbilities()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetWeaponAbilities()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWeaponAbilities()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWeaponAbilities()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-useability"></a>
### `UO.UseAbility`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.UseAbility(abilityId: Integer) -> Integer
UO.UseAbility(abilityName: String) -> Integer
```

**Описание**

UO.UseAbility — function, зареєстрований поточним runtime InjectionScript. Параметри: abilityId: Integer. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.UseAbility; ARGUMENT CONTRACT -&gt; position 1 abilityId; consumed by the registered native delegate in its declared positional order as Integer; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.UseAbility(abilityName: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `abilityName` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 abilityName; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.UseAbility(self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.UseAbility`
- `ARGUMENT CONTRACT -> position 1 abilityName; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.UseAbility(abilityName: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.UseAbility(abilityId: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.UseAbility(abilityId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility(abilityId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility(abilityId: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `ARGUMENT CONTRACT -> position 1 abilityId; consumed by the registered native delegate in its declared positional order as Integer`

</details>

---

<a id="api-uo-useprimaryability"></a>
### `UO.UsePrimaryAbility`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.UsePrimaryAbility() -> Variant
```

**Описание**

UO.UsePrimaryAbility — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["UsePrimaryAbility"]; BRIDGE CONTRACT -&gt; IApiBridge.UsePrimaryAbility.


**Пример Yoko Script**

```vb
VAR value = UO.UsePrimaryAbility()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["UsePrimaryAbility"]`
- `BRIDGE CONTRACT -> IApiBridge.UsePrimaryAbility`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.UsePrimaryAbility()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UsePrimaryAbility()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UsePrimaryAbility()`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.UsePrimaryAbility(); return InjectionValue.Unit;`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-usesecondaryability"></a>
### `UO.UseSecondaryAbility`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.UseSecondaryAbility() -> Variant
```

**Описание**

UO.UseSecondaryAbility — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["UseSecondaryAbility"]; BRIDGE CONTRACT -&gt; IApiBridge.UseSecondaryAbility.


**Пример Yoko Script**

```vb
VAR value = UO.UseSecondaryAbility()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["UseSecondaryAbility"]`
- `BRIDGE CONTRACT -> IApiBridge.UseSecondaryAbility`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.UseSecondaryAbility()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseSecondaryAbility()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseSecondaryAbility()`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.UseSecondaryAbility(); return InjectionValue.Unit;`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

