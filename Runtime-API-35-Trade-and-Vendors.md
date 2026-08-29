# Runtime API — Торговля и продавцы

**Категория Runtime:** Торгівля й продавці · **Элементов:** 20

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Тайлы и статика](Runtime-API-34-Tiles-and-Statics) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Файлы →](Runtime-API-36-Files)

## Команды раздела

- [`GetShopList`](#api-getshoplist) — `Function`
- [`GetTradeContainer`](#api-gettradecontainer) — `Function`
- [`GetTradeOpponent`](#api-gettradeopponent) — `Function`
- [`GetTradeOpponentName`](#api-gettradeopponentname) — `Function`
- [`UO.CancelTrade`](#api-uo-canceltrade) — `Function`
- [`UO.ClearShopList`](#api-uo-clearshoplist) — `Function`
- [`UO.ConfirmTrade`](#api-uo-confirmtrade) — `Function`
- [`UO.GetShopList`](#api-uo-getshoplist) — `Function`
- [`UO.GetTradeContainer`](#api-uo-gettradecontainer) — `Function`
- [`UO.GetTradeOpponent`](#api-uo-gettradeopponent) — `Function`
- [`UO.GetTradeOpponentName`](#api-uo-gettradeopponentname) — `Function`
- [`UO.IsTrade`](#api-uo-istrade) — `Function`
- [`UO.SendShopReply`](#api-uo-sendshopreply) — `Command`
- [`UO.Shop`](#api-uo-shop) — `Command`
- [`UO.TradeCheck`](#api-uo-tradecheck) — `Function`
- [`UO.TradeContainer`](#api-uo-tradecontainer) — `Function`
- [`UO.TradeCount`](#api-uo-tradecount) — `Function`
- [`UO.TradeName`](#api-uo-tradename) — `Function`
- [`UO.TradeOpponent`](#api-uo-tradeopponent) — `Function`
- [`UO.VendorMenu`](#api-uo-vendormenu) — `Command`

<a id="api-getshoplist"></a>
### `GetShopList`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetShopList() -> Variant
```

**Описание**

GetShopList — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetShopList(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.GetShopList().


**Пример Yoko Script**

```vb
VAR value = UO.GetShopList()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetShopList()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetShopList()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList()`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-gettradecontainer"></a>
### `GetTradeContainer`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetTradeContainer(TradeNum: Variant, Num: Variant) -> Variant
```

**Описание**

GetTradeContainer — function, зареєстрований поточним runtime InjectionScript. Параметри: TradeNum: Variant, Num: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetTradeContainer"]; ARGUMENT -&gt; position 1 TradeNum; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `TradeNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 TradeNum; read by Arg |
| `Num` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 Num; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetTradeContainer(1, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetTradeContainer"]`
- `ARGUMENT -> position 1 TradeNum; read by Arg`
- `ARGUMENT -> position 2 Num; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetTradeContainer`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetTradeContainer(tradeNumber: Int32, containerNumber: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeContainer(tradeNumber: Int32, containerNumber: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeContainer(tradeNumber: Int32, containerNumber: Int32)`
- `RESULT -> new InjectionValue(bridge.GetTradeContainer(Arg(0), Arg(1)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetTradeContainer(Arg(0), Arg(1)));`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-gettradeopponent"></a>
### `GetTradeOpponent`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetTradeOpponent(TradeNum: Variant) -> Variant
```

**Описание**

GetTradeOpponent — function, зареєстрований поточним runtime InjectionScript. Параметри: TradeNum: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetTradeOpponent"]; ARGUMENT -&gt; position 1 TradeNum; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `TradeNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 TradeNum; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetTradeOpponent(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetTradeOpponent"]`
- `ARGUMENT -> position 1 TradeNum; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetTradeOpponent`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetTradeOpponent(tradeNumber: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponent(tradeNumber: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponent(tradeNumber: Int32)`
- `RESULT -> new InjectionValue(bridge.GetTradeOpponent(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetTradeOpponent(Arg(0)));`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-gettradeopponentname"></a>
### `GetTradeOpponentName`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetTradeOpponentName(TradeNum: Variant) -> Variant
```

**Описание**

GetTradeOpponentName — function, зареєстрований поточним runtime InjectionScript. Параметри: TradeNum: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetTradeOpponentName"]; ARGUMENT -&gt; position 1 TradeNum; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `TradeNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 TradeNum; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetTradeOpponentName(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetTradeOpponentName"]`
- `ARGUMENT -> position 1 TradeNum; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetTradeOpponentName`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetTradeOpponentName(tradeNumber: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponentName(tradeNumber: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponentName(tradeNumber: Int32)`
- `RESULT -> new InjectionValue(bridge.GetTradeOpponentName(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetTradeOpponentName(Arg(0)));`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-canceltrade"></a>
### `UO.CancelTrade`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.CancelTrade(TradeNum: Variant) -> Variant
```

**Описание**

UO.CancelTrade — function, зареєстрований поточним runtime InjectionScript. Параметри: TradeNum: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["CancelTrade"]; ARGUMENT -&gt; position 1 TradeNum; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `TradeNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 TradeNum; read by Arg |

**Пример Yoko Script**

```vb
VAR success = UO.CancelTrade(1)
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
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["CancelTrade"]`
- `ARGUMENT -> position 1 TradeNum; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.CancelTrade`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.CancelTrade(tradeNumber: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTrade(tradeNumber: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTrade(tradeNumber: Int32)`
- `RESULT -> new InjectionValue(bridge.CancelTrade(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.CancelTrade(Arg(0)));`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-clearshoplist"></a>
### `UO.ClearShopList`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ClearShopList() -> Variant
```

**Описание**

UO.ClearShopList — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ClearShopList"]; BRIDGE CONTRACT -&gt; IApiBridge.ClearAutoShopRules.


**Пример Yoko Script**

```vb
VAR value = UO.ClearShopList()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ClearShopList"]`
- `BRIDGE CONTRACT -> IApiBridge.ClearAutoShopRules`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ClearAutoShopRules()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearAutoShopRules()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearAutoShopRules()`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.ClearAutoShopRules(); return InjectionValue.Unit;`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-confirmtrade"></a>
### `UO.ConfirmTrade`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ConfirmTrade(TradeNum: Variant) -> Variant
```

**Описание**

UO.ConfirmTrade — function, зареєстрований поточним runtime InjectionScript. Параметри: TradeNum: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ConfirmTrade"]; ARGUMENT -&gt; position 1 TradeNum; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `TradeNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 TradeNum; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.ConfirmTrade(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ConfirmTrade"]`
- `ARGUMENT -> position 1 TradeNum; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.ConfirmTrade`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ConfirmTrade(tradeNumber: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConfirmTrade(tradeNumber: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConfirmTrade(tradeNumber: Int32)`
- `RESULT -> new InjectionValue(bridge.ConfirmTrade(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.ConfirmTrade(Arg(0)));`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-getshoplist"></a>
### `UO.GetShopList`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetShopList() -> Variant
```

**Описание**

GetShopList — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetShopList(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.GetShopList().


**Пример Yoko Script**

```vb
VAR value = UO.GetShopList()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetShopList`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetShopList()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetShopList()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList()`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-gettradecontainer"></a>
### `UO.GetTradeContainer`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetTradeContainer(TradeNum: Variant, Num: Variant) -> Variant
```

**Описание**

GetTradeContainer — function, зареєстрований поточним runtime InjectionScript. Параметри: TradeNum: Variant, Num: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetTradeContainer"]; ARGUMENT -&gt; position 1 TradeNum; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `TradeNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 TradeNum; read by Arg |
| `Num` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 Num; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetTradeContainer(1, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetTradeContainer"]`
- `ARGUMENT -> position 1 TradeNum; read by Arg`
- `ARGUMENT -> position 2 Num; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetTradeContainer`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetTradeContainer(tradeNumber: Int32, containerNumber: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeContainer(tradeNumber: Int32, containerNumber: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeContainer(tradeNumber: Int32, containerNumber: Int32)`
- `RESULT -> new InjectionValue(bridge.GetTradeContainer(Arg(0), Arg(1)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetTradeContainer(Arg(0), Arg(1)));`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-gettradeopponent"></a>
### `UO.GetTradeOpponent`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetTradeOpponent(TradeNum: Variant) -> Variant
```

**Описание**

GetTradeOpponent — function, зареєстрований поточним runtime InjectionScript. Параметри: TradeNum: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetTradeOpponent"]; ARGUMENT -&gt; position 1 TradeNum; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `TradeNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 TradeNum; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetTradeOpponent(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetTradeOpponent"]`
- `ARGUMENT -> position 1 TradeNum; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetTradeOpponent`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetTradeOpponent(tradeNumber: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponent(tradeNumber: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponent(tradeNumber: Int32)`
- `RESULT -> new InjectionValue(bridge.GetTradeOpponent(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetTradeOpponent(Arg(0)));`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-gettradeopponentname"></a>
### `UO.GetTradeOpponentName`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetTradeOpponentName(TradeNum: Variant) -> Variant
```

**Описание**

GetTradeOpponentName — function, зареєстрований поточним runtime InjectionScript. Параметри: TradeNum: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetTradeOpponentName"]; ARGUMENT -&gt; position 1 TradeNum; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `TradeNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 TradeNum; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetTradeOpponentName(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetTradeOpponentName"]`
- `ARGUMENT -> position 1 TradeNum; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetTradeOpponentName`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetTradeOpponentName(tradeNumber: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponentName(tradeNumber: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponentName(tradeNumber: Int32)`
- `RESULT -> new InjectionValue(bridge.GetTradeOpponentName(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetTradeOpponentName(Arg(0)));`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-istrade"></a>
### `UO.IsTrade`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IsTrade() -> Variant
```

**Описание**

UO.IsTrade — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["IsTrade"]; BRIDGE CONTRACT -&gt; IApiBridge.IsTrade.


**Пример Yoko Script**

```vb
VAR success = UO.IsTrade()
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
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["IsTrade"]`
- `BRIDGE CONTRACT -> IApiBridge.IsTrade`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.IsTrade()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTrade()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTrade()`
- `RESULT -> new InjectionValue(bridge.IsTrade())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.IsTrade());`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-sendshopreply"></a>
### `UO.SendShopReply`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SendShopReply(reply: Variant)
```

**Описание**

UO.SendShopReply — command, зареєстрований поточним runtime InjectionScript. Параметри: reply: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.SendShopReply; ARGUMENT CONTRACT -&gt; position 1 reply; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.SendShopReply(reply: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `reply` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 reply; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
UO.SendShopReply(1)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.SendShopReply`
- `ARGUMENT CONTRACT -> position 1 reply; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.SendShopReply(reply: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SendShopReply(reply: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendShopReply(reply: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendShopReply(reply: String)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-shop"></a>
### `UO.Shop`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Shop()
```

**Описание**

UO.Shop — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["Shop"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.


**Пример Yoko Script**

```vb
UO.Shop()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["Shop"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-tradecheck"></a>
### `UO.TradeCheck`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.TradeCheck(TradeNum: Variant, Num: Variant) -> Variant
UO.TradeCheck(windowIndex: Variant) -> Integer
UO.TradeCheck(windowIndex: Variant, checkbox: Variant, stateValue: Variant) -> Integer
```

**Описание**

UO.TradeCheck — function, зареєстрований поточним runtime InjectionScript. Параметри: windowIndex: Variant, checkbox: Variant, stateValue: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.TradeCheck; ARGUMENT CONTRACT -&gt; position 1 windowIndex; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 checkbox; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `windowIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 windowIndex; consumed by the registered native delegate in its declared positional order as Variant |
| `checkbox` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 Num; read by Arg |
| `stateValue` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 3 stateValue; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.TradeCheck(1, 1, all)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.TradeCheck`
- `ARGUMENT CONTRACT -> position 1 windowIndex; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.TradeCheck(windowIndex: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.TradeCheck(windowIndex: Int32, checkbox: Int32, state: Int32, setState: Boolean)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCheck(windowIndex: Int32, checkbox: Int32, state: Int32, setState: Boolean)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCheck(windowIndex: Int32, checkbox: Int32, state: Int32, setState: Boolean)`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["TradeCheck"]`
- `ARGUMENT -> position 1 TradeNum; read by Arg`
- `ARGUMENT -> position 2 Num; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.TradeCheck`
- `RESULT -> new InjectionValue(bridge.TradeCheck(Arg(0), Arg(1), 0, false))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.TradeCheck(Arg(0), Arg(1), 0, false));`
- `ARGUMENT CONTRACT -> position 2 checkbox; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 3 stateValue; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.TradeCheck(windowIndex: InjectionValue, checkbox: InjectionValue, stateValue: InjectionValue)`

</details>

---

<a id="api-uo-tradecontainer"></a>
### `UO.TradeContainer`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.TradeContainer(windowIndex: Variant) -> String
```

**Описание**

UO.TradeContainer — function, зареєстрований поточним runtime InjectionScript. Параметри: windowIndex: Variant. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.TradeContainer; ARGUMENT CONTRACT -&gt; position 1 windowIndex; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.TradeContainer(windowIndex: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `windowIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 windowIndex; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR text = UO.TradeContainer(1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.TradeContainer`
- `ARGUMENT CONTRACT -> position 1 windowIndex; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.TradeContainer(windowIndex: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.TradeContainer(windowIndex: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeContainer(windowIndex: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeContainer(windowIndex: Int32)`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-tradecount"></a>
### `UO.TradeCount`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.TradeCount() -> Integer
```

**Описание**

UO.TradeCount — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.TradeCount; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.TradeCount(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.TradeCount().


**Пример Yoko Script**

```vb
VAR value = UO.TradeCount()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.TradeCount`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.TradeCount()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.TradeCount()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCount()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCount()`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-tradename"></a>
### `UO.TradeName`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.TradeName(windowIndex: Variant) -> String
```

**Описание**

UO.TradeName — function, зареєстрований поточним runtime InjectionScript. Параметри: windowIndex: Variant. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.TradeName; ARGUMENT CONTRACT -&gt; position 1 windowIndex; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.TradeName(windowIndex: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `windowIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 windowIndex; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR text = UO.TradeName(1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.TradeName`
- `ARGUMENT CONTRACT -> position 1 windowIndex; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.TradeName(windowIndex: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.TradeName(windowIndex: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeName(windowIndex: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeName(windowIndex: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-tradeopponent"></a>
### `UO.TradeOpponent`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.TradeOpponent(windowIndex: Variant) -> String
```

**Описание**

UO.TradeOpponent — function, зареєстрований поточним runtime InjectionScript. Параметри: windowIndex: Variant. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.TradeOpponent; ARGUMENT CONTRACT -&gt; position 1 windowIndex; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.TradeOpponent(windowIndex: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `windowIndex` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 windowIndex; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR text = UO.TradeOpponent(1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.TradeOpponent`
- `ARGUMENT CONTRACT -> position 1 windowIndex; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.TradeOpponent(windowIndex: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.TradeOpponent(windowIndex: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeOpponent(windowIndex: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeOpponent(windowIndex: Int32)`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-vendormenu"></a>
### `UO.VendorMenu`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.VendorMenu(menu: Variant, choice: Variant)
UO.VendorMenu(vendor: Variant)
```

**Описание**

UO.VendorMenu — command, зареєстрований поточним runtime InjectionScript. Параметри: menu: Variant, choice: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["VendorMenu"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `menu` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 vendor: consumed by the VendorMenu branch |
| `choice` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 choice: consumed by the VendorMenu branch |

**Пример Yoko Script**

```vb
UO.VendorMenu(1, 1)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["VendorMenu"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 vendor: consumed by the VendorMenu branch`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT -> position 1 menu: consumed by the VendorMenu branch`
- `ARGUMENT -> position 2 choice: consumed by the VendorMenu branch`

</details>

---

