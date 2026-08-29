# Runtime API — Характеристики персонажа

**Категория Runtime:** Характеристики персонажа · **Элементов:** 85

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Фильтры поиска](Runtime-API-37-Search-Filters) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Время и ожидание →](Runtime-API-39-Time-and-Waiting)

## Команды раздела

- [`Armor`](#api-armor) — `Function`
- [`Dex`](#api-dex) — `Function`
- [`Dexterity`](#api-dexterity) — `Function`
- [`GetArmor`](#api-getarmor) — `Function`
- [`GetARStatus`](#api-getarstatus) — `Function`
- [`GetCharsListForShard`](#api-getcharslistforshard) — `Function`
- [`GetDexterity`](#api-getdexterity) — `Function`
- [`GetHP`](#api-gethp) — `Function`
- [`GetIntelligence`](#api-getintelligence) — `Function`
- [`GetLife`](#api-getlife) — `Function`
- [`GetLuck`](#api-getluck) — `Function`
- [`GetMana`](#api-getmana) — `Function`
- [`GetMaxHP`](#api-getmaxhp) — `Function`
- [`GetMaxLife`](#api-getmaxlife) — `Function`
- [`GetMaxMana`](#api-getmaxmana) — `Function`
- [`GetMaxStam`](#api-getmaxstam) — `Function`
- [`GetMaxStamina`](#api-getmaxstamina) — `Function`
- [`GetMaxWeight`](#api-getmaxweight) — `Function`
- [`GetPauseScriptOnDisconnectStatus`](#api-getpausescriptondisconnectstatus) — `Function`
- [`GetStam`](#api-getstam) — `Function`
- [`GetStamina`](#api-getstamina) — `Function`
- [`GetStatus`](#api-getstatus) — `Command`
- [`GetStrength`](#api-getstrength) — `Function`
- [`GetWeight`](#api-getweight) — `Function`
- [`HP`](#api-hp) — `Function`
- [`Intelligence`](#api-intelligence) — `Function`
- [`Life`](#api-life) — `Function`
- [`Luck`](#api-luck) — `Function`
- [`Mana`](#api-mana) — `Function`
- [`MaxHP`](#api-maxhp) — `Function`
- [`MaxLife`](#api-maxlife) — `Function`
- [`MaxMana`](#api-maxmana) — `Function`
- [`MaxStam`](#api-maxstam) — `Function`
- [`MaxStamina`](#api-maxstamina) — `Function`
- [`MaxWeight`](#api-maxweight) — `Function`
- [`Stam`](#api-stam) — `Function`
- [`Stamina`](#api-stamina) — `Function`
- [`Strength`](#api-strength) — `Function`
- [`UO.Armor`](#api-uo-armor) — `Function`
- [`UO.CharPrint`](#api-uo-charprint) — `Command`
- [`UO.ClientMarkChar`](#api-uo-clientmarkchar) — `Command`
- [`UO.Dex`](#api-uo-dex) — `Function`
- [`UO.Dexterity`](#api-uo-dexterity) — `Function`
- [`UO.GetArmor`](#api-uo-getarmor) — `Function`
- [`UO.GetARStatus`](#api-uo-getarstatus) — `Function`
- [`UO.GetCharsListForShard`](#api-uo-getcharslistforshard) — `Function`
- [`UO.GetDexterity`](#api-uo-getdexterity) — `Function`
- [`UO.GetHP`](#api-uo-gethp) — `Function`
- [`UO.GetIntelligence`](#api-uo-getintelligence) — `Function`
- [`UO.GetLife`](#api-uo-getlife) — `Function`
- [`UO.GetLuck`](#api-uo-getluck) — `Function`
- [`UO.GetMana`](#api-uo-getmana) — `Function`
- [`UO.GetMaxHP`](#api-uo-getmaxhp) — `Function`
- [`UO.GetMaxLife`](#api-uo-getmaxlife) — `Function`
- [`UO.GetMaxMana`](#api-uo-getmaxmana) — `Function`
- [`UO.GetMaxStam`](#api-uo-getmaxstam) — `Function`
- [`UO.GetMaxStamina`](#api-uo-getmaxstamina) — `Function`
- [`UO.GetMaxWeight`](#api-uo-getmaxweight) — `Function`
- [`UO.GetPauseScriptOnDisconnectStatus`](#api-uo-getpausescriptondisconnectstatus) — `Function`
- [`UO.GetStam`](#api-uo-getstam) — `Function`
- [`UO.GetStamina`](#api-uo-getstamina) — `Function`
- [`UO.GetStatus`](#api-uo-getstatus) — `Command`
- [`UO.GetStrength`](#api-uo-getstrength) — `Function`
- [`UO.GetWeight`](#api-uo-getweight) — `Function`
- [`UO.HP`](#api-uo-hp) — `Function`
- [`UO.Intelligence`](#api-uo-intelligence) — `Function`
- [`UO.IsNPC`](#api-uo-isnpc) — `Function`
- [`UO.LastStatusX`](#api-uo-laststatusx) — `Function`
- [`UO.LastStatusY`](#api-uo-laststatusy) — `Function`
- [`UO.Life`](#api-uo-life) — `Function`
- [`UO.Luck`](#api-uo-luck) — `Function`
- [`UO.Mana`](#api-uo-mana) — `Function`
- [`UO.MaxHP`](#api-uo-maxhp) — `Function`
- [`UO.MaxLife`](#api-uo-maxlife) — `Function`
- [`UO.MaxMana`](#api-uo-maxmana) — `Function`
- [`UO.MaxStam`](#api-uo-maxstam) — `Function`
- [`UO.MaxStamina`](#api-uo-maxstamina) — `Function`
- [`UO.MaxWeight`](#api-uo-maxweight) — `Function`
- [`UO.SetARStatus`](#api-uo-setarstatus) — `Function`
- [`UO.SetPauseScriptOnDisconnectStatus`](#api-uo-setpausescriptondisconnectstatus) — `Function`
- [`UO.Stam`](#api-uo-stam) — `Function`
- [`UO.Stamina`](#api-uo-stamina) — `Function`
- [`UO.Strength`](#api-uo-strength) — `Function`
- [`UO.Weight`](#api-uo-weight) — `Function`
- [`Weight`](#api-weight) — `Function`

<a id="api-armor"></a>
### `Armor`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Armor() -> Integer
Armor -> Integer
```

**Описание**

Armor — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__16; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Armor(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Armor: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Armor
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__16`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Armor()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Armor: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Armor()`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-dex"></a>
### `Dex`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Dex() -> Integer
Dex -> Integer
```

**Описание**

Dex — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__12; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Dex(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Dexterity: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Dex
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__12`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Dex()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Dexterity: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Dexterity()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-dexterity"></a>
### `Dexterity`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Dexterity() -> Integer
Dexterity -> Integer
```

**Описание**

Dexterity — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__12; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Dexterity: Int32; CLASSICUO -&gt; ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Dexterity
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__12`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Dexterity: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Dexterity()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-getarmor"></a>
### `GetArmor`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetArmor() -> Integer
GetArmor -> Integer
```

**Описание**

GetArmor — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__16; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__16; DATA -&gt; InjectionScript runtime state and the persistent Yoko character/profile store.


**Пример Yoko Script**

```vb
VAR value = UO.GetArmor
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__16`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__16`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-getarstatus"></a>
### `GetARStatus`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetARStatus() -> Variant
```

**Описание**

GetARStatus — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetARStatus"]; BRIDGE CONTRACT -&gt; IApiBridge.GetAutoReconnect.


**Пример Yoko Script**

```vb
VAR value = UO.GetARStatus()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetARStatus"]`
- `BRIDGE CONTRACT -> IApiBridge.GetAutoReconnect`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetAutoReconnect()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoReconnect()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoReconnect()`
- `RESULT -> new InjectionValue(bridge.GetAutoReconnect())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetAutoReconnect());`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getcharslistforshard"></a>
### `GetCharsListForShard`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetCharsListForShard() -> Variant
```

**Описание**

GetCharsListForShard — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetCharsListForShard"]; BRIDGE CONTRACT -&gt; IApiBridge.ProfileName.


**Пример Yoko Script**

```vb
VAR value = UO.GetCharsListForShard()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetCharsListForShard"]`
- `BRIDGE CONTRACT -> IApiBridge.ProfileName`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ProfileName: String`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ProfileName: String`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_ProfileName()`
- `CALL -> InjectionApiUO.StringArray`
- `RESULT -> StringArray(new[] { bridge.ProfileName })`
- `BRANCH LOGIC -> return StringArray(new[] { bridge.ProfileName });`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-getdexterity"></a>
### `GetDexterity`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetDexterity() -> Integer
GetDexterity -> Integer
```

**Описание**

GetDexterity — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__12; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__12; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.GetDexterity
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__12`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__12`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-gethp"></a>
### `GetHP`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetHP() -> Integer
GetHP(id: Integer) -> Integer
GetHP(id: String) -> Integer
GetHP(ObjID: Variant) -> Variant
GetHP -> Integer
```

**Описание**

GetHP — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetHP"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = UO.GetHP(self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__4`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetHP()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetHP(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP(id: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetHP(id: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetHP(id: Int32)`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetHP"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetHP`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.GetHP(Arg(0, bridge.Self)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetHP(Arg(0, bridge.Self)));`

</details>

---

<a id="api-getintelligence"></a>
### `GetIntelligence`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetIntelligence() -> Integer
GetIntelligence -> Integer
```

**Описание**

GetIntelligence — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__11; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__11; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.GetIntelligence
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__11`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__11`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-getlife"></a>
### `GetLife`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetLife() -> Integer
GetLife -> Integer
```

**Описание**

GetLife — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__4; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__4; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.GetLife
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__4`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__4`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-getluck"></a>
### `GetLuck`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetLuck() -> Integer
GetLuck -> Integer
```

**Описание**

GetLuck — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__21; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__21; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.GetLuck
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__21`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__21`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getmana"></a>
### `GetMana`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetMana() -> Integer
GetMana(ObjID: Variant) -> Variant
GetMana -> Integer
```

**Описание**

GetMana — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetMana"]; IGNORED ARGUMENT -&gt; position 1 ObjID; accepted by this overload but not consumed by its current runtime branch.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | IGNORED ARGUMENT -&gt; position 1 ObjID; accepted by this overload but not consumed by its current runtime branch |

**Пример Yoko Script**

```vb
VAR value = UO.GetMana(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__6`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__6`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetMana"]`
- `IGNORED ARGUMENT -> position 1 ObjID; accepted by this overload but not consumed by its current runtime branch`
- `BRIDGE CONTRACT -> IApiBridge.Mana`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Mana: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Mana()`
- `RESULT -> new InjectionValue(bridge.Mana)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Mana);`

</details>

---

<a id="api-getmaxhp"></a>
### `GetMaxHP`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetMaxHP() -> Integer
GetMaxHP(id: Integer) -> Integer
GetMaxHP(id: String) -> Integer
GetMaxHP(ObjID: Variant) -> Variant
GetMaxHP -> Integer
```

**Описание**

GetMaxHP — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetMaxHP"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = UO.GetMaxHP(self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__5`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetMaxHP()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetMaxHP(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP(id: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetMaxHP(id: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetMaxHP(id: Int32)`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetMaxHP"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetMaxHP`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.GetMaxHP(Arg(0, bridge.Self)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetMaxHP(Arg(0, bridge.Self)));`

</details>

---

<a id="api-getmaxlife"></a>
### `GetMaxLife`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetMaxLife() -> Integer
GetMaxLife -> Integer
```

**Описание**

GetMaxLife — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__5; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__5; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.GetMaxLife
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__5`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__5`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-getmaxmana"></a>
### `GetMaxMana`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetMaxMana() -> Integer
GetMaxMana(ObjID: Variant) -> Variant
GetMaxMana -> Integer
```

**Описание**

GetMaxMana — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetMaxMana"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetMaxMana(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__7`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetMaxMana(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxMana(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxMana(id: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetMaxMana"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetMaxMana`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.GetMaxMana(Arg(0, bridge.Self)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetMaxMana(Arg(0, bridge.Self)));`

</details>

---

<a id="api-getmaxstam"></a>
### `GetMaxStam`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetMaxStam() -> Integer
GetMaxStam(ObjID: Variant) -> Variant
GetMaxStam -> Integer
```

**Описание**

GetMaxStam — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetMaxStam"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetMaxStam(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__9`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__9`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetMaxStam"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetMaxStamina`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetMaxStamina(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxStamina(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxStamina(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.GetMaxStamina(Arg(0, bridge.Self)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetMaxStamina(Arg(0, bridge.Self)));`

</details>

---

<a id="api-getmaxstamina"></a>
### `GetMaxStamina`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetMaxStamina() -> Integer
GetMaxStamina -> Integer
```

**Описание**

GetMaxStamina — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__9; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.GetMaxStamina(id: Int32); CLASSICUO -&gt; ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxStamina(id: Int32).


**Пример Yoko Script**

```vb
VAR value = UO.GetMaxStamina
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__9`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetMaxStamina(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxStamina(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxStamina(id: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-getmaxweight"></a>
### `GetMaxWeight`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetMaxWeight() -> Integer
GetMaxWeight -> Integer
```

**Описание**

GetMaxWeight — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__14; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__14; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.GetMaxWeight
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__14`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__14`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getpausescriptondisconnectstatus"></a>
### `GetPauseScriptOnDisconnectStatus`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetPauseScriptOnDisconnectStatus() -> Variant
```

**Описание**

GetPauseScriptOnDisconnectStatus — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetPauseScriptOnDisconnectStatus"]; BRIDGE CONTRACT -&gt; IApiBridge.GetPauseScriptOnDisconnectStatus.


**Пример Yoko Script**

```vb
VAR value = UO.GetPauseScriptOnDisconnectStatus()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetPauseScriptOnDisconnectStatus"]`
- `BRIDGE CONTRACT -> IApiBridge.GetPauseScriptOnDisconnectStatus`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetPauseScriptOnDisconnectStatus()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPauseScriptOnDisconnectStatus()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPauseScriptOnDisconnectStatus()`
- `RESULT -> new InjectionValue(bridge.GetPauseScriptOnDisconnectStatus())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetPauseScriptOnDisconnectStatus());`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-getstam"></a>
### `GetStam`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetStam() -> Integer
GetStam(ObjID: Variant) -> Variant
GetStam -> Integer
```

**Описание**

GetStam — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetStam"]; IGNORED ARGUMENT -&gt; position 1 ObjID; accepted by this overload but not consumed by its current runtime branch.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | IGNORED ARGUMENT -&gt; position 1 ObjID; accepted by this overload but not consumed by its current runtime branch |

**Пример Yoko Script**

```vb
VAR value = UO.GetStam(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__8`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__8`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetStam"]`
- `IGNORED ARGUMENT -> position 1 ObjID; accepted by this overload but not consumed by its current runtime branch`
- `BRIDGE CONTRACT -> IApiBridge.Stamina`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Stamina: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Stamina()`
- `RESULT -> new InjectionValue(bridge.Stamina)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Stamina);`

</details>

---

<a id="api-getstamina"></a>
### `GetStamina`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetStamina() -> Integer
GetStamina -> Integer
```

**Описание**

GetStamina — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__8; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__8; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.GetStamina
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__8`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__8`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-getstatus"></a>
### `GetStatus`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetStatus(id: Integer)
GetStatus(id: String)
```

**Описание**

GetStatus — command, зареєстрований поточним runtime InjectionScript. Параметри: id: Integer. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Integer; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetStatus(id: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Integer` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
UO.GetStatus(self)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetStatus(id: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetStatus(id: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetStatus(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStatus(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStatus(id: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Integer`

</details>

---

<a id="api-getstrength"></a>
### `GetStrength`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetStrength() -> Integer
GetStrength -> Integer
```

**Описание**

GetStrength — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__10; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__10; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.GetStrength
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__10`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__10`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-getweight"></a>
### `GetWeight`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetWeight() -> Integer
GetWeight -> Integer
```

**Описание**

GetWeight — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__13; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__13; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.GetWeight
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__13`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__13`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-hp"></a>
### `HP`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
HP() -> Integer
HP -> Integer
```

**Описание**

HP — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__4; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__4; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.HP
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__4`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__4`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-intelligence"></a>
### `Intelligence`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Intelligence() -> Integer
Intelligence -> Integer
```

**Описание**

Intelligence — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__11; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Intelligence: Int32; CLASSICUO -&gt; ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Intelligence
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__11`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Intelligence: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Intelligence()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-life"></a>
### `Life`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Life() -> Integer
Life -> Integer
```

**Описание**

Life — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__4; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Life(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.GetHP(id: Int32).


**Пример Yoko Script**

```vb
VAR value = UO.Life
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__4`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Life()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetHP(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP(id: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-luck"></a>
### `Luck`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Luck() -> Integer
Luck -> Integer
```

**Описание**

Luck — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__21; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Luck: Int32; CLASSICUO -&gt; ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Luck: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Luck
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__21`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Luck: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Luck: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Luck()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-mana"></a>
### `Mana`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Mana() -> Integer
Mana -> Integer
```

**Описание**

Mana — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__6; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Mana(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Mana: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Mana
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__6`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Mana()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Mana: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Mana()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-maxhp"></a>
### `MaxHP`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
MaxHP() -> Integer
MaxHP -> Integer
```

**Описание**

MaxHP — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__5; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__5; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.MaxHP
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__5`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__5`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-maxlife"></a>
### `MaxLife`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
MaxLife() -> Integer
MaxLife -> Integer
```

**Описание**

MaxLife — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__5; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__5; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.MaxLife
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__5`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__5`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-maxmana"></a>
### `MaxMana`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
MaxMana() -> Integer
MaxMana -> Integer
```

**Описание**

MaxMana — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__7; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.MaxMana: Int32; CLASSICUO -&gt; ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxMana: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.MaxMana
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__7`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.MaxMana: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxMana: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_MaxMana()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-maxstam"></a>
### `MaxStam`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
MaxStam() -> Integer
MaxStam -> Integer
```

**Описание**

MaxStam — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__9; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__9; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.MaxStam
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__9`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__9`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-maxstamina"></a>
### `MaxStamina`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
MaxStamina() -> Integer
MaxStamina -> Integer
```

**Описание**

MaxStamina — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__9; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.MaxStamina: Int32; CLASSICUO -&gt; ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.MaxStamina
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__9`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.MaxStamina: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_MaxStamina()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-maxweight"></a>
### `MaxWeight`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
MaxWeight() -> Integer
MaxWeight -> Integer
```

**Описание**

MaxWeight — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__14; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.MaxWeight(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.MaxWeight: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.MaxWeight
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__14`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.MaxWeight()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.MaxWeight: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxWeight: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_MaxWeight()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-stam"></a>
### `Stam`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Stam() -> Integer
Stam -> Integer
```

**Описание**

Stam — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__8; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Stamina: Int32; CLASSICUO -&gt; ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Stam
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__8`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Stamina: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Stamina()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-stamina"></a>
### `Stamina`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Stamina() -> Integer
Stamina -> Integer
```

**Описание**

Stamina — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__8; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Stamina(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Stamina: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Stamina
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__8`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Stamina()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Stamina: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Stamina()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-strength"></a>
### `Strength`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Strength() -> Integer
Strength -> Integer
```

**Описание**

Strength — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__10; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Strength: Int32; CLASSICUO -&gt; ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Strength
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__10`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Strength: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Strength()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-armor"></a>
### `UO.Armor`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Armor() -> Variant
UO.Armor -> Integer
```

**Описание**

Armor — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__16; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Armor(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Armor: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Armor
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Armor"]`
- `BRIDGE CONTRACT -> IApiBridge.Armor`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Armor: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Armor()`
- `RESULT -> new InjectionValue(bridge.Armor)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Armor);`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Armor()`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Armor`

</details>

---

<a id="api-uo-charprint"></a>
### `UO.CharPrint`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.CharPrint(color: Integer, msg: String)
UO.CharPrint(color: String, msg: String)
UO.CharPrint(id: Integer, color: Integer, msg: String)
UO.CharPrint(id: Variant, color: Variant, msg: Variant)
```

**Описание**

UO.CharPrint — command, зареєстрований поточним runtime InjectionScript. Параметри: id: Variant, color: Variant, msg: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.CharPrint; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 color; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 color; consumed by the registered native delegate in its declared positional order as Integer |
| `color` | `Variant` | да | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT CONTRACT -&gt; position 2 msg; consumed by the registered native delegate in its declared positional order as String |
| `msg` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 3 msg; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
UO.CharPrint(self, -1, 'Completed')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.CharPrint`
- `ARGUMENT CONTRACT -> position 1 color; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 2 msg; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.CharPrint(color: Int32, msg: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.CharPrint(color: String, msg: String)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.CharPrint(id: Int32, color: Int32, msg: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrint(id: Int32, color: Int32, msg: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrint(id: Int32, color: Int32, msg: String)`
- `DATA -> ClassicUO message, journal and game-window text managers`
- `ARGUMENT CONTRACT -> position 1 color; consumed by the registered native delegate in its declared positional order as String`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 2 color; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 3 msg; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.CharPrint(id: Int32, color: Int32, msg: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.CharPrint(id: InjectionValue, color: InjectionValue, msg: InjectionValue)`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 color; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 3 msg; consumed by the registered native delegate in its declared positional order as Variant`

</details>

---

<a id="api-uo-clientmarkchar"></a>
### `UO.ClientMarkChar`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ClientMarkChar(actionIndex: Variant, id: Variant)
```

**Описание**

UO.ClientMarkChar — command, зареєстрований поточним runtime InjectionScript. Параметри: actionIndex: Variant, id: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.ClientMarkChar; ARGUMENT CONTRACT -&gt; position 1 actionIndex; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 id; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `actionIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 actionIndex; consumed by the registered native delegate in its declared positional order as Variant |
| `id` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 2 id; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR serial = UO.ClientMarkChar(1, self)
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.ClientMarkChar`
- `ARGUMENT CONTRACT -> position 1 actionIndex; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 id; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.ClientMarkChar(actionIndex: InjectionValue, id: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ClientMarkChar(actionIndex: Int32, id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientMarkChar(actionIndex: Int32, id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientMarkChar(actionIndex: Int32, id: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-dex"></a>
### `UO.Dex`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Dex() -> Variant
UO.Dex -> Integer
```

**Описание**

Dex — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__12; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Dex(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Dexterity: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Dex
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Dex"]`
- `BRIDGE CONTRACT -> IApiBridge.Dexterity`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Dexterity: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Dexterity()`
- `RESULT -> new InjectionValue(bridge.Dexterity)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Dexterity);`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Dex()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Dex`

</details>

---

<a id="api-uo-dexterity"></a>
### `UO.Dexterity`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Dexterity() -> Integer
UO.Dexterity -> Integer
```

**Описание**

Dexterity — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__12; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Dexterity: Int32; CLASSICUO -&gt; ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Dexterity
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__12`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Dexterity: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Dexterity()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-getarmor"></a>
### `UO.GetArmor`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetArmor() -> Integer
UO.GetArmor -> Integer
```

**Описание**

GetArmor — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__16; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__16; DATA -&gt; InjectionScript runtime state and the persistent Yoko character/profile store.


**Пример Yoko Script**

```vb
VAR value = UO.GetArmor
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__16`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__16`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-getarstatus"></a>
### `UO.GetARStatus`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetARStatus() -> Variant
```

**Описание**

GetARStatus — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetARStatus"]; BRIDGE CONTRACT -&gt; IApiBridge.GetAutoReconnect.


**Пример Yoko Script**

```vb
VAR value = UO.GetARStatus()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetARStatus"]`
- `BRIDGE CONTRACT -> IApiBridge.GetAutoReconnect`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetAutoReconnect()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoReconnect()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoReconnect()`
- `RESULT -> new InjectionValue(bridge.GetAutoReconnect())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetAutoReconnect());`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getcharslistforshard"></a>
### `UO.GetCharsListForShard`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetCharsListForShard() -> Variant
```

**Описание**

GetCharsListForShard — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetCharsListForShard"]; BRIDGE CONTRACT -&gt; IApiBridge.ProfileName.


**Пример Yoko Script**

```vb
VAR value = UO.GetCharsListForShard()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetCharsListForShard"]`
- `BRIDGE CONTRACT -> IApiBridge.ProfileName`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ProfileName: String`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ProfileName: String`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_ProfileName()`
- `CALL -> InjectionApiUO.StringArray`
- `RESULT -> StringArray(new[] { bridge.ProfileName })`
- `BRANCH LOGIC -> return StringArray(new[] { bridge.ProfileName });`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-getdexterity"></a>
### `UO.GetDexterity`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetDexterity() -> Integer
UO.GetDexterity -> Integer
```

**Описание**

GetDexterity — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__12; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__12; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.GetDexterity
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__12`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__12`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-gethp"></a>
### `UO.GetHP`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetHP() -> Integer
UO.GetHP(id: Integer) -> Integer
UO.GetHP(id: String) -> Integer
UO.GetHP(ObjID: Variant) -> Variant
UO.GetHP -> Integer
```

**Описание**

GetHP — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetHP"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = UO.GetHP(self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetHP`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetHP()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetHP(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP(id: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__4`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetHP(id: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetHP(id: Int32)`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetHP"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetHP`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.GetHP(Arg(0, bridge.Self)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetHP(Arg(0, bridge.Self)));`

</details>

---

<a id="api-uo-getintelligence"></a>
### `UO.GetIntelligence`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetIntelligence() -> Integer
UO.GetIntelligence -> Integer
```

**Описание**

GetIntelligence — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__11; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__11; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.GetIntelligence
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__11`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__11`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-getlife"></a>
### `UO.GetLife`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetLife() -> Integer
UO.GetLife -> Integer
```

**Описание**

GetLife — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__4; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__4; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.GetLife
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__4`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__4`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-getluck"></a>
### `UO.GetLuck`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetLuck() -> Integer
UO.GetLuck -> Integer
```

**Описание**

GetLuck — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__21; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__21; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.GetLuck
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__21`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__21`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getmana"></a>
### `UO.GetMana`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetMana() -> Integer
UO.GetMana(ObjID: Variant) -> Variant
UO.GetMana -> Integer
```

**Описание**

GetMana — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetMana"]; IGNORED ARGUMENT -&gt; position 1 ObjID; accepted by this overload but not consumed by its current runtime branch.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | IGNORED ARGUMENT -&gt; position 1 ObjID; accepted by this overload but not consumed by its current runtime branch |

**Пример Yoko Script**

```vb
VAR value = UO.GetMana(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__6`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__6`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetMana"]`
- `IGNORED ARGUMENT -> position 1 ObjID; accepted by this overload but not consumed by its current runtime branch`
- `BRIDGE CONTRACT -> IApiBridge.Mana`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Mana: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Mana()`
- `RESULT -> new InjectionValue(bridge.Mana)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Mana);`

</details>

---

<a id="api-uo-getmaxhp"></a>
### `UO.GetMaxHP`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetMaxHP() -> Integer
UO.GetMaxHP(id: Integer) -> Integer
UO.GetMaxHP(id: String) -> Integer
UO.GetMaxHP(ObjID: Variant) -> Variant
UO.GetMaxHP -> Integer
```

**Описание**

GetMaxHP — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetMaxHP"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = UO.GetMaxHP(self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetMaxHP`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetMaxHP()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetMaxHP(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP(id: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__5`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetMaxHP(id: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetMaxHP(id: Int32)`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetMaxHP"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetMaxHP`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.GetMaxHP(Arg(0, bridge.Self)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetMaxHP(Arg(0, bridge.Self)));`

</details>

---

<a id="api-uo-getmaxlife"></a>
### `UO.GetMaxLife`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetMaxLife() -> Integer
UO.GetMaxLife -> Integer
```

**Описание**

GetMaxLife — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__5; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__5; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.GetMaxLife
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__5`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__5`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-getmaxmana"></a>
### `UO.GetMaxMana`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetMaxMana() -> Integer
UO.GetMaxMana(ObjID: Variant) -> Variant
UO.GetMaxMana -> Integer
```

**Описание**

GetMaxMana — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetMaxMana"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetMaxMana(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__7`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetMaxMana(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxMana(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxMana(id: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetMaxMana"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetMaxMana`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.GetMaxMana(Arg(0, bridge.Self)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetMaxMana(Arg(0, bridge.Self)));`

</details>

---

<a id="api-uo-getmaxstam"></a>
### `UO.GetMaxStam`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetMaxStam() -> Integer
UO.GetMaxStam(ObjID: Variant) -> Variant
UO.GetMaxStam -> Integer
```

**Описание**

GetMaxStam — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetMaxStam"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetMaxStam(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__9`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__9`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetMaxStam"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetMaxStamina`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetMaxStamina(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxStamina(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxStamina(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.GetMaxStamina(Arg(0, bridge.Self)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetMaxStamina(Arg(0, bridge.Self)));`

</details>

---

<a id="api-uo-getmaxstamina"></a>
### `UO.GetMaxStamina`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetMaxStamina() -> Integer
UO.GetMaxStamina -> Integer
```

**Описание**

GetMaxStamina — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__9; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.GetMaxStamina(id: Int32); CLASSICUO -&gt; ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxStamina(id: Int32).


**Пример Yoko Script**

```vb
VAR value = UO.GetMaxStamina
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__9`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetMaxStamina(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxStamina(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxStamina(id: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-getmaxweight"></a>
### `UO.GetMaxWeight`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetMaxWeight() -> Integer
UO.GetMaxWeight -> Integer
```

**Описание**

GetMaxWeight — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__14; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__14; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.GetMaxWeight
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__14`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__14`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getpausescriptondisconnectstatus"></a>
### `UO.GetPauseScriptOnDisconnectStatus`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetPauseScriptOnDisconnectStatus() -> Variant
```

**Описание**

GetPauseScriptOnDisconnectStatus — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetPauseScriptOnDisconnectStatus"]; BRIDGE CONTRACT -&gt; IApiBridge.GetPauseScriptOnDisconnectStatus.


**Пример Yoko Script**

```vb
VAR value = UO.GetPauseScriptOnDisconnectStatus()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetPauseScriptOnDisconnectStatus"]`
- `BRIDGE CONTRACT -> IApiBridge.GetPauseScriptOnDisconnectStatus`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetPauseScriptOnDisconnectStatus()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPauseScriptOnDisconnectStatus()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPauseScriptOnDisconnectStatus()`
- `RESULT -> new InjectionValue(bridge.GetPauseScriptOnDisconnectStatus())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetPauseScriptOnDisconnectStatus());`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-getstam"></a>
### `UO.GetStam`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetStam() -> Integer
UO.GetStam(ObjID: Variant) -> Variant
UO.GetStam -> Integer
```

**Описание**

GetStam — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetStam"]; IGNORED ARGUMENT -&gt; position 1 ObjID; accepted by this overload but not consumed by its current runtime branch.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | IGNORED ARGUMENT -&gt; position 1 ObjID; accepted by this overload but not consumed by its current runtime branch |

**Пример Yoko Script**

```vb
VAR value = UO.GetStam(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__8`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__8`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetStam"]`
- `IGNORED ARGUMENT -> position 1 ObjID; accepted by this overload but not consumed by its current runtime branch`
- `BRIDGE CONTRACT -> IApiBridge.Stamina`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Stamina: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Stamina()`
- `RESULT -> new InjectionValue(bridge.Stamina)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Stamina);`

</details>

---

<a id="api-uo-getstamina"></a>
### `UO.GetStamina`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetStamina() -> Integer
UO.GetStamina -> Integer
```

**Описание**

GetStamina — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__8; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__8; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.GetStamina
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__8`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__8`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-getstatus"></a>
### `UO.GetStatus`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetStatus(id: Integer)
UO.GetStatus(id: String)
```

**Описание**

GetStatus — command, зареєстрований поточним runtime InjectionScript. Параметри: id: Integer. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Integer; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetStatus(id: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Integer` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
UO.GetStatus(self)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetStatus`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetStatus(id: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetStatus(id: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetStatus(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStatus(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStatus(id: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Integer`

</details>

---

<a id="api-uo-getstrength"></a>
### `UO.GetStrength`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetStrength() -> Integer
UO.GetStrength -> Integer
```

**Описание**

GetStrength — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__10; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__10; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.GetStrength
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__10`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__10`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-getweight"></a>
### `UO.GetWeight`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetWeight() -> Integer
UO.GetWeight -> Integer
```

**Описание**

GetWeight — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__13; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__13; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.GetWeight
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Weight`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Weight`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__13`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__13`

</details>

---

<a id="api-uo-hp"></a>
### `UO.HP`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.HP() -> Integer
UO.HP -> Integer
```

**Описание**

HP — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__4; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__4; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.HP
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__4`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__4`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-intelligence"></a>
### `UO.Intelligence`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Intelligence() -> Integer
UO.Intelligence -> Integer
```

**Описание**

Intelligence — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__11; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Intelligence: Int32; CLASSICUO -&gt; ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Intelligence
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__11`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Intelligence: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Intelligence()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-isnpc"></a>
### `UO.IsNPC`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IsNpc(id: Integer) -> Integer
UO.IsNpc(id: String) -> Integer
UO.IsNPC(ObjID: Variant) -> Variant
```

**Описание**

UO.IsNPC — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["IsNPC"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR success = UO.IsNpc(self)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.IsNpc`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.IsNpc(id: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.IsNpc(id: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.IsNpc(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsNpc(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsNpc(id: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["IsNPC"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.IsNpc`
- `RESULT -> new InjectionValue(bridge.IsNpc(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.IsNpc(Arg(0)));`

</details>

---

<a id="api-uo-laststatusx"></a>
### `UO.LastStatusX`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.LastStatusX() -> Integer
```

**Описание**

UO.LastStatusX — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.LastStatusX; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.LastStatusX(); DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.LastStatusX()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.LastStatusX`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.LastStatusX()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-laststatusy"></a>
### `UO.LastStatusY`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.LastStatusY() -> Integer
```

**Описание**

UO.LastStatusY — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.LastStatusY; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.LastStatusY(); DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.LastStatusY()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.LastStatusY`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.LastStatusY()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-life"></a>
### `UO.Life`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Life() -> Variant
UO.Life -> Integer
```

**Описание**

Life — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__4; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Life(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.GetHP(id: Int32).


**Пример Yoko Script**

```vb
VAR value = UO.Life
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Life"]`
- `BRIDGE CONTRACT -> IApiBridge.GetHP`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetHP(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.GetHP(bridge.Self))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetHP(bridge.Self));`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Life()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Life`

</details>

---

<a id="api-uo-luck"></a>
### `UO.Luck`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Luck() -> Variant
UO.Luck -> Integer
```

**Описание**

Luck — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__21; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Luck: Int32; CLASSICUO -&gt; ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Luck: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Luck
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Luck"]`
- `BRIDGE CONTRACT -> IApiBridge.Luck`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Luck: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Luck: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Luck()`
- `RESULT -> new InjectionValue(bridge.Luck)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Luck);`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__21`

</details>

---

<a id="api-uo-mana"></a>
### `UO.Mana`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Mana() -> Variant
UO.Mana -> Integer
```

**Описание**

Mana — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__6; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Mana(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Mana: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Mana
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Mana"]`
- `BRIDGE CONTRACT -> IApiBridge.Mana`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Mana: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Mana()`
- `RESULT -> new InjectionValue(bridge.Mana)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Mana);`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Mana()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Mana`

</details>

---

<a id="api-uo-maxhp"></a>
### `UO.MaxHP`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.MaxHP() -> Integer
UO.MaxHP -> Integer
```

**Описание**

MaxHP — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__5; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__5; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.MaxHP
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__5`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__5`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-maxlife"></a>
### `UO.MaxLife`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.MaxLife() -> Variant
UO.MaxLife -> Integer
```

**Описание**

MaxLife — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__5; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__5; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.MaxLife
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["MaxLife"]`
- `BRIDGE CONTRACT -> IApiBridge.GetMaxHP`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetMaxHP(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.GetMaxHP(bridge.Self))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetMaxHP(bridge.Self));`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__5`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__5`

</details>

---

<a id="api-uo-maxmana"></a>
### `UO.MaxMana`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.MaxMana() -> Variant
UO.MaxMana -> Integer
```

**Описание**

MaxMana — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__7; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.MaxMana: Int32; CLASSICUO -&gt; ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxMana: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.MaxMana
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["MaxMana"]`
- `BRIDGE CONTRACT -> IApiBridge.MaxMana`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.MaxMana: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxMana: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_MaxMana()`
- `RESULT -> new InjectionValue(bridge.MaxMana)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.MaxMana);`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__7`

</details>

---

<a id="api-uo-maxstam"></a>
### `UO.MaxStam`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.MaxStam() -> Variant
UO.MaxStam -> Integer
```

**Описание**

MaxStam — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__9; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__9; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.MaxStam
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["MaxStam"]`
- `BRIDGE CONTRACT -> IApiBridge.MaxStamina`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.MaxStamina: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_MaxStamina()`
- `RESULT -> new InjectionValue(bridge.MaxStamina)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.MaxStamina);`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__9`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__9`

</details>

---

<a id="api-uo-maxstamina"></a>
### `UO.MaxStamina`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.MaxStamina() -> Integer
UO.MaxStamina -> Integer
```

**Описание**

MaxStamina — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__9; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.MaxStamina: Int32; CLASSICUO -&gt; ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.MaxStamina
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__9`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.MaxStamina: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_MaxStamina()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-maxweight"></a>
### `UO.MaxWeight`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.MaxWeight() -> Integer
UO.MaxWeight -> Integer
```

**Описание**

MaxWeight — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__14; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.MaxWeight(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.MaxWeight: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.MaxWeight
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.MaxWeight`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.MaxWeight()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.MaxWeight: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxWeight: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_MaxWeight()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__14`

</details>

---

<a id="api-uo-setarstatus"></a>
### `UO.SetARStatus`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetARStatus(Value: Variant) -> Variant
```

**Описание**

UO.SetARStatus — function, зареєстрований поточним runtime InjectionScript. Параметри: Value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["SetARStatus"]; ARGUMENT -&gt; position 1 Value; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Value` | `Variant` | да | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | ARGUMENT -&gt; position 1 Value; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.SetARStatus(TRUE)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["SetARStatus"]`
- `ARGUMENT -> position 1 Value; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.SetAutoReconnect`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SetAutoReconnect(enabled: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoReconnect(enabled: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoReconnect(enabled: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.SetAutoReconnect(Arg(0)); return InjectionValue.Unit;`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-setpausescriptondisconnectstatus"></a>
### `UO.SetPauseScriptOnDisconnectStatus`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetPauseScriptOnDisconnectStatus(Value: Variant) -> Variant
```

**Описание**

UO.SetPauseScriptOnDisconnectStatus — function, зареєстрований поточним runtime InjectionScript. Параметри: Value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["SetPauseScriptOnDisconnectStatus"]; ARGUMENT -&gt; position 1 Value; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Value` | `Variant` | да | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | ARGUMENT -&gt; position 1 Value; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.SetPauseScriptOnDisconnectStatus(TRUE)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["SetPauseScriptOnDisconnectStatus"]`
- `ARGUMENT -> position 1 Value; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.SetPauseScriptOnDisconnectStatus`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SetPauseScriptOnDisconnectStatus(enabled: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetPauseScriptOnDisconnectStatus(enabled: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetPauseScriptOnDisconnectStatus(enabled: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.SetPauseScriptOnDisconnectStatus(Arg(0)); return InjectionValue.Unit;`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-stam"></a>
### `UO.Stam`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Stam() -> Variant
UO.Stam -> Integer
```

**Описание**

Stam — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__8; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Stamina: Int32; CLASSICUO -&gt; ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Stam
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Stam"]`
- `BRIDGE CONTRACT -> IApiBridge.Stamina`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Stamina: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Stamina()`
- `RESULT -> new InjectionValue(bridge.Stamina)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Stamina);`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__8`

</details>

---

<a id="api-uo-stamina"></a>
### `UO.Stamina`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Stamina() -> Integer
UO.Stamina -> Integer
```

**Описание**

Stamina — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__8; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Stamina(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Stamina: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Stamina
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__8`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Stamina()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Stamina: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Stamina()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Stamina`

</details>

---

<a id="api-uo-strength"></a>
### `UO.Strength`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Strength() -> Integer
UO.Strength -> Integer
```

**Описание**

Strength — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__10; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Strength: Int32; CLASSICUO -&gt; ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Strength
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__10`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Strength: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Strength()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-weight"></a>
### `UO.Weight`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Weight() -> Variant
UO.Weight -> Integer
```

**Описание**

UO.Weight — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Weight; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Weight(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Weight: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Weight
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Weight"]`
- `BRIDGE CONTRACT -> IApiBridge.Weight`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Weight: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Weight: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Weight()`
- `RESULT -> new InjectionValue(bridge.Weight)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Weight);`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Weight()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Weight`

</details>

---

<a id="api-weight"></a>
### `Weight`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Weight() -> Integer
Weight -> Integer
```

**Описание**

UO.Weight — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Weight; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Weight(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Weight: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Weight
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__13`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Weight()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Weight: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Weight: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Weight()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

