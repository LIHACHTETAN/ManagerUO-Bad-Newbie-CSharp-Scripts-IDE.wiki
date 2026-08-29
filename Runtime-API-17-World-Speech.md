# Runtime API — Речь в игровом мире

**Категория Runtime:** Мовлення в ігровому світі · **Элементов:** 3

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Логические константы](Runtime-API-16-Boolean-Constants) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Навыки →](Runtime-API-18-Skills)

## Команды раздела

- [`UO.PartySay`](#api-uo-partysay) — `Function`
- [`UO.Say`](#api-uo-say) — `Command`
- [`UO.UOSay`](#api-uo-uosay) — `Function`

<a id="api-uo-partysay"></a>
### `UO.PartySay`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.PartySay(Msg: Variant) -> Variant
```

**Описание**

UO.PartySay — function, зареєстрований поточним runtime InjectionScript. Параметри: Msg: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["PartySay"]; ARGUMENT -&gt; position 1 Msg; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Msg` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 Msg; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.PartySay('Completed')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["PartySay"]`
- `ARGUMENT -> position 1 Msg; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.PartySay`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.PartySay(message: String, serial: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartySay(message: String, serial: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartySay(message: String, serial: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.PartySay(Text(0), 0); return InjectionValue.Unit;`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-say"></a>
### `UO.Say`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Say(message: String)
```

**Описание**

UO.Say — command, зареєстрований поточним runtime InjectionScript. Параметри: message: String. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Say; ARGUMENT CONTRACT -&gt; position 1 message; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Say(message: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `message` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 message; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
UO.Say('Completed')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Say`
- `ARGUMENT CONTRACT -> position 1 message; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Say(message: String)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Say(message: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Say(message: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Say(message: String)`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

<a id="api-uo-uosay"></a>
### `UO.UOSay`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.UOSay(Text: Variant) -> Variant
```

**Описание**

UO.UOSay — function, зареєстрований поточним runtime InjectionScript. Параметри: Text: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["UOSay"]; ARGUMENT -&gt; position 1 Text; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Text` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 Text; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.UOSay('Completed')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["UOSay"]`
- `ARGUMENT -> position 1 Text; read by Text`
- `CALL -> InjectionApiUO.Say`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> Say(Text(0)); return InjectionValue.Unit;`
- `DATA -> ClassicUO message, journal and game-window text managers`

</details>

---

