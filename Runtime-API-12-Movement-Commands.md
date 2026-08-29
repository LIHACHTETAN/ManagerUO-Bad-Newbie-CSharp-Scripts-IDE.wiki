# Runtime API — Команды движения

**Категория Runtime:** Команди руху · **Элементов:** 40

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Команды каста](Runtime-API-11-Casting-Commands) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Контейнеры →](Runtime-API-13-Containers)

## Команды раздела

- [`GetDirection`](#api-getdirection) — `Function`
- [`GetNextStepZ`](#api-getnextstepz) — `Function`
- [`GetWalkMountTimer`](#api-getwalkmounttimer) — `Function`
- [`GetWalkUnmountTimer`](#api-getwalkunmounttimer) — `Function`
- [`UO.AddStep`](#api-uo-addstep) — `Command`
- [`UO.CancelMove`](#api-uo-cancelmove) — `Command`
- [`UO.FixWalk`](#api-uo-fixwalk) — `Command`
- [`UO.GetDirection`](#api-uo-getdirection) — `Function`
- [`UO.GetNextStepZ`](#api-uo-getnextstepz) — `Function`
- [`UO.GetWalkMountTimer`](#api-uo-getwalkmounttimer) — `Function`
- [`UO.GetWalkUnmountTimer`](#api-uo-getwalkunmounttimer) — `Function`
- [`UO.LastStepQUsedDoor`](#api-uo-laststepquseddoor) — `Function`
- [`UO.MassMove`](#api-uo-massmove) — `Command`
- [`UO.MassPriceMove`](#api-uo-masspricemove) — `Command`
- [`UO.Move`](#api-uo-move) — `Function`
- [`UO.moveBetweenTwoCorners`](#api-uo-movebetweentwocorners) — `Function`
- [`UO.MoveBoat`](#api-uo-moveboat) — `Function`
- [`UO.moveExitOnDisconnect`](#api-uo-moveexitondisconnect) — `Function`
- [`UO.moveHeuristicMult`](#api-uo-moveheuristicmult) — `Function`
- [`UO.MoveItem`](#api-uo-moveitem) — `Function`
- [`UO.MoveItems`](#api-uo-moveitems) — `Function`
- [`UO.MoveOff`](#api-uo-moveoff) — `Command`
- [`UO.MoveOn`](#api-uo-moveon) — `Command`
- [`UO.MoverStop`](#api-uo-moverstop) — `Function`
- [`UO.moveTurnCost`](#api-uo-moveturncost) — `Function`
- [`UO.MoveXY`](#api-uo-movexy) — `Function`
- [`UO.MoveXYZ`](#api-uo-movexyz) — `Function`
- [`UO.PMove`](#api-uo-pmove) — `Command`
- [`UO.PredictedDirection`](#api-uo-predicteddirection) — `Function`
- [`UO.RemoveEarrings`](#api-uo-removeearrings) — `Command`
- [`UO.RemoveFigure`](#api-uo-removefigure) — `Function`
- [`UO.RemoveFromParty`](#api-uo-removefromparty) — `Function`
- [`UO.RemoveHat`](#api-uo-removehat) — `Command`
- [`UO.RemoveNeckless`](#api-uo-removeneckless) — `Command`
- [`UO.RemoveRing`](#api-uo-removering) — `Command`
- [`UO.RemoveUserStatic`](#api-uo-removeuserstatic) — `Function`
- [`UO.Specmove`](#api-uo-specmove) — `Command`
- [`UO.Step`](#api-uo-step) — `Function`
- [`UO.StepQ`](#api-uo-stepq) — `Function`
- [`UO.StopBoat`](#api-uo-stopboat) — `Function`

<a id="api-getdirection"></a>
### `GetDirection`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetDirection() -> Integer
GetDirection(ObjID: Variant) -> Variant
GetDirection -> Integer
```

**Описание**

GetDirection — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetDirection"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetDirection(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__30`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__30`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetDirection"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetDir`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetDir(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir(id: Int32)`
- `RESULT -> new InjectionValue(bridge.GetDir(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetDir(Arg(0)));`

</details>

---

<a id="api-getnextstepz"></a>
### `GetNextStepZ`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetNextStepZ(CurrX: Variant, CurrY: Variant, DestX: Variant, DestY: Variant, WorldNum: Variant, CurrZ: Variant) -> Variant
```

**Описание**

GetNextStepZ — function, зареєстрований поточним runtime InjectionScript. Параметри: CurrX: Variant, CurrY: Variant, DestX: Variant, DestY: Variant, WorldNum: Variant, CurrZ: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetNextStepZ"]; ARGUMENT -&gt; position 1 CurrX; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `CurrX` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 CurrX; read by Arg |
| `CurrY` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 CurrY; read by Arg |
| `DestX` | `Variant` | да | — | backpack \| ground \| self \| saved object name \| hexadecimal or decimal serial \| -1 | ARGUMENT -&gt; position 3 DestX; read by Arg |
| `DestY` | `Variant` | да | — | backpack \| ground \| self \| saved object name \| hexadecimal or decimal serial \| -1 | ARGUMENT -&gt; position 4 DestY; read by Arg |
| `WorldNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 5 WorldNum; read by Arg |
| `CurrZ` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 6 CurrZ; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetNextStepZ(1, 1, backpack, backpack, 1, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetNextStepZ"]`
- `ARGUMENT -> position 1 CurrX; read by Arg`
- `ARGUMENT -> position 2 CurrY; read by Arg`
- `ARGUMENT -> position 3 DestX; read by Arg`
- `ARGUMENT -> position 4 DestY; read by Arg`
- `ARGUMENT -> position 5 WorldNum; read by Arg`
- `ARGUMENT -> position 6 CurrZ; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.CheckWorldStep`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.CheckWorldStep(currentX: Int32, currentY: Int32, currentZ: Int32, destinationX: Int32, destinationY: Int32, map: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckWorldStep(currentX: Int32, currentY: Int32, currentZ: Int32, destinationX: Int32, destinationY: Int32, map: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckWorldStep(currentX: Int32, currentY: Int32, currentZ: Int32, destinationX: Int32, destinationY: Int32, map: Int32)`
- `RESULT -> new InjectionValue(step.Length > 1 ? step[1] : Arg(5))`
- `BRANCH LOGIC -> { int[] step = bridge.CheckWorldStep(Arg(0), Arg(1), Arg(5), Arg(2), Arg(3), Arg(4)); return new InjectionValue(step.Length > 1 ? step[1] : Arg(5)); }`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-getwalkmounttimer"></a>
### `GetWalkMountTimer`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetWalkMountTimer() -> Variant
```

**Описание**

GetWalkMountTimer — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetWalkMountTimer"]; STATE -&gt; InjectionApiState.WalkMountTimer.


**Пример Yoko Script**

```vb
VAR value = UO.GetWalkMountTimer()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetWalkMountTimer"]`
- `STATE -> InjectionApiState.WalkMountTimer`
- `RESULT -> new InjectionValue(state.WalkMountTimer)`
- `BRANCH LOGIC -> return new InjectionValue(state.WalkMountTimer);`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getwalkunmounttimer"></a>
### `GetWalkUnmountTimer`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetWalkUnmountTimer() -> Variant
```

**Описание**

GetWalkUnmountTimer — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetWalkUnmountTimer"]; STATE -&gt; InjectionApiState.WalkUnmountTimer.


**Пример Yoko Script**

```vb
VAR value = UO.GetWalkUnmountTimer()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetWalkUnmountTimer"]`
- `STATE -> InjectionApiState.WalkUnmountTimer`
- `RESULT -> new InjectionValue(state.WalkUnmountTimer)`
- `BRANCH LOGIC -> return new InjectionValue(state.WalkUnmountTimer);`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-addstep"></a>
### `UO.AddStep`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.AddStep(directions: Variant)
```

**Описание**

UO.AddStep — command, зареєстрований поточним runtime InjectionScript. Параметри: directions: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["AddStep"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `directions` | `Variant` | да | — | 0=N \| 1=NE \| 2=E \| 3=SE \| 4=S \| 5=SW \| 6=W \| 7=NW | ARGUMENT -&gt; position 1 directions: consumed by the AddStep branch |

**Пример Yoko Script**

```vb
UO.AddStep(0)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["AddStep"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 directions: consumed by the AddStep branch`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-cancelmove"></a>
### `UO.CancelMove`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.CancelMove()
```

**Описание**

UO.CancelMove — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["CancelMove"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.


**Пример Yoko Script**

```vb
UO.CancelMove()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["CancelMove"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-fixwalk"></a>
### `UO.FixWalk`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.FixWalk()
```

**Описание**

UO.FixWalk — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["FixWalk"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.


**Пример Yoko Script**

```vb
UO.FixWalk()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["FixWalk"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getdirection"></a>
### `UO.GetDirection`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetDirection() -> Integer
UO.GetDirection(ObjID: Variant) -> Variant
UO.GetDirection -> Integer
```

**Описание**

GetDirection — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetDirection"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetDirection(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__30`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__30`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetDirection"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetDir`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetDir(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir(id: Int32)`
- `RESULT -> new InjectionValue(bridge.GetDir(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetDir(Arg(0)));`

</details>

---

<a id="api-uo-getnextstepz"></a>
### `UO.GetNextStepZ`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetNextStepZ(CurrX: Variant, CurrY: Variant, DestX: Variant, DestY: Variant, WorldNum: Variant, CurrZ: Variant) -> Variant
```

**Описание**

GetNextStepZ — function, зареєстрований поточним runtime InjectionScript. Параметри: CurrX: Variant, CurrY: Variant, DestX: Variant, DestY: Variant, WorldNum: Variant, CurrZ: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetNextStepZ"]; ARGUMENT -&gt; position 1 CurrX; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `CurrX` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 CurrX; read by Arg |
| `CurrY` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 CurrY; read by Arg |
| `DestX` | `Variant` | да | — | backpack \| ground \| self \| saved object name \| hexadecimal or decimal serial \| -1 | ARGUMENT -&gt; position 3 DestX; read by Arg |
| `DestY` | `Variant` | да | — | backpack \| ground \| self \| saved object name \| hexadecimal or decimal serial \| -1 | ARGUMENT -&gt; position 4 DestY; read by Arg |
| `WorldNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 5 WorldNum; read by Arg |
| `CurrZ` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 6 CurrZ; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetNextStepZ(1, 1, backpack, backpack, 1, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetNextStepZ"]`
- `ARGUMENT -> position 1 CurrX; read by Arg`
- `ARGUMENT -> position 2 CurrY; read by Arg`
- `ARGUMENT -> position 3 DestX; read by Arg`
- `ARGUMENT -> position 4 DestY; read by Arg`
- `ARGUMENT -> position 5 WorldNum; read by Arg`
- `ARGUMENT -> position 6 CurrZ; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.CheckWorldStep`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.CheckWorldStep(currentX: Int32, currentY: Int32, currentZ: Int32, destinationX: Int32, destinationY: Int32, map: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckWorldStep(currentX: Int32, currentY: Int32, currentZ: Int32, destinationX: Int32, destinationY: Int32, map: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckWorldStep(currentX: Int32, currentY: Int32, currentZ: Int32, destinationX: Int32, destinationY: Int32, map: Int32)`
- `RESULT -> new InjectionValue(step.Length > 1 ? step[1] : Arg(5))`
- `BRANCH LOGIC -> { int[] step = bridge.CheckWorldStep(Arg(0), Arg(1), Arg(5), Arg(2), Arg(3), Arg(4)); return new InjectionValue(step.Length > 1 ? step[1] : Arg(5)); }`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-getwalkmounttimer"></a>
### `UO.GetWalkMountTimer`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetWalkMountTimer() -> Variant
```

**Описание**

GetWalkMountTimer — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetWalkMountTimer"]; STATE -&gt; InjectionApiState.WalkMountTimer.


**Пример Yoko Script**

```vb
VAR value = UO.GetWalkMountTimer()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetWalkMountTimer"]`
- `STATE -> InjectionApiState.WalkMountTimer`
- `RESULT -> new InjectionValue(state.WalkMountTimer)`
- `BRANCH LOGIC -> return new InjectionValue(state.WalkMountTimer);`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getwalkunmounttimer"></a>
### `UO.GetWalkUnmountTimer`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetWalkUnmountTimer() -> Variant
```

**Описание**

GetWalkUnmountTimer — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetWalkUnmountTimer"]; STATE -&gt; InjectionApiState.WalkUnmountTimer.


**Пример Yoko Script**

```vb
VAR value = UO.GetWalkUnmountTimer()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetWalkUnmountTimer"]`
- `STATE -> InjectionApiState.WalkUnmountTimer`
- `RESULT -> new InjectionValue(state.WalkUnmountTimer)`
- `BRANCH LOGIC -> return new InjectionValue(state.WalkUnmountTimer);`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-laststepquseddoor"></a>
### `UO.LastStepQUsedDoor`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.LastStepQUsedDoor() -> Variant
UO.LastStepQUsedDoor(value: Variant) -> Variant
```

**Описание**

UO.LastStepQUsedDoor — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["LastStepQUsedDoor"]; ARGUMENT -&gt; position 1 value; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 arg1; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.LastStepQUsedDoor(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["LastStepQUsedDoor"]`
- `ARGUMENT -> position 1 arg1; read by Arg`
- `STATE -> InjectionApiState.LastStepUsedDoor`
- `RESULT -> new InjectionValue(state.LastStepUsedDoor)`
- `BRANCH LOGIC -> if (arguments.Length > 0) state.LastStepUsedDoor = Arg(0); return new InjectionValue(state.LastStepUsedDoor);`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `ARGUMENT -> position 1 value; read by Arg`

</details>

---

<a id="api-uo-massmove"></a>
### `UO.MassMove`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.MassMove(source: Variant, destination: Variant)
UO.MassMove(source: Variant, destination: Variant, delay: Variant)
UO.MassMove(type: Variant, color: Variant, source: Variant, destination: Variant, x: Variant, y: Variant, z: Variant, delay: Variant)
```

**Описание**

UO.MassMove — command, зареєстрований поточним runtime InjectionScript. Параметри: type: Variant, color: Variant, source: Variant, destination: Variant, x: Variant, y: Variant, z: Variant, delay: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["MassMove"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `type` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 1 source: consumed by the MassMove branch |
| `color` | `Variant` | да | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT -&gt; position 2 destination: consumed by the MassMove branch |
| `source` | `Variant` | нет | — | backpack \| ground \| self \| saved object name \| hexadecimal or decimal serial \| -1 | ARGUMENT -&gt; position 3 delay: consumed by the MassMove branch |
| `destination` | `Variant` | нет | — | backpack \| ground \| self \| saved object name \| hexadecimal or decimal serial \| -1 | ARGUMENT -&gt; position 4 destination: consumed by the MassMove branch |
| `x` | `Variant` | нет | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 5 x: consumed by the MassMove branch |
| `y` | `Variant` | нет | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 6 y: consumed by the MassMove branch |
| `z` | `Variant` | нет | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 7 z: consumed by the MassMove branch |
| `delay` | `Variant` | нет | — | non-negative milliseconds; 3000 = 3 seconds | ARGUMENT -&gt; position 8 delay: consumed by the MassMove branch |

**Пример Yoko Script**

```vb
UO.MassMove(0x0F43, -1, backpack, backpack, UO.GetX(self), UO.GetY(self), UO.GetZ(self), 3000)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["MassMove"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 source: consumed by the MassMove branch`
- `ARGUMENT -> position 2 destination: consumed by the MassMove branch`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `ARGUMENT -> position 3 delay: consumed by the MassMove branch`
- `ARGUMENT -> position 1 type: consumed by the MassMove branch`
- `ARGUMENT -> position 2 color: consumed by the MassMove branch`
- `ARGUMENT -> position 3 source: consumed by the MassMove branch`
- `ARGUMENT -> position 4 destination: consumed by the MassMove branch`
- `ARGUMENT -> position 5 x: consumed by the MassMove branch`
- `ARGUMENT -> position 6 y: consumed by the MassMove branch`
- `ARGUMENT -> position 7 z: consumed by the MassMove branch`
- `ARGUMENT -> position 8 delay: consumed by the MassMove branch`

</details>

---

<a id="api-uo-masspricemove"></a>
### `UO.MassPriceMove`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.MassPriceMove(type: Variant, destination: Variant, price: Variant)
```

**Описание**

UO.MassPriceMove — command, зареєстрований поточним runtime InjectionScript. Параметри: type: Variant, destination: Variant, price: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["MassPriceMove"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `type` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 1 type: consumed by the MassPriceMove branch |
| `destination` | `Variant` | да | — | backpack \| ground \| self \| saved object name \| hexadecimal or decimal serial \| -1 | ARGUMENT -&gt; position 2 destination: consumed by the MassPriceMove branch |
| `price` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 3 price: consumed by the MassPriceMove branch |

**Пример Yoko Script**

```vb
UO.MassPriceMove(0x0F43, backpack, 1)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["MassPriceMove"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 type: consumed by the MassPriceMove branch`
- `ARGUMENT -> position 2 destination: consumed by the MassPriceMove branch`
- `ARGUMENT -> position 3 price: consumed by the MassPriceMove branch`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-move"></a>
### `UO.Move`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Move() -> Integer
```

**Описание**

UO.Move — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Move; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Move(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Move().


**Пример Yoko Script**

```vb
VAR value = UO.Move()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Move`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Move()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Move()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Move()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Move()`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-movebetweentwocorners"></a>
### `UO.moveBetweenTwoCorners`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.moveBetweenTwoCorners() -> Variant
UO.moveBetweenTwoCorners(value: Variant) -> Variant
```

**Описание**

UO.moveBetweenTwoCorners — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["moveBetweenTwoCorners"]; ARGUMENT -&gt; position 1 value; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | ARGUMENT -&gt; position 1 arg1; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.moveBetweenTwoCorners(TRUE)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["moveBetweenTwoCorners"]`
- `ARGUMENT -> position 1 arg1; read by Arg`
- `STATE -> InjectionApiState.MoveBetweenTwoCorners`
- `RESULT -> new InjectionValue(state.MoveBetweenTwoCorners)`
- `BRANCH LOGIC -> if (arguments.Length > 0) state.MoveBetweenTwoCorners = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveBetweenTwoCorners);`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `ARGUMENT -> position 1 value; read by Arg`

</details>

---

<a id="api-uo-moveboat"></a>
### `UO.MoveBoat`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.MoveBoat(Direction: Variant, Speed: Variant) -> Variant
```

**Описание**

UO.MoveBoat — function, зареєстрований поточним runtime InjectionScript. Параметри: Direction: Variant, Speed: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["MoveBoat"]; ARGUMENT -&gt; position 1 Direction; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Direction` | `Variant` | да | — | 0=N \| 1=NE \| 2=E \| 3=SE \| 4=S \| 5=SW \| 6=W \| 7=NW | ARGUMENT -&gt; position 1 Direction; read by Arg |
| `Speed` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 Speed; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.MoveBoat(0, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["MoveBoat"]`
- `ARGUMENT -> position 1 Direction; read by Arg`
- `ARGUMENT -> position 2 Speed; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.MoveBoat`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.MoveBoat(direction: Int32, speed: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveBoat(direction: Int32, speed: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveBoat(direction: Int32, speed: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.MoveBoat(Arg(0), Arg(1)); return InjectionValue.Unit;`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-moveexitondisconnect"></a>
### `UO.moveExitOnDisconnect`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.moveExitOnDisconnect() -> Variant
UO.moveExitOnDisconnect(value: Variant) -> Variant
```

**Описание**

UO.moveExitOnDisconnect — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["moveExitOnDisconnect"]; ARGUMENT -&gt; position 1 value; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | ARGUMENT -&gt; position 1 arg1; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.moveExitOnDisconnect(TRUE)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["moveExitOnDisconnect"]`
- `ARGUMENT -> position 1 arg1; read by Arg`
- `STATE -> InjectionApiState.MoveExitOnDisconnect`
- `RESULT -> new InjectionValue(state.MoveExitOnDisconnect)`
- `BRANCH LOGIC -> if (arguments.Length > 0) state.MoveExitOnDisconnect = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveExitOnDisconnect);`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `ARGUMENT -> position 1 value; read by Arg`

</details>

---

<a id="api-uo-moveheuristicmult"></a>
### `UO.moveHeuristicMult`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.moveHeuristicMult() -> Variant
UO.moveHeuristicMult(value: Variant) -> Variant
```

**Описание**

UO.moveHeuristicMult — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["moveHeuristicMult"]; ARGUMENT -&gt; position 1 value; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 arg1; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.moveHeuristicMult(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["moveHeuristicMult"]`
- `ARGUMENT -> position 1 arg1; read by Arg`
- `STATE -> InjectionApiState.MoveHeuristicMultiplier`
- `RESULT -> new InjectionValue(state.MoveHeuristicMultiplier)`
- `BRANCH LOGIC -> if (arguments.Length > 0) state.MoveHeuristicMultiplier = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveHeuristicMultiplier);`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `ARGUMENT -> position 1 value; read by Arg`

</details>

---

<a id="api-uo-moveitem"></a>
### `UO.MoveItem`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.MoveItem(id: Variant) -> Integer
UO.MoveItem(id: Variant, amount: Variant) -> Integer
UO.MoveItem(id: Variant, amount: Variant, targetContainer: Variant) -> Integer
UO.MoveItem(id: Variant, amount: Variant, targetContainer: Variant, x: Variant, y: Variant, z: Variant) -> Integer
```

**Описание**

UO.MoveItem — function, зареєстрований поточним runtime InjectionScript. Параметри: id: Variant, amount: Variant, targetContainer: Variant, x: Variant, y: Variant, z: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.MoveItem; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 amount; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant |
| `amount` | `Variant` | нет | — | non-negative integer; 0 has command-specific meaning documented in its description | ARGUMENT CONTRACT -&gt; position 2 amount; consumed by the registered native delegate in its declared positional order as Variant |
| `targetContainer` | `Variant` | нет | — | backpack \| ground \| self \| saved object name \| hexadecimal or decimal serial \| -1 | ARGUMENT CONTRACT -&gt; position 3 targetContainer; consumed by the registered native delegate in its declared positional order as Variant |
| `x` | `Variant` | нет | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 4 x; consumed by the registered native delegate in its declared positional order as Variant |
| `y` | `Variant` | нет | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 5 y; consumed by the registered native delegate in its declared positional order as Variant |
| `z` | `Variant` | нет | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 6 z; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR serial = UO.MoveItem(self, 1, backpack, UO.GetX(self), UO.GetY(self), UO.GetZ(self))
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.MoveItem`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.MoveItem(id: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.MoveItem(id: Int32, amount: Int32, targetContainerId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItem(id: Int32, amount: Int32, targetContainerId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItem(id: Int32, amount: Int32, targetContainerId: Int32)`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`
- `ARGUMENT CONTRACT -> position 2 amount; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.MoveItem(id: InjectionValue, amount: InjectionValue)`
- `ARGUMENT CONTRACT -> position 3 targetContainer; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.MoveItem(id: InjectionValue, amount: InjectionValue, targetContainer: InjectionValue)`
- `ARGUMENT CONTRACT -> position 4 x; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 5 y; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 6 z; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.MoveItem(id: InjectionValue, amount: InjectionValue, targetContainer: InjectionValue, x: InjectionValue, y: InjectionValue, z: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.MoveItem(id: Int32, amount: Int32, targetContainerId: Int32, x: Int32, y: Int32, z: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItem(id: Int32, amount: Int32, targetContainerId: Int32, x: Int32, y: Int32, z: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItem(id: Int32, amount: Int32, targetContainerId: Int32, x: Int32, y: Int32, z: Int32)`

</details>

---

<a id="api-uo-moveitems"></a>
### `UO.MoveItems`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.MoveItems(Container: Variant, ItemsType: Variant, ItemsColor: Variant, MoveIntoID: Variant, X: Variant, Y: Variant, Z: Variant, DelayMS: Variant) -> Variant
```

**Описание**

UO.MoveItems — function, зареєстрований поточним runtime InjectionScript. Параметри: Container: Variant, ItemsType: Variant, ItemsColor: Variant, MoveIntoID: Variant, X: Variant, Y: Variant, Z: Variant, DelayMS: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["MoveItems"]; ARGUMENT -&gt; position 1 Container; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Container` | `Variant` | да | — | backpack \| ground \| self \| saved object name \| hexadecimal or decimal serial \| -1 | ARGUMENT -&gt; position 1 Container; read by Arg |
| `ItemsType` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 2 ItemsType; read by Arg |
| `ItemsColor` | `Variant` | да | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT -&gt; position 3 ItemsColor; read by Arg |
| `MoveIntoID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 4 MoveIntoID; read by Arg |
| `X` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 5 X; read by Arg |
| `Y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 6 Y; read by Arg |
| `Z` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 7 Z; read by Arg |
| `DelayMS` | `Variant` | да | — | non-negative milliseconds; 3000 = 3 seconds | ARGUMENT -&gt; position 8 DelayMS; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.MoveItems(backpack, 0x0F43, -1, self, UO.GetX(self), UO.GetY(self), UO.GetZ(self), 3000)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["MoveItems"]`
- `ARGUMENT -> position 1 Container; read by Arg`
- `ARGUMENT -> position 2 ItemsType; read by Arg`
- `ARGUMENT -> position 3 ItemsColor; read by Arg`
- `ARGUMENT -> position 4 MoveIntoID; read by Arg`
- `ARGUMENT -> position 5 X; read by Arg`
- `ARGUMENT -> position 6 Y; read by Arg`
- `ARGUMENT -> position 7 Z; read by Arg`
- `ARGUMENT -> position 8 DelayMS; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.MoveItems`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.MoveItems(sourceContainerId: Int32, type: Int32, color: Int32, targetContainerId: Int32, x: Int32, y: Int32, z: Int32, delayMs: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItems(sourceContainerId: Int32, type: Int32, color: Int32, targetContainerId: Int32, x: Int32, y: Int32, z: Int32, delayMs: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItems(sourceContainerId: Int32, type: Int32, color: Int32, targetContainerId: Int32, x: Int32, y: Int32, z: Int32, delayMs: Int32)`
- `RESULT -> new InjectionValue(bridge.MoveItems(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.MoveItems(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7)));`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-moveoff"></a>
### `UO.MoveOff`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.MoveOff()
```

**Описание**

UO.MoveOff — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.MoveOff; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.MoveOff(); DATA -&gt; script arguments -&gt; ClassicUO GameActions/client state -&gt; server packet or local client action.


**Пример Yoko Script**

```vb
UO.MoveOff()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.MoveOff`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.MoveOff()`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-moveon"></a>
### `UO.MoveOn`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.MoveOn()
```

**Описание**

UO.MoveOn — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.MoveOn; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.MoveOn(); DATA -&gt; script arguments -&gt; ClassicUO GameActions/client state -&gt; server packet or local client action.


**Пример Yoko Script**

```vb
UO.MoveOn()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.MoveOn`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.MoveOn()`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-moverstop"></a>
### `UO.MoverStop`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.MoverStop() -> Variant
```

**Описание**

UO.MoverStop — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["MoverStop"]; BRIDGE CONTRACT -&gt; IApiBridge.StopMoving.


**Пример Yoko Script**

```vb
VAR value = UO.MoverStop()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["MoverStop"]`
- `BRIDGE CONTRACT -> IApiBridge.StopMoving`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.StopMoving()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopMoving()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopMoving()`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.StopMoving(); return InjectionValue.Unit;`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-moveturncost"></a>
### `UO.moveTurnCost`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.moveTurnCost() -> Variant
UO.moveTurnCost(value: Variant) -> Variant
```

**Описание**

UO.moveTurnCost — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["moveTurnCost"]; ARGUMENT -&gt; position 1 value; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 arg1; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.moveTurnCost(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["moveTurnCost"]`
- `ARGUMENT -> position 1 arg1; read by Arg`
- `STATE -> InjectionApiState.MoveTurnCost`
- `RESULT -> new InjectionValue(state.MoveTurnCost)`
- `BRANCH LOGIC -> if (arguments.Length > 0) state.MoveTurnCost = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveTurnCost);`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `ARGUMENT -> position 1 value; read by Arg`

</details>

---

<a id="api-uo-movexy"></a>
### `UO.MoveXY`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.MoveXY(Xdst: Variant, Ydst: Variant, Optimized: Variant, Accuracy: Variant, Running: Variant) -> Variant
```

**Описание**

UO.MoveXY — function, зареєстрований поточним runtime InjectionScript. Параметри: Xdst: Variant, Ydst: Variant, Optimized: Variant, Accuracy: Variant, Running: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["MoveXY"]; ARGUMENT -&gt; position 1 Xdst; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Xdst` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 Xdst; read by Arg |
| `Ydst` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 Ydst; read by Arg |
| `Optimized` | `Variant` | да | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | IGNORED ARGUMENT -&gt; position 3 Optimized; accepted by this overload but not consumed by its current runtime branch |
| `Accuracy` | `Variant` | да | — | non-negative tile distance; 0 means exact position where supported | ARGUMENT -&gt; position 4 Accuracy; read by Arg |
| `Running` | `Variant` | да | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | ARGUMENT -&gt; position 5 Running; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.MoveXY(UO.GetX(self), UO.GetY(self), TRUE, 1, TRUE)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["MoveXY"]`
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

</details>

---

<a id="api-uo-movexyz"></a>
### `UO.MoveXYZ`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.MoveXYZ(Xdst: Variant, Ydst: Variant, Zdst: Variant, AccuracyXY: Variant, AccuracyZ: Variant, Running: Variant) -> Variant
```

**Описание**

UO.MoveXYZ — function, зареєстрований поточним runtime InjectionScript. Параметри: Xdst: Variant, Ydst: Variant, Zdst: Variant, AccuracyXY: Variant, AccuracyZ: Variant, Running: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["MoveXYZ"]; ARGUMENT -&gt; position 1 Xdst; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Xdst` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 Xdst; read by Arg |
| `Ydst` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 Ydst; read by Arg |
| `Zdst` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 3 Zdst; read by Arg |
| `AccuracyXY` | `Variant` | да | — | non-negative tile distance; 0 means exact position where supported | ARGUMENT -&gt; position 4 AccuracyXY; read by Arg |
| `AccuracyZ` | `Variant` | да | — | non-negative tile distance; 0 means exact position where supported | IGNORED ARGUMENT -&gt; position 5 AccuracyZ; accepted by this overload but not consumed by its current runtime branch |
| `Running` | `Variant` | да | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | ARGUMENT -&gt; position 6 Running; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.MoveXYZ(UO.GetX(self), UO.GetY(self), UO.GetZ(self), 1, 1, TRUE)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["MoveXYZ"]`
- `ARGUMENT -> position 1 Xdst; read by Arg`
- `ARGUMENT -> position 2 Ydst; read by Arg`
- `ARGUMENT -> position 3 Zdst; read by Arg`
- `ARGUMENT -> position 4 AccuracyXY; read by Arg`
- `ARGUMENT -> position 6 Running; read by Arg`
- `IGNORED ARGUMENT -> position 5 AccuracyZ; accepted by this overload but not consumed by its current runtime branch`
- `CALL -> InjectionApiUO.ExecuteStealthCompatibility.MoveTo`
- `STATE -> InjectionApiState.MoveCheckStamina`
- `STATE -> InjectionApiState.MoveExitOnDisconnect`
- `STATE -> InjectionApiState.MoveHeuristicMultiplier`
- `STATE -> InjectionApiState.MoveOpenDoor`
- `STATE -> InjectionApiState.MoveThroughCorner`
- `STATE -> InjectionApiState.MoveThroughNpc`
- `STATE -> InjectionApiState.MoveTurnCost`
- `BRIDGE CONTRACT -> IApiBridge.IsOnline`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.IsOnline()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline()`
- `BRIDGE CONTRACT -> IApiBridge.MoveTo`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.MoveTo(x: Int32, y: Int32, z: Int32, accuracy: Int32, running: Boolean, staminaThreshold: Int32, openDoor: Boolean, throughCorner: Boolean, throughNpcs: Boolean, heuristicMultiplier: Int32, turnCost: Int32, exitOnDisconnect: Boolean)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveTo(x: Int32, y: Int32, z: Int32, accuracy: Int32, running: Boolean, staminaThreshold: Int32, openDoor: Boolean, throughCorner: Boolean, throughNpcs: Boolean, heuristicMultiplier: Int32, turnCost: Int32, exitOnDisconnect: Boolean)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveTo(x: Int32, y: Int32, z: Int32, accuracy: Int32, running: Boolean, staminaThreshold: Int32, openDoor: Boolean, throughCorner: Boolean, throughNpcs: Boolean, heuristicMultiplier: Int32, turnCost: Int32, exitOnDisconnect: Boolean)`
- `BRIDGE CONTRACT -> IApiBridge.Stamina`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Stamina: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Stamina()`
- `RESULT -> new InjectionValue(MoveTo(Arg(0), Arg(1), Arg(2), Arg(3), Arg(5) != 0))`
- `BRANCH LOGIC -> return new InjectionValue(MoveTo(Arg(0), Arg(1), Arg(2), Arg(3), Arg(5) != 0));`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-pmove"></a>
### `UO.PMove`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.PMove(targetX: Integer, targetY: Integer)
UO.PMove(x: Integer, y: Integer, z: Integer)
```

**Описание**

UO.PMove — command, зареєстрований поточним runtime InjectionScript. Параметри: x: Integer, y: Integer, z: Integer. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.PMove; ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Integer; ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Integer.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `x` | `Integer` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 1 targetX; consumed by the registered native delegate in its declared positional order as Integer |
| `y` | `Integer` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 2 targetY; consumed by the registered native delegate in its declared positional order as Integer |
| `z` | `Integer` | нет | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 3 z; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
UO.PMove(UO.GetX(self), UO.GetY(self), UO.GetZ(self))
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.PMove`
- `ARGUMENT CONTRACT -> position 1 targetX; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 2 targetY; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.PMove(targetX: Int32, targetY: Int32)`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `ARGUMENT CONTRACT -> position 1 x; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 2 y; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 3 z; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.PMove(x: Int32, y: Int32, z: Int32)`

</details>

---

<a id="api-uo-predicteddirection"></a>
### `UO.PredictedDirection`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.PredictedDirection() -> Variant
```

**Описание**

UO.PredictedDirection — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["PredictedDirection"]; BRIDGE CONTRACT -&gt; IApiBridge.GetDir.


**Пример Yoko Script**

```vb
VAR value = UO.PredictedDirection()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["PredictedDirection"]`
- `BRIDGE CONTRACT -> IApiBridge.GetDir`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetDir(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.GetDir(bridge.Self))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetDir(bridge.Self));`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-removeearrings"></a>
### `UO.RemoveEarrings`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.RemoveEarrings()
```

**Описание**

UO.RemoveEarrings — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["RemoveEarrings"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.


**Пример Yoko Script**

```vb
UO.RemoveEarrings()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["RemoveEarrings"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-removefigure"></a>
### `UO.RemoveFigure`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.RemoveFigure(FigureID: Variant) -> Variant
```

**Описание**

UO.RemoveFigure — function, зареєстрований поточним runtime InjectionScript. Параметри: FigureID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["RemoveFigure"]; ARGUMENT -&gt; position 1 FigureID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `FigureID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 FigureID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.RemoveFigure(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["RemoveFigure"]`
- `ARGUMENT -> position 1 FigureID; read by Arg`
- `STATE -> InjectionApiState.MapFigures`
- `RESULT -> new InjectionValue(state.MapFigures.Remove(Arg(0)) ? 1 : 0)`
- `BRANCH LOGIC -> return new InjectionValue(state.MapFigures.Remove(Arg(0)) ? 1 : 0);`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-removefromparty"></a>
### `UO.RemoveFromParty`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.RemoveFromParty(ObjID: Variant) -> Variant
```

**Описание**

UO.RemoveFromParty — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["RemoveFromParty"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.RemoveFromParty(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["RemoveFromParty"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.PartyRemove`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.PartyRemove(serial: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyRemove(serial: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyRemove(serial: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.PartyRemove(Arg(0)); return InjectionValue.Unit;`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-removehat"></a>
### `UO.RemoveHat`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.RemoveHat()
```

**Описание**

UO.RemoveHat — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["RemoveHat"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.


**Пример Yoko Script**

```vb
UO.RemoveHat()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["RemoveHat"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-removeneckless"></a>
### `UO.RemoveNeckless`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.RemoveNeckless()
```

**Описание**

UO.RemoveNeckless — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["RemoveNeckless"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.


**Пример Yoko Script**

```vb
UO.RemoveNeckless()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["RemoveNeckless"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-removering"></a>
### `UO.RemoveRing`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.RemoveRing()
```

**Описание**

UO.RemoveRing — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["RemoveRing"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.


**Пример Yoko Script**

```vb
UO.RemoveRing()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["RemoveRing"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-removeuserstatic"></a>
### `UO.RemoveUserStatic`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.RemoveUserStatic(ID: Variant) -> Variant
```

**Описание**

UO.RemoveUserStatic — function, зареєстрований поточним runtime InjectionScript. Параметри: ID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["RemoveUserStatic"]; ARGUMENT -&gt; position 1 ID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ID; read by Arg |

**Пример Yoko Script**

```vb
VAR serial = UO.RemoveUserStatic(self)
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
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["RemoveUserStatic"]`
- `ARGUMENT -> position 1 ID; read by Arg`
- `STATE -> InjectionApiState.UserStatics`
- `BRIDGE CONTRACT -> IApiBridge.RemoveUserStatic`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.RemoveUserStatic(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveUserStatic(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveUserStatic(id: Int32)`
- `RESULT -> new InjectionValue(removed ? 1 : 0)`
- `BRANCH LOGIC -> { int id = Arg(0); bool removed = state.UserStatics.Remove(id); if (removed) bridge.RemoveUserStatic(id); return new InjectionValue(removed ? 1 : 0); }`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-specmove"></a>
### `UO.Specmove`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Specmove(direction: Variant)
UO.Specmove(direction: Variant, running: Variant)
```

**Описание**

UO.Specmove — command, зареєстрований поточним runtime InjectionScript. Параметри: direction: Variant, running: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["Specmove"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `direction` | `Variant` | да | — | 0=N \| 1=NE \| 2=E \| 3=SE \| 4=S \| 5=SW \| 6=W \| 7=NW | ARGUMENT -&gt; position 1 direction: consumed by the Specmove branch |
| `running` | `Variant` | нет | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | ARGUMENT -&gt; position 2 running: consumed by the Specmove branch |

**Пример Yoko Script**

```vb
UO.Specmove(0, TRUE)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["Specmove"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 direction: consumed by the Specmove branch`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `ARGUMENT -> position 2 running: consumed by the Specmove branch`

</details>

---

<a id="api-uo-step"></a>
### `UO.Step`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Step(Direction: Variant, Running: Variant) -> Variant
```

**Описание**

UO.Step — function, зареєстрований поточним runtime InjectionScript. Параметри: Direction: Variant, Running: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["Step"]; ARGUMENT -&gt; position 1 Direction; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Direction` | `Variant` | да | — | 0=N \| 1=NE \| 2=E \| 3=SE \| 4=S \| 5=SW \| 6=W \| 7=NW | ARGUMENT -&gt; position 1 Direction; read by Arg |
| `Running` | `Variant` | да | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | ARGUMENT -&gt; position 2 Running; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.Step(0, TRUE)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Step"]`
- `ARGUMENT -> position 1 Direction; read by Arg`
- `ARGUMENT -> position 2 Running; read by Arg`
- `STATE -> InjectionApiState.MoveCheckStamina`
- `STATE -> InjectionApiState.MoveExitOnDisconnect`
- `STATE -> InjectionApiState.MoveOpenDoor`
- `BRIDGE CONTRACT -> IApiBridge.IsOnline`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.IsOnline()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline()`
- `BRIDGE CONTRACT -> IApiBridge.OpenDoor`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.OpenDoor()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor()`
- `BRIDGE CONTRACT -> IApiBridge.Stamina`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Stamina: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Stamina()`
- `BRIDGE CONTRACT -> IApiBridge.Step`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Step(direction: Int32, running: Boolean)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step(direction: Int32, running: Boolean)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step(direction: Int32, running: Boolean)`
- `RESULT -> new InjectionValue(0)`
- `RESULT -> new InjectionValue(bridge.Step(Arg(0) & 7, Arg(1) != 0))`
- `BRANCH LOGIC -> if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0) return new InjectionValue(0); if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina) return new InjectionValue(0); if (state.MoveOpenDoor != 0) bridge.OpenDoor(); return new InjectionValue(bridge.Step(Arg(0) & 7, Arg(1) != 0));`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-stepq"></a>
### `UO.StepQ`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.StepQ(Direction: Variant, Running: Variant) -> Variant
```

**Описание**

UO.StepQ — function, зареєстрований поточним runtime InjectionScript. Параметри: Direction: Variant, Running: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["StepQ"]; ARGUMENT -&gt; position 1 Direction; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Direction` | `Variant` | да | — | 0=N \| 1=NE \| 2=E \| 3=SE \| 4=S \| 5=SW \| 6=W \| 7=NW | ARGUMENT -&gt; position 1 Direction; read by Arg |
| `Running` | `Variant` | да | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | ARGUMENT -&gt; position 2 Running; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.StepQ(0, TRUE)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["StepQ"]`
- `ARGUMENT -> position 1 Direction; read by Arg`
- `ARGUMENT -> position 2 Running; read by Arg`
- `STATE -> InjectionApiState.MoveCheckStamina`
- `STATE -> InjectionApiState.MoveExitOnDisconnect`
- `STATE -> InjectionApiState.MoveOpenDoor`
- `BRIDGE CONTRACT -> IApiBridge.IsOnline`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.IsOnline()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline()`
- `BRIDGE CONTRACT -> IApiBridge.OpenDoor`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.OpenDoor()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor()`
- `BRIDGE CONTRACT -> IApiBridge.Stamina`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Stamina: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Stamina()`
- `BRIDGE CONTRACT -> IApiBridge.Step`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Step(direction: Int32, running: Boolean)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step(direction: Int32, running: Boolean)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step(direction: Int32, running: Boolean)`
- `RESULT -> new InjectionValue(0)`
- `RESULT -> new InjectionValue(bridge.Step(Arg(0) & 7, Arg(1) != 0))`
- `BRANCH LOGIC -> if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0) return new InjectionValue(0); if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina) return new InjectionValue(0); if (state.MoveOpenDoor != 0) bridge.OpenDoor(); return new InjectionValue(bridge.Step(Arg(0) & 7, Arg(1) != 0));`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-stopboat"></a>
### `UO.StopBoat`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.StopBoat() -> Variant
```

**Описание**

UO.StopBoat — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["StopBoat"]; BRIDGE CONTRACT -&gt; IApiBridge.StopBoat.


**Пример Yoko Script**

```vb
VAR value = UO.StopBoat()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["StopBoat"]`
- `BRIDGE CONTRACT -> IApiBridge.StopBoat`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.StopBoat()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopBoat()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopBoat()`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.StopBoat(); return InjectionValue.Unit;`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

