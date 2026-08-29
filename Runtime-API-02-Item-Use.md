# Runtime API — Использование предметов

**Категория Runtime:** Використання предметів · **Элементов:** 3

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Бой и способности](Runtime-API-01-Combat-and-Abilities) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Расстояние и направление →](Runtime-API-03-Distance-and-Direction)

## Команды раздела

- [`UO.UseItemOnMobile`](#api-uo-useitemonmobile) — `Function`
- [`UO.UseObject`](#api-uo-useobject) — `Function`
- [`UO.UseType`](#api-uo-usetype) — `Function`

<a id="api-uo-useitemonmobile"></a>
### `UO.UseItemOnMobile`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.UseItemOnMobile(ItemSerial: Variant, TargetSerial: Variant) -> Variant
```

**Описание**

UO.UseItemOnMobile — function, зареєстрований поточним runtime InjectionScript. Параметри: ItemSerial: Variant, TargetSerial: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["UseItemOnMobile"]; ARGUMENT -&gt; position 1 ItemSerial; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ItemSerial` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ItemSerial; read by Arg |
| `TargetSerial` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 2 TargetSerial; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.UseItemOnMobile(self, self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["UseItemOnMobile"]`
- `ARGUMENT -> position 1 ItemSerial; read by Arg`
- `ARGUMENT -> position 2 TargetSerial; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.UseObject`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.UseObject(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.WaitTargetObject`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.WaitTargetObject(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject(id: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.WaitTargetObject(Arg(1)); bridge.UseObject(Arg(0)); return InjectionValue.Unit;`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-useobject"></a>
### `UO.UseObject`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Unit | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.UseObject(id: Integer)
UO.UseObject(id: String)
UO.UseObject(ObjID: Variant) -> Variant
```

**Описание**

UO.UseObject — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["UseObject"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
UO.UseObject(self)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.UseObject`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.UseObject(id: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.UseObject(id: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.UseObject(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject(id: Int32)`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Integer`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["UseObject"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.UseObject`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.UseObject(Arg(0)); return InjectionValue.Unit;`

</details>

---

<a id="api-uo-usetype"></a>
### `UO.UseType`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.UseType(ObjType: Variant, Color: Variant) -> Variant
UO.UseType(type: Integer) -> Integer
UO.UseType(type: Integer, color: Integer) -> Integer
UO.UseType(type: Integer, color: String) -> Integer
UO.UseType(type: String) -> Integer
UO.UseType(type: String, color: Integer) -> Integer
UO.UseType(type: String, color: String) -> Integer
```

**Описание**

UO.UseType — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjType: Variant, Color: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["UseType"]; ARGUMENT -&gt; position 1 ObjType; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjType` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT CONTRACT -&gt; position 1 type; consumed by the registered native delegate in its declared positional order as Integer |
| `Color` | `Variant` | нет | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT CONTRACT -&gt; position 2 color; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = UO.UseType(0x0F43, -1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.UseType`
- `ARGUMENT CONTRACT -> position 1 type; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.UseType(type: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.UseType(type: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.UseType(type: Int32, color: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseType(type: Int32, color: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseType(type: Int32, color: Int32)`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`
- `ARGUMENT CONTRACT -> position 1 type; consumed by the registered native delegate in its declared positional order as String`
- `ARGUMENT CONTRACT -> position 2 color; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.UseType(type: String, color: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.UseType(type: Int32, color: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.UseType(type: String, color: Int32)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.UseType(type: Int32, color: Int32)`
- `ARGUMENT CONTRACT -> position 2 color; consumed by the registered native delegate in its declared positional order as String`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["UseType"]`
- `ARGUMENT -> position 1 ObjType; read by Arg`
- `ARGUMENT -> position 2 Color; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.UseType`
- `RESULT -> new InjectionValue(bridge.UseType(Arg(0), arguments.Length > 1 ? Arg(1) : -1))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.UseType(Arg(0), arguments.Length > 1 ? Arg(1) : -1));`

</details>

---

