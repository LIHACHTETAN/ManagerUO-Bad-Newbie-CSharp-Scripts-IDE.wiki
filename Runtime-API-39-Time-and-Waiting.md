# Runtime API — Время и ожидание

**Категория Runtime:** Час і очікування · **Элементов:** 38

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Характеристики персонажа](Runtime-API-38-Character-Stats) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Чтение журнала →](Runtime-API-40-Journal-Reading)

## Команды раздела

- [`GetRunMountTimer`](#api-getrunmounttimer) — `Function`
- [`GetRunUnMountTimer`](#api-getrununmounttimer) — `Function`
- [`GetScriptName`](#api-getscriptname) — `Function`
- [`GetScriptsCount`](#api-getscriptscount) — `Function`
- [`GetScriptsList`](#api-getscriptslist) — `Function`
- [`GetScriptState`](#api-getscriptstate) — `Function`
- [`Timer`](#api-timer) — `Function`
- [`UO.AddRecall`](#api-uo-addrecall) — `Command`
- [`UO.CallSub`](#api-uo-callsub) — `Command`
- [`UO.ConnectedTime`](#api-uo-connectedtime) — `Function`
- [`UO.Date`](#api-uo-date) — `Function`
- [`UO.DisconnectedTime`](#api-uo-disconnectedtime) — `Function`
- [`UO.Exec`](#api-uo-exec) — `Command`
- [`UO.GetRunMountTimer`](#api-uo-getrunmounttimer) — `Function`
- [`UO.GetRunUnMountTimer`](#api-uo-getrununmounttimer) — `Function`
- [`UO.GetScriptName`](#api-uo-getscriptname) — `Function`
- [`UO.GetScriptsCount`](#api-uo-getscriptscount) — `Function`
- [`UO.GetScriptsList`](#api-uo-getscriptslist) — `Function`
- [`UO.GetScriptState`](#api-uo-getscriptstate) — `Function`
- [`UO.Hide`](#api-uo-hide) — `Command`
- [`UO.LineTime`](#api-uo-linetime) — `Function`
- [`UO.OpenIDE`](#api-uo-openide) — `Command`
- [`UO.PauseResumeScript`](#api-uo-pauseresumescript) — `Function`
- [`UO.Recall`](#api-uo-recall) — `Command`
- [`UO.SetRunMountTimer`](#api-uo-setrunmounttimer) — `Function`
- [`UO.SetRunUnmountTimer`](#api-uo-setrununmounttimer) — `Function`
- [`UO.SetScriptName`](#api-uo-setscriptname) — `Function`
- [`UO.StartScript`](#api-uo-startscript) — `Function`
- [`UO.StopAllScripts`](#api-uo-stopallscripts) — `Function`
- [`UO.StopScript`](#api-uo-stopscript) — `Function`
- [`UO.SubExists`](#api-uo-subexists) — `Function`
- [`UO.Terminate`](#api-uo-terminate) — `Command`
- [`UO.Time`](#api-uo-time) — `Function`
- [`UO.Timer`](#api-uo-timer) — `Function`
- [`UO.UpdateFigure`](#api-uo-updatefigure) — `Function`
- [`UO.Wait`](#api-uo-wait) — `Function`
- [`UO.Waiting`](#api-uo-waiting) — `Function`
- [`wait`](#api-wait) — `Command`

<a id="api-getrunmounttimer"></a>
### `GetRunMountTimer`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetRunMountTimer() -> Variant
```

**Описание**

GetRunMountTimer — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetRunMountTimer"]; STATE -&gt; InjectionApiState.RunMountTimer.


**Пример Yoko Script**

```vb
VAR value = UO.GetRunMountTimer()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetRunMountTimer"]`
- `STATE -> InjectionApiState.RunMountTimer`
- `RESULT -> new InjectionValue(state.RunMountTimer)`
- `BRANCH LOGIC -> return new InjectionValue(state.RunMountTimer);`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getrununmounttimer"></a>
### `GetRunUnMountTimer`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetRunUnMountTimer() -> Variant
```

**Описание**

GetRunUnMountTimer — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetRunUnMountTimer"]; STATE -&gt; InjectionApiState.RunUnmountTimer.


**Пример Yoko Script**

```vb
VAR value = UO.GetRunUnMountTimer()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetRunUnMountTimer"]`
- `STATE -> InjectionApiState.RunUnmountTimer`
- `RESULT -> new InjectionValue(state.RunUnmountTimer)`
- `BRANCH LOGIC -> return new InjectionValue(state.RunUnmountTimer);`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getscriptname"></a>
### `GetScriptName`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetScriptName(ScriptIndex: Variant) -> Variant
```

**Описание**

GetScriptName — function, зареєстрований поточним runtime InjectionScript. Параметри: ScriptIndex: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetScriptName"]; ARGUMENT -&gt; position 1 ScriptIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ScriptIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 ScriptIndex; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetScriptName(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetScriptName"]`
- `ARGUMENT -> position 1 ScriptIndex; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetScriptName`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetScriptName(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptName(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptName(index: Int32)`
- `RESULT -> new InjectionValue(bridge.GetScriptName(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetScriptName(Arg(0)));`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-getscriptscount"></a>
### `GetScriptsCount`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetScriptsCount() -> Variant
```

**Описание**

GetScriptsCount — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetScriptsCount"]; BRIDGE CONTRACT -&gt; IApiBridge.GetScriptsCount.


**Пример Yoko Script**

```vb
VAR value = UO.GetScriptsCount()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetScriptsCount"]`
- `BRIDGE CONTRACT -> IApiBridge.GetScriptsCount`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetScriptsCount()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptsCount()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptsCount()`
- `RESULT -> new InjectionValue(bridge.GetScriptsCount())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetScriptsCount());`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-getscriptslist"></a>
### `GetScriptsList`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetScriptsList() -> Variant
```

**Описание**

GetScriptsList — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetScriptsList"]; BRIDGE CONTRACT -&gt; IApiBridge.GetScriptsList.


**Пример Yoko Script**

```vb
VAR value = UO.GetScriptsList()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetScriptsList"]`
- `BRIDGE CONTRACT -> IApiBridge.GetScriptsList`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetScriptsList()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptsList()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptsList()`
- `RESULT -> new InjectionValue(bridge.GetScriptsList().Select(value => new InjectionValue(value)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetScriptsList().Select(value => new InjectionValue(value)).ToArray());`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-getscriptstate"></a>
### `GetScriptState`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetScriptState(ScriptIndex: Variant) -> Variant
```

**Описание**

GetScriptState — function, зареєстрований поточним runtime InjectionScript. Параметри: ScriptIndex: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetScriptState"]; ARGUMENT -&gt; position 1 ScriptIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ScriptIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 ScriptIndex; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetScriptState(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetScriptState"]`
- `ARGUMENT -> position 1 ScriptIndex; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetScriptState`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetScriptState(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptState(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptState(index: Int32)`
- `RESULT -> new InjectionValue(bridge.GetScriptState(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetScriptState(Arg(0)));`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-timer"></a>
### `Timer`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Decimal`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Timer() -> Decimal
```

**Описание**

Timer — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Decimal. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi.&lt;Register&gt;b__8_24; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Timer(); DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.Timer()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.<Register>b__8_24`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Timer()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-addrecall"></a>
### `UO.AddRecall`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.AddRecall(bookSerial: Variant)
```

**Описание**

UO.AddRecall — command, зареєстрований поточним runtime InjectionScript. Параметри: bookSerial: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["AddRecall"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `bookSerial` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 bookSerial: consumed by the AddRecall branch |

**Пример Yoko Script**

```vb
UO.AddRecall(self)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["AddRecall"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 bookSerial: consumed by the AddRecall branch`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-callsub"></a>
### `UO.CallSub`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.CallSub(subrutineName: String)
```

**Описание**

UO.CallSub — command, зареєстрований поточним runtime InjectionScript. Параметри: subrutineName: String. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.CallSub; ARGUMENT CONTRACT -&gt; position 1 subrutineName; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.CallSub(subrutineName: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `subrutineName` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 subrutineName; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
UO.CallSub('savedObject')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.CallSub`
- `ARGUMENT CONTRACT -> position 1 subrutineName; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.CallSub(subrutineName: String)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-connectedtime"></a>
### `UO.ConnectedTime`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ConnectedTime() -> Variant
```

**Описание**

UO.ConnectedTime — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ConnectedTime"]; STATE -&gt; InjectionApiState.ConnectedTime.


**Пример Yoko Script**

```vb
VAR success = UO.ConnectedTime()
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
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ConnectedTime"]`
- `STATE -> InjectionApiState.ConnectedTime`
- `CALL -> InjectionApiUO.UpdateConnectionState`
- `RESULT -> new InjectionValue(state.ConnectedTime == default(DateTime) ? 0d : state.ConnectedTime.ToOADate())`
- `BRANCH LOGIC -> UpdateConnectionState(); return new InjectionValue(state.ConnectedTime == default(DateTime) ? 0d : state.ConnectedTime.ToOADate());`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-date"></a>
### `UO.Date`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Date() -> Integer
```

**Описание**

UO.Date — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Date; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Date(); DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.Date()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Date`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Date()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-disconnectedtime"></a>
### `UO.DisconnectedTime`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.DisconnectedTime() -> Variant
```

**Описание**

UO.DisconnectedTime — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["DisconnectedTime"]; STATE -&gt; InjectionApiState.DisconnectedTime.


**Пример Yoko Script**

```vb
VAR value = UO.DisconnectedTime()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["DisconnectedTime"]`
- `STATE -> InjectionApiState.DisconnectedTime`
- `CALL -> InjectionApiUO.UpdateConnectionState`
- `RESULT -> new InjectionValue(state.DisconnectedTime.ToOADate())`
- `BRANCH LOGIC -> UpdateConnectionState(); return new InjectionValue(state.DisconnectedTime.ToOADate());`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-exec"></a>
### `UO.Exec`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Exec(parameters: String)
```

**Описание**

UO.Exec — command, зареєстрований поточним runtime InjectionScript. Параметри: parameters: String. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionRuntime.Exec; ARGUMENT CONTRACT -&gt; position 1 parameters; consumed by the registered native delegate in its declared positional order as String; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Exec(subrutineName: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `parameters` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 parameters; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
UO.Exec('value')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionRuntime.Exec`
- `ARGUMENT CONTRACT -> position 1 parameters; consumed by the registered native delegate in its declared positional order as String`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Exec(subrutineName: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exec(subrutineName: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exec(subrutineName: String)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getrunmounttimer"></a>
### `UO.GetRunMountTimer`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetRunMountTimer() -> Variant
```

**Описание**

GetRunMountTimer — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetRunMountTimer"]; STATE -&gt; InjectionApiState.RunMountTimer.


**Пример Yoko Script**

```vb
VAR value = UO.GetRunMountTimer()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetRunMountTimer"]`
- `STATE -> InjectionApiState.RunMountTimer`
- `RESULT -> new InjectionValue(state.RunMountTimer)`
- `BRANCH LOGIC -> return new InjectionValue(state.RunMountTimer);`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getrununmounttimer"></a>
### `UO.GetRunUnMountTimer`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetRunUnMountTimer() -> Variant
```

**Описание**

GetRunUnMountTimer — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetRunUnMountTimer"]; STATE -&gt; InjectionApiState.RunUnmountTimer.


**Пример Yoko Script**

```vb
VAR value = UO.GetRunUnMountTimer()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetRunUnMountTimer"]`
- `STATE -> InjectionApiState.RunUnmountTimer`
- `RESULT -> new InjectionValue(state.RunUnmountTimer)`
- `BRANCH LOGIC -> return new InjectionValue(state.RunUnmountTimer);`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getscriptname"></a>
### `UO.GetScriptName`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetScriptName(ScriptIndex: Variant) -> Variant
```

**Описание**

GetScriptName — function, зареєстрований поточним runtime InjectionScript. Параметри: ScriptIndex: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetScriptName"]; ARGUMENT -&gt; position 1 ScriptIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ScriptIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 ScriptIndex; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetScriptName(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetScriptName"]`
- `ARGUMENT -> position 1 ScriptIndex; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetScriptName`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetScriptName(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptName(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptName(index: Int32)`
- `RESULT -> new InjectionValue(bridge.GetScriptName(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetScriptName(Arg(0)));`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-getscriptscount"></a>
### `UO.GetScriptsCount`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetScriptsCount() -> Variant
```

**Описание**

GetScriptsCount — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetScriptsCount"]; BRIDGE CONTRACT -&gt; IApiBridge.GetScriptsCount.


**Пример Yoko Script**

```vb
VAR value = UO.GetScriptsCount()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetScriptsCount"]`
- `BRIDGE CONTRACT -> IApiBridge.GetScriptsCount`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetScriptsCount()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptsCount()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptsCount()`
- `RESULT -> new InjectionValue(bridge.GetScriptsCount())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetScriptsCount());`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-getscriptslist"></a>
### `UO.GetScriptsList`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetScriptsList() -> Variant
```

**Описание**

GetScriptsList — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetScriptsList"]; BRIDGE CONTRACT -&gt; IApiBridge.GetScriptsList.


**Пример Yoko Script**

```vb
VAR value = UO.GetScriptsList()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetScriptsList"]`
- `BRIDGE CONTRACT -> IApiBridge.GetScriptsList`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetScriptsList()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptsList()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptsList()`
- `RESULT -> new InjectionValue(bridge.GetScriptsList().Select(value => new InjectionValue(value)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetScriptsList().Select(value => new InjectionValue(value)).ToArray());`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-getscriptstate"></a>
### `UO.GetScriptState`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetScriptState(ScriptIndex: Variant) -> Variant
```

**Описание**

GetScriptState — function, зареєстрований поточним runtime InjectionScript. Параметри: ScriptIndex: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetScriptState"]; ARGUMENT -&gt; position 1 ScriptIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ScriptIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 ScriptIndex; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetScriptState(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetScriptState"]`
- `ARGUMENT -> position 1 ScriptIndex; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetScriptState`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetScriptState(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptState(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptState(index: Int32)`
- `RESULT -> new InjectionValue(bridge.GetScriptState(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetScriptState(Arg(0)));`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-hide"></a>
### `UO.Hide`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Hide()
```

**Описание**

UO.Hide — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["Hide"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.


**Пример Yoko Script**

```vb
UO.Hide()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["Hide"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-linetime"></a>
### `UO.LineTime`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.LineTime() -> Variant
```

**Описание**

UO.LineTime — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["LineTime"]; BRIDGE CONTRACT -&gt; IApiBridge.JournalTimestamp.


**Пример Yoko Script**

```vb
VAR value = UO.LineTime()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["LineTime"]`
- `BRIDGE CONTRACT -> IApiBridge.JournalTimestamp`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.JournalTimestamp(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalTimestamp(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalTimestamp(index: Int32)`
- `RESULT -> new InjectionValue(foundedTextIndex >= 0 ? bridge.JournalTimestamp(foundedTextIndex) : 0d)`
- `BRANCH LOGIC -> return new InjectionValue(foundedTextIndex >= 0 ? bridge.JournalTimestamp(foundedTextIndex) : 0d);`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-openide"></a>
### `UO.OpenIDE`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.OpenIDE()
UO.OpenIDE(filePath: Variant)
```

**Описание**

UO.OpenIDE — command, зареєстрований поточним runtime InjectionScript. Параметри: filePath: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.OpenIDE; ARGUMENT CONTRACT -&gt; position 1 filePath; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.OpenIDE(filePath: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `filePath` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 filePath; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
UO.OpenIDE('script.sc')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.OpenIDE`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.OpenIDE()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.OpenIDE(filePath: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenIDE(filePath: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenIDE(filePath: String)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT CONTRACT -> position 1 filePath; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.OpenIDE(filePath: InjectionValue)`

</details>

---

<a id="api-uo-pauseresumescript"></a>
### `UO.PauseResumeScript`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.PauseResumeScript(ScriptIndex: Variant) -> Variant
```

**Описание**

UO.PauseResumeScript — function, зареєстрований поточним runtime InjectionScript. Параметри: ScriptIndex: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["PauseResumeScript"]; ARGUMENT -&gt; position 1 ScriptIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ScriptIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 ScriptIndex; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.PauseResumeScript(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["PauseResumeScript"]`
- `ARGUMENT -> position 1 ScriptIndex; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.PauseResumeScript`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.PauseResumeScript(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PauseResumeScript(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PauseResumeScript(index: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.PauseResumeScript(Arg(0)); return InjectionValue.Unit;`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-recall"></a>
### `UO.Recall`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Recall()
UO.Recall(target: Variant)
```

**Описание**

UO.Recall — command, зареєстрований поточним runtime InjectionScript. Параметри: target: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["Recall"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `target` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 target: consumed by the Recall branch |

**Пример Yoko Script**

```vb
UO.Recall(self)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["Recall"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT -> position 1 target: consumed by the Recall branch`

</details>

---

<a id="api-uo-setrunmounttimer"></a>
### `UO.SetRunMountTimer`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetRunMountTimer(Value: Variant) -> Variant
```

**Описание**

UO.SetRunMountTimer — function, зареєстрований поточним runtime InjectionScript. Параметри: Value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["SetRunMountTimer"]; ARGUMENT -&gt; position 1 Value; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 Value; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.SetRunMountTimer(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["SetRunMountTimer"]`
- `ARGUMENT -> position 1 Value; read by Arg`
- `STATE -> InjectionApiState.RunMountTimer`
- `CALL -> InjectionApiUO.ClampMoveTimer`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> state.RunMountTimer = ClampMoveTimer(Arg(0)); return InjectionValue.Unit;`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-setrununmounttimer"></a>
### `UO.SetRunUnmountTimer`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetRunUnmountTimer(Value: Variant) -> Variant
```

**Описание**

UO.SetRunUnmountTimer — function, зареєстрований поточним runtime InjectionScript. Параметри: Value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["SetRunUnmountTimer"]; ARGUMENT -&gt; position 1 Value; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 Value; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.SetRunUnmountTimer(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["SetRunUnmountTimer"]`
- `ARGUMENT -> position 1 Value; read by Arg`
- `STATE -> InjectionApiState.RunUnmountTimer`
- `CALL -> InjectionApiUO.ClampMoveTimer`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> state.RunUnmountTimer = ClampMoveTimer(Arg(0)); return InjectionValue.Unit;`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-setscriptname"></a>
### `UO.SetScriptName`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetScriptName(ScriptIndex: Variant, Value: Variant) -> Variant
```

**Описание**

UO.SetScriptName — function, зареєстрований поточним runtime InjectionScript. Параметри: ScriptIndex: Variant, Value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["SetScriptName"]; ARGUMENT -&gt; position 1 ScriptIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ScriptIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 ScriptIndex; read by Arg |
| `Value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 Value; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.SetScriptName(1, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["SetScriptName"]`
- `ARGUMENT -> position 1 ScriptIndex; read by Arg`
- `ARGUMENT -> position 2 Value; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.SetScriptName`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SetScriptName(index: Int32, name: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetScriptName(index: Int32, name: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetScriptName(index: Int32, name: String)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.SetScriptName(Arg(0), Text(1)); return InjectionValue.Unit;`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-startscript"></a>
### `UO.StartScript`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.StartScript(ScriptPath: Variant) -> Variant
```

**Описание**

UO.StartScript — function, зареєстрований поточним runtime InjectionScript. Параметри: ScriptPath: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["StartScript"]; ARGUMENT -&gt; position 1 ScriptPath; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ScriptPath` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 ScriptPath; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.StartScript('script.sc')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["StartScript"]`
- `ARGUMENT -> position 1 ScriptPath; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.StartScript`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.StartScript(path: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StartScript(path: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StartScript(path: String)`
- `RESULT -> new InjectionValue(bridge.StartScript(Text(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.StartScript(Text(0)));`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-stopallscripts"></a>
### `UO.StopAllScripts`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.StopAllScripts() -> Variant
```

**Описание**

UO.StopAllScripts — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["StopAllScripts"]; BRIDGE CONTRACT -&gt; IApiBridge.StopAllScripts.


**Пример Yoko Script**

```vb
VAR value = UO.StopAllScripts()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["StopAllScripts"]`
- `BRIDGE CONTRACT -> IApiBridge.StopAllScripts`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.StopAllScripts()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopAllScripts()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopAllScripts()`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.StopAllScripts(); return InjectionValue.Unit;`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-stopscript"></a>
### `UO.StopScript`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.StopScript(ScriptIndex: Variant) -> Variant
```

**Описание**

UO.StopScript — function, зареєстрований поточним runtime InjectionScript. Параметри: ScriptIndex: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["StopScript"]; ARGUMENT -&gt; position 1 ScriptIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ScriptIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 ScriptIndex; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.StopScript(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["StopScript"]`
- `ARGUMENT -> position 1 ScriptIndex; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.StopScript`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.StopScript(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopScript(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopScript(index: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.StopScript(Arg(0)); return InjectionValue.Unit;`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-subexists"></a>
### `UO.SubExists`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SubExists(subrutineName: String) -> Integer
```

**Описание**

UO.SubExists — function, зареєстрований поточним runtime InjectionScript. Параметри: subrutineName: String. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.SubExists; ARGUMENT CONTRACT -&gt; position 1 subrutineName; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.SubExists(subrutineName: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `subrutineName` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 subrutineName; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.SubExists('savedObject')
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.SubExists`
- `ARGUMENT CONTRACT -> position 1 subrutineName; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.SubExists(subrutineName: String)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SubExists(subrutineName: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SubExists(subrutineName: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SubExists(subrutineName: String)`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-terminate"></a>
### `UO.Terminate`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Terminate(subrutineName: String)
```

**Описание**

UO.Terminate — command, зареєстрований поточним runtime InjectionScript. Параметри: subrutineName: String. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Terminate; ARGUMENT CONTRACT -&gt; position 1 subrutineName; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Terminate(subrutineName: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `subrutineName` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 subrutineName; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
UO.Terminate('savedObject')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Terminate`
- `ARGUMENT CONTRACT -> position 1 subrutineName; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Terminate(subrutineName: String)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Terminate(subrutineName: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Terminate(subrutineName: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Terminate(subrutineName: String)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-time"></a>
### `UO.Time`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Time() -> Integer
```

**Описание**

UO.Time — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Time; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Time(); DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.Time()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Time`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Time()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-timer"></a>
### `UO.Timer`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Timer() -> Integer
```

**Описание**

Timer — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Decimal. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi.&lt;Register&gt;b__8_24; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Timer(); DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.Timer()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Timer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Timer()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-updatefigure"></a>
### `UO.UpdateFigure`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.UpdateFigure(FigureID: Variant, figure: Variant) -> Variant
```

**Описание**

UO.UpdateFigure — function, зареєстрований поточним runtime InjectionScript. Параметри: FigureID: Variant, figure: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["UpdateFigure"]; ARGUMENT -&gt; position 1 FigureID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `FigureID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 FigureID; read by Arg |
| `figure` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 figure; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.UpdateFigure(self, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["UpdateFigure"]`
- `ARGUMENT -> position 1 FigureID; read by Arg`
- `ARGUMENT -> position 2 figure; read by Text`
- `STATE -> InjectionApiState.MapFigures`
- `RESULT -> InjectionValue.False`
- `RESULT -> InjectionValue.True`
- `BRANCH LOGIC -> if (!state.MapFigures.ContainsKey(Arg(0))) return InjectionValue.False; state.MapFigures[Arg(0)] = Text(1); return InjectionValue.True;`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-wait"></a>
### `UO.Wait`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Wait(WaitTimeMS: Variant) -> Variant
```

**Описание**

UO.Wait — function, зареєстрований поточним runtime InjectionScript. Параметри: WaitTimeMS: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["Wait"]; ARGUMENT -&gt; position 1 WaitTimeMS; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `WaitTimeMS` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 WaitTimeMS; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.Wait(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Wait"]`
- `ARGUMENT -> position 1 WaitTimeMS; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.Wait`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Wait(ms: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait(ms: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait(ms: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.Wait(Arg(0)); return InjectionValue.Unit;`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.Wait(ms: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-waiting"></a>
### `UO.Waiting`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Waiting() -> Integer
```

**Описание**

UO.Waiting — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Waiting; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Waiting(); DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.Waiting()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Waiting`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Waiting()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-wait"></a>
### `wait`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
wait(ms: Integer)
```

**Описание**

UO.Wait — function, зареєстрований поточним runtime InjectionScript. Параметри: WaitTimeMS: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["Wait"]; ARGUMENT -&gt; position 1 WaitTimeMS; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ms` | `Integer` | да | — | non-negative milliseconds; 3000 = 3 seconds | ARGUMENT CONTRACT -&gt; position 1 ms; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR value = UO.Wait(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.Wait`
- `ARGUMENT CONTRACT -> position 1 ms; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.Wait(ms: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

