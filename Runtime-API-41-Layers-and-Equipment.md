# Runtime API — Слои и экипировка

**Категория Runtime:** Шари й екіпірування · **Элементов:** 44

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Чтение журнала](Runtime-API-40-Journal-Reading) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Yoko BASIC →](Runtime-API-42-Yoko-BASIC)

## Команды раздела

- [`Arms`](#api-arms) — `Constant`
- [`BackpackLayer`](#api-backpacklayer) — `Constant`
- [`Bank`](#api-bank) — `Constant`
- [`Beard`](#api-beard) — `Constant`
- [`Bpack`](#api-bpack) — `Constant`
- [`Brace`](#api-brace) — `Constant`
- [`Bracelet`](#api-bracelet) — `Constant`
- [`Cloak`](#api-cloak) — `Constant`
- [`Ear`](#api-ear) — `Constant`
- [`Earrings`](#api-earrings) — `Constant`
- [`Face`](#api-face) — `Constant`
- [`Gloves`](#api-gloves) — `Constant`
- [`Hair`](#api-hair) — `Constant`
- [`Hat`](#api-hat) — `Constant`
- [`Helmet`](#api-helmet) — `Constant`
- [`Invalid`](#api-invalid) — `Constant`
- [`LeftHand`](#api-lefthand) — `Constant`
- [`Legs`](#api-legs) — `Constant`
- [`Lhand`](#api-lhand) — `Constant`
- [`Mount`](#api-mount) — `Constant`
- [`Neck`](#api-neck) — `Constant`
- [`Necklace`](#api-necklace) — `Constant`
- [`NRstk`](#api-nrstk) — `Constant`
- [`OneHanded`](#api-onehanded) — `Constant`
- [`Pants`](#api-pants) — `Constant`
- [`Rhand`](#api-rhand) — `Constant`
- [`RightHand`](#api-righthand) — `Constant`
- [`Ring`](#api-ring) — `Constant`
- [`Robe`](#api-robe) — `Constant`
- [`Rstk`](#api-rstk) — `Constant`
- [`Sell`](#api-sell) — `Constant`
- [`Shirt`](#api-shirt) — `Constant`
- [`Shoes`](#api-shoes) — `Constant`
- [`ShopBuy`](#api-shopbuy) — `Constant`
- [`ShopBuyRestock`](#api-shopbuyrestock) — `Constant`
- [`ShopSell`](#api-shopsell) — `Constant`
- [`Skirt`](#api-skirt) — `Constant`
- [`Talisman`](#api-talisman) — `Constant`
- [`Torso`](#api-torso) — `Constant`
- [`Tunic`](#api-tunic) — `Constant`
- [`TwoHanded`](#api-twohanded) — `Constant`
- [`UO.Mount`](#api-uo-mount) — `Command`
- [`UO.Sell`](#api-uo-sell) — `Command`
- [`Waist`](#api-waist) — `Constant`

<a id="api-arms"></a>
### `Arms`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Arms -> String
```

**Описание**

Arms — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x13 (19). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript runtime state and the persistent Yoko character/profile store.


**Пример Yoko Script**

```vb
VAR value = Arms
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-backpacklayer"></a>
### `BackpackLayer`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
BackpackLayer -> String
```

**Описание**

BackpackLayer — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x15 (21). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = BackpackLayer
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-bank"></a>
### `Bank`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Bank -> String
```

**Описание**

Bank — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x1D (29). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Bank
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-beard"></a>
### `Beard`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Beard -> String
```

**Описание**

Beard — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x10 (16). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Beard
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-bpack"></a>
### `Bpack`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Bpack -> String
```

**Описание**

Bpack — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x15 (21). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Bpack
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-brace"></a>
### `Brace`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Brace -> String
```

**Описание**

Brace — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x0E (14). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Brace
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-bracelet"></a>
### `Bracelet`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Bracelet -> String
```

**Описание**

Bracelet — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x0E (14). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Bracelet
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-cloak"></a>
### `Cloak`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Cloak -> String
```

**Описание**

Cloak — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x14 (20). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Cloak
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-ear"></a>
### `Ear`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Ear -> String
```

**Описание**

Ear — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x12 (18). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Ear
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-earrings"></a>
### `Earrings`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Earrings -> String
```

**Описание**

Earrings — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x12 (18). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Earrings
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-face"></a>
### `Face`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Face -> String
```

**Описание**

Face — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x0F (15). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Face
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-gloves"></a>
### `Gloves`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Gloves -> String
```

**Описание**

Gloves — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x07 (7). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Gloves
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-hair"></a>
### `Hair`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Hair -> String
```

**Описание**

Hair — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x0B (11). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Hair
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-hat"></a>
### `Hat`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Hat -> String
```

**Описание**

Hat — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x06 (6). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Hat
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-helmet"></a>
### `Helmet`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Helmet -> String
```

**Описание**

Helmet — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x06 (6). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Helmet
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-invalid"></a>
### `Invalid`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Invalid -> String
```

**Описание**

Invalid — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x00 (0). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Invalid
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-lefthand"></a>
### `LeftHand`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
LeftHand -> String
```

**Описание**

LeftHand — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x02 (2). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = LeftHand
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-legs"></a>
### `Legs`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Legs -> String
```

**Описание**

Legs — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x18 (24). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Legs
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-lhand"></a>
### `Lhand`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Lhand -> String
```

**Описание**

Lhand — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x02 (2). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Lhand
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-mount"></a>
### `Mount`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Mount -> String
```

**Описание**

Mount — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x19 (25). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
UO.Mount(1)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-neck"></a>
### `Neck`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Neck -> String
```

**Описание**

Neck — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x0A (10). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Neck
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-necklace"></a>
### `Necklace`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Necklace -> String
```

**Описание**

Necklace — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x0A (10). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Necklace
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-nrstk"></a>
### `NRstk`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
NRstk -> String
```

**Описание**

NRstk — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x1B (27). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = NRstk
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-onehanded"></a>
### `OneHanded`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
OneHanded -> String
```

**Описание**

OneHanded — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x01 (1). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = OneHanded
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-pants"></a>
### `Pants`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Pants -> String
```

**Описание**

Pants — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x04 (4). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Pants
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-rhand"></a>
### `Rhand`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Rhand -> String
```

**Описание**

Rhand — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x01 (1). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Rhand
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-righthand"></a>
### `RightHand`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
RightHand -> String
```

**Описание**

RightHand — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x01 (1). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = RightHand
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-ring"></a>
### `Ring`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Ring -> String
```

**Описание**

Ring — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x08 (8). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Ring
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-robe"></a>
### `Robe`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Robe -> String
```

**Описание**

Robe — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x16 (22). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Robe
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-rstk"></a>
### `Rstk`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Rstk -> String
```

**Описание**

Rstk — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x1A (26). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Rstk
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-sell"></a>
### `Sell`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Sell -> String
```

**Описание**

Sell — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x1C (28). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
UO.Sell(0x0F43, -1, 1)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-shirt"></a>
### `Shirt`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Shirt -> String
```

**Описание**

Shirt — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x05 (5). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Shirt
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-shoes"></a>
### `Shoes`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Shoes -> String
```

**Описание**

Shoes — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x03 (3). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Shoes
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-shopbuy"></a>
### `ShopBuy`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
ShopBuy -> String
```

**Описание**

ShopBuy — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x1B (27). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; ClassicUO World.Player / World.Items / World.Mobiles live state received from the server.


**Пример Yoko Script**

```vb
VAR value = ShopBuy
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-shopbuyrestock"></a>
### `ShopBuyRestock`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
ShopBuyRestock -> String
```

**Описание**

ShopBuyRestock — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x1A (26). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = ShopBuyRestock
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-shopsell"></a>
### `ShopSell`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
ShopSell -> String
```

**Описание**

ShopSell — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x1C (28). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = ShopSell
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-skirt"></a>
### `Skirt`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Skirt -> String
```

**Описание**

Skirt — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x17 (23). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Skirt
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-talisman"></a>
### `Talisman`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Talisman -> String
```

**Описание**

Talisman — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x09 (9). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Talisman
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-torso"></a>
### `Torso`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Torso -> String
```

**Описание**

Torso — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x0D (13). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Torso
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-tunic"></a>
### `Tunic`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Tunic -> String
```

**Описание**

Tunic — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x11 (17). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Tunic
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-twohanded"></a>
### `TwoHanded`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
TwoHanded -> String
```

**Описание**

TwoHanded — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x02 (2). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = TwoHanded
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-mount"></a>
### `UO.Mount`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Mount()
UO.Mount(mount: Variant)
```

**Описание**

Mount — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x19 (25). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `mount` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 mount: consumed by the Mount branch |

**Пример Yoko Script**

```vb
UO.Mount(1)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["Mount"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT -> position 1 mount: consumed by the Mount branch`

</details>

---

<a id="api-uo-sell"></a>
### `UO.Sell`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Sell(type: Variant)
UO.Sell(type: Variant, color: Variant)
UO.Sell(type: Variant, color: Variant, quantity: Variant)
```

**Описание**

Sell — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x1C (28). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `type` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 1 type: consumed by the Sell branch |
| `color` | `Variant` | нет | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT -&gt; position 2 color: consumed by the Sell branch |
| `quantity` | `Variant` | нет | — | non-negative integer; 0 has command-specific meaning documented in its description | ARGUMENT -&gt; position 3 quantity: consumed by the Sell branch |

**Пример Yoko Script**

```vb
UO.Sell(0x0F43, -1, 1)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["Sell"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 type: consumed by the Sell branch`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT -> position 2 color: consumed by the Sell branch`
- `ARGUMENT -> position 3 quantity: consumed by the Sell branch`

</details>

---

<a id="api-waist"></a>
### `Waist`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Waist -> String
```

**Описание**

Waist — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Value: 0x0C (12). Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass155_0.&lt;AddLayerValue&gt;b__0; DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Waist
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass155_0.<AddLayerValue>b__0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

