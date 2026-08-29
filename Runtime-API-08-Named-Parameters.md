# Runtime API — Именованные параметры

**Категория Runtime:** Іменовані параметри · **Элементов:** 70

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Идентификация](Runtime-API-07-Identification) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Управление клиентом →](Runtime-API-09-Client-Control)

## Команды раздела

- [`above`](#api-above) — `Property`
- [`all`](#api-all) — `Property`
- [`backpack`](#api-backpack) — `Property`
- [`below`](#api-below) — `Property`
- [`Connected`](#api-connected) — `Function`
- [`Dir`](#api-dir) — `Function`
- [`Direction`](#api-direction) — `Function`
- [`east`](#api-east) — `Property`
- [`far`](#api-far) — `Property`
- [`finditem`](#api-finditem) — `Property`
- [`Followers`](#api-followers) — `Function`
- [`FollowersMax`](#api-followersmax) — `Function`
- [`GetFollowers`](#api-getfollowers) — `Function`
- [`GetFollowersMax`](#api-getfollowersmax) — `Function`
- [`GetGold`](#api-getgold) — `Function`
- [`GetPetsCurrent`](#api-getpetscurrent) — `Function`
- [`GetPetsMax`](#api-getpetsmax) — `Function`
- [`GetWorldNum`](#api-getworldnum) — `Function`
- [`Gold`](#api-gold) — `Function`
- [`human`](#api-human) — `Property`
- [`IsMoving`](#api-ismoving) — `Function`
- [`IsOnline`](#api-isonline) — `Function`
- [`lastcorpse`](#api-lastcorpse) — `Property`
- [`laststatus`](#api-laststatus) — `Property`
- [`lasttarget`](#api-lasttarget) — `Property`
- [`medium`](#api-medium) — `Property`
- [`mob`](#api-mob) — `Property`
- [`Moving`](#api-moving) — `Function`
- [`Name`](#api-name) — `Function`
- [`near`](#api-near) — `Property`
- [`north`](#api-north) — `Property`
- [`npc`](#api-npc) — `Property`
- [`Online`](#api-online) — `Function`
- [`PetsCurrent`](#api-petscurrent) — `Function`
- [`PetsMax`](#api-petsmax) — `Function`
- [`self`](#api-self) — `Property`
- [`south`](#api-south) — `Property`
- [`UO.Backpack`](#api-uo-backpack) — `Function`
- [`UO.Connected`](#api-uo-connected) — `Function`
- [`UO.Dir`](#api-uo-dir) — `Function`
- [`UO.Direction`](#api-uo-direction) — `Function`
- [`UO.FindItem`](#api-uo-finditem) — `Function`
- [`UO.Followers`](#api-uo-followers) — `Function`
- [`UO.FollowersMax`](#api-uo-followersmax) — `Function`
- [`UO.GetFollowers`](#api-uo-getfollowers) — `Function`
- [`UO.GetFollowersMax`](#api-uo-getfollowersmax) — `Function`
- [`UO.GetGold`](#api-uo-getgold) — `Function`
- [`UO.GetPetsCurrent`](#api-uo-getpetscurrent) — `Function`
- [`UO.GetPetsMax`](#api-uo-getpetsmax) — `Function`
- [`UO.GetWorldNum`](#api-uo-getworldnum) — `Function`
- [`UO.Gold`](#api-uo-gold) — `Function`
- [`UO.IsMoving`](#api-uo-ismoving) — `Function`
- [`UO.IsOnline`](#api-uo-isonline) — `Function`
- [`UO.LastStatus`](#api-uo-laststatus) — `Function`
- [`UO.LastTarget`](#api-uo-lasttarget) — `Function`
- [`UO.Moving`](#api-uo-moving) — `Function`
- [`UO.Name`](#api-uo-name) — `Function`
- [`UO.Online`](#api-uo-online) — `Function`
- [`UO.PetsCurrent`](#api-uo-petscurrent) — `Function`
- [`UO.PetsMax`](#api-uo-petsmax) — `Function`
- [`UO.Self`](#api-uo-self) — `Function`
- [`UO.WorldNum`](#api-uo-worldnum) — `Function`
- [`UO.X`](#api-uo-x) — `Function`
- [`UO.Y`](#api-uo-y) — `Function`
- [`UO.Z`](#api-uo-z) — `Function`
- [`west`](#api-west) — `Property`
- [`WorldNum`](#api-worldnum) — `Function`
- [`X`](#api-x) — `Function`
- [`Y`](#api-y) — `Function`
- [`Z`](#api-z) — `Function`

<a id="api-above"></a>
### `above`

- **Тип:** `Property`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
above -> String
```

**Описание**

above — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass153_0.&lt;AddFilterValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass153_0.&lt;AddFilterValue&gt;b__0; DATA -&gt; built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter.


**Пример Yoko Script**

```vb
VAR value = above
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass153_0.<AddFilterValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass153_0.<AddFilterValue>b__0`
- `DATA -> built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter`

</details>

---

<a id="api-all"></a>
### `all`

- **Тип:** `Property`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
all -> String
```

**Описание**

all — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass153_0.&lt;AddFilterValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass153_0.&lt;AddFilterValue&gt;b__0; DATA -&gt; built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter.


**Пример Yoko Script**

```vb
VAR value = all
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass153_0.<AddFilterValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass153_0.<AddFilterValue>b__0`
- `DATA -> built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter`

</details>

---

<a id="api-backpack"></a>
### `backpack`

- **Тип:** `Property`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
backpack -> Variant
```

**Описание**

backpack — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass154_0.&lt;AddShortcutValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass154_0.&lt;AddShortcutValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR serial = UO.Backpack()
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass154_0.<AddShortcutValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass154_0.<AddShortcutValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-below"></a>
### `below`

- **Тип:** `Property`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
below -> String
```

**Описание**

below — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass153_0.&lt;AddFilterValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass153_0.&lt;AddFilterValue&gt;b__0; DATA -&gt; built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter.


**Пример Yoko Script**

```vb
VAR value = below
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass153_0.<AddFilterValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass153_0.<AddFilterValue>b__0`
- `DATA -> built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter`

</details>

---

<a id="api-connected"></a>
### `Connected`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Connected() -> Integer
Connected -> Integer
```

**Описание**

Connected — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__38; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__38; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.Connected
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__38`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__38`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-dir"></a>
### `Dir`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Dir() -> Integer
Dir -> Integer
```

**Описание**

Dir — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__30; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__30; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.Dir
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__30`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__30`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-direction"></a>
### `Direction`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Direction() -> Integer
Direction -> Integer
```

**Описание**

Direction — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__30; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__30; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.Direction
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__30`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__30`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-east"></a>
### `east`

- **Тип:** `Property`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
east -> String
```

**Описание**

east — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass153_0.&lt;AddFilterValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass153_0.&lt;AddFilterValue&gt;b__0; DATA -&gt; built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter.


**Пример Yoko Script**

```vb
VAR value = east
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass153_0.<AddFilterValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass153_0.<AddFilterValue>b__0`
- `DATA -> built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter`

</details>

---

<a id="api-far"></a>
### `far`

- **Тип:** `Property`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
far -> String
```

**Описание**

far — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass153_0.&lt;AddFilterValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass153_0.&lt;AddFilterValue&gt;b__0; DATA -&gt; built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter.


**Пример Yoko Script**

```vb
VAR value = far
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass153_0.<AddFilterValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass153_0.<AddFilterValue>b__0`
- `DATA -> built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter`

</details>

---

<a id="api-finditem"></a>
### `finditem`

- **Тип:** `Property`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
finditem -> Variant
```

**Описание**

finditem — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass154_0.&lt;AddShortcutValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass154_0.&lt;AddShortcutValue&gt;b__0; DATA -&gt; ClassicUO World.Items / World.Mobiles / container and object collections.


**Пример Yoko Script**

```vb
VAR value = UO.FindItem
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass154_0.<AddShortcutValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass154_0.<AddShortcutValue>b__0`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-followers"></a>
### `Followers`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Followers() -> Integer
Followers -> Integer
```

**Описание**

Followers — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__22; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Followers: Int32; CLASSICUO -&gt; ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Followers
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__22`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Followers: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Followers()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-followersmax"></a>
### `FollowersMax`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
FollowersMax() -> Integer
FollowersMax -> Integer
```

**Описание**

FollowersMax — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__23; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.FollowersMax: Int32; CLASSICUO -&gt; ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.FollowersMax
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__23`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.FollowersMax: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_FollowersMax()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-getfollowers"></a>
### `GetFollowers`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetFollowers() -> Integer
GetFollowers -> Integer
```

**Описание**

GetFollowers — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__22; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__22; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.GetFollowers
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__22`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__22`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getfollowersmax"></a>
### `GetFollowersMax`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetFollowersMax() -> Integer
GetFollowersMax -> Integer
```

**Описание**

GetFollowersMax — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__23; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__23; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.GetFollowersMax
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__23`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__23`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-getgold"></a>
### `GetGold`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetGold() -> Integer
GetGold -> Integer
```

**Описание**

GetGold — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__15; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__15; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.GetGold
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__15`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__15`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getpetscurrent"></a>
### `GetPetsCurrent`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetPetsCurrent() -> Integer
GetPetsCurrent -> Integer
```

**Описание**

GetPetsCurrent — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__22; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__22; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.GetPetsCurrent
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__22`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__22`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getpetsmax"></a>
### `GetPetsMax`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetPetsMax() -> Integer
GetPetsMax -> Integer
```

**Описание**

GetPetsMax — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__23; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__23; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.GetPetsMax
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__23`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__23`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-getworldnum"></a>
### `GetWorldNum`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetWorldNum() -> Integer
GetWorldNum -> Integer
```

**Описание**

GetWorldNum — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__26; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__26; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.GetWorldNum
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__26`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__26`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-gold"></a>
### `Gold`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Gold() -> Integer
Gold -> Integer
```

**Описание**

Gold — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__15; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Gold(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Gold: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Gold
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__15`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Gold()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Gold: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Gold: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Gold()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-human"></a>
### `human`

- **Тип:** `Property`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
human -> String
```

**Описание**

human — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass153_0.&lt;AddFilterValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass153_0.&lt;AddFilterValue&gt;b__0; DATA -&gt; built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter.


**Пример Yoko Script**

```vb
VAR value = human
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass153_0.<AddFilterValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass153_0.<AddFilterValue>b__0`
- `DATA -> built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter`

</details>

---

<a id="api-ismoving"></a>
### `IsMoving`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
IsMoving() -> Integer
IsMoving -> Integer
```

**Описание**

IsMoving — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__37; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.IsMoving(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.IsMoving().


**Пример Yoko Script**

```vb
VAR value = UO.IsMoving
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__37`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.IsMoving()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.IsMoving()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMoving()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMoving()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-isonline"></a>
### `IsOnline`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
IsOnline() -> Integer
IsOnline -> Integer
```

**Описание**

IsOnline — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__38; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.IsOnline(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.IsOnline().


**Пример Yoko Script**

```vb
VAR value = UO.IsOnline
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__38`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.IsOnline()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.IsOnline()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-lastcorpse"></a>
### `lastcorpse`

- **Тип:** `Property`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
lastcorpse -> Variant
```

**Описание**

lastcorpse — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass154_0.&lt;AddShortcutValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass154_0.&lt;AddShortcutValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = lastcorpse
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass154_0.<AddShortcutValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass154_0.<AddShortcutValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-laststatus"></a>
### `laststatus`

- **Тип:** `Property`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
laststatus -> Variant
```

**Описание**

laststatus — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass154_0.&lt;AddShortcutValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass154_0.&lt;AddShortcutValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR serial = UO.LastStatus()
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass154_0.<AddShortcutValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass154_0.<AddShortcutValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-lasttarget"></a>
### `lasttarget`

- **Тип:** `Property`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
lasttarget -> Variant
```

**Описание**

lasttarget — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass154_0.&lt;AddShortcutValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass154_0.&lt;AddShortcutValue&gt;b__0; DATA -&gt; script arguments -&gt; ClassicUO GameActions/client state -&gt; server packet or local client action.


**Пример Yoko Script**

```vb
VAR serial = UO.LastTarget()
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass154_0.<AddShortcutValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass154_0.<AddShortcutValue>b__0`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-medium"></a>
### `medium`

- **Тип:** `Property`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
medium -> String
```

**Описание**

medium — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass153_0.&lt;AddFilterValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass153_0.&lt;AddFilterValue&gt;b__0; DATA -&gt; built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter.


**Пример Yoko Script**

```vb
VAR value = medium
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass153_0.<AddFilterValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass153_0.<AddFilterValue>b__0`
- `DATA -> built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter`

</details>

---

<a id="api-mob"></a>
### `mob`

- **Тип:** `Property`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
mob -> String
```

**Описание**

mob — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass153_0.&lt;AddFilterValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass153_0.&lt;AddFilterValue&gt;b__0; DATA -&gt; built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter.


**Пример Yoko Script**

```vb
VAR value = mob
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass153_0.<AddFilterValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass153_0.<AddFilterValue>b__0`
- `DATA -> built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter`

</details>

---

<a id="api-moving"></a>
### `Moving`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Moving() -> Integer
Moving -> Integer
```

**Описание**

Moving — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__37; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__37; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.Moving
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__37`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__37`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-name"></a>
### `Name`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Name() -> String
Name -> String
```

**Описание**

Name — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__39; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__39; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.Name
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

<a id="api-near"></a>
### `near`

- **Тип:** `Property`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
near -> String
```

**Описание**

near — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass153_0.&lt;AddFilterValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass153_0.&lt;AddFilterValue&gt;b__0; DATA -&gt; built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter.


**Пример Yoko Script**

```vb
VAR value = near
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass153_0.<AddFilterValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass153_0.<AddFilterValue>b__0`
- `DATA -> built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter`

</details>

---

<a id="api-north"></a>
### `north`

- **Тип:** `Property`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
north -> String
```

**Описание**

north — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass153_0.&lt;AddFilterValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass153_0.&lt;AddFilterValue&gt;b__0; DATA -&gt; built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter.


**Пример Yoko Script**

```vb
VAR value = north
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass153_0.<AddFilterValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass153_0.<AddFilterValue>b__0`
- `DATA -> built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter`

</details>

---

<a id="api-npc"></a>
### `npc`

- **Тип:** `Property`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
npc -> String
```

**Описание**

npc — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass153_0.&lt;AddFilterValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass153_0.&lt;AddFilterValue&gt;b__0; DATA -&gt; built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter.


**Пример Yoko Script**

```vb
VAR value = npc
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass153_0.<AddFilterValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass153_0.<AddFilterValue>b__0`
- `DATA -> built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter`

</details>

---

<a id="api-online"></a>
### `Online`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Online() -> Integer
Online -> Integer
```

**Описание**

Online — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__38; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__38; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.Online
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__38`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__38`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-petscurrent"></a>
### `PetsCurrent`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
PetsCurrent() -> Integer
PetsCurrent -> Integer
```

**Описание**

PetsCurrent — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__22; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__22; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.PetsCurrent
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__22`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__22`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-petsmax"></a>
### `PetsMax`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
PetsMax() -> Integer
PetsMax -> Integer
```

**Описание**

PetsMax — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__23; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__23; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.PetsMax
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__23`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__23`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-self"></a>
### `self`

- **Тип:** `Property`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
self -> Variant
```

**Описание**

self — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass154_0.&lt;AddShortcutValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass154_0.&lt;AddShortcutValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR serial = UO.Self()
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass154_0.<AddShortcutValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass154_0.<AddShortcutValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-south"></a>
### `south`

- **Тип:** `Property`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
south -> String
```

**Описание**

south — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass153_0.&lt;AddFilterValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass153_0.&lt;AddFilterValue&gt;b__0; DATA -&gt; built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter.


**Пример Yoko Script**

```vb
VAR value = south
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass153_0.<AddFilterValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass153_0.<AddFilterValue>b__0`
- `DATA -> built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter`

</details>

---

<a id="api-uo-backpack"></a>
### `UO.Backpack`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Backpack() -> Variant
```

**Описание**

backpack — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass154_0.&lt;AddShortcutValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass154_0.&lt;AddShortcutValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR serial = UO.Backpack()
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
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Backpack"]`
- `BRIDGE CONTRACT -> IApiBridge.Backpack`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Backpack: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Backpack()`
- `RESULT -> new InjectionValue(bridge.Backpack)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Backpack);`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-connected"></a>
### `UO.Connected`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Connected() -> Variant
UO.Connected -> Integer
```

**Описание**

Connected — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__38; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__38; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.Connected
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Connected"]`
- `BRIDGE CONTRACT -> IApiBridge.IsOnline`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.IsOnline()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline()`
- `RESULT -> new InjectionValue(bridge.IsOnline())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.IsOnline());`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__38`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__38`

</details>

---

<a id="api-uo-dir"></a>
### `UO.Dir`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Dir() -> Integer
UO.Dir -> Integer
```

**Описание**

Dir — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__30; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__30; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.Dir
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__30`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__30`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-direction"></a>
### `UO.Direction`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Direction() -> Integer
UO.Direction -> Integer
```

**Описание**

Direction — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__30; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__30; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.Direction
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__30`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__30`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-finditem"></a>
### `UO.FindItem`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.FindItem() -> Variant
UO.FindItem -> Integer
```

**Описание**

finditem — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass154_0.&lt;AddShortcutValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass154_0.&lt;AddShortcutValue&gt;b__0; DATA -&gt; ClassicUO World.Items / World.Mobiles / container and object collections.


**Пример Yoko Script**

```vb
VAR value = UO.FindItem
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["FindItem"]`
- `BRIDGE CONTRACT -> IApiBridge.FindItem`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.FindItem: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindItem: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_FindItem()`
- `RESULT -> new InjectionValue(bridge.FindItem)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.FindItem);`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.<Register>b__29_0`

</details>

---

<a id="api-uo-followers"></a>
### `UO.Followers`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Followers() -> Integer
UO.Followers -> Integer
```

**Описание**

Followers — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__22; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Followers: Int32; CLASSICUO -&gt; ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Followers
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__22`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Followers: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Followers()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-followersmax"></a>
### `UO.FollowersMax`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.FollowersMax() -> Integer
UO.FollowersMax -> Integer
```

**Описание**

FollowersMax — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__23; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.FollowersMax: Int32; CLASSICUO -&gt; ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.FollowersMax
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__23`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.FollowersMax: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_FollowersMax()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-getfollowers"></a>
### `UO.GetFollowers`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetFollowers() -> Integer
UO.GetFollowers -> Integer
```

**Описание**

GetFollowers — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__22; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__22; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.GetFollowers
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__22`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__22`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getfollowersmax"></a>
### `UO.GetFollowersMax`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetFollowersMax() -> Integer
UO.GetFollowersMax -> Integer
```

**Описание**

GetFollowersMax — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__23; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__23; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.GetFollowersMax
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__23`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__23`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-getgold"></a>
### `UO.GetGold`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetGold() -> Integer
UO.GetGold -> Integer
```

**Описание**

GetGold — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__15; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__15; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.GetGold
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__15`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__15`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getpetscurrent"></a>
### `UO.GetPetsCurrent`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetPetsCurrent() -> Integer
UO.GetPetsCurrent -> Integer
```

**Описание**

GetPetsCurrent — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__22; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__22; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.GetPetsCurrent
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__22`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__22`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getpetsmax"></a>
### `UO.GetPetsMax`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetPetsMax() -> Integer
UO.GetPetsMax -> Integer
```

**Описание**

GetPetsMax — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__23; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__23; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.GetPetsMax
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__23`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__23`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-getworldnum"></a>
### `UO.GetWorldNum`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetWorldNum() -> Integer
UO.GetWorldNum -> Integer
```

**Описание**

GetWorldNum — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__26; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__26; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.GetWorldNum
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__26`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__26`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-gold"></a>
### `UO.Gold`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Gold() -> Variant
UO.Gold -> Integer
```

**Описание**

Gold — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__15; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Gold(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Gold: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Gold
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Gold"]`
- `BRIDGE CONTRACT -> IApiBridge.Gold`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Gold: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Gold: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Gold()`
- `RESULT -> new InjectionValue(bridge.Gold)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Gold);`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Gold()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Gold`

</details>

---

<a id="api-uo-ismoving"></a>
### `UO.IsMoving`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IsMoving() -> Integer
UO.IsMoving -> Integer
```

**Описание**

IsMoving — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__37; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.IsMoving(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.IsMoving().


**Пример Yoko Script**

```vb
VAR value = UO.IsMoving
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.IsMoving`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.IsMoving()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.IsMoving()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMoving()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMoving()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__37`

</details>

---

<a id="api-uo-isonline"></a>
### `UO.IsOnline`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IsOnline() -> Integer
UO.IsOnline -> Integer
```

**Описание**

IsOnline — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__38; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.IsOnline(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.IsOnline().


**Пример Yoko Script**

```vb
VAR value = UO.IsOnline
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.IsOnline`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.IsOnline()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.IsOnline()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__38`

</details>

---

<a id="api-uo-laststatus"></a>
### `UO.LastStatus`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.LastStatus() -> Variant
```

**Описание**

laststatus — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass154_0.&lt;AddShortcutValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass154_0.&lt;AddShortcutValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR serial = UO.LastStatus()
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
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["LastStatus"]`
- `BRIDGE CONTRACT -> IApiBridge.LastStatus`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.LastStatus: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_LastStatus()`
- `RESULT -> new InjectionValue(bridge.LastStatus)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.LastStatus);`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-lasttarget"></a>
### `UO.LastTarget`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.LastTarget() -> Variant
```

**Описание**

lasttarget — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass154_0.&lt;AddShortcutValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass154_0.&lt;AddShortcutValue&gt;b__0; DATA -&gt; script arguments -&gt; ClassicUO GameActions/client state -&gt; server packet or local client action.


**Пример Yoko Script**

```vb
VAR serial = UO.LastTarget()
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
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["LastTarget"]`
- `BRIDGE CONTRACT -> IApiBridge.LastTarget`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.LastTarget: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_LastTarget()`
- `RESULT -> new InjectionValue(bridge.LastTarget)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.LastTarget);`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-moving"></a>
### `UO.Moving`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Moving() -> Integer
UO.Moving -> Integer
```

**Описание**

Moving — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__37; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__37; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.Moving
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__37`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__37`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-name"></a>
### `UO.Name`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Name() -> String
UO.Name -> String
```

**Описание**

Name — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__39; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__39; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.Name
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

<a id="api-uo-online"></a>
### `UO.Online`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Online() -> Integer
UO.Online -> Integer
```

**Описание**

Online — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__38; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__38; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.Online
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__38`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__38`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-petscurrent"></a>
### `UO.PetsCurrent`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.PetsCurrent() -> Variant
UO.PetsCurrent -> Integer
```

**Описание**

PetsCurrent — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__22; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__22; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.PetsCurrent
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["PetsCurrent"]`
- `BRIDGE CONTRACT -> IApiBridge.Followers`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Followers: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Followers()`
- `RESULT -> new InjectionValue(bridge.Followers)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Followers);`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__22`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__22`

</details>

---

<a id="api-uo-petsmax"></a>
### `UO.PetsMax`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.PetsMax() -> Variant
UO.PetsMax -> Integer
```

**Описание**

PetsMax — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__23; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__23; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.PetsMax
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["PetsMax"]`
- `BRIDGE CONTRACT -> IApiBridge.FollowersMax`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.FollowersMax: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_FollowersMax()`
- `RESULT -> new InjectionValue(bridge.FollowersMax)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.FollowersMax);`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__23`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__23`

</details>

---

<a id="api-uo-self"></a>
### `UO.Self`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Self() -> Variant
```

**Описание**

self — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass154_0.&lt;AddShortcutValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass154_0.&lt;AddShortcutValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR serial = UO.Self()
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
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Self"]`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.Self)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Self);`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-worldnum"></a>
### `UO.WorldNum`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.WorldNum() -> Variant
UO.WorldNum -> Integer
```

**Описание**

UO.WorldNum — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__26; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__26; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.WorldNum
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["WorldNum"]`
- `BRIDGE CONTRACT -> IApiBridge.WorldNumber`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.WorldNumber: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_WorldNumber()`
- `RESULT -> new InjectionValue(bridge.WorldNumber)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.WorldNumber);`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__26`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__26`

</details>

---

<a id="api-uo-x"></a>
### `UO.X`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.X() -> Integer
UO.X -> Integer
```

**Описание**

UO.X — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__27; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__27; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.X
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__27`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__27`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-y"></a>
### `UO.Y`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Y() -> Integer
UO.Y -> Integer
```

**Описание**

UO.Y — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__28; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__28; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.Y
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__28`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__28`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-z"></a>
### `UO.Z`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Z() -> Integer
UO.Z -> Integer
```

**Описание**

UO.Z — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__29; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__29; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.Z
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__29`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__29`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-west"></a>
### `west`

- **Тип:** `Property`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
west -> String
```

**Описание**

west — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass153_0.&lt;AddFilterValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass153_0.&lt;AddFilterValue&gt;b__0; DATA -&gt; built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter.


**Пример Yoko Script**

```vb
VAR value = west
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass153_0.<AddFilterValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass153_0.<AddFilterValue>b__0`
- `DATA -> built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter`

</details>

---

<a id="api-worldnum"></a>
### `WorldNum`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
WorldNum() -> Integer
WorldNum -> Integer
```

**Описание**

UO.WorldNum — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__26; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__26; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.WorldNum
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__26`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__26`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-x"></a>
### `X`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
X() -> Integer
```

**Описание**

UO.X — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__27; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__27; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.X
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__27`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__27`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-y"></a>
### `Y`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Y() -> Integer
```

**Описание**

UO.Y — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__28; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__28; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.Y
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__28`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__28`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-z"></a>
### `Z`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Z() -> Integer
```

**Описание**

UO.Z — property, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__29; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_0.&lt;RegisterCharacterGetterAliases&gt;b__29; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = UO.Z
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__29`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__29`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

