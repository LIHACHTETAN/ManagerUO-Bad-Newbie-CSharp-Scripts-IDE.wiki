# Runtime API — Логические константы

**Категория Runtime:** Логічні константи · **Элементов:** 2

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Линия видимости](Runtime-API-15-Line-of-Sight) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Речь в игровом мире →](Runtime-API-17-World-Speech)

## Команды раздела

- [`false`](#api-false) — `Constant`
- [`true`](#api-true) — `Constant`

<a id="api-false"></a>
### `false`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
false -> Integer
```

**Описание**

false — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Value: FALSE. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_26; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_26; DATA -&gt; built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter.


**Пример Yoko Script**

```vb
VAR value = false
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_26`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_26`
- `DATA -> built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter`

</details>

---

<a id="api-true"></a>
### `true`

- **Тип:** `Constant`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Current live value returned by the runtime getter.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
true -> Integer
```

**Описание**

true — constant, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Value: TRUE. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_25; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_25; DATA -&gt; built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter.


**Пример Yoko Script**

```vb
VAR value = true
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_25`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_25`
- `DATA -> built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter`

</details>

---

