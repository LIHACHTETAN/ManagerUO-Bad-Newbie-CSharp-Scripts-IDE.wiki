# Espacios de nombres de C# 1

<a name="entry-csharp-using-cuo_api"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api)

<a name="entry-csharp-using-cuo_api-using-cuo_api"></a>
## `using CUO_API;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-cuo_api-propósito"></a>
### Propósito

Define las funciones de retorno de bajo nivel de los complementos y los tipos de interoperabilidad del adaptador del cliente.

Tipo representativo `OnCastSpell`.

<a name="entry-csharp-using-cuo_api-cuándo-usarlo"></a>
### Cuándo usarlo

Comprueba la firma de `OnCastSpell` cuando la función de lanzamiento de hechizos del complemento deba ajustarse a la versión del cliente.

<a name="entry-csharp-using-cuo_api-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using CUO_API;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `cuoapi.dll`

<a name="entry-csharp-using-cuo_api-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using CUO_API;

System.Console.WriteLine(typeof(OnCastSpell).Name);
```

<a name="entry-csharp-using-cuo_api-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using CUO_API;
using System;

var signature = typeof(OnCastSpell).GetMethod("Invoke");
Console.WriteLine(signature?.GetParameters().Length);
```

<a name="entry-csharp-using-cuo_api-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-cuo_apinetpipes"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes)

<a name="entry-csharp-using-cuo_apinetpipes-using-cuo_apinetpipes"></a>
## `using CUO_APINetPipes;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-cuo_apinetpipes-propósito"></a>
### Propósito

Contiene los componentes del protocolo de la canalización interna del adaptador del cliente.

Tipo representativo `PacketTypes`.

<a name="entry-csharp-using-cuo_apinetpipes-cuándo-usarlo"></a>
### Cuándo usarlo

Revisa `PacketTypes` al mantener ambos extremos del canal interno del adaptador y comprobar que coincidan sus tipos de mensaje.

<a name="entry-csharp-using-cuo_apinetpipes-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using CUO_APINetPipes;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `cuoapi.dll`

<a name="entry-csharp-using-cuo_apinetpipes-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using CUO_APINetPipes;

System.Console.WriteLine(typeof(PacketTypes).Name);
```

<a name="entry-csharp-using-cuo_apinetpipes-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using CUO_APINetPipes;
using System;

Console.WriteLine(typeof(PacketTypes).IsEnum);
```

<a name="entry-csharp-using-cuo_apinetpipes-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-assets"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets)

<a name="entry-csharp-using-classicuo-assets-using-classicuoassets"></a>
## `using ClassicUO.Assets;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-assets-propósito"></a>
### Propósito

Cargadores de gráficos, animaciones, mapas, paletas y baldosas.

Tipo representativo `TileFlag`.

<a name="entry-csharp-using-classicuo-assets-cuándo-usarlo"></a>
### Cuándo usarlo

Consulta las propiedades de una baldosa con TileFlag en una herramienta de recursos.

<a name="entry-csharp-using-classicuo-assets-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using ClassicUO.Assets;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.Assets.dll`

<a name="entry-csharp-using-classicuo-assets-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using ClassicUO.Assets;

System.Console.WriteLine(typeof(TileFlag).Name);
```

<a name="entry-csharp-using-classicuo-assets-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.Assets;

var flags = TileFlag.Surface | TileFlag.Impassable;
Console.WriteLine((flags & TileFlag.Surface) != 0);
```

<a name="entry-csharp-using-classicuo-assets-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-configuration-json"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json)

<a name="entry-csharp-using-classicuo-configuration-json-using-classicuoconfigurationjson"></a>
## `using ClassicUO.Configuration.Json;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-classicuo-configuration-json-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.Client/Configuration/Profile.cs`
- `Project_Full/src/ClassicUO.Client/Configuration/Settings.cs`

<a name="entry-csharp-using-classicuo-configuration-json-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using ClassicUO.Configuration.Json;
```


<a name="entry-csharp-using-classicuo-configuration"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration)

<a name="entry-csharp-using-classicuo-configuration-using-classicuoconfiguration"></a>
## `using ClassicUO.Configuration;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-classicuo-configuration-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.Client/Client.cs`
- `Project_Full/src/ClassicUO.Client/Game/Data/NotorietyFlag.cs`
- `Project_Full/src/ClassicUO.Client/Game/Data/StaticFilters.cs`

<a name="entry-csharp-using-classicuo-configuration-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using ClassicUO.Configuration;
```


<a name="entry-csharp-using-classicuo-game-data"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data)

<a name="entry-csharp-using-classicuo-game-data-using-classicuogamedata"></a>
## `using ClassicUO.Game.Data;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-classicuo-game-data-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.Client/Client.cs`
- `Project_Full/src/ClassicUO.Client/Configuration/Profile.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameActions.cs`

<a name="entry-csharp-using-classicuo-game-data-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using ClassicUO.Game.Data;
```


<a name="entry-csharp-using-classicuo-game-gameobjects"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects)

<a name="entry-csharp-using-classicuo-game-gameobjects-using-classicuogamegameobjects"></a>
## `using ClassicUO.Game.GameObjects;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-classicuo-game-gameobjects-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.Client/Configuration/Profile.cs`
- `Project_Full/src/ClassicUO.Client/Game/Data/PaperdollAppearance.cs`
- `Project_Full/src/ClassicUO.Client/Game/Data/PaperdollOrder.cs`

<a name="entry-csharp-using-classicuo-game-gameobjects-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using ClassicUO.Game.GameObjects;
```


<a name="entry-csharp-using-classicuo-game-managers"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers)

<a name="entry-csharp-using-classicuo-game-managers-using-classicuogamemanagers"></a>
## `using ClassicUO.Game.Managers;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-game-managers-propósito"></a>
### Propósito

Gestores del historial de selección de personajes del cliente.

Tipo representativo `LastCharacterInfo`.

<a name="entry-csharp-using-classicuo-game-managers-cuándo-usarlo"></a>
### Cuándo usarlo

Crea una entrada de prueba para el último personaje seleccionado.

<a name="entry-csharp-using-classicuo-game-managers-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using ClassicUO.Game.Managers;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `cuo.dll`

<a name="entry-csharp-using-classicuo-game-managers-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using ClassicUO.Game.Managers;

System.Console.WriteLine(typeof(LastCharacterInfo).Name);
```

<a name="entry-csharp-using-classicuo-game-managers-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.Game.Managers;

var entry = new LastCharacterInfo { LastCharacterName = "Test Mage" };
Console.WriteLine(entry.LastCharacterName);
```

<a name="entry-csharp-using-classicuo-game-managers-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-game-map"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map)

<a name="entry-csharp-using-classicuo-game-map-using-classicuogamemap"></a>
## `using ClassicUO.Game.Map;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-classicuo-game-map-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.Client/Game/GameObjects/GameObject.cs`
- `Project_Full/src/ClassicUO.Client/Game/Scenes/GameSceneDrawingSorting.cs`
- `Project_Full/src/ClassicUO.Client/Game/Scenes/RenderLists.cs`

<a name="entry-csharp-using-classicuo-game-map-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using ClassicUO.Game.Map;
```


<a name="entry-csharp-using-classicuo-game-scenes"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes)

<a name="entry-csharp-using-classicuo-game-scenes-using-classicuogamescenes"></a>
## `using ClassicUO.Game.Scenes;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-classicuo-game-scenes-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.Bootstrap/src/CuoInternal.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameActions.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameCursor.cs`

<a name="entry-csharp-using-classicuo-game-scenes-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using ClassicUO.Game.Scenes;
```


<a name="entry-csharp-using-classicuo-game-sessions"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions)

<a name="entry-csharp-using-classicuo-game-sessions-using-classicuogamesessions"></a>
## `using ClassicUO.Game.Sessions;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-classicuo-game-sessions-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieAutoloadControlState.cs`
- `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs`
- `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`

<a name="entry-csharp-using-classicuo-game-sessions-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using ClassicUO.Game.Sessions;
```


<a name="entry-csharp-using-classicuo-game-ui-controls"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls)

<a name="entry-csharp-using-classicuo-game-ui-controls-using-classicuogameuicontrols"></a>
## `using ClassicUO.Game.UI.Controls;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-classicuo-game-ui-controls-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.Client/Game/GameObjects/RenderedText.cs`
- `Project_Full/src/ClassicUO.Client/Game/Managers/AnchorManager.cs`
- `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs`

<a name="entry-csharp-using-classicuo-game-ui-controls-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using ClassicUO.Game.UI.Controls;
```


<a name="entry-csharp-using-classicuo-game-ui-gumps-charcreation"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation)

<a name="entry-csharp-using-classicuo-game-ui-gumps-charcreation-using-classicuogameuigumpscharcreation"></a>
## `using ClassicUO.Game.UI.Gumps.CharCreation;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-classicuo-game-ui-gumps-charcreation-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.Client/Game/Scenes/LoginScene.cs`
- `Project_Full/src/ClassicUO.Client/Game/Sessions/HeadlessSession.cs`

<a name="entry-csharp-using-classicuo-game-ui-gumps-charcreation-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using ClassicUO.Game.UI.Gumps.CharCreation;
```


<a name="entry-csharp-using-classicuo-game-ui-gumps-login"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login)

<a name="entry-csharp-using-classicuo-game-ui-gumps-login-using-classicuogameuigumpslogin"></a>
## `using ClassicUO.Game.UI.Gumps.Login;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-classicuo-game-ui-gumps-login-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.Client/Game/Scenes/LoginScene.cs`
- `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/CharCreation/CharCreationGump.cs`

<a name="entry-csharp-using-classicuo-game-ui-gumps-login-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using ClassicUO.Game.UI.Gumps.Login;
```


<a name="entry-csharp-using-classicuo-game-ui-gumps"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps)

<a name="entry-csharp-using-classicuo-game-ui-gumps-using-classicuogameuigumps"></a>
## `using ClassicUO.Game.UI.Gumps;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-classicuo-game-ui-gumps-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.Client/Client.cs`
- `Project_Full/src/ClassicUO.Client/Configuration/Profile.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameActions.cs`

<a name="entry-csharp-using-classicuo-game-ui-gumps-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using ClassicUO.Game.UI.Gumps;
```


<a name="entry-csharp-using-classicuo-game-ui"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui)

<a name="entry-csharp-using-classicuo-game-ui-using-classicuogameui"></a>
## `using ClassicUO.Game.UI;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-classicuo-game-ui-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.Client/Game/GameCursor.cs`
- `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/BadNewbieInfoGump.cs`

<a name="entry-csharp-using-classicuo-game-ui-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using ClassicUO.Game.UI;
```


<a name="entry-csharp-using-classicuo-game"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game)

<a name="entry-csharp-using-classicuo-game-using-classicuogame"></a>
## `using ClassicUO.Game;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-game-propósito"></a>
### Propósito

Integración del cliente con el mundo del juego, incluidos los mapas dinámicos.

Tipo representativo `UltimaLive`.

<a name="entry-csharp-using-classicuo-game-cuándo-usarlo"></a>
### Cuándo usarlo

Lee UltimaLiveActive en un informe de estado del cliente.

<a name="entry-csharp-using-classicuo-game-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using ClassicUO.Game;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `cuo.dll`

<a name="entry-csharp-using-classicuo-game-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using ClassicUO.Game;

System.Console.WriteLine(typeof(UltimaLive).Name);
```

<a name="entry-csharp-using-classicuo-game-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.Game;

Console.WriteLine(UltimaLive.UltimaLiveActive);
```

<a name="entry-csharp-using-classicuo-game-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-io-audio"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio)

<a name="entry-csharp-using-classicuo-io-audio-using-classicuoioaudio"></a>
## `using ClassicUO.IO.Audio;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-io-audio-propósito"></a>
### Propósito

Tipos de fuentes de sonido y música del cliente.

Tipo representativo `UOSound`.

<a name="entry-csharp-using-classicuo-io-audio-cuándo-usarlo"></a>
### Cuándo usarlo

Identifica UOSound en un índice local de recursos.

<a name="entry-csharp-using-classicuo-io-audio-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using ClassicUO.IO.Audio;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.IO.dll`

<a name="entry-csharp-using-classicuo-io-audio-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using ClassicUO.IO.Audio;

System.Console.WriteLine(typeof(UOSound).Name);
```

<a name="entry-csharp-using-classicuo-io-audio-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.IO.Audio;

Type assetType = typeof(UOSound);
Console.WriteLine(assetType.IsSubclassOf(typeof(Sound)));
```

<a name="entry-csharp-using-classicuo-io-audio-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-io"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io)

<a name="entry-csharp-using-classicuo-io-using-classicuoio"></a>
## `using ClassicUO.IO;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-io-propósito"></a>
### Propósito

Lectores y escritores de bytes y estructuras de archivos del juego.

Tipo representativo `StackDataReader`.

<a name="entry-csharp-using-classicuo-io-cuándo-usarlo"></a>
### Cuándo usarlo

Decodifica campos de un formato binario conocido en el orden de bytes previsto.

<a name="entry-csharp-using-classicuo-io-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using ClassicUO.IO;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.IO.dll`

<a name="entry-csharp-using-classicuo-io-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using ClassicUO.IO;

System.Console.WriteLine(typeof(StackDataReader).Name);
```

<a name="entry-csharp-using-classicuo-io-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.IO;

ReadOnlySpan<byte> data = new byte[] { 0x2A, 0x00 };
var reader = new StackDataReader(data);
Console.WriteLine(reader.ReadUInt16LE());
```

<a name="entry-csharp-using-classicuo-io-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-input"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input)

<a name="entry-csharp-using-classicuo-input-using-classicuoinput"></a>
## `using ClassicUO.Input;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-classicuo-input-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.Client/Game/GameActions.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameCursor.cs`
- `Project_Full/src/ClassicUO.Client/Game/Managers/AuraManager.cs`

<a name="entry-csharp-using-classicuo-input-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using ClassicUO.Input;
```


<a name="entry-csharp-using-classicuo-lifetime"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime)

<a name="entry-csharp-using-classicuo-lifetime-using-classicuolifetime"></a>
## `using ClassicUO.Lifetime;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-lifetime-propósito"></a>
### Propósito

Propiedad y ciclo de vida del entorno compartido del editor.

Tipo representativo `SharedRuntimeLifetime`.

<a name="entry-csharp-using-classicuo-lifetime-cuándo-usarlo"></a>
### Cuándo usarlo

Compara identificadores de catálogo de los propietarios del editor.

<a name="entry-csharp-using-classicuo-lifetime-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using ClassicUO.Lifetime;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.CSharp.dll`

<a name="entry-csharp-using-classicuo-lifetime-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using ClassicUO.Lifetime;

System.Console.WriteLine(typeof(SharedRuntimeLifetime).Name);
```

<a name="entry-csharp-using-classicuo-lifetime-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.Lifetime;

Console.WriteLine(SharedRuntimeLifetime.SameCatalogOwner("test", "test"));
```

<a name="entry-csharp-using-classicuo-lifetime-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-manager-core"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core)

<a name="entry-csharp-using-classicuo-manager-core-using-classicuomanagercore"></a>
## `using ClassicUO.Manager.Core;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-manager-core-propósito"></a>
### Propósito

Modelos y servicios para perfiles, sesiones y diagnóstico de Manager.

Tipo representativo `ManagerBuildInfo`.

<a name="entry-csharp-using-classicuo-manager-core-cuándo-usarlo"></a>
### Cuándo usarlo

Lee la versión publicada de Manager en un informe de integración.

<a name="entry-csharp-using-classicuo-manager-core-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using ClassicUO.Manager.Core;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.Manager.Core.dll`

<a name="entry-csharp-using-classicuo-manager-core-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using ClassicUO.Manager.Core;

System.Console.WriteLine(typeof(ManagerBuildInfo).Name);
```

<a name="entry-csharp-using-classicuo-manager-core-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.Manager.Core;

Console.WriteLine(ManagerBuildInfo.DisplayVersion);
```

<a name="entry-csharp-using-classicuo-manager-core-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-network-encryption"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption)

<a name="entry-csharp-using-classicuo-network-encryption-using-classicuonetworkencryption"></a>
## `using ClassicUO.Network.Encryption;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-classicuo-network-encryption-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.Client/Game/Managers/WorldMapEntityManager.cs`
- `Project_Full/src/ClassicUO.Client/Game/Sessions/HeadlessSession.cs`
- `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`

<a name="entry-csharp-using-classicuo-network-encryption-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using ClassicUO.Network.Encryption;
```


<a name="entry-csharp-using-classicuo-network-socket"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket)

<a name="entry-csharp-using-classicuo-network-socket-using-classicuonetworksocket"></a>
## `using ClassicUO.Network.Socket;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-network-socket-propósito"></a>
### Propósito

Tipos de transporte para la capa de sockets del cliente.

Tipo representativo `SocketWrapperType`.

<a name="entry-csharp-using-classicuo-network-socket-cuándo-usarlo"></a>
### Cuándo usarlo

Consulta los nombres de los transportes en un informe de diagnóstico.

<a name="entry-csharp-using-classicuo-network-socket-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using ClassicUO.Network.Socket;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `cuo.dll`

<a name="entry-csharp-using-classicuo-network-socket-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using ClassicUO.Network.Socket;

System.Console.WriteLine(typeof(SocketWrapperType).Name);
```

<a name="entry-csharp-using-classicuo-network-socket-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.Network.Socket;

Console.WriteLine(string.Join(", ", Enum.GetNames<SocketWrapperType>()));
```

<a name="entry-csharp-using-classicuo-network-socket-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-network"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network)

<a name="entry-csharp-using-classicuo-network-using-classicuonetwork"></a>
## `using ClassicUO.Network;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-classicuo-network-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.Client/Game/Data/PopupMenuData.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameActions.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameObjects/Entity.cs`

<a name="entry-csharp-using-classicuo-network-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using ClassicUO.Network;
```


<a name="entry-csharp-using-classicuo-renderer-animations"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations)

<a name="entry-csharp-using-classicuo-renderer-animations-using-classicuorendereranimations"></a>
## `using ClassicUO.Renderer.Animations;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-animations-propósito"></a>
### Propósito

Datos de dirección y fotogramas de animaciones del juego.

Tipo representativo `AnimationDirection`.

<a name="entry-csharp-using-classicuo-renderer-animations-cuándo-usarlo"></a>
### Cuándo usarlo

Comprueba el número de fotogramas de una dirección en un diagnóstico.

<a name="entry-csharp-using-classicuo-renderer-animations-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using ClassicUO.Renderer.Animations;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-animations-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using ClassicUO.Renderer.Animations;

System.Console.WriteLine(typeof(AnimationDirection).Name);
```

<a name="entry-csharp-using-classicuo-renderer-animations-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.Renderer.Animations;

var direction = new AnimationDirection { FrameCount = 4 };
Console.WriteLine(direction.FrameCount);
```

<a name="entry-csharp-using-classicuo-renderer-animations-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-arts"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts)

<a name="entry-csharp-using-classicuo-renderer-arts-using-classicuorendererarts"></a>
## `using ClassicUO.Renderer.Arts;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-arts-propósito"></a>
### Propósito

Gráficos de objetos y terreno para el renderizador.

Tipo representativo `Art`.

<a name="entry-csharp-using-classicuo-renderer-arts-cuándo-usarlo"></a>
### Cuándo usarlo

Busca un sprite en un atlas inicializado. La prueba sin conexión pasa null.

<a name="entry-csharp-using-classicuo-renderer-arts-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using ClassicUO.Renderer.Arts;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-arts-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using ClassicUO.Renderer.Arts;

System.Console.WriteLine(typeof(Art).Name);
```

<a name="entry-csharp-using-classicuo-renderer-arts-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.Renderer.Arts;

static bool HasArt(Art? atlas, uint id) =>
    atlas is not null && atlas.GetArt(id).Texture is not null;

Console.WriteLine(HasArt(null, 42));
```

<a name="entry-csharp-using-classicuo-renderer-arts-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-batching"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching)

<a name="entry-csharp-using-classicuo-renderer-batching-using-classicuorendererbatching"></a>
## `using ClassicUO.Renderer.Batching;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-batching-propósito"></a>
### Propósito

Comandos gráficos agrupados en lotes.

Tipo representativo `BatchCommand`.

<a name="entry-csharp-using-classicuo-renderer-batching-cuándo-usarlo"></a>
### Cuándo usarlo

Comprueba el tamaño de un comando al inspeccionar un lote gráfico.

<a name="entry-csharp-using-classicuo-renderer-batching-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using ClassicUO.Renderer.Batching;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-batching-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using ClassicUO.Renderer.Batching;

System.Console.WriteLine(typeof(BatchCommand).Name);
```

<a name="entry-csharp-using-classicuo-renderer-batching-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.Renderer.Batching;

Console.WriteLine($"One batch command: {BatchCommand.SIZE} bytes");
```

<a name="entry-csharp-using-classicuo-renderer-batching-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-effects"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects)

<a name="entry-csharp-using-classicuo-renderer-effects-using-classicuorenderereffects"></a>
## `using ClassicUO.Renderer.Effects;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-classicuo-renderer-effects-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.Renderer/Batcher2D.cs`

<a name="entry-csharp-using-classicuo-renderer-effects-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using ClassicUO.Renderer.Effects;
```


<a name="entry-csharp-using-classicuo-renderer-gumps"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps)

<a name="entry-csharp-using-classicuo-renderer-gumps-using-classicuorenderergumps"></a>
## `using ClassicUO.Renderer.Gumps;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-gumps-propósito"></a>
### Propósito

Texturas y sprites de las ventanas gump del cliente.

Tipo representativo `Gump`.

<a name="entry-csharp-using-classicuo-renderer-gumps-cuándo-usarlo"></a>
### Cuándo usarlo

Lee el ancho del sprite en el atlas inicializado para distribuir un panel.

<a name="entry-csharp-using-classicuo-renderer-gumps-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using ClassicUO.Renderer.Gumps;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-gumps-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using ClassicUO.Renderer.Gumps;

System.Console.WriteLine(typeof(Gump).Name);
```

<a name="entry-csharp-using-classicuo-renderer-gumps-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.Renderer.Gumps;

static int PanelWidth(Gump? atlas, uint id) =>
    atlas is null ? 0 : atlas.GetGump(id).UV.Width;

Console.WriteLine(PanelWidth(null, 42));
```

<a name="entry-csharp-using-classicuo-renderer-gumps-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-lights"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights)

<a name="entry-csharp-using-classicuo-renderer-lights-using-classicuorendererlights"></a>
## `using ClassicUO.Renderer.Lights;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-lights-propósito"></a>
### Propósito

Texturas de iluminación del mundo del juego.

Tipo representativo `Light`.

<a name="entry-csharp-using-classicuo-renderer-lights-cuándo-usarlo"></a>
### Cuándo usarlo

Comprueba la disponibilidad del efecto en el atlas inicializado antes de dibujarlo.

<a name="entry-csharp-using-classicuo-renderer-lights-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using ClassicUO.Renderer.Lights;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-lights-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using ClassicUO.Renderer.Lights;

System.Console.WriteLine(typeof(Light).Name);
```

<a name="entry-csharp-using-classicuo-renderer-lights-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.Renderer.Lights;

static bool HasLightTexture(Light? atlas, uint id) =>
    atlas is not null && atlas.GetLight(id).Texture is not null;

Console.WriteLine(HasLightTexture(null, 42));
```

<a name="entry-csharp-using-classicuo-renderer-lights-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-multimaps"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps)

<a name="entry-csharp-using-classicuo-renderer-multimaps-using-classicuorenderermultimaps"></a>
## `using ClassicUO.Renderer.MultiMaps;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-multimaps-propósito"></a>
### Propósito

Recursos gráficos para la visualización ampliada del mapa.

Tipo representativo `MultiMap`.

<a name="entry-csharp-using-classicuo-renderer-multimaps-cuándo-usarlo"></a>
### Cuándo usarlo

Crea una vista previa con el mapa y el dispositivo inicializados y libera la textura al terminar.

<a name="entry-csharp-using-classicuo-renderer-multimaps-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using ClassicUO.Renderer.MultiMaps;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-multimaps-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using ClassicUO.Renderer.MultiMaps;

System.Console.WriteLine(typeof(MultiMap).Name);
```

<a name="entry-csharp-using-classicuo-renderer-multimaps-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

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

<a name="entry-csharp-using-classicuo-renderer-multimaps-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-sounds"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds)

<a name="entry-csharp-using-classicuo-renderer-sounds-using-classicuorenderersounds"></a>
## `using ClassicUO.Renderer.Sounds;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-sounds-propósito"></a>
### Propósito

Acceso a los recursos de sonido del cliente.

Tipo representativo `Sound`.

<a name="entry-csharp-using-classicuo-renderer-sounds-cuándo-usarlo"></a>
### Cuándo usarlo

Busca el efecto cargado por ID antes de reproducirlo.

<a name="entry-csharp-using-classicuo-renderer-sounds-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using ClassicUO.Renderer.Sounds;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-sounds-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using ClassicUO.Renderer.Sounds;

System.Console.WriteLine(typeof(Sound).Name);
```

<a name="entry-csharp-using-classicuo-renderer-sounds-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.Renderer.Sounds;

static bool HasEffect(Sound? assets, int id) => assets?.GetSound(id) is not null;

Console.WriteLine(HasEffect(null, 42));
```

<a name="entry-csharp-using-classicuo-renderer-sounds-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-texmaps"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps)

<a name="entry-csharp-using-classicuo-renderer-texmaps-using-classicuorenderertexmaps"></a>
## `using ClassicUO.Renderer.Texmaps;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-texmaps-propósito"></a>
### Propósito

Texturas de superficie para renderizar el terreno.

Tipo representativo `Texmap`.

<a name="entry-csharp-using-classicuo-renderer-texmaps-cuándo-usarlo"></a>
### Cuándo usarlo

Comprueba que el atlas inicializado proporcione una textura antes de dibujar.

<a name="entry-csharp-using-classicuo-renderer-texmaps-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using ClassicUO.Renderer.Texmaps;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-texmaps-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using ClassicUO.Renderer.Texmaps;

System.Console.WriteLine(typeof(Texmap).Name);
```

<a name="entry-csharp-using-classicuo-renderer-texmaps-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.Renderer.Texmaps;

static bool HasTerrain(Texmap? atlas, uint id) =>
    atlas is not null && atlas.GetTexmap(id).Texture is not null;

Console.WriteLine(HasTerrain(null, 42));
```

<a name="entry-csharp-using-classicuo-renderer-texmaps-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer)

<a name="entry-csharp-using-classicuo-renderer-using-classicuorenderer"></a>
## `using ClassicUO.Renderer;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-propósito"></a>
### Propósito

Descriptores de sprites, atlas de texturas y utilidades del renderizador.

Tipo representativo `SpriteInfo`.

<a name="entry-csharp-using-classicuo-renderer-cuándo-usarlo"></a>
### Cuándo usarlo

Comprueba que el sprite contenga una textura antes de dibujarlo.

<a name="entry-csharp-using-classicuo-renderer-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using ClassicUO.Renderer;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using ClassicUO.Renderer;

System.Console.WriteLine(typeof(SpriteInfo).Name);
```

<a name="entry-csharp-using-classicuo-renderer-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.Renderer;

SpriteInfo sprite = SpriteInfo.Empty;
Console.WriteLine(sprite.Texture is not null);
```

<a name="entry-csharp-using-classicuo-renderer-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-resources"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources)

<a name="entry-csharp-using-classicuo-resources-using-classicuoresources"></a>
## `using ClassicUO.Resources;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-resources-propósito"></a>
### Propósito

Acceso a mensajes y etiquetas traducidas del cliente.

Tipo representativo `ResGeneral`.

<a name="entry-csharp-using-classicuo-resources-cuándo-usarlo"></a>
### Cuándo usarlo

Lee, por ejemplo, la etiqueta de la mochila en la cultura de los recursos.

<a name="entry-csharp-using-classicuo-resources-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using ClassicUO.Resources;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `cuo.dll`

<a name="entry-csharp-using-classicuo-resources-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using ClassicUO.Resources;

System.Console.WriteLine(typeof(ResGeneral).Name);
```

<a name="entry-csharp-using-classicuo-resources-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.Resources;

Console.WriteLine(ResGeneral.Backpack);
```

<a name="entry-csharp-using-classicuo-resources-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-sessionhost"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost)

<a name="entry-csharp-using-classicuo-sessionhost-using-classicuosessionhost"></a>
## `using ClassicUO.SessionHost;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-sessionhost-propósito"></a>
### Propósito

Tipos públicos de entrada de las herramientas de sesión del host.

Tipo representativo `SessionTools`.

<a name="entry-csharp-using-classicuo-sessionhost-cuándo-usarlo"></a>
### Cuándo usarlo

Identifica el ensamblado de proceso que proporciona SessionTools.

<a name="entry-csharp-using-classicuo-sessionhost-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using ClassicUO.SessionHost;`
- Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.SessionHost.dll`

<a name="entry-csharp-using-classicuo-sessionhost-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using ClassicUO.SessionHost;

System.Console.WriteLine(typeof(SessionTools).Name);
```

<a name="entry-csharp-using-classicuo-sessionhost-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.SessionHost;

Console.WriteLine(typeof(SessionTools).Assembly.GetName().Name);
```

<a name="entry-csharp-using-classicuo-sessionhost-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-utility-collections"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections)

<a name="entry-csharp-using-classicuo-utility-collections-using-classicuoutilitycollections"></a>
## `using ClassicUO.Utility.Collections;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-utility-collections-propósito"></a>
### Propósito

Contenedores del cliente, incluidas colas de doble extremo y listas reutilizables.

Tipo representativo `Deque<T>`.

<a name="entry-csharp-using-classicuo-utility-collections-cuándo-usarlo"></a>
### Cuándo usarlo

Usa Deque para insertar o retirar trabajo en ambos extremos.

<a name="entry-csharp-using-classicuo-utility-collections-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using ClassicUO.Utility.Collections;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.Utility.dll`

<a name="entry-csharp-using-classicuo-utility-collections-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using ClassicUO.Utility.Collections;

System.Console.WriteLine(typeof(Deque<int>).Name);
```

<a name="entry-csharp-using-classicuo-utility-collections-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.Utility.Collections;

var route = new Deque<int>(new[] { 12, 15 });
Console.WriteLine(route.Count);
```

<a name="entry-csharp-using-classicuo-utility-collections-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-utility-logging"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging)

<a name="entry-csharp-using-classicuo-utility-logging-using-classicuoutilitylogging"></a>
## `using ClassicUO.Utility.Logging;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-utility-logging-propósito"></a>
### Propósito

Registro del cliente con indicadores de niveles.

Tipo representativo `LogTypes`.

<a name="entry-csharp-using-classicuo-utility-logging-cuándo-usarlo"></a>
### Cuándo usarlo

Configura la máscara LogTypes en un registrador ya disponible.

<a name="entry-csharp-using-classicuo-utility-logging-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using ClassicUO.Utility.Logging;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.Utility.dll`

<a name="entry-csharp-using-classicuo-utility-logging-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using ClassicUO.Utility.Logging;

System.Console.WriteLine(typeof(LogTypes).Name);
```

<a name="entry-csharp-using-classicuo-utility-logging-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.Utility.Logging;

LogTypes severity = LogTypes.Warning | LogTypes.Error;
Console.WriteLine(severity.HasFlag(LogTypes.Error));
```

<a name="entry-csharp-using-classicuo-utility-logging-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-utility-platforms"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms)

<a name="entry-csharp-using-classicuo-utility-platforms-using-classicuoutilityplatforms"></a>
## `using ClassicUO.Utility.Platforms;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-utility-platforms-propósito"></a>
### Propósito

Detección de plataforma y utilidades del sistema del cliente.

Tipo representativo `PlatformHelper`.

<a name="entry-csharp-using-classicuo-utility-platforms-cuándo-usarlo"></a>
### Cuándo usarlo

Selecciona una función del sistema operativo mediante PlatformHelper.

<a name="entry-csharp-using-classicuo-utility-platforms-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using ClassicUO.Utility.Platforms;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.Utility.dll`

<a name="entry-csharp-using-classicuo-utility-platforms-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using ClassicUO.Utility.Platforms;

System.Console.WriteLine(typeof(PlatformHelper).Name);
```

<a name="entry-csharp-using-classicuo-utility-platforms-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.Utility.Platforms;

Console.WriteLine(PlatformHelper.IsWindows ? "Windows" : "Other platform");
```

<a name="entry-csharp-using-classicuo-utility-platforms-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-utility"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility)

<a name="entry-csharp-using-classicuo-utility-using-classicuoutility"></a>
## `using ClassicUO.Utility;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-utility-propósito"></a>
### Propósito

Funciones comunes de versión, texto, colores y memoria.

Tipo representativo `ClientVersion`.

<a name="entry-csharp-using-classicuo-utility-cuándo-usarlo"></a>
### Cuándo usarlo

Comprueba los identificadores de versión cuando una herramienta admite varios formatos del cliente.

<a name="entry-csharp-using-classicuo-utility-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using ClassicUO.Utility;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.Utility.dll`

<a name="entry-csharp-using-classicuo-utility-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using ClassicUO.Utility;

System.Console.WriteLine(typeof(ClientVersion).Name);
```

<a name="entry-csharp-using-classicuo-utility-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.Utility;

Console.WriteLine(Enum.GetNames<ClientVersion>().Length);
```

<a name="entry-csharp-using-classicuo-utility-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo)

<a name="entry-csharp-using-classicuo-using-classicuo"></a>
## `using ClassicUO;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-propósito"></a>
### Propósito

Tipos básicos que conectan el cliente gráfico con su host.

Tipo representativo `HostBindings`.

<a name="entry-csharp-using-classicuo-cuándo-usarlo"></a>
### Cuándo usarlo

Identifica el adaptador de cliente de una compilación con HostBindings.

<a name="entry-csharp-using-classicuo-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using ClassicUO;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `cuo.dll`

<a name="entry-csharp-using-classicuo-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using ClassicUO;

System.Console.WriteLine(typeof(HostBindings).Name);
```

<a name="entry-csharp-using-classicuo-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO;

Console.WriteLine(typeof(HostBindings).Assembly.GetName().Name);
```

<a name="entry-csharp-using-classicuo-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-icsharpcode-decompiler-csharp-transforms"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms)

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-transforms-using-icsharpcodedecompilercsharptransforms"></a>
## `using ICSharpCode.Decompiler.CSharp.Transforms;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-transforms-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.CompilerHost/CSharpDecompilationService.cs`

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-transforms-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using ICSharpCode.Decompiler.CSharp.Transforms;
```


<a name="entry-csharp-using-icsharpcode-decompiler-csharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp)

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-using-icsharpcodedecompilercsharp"></a>
## `using ICSharpCode.Decompiler.CSharp;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.CompilerHost/CSharpDecompilationService.cs`

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using ICSharpCode.Decompiler.CSharp;
```


<a name="entry-csharp-using-icsharpcode-decompiler-metadata"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata)

<a name="entry-csharp-using-icsharpcode-decompiler-metadata-using-icsharpcodedecompilermetadata"></a>
## `using ICSharpCode.Decompiler.Metadata;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-icsharpcode-decompiler-metadata-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.CompilerHost/CSharpDecompilationService.cs`

<a name="entry-csharp-using-icsharpcode-decompiler-metadata-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using ICSharpCode.Decompiler.Metadata;
```


<a name="entry-csharp-using-icsharpcode-decompiler"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler)

<a name="entry-csharp-using-icsharpcode-decompiler-using-icsharpcodedecompiler"></a>
## `using ICSharpCode.Decompiler;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-icsharpcode-decompiler-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.CompilerHost/CSharpDecompilationService.cs`

<a name="entry-csharp-using-icsharpcode-decompiler-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using ICSharpCode.Decompiler;
```


<a name="entry-csharp-using-injectionscript-debugging"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging)

<a name="entry-csharp-using-injectionscript-debugging-using-injectionscriptdebugging"></a>
## `using InjectionScript.Debugging;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-injectionscript-debugging-propósito"></a>
### Propósito

Representa instantáneas del depurador, llamadas observadas y puntos de interrupción.

Tipo representativo `DebugVariableSnapshot`.

<a name="entry-csharp-using-injectionscript-debugging-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `DebugVariableSnapshot` para mostrar en el depurador el valor capturado de una variable en un punto de interrupción.

<a name="entry-csharp-using-injectionscript-debugging-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using InjectionScript.Debugging;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `InjectionScript.dll`

<a name="entry-csharp-using-injectionscript-debugging-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using InjectionScript.Debugging;

System.Console.WriteLine(typeof(DebugVariableSnapshot).Name);
```

<a name="entry-csharp-using-injectionscript-debugging-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using InjectionScript.Debugging;
using System;

Console.WriteLine(typeof(DebugVariableSnapshot).GetProperties().Length);
```

<a name="entry-csharp-using-injectionscript-debugging-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-injectionscript-runtime-objecttypes"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes)

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-using-injectionscriptruntimeobjecttypes"></a>
## `using InjectionScript.Runtime.ObjectTypes;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-propósito"></a>
### Propósito

Describe los tipos y miembros del catálogo de objetos nativos del motor.

Tipo representativo `NativeObjectTypeInfo`.

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-cuándo-usarlo"></a>
### Cuándo usarlo

Consulta `NativeObjectTypeInfo` cuando el autocompletado o la documentación deban mostrar la factoría y los miembros registrados de un objeto del motor.

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using InjectionScript.Runtime.ObjectTypes;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `InjectionScript.dll`

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using InjectionScript.Runtime.ObjectTypes;

System.Console.WriteLine(typeof(NativeObjectTypeInfo).Name);
```

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using InjectionScript.Runtime.ObjectTypes;
using System;

Console.WriteLine(typeof(NativeObjectTypeInfo).GetProperties().Length);
```

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-injectionscript-runtime-state"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state)

<a name="entry-csharp-using-injectionscript-runtime-state-using-injectionscriptruntimestate"></a>
## `using InjectionScript.Runtime.State;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-injectionscript-runtime-state-propósito"></a>
### Propósito

Contiene el estado de ejecución de scripts, las listas con nombre y los conjuntos de equipo guardados.

Tipo representativo `InjectionRuntimeState`.

<a name="entry-csharp-using-injectionscript-runtime-state-cuándo-usarlo"></a>
### Cuándo usarlo

Inspecciona `InjectionRuntimeState` en pruebas del motor que comprueben cuánto duran las listas con nombre o los conjuntos de equipo guardados.

<a name="entry-csharp-using-injectionscript-runtime-state-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using InjectionScript.Runtime.State;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `InjectionScript.dll`

<a name="entry-csharp-using-injectionscript-runtime-state-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using InjectionScript.Runtime.State;

System.Console.WriteLine(typeof(InjectionRuntimeState).Name);
```

<a name="entry-csharp-using-injectionscript-runtime-state-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using InjectionScript.Runtime.State;
using System;

Console.WriteLine(typeof(InjectionRuntimeState).GetProperties().Length);
```

<a name="entry-csharp-using-injectionscript-runtime-state-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-injectionscript-runtime"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime)

<a name="entry-csharp-using-injectionscript-runtime-using-injectionscriptruntime"></a>
## `using InjectionScript.Runtime;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-injectionscript-runtime-propósito"></a>
### Propósito

Contiene los contratos de compatibilidad con Injection para las llamadas del juego, el estado y el movimiento.

Tipo representativo `FollowComparison`.

<a name="entry-csharp-using-injectionscript-runtime-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `FollowComparison` cuando una condición de parada de `Follow` compare una altura o una distancia con un umbral.

<a name="entry-csharp-using-injectionscript-runtime-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using InjectionScript.Runtime;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `InjectionScript.dll`

<a name="entry-csharp-using-injectionscript-runtime-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using InjectionScript.Runtime;

System.Console.WriteLine(typeof(FollowComparison).Name);
```

<a name="entry-csharp-using-injectionscript-runtime-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using InjectionScript.Runtime;
using System;

Console.WriteLine(typeof(FollowComparison).GetEnumNames().Length);
```

<a name="entry-csharp-using-injectionscript-runtime-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-internal"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-internal)

<a name="entry-csharp-using-internal-using-internal"></a>
## `using Internal;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-internal-propósito"></a>
### Propósito

Contiene funciones de consola internas de la implementación de CLR.

Tipo representativo `Internal.Console`.

<a name="entry-csharp-using-internal-cuándo-usarlo"></a>
### Cuándo usarlo

Comprueba qué ensamblado declara `Internal.Console` al investigar dependencias del CLR. Para escribir en la consola de la aplicación usa `System.Console`.

<a name="entry-csharp-using-internal-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using Internal;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`

<a name="entry-csharp-using-internal-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using Internal;

System.Console.WriteLine(typeof(Internal.Console).Name);
```

<a name="entry-csharp-using-internal-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using Internal;
using System;

System.Console.WriteLine(typeof(Internal.Console).Assembly.GetName().Name);
```

<a name="entry-csharp-using-internal-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · .NET 10](https://learn.microsoft.com/dotnet/api/?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-using-mp3sharpdecodingdecoderslayeri"></a>
## `using MP3Sharp.Decoding.Decoders.LayerI;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-propósito"></a>
### Propósito

Contiene la implementación de la decodificación por subbandas de MPEG Layer I.

Tipo representativo `SubbandLayer1`.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-cuándo-usarlo"></a>
### Cuándo usarlo

Prueba `SubbandLayer1` con una muestra MPEG Layer I cuando el fallo afecte al procesamiento de subbandas.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using MP3Sharp.Decoding.Decoders.LayerI;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerI;

System.Console.WriteLine(typeof(SubbandLayer1).Name);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using MP3Sharp.Decoding.Decoders.LayerI;
using System;

Console.WriteLine(typeof(SubbandLayer1).GetConstructors().Length);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-temas-relacionados"></a>
### Temas relacionados

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-using-mp3sharpdecodingdecoderslayerii"></a>
## `using MP3Sharp.Decoding.Decoders.LayerII;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-propósito"></a>
### Propósito

Contiene la implementación de la decodificación por subbandas de MPEG Layer II.

Tipo representativo `SubbandLayer2`.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-cuándo-usarlo"></a>
### Cuándo usarlo

Usa una muestra MPEG Layer II para examinar `SubbandLayer2` al depurar la asignación de bits y la decodificación de subbandas.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using MP3Sharp.Decoding.Decoders.LayerII;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerII;

System.Console.WriteLine(typeof(SubbandLayer2).Name);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using MP3Sharp.Decoding.Decoders.LayerII;
using System;

Console.WriteLine(typeof(SubbandLayer2).GetConstructors().Length);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-temas-relacionados"></a>
### Temas relacionados

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-using-mp3sharpdecodingdecoderslayeriii"></a>
## `using MP3Sharp.Decoding.Decoders.LayerIII;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-propósito"></a>
### Propósito

Define los metadatos de gránulos y factores de escala de MPEG Layer III.

Tipo representativo `GranuleInfo`.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `GranuleInfo` para comparar los metadatos de los gránulos de una trama y un canal al depurar MPEG Layer III.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using MP3Sharp.Decoding.Decoders.LayerIII;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerIII;

System.Console.WriteLine(typeof(GranuleInfo).Name);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using MP3Sharp.Decoding.Decoders.LayerIII;
using System;

Console.WriteLine(typeof(GranuleInfo).GetFields().Length);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-temas-relacionados"></a>
### Temas relacionados

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-decoding-decoders"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-using-mp3sharpdecodingdecoders"></a>
## `using MP3Sharp.Decoding.Decoders;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-propósito"></a>
### Propósito

Define la interfaz del decodificador y las implementaciones específicas de cada capa MPEG.

Tipo representativo `IFrameDecoder`.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-cuándo-usarlo"></a>
### Cuándo usarlo

Revisa qué implementación de `IFrameDecoder` decodifica la capa MPEG que estás investigando.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using MP3Sharp.Decoding.Decoders;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-decoding-decoders-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using MP3Sharp.Decoding.Decoders;

System.Console.WriteLine(typeof(IFrameDecoder).Name);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using MP3Sharp.Decoding.Decoders;
using System;

Console.WriteLine(typeof(IFrameDecoder).IsAssignableFrom(typeof(LayerIDecoder)));
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-temas-relacionados"></a>
### Temas relacionados

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-decoding"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding)

<a name="entry-csharp-using-mp3sharp-decoding-using-mp3sharpdecoding"></a>
## `using MP3Sharp.Decoding;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-decoding-propósito"></a>
### Propósito

Contiene el lector de flujo de bits MP3, el decodificador y los metadatos de las tramas.

Tipo representativo `Decoder`.

<a name="entry-csharp-using-mp3sharp-decoding-cuándo-usarlo"></a>
### Cuándo usarlo

Prueba `Decoder` con una trama MP3 conocida para aislar un problema de lectura o decodificación.

<a name="entry-csharp-using-mp3sharp-decoding-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using MP3Sharp.Decoding;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-decoding-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using MP3Sharp.Decoding;

System.Console.WriteLine(typeof(Decoder).Name);
```

<a name="entry-csharp-using-mp3sharp-decoding-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using MP3Sharp.Decoding;
using System;

Console.WriteLine(typeof(Decoder).GetConstructors().Length);
```

<a name="entry-csharp-using-mp3sharp-decoding-temas-relacionados"></a>
### Temas relacionados

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-io"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io)

<a name="entry-csharp-using-mp3sharp-io-using-mp3sharpio"></a>
## `using MP3Sharp.IO;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-io-propósito"></a>
### Propósito

Proporciona funciones auxiliares para datos RIFF/WAV y salida de audio con búfer.

Tipo representativo `WaveFile`.

<a name="entry-csharp-using-mp3sharp-io-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `WaveFile` para guardar el PCM de una prueba del decodificador como RIFF/WAV y escucharlo o compararlo.

<a name="entry-csharp-using-mp3sharp-io-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using MP3Sharp.IO;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-io-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using MP3Sharp.IO;

System.Console.WriteLine(typeof(WaveFile).Name);
```

<a name="entry-csharp-using-mp3sharp-io-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using MP3Sharp.IO;
using System;

Console.WriteLine(typeof(WaveFile).BaseType?.Name);
```

<a name="entry-csharp-using-mp3sharp-io-temas-relacionados"></a>
### Temas relacionados

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-support"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support)

<a name="entry-csharp-using-mp3sharp-support-using-mp3sharpsupport"></a>
## `using MP3Sharp.Support;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-support-propósito"></a>
### Propósito

Contiene las funciones auxiliares de compatibilidad que utiliza la implementación del decodificador MP3.

Tipo representativo `SupportClass`.

<a name="entry-csharp-using-mp3sharp-support-cuándo-usarlo"></a>
### Cuándo usarlo

Consulta `SupportClass` al mantener código migrado del decodificador MP3 que aún use sus métodos de compatibilidad.

<a name="entry-csharp-using-mp3sharp-support-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using MP3Sharp.Support;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-support-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using MP3Sharp.Support;

System.Console.WriteLine(typeof(SupportClass).Name);
```

<a name="entry-csharp-using-mp3sharp-support-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using MP3Sharp.Support;
using System;

Console.WriteLine(typeof(SupportClass).Assembly.GetName().Name);
```

<a name="entry-csharp-using-mp3sharp-support-temas-relacionados"></a>
### Temas relacionados

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp)

<a name="entry-csharp-using-mp3sharp-using-mp3sharp"></a>
## `using MP3Sharp;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-propósito"></a>
### Propósito

Proporciona un flujo que decodifica tramas MP3 en datos PCM.

Tipo representativo `MP3Stream`.

<a name="entry-csharp-using-mp3sharp-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `MP3Stream` cuando un componente de audio necesite leer PCM mediante `Stream` a partir de tramas MP3 comprimidas.

<a name="entry-csharp-using-mp3sharp-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using MP3Sharp;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using MP3Sharp;

System.Console.WriteLine(typeof(MP3Stream).Name);
```

<a name="entry-csharp-using-mp3sharp-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using MP3Sharp;
using System;

Console.WriteLine(typeof(System.IO.Stream).IsAssignableFrom(typeof(MP3Stream)));
```

<a name="entry-csharp-using-mp3sharp-temas-relacionados"></a>
### Temas relacionados

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-microsoft-csharp-runtimebinder"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder)

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-using-microsoftcsharpruntimebinder"></a>
## `using Microsoft.CSharp.RuntimeBinder;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-propósito"></a>
### Propósito

Enlace en ejecución de operaciones dinámicas de C#.

Tipo representativo `RuntimeBinderException`.

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-cuándo-usarlo"></a>
### Cuándo usarlo

Controla RuntimeBinderException si falta un miembro esperado.

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using Microsoft.CSharp.RuntimeBinder;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `Microsoft.CSharp.dll`

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using Microsoft.CSharp.RuntimeBinder;

System.Console.WriteLine(typeof(RuntimeBinderException).Name);
```

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.CSharp.RuntimeBinder;

dynamic value = "ore";
try { Console.WriteLine(value.MissingName); }
catch (RuntimeBinderException) { Console.WriteLine("Member unavailable"); }
```

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · Microsoft.CSharp.RuntimeBinder](https://learn.microsoft.com/dotnet/api/microsoft.csharp.runtimebinder?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.csharp.runtimebinder?view=net-10.0`


<a name="entry-csharp-using-microsoft-csharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp)

<a name="entry-csharp-using-microsoft-csharp-using-microsoftcsharp"></a>
## `using Microsoft.CSharp;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-csharp-propósito"></a>
### Propósito

Proveedor C# para generadores CodeDOM antiguos.

Tipo representativo `CSharpCodeProvider`.

<a name="entry-csharp-using-microsoft-csharp-cuándo-usarlo"></a>
### Cuándo usarlo

Úsalo al mantener una canalización CodeDOM con el paquete System.CodeDom. FileExtension se puede consultar directamente.

<a name="entry-csharp-using-microsoft-csharp-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using Microsoft.CSharp;`
- Ensamblados `System.CodeDom.dll`
- El ensamblado reenvía tipos a otra DLL `System.CodeDom.dll`

<a name="entry-csharp-using-microsoft-csharp-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using Microsoft.CSharp;

System.Console.WriteLine(typeof(CSharpCodeProvider).Name);
```

<a name="entry-csharp-using-microsoft-csharp-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.CSharp;

using var provider = new CSharpCodeProvider();
Console.WriteLine(provider.FileExtension);
```

<a name="entry-csharp-using-microsoft-csharp-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · Microsoft.CSharp](https://learn.microsoft.com/dotnet/api/microsoft.csharp?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.csharp?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-microsoft-codeanalysis-csharp-scripting"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting)

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-scripting-using-microsoftcodeanalysiscsharpscripting"></a>
## `using Microsoft.CodeAnalysis.CSharp.Scripting;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-scripting-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.CompilerHost/CSharpScriptCompiler.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-scripting-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using Microsoft.CodeAnalysis.CSharp.Scripting;
```


<a name="entry-csharp-using-microsoft-codeanalysis-csharp-syntax"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax)

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-syntax-using-microsoftcodeanalysiscsharpsyntax"></a>
## `using Microsoft.CodeAnalysis.CSharp.Syntax;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-syntax-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceAnalysis.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceSymbols.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CSharpApiCallCatalog.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-syntax-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using Microsoft.CodeAnalysis.CSharp.Syntax;
```


<a name="entry-csharp-using-microsoft-codeanalysis-csharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp)

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-using-microsoftcodeanalysiscsharp"></a>
## `using Microsoft.CodeAnalysis.CSharp;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceAnalysis.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceSymbols.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CSharpApiCallCatalog.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using Microsoft.CodeAnalysis.CSharp;
```


<a name="entry-csharp-using-microsoft-codeanalysis-completion"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion)

<a name="entry-csharp-using-microsoft-codeanalysis-completion-using-microsoftcodeanalysiscompletion"></a>
## `using Microsoft.CodeAnalysis.Completion;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-microsoft-codeanalysis-completion-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.CompilerHost/CSharpLanguageService.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-completion-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using Microsoft.CodeAnalysis.Completion;
```


<a name="entry-csharp-using-microsoft-codeanalysis-findsymbols"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols)

<a name="entry-csharp-using-microsoft-codeanalysis-findsymbols-using-microsoftcodeanalysisfindsymbols"></a>
## `using Microsoft.CodeAnalysis.FindSymbols;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-microsoft-codeanalysis-findsymbols-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.CompilerHost/CSharpLanguageService.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-findsymbols-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using Microsoft.CodeAnalysis.FindSymbols;
```


<a name="entry-csharp-using-microsoft-codeanalysis-operations"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations)

<a name="entry-csharp-using-microsoft-codeanalysis-operations-using-microsoftcodeanalysisoperations"></a>
## `using Microsoft.CodeAnalysis.Operations;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-microsoft-codeanalysis-operations-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.CompilerHost/CSharpCancellationRewriter.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-operations-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using Microsoft.CodeAnalysis.Operations;
```


<a name="entry-csharp-using-microsoft-codeanalysis-quickinfo"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo)

<a name="entry-csharp-using-microsoft-codeanalysis-quickinfo-using-microsoftcodeanalysisquickinfo"></a>
## `using Microsoft.CodeAnalysis.QuickInfo;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-microsoft-codeanalysis-quickinfo-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.CompilerHost/CSharpLanguageService.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-quickinfo-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using Microsoft.CodeAnalysis.QuickInfo;
```


<a name="entry-csharp-using-microsoft-codeanalysis-scripting"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting)

<a name="entry-csharp-using-microsoft-codeanalysis-scripting-using-microsoftcodeanalysisscripting"></a>
## `using Microsoft.CodeAnalysis.Scripting;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-microsoft-codeanalysis-scripting-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.CompilerHost/CompilerContext.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CSharpScriptCompiler.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-scripting-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using Microsoft.CodeAnalysis.Scripting;
```


<a name="entry-csharp-using-microsoft-codeanalysis-text"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text)

<a name="entry-csharp-using-microsoft-codeanalysis-text-using-microsoftcodeanalysistext"></a>
## `using Microsoft.CodeAnalysis.Text;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-microsoft-codeanalysis-text-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceAnalysis.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CSharpLanguageService.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-text-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using Microsoft.CodeAnalysis.Text;
```


<a name="entry-csharp-using-microsoft-codeanalysis"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis)

<a name="entry-csharp-using-microsoft-codeanalysis-using-microsoftcodeanalysis"></a>
## `using Microsoft.CodeAnalysis;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-microsoft-codeanalysis-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.CompilerHost/CompilerContext.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceAnalysis.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceSymbols.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using Microsoft.CodeAnalysis;
```


<a name="entry-csharp-using-microsoft-sqlserver-server"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server)

<a name="entry-csharp-using-microsoft-sqlserver-server-using-microsoftsqlserverserver"></a>
## `using Microsoft.SqlServer.Server;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-sqlserver-server-propósito"></a>
### Propósito

Tipos heredados para registros, metadatos y tipos definidos por el usuario en SQL Server.

Tipo representativo `SqlMetaData`.

<a name="entry-csharp-using-microsoft-sqlserver-server-cuándo-usarlo"></a>
### Cuándo usarlo

Describe el esquema de un parámetro de tabla en un proyecto System.Data.SqlClient existente. Comprueba el paquete del proveedor.

<a name="entry-csharp-using-microsoft-sqlserver-server-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using Microsoft.SqlServer.Server;`
- Ensamblados `System.Data.SqlClient.dll`
- El ensamblado reenvía tipos a otra DLL `System.Data.SqlClient.dll`

<a name="entry-csharp-using-microsoft-sqlserver-server-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using Microsoft.SqlServer.Server;

System.Console.WriteLine(typeof(SqlMetaData).Name);
```

<a name="entry-csharp-using-microsoft-sqlserver-server-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.SqlServer.Server;

var column = new SqlMetaData("Quantity", System.Data.SqlDbType.Int);
Console.WriteLine(column.Name);
```

<a name="entry-csharp-using-microsoft-sqlserver-server-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · Microsoft.SqlServer.Server](https://learn.microsoft.com/dotnet/api/microsoft.sqlserver.server?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.sqlserver.server?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-microsoft-visualbasic-compilerservices"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices)

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-using-microsoftvisualbasiccompilerservices"></a>
## `using Microsoft.VisualBasic.CompilerServices;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-propósito"></a>
### Propósito

Funciones en tiempo de ejecución que aplican las reglas del compilador Visual Basic.

Tipo representativo `Conversions`.

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-cuándo-usarlo"></a>
### Cuándo usarlo

Úsalas en un adaptador que deba reproducir una regla de conversión heredada de Visual Basic.

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using Microsoft.VisualBasic.CompilerServices;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `Microsoft.VisualBasic.Core.dll`
- El ensamblado reenvía tipos a otra DLL `Microsoft.VisualBasic.Core.dll`

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using Microsoft.VisualBasic.CompilerServices;

System.Console.WriteLine(typeof(Conversions).Name);
```

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.VisualBasic.CompilerServices;

int count = Conversions.ToInteger("42");
Console.WriteLine(count + 1);
```

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · Microsoft.VisualBasic.CompilerServices](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic.compilerservices?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic.compilerservices?view=net-10.0`


<a name="entry-csharp-using-microsoft-visualbasic-fileio"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio)

<a name="entry-csharp-using-microsoft-visualbasic-fileio-using-microsoftvisualbasicfileio"></a>
## `using Microsoft.VisualBasic.FileIO;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-visualbasic-fileio-propósito"></a>
### Propósito

Analizador de texto y operaciones con archivos de Visual Basic.

Tipo representativo `TextFieldParser`.

<a name="entry-csharp-using-microsoft-visualbasic-fileio-cuándo-usarlo"></a>
### Cuándo usarlo

Lee campos CSV entre comillas mediante TextFieldParser.

<a name="entry-csharp-using-microsoft-visualbasic-fileio-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using Microsoft.VisualBasic.FileIO;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `Microsoft.VisualBasic.Core.dll`
- El ensamblado reenvía tipos a otra DLL `Microsoft.VisualBasic.Core.dll`

<a name="entry-csharp-using-microsoft-visualbasic-fileio-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using Microsoft.VisualBasic.FileIO;

System.Console.WriteLine(typeof(TextFieldParser).Name);
```

<a name="entry-csharp-using-microsoft-visualbasic-fileio-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.VisualBasic.FileIO;

using var input = new System.IO.StringReader("\"Iron, pure\",42");
using var parser = new TextFieldParser(input);
parser.SetDelimiters(",");
Console.WriteLine(parser.ReadFields()![0]);
```

<a name="entry-csharp-using-microsoft-visualbasic-fileio-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · Microsoft.VisualBasic.FileIO](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic.fileio?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic.fileio?view=net-10.0`


<a name="entry-csharp-using-microsoft-visualbasic"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic)

<a name="entry-csharp-using-microsoft-visualbasic-using-microsoftvisualbasic"></a>
## `using Microsoft.VisualBasic;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-visualbasic-propósito"></a>
### Propósito

Funciones de cadenas y conversiones compartidas con Visual Basic.

Tipo representativo `Strings`.

<a name="entry-csharp-using-microsoft-visualbasic-cuándo-usarlo"></a>
### Cuándo usarlo

Conserva el comportamiento de una rutina VB migrada que extrae los últimos caracteres de un identificador.

<a name="entry-csharp-using-microsoft-visualbasic-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using Microsoft.VisualBasic;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `Microsoft.VisualBasic.Core.dll`
- El ensamblado reenvía tipos a otra DLL `Microsoft.VisualBasic.Core.dll`, `System.CodeDom.dll`

<a name="entry-csharp-using-microsoft-visualbasic-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using Microsoft.VisualBasic;

System.Console.WriteLine(typeof(Strings).Name);
```

<a name="entry-csharp-using-microsoft-visualbasic-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.VisualBasic;

Console.WriteLine(Strings.Right("ore-0042", 4));
```

<a name="entry-csharp-using-microsoft-visualbasic-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · Microsoft.VisualBasic](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic?view=net-10.0`


<a name="entry-csharp-using-microsoft-web-webview2-core"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core)

<a name="entry-csharp-using-microsoft-web-webview2-core-using-microsoftwebwebview2core"></a>
## `using Microsoft.Web.WebView2.Core;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-microsoft-web-webview2-core-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.TheiaHost/Program.cs`
- `Project_Manager/src/ClassicUO.Manager/ManagerWebViewResources.cs`
- `Project_Manager/src/ClassicUO.Manager/Program.cs`

<a name="entry-csharp-using-microsoft-web-webview2-core-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using Microsoft.Web.WebView2.Core;
```


<a name="entry-csharp-using-microsoft-web-webview2-winforms"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms)

<a name="entry-csharp-using-microsoft-web-webview2-winforms-using-microsoftwebwebview2winforms"></a>
## `using Microsoft.Web.WebView2.WinForms;`

[C#](ES-CSharp-Using-Index)

El espacio de nombres se usa en el código del proyecto. Para importarlo se necesita una referencia al ensamblado correspondiente.

<a name="entry-csharp-using-microsoft-web-webview2-winforms-uso"></a>
### Uso

- `Project_Full/src/ClassicUO.TheiaHost/Program.cs`
- `Project_Manager/src/ClassicUO.Manager/ManagerWebViewLifecycle.cs`
- `Project_Manager/src/ClassicUO.Manager/Program.cs`

<a name="entry-csharp-using-microsoft-web-webview2-winforms-ejemplo-de-importación"></a>
### Ejemplo de importación

```csharp
using Microsoft.Web.WebView2.WinForms;
```


<a name="entry-csharp-using-microsoft-win32-safehandles"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles)

<a name="entry-csharp-using-microsoft-win32-safehandles-using-microsoftwin32safehandles"></a>
## `using Microsoft.Win32.SafeHandles;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-win32-safehandles-propósito"></a>
### Propósito

Contenedores administrados para identificadores nativos.

Tipo representativo `SafeFileHandle`.

<a name="entry-csharp-using-microsoft-win32-safehandles-cuándo-usarlo"></a>
### Cuándo usarlo

Indica quién libera un identificador recibido por interoperabilidad. Usa ownsHandle si el contenedor gestiona su ciclo de vida.

<a name="entry-csharp-using-microsoft-win32-safehandles-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using Microsoft.Win32.SafeHandles;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `Microsoft.Win32.Registry.dll`, `System.Diagnostics.Process.dll`, `System.IO.MemoryMappedFiles.dll`, `System.IO.Pipes.dll`, `System.Private.CoreLib.dll`, `System.Security.Cryptography.dll`, `System.Security.Principal.Windows.dll`
- El ensamblado reenvía tipos a otra DLL `Microsoft.Win32.Registry.dll`, `System.Diagnostics.Process.dll`, `System.IO.MemoryMappedFiles.dll`, `System.IO.Pipes.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Cryptography.dll`, `System.Security.Principal.Windows.dll`

<a name="entry-csharp-using-microsoft-win32-safehandles-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using Microsoft.Win32.SafeHandles;

System.Console.WriteLine(typeof(SafeFileHandle).Name);
```

<a name="entry-csharp-using-microsoft-win32-safehandles-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.Win32.SafeHandles;

using var sentinel = new SafeFileHandle(IntPtr.Zero, ownsHandle: false);
Console.WriteLine(sentinel.IsInvalid);
```

<a name="entry-csharp-using-microsoft-win32-safehandles-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · Microsoft.Win32.SafeHandles](https://learn.microsoft.com/dotnet/api/microsoft.win32.safehandles?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.win32.safehandles?view=net-10.0`


<a name="entry-csharp-using-microsoft-win32"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32)

<a name="entry-csharp-using-microsoft-win32-using-microsoftwin32"></a>
## `using Microsoft.Win32;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-win32-propósito"></a>
### Propósito

Claves, ramas y vistas del Registro de Windows.

Tipo representativo `RegistryHive`.

<a name="entry-csharp-using-microsoft-win32-cuándo-usarlo"></a>
### Cuándo usarlo

Describe el ámbito de un ajuste con RegistryHive en una herramienta de Windows.

<a name="entry-csharp-using-microsoft-win32-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using Microsoft.Win32;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `Microsoft.Win32.Registry.dll`
- El ensamblado reenvía tipos a otra DLL `Microsoft.Win32.Registry.dll`, `Microsoft.Win32.SystemEvents.dll`

<a name="entry-csharp-using-microsoft-win32-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using Microsoft.Win32;

System.Console.WriteLine(typeof(RegistryHive).Name);
```

<a name="entry-csharp-using-microsoft-win32-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.Win32;

if (OperatingSystem.IsWindows())
{
    RegistryHive scope = RegistryHive.CurrentUser;
    Console.WriteLine(scope);
}
```

<a name="entry-csharp-using-microsoft-win32-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · Microsoft.Win32](https://learn.microsoft.com/dotnet/api/microsoft.win32?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.win32?view=net-10.0`


<a name="entry-csharp-using-microsoft-xna-framework-audio"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio)

<a name="entry-csharp-using-microsoft-xna-framework-audio-using-microsoftxnaframeworkaudio"></a>
## `using Microsoft.Xna.Framework.Audio;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-audio-propósito"></a>
### Propósito

Efectos de sonido, transmisión de audio y canales en FNA.

Tipo representativo `AudioChannels`.

<a name="entry-csharp-using-microsoft-xna-framework-audio-cuándo-usarlo"></a>
### Cuándo usarlo

Registra la disposición de canales esperada en los metadatos de un audio.

<a name="entry-csharp-using-microsoft-xna-framework-audio-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using Microsoft.Xna.Framework.Audio;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-audio-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using Microsoft.Xna.Framework.Audio;

System.Console.WriteLine(typeof(AudioChannels).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-audio-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.Xna.Framework.Audio;

AudioChannels layout = AudioChannels.Stereo;
Console.WriteLine((int)layout);
```

<a name="entry-csharp-using-microsoft-xna-framework-audio-temas-relacionados"></a>
### Temas relacionados

- [FNA](https://fna-xna.github.io/)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-content"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content)

<a name="entry-csharp-using-microsoft-xna-framework-content-using-microsoftxnaframeworkcontent"></a>
## `using Microsoft.Xna.Framework.Content;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-content-propósito"></a>
### Propósito

Carga de recursos compilados y metadatos de serialización de XNA/FNA.

Tipo representativo `ContentSerializerAttribute`.

<a name="entry-csharp-using-microsoft-xna-framework-content-cuándo-usarlo"></a>
### Cuándo usarlo

Consulta las opciones de un modelo de contenido antes de inicializar el sistema gráfico o de audio.

<a name="entry-csharp-using-microsoft-xna-framework-content-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using Microsoft.Xna.Framework.Content;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-content-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using Microsoft.Xna.Framework.Content;

System.Console.WriteLine(typeof(ContentSerializerAttribute).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-content-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.Xna.Framework.Content;

var field = new ContentSerializerAttribute { Optional = true };
Console.WriteLine(field.Optional);
```

<a name="entry-csharp-using-microsoft-xna-framework-content-temas-relacionados"></a>
### Temas relacionados

- [FNA](https://fna-xna.github.io/)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-design"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design)

<a name="entry-csharp-using-microsoft-xna-framework-design-using-microsoftxnaframeworkdesign"></a>
## `using Microsoft.Xna.Framework.Design;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-design-propósito"></a>
### Propósito

Convertidores para tipos matemáticos de FNA y valores de diseño.

Tipo representativo `Vector2Converter`.

<a name="entry-csharp-using-microsoft-xna-framework-design-cuándo-usarlo"></a>
### Cuándo usarlo

Consulta o convierte un vector en un panel de propiedades compatible con TypeConverter.

<a name="entry-csharp-using-microsoft-xna-framework-design-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using Microsoft.Xna.Framework.Design;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-design-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using Microsoft.Xna.Framework.Design;

System.Console.WriteLine(typeof(Vector2Converter).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-design-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.Xna.Framework.Design;

var converter = new Vector2Converter();
Console.WriteLine(converter.CanConvertTo(typeof(string)));
```

<a name="entry-csharp-using-microsoft-xna-framework-design-temas-relacionados"></a>
### Temas relacionados

- [FNA](https://fna-xna.github.io/)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector)

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-using-microsoftxnaframeworkgraphicspackedvector"></a>
## `using Microsoft.Xna.Framework.Graphics.PackedVector;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-propósito"></a>
### Propósito

Representaciones compactas de componentes de vértices y píxeles.

Tipo representativo `HalfVector2`.

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-cuándo-usarlo"></a>
### Cuándo usarlo

Empaqueta dos valores de coma flotante en media precisión y recupéralos para validar el recurso.

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using Microsoft.Xna.Framework.Graphics.PackedVector;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using Microsoft.Xna.Framework.Graphics.PackedVector;

System.Console.WriteLine(typeof(HalfVector2).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.Xna.Framework.Graphics.PackedVector;

var packed = new HalfVector2(0.5f, 1f);
Console.WriteLine(packed.ToVector2().X);
```

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-temas-relacionados"></a>
### Temas relacionados

- [FNA](https://fna-xna.github.io/)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-graphics"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics)

<a name="entry-csharp-using-microsoft-xna-framework-graphics-using-microsoftxnaframeworkgraphics"></a>
## `using Microsoft.Xna.Framework.Graphics;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-graphics-propósito"></a>
### Propósito

Dispositivos gráficos, texturas, efectos, proyección y dibujo.

Tipo representativo `Viewport`.

<a name="entry-csharp-using-microsoft-xna-framework-graphics-cuándo-usarlo"></a>
### Cuándo usarlo

Describe el área visible de una superposición y calcula su relación de aspecto.

<a name="entry-csharp-using-microsoft-xna-framework-graphics-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using Microsoft.Xna.Framework.Graphics;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.Renderer.dll`, `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-graphics-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using Microsoft.Xna.Framework.Graphics;

System.Console.WriteLine(typeof(Viewport).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-graphics-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.Xna.Framework.Graphics;

var viewport = new Viewport(0, 0, 1920, 1080);
Console.WriteLine(viewport.AspectRatio);
```

<a name="entry-csharp-using-microsoft-xna-framework-graphics-temas-relacionados"></a>
### Temas relacionados

- [FNA](https://fna-xna.github.io/)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-input-touch"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch)

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-using-microsoftxnaframeworkinputtouch"></a>
## `using Microsoft.Xna.Framework.Input.Touch;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-propósito"></a>
### Propósito

Contactos táctiles, gestos y características del dispositivo táctil.

Tipo representativo `TouchLocationState`.

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-cuándo-usarlo"></a>
### Cuándo usarlo

Procesa las transiciones entre presionar, mover y soltar en un adaptador de entrada.

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using Microsoft.Xna.Framework.Input.Touch;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using Microsoft.Xna.Framework.Input.Touch;

System.Console.WriteLine(typeof(TouchLocationState).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.Xna.Framework.Input.Touch;

TouchLocationState state = TouchLocationState.Pressed;
Console.WriteLine(state == TouchLocationState.Pressed);
```

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-temas-relacionados"></a>
### Temas relacionados

- [FNA](https://fna-xna.github.io/)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-input"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input)

<a name="entry-csharp-using-microsoft-xna-framework-input-using-microsoftxnaframeworkinput"></a>
## `using Microsoft.Xna.Framework.Input;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-input-propósito"></a>
### Propósito

Teclado, mando, ratón y sus estados.

Tipo representativo `Keys`.

<a name="entry-csharp-using-microsoft-xna-framework-input-cuándo-usarlo"></a>
### Cuándo usarlo

Representa un atajo en el modelo de asignaciones antes de leer la entrada física.

<a name="entry-csharp-using-microsoft-xna-framework-input-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using Microsoft.Xna.Framework.Input;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-input-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using Microsoft.Xna.Framework.Input;

System.Console.WriteLine(typeof(Keys).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-input-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.Xna.Framework.Input;

Keys hotkey = Keys.F5;
Console.WriteLine(hotkey);
```

<a name="entry-csharp-using-microsoft-xna-framework-input-temas-relacionados"></a>
### Temas relacionados

- [FNA](https://fna-xna.github.io/)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-media"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media)

<a name="entry-csharp-using-microsoft-xna-framework-media-using-microsoftxnaframeworkmedia"></a>
## `using Microsoft.Xna.Framework.Media;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-media-propósito"></a>
### Propósito

Reproducción multimedia y estados de canciones o vídeos.

Tipo representativo `MediaState`.

<a name="entry-csharp-using-microsoft-xna-framework-media-cuándo-usarlo"></a>
### Cuándo usarlo

Actualiza un indicador según el estado de reproducción. El ejemplo representa un elemento en pausa.

<a name="entry-csharp-using-microsoft-xna-framework-media-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using Microsoft.Xna.Framework.Media;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-media-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using Microsoft.Xna.Framework.Media;

System.Console.WriteLine(typeof(MediaState).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-media-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.Xna.Framework.Media;

MediaState state = MediaState.Paused;
Console.WriteLine(state == MediaState.Playing ? "Playing" : "Idle");
```

<a name="entry-csharp-using-microsoft-xna-framework-media-temas-relacionados"></a>
### Temas relacionados

- [FNA](https://fna-xna.github.io/)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-storage"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage)

<a name="entry-csharp-using-microsoft-xna-framework-storage-using-microsoftxnaframeworkstorage"></a>
## `using Microsoft.Xna.Framework.Storage;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-storage-propósito"></a>
### Propósito

Dispositivos de almacenamiento y contenedores de datos compatibles con XNA.

Tipo representativo `StorageContainer`.

<a name="entry-csharp-using-microsoft-xna-framework-storage-cuándo-usarlo"></a>
### Cuándo usarlo

Identifica la API de guardado de una aplicación portada. Acceder a los datos requiere inicializar el contenedor.

<a name="entry-csharp-using-microsoft-xna-framework-storage-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using Microsoft.Xna.Framework.Storage;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-storage-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using Microsoft.Xna.Framework.Storage;

System.Console.WriteLine(typeof(StorageContainer).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-storage-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.Xna.Framework.Storage;

Console.WriteLine(typeof(StorageContainer).FullName);
```

<a name="entry-csharp-using-microsoft-xna-framework-storage-temas-relacionados"></a>
### Temas relacionados

- [FNA](https://fna-xna.github.io/)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework)

<a name="entry-csharp-using-microsoft-xna-framework-using-microsoftxnaframework"></a>
## `using Microsoft.Xna.Framework;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-propósito"></a>
### Propósito

Geometría, colores y tipos matemáticos compatibles con XNA en FNA.

Tipo representativo `Vector2`.

<a name="entry-csharp-using-microsoft-xna-framework-cuándo-usarlo"></a>
### Cuándo usarlo

Calcula una distancia bidimensional con Vector2 en un mapa o diseño.

<a name="entry-csharp-using-microsoft-xna-framework-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using Microsoft.Xna.Framework;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using Microsoft.Xna.Framework;

System.Console.WriteLine(typeof(Vector2).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.Xna.Framework;

Console.WriteLine(Vector2.Distance(new Vector2(0, 0), new Vector2(3, 4)));
```

<a name="entry-csharp-using-microsoft-xna-framework-temas-relacionados"></a>
### Temas relacionados

- [FNA](https://fna-xna.github.io/)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-sdl2"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2)

<a name="entry-csharp-using-sdl2-using-sdl2"></a>
## `using SDL2;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-sdl2-propósito"></a>
### Propósito

Expone la interfaz nativa de SDL 2 que utiliza el componente de renderizado y entrada.

Tipo representativo `SDL`.

<a name="entry-csharp-using-sdl2-cuándo-usarlo"></a>
### Cuándo usarlo

Comprueba el enlace `SDL` de SDL 2 en una prueba del cliente gráfico para identificar el proveedor nativo de ventanas y entrada.

<a name="entry-csharp-using-sdl2-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using SDL2;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `FNA.dll`

<a name="entry-csharp-using-sdl2-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using SDL2;

System.Console.WriteLine(typeof(SDL).Name);
```

<a name="entry-csharp-using-sdl2-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using SDL2;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

<a name="entry-csharp-using-sdl2-temas-relacionados"></a>
### Temas relacionados

- [FNA](https://fna-xna.github.io/)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-sdl3"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3)

<a name="entry-csharp-using-sdl3-using-sdl3"></a>
## `using SDL3;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-sdl3-propósito"></a>
### Propósito

Expone la interfaz nativa de SDL 3 para un componente compatible de gráficos y entrada.

Tipo representativo `SDL`.

<a name="entry-csharp-using-sdl3-cuándo-usarlo"></a>
### Cuándo usarlo

Comprueba el enlace `SDL` de SDL 3 para validar la configuración del proveedor y la compatibilidad de la biblioteca nativa.

<a name="entry-csharp-using-sdl3-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using SDL3;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `FNA.dll`

<a name="entry-csharp-using-sdl3-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using SDL3;

System.Console.WriteLine(typeof(SDL).Name);
```

<a name="entry-csharp-using-sdl3-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using SDL3;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

<a name="entry-csharp-using-sdl3-temas-relacionados"></a>
### Temas relacionados

- [FNA](https://fna-xna.github.io/)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-stbrectpacksharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp)

<a name="entry-csharp-using-stbrectpacksharp-using-stbrectpacksharp"></a>
## `using StbRectPackSharp;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-stbrectpacksharp-propósito"></a>
### Propósito

Proporciona componentes para empaquetar rectángulos en atlas de texturas.

Tipo representativo `Packer`.

<a name="entry-csharp-using-stbrectpacksharp-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `Packer` en el renderizado para reservar rectángulos a varios sprites pequeños en un atlas de texturas.

<a name="entry-csharp-using-stbrectpacksharp-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using StbRectPackSharp;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.Utility.dll`

<a name="entry-csharp-using-stbrectpacksharp-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using StbRectPackSharp;

System.Console.WriteLine(typeof(Packer).Name);
```

<a name="entry-csharp-using-stbrectpacksharp-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using StbRectPackSharp;
using System;

Console.WriteLine(typeof(Packer).Assembly.GetName().Name);
```

<a name="entry-csharp-using-stbrectpacksharp-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-stbtexteditsharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp)

<a name="entry-csharp-using-stbtexteditsharp-using-stbtexteditsharp"></a>
## `using StbTextEditSharp;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-stbtexteditsharp-propósito"></a>
### Propósito

Proporciona componentes para gestionar el estado de edición, el cursor, la selección y la función de deshacer en controles de texto.

Tipo representativo `TextEdit`.

<a name="entry-csharp-using-stbtexteditsharp-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `TextEdit` en un campo personalizado para gestionar el cursor, la selección y el historial de deshacer por separado del renderizado.

<a name="entry-csharp-using-stbtexteditsharp-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using StbTextEditSharp;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.Utility.dll`

<a name="entry-csharp-using-stbtexteditsharp-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using StbTextEditSharp;

System.Console.WriteLine(typeof(TextEdit).Name);
```

<a name="entry-csharp-using-stbtexteditsharp-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using StbTextEditSharp;
using System;

Console.WriteLine(typeof(TextEdit).Assembly.GetName().Name);
```

<a name="entry-csharp-using-stbtexteditsharp-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-buffers-binary"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary)

<a name="entry-csharp-using-system-buffers-binary-using-systembuffersbinary"></a>
## `using System.Buffers.Binary;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-buffers-binary-propósito"></a>
### Propósito

Lectura y escritura de valores con un orden de bytes explícito.

Tipo representativo `BinaryPrimitives`.

<a name="entry-csharp-using-system-buffers-binary-cuándo-usarlo"></a>
### Cuándo usarlo

Decodifica un campo de cabecera según la convención del formato.

<a name="entry-csharp-using-system-buffers-binary-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Buffers.Binary;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Memory.dll`, `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-buffers-binary-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Buffers.Binary;

System.Console.WriteLine(typeof(BinaryPrimitives).Name);
```

<a name="entry-csharp-using-system-buffers-binary-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Buffers.Binary;

byte[] field = [0x01, 0x2C];
Console.WriteLine(BinaryPrimitives.ReadUInt16BigEndian(field));
```

<a name="entry-csharp-using-system-buffers-binary-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Buffers.Binary](https://learn.microsoft.com/dotnet/api/system.buffers.binary?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers.binary?view=net-10.0`


<a name="entry-csharp-using-system-buffers-text"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text)

<a name="entry-csharp-using-system-buffers-text-using-systembufferstext"></a>
## `using System.Buffers.Text;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-buffers-text-propósito"></a>
### Propósito

Análisis y formato en búferes UTF-8.

Tipo representativo `Utf8Parser`.

<a name="entry-csharp-using-system-buffers-text-cuándo-usarlo"></a>
### Cuándo usarlo

Extrae el número inicial y continúa desde la cantidad de bytes consumidos.

<a name="entry-csharp-using-system-buffers-text-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Buffers.Text;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-buffers-text-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Buffers.Text;

System.Console.WriteLine(typeof(Utf8Parser).Name);
```

<a name="entry-csharp-using-system-buffers-text-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Buffers.Text;

if (Utf8Parser.TryParse("42,iron"u8, out int amount, out int consumed))
    Console.WriteLine($"{amount} ({consumed} bytes)");
```

<a name="entry-csharp-using-system-buffers-text-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Buffers.Text](https://learn.microsoft.com/dotnet/api/system.buffers.text?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers.text?view=net-10.0`


<a name="entry-csharp-using-system-buffers"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers)

<a name="entry-csharp-using-system-buffers-using-systembuffers"></a>
## `using System.Buffers;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-buffers-propósito"></a>
### Propósito

Grupos de búferes y abstracciones de memoria.

Tipo representativo `ArrayPool<T>`.

<a name="entry-csharp-using-system-buffers-cuándo-usarlo"></a>
### Cuándo usarlo

Alquila un arreglo temporal y devuélvelo en el bloque finally.

<a name="entry-csharp-using-system-buffers-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Buffers;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Memory.dll`, `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-buffers-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Buffers;

System.Console.WriteLine(typeof(ArrayPool<int>).Name);
```

<a name="entry-csharp-using-system-buffers-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Buffers;

byte[] buffer = ArrayPool<byte>.Shared.Rent(16);
try { buffer[0] = 42; Console.WriteLine(buffer[0]); }
finally { ArrayPool<byte>.Shared.Return(buffer); }
```

<a name="entry-csharp-using-system-buffers-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Buffers](https://learn.microsoft.com/dotnet/api/system.buffers?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers?view=net-10.0`


<a name="entry-csharp-using-system-codedom-compiler"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler)

<a name="entry-csharp-using-system-codedom-compiler-using-systemcodedomcompiler"></a>
## `using System.CodeDom.Compiler;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-codedom-compiler-propósito"></a>
### Propósito

Metadatos y herramientas para generadores de código. GeneratedCodeAttribute pertenece a la biblioteca de ejecución.

Tipo representativo `GeneratedCodeAttribute`.

<a name="entry-csharp-using-system-codedom-compiler-cuándo-usarlo"></a>
### Cuándo usarlo

Anota las declaraciones generadas con el nombre y la versión de la herramienta.

<a name="entry-csharp-using-system-codedom-compiler-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.CodeDom.Compiler;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.CodeDom.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-codedom-compiler-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.CodeDom.Compiler;

System.Console.WriteLine(typeof(GeneratedCodeAttribute).Name);
```

<a name="entry-csharp-using-system-codedom-compiler-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.CodeDom.Compiler;

var origin = new GeneratedCodeAttribute("ExampleGenerator", "1.0");
Console.WriteLine(origin.Tool);
```

<a name="entry-csharp-using-system-codedom-compiler-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.CodeDom.Compiler](https://learn.microsoft.com/dotnet/api/system.codedom.compiler?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.codedom.compiler?view=net-10.0`


<a name="entry-csharp-using-system-codedom"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom)

<a name="entry-csharp-using-system-codedom-using-systemcodedom"></a>
## `using System.CodeDom;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-codedom-propósito"></a>
### Propósito

Tipos para representar código como un árbol de objetos.

Tipo representativo `CodeTypeDeclaration`.

<a name="entry-csharp-using-system-codedom-cuándo-usarlo"></a>
### Cuándo usarlo

Describe una clase y sus miembros antes de generar código en una canalización CodeDOM existente. Requiere System.CodeDom.

<a name="entry-csharp-using-system-codedom-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.CodeDom;`
- Ensamblados `System.CodeDom.dll`
- El ensamblado reenvía tipos a otra DLL `System.CodeDom.dll`

<a name="entry-csharp-using-system-codedom-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.CodeDom;

System.Console.WriteLine(typeof(CodeTypeDeclaration).Name);
```

<a name="entry-csharp-using-system-codedom-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.CodeDom;

var model = new CodeTypeDeclaration("LootSummary");
model.Members.Add(new CodeMemberField(typeof(int), "Count"));
Console.WriteLine(model.Members.Count);
```

<a name="entry-csharp-using-system-codedom-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.CodeDom](https://learn.microsoft.com/dotnet/api/system.codedom?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.codedom?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-collections-concurrent"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent)

<a name="entry-csharp-using-system-collections-concurrent-using-systemcollectionsconcurrent"></a>
## `using System.Collections.Concurrent;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-concurrent-propósito"></a>
### Propósito

Colecciones seguras frente a accesos concurrentes.

Tipo representativo `ConcurrentQueue<T>`.

<a name="entry-csharp-using-system-collections-concurrent-cuándo-usarlo"></a>
### Cuándo usarlo

Pasa mensajes entre tareas mediante ConcurrentQueue.

<a name="entry-csharp-using-system-collections-concurrent-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Collections.Concurrent;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Collections.Concurrent.dll`, `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Collections.Concurrent.dll`, `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-collections-concurrent-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Collections.Concurrent;

System.Console.WriteLine(typeof(ConcurrentQueue<int>).Name);
```

<a name="entry-csharp-using-system-collections-concurrent-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Collections.Concurrent;

var queue = new ConcurrentQueue<string>();
queue.Enqueue("Inventory refreshed");
if (queue.TryDequeue(out var message)) Console.WriteLine(message);
```

<a name="entry-csharp-using-system-collections-concurrent-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Collections.Concurrent](https://learn.microsoft.com/dotnet/api/system.collections.concurrent?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.concurrent?view=net-10.0`


<a name="entry-csharp-using-system-collections-frozen"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen)

<a name="entry-csharp-using-system-collections-frozen-using-systemcollectionsfrozen"></a>
## `using System.Collections.Frozen;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-frozen-propósito"></a>
### Propósito

Colecciones de solo lectura optimizadas para buscar tras su creación.

Tipo representativo `FrozenDictionary<TKey,TValue>`.

<a name="entry-csharp-using-system-collections-frozen-cuándo-usarlo"></a>
### Cuándo usarlo

Construye una vez un catálogo que se consulta repetidamente.

<a name="entry-csharp-using-system-collections-frozen-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Collections.Frozen;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Collections.Immutable.dll`

<a name="entry-csharp-using-system-collections-frozen-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Collections.Frozen;

System.Console.WriteLine(typeof(FrozenDictionary<string,int>).Name);
```

<a name="entry-csharp-using-system-collections-frozen-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Collections.Frozen;
using System.Collections.Generic;

var items = new Dictionary<int, string> { [42] = "iron" }.ToFrozenDictionary();
Console.WriteLine(items[42]);
```

<a name="entry-csharp-using-system-collections-frozen-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Collections.Frozen](https://learn.microsoft.com/dotnet/api/system.collections.frozen?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.frozen?view=net-10.0`


<a name="entry-csharp-using-system-collections-immutable"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable)

<a name="entry-csharp-using-system-collections-immutable-using-systemcollectionsimmutable"></a>
## `using System.Collections.Immutable;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-immutable-propósito"></a>
### Propósito

Colecciones inmutables cuya edición produce una versión nueva.

Tipo representativo `ImmutableArray<T>`.

<a name="entry-csharp-using-system-collections-immutable-cuándo-usarlo"></a>
### Cuándo usarlo

Conserva la instantánea anterior del inventario mientras creas la siguiente.

<a name="entry-csharp-using-system-collections-immutable-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Collections.Immutable;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Collections.Immutable.dll`

<a name="entry-csharp-using-system-collections-immutable-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Collections.Immutable;

System.Console.WriteLine(typeof(ImmutableArray<int>).Name);
```

<a name="entry-csharp-using-system-collections-immutable-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Collections.Immutable;

var before = ImmutableArray.Create(12, 18);
var after = before.Add(25);
Console.WriteLine($"{before.Length} -> {after.Length}");
```

<a name="entry-csharp-using-system-collections-immutable-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Collections.Immutable](https://learn.microsoft.com/dotnet/api/system.collections.immutable?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable?view=net-10.0`


<a name="entry-csharp-using-system-collections-objectmodel"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel)

<a name="entry-csharp-using-system-collections-objectmodel-using-systemcollectionsobjectmodel"></a>
## `using System.Collections.ObjectModel;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-objectmodel-propósito"></a>
### Propósito

Envoltorios de colección con avisos de cambios.

Tipo representativo `ObservableCollection<T>`.

<a name="entry-csharp-using-system-collections-objectmodel-cuándo-usarlo"></a>
### Cuándo usarlo

Actualiza una lista de interfaz al agregarse un elemento.

<a name="entry-csharp-using-system-collections-objectmodel-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Collections.ObjectModel;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.ObjectModel.dll`, `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-collections-objectmodel-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Collections.ObjectModel;

System.Console.WriteLine(typeof(ObservableCollection<int>).Name);
```

<a name="entry-csharp-using-system-collections-objectmodel-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Collections.ObjectModel;

var lines = new ObservableCollection<string>();
lines.CollectionChanged += (_, change) => Console.WriteLine(change.Action);
lines.Add("Ready");
```

<a name="entry-csharp-using-system-collections-objectmodel-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Collections.ObjectModel](https://learn.microsoft.com/dotnet/api/system.collections.objectmodel?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.objectmodel?view=net-10.0`


<a name="entry-csharp-using-system-collections-specialized"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized)

<a name="entry-csharp-using-system-collections-specialized-using-systemcollectionsspecialized"></a>
## `using System.Collections.Specialized;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-specialized-propósito"></a>
### Propósito

Listas especializadas y colecciones de clave y valor.

Tipo representativo `NameValueCollection`.

<a name="entry-csharp-using-system-collections-specialized-cuándo-usarlo"></a>
### Cuándo usarlo

Lee varios valores de una clave heredada con NameValueCollection.

<a name="entry-csharp-using-system-collections-specialized-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Collections.Specialized;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Collections.NonGeneric.dll`, `System.Collections.Specialized.dll`, `System.ObjectModel.dll`
- El ensamblado reenvía tipos a otra DLL `System.Collections.NonGeneric.dll`, `System.Collections.Specialized.dll`, `System.ObjectModel.dll`

<a name="entry-csharp-using-system-collections-specialized-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Collections.Specialized;

System.Console.WriteLine(typeof(NameValueCollection).Name);
```

<a name="entry-csharp-using-system-collections-specialized-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Collections.Specialized;

var options = new NameValueCollection();
options.Add("filter", "ore");
options.Add("filter", "wood");
Console.WriteLine(string.Join(", ", options.GetValues("filter")!));
```

<a name="entry-csharp-using-system-collections-specialized-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Collections.Specialized](https://learn.microsoft.com/dotnet/api/system.collections.specialized?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.specialized?view=net-10.0`


<a name="entry-csharp-using-system-collections"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections)

<a name="entry-csharp-using-system-collections-using-systemcollections"></a>
## `using System.Collections;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-propósito"></a>
### Propósito

Interfaces y contenedores de colecciones no genéricas.

Tipo representativo `ArrayList`.

<a name="entry-csharp-using-system-collections-cuándo-usarlo"></a>
### Cuándo usarlo

Adapta una API heredada que acepta IList y devuelve elementos como object.

<a name="entry-csharp-using-system-collections-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Collections;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Collections.NonGeneric.dll`, `System.Collections.dll`, `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Collections.NonGeneric.dll`, `System.Collections.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-collections-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Collections;

System.Console.WriteLine(typeof(ArrayList).Name);
```

<a name="entry-csharp-using-system-collections-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Collections;

IList oldList = new ArrayList { "iron", "copper" };
Console.WriteLine(oldList.Count);
```

<a name="entry-csharp-using-system-collections-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Collections](https://learn.microsoft.com/dotnet/api/system.collections?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections?view=net-10.0`


<a name="entry-csharp-using-system-componentmodel-dataannotations-schema"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema)

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-using-systemcomponentmodeldataannotationsschema"></a>
## `using System.ComponentModel.DataAnnotations.Schema;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-propósito"></a>
### Propósito

Metadatos que asignan los miembros de un modelo a esquemas y columnas de bases de datos.

Tipo representativo `ColumnAttribute`.

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-cuándo-usarlo"></a>
### Cuándo usarlo

Declara un nombre de columna existente cuando el asignador relacional admite el atributo.

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.ComponentModel.DataAnnotations.Schema;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.ComponentModel.Annotations.dll`
- El ensamblado reenvía tipos a otra DLL `System.ComponentModel.Annotations.dll`

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.ComponentModel.DataAnnotations.Schema;

System.Console.WriteLine(typeof(ColumnAttribute).Name);
```

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.ComponentModel.DataAnnotations.Schema;

var mapping = new ColumnAttribute("quantity");
Console.WriteLine(mapping.Name);
```

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.ComponentModel.DataAnnotations.Schema](https://learn.microsoft.com/dotnet/api/system.componentmodel.dataannotations.schema?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.schema?view=net-10.0`


<a name="entry-csharp-using-system-componentmodel-dataannotations"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations)

<a name="entry-csharp-using-system-componentmodel-dataannotations-using-systemcomponentmodeldataannotations"></a>
## `using System.ComponentModel.DataAnnotations;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-componentmodel-dataannotations-propósito"></a>
### Propósito

Reglas de validación declarativas y metadatos de presentación.

Tipo representativo `RangeAttribute`.

<a name="entry-csharp-using-system-componentmodel-dataannotations-cuándo-usarlo"></a>
### Cuándo usarlo

Comprueba los límites de un intervalo antes de aplicar los ajustes.

<a name="entry-csharp-using-system-componentmodel-dataannotations-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.ComponentModel.DataAnnotations;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.ComponentModel.Annotations.dll`
- El ensamblado reenvía tipos a otra DLL `System.ComponentModel.Annotations.dll`

<a name="entry-csharp-using-system-componentmodel-dataannotations-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.ComponentModel.DataAnnotations;

System.Console.WriteLine(typeof(RangeAttribute).Name);
```

<a name="entry-csharp-using-system-componentmodel-dataannotations-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.ComponentModel.DataAnnotations;

var allowed = new RangeAttribute(1, 60);
Console.WriteLine(allowed.IsValid(30));
```

<a name="entry-csharp-using-system-componentmodel-dataannotations-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.ComponentModel.DataAnnotations](https://learn.microsoft.com/dotnet/api/system.componentmodel.dataannotations?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations?view=net-10.0`


<a name="entry-csharp-using-system-componentmodel-design-serialization"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization)

<a name="entry-csharp-using-system-componentmodel-design-serialization-using-systemcomponentmodeldesignserialization"></a>
## `using System.ComponentModel.Design.Serialization;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-componentmodel-design-serialization-propósito"></a>
### Propósito

Descripciones para reconstruir valores de componentes en tiempo de diseño.

Tipo representativo `InstanceDescriptor`.

<a name="entry-csharp-using-system-componentmodel-design-serialization-cuándo-usarlo"></a>
### Cuándo usarlo

Define cómo recrear un TimeSpan para un serializador de diseño o un exportador de propiedades.

<a name="entry-csharp-using-system-componentmodel-design-serialization-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.ComponentModel.Design.Serialization;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`
- El ensamblado reenvía tipos a otra DLL `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`

<a name="entry-csharp-using-system-componentmodel-design-serialization-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.ComponentModel.Design.Serialization;

System.Console.WriteLine(typeof(InstanceDescriptor).Name);
```

<a name="entry-csharp-using-system-componentmodel-design-serialization-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.ComponentModel.Design.Serialization;

var ctor = typeof(TimeSpan).GetConstructor(new[] { typeof(long) })!;
var recipe = new InstanceDescriptor(ctor, new object[] { TimeSpan.TicksPerSecond });
Console.WriteLine(recipe.Invoke());
```

<a name="entry-csharp-using-system-componentmodel-design-serialization-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.ComponentModel.Design.Serialization](https://learn.microsoft.com/dotnet/api/system.componentmodel.design.serialization?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.design.serialization?view=net-10.0`


<a name="entry-csharp-using-system-componentmodel-design"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design)

<a name="entry-csharp-using-system-componentmodel-design-using-systemcomponentmodeldesign"></a>
## `using System.ComponentModel.Design;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-componentmodel-design-propósito"></a>
### Propósito

Servicios y puntos de extensión de los diseñadores de componentes.

Tipo representativo `ServiceContainer`.

<a name="entry-csharp-using-system-componentmodel-design-cuándo-usarlo"></a>
### Cuándo usarlo

Proporciona un servicio de diseño mediante un contenedor que se libera con el editor.

<a name="entry-csharp-using-system-componentmodel-design-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.ComponentModel.Design;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.ComponentModel.TypeConverter.dll`
- El ensamblado reenvía tipos a otra DLL `System.ComponentModel.TypeConverter.dll`

<a name="entry-csharp-using-system-componentmodel-design-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.ComponentModel.Design;

System.Console.WriteLine(typeof(ServiceContainer).Name);
```

<a name="entry-csharp-using-system-componentmodel-design-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.ComponentModel.Design;

using var services = new ServiceContainer();
services.AddService(typeof(System.Globalization.CultureInfo),
    System.Globalization.CultureInfo.InvariantCulture);
Console.WriteLine(services.GetService(typeof(System.Globalization.CultureInfo)) is not null);
```

<a name="entry-csharp-using-system-componentmodel-design-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.ComponentModel.Design](https://learn.microsoft.com/dotnet/api/system.componentmodel.design?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.design?view=net-10.0`


<a name="entry-csharp-using-system-componentmodel"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel)

<a name="entry-csharp-using-system-componentmodel-using-systemcomponentmodel"></a>
## `using System.ComponentModel;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-componentmodel-propósito"></a>
### Propósito

Componentes, descriptores de propiedades y convertidores.

Tipo representativo `TypeDescriptor`.

<a name="entry-csharp-using-system-componentmodel-cuándo-usarlo"></a>
### Cuándo usarlo

Convierte un ajuste mediante el convertidor registrado con una referencia cultural explícita.

<a name="entry-csharp-using-system-componentmodel-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.ComponentModel;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.ComponentModel.EventBasedAsync.dll`, `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.ObjectModel.dll`, `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `Microsoft.Win32.Primitives.dll`, `System.ComponentModel.EventBasedAsync.dll`, `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-componentmodel-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.ComponentModel;

System.Console.WriteLine(typeof(TypeDescriptor).Name);
```

<a name="entry-csharp-using-system-componentmodel-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.ComponentModel;

var converter = TypeDescriptor.GetConverter(typeof(int));
Console.WriteLine(converter.ConvertFromInvariantString("42"));
```

<a name="entry-csharp-using-system-componentmodel-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.ComponentModel](https://learn.microsoft.com/dotnet/api/system.componentmodel?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel?view=net-10.0`


<a name="entry-csharp-using-system-configuration-assemblies"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies)

<a name="entry-csharp-using-system-configuration-assemblies-using-systemconfigurationassemblies"></a>
## `using System.Configuration.Assemblies;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-configuration-assemblies-propósito"></a>
### Propósito

Identificadores antiguos de hash y compatibilidad de ensamblados.

Tipo representativo `AssemblyHashAlgorithm`.

<a name="entry-csharp-using-system-configuration-assemblies-cuándo-usarlo"></a>
### Cuándo usarlo

Consulta los nombres de los metadatos al revisar un paquete antiguo.

<a name="entry-csharp-using-system-configuration-assemblies-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Configuration.Assemblies;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-configuration-assemblies-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Configuration.Assemblies;

System.Console.WriteLine(typeof(AssemblyHashAlgorithm).Name);
```

<a name="entry-csharp-using-system-configuration-assemblies-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Configuration.Assemblies;

Console.WriteLine(string.Join(", ", Enum.GetNames<AssemblyHashAlgorithm>()));
```

<a name="entry-csharp-using-system-configuration-assemblies-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Configuration.Assemblies](https://learn.microsoft.com/dotnet/api/system.configuration.assemblies?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.assemblies?view=net-10.0`


<a name="entry-csharp-using-system-configuration-internal"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal)

<a name="entry-csharp-using-system-configuration-internal-using-systemconfigurationinternal"></a>
## `using System.Configuration.Internal;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-configuration-internal-propósito"></a>
### Propósito

Contratos para integrar hosts con System.Configuration.

Tipo representativo `IConfigErrorInfo`.

<a name="entry-csharp-using-system-configuration-internal-cuándo-usarlo"></a>
### Cuándo usarlo

Identifica por tipo la interfaz de información de errores de un host de configuración heredado.

<a name="entry-csharp-using-system-configuration-internal-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.Configuration.Internal;`
- Ensamblados `System.Configuration.ConfigurationManager.dll`
- El ensamblado reenvía tipos a otra DLL `System.Configuration.ConfigurationManager.dll`

<a name="entry-csharp-using-system-configuration-internal-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.Configuration.Internal;

System.Console.WriteLine(typeof(IConfigErrorInfo).Name);
```

<a name="entry-csharp-using-system-configuration-internal-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Configuration.Internal;

Console.WriteLine(typeof(IConfigErrorInfo).IsInterface);
```

<a name="entry-csharp-using-system-configuration-internal-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Configuration.Internal](https://learn.microsoft.com/dotnet/api/system.configuration.internal?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.internal?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-configuration-provider"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider)

<a name="entry-csharp-using-system-configuration-provider-using-systemconfigurationprovider"></a>
## `using System.Configuration.Provider;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-configuration-provider-propósito"></a>
### Propósito

Tipos heredados para ampliar registros de proveedores de configuración.

Tipo representativo `ProviderCollection`.

<a name="entry-csharp-using-system-configuration-provider-cuándo-usarlo"></a>
### Cuándo usarlo

Crea un registro de proveedores con nombre al mantener una aplicación .NET existente.

<a name="entry-csharp-using-system-configuration-provider-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.Configuration.Provider;`
- Ensamblados `System.Configuration.ConfigurationManager.dll`
- El ensamblado reenvía tipos a otra DLL `System.Configuration.ConfigurationManager.dll`

<a name="entry-csharp-using-system-configuration-provider-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.Configuration.Provider;

System.Console.WriteLine(typeof(ProviderCollection).Name);
```

<a name="entry-csharp-using-system-configuration-provider-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Configuration.Provider;

var entries = new ProviderCollection();
Console.WriteLine(entries.Count);
```

<a name="entry-csharp-using-system-configuration-provider-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Configuration.Provider](https://learn.microsoft.com/dotnet/api/system.configuration.provider?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.provider?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-configuration"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration)

<a name="entry-csharp-using-system-configuration-using-systemconfiguration"></a>
## `using System.Configuration;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-configuration-propósito"></a>
### Propósito

Tipos de compatibilidad para secciones de configuración XML.

Tipo representativo `AppSettingsSection`.

<a name="entry-csharp-using-system-configuration-cuándo-usarlo"></a>
### Cuándo usarlo

Mantén el código que trabaja con secciones app.config. Agrega System.Configuration.ConfigurationManager según el destino.

<a name="entry-csharp-using-system-configuration-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.Configuration;`
- Ensamblados `System.Configuration.ConfigurationManager.dll`
- El ensamblado reenvía tipos a otra DLL `System.Configuration.ConfigurationManager.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-configuration-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.Configuration;

System.Console.WriteLine(typeof(AppSettingsSection).Name);
```

<a name="entry-csharp-using-system-configuration-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Configuration;

var section = new AppSettingsSection();
section.Settings.Add("interval", "15");
Console.WriteLine(section.Settings["interval"].Value);
```

<a name="entry-csharp-using-system-configuration-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Configuration](https://learn.microsoft.com/dotnet/api/system.configuration?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-data-common"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common)

<a name="entry-csharp-using-system-data-common-using-systemdatacommon"></a>
## `using System.Data.Common;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-common-propósito"></a>
### Propósito

Clases base y utilidades de ADO.NET independientes del proveedor.

Tipo representativo `DbConnectionStringBuilder`.

<a name="entry-csharp-using-system-data-common-cuándo-usarlo"></a>
### Cuándo usarlo

Construye opciones de conexión con nombre mediante un generador. El ejemplo solo manipula ajustes.

<a name="entry-csharp-using-system-data-common-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Data.Common;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Data.Common.dll`
- El ensamblado reenvía tipos a otra DLL `System.Data.Common.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-data-common-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Data.Common;

System.Console.WriteLine(typeof(DbConnectionStringBuilder).Name);
```

<a name="entry-csharp-using-system-data-common-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Data.Common;

var options = new DbConnectionStringBuilder { ["Application Name"] = "Loot report" };
Console.WriteLine(options.ConnectionString);
```

<a name="entry-csharp-using-system-data-common-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Data.Common](https://learn.microsoft.com/dotnet/api/system.data.common?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.common?view=net-10.0`


<a name="entry-csharp-using-system-data-odbc"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc)

<a name="entry-csharp-using-system-data-odbc-using-systemdataodbc"></a>
## `using System.Data.Odbc;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-odbc-propósito"></a>
### Propósito

Proveedor ADO.NET para orígenes de datos configurados mediante ODBC.

Tipo representativo `OdbcParameter`.

<a name="entry-csharp-using-system-data-odbc-cuándo-usarlo"></a>
### Cuándo usarlo

Crea un parámetro con tipo en una aplicación con el paquete ODBC y un controlador compatible.

<a name="entry-csharp-using-system-data-odbc-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.Data.Odbc;`
- Ensamblados `System.Data.Odbc.dll`
- El ensamblado reenvía tipos a otra DLL `System.Data.Odbc.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-data-odbc-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.Data.Odbc;

System.Console.WriteLine(typeof(OdbcParameter).Name);
```

<a name="entry-csharp-using-system-data-odbc-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Data.Odbc;

var quantity = new OdbcParameter("quantity", OdbcType.Int) { Value = 42 };
Console.WriteLine(quantity.OdbcType);
```

<a name="entry-csharp-using-system-data-odbc-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Data.Odbc](https://learn.microsoft.com/dotnet/api/system.data.odbc?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.odbc?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-data-oledb"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-data-oledb) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb)

<a name="entry-csharp-using-system-data-oledb-using-systemdataoledb"></a>
## `using System.Data.OleDb;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-oledb-propósito"></a>
### Propósito

Tipos ADO.NET para proveedores OLE DB existentes en Windows.

Tipo representativo `OleDbType`.

<a name="entry-csharp-using-system-data-oledb-cuándo-usarlo"></a>
### Cuándo usarlo

Selecciona el tipo de columna OLE DB en una herramienta que lee una base Access local. Agrega el proveedor.

<a name="entry-csharp-using-system-data-oledb-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.Data.OleDb;`
- Ensamblados `System.Data.OleDb.dll`
- El ensamblado reenvía tipos a otra DLL `System.Data.OleDb.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-data-oledb-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.Data.OleDb;

System.Console.WriteLine(typeof(OleDbType).Name);
```

<a name="entry-csharp-using-system-data-oledb-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Data.OleDb;

OleDbType quantity = OleDbType.Integer;
Console.WriteLine(quantity);
```

<a name="entry-csharp-using-system-data-oledb-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Data.OleDb](https://learn.microsoft.com/dotnet/api/system.data.oledb?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.oledb?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-data-sql"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sql) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sql) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql)

<a name="entry-csharp-using-system-data-sql-using-systemdatasql"></a>
## `using System.Data.Sql;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-sql-propósito"></a>
### Propósito

Metadatos heredados para solicitudes de notificación de comandos SQL.

Tipo representativo `SqlNotificationRequest`.

<a name="entry-csharp-using-system-data-sql-cuándo-usarlo"></a>
### Cuándo usarlo

Revisa una solicitud de una integración existente de SQL Server antes de asociarla a un comando.

<a name="entry-csharp-using-system-data-sql-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.Data.Sql;`
- Ensamblados `System.Data.SqlClient.dll`
- El ensamblado reenvía tipos a otra DLL `System.Data.SqlClient.dll`

<a name="entry-csharp-using-system-data-sql-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.Data.Sql;

System.Console.WriteLine(typeof(SqlNotificationRequest).Name);
```

<a name="entry-csharp-using-system-data-sql-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Data.Sql;

var request = new SqlNotificationRequest { Timeout = 30 };
Console.WriteLine(request.Timeout);
```

<a name="entry-csharp-using-system-data-sql-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Data.Sql](https://learn.microsoft.com/dotnet/api/system.data.sql?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sql?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-data-sqlclient"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sqlclient) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sqlclient) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient)

<a name="entry-csharp-using-system-data-sqlclient-using-systemdatasqlclient"></a>
## `using System.Data.SqlClient;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-sqlclient-propósito"></a>
### Propósito

Proveedor ADO.NET heredado para SQL Server.

Tipo representativo `SqlConnectionStringBuilder`.

<a name="entry-csharp-using-system-data-sqlclient-cuándo-usarlo"></a>
### Cuándo usarlo

En un proyecto existente con System.Data.SqlClient, usa el generador para validar los nombres de las opciones del proveedor.

<a name="entry-csharp-using-system-data-sqlclient-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.Data.SqlClient;`
- Ensamblados `System.Data.SqlClient.dll`
- El ensamblado reenvía tipos a otra DLL `System.Data.SqlClient.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-data-sqlclient-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.Data.SqlClient;

System.Console.WriteLine(typeof(SqlConnectionStringBuilder).Name);
```

<a name="entry-csharp-using-system-data-sqlclient-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Data.SqlClient;

var profile = new SqlConnectionStringBuilder { InitialCatalog = "Inventory", ConnectTimeout = 5 };
Console.WriteLine(profile.ConnectTimeout);
```

<a name="entry-csharp-using-system-data-sqlclient-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Data.SqlClient](https://learn.microsoft.com/dotnet/api/system.data.sqlclient?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sqlclient?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-data-sqltypes"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sqltypes) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sqltypes) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes)

<a name="entry-csharp-using-system-data-sqltypes-using-systemdatasqltypes"></a>
## `using System.Data.SqlTypes;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-sqltypes-propósito"></a>
### Propósito

Tipos escalares compatibles con SQL, como enteros y decimales que admiten nulos.

Tipo representativo `SqlInt32`.

<a name="entry-csharp-using-system-data-sqltypes-cuándo-usarlo"></a>
### Cuándo usarlo

Distingue SQL NULL del cero numérico al procesar resultados de una base de datos.

<a name="entry-csharp-using-system-data-sqltypes-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Data.SqlTypes;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Data.Common.dll`
- El ensamblado reenvía tipos a otra DLL `System.Data.Common.dll`, `System.Data.SqlClient.dll`

<a name="entry-csharp-using-system-data-sqltypes-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Data.SqlTypes;

System.Console.WriteLine(typeof(SqlInt32).Name);
```

<a name="entry-csharp-using-system-data-sqltypes-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Data.SqlTypes;

SqlInt32 quantity = SqlInt32.Null;
Console.WriteLine(quantity.IsNull ? "Missing" : quantity.Value.ToString());
```

<a name="entry-csharp-using-system-data-sqltypes-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Data.SqlTypes](https://learn.microsoft.com/dotnet/api/system.data.sqltypes?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sqltypes?view=net-10.0`


<a name="entry-csharp-using-system-data"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-data) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-data) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data)

<a name="entry-csharp-using-system-data-using-systemdata"></a>
## `using System.Data;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-propósito"></a>
### Propósito

Tablas relacionales, conjuntos de datos en memoria y enumeraciones relacionadas.

Tipo representativo `DataTable`.

<a name="entry-csharp-using-system-data-cuándo-usarlo"></a>
### Cuándo usarlo

Reúne resultados tabulares mientras se prepara un informe o una exportación.

<a name="entry-csharp-using-system-data-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Data;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Data.Common.dll`
- El ensamblado reenvía tipos a otra DLL `System.Data.Common.dll`, `System.Data.SqlClient.dll`

<a name="entry-csharp-using-system-data-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Data;

System.Console.WriteLine(typeof(DataTable).Name);
```

<a name="entry-csharp-using-system-data-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Data;

using var table = new DataTable("Loot");
table.Columns.Add("Quantity", typeof(int));
table.Rows.Add(42);
Console.WriteLine(table.Rows.Count);
```

<a name="entry-csharp-using-system-data-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Data](https://learn.microsoft.com/dotnet/api/system.data?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-codeanalysis"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-codeanalysis) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-codeanalysis) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis)

<a name="entry-csharp-using-system-diagnostics-codeanalysis-using-systemdiagnosticscodeanalysis"></a>
## `using System.Diagnostics.CodeAnalysis;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-codeanalysis-propósito"></a>
### Propósito

Atributos de análisis del compilador, incluida la nulabilidad.

Tipo representativo `NotNullWhenAttribute`.

<a name="entry-csharp-using-system-diagnostics-codeanalysis-cuándo-usarlo"></a>
### Cuándo usarlo

Aplica NotNullWhen a la salida de un método Try si el éxito garantiza un valor.

<a name="entry-csharp-using-system-diagnostics-codeanalysis-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Diagnostics.CodeAnalysis;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-diagnostics-codeanalysis-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Diagnostics.CodeAnalysis;

System.Console.WriteLine(typeof(NotNullWhenAttribute).Name);
```

<a name="entry-csharp-using-system-diagnostics-codeanalysis-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Diagnostics.CodeAnalysis;

if (TryLabel(" Iron ", out var label)) Console.WriteLine(label.Length);

static bool TryLabel(string input, [NotNullWhen(true)] out string? value)
{
    value = string.IsNullOrWhiteSpace(input) ? null : input.Trim();
    return value is not null;
}
```

<a name="entry-csharp-using-system-diagnostics-codeanalysis-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Diagnostics.CodeAnalysis](https://learn.microsoft.com/dotnet/api/system.diagnostics.codeanalysis?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-contracts"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-contracts) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-contracts) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts)

<a name="entry-csharp-using-system-diagnostics-contracts-using-systemdiagnosticscontracts"></a>
## `using System.Diagnostics.Contracts;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-contracts-propósito"></a>
### Propósito

Anotaciones heredadas de Code Contracts y categorías de error.

Tipo representativo `ContractFailureKind`.

<a name="entry-csharp-using-system-diagnostics-contracts-cuándo-usarlo"></a>
### Cuándo usarlo

Interpreta fallos de código existente que usa precondiciones, poscondiciones o invariantes.

<a name="entry-csharp-using-system-diagnostics-contracts-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Diagnostics.Contracts;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Diagnostics.Contracts.dll`, `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-diagnostics-contracts-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Diagnostics.Contracts;

System.Console.WriteLine(typeof(ContractFailureKind).Name);
```

<a name="entry-csharp-using-system-diagnostics-contracts-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Diagnostics.Contracts;

ContractFailureKind failure = ContractFailureKind.Precondition;
Console.WriteLine(failure);
```

<a name="entry-csharp-using-system-diagnostics-contracts-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Diagnostics.Contracts](https://learn.microsoft.com/dotnet/api/system.diagnostics.contracts?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.contracts?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-eventing-reader"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-eventing-reader) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-eventing-reader) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader)

<a name="entry-csharp-using-system-diagnostics-eventing-reader-using-systemdiagnosticseventingreader"></a>
## `using System.Diagnostics.Eventing.Reader;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-eventing-reader-propósito"></a>
### Propósito

Lectores, consultas y metadatos del registro de eventos de Windows.

Tipo representativo `PathType`.

<a name="entry-csharp-using-system-diagnostics-eventing-reader-cuándo-usarlo"></a>
### Cuándo usarlo

Elige un registro por nombre o por archivo. El acceso requiere Windows y la biblioteca EventLog.

<a name="entry-csharp-using-system-diagnostics-eventing-reader-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.Diagnostics.Eventing.Reader;`
- Ensamblados `System.Diagnostics.EventLog.dll`
- El ensamblado reenvía tipos a otra DLL `System.Diagnostics.EventLog.dll`

<a name="entry-csharp-using-system-diagnostics-eventing-reader-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.Diagnostics.Eventing.Reader;

System.Console.WriteLine(typeof(PathType).Name);
```

<a name="entry-csharp-using-system-diagnostics-eventing-reader-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Diagnostics.Eventing.Reader;

if (OperatingSystem.IsWindows())
{
    PathType location = PathType.FilePath;
    Console.WriteLine(location);
}
```

<a name="entry-csharp-using-system-diagnostics-eventing-reader-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Diagnostics.Eventing.Reader](https://learn.microsoft.com/dotnet/api/system.diagnostics.eventing.reader?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.eventing.reader?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-diagnostics-metrics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-metrics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-metrics) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics)

<a name="entry-csharp-using-system-diagnostics-metrics-using-systemdiagnosticsmetrics"></a>
## `using System.Diagnostics.Metrics;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-metrics-propósito"></a>
### Propósito

Contadores, histogramas e instrumentos de métricas.

Tipo representativo `Meter`.

<a name="entry-csharp-using-system-diagnostics-metrics-cuándo-usarlo"></a>
### Cuándo usarlo

Informa al recolector de las filas de inventario procesadas.

<a name="entry-csharp-using-system-diagnostics-metrics-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Diagnostics.Metrics;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Diagnostics.DiagnosticSource.dll`

<a name="entry-csharp-using-system-diagnostics-metrics-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Diagnostics.Metrics;

System.Console.WriteLine(typeof(Meter).Name);
```

<a name="entry-csharp-using-system-diagnostics-metrics-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Diagnostics.Metrics;

using var meter = new Meter("Example.Inventory", "1.0");
var counter = meter.CreateCounter<int>("inventory.checked");
counter.Add(1);
Console.WriteLine(counter.Name);
```

<a name="entry-csharp-using-system-diagnostics-metrics-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Diagnostics.Metrics](https://learn.microsoft.com/dotnet/api/system.diagnostics.metrics?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.metrics?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-performancedata"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-performancedata) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-performancedata) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-performancedata) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata)

<a name="entry-csharp-using-system-diagnostics-performancedata-using-systemdiagnosticsperformancedata"></a>
## `using System.Diagnostics.PerformanceData;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-performancedata-propósito"></a>
### Propósito

Definiciones y tipos para contadores de rendimiento de Windows.

Tipo representativo `CounterSetInstanceType`.

<a name="entry-csharp-using-system-diagnostics-performancedata-cuándo-usarlo"></a>
### Cuándo usarlo

Elige el modelo de instancias de un proveedor de contadores. El ejemplo utiliza metadatos.

<a name="entry-csharp-using-system-diagnostics-performancedata-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.Diagnostics.PerformanceData;`
- Ensamblados `System.Diagnostics.PerformanceCounter.dll`
- El ensamblado reenvía tipos a otra DLL `System.Diagnostics.PerformanceCounter.dll`

<a name="entry-csharp-using-system-diagnostics-performancedata-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.Diagnostics.PerformanceData;

System.Console.WriteLine(typeof(CounterSetInstanceType).Name);
```

<a name="entry-csharp-using-system-diagnostics-performancedata-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Diagnostics.PerformanceData;

Console.WriteLine(string.Join(", ", Enum.GetNames<CounterSetInstanceType>()));
```

<a name="entry-csharp-using-system-diagnostics-performancedata-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Diagnostics.PerformanceData](https://learn.microsoft.com/dotnet/api/system.diagnostics.performancedata?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.performancedata?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-diagnostics-symbolstore"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-symbolstore) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-symbolstore) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-symbolstore) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore)

<a name="entry-csharp-using-system-diagnostics-symbolstore-using-systemdiagnosticssymbolstore"></a>
## `using System.Diagnostics.SymbolStore;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-symbolstore-propósito"></a>
### Propósito

Contratos y tipos de tokens para almacenes de símbolos de depuración.

Tipo representativo `SymbolToken`.

<a name="entry-csharp-using-system-diagnostics-symbolstore-cuándo-usarlo"></a>
### Cuándo usarlo

Pasa o examina un token de símbolo en una herramienta heredada de tratamiento de símbolos.

<a name="entry-csharp-using-system-diagnostics-symbolstore-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Diagnostics.SymbolStore;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Diagnostics.StackTrace.dll`, `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Diagnostics.StackTrace.dll`, `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-diagnostics-symbolstore-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Diagnostics.SymbolStore;

System.Console.WriteLine(typeof(SymbolToken).Name);
```

<a name="entry-csharp-using-system-diagnostics-symbolstore-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Diagnostics.SymbolStore;

var token = new SymbolToken(0x06000001);
Console.WriteLine($"0x{token.GetToken():X8}");
```

<a name="entry-csharp-using-system-diagnostics-symbolstore-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Diagnostics.SymbolStore](https://learn.microsoft.com/dotnet/api/system.diagnostics.symbolstore?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.symbolstore?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-tracing"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-tracing) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-tracing) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-tracing) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing)

<a name="entry-csharp-using-system-diagnostics-tracing-using-systemdiagnosticstracing"></a>
## `using System.Diagnostics.Tracing;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-tracing-propósito"></a>
### Propósito

Publicación de eventos estructurados, escuchas y tipos de carga útil.

Tipo representativo `EventSource`.

<a name="entry-csharp-using-system-diagnostics-tracing-cuándo-usarlo"></a>
### Cuándo usarlo

Emite un evento con nombre para diagnóstico local cuando hay una escucha activa.

<a name="entry-csharp-using-system-diagnostics-tracing-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Diagnostics.Tracing;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Diagnostics.Tracing.dll`, `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-diagnostics-tracing-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Diagnostics.Tracing;

System.Console.WriteLine(typeof(EventSource).Name);
```

<a name="entry-csharp-using-system-diagnostics-tracing-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Diagnostics.Tracing;

using var trace = new EventSource("Example-Inventory");
if (trace.IsEnabled()) trace.Write("Refresh", new { Count = 42 });
Console.WriteLine(trace.Name);
```

<a name="entry-csharp-using-system-diagnostics-tracing-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Diagnostics.Tracing](https://learn.microsoft.com/dotnet/api/system.diagnostics.tracing?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.tracing?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics)

<a name="entry-csharp-using-system-diagnostics-using-systemdiagnostics"></a>
## `using System.Diagnostics;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-propósito"></a>
### Propósito

Medidas de tiempo, trazas y diagnóstico de procesos.

Tipo representativo `Stopwatch`.

<a name="entry-csharp-using-system-diagnostics-cuándo-usarlo"></a>
### Cuándo usarlo

Mide la duración de una operación con Stopwatch.

<a name="entry-csharp-using-system-diagnostics-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Diagnostics;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Diagnostics.DiagnosticSource.dll`, `System.Diagnostics.FileVersionInfo.dll`, `System.Diagnostics.Process.dll`, `System.Diagnostics.TextWriterTraceListener.dll`, `System.Diagnostics.TraceSource.dll`, `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Diagnostics.EventLog.dll`, `System.Diagnostics.FileVersionInfo.dll`, `System.Diagnostics.PerformanceCounter.dll`, `System.Diagnostics.Process.dll`, `System.Diagnostics.StackTrace.dll`, `System.Diagnostics.TextWriterTraceListener.dll`, `System.Diagnostics.TraceSource.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-diagnostics-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Diagnostics;

System.Console.WriteLine(typeof(Stopwatch).Name);
```

<a name="entry-csharp-using-system-diagnostics-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Diagnostics;

var stopwatch = Stopwatch.StartNew();
int squared = 42 * 42;
stopwatch.Stop();
Console.WriteLine($"{squared}: {stopwatch.Elapsed.TotalMilliseconds:F3} ms");
```

<a name="entry-csharp-using-system-diagnostics-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Diagnostics](https://learn.microsoft.com/dotnet/api/system.diagnostics?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics?view=net-10.0`


