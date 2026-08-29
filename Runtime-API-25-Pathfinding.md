# Runtime API — Поиск маршрута

**Категория Runtime:** Пошук маршруту · **Элементов:** 8

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Постоянное состояние](Runtime-API-24-Persistent-State) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Поиск персонажей →](Runtime-API-26-Mobile-Search)

## Команды раздела

- [`GetScriptPath`](#api-getscriptpath) — `Function`
- [`UO.GetScriptPath`](#api-uo-getscriptpath) — `Function`
- [`UO.newMoveXY`](#api-uo-newmovexy) — `Function`
- [`UO.SetMulPath`](#api-uo-setmulpath) — `Command`
- [`UO.ShardPath`](#api-uo-shardpath) — `Function`
- [`UO.StealthPath`](#api-uo-stealthpath) — `Function`
- [`UO.StealthProfilePath`](#api-uo-stealthprofilepath) — `Function`
- [`UO.Track`](#api-uo-track) — `Command`

<a id="api-getscriptpath"></a>
### `GetScriptPath`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetScriptPath(ScriptIndex: Variant) -> Variant
```

**Описание**

GetScriptPath — function, зареєстрований поточним runtime InjectionScript. Параметри: ScriptIndex: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetScriptPath"]; ARGUMENT -&gt; position 1 ScriptIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ScriptIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 ScriptIndex; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetScriptPath(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetScriptPath"]`
- `ARGUMENT -> position 1 ScriptIndex; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetScriptPath`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetScriptPath(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptPath(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptPath(index: Int32)`
- `RESULT -> new InjectionValue(bridge.GetScriptPath(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetScriptPath(Arg(0)));`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-getscriptpath"></a>
### `UO.GetScriptPath`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetScriptPath(ScriptIndex: Variant) -> Variant
```

**Описание**

GetScriptPath — function, зареєстрований поточним runtime InjectionScript. Параметри: ScriptIndex: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetScriptPath"]; ARGUMENT -&gt; position 1 ScriptIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ScriptIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 ScriptIndex; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetScriptPath(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetScriptPath"]`
- `ARGUMENT -> position 1 ScriptIndex; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetScriptPath`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetScriptPath(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptPath(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptPath(index: Int32)`
- `RESULT -> new InjectionValue(bridge.GetScriptPath(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetScriptPath(Arg(0)));`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-newmovexy"></a>
### `UO.newMoveXY`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.newMoveXY(Xdst: Variant, Ydst: Variant, Optimized: Variant, Accuracy: Variant, Running: Variant) -> Variant
UO.newMoveXY(Xdst: Variant, Ydst: Variant, Optimized: Variant, Accuracy: Variant, Running: Variant, StepCallback: Variant) -> Variant
```

**Описание**

UO.newMoveXY — function, зареєстрований поточним runtime InjectionScript. Параметри: Xdst: Variant, Ydst: Variant, Optimized: Variant, Accuracy: Variant, Running: Variant, StepCallback: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["newMoveXY"]; ARGUMENT -&gt; position 1 Xdst; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Xdst` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 Xdst; read by Arg |
| `Ydst` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 Ydst; read by Arg |
| `Optimized` | `Variant` | да | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | IGNORED ARGUMENT -&gt; position 3 Optimized; accepted by this overload but not consumed by its current runtime branch |
| `Accuracy` | `Variant` | да | — | non-negative tile distance; 0 means exact position where supported | ARGUMENT -&gt; position 4 Accuracy; read by Arg |
| `Running` | `Variant` | да | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | ARGUMENT -&gt; position 5 Running; read by Arg |
| `StepCallback` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | IGNORED ARGUMENT -&gt; position 6 StepCallback; accepted by this overload but not consumed by its current runtime branch |

**Пример Yoko Script**

```vb
VAR value = UO.newMoveXY(UO.GetX(self), UO.GetY(self), TRUE, 1, TRUE, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["newMoveXY"]`
- `ARGUMENT -> position 1 Xdst; read by Arg`
- `ARGUMENT -> position 2 Ydst; read by Arg`
- `ARGUMENT -> position 4 Accuracy; read by Arg`
- `ARGUMENT -> position 5 Running; read by Arg`
- `IGNORED ARGUMENT -> position 3 Optimized; accepted by this overload but not consumed by its current runtime branch`
- `CALL -> InjectionApiUO.ExecuteStealthCompatibility.MoveTo`
- `STATE -> InjectionApiState.MoveCheckStamina`
- `STATE -> InjectionApiState.MoveExitOnDisconnect`
- `STATE -> InjectionApiState.MoveHeuristicMultiplier`
- `STATE -> InjectionApiState.MoveOpenDoor`
- `STATE -> InjectionApiState.MoveThroughCorner`
- `STATE -> InjectionApiState.MoveThroughNpc`
- `STATE -> InjectionApiState.MoveTurnCost`
- `BRIDGE CONTRACT -> IApiBridge.GetZ`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetZ(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.IsOnline`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.IsOnline()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline()`
- `BRIDGE CONTRACT -> IApiBridge.MoveTo`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.MoveTo(x: Int32, y: Int32, z: Int32, accuracy: Int32, running: Boolean, staminaThreshold: Int32, openDoor: Boolean, throughCorner: Boolean, throughNpcs: Boolean, heuristicMultiplier: Int32, turnCost: Int32, exitOnDisconnect: Boolean)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveTo(x: Int32, y: Int32, z: Int32, accuracy: Int32, running: Boolean, staminaThreshold: Int32, openDoor: Boolean, throughCorner: Boolean, throughNpcs: Boolean, heuristicMultiplier: Int32, turnCost: Int32, exitOnDisconnect: Boolean)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveTo(x: Int32, y: Int32, z: Int32, accuracy: Int32, running: Boolean, staminaThreshold: Int32, openDoor: Boolean, throughCorner: Boolean, throughNpcs: Boolean, heuristicMultiplier: Int32, turnCost: Int32, exitOnDisconnect: Boolean)`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `BRIDGE CONTRACT -> IApiBridge.Stamina`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Stamina: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Stamina()`
- `RESULT -> new InjectionValue(MoveTo(Arg(0), Arg(1), bridge.GetZ(bridge.Self), Arg(3), Arg(4) != 0))`
- `BRANCH LOGIC -> return new InjectionValue(MoveTo(Arg(0), Arg(1), bridge.GetZ(bridge.Self), Arg(3), Arg(4) != 0));`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `IGNORED ARGUMENT -> position 6 StepCallback; accepted by this overload but not consumed by its current runtime branch`

</details>

---

<a id="api-uo-setmulpath"></a>
### `UO.SetMulPath`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetMulPath(pathValue: Variant)
```

**Описание**

UO.SetMulPath — command, зареєстрований поточним runtime InjectionScript. Параметри: pathValue: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.SetMulPath; ARGUMENT CONTRACT -&gt; position 1 pathValue; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.SetMulPath(pathValue: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `pathValue` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 pathValue; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
UO.SetMulPath('script.sc')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.SetMulPath`
- `ARGUMENT CONTRACT -> position 1 pathValue; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.SetMulPath(pathValue: InjectionValue)`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-shardpath"></a>
### `UO.ShardPath`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ShardPath() -> Variant
```

**Описание**

UO.ShardPath — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ShardPath"]; BRIDGE CONTRACT -&gt; IApiBridge.CurrentProfilePath.


**Пример Yoko Script**

```vb
VAR value = UO.ShardPath()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ShardPath"]`
- `BRIDGE CONTRACT -> IApiBridge.CurrentProfilePath`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.CurrentProfilePath: String`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath: String`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_CurrentProfilePath()`
- `RESULT -> new InjectionValue(bridge.CurrentProfilePath)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.CurrentProfilePath);`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-stealthpath"></a>
### `UO.StealthPath`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.StealthPath() -> Variant
```

**Описание**

UO.StealthPath — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["StealthPath"]; BRIDGE CONTRACT -&gt; IApiBridge.ClientPath.


**Пример Yoko Script**

```vb
VAR value = UO.StealthPath()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["StealthPath"]`
- `BRIDGE CONTRACT -> IApiBridge.ClientPath`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ClientPath: String`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath: String`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_ClientPath()`
- `RESULT -> new InjectionValue(bridge.ClientPath)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.ClientPath);`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-stealthprofilepath"></a>
### `UO.StealthProfilePath`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.StealthProfilePath() -> Variant
```

**Описание**

UO.StealthProfilePath — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["StealthProfilePath"]; BRIDGE CONTRACT -&gt; IApiBridge.CurrentProfilePath.


**Пример Yoko Script**

```vb
VAR value = UO.StealthProfilePath()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["StealthProfilePath"]`
- `BRIDGE CONTRACT -> IApiBridge.CurrentProfilePath`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.CurrentProfilePath: String`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath: String`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_CurrentProfilePath()`
- `RESULT -> new InjectionValue(bridge.CurrentProfilePath)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.CurrentProfilePath);`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-track"></a>
### `UO.Track`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Track()
UO.Track(flag: Variant)
UO.Track(flagRaw: Variant, x: Variant, y: Variant)
```

**Описание**

UO.Track — command, зареєстрований поточним runtime InjectionScript. Параметри: flagRaw: Variant, x: Variant, y: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Track; ARGUMENT CONTRACT -&gt; position 1 flagRaw; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 x; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `flagRaw` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 flag; consumed by the registered native delegate in its declared positional order as Variant |
| `x` | `Variant` | нет | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 2 x; consumed by the registered native delegate in its declared positional order as Variant |
| `y` | `Variant` | нет | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 3 y; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
UO.Track(1, UO.GetX(self), UO.GetY(self))
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Track`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Track()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Track(x: Int32, y: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Track(x: Int32, y: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Track(x: Int32, y: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT CONTRACT -> position 1 flag; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Track(flag: InjectionValue)`
- `ARGUMENT CONTRACT -> position 1 flagRaw; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 x; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 3 y; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Track(flagRaw: InjectionValue, x: InjectionValue, y: InjectionValue)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Track(flag: Int32, x: Int32, y: Int32)`

</details>

---

