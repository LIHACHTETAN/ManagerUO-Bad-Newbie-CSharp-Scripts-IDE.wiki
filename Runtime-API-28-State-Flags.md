# Runtime API — Флаги состояния

**Категория Runtime:** Прапорці стану · **Элементов:** 26

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Поиск предметов](Runtime-API-27-Item-Search) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Предметы →](Runtime-API-29-Items)

## Команды раздела

- [`Alive`](#api-alive) — `Function`
- [`Dead`](#api-dead) — `Function`
- [`GetAlive`](#api-getalive) — `Function`
- [`GetDead`](#api-getdead) — `Function`
- [`GetHidden`](#api-gethidden) — `Function`
- [`GetPoisoned`](#api-getpoisoned) — `Function`
- [`Hidden`](#api-hidden) — `Function`
- [`IsAlive`](#api-isalive) — `Function`
- [`IsDead`](#api-isdead) — `Function`
- [`IsHidden`](#api-ishidden) — `Function`
- [`IsPoisoned`](#api-ispoisoned) — `Function`
- [`Poisoned`](#api-poisoned) — `Function`
- [`UO.Alive`](#api-uo-alive) — `Function`
- [`UO.Dead`](#api-uo-dead) — `Function`
- [`UO.GetAlive`](#api-uo-getalive) — `Function`
- [`UO.GetDead`](#api-uo-getdead) — `Function`
- [`UO.GetHidden`](#api-uo-gethidden) — `Function`
- [`UO.GetPoisoned`](#api-uo-getpoisoned) — `Function`
- [`UO.Hidden`](#api-uo-hidden) — `Function`
- [`UO.IsAlive`](#api-uo-isalive) — `Function`
- [`UO.IsDead`](#api-uo-isdead) — `Function`
- [`UO.IsHidden`](#api-uo-ishidden) — `Function`
- [`UO.IsPoisoned`](#api-uo-ispoisoned) — `Function`
- [`UO.Poison`](#api-uo-poison) — `Command`
- [`UO.Poisoned`](#api-uo-poisoned) — `Function`
- [`UO.TicksDead`](#api-uo-ticksdead) — `Function`

<a id="api-alive"></a>
### `Alive`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Alive() -> Integer
Alive(value: Variant) -> Integer
alive -> String
```

**Описание**

Alive — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR text = UO.Alive(1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass153_0.<AddFilterValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass153_0.<AddFilterValue>b__0`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-dead"></a>
### `Dead`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Dead() -> Integer
Dead(id: Variant) -> Integer
dead -> String
```

**Описание**

Dead — function, зареєстрований поточним runtime InjectionScript. Параметри: id: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Dead(id: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR success = UO.Dead(self)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Dead()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Dead()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead()`
- `DATA -> built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass153_0.<AddFilterValue>b__0`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Dead(id: InjectionValue)`

</details>

---

<a id="api-getalive"></a>
### `GetAlive`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetAlive() -> Integer
GetAlive(value: Variant) -> Integer
GetAlive -> Integer
```

**Описание**

GetAlive — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetAlive(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-getdead"></a>
### `GetDead`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetDead() -> Integer
GetDead(value: Variant) -> Integer
GetDead -> Integer
```

**Описание**

GetDead — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetDead(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-gethidden"></a>
### `GetHidden`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetHidden() -> Integer
GetHidden(value: Variant) -> Integer
GetHidden -> Integer
```

**Описание**

GetHidden — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetHidden(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-getpoisoned"></a>
### `GetPoisoned`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetPoisoned() -> Integer
GetPoisoned(value: Variant) -> Integer
GetPoisoned -> Integer
```

**Описание**

GetPoisoned — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetPoisoned(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-hidden"></a>
### `Hidden`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Hidden() -> Integer
Hidden(idText: Variant) -> Integer
Hidden -> Integer
```

**Описание**

Hidden — function, зареєстрований поточним runtime InjectionScript. Параметри: idText: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 idText; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Hidden(idText: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `idText` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 idText; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR success = UO.Hidden('Completed')
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Hidden()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Hidden(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden(id: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 idText; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Hidden(idText: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Hidden(id: Int32)`

</details>

---

<a id="api-isalive"></a>
### `IsAlive`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
IsAlive() -> Integer
IsAlive(value: Variant) -> Integer
IsAlive -> Integer
```

**Описание**

IsAlive — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR success = UO.IsAlive(1)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-isdead"></a>
### `IsDead`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
IsDead() -> Integer
IsDead(value: Variant) -> Integer
IsDead -> Integer
```

**Описание**

IsDead — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR success = UO.IsDead(self)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-ishidden"></a>
### `IsHidden`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
IsHidden() -> Integer
IsHidden(value: Variant) -> Integer
IsHidden -> Integer
```

**Описание**

IsHidden — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR success = UO.IsHidden(self)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-ispoisoned"></a>
### `IsPoisoned`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
IsPoisoned() -> Integer
IsPoisoned(value: Variant) -> Integer
IsPoisoned -> Integer
```

**Описание**

IsPoisoned — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR success = UO.IsPoisoned(self)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-poisoned"></a>
### `Poisoned`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Poisoned() -> Integer
Poisoned(id: Variant) -> Integer
Poisoned -> Integer
```

**Описание**

Poisoned — function, зареєстрований поточним runtime InjectionScript. Параметри: id: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Poisoned(id: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR success = UO.Poisoned(self)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Poisoned()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Poisoned(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned(id: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Poisoned(id: InjectionValue)`

</details>

---

<a id="api-uo-alive"></a>
### `UO.Alive`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Alive() -> Integer
UO.Alive(value: Variant) -> Integer
UO.Alive -> Integer
```

**Описание**

Alive — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR text = UO.Alive(1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-uo-dead"></a>
### `UO.Dead`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Dead() -> Integer
UO.Dead(id: Variant) -> Integer
UO.Dead -> Integer
```

**Описание**

Dead — function, зареєстрований поточним runtime InjectionScript. Параметри: id: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Dead(id: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR success = UO.Dead(self)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Dead`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Dead()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Dead()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead()`
- `DATA -> built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Dead(id: InjectionValue)`

</details>

---

<a id="api-uo-getalive"></a>
### `UO.GetAlive`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetAlive() -> Integer
UO.GetAlive(value: Variant) -> Integer
UO.GetAlive -> Integer
```

**Описание**

GetAlive — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetAlive(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-uo-getdead"></a>
### `UO.GetDead`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetDead() -> Integer
UO.GetDead(value: Variant) -> Integer
UO.GetDead -> Integer
```

**Описание**

GetDead — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetDead(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-uo-gethidden"></a>
### `UO.GetHidden`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetHidden() -> Integer
UO.GetHidden(value: Variant) -> Integer
UO.GetHidden -> Integer
```

**Описание**

GetHidden — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetHidden(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-uo-getpoisoned"></a>
### `UO.GetPoisoned`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetPoisoned() -> Integer
UO.GetPoisoned(value: Variant) -> Integer
UO.GetPoisoned -> Integer
```

**Описание**

GetPoisoned — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetPoisoned(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-uo-hidden"></a>
### `UO.Hidden`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Hidden() -> Integer
UO.Hidden(idText: String) -> Integer
UO.Hidden -> Integer
```

**Описание**

Hidden — function, зареєстрований поточним runtime InjectionScript. Параметри: idText: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 idText; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Hidden(idText: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `idText` | `String` | нет | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 idText; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR success = UO.Hidden('Completed')
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Hidden`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Hidden()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Hidden(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden(id: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `ARGUMENT CONTRACT -> position 1 idText; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Hidden(idText: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Hidden(id: Int32)`

</details>

---

<a id="api-uo-isalive"></a>
### `UO.IsAlive`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IsAlive() -> Integer
UO.IsAlive(value: Variant) -> Integer
UO.IsAlive -> Integer
```

**Описание**

IsAlive — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR success = UO.IsAlive(1)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-uo-isdead"></a>
### `UO.IsDead`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IsDead() -> Integer
UO.IsDead(ObjID: Variant) -> Variant
UO.IsDead -> Integer
```

**Описание**

IsDead — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | IGNORED ARGUMENT -&gt; position 1 ObjID; accepted by this overload but not consumed by its current runtime branch |

**Пример Yoko Script**

```vb
VAR success = UO.IsDead(self)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["IsDead"]`
- `IGNORED ARGUMENT -> position 1 ObjID; accepted by this overload but not consumed by its current runtime branch`
- `BRIDGE CONTRACT -> IApiBridge.Dead`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Dead()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead()`
- `RESULT -> new InjectionValue(bridge.Dead())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Dead());`

</details>

---

<a id="api-uo-ishidden"></a>
### `UO.IsHidden`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IsHidden() -> Integer
UO.IsHidden(ObjID: Variant) -> Variant
UO.IsHidden -> Integer
```

**Описание**

IsHidden — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR success = UO.IsHidden(self)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["IsHidden"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.Hidden`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Hidden(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.Hidden(Arg(0, bridge.Self)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Hidden(Arg(0, bridge.Self)));`

</details>

---

<a id="api-uo-ispoisoned"></a>
### `UO.IsPoisoned`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IsPoisoned() -> Integer
UO.IsPoisoned(ObjID: Variant) -> Variant
UO.IsPoisoned -> Integer
```

**Описание**

IsPoisoned — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR success = UO.IsPoisoned(self)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["IsPoisoned"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.Poisoned`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Poisoned(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.Poisoned(Arg(0, bridge.Self)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Poisoned(Arg(0, bridge.Self)));`

</details>

---

<a id="api-uo-poison"></a>
### `UO.Poison`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Poison()
UO.Poison(target: Variant)
```

**Описание**

UO.Poison — command, зареєстрований поточним runtime InjectionScript. Параметри: target: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["Poison"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `target` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 target: consumed by the Poison branch |

**Пример Yoko Script**

```vb
UO.Poison(self)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["Poison"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `ARGUMENT -> position 1 target: consumed by the Poison branch`

</details>

---

<a id="api-uo-poisoned"></a>
### `UO.Poisoned`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Poisoned() -> Integer
UO.Poisoned(id: Variant) -> Integer
UO.Poisoned -> Integer
```

**Описание**

Poisoned — function, зареєстрований поточним runtime InjectionScript. Параметри: id: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Poisoned(id: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR success = UO.Poisoned(self)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Poisoned`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Poisoned()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Poisoned(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned(id: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Poisoned(id: InjectionValue)`

</details>

---

<a id="api-uo-ticksdead"></a>
### `UO.TicksDead`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.TicksDead() -> Integer
```

**Описание**

UO.TicksDead — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.TicksDead; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.TicksDead(); DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.TicksDead()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.TicksDead`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.TicksDead()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

