# Runtime API — Сообщения клиента

**Категория Runtime:** Повідомлення клієнта · **Элементов:** 29

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Перемещение предметов](Runtime-API-22-Item-Movement) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Постоянное состояние →](Runtime-API-24-Persistent-State)

## Команды раздела

- [`GetContextMenu`](#api-getcontextmenu) — `Function`
- [`GetFoundedText`](#api-getfoundedtext) — `Function`
- [`GetFoundedTextColor`](#api-getfoundedtextcolor) — `Function`
- [`GetFoundedTextID`](#api-getfoundedtextid) — `Function`
- [`GetFoundedTextIndex`](#api-getfoundedtextindex) — `Function`
- [`GetFoundedTextSerial`](#api-getfoundedtextserial) — `Function`
- [`GetFoundedTextTimer`](#api-getfoundedtexttimer) — `Function`
- [`messagebox`](#api-messagebox) — `Command`
- [`UO.BookClearText`](#api-uo-bookcleartext) — `Function`
- [`UO.BookGetPageText`](#api-uo-bookgetpagetext) — `Function`
- [`UO.BookSetPageText`](#api-uo-booksetpagetext) — `Function`
- [`UO.BookSetText`](#api-uo-booksettext) — `Function`
- [`UO.ClearContextMenu`](#api-uo-clearcontextmenu) — `Function`
- [`UO.ClientPrintEx`](#api-uo-clientprintex) — `Function`
- [`UO.GetContextMenu`](#api-uo-getcontextmenu) — `Function`
- [`UO.GetFoundedText`](#api-uo-getfoundedtext) — `Function`
- [`UO.GetFoundedTextColor`](#api-uo-getfoundedtextcolor) — `Function`
- [`UO.GetFoundedTextID`](#api-uo-getfoundedtextid) — `Function`
- [`UO.GetFoundedTextIndex`](#api-uo-getfoundedtextindex) — `Function`
- [`UO.GetFoundedTextSerial`](#api-uo-getfoundedtextserial) — `Function`
- [`UO.GetFoundedTextTimer`](#api-uo-getfoundedtexttimer) — `Function`
- [`UO.GumpAutoTextEntry`](#api-uo-gumpautotextentry) — `Function`
- [`UO.NumGumpTextEntry`](#api-uo-numgumptextentry) — `Function`
- [`UO.RequestContextMenu`](#api-uo-requestcontextmenu) — `Function`
- [`UO.SetContextMenuHook`](#api-uo-setcontextmenuhook) — `Function`
- [`UO.TextClear`](#api-uo-textclear) — `Command`
- [`UO.TextClose`](#api-uo-textclose) — `Command`
- [`UO.TextOpen`](#api-uo-textopen) — `Command`
- [`UO.WaitTextEntry`](#api-uo-waittextentry) — `Function`

<a id="api-getcontextmenu"></a>
### `GetContextMenu`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetContextMenu() -> Variant
```

**Описание**

GetContextMenu — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetContextMenu"]; BRIDGE CONTRACT -&gt; IApiBridge.GetContextMenu.


**Пример Yoko Script**

```vb
VAR value = UO.GetContextMenu()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetContextMenu"]`
- `BRIDGE CONTRACT -> IApiBridge.GetContextMenu`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetContextMenu()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContextMenu()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContextMenu()`
- `CALL -> InjectionApiUO.StringArray`
- `RESULT -> StringArray(bridge.GetContextMenu())`
- `BRANCH LOGIC -> return StringArray(bridge.GetContextMenu());`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-getfoundedtext"></a>
### `GetFoundedText`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetFoundedText() -> String
```

**Описание**

GetFoundedText — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetFoundedText(); DATA -&gt; ClassicUO message, journal and game-window text managers.


**Пример Yoko Script**

```vb
VAR text = UO.GetFoundedText()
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
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetFoundedText()`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-getfoundedtextcolor"></a>
### `GetFoundedTextColor`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetFoundedTextColor() -> String
```

**Описание**

GetFoundedTextColor — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetFoundedTextColor(); DATA -&gt; ClassicUO message, journal and game-window text managers.


**Пример Yoko Script**

```vb
VAR text = UO.GetFoundedTextColor()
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
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetFoundedTextColor()`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-getfoundedtextid"></a>
### `GetFoundedTextID`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetFoundedTextID() -> String
```

**Описание**

GetFoundedTextID — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetFoundedTextID(); DATA -&gt; ClassicUO message, journal and game-window text managers.


**Пример Yoko Script**

```vb
VAR text = UO.GetFoundedTextID()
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
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetFoundedTextID()`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-getfoundedtextindex"></a>
### `GetFoundedTextIndex`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetFoundedTextIndex() -> Integer
```

**Описание**

GetFoundedTextIndex — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetFoundedTextIndex(); DATA -&gt; ClassicUO message, journal and game-window text managers.


**Пример Yoko Script**

```vb
VAR value = UO.GetFoundedTextIndex()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetFoundedTextIndex()`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-getfoundedtextserial"></a>
### `GetFoundedTextSerial`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetFoundedTextSerial() -> String
```

**Описание**

GetFoundedTextSerial — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetFoundedTextSerial(); DATA -&gt; ClassicUO message, journal and game-window text managers.


**Пример Yoko Script**

```vb
VAR text = UO.GetFoundedTextSerial()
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
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetFoundedTextSerial()`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-getfoundedtexttimer"></a>
### `GetFoundedTextTimer`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetFoundedTextTimer() -> Integer
```

**Описание**

GetFoundedTextTimer — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetFoundedTextTimer(); DATA -&gt; ClassicUO message, journal and game-window text managers.


**Пример Yoko Script**

```vb
VAR value = UO.GetFoundedTextTimer()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetFoundedTextTimer()`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-messagebox"></a>
### `messagebox`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
messagebox(text: String)
```

**Описание**

messagebox — command, зареєстрований поточним runtime InjectionScript. Параметри: text: String. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi.Message; ARGUMENT CONTRACT -&gt; position 1 text; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApi.Message.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `text` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 text; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
messagebox('Completed')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.Message`
- `ARGUMENT CONTRACT -> position 1 text; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.Message`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-bookcleartext"></a>
### `UO.BookClearText`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.BookClearText() -> Variant
```

**Описание**

UO.BookClearText — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["BookClearText"]; STATE -&gt; InjectionApiState.BookPages.


**Пример Yoko Script**

```vb
VAR value = UO.BookClearText()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["BookClearText"]`
- `STATE -> InjectionApiState.BookPages`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> state.BookPages.Clear(); return InjectionValue.Unit;`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-bookgetpagetext"></a>
### `UO.BookGetPageText`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.BookGetPageText(Page: Variant) -> Variant
```

**Описание**

UO.BookGetPageText — function, зареєстрований поточним runtime InjectionScript. Параметри: Page: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["BookGetPageText"]; ARGUMENT -&gt; position 1 Page; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Page` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 Page; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.BookGetPageText(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["BookGetPageText"]`
- `ARGUMENT -> position 1 Page; read by Arg`
- `STATE -> InjectionApiState.BookPages`
- `RESULT -> new InjectionValue(page < state.BookPages.Count ? state.BookPages[page] : string.Empty)`
- `BRANCH LOGIC -> { int page = Math.Max(0, Arg(0) - 1); return new InjectionValue(page < state.BookPages.Count ? state.BookPages[page] : string.Empty); }`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-booksetpagetext"></a>
### `UO.BookSetPageText`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.BookSetPageText(Page: Variant, Text: Variant) -> Variant
```

**Описание**

UO.BookSetPageText — function, зареєстрований поточним runtime InjectionScript. Параметри: Page: Variant, Text: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["BookSetPageText"]; ARGUMENT -&gt; position 1 Page; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Page` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 Page; read by Arg |
| `Text` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 Text; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.BookSetPageText(1, 'Completed')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["BookSetPageText"]`
- `ARGUMENT -> position 1 Page; read by Arg`
- `ARGUMENT -> position 2 Text; read by Text`
- `STATE -> InjectionApiState.BookPages`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> { int page = Math.Max(0, Arg(0) - 1); while (state.BookPages.Count <= page) state.BookPages.Add(string.Empty); state.BookPages[page] = Text(1); return InjectionValue.Unit; }`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-booksettext"></a>
### `UO.BookSetText`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.BookSetText(Text: Variant) -> Variant
```

**Описание**

UO.BookSetText — function, зареєстрований поточним runtime InjectionScript. Параметри: Text: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["BookSetText"]; ARGUMENT -&gt; position 1 Text; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Text` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 Text; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.BookSetText('Completed')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["BookSetText"]`
- `ARGUMENT -> position 1 Text; read by Text`
- `STATE -> InjectionApiState.BookPages`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> state.BookPages.Clear(); state.BookPages.AddRange((Text(0) ?? string.Empty).Split(new[] { '\f' }, StringSplitOptions.None)); return InjectionValue.Unit;`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-clearcontextmenu"></a>
### `UO.ClearContextMenu`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ClearContextMenu() -> Variant
```

**Описание**

UO.ClearContextMenu — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ClearContextMenu"]; BRIDGE CONTRACT -&gt; IApiBridge.ClearContextMenu.


**Пример Yoko Script**

```vb
VAR value = UO.ClearContextMenu()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ClearContextMenu"]`
- `BRIDGE CONTRACT -> IApiBridge.ClearContextMenu`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ClearContextMenu()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearContextMenu()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearContextMenu()`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.ClearContextMenu(); return InjectionValue.Unit;`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-clientprintex"></a>
### `UO.ClientPrintEx`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ClientPrintEx(SenderID: Variant, Color: Variant, Font: Variant, Text: Variant) -> Variant
```

**Описание**

UO.ClientPrintEx — function, зареєстрований поточним runtime InjectionScript. Параметри: SenderID: Variant, Color: Variant, Font: Variant, Text: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ClientPrintEx"]; ARGUMENT -&gt; position 1 SenderID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `SenderID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 SenderID; read by Arg |
| `Color` | `Variant` | да | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT -&gt; position 2 Color; read by Arg |
| `Font` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | IGNORED ARGUMENT -&gt; position 3 Font; accepted by this overload but not consumed by its current runtime branch |
| `Text` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 4 Text; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.ClientPrintEx(self, -1, 1, 'Completed')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ClientPrintEx"]`
- `ARGUMENT -> position 1 SenderID; read by Arg`
- `ARGUMENT -> position 2 Color; read by Arg`
- `ARGUMENT -> position 4 Text; read by Text`
- `IGNORED ARGUMENT -> position 3 Font; accepted by this overload but not consumed by its current runtime branch`
- `BRIDGE CONTRACT -> IApiBridge.CharPrint`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.CharPrint(id: Int32, color: Int32, msg: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrint(id: Int32, color: Int32, msg: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrint(id: Int32, color: Int32, msg: String)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.CharPrint(Arg(0), Arg(1), Text(3)); return InjectionValue.Unit;`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-getcontextmenu"></a>
### `UO.GetContextMenu`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetContextMenu() -> Variant
```

**Описание**

GetContextMenu — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetContextMenu"]; BRIDGE CONTRACT -&gt; IApiBridge.GetContextMenu.


**Пример Yoko Script**

```vb
VAR value = UO.GetContextMenu()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetContextMenu"]`
- `BRIDGE CONTRACT -> IApiBridge.GetContextMenu`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetContextMenu()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContextMenu()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContextMenu()`
- `CALL -> InjectionApiUO.StringArray`
- `RESULT -> StringArray(bridge.GetContextMenu())`
- `BRANCH LOGIC -> return StringArray(bridge.GetContextMenu());`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-getfoundedtext"></a>
### `UO.GetFoundedText`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetFoundedText() -> String
```

**Описание**

GetFoundedText — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetFoundedText(); DATA -&gt; ClassicUO message, journal and game-window text managers.


**Пример Yoko Script**

```vb
VAR text = UO.GetFoundedText()
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetFoundedText`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetFoundedText()`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-getfoundedtextcolor"></a>
### `UO.GetFoundedTextColor`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetFoundedTextColor() -> String
```

**Описание**

GetFoundedTextColor — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetFoundedTextColor(); DATA -&gt; ClassicUO message, journal and game-window text managers.


**Пример Yoko Script**

```vb
VAR text = UO.GetFoundedTextColor()
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetFoundedTextColor`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetFoundedTextColor()`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-getfoundedtextid"></a>
### `UO.GetFoundedTextID`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetFoundedTextID() -> String
```

**Описание**

GetFoundedTextID — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetFoundedTextID(); DATA -&gt; ClassicUO message, journal and game-window text managers.


**Пример Yoko Script**

```vb
VAR text = UO.GetFoundedTextID()
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetFoundedTextID`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetFoundedTextID()`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-getfoundedtextindex"></a>
### `UO.GetFoundedTextIndex`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetFoundedTextIndex() -> Integer
```

**Описание**

GetFoundedTextIndex — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetFoundedTextIndex(); DATA -&gt; ClassicUO message, journal and game-window text managers.


**Пример Yoko Script**

```vb
VAR value = UO.GetFoundedTextIndex()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetFoundedTextIndex`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetFoundedTextIndex()`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-getfoundedtextserial"></a>
### `UO.GetFoundedTextSerial`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetFoundedTextSerial() -> String
```

**Описание**

GetFoundedTextSerial — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetFoundedTextSerial(); DATA -&gt; ClassicUO message, journal and game-window text managers.


**Пример Yoko Script**

```vb
VAR text = UO.GetFoundedTextSerial()
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetFoundedTextSerial`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetFoundedTextSerial()`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-getfoundedtexttimer"></a>
### `UO.GetFoundedTextTimer`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetFoundedTextTimer() -> Integer
```

**Описание**

GetFoundedTextTimer — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetFoundedTextTimer(); DATA -&gt; ClassicUO message, journal and game-window text managers.


**Пример Yoko Script**

```vb
VAR value = UO.GetFoundedTextTimer()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetFoundedTextTimer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetFoundedTextTimer()`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-gumpautotextentry"></a>
### `UO.GumpAutoTextEntry`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GumpAutoTextEntry(TextEntryID: Variant, Value: Variant) -> Variant
```

**Описание**

UO.GumpAutoTextEntry — function, зареєстрований поточним runtime InjectionScript. Параметри: TextEntryID: Variant, Value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GumpAutoTextEntry"]; ARGUMENT -&gt; position 1 TextEntryID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `TextEntryID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 TextEntryID; read by Arg |
| `Value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 Value; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.GumpAutoTextEntry(self, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GumpAutoTextEntry"]`
- `ARGUMENT -> position 1 TextEntryID; read by Arg`
- `ARGUMENT -> position 2 Value; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.SetGumpValue`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SetGumpValue(gumpId: Int32, identifier: String, key: Int32, state: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue(gumpId: Int32, identifier: String, key: Int32, state: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue(gumpId: Int32, identifier: String, key: Int32, state: String)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.SetGumpValue(-1, "textentry", Arg(0), Text(1)); return InjectionValue.Unit;`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-numgumptextentry"></a>
### `UO.NumGumpTextEntry`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.NumGumpTextEntry(GumpIndex: Variant, TextEntryID: Variant, Value: Variant) -> Variant
```

**Описание**

UO.NumGumpTextEntry — function, зареєстрований поточним runtime InjectionScript. Параметри: GumpIndex: Variant, TextEntryID: Variant, Value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["NumGumpTextEntry"]; ARGUMENT -&gt; position 1 GumpIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `GumpIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 GumpIndex; read by Arg |
| `TextEntryID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 2 TextEntryID; read by Arg |
| `Value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 3 Value; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.NumGumpTextEntry(1, self, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["NumGumpTextEntry"]`
- `ARGUMENT -> position 1 GumpIndex; read by Arg`
- `ARGUMENT -> position 2 TextEntryID; read by Arg`
- `ARGUMENT -> position 3 Value; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.SelectGump`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SelectGump(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.SetGumpValue`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SetGumpValue(gumpId: Int32, identifier: String, key: Int32, state: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue(gumpId: Int32, identifier: String, key: Int32, state: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue(gumpId: Int32, identifier: String, key: Int32, state: String)`
- `RESULT -> InjectionValue.True`
- `BRANCH LOGIC -> bridge.SelectGump(Arg(0)); bridge.SetGumpValue(Arg(0), "textentry", Arg(1), Text(2)); return InjectionValue.True;`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-requestcontextmenu"></a>
### `UO.RequestContextMenu`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.RequestContextMenu(ObjID: Variant) -> Variant
```

**Описание**

UO.RequestContextMenu — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["RequestContextMenu"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.RequestContextMenu(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["RequestContextMenu"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.RequestContextMenu`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.RequestContextMenu(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestContextMenu(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestContextMenu(id: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.RequestContextMenu(Arg(0)); return InjectionValue.Unit;`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-setcontextmenuhook"></a>
### `UO.SetContextMenuHook`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetContextMenuHook(MenuID: Variant, EntryNumber: Variant) -> Variant
```

**Описание**

UO.SetContextMenuHook — function, зареєстрований поточним runtime InjectionScript. Параметри: MenuID: Variant, EntryNumber: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["SetContextMenuHook"]; ARGUMENT -&gt; position 1 MenuID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `MenuID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 MenuID; read by Arg |
| `EntryNumber` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 EntryNumber; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.SetContextMenuHook(self, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["SetContextMenuHook"]`
- `ARGUMENT -> position 1 MenuID; read by Arg`
- `ARGUMENT -> position 2 EntryNumber; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.SetContextMenuHook`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SetContextMenuHook(id: Int32, entry: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetContextMenuHook(id: Int32, entry: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetContextMenuHook(id: Int32, entry: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.SetContextMenuHook(Arg(0), Arg(1)); return InjectionValue.Unit;`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-textclear"></a>
### `UO.TextClear`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.TextClear()
```

**Описание**

UO.TextClear — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.TextClear; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.TextClear(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.TextClear().


**Пример Yoko Script**

```vb
UO.TextClear()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.TextClear`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.TextClear()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.TextClear()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear()`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-textclose"></a>
### `UO.TextClose`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.TextClose()
```

**Описание**

UO.TextClose — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.TextClose; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.TextClose(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.TextClose().


**Пример Yoko Script**

```vb
UO.TextClose()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.TextClose`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.TextClose()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.TextClose()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClose()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClose()`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-textopen"></a>
### `UO.TextOpen`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.TextOpen()
```

**Описание**

UO.TextOpen — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.TextOpen; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.TextOpen(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.TextOpen().


**Пример Yoko Script**

```vb
UO.TextOpen()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.TextOpen`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.TextOpen()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.TextOpen()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen()`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-waittextentry"></a>
### `UO.WaitTextEntry`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.WaitTextEntry(Value: Variant) -> Variant
```

**Описание**

UO.WaitTextEntry — function, зареєстрований поточним runtime InjectionScript. Параметри: Value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["WaitTextEntry"]; ARGUMENT -&gt; position 1 Value; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 Value; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.WaitTextEntry(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["WaitTextEntry"]`
- `ARGUMENT -> position 1 Value; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.SetGumpValue`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SetGumpValue(gumpId: Int32, identifier: String, key: Int32, state: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue(gumpId: Int32, identifier: String, key: Int32, state: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue(gumpId: Int32, identifier: String, key: Int32, state: String)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.SetGumpValue(-1, "textentry", -1, Text(0)); return InjectionValue.Unit;`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

