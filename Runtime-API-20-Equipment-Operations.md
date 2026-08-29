# Runtime API — Операции экипировки

**Категория Runtime:** Операції екіпірування · **Элементов:** 27

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Настройки движения](Runtime-API-19-Movement-Settings) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Сопротивления →](Runtime-API-21-Resistances)

## Команды раздела

- [`GetEquipment`](#api-getequipment) — `Function`
- [`GetLayer`](#api-getlayer) — `Function`
- [`GetLayerCount`](#api-getlayercount) — `Function`
- [`GetPlayerStatusText`](#api-getplayerstatustext) — `Function`
- [`GetTileLayer`](#api-gettilelayer) — `Function`
- [`UO.Dress`](#api-uo-dress) — `Command`
- [`UO.DressSavedSet`](#api-uo-dresssavedset) — `Function`
- [`UO.DressSpeed`](#api-uo-dressspeed) — `Function`
- [`UO.Equip`](#api-uo-equip) — `Function`
- [`UO.EquipDressSet`](#api-uo-equipdressset) — `Function`
- [`UO.EquipItems`](#api-uo-equipitems) — `Function`
- [`UO.EquipLastWeapon`](#api-uo-equiplastweapon) — `Function`
- [`UO.Equipt`](#api-uo-equipt) — `Function`
- [`UO.GetEquipment`](#api-uo-getequipment) — `Function`
- [`UO.GetLayer`](#api-uo-getlayer) — `Function`
- [`UO.GetLayerCount`](#api-uo-getlayercount) — `Function`
- [`UO.GetPlayerStatusText`](#api-uo-getplayerstatustext) — `Function`
- [`UO.GetTileLayer`](#api-uo-gettilelayer) — `Function`
- [`UO.ObjAtLayer`](#api-uo-objatlayer) — `Function`
- [`UO.ObjAtLayerEx`](#api-uo-objatlayerex) — `Function`
- [`UO.SetDress`](#api-uo-setdress) — `Command`
- [`UO.SetDressSpeed`](#api-uo-setdressspeed) — `Command`
- [`UO.Undress`](#api-uo-undress) — `Function`
- [`UO.Unequip`](#api-uo-unequip) — `Function`
- [`UO.UnequipItems`](#api-uo-unequipitems) — `Function`
- [`UO.UnsetDress`](#api-uo-unsetdress) — `Command`
- [`UO.WearItem`](#api-uo-wearitem) — `Function`

<a id="api-getequipment"></a>
### `GetEquipment`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetEquipment(ID: Variant) -> Variant
```

**Описание**

GetEquipment — function, зареєстрований поточним runtime InjectionScript. Параметри: ID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetEquipment"]; ARGUMENT -&gt; position 1 ID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ID; read by Arg |

**Пример Yoko Script**

```vb
VAR serial = UO.GetEquipment(self)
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
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetEquipment"]`
- `ARGUMENT -> position 1 ID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetEquipment`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetEquipment(mobileId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEquipment(mobileId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEquipment(mobileId: Int32)`
- `RESULT -> new InjectionValue(bridge.GetEquipment(Arg(0)).Select(serial => new InjectionValue(serial)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetEquipment(Arg(0)).Select(serial => new InjectionValue(serial)).ToArray());`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-getlayer"></a>
### `GetLayer`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetLayer(id: Variant) -> String
```

**Описание**

GetLayer — function, зареєстрований поточним runtime InjectionScript. Параметри: id: Variant. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetLayer(id: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR text = UO.GetLayer(self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetLayer(id: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetLayer(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLayer(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLayer(id: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getlayercount"></a>
### `GetLayerCount`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetLayerCount(X: Variant, Y: Variant, WorldNum: Variant) -> Variant
```

**Описание**

GetLayerCount — function, зареєстрований поточним runtime InjectionScript. Параметри: X: Variant, Y: Variant, WorldNum: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetLayerCount"]; ARGUMENT -&gt; position 1 X; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `X` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 X; read by Arg |
| `Y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 Y; read by Arg |
| `WorldNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 3 WorldNum; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetLayerCount(UO.GetX(self), UO.GetY(self), 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetLayerCount"]`
- `ARGUMENT -> position 1 X; read by Arg`
- `ARGUMENT -> position 2 Y; read by Arg`
- `ARGUMENT -> position 3 WorldNum; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetStaticTiles`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetStaticTiles(x: Int32, y: Int32, map: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles(x: Int32, y: Int32, map: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles(x: Int32, y: Int32, map: Int32)`
- `RESULT -> new InjectionValue(bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2)).Length / 3)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2)).Length / 3);`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-getplayerstatustext"></a>
### `GetPlayerStatusText`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetPlayerStatusText(ObjID: Variant) -> Variant
```

**Описание**

GetPlayerStatusText — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetPlayerStatusText"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetPlayerStatusText(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetPlayerStatusText"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetHP`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetHP(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetMaxHP`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetMaxHP(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetName`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetName(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName(id: Int32)`
- `RESULT -> new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)));`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-gettilelayer"></a>
### `GetTileLayer`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetTileLayer(group: Variant, tileId: Variant) -> Integer
```

**Описание**

GetTileLayer — function, зареєстрований поточним runtime InjectionScript. Параметри: group: Variant, tileId: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 group; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 tileId; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `group` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 group; consumed by the registered native delegate in its declared positional order as Variant |
| `tileId` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 2 tileId; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetTileLayer(1, self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `ARGUMENT CONTRACT -> position 1 group; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 tileId; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetTileLayer(group: InjectionValue, tileId: InjectionValue)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-dress"></a>
### `UO.Dress`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Dress(name: String)
```

**Описание**

UO.Dress — command, зареєстрований поточним runtime InjectionScript. Параметри: name: String. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Dress; ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Dress(name: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `name` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
UO.Dress('savedObject')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Dress`
- `ARGUMENT CONTRACT -> position 1 name; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Dress(name: String)`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-dresssavedset"></a>
### `UO.DressSavedSet`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.DressSavedSet() -> Variant
```

**Описание**

UO.DressSavedSet — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["DressSavedSet"]; CALL -&gt; InjectionApiUO.Dress.


**Пример Yoko Script**

```vb
VAR value = UO.DressSavedSet()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["DressSavedSet"]`
- `CALL -> InjectionApiUO.Dress`
- `RESULT -> InjectionValue.True`
- `BRANCH LOGIC -> Dress("__stealth_saved_set__"); return InjectionValue.True;`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-dressspeed"></a>
### `UO.DressSpeed`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.DressSpeed() -> Variant
UO.DressSpeed(value: Variant) -> Variant
```

**Описание**

UO.DressSpeed — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["DressSpeed"]; ARGUMENT -&gt; position 1 value; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 arg1; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.DressSpeed(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["DressSpeed"]`
- `ARGUMENT -> position 1 arg1; read by Arg`
- `STATE -> InjectionApiState.DressSpeed`
- `CALL -> InjectionApiUO.SetDressSpeed`
- `RESULT -> InjectionValue.Unit`
- `RESULT -> new InjectionValue(state.DressSpeed)`
- `BRANCH LOGIC -> if (arguments.Length > 0) { SetDressSpeed(Arg(0)); return InjectionValue.Unit; } return new InjectionValue(state.DressSpeed);`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`
- `ARGUMENT -> position 1 value; read by Arg`

</details>

---

<a id="api-uo-equip"></a>
### `UO.Equip`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Equip(layer: String, id: Integer) -> Integer
UO.Equip(layer: String, id: String) -> Integer
UO.Equip(Layer: Variant, ObjID: Variant) -> Variant
```

**Описание**

UO.Equip — function, зареєстрований поточним runtime InjectionScript. Параметри: Layer: Variant, ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["Equip"]; ARGUMENT -&gt; position 1 Layer; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Layer` | `Variant` | да | — | Rhand \| Lhand \| Shoes \| Pants \| Shirt \| Hat \| Gloves \| Ring \| Talisman \| Neck \| Hair \| Waist \| Torso \| Brace \| Face \| Beard \| Tunic \| Ear \| Arms \| Cloak \| BackpackLayer \| Robe \| Skirt \| Legs \| Mount \| Bank \| numeric layer | ARGUMENT CONTRACT -&gt; position 1 layer; consumed by the registered native delegate in its declared positional order as String |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 2 id; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = UO.Equip(Rhand, self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Equip`
- `ARGUMENT CONTRACT -> position 1 layer; consumed by the registered native delegate in its declared positional order as String`
- `ARGUMENT CONTRACT -> position 2 id; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Equip(layer: String, id: Int32)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Equip(layer: String, id: String)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Equip(layer: Int32, id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip(layer: Int32, id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip(layer: Int32, id: Int32)`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `ARGUMENT CONTRACT -> position 2 id; consumed by the registered native delegate in its declared positional order as String`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Equip"]`
- `ARGUMENT -> position 1 Layer; read by Arg`
- `ARGUMENT -> position 1 Layer; read by Text`
- `ARGUMENT -> position 1 Layer; read by arguments[]`
- `ARGUMENT -> position 2 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.Equip`
- `CALL -> InjectionApiUO.Equip`
- `RESULT -> new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Equip(Text(0), Arg(1)) : bridge.Equip(Arg(0), Arg(1)))`
- `BRANCH LOGIC -> return new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Equip(Text(0), Arg(1)) : bridge.Equip(Arg(0), Arg(1)));`

</details>

---

<a id="api-uo-equipdressset"></a>
### `UO.EquipDressSet`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.EquipDressSet() -> Variant
```

**Описание**

UO.EquipDressSet — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["EquipDressSet"]; CALL -&gt; InjectionApiUO.Dress.


**Пример Yoko Script**

```vb
VAR value = UO.EquipDressSet()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["EquipDressSet"]`
- `CALL -> InjectionApiUO.Dress`
- `RESULT -> InjectionValue.True`
- `BRANCH LOGIC -> Dress("__stealth_saved_set__"); return InjectionValue.True;`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-equipitems"></a>
### `UO.EquipItems`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.EquipItems(Items: Variant) -> Variant
```

**Описание**

UO.EquipItems — function, зареєстрований поточним runtime InjectionScript. Параметри: Items: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["EquipItems"]; ARGUMENT -&gt; position 1 Items; read by ArrayArg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Items` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 Items; read by ArrayArg |

**Пример Yoko Script**

```vb
VAR value = UO.EquipItems(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["EquipItems"]`
- `ARGUMENT -> position 1 Items; read by ArrayArg`
- `BRIDGE CONTRACT -> IApiBridge.Equip`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Equip(layer: Int32, id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip(layer: Int32, id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip(layer: Int32, id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetLayer`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetLayer(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLayer(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLayer(id: Int32)`
- `RESULT -> new InjectionValue(success ? 1 : 0)`
- `BRANCH LOGIC -> { bool success = true; foreach (int item in ArrayArg(0)) { int layer = bridge.GetLayer(item); if (layer <= 0) { success = false; continue; } bridge.Equip(layer, item); } return new InjectionValue(success ? 1 : 0); }`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-equiplastweapon"></a>
### `UO.EquipLastWeapon`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.EquipLastWeapon() -> Variant
```

**Описание**

UO.EquipLastWeapon — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["EquipLastWeapon"]; BRIDGE CONTRACT -&gt; IApiBridge.EquipLastWeapon.


**Пример Yoko Script**

```vb
VAR value = UO.EquipLastWeapon()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["EquipLastWeapon"]`
- `BRIDGE CONTRACT -> IApiBridge.EquipLastWeapon`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.EquipLastWeapon()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EquipLastWeapon()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EquipLastWeapon()`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.EquipLastWeapon(); return InjectionValue.Unit;`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-equipt"></a>
### `UO.Equipt`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Unit`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Equipt(layer: Integer, type: Integer) -> Integer
UO.EquipT(layer: Variant, type: Variant)
```

**Описание**

UO.EquipT — command, зареєстрований поточним runtime InjectionScript. Параметри: layer: Variant, type: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.EquipT; ARGUMENT CONTRACT -&gt; position 1 layer; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 type; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `layer` | `Integer` | да | — | Rhand \| Lhand \| Shoes \| Pants \| Shirt \| Hat \| Gloves \| Ring \| Talisman \| Neck \| Hair \| Waist \| Torso \| Brace \| Face \| Beard \| Tunic \| Ear \| Arms \| Cloak \| BackpackLayer \| Robe \| Skirt \| Legs \| Mount \| Bank \| numeric layer | ARGUMENT CONTRACT -&gt; position 1 layer; consumed by the registered native delegate in its declared positional order as Variant |
| `type` | `Integer` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT CONTRACT -&gt; position 2 type; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.Equipt(Rhand, 0x0F43)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.EquipT`
- `ARGUMENT CONTRACT -> position 1 layer; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 type; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.EquipT(layer: InjectionValue, type: InjectionValue)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Equipt(layer: Int32, type: Int32)`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `ARGUMENT CONTRACT -> position 1 layer; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 2 type; consumed by the registered native delegate in its declared positional order as Integer`

</details>

---

<a id="api-uo-getequipment"></a>
### `UO.GetEquipment`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetEquipment(ID: Variant) -> Variant
```

**Описание**

GetEquipment — function, зареєстрований поточним runtime InjectionScript. Параметри: ID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetEquipment"]; ARGUMENT -&gt; position 1 ID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ID; read by Arg |

**Пример Yoko Script**

```vb
VAR serial = UO.GetEquipment(self)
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
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetEquipment"]`
- `ARGUMENT -> position 1 ID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetEquipment`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetEquipment(mobileId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEquipment(mobileId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEquipment(mobileId: Int32)`
- `RESULT -> new InjectionValue(bridge.GetEquipment(Arg(0)).Select(serial => new InjectionValue(serial)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetEquipment(Arg(0)).Select(serial => new InjectionValue(serial)).ToArray());`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-getlayer"></a>
### `UO.GetLayer`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetLayer(id: Variant) -> String
```

**Описание**

GetLayer — function, зареєстрований поточним runtime InjectionScript. Параметри: id: Variant. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetLayer(id: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR text = UO.GetLayer(self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetLayer`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetLayer(id: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetLayer(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLayer(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLayer(id: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getlayercount"></a>
### `UO.GetLayerCount`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetLayerCount(X: Variant, Y: Variant, WorldNum: Variant) -> Variant
```

**Описание**

GetLayerCount — function, зареєстрований поточним runtime InjectionScript. Параметри: X: Variant, Y: Variant, WorldNum: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetLayerCount"]; ARGUMENT -&gt; position 1 X; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `X` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 X; read by Arg |
| `Y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 Y; read by Arg |
| `WorldNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 3 WorldNum; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetLayerCount(UO.GetX(self), UO.GetY(self), 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetLayerCount"]`
- `ARGUMENT -> position 1 X; read by Arg`
- `ARGUMENT -> position 2 Y; read by Arg`
- `ARGUMENT -> position 3 WorldNum; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetStaticTiles`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetStaticTiles(x: Int32, y: Int32, map: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles(x: Int32, y: Int32, map: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles(x: Int32, y: Int32, map: Int32)`
- `RESULT -> new InjectionValue(bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2)).Length / 3)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2)).Length / 3);`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-getplayerstatustext"></a>
### `UO.GetPlayerStatusText`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetPlayerStatusText(ObjID: Variant) -> Variant
```

**Описание**

GetPlayerStatusText — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetPlayerStatusText"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetPlayerStatusText(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetPlayerStatusText"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetHP`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetHP(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetMaxHP`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetMaxHP(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetName`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetName(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName(id: Int32)`
- `RESULT -> new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)));`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-gettilelayer"></a>
### `UO.GetTileLayer`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetTileLayer(group: Variant, tileId: Variant) -> Integer
```

**Описание**

GetTileLayer — function, зареєстрований поточним runtime InjectionScript. Параметри: group: Variant, tileId: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 group; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 tileId; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `group` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 group; consumed by the registered native delegate in its declared positional order as Variant |
| `tileId` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 2 tileId; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetTileLayer(1, self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetTileLayer`
- `ARGUMENT CONTRACT -> position 1 group; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 tileId; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetTileLayer(group: InjectionValue, tileId: InjectionValue)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-objatlayer"></a>
### `UO.ObjAtLayer`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ObjAtLayer(layer: String) -> Variant
UO.ObjAtLayer(LayerType: Variant) -> Variant
```

**Описание**

UO.ObjAtLayer — function, зареєстрований поточним runtime InjectionScript. Параметри: LayerType: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ObjAtLayer"]; ARGUMENT -&gt; position 1 LayerType; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `LayerType` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT CONTRACT -&gt; position 1 layer; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.ObjAtLayer(Rhand)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.ObjAtLayer`
- `ARGUMENT CONTRACT -> position 1 layer; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.ObjAtLayer(layer: String)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ObjAtLayer(layer: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer(layer: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer(layer: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ObjAtLayer"]`
- `ARGUMENT -> position 1 LayerType; read by Arg`
- `ARGUMENT -> position 1 LayerType; read by Text`
- `ARGUMENT -> position 1 LayerType; read by arguments[]`
- `BRIDGE CONTRACT -> IApiBridge.ObjAtLayer`
- `CALL -> InjectionApiUO.GetObject`
- `CALL -> InjectionApiUO.ObjAtLayer`
- `RESULT -> new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? GetObject(ObjAtLayer(Text(0))) : bridge.ObjAtLayer(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? GetObject(ObjAtLayer(Text(0))) : bridge.ObjAtLayer(Arg(0)));`

</details>

---

<a id="api-uo-objatlayerex"></a>
### `UO.ObjAtLayerEx`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ObjAtLayerEx(LayerType: Variant, PlayerID: Variant) -> Variant
```

**Описание**

UO.ObjAtLayerEx — function, зареєстрований поточним runtime InjectionScript. Параметри: LayerType: Variant, PlayerID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ObjAtLayerEx"]; ARGUMENT -&gt; position 1 LayerType; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `LayerType` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 1 LayerType; read by Arg |
| `PlayerID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 2 PlayerID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.ObjAtLayerEx(0x0F43, self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ObjAtLayerEx"]`
- `ARGUMENT -> position 1 LayerType; read by Arg`
- `ARGUMENT -> position 2 PlayerID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.ObjAtLayerEx`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ObjAtLayerEx(layer: Int32, mobileId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayerEx(layer: Int32, mobileId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayerEx(layer: Int32, mobileId: Int32)`
- `RESULT -> new InjectionValue(bridge.ObjAtLayerEx(Arg(0), Arg(1)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.ObjAtLayerEx(Arg(0), Arg(1)));`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-setdress"></a>
### `UO.SetDress`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Unit | Variant`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetDress() -> Variant
UO.SetDress(name: String)
```

**Описание**

UO.SetDress — command, зареєстрований поточним runtime InjectionScript. Параметри: name: String. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.SetDress; ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.SetDress(name: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `name` | `String` | нет | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
UO.SetDress('savedObject')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["SetDress"]`
- `CALL -> InjectionApiUO.SetDress`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> SetDress("__stealth_saved_set__"); return InjectionValue.Unit;`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.SetDress`
- `ARGUMENT CONTRACT -> position 1 name; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.SetDress(name: String)`

</details>

---

<a id="api-uo-setdressspeed"></a>
### `UO.SetDressSpeed`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetDressSpeed(delayms: Integer)
```

**Описание**

UO.SetDressSpeed — command, зареєстрований поточним runtime InjectionScript. Параметри: delayms: Integer. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.SetDressSpeed; ARGUMENT CONTRACT -&gt; position 1 delayms; consumed by the registered native delegate in its declared positional order as Integer; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.SetDressSpeed(delayms: Int32).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `delayms` | `Integer` | да | — | non-negative milliseconds; 3000 = 3 seconds | ARGUMENT CONTRACT -&gt; position 1 delayms; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
UO.SetDressSpeed(3000)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.SetDressSpeed`
- `ARGUMENT CONTRACT -> position 1 delayms; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.SetDressSpeed(delayms: Int32)`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-undress"></a>
### `UO.Undress`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Undress() -> Integer
```

**Описание**

UO.Undress — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Undress; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Undress(); DATA -&gt; InjectionScript runtime state and the persistent Yoko character/profile store.


**Пример Yoko Script**

```vb
VAR value = UO.Undress()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Undress`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Undress()`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-unequip"></a>
### `UO.Unequip`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Unequip(layer: String) -> Integer
UO.Unequip(Layer: Variant) -> Variant
```

**Описание**

UO.Unequip — function, зареєстрований поточним runtime InjectionScript. Параметри: Layer: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["Unequip"]; ARGUMENT -&gt; position 1 Layer; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Layer` | `Variant` | да | — | Rhand \| Lhand \| Shoes \| Pants \| Shirt \| Hat \| Gloves \| Ring \| Talisman \| Neck \| Hair \| Waist \| Torso \| Brace \| Face \| Beard \| Tunic \| Ear \| Arms \| Cloak \| BackpackLayer \| Robe \| Skirt \| Legs \| Mount \| Bank \| numeric layer | ARGUMENT CONTRACT -&gt; position 1 layer; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.Unequip(Rhand)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Unequip`
- `ARGUMENT CONTRACT -> position 1 layer; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Unequip(layer: String)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Unequip(layer: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unequip(layer: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unequip(layer: Int32)`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Unequip"]`
- `ARGUMENT -> position 1 Layer; read by Arg`
- `ARGUMENT -> position 1 Layer; read by Text`
- `ARGUMENT -> position 1 Layer; read by arguments[]`
- `BRIDGE CONTRACT -> IApiBridge.Unequip`
- `CALL -> InjectionApiUO.Unequip`
- `RESULT -> new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Unequip(Text(0)) : bridge.Unequip(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Unequip(Text(0)) : bridge.Unequip(Arg(0)));`

</details>

---

<a id="api-uo-unequipitems"></a>
### `UO.UnequipItems`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.UnequipItems(Items: Variant) -> Variant
```

**Описание**

UO.UnequipItems — function, зареєстрований поточним runtime InjectionScript. Параметри: Items: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["UnequipItems"]; ARGUMENT -&gt; position 1 Items; read by ArrayArg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Items` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 Items; read by ArrayArg |

**Пример Yoko Script**

```vb
VAR value = UO.UnequipItems(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["UnequipItems"]`
- `ARGUMENT -> position 1 Items; read by ArrayArg`
- `BRIDGE CONTRACT -> IApiBridge.GetLayer`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetLayer(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLayer(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLayer(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.Unequip`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Unequip(layer: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unequip(layer: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unequip(layer: Int32)`
- `RESULT -> new InjectionValue(success ? 1 : 0)`
- `BRANCH LOGIC -> { bool success = true; foreach (int item in ArrayArg(0)) { int layer = bridge.GetLayer(item); if (layer <= 0) { success = false; continue; } bridge.Unequip(layer); } return new InjectionValue(success ? 1 : 0); }`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-unsetdress"></a>
### `UO.UnsetDress`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.UnsetDress(name: String)
```

**Описание**

UO.UnsetDress — command, зареєстрований поточним runtime InjectionScript. Параметри: name: String. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.UnsetDress; ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.UnsetDress(name: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `name` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
UO.UnsetDress('savedObject')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.UnsetDress`
- `ARGUMENT CONTRACT -> position 1 name; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.UnsetDress(name: String)`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-wearitem"></a>
### `UO.WearItem`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.WearItem(Layer: Variant, ObjID: Variant) -> Variant
```

**Описание**

UO.WearItem — function, зареєстрований поточним runtime InjectionScript. Параметри: Layer: Variant, ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["WearItem"]; ARGUMENT -&gt; position 1 Layer; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Layer` | `Variant` | да | — | Rhand \| Lhand \| Shoes \| Pants \| Shirt \| Hat \| Gloves \| Ring \| Talisman \| Neck \| Hair \| Waist \| Torso \| Brace \| Face \| Beard \| Tunic \| Ear \| Arms \| Cloak \| BackpackLayer \| Robe \| Skirt \| Legs \| Mount \| Bank \| numeric layer | ARGUMENT -&gt; position 1 Layer; read by Arg |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 2 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.WearItem(Rhand, self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["WearItem"]`
- `ARGUMENT -> position 1 Layer; read by Arg`
- `ARGUMENT -> position 2 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.Equip`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Equip(layer: Int32, id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip(layer: Int32, id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip(layer: Int32, id: Int32)`
- `RESULT -> new InjectionValue(bridge.Equip(Arg(0), Arg(1)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Equip(Arg(0), Arg(1)));`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

