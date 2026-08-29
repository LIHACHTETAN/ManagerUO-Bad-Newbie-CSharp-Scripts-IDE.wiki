# Runtime API — Поиск персонажей

**Категория Runtime:** Пошук персонажів · **Элементов:** 1

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Поиск маршрута](Runtime-API-25-Pathfinding) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Поиск предметов →](Runtime-API-27-Item-Search)

## Команды раздела

- [`UO.FindMobile`](#api-uo-findmobile) — `Function`

<a id="api-uo-findmobile"></a>
### `UO.FindMobile`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.FindMobile() -> Integer
UO.FindMobile(stateFilter: Variant) -> Integer
UO.FindMobile(stateFilter: Variant, rangeFilter: Variant) -> Integer
UO.FindMobile(stateFilter: Variant, rangeFilter: Variant, verticalFilter: Variant) -> Integer
UO.FindMobile(stateFilter: Variant, rangeFilter: Variant, verticalFilter: Variant, directionFilter: Variant, kindFilter: Variant) -> Integer
UO.FindMobile(stateFilter: Variant, rangeFilter: Variant, verticalFilter: Variant, directionOrKind: Variant) -> Integer
```

**Описание**

UO.FindMobile — function, зареєстрований поточним runtime InjectionScript. Параметри: stateFilter: Variant, rangeFilter: Variant, verticalFilter: Variant, directionFilter: Variant, kindFilter: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.&lt;Register&gt;b__29_9; SEARCH -&gt; World.Mobiles with five composable filters; ARGUMENT -&gt; position 1 stateFilter: mobile state selector.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `stateFilter` | `Variant` | нет | — | all \| alive \| dead \| near \| medium \| far \| above \| below \| north \| south \| east \| west \| human \| npc \| mob; combine supported filters with \| | ARGUMENT CONTRACT -&gt; position 1 stateFilter; consumed by the registered native delegate in its declared positional order as Variant |
| `rangeFilter` | `Variant` | нет | — | all \| alive \| dead \| near \| medium \| far \| above \| below \| north \| south \| east \| west \| human \| npc \| mob; combine supported filters with \| | ARGUMENT CONTRACT -&gt; position 2 rangeFilter; consumed by the registered native delegate in its declared positional order as Variant |
| `verticalFilter` | `Variant` | нет | — | all \| alive \| dead \| near \| medium \| far \| above \| below \| north \| south \| east \| west \| human \| npc \| mob; combine supported filters with \| | ARGUMENT CONTRACT -&gt; position 3 verticalFilter; consumed by the registered native delegate in its declared positional order as Variant |
| `directionFilter` | `Variant` | нет | — | all \| alive \| dead \| near \| medium \| far \| above \| below \| north \| south \| east \| west \| human \| npc \| mob; combine supported filters with \| | ARGUMENT -&gt; position 4 directionOrKind: direction or mobile-kind selector |
| `kindFilter` | `Variant` | нет | — | all \| alive \| dead \| near \| medium \| far \| above \| below \| north \| south \| east \| west \| human \| npc \| mob; combine supported filters with \| | ARGUMENT -&gt; position 5 kindFilter: human, npc, mob or all |

**Пример Yoko Script**

```vb
VAR serial = UO.FindMobile(all, -1, all, all, all)
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.FindMobile`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.FindMobile()`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`
- `ARGUMENT CONTRACT -> position 1 stateFilter; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.FindMobile(stateFilter: InjectionValue)`
- `ARGUMENT CONTRACT -> position 2 rangeFilter; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.FindMobile(stateFilter: InjectionValue, rangeFilter: InjectionValue)`
- `ARGUMENT CONTRACT -> position 3 verticalFilter; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.FindMobile(stateFilter: InjectionValue, rangeFilter: InjectionValue, verticalFilter: InjectionValue)`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.<Register>b__29_8`
- `SEARCH -> World.Mobiles with four composable filters`
- `ARGUMENT -> position 1 stateFilter: mobile state selector`
- `ARGUMENT -> position 2 rangeFilter: distance selector`
- `ARGUMENT -> position 3 verticalFilter: relative Z selector`
- `ARGUMENT -> position 4 directionOrKind: direction or mobile-kind selector`
- `RESULT -> serial of the first matching mobile, or 0 when none matches`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.FindMobile(stateFilter: InjectionValue, rangeFilter: InjectionValue, verticalFilter: InjectionValue, directionOrKind: InjectionValue)`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.<Register>b__29_9`
- `SEARCH -> World.Mobiles with five composable filters`
- `ARGUMENT -> position 4 directionFilter: compass direction selector`
- `ARGUMENT -> position 5 kindFilter: human, npc, mob or all`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.FindMobile(stateFilter: InjectionValue, rangeFilter: InjectionValue, verticalFilter: InjectionValue, directionFilter: InjectionValue, kindFilter: InjectionValue)`

</details>

---

