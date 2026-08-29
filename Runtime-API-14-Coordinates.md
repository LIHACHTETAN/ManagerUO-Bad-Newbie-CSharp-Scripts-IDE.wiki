# Runtime API — Координаты

**Категория Runtime:** Координати · **Элементов:** 11

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Контейнеры](Runtime-API-13-Containers) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Линия видимости →](Runtime-API-15-Line-of-Sight)

## Команды раздела

- [`GetX`](#api-getx) — `Function`
- [`GetY`](#api-gety) — `Function`
- [`GetYellowBar`](#api-getyellowbar) — `Function`
- [`GetZ`](#api-getz) — `Function`
- [`UO.GetX`](#api-uo-getx) — `Function`
- [`UO.GetY`](#api-uo-gety) — `Function`
- [`UO.GetYellowBar`](#api-uo-getyellowbar) — `Function`
- [`UO.GetZ`](#api-uo-getz) — `Function`
- [`UO.LastTargetX`](#api-uo-lasttargetx) — `Function`
- [`UO.LastTargetY`](#api-uo-lasttargety) — `Function`
- [`UO.WaitTargetXYZ`](#api-uo-waittargetxyz) — `Function`

<a id="api-getx"></a>
### `GetX`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetX() -> Integer
GetX(id: Integer) -> Integer
GetX(id: String) -> Integer
GetX(ObjID: Variant) -> Variant
GetX -> Integer
```

**Описание**

GetX — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetX"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.GetX(self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__27`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetX()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetX(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX(id: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetX(id: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetX(id: Int32)`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Integer`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetX"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetX`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.GetX(Arg(0, bridge.Self)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetX(Arg(0, bridge.Self)));`

</details>

---

<a id="api-gety"></a>
### `GetY`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetY() -> Integer
GetY(id: Integer) -> Integer
GetY(id: String) -> Integer
GetY(ObjID: Variant) -> Variant
GetY -> Integer
```

**Описание**

GetY — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetY"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.GetY(self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__28`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetY()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetY(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY(id: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetY(id: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetY(id: Int32)`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Integer`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetY"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetY`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.GetY(Arg(0, bridge.Self)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetY(Arg(0, bridge.Self)));`

</details>

---

<a id="api-getyellowbar"></a>
### `GetYellowBar`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetYellowBar(id: Variant) -> Integer
```

**Описание**

GetYellowBar — function, зареєстрований поточним runtime InjectionScript. Параметри: id: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetYellowBar(id: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR serial = UO.GetYellowBar(self)
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetYellowBar(id: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetYellowBar(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetYellowBar(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetYellowBar(id: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getz"></a>
### `GetZ`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetZ() -> Integer
GetZ(id: Integer) -> Integer
GetZ(id: String) -> Integer
GetZ(ObjID: Variant) -> Variant
GetZ -> Integer
```

**Описание**

GetZ — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetZ"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.GetZ(self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__29`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetZ()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetZ(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ(id: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetZ(id: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetZ(id: Int32)`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Integer`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetZ"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetZ`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.GetZ(Arg(0, bridge.Self)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetZ(Arg(0, bridge.Self)));`

</details>

---

<a id="api-uo-getx"></a>
### `UO.GetX`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetX() -> Integer
UO.GetX(id: Integer) -> Integer
UO.GetX(id: String) -> Integer
UO.GetX(ObjID: Variant) -> Variant
UO.GetX -> Integer
```

**Описание**

GetX — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetX"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.GetX(self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetX`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetX()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetX(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX(id: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__27`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetX(id: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetX(id: Int32)`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Integer`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetX"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetX`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.GetX(Arg(0, bridge.Self)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetX(Arg(0, bridge.Self)));`

</details>

---

<a id="api-uo-gety"></a>
### `UO.GetY`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetY() -> Integer
UO.GetY(id: Integer) -> Integer
UO.GetY(id: String) -> Integer
UO.GetY(ObjID: Variant) -> Variant
UO.GetY -> Integer
```

**Описание**

GetY — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetY"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.GetY(self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetY`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetY()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetY(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY(id: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__28`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetY(id: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetY(id: Int32)`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Integer`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetY"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetY`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.GetY(Arg(0, bridge.Self)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetY(Arg(0, bridge.Self)));`

</details>

---

<a id="api-uo-getyellowbar"></a>
### `UO.GetYellowBar`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetYellowBar(id: Variant) -> Integer
```

**Описание**

GetYellowBar — function, зареєстрований поточним runtime InjectionScript. Параметри: id: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetYellowBar(id: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR serial = UO.GetYellowBar(self)
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetYellowBar`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetYellowBar(id: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetYellowBar(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetYellowBar(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetYellowBar(id: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getz"></a>
### `UO.GetZ`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetZ() -> Integer
UO.GetZ(id: Integer) -> Integer
UO.GetZ(id: String) -> Integer
UO.GetZ(ObjID: Variant) -> Variant
UO.GetZ -> Integer
```

**Описание**

GetZ — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetZ"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.GetZ(self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetZ`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetZ()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetZ(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ(id: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__29`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetZ(id: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetZ(id: Int32)`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Integer`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetZ"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetZ`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.GetZ(Arg(0, bridge.Self)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetZ(Arg(0, bridge.Self)));`

</details>

---

<a id="api-uo-lasttargetx"></a>
### `UO.LastTargetX`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.LastTargetX() -> Integer
```

**Описание**

UO.LastTargetX — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.LastTargetX; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.LastTargetX(); DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.LastTargetX()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.LastTargetX`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.LastTargetX()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-lasttargety"></a>
### `UO.LastTargetY`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.LastTargetY() -> Integer
```

**Описание**

UO.LastTargetY — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.LastTargetY; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.LastTargetY(); DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.LastTargetY()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.LastTargetY`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.LastTargetY()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-waittargetxyz"></a>
### `UO.WaitTargetXYZ`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.WaitTargetXYZ(X: Variant, Y: Variant, Z: Variant) -> Variant
```

**Описание**

UO.WaitTargetXYZ — function, зареєстрований поточним runtime InjectionScript. Параметри: X: Variant, Y: Variant, Z: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["WaitTargetXYZ"]; ARGUMENT -&gt; position 1 X; read by arguments[].

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `X` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 X; read by arguments[] |
| `Y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 Y; read by arguments[] |
| `Z` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 3 Z; read by arguments[] |

**Пример Yoko Script**

```vb
VAR value = UO.WaitTargetXYZ(UO.GetX(self), UO.GetY(self), UO.GetZ(self))
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["WaitTargetXYZ"]`
- `ARGUMENT -> position 1 X; read by arguments[]`
- `ARGUMENT -> position 2 Y; read by arguments[]`
- `ARGUMENT -> position 3 Z; read by arguments[]`
- `CALL -> InjectionApiUO.WaitTargetTile`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> WaitTargetTile(new InjectionValue(0), arguments[0], arguments[1], arguments[2]); return InjectionValue.Unit;`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

