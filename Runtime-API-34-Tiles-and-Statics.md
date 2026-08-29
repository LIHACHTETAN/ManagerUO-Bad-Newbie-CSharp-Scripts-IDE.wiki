# Runtime API — Тайлы и статика

**Категория Runtime:** Тайли й статика · **Элементов:** 36

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Списки и глобальные значения](Runtime-API-33-Lists-and-Globals) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Торговля и продавцы →](Runtime-API-35-Trade-and-Vendors)

## Команды раздела

- [`GetLandscapeTile`](#api-getlandscapetile) — `Function`
- [`GetLandTileAt`](#api-getlandtileat) — `Function`
- [`GetLandTileData`](#api-getlandtiledata) — `Function`
- [`GetStaticArt`](#api-getstaticart) — `Function`
- [`GetStaticTileAt`](#api-getstatictileat) — `Function`
- [`GetStaticTileData`](#api-getstatictiledata) — `Function`
- [`GetStaticTiles`](#api-getstatictiles) — `Function`
- [`GetTileFlags`](#api-gettileflags) — `Function`
- [`GetTileHeight`](#api-gettileheight) — `Function`
- [`GetTileName`](#api-gettilename) — `Function`
- [`GetTileXYM`](#api-gettilexym) — `Function`
- [`GetUserStatic`](#api-getuserstatic) — `Function`
- [`GetUserStatics`](#api-getuserstatics) — `Function`
- [`UO.AddUserStatic`](#api-uo-adduserstatic) — `Function`
- [`UO.ClearUserStatics`](#api-uo-clearuserstatics) — `Function`
- [`UO.GetLandscapeTile`](#api-uo-getlandscapetile) — `Function`
- [`UO.GetLandTileAt`](#api-uo-getlandtileat) — `Function`
- [`UO.GetLandTileData`](#api-uo-getlandtiledata) — `Function`
- [`UO.GetStaticArt`](#api-uo-getstaticart) — `Function`
- [`UO.GetStaticTileAt`](#api-uo-getstatictileat) — `Function`
- [`UO.GetStaticTileData`](#api-uo-getstatictiledata) — `Function`
- [`UO.GetStaticTiles`](#api-uo-getstatictiles) — `Function`
- [`UO.GetTileFlags`](#api-uo-gettileflags) — `Function`
- [`UO.GetTileHeight`](#api-uo-gettileheight) — `Function`
- [`UO.GetTileName`](#api-uo-gettilename) — `Function`
- [`UO.GetTileXYM`](#api-uo-gettilexym) — `Function`
- [`UO.GetUserStatic`](#api-uo-getuserstatic) — `Function`
- [`UO.GetUserStatics`](#api-uo-getuserstatics) — `Function`
- [`UO.InfoTile`](#api-uo-infotile) — `Command`
- [`UO.IsMineTile`](#api-uo-isminetile) — `Function`
- [`UO.IsTreeTile`](#api-uo-istreetile) — `Function`
- [`UO.IsWaterTile`](#api-uo-iswatertile) — `Function`
- [`UO.LastTile`](#api-uo-lasttile) — `Function`
- [`UO.PrivateGetTile`](#api-uo-privategettile) — `Function`
- [`UO.ReadStaticsXY`](#api-uo-readstaticsxy) — `Function`
- [`UO.UserStaticExists`](#api-uo-userstaticexists) — `Function`

<a id="api-getlandscapetile"></a>
### `GetLandscapeTile`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetLandscapeTile(x: Variant, y: Variant, map: Variant) -> Variant
```

**Описание**

GetLandscapeTile — function, зареєстрований поточним runtime InjectionScript. Параметри: x: Variant, y: Variant, map: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `x` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant |
| `y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant |
| `map` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 3 map; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetLandscapeTile(UO.GetX(self), UO.GetY(self), 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `ARGUMENT CONTRACT -> position 1 x; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 y; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 3 map; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetLandscapeTile(x: InjectionValue, y: InjectionValue, map: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetLandscapeTile(x: Int32, y: Int32, map: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile(x: Int32, y: Int32, map: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile(x: Int32, y: Int32, map: Int32)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-getlandtileat"></a>
### `GetLandTileAt`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetLandTileAt(x: Variant, y: Variant) -> Variant
GetLandTileAt(x: Variant, y: Variant, map: Variant) -> Variant
```

**Описание**

GetLandTileAt — function, зареєстрований поточним runtime InjectionScript. Параметри: x: Variant, y: Variant, map: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `x` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant |
| `y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant |
| `map` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 3 map; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetLandTileAt(UO.GetX(self), UO.GetY(self), 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `ARGUMENT CONTRACT -> position 1 x; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 y; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetLandTileAt(x: InjectionValue, y: InjectionValue)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`
- `ARGUMENT CONTRACT -> position 3 map; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetLandTileAt(x: InjectionValue, y: InjectionValue, map: InjectionValue)`

</details>

---

<a id="api-getlandtiledata"></a>
### `GetLandTileData`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetLandTileData(Tile: Variant) -> Variant
```

**Описание**

GetLandTileData — function, зареєстрований поточним runtime InjectionScript. Параметри: Tile: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetLandTileData"]; ARGUMENT -&gt; position 1 Tile; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Tile` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 1 Tile; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetLandTileData(0x0F43)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetLandTileData"]`
- `ARGUMENT -> position 1 Tile; read by Arg`
- `CALL -> InjectionApiUO.BuildTileData`
- `RESULT -> BuildTileData(0, Arg(0))`
- `BRANCH LOGIC -> return BuildTileData(0, Arg(0));`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-getstaticart"></a>
### `GetStaticArt`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetStaticArt(ObjType: Variant, Hue: Variant) -> Variant
```

**Описание**

GetStaticArt — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjType: Variant, Hue: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetStaticArt"]; ARGUMENT -&gt; position 1 ObjType; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjType` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 1 ObjType; read by Arg |
| `Hue` | `Variant` | да | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT -&gt; position 2 Hue; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetStaticArt(0x0F43, -1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetStaticArt"]`
- `ARGUMENT -> position 1 ObjType; read by Arg`
- `ARGUMENT -> position 2 Hue; read by Arg`
- `RESULT -> new InjectionValue(new[] { new InjectionValue(Arg(0)), new InjectionValue(Arg(1)) })`
- `BRANCH LOGIC -> return new InjectionValue(new[] { new InjectionValue(Arg(0)), new InjectionValue(Arg(1)) });`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-getstatictileat"></a>
### `GetStaticTileAt`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetStaticTileAt(x: Variant, y: Variant, index: Variant) -> Variant
GetStaticTileAt(x: Variant, y: Variant, map: Variant, index: Variant) -> Variant
```

**Описание**

GetStaticTileAt — function, зареєстрований поточним runtime InjectionScript. Параметри: x: Variant, y: Variant, map: Variant, index: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `x` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant |
| `y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant |
| `map` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 3 index; consumed by the registered native delegate in its declared positional order as Variant |
| `index` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 4 index; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetStaticTileAt(UO.GetX(self), UO.GetY(self), 1, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `ARGUMENT CONTRACT -> position 1 x; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 y; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 3 index; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt(x: InjectionValue, y: InjectionValue, index: InjectionValue)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`
- `ARGUMENT CONTRACT -> position 3 map; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 4 index; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt(x: InjectionValue, y: InjectionValue, map: InjectionValue, index: InjectionValue)`

</details>

---

<a id="api-getstatictiledata"></a>
### `GetStaticTileData`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetStaticTileData(Tile: Variant) -> Variant
```

**Описание**

GetStaticTileData — function, зареєстрований поточним runtime InjectionScript. Параметри: Tile: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetStaticTileData"]; ARGUMENT -&gt; position 1 Tile; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Tile` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 1 Tile; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetStaticTileData(0x0F43)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetStaticTileData"]`
- `ARGUMENT -> position 1 Tile; read by Arg`
- `CALL -> InjectionApiUO.BuildTileData`
- `RESULT -> BuildTileData(1, Arg(0))`
- `BRANCH LOGIC -> return BuildTileData(1, Arg(0));`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-getstatictiles"></a>
### `GetStaticTiles`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetStaticTiles(x: Variant, y: Variant, map: Variant) -> Variant
```

**Описание**

GetStaticTiles — function, зареєстрований поточним runtime InjectionScript. Параметри: x: Variant, y: Variant, map: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `x` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant |
| `y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant |
| `map` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 3 map; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetStaticTiles(UO.GetX(self), UO.GetY(self), 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `ARGUMENT CONTRACT -> position 1 x; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 y; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 3 map; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetStaticTiles(x: InjectionValue, y: InjectionValue, map: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetStaticTiles(x: Int32, y: Int32, map: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles(x: Int32, y: Int32, map: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles(x: Int32, y: Int32, map: Int32)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-gettileflags"></a>
### `GetTileFlags`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetTileFlags(group: Variant, tileId: Variant) -> Variant
```

**Описание**

GetTileFlags — function, зареєстрований поточним runtime InjectionScript. Параметри: group: Variant, tileId: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 group; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 tileId; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `group` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 group; consumed by the registered native delegate in its declared positional order as Variant |
| `tileId` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 2 tileId; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetTileFlags(1, self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `ARGUMENT CONTRACT -> position 1 group; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 tileId; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetTileFlags(group: InjectionValue, tileId: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetTileFlags(group: Int32, tileId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileFlags(group: Int32, tileId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileFlags(group: Int32, tileId: Int32)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-gettileheight"></a>
### `GetTileHeight`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetTileHeight(group: Variant, tileId: Variant) -> Integer
```

**Описание**

GetTileHeight — function, зареєстрований поточним runtime InjectionScript. Параметри: group: Variant, tileId: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 group; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 tileId; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `group` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 group; consumed by the registered native delegate in its declared positional order as Variant |
| `tileId` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 2 tileId; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetTileHeight(1, self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `ARGUMENT CONTRACT -> position 1 group; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 tileId; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetTileHeight(group: InjectionValue, tileId: InjectionValue)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-gettilename"></a>
### `GetTileName`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetTileName(group: Variant, tileId: Variant) -> String
```

**Описание**

GetTileName — function, зареєстрований поточним runtime InjectionScript. Параметри: group: Variant, tileId: Variant. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 group; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 tileId; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `group` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 group; consumed by the registered native delegate in its declared positional order as Variant |
| `tileId` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 2 tileId; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR text = UO.GetTileName(1, self)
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
- `ARGUMENT CONTRACT -> position 1 group; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 tileId; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetTileName(group: InjectionValue, tileId: InjectionValue)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-gettilexym"></a>
### `GetTileXYM`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetTileXYM(x: Variant, y: Variant, map: Variant, tileStart: Variant, tileEnd: Variant, uoPath: Variant) -> Variant
```

**Описание**

GetTileXYM — function, зареєстрований поточним runtime InjectionScript. Параметри: x: Variant, y: Variant, map: Variant, tileStart: Variant, tileEnd: Variant, uoPath: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `x` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant |
| `y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant |
| `map` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 3 map; consumed by the registered native delegate in its declared positional order as Variant |
| `tileStart` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT CONTRACT -&gt; position 4 tileStart; consumed by the registered native delegate in its declared positional order as Variant |
| `tileEnd` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT CONTRACT -&gt; position 5 tileEnd; consumed by the registered native delegate in its declared positional order as Variant |
| `uoPath` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 6 uoPath; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetTileXYM(UO.GetX(self), UO.GetY(self), 1, 0x0F43, 0x0F43, 'script.sc')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `ARGUMENT CONTRACT -> position 1 x; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 y; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 3 map; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 4 tileStart; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 5 tileEnd; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 6 uoPath; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetTileXYM(x: InjectionValue, y: InjectionValue, map: InjectionValue, tileStart: InjectionValue, tileEnd: InjectionValue, uoPath: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetTileXYM(x: Int32, y: Int32, map: Int32, tileStart: Int32, tileEnd: Int32, uoPath: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileXYM(x: Int32, y: Int32, map: Int32, tileStart: Int32, tileEnd: Int32, uoPath: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileXYM(x: Int32, y: Int32, map: Int32, tileStart: Int32, tileEnd: Int32, uoPath: String)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-getuserstatic"></a>
### `GetUserStatic`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetUserStatic(id: Variant) -> String
```

**Описание**

GetUserStatic — function, зареєстрований поточним runtime InjectionScript. Параметри: id: Variant. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetUserStatic(id: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR text = UO.GetUserStatic(self)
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
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetUserStatic(id: InjectionValue)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-getuserstatics"></a>
### `GetUserStatics`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetUserStatics() -> Variant
```

**Описание**

GetUserStatics — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetUserStatics(); DATA -&gt; ClassicUO loaded map, land, static and dynamic world-tile data.


**Пример Yoko Script**

```vb
VAR value = UO.GetUserStatics()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetUserStatics()`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-adduserstatic"></a>
### `UO.AddUserStatic`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.AddUserStatic(graphic: Variant, x: Variant, y: Variant, z: Variant, hue: Variant, map: Variant) -> Integer
UO.AddUserStatic(StaticItem: Variant, WorldNum: Variant) -> Variant
```

**Описание**

UO.AddUserStatic — function, зареєстрований поточним runtime InjectionScript. Параметри: graphic: Variant, x: Variant, y: Variant, z: Variant, hue: Variant, map: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.&lt;Register&gt;b__29_16; STATE -&gt; Yoko user-static store; BRIDGE CONTRACT -&gt; IApiBridge.AddUserStatic.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `graphic` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 1 StaticItem; read by Text |
| `x` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 WorldNum; read by Arg |
| `y` | `Variant` | нет | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 3 y: world Y coordinate |
| `z` | `Variant` | нет | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 4 z: world elevation |
| `hue` | `Variant` | нет | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT -&gt; position 5 hue: static hue or -1 for default |
| `map` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 6 map: world/facet number |

**Пример Yoko Script**

```vb
VAR value = UO.AddUserStatic(0x0F43, UO.GetX(self), UO.GetY(self), UO.GetZ(self), -1, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["AddUserStatic"]`
- `ARGUMENT -> position 1 StaticItem; read by Text`
- `ARGUMENT -> position 1 StaticItem; read by arguments[]`
- `ARGUMENT -> position 2 WorldNum; read by Arg`
- `ARGUMENT -> position 2 WorldNum; read by Text`
- `STATE -> InjectionApiState.NextUserStaticId`
- `STATE -> InjectionApiState.UserStatics`
- `BRIDGE CONTRACT -> IApiBridge.GetX`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetX(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetY`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetY(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetZ`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetZ(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `BRIDGE CONTRACT -> IApiBridge.WorldNumber`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.WorldNumber: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_WorldNumber()`
- `CALL -> InjectionApiUO.AddUserStatic`
- `RESULT -> new InjectionValue(legacyId)`
- `RESULT -> new InjectionValue(AddUserStatic(graphic, bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self), 0, map))`
- `RESULT -> new InjectionValue(AddUserStatic( NumberConversions.ToInt(item[0]), NumberConversions.ToInt(item[1]), NumberConversions.ToInt(item[2]), NumberConversions.ToInt(item[3]), item.Length > 4 ? NumberConversions.ToInt(item[4]) : 0, map))`
- `BRANCH LOGIC -> { int map = Arg(1, bridge.WorldNumber); if (arguments[0].Kind != InjectionValueKind.Array) { int graphic = 0; if (arguments[0].Kind == InjectionValueKind.String && !NumberConversions.TryStr2Int(arguments[0].String, out graphic)) { int legacyId = state.NextUserStaticId++; state.UserStatics[legacyId] = Text(0) + "|" + Text(1); return new InjectionValue(legacyId); } graphic = arguments[0].Kind == InjectionValueKind.S...`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.AddUserStatic(id: Int32, graphic: Int32, x: Int32, y: Int32, z: Int32, hue: Int32, map: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddUserStatic(id: Int32, graphic: Int32, x: Int32, y: Int32, z: Int32, hue: Int32, map: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddUserStatic(id: Int32, graphic: Int32, x: Int32, y: Int32, z: Int32, hue: Int32, map: Int32)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.<Register>b__29_16`
- `STATE -> Yoko user-static store`
- `BRIDGE CONTRACT -> IApiBridge.AddUserStatic`
- `ARGUMENT -> position 1 graphic: static tile graphic ID`
- `ARGUMENT -> position 2 x: world X coordinate`
- `ARGUMENT -> position 3 y: world Y coordinate`
- `ARGUMENT -> position 4 z: world elevation`
- `ARGUMENT -> position 5 hue: static hue or -1 for default`
- `ARGUMENT -> position 6 map: world/facet number`
- `RESULT -> generated user-static identifier`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.AddUserStatic(graphic: Int32, x: Int32, y: Int32, z: Int32, hue: Int32, map: Int32)`

</details>

---

<a id="api-uo-clearuserstatics"></a>
### `UO.ClearUserStatics`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ClearUserStatics() -> Variant
```

**Описание**

UO.ClearUserStatics — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ClearUserStatics"]; STATE -&gt; InjectionApiState.UserStatics.


**Пример Yoko Script**

```vb
VAR value = UO.ClearUserStatics()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ClearUserStatics"]`
- `STATE -> InjectionApiState.UserStatics`
- `BRIDGE CONTRACT -> IApiBridge.ClearUserStatics`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ClearUserStatics()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearUserStatics()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearUserStatics()`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> state.UserStatics.Clear(); bridge.ClearUserStatics(); return InjectionValue.Unit;`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-getlandscapetile"></a>
### `UO.GetLandscapeTile`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetLandscapeTile(x: Variant, y: Variant, map: Variant) -> Variant
```

**Описание**

GetLandscapeTile — function, зареєстрований поточним runtime InjectionScript. Параметри: x: Variant, y: Variant, map: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `x` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant |
| `y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant |
| `map` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 3 map; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetLandscapeTile(UO.GetX(self), UO.GetY(self), 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetLandscapeTile`
- `ARGUMENT CONTRACT -> position 1 x; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 y; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 3 map; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetLandscapeTile(x: InjectionValue, y: InjectionValue, map: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetLandscapeTile(x: Int32, y: Int32, map: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile(x: Int32, y: Int32, map: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile(x: Int32, y: Int32, map: Int32)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-getlandtileat"></a>
### `UO.GetLandTileAt`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetLandTileAt(x: Variant, y: Variant) -> Variant
UO.GetLandTileAt(x: Variant, y: Variant, map: Variant) -> Variant
```

**Описание**

GetLandTileAt — function, зареєстрований поточним runtime InjectionScript. Параметри: x: Variant, y: Variant, map: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `x` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant |
| `y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant |
| `map` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 3 map; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetLandTileAt(UO.GetX(self), UO.GetY(self), 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetLandTileAt`
- `ARGUMENT CONTRACT -> position 1 x; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 y; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetLandTileAt(x: InjectionValue, y: InjectionValue)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`
- `ARGUMENT CONTRACT -> position 3 map; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetLandTileAt(x: InjectionValue, y: InjectionValue, map: InjectionValue)`

</details>

---

<a id="api-uo-getlandtiledata"></a>
### `UO.GetLandTileData`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetLandTileData(Tile: Variant) -> Variant
```

**Описание**

GetLandTileData — function, зареєстрований поточним runtime InjectionScript. Параметри: Tile: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetLandTileData"]; ARGUMENT -&gt; position 1 Tile; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Tile` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 1 Tile; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetLandTileData(0x0F43)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetLandTileData"]`
- `ARGUMENT -> position 1 Tile; read by Arg`
- `CALL -> InjectionApiUO.BuildTileData`
- `RESULT -> BuildTileData(0, Arg(0))`
- `BRANCH LOGIC -> return BuildTileData(0, Arg(0));`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-getstaticart"></a>
### `UO.GetStaticArt`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetStaticArt(ObjType: Variant, Hue: Variant) -> Variant
```

**Описание**

GetStaticArt — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjType: Variant, Hue: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetStaticArt"]; ARGUMENT -&gt; position 1 ObjType; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjType` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 1 ObjType; read by Arg |
| `Hue` | `Variant` | да | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT -&gt; position 2 Hue; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetStaticArt(0x0F43, -1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetStaticArt"]`
- `ARGUMENT -> position 1 ObjType; read by Arg`
- `ARGUMENT -> position 2 Hue; read by Arg`
- `RESULT -> new InjectionValue(new[] { new InjectionValue(Arg(0)), new InjectionValue(Arg(1)) })`
- `BRANCH LOGIC -> return new InjectionValue(new[] { new InjectionValue(Arg(0)), new InjectionValue(Arg(1)) });`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-getstatictileat"></a>
### `UO.GetStaticTileAt`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetStaticTileAt(x: Variant, y: Variant, index: Variant) -> Variant
UO.GetStaticTileAt(x: Variant, y: Variant, map: Variant, index: Variant) -> Variant
```

**Описание**

GetStaticTileAt — function, зареєстрований поточним runtime InjectionScript. Параметри: x: Variant, y: Variant, map: Variant, index: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `x` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant |
| `y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant |
| `map` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 3 index; consumed by the registered native delegate in its declared positional order as Variant |
| `index` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 4 index; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetStaticTileAt(UO.GetX(self), UO.GetY(self), 1, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`
- `ARGUMENT CONTRACT -> position 1 x; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 y; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 3 index; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt(x: InjectionValue, y: InjectionValue, index: InjectionValue)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`
- `ARGUMENT CONTRACT -> position 3 map; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 4 index; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt(x: InjectionValue, y: InjectionValue, map: InjectionValue, index: InjectionValue)`

</details>

---

<a id="api-uo-getstatictiledata"></a>
### `UO.GetStaticTileData`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetStaticTileData(Tile: Variant) -> Variant
```

**Описание**

GetStaticTileData — function, зареєстрований поточним runtime InjectionScript. Параметри: Tile: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetStaticTileData"]; ARGUMENT -&gt; position 1 Tile; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Tile` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 1 Tile; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetStaticTileData(0x0F43)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetStaticTileData"]`
- `ARGUMENT -> position 1 Tile; read by Arg`
- `CALL -> InjectionApiUO.BuildTileData`
- `RESULT -> BuildTileData(1, Arg(0))`
- `BRANCH LOGIC -> return BuildTileData(1, Arg(0));`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-getstatictiles"></a>
### `UO.GetStaticTiles`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetStaticTiles(x: Variant, y: Variant, map: Variant) -> Variant
```

**Описание**

GetStaticTiles — function, зареєстрований поточним runtime InjectionScript. Параметри: x: Variant, y: Variant, map: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `x` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant |
| `y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant |
| `map` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 3 map; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetStaticTiles(UO.GetX(self), UO.GetY(self), 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetStaticTiles`
- `ARGUMENT CONTRACT -> position 1 x; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 y; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 3 map; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetStaticTiles(x: InjectionValue, y: InjectionValue, map: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetStaticTiles(x: Int32, y: Int32, map: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles(x: Int32, y: Int32, map: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles(x: Int32, y: Int32, map: Int32)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-gettileflags"></a>
### `UO.GetTileFlags`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetTileFlags(group: Variant, tileId: Variant) -> Variant
```

**Описание**

GetTileFlags — function, зареєстрований поточним runtime InjectionScript. Параметри: group: Variant, tileId: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 group; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 tileId; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `group` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 group; consumed by the registered native delegate in its declared positional order as Variant |
| `tileId` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 2 tileId; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetTileFlags(1, self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetTileFlags`
- `ARGUMENT CONTRACT -> position 1 group; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 tileId; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetTileFlags(group: InjectionValue, tileId: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetTileFlags(group: Int32, tileId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileFlags(group: Int32, tileId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileFlags(group: Int32, tileId: Int32)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-gettileheight"></a>
### `UO.GetTileHeight`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetTileHeight(group: Variant, tileId: Variant) -> Integer
```

**Описание**

GetTileHeight — function, зареєстрований поточним runtime InjectionScript. Параметри: group: Variant, tileId: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 group; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 tileId; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `group` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 group; consumed by the registered native delegate in its declared positional order as Variant |
| `tileId` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 2 tileId; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetTileHeight(1, self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetTileHeight`
- `ARGUMENT CONTRACT -> position 1 group; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 tileId; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetTileHeight(group: InjectionValue, tileId: InjectionValue)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-gettilename"></a>
### `UO.GetTileName`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetTileName(group: Variant, tileId: Variant) -> String
```

**Описание**

GetTileName — function, зареєстрований поточним runtime InjectionScript. Параметри: group: Variant, tileId: Variant. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 group; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 tileId; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `group` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 group; consumed by the registered native delegate in its declared positional order as Variant |
| `tileId` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 2 tileId; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR text = UO.GetTileName(1, self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetTileName`
- `ARGUMENT CONTRACT -> position 1 group; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 tileId; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetTileName(group: InjectionValue, tileId: InjectionValue)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-gettilexym"></a>
### `UO.GetTileXYM`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetTileXYM(x: Variant, y: Variant, map: Variant, tileStart: Variant, tileEnd: Variant, uoPath: Variant) -> Variant
```

**Описание**

GetTileXYM — function, зареєстрований поточним runtime InjectionScript. Параметри: x: Variant, y: Variant, map: Variant, tileStart: Variant, tileEnd: Variant, uoPath: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `x` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant |
| `y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant |
| `map` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 3 map; consumed by the registered native delegate in its declared positional order as Variant |
| `tileStart` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT CONTRACT -&gt; position 4 tileStart; consumed by the registered native delegate in its declared positional order as Variant |
| `tileEnd` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT CONTRACT -&gt; position 5 tileEnd; consumed by the registered native delegate in its declared positional order as Variant |
| `uoPath` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 6 uoPath; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetTileXYM(UO.GetX(self), UO.GetY(self), 1, 0x0F43, 0x0F43, 'script.sc')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetTileXYM`
- `ARGUMENT CONTRACT -> position 1 x; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 y; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 3 map; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 4 tileStart; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 5 tileEnd; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 6 uoPath; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetTileXYM(x: InjectionValue, y: InjectionValue, map: InjectionValue, tileStart: InjectionValue, tileEnd: InjectionValue, uoPath: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetTileXYM(x: Int32, y: Int32, map: Int32, tileStart: Int32, tileEnd: Int32, uoPath: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileXYM(x: Int32, y: Int32, map: Int32, tileStart: Int32, tileEnd: Int32, uoPath: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileXYM(x: Int32, y: Int32, map: Int32, tileStart: Int32, tileEnd: Int32, uoPath: String)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-getuserstatic"></a>
### `UO.GetUserStatic`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetUserStatic(id: Variant) -> String
```

**Описание**

GetUserStatic — function, зареєстрований поточним runtime InjectionScript. Параметри: id: Variant. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetUserStatic(id: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR text = UO.GetUserStatic(self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetUserStatic`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetUserStatic(id: InjectionValue)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-getuserstatics"></a>
### `UO.GetUserStatics`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetUserStatics() -> Variant
```

**Описание**

GetUserStatics — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetUserStatics(); DATA -&gt; ClassicUO loaded map, land, static and dynamic world-tile data.


**Пример Yoko Script**

```vb
VAR value = UO.GetUserStatics()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetUserStatics`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetUserStatics()`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-infotile"></a>
### `UO.InfoTile`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.InfoTile()
UO.InfoTile(x: Variant)
UO.InfoTile(x: Variant, y: Variant)
```

**Описание**

UO.InfoTile — command, зареєстрований поточним runtime InjectionScript. Параметри: x: Variant, y: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["InfoTile"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `x` | `Variant` | нет | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 x: consumed by the InfoTile branch |
| `y` | `Variant` | нет | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 y: consumed by the InfoTile branch |

**Пример Yoko Script**

```vb
UO.InfoTile(UO.GetX(self), UO.GetY(self))
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["InfoTile"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`
- `ARGUMENT -> position 1 x: consumed by the InfoTile branch`
- `ARGUMENT -> position 2 y: consumed by the InfoTile branch`

</details>

---

<a id="api-uo-isminetile"></a>
### `UO.IsMineTile`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IsMineTile(x: Variant, y: Variant) -> Integer
```

**Описание**

UO.IsMineTile — function, зареєстрований поточним runtime InjectionScript. Параметри: x: Variant, y: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.IsMineTile; ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `x` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant |
| `y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR success = UO.IsMineTile(UO.GetX(self), UO.GetY(self))
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.IsMineTile`
- `ARGUMENT CONTRACT -> position 1 x; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 y; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.IsMineTile(x: InjectionValue, y: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.IsMineTile(x: Int32, y: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMineTile(x: Int32, y: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMineTile(x: Int32, y: Int32)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-istreetile"></a>
### `UO.IsTreeTile`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IsTreeTile(x: Variant, y: Variant) -> Integer
```

**Описание**

UO.IsTreeTile — function, зареєстрований поточним runtime InjectionScript. Параметри: x: Variant, y: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.IsTreeTile; ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `x` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant |
| `y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR success = UO.IsTreeTile(UO.GetX(self), UO.GetY(self))
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.IsTreeTile`
- `ARGUMENT CONTRACT -> position 1 x; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 y; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.IsTreeTile(x: InjectionValue, y: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.IsTreeTile(x: Int32, y: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTreeTile(x: Int32, y: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTreeTile(x: Int32, y: Int32)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-iswatertile"></a>
### `UO.IsWaterTile`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IsWaterTile(x: Variant, y: Variant) -> Integer
```

**Описание**

UO.IsWaterTile — function, зареєстрований поточним runtime InjectionScript. Параметри: x: Variant, y: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.IsWaterTile; ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `x` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Variant |
| `y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR success = UO.IsWaterTile(UO.GetX(self), UO.GetY(self))
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.IsWaterTile`
- `ARGUMENT CONTRACT -> position 1 x; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 y; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.IsWaterTile(x: InjectionValue, y: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.IsWaterTile(x: Int32, y: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsWaterTile(x: Int32, y: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsWaterTile(x: Int32, y: Int32)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-lasttile"></a>
### `UO.LastTile`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.LastTile() -> String
UO.LastTile(index: Variant) -> Integer
```

**Описание**

UO.LastTile — function, зареєстрований поточним runtime InjectionScript. Параметри: index: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.LastTile; ARGUMENT CONTRACT -&gt; position 1 index; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.LastTile(index: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `index` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 index; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR text = UO.LastTile(1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.LastTile`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.LastTile()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.LastTile()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile()`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`
- `ARGUMENT CONTRACT -> position 1 index; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.LastTile(index: InjectionValue)`

</details>

---

<a id="api-uo-privategettile"></a>
### `UO.PrivateGetTile`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.PrivateGetTile(x: Integer, y: Integer, unknown: Integer, minTile: Integer, maxTile: Integer) -> String
```

**Описание**

UO.PrivateGetTile — function, зареєстрований поточним runtime InjectionScript. Параметри: x: Integer, y: Integer, unknown: Integer, minTile: Integer, maxTile: Integer. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.PrivateGetTile; ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Integer; ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Integer.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `x` | `Integer` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 1 x; consumed by the registered native delegate in its declared positional order as Integer |
| `y` | `Integer` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT CONTRACT -&gt; position 2 y; consumed by the registered native delegate in its declared positional order as Integer |
| `unknown` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 3 unknown; consumed by the registered native delegate in its declared positional order as Integer |
| `minTile` | `Integer` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT CONTRACT -&gt; position 4 minTile; consumed by the registered native delegate in its declared positional order as Integer |
| `maxTile` | `Integer` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT CONTRACT -&gt; position 5 maxTile; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = UO.PrivateGetTile(UO.GetX(self), UO.GetY(self), 1, 0x0F43, 0x0F43)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.PrivateGetTile`
- `ARGUMENT CONTRACT -> position 1 x; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 2 y; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 3 unknown; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 4 minTile; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 5 maxTile; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.PrivateGetTile(x: Int32, y: Int32, unknown: Int32, minTile: Int32, maxTile: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.PrivateGetTile(x: Int32, y: Int32, unknown: Int32, minTile: Int32, maxTile: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrivateGetTile(x: Int32, y: Int32, unknown: Int32, minTile: Int32, maxTile: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrivateGetTile(x: Int32, y: Int32, unknown: Int32, minTile: Int32, maxTile: Int32)`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-readstaticsxy"></a>
### `UO.ReadStaticsXY`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ReadStaticsXY(X: Variant, Y: Variant, WorldNum: Variant) -> Variant
```

**Описание**

UO.ReadStaticsXY — function, зареєстрований поточним runtime InjectionScript. Параметри: X: Variant, Y: Variant, WorldNum: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ReadStaticsXY"]; ARGUMENT -&gt; position 1 X; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `X` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 X; read by Arg |
| `Y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 Y; read by Arg |
| `WorldNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 3 WorldNum; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.ReadStaticsXY(UO.GetX(self), UO.GetY(self), 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ReadStaticsXY"]`
- `ARGUMENT -> position 1 X; read by Arg`
- `ARGUMENT -> position 2 Y; read by Arg`
- `ARGUMENT -> position 3 WorldNum; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetStaticTiles`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetStaticTiles(x: Int32, y: Int32, map: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles(x: Int32, y: Int32, map: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles(x: Int32, y: Int32, map: Int32)`
- `RESULT -> new InjectionValue(bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2)).Select(value => new InjectionValue(value)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2)).Select(value => new InjectionValue(value)).ToArray());`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-userstaticexists"></a>
### `UO.UserStaticExists`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.UserStaticExists(id: Variant) -> Integer
```

**Описание**

UO.UserStaticExists — function, зареєстрований поточним runtime InjectionScript. Параметри: id: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.UserStaticExists; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.UserStaticExists(id: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR serial = UO.UserStaticExists(self)
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.UserStaticExists`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.UserStaticExists(id: InjectionValue)`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

