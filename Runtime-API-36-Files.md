# Runtime API — Файлы

**Категория Runtime:** Файли · **Элементов:** 12

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Торговля и продавцы](Runtime-API-35-Trade-and-Vendors) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Фильтры поиска →](Runtime-API-37-Search-Filters)

## Команды раздела

- [`File`](#api-file) — `Function`
- [`GetProfile`](#api-getprofile) — `Function`
- [`UO.ChangeProfile`](#api-uo-changeprofile) — `Function`
- [`UO.ExtChangeProfile`](#api-uo-extchangeprofile) — `Function`
- [`UO.GetProfile`](#api-uo-getprofile) — `Function`
- [`UO.LoadHotkeys`](#api-uo-loadhotkeys) — `Command`
- [`UO.ProfileName`](#api-uo-profilename) — `Function`
- [`UO.ProfileShardName`](#api-uo-profileshardname) — `Function`
- [`UO.ReqProfile`](#api-uo-reqprofile) — `Command`
- [`UO.ResetProfile`](#api-uo-resetprofile) — `Command`
- [`UO.SaveConfig`](#api-uo-saveconfig) — `Command`
- [`UO.SaveHotkeys`](#api-uo-savehotkeys) — `Command`

<a id="api-file"></a>
### `File`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
File(fileName: Variant) -> Variant
```

**Описание**

File — function, зареєстрований поточним runtime InjectionScript. Параметри: fileName: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi.File; ARGUMENT CONTRACT -&gt; position 1 fileName; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApi.File(fileName: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `fileName` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 fileName; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = File('script.sc')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.File`
- `ARGUMENT CONTRACT -> position 1 fileName; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.File(fileName: InjectionValue)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getprofile"></a>
### `GetProfile`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetProfile(serial: Variant) -> String
```

**Описание**

GetProfile — function, зареєстрований поточним runtime InjectionScript. Параметри: serial: Variant. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 serial; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetProfile(serial: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `serial` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 serial; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR text = UO.GetProfile(self)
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
- `ARGUMENT CONTRACT -> position 1 serial; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetProfile(serial: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetProfile(serial: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetProfile(serial: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetProfile(serial: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-changeprofile"></a>
### `UO.ChangeProfile`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ChangeProfile(Name: Variant) -> Variant
```

**Описание**

UO.ChangeProfile — function, зареєстрований поточним runtime InjectionScript. Параметри: Name: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ChangeProfile"]; ARGUMENT -&gt; position 1 Name; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Name` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 Name; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.ChangeProfile('savedObject')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ChangeProfile"]`
- `ARGUMENT -> position 1 Name; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.Error`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Error(message: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error(message: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error(message: String)`
- `BRIDGE CONTRACT -> IApiBridge.ProfileName`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ProfileName: String`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ProfileName: String`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_ProfileName()`
- `RESULT -> new InjectionValue(0)`
- `RESULT -> new InjectionValue(-4)`
- `BRANCH LOGIC -> if (string.Equals(Text(0), bridge.ProfileName, StringComparison.OrdinalIgnoreCase)) return new InjectionValue(0); bridge.Error("UO." + name + ": profile switching is unavailable while the character is connected; requested " + Text(0)); return new InjectionValue(-4);`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-extchangeprofile"></a>
### `UO.ExtChangeProfile`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ExtChangeProfile(ProfileName: Variant) -> Variant
UO.ExtChangeProfile(ProfileName: Variant, ShardName: Variant) -> Variant
UO.ExtChangeProfile(ProfileName: Variant, ShardName: Variant, CharName: Variant) -> Variant
```

**Описание**

UO.ExtChangeProfile — function, зареєстрований поточним runtime InjectionScript. Параметри: ProfileName: Variant, ShardName: Variant, CharName: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ExtChangeProfile"]; ARGUMENT -&gt; position 1 ProfileName; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ProfileName` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 ProfileName; read by Text |
| `ShardName` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | IGNORED ARGUMENT -&gt; position 2 ShardName; accepted by this overload but not consumed by its current runtime branch |
| `CharName` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | IGNORED ARGUMENT -&gt; position 3 CharName; accepted by this overload but not consumed by its current runtime branch |

**Пример Yoko Script**

```vb
VAR value = UO.ExtChangeProfile('script.sc', 'savedObject', 'savedObject')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ExtChangeProfile"]`
- `ARGUMENT -> position 1 ProfileName; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.Error`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Error(message: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error(message: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error(message: String)`
- `BRIDGE CONTRACT -> IApiBridge.ProfileName`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ProfileName: String`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ProfileName: String`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_ProfileName()`
- `RESULT -> new InjectionValue(0)`
- `RESULT -> new InjectionValue(-4)`
- `BRANCH LOGIC -> if (string.Equals(Text(0), bridge.ProfileName, StringComparison.OrdinalIgnoreCase)) return new InjectionValue(0); bridge.Error("UO." + name + ": profile switching is unavailable while the character is connected; requested " + Text(0)); return new InjectionValue(-4);`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `IGNORED ARGUMENT -> position 2 ShardName; accepted by this overload but not consumed by its current runtime branch`
- `IGNORED ARGUMENT -> position 3 CharName; accepted by this overload but not consumed by its current runtime branch`

</details>

---

<a id="api-uo-getprofile"></a>
### `UO.GetProfile`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetProfile(serial: Variant) -> String
```

**Описание**

GetProfile — function, зареєстрований поточним runtime InjectionScript. Параметри: serial: Variant. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 serial; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetProfile(serial: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `serial` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 serial; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR text = UO.GetProfile(self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetProfile`
- `ARGUMENT CONTRACT -> position 1 serial; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetProfile(serial: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetProfile(serial: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetProfile(serial: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetProfile(serial: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-loadhotkeys"></a>
### `UO.LoadHotkeys`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.LoadHotkeys()
```

**Описание**

UO.LoadHotkeys — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["LoadHotkeys"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.


**Пример Yoko Script**

```vb
UO.LoadHotkeys()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["LoadHotkeys"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-profilename"></a>
### `UO.ProfileName`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ProfileName() -> Variant
```

**Описание**

UO.ProfileName — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ProfileName"]; BRIDGE CONTRACT -&gt; IApiBridge.ProfileName.


**Пример Yoko Script**

```vb
VAR value = UO.ProfileName()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ProfileName"]`
- `BRIDGE CONTRACT -> IApiBridge.ProfileName`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ProfileName: String`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ProfileName: String`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_ProfileName()`
- `RESULT -> new InjectionValue(bridge.ProfileName)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.ProfileName);`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-profileshardname"></a>
### `UO.ProfileShardName`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ProfileShardName() -> Variant
```

**Описание**

UO.ProfileShardName — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ProfileShardName"]; BRIDGE CONTRACT -&gt; IApiBridge.ShardName.


**Пример Yoko Script**

```vb
VAR value = UO.ProfileShardName()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ProfileShardName"]`
- `BRIDGE CONTRACT -> IApiBridge.ShardName`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ShardName: String`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName: String`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_ShardName()`
- `RESULT -> new InjectionValue(bridge.ShardName)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.ShardName);`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-reqprofile"></a>
### `UO.ReqProfile`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ReqProfile()
UO.ReqProfile(mobile: Variant)
```

**Описание**

UO.ReqProfile — command, зареєстрований поточним runtime InjectionScript. Параметри: mobile: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["ReqProfile"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `mobile` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 mobile: consumed by the ReqProfile branch |

**Пример Yoko Script**

```vb
UO.ReqProfile(self)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["ReqProfile"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT -> position 1 mobile: consumed by the ReqProfile branch`

</details>

---

<a id="api-uo-resetprofile"></a>
### `UO.ResetProfile`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ResetProfile()
```

**Описание**

UO.ResetProfile — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["ResetProfile"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.


**Пример Yoko Script**

```vb
UO.ResetProfile()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["ResetProfile"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-saveconfig"></a>
### `UO.SaveConfig`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SaveConfig()
```

**Описание**

UO.SaveConfig — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.SaveConfig; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.SaveConfig(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.SaveConfig().


**Пример Yoko Script**

```vb
UO.SaveConfig()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.SaveConfig`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.SaveConfig()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SaveConfig()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveConfig()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveConfig()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-savehotkeys"></a>
### `UO.SaveHotkeys`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SaveHotkeys()
```

**Описание**

UO.SaveHotkeys — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["SaveHotkeys"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.


**Пример Yoko Script**

```vb
UO.SaveHotkeys()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["SaveHotkeys"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

