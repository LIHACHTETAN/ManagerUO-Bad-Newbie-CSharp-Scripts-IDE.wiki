# Runtime API — Бой и способности

**Категория Runtime:** Бій і здібності · **Элементов:** 7

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Использование предметов →](Runtime-API-02-Item-Use)

## Команды раздела

- [`lastattack`](#api-lastattack) — `Property`
- [`UO.Attack`](#api-uo-attack) — `Function`
- [`UO.IsWarMode`](#api-uo-iswarmode) — `Function`
- [`UO.LastAttack`](#api-uo-lastattack) — `Function`
- [`UO.SetWarMode`](#api-uo-setwarmode) — `Function`
- [`UO.WarMode`](#api-uo-warmode) — `Command`
- [`UO.WarTargetID`](#api-uo-wartargetid) — `Function`

<a id="api-lastattack"></a>
### `lastattack`

- **Тип:** `Property`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
lastattack -> Variant
```

**Описание**

UO.LastAttack — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["LastAttack"]; BRIDGE CONTRACT -&gt; IApiBridge.LastAttack.


**Пример Yoko Script**

```vb
VAR serial = UO.LastAttack()
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass154_0.<AddShortcutValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass154_0.<AddShortcutValue>b__0`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-attack"></a>
### `UO.Attack`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Unit | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Attack(id: Integer)
UO.Attack(id: String)
UO.Attack(ObjID: Variant) -> Variant
```

**Описание**

UO.Attack — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["Attack"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
UO.Attack(self)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Attack`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Attack(id: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Attack(id: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Attack(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Attack(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Attack(id: Int32)`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Integer`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Attack"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.Attack`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.Attack(Arg(0)); return InjectionValue.Unit;`

</details>

---

<a id="api-uo-iswarmode"></a>
### `UO.IsWarMode`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IsWarMode(ObjID: Variant) -> Variant
```

**Описание**

UO.IsWarMode — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["IsWarMode"]; IGNORED ARGUMENT -&gt; position 1 ObjID; accepted by this overload but not consumed by its current runtime branch.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | IGNORED ARGUMENT -&gt; position 1 ObjID; accepted by this overload but not consumed by its current runtime branch |

**Пример Yoko Script**

```vb
VAR success = UO.IsWarMode(self)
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
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["IsWarMode"]`
- `IGNORED ARGUMENT -> position 1 ObjID; accepted by this overload but not consumed by its current runtime branch`
- `CALL -> InjectionApiUO.WarMode`
- `RESULT -> new InjectionValue(WarMode())`
- `BRANCH LOGIC -> return new InjectionValue(WarMode());`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-lastattack"></a>
### `UO.LastAttack`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.LastAttack() -> Variant
```

**Описание**

UO.LastAttack — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["LastAttack"]; BRIDGE CONTRACT -&gt; IApiBridge.LastAttack.


**Пример Yoko Script**

```vb
VAR serial = UO.LastAttack()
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
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["LastAttack"]`
- `BRIDGE CONTRACT -> IApiBridge.LastAttack`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.LastAttack: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastAttack: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_LastAttack()`
- `RESULT -> new InjectionValue(bridge.LastAttack)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.LastAttack);`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-setwarmode"></a>
### `UO.SetWarMode`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetWarMode(Value: Variant) -> Variant
```

**Описание**

UO.SetWarMode — function, зареєстрований поточним runtime InjectionScript. Параметри: Value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["SetWarMode"]; ARGUMENT -&gt; position 1 Value; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Value` | `Variant` | да | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | ARGUMENT -&gt; position 1 Value; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.SetWarMode(TRUE)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["SetWarMode"]`
- `ARGUMENT -> position 1 Value; read by Arg`
- `CALL -> InjectionApiUO.WarMode`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> WarMode(Arg(0)); return InjectionValue.Unit;`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-warmode"></a>
### `UO.WarMode`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.WarMode() -> Integer
UO.WarMode(mode: Integer)
```

**Описание**

UO.WarMode — command, зареєстрований поточним runtime InjectionScript. Параметри: mode: Integer. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.WarMode; ARGUMENT CONTRACT -&gt; position 1 mode; consumed by the registered native delegate in its declared positional order as Integer; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.WarMode(mode: Int32).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `mode` | `Integer` | нет | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 1 mode; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
UO.WarMode(1)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.WarMode`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WarMode()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.WarMode()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarMode()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarMode()`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`
- `ARGUMENT CONTRACT -> position 1 mode; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WarMode(mode: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.WarMode(mode: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarMode(mode: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarMode(mode: Int32)`

</details>

---

<a id="api-uo-wartargetid"></a>
### `UO.WarTargetID`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.WarTargetID() -> Variant
```

**Описание**

UO.WarTargetID — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["WarTargetID"]; BRIDGE CONTRACT -&gt; IApiBridge.LastAttack.


**Пример Yoko Script**

```vb
VAR serial = UO.WarTargetID()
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
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["WarTargetID"]`
- `BRIDGE CONTRACT -> IApiBridge.LastAttack`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.LastAttack: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastAttack: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_LastAttack()`
- `RESULT -> new InjectionValue(bridge.LastAttack)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.LastAttack);`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

