# Runtime API — Чтение журнала

**Категория Runtime:** Читання журналу · **Элементов:** 42

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Время и ожидание](Runtime-API-39-Time-and-Waiting) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Слои и экипировка →](Runtime-API-41-Layers-and-Equipment)

## Команды раздела

- [`GetGumpTextLines`](#api-getgumptextlines) — `Function`
- [`message`](#api-message) — `Command`
- [`UO.AddToJournal`](#api-uo-addtojournal) — `Function`
- [`UO.AddToSystemJournal`](#api-uo-addtosystemjournal) — `Function`
- [`UO.AddToSystemJournalEx`](#api-uo-addtosystemjournalex) — `Function`
- [`UO.ChangeJournalLength`](#api-uo-changejournallength) — `Command`
- [`UO.ClearJournal`](#api-uo-clearjournal) — `Function`
- [`UO.ClearSystemJournal`](#api-uo-clearsystemjournal) — `Function`
- [`UO.ClientPrint`](#api-uo-clientprint) — `Function`
- [`UO.ColorPrint`](#api-uo-colorprint) — `Command`
- [`UO.ConsolePrint`](#api-uo-consoleprint) — `Command`
- [`UO.DeleteJournal`](#api-uo-deletejournal) — `Command`
- [`UO.GetGumpTextLines`](#api-uo-getgumptextlines) — `Function`
- [`UO.GlobalChatActiveChannel`](#api-uo-globalchatactivechannel) — `Function`
- [`UO.GlobalChatChannelsList`](#api-uo-globalchatchannelslist) — `Function`
- [`UO.GlobalChatJoinChannel`](#api-uo-globalchatjoinchannel) — `Function`
- [`UO.GlobalChatLeaveChannel`](#api-uo-globalchatleavechannel) — `Function`
- [`UO.GlobalChatSendMsg`](#api-uo-globalchatsendmsg) — `Function`
- [`UO.HighJournal`](#api-uo-highjournal) — `Function`
- [`UO.InJournal`](#api-uo-injournal) — `Function`
- [`UO.InJournalBetweenTimes`](#api-uo-injournalbetweentimes) — `Function`
- [`UO.Journal`](#api-uo-journal) — `Function`
- [`UO.JournalColor`](#api-uo-journalcolor) — `Function`
- [`UO.JournalSerial`](#api-uo-journalserial) — `Function`
- [`UO.JournalTimer`](#api-uo-journaltimer) — `Function`
- [`UO.LastJournalMessage`](#api-uo-lastjournalmessage) — `Function`
- [`UO.LastMessage`](#api-uo-lastmessage) — `Function`
- [`UO.LineTextColor`](#api-uo-linetextcolor) — `Function`
- [`UO.LineTextFont`](#api-uo-linetextfont) — `Function`
- [`UO.LowJournal`](#api-uo-lowjournal) — `Function`
- [`UO.PartyPrivateMessageTo`](#api-uo-partyprivatemessageto) — `Function`
- [`UO.Print`](#api-uo-print) — `Command`
- [`UO.SayU`](#api-uo-sayu) — `Command`
- [`UO.ServerPrint`](#api-uo-serverprint) — `Command`
- [`UO.SetJournalLine`](#api-uo-setjournalline) — `Function`
- [`UO.ShowJournal`](#api-uo-showjournal) — `Command`
- [`UO.TextPrint`](#api-uo-textprint) — `Command`
- [`UO.UOAMessage`](#api-uo-uoamessage) — `Command`
- [`UO.UOSayColor`](#api-uo-uosaycolor) — `Function`
- [`UO.WaitingForJournalText`](#api-uo-waitingforjournaltext) — `Command`
- [`UO.WaitJournalLine`](#api-uo-waitjournalline) — `Function`
- [`UO.WaitJournalLineSystem`](#api-uo-waitjournallinesystem) — `Function`

<a id="api-getgumptextlines"></a>
### `GetGumpTextLines`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetGumpTextLines(GumpIndex: Variant) -> Variant
```

**Описание**

GetGumpTextLines — function, зареєстрований поточним runtime InjectionScript. Параметри: GumpIndex: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetGumpTextLines"]; ARGUMENT -&gt; position 1 GumpIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `GumpIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 GumpIndex; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetGumpTextLines(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetGumpTextLines"]`
- `ARGUMENT -> position 1 GumpIndex; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetGumpTextLines`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetGumpTextLines(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpTextLines(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpTextLines(index: Int32)`
- `CALL -> InjectionApiUO.StringArray`
- `RESULT -> StringArray(bridge.GetGumpTextLines(Arg(0)))`
- `BRANCH LOGIC -> return StringArray(bridge.GetGumpTextLines(Arg(0)));`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-message"></a>
### `message`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
message(text: String)
```

**Описание**

message — command, зареєстрований поточним runtime InjectionScript. Параметри: text: String. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi.Message; ARGUMENT CONTRACT -&gt; position 1 text; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApi.Message(text: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `text` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 text; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
message('Completed')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.Message`
- `ARGUMENT CONTRACT -> position 1 text; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.Message(text: String)`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-addtojournal"></a>
### `UO.AddToJournal`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.AddToJournal(Text: Variant) -> Variant
```

**Описание**

UO.AddToJournal — function, зареєстрований поточним runtime InjectionScript. Параметри: Text: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["AddToJournal"]; ARGUMENT -&gt; position 1 Text; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Text` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 Text; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.AddToJournal('Completed')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["AddToJournal"]`
- `ARGUMENT -> position 1 Text; read by Text`
- `CALL -> InjectionApiUO.SystemMessage`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> SystemMessage(Text(0)); return InjectionValue.Unit;`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-addtosystemjournal"></a>
### `UO.AddToSystemJournal`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.AddToSystemJournal(Text: Variant) -> Variant
```

**Описание**

UO.AddToSystemJournal — function, зареєстрований поточним runtime InjectionScript. Параметри: Text: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["AddToSystemJournal"]; ARGUMENT -&gt; position 1 Text; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Text` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 Text; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.AddToSystemJournal('Completed')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["AddToSystemJournal"]`
- `ARGUMENT -> position 1 Text; read by Text`
- `CALL -> InjectionApiUO.SystemMessage`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> SystemMessage(Text(0)); return InjectionValue.Unit;`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-addtosystemjournalex"></a>
### `UO.AddToSystemJournalEx`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.AddToSystemJournalEx(Text: Variant, TextColor: Variant, BGColor: Variant, FontSize: Variant, FontName: Variant) -> Variant
```

**Описание**

UO.AddToSystemJournalEx — function, зареєстрований поточним runtime InjectionScript. Параметри: Text: Variant, TextColor: Variant, BGColor: Variant, FontSize: Variant, FontName: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["AddToSystemJournalEx"]; ARGUMENT -&gt; position 1 Text; read by arguments[].

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Text` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 Text; read by arguments[] |
| `TextColor` | `Variant` | да | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT -&gt; position 2 TextColor; read by arguments[] |
| `BGColor` | `Variant` | да | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | IGNORED ARGUMENT -&gt; position 3 BGColor; accepted by this overload but not consumed by its current runtime branch |
| `FontSize` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | IGNORED ARGUMENT -&gt; position 4 FontSize; accepted by this overload but not consumed by its current runtime branch |
| `FontName` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | IGNORED ARGUMENT -&gt; position 5 FontName; accepted by this overload but not consumed by its current runtime branch |

**Пример Yoko Script**

```vb
VAR value = UO.AddToSystemJournalEx('Completed', -1, -1, 1, 'savedObject')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["AddToSystemJournalEx"]`
- `ARGUMENT -> position 1 Text; read by arguments[]`
- `ARGUMENT -> position 2 TextColor; read by arguments[]`
- `IGNORED ARGUMENT -> position 3 BGColor; accepted by this overload but not consumed by its current runtime branch`
- `IGNORED ARGUMENT -> position 4 FontSize; accepted by this overload but not consumed by its current runtime branch`
- `IGNORED ARGUMENT -> position 5 FontName; accepted by this overload but not consumed by its current runtime branch`
- `CALL -> InjectionApiUO.ColorPrint`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> ColorPrint(arguments.Length > 1 ? arguments[1] : new InjectionValue(0x03B2), arguments[0]); return InjectionValue.Unit;`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-changejournallength"></a>
### `UO.ChangeJournalLength`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ChangeJournalLength(newLength: Variant)
```

**Описание**

UO.ChangeJournalLength — command, зареєстрований поточним runtime InjectionScript. Параметри: newLength: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["ChangeJournalLength"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `newLength` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 newLength: consumed by the ChangeJournalLength branch |

**Пример Yoko Script**

```vb
UO.ChangeJournalLength(1)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["ChangeJournalLength"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 newLength: consumed by the ChangeJournalLength branch`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-clearjournal"></a>
### `UO.ClearJournal`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ClearJournal() -> Variant
```

**Описание**

UO.ClearJournal — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ClearJournal"]; CALL -&gt; InjectionApiUO.DeleteJournal.


**Пример Yoko Script**

```vb
VAR value = UO.ClearJournal()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ClearJournal"]`
- `CALL -> InjectionApiUO.DeleteJournal`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> DeleteJournal(); return InjectionValue.Unit;`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-clearsystemjournal"></a>
### `UO.ClearSystemJournal`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ClearSystemJournal() -> Variant
```

**Описание**

UO.ClearSystemJournal — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ClearSystemJournal"]; BRIDGE CONTRACT -&gt; IApiBridge.DeleteSystemJournal.


**Пример Yoko Script**

```vb
VAR value = UO.ClearSystemJournal()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ClearSystemJournal"]`
- `BRIDGE CONTRACT -> IApiBridge.DeleteSystemJournal`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.DeleteSystemJournal()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DeleteSystemJournal()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DeleteSystemJournal()`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.DeleteSystemJournal(); foundedTextIndex = -1; return InjectionValue.Unit;`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-clientprint"></a>
### `UO.ClientPrint`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ClientPrint(Text: Variant) -> Variant
```

**Описание**

UO.ClientPrint — function, зареєстрований поточним runtime InjectionScript. Параметри: Text: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ClientPrint"]; ARGUMENT -&gt; position 1 Text; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Text` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 Text; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.ClientPrint('Completed')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ClientPrint"]`
- `ARGUMENT -> position 1 Text; read by Text`
- `CALL -> InjectionApiUO.SystemMessage`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> SystemMessage(Text(0)); return InjectionValue.Unit;`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-colorprint"></a>
### `UO.ColorPrint`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ColorPrint(color: Variant, msg: Variant)
```

**Описание**

UO.ColorPrint — command, зареєстрований поточним runtime InjectionScript. Параметри: color: Variant, msg: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.ColorPrint; ARGUMENT CONTRACT -&gt; position 1 color; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 msg; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `color` | `Variant` | да | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT CONTRACT -&gt; position 1 color; consumed by the registered native delegate in its declared positional order as Variant |
| `msg` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 2 msg; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
UO.ColorPrint(-1, 'Completed')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.ColorPrint`
- `ARGUMENT CONTRACT -> position 1 color; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 msg; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.ColorPrint(color: InjectionValue, msg: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Print(color: Int32, msg: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print(color: Int32, msg: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print(color: Int32, msg: String)`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-consoleprint"></a>
### `UO.ConsolePrint`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ConsolePrint(msg: Variant)
```

**Описание**

UO.ConsolePrint — command, зареєстрований поточним runtime InjectionScript. Параметри: msg: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.ConsolePrint; ARGUMENT CONTRACT -&gt; position 1 msg; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.ConsolePrint(msg: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `msg` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 msg; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
UO.ConsolePrint('Completed')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.ConsolePrint`
- `ARGUMENT CONTRACT -> position 1 msg; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.ConsolePrint(msg: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Print(msg: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print(msg: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print(msg: String)`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-deletejournal"></a>
### `UO.DeleteJournal`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.DeleteJournal()
UO.DeleteJournal(text: Variant)
```

**Описание**

UO.DeleteJournal — command, зареєстрований поточним runtime InjectionScript. Параметри: text: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.DeleteJournal; ARGUMENT CONTRACT -&gt; position 1 text; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.DeleteJournal(text: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `text` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 text; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
UO.DeleteJournal('Completed')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.DeleteJournal`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.DeleteJournal()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.DeleteJournal()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DeleteJournal()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DeleteJournal()`
- `DATA -> ClassicUO message, journal and game-window text managers`
- `ARGUMENT CONTRACT -> position 1 text; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.DeleteJournal(text: InjectionValue)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.DeleteJournal(text: String)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.DeleteJournal(text: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DeleteJournal(text: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DeleteJournal(text: String)`

</details>

---

<a id="api-uo-getgumptextlines"></a>
### `UO.GetGumpTextLines`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetGumpTextLines(GumpIndex: Variant) -> Variant
```

**Описание**

GetGumpTextLines — function, зареєстрований поточним runtime InjectionScript. Параметри: GumpIndex: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetGumpTextLines"]; ARGUMENT -&gt; position 1 GumpIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `GumpIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 GumpIndex; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetGumpTextLines(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetGumpTextLines"]`
- `ARGUMENT -> position 1 GumpIndex; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetGumpTextLines`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetGumpTextLines(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpTextLines(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpTextLines(index: Int32)`
- `CALL -> InjectionApiUO.StringArray`
- `RESULT -> StringArray(bridge.GetGumpTextLines(Arg(0)))`
- `BRANCH LOGIC -> return StringArray(bridge.GetGumpTextLines(Arg(0)));`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-globalchatactivechannel"></a>
### `UO.GlobalChatActiveChannel`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GlobalChatActiveChannel() -> Variant
```

**Описание**

UO.GlobalChatActiveChannel — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GlobalChatActiveChannel"]; BRIDGE CONTRACT -&gt; IApiBridge.GlobalChatActiveChannel.


**Пример Yoko Script**

```vb
VAR value = UO.GlobalChatActiveChannel()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GlobalChatActiveChannel"]`
- `BRIDGE CONTRACT -> IApiBridge.GlobalChatActiveChannel`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GlobalChatActiveChannel()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatActiveChannel()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatActiveChannel()`
- `RESULT -> new InjectionValue(bridge.GlobalChatActiveChannel())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GlobalChatActiveChannel());`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-globalchatchannelslist"></a>
### `UO.GlobalChatChannelsList`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GlobalChatChannelsList() -> Variant
```

**Описание**

UO.GlobalChatChannelsList — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GlobalChatChannelsList"]; BRIDGE CONTRACT -&gt; IApiBridge.GlobalChatChannels.


**Пример Yoko Script**

```vb
VAR value = UO.GlobalChatChannelsList()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GlobalChatChannelsList"]`
- `BRIDGE CONTRACT -> IApiBridge.GlobalChatChannels`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GlobalChatChannels()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatChannels()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatChannels()`
- `CALL -> InjectionApiUO.StringArray`
- `RESULT -> StringArray(bridge.GlobalChatChannels())`
- `BRANCH LOGIC -> return StringArray(bridge.GlobalChatChannels());`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-globalchatjoinchannel"></a>
### `UO.GlobalChatJoinChannel`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GlobalChatJoinChannel(ChName: Variant) -> Variant
```

**Описание**

UO.GlobalChatJoinChannel — function, зареєстрований поточним runtime InjectionScript. Параметри: ChName: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GlobalChatJoinChannel"]; ARGUMENT -&gt; position 1 ChName; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ChName` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 ChName; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.GlobalChatJoinChannel('savedObject')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GlobalChatJoinChannel"]`
- `ARGUMENT -> position 1 ChName; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.GlobalChatJoin`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GlobalChatJoin(channel: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatJoin(channel: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatJoin(channel: String)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.GlobalChatJoin(Text(0)); return InjectionValue.Unit;`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-globalchatleavechannel"></a>
### `UO.GlobalChatLeaveChannel`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GlobalChatLeaveChannel() -> Variant
```

**Описание**

UO.GlobalChatLeaveChannel — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GlobalChatLeaveChannel"]; BRIDGE CONTRACT -&gt; IApiBridge.GlobalChatLeave.


**Пример Yoko Script**

```vb
VAR value = UO.GlobalChatLeaveChannel()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GlobalChatLeaveChannel"]`
- `BRIDGE CONTRACT -> IApiBridge.GlobalChatLeave`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GlobalChatLeave()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatLeave()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatLeave()`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.GlobalChatLeave(); return InjectionValue.Unit;`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-globalchatsendmsg"></a>
### `UO.GlobalChatSendMsg`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GlobalChatSendMsg(MsgText: Variant) -> Variant
```

**Описание**

UO.GlobalChatSendMsg — function, зареєстрований поточним runtime InjectionScript. Параметри: MsgText: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GlobalChatSendMsg"]; ARGUMENT -&gt; position 1 MsgText; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `MsgText` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 MsgText; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.GlobalChatSendMsg('Completed')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GlobalChatSendMsg"]`
- `ARGUMENT -> position 1 MsgText; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.GlobalChatSend`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GlobalChatSend(message: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatSend(message: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatSend(message: String)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.GlobalChatSend(Text(0)); return InjectionValue.Unit;`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-highjournal"></a>
### `UO.HighJournal`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.HighJournal() -> Variant
```

**Описание**

UO.HighJournal — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["HighJournal"]; BRIDGE CONTRACT -&gt; IApiBridge.JournalEntryCount.


**Пример Yoko Script**

```vb
VAR value = UO.HighJournal()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["HighJournal"]`
- `BRIDGE CONTRACT -> IApiBridge.JournalEntryCount`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.JournalEntryCount()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalEntryCount()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalEntryCount()`
- `RESULT -> new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : bridge.JournalEntryCount() - 1)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : bridge.JournalEntryCount() - 1);`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-injournal"></a>
### `UO.InJournal`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.InJournal(pattern: String) -> Integer
UO.InJournal(Str: Variant) -> Variant
```

**Описание**

UO.InJournal — function, зареєстрований поточним runtime InjectionScript. Параметри: Str: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["InJournal"]; ARGUMENT -&gt; position 1 Str; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `pattern` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 pattern; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.InJournal('value')
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.InJournal`
- `ARGUMENT CONTRACT -> position 1 pattern; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.InJournal(pattern: String)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.InJournal(pattern: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InJournal(pattern: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InJournal(pattern: String)`
- `DATA -> ClassicUO message, journal and game-window text managers`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["InJournal"]`
- `ARGUMENT -> position 1 Str; read by Text`
- `CALL -> InjectionApiUO.InJournal`
- `RESULT -> new InjectionValue(InJournal(Text(0)))`
- `BRANCH LOGIC -> return new InjectionValue(InJournal(Text(0)));`

</details>

---

<a id="api-uo-injournalbetweentimes"></a>
### `UO.InJournalBetweenTimes`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.InJournalBetweenTimes(pattern: String, startTime: Integer, endTime: Integer) -> Integer
UO.InJournalBetweenTimes(pattern: String, startTime: Integer, endTime: Integer, limit: Integer) -> Integer
UO.InJournalBetweenTimes(Str: Variant, TimeBegin: Variant, TimeEnd: Variant) -> Variant
```

**Описание**

UO.InJournalBetweenTimes — function, зареєстрований поточним runtime InjectionScript. Параметри: pattern: String, startTime: Integer, endTime: Integer, limit: Integer. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes; ARGUMENT CONTRACT -&gt; position 1 pattern; consumed by the registered native delegate in its declared positional order as String; ARGUMENT CONTRACT -&gt; position 2 startTime; consumed by the registered native delegate in its declared positional order as Integer.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `pattern` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 pattern; consumed by the registered native delegate in its declared positional order as String |
| `startTime` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 2 startTime; consumed by the registered native delegate in its declared positional order as Integer |
| `endTime` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 3 endTime; consumed by the registered native delegate in its declared positional order as Integer |
| `limit` | `Integer` | нет | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT -&gt; position 4 arg4; read by Arg |

**Пример Yoko Script**

```vb
VAR text = UO.InJournalBetweenTimes('value', 1, 1, 1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`
- `ARGUMENT CONTRACT -> position 1 pattern; consumed by the registered native delegate in its declared positional order as String`
- `ARGUMENT CONTRACT -> position 2 startTime; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 3 endTime; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes(pattern: String, startTime: Int32, endTime: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.InJournalBetweenTimes(pattern: String, startTime: Int32, endTime: Int32, limit: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InJournalBetweenTimes(pattern: String, startTime: Int32, endTime: Int32, limit: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InJournalBetweenTimes(pattern: String, startTime: Int32, endTime: Int32, limit: Int32)`
- `DATA -> ClassicUO message, journal and game-window text managers`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["InJournalBetweenTimes"]`
- `ARGUMENT -> position 1 Str; read by Text`
- `ARGUMENT -> position 2 TimeBegin; read by Arg`
- `ARGUMENT -> position 3 TimeEnd; read by Arg`
- `ARGUMENT -> position 4 arg4; read by Arg`
- `CALL -> InjectionApiUO.InJournalBetweenTimes`
- `RESULT -> new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), arguments.Length > 3 ? Arg(3) : -1))`
- `BRANCH LOGIC -> return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), arguments.Length > 3 ? Arg(3) : -1));`
- `ARGUMENT CONTRACT -> position 4 limit; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes(pattern: String, startTime: Int32, endTime: Int32, limit: Int32)`

</details>

---

<a id="api-uo-journal"></a>
### `UO.Journal`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: String | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Journal(index: Integer) -> String
UO.Journal(StringIndex: Variant) -> Variant
```

**Описание**

UO.Journal — function, зареєстрований поточним runtime InjectionScript. Параметри: StringIndex: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["Journal"]; ARGUMENT -&gt; position 1 StringIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `StringIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 index; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = UO.Journal(1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetJournalText`
- `ARGUMENT CONTRACT -> position 1 index; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetJournalText`
- `DATA -> ClassicUO message, journal and game-window text managers`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Journal"]`
- `ARGUMENT -> position 1 StringIndex; read by Arg`
- `CALL -> InjectionApiUO.GetJournalText`
- `RESULT -> new InjectionValue(GetJournalText(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(GetJournalText(Arg(0)));`

</details>

---

<a id="api-uo-journalcolor"></a>
### `UO.JournalColor`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.JournalColor(index: Integer) -> String
```

**Описание**

UO.JournalColor — function, зареєстрований поточним runtime InjectionScript. Параметри: index: Integer. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.JournalColor; ARGUMENT CONTRACT -&gt; position 1 index; consumed by the registered native delegate in its declared positional order as Integer; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.JournalColor(index: Int32).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `index` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 1 index; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = UO.JournalColor(1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.JournalColor`
- `ARGUMENT CONTRACT -> position 1 index; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.JournalColor(index: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.JournalColor(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalColor(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalColor(index: Int32)`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-journalserial"></a>
### `UO.JournalSerial`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.JournalSerial(index: Integer) -> String
```

**Описание**

UO.JournalSerial — function, зареєстрований поточним runtime InjectionScript. Параметри: index: Integer. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.JournalSerial; ARGUMENT CONTRACT -&gt; position 1 index; consumed by the registered native delegate in its declared positional order as Integer; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.JournalSerial(index: Int32).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `index` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 1 index; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = UO.JournalSerial(1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.JournalSerial`
- `ARGUMENT CONTRACT -> position 1 index; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.JournalSerial(index: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.JournalSerial(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalSerial(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalSerial(index: Int32)`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-journaltimer"></a>
### `UO.JournalTimer`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.JournalTimer(index: Integer) -> Integer
```

**Описание**

UO.JournalTimer — function, зареєстрований поточним runtime InjectionScript. Параметри: index: Integer. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.JournalTimer; ARGUMENT CONTRACT -&gt; position 1 index; consumed by the registered native delegate in its declared positional order as Integer; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.JournalTimer(index: Int32).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `index` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 1 index; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR value = UO.JournalTimer(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.JournalTimer`
- `ARGUMENT CONTRACT -> position 1 index; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.JournalTimer(index: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.JournalTimer(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalTimer(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalTimer(index: Int32)`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-lastjournalmessage"></a>
### `UO.LastJournalMessage`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.LastJournalMessage() -> Variant
```

**Описание**

UO.LastJournalMessage — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["LastJournalMessage"]; CALL -&gt; InjectionApiUO.GetJournalText.


**Пример Yoko Script**

```vb
VAR value = UO.LastJournalMessage()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["LastJournalMessage"]`
- `CALL -> InjectionApiUO.GetJournalText`
- `RESULT -> new InjectionValue(GetJournalText(0))`
- `BRANCH LOGIC -> return new InjectionValue(GetJournalText(0));`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-lastmessage"></a>
### `UO.LastMessage`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.LastMessage() -> String
```

**Описание**

UO.LastMessage — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.LastMessage; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.LastMessage(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.LastMessage().


**Пример Yoko Script**

```vb
VAR text = UO.LastMessage()
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.LastMessage`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.LastMessage()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.LastMessage()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastMessage()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastMessage()`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-linetextcolor"></a>
### `UO.LineTextColor`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.LineTextColor() -> Variant
```

**Описание**

UO.LineTextColor — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["LineTextColor"]; BRIDGE CONTRACT -&gt; IApiBridge.JournalColor.


**Пример Yoko Script**

```vb
VAR value = UO.LineTextColor()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["LineTextColor"]`
- `BRIDGE CONTRACT -> IApiBridge.JournalColor`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.JournalColor(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalColor(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalColor(index: Int32)`
- `RESULT -> new InjectionValue(foundedTextIndex >= 0 ? NumberConversions.ToInt(bridge.JournalColor(foundedTextIndex)) : 0)`
- `BRANCH LOGIC -> return new InjectionValue(foundedTextIndex >= 0 ? NumberConversions.ToInt(bridge.JournalColor(foundedTextIndex)) : 0);`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-linetextfont"></a>
### `UO.LineTextFont`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.LineTextFont() -> Variant
```

**Описание**

UO.LineTextFont — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["LineTextFont"]; BRIDGE CONTRACT -&gt; IApiBridge.JournalFont.


**Пример Yoko Script**

```vb
VAR value = UO.LineTextFont()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["LineTextFont"]`
- `BRIDGE CONTRACT -> IApiBridge.JournalFont`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.JournalFont(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalFont(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalFont(index: Int32)`
- `RESULT -> new InjectionValue(foundedTextIndex >= 0 ? bridge.JournalFont(foundedTextIndex) : 0)`
- `BRANCH LOGIC -> return new InjectionValue(foundedTextIndex >= 0 ? bridge.JournalFont(foundedTextIndex) : 0);`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-lowjournal"></a>
### `UO.LowJournal`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.LowJournal() -> Variant
```

**Описание**

UO.LowJournal — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["LowJournal"]; BRIDGE CONTRACT -&gt; IApiBridge.JournalEntryCount.


**Пример Yoko Script**

```vb
VAR value = UO.LowJournal()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["LowJournal"]`
- `BRIDGE CONTRACT -> IApiBridge.JournalEntryCount`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.JournalEntryCount()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalEntryCount()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalEntryCount()`
- `RESULT -> new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : 0)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : 0);`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-partyprivatemessageto"></a>
### `UO.PartyPrivateMessageTo`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.PartyPrivateMessageTo(ObjID: Variant, Msg: Variant) -> Variant
```

**Описание**

UO.PartyPrivateMessageTo — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant, Msg: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["PartyPrivateMessageTo"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |
| `Msg` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 Msg; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.PartyPrivateMessageTo(self, 'Completed')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["PartyPrivateMessageTo"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `ARGUMENT -> position 2 Msg; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.PartySay`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.PartySay(message: String, serial: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartySay(message: String, serial: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartySay(message: String, serial: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.PartySay(Text(1), Arg(0)); return InjectionValue.Unit;`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-print"></a>
### `UO.Print`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Print(msg: Variant)
UO.Print(msg: Variant, color: Variant)
```

**Описание**

UO.Print — command, зареєстрований поточним runtime InjectionScript. Параметри: msg: Variant, color: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Print; ARGUMENT CONTRACT -&gt; position 1 msg; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 color; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `msg` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 msg; consumed by the registered native delegate in its declared positional order as Variant |
| `color` | `Variant` | нет | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT CONTRACT -&gt; position 2 color; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
UO.Print('Completed', -1)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Print`
- `ARGUMENT CONTRACT -> position 1 msg; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Print(msg: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Print(msg: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print(msg: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print(msg: String)`
- `DATA -> ClassicUO message, journal and game-window text managers`
- `ARGUMENT CONTRACT -> position 2 color; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Print(msg: InjectionValue, color: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Print(color: Int32, msg: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print(color: Int32, msg: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print(color: Int32, msg: String)`

</details>

---

<a id="api-uo-sayu"></a>
### `UO.SayU`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SayU(text: Variant)
```

**Описание**

UO.SayU — command, зареєстрований поточним runtime InjectionScript. Параметри: text: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["SayU"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `text` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 text: consumed by the SayU branch |

**Пример Yoko Script**

```vb
UO.SayU('Completed')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["SayU"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 text: consumed by the SayU branch`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-serverprint"></a>
### `UO.ServerPrint`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ServerPrint(message: String)
```

**Описание**

UO.ServerPrint — command, зареєстрований поточним runtime InjectionScript. Параметри: message: String. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.ServerPrint; ARGUMENT CONTRACT -&gt; position 1 message; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.ServerPrint(message: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `message` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 message; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
UO.ServerPrint('Completed')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.ServerPrint`
- `ARGUMENT CONTRACT -> position 1 message; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.ServerPrint(message: String)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ServerPrint(message: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint(message: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint(message: String)`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-setjournalline"></a>
### `UO.SetJournalLine`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Unit | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetJournalLine(index: Integer)
UO.SetJournalLine(index: Integer, text: String)
UO.SetJournalLine(StringIndex: Variant, Text: Variant) -> Variant
```

**Описание**

UO.SetJournalLine — function, зареєстрований поточним runtime InjectionScript. Параметри: StringIndex: Variant, Text: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["SetJournalLine"]; ARGUMENT -&gt; position 1 StringIndex; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `StringIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 index; consumed by the registered native delegate in its declared positional order as Integer |
| `Text` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 2 text; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
UO.SetJournalLine(1, 'Completed')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.SetJournalLine`
- `ARGUMENT CONTRACT -> position 1 index; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.SetJournalLine(index: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SetJournalLine(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine(index: Int32)`
- `DATA -> ClassicUO message, journal and game-window text managers`
- `ARGUMENT CONTRACT -> position 2 text; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.SetJournalLine(index: Int32, text: String)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SetJournalLine(index: Int32, text: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine(index: Int32, text: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine(index: Int32, text: String)`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["SetJournalLine"]`
- `ARGUMENT -> position 1 StringIndex; read by Arg`
- `ARGUMENT -> position 2 Text; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.SetJournalLine`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> if (arguments.Length > 1) bridge.SetJournalLine(Arg(0), Text(1)); else bridge.SetJournalLine(Arg(0)); return InjectionValue.Unit;`

</details>

---

<a id="api-uo-showjournal"></a>
### `UO.ShowJournal`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ShowJournal()
```

**Описание**

UO.ShowJournal — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["ShowJournal"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.


**Пример Yoko Script**

```vb
UO.ShowJournal()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["ShowJournal"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ShowJournal()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowJournal()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowJournal()`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-textprint"></a>
### `UO.TextPrint`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.TextPrint(text: String)
```

**Описание**

UO.TextPrint — command, зареєстрований поточним runtime InjectionScript. Параметри: text: String. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.TextPrint; ARGUMENT CONTRACT -&gt; position 1 text; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.TextPrint(text: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `text` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 text; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
UO.TextPrint('Completed')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.TextPrint`
- `ARGUMENT CONTRACT -> position 1 text; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.TextPrint(text: String)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.TextPrint(text: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint(text: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint(text: String)`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-uoamessage"></a>
### `UO.UOAMessage`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.UOAMessage(text: Variant)
```

**Описание**

UO.UOAMessage — command, зареєстрований поточним runtime InjectionScript. Параметри: text: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["UOAMessage"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `text` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 text: consumed by the UOAMessage branch |

**Пример Yoko Script**

```vb
UO.UOAMessage('Completed')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["UOAMessage"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 text: consumed by the UOAMessage branch`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-uosaycolor"></a>
### `UO.UOSayColor`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.UOSayColor(Text: Variant, Color: Variant) -> Variant
```

**Описание**

UO.UOSayColor — function, зареєстрований поточним runtime InjectionScript. Параметри: Text: Variant, Color: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["UOSayColor"]; ARGUMENT -&gt; position 1 Text; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Text` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 Text; read by Text |
| `Color` | `Variant` | да | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT -&gt; position 2 Color; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.UOSayColor('Completed', -1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["UOSayColor"]`
- `ARGUMENT -> position 1 Text; read by Text`
- `ARGUMENT -> position 2 Color; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.Say`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Say(message: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Say(message: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Say(message: String)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.Say(Text(0), Arg(1)); return InjectionValue.Unit;`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-waitingforjournaltext"></a>
### `UO.WaitingForJournalText`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.WaitingForJournalText(startTime: Variant, delay: Variant, pattern: Variant)
UO.WaitingForJournalText(startTime: Variant, delay: Variant, pattern: Variant, equals: Variant)
UO.WaitingForJournalText(startTime: Variant, delay: Variant, pattern: Variant, equals: Variant, ignoreCase: Variant)
UO.WaitingForJournalText(startTime: Variant, delay: Variant, patternValue: Variant, equalsValue: Variant, ignoreCaseValue: Variant, skillOrSerial: Variant)
```

**Описание**

UO.WaitingForJournalText — command, зареєстрований поточним runtime InjectionScript. Параметри: startTime: Variant, delay: Variant, patternValue: Variant, equalsValue: Variant, ignoreCaseValue: Variant, skillOrSerial: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText; ARGUMENT CONTRACT -&gt; position 1 startTime; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 delay; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `startTime` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 startTime; consumed by the registered native delegate in its declared positional order as Variant |
| `delay` | `Variant` | да | — | non-negative milliseconds; 3000 = 3 seconds | ARGUMENT CONTRACT -&gt; position 2 delay; consumed by the registered native delegate in its declared positional order as Variant |
| `patternValue` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 3 pattern; consumed by the registered native delegate in its declared positional order as Variant |
| `equalsValue` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 4 equals; consumed by the registered native delegate in its declared positional order as Variant |
| `ignoreCaseValue` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 5 ignoreCase; consumed by the registered native delegate in its declared positional order as Variant |
| `skillOrSerial` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 6 skillOrSerial; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
UO.WaitingForJournalText(1, 3000, 1, 1, 1, self)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`
- `ARGUMENT CONTRACT -> position 1 startTime; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 delay; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 3 pattern; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText(startTime: InjectionValue, delay: InjectionValue, pattern: InjectionValue)`
- `DATA -> ClassicUO message, journal and game-window text managers`
- `ARGUMENT CONTRACT -> position 4 equals; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText(startTime: InjectionValue, delay: InjectionValue, pattern: InjectionValue, equals: InjectionValue)`
- `ARGUMENT CONTRACT -> position 5 ignoreCase; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText(startTime: InjectionValue, delay: InjectionValue, pattern: InjectionValue, equals: InjectionValue, ignoreCase: InjectionValue)`
- `ARGUMENT CONTRACT -> position 3 patternValue; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 4 equalsValue; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 5 ignoreCaseValue; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 6 skillOrSerial; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText(startTime: InjectionValue, delay: InjectionValue, patternValue: InjectionValue, equalsValue: InjectionValue, ignoreCaseValue: InjectionValue, skillOrSerial: InjectionValue)`

</details>

---

<a id="api-uo-waitjournalline"></a>
### `UO.WaitJournalLine`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.WaitJournalLine(StartTime: Variant, Str: Variant, MaxWaitTimeMS: Variant) -> Variant
```

**Описание**

UO.WaitJournalLine — function, зареєстрований поточним runtime InjectionScript. Параметри: StartTime: Variant, Str: Variant, MaxWaitTimeMS: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["WaitJournalLine"]; ARGUMENT -&gt; position 1 StartTime; read from the complete arguments collection by the selected helper.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `StartTime` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 StartTime; read from the complete arguments collection by the selected helper |
| `Str` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 Str; read from the complete arguments collection by the selected helper |
| `MaxWaitTimeMS` | `Variant` | да | — | non-negative milliseconds; 3000 = 3 seconds | ARGUMENT -&gt; position 3 MaxWaitTimeMS; read from the complete arguments collection by the selected helper |

**Пример Yoko Script**

```vb
VAR value = UO.WaitJournalLine(1, 1, 3000)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["WaitJournalLine"]`
- `ARGUMENT -> position 1 StartTime; read from the complete arguments collection by the selected helper`
- `ARGUMENT -> position 2 Str; read from the complete arguments collection by the selected helper`
- `ARGUMENT -> position 3 MaxWaitTimeMS; read from the complete arguments collection by the selected helper`
- `CALL -> InjectionApiUO.WaitJournalLine`
- `RESULT -> WaitJournalLine(arguments, false)`
- `BRANCH LOGIC -> return WaitJournalLine(arguments, false);`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-waitjournallinesystem"></a>
### `UO.WaitJournalLineSystem`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.WaitJournalLineSystem(StartTime: Variant, Str: Variant, MaxWaitTimeMS: Variant) -> Variant
```

**Описание**

UO.WaitJournalLineSystem — function, зареєстрований поточним runtime InjectionScript. Параметри: StartTime: Variant, Str: Variant, MaxWaitTimeMS: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["WaitJournalLineSystem"]; ARGUMENT -&gt; position 1 StartTime; read from the complete arguments collection by the selected helper.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `StartTime` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 StartTime; read from the complete arguments collection by the selected helper |
| `Str` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 Str; read from the complete arguments collection by the selected helper |
| `MaxWaitTimeMS` | `Variant` | да | — | non-negative milliseconds; 3000 = 3 seconds | ARGUMENT -&gt; position 3 MaxWaitTimeMS; read from the complete arguments collection by the selected helper |

**Пример Yoko Script**

```vb
VAR value = UO.WaitJournalLineSystem(1, 1, 3000)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["WaitJournalLineSystem"]`
- `ARGUMENT -> position 1 StartTime; read from the complete arguments collection by the selected helper`
- `ARGUMENT -> position 2 Str; read from the complete arguments collection by the selected helper`
- `ARGUMENT -> position 3 MaxWaitTimeMS; read from the complete arguments collection by the selected helper`
- `CALL -> InjectionApiUO.WaitJournalLine`
- `RESULT -> WaitJournalLine(arguments, true)`
- `BRANCH LOGIC -> return WaitJournalLine(arguments, true);`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

