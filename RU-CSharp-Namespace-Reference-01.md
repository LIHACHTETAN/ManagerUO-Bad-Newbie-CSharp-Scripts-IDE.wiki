# Пространства имён C# 1

<a name="entry-csharp-using-cuo_api"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api)

<a name="entry-csharp-using-cuo_api-using-cuo_api"></a>
## `using CUO_API;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-cuo_api-назначение"></a>
### Назначение

Низкоуровневые обратные вызовы плагинов и типы адаптера клиента.

Основной тип `OnCastSpell`.

<a name="entry-csharp-using-cuo_api-когда-использовать"></a>
### Когда использовать

Проверяйте сигнатуру `OnCastSpell`, когда адаптер плагина должен согласовать обработчик уведомления о применении заклинания с версией клиента.

<a name="entry-csharp-using-cuo_api-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using CUO_API;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `cuoapi.dll`

<a name="entry-csharp-using-cuo_api-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using CUO_API;

System.Console.WriteLine(typeof(OnCastSpell).Name);
```

<a name="entry-csharp-using-cuo_api-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using CUO_API;
using System;

var signature = typeof(OnCastSpell).GetMethod("Invoke");
Console.WriteLine(signature?.GetParameters().Length);
```

<a name="entry-csharp-using-cuo_api-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-cuo_apinetpipes"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes)

<a name="entry-csharp-using-cuo_apinetpipes-using-cuo_apinetpipes"></a>
## `using CUO_APINetPipes;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-cuo_apinetpipes-назначение"></a>
### Назначение

Типы сообщений внутреннего канала адаптера клиента.

Основной тип `PacketTypes`.

<a name="entry-csharp-using-cuo_apinetpipes-когда-использовать"></a>
### Когда использовать

Сверяйте `PacketTypes`, когда сопровождаете обе стороны внутреннего канала адаптера и нужно проверить соответствие типов сообщений между сборками.

<a name="entry-csharp-using-cuo_apinetpipes-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using CUO_APINetPipes;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `cuoapi.dll`

<a name="entry-csharp-using-cuo_apinetpipes-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using CUO_APINetPipes;

System.Console.WriteLine(typeof(PacketTypes).Name);
```

<a name="entry-csharp-using-cuo_apinetpipes-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using CUO_APINetPipes;
using System;

Console.WriteLine(typeof(PacketTypes).IsEnum);
```

<a name="entry-csharp-using-cuo_apinetpipes-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-assets"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets)

<a name="entry-csharp-using-classicuo-assets-using-classicuoassets"></a>
## `using ClassicUO.Assets;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-assets-назначение"></a>
### Назначение

Загрузчики и описатели графики, анимаций, палитр, карт и тайлов клиента.

Основной тип `TileFlag`.

<a name="entry-csharp-using-classicuo-assets-когда-использовать"></a>
### Когда использовать

Разбор файлов клиента в утилите и чтение признаков известного тайла.

<a name="entry-csharp-using-classicuo-assets-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using ClassicUO.Assets;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Assets.dll`

<a name="entry-csharp-using-classicuo-assets-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using ClassicUO.Assets;

System.Console.WriteLine(typeof(TileFlag).Name);
```

<a name="entry-csharp-using-classicuo-assets-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Assets;

var flags = TileFlag.Surface | TileFlag.Impassable;
Console.WriteLine((flags & TileFlag.Surface) != 0);
```

<a name="entry-csharp-using-classicuo-assets-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-configuration-json"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json)

<a name="entry-csharp-using-classicuo-configuration-json-using-classicuoconfigurationjson"></a>
## `using ClassicUO.Configuration.Json;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-classicuo-configuration-json-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.Client/Configuration/Profile.cs`
- `Project_Full/src/ClassicUO.Client/Configuration/Settings.cs`

<a name="entry-csharp-using-classicuo-configuration-json-пример-импорта"></a>
### Пример импорта

```csharp
using ClassicUO.Configuration.Json;
```


<a name="entry-csharp-using-classicuo-configuration"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration)

<a name="entry-csharp-using-classicuo-configuration-using-classicuoconfiguration"></a>
## `using ClassicUO.Configuration;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-classicuo-configuration-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.Client/Client.cs`
- `Project_Full/src/ClassicUO.Client/Game/Data/NotorietyFlag.cs`
- `Project_Full/src/ClassicUO.Client/Game/Data/StaticFilters.cs`

<a name="entry-csharp-using-classicuo-configuration-пример-импорта"></a>
### Пример импорта

```csharp
using ClassicUO.Configuration;
```


<a name="entry-csharp-using-classicuo-game-data"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data)

<a name="entry-csharp-using-classicuo-game-data-using-classicuogamedata"></a>
## `using ClassicUO.Game.Data;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-classicuo-game-data-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.Client/Client.cs`
- `Project_Full/src/ClassicUO.Client/Configuration/Profile.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameActions.cs`

<a name="entry-csharp-using-classicuo-game-data-пример-импорта"></a>
### Пример импорта

```csharp
using ClassicUO.Game.Data;
```


<a name="entry-csharp-using-classicuo-game-gameobjects"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects)

<a name="entry-csharp-using-classicuo-game-gameobjects-using-classicuogamegameobjects"></a>
## `using ClassicUO.Game.GameObjects;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-classicuo-game-gameobjects-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.Client/Configuration/Profile.cs`
- `Project_Full/src/ClassicUO.Client/Game/Data/PaperdollAppearance.cs`
- `Project_Full/src/ClassicUO.Client/Game/Data/PaperdollOrder.cs`

<a name="entry-csharp-using-classicuo-game-gameobjects-пример-импорта"></a>
### Пример импорта

```csharp
using ClassicUO.Game.GameObjects;
```


<a name="entry-csharp-using-classicuo-game-managers"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers)

<a name="entry-csharp-using-classicuo-game-managers-using-classicuogamemanagers"></a>
## `using ClassicUO.Game.Managers;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-game-managers-назначение"></a>
### Назначение

Типы менеджеров клиента для истории выбора персонажа.

Основной тип `LastCharacterInfo`.

<a name="entry-csharp-using-classicuo-game-managers-когда-использовать"></a>
### Когда использовать

Создание тестовой записи о последнем персонаже без записи в профиль.

<a name="entry-csharp-using-classicuo-game-managers-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using ClassicUO.Game.Managers;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `cuo.dll`

<a name="entry-csharp-using-classicuo-game-managers-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using ClassicUO.Game.Managers;

System.Console.WriteLine(typeof(LastCharacterInfo).Name);
```

<a name="entry-csharp-using-classicuo-game-managers-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Game.Managers;

var entry = new LastCharacterInfo { LastCharacterName = "Test Mage" };
Console.WriteLine(entry.LastCharacterName);
```

<a name="entry-csharp-using-classicuo-game-managers-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-game-map"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map)

<a name="entry-csharp-using-classicuo-game-map-using-classicuogamemap"></a>
## `using ClassicUO.Game.Map;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-classicuo-game-map-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.Client/Game/GameObjects/GameObject.cs`
- `Project_Full/src/ClassicUO.Client/Game/Scenes/GameSceneDrawingSorting.cs`
- `Project_Full/src/ClassicUO.Client/Game/Scenes/RenderLists.cs`

<a name="entry-csharp-using-classicuo-game-map-пример-импорта"></a>
### Пример импорта

```csharp
using ClassicUO.Game.Map;
```


<a name="entry-csharp-using-classicuo-game-scenes"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes)

<a name="entry-csharp-using-classicuo-game-scenes-using-classicuogamescenes"></a>
## `using ClassicUO.Game.Scenes;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-classicuo-game-scenes-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.Bootstrap/src/CuoInternal.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameActions.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameCursor.cs`

<a name="entry-csharp-using-classicuo-game-scenes-пример-импорта"></a>
### Пример импорта

```csharp
using ClassicUO.Game.Scenes;
```


<a name="entry-csharp-using-classicuo-game-sessions"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions)

<a name="entry-csharp-using-classicuo-game-sessions-using-classicuogamesessions"></a>
## `using ClassicUO.Game.Sessions;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-classicuo-game-sessions-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieAutoloadControlState.cs`
- `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs`
- `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`

<a name="entry-csharp-using-classicuo-game-sessions-пример-импорта"></a>
### Пример импорта

```csharp
using ClassicUO.Game.Sessions;
```


<a name="entry-csharp-using-classicuo-game-ui-controls"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls)

<a name="entry-csharp-using-classicuo-game-ui-controls-using-classicuogameuicontrols"></a>
## `using ClassicUO.Game.UI.Controls;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-classicuo-game-ui-controls-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.Client/Game/GameObjects/RenderedText.cs`
- `Project_Full/src/ClassicUO.Client/Game/Managers/AnchorManager.cs`
- `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs`

<a name="entry-csharp-using-classicuo-game-ui-controls-пример-импорта"></a>
### Пример импорта

```csharp
using ClassicUO.Game.UI.Controls;
```


<a name="entry-csharp-using-classicuo-game-ui-gumps-charcreation"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation)

<a name="entry-csharp-using-classicuo-game-ui-gumps-charcreation-using-classicuogameuigumpscharcreation"></a>
## `using ClassicUO.Game.UI.Gumps.CharCreation;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-classicuo-game-ui-gumps-charcreation-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.Client/Game/Scenes/LoginScene.cs`
- `Project_Full/src/ClassicUO.Client/Game/Sessions/HeadlessSession.cs`

<a name="entry-csharp-using-classicuo-game-ui-gumps-charcreation-пример-импорта"></a>
### Пример импорта

```csharp
using ClassicUO.Game.UI.Gumps.CharCreation;
```


<a name="entry-csharp-using-classicuo-game-ui-gumps-login"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login)

<a name="entry-csharp-using-classicuo-game-ui-gumps-login-using-classicuogameuigumpslogin"></a>
## `using ClassicUO.Game.UI.Gumps.Login;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-classicuo-game-ui-gumps-login-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.Client/Game/Scenes/LoginScene.cs`
- `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/CharCreation/CharCreationGump.cs`

<a name="entry-csharp-using-classicuo-game-ui-gumps-login-пример-импорта"></a>
### Пример импорта

```csharp
using ClassicUO.Game.UI.Gumps.Login;
```


<a name="entry-csharp-using-classicuo-game-ui-gumps"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps)

<a name="entry-csharp-using-classicuo-game-ui-gumps-using-classicuogameuigumps"></a>
## `using ClassicUO.Game.UI.Gumps;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-classicuo-game-ui-gumps-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.Client/Client.cs`
- `Project_Full/src/ClassicUO.Client/Configuration/Profile.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameActions.cs`

<a name="entry-csharp-using-classicuo-game-ui-gumps-пример-импорта"></a>
### Пример импорта

```csharp
using ClassicUO.Game.UI.Gumps;
```


<a name="entry-csharp-using-classicuo-game-ui"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui)

<a name="entry-csharp-using-classicuo-game-ui-using-classicuogameui"></a>
## `using ClassicUO.Game.UI;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-classicuo-game-ui-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.Client/Game/GameCursor.cs`
- `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/BadNewbieInfoGump.cs`

<a name="entry-csharp-using-classicuo-game-ui-пример-импорта"></a>
### Пример импорта

```csharp
using ClassicUO.Game.UI;
```


<a name="entry-csharp-using-classicuo-game"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game)

<a name="entry-csharp-using-classicuo-game-using-classicuogame"></a>
## `using ClassicUO.Game;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-game-назначение"></a>
### Назначение

Открытые типы интеграции с игровым миром. UltimaLive отвечает за динамическую карту.

Основной тип `UltimaLive`.

<a name="entry-csharp-using-classicuo-game-когда-использовать"></a>
### Когда использовать

Чтение признака динамической карты для отчёта состояния клиента.

<a name="entry-csharp-using-classicuo-game-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using ClassicUO.Game;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `cuo.dll`

<a name="entry-csharp-using-classicuo-game-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using ClassicUO.Game;

System.Console.WriteLine(typeof(UltimaLive).Name);
```

<a name="entry-csharp-using-classicuo-game-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Game;

Console.WriteLine(UltimaLive.UltimaLiveActive);
```

<a name="entry-csharp-using-classicuo-game-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-io-audio"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio)

<a name="entry-csharp-using-classicuo-io-audio-using-classicuoioaudio"></a>
## `using ClassicUO.IO.Audio;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-io-audio-назначение"></a>
### Назначение

Типы звука и музыки, которые читает звуковой слой клиента.

Основной тип `UOSound`.

<a name="entry-csharp-using-classicuo-io-audio-когда-использовать"></a>
### Когда использовать

Проверка того, относится ли запись реестра ресурсов к звуковому эффекту.

<a name="entry-csharp-using-classicuo-io-audio-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using ClassicUO.IO.Audio;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.IO.dll`

<a name="entry-csharp-using-classicuo-io-audio-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using ClassicUO.IO.Audio;

System.Console.WriteLine(typeof(UOSound).Name);
```

<a name="entry-csharp-using-classicuo-io-audio-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.IO.Audio;

Type assetType = typeof(UOSound);
Console.WriteLine(assetType.IsSubclassOf(typeof(Sound)));
```

<a name="entry-csharp-using-classicuo-io-audio-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-io"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io)

<a name="entry-csharp-using-classicuo-io-using-classicuoio"></a>
## `using ClassicUO.IO;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-io-назначение"></a>
### Назначение

Чтение и запись байтовых буферов, структуры игровых архивов.

Основной тип `StackDataReader`.

<a name="entry-csharp-using-classicuo-io-когда-использовать"></a>
### Когда использовать

Декодирование известного двоичного формата с заданным порядком байтов для каждого поля.

<a name="entry-csharp-using-classicuo-io-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using ClassicUO.IO;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.IO.dll`

<a name="entry-csharp-using-classicuo-io-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using ClassicUO.IO;

System.Console.WriteLine(typeof(StackDataReader).Name);
```

<a name="entry-csharp-using-classicuo-io-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.IO;

ReadOnlySpan<byte> data = new byte[] { 0x2A, 0x00 };
var reader = new StackDataReader(data);
Console.WriteLine(reader.ReadUInt16LE());
```

<a name="entry-csharp-using-classicuo-io-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-input"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input)

<a name="entry-csharp-using-classicuo-input-using-classicuoinput"></a>
## `using ClassicUO.Input;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-classicuo-input-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.Client/Game/GameActions.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameCursor.cs`
- `Project_Full/src/ClassicUO.Client/Game/Managers/AuraManager.cs`

<a name="entry-csharp-using-classicuo-input-пример-импорта"></a>
### Пример импорта

```csharp
using ClassicUO.Input;
```


<a name="entry-csharp-using-classicuo-lifetime"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime)

<a name="entry-csharp-using-classicuo-lifetime-using-classicuolifetime"></a>
## `using ClassicUO.Lifetime;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-lifetime-назначение"></a>
### Назначение

Служебные типы владения и жизненного цикла общего редактора.

Основной тип `SharedRuntimeLifetime`.

<a name="entry-csharp-using-classicuo-lifetime-когда-использовать"></a>
### Когда использовать

Проверка, указывают ли идентификаторы каталога на одного владельца редактора.

<a name="entry-csharp-using-classicuo-lifetime-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using ClassicUO.Lifetime;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.CSharp.dll`

<a name="entry-csharp-using-classicuo-lifetime-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using ClassicUO.Lifetime;

System.Console.WriteLine(typeof(SharedRuntimeLifetime).Name);
```

<a name="entry-csharp-using-classicuo-lifetime-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Lifetime;

Console.WriteLine(SharedRuntimeLifetime.SameCatalogOwner("test", "test"));
```

<a name="entry-csharp-using-classicuo-lifetime-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-manager-core"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core)

<a name="entry-csharp-using-classicuo-manager-core-using-classicuomanagercore"></a>
## `using ClassicUO.Manager.Core;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-manager-core-назначение"></a>
### Назначение

Данные и сервисы профилей, координации сеансов и диагностики Manager.

Основной тип `ManagerBuildInfo`.

<a name="entry-csharp-using-classicuo-manager-core-когда-использовать"></a>
### Когда использовать

Чтение версии продукта в интеграционной диагностике и работа с моделями в тестах.

<a name="entry-csharp-using-classicuo-manager-core-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using ClassicUO.Manager.Core;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Manager.Core.dll`

<a name="entry-csharp-using-classicuo-manager-core-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using ClassicUO.Manager.Core;

System.Console.WriteLine(typeof(ManagerBuildInfo).Name);
```

<a name="entry-csharp-using-classicuo-manager-core-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Manager.Core;

Console.WriteLine(ManagerBuildInfo.DisplayVersion);
```

<a name="entry-csharp-using-classicuo-manager-core-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-network-encryption"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption)

<a name="entry-csharp-using-classicuo-network-encryption-using-classicuonetworkencryption"></a>
## `using ClassicUO.Network.Encryption;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-classicuo-network-encryption-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.Client/Game/Managers/WorldMapEntityManager.cs`
- `Project_Full/src/ClassicUO.Client/Game/Sessions/HeadlessSession.cs`
- `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`

<a name="entry-csharp-using-classicuo-network-encryption-пример-импорта"></a>
### Пример импорта

```csharp
using ClassicUO.Network.Encryption;
```


<a name="entry-csharp-using-classicuo-network-socket"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket)

<a name="entry-csharp-using-classicuo-network-socket-using-classicuonetworksocket"></a>
## `using ClassicUO.Network.Socket;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-network-socket-назначение"></a>
### Назначение

Типы выбора транспорта сетевого слоя клиента.

Основной тип `SocketWrapperType`.

<a name="entry-csharp-using-classicuo-network-socket-когда-использовать"></a>
### Когда использовать

Чтение названий транспортов в диагностике через перечисление.

<a name="entry-csharp-using-classicuo-network-socket-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using ClassicUO.Network.Socket;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `cuo.dll`

<a name="entry-csharp-using-classicuo-network-socket-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using ClassicUO.Network.Socket;

System.Console.WriteLine(typeof(SocketWrapperType).Name);
```

<a name="entry-csharp-using-classicuo-network-socket-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Network.Socket;

Console.WriteLine(string.Join(", ", Enum.GetNames<SocketWrapperType>()));
```

<a name="entry-csharp-using-classicuo-network-socket-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-network"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network)

<a name="entry-csharp-using-classicuo-network-using-classicuonetwork"></a>
## `using ClassicUO.Network;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-classicuo-network-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.Client/Game/Data/PopupMenuData.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameActions.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameObjects/Entity.cs`

<a name="entry-csharp-using-classicuo-network-пример-импорта"></a>
### Пример импорта

```csharp
using ClassicUO.Network;
```


<a name="entry-csharp-using-classicuo-renderer-animations"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations)

<a name="entry-csharp-using-classicuo-renderer-animations-using-classicuorendereranimations"></a>
## `using ClassicUO.Renderer.Animations;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-animations-назначение"></a>
### Назначение

Данные кадров и направлений для анимации в рендере.

Основной тип `AnimationDirection`.

<a name="entry-csharp-using-classicuo-renderer-animations-когда-использовать"></a>
### Когда использовать

Проверка количества кадров для конкретного направления анимации.

<a name="entry-csharp-using-classicuo-renderer-animations-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using ClassicUO.Renderer.Animations;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-animations-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using ClassicUO.Renderer.Animations;

System.Console.WriteLine(typeof(AnimationDirection).Name);
```

<a name="entry-csharp-using-classicuo-renderer-animations-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Renderer.Animations;

var direction = new AnimationDirection { FrameCount = 4 };
Console.WriteLine(direction.FrameCount);
```

<a name="entry-csharp-using-classicuo-renderer-animations-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-arts"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts)

<a name="entry-csharp-using-classicuo-renderer-arts-using-classicuorendererarts"></a>
## `using ClassicUO.Renderer.Arts;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-arts-назначение"></a>
### Назначение

Доступ рендера к тайлам окружения и графике объектов.

Основной тип `Art`.

<a name="entry-csharp-using-classicuo-renderer-arts-когда-использовать"></a>
### Когда использовать

В рендере запросите готовый атлас перед отрисовкой предмета. Пример с null выводит False и запускается офлайн.

<a name="entry-csharp-using-classicuo-renderer-arts-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using ClassicUO.Renderer.Arts;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-arts-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using ClassicUO.Renderer.Arts;

System.Console.WriteLine(typeof(Art).Name);
```

<a name="entry-csharp-using-classicuo-renderer-arts-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Renderer.Arts;

static bool HasArt(Art? atlas, uint id) =>
    atlas is not null && atlas.GetArt(id).Texture is not null;

Console.WriteLine(HasArt(null, 42));
```

<a name="entry-csharp-using-classicuo-renderer-arts-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-batching"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching)

<a name="entry-csharp-using-classicuo-renderer-batching-using-classicuorendererbatching"></a>
## `using ClassicUO.Renderer.Batching;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-batching-назначение"></a>
### Назначение

Графические команды, сгруппированные для передачи рендеру.

Основной тип `BatchCommand`.

<a name="entry-csharp-using-classicuo-renderer-batching-когда-использовать"></a>
### Когда использовать

Проверка размера команды при анализе графического пакета. Указатели относятся к текущему экземпляру рендера.

<a name="entry-csharp-using-classicuo-renderer-batching-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using ClassicUO.Renderer.Batching;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-batching-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using ClassicUO.Renderer.Batching;

System.Console.WriteLine(typeof(BatchCommand).Name);
```

<a name="entry-csharp-using-classicuo-renderer-batching-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Renderer.Batching;

Console.WriteLine($"One batch command: {BatchCommand.SIZE} bytes");
```

<a name="entry-csharp-using-classicuo-renderer-batching-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-effects"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects)

<a name="entry-csharp-using-classicuo-renderer-effects-using-classicuorenderereffects"></a>
## `using ClassicUO.Renderer.Effects;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-classicuo-renderer-effects-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.Renderer/Batcher2D.cs`

<a name="entry-csharp-using-classicuo-renderer-effects-пример-импорта"></a>
### Пример импорта

```csharp
using ClassicUO.Renderer.Effects;
```


<a name="entry-csharp-using-classicuo-renderer-gumps"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps)

<a name="entry-csharp-using-classicuo-renderer-gumps-using-classicuorenderergumps"></a>
## `using ClassicUO.Renderer.Gumps;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-gumps-назначение"></a>
### Назначение

Графическая часть панелей и элементов gump.

Основной тип `Gump`.

<a name="entry-csharp-using-classicuo-renderer-gumps-когда-использовать"></a>
### Когда использовать

Чтение ширины спрайта gump для компоновки. Реальная картинка берётся из готового атласа. Пример с null выводит ноль.

<a name="entry-csharp-using-classicuo-renderer-gumps-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using ClassicUO.Renderer.Gumps;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-gumps-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using ClassicUO.Renderer.Gumps;

System.Console.WriteLine(typeof(Gump).Name);
```

<a name="entry-csharp-using-classicuo-renderer-gumps-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Renderer.Gumps;

static int PanelWidth(Gump? atlas, uint id) =>
    atlas is null ? 0 : atlas.GetGump(id).UV.Width;

Console.WriteLine(PanelWidth(null, 42));
```

<a name="entry-csharp-using-classicuo-renderer-gumps-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-lights"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights)

<a name="entry-csharp-using-classicuo-renderer-lights-using-classicuorendererlights"></a>
## `using ClassicUO.Renderer.Lights;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-lights-назначение"></a>
### Назначение

Графические ресурсы освещения игрового мира.

Основной тип `Light`.

<a name="entry-csharp-using-classicuo-renderer-lights-когда-использовать"></a>
### Когда использовать

Проверка готового атласа освещения перед отрисовкой эффекта. Офлайн-пример без атласа выводит False.

<a name="entry-csharp-using-classicuo-renderer-lights-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using ClassicUO.Renderer.Lights;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-lights-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using ClassicUO.Renderer.Lights;

System.Console.WriteLine(typeof(Light).Name);
```

<a name="entry-csharp-using-classicuo-renderer-lights-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Renderer.Lights;

static bool HasLightTexture(Light? atlas, uint id) =>
    atlas is not null && atlas.GetLight(id).Texture is not null;

Console.WriteLine(HasLightTexture(null, 42));
```

<a name="entry-csharp-using-classicuo-renderer-lights-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-multimaps"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps)

<a name="entry-csharp-using-classicuo-renderer-multimaps-using-classicuorenderermultimaps"></a>
## `using ClassicUO.Renderer.MultiMaps;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-multimaps-назначение"></a>
### Назначение

Ресурсы рендера MultiMap для показа расширенной карты.

Основной тип `MultiMap`.

<a name="entry-csharp-using-classicuo-renderer-multimaps-когда-использовать"></a>
### Когда использовать

В расширении рендера получите предпросмотр карты и освободите созданную текстуру после использования. Пиксели выдаёт готовая карта с графическим устройством.

<a name="entry-csharp-using-classicuo-renderer-multimaps-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using ClassicUO.Renderer.MultiMaps;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-multimaps-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using ClassicUO.Renderer.MultiMaps;

System.Console.WriteLine(typeof(MultiMap).Name);
```

<a name="entry-csharp-using-classicuo-renderer-multimaps-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Renderer.MultiMaps;

static int PreviewWidth(MultiMap? atlas)
{
    if (atlas is null) return 0;
    var image = atlas.GetMap(0, 128, 128, 0, 0, 128, 128);
    using var texture = image.Texture;
    return texture?.Width ?? 0;
}

Console.WriteLine(PreviewWidth(null));
```

<a name="entry-csharp-using-classicuo-renderer-multimaps-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-sounds"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds)

<a name="entry-csharp-using-classicuo-renderer-sounds-using-classicuorenderersounds"></a>
## `using ClassicUO.Renderer.Sounds;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-sounds-назначение"></a>
### Назначение

Интеграция ресурсов игры со звуковыми эффектами клиента.

Основной тип `Sound`.

<a name="entry-csharp-using-classicuo-renderer-sounds-когда-использовать"></a>
### Когда использовать

Проверка звукового эффекта по ID перед воспроизведением. В офлайн-примере без загрузчика выводится False.

<a name="entry-csharp-using-classicuo-renderer-sounds-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using ClassicUO.Renderer.Sounds;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-sounds-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using ClassicUO.Renderer.Sounds;

System.Console.WriteLine(typeof(Sound).Name);
```

<a name="entry-csharp-using-classicuo-renderer-sounds-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Renderer.Sounds;

static bool HasEffect(Sound? assets, int id) => assets?.GetSound(id) is not null;

Console.WriteLine(HasEffect(null, 42));
```

<a name="entry-csharp-using-classicuo-renderer-sounds-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-texmaps"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps)

<a name="entry-csharp-using-classicuo-renderer-texmaps-using-classicuorenderertexmaps"></a>
## `using ClassicUO.Renderer.Texmaps;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-texmaps-назначение"></a>
### Назначение

Графические ресурсы текстур поверхности карты.

Основной тип `Texmap`.

<a name="entry-csharp-using-classicuo-renderer-texmaps-когда-использовать"></a>
### Когда использовать

Проверка того, есть ли тайл поверхности в готовом атласе перед отрисовкой.

<a name="entry-csharp-using-classicuo-renderer-texmaps-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using ClassicUO.Renderer.Texmaps;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-texmaps-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using ClassicUO.Renderer.Texmaps;

System.Console.WriteLine(typeof(Texmap).Name);
```

<a name="entry-csharp-using-classicuo-renderer-texmaps-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Renderer.Texmaps;

static bool HasTerrain(Texmap? atlas, uint id) =>
    atlas is not null && atlas.GetTexmap(id).Texture is not null;

Console.WriteLine(HasTerrain(null, 42));
```

<a name="entry-csharp-using-classicuo-renderer-texmaps-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer)

<a name="entry-csharp-using-classicuo-renderer-using-classicuorenderer"></a>
## `using ClassicUO.Renderer;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-назначение"></a>
### Назначение

Типы графического слоя, включая описатели спрайтов, атласы текстур и вспомогательные операции.

Основной тип `SpriteInfo`.

<a name="entry-csharp-using-classicuo-renderer-когда-использовать"></a>
### Когда использовать

Проверка наличия текстуры в описателе спрайта перед отрисовкой.

<a name="entry-csharp-using-classicuo-renderer-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using ClassicUO.Renderer;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using ClassicUO.Renderer;

System.Console.WriteLine(typeof(SpriteInfo).Name);
```

<a name="entry-csharp-using-classicuo-renderer-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Renderer;

SpriteInfo sprite = SpriteInfo.Empty;
Console.WriteLine(sprite.Texture is not null);
```

<a name="entry-csharp-using-classicuo-renderer-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-resources"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources)

<a name="entry-csharp-using-classicuo-resources-using-classicuoresources"></a>
## `using ClassicUO.Resources;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-resources-назначение"></a>
### Назначение

Доступ к локализованным подписям и сообщениям клиента.

Основной тип `ResGeneral`.

<a name="entry-csharp-using-classicuo-resources-когда-использовать"></a>
### Когда использовать

Чтение подписи интерфейса с текущей культурой ресурсов.

<a name="entry-csharp-using-classicuo-resources-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using ClassicUO.Resources;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `cuo.dll`

<a name="entry-csharp-using-classicuo-resources-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using ClassicUO.Resources;

System.Console.WriteLine(typeof(ResGeneral).Name);
```

<a name="entry-csharp-using-classicuo-resources-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Resources;

Console.WriteLine(ResGeneral.Backpack);
```

<a name="entry-csharp-using-classicuo-resources-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-sessionhost"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost)

<a name="entry-csharp-using-classicuo-sessionhost-using-classicuosessionhost"></a>
## `using ClassicUO.SessionHost;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-sessionhost-назначение"></a>
### Назначение

Открытые типы фонового хоста сеанса и его инструментов.

Основной тип `SessionTools`.

<a name="entry-csharp-using-classicuo-sessionhost-когда-использовать"></a>
### Когда использовать

Определение сборки служебного инструмента для профиля, где доступен SessionHost.

<a name="entry-csharp-using-classicuo-sessionhost-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using ClassicUO.SessionHost;`
- Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.SessionHost.dll`

<a name="entry-csharp-using-classicuo-sessionhost-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using ClassicUO.SessionHost;

System.Console.WriteLine(typeof(SessionTools).Name);
```

<a name="entry-csharp-using-classicuo-sessionhost-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.SessionHost;

Console.WriteLine(typeof(SessionTools).Assembly.GetName().Name);
```

<a name="entry-csharp-using-classicuo-sessionhost-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-utility-collections"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections)

<a name="entry-csharp-using-classicuo-utility-collections-using-classicuoutilitycollections"></a>
## `using ClassicUO.Utility.Collections;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-utility-collections-назначение"></a>
### Назначение

Специализированные контейнеры клиента, включая двустороннюю очередь и списки из пула.

Основной тип `Deque<T>`.

<a name="entry-csharp-using-classicuo-utility-collections-когда-использовать"></a>
### Когда использовать

Двусторонняя очередь полезна, если обслуживание идёт с обоих концов списка.

<a name="entry-csharp-using-classicuo-utility-collections-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using ClassicUO.Utility.Collections;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Utility.dll`

<a name="entry-csharp-using-classicuo-utility-collections-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using ClassicUO.Utility.Collections;

System.Console.WriteLine(typeof(Deque<int>).Name);
```

<a name="entry-csharp-using-classicuo-utility-collections-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Utility.Collections;

var route = new Deque<int>(new[] { 12, 15 });
Console.WriteLine(route.Count);
```

<a name="entry-csharp-using-classicuo-utility-collections-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-utility-logging"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging)

<a name="entry-csharp-using-classicuo-utility-logging-using-classicuoutilitylogging"></a>
## `using ClassicUO.Utility.Logging;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-utility-logging-назначение"></a>
### Назначение

Общий журнал клиента и флаги уровней сообщений.

Основной тип `LogTypes`.

<a name="entry-csharp-using-classicuo-utility-logging-когда-использовать"></a>
### Когда использовать

Составление маски уровней для уже настроенного логирования.

<a name="entry-csharp-using-classicuo-utility-logging-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using ClassicUO.Utility.Logging;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Utility.dll`

<a name="entry-csharp-using-classicuo-utility-logging-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using ClassicUO.Utility.Logging;

System.Console.WriteLine(typeof(LogTypes).Name);
```

<a name="entry-csharp-using-classicuo-utility-logging-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Utility.Logging;

LogTypes severity = LogTypes.Warning | LogTypes.Error;
Console.WriteLine(severity.HasFlag(LogTypes.Error));
```

<a name="entry-csharp-using-classicuo-utility-logging-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-utility-platforms"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms)

<a name="entry-csharp-using-classicuo-utility-platforms-using-classicuoutilityplatforms"></a>
## `using ClassicUO.Utility.Platforms;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-utility-platforms-назначение"></a>
### Назначение

Определение платформы и типы системной интеграции клиента.

Основной тип `PlatformHelper`.

<a name="entry-csharp-using-classicuo-utility-platforms-когда-использовать"></a>
### Когда использовать

Выбор функции для конкретной платформы клиента или вывод платформы в локальной диагностике.

<a name="entry-csharp-using-classicuo-utility-platforms-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using ClassicUO.Utility.Platforms;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Utility.dll`

<a name="entry-csharp-using-classicuo-utility-platforms-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using ClassicUO.Utility.Platforms;

System.Console.WriteLine(typeof(PlatformHelper).Name);
```

<a name="entry-csharp-using-classicuo-utility-platforms-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Utility.Platforms;

Console.WriteLine(PlatformHelper.IsWindows ? "Windows" : "Other platform");
```

<a name="entry-csharp-using-classicuo-utility-platforms-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-utility"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility)

<a name="entry-csharp-using-classicuo-utility-using-classicuoutility"></a>
## `using ClassicUO.Utility;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-utility-назначение"></a>
### Назначение

Общие средства для версий клиента, цветов, текста, математики и памяти.

Основной тип `ClientVersion`.

<a name="entry-csharp-using-classicuo-utility-когда-использовать"></a>
### Когда использовать

Проверка идентификаторов протокольной версии при анализе ресурсов клиента.

<a name="entry-csharp-using-classicuo-utility-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using ClassicUO.Utility;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Utility.dll`

<a name="entry-csharp-using-classicuo-utility-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using ClassicUO.Utility;

System.Console.WriteLine(typeof(ClientVersion).Name);
```

<a name="entry-csharp-using-classicuo-utility-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Utility;

Console.WriteLine(Enum.GetNames<ClientVersion>().Length);
```

<a name="entry-csharp-using-classicuo-utility-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo)

<a name="entry-csharp-using-classicuo-using-classicuo"></a>
## `using ClassicUO;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-назначение"></a>
### Назначение

Корневые типы, связывающие графический клиент с хостом.

Основной тип `HostBindings`.

<a name="entry-csharp-using-classicuo-когда-использовать"></a>
### Когда использовать

Проверка состава сборки клиента и диагностика подключения хоста.

<a name="entry-csharp-using-classicuo-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using ClassicUO;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `cuo.dll`

<a name="entry-csharp-using-classicuo-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using ClassicUO;

System.Console.WriteLine(typeof(HostBindings).Name);
```

<a name="entry-csharp-using-classicuo-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO;

Console.WriteLine(typeof(HostBindings).Assembly.GetName().Name);
```

<a name="entry-csharp-using-classicuo-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-icsharpcode-decompiler-csharp-transforms"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms)

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-transforms-using-icsharpcodedecompilercsharptransforms"></a>
## `using ICSharpCode.Decompiler.CSharp.Transforms;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-transforms-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.CompilerHost/CSharpDecompilationService.cs`

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-transforms-пример-импорта"></a>
### Пример импорта

```csharp
using ICSharpCode.Decompiler.CSharp.Transforms;
```


<a name="entry-csharp-using-icsharpcode-decompiler-csharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp)

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-using-icsharpcodedecompilercsharp"></a>
## `using ICSharpCode.Decompiler.CSharp;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.CompilerHost/CSharpDecompilationService.cs`

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-пример-импорта"></a>
### Пример импорта

```csharp
using ICSharpCode.Decompiler.CSharp;
```


<a name="entry-csharp-using-icsharpcode-decompiler-metadata"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata)

<a name="entry-csharp-using-icsharpcode-decompiler-metadata-using-icsharpcodedecompilermetadata"></a>
## `using ICSharpCode.Decompiler.Metadata;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-icsharpcode-decompiler-metadata-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.CompilerHost/CSharpDecompilationService.cs`

<a name="entry-csharp-using-icsharpcode-decompiler-metadata-пример-импорта"></a>
### Пример импорта

```csharp
using ICSharpCode.Decompiler.Metadata;
```


<a name="entry-csharp-using-icsharpcode-decompiler"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler)

<a name="entry-csharp-using-icsharpcode-decompiler-using-icsharpcodedecompiler"></a>
## `using ICSharpCode.Decompiler;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-icsharpcode-decompiler-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.CompilerHost/CSharpDecompilationService.cs`

<a name="entry-csharp-using-icsharpcode-decompiler-пример-импорта"></a>
### Пример импорта

```csharp
using ICSharpCode.Decompiler;
```


<a name="entry-csharp-using-injectionscript-debugging"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging)

<a name="entry-csharp-using-injectionscript-debugging-using-injectionscriptdebugging"></a>
## `using InjectionScript.Debugging;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-injectionscript-debugging-назначение"></a>
### Назначение

Снимки переменных, наблюдаемые вызовы и точки останова отладчика.

Основной тип `DebugVariableSnapshot`.

<a name="entry-csharp-using-injectionscript-debugging-когда-использовать"></a>
### Когда использовать

Используйте `DebugVariableSnapshot` в окне отладчика, когда нужно показать значение переменной, зафиксированное в точке останова.

<a name="entry-csharp-using-injectionscript-debugging-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using InjectionScript.Debugging;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `InjectionScript.dll`

<a name="entry-csharp-using-injectionscript-debugging-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using InjectionScript.Debugging;

System.Console.WriteLine(typeof(DebugVariableSnapshot).Name);
```

<a name="entry-csharp-using-injectionscript-debugging-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using InjectionScript.Debugging;
using System;

Console.WriteLine(typeof(DebugVariableSnapshot).GetProperties().Length);
```

<a name="entry-csharp-using-injectionscript-debugging-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-injectionscript-runtime-objecttypes"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes)

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-using-injectionscriptruntimeobjecttypes"></a>
## `using InjectionScript.Runtime.ObjectTypes;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-назначение"></a>
### Назначение

Описания типов и членов каталога объектов движка.

Основной тип `NativeObjectTypeInfo`.

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-когда-использовать"></a>
### Когда использовать

Читайте `NativeObjectTypeInfo`, когда автодополнение или справка должны показать фабрику и зарегистрированные члены объекта движка по каталогу.

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using InjectionScript.Runtime.ObjectTypes;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `InjectionScript.dll`

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using InjectionScript.Runtime.ObjectTypes;

System.Console.WriteLine(typeof(NativeObjectTypeInfo).Name);
```

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using InjectionScript.Runtime.ObjectTypes;
using System;

Console.WriteLine(typeof(NativeObjectTypeInfo).GetProperties().Length);
```

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-injectionscript-runtime-state"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state)

<a name="entry-csharp-using-injectionscript-runtime-state-using-injectionscriptruntimestate"></a>
## `using InjectionScript.Runtime.State;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-injectionscript-runtime-state-назначение"></a>
### Назначение

Состояние запуска скрипта, именованные списки и наборы экипировки.

Основной тип `InjectionRuntimeState`.

<a name="entry-csharp-using-injectionscript-runtime-state-когда-использовать"></a>
### Когда использовать

Проверяйте `InjectionRuntimeState` в тестах движка, когда нужно проследить жизненный цикл именованных списков или сохранённых комплектов экипировки скрипта.

<a name="entry-csharp-using-injectionscript-runtime-state-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using InjectionScript.Runtime.State;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `InjectionScript.dll`

<a name="entry-csharp-using-injectionscript-runtime-state-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using InjectionScript.Runtime.State;

System.Console.WriteLine(typeof(InjectionRuntimeState).Name);
```

<a name="entry-csharp-using-injectionscript-runtime-state-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using InjectionScript.Runtime.State;
using System;

Console.WriteLine(typeof(InjectionRuntimeState).GetProperties().Length);
```

<a name="entry-csharp-using-injectionscript-runtime-state-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-injectionscript-runtime"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime)

<a name="entry-csharp-using-injectionscript-runtime-using-injectionscriptruntime"></a>
## `using InjectionScript.Runtime;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-injectionscript-runtime-назначение"></a>
### Назначение

Контракты совместимости Injection для игровых вызовов, состояния и движения.

Основной тип `FollowComparison`.

<a name="entry-csharp-using-injectionscript-runtime-когда-использовать"></a>
### Когда использовать

Выбирайте `FollowComparison`, когда реализация условий завершения `Follow` должна сравнить значение, например высоту или дистанцию, с заданным порогом.

<a name="entry-csharp-using-injectionscript-runtime-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using InjectionScript.Runtime;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `InjectionScript.dll`

<a name="entry-csharp-using-injectionscript-runtime-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using InjectionScript.Runtime;

System.Console.WriteLine(typeof(FollowComparison).Name);
```

<a name="entry-csharp-using-injectionscript-runtime-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using InjectionScript.Runtime;
using System;

Console.WriteLine(typeof(FollowComparison).GetEnumNames().Length);
```

<a name="entry-csharp-using-injectionscript-runtime-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-internal"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-internal)

<a name="entry-csharp-using-internal-using-internal"></a>
## `using Internal;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-internal-назначение"></a>
### Назначение

Служебные средства реализации консоли CLR.

Основной тип `Internal.Console`.

<a name="entry-csharp-using-internal-когда-использовать"></a>
### Когда использовать

Сверяйте сборку типа `Internal.Console` при диагностике зависимостей CLR. Для обычного вывода приложение использует `System.Console`.

<a name="entry-csharp-using-internal-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using Internal;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`

<a name="entry-csharp-using-internal-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using Internal;

System.Console.WriteLine(typeof(Internal.Console).Name);
```

<a name="entry-csharp-using-internal-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using Internal;
using System;

System.Console.WriteLine(typeof(Internal.Console).Assembly.GetName().Name);
```

<a name="entry-csharp-using-internal-см-также"></a>
### См. также

- [Microsoft Learn · .NET 10](https://learn.microsoft.com/dotnet/api/?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-using-mp3sharpdecodingdecoderslayeri"></a>
## `using MP3Sharp.Decoding.Decoders.LayerI;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-назначение"></a>
### Назначение

Декодирование поддиапазонов MPEG Layer I.

Основной тип `SubbandLayer1`.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-когда-использовать"></a>
### Когда использовать

Проверяйте `SubbandLayer1` на тестовом кадре MPEG Layer I, если ошибка связана с декодированием поддиапазонов этого слоя.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using MP3Sharp.Decoding.Decoders.LayerI;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerI;

System.Console.WriteLine(typeof(SubbandLayer1).Name);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using MP3Sharp.Decoding.Decoders.LayerI;
using System;

Console.WriteLine(typeof(SubbandLayer1).GetConstructors().Length);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-см-также"></a>
### См. также

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-using-mp3sharpdecodingdecoderslayerii"></a>
## `using MP3Sharp.Decoding.Decoders.LayerII;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-назначение"></a>
### Назначение

Декодирование поддиапазонов MPEG Layer II.

Основной тип `SubbandLayer2`.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-когда-использовать"></a>
### Когда использовать

Проверяйте `SubbandLayer2` на известном кадре MPEG Layer II, если нужно сверить параметры распределения битов и поддиапазонов декодера.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using MP3Sharp.Decoding.Decoders.LayerII;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerII;

System.Console.WriteLine(typeof(SubbandLayer2).Name);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using MP3Sharp.Decoding.Decoders.LayerII;
using System;

Console.WriteLine(typeof(SubbandLayer2).GetConstructors().Length);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-см-также"></a>
### См. также

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-using-mp3sharpdecodingdecoderslayeriii"></a>
## `using MP3Sharp.Decoding.Decoders.LayerIII;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-назначение"></a>
### Назначение

Метаданные гранул и масштабных коэффициентов MPEG Layer III.

Основной тип `GranuleInfo`.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-когда-использовать"></a>
### Когда использовать

Проверяйте `GranuleInfo`, когда разбор ошибки MP3 Layer III требует сверить параметры гранулы конкретного кадра и канала.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using MP3Sharp.Decoding.Decoders.LayerIII;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerIII;

System.Console.WriteLine(typeof(GranuleInfo).Name);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using MP3Sharp.Decoding.Decoders.LayerIII;
using System;

Console.WriteLine(typeof(GranuleInfo).GetFields().Length);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-см-также"></a>
### См. также

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-decoding-decoders"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-using-mp3sharpdecodingdecoders"></a>
## `using MP3Sharp.Decoding.Decoders;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-назначение"></a>
### Назначение

Интерфейс декодера кадра и реализации для слоёв MP3.

Основной тип `IFrameDecoder`.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-когда-использовать"></a>
### Когда использовать

Сверяйте реализацию `IFrameDecoder`, когда диагностика должна показать, какой декодер получает кадры конкретного слоя MPEG.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using MP3Sharp.Decoding.Decoders;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-decoding-decoders-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using MP3Sharp.Decoding.Decoders;

System.Console.WriteLine(typeof(IFrameDecoder).Name);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using MP3Sharp.Decoding.Decoders;
using System;

Console.WriteLine(typeof(IFrameDecoder).IsAssignableFrom(typeof(LayerIDecoder)));
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-см-также"></a>
### См. также

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-decoding"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding)

<a name="entry-csharp-using-mp3sharp-decoding-using-mp3sharpdecoding"></a>
## `using MP3Sharp.Decoding;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-decoding-назначение"></a>
### Назначение

Чтение битового потока, декодер и метаданные MP3-кадров.

Основной тип `Decoder`.

<a name="entry-csharp-using-mp3sharp-decoding-когда-использовать"></a>
### Когда использовать

Проверяйте `Decoder` в тесте, когда требуется локализовать ошибку чтения или декодирования одного известного MP3-кадра.

<a name="entry-csharp-using-mp3sharp-decoding-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using MP3Sharp.Decoding;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-decoding-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using MP3Sharp.Decoding;

System.Console.WriteLine(typeof(Decoder).Name);
```

<a name="entry-csharp-using-mp3sharp-decoding-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using MP3Sharp.Decoding;
using System;

Console.WriteLine(typeof(Decoder).GetConstructors().Length);
```

<a name="entry-csharp-using-mp3sharp-decoding-см-также"></a>
### См. также

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-io"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io)

<a name="entry-csharp-using-mp3sharp-io-using-mp3sharpio"></a>
## `using MP3Sharp.IO;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-io-назначение"></a>
### Назначение

Чтение и запись звуковых данных RIFF/WAV.

Основной тип `WaveFile`.

<a name="entry-csharp-using-mp3sharp-io-когда-использовать"></a>
### Когда использовать

Используйте `WaveFile`, когда тесту декодера нужно записать выход PCM в RIFF/WAV для прослушивания или сравнения.

<a name="entry-csharp-using-mp3sharp-io-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using MP3Sharp.IO;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-io-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using MP3Sharp.IO;

System.Console.WriteLine(typeof(WaveFile).Name);
```

<a name="entry-csharp-using-mp3sharp-io-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using MP3Sharp.IO;
using System;

Console.WriteLine(typeof(WaveFile).BaseType?.Name);
```

<a name="entry-csharp-using-mp3sharp-io-см-также"></a>
### См. также

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-support"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support)

<a name="entry-csharp-using-mp3sharp-support-using-mp3sharpsupport"></a>
## `using MP3Sharp.Support;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-support-назначение"></a>
### Назначение

Служебные средства совместимости декодера MP3.

Основной тип `SupportClass`.

<a name="entry-csharp-using-mp3sharp-support-когда-использовать"></a>
### Когда использовать

Обращайтесь к `SupportClass`, когда сопровождаете портированный код MP3-декодера и разбираете зависимость от его вспомогательного слоя совместимости.

<a name="entry-csharp-using-mp3sharp-support-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using MP3Sharp.Support;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-support-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using MP3Sharp.Support;

System.Console.WriteLine(typeof(SupportClass).Name);
```

<a name="entry-csharp-using-mp3sharp-support-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using MP3Sharp.Support;
using System;

Console.WriteLine(typeof(SupportClass).Assembly.GetName().Name);
```

<a name="entry-csharp-using-mp3sharp-support-см-также"></a>
### См. также

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp)

<a name="entry-csharp-using-mp3sharp-using-mp3sharp"></a>
## `using MP3Sharp;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-назначение"></a>
### Назначение

Поток декодирования MP3 в PCM.

Основной тип `MP3Stream`.

<a name="entry-csharp-using-mp3sharp-когда-использовать"></a>
### Когда использовать

Используйте `MP3Stream`, когда звуковой компонент клиента принимает PCM через `Stream`, а источник содержит сжатые кадры MP3.

<a name="entry-csharp-using-mp3sharp-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using MP3Sharp;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using MP3Sharp;

System.Console.WriteLine(typeof(MP3Stream).Name);
```

<a name="entry-csharp-using-mp3sharp-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using MP3Sharp;
using System;

Console.WriteLine(typeof(System.IO.Stream).IsAssignableFrom(typeof(MP3Stream)));
```

<a name="entry-csharp-using-mp3sharp-см-также"></a>
### См. также

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-microsoft-csharp-runtimebinder"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder)

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-using-microsoftcsharpruntimebinder"></a>
## `using Microsoft.CSharp.RuntimeBinder;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-назначение"></a>
### Назначение

Связующее звено C# разрешает операции dynamic и сообщает об ошибках связывания.

Основной тип `RuntimeBinderException`.

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-когда-использовать"></a>
### Когда использовать

Обработка обращения к отсутствующему члену у объекта с динамической структурой.

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using Microsoft.CSharp.RuntimeBinder;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `Microsoft.CSharp.dll`

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using Microsoft.CSharp.RuntimeBinder;

System.Console.WriteLine(typeof(RuntimeBinderException).Name);
```

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using Microsoft.CSharp.RuntimeBinder;

dynamic value = "ore";
try { Console.WriteLine(value.MissingName); }
catch (RuntimeBinderException) { Console.WriteLine("Member unavailable"); }
```

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-см-также"></a>
### См. также

- [Microsoft Learn · Microsoft.CSharp.RuntimeBinder](https://learn.microsoft.com/dotnet/api/microsoft.csharp.runtimebinder?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.csharp.runtimebinder?view=net-10.0`


<a name="entry-csharp-using-microsoft-csharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp)

<a name="entry-csharp-using-microsoft-csharp-using-microsoftcsharp"></a>
## `using Microsoft.CSharp;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-csharp-назначение"></a>
### Назначение

Провайдер C# для традиционных генераторов на CodeDOM.

Основной тип `CSharpCodeProvider`.

<a name="entry-csharp-using-microsoft-csharp-когда-использовать"></a>
### Когда использовать

Подключите System.CodeDom при сопровождении генерации исходников через CodeDOM. Чтение FileExtension не запускает компилятор.

<a name="entry-csharp-using-microsoft-csharp-подключение-в-движке"></a>
### Подключение в движке

- Требуется дополнительная ссылка на сборку `using Microsoft.CSharp;`
- Сборки `System.CodeDom.dll`
- Сборка перенаправляет типы в другую DLL `System.CodeDom.dll`

<a name="entry-csharp-using-microsoft-csharp-короткий-пример--cs"></a>
### Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using Microsoft.CSharp;

System.Console.WriteLine(typeof(CSharpCodeProvider).Name);
```

<a name="entry-csharp-using-microsoft-csharp-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using Microsoft.CSharp;

using var provider = new CSharpCodeProvider();
Console.WriteLine(provider.FileExtension);
```

<a name="entry-csharp-using-microsoft-csharp-см-также"></a>
### См. также

- [Microsoft Learn · Microsoft.CSharp](https://learn.microsoft.com/dotnet/api/microsoft.csharp?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.csharp?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-microsoft-codeanalysis-csharp-scripting"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting)

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-scripting-using-microsoftcodeanalysiscsharpscripting"></a>
## `using Microsoft.CodeAnalysis.CSharp.Scripting;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-scripting-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.CompilerHost/CSharpScriptCompiler.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-scripting-пример-импорта"></a>
### Пример импорта

```csharp
using Microsoft.CodeAnalysis.CSharp.Scripting;
```


<a name="entry-csharp-using-microsoft-codeanalysis-csharp-syntax"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax)

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-syntax-using-microsoftcodeanalysiscsharpsyntax"></a>
## `using Microsoft.CodeAnalysis.CSharp.Syntax;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-syntax-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceAnalysis.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceSymbols.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CSharpApiCallCatalog.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-syntax-пример-импорта"></a>
### Пример импорта

```csharp
using Microsoft.CodeAnalysis.CSharp.Syntax;
```


<a name="entry-csharp-using-microsoft-codeanalysis-csharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp)

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-using-microsoftcodeanalysiscsharp"></a>
## `using Microsoft.CodeAnalysis.CSharp;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceAnalysis.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceSymbols.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CSharpApiCallCatalog.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-пример-импорта"></a>
### Пример импорта

```csharp
using Microsoft.CodeAnalysis.CSharp;
```


<a name="entry-csharp-using-microsoft-codeanalysis-completion"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion)

<a name="entry-csharp-using-microsoft-codeanalysis-completion-using-microsoftcodeanalysiscompletion"></a>
## `using Microsoft.CodeAnalysis.Completion;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-microsoft-codeanalysis-completion-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.CompilerHost/CSharpLanguageService.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-completion-пример-импорта"></a>
### Пример импорта

```csharp
using Microsoft.CodeAnalysis.Completion;
```


<a name="entry-csharp-using-microsoft-codeanalysis-findsymbols"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols)

<a name="entry-csharp-using-microsoft-codeanalysis-findsymbols-using-microsoftcodeanalysisfindsymbols"></a>
## `using Microsoft.CodeAnalysis.FindSymbols;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-microsoft-codeanalysis-findsymbols-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.CompilerHost/CSharpLanguageService.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-findsymbols-пример-импорта"></a>
### Пример импорта

```csharp
using Microsoft.CodeAnalysis.FindSymbols;
```


<a name="entry-csharp-using-microsoft-codeanalysis-operations"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations)

<a name="entry-csharp-using-microsoft-codeanalysis-operations-using-microsoftcodeanalysisoperations"></a>
## `using Microsoft.CodeAnalysis.Operations;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-microsoft-codeanalysis-operations-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.CompilerHost/CSharpCancellationRewriter.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-operations-пример-импорта"></a>
### Пример импорта

```csharp
using Microsoft.CodeAnalysis.Operations;
```


<a name="entry-csharp-using-microsoft-codeanalysis-quickinfo"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo)

<a name="entry-csharp-using-microsoft-codeanalysis-quickinfo-using-microsoftcodeanalysisquickinfo"></a>
## `using Microsoft.CodeAnalysis.QuickInfo;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-microsoft-codeanalysis-quickinfo-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.CompilerHost/CSharpLanguageService.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-quickinfo-пример-импорта"></a>
### Пример импорта

```csharp
using Microsoft.CodeAnalysis.QuickInfo;
```


<a name="entry-csharp-using-microsoft-codeanalysis-scripting"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting)

<a name="entry-csharp-using-microsoft-codeanalysis-scripting-using-microsoftcodeanalysisscripting"></a>
## `using Microsoft.CodeAnalysis.Scripting;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-microsoft-codeanalysis-scripting-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.CompilerHost/CompilerContext.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CSharpScriptCompiler.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-scripting-пример-импорта"></a>
### Пример импорта

```csharp
using Microsoft.CodeAnalysis.Scripting;
```


<a name="entry-csharp-using-microsoft-codeanalysis-text"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text)

<a name="entry-csharp-using-microsoft-codeanalysis-text-using-microsoftcodeanalysistext"></a>
## `using Microsoft.CodeAnalysis.Text;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-microsoft-codeanalysis-text-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceAnalysis.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CSharpLanguageService.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-text-пример-импорта"></a>
### Пример импорта

```csharp
using Microsoft.CodeAnalysis.Text;
```


<a name="entry-csharp-using-microsoft-codeanalysis"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis)

<a name="entry-csharp-using-microsoft-codeanalysis-using-microsoftcodeanalysis"></a>
## `using Microsoft.CodeAnalysis;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-microsoft-codeanalysis-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.CompilerHost/CompilerContext.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceAnalysis.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceSymbols.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-пример-импорта"></a>
### Пример импорта

```csharp
using Microsoft.CodeAnalysis;
```


<a name="entry-csharp-using-microsoft-sqlserver-server"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server)

<a name="entry-csharp-using-microsoft-sqlserver-server-using-microsoftsqlserverserver"></a>
## `using Microsoft.SqlServer.Server;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-sqlserver-server-назначение"></a>
### Назначение

Типы метаданных, записей и пользовательских типов прежнего SQL Server API.

Основной тип `SqlMetaData`.

<a name="entry-csharp-using-microsoft-sqlserver-server-когда-использовать"></a>
### Когда использовать

Объявление схемы табличного параметра в существующем проекте с System.Data.SqlClient. Подключите пакет провайдера.

<a name="entry-csharp-using-microsoft-sqlserver-server-подключение-в-движке"></a>
### Подключение в движке

- Требуется дополнительная ссылка на сборку `using Microsoft.SqlServer.Server;`
- Сборки `System.Data.SqlClient.dll`
- Сборка перенаправляет типы в другую DLL `System.Data.SqlClient.dll`

<a name="entry-csharp-using-microsoft-sqlserver-server-короткий-пример--cs"></a>
### Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using Microsoft.SqlServer.Server;

System.Console.WriteLine(typeof(SqlMetaData).Name);
```

<a name="entry-csharp-using-microsoft-sqlserver-server-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using Microsoft.SqlServer.Server;

var column = new SqlMetaData("Quantity", System.Data.SqlDbType.Int);
Console.WriteLine(column.Name);
```

<a name="entry-csharp-using-microsoft-sqlserver-server-см-также"></a>
### См. также

- [Microsoft Learn · Microsoft.SqlServer.Server](https://learn.microsoft.com/dotnet/api/microsoft.sqlserver.server?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.sqlserver.server?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-microsoft-visualbasic-compilerservices"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices)

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-using-microsoftvisualbasiccompilerservices"></a>
## `using Microsoft.VisualBasic.CompilerServices;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-назначение"></a>
### Назначение

Служебные операции, реализующие семантику компилятора Visual Basic.

Основной тип `Conversions`.

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-когда-использовать"></a>
### Когда использовать

Адаптер совместимости, где требуется преобразование точно по правилам Visual Basic.

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using Microsoft.VisualBasic.CompilerServices;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `Microsoft.VisualBasic.Core.dll`
- Сборка перенаправляет типы в другую DLL `Microsoft.VisualBasic.Core.dll`

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using Microsoft.VisualBasic.CompilerServices;

System.Console.WriteLine(typeof(Conversions).Name);
```

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using Microsoft.VisualBasic.CompilerServices;

int count = Conversions.ToInteger("42");
Console.WriteLine(count + 1);
```

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-см-также"></a>
### См. также

- [Microsoft Learn · Microsoft.VisualBasic.CompilerServices](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic.compilerservices?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic.compilerservices?view=net-10.0`


<a name="entry-csharp-using-microsoft-visualbasic-fileio"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio)

<a name="entry-csharp-using-microsoft-visualbasic-fileio-using-microsoftvisualbasicfileio"></a>
## `using Microsoft.VisualBasic.FileIO;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-visualbasic-fileio-назначение"></a>
### Назначение

Парсеры текста и файловые операции из Visual Basic FileSystem.

Основной тип `TextFieldParser`.

<a name="entry-csharp-using-microsoft-visualbasic-fileio-когда-использовать"></a>
### Когда использовать

Чтение таблицы с кавычками и запятыми внутри полей.

<a name="entry-csharp-using-microsoft-visualbasic-fileio-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using Microsoft.VisualBasic.FileIO;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `Microsoft.VisualBasic.Core.dll`
- Сборка перенаправляет типы в другую DLL `Microsoft.VisualBasic.Core.dll`

<a name="entry-csharp-using-microsoft-visualbasic-fileio-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using Microsoft.VisualBasic.FileIO;

System.Console.WriteLine(typeof(TextFieldParser).Name);
```

<a name="entry-csharp-using-microsoft-visualbasic-fileio-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using Microsoft.VisualBasic.FileIO;

using var input = new System.IO.StringReader("\"Iron, pure\",42");
using var parser = new TextFieldParser(input);
parser.SetDelimiters(",");
Console.WriteLine(parser.ReadFields()![0]);
```

<a name="entry-csharp-using-microsoft-visualbasic-fileio-см-также"></a>
### См. также

- [Microsoft Learn · Microsoft.VisualBasic.FileIO](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic.fileio?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic.fileio?view=net-10.0`


<a name="entry-csharp-using-microsoft-visualbasic"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic)

<a name="entry-csharp-using-microsoft-visualbasic-using-microsoftvisualbasic"></a>
## `using Microsoft.VisualBasic;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-visualbasic-назначение"></a>
### Назначение

Функции строк и преобразований, общие с Visual Basic.

Основной тип `Strings`.

<a name="entry-csharp-using-microsoft-visualbasic-когда-использовать"></a>
### Когда использовать

Перенос подпрограммы Visual Basic, извлекающей последние символы идентификатора.

<a name="entry-csharp-using-microsoft-visualbasic-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using Microsoft.VisualBasic;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `Microsoft.VisualBasic.Core.dll`
- Сборка перенаправляет типы в другую DLL `Microsoft.VisualBasic.Core.dll`, `System.CodeDom.dll`

<a name="entry-csharp-using-microsoft-visualbasic-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using Microsoft.VisualBasic;

System.Console.WriteLine(typeof(Strings).Name);
```

<a name="entry-csharp-using-microsoft-visualbasic-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using Microsoft.VisualBasic;

Console.WriteLine(Strings.Right("ore-0042", 4));
```

<a name="entry-csharp-using-microsoft-visualbasic-см-также"></a>
### См. также

- [Microsoft Learn · Microsoft.VisualBasic](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic?view=net-10.0`


<a name="entry-csharp-using-microsoft-web-webview2-core"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core)

<a name="entry-csharp-using-microsoft-web-webview2-core-using-microsoftwebwebview2core"></a>
## `using Microsoft.Web.WebView2.Core;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-microsoft-web-webview2-core-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.TheiaHost/Program.cs`
- `Project_Manager/src/ClassicUO.Manager/ManagerWebViewResources.cs`
- `Project_Manager/src/ClassicUO.Manager/Program.cs`

<a name="entry-csharp-using-microsoft-web-webview2-core-пример-импорта"></a>
### Пример импорта

```csharp
using Microsoft.Web.WebView2.Core;
```


<a name="entry-csharp-using-microsoft-web-webview2-winforms"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms)

<a name="entry-csharp-using-microsoft-web-webview2-winforms-using-microsoftwebwebview2winforms"></a>
## `using Microsoft.Web.WebView2.WinForms;`

[C#](RU-CSharp-Using-Index)

Пространство имён используется в исходном коде проекта. Для подключения нужна ссылка на соответствующую сборку.

<a name="entry-csharp-using-microsoft-web-webview2-winforms-где-используется"></a>
### Где используется

- `Project_Full/src/ClassicUO.TheiaHost/Program.cs`
- `Project_Manager/src/ClassicUO.Manager/ManagerWebViewLifecycle.cs`
- `Project_Manager/src/ClassicUO.Manager/Program.cs`

<a name="entry-csharp-using-microsoft-web-webview2-winforms-пример-импорта"></a>
### Пример импорта

```csharp
using Microsoft.Web.WebView2.WinForms;
```


<a name="entry-csharp-using-microsoft-win32-safehandles"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles)

<a name="entry-csharp-using-microsoft-win32-safehandles-using-microsoftwin32safehandles"></a>
## `using Microsoft.Win32.SafeHandles;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-win32-safehandles-назначение"></a>
### Назначение

Управляемые обёртки дескрипторов операционной системы.

Основной тип `SafeFileHandle`.

<a name="entry-csharp-using-microsoft-win32-safehandles-когда-использовать"></a>
### Когда использовать

Явное указание владельца нативного дескриптора. Передавайте ownsHandle при владении его жизненным циклом.

<a name="entry-csharp-using-microsoft-win32-safehandles-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using Microsoft.Win32.SafeHandles;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `Microsoft.Win32.Registry.dll`, `System.Diagnostics.Process.dll`, `System.IO.MemoryMappedFiles.dll`, `System.IO.Pipes.dll`, `System.Private.CoreLib.dll`, `System.Security.Cryptography.dll`, `System.Security.Principal.Windows.dll`
- Сборка перенаправляет типы в другую DLL `Microsoft.Win32.Registry.dll`, `System.Diagnostics.Process.dll`, `System.IO.MemoryMappedFiles.dll`, `System.IO.Pipes.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Cryptography.dll`, `System.Security.Principal.Windows.dll`

<a name="entry-csharp-using-microsoft-win32-safehandles-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using Microsoft.Win32.SafeHandles;

System.Console.WriteLine(typeof(SafeFileHandle).Name);
```

<a name="entry-csharp-using-microsoft-win32-safehandles-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using Microsoft.Win32.SafeHandles;

using var sentinel = new SafeFileHandle(IntPtr.Zero, ownsHandle: false);
Console.WriteLine(sentinel.IsInvalid);
```

<a name="entry-csharp-using-microsoft-win32-safehandles-см-также"></a>
### См. также

- [Microsoft Learn · Microsoft.Win32.SafeHandles](https://learn.microsoft.com/dotnet/api/microsoft.win32.safehandles?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.win32.safehandles?view=net-10.0`


<a name="entry-csharp-using-microsoft-win32"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32)

<a name="entry-csharp-using-microsoft-win32-using-microsoftwin32"></a>
## `using Microsoft.Win32;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-win32-назначение"></a>
### Назначение

Разделы реестра Windows, корневые кусты и выбор представления реестра.

Основной тип `RegistryHive`.

<a name="entry-csharp-using-microsoft-win32-когда-использовать"></a>
### Когда использовать

Указание области хранения настройки в Windows-утилите. Пример читает значение перечисления.

<a name="entry-csharp-using-microsoft-win32-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using Microsoft.Win32;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `Microsoft.Win32.Registry.dll`
- Сборка перенаправляет типы в другую DLL `Microsoft.Win32.Registry.dll`, `Microsoft.Win32.SystemEvents.dll`

<a name="entry-csharp-using-microsoft-win32-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using Microsoft.Win32;

System.Console.WriteLine(typeof(RegistryHive).Name);
```

<a name="entry-csharp-using-microsoft-win32-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using Microsoft.Win32;

if (OperatingSystem.IsWindows())
{
    RegistryHive scope = RegistryHive.CurrentUser;
    Console.WriteLine(scope);
}
```

<a name="entry-csharp-using-microsoft-win32-см-также"></a>
### См. также

- [Microsoft Learn · Microsoft.Win32](https://learn.microsoft.com/dotnet/api/microsoft.win32?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.win32?view=net-10.0`


<a name="entry-csharp-using-microsoft-xna-framework-audio"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio)

<a name="entry-csharp-using-microsoft-xna-framework-audio-using-microsoftxnaframeworkaudio"></a>
## `using Microsoft.Xna.Framework.Audio;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-audio-назначение"></a>
### Назначение

Звуковые эффекты, потоки звука и форматы каналов FNA.

Основной тип `AudioChannels`.

<a name="entry-csharp-using-microsoft-xna-framework-audio-когда-использовать"></a>
### Когда использовать

Указание ожидаемой конфигурации каналов при подготовке метаданных звука.

<a name="entry-csharp-using-microsoft-xna-framework-audio-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using Microsoft.Xna.Framework.Audio;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-audio-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using Microsoft.Xna.Framework.Audio;

System.Console.WriteLine(typeof(AudioChannels).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-audio-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using Microsoft.Xna.Framework.Audio;

AudioChannels layout = AudioChannels.Stereo;
Console.WriteLine((int)layout);
```

<a name="entry-csharp-using-microsoft-xna-framework-audio-см-также"></a>
### См. также

- [FNA](https://fna-xna.github.io/)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-content"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content)

<a name="entry-csharp-using-microsoft-xna-framework-content-using-microsoftxnaframeworkcontent"></a>
## `using Microsoft.Xna.Framework.Content;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-content-назначение"></a>
### Назначение

Загрузка содержимого и метаданные сериализации скомпилированных ресурсов XNA/FNA.

Основной тип `ContentSerializerAttribute`.

<a name="entry-csharp-using-microsoft-xna-framework-content-когда-использовать"></a>
### Когда использовать

Чтение параметров модели ресурса перед запуском графики или звука.

<a name="entry-csharp-using-microsoft-xna-framework-content-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using Microsoft.Xna.Framework.Content;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-content-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using Microsoft.Xna.Framework.Content;

System.Console.WriteLine(typeof(ContentSerializerAttribute).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-content-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using Microsoft.Xna.Framework.Content;

var field = new ContentSerializerAttribute { Optional = true };
Console.WriteLine(field.Optional);
```

<a name="entry-csharp-using-microsoft-xna-framework-content-см-также"></a>
### См. также

- [FNA](https://fna-xna.github.io/)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-design"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design)

<a name="entry-csharp-using-microsoft-xna-framework-design-using-microsoftxnaframeworkdesign"></a>
## `using Microsoft.Xna.Framework.Design;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-design-назначение"></a>
### Назначение

Преобразователи математических типов FNA для редакторов.

Основной тип `Vector2Converter`.

<a name="entry-csharp-using-microsoft-xna-framework-design-когда-использовать"></a>
### Когда использовать

Подготовка значения вектора для редактора свойств, который использует TypeConverter.

<a name="entry-csharp-using-microsoft-xna-framework-design-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using Microsoft.Xna.Framework.Design;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-design-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using Microsoft.Xna.Framework.Design;

System.Console.WriteLine(typeof(Vector2Converter).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-design-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using Microsoft.Xna.Framework.Design;

var converter = new Vector2Converter();
Console.WriteLine(converter.CanConvertTo(typeof(string)));
```

<a name="entry-csharp-using-microsoft-xna-framework-design-см-также"></a>
### См. также

- [FNA](https://fna-xna.github.io/)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector)

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-using-microsoftxnaframeworkgraphicspackedvector"></a>
## `using Microsoft.Xna.Framework.Graphics.PackedVector;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-назначение"></a>
### Назначение

Компактные форматы составляющих вершин и пикселей.

Основной тип `HalfVector2`.

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-когда-использовать"></a>
### Когда использовать

Упаковка двух чисел для формата с половинной точностью и проверка результата после распаковки.

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using Microsoft.Xna.Framework.Graphics.PackedVector;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using Microsoft.Xna.Framework.Graphics.PackedVector;

System.Console.WriteLine(typeof(HalfVector2).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using Microsoft.Xna.Framework.Graphics.PackedVector;

var packed = new HalfVector2(0.5f, 1f);
Console.WriteLine(packed.ToVector2().X);
```

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-см-также"></a>
### См. также

- [FNA](https://fna-xna.github.io/)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-graphics"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics)

<a name="entry-csharp-using-microsoft-xna-framework-graphics-using-microsoftxnaframeworkgraphics"></a>
## `using Microsoft.Xna.Framework.Graphics;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-graphics-назначение"></a>
### Назначение

Графические API устройств, текстур, эффектов, проекции и отрисовки.

Основной тип `Viewport`.

<a name="entry-csharp-using-microsoft-xna-framework-graphics-когда-использовать"></a>
### Когда использовать

Расчёт пропорций области отображения для оверлея.

<a name="entry-csharp-using-microsoft-xna-framework-graphics-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using Microsoft.Xna.Framework.Graphics;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Renderer.dll`, `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-graphics-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using Microsoft.Xna.Framework.Graphics;

System.Console.WriteLine(typeof(Viewport).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-graphics-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using Microsoft.Xna.Framework.Graphics;

var viewport = new Viewport(0, 0, 1920, 1080);
Console.WriteLine(viewport.AspectRatio);
```

<a name="entry-csharp-using-microsoft-xna-framework-graphics-см-также"></a>
### См. также

- [FNA](https://fna-xna.github.io/)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-input-touch"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch)

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-using-microsoftxnaframeworkinputtouch"></a>
## `using Microsoft.Xna.Framework.Input.Touch;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-назначение"></a>
### Назначение

Касания, жесты и возможности сенсорного устройства.

Основной тип `TouchLocationState`.

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-когда-использовать"></a>
### Когда использовать

Обработка переходов между нажатием, перемещением и отпусканием касания.

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using Microsoft.Xna.Framework.Input.Touch;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using Microsoft.Xna.Framework.Input.Touch;

System.Console.WriteLine(typeof(TouchLocationState).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using Microsoft.Xna.Framework.Input.Touch;

TouchLocationState state = TouchLocationState.Pressed;
Console.WriteLine(state == TouchLocationState.Pressed);
```

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-см-также"></a>
### См. также

- [FNA](https://fna-xna.github.io/)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-input"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input)

<a name="entry-csharp-using-microsoft-xna-framework-input-using-microsoftxnaframeworkinput"></a>
## `using Microsoft.Xna.Framework.Input;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-input-назначение"></a>
### Назначение

Клавиатура, геймпад, мышь и типы их состояния.

Основной тип `Keys`.

<a name="entry-csharp-using-microsoft-xna-framework-input-когда-использовать"></a>
### Когда использовать

Представление выбранной клавиши в модели настроек до опроса устройства.

<a name="entry-csharp-using-microsoft-xna-framework-input-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using Microsoft.Xna.Framework.Input;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-input-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using Microsoft.Xna.Framework.Input;

System.Console.WriteLine(typeof(Keys).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-input-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using Microsoft.Xna.Framework.Input;

Keys hotkey = Keys.F5;
Console.WriteLine(hotkey);
```

<a name="entry-csharp-using-microsoft-xna-framework-input-см-также"></a>
### См. также

- [FNA](https://fna-xna.github.io/)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-media"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media)

<a name="entry-csharp-using-microsoft-xna-framework-media-using-microsoftxnaframeworkmedia"></a>
## `using Microsoft.Xna.Framework.Media;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-media-назначение"></a>
### Назначение

Состояния воспроизведения, музыкальные и видеоресурсы FNA.

Основной тип `MediaState`.

<a name="entry-csharp-using-microsoft-xna-framework-media-когда-использовать"></a>
### Когда использовать

Обновление индикатора по состоянию записи. В примере используется пауза.

<a name="entry-csharp-using-microsoft-xna-framework-media-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using Microsoft.Xna.Framework.Media;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-media-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using Microsoft.Xna.Framework.Media;

System.Console.WriteLine(typeof(MediaState).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-media-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using Microsoft.Xna.Framework.Media;

MediaState state = MediaState.Paused;
Console.WriteLine(state == MediaState.Playing ? "Playing" : "Idle");
```

<a name="entry-csharp-using-microsoft-xna-framework-media-см-также"></a>
### См. также

- [FNA](https://fna-xna.github.io/)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-storage"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage)

<a name="entry-csharp-using-microsoft-xna-framework-storage-using-microsoftxnaframeworkstorage"></a>
## `using Microsoft.Xna.Framework.Storage;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-storage-назначение"></a>
### Назначение

XNA-совместимые устройства хранения и контейнеры сохранений.

Основной тип `StorageContainer`.

<a name="entry-csharp-using-microsoft-xna-framework-storage-когда-использовать"></a>
### Когда использовать

Проверка API файлов сохранений при переносе проекта. Доступ к данным требует инициализации контейнера.

<a name="entry-csharp-using-microsoft-xna-framework-storage-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using Microsoft.Xna.Framework.Storage;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-storage-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using Microsoft.Xna.Framework.Storage;

System.Console.WriteLine(typeof(StorageContainer).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-storage-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using Microsoft.Xna.Framework.Storage;

Console.WriteLine(typeof(StorageContainer).FullName);
```

<a name="entry-csharp-using-microsoft-xna-framework-storage-см-также"></a>
### См. также

- [FNA](https://fna-xna.github.io/)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework)

<a name="entry-csharp-using-microsoft-xna-framework-using-microsoftxnaframework"></a>
## `using Microsoft.Xna.Framework;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-назначение"></a>
### Назначение

Геометрия, цвета, математика и компоненты игры из XNA-совместимой FNA.

Основной тип `Vector2`.

<a name="entry-csharp-using-microsoft-xna-framework-когда-использовать"></a>
### Когда использовать

Вычисление расстояния или прямоугольника отрисовки без запуска графики.

<a name="entry-csharp-using-microsoft-xna-framework-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using Microsoft.Xna.Framework;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using Microsoft.Xna.Framework;

System.Console.WriteLine(typeof(Vector2).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using Microsoft.Xna.Framework;

Console.WriteLine(Vector2.Distance(new Vector2(0, 0), new Vector2(3, 4)));
```

<a name="entry-csharp-using-microsoft-xna-framework-см-также"></a>
### См. также

- [FNA](https://fna-xna.github.io/)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-sdl2"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2)

<a name="entry-csharp-using-sdl2-using-sdl2"></a>
## `using SDL2;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-sdl2-назначение"></a>
### Назначение

Нативный интерфейс SDL 2 для графики и ввода.

Основной тип `SDL`.

<a name="entry-csharp-using-sdl2-когда-использовать"></a>
### Когда использовать

Сверяйте тип `SDL` из сборки SDL 2, когда тест графического клиента должен подтвердить, какой нативный провайдер обслуживает окно и ввод.

<a name="entry-csharp-using-sdl2-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using SDL2;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `FNA.dll`

<a name="entry-csharp-using-sdl2-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using SDL2;

System.Console.WriteLine(typeof(SDL).Name);
```

<a name="entry-csharp-using-sdl2-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using SDL2;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

<a name="entry-csharp-using-sdl2-см-также"></a>
### См. также

- [FNA](https://fna-xna.github.io/)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-sdl3"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3)

<a name="entry-csharp-using-sdl3-using-sdl3"></a>
## `using SDL3;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-sdl3-назначение"></a>
### Назначение

Нативный интерфейс SDL 3 для графики и ввода.

Основной тип `SDL`.

<a name="entry-csharp-using-sdl3-когда-использовать"></a>
### Когда использовать

Сверяйте тип `SDL` из сборки SDL 3, когда проверяете конфигурацию клиента для провайдера SDL 3 и совместимость нативной библиотеки.

<a name="entry-csharp-using-sdl3-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using SDL3;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `FNA.dll`

<a name="entry-csharp-using-sdl3-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using SDL3;

System.Console.WriteLine(typeof(SDL).Name);
```

<a name="entry-csharp-using-sdl3-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using SDL3;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

<a name="entry-csharp-using-sdl3-см-также"></a>
### См. также

- [FNA](https://fna-xna.github.io/)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-stbrectpacksharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp)

<a name="entry-csharp-using-stbrectpacksharp-using-stbrectpacksharp"></a>
## `using StbRectPackSharp;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-stbrectpacksharp-назначение"></a>
### Назначение

Упаковка прямоугольников в атласы текстур.

Основной тип `Packer`.

<a name="entry-csharp-using-stbrectpacksharp-когда-использовать"></a>
### Когда использовать

Используйте `Packer` в графическом коде, когда несколько небольших спрайтов нужно разместить прямоугольниками в одном атласе текстур.

<a name="entry-csharp-using-stbrectpacksharp-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using StbRectPackSharp;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Utility.dll`

<a name="entry-csharp-using-stbrectpacksharp-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using StbRectPackSharp;

System.Console.WriteLine(typeof(Packer).Name);
```

<a name="entry-csharp-using-stbrectpacksharp-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using StbRectPackSharp;
using System;

Console.WriteLine(typeof(Packer).Assembly.GetName().Name);
```

<a name="entry-csharp-using-stbrectpacksharp-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-stbtexteditsharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp)

<a name="entry-csharp-using-stbtexteditsharp-using-stbtexteditsharp"></a>
## `using StbTextEditSharp;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-stbtexteditsharp-назначение"></a>
### Назначение

Состояние редактирования, курсор, выделение и отмена в текстовых полях.

Основной тип `TextEdit`.

<a name="entry-csharp-using-stbtexteditsharp-когда-использовать"></a>
### Когда использовать

Используйте `TextEdit` в своём поле ввода, когда управление курсором, выделением и отменой изменений нужно отделить от отрисовки текста.

<a name="entry-csharp-using-stbtexteditsharp-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using StbTextEditSharp;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Utility.dll`

<a name="entry-csharp-using-stbtexteditsharp-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using StbTextEditSharp;

System.Console.WriteLine(typeof(TextEdit).Name);
```

<a name="entry-csharp-using-stbtexteditsharp-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using StbTextEditSharp;
using System;

Console.WriteLine(typeof(TextEdit).Assembly.GetName().Name);
```

<a name="entry-csharp-using-stbtexteditsharp-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-buffers-binary"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary)

<a name="entry-csharp-using-system-buffers-binary-using-systembuffersbinary"></a>
## `using System.Buffers.Binary;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-buffers-binary-назначение"></a>
### Назначение

Чтение и запись примитивов с явным порядком байтов.

Основной тип `BinaryPrimitives`.

<a name="entry-csharp-using-system-buffers-binary-когда-использовать"></a>
### Когда использовать

Декодирование заголовка по правилам его формата без изменения исходного буфера.

<a name="entry-csharp-using-system-buffers-binary-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Buffers.Binary;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Memory.dll`, `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-buffers-binary-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Buffers.Binary;

System.Console.WriteLine(typeof(BinaryPrimitives).Name);
```

<a name="entry-csharp-using-system-buffers-binary-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Buffers.Binary;

byte[] field = [0x01, 0x2C];
Console.WriteLine(BinaryPrimitives.ReadUInt16BigEndian(field));
```

<a name="entry-csharp-using-system-buffers-binary-см-также"></a>
### См. также

- [Microsoft Learn · System.Buffers.Binary](https://learn.microsoft.com/dotnet/api/system.buffers.binary?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers.binary?view=net-10.0`


<a name="entry-csharp-using-system-buffers-text"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text)

<a name="entry-csharp-using-system-buffers-text-using-systembufferstext"></a>
## `using System.Buffers.Text;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-buffers-text-назначение"></a>
### Назначение

Разбор и форматирование значений непосредственно в буфере UTF-8.

Основной тип `Utf8Parser`.

<a name="entry-csharp-using-system-buffers-text-когда-использовать"></a>
### Когда использовать

Чтение начального числа и сохранение смещения для разбора следующего поля.

<a name="entry-csharp-using-system-buffers-text-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Buffers.Text;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-buffers-text-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Buffers.Text;

System.Console.WriteLine(typeof(Utf8Parser).Name);
```

<a name="entry-csharp-using-system-buffers-text-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Buffers.Text;

if (Utf8Parser.TryParse("42,iron"u8, out int amount, out int consumed))
    Console.WriteLine($"{amount} ({consumed} bytes)");
```

<a name="entry-csharp-using-system-buffers-text-см-также"></a>
### См. также

- [Microsoft Learn · System.Buffers.Text](https://learn.microsoft.com/dotnet/api/system.buffers.text?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers.text?view=net-10.0`


<a name="entry-csharp-using-system-buffers"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers)

<a name="entry-csharp-using-system-buffers-using-systembuffers"></a>
## `using System.Buffers;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-buffers-назначение"></a>
### Назначение

Пулы памяти и абстракции буферов для работы через Span.

Основной тип `ArrayPool<T>`.

<a name="entry-csharp-using-system-buffers-когда-использовать"></a>
### Когда использовать

Аренда временного массива при разборе данных. Возвращайте массив даже при ошибке.

<a name="entry-csharp-using-system-buffers-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Buffers;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Memory.dll`, `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-buffers-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Buffers;

System.Console.WriteLine(typeof(ArrayPool<int>).Name);
```

<a name="entry-csharp-using-system-buffers-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Buffers;

byte[] buffer = ArrayPool<byte>.Shared.Rent(16);
try { buffer[0] = 42; Console.WriteLine(buffer[0]); }
finally { ArrayPool<byte>.Shared.Return(buffer); }
```

<a name="entry-csharp-using-system-buffers-см-также"></a>
### См. также

- [Microsoft Learn · System.Buffers](https://learn.microsoft.com/dotnet/api/system.buffers?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers?view=net-10.0`


<a name="entry-csharp-using-system-codedom-compiler"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler)

<a name="entry-csharp-using-system-codedom-compiler-using-systemcodedomcompiler"></a>
## `using System.CodeDom.Compiler;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-codedom-compiler-назначение"></a>
### Назначение

Метаданные и типы инфраструктуры для генераторов исходников. GeneratedCodeAttribute есть в ядре среды выполнения.

Основной тип `GeneratedCodeAttribute`.

<a name="entry-csharp-using-system-codedom-compiler-когда-использовать"></a>
### Когда использовать

Пометка сгенерированного объявления именем и версией создавшего его инструмента.

<a name="entry-csharp-using-system-codedom-compiler-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.CodeDom.Compiler;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.CodeDom.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-codedom-compiler-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.CodeDom.Compiler;

System.Console.WriteLine(typeof(GeneratedCodeAttribute).Name);
```

<a name="entry-csharp-using-system-codedom-compiler-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.CodeDom.Compiler;

var origin = new GeneratedCodeAttribute("ExampleGenerator", "1.0");
Console.WriteLine(origin.Tool);
```

<a name="entry-csharp-using-system-codedom-compiler-см-также"></a>
### См. также

- [Microsoft Learn · System.CodeDom.Compiler](https://learn.microsoft.com/dotnet/api/system.codedom.compiler?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.codedom.compiler?view=net-10.0`


<a name="entry-csharp-using-system-codedom"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom)

<a name="entry-csharp-using-system-codedom-using-systemcodedom"></a>
## `using System.CodeDom;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-codedom-назначение"></a>
### Назначение

Объектное дерево для представления исходного кода.

Основной тип `CodeTypeDeclaration`.

<a name="entry-csharp-using-system-codedom-когда-использовать"></a>
### Когда использовать

Построение модели класса перед генерацией исходника в существующем конвейере CodeDOM. Требуется System.CodeDom.

<a name="entry-csharp-using-system-codedom-подключение-в-движке"></a>
### Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.CodeDom;`
- Сборки `System.CodeDom.dll`
- Сборка перенаправляет типы в другую DLL `System.CodeDom.dll`

<a name="entry-csharp-using-system-codedom-короткий-пример--cs"></a>
### Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.CodeDom;

System.Console.WriteLine(typeof(CodeTypeDeclaration).Name);
```

<a name="entry-csharp-using-system-codedom-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.CodeDom;

var model = new CodeTypeDeclaration("LootSummary");
model.Members.Add(new CodeMemberField(typeof(int), "Count"));
Console.WriteLine(model.Members.Count);
```

<a name="entry-csharp-using-system-codedom-см-также"></a>
### См. также

- [Microsoft Learn · System.CodeDom](https://learn.microsoft.com/dotnet/api/system.codedom?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.codedom?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-collections-concurrent"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent)

<a name="entry-csharp-using-system-collections-concurrent-using-systemcollectionsconcurrent"></a>
## `using System.Collections.Concurrent;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-concurrent-назначение"></a>
### Назначение

Потокобезопасные контейнеры для общих данных.

Основной тип `ConcurrentQueue<T>`.

<a name="entry-csharp-using-system-collections-concurrent-когда-использовать"></a>
### Когда использовать

Передача неизменяемых сообщений между одновременно работающими задачами через очередь.

<a name="entry-csharp-using-system-collections-concurrent-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Collections.Concurrent;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Collections.Concurrent.dll`, `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Collections.Concurrent.dll`, `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-collections-concurrent-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Collections.Concurrent;

System.Console.WriteLine(typeof(ConcurrentQueue<int>).Name);
```

<a name="entry-csharp-using-system-collections-concurrent-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Collections.Concurrent;

var queue = new ConcurrentQueue<string>();
queue.Enqueue("Inventory refreshed");
if (queue.TryDequeue(out var message)) Console.WriteLine(message);
```

<a name="entry-csharp-using-system-collections-concurrent-см-также"></a>
### См. также

- [Microsoft Learn · System.Collections.Concurrent](https://learn.microsoft.com/dotnet/api/system.collections.concurrent?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.concurrent?view=net-10.0`


<a name="entry-csharp-using-system-collections-frozen"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen)

<a name="entry-csharp-using-system-collections-frozen-using-systemcollectionsfrozen"></a>
## `using System.Collections.Frozen;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-frozen-назначение"></a>
### Назначение

Неизменяемые коллекции, оптимизированные для чтения после построения.

Основной тип `FrozenDictionary<TKey,TValue>`.

<a name="entry-csharp-using-system-collections-frozen-когда-использовать"></a>
### Когда использовать

Подготовка фиксированного словаря предметов для множества обращений.

<a name="entry-csharp-using-system-collections-frozen-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Collections.Frozen;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Collections.Immutable.dll`

<a name="entry-csharp-using-system-collections-frozen-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Collections.Frozen;

System.Console.WriteLine(typeof(FrozenDictionary<string,int>).Name);
```

<a name="entry-csharp-using-system-collections-frozen-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Collections.Frozen;
using System.Collections.Generic;

var items = new Dictionary<int, string> { [42] = "iron" }.ToFrozenDictionary();
Console.WriteLine(items[42]);
```

<a name="entry-csharp-using-system-collections-frozen-см-также"></a>
### См. также

- [Microsoft Learn · System.Collections.Frozen](https://learn.microsoft.com/dotnet/api/system.collections.frozen?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.frozen?view=net-10.0`


<a name="entry-csharp-using-system-collections-immutable"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable)

<a name="entry-csharp-using-system-collections-immutable-using-systemcollectionsimmutable"></a>
## `using System.Collections.Immutable;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-immutable-назначение"></a>
### Назначение

Неизменяемые коллекции, возвращающие новое значение при изменении.

Основной тип `ImmutableArray<T>`.

<a name="entry-csharp-using-system-collections-immutable-когда-использовать"></a>
### Когда использовать

Публикация снимка идентификаторов и создание следующего снимка без изменения первого.

<a name="entry-csharp-using-system-collections-immutable-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Collections.Immutable;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Collections.Immutable.dll`

<a name="entry-csharp-using-system-collections-immutable-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Collections.Immutable;

System.Console.WriteLine(typeof(ImmutableArray<int>).Name);
```

<a name="entry-csharp-using-system-collections-immutable-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Collections.Immutable;

var before = ImmutableArray.Create(12, 18);
var after = before.Add(25);
Console.WriteLine($"{before.Length} -> {after.Length}");
```

<a name="entry-csharp-using-system-collections-immutable-см-также"></a>
### См. также

- [Microsoft Learn · System.Collections.Immutable](https://learn.microsoft.com/dotnet/api/system.collections.immutable?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable?view=net-10.0`


<a name="entry-csharp-using-system-collections-objectmodel"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel)

<a name="entry-csharp-using-system-collections-objectmodel-using-systemcollectionsobjectmodel"></a>
## `using System.Collections.ObjectModel;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-objectmodel-назначение"></a>
### Назначение

Обёртки коллекций, в том числе уведомляющие об изменении списка.

Основной тип `ObservableCollection<T>`.

<a name="entry-csharp-using-system-collections-objectmodel-когда-использовать"></a>
### Когда использовать

Привязка изменяемого списка к интерфейсу и наблюдение за добавлениями.

<a name="entry-csharp-using-system-collections-objectmodel-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Collections.ObjectModel;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.ObjectModel.dll`, `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-collections-objectmodel-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Collections.ObjectModel;

System.Console.WriteLine(typeof(ObservableCollection<int>).Name);
```

<a name="entry-csharp-using-system-collections-objectmodel-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Collections.ObjectModel;

var lines = new ObservableCollection<string>();
lines.CollectionChanged += (_, change) => Console.WriteLine(change.Action);
lines.Add("Ready");
```

<a name="entry-csharp-using-system-collections-objectmodel-см-также"></a>
### См. также

- [Microsoft Learn · System.Collections.ObjectModel](https://learn.microsoft.com/dotnet/api/system.collections.objectmodel?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.objectmodel?view=net-10.0`


<a name="entry-csharp-using-system-collections-specialized"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized)

<a name="entry-csharp-using-system-collections-specialized-using-systemcollectionsspecialized"></a>
## `using System.Collections.Specialized;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-specialized-назначение"></a>
### Назначение

Коллекции для пар имя/значение и специальных правил порядка элементов.

Основной тип `NameValueCollection`.

<a name="entry-csharp-using-system-collections-specialized-когда-использовать"></a>
### Когда использовать

Чтение нескольких значений одного ключа в старом формате конфигурации.

<a name="entry-csharp-using-system-collections-specialized-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Collections.Specialized;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Collections.NonGeneric.dll`, `System.Collections.Specialized.dll`, `System.ObjectModel.dll`
- Сборка перенаправляет типы в другую DLL `System.Collections.NonGeneric.dll`, `System.Collections.Specialized.dll`, `System.ObjectModel.dll`

<a name="entry-csharp-using-system-collections-specialized-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Collections.Specialized;

System.Console.WriteLine(typeof(NameValueCollection).Name);
```

<a name="entry-csharp-using-system-collections-specialized-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Collections.Specialized;

var options = new NameValueCollection();
options.Add("filter", "ore");
options.Add("filter", "wood");
Console.WriteLine(string.Join(", ", options.GetValues("filter")!));
```

<a name="entry-csharp-using-system-collections-specialized-см-также"></a>
### См. также

- [Microsoft Learn · System.Collections.Specialized](https://learn.microsoft.com/dotnet/api/system.collections.specialized?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.specialized?view=net-10.0`


<a name="entry-csharp-using-system-collections"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections)

<a name="entry-csharp-using-system-collections-using-systemcollections"></a>
## `using System.Collections;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-назначение"></a>
### Назначение

Необобщённые интерфейсы и контейнеры.

Основной тип `ArrayList`.

<a name="entry-csharp-using-system-collections-когда-использовать"></a>
### Когда использовать

Адаптация прежнего API, принимающего IList и возвращающего элементы как object.

<a name="entry-csharp-using-system-collections-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Collections;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Collections.NonGeneric.dll`, `System.Collections.dll`, `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Collections.NonGeneric.dll`, `System.Collections.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-collections-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Collections;

System.Console.WriteLine(typeof(ArrayList).Name);
```

<a name="entry-csharp-using-system-collections-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Collections;

IList oldList = new ArrayList { "iron", "copper" };
Console.WriteLine(oldList.Count);
```

<a name="entry-csharp-using-system-collections-см-также"></a>
### См. также

- [Microsoft Learn · System.Collections](https://learn.microsoft.com/dotnet/api/system.collections?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections?view=net-10.0`


<a name="entry-csharp-using-system-componentmodel-dataannotations-schema"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema)

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-using-systemcomponentmodeldataannotationsschema"></a>
## `using System.ComponentModel.DataAnnotations.Schema;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-назначение"></a>
### Назначение

Метаданные сопоставления полей модели и столбцов схемы базы данных.

Основной тип `ColumnAttribute`.

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-когда-использовать"></a>
### Когда использовать

Указание имени существующего столбца при работе с поддерживающим эти атрибуты ORM.

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.ComponentModel.DataAnnotations.Schema;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.ComponentModel.Annotations.dll`
- Сборка перенаправляет типы в другую DLL `System.ComponentModel.Annotations.dll`

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.ComponentModel.DataAnnotations.Schema;

System.Console.WriteLine(typeof(ColumnAttribute).Name);
```

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.ComponentModel.DataAnnotations.Schema;

var mapping = new ColumnAttribute("quantity");
Console.WriteLine(mapping.Name);
```

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-см-также"></a>
### См. также

- [Microsoft Learn · System.ComponentModel.DataAnnotations.Schema](https://learn.microsoft.com/dotnet/api/system.componentmodel.dataannotations.schema?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.schema?view=net-10.0`


<a name="entry-csharp-using-system-componentmodel-dataannotations"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations)

<a name="entry-csharp-using-system-componentmodel-dataannotations-using-systemcomponentmodeldataannotations"></a>
## `using System.ComponentModel.DataAnnotations;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-componentmodel-dataannotations-назначение"></a>
### Назначение

Декларативные правила валидации и метаданные отображения.

Основной тип `RangeAttribute`.

<a name="entry-csharp-using-system-componentmodel-dataannotations-когда-использовать"></a>
### Когда использовать

Проверка числового параметра перед применением настроек.

<a name="entry-csharp-using-system-componentmodel-dataannotations-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.ComponentModel.DataAnnotations;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.ComponentModel.Annotations.dll`
- Сборка перенаправляет типы в другую DLL `System.ComponentModel.Annotations.dll`

<a name="entry-csharp-using-system-componentmodel-dataannotations-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.ComponentModel.DataAnnotations;

System.Console.WriteLine(typeof(RangeAttribute).Name);
```

<a name="entry-csharp-using-system-componentmodel-dataannotations-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.ComponentModel.DataAnnotations;

var allowed = new RangeAttribute(1, 60);
Console.WriteLine(allowed.IsValid(30));
```

<a name="entry-csharp-using-system-componentmodel-dataannotations-см-также"></a>
### См. также

- [Microsoft Learn · System.ComponentModel.DataAnnotations](https://learn.microsoft.com/dotnet/api/system.componentmodel.dataannotations?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations?view=net-10.0`


<a name="entry-csharp-using-system-componentmodel-design-serialization"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization)

<a name="entry-csharp-using-system-componentmodel-design-serialization-using-systemcomponentmodeldesignserialization"></a>
## `using System.ComponentModel.Design.Serialization;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-componentmodel-design-serialization-назначение"></a>
### Назначение

Описание способа восстановления значения компонента для редакторов.

Основной тип `InstanceDescriptor`.

<a name="entry-csharp-using-system-componentmodel-design-serialization-когда-использовать"></a>
### Когда использовать

Фиксация конструктора TimeSpan при экспорте свойств редактора.

<a name="entry-csharp-using-system-componentmodel-design-serialization-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.ComponentModel.Design.Serialization;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`
- Сборка перенаправляет типы в другую DLL `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`

<a name="entry-csharp-using-system-componentmodel-design-serialization-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.ComponentModel.Design.Serialization;

System.Console.WriteLine(typeof(InstanceDescriptor).Name);
```

<a name="entry-csharp-using-system-componentmodel-design-serialization-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.ComponentModel.Design.Serialization;

var ctor = typeof(TimeSpan).GetConstructor(new[] { typeof(long) })!;
var recipe = new InstanceDescriptor(ctor, new object[] { TimeSpan.TicksPerSecond });
Console.WriteLine(recipe.Invoke());
```

<a name="entry-csharp-using-system-componentmodel-design-serialization-см-также"></a>
### См. также

- [Microsoft Learn · System.ComponentModel.Design.Serialization](https://learn.microsoft.com/dotnet/api/system.componentmodel.design.serialization?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.design.serialization?view=net-10.0`


<a name="entry-csharp-using-system-componentmodel-design"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design)

<a name="entry-csharp-using-system-componentmodel-design-using-systemcomponentmodeldesign"></a>
## `using System.ComponentModel.Design;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-componentmodel-design-назначение"></a>
### Назначение

Сервисы и средства обнаружения для редакторов компонентов.

Основной тип `ServiceContainer`.

<a name="entry-csharp-using-system-componentmodel-design-когда-использовать"></a>
### Когда использовать

Регистрация помощника в контейнере сервисов, освобождаемом при закрытии редактора.

<a name="entry-csharp-using-system-componentmodel-design-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.ComponentModel.Design;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.ComponentModel.TypeConverter.dll`
- Сборка перенаправляет типы в другую DLL `System.ComponentModel.TypeConverter.dll`

<a name="entry-csharp-using-system-componentmodel-design-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.ComponentModel.Design;

System.Console.WriteLine(typeof(ServiceContainer).Name);
```

<a name="entry-csharp-using-system-componentmodel-design-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.ComponentModel.Design;

using var services = new ServiceContainer();
services.AddService(typeof(System.Globalization.CultureInfo),
    System.Globalization.CultureInfo.InvariantCulture);
Console.WriteLine(services.GetService(typeof(System.Globalization.CultureInfo)) is not null);
```

<a name="entry-csharp-using-system-componentmodel-design-см-также"></a>
### См. также

- [Microsoft Learn · System.ComponentModel.Design](https://learn.microsoft.com/dotnet/api/system.componentmodel.design?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.design?view=net-10.0`


<a name="entry-csharp-using-system-componentmodel"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel)

<a name="entry-csharp-using-system-componentmodel-using-systemcomponentmodel"></a>
## `using System.ComponentModel;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-componentmodel-назначение"></a>
### Назначение

Сведения о компонентах, описатели свойств и преобразователи значений.

Основной тип `TypeDescriptor`.

<a name="entry-csharp-using-system-componentmodel-когда-использовать"></a>
### Когда использовать

Преобразование значения из интерфейса через зарегистрированный конвертер с явной культурой.

<a name="entry-csharp-using-system-componentmodel-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.ComponentModel;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.ComponentModel.EventBasedAsync.dll`, `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.ObjectModel.dll`, `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `Microsoft.Win32.Primitives.dll`, `System.ComponentModel.EventBasedAsync.dll`, `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-componentmodel-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.ComponentModel;

System.Console.WriteLine(typeof(TypeDescriptor).Name);
```

<a name="entry-csharp-using-system-componentmodel-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.ComponentModel;

var converter = TypeDescriptor.GetConverter(typeof(int));
Console.WriteLine(converter.ConvertFromInvariantString("42"));
```

<a name="entry-csharp-using-system-componentmodel-см-также"></a>
### См. также

- [Microsoft Learn · System.ComponentModel](https://learn.microsoft.com/dotnet/api/system.componentmodel?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel?view=net-10.0`


<a name="entry-csharp-using-system-configuration-assemblies"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies)

<a name="entry-csharp-using-system-configuration-assemblies-using-systemconfigurationassemblies"></a>
## `using System.Configuration.Assemblies;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-configuration-assemblies-назначение"></a>
### Назначение

Идентификаторы алгоритмов хэша и совместимости сборок.

Основной тип `AssemblyHashAlgorithm`.

<a name="entry-csharp-using-system-configuration-assemblies-когда-использовать"></a>
### Когда использовать

Разбор старых метаданных сборок при проверке архивного пакета.

<a name="entry-csharp-using-system-configuration-assemblies-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Configuration.Assemblies;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-configuration-assemblies-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Configuration.Assemblies;

System.Console.WriteLine(typeof(AssemblyHashAlgorithm).Name);
```

<a name="entry-csharp-using-system-configuration-assemblies-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Configuration.Assemblies;

Console.WriteLine(string.Join(", ", Enum.GetNames<AssemblyHashAlgorithm>()));
```

<a name="entry-csharp-using-system-configuration-assemblies-см-также"></a>
### См. также

- [Microsoft Learn · System.Configuration.Assemblies](https://learn.microsoft.com/dotnet/api/system.configuration.assemblies?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.assemblies?view=net-10.0`


<a name="entry-csharp-using-system-configuration-internal"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal)

<a name="entry-csharp-using-system-configuration-internal-using-systemconfigurationinternal"></a>
## `using System.Configuration.Internal;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-configuration-internal-назначение"></a>
### Назначение

Контракты хоста конфигурации из System.Configuration.

Основной тип `IConfigErrorInfo`.

<a name="entry-csharp-using-system-configuration-internal-когда-использовать"></a>
### Когда использовать

Проверка интерфейса сведений об ошибке в прежнем хосте конфигурации.

<a name="entry-csharp-using-system-configuration-internal-подключение-в-движке"></a>
### Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.Configuration.Internal;`
- Сборки `System.Configuration.ConfigurationManager.dll`
- Сборка перенаправляет типы в другую DLL `System.Configuration.ConfigurationManager.dll`

<a name="entry-csharp-using-system-configuration-internal-короткий-пример--cs"></a>
### Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.Configuration.Internal;

System.Console.WriteLine(typeof(IConfigErrorInfo).Name);
```

<a name="entry-csharp-using-system-configuration-internal-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Configuration.Internal;

Console.WriteLine(typeof(IConfigErrorInfo).IsInterface);
```

<a name="entry-csharp-using-system-configuration-internal-см-также"></a>
### См. также

- [Microsoft Learn · System.Configuration.Internal](https://learn.microsoft.com/dotnet/api/system.configuration.internal?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.internal?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-configuration-provider"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider)

<a name="entry-csharp-using-system-configuration-provider-using-systemconfigurationprovider"></a>
## `using System.Configuration.Provider;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-configuration-provider-назначение"></a>
### Назначение

Типы реестра поставщиков конфигурации традиционных приложений .NET.

Основной тип `ProviderCollection`.

<a name="entry-csharp-using-system-configuration-provider-когда-использовать"></a>
### Когда использовать

Работа с именованным реестром поставщиков при сопровождении существующего приложения.

<a name="entry-csharp-using-system-configuration-provider-подключение-в-движке"></a>
### Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.Configuration.Provider;`
- Сборки `System.Configuration.ConfigurationManager.dll`
- Сборка перенаправляет типы в другую DLL `System.Configuration.ConfigurationManager.dll`

<a name="entry-csharp-using-system-configuration-provider-короткий-пример--cs"></a>
### Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.Configuration.Provider;

System.Console.WriteLine(typeof(ProviderCollection).Name);
```

<a name="entry-csharp-using-system-configuration-provider-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Configuration.Provider;

var entries = new ProviderCollection();
Console.WriteLine(entries.Count);
```

<a name="entry-csharp-using-system-configuration-provider-см-также"></a>
### См. также

- [Microsoft Learn · System.Configuration.Provider](https://learn.microsoft.com/dotnet/api/system.configuration.provider?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.provider?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-configuration"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration)

<a name="entry-csharp-using-system-configuration-using-systemconfiguration"></a>
## `using System.Configuration;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-configuration-назначение"></a>
### Назначение

Типы для работы с разделами XML-конфигурации приложения.

Основной тип `AppSettingsSection`.

<a name="entry-csharp-using-system-configuration-когда-использовать"></a>
### Когда использовать

Сопровождение настроек app.config. При необходимости подключите пакет System.Configuration.ConfigurationManager.

<a name="entry-csharp-using-system-configuration-подключение-в-движке"></a>
### Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.Configuration;`
- Сборки `System.Configuration.ConfigurationManager.dll`
- Сборка перенаправляет типы в другую DLL `System.Configuration.ConfigurationManager.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-configuration-короткий-пример--cs"></a>
### Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.Configuration;

System.Console.WriteLine(typeof(AppSettingsSection).Name);
```

<a name="entry-csharp-using-system-configuration-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Configuration;

var section = new AppSettingsSection();
section.Settings.Add("interval", "15");
Console.WriteLine(section.Settings["interval"].Value);
```

<a name="entry-csharp-using-system-configuration-см-также"></a>
### См. также

- [Microsoft Learn · System.Configuration](https://learn.microsoft.com/dotnet/api/system.configuration?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-data-common"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common)

<a name="entry-csharp-using-system-data-common-using-systemdatacommon"></a>
## `using System.Data.Common;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-common-назначение"></a>
### Назначение

Базовые классы и общие функции ADO.NET, независимые от провайдера.

Основной тип `DbConnectionStringBuilder`.

<a name="entry-csharp-using-system-data-common-когда-использовать"></a>
### Когда использовать

Формирование именованных параметров подключения через объект построителя.

<a name="entry-csharp-using-system-data-common-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Data.Common;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Data.Common.dll`
- Сборка перенаправляет типы в другую DLL `System.Data.Common.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-data-common-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Data.Common;

System.Console.WriteLine(typeof(DbConnectionStringBuilder).Name);
```

<a name="entry-csharp-using-system-data-common-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Data.Common;

var options = new DbConnectionStringBuilder { ["Application Name"] = "Loot report" };
Console.WriteLine(options.ConnectionString);
```

<a name="entry-csharp-using-system-data-common-см-также"></a>
### См. также

- [Microsoft Learn · System.Data.Common](https://learn.microsoft.com/dotnet/api/system.data.common?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.common?view=net-10.0`


<a name="entry-csharp-using-system-data-odbc"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc)

<a name="entry-csharp-using-system-data-odbc-using-systemdataodbc"></a>
## `using System.Data.Odbc;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-odbc-назначение"></a>
### Назначение

Провайдер ADO.NET для источников данных, настроенных через ODBC.

Основной тип `OdbcParameter`.

<a name="entry-csharp-using-system-data-odbc-когда-использовать"></a>
### Когда использовать

Типизированный параметр в приложении с пакетом ODBC и подходящим драйвером операционной системы.

<a name="entry-csharp-using-system-data-odbc-подключение-в-движке"></a>
### Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.Data.Odbc;`
- Сборки `System.Data.Odbc.dll`
- Сборка перенаправляет типы в другую DLL `System.Data.Odbc.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-data-odbc-короткий-пример--cs"></a>
### Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.Data.Odbc;

System.Console.WriteLine(typeof(OdbcParameter).Name);
```

<a name="entry-csharp-using-system-data-odbc-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Data.Odbc;

var quantity = new OdbcParameter("quantity", OdbcType.Int) { Value = 42 };
Console.WriteLine(quantity.OdbcType);
```

<a name="entry-csharp-using-system-data-odbc-см-также"></a>
### См. также

- [Microsoft Learn · System.Data.Odbc](https://learn.microsoft.com/dotnet/api/system.data.odbc?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.odbc?view=dotnet-plat-ext-10.0`


