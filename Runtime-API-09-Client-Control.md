# Runtime API — Управление клиентом

**Категория Runtime:** Керування клієнтом · **Элементов:** 7

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Именованные параметры](Runtime-API-08-Named-Parameters) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Управление скриптом →](Runtime-API-10-Script-Control)

## Команды раздела

- [`UO.Click`](#api-uo-click) — `Command`
- [`UO.ClickOnObject`](#api-uo-clickonobject) — `Function`
- [`UO.ClientHide`](#api-uo-clienthide) — `Function`
- [`UO.LClick`](#api-uo-lclick) — `Command`
- [`UO.LDblClick`](#api-uo-ldblclick) — `Command`
- [`UO.RClick`](#api-uo-rclick) — `Command`
- [`UO.RDblClick`](#api-uo-rdblclick) — `Command`

<a id="api-uo-click"></a>
### `UO.Click`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Click(name: Variant)
```

**Описание**

UO.Click — command, зареєстрований поточним runtime InjectionScript. Параметри: name: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Click; ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Click(name: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `name` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
UO.Click('savedObject')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Click`
- `ARGUMENT CONTRACT -> position 1 name; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Click(name: InjectionValue)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Click(id: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Click(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Click(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Click(id: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-clickonobject"></a>
### `UO.ClickOnObject`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ClickOnObject(ObjID: Variant) -> Variant
```

**Описание**

UO.ClickOnObject — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ClickOnObject"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.ClickOnObject(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ClickOnObject"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `CALL -> InjectionApiUO.Click`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> Click(Arg(0)); return InjectionValue.Unit;`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-clienthide"></a>
### `UO.ClientHide`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ClientHide(ObjID: Variant) -> Variant
```

**Описание**

UO.ClientHide — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ClientHide"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.ClientHide(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ClientHide"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.ClientHide`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ClientHide(serial: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide(serial: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide(serial: Int32)`
- `RESULT -> InjectionValue.True`
- `BRANCH LOGIC -> bridge.ClientHide(Arg(0)); return InjectionValue.True;`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-lclick"></a>
### `UO.LClick`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.LClick(x: Integer, y: Integer)
```

**Описание**

UO.LClick — command, зареєстрований поточним runtime InjectionScript. Параметри: x: Integer, y: Integer. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.LClick; ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Integer; ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Integer.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `x` | `Integer` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Integer |
| `y` | `Integer` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
UO.LClick(UO.GetX(self), UO.GetY(self))
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.LClick`
- `ARGUMENT CONTRACT -> position 1 x; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 2 y; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.LClick(x: Int32, y: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.LClick(x: Int32, y: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LClick(x: Int32, y: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LClick(x: Int32, y: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-ldblclick"></a>
### `UO.LDblClick`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.LDblClick(x: Integer, y: Integer)
```

**Описание**

UO.LDblClick — command, зареєстрований поточним runtime InjectionScript. Параметри: x: Integer, y: Integer. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.LDblClick; ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Integer; ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Integer.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `x` | `Integer` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Integer |
| `y` | `Integer` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
UO.LDblClick(UO.GetX(self), UO.GetY(self))
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.LDblClick`
- `ARGUMENT CONTRACT -> position 1 x; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 2 y; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.LDblClick(x: Int32, y: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.LDblClick(x: Int32, y: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LDblClick(x: Int32, y: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LDblClick(x: Int32, y: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-rclick"></a>
### `UO.RClick`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.RClick(x: Integer, y: Integer)
```

**Описание**

UO.RClick — command, зареєстрований поточним runtime InjectionScript. Параметри: x: Integer, y: Integer. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.RClick; ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Integer; ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Integer.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `x` | `Integer` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Integer |
| `y` | `Integer` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
UO.RClick(UO.GetX(self), UO.GetY(self))
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.RClick`
- `ARGUMENT CONTRACT -> position 1 x; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 2 y; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.RClick(x: Int32, y: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.RClick(x: Int32, y: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RClick(x: Int32, y: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RClick(x: Int32, y: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-rdblclick"></a>
### `UO.RDblClick`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.RDblClick(x: Integer, y: Integer)
```

**Описание**

UO.RDblClick — command, зареєстрований поточним runtime InjectionScript. Параметри: x: Integer, y: Integer. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.RDblClick; ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Integer; ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Integer.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `x` | `Integer` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Integer |
| `y` | `Integer` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
UO.RDblClick(UO.GetX(self), UO.GetY(self))
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.RDblClick`
- `ARGUMENT CONTRACT -> position 1 x; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 2 y; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.RDblClick(x: Int32, y: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.RDblClick(x: Int32, y: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RDblClick(x: Int32, y: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RDblClick(x: Int32, y: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

