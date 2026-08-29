# Runtime API — Идентификация

**Категория Runtime:** Ідентифікація · **Элементов:** 14

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Способности оружия](Runtime-API-06-Weapon-Abilities) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Именованные параметры →](Runtime-API-08-Named-Parameters)

## Команды раздела

- [`CharacterTitle`](#api-charactertitle) — `Function`
- [`CharName`](#api-charname) — `Function`
- [`CharTitle`](#api-chartitle) — `Function`
- [`GetRace`](#api-getrace) — `Function`
- [`GetSex`](#api-getsex) — `Function`
- [`Race`](#api-race) — `Function`
- [`Sex`](#api-sex) — `Function`
- [`UO.CharacterTitle`](#api-uo-charactertitle) — `Function`
- [`UO.CharName`](#api-uo-charname) — `Function`
- [`UO.CharTitle`](#api-uo-chartitle) — `Function`
- [`UO.GetRace`](#api-uo-getrace) — `Function`
- [`UO.GetSex`](#api-uo-getsex) — `Function`
- [`UO.Race`](#api-uo-race) — `Function`
- [`UO.Sex`](#api-uo-sex) — `Function`

<a id="api-charactertitle"></a>
### `CharacterTitle`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
CharacterTitle() -> String
CharacterTitle -> String
```

**Описание**

CharacterTitle — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__40; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.CharacterTitle: String; CLASSICUO -&gt; ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle: String.


**Пример Yoko Script**

```vb
VAR value = UO.CharacterTitle
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__40`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.CharacterTitle: String`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle: String`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_CharacterTitle()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-charname"></a>
### `CharName`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
CharName() -> String
CharName -> String
```

**Описание**

CharName — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__39; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__39; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.CharName
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__39`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__39`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-chartitle"></a>
### `CharTitle`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
CharTitle() -> String
CharTitle -> String
```

**Описание**

CharTitle — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__40; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__40; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.CharTitle
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__40`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__40`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-getrace"></a>
### `GetRace`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetRace() -> Integer
GetRace -> Integer
```

**Описание**

GetRace — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__24; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__24; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.GetRace
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__24`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__24`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getsex"></a>
### `GetSex`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetSex() -> Integer
GetSex -> Integer
```

**Описание**

GetSex — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__25; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__25; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.GetSex
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__25`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__25`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-race"></a>
### `Race`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Race() -> Integer
Race -> Integer
```

**Описание**

Race — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__24; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Race: Int32; CLASSICUO -&gt; ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Race: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Race
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__24`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Race: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Race: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Race()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-sex"></a>
### `Sex`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Sex() -> Integer
Sex -> Integer
```

**Описание**

Sex — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__25; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Sex: Int32; CLASSICUO -&gt; ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Sex: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Sex
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__25`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Sex: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Sex: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Sex()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-charactertitle"></a>
### `UO.CharacterTitle`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.CharacterTitle() -> String
UO.CharacterTitle -> String
```

**Описание**

CharacterTitle — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__40; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.CharacterTitle: String; CLASSICUO -&gt; ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle: String.


**Пример Yoko Script**

```vb
VAR value = UO.CharacterTitle
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__40`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.CharacterTitle: String`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle: String`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_CharacterTitle()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-charname"></a>
### `UO.CharName`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: String | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.CharName() -> Variant
UO.CharName -> String
```

**Описание**

CharName — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__39; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__39; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.CharName
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["CharName"]`
- `ARGUMENT -> position 1 arg1; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetName`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetName(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.GetName(Arg(0, bridge.Self)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__39`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__39`

</details>

---

<a id="api-uo-chartitle"></a>
### `UO.CharTitle`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: String | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.CharTitle() -> Variant
UO.CharTitle -> String
```

**Описание**

CharTitle — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__40; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__40; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.CharTitle
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["CharTitle"]`
- `BRIDGE CONTRACT -> IApiBridge.CharacterTitle`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.CharacterTitle: String`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle: String`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_CharacterTitle()`
- `RESULT -> new InjectionValue(bridge.CharacterTitle)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.CharacterTitle);`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__40`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__40`

</details>

---

<a id="api-uo-getrace"></a>
### `UO.GetRace`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetRace() -> Integer
UO.GetRace -> Integer
```

**Описание**

GetRace — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__24; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__24; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.GetRace
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__24`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__24`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getsex"></a>
### `UO.GetSex`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetSex() -> Integer
UO.GetSex -> Integer
```

**Описание**

GetSex — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__25; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__25; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.GetSex
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__25`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__25`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-race"></a>
### `UO.Race`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Race() -> Variant
UO.Race -> Integer
```

**Описание**

Race — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__24; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Race: Int32; CLASSICUO -&gt; ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Race: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Race
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Race"]`
- `BRIDGE CONTRACT -> IApiBridge.Race`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Race: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Race: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Race()`
- `RESULT -> new InjectionValue(bridge.Race)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Race);`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__24`

</details>

---

<a id="api-uo-sex"></a>
### `UO.Sex`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Sex() -> Variant
UO.Sex -> Integer
```

**Описание**

Sex — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__25; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Sex: Int32; CLASSICUO -&gt; ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Sex: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Sex
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Sex"]`
- `BRIDGE CONTRACT -> IApiBridge.Sex`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Sex: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Sex: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Sex()`
- `RESULT -> new InjectionValue(bridge.Sex)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Sex);`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__25`

</details>

---

