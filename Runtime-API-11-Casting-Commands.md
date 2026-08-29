# Runtime API — Команды каста

**Категория Runtime:** Команди касту · **Элементов:** 5

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Управление скриптом](Runtime-API-10-Script-Control) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Команды движения →](Runtime-API-12-Movement-Commands)

## Команды раздела

- [`UO.Cast`](#api-uo-cast) — `Function`
- [`UO.CastAbility`](#api-uo-castability) — `Function`
- [`UO.CastToObject`](#api-uo-casttoobject) — `Function`
- [`UO.IsActiveSpellAbility`](#api-uo-isactivespellability) — `Function`
- [`UO.TicksSpell`](#api-uo-ticksspell) — `Function`

<a id="api-uo-cast"></a>
### `UO.Cast`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Cast(SpellID: Variant) -> Variant
UO.Cast(spellName: String) -> Integer
UO.Cast(spellName: Variant, target: Variant) -> Integer
```

**Описание**

UO.Cast — function, зареєстрований поточним runtime InjectionScript. Параметри: spellName: Variant, target: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Cast; ARGUMENT CONTRACT -&gt; position 1 spellName; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 target; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `spellName` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 spellName; consumed by the registered native delegate in its declared positional order as String |
| `target` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 2 target; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR text = UO.Cast('Teleport', self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Cast`
- `ARGUMENT CONTRACT -> position 1 spellName; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Cast(spellName: String)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Cast(spellId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Cast(spellId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Cast(spellId: Int32)`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Cast"]`
- `ARGUMENT -> position 1 SpellID; read by Arg`
- `ARGUMENT -> position 1 SpellID; read by Text`
- `ARGUMENT -> position 1 SpellID; read by arguments[]`
- `BRIDGE CONTRACT -> IApiBridge.Cast`
- `CALL -> InjectionApiUO.Cast`
- `RESULT -> new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Cast(Text(0)) : bridge.Cast(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Cast(Text(0)) : bridge.Cast(Arg(0)));`
- `ARGUMENT CONTRACT -> position 1 spellName; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 target; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Cast(spellName: InjectionValue, target: InjectionValue)`

</details>

---

<a id="api-uo-castability"></a>
### `UO.CastAbility`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.CastAbility(abilityId: Integer) -> Integer
UO.CastAbility(abilityName: String) -> Integer
```

**Описание**

UO.CastAbility — function, зареєстрований поточним runtime InjectionScript. Параметри: abilityId: Integer. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.UseAbility; ARGUMENT CONTRACT -&gt; position 1 abilityId; consumed by the registered native delegate in its declared positional order as Integer; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.UseAbility.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `abilityName` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 abilityName; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.CastAbility(self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.UseAbility`
- `ARGUMENT CONTRACT -> position 1 abilityName; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.UseAbility`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `ARGUMENT CONTRACT -> position 1 abilityId; consumed by the registered native delegate in its declared positional order as Integer`

</details>

---

<a id="api-uo-casttoobject"></a>
### `UO.CastToObject`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.CastToObject(SpellName: Variant, ObjID: Variant) -> Variant
```

**Описание**

UO.CastToObject — function, зареєстрований поточним runtime InjectionScript. Параметри: SpellName: Variant, ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["CastToObject"]; ARGUMENT -&gt; position 1 SpellName; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `SpellName` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 SpellName; read by Arg |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 2 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.CastToObject('Teleport', self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["CastToObject"]`
- `ARGUMENT -> position 1 SpellName; read by Arg`
- `ARGUMENT -> position 1 SpellName; read by Text`
- `ARGUMENT -> position 1 SpellName; read by arguments[]`
- `ARGUMENT -> position 2 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.Cast`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Cast(spellId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Cast(spellId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Cast(spellId: Int32)`
- `CALL -> InjectionApiUO.CastCore`
- `CALL -> InjectionApiUO.WaitTargetObject`
- `RESULT -> InjectionValue.True`
- `BRANCH LOGIC -> if (arguments[0].Kind == InjectionValueKind.String) { if (CastCore(Text(0))) WaitTargetObject(Arg(1)); } else { bridge.Cast(Arg(0)); WaitTargetObject(Arg(1)); } return InjectionValue.True;`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-isactivespellability"></a>
### `UO.IsActiveSpellAbility`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IsActiveSpellAbility(SpellName: Variant) -> Variant
```

**Описание**

UO.IsActiveSpellAbility — function, зареєстрований поточним runtime InjectionScript. Параметри: SpellName: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["IsActiveSpellAbility"]; ARGUMENT -&gt; position 1 SpellName; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `SpellName` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 SpellName; read by Arg |

**Пример Yoko Script**

```vb
VAR success = UO.IsActiveSpellAbility('Teleport')
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["IsActiveSpellAbility"]`
- `ARGUMENT -> position 1 SpellName; read by Arg`
- `ARGUMENT -> position 1 SpellName; read by Text`
- `ARGUMENT -> position 1 SpellName; read by arguments[]`
- `BRIDGE CONTRACT -> IApiBridge.IsActiveSpell`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.IsActiveSpell(spellId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsActiveSpell(spellId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsActiveSpell(spellId: Int32)`
- `CALL -> InjectionApiUO.ConvertSpellName`
- `RESULT -> new InjectionValue(spellId.HasValue ? bridge.IsActiveSpell(spellId.Value) : 0)`
- `BRANCH LOGIC -> { int? spellId = arguments[0].Kind == InjectionValueKind.String ? ConvertSpellName(Text(0).Replace('_', ' ')) : (int?)Arg(0); return new InjectionValue(spellId.HasValue ? bridge.IsActiveSpell(spellId.Value) : 0); }`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-ticksspell"></a>
### `UO.TicksSpell`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.TicksSpell() -> Integer
```

**Описание**

UO.TicksSpell — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.TicksSpell; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.TicksSpell(); DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.TicksSpell()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.TicksSpell`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.TicksSpell()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

