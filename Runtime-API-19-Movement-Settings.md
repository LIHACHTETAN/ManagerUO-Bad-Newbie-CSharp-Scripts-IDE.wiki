# Runtime API — Настройки движения

**Категория Runtime:** Налаштування руху · **Элементов:** 6

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Навыки](Runtime-API-18-Skills) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Операции экипировки →](Runtime-API-20-Equipment-Operations)

## Команды раздела

- [`UO.moveCheckStamina`](#api-uo-movecheckstamina) — `Function`
- [`UO.moveOpenDoor`](#api-uo-moveopendoor) — `Function`
- [`UO.moveThroughCorner`](#api-uo-movethroughcorner) — `Function`
- [`UO.moveThroughNPC`](#api-uo-movethroughnpc) — `Function`
- [`UO.SetWalkMountTimer`](#api-uo-setwalkmounttimer) — `Function`
- [`UO.SetWalkUnmountTimer`](#api-uo-setwalkunmounttimer) — `Function`

<a id="api-uo-movecheckstamina"></a>
### `UO.moveCheckStamina`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.moveCheckStamina() -> Variant
UO.moveCheckStamina(value: Variant) -> Variant
```

**Описание**

UO.moveCheckStamina — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["moveCheckStamina"]; ARGUMENT -&gt; position 1 value; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 arg1; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.moveCheckStamina(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["moveCheckStamina"]`
- `ARGUMENT -> position 1 arg1; read by Arg`
- `STATE -> InjectionApiState.MoveCheckStamina`
- `RESULT -> new InjectionValue(state.MoveCheckStamina)`
- `BRANCH LOGIC -> if (arguments.Length > 0) state.MoveCheckStamina = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveCheckStamina);`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `ARGUMENT -> position 1 value; read by Arg`

</details>

---

<a id="api-uo-moveopendoor"></a>
### `UO.moveOpenDoor`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.moveOpenDoor() -> Variant
UO.moveOpenDoor(value: Variant) -> Variant
```

**Описание**

UO.moveOpenDoor — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["moveOpenDoor"]; ARGUMENT -&gt; position 1 value; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | ARGUMENT -&gt; position 1 arg1; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.moveOpenDoor(TRUE)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["moveOpenDoor"]`
- `ARGUMENT -> position 1 arg1; read by Arg`
- `STATE -> InjectionApiState.MoveOpenDoor`
- `RESULT -> new InjectionValue(state.MoveOpenDoor)`
- `BRANCH LOGIC -> if (arguments.Length > 0) state.MoveOpenDoor = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveOpenDoor);`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `ARGUMENT -> position 1 value; read by Arg`

</details>

---

<a id="api-uo-movethroughcorner"></a>
### `UO.moveThroughCorner`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.moveThroughCorner() -> Variant
UO.moveThroughCorner(value: Variant) -> Variant
```

**Описание**

UO.moveThroughCorner — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["moveThroughCorner"]; ARGUMENT -&gt; position 1 value; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | ARGUMENT -&gt; position 1 arg1; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.moveThroughCorner(TRUE)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["moveThroughCorner"]`
- `ARGUMENT -> position 1 arg1; read by Arg`
- `STATE -> InjectionApiState.MoveThroughCorner`
- `RESULT -> new InjectionValue(state.MoveThroughCorner)`
- `BRANCH LOGIC -> if (arguments.Length > 0) state.MoveThroughCorner = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveThroughCorner);`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `ARGUMENT -> position 1 value; read by Arg`

</details>

---

<a id="api-uo-movethroughnpc"></a>
### `UO.moveThroughNPC`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.moveThroughNPC() -> Variant
UO.moveThroughNPC(value: Variant) -> Variant
```

**Описание**

UO.moveThroughNPC — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["moveThroughNPC"]; ARGUMENT -&gt; position 1 value; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 arg1; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.moveThroughNPC(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["moveThroughNPC"]`
- `ARGUMENT -> position 1 arg1; read by Arg`
- `STATE -> InjectionApiState.MoveThroughNpc`
- `RESULT -> new InjectionValue(state.MoveThroughNpc)`
- `BRANCH LOGIC -> if (arguments.Length > 0) state.MoveThroughNpc = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveThroughNpc);`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `ARGUMENT -> position 1 value; read by Arg`

</details>

---

<a id="api-uo-setwalkmounttimer"></a>
### `UO.SetWalkMountTimer`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetWalkMountTimer(Value: Variant) -> Variant
```

**Описание**

UO.SetWalkMountTimer — function, зареєстрований поточним runtime InjectionScript. Параметри: Value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["SetWalkMountTimer"]; ARGUMENT -&gt; position 1 Value; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 Value; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.SetWalkMountTimer(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["SetWalkMountTimer"]`
- `ARGUMENT -> position 1 Value; read by Arg`
- `STATE -> InjectionApiState.WalkMountTimer`
- `CALL -> InjectionApiUO.ClampMoveTimer`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> state.WalkMountTimer = ClampMoveTimer(Arg(0)); return InjectionValue.Unit;`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-setwalkunmounttimer"></a>
### `UO.SetWalkUnmountTimer`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetWalkUnmountTimer(Value: Variant) -> Variant
```

**Описание**

UO.SetWalkUnmountTimer — function, зареєстрований поточним runtime InjectionScript. Параметри: Value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["SetWalkUnmountTimer"]; ARGUMENT -&gt; position 1 Value; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 Value; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.SetWalkUnmountTimer(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["SetWalkUnmountTimer"]`
- `ARGUMENT -> position 1 Value; read by Arg`
- `STATE -> InjectionApiState.WalkUnmountTimer`
- `CALL -> InjectionApiUO.ClampMoveTimer`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> state.WalkUnmountTimer = ClampMoveTimer(Arg(0)); return InjectionValue.Unit;`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

