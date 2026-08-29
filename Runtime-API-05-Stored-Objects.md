# Runtime API — Сохранённые объекты

**Категория Runtime:** Запам'ятовані об'єкти · **Элементов:** 3

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Гампы и меню](Runtime-API-04-Gumps-and-Menus) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Способности оружия →](Runtime-API-06-Weapon-Abilities)

## Команды раздела

- [`UO.AddObject`](#api-uo-addobject) — `Command`
- [`UO.EasyObject`](#api-uo-easyobject) — `Command`
- [`UO.UserObject`](#api-uo-userobject) — `Command`

<a id="api-uo-addobject"></a>
### `UO.AddObject`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.AddObject(name: String)
UO.AddObject(name: Variant, objectRawId: Variant)
```

**Описание**

UO.AddObject — command, зареєстрований поточним runtime InjectionScript. Параметри: name: Variant, objectRawId: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.AddObject; ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 objectRawId; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `name` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as String |
| `objectRawId` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 2 objectRawId; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
UO.AddObject('savedObject', self)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.AddObject`
- `ARGUMENT CONTRACT -> position 1 name; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.AddObject(name: String)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.AddObject(name: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddObject(name: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddObject(name: String)`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`
- `ARGUMENT CONTRACT -> position 1 name; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 objectRawId; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.AddObject(name: InjectionValue, objectRawId: InjectionValue)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.AddObject(name: String, id: Int32)`

</details>

---

<a id="api-uo-easyobject"></a>
### `UO.EasyObject`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.EasyObject(name: Variant)
UO.EasyObject(name: Variant, object: Variant)
```

**Описание**

UO.EasyObject — command, зареєстрований поточним runtime InjectionScript. Параметри: name: Variant, object: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["EasyObject"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `name` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 name: consumed by the EasyObject branch |
| `object` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 2 object: consumed by the EasyObject branch |

**Пример Yoko Script**

```vb
UO.EasyObject('savedObject', self)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["EasyObject"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 name: consumed by the EasyObject branch`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`
- `ARGUMENT -> position 2 object: consumed by the EasyObject branch`

</details>

---

<a id="api-uo-userobject"></a>
### `UO.UserObject`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.UserObject(serialOrName: Variant)
```

**Описание**

UO.UserObject — command, зареєстрований поточним runtime InjectionScript. Параметри: serialOrName: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.UserObject; ARGUMENT CONTRACT -&gt; position 1 serialOrName; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.UserObject(serialOrName: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `serialOrName` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 serialOrName; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
UO.UserObject('savedObject')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.UserObject`
- `ARGUMENT CONTRACT -> position 1 serialOrName; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.UserObject(serialOrName: InjectionValue)`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

