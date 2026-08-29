# Runtime API — Прицел и цели

**Категория Runtime:** Приціл і цілі · **Элементов:** 25

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Предметы](Runtime-API-29-Items) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Репутация и отношения →](Runtime-API-31-Notoriety-and-Relations)

## Команды раздела

- [`UO.CancelTarget`](#api-uo-canceltarget) — `Command`
- [`UO.CancelWaitTarget`](#api-uo-cancelwaittarget) — `Function`
- [`UO.ClientRequestObjectTarget`](#api-uo-clientrequestobjecttarget) — `Function`
- [`UO.ClientRequestTileTarget`](#api-uo-clientrequesttiletarget) — `Function`
- [`UO.ClientTargetResponse`](#api-uo-clienttargetresponse) — `Function`
- [`UO.ClientTargetResponsePresent`](#api-uo-clienttargetresponsepresent) — `Function`
- [`UO.IsWaitTargetActive`](#api-uo-iswaittargetactive) — `Function`
- [`UO.Target`](#api-uo-target) — `Command`
- [`UO.TargetByResource`](#api-uo-targetbyresource) — `Function`
- [`UO.TargetID`](#api-uo-targetid) — `Function`
- [`UO.Targeting`](#api-uo-targeting) — `Function`
- [`UO.TargetPresent`](#api-uo-targetpresent) — `Function`
- [`UO.TargetToObject`](#api-uo-targettoobject) — `Function`
- [`UO.TargetToTile`](#api-uo-targettotile) — `Function`
- [`UO.TargetToXYZ`](#api-uo-targettoxyz) — `Function`
- [`UO.TicksTarget`](#api-uo-tickstarget) — `Function`
- [`UO.WaitForClientTargetResponse`](#api-uo-waitforclienttargetresponse) — `Function`
- [`UO.WaitForTarget`](#api-uo-waitfortarget) — `Function`
- [`UO.WaitTargetGround`](#api-uo-waittargetground) — `Command`
- [`UO.WaitTargetLast`](#api-uo-waittargetlast) — `Command`
- [`UO.WaitTargetObject`](#api-uo-waittargetobject) — `Command`
- [`UO.WaitTargetObjectType`](#api-uo-waittargetobjecttype) — `Command`
- [`UO.WaitTargetSelf`](#api-uo-waittargetself) — `Command`
- [`UO.WaitTargetTile`](#api-uo-waittargettile) — `Command`
- [`UO.WaitTargetType`](#api-uo-waittargettype) — `Command`

<a id="api-uo-canceltarget"></a>
### `UO.CancelTarget`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.CancelTarget()
```

**Описание**

UO.CancelTarget — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.CancelTarget; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.CancelTarget(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.CancelTarget().


**Пример Yoko Script**

```vb
UO.CancelTarget()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.CancelTarget`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.CancelTarget()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.CancelTarget()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTarget()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTarget()`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-cancelwaittarget"></a>
### `UO.CancelWaitTarget`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.CancelWaitTarget() -> Variant
```

**Описание**

UO.CancelWaitTarget — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["CancelWaitTarget"]; CALL -&gt; InjectionApiUO.CancelTarget.


**Пример Yoko Script**

```vb
VAR success = UO.CancelWaitTarget()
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
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["CancelWaitTarget"]`
- `CALL -> InjectionApiUO.CancelTarget`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> CancelTarget(); return InjectionValue.Unit;`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-clientrequestobjecttarget"></a>
### `UO.ClientRequestObjectTarget`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ClientRequestObjectTarget() -> Variant
```

**Описание**

UO.ClientRequestObjectTarget — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ClientRequestObjectTarget"]; BRIDGE CONTRACT -&gt; IApiBridge.RequestClientTarget.


**Пример Yoko Script**

```vb
VAR value = UO.ClientRequestObjectTarget()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ClientRequestObjectTarget"]`
- `BRIDGE CONTRACT -> IApiBridge.RequestClientTarget`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.RequestClientTarget(tileTarget: Boolean)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget(tileTarget: Boolean)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget(tileTarget: Boolean)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.RequestClientTarget(false); return InjectionValue.Unit;`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-clientrequesttiletarget"></a>
### `UO.ClientRequestTileTarget`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ClientRequestTileTarget() -> Variant
```

**Описание**

UO.ClientRequestTileTarget — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ClientRequestTileTarget"]; BRIDGE CONTRACT -&gt; IApiBridge.RequestClientTarget.


**Пример Yoko Script**

```vb
VAR value = UO.ClientRequestTileTarget()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ClientRequestTileTarget"]`
- `BRIDGE CONTRACT -> IApiBridge.RequestClientTarget`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.RequestClientTarget(tileTarget: Boolean)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget(tileTarget: Boolean)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget(tileTarget: Boolean)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.RequestClientTarget(true); return InjectionValue.Unit;`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-clienttargetresponse"></a>
### `UO.ClientTargetResponse`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ClientTargetResponse() -> Variant
```

**Описание**

UO.ClientTargetResponse — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ClientTargetResponse"]; BRIDGE CONTRACT -&gt; IApiBridge.ClientTargetResponse.


**Пример Yoko Script**

```vb
VAR value = UO.ClientTargetResponse()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ClientTargetResponse"]`
- `BRIDGE CONTRACT -> IApiBridge.ClientTargetResponse`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ClientTargetResponse()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponse()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponse()`
- `RESULT -> new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray());`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-clienttargetresponsepresent"></a>
### `UO.ClientTargetResponsePresent`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ClientTargetResponsePresent() -> Variant
```

**Описание**

UO.ClientTargetResponsePresent — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ClientTargetResponsePresent"]; BRIDGE CONTRACT -&gt; IApiBridge.ClientTargetResponsePresent.


**Пример Yoko Script**

```vb
VAR value = UO.ClientTargetResponsePresent()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ClientTargetResponsePresent"]`
- `BRIDGE CONTRACT -> IApiBridge.ClientTargetResponsePresent`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ClientTargetResponsePresent()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponsePresent()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponsePresent()`
- `RESULT -> new InjectionValue(bridge.ClientTargetResponsePresent())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.ClientTargetResponsePresent());`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-iswaittargetactive"></a>
### `UO.IsWaitTargetActive`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IsWaitTargetActive() -> Variant
```

**Описание**

UO.IsWaitTargetActive — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["IsWaitTargetActive"]; CALL -&gt; InjectionApiUO.IsTargeting.


**Пример Yoko Script**

```vb
VAR success = UO.IsWaitTargetActive()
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
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["IsWaitTargetActive"]`
- `CALL -> InjectionApiUO.IsTargeting`
- `RESULT -> new InjectionValue(IsTargeting())`
- `BRANCH LOGIC -> return new InjectionValue(IsTargeting());`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-target"></a>
### `UO.Target`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Target()
UO.Target(object: Variant)
UO.Target(targetKey: Variant, target: Variant)
UO.Target(targetKey: Variant, target: Variant, targetType: Variant, type: Variant, x: Variant, y: Variant, z: Variant)
```

**Описание**

UO.Target — command, зареєстрований поточним runtime InjectionScript. Параметри: targetKey: Variant, target: Variant, targetType: Variant, type: Variant, x: Variant, y: Variant, z: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Target; ARGUMENT CONTRACT -&gt; position 1 targetKey; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 target; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `targetKey` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 object: consumed by the Target branch |
| `target` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 2 target; consumed by the registered native delegate in its declared positional order as Variant |
| `targetType` | `Variant` | нет | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT CONTRACT -&gt; position 3 targetType; consumed by the registered native delegate in its declared positional order as Variant |
| `type` | `Variant` | нет | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT CONTRACT -&gt; position 4 type; consumed by the registered native delegate in its declared positional order as Variant |
| `x` | `Variant` | нет | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 5 x; consumed by the registered native delegate in its declared positional order as Variant |
| `y` | `Variant` | нет | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 6 y; consumed by the registered native delegate in its declared positional order as Variant |
| `z` | `Variant` | нет | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 7 z; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
UO.Target(1, self, 0x0F43, 0x0F43, UO.GetX(self), UO.GetY(self), UO.GetZ(self))
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["Target"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Target(targetKey: Int32, serial: Int32, targetType: Int32, type: Int32, x: Int32, y: Int32, z: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Target(targetKey: Int32, serial: Int32, targetType: Int32, type: Int32, x: Int32, y: Int32, z: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Target(targetKey: Int32, serial: Int32, targetType: Int32, type: Int32, x: Int32, y: Int32, z: Int32)`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `ARGUMENT -> position 1 object: consumed by the Target branch`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Target`
- `ARGUMENT CONTRACT -> position 1 targetKey; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 target; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Target(targetKey: InjectionValue, target: InjectionValue)`
- `ARGUMENT CONTRACT -> position 3 targetType; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 4 type; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 5 x; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 6 y; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 7 z; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Target(targetKey: InjectionValue, target: InjectionValue, targetType: InjectionValue, type: InjectionValue, x: InjectionValue, y: InjectionValue, z: InjectionValue)`

</details>

---

<a id="api-uo-targetbyresource"></a>
### `UO.TargetByResource`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.TargetByResource(ObjID: Variant, Resource: Variant) -> Variant
```

**Описание**

UO.TargetByResource — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant, Resource: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["TargetByResource"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |
| `Resource` | `Variant` | да | — | backpack \| ground \| self \| saved object name \| hexadecimal or decimal serial \| -1 | ARGUMENT -&gt; position 2 Resource; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.TargetByResource(self, backpack)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["TargetByResource"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `ARGUMENT -> position 2 Resource; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.FindType`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.FindType(type: Int32, color: Int32, containerId: Int32, range: Int32, recursive: Boolean)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType(type: Int32, color: Int32, containerId: Int32, range: Int32, recursive: Boolean)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType(type: Int32, color: Int32, containerId: Int32, range: Int32, recursive: Boolean)`
- `BRIDGE CONTRACT -> IApiBridge.UseObject`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.UseObject(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.WaitTargetObject`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.WaitTargetObject(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject(id: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> { int found = bridge.FindType(Arg(1), -1, 0, -1, true); if (found != 0) { bridge.WaitTargetObject(Arg(0)); bridge.UseObject(found); } return InjectionValue.Unit; }`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-targetid"></a>
### `UO.TargetID`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.TargetID() -> Variant
```

**Описание**

UO.TargetID — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["TargetID"]; BRIDGE CONTRACT -&gt; IApiBridge.LastTarget.


**Пример Yoko Script**

```vb
VAR serial = UO.TargetID()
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
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["TargetID"]`
- `BRIDGE CONTRACT -> IApiBridge.LastTarget`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.LastTarget: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_LastTarget()`
- `RESULT -> new InjectionValue(bridge.LastTarget)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.LastTarget);`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-targeting"></a>
### `UO.Targeting`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Targeting() -> Integer
```

**Описание**

UO.Targeting — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.IsTargeting; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.IsTargeting; DATA -&gt; script arguments -&gt; ClassicUO GameActions/client state -&gt; server packet or local client action.


**Пример Yoko Script**

```vb
VAR value = UO.Targeting()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.IsTargeting`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.IsTargeting`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-targetpresent"></a>
### `UO.TargetPresent`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.TargetPresent() -> Variant
```

**Описание**

UO.TargetPresent — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["TargetPresent"]; CALL -&gt; InjectionApiUO.IsTargeting.


**Пример Yoko Script**

```vb
VAR value = UO.TargetPresent()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["TargetPresent"]`
- `CALL -> InjectionApiUO.IsTargeting`
- `RESULT -> new InjectionValue(IsTargeting())`
- `BRANCH LOGIC -> return new InjectionValue(IsTargeting());`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-targettoobject"></a>
### `UO.TargetToObject`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.TargetToObject(ObjID: Variant) -> Variant
```

**Описание**

UO.TargetToObject — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["TargetToObject"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.TargetToObject(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["TargetToObject"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.WaitTargetObject`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.WaitTargetObject(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject(id: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.WaitTargetObject(Arg(0)); return InjectionValue.Unit;`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-targettotile"></a>
### `UO.TargetToTile`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.TargetToTile(Tile: Variant, X: Variant, Y: Variant, Z: Variant) -> Variant
```

**Описание**

UO.TargetToTile — function, зареєстрований поточним runtime InjectionScript. Параметри: Tile: Variant, X: Variant, Y: Variant, Z: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["TargetToTile"]; ARGUMENT -&gt; position 1 Tile; read by arguments[].

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Tile` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 1 Tile; read by arguments[] |
| `X` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 X; read by arguments[] |
| `Y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 3 Y; read by arguments[] |
| `Z` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 4 Z; read by arguments[] |

**Пример Yoko Script**

```vb
VAR value = UO.TargetToTile(0x0F43, UO.GetX(self), UO.GetY(self), UO.GetZ(self))
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["TargetToTile"]`
- `ARGUMENT -> position 1 Tile; read by arguments[]`
- `ARGUMENT -> position 2 X; read by arguments[]`
- `ARGUMENT -> position 3 Y; read by arguments[]`
- `ARGUMENT -> position 4 Z; read by arguments[]`
- `CALL -> InjectionApiUO.WaitTargetTile`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> WaitTargetTile(arguments[0], arguments[1], arguments[2], arguments[3]); return InjectionValue.Unit;`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-targettoxyz"></a>
### `UO.TargetToXYZ`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.TargetToXYZ(X: Variant, Y: Variant, Z: Variant) -> Variant
```

**Описание**

UO.TargetToXYZ — function, зареєстрований поточним runtime InjectionScript. Параметри: X: Variant, Y: Variant, Z: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["TargetToXYZ"]; ARGUMENT -&gt; position 1 X; read by arguments[].

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `X` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 X; read by arguments[] |
| `Y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 Y; read by arguments[] |
| `Z` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 3 Z; read by arguments[] |

**Пример Yoko Script**

```vb
VAR value = UO.TargetToXYZ(UO.GetX(self), UO.GetY(self), UO.GetZ(self))
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["TargetToXYZ"]`
- `ARGUMENT -> position 1 X; read by arguments[]`
- `ARGUMENT -> position 2 Y; read by arguments[]`
- `ARGUMENT -> position 3 Z; read by arguments[]`
- `CALL -> InjectionApiUO.WaitTargetTile`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> WaitTargetTile(new InjectionValue(0), arguments[0], arguments[1], arguments[2]); return InjectionValue.Unit;`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-tickstarget"></a>
### `UO.TicksTarget`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.TicksTarget() -> Integer
```

**Описание**

UO.TicksTarget — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.TicksTarget; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.TicksTarget(); DATA -&gt; script arguments -&gt; ClassicUO GameActions/client state -&gt; server packet or local client action.


**Пример Yoko Script**

```vb
VAR value = UO.TicksTarget()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.TicksTarget`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.TicksTarget()`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-waitforclienttargetresponse"></a>
### `UO.WaitForClientTargetResponse`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.WaitForClientTargetResponse(MaxWaitTimeMS: Variant) -> Variant
```

**Описание**

UO.WaitForClientTargetResponse — function, зареєстрований поточним runtime InjectionScript. Параметри: MaxWaitTimeMS: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["WaitForClientTargetResponse"]; ARGUMENT -&gt; position 1 MaxWaitTimeMS; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `MaxWaitTimeMS` | `Variant` | да | — | non-negative milliseconds; 3000 = 3 seconds | ARGUMENT -&gt; position 1 MaxWaitTimeMS; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.WaitForClientTargetResponse(3000)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["WaitForClientTargetResponse"]`
- `ARGUMENT -> position 1 MaxWaitTimeMS; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.WaitForClientTargetResponse`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.WaitForClientTargetResponse(maxWaitMs: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitForClientTargetResponse(maxWaitMs: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitForClientTargetResponse(maxWaitMs: Int32)`
- `RESULT -> new InjectionValue(bridge.WaitForClientTargetResponse(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.WaitForClientTargetResponse(Arg(0)));`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-waitfortarget"></a>
### `UO.WaitForTarget`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.WaitForTarget(MaxWaitTimeMS: Variant) -> Variant
```

**Описание**

UO.WaitForTarget — function, зареєстрований поточним runtime InjectionScript. Параметри: MaxWaitTimeMS: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["WaitForTarget"]; ARGUMENT -&gt; position 1 MaxWaitTimeMS; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `MaxWaitTimeMS` | `Variant` | да | — | non-negative milliseconds; 3000 = 3 seconds | ARGUMENT -&gt; position 1 MaxWaitTimeMS; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.WaitForTarget(3000)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["WaitForTarget"]`
- `ARGUMENT -> position 1 MaxWaitTimeMS; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.WaitUntilTargeting`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.WaitUntilTargeting(maxWaitMs: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitUntilTargeting(maxWaitMs: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitUntilTargeting(maxWaitMs: Int32)`
- `RESULT -> new InjectionValue(bridge.WaitUntilTargeting(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.WaitUntilTargeting(Arg(0)));`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-waittargetground"></a>
### `UO.WaitTargetGround`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.WaitTargetGround(type: Variant)
UO.WaitTargetGround(type: Variant, color: Variant)
```

**Описание**

UO.WaitTargetGround — command, зареєстрований поточним runtime InjectionScript. Параметри: type: Variant, color: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.WaitTargetGround; ARGUMENT CONTRACT -&gt; position 1 type; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 color; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `type` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT CONTRACT -&gt; position 1 type; consumed by the registered native delegate in its declared positional order as Variant |
| `color` | `Variant` | нет | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT CONTRACT -&gt; position 2 color; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
UO.WaitTargetGround(0x0F43, -1)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`
- `ARGUMENT CONTRACT -> position 1 type; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitTargetGround(type: InjectionValue)`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `ARGUMENT CONTRACT -> position 2 color; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitTargetGround(type: InjectionValue, color: InjectionValue)`

</details>

---

<a id="api-uo-waittargetlast"></a>
### `UO.WaitTargetLast`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.WaitTargetLast()
UO.WaitTargetLast(id: String)
```

**Описание**

UO.WaitTargetLast — command, зареєстрований поточним runtime InjectionScript. Параметри: id: String. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.WaitTargetLast; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.WaitTargetLast(id: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `String` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
UO.WaitTargetLast(self)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.WaitTargetLast`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitTargetLast()`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitTargetLast(id: String)`

</details>

---

<a id="api-uo-waittargetobject"></a>
### `UO.WaitTargetObject`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Unit | Variant`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.WaitTargetObject(id1: String, id2: String)
UO.WaitTargetObject(id: String)
UO.WaitTargetObject(ObjID: Variant) -> Variant
```

**Описание**

UO.WaitTargetObject — command, зареєстрований поточним runtime InjectionScript. Параметри: id1: String, id2: String. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.WaitTargetObject; ARGUMENT CONTRACT -&gt; position 1 id1; consumed by the registered native delegate in its declared positional order as String; ARGUMENT CONTRACT -&gt; position 2 id2; consumed by the registered native delegate in its declared positional order as String.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id1` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as String |
| `id2` | `String` | нет | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 2 id2; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
UO.WaitTargetObject('value', 'value')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitTargetObject(id: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitTargetObject(id: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.WaitTargetObject(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject(id: Int32)`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["WaitTargetObject"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.WaitTargetObject`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.WaitTargetObject(Arg(0)); return InjectionValue.Unit;`
- `ARGUMENT CONTRACT -> position 1 id1; consumed by the registered native delegate in its declared positional order as String`
- `ARGUMENT CONTRACT -> position 2 id2; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitTargetObject(id1: String, id2: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitTargetObject(id1: Int32, id2: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.WaitTargetObject(id1: Int32, id2: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject(id1: Int32, id2: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject(id1: Int32, id2: Int32)`

</details>

---

<a id="api-uo-waittargetobjecttype"></a>
### `UO.WaitTargetObjectType`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.WaitTargetObjectType(id: Variant, type: Variant)
UO.WaitTargetObjectType(id: Variant, type: Variant, color: Variant)
```

**Описание**

UO.WaitTargetObjectType — command, зареєстрований поточним runtime InjectionScript. Параметри: id: Variant, type: Variant, color: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 type; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant |
| `type` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT CONTRACT -&gt; position 2 type; consumed by the registered native delegate in its declared positional order as Variant |
| `color` | `Variant` | нет | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT CONTRACT -&gt; position 3 color; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR serial = UO.WaitTargetObjectType(self, 0x0F43, -1)
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 type; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType(id: InjectionValue, type: InjectionValue)`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`
- `ARGUMENT CONTRACT -> position 3 color; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType(id: InjectionValue, type: InjectionValue, color: InjectionValue)`

</details>

---

<a id="api-uo-waittargetself"></a>
### `UO.WaitTargetSelf`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.WaitTargetSelf()
UO.WaitTargetSelf(id: String)
```

**Описание**

UO.WaitTargetSelf — command, зареєстрований поточним runtime InjectionScript. Параметри: id: String. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.WaitTargetSelf; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.WaitTargetSelf(id: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `String` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
UO.WaitTargetSelf(self)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.WaitTargetSelf`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitTargetSelf()`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitTargetSelf(id: String)`

</details>

---

<a id="api-uo-waittargettile"></a>
### `UO.WaitTargetTile`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.WaitTargetTile(type: Variant, x: Variant, y: Variant, z: Variant)
```

**Описание**

UO.WaitTargetTile — command, зареєстрований поточним runtime InjectionScript. Параметри: type: Variant, x: Variant, y: Variant, z: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.WaitTargetTile; ARGUMENT CONTRACT -&gt; position 1 type; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 x; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `type` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT CONTRACT -&gt; position 1 type; consumed by the registered native delegate in its declared positional order as Variant |
| `x` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 2 x; consumed by the registered native delegate in its declared positional order as Variant |
| `y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 3 y; consumed by the registered native delegate in its declared positional order as Variant |
| `z` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 4 z; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
UO.WaitTargetTile(0x0F43, UO.GetX(self), UO.GetY(self), UO.GetZ(self))
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`
- `ARGUMENT CONTRACT -> position 1 type; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 x; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 3 y; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 4 z; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitTargetTile(type: InjectionValue, x: InjectionValue, y: InjectionValue, z: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.WaitTargetTile(type: Int32, x: Int32, y: Int32, z: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetTile(type: Int32, x: Int32, y: Int32, z: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetTile(type: Int32, x: Int32, y: Int32, z: Int32)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-waittargettype"></a>
### `UO.WaitTargetType`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.WaitTargetType(type: Variant)
UO.WaitTargetType(type: Variant, color: Variant)
```

**Описание**

UO.WaitTargetType — command, зареєстрований поточним runtime InjectionScript. Параметри: type: Variant, color: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.WaitTargetType; ARGUMENT CONTRACT -&gt; position 1 type; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 color; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `type` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT CONTRACT -&gt; position 1 type; consumed by the registered native delegate in its declared positional order as Variant |
| `color` | `Variant` | нет | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT CONTRACT -&gt; position 2 color; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
UO.WaitTargetType(0x0F43, -1)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.WaitTargetType`
- `ARGUMENT CONTRACT -> position 1 type; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitTargetType(type: InjectionValue)`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `ARGUMENT CONTRACT -> position 2 color; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitTargetType(type: InjectionValue, color: InjectionValue)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitTargetType(type: Int32, color: Int32)`

</details>

---

