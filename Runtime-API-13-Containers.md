# Runtime API — Контейнеры

**Категория Runtime:** Контейнери · **Элементов:** 8

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Команды движения](Runtime-API-12-Movement-Commands) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Координаты →](Runtime-API-14-Coordinates)

## Команды раздела

- [`UO.ContainerOf`](#api-uo-containerof) — `Function`
- [`UO.ContainerOff`](#api-uo-containeroff) — `Command`
- [`UO.EmptyContainer`](#api-uo-emptycontainer) — `Function`
- [`UO.IsContainer`](#api-uo-iscontainer) — `Function`
- [`UO.LastContainer`](#api-uo-lastcontainer) — `Function`
- [`UO.OpenContainer`](#api-uo-opencontainer) — `Command`
- [`UO.SetReceivingContainer`](#api-uo-setreceivingcontainer) — `Command`
- [`UO.UnsetReceivingContainer`](#api-uo-unsetreceivingcontainer) — `Command`

<a id="api-uo-containerof"></a>
### `UO.ContainerOf`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ContainerOf(name: Variant) -> String
```

**Описание**

UO.ContainerOf — function, зареєстрований поточним runtime InjectionScript. Параметри: name: Variant. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.ContainerOf; ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.ContainerOf(name: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `name` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR text = UO.ContainerOf('savedObject')
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.ContainerOf`
- `ARGUMENT CONTRACT -> position 1 name; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.ContainerOf(name: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ContainerOf(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf(id: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-containeroff"></a>
### `UO.ContainerOff`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ContainerOff()
```

**Описание**

UO.ContainerOff — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
UO.ContainerOff()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-emptycontainer"></a>
### `UO.EmptyContainer`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.EmptyContainer(source: Variant) -> Integer
UO.EmptyContainer(source: Variant, destination: Variant) -> Integer
UO.EmptyContainer(source: Variant, destination: Variant, delay: Variant) -> Integer
```

**Описание**

UO.EmptyContainer — function, зареєстрований поточним runtime InjectionScript. Параметри: source: Variant, destination: Variant, delay: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["EmptyContainer"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `source` | `Variant` | да | — | backpack \| ground \| self \| saved object name \| hexadecimal or decimal serial \| -1 | ARGUMENT -&gt; position 1 source: consumed by the EmptyContainer branch |
| `destination` | `Variant` | нет | — | backpack \| ground \| self \| saved object name \| hexadecimal or decimal serial \| -1 | ARGUMENT -&gt; position 2 destination: consumed by the EmptyContainer branch |
| `delay` | `Variant` | нет | — | non-negative milliseconds; 3000 = 3 seconds | ARGUMENT -&gt; position 3 delay: consumed by the EmptyContainer branch |

**Пример Yoko Script**

```vb
VAR value = UO.EmptyContainer(backpack, backpack, 3000)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["EmptyContainer"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Boolean success/failure value`
- `ARGUMENT -> position 1 source: consumed by the EmptyContainer branch`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.EmptyContainer(sourceContainerId: Int32, targetContainerId: Int32, delayMs: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EmptyContainer(sourceContainerId: Int32, targetContainerId: Int32, delayMs: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EmptyContainer(sourceContainerId: Int32, targetContainerId: Int32, delayMs: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT -> position 2 destination: consumed by the EmptyContainer branch`
- `ARGUMENT -> position 3 delay: consumed by the EmptyContainer branch`

</details>

---

<a id="api-uo-iscontainer"></a>
### `UO.IsContainer`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IsContainer(ObjID: Variant) -> Variant
```

**Описание**

UO.IsContainer — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["IsContainer"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR success = UO.IsContainer(self)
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
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["IsContainer"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.IsContainer`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.IsContainer(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsContainer(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsContainer(id: Int32)`
- `RESULT -> new InjectionValue(bridge.IsContainer(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.IsContainer(Arg(0)));`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-lastcontainer"></a>
### `UO.LastContainer`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.LastContainer() -> Variant
```

**Описание**

UO.LastContainer — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["LastContainer"]; BRIDGE CONTRACT -&gt; IApiBridge.GetLastContainer.


**Пример Yoko Script**

```vb
VAR value = UO.LastContainer()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["LastContainer"]`
- `BRIDGE CONTRACT -> IApiBridge.GetLastContainer`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetLastContainer()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastContainer()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastContainer()`
- `RESULT -> new InjectionValue(bridge.GetLastContainer())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetLastContainer());`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-opencontainer"></a>
### `UO.OpenContainer`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.OpenContainer(id: Variant)
UO.OpenContainer(id: Variant, timeout: Variant)
```

**Описание**

UO.OpenContainer — command, зареєстрований поточним runtime InjectionScript. Параметри: id: Variant, timeout: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.OpenContainer; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 timeout; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant |
| `timeout` | `Variant` | нет | — | non-negative milliseconds; 3000 = 3 seconds | ARGUMENT CONTRACT -&gt; position 2 timeout; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR serial = UO.OpenContainer(self, 3000)
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.OpenContainer`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.OpenContainer(id: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.OpenContainer(id: Int32, delay: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenContainer(id: Int32, delay: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenContainer(id: Int32, delay: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT CONTRACT -> position 2 timeout; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.OpenContainer(id: InjectionValue, timeout: InjectionValue)`

</details>

---

<a id="api-uo-setreceivingcontainer"></a>
### `UO.SetReceivingContainer`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetReceivingContainer(id: Integer)
UO.SetReceivingContainer(id: String)
```

**Описание**

UO.SetReceivingContainer — command, зареєстрований поточним runtime InjectionScript. Параметри: id: Integer. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Integer; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer(id: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Integer` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
UO.SetReceivingContainer(self)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer(id: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer(id: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SetReceivingContainer(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReceivingContainer(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReceivingContainer(id: Int32)`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`

</details>

---

<a id="api-uo-unsetreceivingcontainer"></a>
### `UO.UnsetReceivingContainer`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.UnsetReceivingContainer()
```

**Описание**

UO.UnsetReceivingContainer — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.UnsetReceivingContainer().


**Пример Yoko Script**

```vb
UO.UnsetReceivingContainer()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.UnsetReceivingContainer()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnsetReceivingContainer()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnsetReceivingContainer()`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

