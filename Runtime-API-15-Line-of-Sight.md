# Runtime API — Линия видимости

**Категория Runtime:** Лінія видимості · **Элементов:** 2

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Координаты](Runtime-API-14-Coordinates) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Логические константы →](Runtime-API-16-Boolean-Constants)

## Команды раздела

- [`UO.CloseClientUIWindow`](#api-uo-closeclientuiwindow) — `Function`
- [`UO.CloseHandle`](#api-uo-closehandle) — `Command`

<a id="api-uo-closeclientuiwindow"></a>
### `UO.CloseClientUIWindow`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.CloseClientUIWindow(UIWindowType: Variant, ID: Variant) -> Variant
```

**Описание**

UO.CloseClientUIWindow — function, зареєстрований поточним runtime InjectionScript. Параметри: UIWindowType: Variant, ID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["CloseClientUIWindow"]; ARGUMENT -&gt; position 2 ID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `UIWindowType` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | IGNORED ARGUMENT -&gt; position 1 UIWindowType; accepted by this overload but not consumed by its current runtime branch |
| `ID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 2 ID; read by Arg |

**Пример Yoko Script**

```vb
VAR serial = UO.CloseClientUIWindow(0x0F43, self)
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
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["CloseClientUIWindow"]`
- `ARGUMENT -> position 2 ID; read by Arg`
- `IGNORED ARGUMENT -> position 1 UIWindowType; accepted by this overload but not consumed by its current runtime branch`
- `BRIDGE CONTRACT -> IApiBridge.CloseClientWindow`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.CloseClientWindow(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientWindow(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientWindow(id: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.CloseClientWindow(Arg(1)); return InjectionValue.Unit;`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-closehandle"></a>
### `UO.CloseHandle`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.CloseHandle()
```

**Описание**

UO.CloseHandle — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.CloseHandle; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.CloseHandle(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.CloseHandle().


**Пример Yoko Script**

```vb
UO.CloseHandle()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.CloseHandle`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.CloseHandle()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.CloseHandle()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle()`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

