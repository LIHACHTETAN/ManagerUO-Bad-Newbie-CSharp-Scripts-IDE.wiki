# Spazi dei nomi C# 1

<a name="entry-csharp-using-cuo_api"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api)

<a name="entry-csharp-using-cuo_api-using-cuo_api"></a>
## `using CUO_API;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-cuo_api-scopo"></a>
### Scopo

Definisce i callback di basso livello dei plugin e i tipi di interoperabilità dell’adattatore client.

Tipo rappresentativo `OnCastSpell`.

<a name="entry-csharp-using-cuo_api-quando-usarlo"></a>
### Quando usarlo

Verifica la firma di `OnCastSpell` quando la callback di lancio di un incantesimo deve corrispondere alla versione del client.

<a name="entry-csharp-using-cuo_api-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using CUO_API;`
- Client grafico, Sessione in background, Editor offline
- Assembly `cuoapi.dll`

<a name="entry-csharp-using-cuo_api-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using CUO_API;

System.Console.WriteLine(typeof(OnCastSpell).Name);
```

<a name="entry-csharp-using-cuo_api-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using CUO_API;
using System;

var signature = typeof(OnCastSpell).GetMethod("Invoke");
Console.WriteLine(signature?.GetParameters().Length);
```

<a name="entry-csharp-using-cuo_api-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-cuo_apinetpipes"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes)

<a name="entry-csharp-using-cuo_apinetpipes-using-cuo_apinetpipes"></a>
## `using CUO_APINetPipes;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-cuo_apinetpipes-scopo"></a>
### Scopo

Contiene gli elementi del protocollo della pipe interna dell’adattatore client.

Tipo rappresentativo `PacketTypes`.

<a name="entry-csharp-using-cuo_apinetpipes-quando-usarlo"></a>
### Quando usarlo

Controlla `PacketTypes` quando mantieni le due estremità del canale interno dell’adattatore e devi allineare i tipi di messaggio.

<a name="entry-csharp-using-cuo_apinetpipes-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using CUO_APINetPipes;`
- Client grafico, Sessione in background, Editor offline
- Assembly `cuoapi.dll`

<a name="entry-csharp-using-cuo_apinetpipes-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using CUO_APINetPipes;

System.Console.WriteLine(typeof(PacketTypes).Name);
```

<a name="entry-csharp-using-cuo_apinetpipes-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using CUO_APINetPipes;
using System;

Console.WriteLine(typeof(PacketTypes).IsEnum);
```

<a name="entry-csharp-using-cuo_apinetpipes-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-assets"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets)

<a name="entry-csharp-using-classicuo-assets-using-classicuoassets"></a>
## `using ClassicUO.Assets;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-assets-scopo"></a>
### Scopo

Caricatori di grafica, animazioni, mappe, tavolozze e tessere.

Tipo rappresentativo `TileFlag`.

<a name="entry-csharp-using-classicuo-assets-quando-usarlo"></a>
### Quando usarlo

Esamina le proprietà di una tessera con TileFlag in uno strumento per le risorse.

<a name="entry-csharp-using-classicuo-assets-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Assets;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.Assets.dll`

<a name="entry-csharp-using-classicuo-assets-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using ClassicUO.Assets;

System.Console.WriteLine(typeof(TileFlag).Name);
```

<a name="entry-csharp-using-classicuo-assets-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.Assets;

var flags = TileFlag.Surface | TileFlag.Impassable;
Console.WriteLine((flags & TileFlag.Surface) != 0);
```

<a name="entry-csharp-using-classicuo-assets-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-configuration-json"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json)

<a name="entry-csharp-using-classicuo-configuration-json-using-classicuoconfigurationjson"></a>
## `using ClassicUO.Configuration.Json;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-classicuo-configuration-json-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.Client/Configuration/Profile.cs`
- `Project_Full/src/ClassicUO.Client/Configuration/Settings.cs`

<a name="entry-csharp-using-classicuo-configuration-json-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using ClassicUO.Configuration.Json;
```


<a name="entry-csharp-using-classicuo-configuration"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration)

<a name="entry-csharp-using-classicuo-configuration-using-classicuoconfiguration"></a>
## `using ClassicUO.Configuration;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-classicuo-configuration-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.Client/Client.cs`
- `Project_Full/src/ClassicUO.Client/Game/Data/NotorietyFlag.cs`
- `Project_Full/src/ClassicUO.Client/Game/Data/StaticFilters.cs`

<a name="entry-csharp-using-classicuo-configuration-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using ClassicUO.Configuration;
```


<a name="entry-csharp-using-classicuo-game-data"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data)

<a name="entry-csharp-using-classicuo-game-data-using-classicuogamedata"></a>
## `using ClassicUO.Game.Data;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-classicuo-game-data-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.Client/Client.cs`
- `Project_Full/src/ClassicUO.Client/Configuration/Profile.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameActions.cs`

<a name="entry-csharp-using-classicuo-game-data-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using ClassicUO.Game.Data;
```


<a name="entry-csharp-using-classicuo-game-gameobjects"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects)

<a name="entry-csharp-using-classicuo-game-gameobjects-using-classicuogamegameobjects"></a>
## `using ClassicUO.Game.GameObjects;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-classicuo-game-gameobjects-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.Client/Configuration/Profile.cs`
- `Project_Full/src/ClassicUO.Client/Game/Data/PaperdollAppearance.cs`
- `Project_Full/src/ClassicUO.Client/Game/Data/PaperdollOrder.cs`

<a name="entry-csharp-using-classicuo-game-gameobjects-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using ClassicUO.Game.GameObjects;
```


<a name="entry-csharp-using-classicuo-game-managers"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers)

<a name="entry-csharp-using-classicuo-game-managers-using-classicuogamemanagers"></a>
## `using ClassicUO.Game.Managers;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-game-managers-scopo"></a>
### Scopo

Gestori del client per la cronologia di selezione dei personaggi.

Tipo rappresentativo `LastCharacterInfo`.

<a name="entry-csharp-using-classicuo-game-managers-quando-usarlo"></a>
### Quando usarlo

Crea una voce di prova per l’ultimo personaggio selezionato.

<a name="entry-csharp-using-classicuo-game-managers-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Game.Managers;`
- Client grafico, Sessione in background, Editor offline
- Assembly `cuo.dll`

<a name="entry-csharp-using-classicuo-game-managers-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using ClassicUO.Game.Managers;

System.Console.WriteLine(typeof(LastCharacterInfo).Name);
```

<a name="entry-csharp-using-classicuo-game-managers-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.Game.Managers;

var entry = new LastCharacterInfo { LastCharacterName = "Test Mage" };
Console.WriteLine(entry.LastCharacterName);
```

<a name="entry-csharp-using-classicuo-game-managers-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-game-map"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map)

<a name="entry-csharp-using-classicuo-game-map-using-classicuogamemap"></a>
## `using ClassicUO.Game.Map;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-classicuo-game-map-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.Client/Game/GameObjects/GameObject.cs`
- `Project_Full/src/ClassicUO.Client/Game/Scenes/GameSceneDrawingSorting.cs`
- `Project_Full/src/ClassicUO.Client/Game/Scenes/RenderLists.cs`

<a name="entry-csharp-using-classicuo-game-map-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using ClassicUO.Game.Map;
```


<a name="entry-csharp-using-classicuo-game-scenes"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes)

<a name="entry-csharp-using-classicuo-game-scenes-using-classicuogamescenes"></a>
## `using ClassicUO.Game.Scenes;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-classicuo-game-scenes-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.Bootstrap/src/CuoInternal.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameActions.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameCursor.cs`

<a name="entry-csharp-using-classicuo-game-scenes-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using ClassicUO.Game.Scenes;
```


<a name="entry-csharp-using-classicuo-game-sessions"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions)

<a name="entry-csharp-using-classicuo-game-sessions-using-classicuogamesessions"></a>
## `using ClassicUO.Game.Sessions;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-classicuo-game-sessions-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieAutoloadControlState.cs`
- `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs`
- `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`

<a name="entry-csharp-using-classicuo-game-sessions-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using ClassicUO.Game.Sessions;
```


<a name="entry-csharp-using-classicuo-game-ui-controls"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls)

<a name="entry-csharp-using-classicuo-game-ui-controls-using-classicuogameuicontrols"></a>
## `using ClassicUO.Game.UI.Controls;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-classicuo-game-ui-controls-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.Client/Game/GameObjects/RenderedText.cs`
- `Project_Full/src/ClassicUO.Client/Game/Managers/AnchorManager.cs`
- `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs`

<a name="entry-csharp-using-classicuo-game-ui-controls-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using ClassicUO.Game.UI.Controls;
```


<a name="entry-csharp-using-classicuo-game-ui-gumps-charcreation"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation)

<a name="entry-csharp-using-classicuo-game-ui-gumps-charcreation-using-classicuogameuigumpscharcreation"></a>
## `using ClassicUO.Game.UI.Gumps.CharCreation;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-classicuo-game-ui-gumps-charcreation-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.Client/Game/Scenes/LoginScene.cs`
- `Project_Full/src/ClassicUO.Client/Game/Sessions/HeadlessSession.cs`

<a name="entry-csharp-using-classicuo-game-ui-gumps-charcreation-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using ClassicUO.Game.UI.Gumps.CharCreation;
```


<a name="entry-csharp-using-classicuo-game-ui-gumps-login"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login)

<a name="entry-csharp-using-classicuo-game-ui-gumps-login-using-classicuogameuigumpslogin"></a>
## `using ClassicUO.Game.UI.Gumps.Login;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-classicuo-game-ui-gumps-login-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.Client/Game/Scenes/LoginScene.cs`
- `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/CharCreation/CharCreationGump.cs`

<a name="entry-csharp-using-classicuo-game-ui-gumps-login-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using ClassicUO.Game.UI.Gumps.Login;
```


<a name="entry-csharp-using-classicuo-game-ui-gumps"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps)

<a name="entry-csharp-using-classicuo-game-ui-gumps-using-classicuogameuigumps"></a>
## `using ClassicUO.Game.UI.Gumps;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-classicuo-game-ui-gumps-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.Client/Client.cs`
- `Project_Full/src/ClassicUO.Client/Configuration/Profile.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameActions.cs`

<a name="entry-csharp-using-classicuo-game-ui-gumps-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using ClassicUO.Game.UI.Gumps;
```


<a name="entry-csharp-using-classicuo-game-ui"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui)

<a name="entry-csharp-using-classicuo-game-ui-using-classicuogameui"></a>
## `using ClassicUO.Game.UI;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-classicuo-game-ui-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.Client/Game/GameCursor.cs`
- `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/BadNewbieInfoGump.cs`

<a name="entry-csharp-using-classicuo-game-ui-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using ClassicUO.Game.UI;
```


<a name="entry-csharp-using-classicuo-game"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game)

<a name="entry-csharp-using-classicuo-game-using-classicuogame"></a>
## `using ClassicUO.Game;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-game-scopo"></a>
### Scopo

Integrazione del client con il mondo di gioco e le mappe dinamiche.

Tipo rappresentativo `UltimaLive`.

<a name="entry-csharp-using-classicuo-game-quando-usarlo"></a>
### Quando usarlo

Leggi UltimaLiveActive in un rapporto sullo stato del client.

<a name="entry-csharp-using-classicuo-game-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Game;`
- Client grafico, Sessione in background, Editor offline
- Assembly `cuo.dll`

<a name="entry-csharp-using-classicuo-game-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using ClassicUO.Game;

System.Console.WriteLine(typeof(UltimaLive).Name);
```

<a name="entry-csharp-using-classicuo-game-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.Game;

Console.WriteLine(UltimaLive.UltimaLiveActive);
```

<a name="entry-csharp-using-classicuo-game-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-io-audio"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio)

<a name="entry-csharp-using-classicuo-io-audio-using-classicuoioaudio"></a>
## `using ClassicUO.IO.Audio;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-io-audio-scopo"></a>
### Scopo

Tipi di fonti sonore e musicali del client.

Tipo rappresentativo `UOSound`.

<a name="entry-csharp-using-classicuo-io-audio-quando-usarlo"></a>
### Quando usarlo

Riconosci UOSound in un indice locale delle risorse.

<a name="entry-csharp-using-classicuo-io-audio-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.IO.Audio;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.IO.dll`

<a name="entry-csharp-using-classicuo-io-audio-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using ClassicUO.IO.Audio;

System.Console.WriteLine(typeof(UOSound).Name);
```

<a name="entry-csharp-using-classicuo-io-audio-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.IO.Audio;

Type assetType = typeof(UOSound);
Console.WriteLine(assetType.IsSubclassOf(typeof(Sound)));
```

<a name="entry-csharp-using-classicuo-io-audio-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-io"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io)

<a name="entry-csharp-using-classicuo-io-using-classicuoio"></a>
## `using ClassicUO.IO;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-io-scopo"></a>
### Scopo

Lettori e scrittori di byte e strutture di archivi di gioco.

Tipo rappresentativo `StackDataReader`.

<a name="entry-csharp-using-classicuo-io-quando-usarlo"></a>
### Quando usarlo

Decodifica i campi di un formato binario noto nell’ordine dei byte previsto.

<a name="entry-csharp-using-classicuo-io-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.IO;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.IO.dll`

<a name="entry-csharp-using-classicuo-io-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using ClassicUO.IO;

System.Console.WriteLine(typeof(StackDataReader).Name);
```

<a name="entry-csharp-using-classicuo-io-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.IO;

ReadOnlySpan<byte> data = new byte[] { 0x2A, 0x00 };
var reader = new StackDataReader(data);
Console.WriteLine(reader.ReadUInt16LE());
```

<a name="entry-csharp-using-classicuo-io-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-input"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input)

<a name="entry-csharp-using-classicuo-input-using-classicuoinput"></a>
## `using ClassicUO.Input;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-classicuo-input-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.Client/Game/GameActions.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameCursor.cs`
- `Project_Full/src/ClassicUO.Client/Game/Managers/AuraManager.cs`

<a name="entry-csharp-using-classicuo-input-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using ClassicUO.Input;
```


<a name="entry-csharp-using-classicuo-lifetime"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime)

<a name="entry-csharp-using-classicuo-lifetime-using-classicuolifetime"></a>
## `using ClassicUO.Lifetime;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-lifetime-scopo"></a>
### Scopo

Proprietà e ciclo di vita dell’ambiente editor condiviso.

Tipo rappresentativo `SharedRuntimeLifetime`.

<a name="entry-csharp-using-classicuo-lifetime-quando-usarlo"></a>
### Quando usarlo

Confronta gli identificatori del catalogo dei proprietari dell’editor.

<a name="entry-csharp-using-classicuo-lifetime-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Lifetime;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.CSharp.dll`

<a name="entry-csharp-using-classicuo-lifetime-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using ClassicUO.Lifetime;

System.Console.WriteLine(typeof(SharedRuntimeLifetime).Name);
```

<a name="entry-csharp-using-classicuo-lifetime-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.Lifetime;

Console.WriteLine(SharedRuntimeLifetime.SameCatalogOwner("test", "test"));
```

<a name="entry-csharp-using-classicuo-lifetime-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-manager-core"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core)

<a name="entry-csharp-using-classicuo-manager-core-using-classicuomanagercore"></a>
## `using ClassicUO.Manager.Core;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-manager-core-scopo"></a>
### Scopo

Modelli e servizi per profili, sessioni e diagnostica di Manager.

Tipo rappresentativo `ManagerBuildInfo`.

<a name="entry-csharp-using-classicuo-manager-core-quando-usarlo"></a>
### Quando usarlo

Leggi la versione pubblicata di Manager in un rapporto di integrazione.

<a name="entry-csharp-using-classicuo-manager-core-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Manager.Core;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.Manager.Core.dll`

<a name="entry-csharp-using-classicuo-manager-core-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using ClassicUO.Manager.Core;

System.Console.WriteLine(typeof(ManagerBuildInfo).Name);
```

<a name="entry-csharp-using-classicuo-manager-core-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.Manager.Core;

Console.WriteLine(ManagerBuildInfo.DisplayVersion);
```

<a name="entry-csharp-using-classicuo-manager-core-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-network-encryption"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption)

<a name="entry-csharp-using-classicuo-network-encryption-using-classicuonetworkencryption"></a>
## `using ClassicUO.Network.Encryption;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-classicuo-network-encryption-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.Client/Game/Managers/WorldMapEntityManager.cs`
- `Project_Full/src/ClassicUO.Client/Game/Sessions/HeadlessSession.cs`
- `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`

<a name="entry-csharp-using-classicuo-network-encryption-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using ClassicUO.Network.Encryption;
```


<a name="entry-csharp-using-classicuo-network-socket"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket)

<a name="entry-csharp-using-classicuo-network-socket-using-classicuonetworksocket"></a>
## `using ClassicUO.Network.Socket;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-network-socket-scopo"></a>
### Scopo

Tipi di trasporto per il livello socket del client.

Tipo rappresentativo `SocketWrapperType`.

<a name="entry-csharp-using-classicuo-network-socket-quando-usarlo"></a>
### Quando usarlo

Leggi i nomi dei trasporti in un rapporto di diagnostica.

<a name="entry-csharp-using-classicuo-network-socket-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Network.Socket;`
- Client grafico, Sessione in background, Editor offline
- Assembly `cuo.dll`

<a name="entry-csharp-using-classicuo-network-socket-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using ClassicUO.Network.Socket;

System.Console.WriteLine(typeof(SocketWrapperType).Name);
```

<a name="entry-csharp-using-classicuo-network-socket-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.Network.Socket;

Console.WriteLine(string.Join(", ", Enum.GetNames<SocketWrapperType>()));
```

<a name="entry-csharp-using-classicuo-network-socket-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-network"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network)

<a name="entry-csharp-using-classicuo-network-using-classicuonetwork"></a>
## `using ClassicUO.Network;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-classicuo-network-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.Client/Game/Data/PopupMenuData.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameActions.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameObjects/Entity.cs`

<a name="entry-csharp-using-classicuo-network-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using ClassicUO.Network;
```


<a name="entry-csharp-using-classicuo-renderer-animations"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations)

<a name="entry-csharp-using-classicuo-renderer-animations-using-classicuorendereranimations"></a>
## `using ClassicUO.Renderer.Animations;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-animations-scopo"></a>
### Scopo

Dati di direzione e fotogrammi delle animazioni del gioco.

Tipo rappresentativo `AnimationDirection`.

<a name="entry-csharp-using-classicuo-renderer-animations-quando-usarlo"></a>
### Quando usarlo

Controlla il numero di fotogrammi di una direzione nella diagnostica del renderer.

<a name="entry-csharp-using-classicuo-renderer-animations-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Renderer.Animations;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-animations-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using ClassicUO.Renderer.Animations;

System.Console.WriteLine(typeof(AnimationDirection).Name);
```

<a name="entry-csharp-using-classicuo-renderer-animations-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.Renderer.Animations;

var direction = new AnimationDirection { FrameCount = 4 };
Console.WriteLine(direction.FrameCount);
```

<a name="entry-csharp-using-classicuo-renderer-animations-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-arts"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts)

<a name="entry-csharp-using-classicuo-renderer-arts-using-classicuorendererarts"></a>
## `using ClassicUO.Renderer.Arts;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-arts-scopo"></a>
### Scopo

Grafica per oggetti e terreno nel renderer.

Tipo rappresentativo `Art`.

<a name="entry-csharp-using-classicuo-renderer-arts-quando-usarlo"></a>
### Quando usarlo

Cerca uno sprite in un atlante inizializzato. Il test offline passa null.

<a name="entry-csharp-using-classicuo-renderer-arts-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Renderer.Arts;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-arts-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using ClassicUO.Renderer.Arts;

System.Console.WriteLine(typeof(Art).Name);
```

<a name="entry-csharp-using-classicuo-renderer-arts-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.Renderer.Arts;

static bool HasArt(Art? atlas, uint id) =>
    atlas is not null && atlas.GetArt(id).Texture is not null;

Console.WriteLine(HasArt(null, 42));
```

<a name="entry-csharp-using-classicuo-renderer-arts-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-batching"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching)

<a name="entry-csharp-using-classicuo-renderer-batching-using-classicuorendererbatching"></a>
## `using ClassicUO.Renderer.Batching;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-batching-scopo"></a>
### Scopo

Comandi grafici raggruppati in batch.

Tipo rappresentativo `BatchCommand`.

<a name="entry-csharp-using-classicuo-renderer-batching-quando-usarlo"></a>
### Quando usarlo

Controlla la dimensione del comando durante l’analisi di un batch.

<a name="entry-csharp-using-classicuo-renderer-batching-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Renderer.Batching;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-batching-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using ClassicUO.Renderer.Batching;

System.Console.WriteLine(typeof(BatchCommand).Name);
```

<a name="entry-csharp-using-classicuo-renderer-batching-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.Renderer.Batching;

Console.WriteLine($"One batch command: {BatchCommand.SIZE} bytes");
```

<a name="entry-csharp-using-classicuo-renderer-batching-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-effects"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects)

<a name="entry-csharp-using-classicuo-renderer-effects-using-classicuorenderereffects"></a>
## `using ClassicUO.Renderer.Effects;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-classicuo-renderer-effects-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.Renderer/Batcher2D.cs`

<a name="entry-csharp-using-classicuo-renderer-effects-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using ClassicUO.Renderer.Effects;
```


<a name="entry-csharp-using-classicuo-renderer-gumps"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps)

<a name="entry-csharp-using-classicuo-renderer-gumps-using-classicuorenderergumps"></a>
## `using ClassicUO.Renderer.Gumps;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-gumps-scopo"></a>
### Scopo

Texture e sprite delle finestre gump del client.

Tipo rappresentativo `Gump`.

<a name="entry-csharp-using-classicuo-renderer-gumps-quando-usarlo"></a>
### Quando usarlo

Leggi la larghezza dello sprite nell’atlante inizializzato per disporre un pannello.

<a name="entry-csharp-using-classicuo-renderer-gumps-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Renderer.Gumps;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-gumps-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using ClassicUO.Renderer.Gumps;

System.Console.WriteLine(typeof(Gump).Name);
```

<a name="entry-csharp-using-classicuo-renderer-gumps-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.Renderer.Gumps;

static int PanelWidth(Gump? atlas, uint id) =>
    atlas is null ? 0 : atlas.GetGump(id).UV.Width;

Console.WriteLine(PanelWidth(null, 42));
```

<a name="entry-csharp-using-classicuo-renderer-gumps-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-lights"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights)

<a name="entry-csharp-using-classicuo-renderer-lights-using-classicuorendererlights"></a>
## `using ClassicUO.Renderer.Lights;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-lights-scopo"></a>
### Scopo

Texture di illuminazione del mondo di gioco.

Tipo rappresentativo `Light`.

<a name="entry-csharp-using-classicuo-renderer-lights-quando-usarlo"></a>
### Quando usarlo

Verifica la disponibilità di un effetto luminoso nell’atlante inizializzato prima del disegno.

<a name="entry-csharp-using-classicuo-renderer-lights-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Renderer.Lights;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-lights-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using ClassicUO.Renderer.Lights;

System.Console.WriteLine(typeof(Light).Name);
```

<a name="entry-csharp-using-classicuo-renderer-lights-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.Renderer.Lights;

static bool HasLightTexture(Light? atlas, uint id) =>
    atlas is not null && atlas.GetLight(id).Texture is not null;

Console.WriteLine(HasLightTexture(null, 42));
```

<a name="entry-csharp-using-classicuo-renderer-lights-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-multimaps"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps)

<a name="entry-csharp-using-classicuo-renderer-multimaps-using-classicuorenderermultimaps"></a>
## `using ClassicUO.Renderer.MultiMaps;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-multimaps-scopo"></a>
### Scopo

Risorse grafiche per la visualizzazione estesa della mappa.

Tipo rappresentativo `MultiMap`.

<a name="entry-csharp-using-classicuo-renderer-multimaps-quando-usarlo"></a>
### Quando usarlo

Crea un’anteprima con mappa e dispositivo inizializzati e rilascia la texture dopo l’uso.

<a name="entry-csharp-using-classicuo-renderer-multimaps-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Renderer.MultiMaps;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-multimaps-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using ClassicUO.Renderer.MultiMaps;

System.Console.WriteLine(typeof(MultiMap).Name);
```

<a name="entry-csharp-using-classicuo-renderer-multimaps-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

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

<a name="entry-csharp-using-classicuo-renderer-multimaps-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-sounds"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds)

<a name="entry-csharp-using-classicuo-renderer-sounds-using-classicuorenderersounds"></a>
## `using ClassicUO.Renderer.Sounds;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-sounds-scopo"></a>
### Scopo

Accesso alle risorse sonore del client.

Tipo rappresentativo `Sound`.

<a name="entry-csharp-using-classicuo-renderer-sounds-quando-usarlo"></a>
### Quando usarlo

Cerca l’effetto caricato per ID prima di riprodurlo.

<a name="entry-csharp-using-classicuo-renderer-sounds-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Renderer.Sounds;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-sounds-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using ClassicUO.Renderer.Sounds;

System.Console.WriteLine(typeof(Sound).Name);
```

<a name="entry-csharp-using-classicuo-renderer-sounds-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.Renderer.Sounds;

static bool HasEffect(Sound? assets, int id) => assets?.GetSound(id) is not null;

Console.WriteLine(HasEffect(null, 42));
```

<a name="entry-csharp-using-classicuo-renderer-sounds-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-texmaps"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps)

<a name="entry-csharp-using-classicuo-renderer-texmaps-using-classicuorenderertexmaps"></a>
## `using ClassicUO.Renderer.Texmaps;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-texmaps-scopo"></a>
### Scopo

Texture di superficie per il rendering del terreno.

Tipo rappresentativo `Texmap`.

<a name="entry-csharp-using-classicuo-renderer-texmaps-quando-usarlo"></a>
### Quando usarlo

Verifica che l’atlante inizializzato fornisca una texture prima del disegno.

<a name="entry-csharp-using-classicuo-renderer-texmaps-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Renderer.Texmaps;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-texmaps-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using ClassicUO.Renderer.Texmaps;

System.Console.WriteLine(typeof(Texmap).Name);
```

<a name="entry-csharp-using-classicuo-renderer-texmaps-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.Renderer.Texmaps;

static bool HasTerrain(Texmap? atlas, uint id) =>
    atlas is not null && atlas.GetTexmap(id).Texture is not null;

Console.WriteLine(HasTerrain(null, 42));
```

<a name="entry-csharp-using-classicuo-renderer-texmaps-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer)

<a name="entry-csharp-using-classicuo-renderer-using-classicuorenderer"></a>
## `using ClassicUO.Renderer;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-scopo"></a>
### Scopo

Descrittori degli sprite, atlanti delle texture e funzioni del renderer.

Tipo rappresentativo `SpriteInfo`.

<a name="entry-csharp-using-classicuo-renderer-quando-usarlo"></a>
### Quando usarlo

Verifica che lo sprite contenga una texture prima di disegnarlo.

<a name="entry-csharp-using-classicuo-renderer-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Renderer;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using ClassicUO.Renderer;

System.Console.WriteLine(typeof(SpriteInfo).Name);
```

<a name="entry-csharp-using-classicuo-renderer-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.Renderer;

SpriteInfo sprite = SpriteInfo.Empty;
Console.WriteLine(sprite.Texture is not null);
```

<a name="entry-csharp-using-classicuo-renderer-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-resources"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources)

<a name="entry-csharp-using-classicuo-resources-using-classicuoresources"></a>
## `using ClassicUO.Resources;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-resources-scopo"></a>
### Scopo

Accesso ai messaggi e alle etichette localizzate del client.

Tipo rappresentativo `ResGeneral`.

<a name="entry-csharp-using-classicuo-resources-quando-usarlo"></a>
### Quando usarlo

Leggi, per esempio, l’etichetta dello zaino nella cultura delle risorse.

<a name="entry-csharp-using-classicuo-resources-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Resources;`
- Client grafico, Sessione in background, Editor offline
- Assembly `cuo.dll`

<a name="entry-csharp-using-classicuo-resources-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using ClassicUO.Resources;

System.Console.WriteLine(typeof(ResGeneral).Name);
```

<a name="entry-csharp-using-classicuo-resources-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.Resources;

Console.WriteLine(ResGeneral.Backpack);
```

<a name="entry-csharp-using-classicuo-resources-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-sessionhost"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost)

<a name="entry-csharp-using-classicuo-sessionhost-using-classicuosessionhost"></a>
## `using ClassicUO.SessionHost;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-sessionhost-scopo"></a>
### Scopo

Tipi di ingresso pubblici degli strumenti di sessione nell’host.

Tipo rappresentativo `SessionTools`.

<a name="entry-csharp-using-classicuo-sessionhost-quando-usarlo"></a>
### Quando usarlo

Identifica l’assembly del processo che fornisce SessionTools.

<a name="entry-csharp-using-classicuo-sessionhost-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.SessionHost;`
- Sessione in background, Editor offline
- Assembly `ClassicUO.SessionHost.dll`

<a name="entry-csharp-using-classicuo-sessionhost-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using ClassicUO.SessionHost;

System.Console.WriteLine(typeof(SessionTools).Name);
```

<a name="entry-csharp-using-classicuo-sessionhost-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.SessionHost;

Console.WriteLine(typeof(SessionTools).Assembly.GetName().Name);
```

<a name="entry-csharp-using-classicuo-sessionhost-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-utility-collections"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections)

<a name="entry-csharp-using-classicuo-utility-collections-using-classicuoutilitycollections"></a>
## `using ClassicUO.Utility.Collections;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-utility-collections-scopo"></a>
### Scopo

Contenitori del client, incluse code a doppia estremità ed elenchi riutilizzati.

Tipo rappresentativo `Deque<T>`.

<a name="entry-csharp-using-classicuo-utility-collections-quando-usarlo"></a>
### Quando usarlo

Usa Deque per inserire o rimuovere lavoro a entrambe le estremità.

<a name="entry-csharp-using-classicuo-utility-collections-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Utility.Collections;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.Utility.dll`

<a name="entry-csharp-using-classicuo-utility-collections-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using ClassicUO.Utility.Collections;

System.Console.WriteLine(typeof(Deque<int>).Name);
```

<a name="entry-csharp-using-classicuo-utility-collections-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.Utility.Collections;

var route = new Deque<int>(new[] { 12, 15 });
Console.WriteLine(route.Count);
```

<a name="entry-csharp-using-classicuo-utility-collections-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-utility-logging"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging)

<a name="entry-csharp-using-classicuo-utility-logging-using-classicuoutilitylogging"></a>
## `using ClassicUO.Utility.Logging;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-utility-logging-scopo"></a>
### Scopo

Registro del client e flag dei livelli.

Tipo rappresentativo `LogTypes`.

<a name="entry-csharp-using-classicuo-utility-logging-quando-usarlo"></a>
### Quando usarlo

Imposta la maschera LogTypes desiderata in un logger già configurato.

<a name="entry-csharp-using-classicuo-utility-logging-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Utility.Logging;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.Utility.dll`

<a name="entry-csharp-using-classicuo-utility-logging-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using ClassicUO.Utility.Logging;

System.Console.WriteLine(typeof(LogTypes).Name);
```

<a name="entry-csharp-using-classicuo-utility-logging-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.Utility.Logging;

LogTypes severity = LogTypes.Warning | LogTypes.Error;
Console.WriteLine(severity.HasFlag(LogTypes.Error));
```

<a name="entry-csharp-using-classicuo-utility-logging-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-utility-platforms"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms)

<a name="entry-csharp-using-classicuo-utility-platforms-using-classicuoutilityplatforms"></a>
## `using ClassicUO.Utility.Platforms;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-utility-platforms-scopo"></a>
### Scopo

Rilevamento della piattaforma e funzioni del sistema per il client.

Tipo rappresentativo `PlatformHelper`.

<a name="entry-csharp-using-classicuo-utility-platforms-quando-usarlo"></a>
### Quando usarlo

Scegli una funzione del sistema operativo con PlatformHelper.

<a name="entry-csharp-using-classicuo-utility-platforms-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Utility.Platforms;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.Utility.dll`

<a name="entry-csharp-using-classicuo-utility-platforms-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using ClassicUO.Utility.Platforms;

System.Console.WriteLine(typeof(PlatformHelper).Name);
```

<a name="entry-csharp-using-classicuo-utility-platforms-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.Utility.Platforms;

Console.WriteLine(PlatformHelper.IsWindows ? "Windows" : "Other platform");
```

<a name="entry-csharp-using-classicuo-utility-platforms-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-utility"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility)

<a name="entry-csharp-using-classicuo-utility-using-classicuoutility"></a>
## `using ClassicUO.Utility;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-utility-scopo"></a>
### Scopo

Funzioni comuni per versioni, testo, colori e memoria.

Tipo rappresentativo `ClientVersion`.

<a name="entry-csharp-using-classicuo-utility-quando-usarlo"></a>
### Quando usarlo

Verifica gli identificatori di versione quando uno strumento gestisce più formati del client.

<a name="entry-csharp-using-classicuo-utility-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Utility;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.Utility.dll`

<a name="entry-csharp-using-classicuo-utility-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using ClassicUO.Utility;

System.Console.WriteLine(typeof(ClientVersion).Name);
```

<a name="entry-csharp-using-classicuo-utility-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.Utility;

Console.WriteLine(Enum.GetNames<ClientVersion>().Length);
```

<a name="entry-csharp-using-classicuo-utility-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo)

<a name="entry-csharp-using-classicuo-using-classicuo"></a>
## `using ClassicUO;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-scopo"></a>
### Scopo

Tipi di base che collegano il client grafico al processo host.

Tipo rappresentativo `HostBindings`.

<a name="entry-csharp-using-classicuo-quando-usarlo"></a>
### Quando usarlo

Identifica l’adattatore di una build con HostBindings.

<a name="entry-csharp-using-classicuo-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using ClassicUO;`
- Client grafico, Sessione in background, Editor offline
- Assembly `cuo.dll`

<a name="entry-csharp-using-classicuo-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using ClassicUO;

System.Console.WriteLine(typeof(HostBindings).Name);
```

<a name="entry-csharp-using-classicuo-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO;

Console.WriteLine(typeof(HostBindings).Assembly.GetName().Name);
```

<a name="entry-csharp-using-classicuo-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-icsharpcode-decompiler-csharp-transforms"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms)

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-transforms-using-icsharpcodedecompilercsharptransforms"></a>
## `using ICSharpCode.Decompiler.CSharp.Transforms;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-transforms-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.CompilerHost/CSharpDecompilationService.cs`

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-transforms-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using ICSharpCode.Decompiler.CSharp.Transforms;
```


<a name="entry-csharp-using-icsharpcode-decompiler-csharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp)

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-using-icsharpcodedecompilercsharp"></a>
## `using ICSharpCode.Decompiler.CSharp;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.CompilerHost/CSharpDecompilationService.cs`

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using ICSharpCode.Decompiler.CSharp;
```


<a name="entry-csharp-using-icsharpcode-decompiler-metadata"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata)

<a name="entry-csharp-using-icsharpcode-decompiler-metadata-using-icsharpcodedecompilermetadata"></a>
## `using ICSharpCode.Decompiler.Metadata;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-icsharpcode-decompiler-metadata-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.CompilerHost/CSharpDecompilationService.cs`

<a name="entry-csharp-using-icsharpcode-decompiler-metadata-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using ICSharpCode.Decompiler.Metadata;
```


<a name="entry-csharp-using-icsharpcode-decompiler"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler)

<a name="entry-csharp-using-icsharpcode-decompiler-using-icsharpcodedecompiler"></a>
## `using ICSharpCode.Decompiler;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-icsharpcode-decompiler-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.CompilerHost/CSharpDecompilationService.cs`

<a name="entry-csharp-using-icsharpcode-decompiler-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using ICSharpCode.Decompiler;
```


<a name="entry-csharp-using-injectionscript-debugging"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging)

<a name="entry-csharp-using-injectionscript-debugging-using-injectionscriptdebugging"></a>
## `using InjectionScript.Debugging;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-injectionscript-debugging-scopo"></a>
### Scopo

Rappresenta le istantanee del debugger, le chiamate osservate e i punti di interruzione.

Tipo rappresentativo `DebugVariableSnapshot`.

<a name="entry-csharp-using-injectionscript-debugging-quando-usarlo"></a>
### Quando usarlo

Usa `DebugVariableSnapshot` per mostrare nel debugger il valore di una variabile acquisito a un punto di interruzione.

<a name="entry-csharp-using-injectionscript-debugging-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using InjectionScript.Debugging;`
- Client grafico, Sessione in background, Editor offline
- Assembly `InjectionScript.dll`

<a name="entry-csharp-using-injectionscript-debugging-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using InjectionScript.Debugging;

System.Console.WriteLine(typeof(DebugVariableSnapshot).Name);
```

<a name="entry-csharp-using-injectionscript-debugging-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using InjectionScript.Debugging;
using System;

Console.WriteLine(typeof(DebugVariableSnapshot).GetProperties().Length);
```

<a name="entry-csharp-using-injectionscript-debugging-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-injectionscript-runtime-objecttypes"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes)

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-using-injectionscriptruntimeobjecttypes"></a>
## `using InjectionScript.Runtime.ObjectTypes;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-scopo"></a>
### Scopo

Descrive i tipi e i membri del catalogo di oggetti nativi del motore.

Tipo rappresentativo `NativeObjectTypeInfo`.

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-quando-usarlo"></a>
### Quando usarlo

Leggi `NativeObjectTypeInfo` quando il completamento o la documentazione devono mostrare la factory registrata e i membri di un oggetto del motore.

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using InjectionScript.Runtime.ObjectTypes;`
- Client grafico, Sessione in background, Editor offline
- Assembly `InjectionScript.dll`

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using InjectionScript.Runtime.ObjectTypes;

System.Console.WriteLine(typeof(NativeObjectTypeInfo).Name);
```

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using InjectionScript.Runtime.ObjectTypes;
using System;

Console.WriteLine(typeof(NativeObjectTypeInfo).GetProperties().Length);
```

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-injectionscript-runtime-state"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state)

<a name="entry-csharp-using-injectionscript-runtime-state-using-injectionscriptruntimestate"></a>
## `using InjectionScript.Runtime.State;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-injectionscript-runtime-state-scopo"></a>
### Scopo

Contiene lo stato di esecuzione degli script, gli elenchi con nome e i set di equipaggiamento salvati.

Tipo rappresentativo `InjectionRuntimeState`.

<a name="entry-csharp-using-injectionscript-runtime-state-quando-usarlo"></a>
### Quando usarlo

Esamina `InjectionRuntimeState` nei test del motore sulla durata delle liste con nome o dei set di equipaggiamento salvati.

<a name="entry-csharp-using-injectionscript-runtime-state-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using InjectionScript.Runtime.State;`
- Client grafico, Sessione in background, Editor offline
- Assembly `InjectionScript.dll`

<a name="entry-csharp-using-injectionscript-runtime-state-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using InjectionScript.Runtime.State;

System.Console.WriteLine(typeof(InjectionRuntimeState).Name);
```

<a name="entry-csharp-using-injectionscript-runtime-state-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using InjectionScript.Runtime.State;
using System;

Console.WriteLine(typeof(InjectionRuntimeState).GetProperties().Length);
```

<a name="entry-csharp-using-injectionscript-runtime-state-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-injectionscript-runtime"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime)

<a name="entry-csharp-using-injectionscript-runtime-using-injectionscriptruntime"></a>
## `using InjectionScript.Runtime;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-injectionscript-runtime-scopo"></a>
### Scopo

Contiene i contratti di compatibilità con Injection per le chiamate al gioco, lo stato e il movimento.

Tipo rappresentativo `FollowComparison`.

<a name="entry-csharp-using-injectionscript-runtime-quando-usarlo"></a>
### Quando usarlo

Usa `FollowComparison` quando una condizione di arresto di `Follow` confronta altezza o distanza con una soglia.

<a name="entry-csharp-using-injectionscript-runtime-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using InjectionScript.Runtime;`
- Client grafico, Sessione in background, Editor offline
- Assembly `InjectionScript.dll`

<a name="entry-csharp-using-injectionscript-runtime-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using InjectionScript.Runtime;

System.Console.WriteLine(typeof(FollowComparison).Name);
```

<a name="entry-csharp-using-injectionscript-runtime-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using InjectionScript.Runtime;
using System;

Console.WriteLine(typeof(FollowComparison).GetEnumNames().Length);
```

<a name="entry-csharp-using-injectionscript-runtime-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-internal"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-internal)

<a name="entry-csharp-using-internal-using-internal"></a>
## `using Internal;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-internal-scopo"></a>
### Scopo

Contiene funzionalità della console interne all’implementazione di CLR.

Tipo rappresentativo `Internal.Console`.

<a name="entry-csharp-using-internal-quando-usarlo"></a>
### Quando usarlo

Controlla l’assembly che dichiara `Internal.Console` quando analizzi le dipendenze del CLR. Per l’output dell’applicazione usa `System.Console`.

<a name="entry-csharp-using-internal-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using Internal;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`

<a name="entry-csharp-using-internal-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using Internal;

System.Console.WriteLine(typeof(Internal.Console).Name);
```

<a name="entry-csharp-using-internal-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using Internal;
using System;

System.Console.WriteLine(typeof(Internal.Console).Assembly.GetName().Name);
```

<a name="entry-csharp-using-internal-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · .NET 10](https://learn.microsoft.com/dotnet/api/?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-using-mp3sharpdecodingdecoderslayeri"></a>
## `using MP3Sharp.Decoding.Decoders.LayerI;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-scopo"></a>
### Scopo

Contiene l’implementazione della decodifica delle sottobande MPEG Layer I.

Tipo rappresentativo `SubbandLayer1`.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-quando-usarlo"></a>
### Quando usarlo

Esamina `SubbandLayer1` con un campione MPEG Layer I quando il difetto riguarda le sottobande.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using MP3Sharp.Decoding.Decoders.LayerI;`
- Client grafico, Sessione in background, Editor offline
- Assembly `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerI;

System.Console.WriteLine(typeof(SubbandLayer1).Name);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using MP3Sharp.Decoding.Decoders.LayerI;
using System;

Console.WriteLine(typeof(SubbandLayer1).GetConstructors().Length);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-argomenti-correlati"></a>
### Argomenti correlati

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-using-mp3sharpdecodingdecoderslayerii"></a>
## `using MP3Sharp.Decoding.Decoders.LayerII;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-scopo"></a>
### Scopo

Contiene l’implementazione della decodifica delle sottobande MPEG Layer II.

Tipo rappresentativo `SubbandLayer2`.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-quando-usarlo"></a>
### Quando usarlo

Usa un campione MPEG Layer II per esaminare `SubbandLayer2` durante il debug dell’allocazione dei bit e della decodifica delle sottobande.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using MP3Sharp.Decoding.Decoders.LayerII;`
- Client grafico, Sessione in background, Editor offline
- Assembly `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerII;

System.Console.WriteLine(typeof(SubbandLayer2).Name);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using MP3Sharp.Decoding.Decoders.LayerII;
using System;

Console.WriteLine(typeof(SubbandLayer2).GetConstructors().Length);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-argomenti-correlati"></a>
### Argomenti correlati

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-using-mp3sharpdecodingdecoderslayeriii"></a>
## `using MP3Sharp.Decoding.Decoders.LayerIII;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-scopo"></a>
### Scopo

Definisce i metadati dei granuli e dei fattori di scala di MPEG Layer III.

Tipo rappresentativo `GranuleInfo`.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-quando-usarlo"></a>
### Quando usarlo

Usa `GranuleInfo` per confrontare i metadati dei granuli di un frame e un canale nel debug MPEG Layer III.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using MP3Sharp.Decoding.Decoders.LayerIII;`
- Client grafico, Sessione in background, Editor offline
- Assembly `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerIII;

System.Console.WriteLine(typeof(GranuleInfo).Name);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using MP3Sharp.Decoding.Decoders.LayerIII;
using System;

Console.WriteLine(typeof(GranuleInfo).GetFields().Length);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-argomenti-correlati"></a>
### Argomenti correlati

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-decoding-decoders"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-using-mp3sharpdecodingdecoders"></a>
## `using MP3Sharp.Decoding.Decoders;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-scopo"></a>
### Scopo

Definisce l’interfaccia del decoder e le implementazioni per i singoli layer MPEG.

Tipo rappresentativo `IFrameDecoder`.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-quando-usarlo"></a>
### Quando usarlo

Controlla l’implementazione di `IFrameDecoder` per identificare il decoder di un determinato livello MPEG.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using MP3Sharp.Decoding.Decoders;`
- Client grafico, Sessione in background, Editor offline
- Assembly `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-decoding-decoders-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using MP3Sharp.Decoding.Decoders;

System.Console.WriteLine(typeof(IFrameDecoder).Name);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using MP3Sharp.Decoding.Decoders;
using System;

Console.WriteLine(typeof(IFrameDecoder).IsAssignableFrom(typeof(LayerIDecoder)));
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-argomenti-correlati"></a>
### Argomenti correlati

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-decoding"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding)

<a name="entry-csharp-using-mp3sharp-decoding-using-mp3sharpdecoding"></a>
## `using MP3Sharp.Decoding;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-decoding-scopo"></a>
### Scopo

Contiene il lettore del flusso di bit MP3, il decoder e i metadati dei frame.

Tipo rappresentativo `Decoder`.

<a name="entry-csharp-using-mp3sharp-decoding-quando-usarlo"></a>
### Quando usarlo

Prova `Decoder` con un frame MP3 noto per isolare un problema di lettura o decodifica.

<a name="entry-csharp-using-mp3sharp-decoding-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using MP3Sharp.Decoding;`
- Client grafico, Sessione in background, Editor offline
- Assembly `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-decoding-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using MP3Sharp.Decoding;

System.Console.WriteLine(typeof(Decoder).Name);
```

<a name="entry-csharp-using-mp3sharp-decoding-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using MP3Sharp.Decoding;
using System;

Console.WriteLine(typeof(Decoder).GetConstructors().Length);
```

<a name="entry-csharp-using-mp3sharp-decoding-argomenti-correlati"></a>
### Argomenti correlati

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-io"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io)

<a name="entry-csharp-using-mp3sharp-io-using-mp3sharpio"></a>
## `using MP3Sharp.IO;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-io-scopo"></a>
### Scopo

Fornisce funzioni di supporto per dati RIFF/WAV e per l’uscita audio con buffer.

Tipo rappresentativo `WaveFile`.

<a name="entry-csharp-using-mp3sharp-io-quando-usarlo"></a>
### Quando usarlo

Usa `WaveFile` per salvare l’output PCM di un test del decoder come RIFF/WAV e ascoltarlo o confrontarlo.

<a name="entry-csharp-using-mp3sharp-io-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using MP3Sharp.IO;`
- Client grafico, Sessione in background, Editor offline
- Assembly `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-io-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using MP3Sharp.IO;

System.Console.WriteLine(typeof(WaveFile).Name);
```

<a name="entry-csharp-using-mp3sharp-io-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using MP3Sharp.IO;
using System;

Console.WriteLine(typeof(WaveFile).BaseType?.Name);
```

<a name="entry-csharp-using-mp3sharp-io-argomenti-correlati"></a>
### Argomenti correlati

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-support"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support)

<a name="entry-csharp-using-mp3sharp-support-using-mp3sharpsupport"></a>
## `using MP3Sharp.Support;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-support-scopo"></a>
### Scopo

Contiene funzioni di compatibilità usate dall’implementazione del decoder MP3.

Tipo rappresentativo `SupportClass`.

<a name="entry-csharp-using-mp3sharp-support-quando-usarlo"></a>
### Quando usarlo

Consulta `SupportClass` durante la manutenzione di codice MP3 portato che usa ancora i suoi metodi di compatibilità.

<a name="entry-csharp-using-mp3sharp-support-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using MP3Sharp.Support;`
- Client grafico, Sessione in background, Editor offline
- Assembly `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-support-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using MP3Sharp.Support;

System.Console.WriteLine(typeof(SupportClass).Name);
```

<a name="entry-csharp-using-mp3sharp-support-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using MP3Sharp.Support;
using System;

Console.WriteLine(typeof(SupportClass).Assembly.GetName().Name);
```

<a name="entry-csharp-using-mp3sharp-support-argomenti-correlati"></a>
### Argomenti correlati

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp)

<a name="entry-csharp-using-mp3sharp-using-mp3sharp"></a>
## `using MP3Sharp;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-scopo"></a>
### Scopo

Fornisce un flusso che decodifica i frame MP3 in dati PCM.

Tipo rappresentativo `MP3Stream`.

<a name="entry-csharp-using-mp3sharp-quando-usarlo"></a>
### Quando usarlo

Usa `MP3Stream` se un componente audio deve leggere PCM tramite `Stream` da una sorgente di frame MP3 compressi.

<a name="entry-csharp-using-mp3sharp-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using MP3Sharp;`
- Client grafico, Sessione in background, Editor offline
- Assembly `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using MP3Sharp;

System.Console.WriteLine(typeof(MP3Stream).Name);
```

<a name="entry-csharp-using-mp3sharp-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using MP3Sharp;
using System;

Console.WriteLine(typeof(System.IO.Stream).IsAssignableFrom(typeof(MP3Stream)));
```

<a name="entry-csharp-using-mp3sharp-argomenti-correlati"></a>
### Argomenti correlati

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-microsoft-csharp-runtimebinder"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder)

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-using-microsoftcsharpruntimebinder"></a>
## `using Microsoft.CSharp.RuntimeBinder;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-scopo"></a>
### Scopo

Binding di operazioni dinamiche C# in esecuzione.

Tipo rappresentativo `RuntimeBinderException`.

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-quando-usarlo"></a>
### Quando usarlo

Intercetta RuntimeBinderException se un membro previsto non è presente.

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using Microsoft.CSharp.RuntimeBinder;`
- Client grafico, Sessione in background, Editor offline
- Assembly `Microsoft.CSharp.dll`

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using Microsoft.CSharp.RuntimeBinder;

System.Console.WriteLine(typeof(RuntimeBinderException).Name);
```

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using Microsoft.CSharp.RuntimeBinder;

dynamic value = "ore";
try { Console.WriteLine(value.MissingName); }
catch (RuntimeBinderException) { Console.WriteLine("Member unavailable"); }
```

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · Microsoft.CSharp.RuntimeBinder](https://learn.microsoft.com/dotnet/api/microsoft.csharp.runtimebinder?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.csharp.runtimebinder?view=net-10.0`


<a name="entry-csharp-using-microsoft-csharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp)

<a name="entry-csharp-using-microsoft-csharp-using-microsoftcsharp"></a>
## `using Microsoft.CSharp;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-csharp-scopo"></a>
### Scopo

Provider C# per i generatori CodeDOM esistenti.

Tipo rappresentativo `CSharpCodeProvider`.

<a name="entry-csharp-using-microsoft-csharp-quando-usarlo"></a>
### Quando usarlo

Usalo nella pipeline CodeDOM con il pacchetto System.CodeDom. La proprietà FileExtension si legge direttamente.

<a name="entry-csharp-using-microsoft-csharp-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using Microsoft.CSharp;`
- Assembly `System.CodeDom.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.CodeDom.dll`

<a name="entry-csharp-using-microsoft-csharp-esempio-breve--cs"></a>
### Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using Microsoft.CSharp;

System.Console.WriteLine(typeof(CSharpCodeProvider).Name);
```

<a name="entry-csharp-using-microsoft-csharp-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using Microsoft.CSharp;

using var provider = new CSharpCodeProvider();
Console.WriteLine(provider.FileExtension);
```

<a name="entry-csharp-using-microsoft-csharp-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · Microsoft.CSharp](https://learn.microsoft.com/dotnet/api/microsoft.csharp?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.csharp?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-microsoft-codeanalysis-csharp-scripting"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting)

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-scripting-using-microsoftcodeanalysiscsharpscripting"></a>
## `using Microsoft.CodeAnalysis.CSharp.Scripting;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-scripting-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.CompilerHost/CSharpScriptCompiler.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-scripting-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using Microsoft.CodeAnalysis.CSharp.Scripting;
```


<a name="entry-csharp-using-microsoft-codeanalysis-csharp-syntax"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax)

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-syntax-using-microsoftcodeanalysiscsharpsyntax"></a>
## `using Microsoft.CodeAnalysis.CSharp.Syntax;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-syntax-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceAnalysis.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceSymbols.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CSharpApiCallCatalog.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-syntax-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using Microsoft.CodeAnalysis.CSharp.Syntax;
```


<a name="entry-csharp-using-microsoft-codeanalysis-csharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp)

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-using-microsoftcodeanalysiscsharp"></a>
## `using Microsoft.CodeAnalysis.CSharp;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceAnalysis.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceSymbols.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CSharpApiCallCatalog.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using Microsoft.CodeAnalysis.CSharp;
```


<a name="entry-csharp-using-microsoft-codeanalysis-completion"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion)

<a name="entry-csharp-using-microsoft-codeanalysis-completion-using-microsoftcodeanalysiscompletion"></a>
## `using Microsoft.CodeAnalysis.Completion;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-microsoft-codeanalysis-completion-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.CompilerHost/CSharpLanguageService.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-completion-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using Microsoft.CodeAnalysis.Completion;
```


<a name="entry-csharp-using-microsoft-codeanalysis-findsymbols"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols)

<a name="entry-csharp-using-microsoft-codeanalysis-findsymbols-using-microsoftcodeanalysisfindsymbols"></a>
## `using Microsoft.CodeAnalysis.FindSymbols;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-microsoft-codeanalysis-findsymbols-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.CompilerHost/CSharpLanguageService.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-findsymbols-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using Microsoft.CodeAnalysis.FindSymbols;
```


<a name="entry-csharp-using-microsoft-codeanalysis-operations"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations)

<a name="entry-csharp-using-microsoft-codeanalysis-operations-using-microsoftcodeanalysisoperations"></a>
## `using Microsoft.CodeAnalysis.Operations;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-microsoft-codeanalysis-operations-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.CompilerHost/CSharpCancellationRewriter.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-operations-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using Microsoft.CodeAnalysis.Operations;
```


<a name="entry-csharp-using-microsoft-codeanalysis-quickinfo"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo)

<a name="entry-csharp-using-microsoft-codeanalysis-quickinfo-using-microsoftcodeanalysisquickinfo"></a>
## `using Microsoft.CodeAnalysis.QuickInfo;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-microsoft-codeanalysis-quickinfo-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.CompilerHost/CSharpLanguageService.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-quickinfo-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using Microsoft.CodeAnalysis.QuickInfo;
```


<a name="entry-csharp-using-microsoft-codeanalysis-scripting"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting)

<a name="entry-csharp-using-microsoft-codeanalysis-scripting-using-microsoftcodeanalysisscripting"></a>
## `using Microsoft.CodeAnalysis.Scripting;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-microsoft-codeanalysis-scripting-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.CompilerHost/CompilerContext.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CSharpScriptCompiler.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-scripting-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using Microsoft.CodeAnalysis.Scripting;
```


<a name="entry-csharp-using-microsoft-codeanalysis-text"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text)

<a name="entry-csharp-using-microsoft-codeanalysis-text-using-microsoftcodeanalysistext"></a>
## `using Microsoft.CodeAnalysis.Text;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-microsoft-codeanalysis-text-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceAnalysis.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CSharpLanguageService.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-text-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using Microsoft.CodeAnalysis.Text;
```


<a name="entry-csharp-using-microsoft-codeanalysis"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis)

<a name="entry-csharp-using-microsoft-codeanalysis-using-microsoftcodeanalysis"></a>
## `using Microsoft.CodeAnalysis;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-microsoft-codeanalysis-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.CompilerHost/CompilerContext.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceAnalysis.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceSymbols.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using Microsoft.CodeAnalysis;
```


<a name="entry-csharp-using-microsoft-sqlserver-server"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server)

<a name="entry-csharp-using-microsoft-sqlserver-server-using-microsoftsqlserverserver"></a>
## `using Microsoft.SqlServer.Server;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-sqlserver-server-scopo"></a>
### Scopo

Tipi storici per record, metadati e tipi definiti dall’utente di SQL Server.

Tipo rappresentativo `SqlMetaData`.

<a name="entry-csharp-using-microsoft-sqlserver-server-quando-usarlo"></a>
### Quando usarlo

Descrivi lo schema di un parametro tabellare in un progetto System.Data.SqlClient esistente. Verifica il pacchetto del provider.

<a name="entry-csharp-using-microsoft-sqlserver-server-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using Microsoft.SqlServer.Server;`
- Assembly `System.Data.SqlClient.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Data.SqlClient.dll`

<a name="entry-csharp-using-microsoft-sqlserver-server-esempio-breve--cs"></a>
### Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using Microsoft.SqlServer.Server;

System.Console.WriteLine(typeof(SqlMetaData).Name);
```

<a name="entry-csharp-using-microsoft-sqlserver-server-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using Microsoft.SqlServer.Server;

var column = new SqlMetaData("Quantity", System.Data.SqlDbType.Int);
Console.WriteLine(column.Name);
```

<a name="entry-csharp-using-microsoft-sqlserver-server-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · Microsoft.SqlServer.Server](https://learn.microsoft.com/dotnet/api/microsoft.sqlserver.server?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.sqlserver.server?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-microsoft-visualbasic-compilerservices"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices)

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-using-microsoftvisualbasiccompilerservices"></a>
## `using Microsoft.VisualBasic.CompilerServices;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-scopo"></a>
### Scopo

Funzioni di runtime per le regole del compilatore Visual Basic.

Tipo rappresentativo `Conversions`.

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-quando-usarlo"></a>
### Quando usarlo

Usale in un adattatore che deve riprodurre una regola di conversione di Visual Basic.

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using Microsoft.VisualBasic.CompilerServices;`
- Client grafico, Sessione in background, Editor offline
- Assembly `Microsoft.VisualBasic.Core.dll`
- L’assembly inoltra i tipi a un’altra DLL `Microsoft.VisualBasic.Core.dll`

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using Microsoft.VisualBasic.CompilerServices;

System.Console.WriteLine(typeof(Conversions).Name);
```

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using Microsoft.VisualBasic.CompilerServices;

int count = Conversions.ToInteger("42");
Console.WriteLine(count + 1);
```

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · Microsoft.VisualBasic.CompilerServices](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic.compilerservices?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic.compilerservices?view=net-10.0`


<a name="entry-csharp-using-microsoft-visualbasic-fileio"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio)

<a name="entry-csharp-using-microsoft-visualbasic-fileio-using-microsoftvisualbasicfileio"></a>
## `using Microsoft.VisualBasic.FileIO;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-visualbasic-fileio-scopo"></a>
### Scopo

Parser di testo e operazioni sui file di Visual Basic.

Tipo rappresentativo `TextFieldParser`.

<a name="entry-csharp-using-microsoft-visualbasic-fileio-quando-usarlo"></a>
### Quando usarlo

Leggi i campi CSV tra virgolette con TextFieldParser.

<a name="entry-csharp-using-microsoft-visualbasic-fileio-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using Microsoft.VisualBasic.FileIO;`
- Client grafico, Sessione in background, Editor offline
- Assembly `Microsoft.VisualBasic.Core.dll`
- L’assembly inoltra i tipi a un’altra DLL `Microsoft.VisualBasic.Core.dll`

<a name="entry-csharp-using-microsoft-visualbasic-fileio-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using Microsoft.VisualBasic.FileIO;

System.Console.WriteLine(typeof(TextFieldParser).Name);
```

<a name="entry-csharp-using-microsoft-visualbasic-fileio-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using Microsoft.VisualBasic.FileIO;

using var input = new System.IO.StringReader("\"Iron, pure\",42");
using var parser = new TextFieldParser(input);
parser.SetDelimiters(",");
Console.WriteLine(parser.ReadFields()![0]);
```

<a name="entry-csharp-using-microsoft-visualbasic-fileio-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · Microsoft.VisualBasic.FileIO](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic.fileio?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic.fileio?view=net-10.0`


<a name="entry-csharp-using-microsoft-visualbasic"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic)

<a name="entry-csharp-using-microsoft-visualbasic-using-microsoftvisualbasic"></a>
## `using Microsoft.VisualBasic;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-visualbasic-scopo"></a>
### Scopo

Funzioni per stringhe e conversioni condivise con Visual Basic.

Tipo rappresentativo `Strings`.

<a name="entry-csharp-using-microsoft-visualbasic-quando-usarlo"></a>
### Quando usarlo

Mantieni il comportamento di una routine VB migrata che estrae gli ultimi caratteri di un identificatore.

<a name="entry-csharp-using-microsoft-visualbasic-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using Microsoft.VisualBasic;`
- Client grafico, Sessione in background, Editor offline
- Assembly `Microsoft.VisualBasic.Core.dll`
- L’assembly inoltra i tipi a un’altra DLL `Microsoft.VisualBasic.Core.dll`, `System.CodeDom.dll`

<a name="entry-csharp-using-microsoft-visualbasic-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using Microsoft.VisualBasic;

System.Console.WriteLine(typeof(Strings).Name);
```

<a name="entry-csharp-using-microsoft-visualbasic-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using Microsoft.VisualBasic;

Console.WriteLine(Strings.Right("ore-0042", 4));
```

<a name="entry-csharp-using-microsoft-visualbasic-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · Microsoft.VisualBasic](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic?view=net-10.0`


<a name="entry-csharp-using-microsoft-web-webview2-core"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core)

<a name="entry-csharp-using-microsoft-web-webview2-core-using-microsoftwebwebview2core"></a>
## `using Microsoft.Web.WebView2.Core;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-microsoft-web-webview2-core-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.TheiaHost/Program.cs`
- `Project_Manager/src/ClassicUO.Manager/ManagerWebViewResources.cs`
- `Project_Manager/src/ClassicUO.Manager/Program.cs`

<a name="entry-csharp-using-microsoft-web-webview2-core-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using Microsoft.Web.WebView2.Core;
```


<a name="entry-csharp-using-microsoft-web-webview2-winforms"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms)

<a name="entry-csharp-using-microsoft-web-webview2-winforms-using-microsoftwebwebview2winforms"></a>
## `using Microsoft.Web.WebView2.WinForms;`

[C#](IT-CSharp-Using-Index)

Lo spazio dei nomi è usato nel codice del progetto. Per importarlo serve un riferimento al relativo assembly.

<a name="entry-csharp-using-microsoft-web-webview2-winforms-utilizzo"></a>
### Utilizzo

- `Project_Full/src/ClassicUO.TheiaHost/Program.cs`
- `Project_Manager/src/ClassicUO.Manager/ManagerWebViewLifecycle.cs`
- `Project_Manager/src/ClassicUO.Manager/Program.cs`

<a name="entry-csharp-using-microsoft-web-webview2-winforms-esempio-di-importazione"></a>
### Esempio di importazione

```csharp
using Microsoft.Web.WebView2.WinForms;
```


<a name="entry-csharp-using-microsoft-win32-safehandles"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles)

<a name="entry-csharp-using-microsoft-win32-safehandles-using-microsoftwin32safehandles"></a>
## `using Microsoft.Win32.SafeHandles;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-win32-safehandles-scopo"></a>
### Scopo

Wrapper gestiti per handle nativi.

Tipo rappresentativo `SafeFileHandle`.

<a name="entry-csharp-using-microsoft-win32-safehandles-quando-usarlo"></a>
### Quando usarlo

Indica chi ha la responsabilità di rilasciare un handle ricevuto dal codice nativo. Imposta ownsHandle se spetta al wrapper.

<a name="entry-csharp-using-microsoft-win32-safehandles-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using Microsoft.Win32.SafeHandles;`
- Client grafico, Sessione in background, Editor offline
- Assembly `Microsoft.Win32.Registry.dll`, `System.Diagnostics.Process.dll`, `System.IO.MemoryMappedFiles.dll`, `System.IO.Pipes.dll`, `System.Private.CoreLib.dll`, `System.Security.Cryptography.dll`, `System.Security.Principal.Windows.dll`
- L’assembly inoltra i tipi a un’altra DLL `Microsoft.Win32.Registry.dll`, `System.Diagnostics.Process.dll`, `System.IO.MemoryMappedFiles.dll`, `System.IO.Pipes.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Cryptography.dll`, `System.Security.Principal.Windows.dll`

<a name="entry-csharp-using-microsoft-win32-safehandles-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using Microsoft.Win32.SafeHandles;

System.Console.WriteLine(typeof(SafeFileHandle).Name);
```

<a name="entry-csharp-using-microsoft-win32-safehandles-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using Microsoft.Win32.SafeHandles;

using var sentinel = new SafeFileHandle(IntPtr.Zero, ownsHandle: false);
Console.WriteLine(sentinel.IsInvalid);
```

<a name="entry-csharp-using-microsoft-win32-safehandles-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · Microsoft.Win32.SafeHandles](https://learn.microsoft.com/dotnet/api/microsoft.win32.safehandles?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.win32.safehandles?view=net-10.0`


<a name="entry-csharp-using-microsoft-win32"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32)

<a name="entry-csharp-using-microsoft-win32-using-microsoftwin32"></a>
## `using Microsoft.Win32;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-win32-scopo"></a>
### Scopo

Chiavi, radici e viste del Registro di Windows.

Tipo rappresentativo `RegistryHive`.

<a name="entry-csharp-using-microsoft-win32-quando-usarlo"></a>
### Quando usarlo

Descrivi l’ambito di un’impostazione con RegistryHive in uno strumento Windows.

<a name="entry-csharp-using-microsoft-win32-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using Microsoft.Win32;`
- Client grafico, Sessione in background, Editor offline
- Assembly `Microsoft.Win32.Registry.dll`
- L’assembly inoltra i tipi a un’altra DLL `Microsoft.Win32.Registry.dll`, `Microsoft.Win32.SystemEvents.dll`

<a name="entry-csharp-using-microsoft-win32-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using Microsoft.Win32;

System.Console.WriteLine(typeof(RegistryHive).Name);
```

<a name="entry-csharp-using-microsoft-win32-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using Microsoft.Win32;

if (OperatingSystem.IsWindows())
{
    RegistryHive scope = RegistryHive.CurrentUser;
    Console.WriteLine(scope);
}
```

<a name="entry-csharp-using-microsoft-win32-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · Microsoft.Win32](https://learn.microsoft.com/dotnet/api/microsoft.win32?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.win32?view=net-10.0`


<a name="entry-csharp-using-microsoft-xna-framework-audio"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio)

<a name="entry-csharp-using-microsoft-xna-framework-audio-using-microsoftxnaframeworkaudio"></a>
## `using Microsoft.Xna.Framework.Audio;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-audio-scopo"></a>
### Scopo

Effetti sonori, audio in streaming e canali audio di FNA.

Tipo rappresentativo `AudioChannels`.

<a name="entry-csharp-using-microsoft-xna-framework-audio-quando-usarlo"></a>
### Quando usarlo

Registra la disposizione dei canali nei metadati di una clip.

<a name="entry-csharp-using-microsoft-xna-framework-audio-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using Microsoft.Xna.Framework.Audio;`
- Client grafico, Sessione in background, Editor offline
- Assembly `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-audio-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using Microsoft.Xna.Framework.Audio;

System.Console.WriteLine(typeof(AudioChannels).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-audio-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using Microsoft.Xna.Framework.Audio;

AudioChannels layout = AudioChannels.Stereo;
Console.WriteLine((int)layout);
```

<a name="entry-csharp-using-microsoft-xna-framework-audio-argomenti-correlati"></a>
### Argomenti correlati

- [FNA](https://fna-xna.github.io/)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-content"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content)

<a name="entry-csharp-using-microsoft-xna-framework-content-using-microsoftxnaframeworkcontent"></a>
## `using Microsoft.Xna.Framework.Content;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-content-scopo"></a>
### Scopo

Caricamento di risorse compilate e metadati di serializzazione per XNA/FNA.

Tipo rappresentativo `ContentSerializerAttribute`.

<a name="entry-csharp-using-microsoft-xna-framework-content-quando-usarlo"></a>
### Quando usarlo

Controlla le opzioni di un modello di contenuto prima di avviare il motore grafico o audio.

<a name="entry-csharp-using-microsoft-xna-framework-content-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using Microsoft.Xna.Framework.Content;`
- Client grafico, Sessione in background, Editor offline
- Assembly `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-content-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using Microsoft.Xna.Framework.Content;

System.Console.WriteLine(typeof(ContentSerializerAttribute).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-content-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using Microsoft.Xna.Framework.Content;

var field = new ContentSerializerAttribute { Optional = true };
Console.WriteLine(field.Optional);
```

<a name="entry-csharp-using-microsoft-xna-framework-content-argomenti-correlati"></a>
### Argomenti correlati

- [FNA](https://fna-xna.github.io/)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-design"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design)

<a name="entry-csharp-using-microsoft-xna-framework-design-using-microsoftxnaframeworkdesign"></a>
## `using Microsoft.Xna.Framework.Design;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-design-scopo"></a>
### Scopo

Convertitori di tipi matematici FNA e valori di progettazione.

Tipo rappresentativo `Vector2Converter`.

<a name="entry-csharp-using-microsoft-xna-framework-design-quando-usarlo"></a>
### Quando usarlo

Leggi o converti un vettore in una griglia di proprietà che supporta TypeConverter.

<a name="entry-csharp-using-microsoft-xna-framework-design-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using Microsoft.Xna.Framework.Design;`
- Client grafico, Sessione in background, Editor offline
- Assembly `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-design-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using Microsoft.Xna.Framework.Design;

System.Console.WriteLine(typeof(Vector2Converter).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-design-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using Microsoft.Xna.Framework.Design;

var converter = new Vector2Converter();
Console.WriteLine(converter.CanConvertTo(typeof(string)));
```

<a name="entry-csharp-using-microsoft-xna-framework-design-argomenti-correlati"></a>
### Argomenti correlati

- [FNA](https://fna-xna.github.io/)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector)

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-using-microsoftxnaframeworkgraphicspackedvector"></a>
## `using Microsoft.Xna.Framework.Graphics.PackedVector;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-scopo"></a>
### Scopo

Rappresentazioni compatte di componenti di vertici e pixel.

Tipo rappresentativo `HalfVector2`.

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-quando-usarlo"></a>
### Quando usarlo

Memorizza due valori a precisione dimezzata in una risorsa e recuperali durante la verifica.

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using Microsoft.Xna.Framework.Graphics.PackedVector;`
- Client grafico, Sessione in background, Editor offline
- Assembly `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using Microsoft.Xna.Framework.Graphics.PackedVector;

System.Console.WriteLine(typeof(HalfVector2).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using Microsoft.Xna.Framework.Graphics.PackedVector;

var packed = new HalfVector2(0.5f, 1f);
Console.WriteLine(packed.ToVector2().X);
```

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-argomenti-correlati"></a>
### Argomenti correlati

- [FNA](https://fna-xna.github.io/)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-graphics"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics)

<a name="entry-csharp-using-microsoft-xna-framework-graphics-using-microsoftxnaframeworkgraphics"></a>
## `using Microsoft.Xna.Framework.Graphics;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-graphics-scopo"></a>
### Scopo

Dispositivi grafici, texture, effetti, proiezione e disegno.

Tipo rappresentativo `Viewport`.

<a name="entry-csharp-using-microsoft-xna-framework-graphics-quando-usarlo"></a>
### Quando usarlo

Descrivi l’area visibile di una sovrapposizione e calcolane le proporzioni.

<a name="entry-csharp-using-microsoft-xna-framework-graphics-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using Microsoft.Xna.Framework.Graphics;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.Renderer.dll`, `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-graphics-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using Microsoft.Xna.Framework.Graphics;

System.Console.WriteLine(typeof(Viewport).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-graphics-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using Microsoft.Xna.Framework.Graphics;

var viewport = new Viewport(0, 0, 1920, 1080);
Console.WriteLine(viewport.AspectRatio);
```

<a name="entry-csharp-using-microsoft-xna-framework-graphics-argomenti-correlati"></a>
### Argomenti correlati

- [FNA](https://fna-xna.github.io/)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-input-touch"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch)

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-using-microsoftxnaframeworkinputtouch"></a>
## `using Microsoft.Xna.Framework.Input.Touch;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-scopo"></a>
### Scopo

Contatti tattili, gesti e funzionalità dei dispositivi touch.

Tipo rappresentativo `TouchLocationState`.

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-quando-usarlo"></a>
### Quando usarlo

Gestisci pressione, movimento e rilascio in un adattatore di input.

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using Microsoft.Xna.Framework.Input.Touch;`
- Client grafico, Sessione in background, Editor offline
- Assembly `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using Microsoft.Xna.Framework.Input.Touch;

System.Console.WriteLine(typeof(TouchLocationState).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using Microsoft.Xna.Framework.Input.Touch;

TouchLocationState state = TouchLocationState.Pressed;
Console.WriteLine(state == TouchLocationState.Pressed);
```

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-argomenti-correlati"></a>
### Argomenti correlati

- [FNA](https://fna-xna.github.io/)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-input"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input)

<a name="entry-csharp-using-microsoft-xna-framework-input-using-microsoftxnaframeworkinput"></a>
## `using Microsoft.Xna.Framework.Input;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-input-scopo"></a>
### Scopo

Tastiera, controller, mouse e relativi stati.

Tipo rappresentativo `Keys`.

<a name="entry-csharp-using-microsoft-xna-framework-input-quando-usarlo"></a>
### Quando usarlo

Rappresenta un tasto rapido nel modello delle associazioni prima di leggere l’hardware.

<a name="entry-csharp-using-microsoft-xna-framework-input-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using Microsoft.Xna.Framework.Input;`
- Client grafico, Sessione in background, Editor offline
- Assembly `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-input-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using Microsoft.Xna.Framework.Input;

System.Console.WriteLine(typeof(Keys).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-input-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using Microsoft.Xna.Framework.Input;

Keys hotkey = Keys.F5;
Console.WriteLine(hotkey);
```

<a name="entry-csharp-using-microsoft-xna-framework-input-argomenti-correlati"></a>
### Argomenti correlati

- [FNA](https://fna-xna.github.io/)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-media"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media)

<a name="entry-csharp-using-microsoft-xna-framework-media-using-microsoftxnaframeworkmedia"></a>
## `using Microsoft.Xna.Framework.Media;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-media-scopo"></a>
### Scopo

Riproduzione multimediale e stati di brani e video.

Tipo rappresentativo `MediaState`.

<a name="entry-csharp-using-microsoft-xna-framework-media-quando-usarlo"></a>
### Quando usarlo

Aggiorna un indicatore secondo lo stato di riproduzione. L’esempio rappresenta una pausa.

<a name="entry-csharp-using-microsoft-xna-framework-media-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using Microsoft.Xna.Framework.Media;`
- Client grafico, Sessione in background, Editor offline
- Assembly `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-media-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using Microsoft.Xna.Framework.Media;

System.Console.WriteLine(typeof(MediaState).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-media-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using Microsoft.Xna.Framework.Media;

MediaState state = MediaState.Paused;
Console.WriteLine(state == MediaState.Playing ? "Playing" : "Idle");
```

<a name="entry-csharp-using-microsoft-xna-framework-media-argomenti-correlati"></a>
### Argomenti correlati

- [FNA](https://fna-xna.github.io/)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-storage"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage)

<a name="entry-csharp-using-microsoft-xna-framework-storage-using-microsoftxnaframeworkstorage"></a>
## `using Microsoft.Xna.Framework.Storage;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-storage-scopo"></a>
### Scopo

Dispositivi di archiviazione e contenitori di salvataggio compatibili con XNA.

Tipo rappresentativo `StorageContainer`.

<a name="entry-csharp-using-microsoft-xna-framework-storage-quando-usarlo"></a>
### Quando usarlo

Individua l’API di salvataggio di un’applicazione migrata. L’accesso ai dati richiede un contenitore inizializzato.

<a name="entry-csharp-using-microsoft-xna-framework-storage-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using Microsoft.Xna.Framework.Storage;`
- Client grafico, Sessione in background, Editor offline
- Assembly `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-storage-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using Microsoft.Xna.Framework.Storage;

System.Console.WriteLine(typeof(StorageContainer).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-storage-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using Microsoft.Xna.Framework.Storage;

Console.WriteLine(typeof(StorageContainer).FullName);
```

<a name="entry-csharp-using-microsoft-xna-framework-storage-argomenti-correlati"></a>
### Argomenti correlati

- [FNA](https://fna-xna.github.io/)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework)

<a name="entry-csharp-using-microsoft-xna-framework-using-microsoftxnaframework"></a>
## `using Microsoft.Xna.Framework;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-scopo"></a>
### Scopo

Geometria, colori e tipi matematici compatibili con XNA in FNA.

Tipo rappresentativo `Vector2`.

<a name="entry-csharp-using-microsoft-xna-framework-quando-usarlo"></a>
### Quando usarlo

Calcola una distanza bidimensionale con Vector2 in una mappa o in un layout.

<a name="entry-csharp-using-microsoft-xna-framework-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using Microsoft.Xna.Framework;`
- Client grafico, Sessione in background, Editor offline
- Assembly `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using Microsoft.Xna.Framework;

System.Console.WriteLine(typeof(Vector2).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using Microsoft.Xna.Framework;

Console.WriteLine(Vector2.Distance(new Vector2(0, 0), new Vector2(3, 4)));
```

<a name="entry-csharp-using-microsoft-xna-framework-argomenti-correlati"></a>
### Argomenti correlati

- [FNA](https://fna-xna.github.io/)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-sdl2"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2)

<a name="entry-csharp-using-sdl2-using-sdl2"></a>
## `using SDL2;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-sdl2-scopo"></a>
### Scopo

Espone l’interfaccia nativa di SDL 2 usata dal componente per il rendering e la gestione dell’input.

Tipo rappresentativo `SDL`.

<a name="entry-csharp-using-sdl2-quando-usarlo"></a>
### Quando usarlo

Controlla il binding `SDL` di SDL 2 in un test del client grafico che deve identificare il provider nativo di finestre e input.

<a name="entry-csharp-using-sdl2-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using SDL2;`
- Client grafico, Sessione in background, Editor offline
- Assembly `FNA.dll`

<a name="entry-csharp-using-sdl2-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using SDL2;

System.Console.WriteLine(typeof(SDL).Name);
```

<a name="entry-csharp-using-sdl2-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using SDL2;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

<a name="entry-csharp-using-sdl2-argomenti-correlati"></a>
### Argomenti correlati

- [FNA](https://fna-xna.github.io/)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-sdl3"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3)

<a name="entry-csharp-using-sdl3-using-sdl3"></a>
## `using SDL3;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-sdl3-scopo"></a>
### Scopo

Espone l’interfaccia nativa di SDL 3 per un componente supportato di grafica e gestione dell’input.

Tipo rappresentativo `SDL`.

<a name="entry-csharp-using-sdl3-quando-usarlo"></a>
### Quando usarlo

Controlla il binding `SDL` di SDL 3 per convalidare la configurazione del provider del client e la compatibilità della libreria nativa.

<a name="entry-csharp-using-sdl3-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using SDL3;`
- Client grafico, Sessione in background, Editor offline
- Assembly `FNA.dll`

<a name="entry-csharp-using-sdl3-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using SDL3;

System.Console.WriteLine(typeof(SDL).Name);
```

<a name="entry-csharp-using-sdl3-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using SDL3;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

<a name="entry-csharp-using-sdl3-argomenti-correlati"></a>
### Argomenti correlati

- [FNA](https://fna-xna.github.io/)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-stbrectpacksharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp)

<a name="entry-csharp-using-stbrectpacksharp-using-stbrectpacksharp"></a>
## `using StbRectPackSharp;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-stbrectpacksharp-scopo"></a>
### Scopo

Fornisce componenti per disporre rettangoli negli atlanti di texture.

Tipo rappresentativo `Packer`.

<a name="entry-csharp-using-stbrectpacksharp-quando-usarlo"></a>
### Quando usarlo

Usa `Packer` nel rendering per assegnare aree rettangolari a più sprite piccoli in un atlante condiviso.

<a name="entry-csharp-using-stbrectpacksharp-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using StbRectPackSharp;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.Utility.dll`

<a name="entry-csharp-using-stbrectpacksharp-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using StbRectPackSharp;

System.Console.WriteLine(typeof(Packer).Name);
```

<a name="entry-csharp-using-stbrectpacksharp-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using StbRectPackSharp;
using System;

Console.WriteLine(typeof(Packer).Assembly.GetName().Name);
```

<a name="entry-csharp-using-stbrectpacksharp-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-stbtexteditsharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp)

<a name="entry-csharp-using-stbtexteditsharp-using-stbtexteditsharp"></a>
## `using StbTextEditSharp;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-stbtexteditsharp-scopo"></a>
### Scopo

Fornisce componenti per lo stato di modifica, il cursore, la selezione e l’annullamento nei controlli di testo.

Tipo rappresentativo `TextEdit`.

<a name="entry-csharp-using-stbtexteditsharp-quando-usarlo"></a>
### Quando usarlo

Usa `TextEdit` in un campo personalizzato per gestire il cursore, la selezione e l’annullamento separatamente dal rendering.

<a name="entry-csharp-using-stbtexteditsharp-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using StbTextEditSharp;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.Utility.dll`

<a name="entry-csharp-using-stbtexteditsharp-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using StbTextEditSharp;

System.Console.WriteLine(typeof(TextEdit).Name);
```

<a name="entry-csharp-using-stbtexteditsharp-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using StbTextEditSharp;
using System;

Console.WriteLine(typeof(TextEdit).Assembly.GetName().Name);
```

<a name="entry-csharp-using-stbtexteditsharp-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-buffers-binary"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary)

<a name="entry-csharp-using-system-buffers-binary-using-systembuffersbinary"></a>
## `using System.Buffers.Binary;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-buffers-binary-scopo"></a>
### Scopo

Lettura e scrittura di valori con ordine dei byte esplicito.

Tipo rappresentativo `BinaryPrimitives`.

<a name="entry-csharp-using-system-buffers-binary-quando-usarlo"></a>
### Quando usarlo

Decodifica un campo dell’intestazione secondo il formato.

<a name="entry-csharp-using-system-buffers-binary-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Buffers.Binary;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Memory.dll`, `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-buffers-binary-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Buffers.Binary;

System.Console.WriteLine(typeof(BinaryPrimitives).Name);
```

<a name="entry-csharp-using-system-buffers-binary-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Buffers.Binary;

byte[] field = [0x01, 0x2C];
Console.WriteLine(BinaryPrimitives.ReadUInt16BigEndian(field));
```

<a name="entry-csharp-using-system-buffers-binary-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Buffers.Binary](https://learn.microsoft.com/dotnet/api/system.buffers.binary?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers.binary?view=net-10.0`


<a name="entry-csharp-using-system-buffers-text"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text)

<a name="entry-csharp-using-system-buffers-text-using-systembufferstext"></a>
## `using System.Buffers.Text;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-buffers-text-scopo"></a>
### Scopo

Analisi e formattazione in buffer UTF-8.

Tipo rappresentativo `Utf8Parser`.

<a name="entry-csharp-using-system-buffers-text-quando-usarlo"></a>
### Quando usarlo

Estrai il numero iniziale e riprendi dal conteggio di byte consumati.

<a name="entry-csharp-using-system-buffers-text-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Buffers.Text;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-buffers-text-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Buffers.Text;

System.Console.WriteLine(typeof(Utf8Parser).Name);
```

<a name="entry-csharp-using-system-buffers-text-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Buffers.Text;

if (Utf8Parser.TryParse("42,iron"u8, out int amount, out int consumed))
    Console.WriteLine($"{amount} ({consumed} bytes)");
```

<a name="entry-csharp-using-system-buffers-text-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Buffers.Text](https://learn.microsoft.com/dotnet/api/system.buffers.text?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers.text?view=net-10.0`


<a name="entry-csharp-using-system-buffers"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers)

<a name="entry-csharp-using-system-buffers-using-systembuffers"></a>
## `using System.Buffers;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-buffers-scopo"></a>
### Scopo

Pool di buffer e astrazioni della memoria.

Tipo rappresentativo `ArrayPool<T>`.

<a name="entry-csharp-using-system-buffers-quando-usarlo"></a>
### Quando usarlo

Prendi in prestito un array temporaneo e restituiscilo nel blocco finally.

<a name="entry-csharp-using-system-buffers-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Buffers;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Memory.dll`, `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-buffers-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Buffers;

System.Console.WriteLine(typeof(ArrayPool<int>).Name);
```

<a name="entry-csharp-using-system-buffers-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Buffers;

byte[] buffer = ArrayPool<byte>.Shared.Rent(16);
try { buffer[0] = 42; Console.WriteLine(buffer[0]); }
finally { ArrayPool<byte>.Shared.Return(buffer); }
```

<a name="entry-csharp-using-system-buffers-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Buffers](https://learn.microsoft.com/dotnet/api/system.buffers?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers?view=net-10.0`


<a name="entry-csharp-using-system-codedom-compiler"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler)

<a name="entry-csharp-using-system-codedom-compiler-using-systemcodedomcompiler"></a>
## `using System.CodeDom.Compiler;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-codedom-compiler-scopo"></a>
### Scopo

Metadati e strumenti per generatori di sorgente. GeneratedCodeAttribute fa parte del runtime.

Tipo rappresentativo `GeneratedCodeAttribute`.

<a name="entry-csharp-using-system-codedom-compiler-quando-usarlo"></a>
### Quando usarlo

Contrassegna le dichiarazioni generate con nome e versione dello strumento.

<a name="entry-csharp-using-system-codedom-compiler-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.CodeDom.Compiler;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.CodeDom.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-codedom-compiler-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.CodeDom.Compiler;

System.Console.WriteLine(typeof(GeneratedCodeAttribute).Name);
```

<a name="entry-csharp-using-system-codedom-compiler-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.CodeDom.Compiler;

var origin = new GeneratedCodeAttribute("ExampleGenerator", "1.0");
Console.WriteLine(origin.Tool);
```

<a name="entry-csharp-using-system-codedom-compiler-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.CodeDom.Compiler](https://learn.microsoft.com/dotnet/api/system.codedom.compiler?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.codedom.compiler?view=net-10.0`


<a name="entry-csharp-using-system-codedom"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom)

<a name="entry-csharp-using-system-codedom-using-systemcodedom"></a>
## `using System.CodeDom;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-codedom-scopo"></a>
### Scopo

Tipi per rappresentare codice come albero di oggetti.

Tipo rappresentativo `CodeTypeDeclaration`.

<a name="entry-csharp-using-system-codedom-quando-usarlo"></a>
### Quando usarlo

Descrivi una classe e i suoi membri prima di generare il sorgente in una pipeline CodeDOM esistente. Richiede System.CodeDom.

<a name="entry-csharp-using-system-codedom-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.CodeDom;`
- Assembly `System.CodeDom.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.CodeDom.dll`

<a name="entry-csharp-using-system-codedom-esempio-breve--cs"></a>
### Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.CodeDom;

System.Console.WriteLine(typeof(CodeTypeDeclaration).Name);
```

<a name="entry-csharp-using-system-codedom-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.CodeDom;

var model = new CodeTypeDeclaration("LootSummary");
model.Members.Add(new CodeMemberField(typeof(int), "Count"));
Console.WriteLine(model.Members.Count);
```

<a name="entry-csharp-using-system-codedom-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.CodeDom](https://learn.microsoft.com/dotnet/api/system.codedom?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.codedom?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-collections-concurrent"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent)

<a name="entry-csharp-using-system-collections-concurrent-using-systemcollectionsconcurrent"></a>
## `using System.Collections.Concurrent;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-concurrent-scopo"></a>
### Scopo

Raccolte sicure per operazioni simultanee.

Tipo rappresentativo `ConcurrentQueue<T>`.

<a name="entry-csharp-using-system-collections-concurrent-quando-usarlo"></a>
### Quando usarlo

Trasmetti messaggi tra attività tramite ConcurrentQueue.

<a name="entry-csharp-using-system-collections-concurrent-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Collections.Concurrent;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Collections.Concurrent.dll`, `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Collections.Concurrent.dll`, `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-collections-concurrent-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Collections.Concurrent;

System.Console.WriteLine(typeof(ConcurrentQueue<int>).Name);
```

<a name="entry-csharp-using-system-collections-concurrent-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Collections.Concurrent;

var queue = new ConcurrentQueue<string>();
queue.Enqueue("Inventory refreshed");
if (queue.TryDequeue(out var message)) Console.WriteLine(message);
```

<a name="entry-csharp-using-system-collections-concurrent-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Collections.Concurrent](https://learn.microsoft.com/dotnet/api/system.collections.concurrent?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.concurrent?view=net-10.0`


<a name="entry-csharp-using-system-collections-frozen"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen)

<a name="entry-csharp-using-system-collections-frozen-using-systemcollectionsfrozen"></a>
## `using System.Collections.Frozen;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-frozen-scopo"></a>
### Scopo

Raccolte in sola lettura ottimizzate per le ricerche dopo la creazione.

Tipo rappresentativo `FrozenDictionary<TKey,TValue>`.

<a name="entry-csharp-using-system-collections-frozen-quando-usarlo"></a>
### Quando usarlo

Costruisci una sola volta un catalogo consultato spesso.

<a name="entry-csharp-using-system-collections-frozen-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Collections.Frozen;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Collections.Immutable.dll`

<a name="entry-csharp-using-system-collections-frozen-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Collections.Frozen;

System.Console.WriteLine(typeof(FrozenDictionary<string,int>).Name);
```

<a name="entry-csharp-using-system-collections-frozen-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Collections.Frozen;
using System.Collections.Generic;

var items = new Dictionary<int, string> { [42] = "iron" }.ToFrozenDictionary();
Console.WriteLine(items[42]);
```

<a name="entry-csharp-using-system-collections-frozen-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Collections.Frozen](https://learn.microsoft.com/dotnet/api/system.collections.frozen?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.frozen?view=net-10.0`


<a name="entry-csharp-using-system-collections-immutable"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable)

<a name="entry-csharp-using-system-collections-immutable-using-systemcollectionsimmutable"></a>
## `using System.Collections.Immutable;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-immutable-scopo"></a>
### Scopo

Raccolte immutabili che producono una versione nuova a ogni modifica.

Tipo rappresentativo `ImmutableArray<T>`.

<a name="entry-csharp-using-system-collections-immutable-quando-usarlo"></a>
### Quando usarlo

Mantieni la precedente istantanea dell’inventario mentre prepari la successiva.

<a name="entry-csharp-using-system-collections-immutable-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Collections.Immutable;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Collections.Immutable.dll`

<a name="entry-csharp-using-system-collections-immutable-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Collections.Immutable;

System.Console.WriteLine(typeof(ImmutableArray<int>).Name);
```

<a name="entry-csharp-using-system-collections-immutable-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Collections.Immutable;

var before = ImmutableArray.Create(12, 18);
var after = before.Add(25);
Console.WriteLine($"{before.Length} -> {after.Length}");
```

<a name="entry-csharp-using-system-collections-immutable-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Collections.Immutable](https://learn.microsoft.com/dotnet/api/system.collections.immutable?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable?view=net-10.0`


<a name="entry-csharp-using-system-collections-objectmodel"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel)

<a name="entry-csharp-using-system-collections-objectmodel-using-systemcollectionsobjectmodel"></a>
## `using System.Collections.ObjectModel;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-objectmodel-scopo"></a>
### Scopo

Wrapper di raccolte con notifiche sulle modifiche.

Tipo rappresentativo `ObservableCollection<T>`.

<a name="entry-csharp-using-system-collections-objectmodel-quando-usarlo"></a>
### Quando usarlo

Aggiorna un elenco dell’interfaccia quando viene aggiunto un elemento.

<a name="entry-csharp-using-system-collections-objectmodel-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Collections.ObjectModel;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.ObjectModel.dll`, `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-collections-objectmodel-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Collections.ObjectModel;

System.Console.WriteLine(typeof(ObservableCollection<int>).Name);
```

<a name="entry-csharp-using-system-collections-objectmodel-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Collections.ObjectModel;

var lines = new ObservableCollection<string>();
lines.CollectionChanged += (_, change) => Console.WriteLine(change.Action);
lines.Add("Ready");
```

<a name="entry-csharp-using-system-collections-objectmodel-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Collections.ObjectModel](https://learn.microsoft.com/dotnet/api/system.collections.objectmodel?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.objectmodel?view=net-10.0`


<a name="entry-csharp-using-system-collections-specialized"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized)

<a name="entry-csharp-using-system-collections-specialized-using-systemcollectionsspecialized"></a>
## `using System.Collections.Specialized;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-specialized-scopo"></a>
### Scopo

Elenchi specializzati e raccolte chiave-valore.

Tipo rappresentativo `NameValueCollection`.

<a name="entry-csharp-using-system-collections-specialized-quando-usarlo"></a>
### Quando usarlo

Leggi più valori di una chiave storica con NameValueCollection.

<a name="entry-csharp-using-system-collections-specialized-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Collections.Specialized;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Collections.NonGeneric.dll`, `System.Collections.Specialized.dll`, `System.ObjectModel.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Collections.NonGeneric.dll`, `System.Collections.Specialized.dll`, `System.ObjectModel.dll`

<a name="entry-csharp-using-system-collections-specialized-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Collections.Specialized;

System.Console.WriteLine(typeof(NameValueCollection).Name);
```

<a name="entry-csharp-using-system-collections-specialized-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Collections.Specialized;

var options = new NameValueCollection();
options.Add("filter", "ore");
options.Add("filter", "wood");
Console.WriteLine(string.Join(", ", options.GetValues("filter")!));
```

<a name="entry-csharp-using-system-collections-specialized-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Collections.Specialized](https://learn.microsoft.com/dotnet/api/system.collections.specialized?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.specialized?view=net-10.0`


<a name="entry-csharp-using-system-collections"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections)

<a name="entry-csharp-using-system-collections-using-systemcollections"></a>
## `using System.Collections;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-scopo"></a>
### Scopo

Interfacce e contenitori di raccolte non generiche.

Tipo rappresentativo `ArrayList`.

<a name="entry-csharp-using-system-collections-quando-usarlo"></a>
### Quando usarlo

Adatta un’API precedente che accetta IList e restituisce gli elementi come object.

<a name="entry-csharp-using-system-collections-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Collections;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Collections.NonGeneric.dll`, `System.Collections.dll`, `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Collections.NonGeneric.dll`, `System.Collections.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-collections-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Collections;

System.Console.WriteLine(typeof(ArrayList).Name);
```

<a name="entry-csharp-using-system-collections-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Collections;

IList oldList = new ArrayList { "iron", "copper" };
Console.WriteLine(oldList.Count);
```

<a name="entry-csharp-using-system-collections-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Collections](https://learn.microsoft.com/dotnet/api/system.collections?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections?view=net-10.0`


<a name="entry-csharp-using-system-componentmodel-dataannotations-schema"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema)

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-using-systemcomponentmodeldataannotationsschema"></a>
## `using System.ComponentModel.DataAnnotations.Schema;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-scopo"></a>
### Scopo

Metadati per mappare membri del modello su schemi e colonne del database.

Tipo rappresentativo `ColumnAttribute`.

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-quando-usarlo"></a>
### Quando usarlo

Dichiara il nome di una colonna esistente se il mapper relazionale supporta l’attributo.

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.ComponentModel.DataAnnotations.Schema;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.ComponentModel.Annotations.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.ComponentModel.Annotations.dll`

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.ComponentModel.DataAnnotations.Schema;

System.Console.WriteLine(typeof(ColumnAttribute).Name);
```

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.ComponentModel.DataAnnotations.Schema;

var mapping = new ColumnAttribute("quantity");
Console.WriteLine(mapping.Name);
```

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.ComponentModel.DataAnnotations.Schema](https://learn.microsoft.com/dotnet/api/system.componentmodel.dataannotations.schema?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.schema?view=net-10.0`


<a name="entry-csharp-using-system-componentmodel-dataannotations"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations)

<a name="entry-csharp-using-system-componentmodel-dataannotations-using-systemcomponentmodeldataannotations"></a>
## `using System.ComponentModel.DataAnnotations;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-componentmodel-dataannotations-scopo"></a>
### Scopo

Regole di convalida dichiarative e metadati di visualizzazione.

Tipo rappresentativo `RangeAttribute`.

<a name="entry-csharp-using-system-componentmodel-dataannotations-quando-usarlo"></a>
### Quando usarlo

Controlla i limiti di un intervallo prima di applicare le impostazioni.

<a name="entry-csharp-using-system-componentmodel-dataannotations-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.ComponentModel.DataAnnotations;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.ComponentModel.Annotations.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.ComponentModel.Annotations.dll`

<a name="entry-csharp-using-system-componentmodel-dataannotations-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.ComponentModel.DataAnnotations;

System.Console.WriteLine(typeof(RangeAttribute).Name);
```

<a name="entry-csharp-using-system-componentmodel-dataannotations-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.ComponentModel.DataAnnotations;

var allowed = new RangeAttribute(1, 60);
Console.WriteLine(allowed.IsValid(30));
```

<a name="entry-csharp-using-system-componentmodel-dataannotations-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.ComponentModel.DataAnnotations](https://learn.microsoft.com/dotnet/api/system.componentmodel.dataannotations?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations?view=net-10.0`


<a name="entry-csharp-using-system-componentmodel-design-serialization"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization)

<a name="entry-csharp-using-system-componentmodel-design-serialization-using-systemcomponentmodeldesignserialization"></a>
## `using System.ComponentModel.Design.Serialization;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-componentmodel-design-serialization-scopo"></a>
### Scopo

Descrizioni per ricostruire i valori dei componenti in fase di progettazione.

Tipo rappresentativo `InstanceDescriptor`.

<a name="entry-csharp-using-system-componentmodel-design-serialization-quando-usarlo"></a>
### Quando usarlo

Definisci come ricreare un TimeSpan per un serializzatore di progettazione o un esportatore di proprietà.

<a name="entry-csharp-using-system-componentmodel-design-serialization-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.ComponentModel.Design.Serialization;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`

<a name="entry-csharp-using-system-componentmodel-design-serialization-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.ComponentModel.Design.Serialization;

System.Console.WriteLine(typeof(InstanceDescriptor).Name);
```

<a name="entry-csharp-using-system-componentmodel-design-serialization-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.ComponentModel.Design.Serialization;

var ctor = typeof(TimeSpan).GetConstructor(new[] { typeof(long) })!;
var recipe = new InstanceDescriptor(ctor, new object[] { TimeSpan.TicksPerSecond });
Console.WriteLine(recipe.Invoke());
```

<a name="entry-csharp-using-system-componentmodel-design-serialization-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.ComponentModel.Design.Serialization](https://learn.microsoft.com/dotnet/api/system.componentmodel.design.serialization?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.design.serialization?view=net-10.0`


<a name="entry-csharp-using-system-componentmodel-design"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design)

<a name="entry-csharp-using-system-componentmodel-design-using-systemcomponentmodeldesign"></a>
## `using System.ComponentModel.Design;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-componentmodel-design-scopo"></a>
### Scopo

Servizi e punti di estensione dei progettisti di componenti.

Tipo rappresentativo `ServiceContainer`.

<a name="entry-csharp-using-system-componentmodel-design-quando-usarlo"></a>
### Quando usarlo

Fornisci un servizio di progettazione in un contenitore rilasciato con l’editor.

<a name="entry-csharp-using-system-componentmodel-design-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.ComponentModel.Design;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.ComponentModel.TypeConverter.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.ComponentModel.TypeConverter.dll`

<a name="entry-csharp-using-system-componentmodel-design-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.ComponentModel.Design;

System.Console.WriteLine(typeof(ServiceContainer).Name);
```

<a name="entry-csharp-using-system-componentmodel-design-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.ComponentModel.Design;

using var services = new ServiceContainer();
services.AddService(typeof(System.Globalization.CultureInfo),
    System.Globalization.CultureInfo.InvariantCulture);
Console.WriteLine(services.GetService(typeof(System.Globalization.CultureInfo)) is not null);
```

<a name="entry-csharp-using-system-componentmodel-design-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.ComponentModel.Design](https://learn.microsoft.com/dotnet/api/system.componentmodel.design?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.design?view=net-10.0`


<a name="entry-csharp-using-system-componentmodel"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel)

<a name="entry-csharp-using-system-componentmodel-using-systemcomponentmodel"></a>
## `using System.ComponentModel;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-componentmodel-scopo"></a>
### Scopo

Componenti, descrittori di proprietà e convertitori.

Tipo rappresentativo `TypeDescriptor`.

<a name="entry-csharp-using-system-componentmodel-quando-usarlo"></a>
### Quando usarlo

Converti un’impostazione con il convertitore registrato e una cultura esplicita.

<a name="entry-csharp-using-system-componentmodel-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.ComponentModel;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.ComponentModel.EventBasedAsync.dll`, `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.ObjectModel.dll`, `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `Microsoft.Win32.Primitives.dll`, `System.ComponentModel.EventBasedAsync.dll`, `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-componentmodel-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.ComponentModel;

System.Console.WriteLine(typeof(TypeDescriptor).Name);
```

<a name="entry-csharp-using-system-componentmodel-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.ComponentModel;

var converter = TypeDescriptor.GetConverter(typeof(int));
Console.WriteLine(converter.ConvertFromInvariantString("42"));
```

<a name="entry-csharp-using-system-componentmodel-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.ComponentModel](https://learn.microsoft.com/dotnet/api/system.componentmodel?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel?view=net-10.0`


<a name="entry-csharp-using-system-configuration-assemblies"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies)

<a name="entry-csharp-using-system-configuration-assemblies-using-systemconfigurationassemblies"></a>
## `using System.Configuration.Assemblies;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-configuration-assemblies-scopo"></a>
### Scopo

Identificatori storici di hash e compatibilità degli assembly.

Tipo rappresentativo `AssemblyHashAlgorithm`.

<a name="entry-csharp-using-system-configuration-assemblies-quando-usarlo"></a>
### Quando usarlo

Controlla i nomi registrati nei metadati di un pacchetto precedente.

<a name="entry-csharp-using-system-configuration-assemblies-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Configuration.Assemblies;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-configuration-assemblies-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Configuration.Assemblies;

System.Console.WriteLine(typeof(AssemblyHashAlgorithm).Name);
```

<a name="entry-csharp-using-system-configuration-assemblies-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Configuration.Assemblies;

Console.WriteLine(string.Join(", ", Enum.GetNames<AssemblyHashAlgorithm>()));
```

<a name="entry-csharp-using-system-configuration-assemblies-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Configuration.Assemblies](https://learn.microsoft.com/dotnet/api/system.configuration.assemblies?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.assemblies?view=net-10.0`


<a name="entry-csharp-using-system-configuration-internal"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal)

<a name="entry-csharp-using-system-configuration-internal-using-systemconfigurationinternal"></a>
## `using System.Configuration.Internal;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-configuration-internal-scopo"></a>
### Scopo

Contratti di integrazione degli host di System.Configuration.

Tipo rappresentativo `IConfigErrorInfo`.

<a name="entry-csharp-using-system-configuration-internal-quando-usarlo"></a>
### Quando usarlo

Identifica per tipo l’interfaccia che fornisce le informazioni sugli errori in un host precedente.

<a name="entry-csharp-using-system-configuration-internal-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.Configuration.Internal;`
- Assembly `System.Configuration.ConfigurationManager.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Configuration.ConfigurationManager.dll`

<a name="entry-csharp-using-system-configuration-internal-esempio-breve--cs"></a>
### Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.Configuration.Internal;

System.Console.WriteLine(typeof(IConfigErrorInfo).Name);
```

<a name="entry-csharp-using-system-configuration-internal-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Configuration.Internal;

Console.WriteLine(typeof(IConfigErrorInfo).IsInterface);
```

<a name="entry-csharp-using-system-configuration-internal-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Configuration.Internal](https://learn.microsoft.com/dotnet/api/system.configuration.internal?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.internal?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-configuration-provider"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider)

<a name="entry-csharp-using-system-configuration-provider-using-systemconfigurationprovider"></a>
## `using System.Configuration.Provider;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-configuration-provider-scopo"></a>
### Scopo

Tipi precedenti per estendere i registri dei provider di configurazione.

Tipo rappresentativo `ProviderCollection`.

<a name="entry-csharp-using-system-configuration-provider-quando-usarlo"></a>
### Quando usarlo

Crea un registro di provider denominati in un’applicazione .NET esistente.

<a name="entry-csharp-using-system-configuration-provider-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.Configuration.Provider;`
- Assembly `System.Configuration.ConfigurationManager.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Configuration.ConfigurationManager.dll`

<a name="entry-csharp-using-system-configuration-provider-esempio-breve--cs"></a>
### Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.Configuration.Provider;

System.Console.WriteLine(typeof(ProviderCollection).Name);
```

<a name="entry-csharp-using-system-configuration-provider-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Configuration.Provider;

var entries = new ProviderCollection();
Console.WriteLine(entries.Count);
```

<a name="entry-csharp-using-system-configuration-provider-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Configuration.Provider](https://learn.microsoft.com/dotnet/api/system.configuration.provider?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.provider?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-configuration"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration)

<a name="entry-csharp-using-system-configuration-using-systemconfiguration"></a>
## `using System.Configuration;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-configuration-scopo"></a>
### Scopo

Tipi di compatibilità per le sezioni di configurazione XML.

Tipo rappresentativo `AppSettingsSection`.

<a name="entry-csharp-using-system-configuration-quando-usarlo"></a>
### Quando usarlo

Mantieni il codice che lavora con sezioni app.config. Aggiungi System.Configuration.ConfigurationManager se richiesto dalla destinazione.

<a name="entry-csharp-using-system-configuration-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.Configuration;`
- Assembly `System.Configuration.ConfigurationManager.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Configuration.ConfigurationManager.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-configuration-esempio-breve--cs"></a>
### Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.Configuration;

System.Console.WriteLine(typeof(AppSettingsSection).Name);
```

<a name="entry-csharp-using-system-configuration-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Configuration;

var section = new AppSettingsSection();
section.Settings.Add("interval", "15");
Console.WriteLine(section.Settings["interval"].Value);
```

<a name="entry-csharp-using-system-configuration-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Configuration](https://learn.microsoft.com/dotnet/api/system.configuration?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-data-common"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common)

<a name="entry-csharp-using-system-data-common-using-systemdatacommon"></a>
## `using System.Data.Common;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-common-scopo"></a>
### Scopo

Classi di base e utilità ADO.NET indipendenti dal provider.

Tipo rappresentativo `DbConnectionStringBuilder`.

<a name="entry-csharp-using-system-data-common-quando-usarlo"></a>
### Quando usarlo

Crea opzioni di connessione con nome tramite un builder. L’esempio gestisce soltanto le impostazioni.

<a name="entry-csharp-using-system-data-common-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Data.Common;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Data.Common.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Data.Common.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-data-common-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Data.Common;

System.Console.WriteLine(typeof(DbConnectionStringBuilder).Name);
```

<a name="entry-csharp-using-system-data-common-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Data.Common;

var options = new DbConnectionStringBuilder { ["Application Name"] = "Loot report" };
Console.WriteLine(options.ConnectionString);
```

<a name="entry-csharp-using-system-data-common-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Data.Common](https://learn.microsoft.com/dotnet/api/system.data.common?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.common?view=net-10.0`


<a name="entry-csharp-using-system-data-odbc"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc)

<a name="entry-csharp-using-system-data-odbc-using-systemdataodbc"></a>
## `using System.Data.Odbc;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-odbc-scopo"></a>
### Scopo

Provider ADO.NET per origini dati configurate tramite ODBC.

Tipo rappresentativo `OdbcParameter`.

<a name="entry-csharp-using-system-data-odbc-quando-usarlo"></a>
### Quando usarlo

Usa un parametro tipizzato in un’applicazione con il pacchetto ODBC e un driver adatto.

<a name="entry-csharp-using-system-data-odbc-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.Data.Odbc;`
- Assembly `System.Data.Odbc.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Data.Odbc.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-data-odbc-esempio-breve--cs"></a>
### Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.Data.Odbc;

System.Console.WriteLine(typeof(OdbcParameter).Name);
```

<a name="entry-csharp-using-system-data-odbc-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Data.Odbc;

var quantity = new OdbcParameter("quantity", OdbcType.Int) { Value = 42 };
Console.WriteLine(quantity.OdbcType);
```

<a name="entry-csharp-using-system-data-odbc-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Data.Odbc](https://learn.microsoft.com/dotnet/api/system.data.odbc?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.odbc?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-data-oledb"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-data-oledb) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb)

<a name="entry-csharp-using-system-data-oledb-using-systemdataoledb"></a>
## `using System.Data.OleDb;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-oledb-scopo"></a>
### Scopo

Tipi ADO.NET per provider Windows OLE DB esistenti.

Tipo rappresentativo `OleDbType`.

<a name="entry-csharp-using-system-data-oledb-quando-usarlo"></a>
### Quando usarlo

Scegli il tipo di colonna OLE DB in uno strumento che legge un database Access locale. Aggiungi il provider.

<a name="entry-csharp-using-system-data-oledb-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.Data.OleDb;`
- Assembly `System.Data.OleDb.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Data.OleDb.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-data-oledb-esempio-breve--cs"></a>
### Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.Data.OleDb;

System.Console.WriteLine(typeof(OleDbType).Name);
```

<a name="entry-csharp-using-system-data-oledb-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Data.OleDb;

OleDbType quantity = OleDbType.Integer;
Console.WriteLine(quantity);
```

<a name="entry-csharp-using-system-data-oledb-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Data.OleDb](https://learn.microsoft.com/dotnet/api/system.data.oledb?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.oledb?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-data-sql"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sql) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sql) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql)

<a name="entry-csharp-using-system-data-sql-using-systemdatasql"></a>
## `using System.Data.Sql;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-sql-scopo"></a>
### Scopo

Metadati storici delle richieste di notifica dei comandi SQL.

Tipo rappresentativo `SqlNotificationRequest`.

<a name="entry-csharp-using-system-data-sql-quando-usarlo"></a>
### Quando usarlo

Controlla la richiesta di un’integrazione SQL Server esistente prima di associarla a un comando.

<a name="entry-csharp-using-system-data-sql-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.Data.Sql;`
- Assembly `System.Data.SqlClient.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Data.SqlClient.dll`

<a name="entry-csharp-using-system-data-sql-esempio-breve--cs"></a>
### Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.Data.Sql;

System.Console.WriteLine(typeof(SqlNotificationRequest).Name);
```

<a name="entry-csharp-using-system-data-sql-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Data.Sql;

var request = new SqlNotificationRequest { Timeout = 30 };
Console.WriteLine(request.Timeout);
```

<a name="entry-csharp-using-system-data-sql-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Data.Sql](https://learn.microsoft.com/dotnet/api/system.data.sql?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sql?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-data-sqlclient"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sqlclient) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sqlclient) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient)

<a name="entry-csharp-using-system-data-sqlclient-using-systemdatasqlclient"></a>
## `using System.Data.SqlClient;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-sqlclient-scopo"></a>
### Scopo

Provider ADO.NET precedente per SQL Server.

Tipo rappresentativo `SqlConnectionStringBuilder`.

<a name="entry-csharp-using-system-data-sqlclient-quando-usarlo"></a>
### Quando usarlo

In un progetto System.Data.SqlClient esistente, usa il builder per verificare i nomi delle opzioni del provider.

<a name="entry-csharp-using-system-data-sqlclient-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.Data.SqlClient;`
- Assembly `System.Data.SqlClient.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Data.SqlClient.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-data-sqlclient-esempio-breve--cs"></a>
### Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.Data.SqlClient;

System.Console.WriteLine(typeof(SqlConnectionStringBuilder).Name);
```

<a name="entry-csharp-using-system-data-sqlclient-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Data.SqlClient;

var profile = new SqlConnectionStringBuilder { InitialCatalog = "Inventory", ConnectTimeout = 5 };
Console.WriteLine(profile.ConnectTimeout);
```

<a name="entry-csharp-using-system-data-sqlclient-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Data.SqlClient](https://learn.microsoft.com/dotnet/api/system.data.sqlclient?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sqlclient?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-data-sqltypes"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sqltypes) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sqltypes) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes)

<a name="entry-csharp-using-system-data-sqltypes-using-systemdatasqltypes"></a>
## `using System.Data.SqlTypes;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-sqltypes-scopo"></a>
### Scopo

Tipi scalari compatibili con SQL, come interi e decimali nullable.

Tipo rappresentativo `SqlInt32`.

<a name="entry-csharp-using-system-data-sqltypes-quando-usarlo"></a>
### Quando usarlo

Distingui SQL NULL da uno zero numerico nell’elaborazione dei risultati.

<a name="entry-csharp-using-system-data-sqltypes-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Data.SqlTypes;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Data.Common.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Data.Common.dll`, `System.Data.SqlClient.dll`

<a name="entry-csharp-using-system-data-sqltypes-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Data.SqlTypes;

System.Console.WriteLine(typeof(SqlInt32).Name);
```

<a name="entry-csharp-using-system-data-sqltypes-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Data.SqlTypes;

SqlInt32 quantity = SqlInt32.Null;
Console.WriteLine(quantity.IsNull ? "Missing" : quantity.Value.ToString());
```

<a name="entry-csharp-using-system-data-sqltypes-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Data.SqlTypes](https://learn.microsoft.com/dotnet/api/system.data.sqltypes?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sqltypes?view=net-10.0`


<a name="entry-csharp-using-system-data"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-data) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-data) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data)

<a name="entry-csharp-using-system-data-using-systemdata"></a>
## `using System.Data;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-scopo"></a>
### Scopo

Tabelle relazionali, set di dati in memoria ed enumerazioni correlate.

Tipo rappresentativo `DataTable`.

<a name="entry-csharp-using-system-data-quando-usarlo"></a>
### Quando usarlo

Raccogli i risultati tabellari durante la preparazione di un rapporto o di un’esportazione.

<a name="entry-csharp-using-system-data-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Data;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Data.Common.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Data.Common.dll`, `System.Data.SqlClient.dll`

<a name="entry-csharp-using-system-data-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Data;

System.Console.WriteLine(typeof(DataTable).Name);
```

<a name="entry-csharp-using-system-data-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Data;

using var table = new DataTable("Loot");
table.Columns.Add("Quantity", typeof(int));
table.Rows.Add(42);
Console.WriteLine(table.Rows.Count);
```

<a name="entry-csharp-using-system-data-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Data](https://learn.microsoft.com/dotnet/api/system.data?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-codeanalysis"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-codeanalysis) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-codeanalysis) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis)

<a name="entry-csharp-using-system-diagnostics-codeanalysis-using-systemdiagnosticscodeanalysis"></a>
## `using System.Diagnostics.CodeAnalysis;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-codeanalysis-scopo"></a>
### Scopo

Attributi per l’analisi del compilatore, inclusa la nullabilità.

Tipo rappresentativo `NotNullWhenAttribute`.

<a name="entry-csharp-using-system-diagnostics-codeanalysis-quando-usarlo"></a>
### Quando usarlo

Applica NotNullWhen all’output di un metodo Try se il successo garantisce un valore.

<a name="entry-csharp-using-system-diagnostics-codeanalysis-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Diagnostics.CodeAnalysis;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-diagnostics-codeanalysis-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Diagnostics.CodeAnalysis;

System.Console.WriteLine(typeof(NotNullWhenAttribute).Name);
```

<a name="entry-csharp-using-system-diagnostics-codeanalysis-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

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

<a name="entry-csharp-using-system-diagnostics-codeanalysis-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Diagnostics.CodeAnalysis](https://learn.microsoft.com/dotnet/api/system.diagnostics.codeanalysis?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-contracts"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-contracts) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-contracts) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts)

<a name="entry-csharp-using-system-diagnostics-contracts-using-systemdiagnosticscontracts"></a>
## `using System.Diagnostics.Contracts;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-contracts-scopo"></a>
### Scopo

Annotazioni storiche di Code Contracts e categorie di errore.

Tipo rappresentativo `ContractFailureKind`.

<a name="entry-csharp-using-system-diagnostics-contracts-quando-usarlo"></a>
### Quando usarlo

Interpreta gli errori del codice precedente con precondizioni, postcondizioni o invarianti.

<a name="entry-csharp-using-system-diagnostics-contracts-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Diagnostics.Contracts;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Diagnostics.Contracts.dll`, `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-diagnostics-contracts-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Diagnostics.Contracts;

System.Console.WriteLine(typeof(ContractFailureKind).Name);
```

<a name="entry-csharp-using-system-diagnostics-contracts-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Diagnostics.Contracts;

ContractFailureKind failure = ContractFailureKind.Precondition;
Console.WriteLine(failure);
```

<a name="entry-csharp-using-system-diagnostics-contracts-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Diagnostics.Contracts](https://learn.microsoft.com/dotnet/api/system.diagnostics.contracts?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.contracts?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-eventing-reader"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-eventing-reader) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-eventing-reader) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader)

<a name="entry-csharp-using-system-diagnostics-eventing-reader-using-systemdiagnosticseventingreader"></a>
## `using System.Diagnostics.Eventing.Reader;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-eventing-reader-scopo"></a>
### Scopo

Lettori, query e metadati dei registri eventi di Windows.

Tipo rappresentativo `PathType`.

<a name="entry-csharp-using-system-diagnostics-eventing-reader-quando-usarlo"></a>
### Quando usarlo

Scegli un registro per nome o da file. L’accesso richiede Windows e la libreria EventLog.

<a name="entry-csharp-using-system-diagnostics-eventing-reader-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.Diagnostics.Eventing.Reader;`
- Assembly `System.Diagnostics.EventLog.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Diagnostics.EventLog.dll`

<a name="entry-csharp-using-system-diagnostics-eventing-reader-esempio-breve--cs"></a>
### Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.Diagnostics.Eventing.Reader;

System.Console.WriteLine(typeof(PathType).Name);
```

<a name="entry-csharp-using-system-diagnostics-eventing-reader-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Diagnostics.Eventing.Reader;

if (OperatingSystem.IsWindows())
{
    PathType location = PathType.FilePath;
    Console.WriteLine(location);
}
```

<a name="entry-csharp-using-system-diagnostics-eventing-reader-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Diagnostics.Eventing.Reader](https://learn.microsoft.com/dotnet/api/system.diagnostics.eventing.reader?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.eventing.reader?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-diagnostics-metrics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-metrics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-metrics) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics)

<a name="entry-csharp-using-system-diagnostics-metrics-using-systemdiagnosticsmetrics"></a>
## `using System.Diagnostics.Metrics;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-metrics-scopo"></a>
### Scopo

Contatori, istogrammi e strumenti per le metriche.

Tipo rappresentativo `Meter`.

<a name="entry-csharp-using-system-diagnostics-metrics-quando-usarlo"></a>
### Quando usarlo

Segnala al collettore le righe di inventario elaborate.

<a name="entry-csharp-using-system-diagnostics-metrics-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Diagnostics.Metrics;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Diagnostics.DiagnosticSource.dll`

<a name="entry-csharp-using-system-diagnostics-metrics-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Diagnostics.Metrics;

System.Console.WriteLine(typeof(Meter).Name);
```

<a name="entry-csharp-using-system-diagnostics-metrics-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Diagnostics.Metrics;

using var meter = new Meter("Example.Inventory", "1.0");
var counter = meter.CreateCounter<int>("inventory.checked");
counter.Add(1);
Console.WriteLine(counter.Name);
```

<a name="entry-csharp-using-system-diagnostics-metrics-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Diagnostics.Metrics](https://learn.microsoft.com/dotnet/api/system.diagnostics.metrics?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.metrics?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-performancedata"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-performancedata) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-performancedata) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-performancedata) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata)

<a name="entry-csharp-using-system-diagnostics-performancedata-using-systemdiagnosticsperformancedata"></a>
## `using System.Diagnostics.PerformanceData;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-performancedata-scopo"></a>
### Scopo

Definizioni e tipi per i contatori di prestazioni di Windows.

Tipo rappresentativo `CounterSetInstanceType`.

<a name="entry-csharp-using-system-diagnostics-performancedata-quando-usarlo"></a>
### Quando usarlo

Scegli il modello delle istanze di un provider di contatori. L’esempio usa i metadati.

<a name="entry-csharp-using-system-diagnostics-performancedata-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.Diagnostics.PerformanceData;`
- Assembly `System.Diagnostics.PerformanceCounter.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Diagnostics.PerformanceCounter.dll`

<a name="entry-csharp-using-system-diagnostics-performancedata-esempio-breve--cs"></a>
### Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.Diagnostics.PerformanceData;

System.Console.WriteLine(typeof(CounterSetInstanceType).Name);
```

<a name="entry-csharp-using-system-diagnostics-performancedata-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Diagnostics.PerformanceData;

Console.WriteLine(string.Join(", ", Enum.GetNames<CounterSetInstanceType>()));
```

<a name="entry-csharp-using-system-diagnostics-performancedata-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Diagnostics.PerformanceData](https://learn.microsoft.com/dotnet/api/system.diagnostics.performancedata?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.performancedata?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-diagnostics-symbolstore"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-symbolstore) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-symbolstore) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-symbolstore) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore)

<a name="entry-csharp-using-system-diagnostics-symbolstore-using-systemdiagnosticssymbolstore"></a>
## `using System.Diagnostics.SymbolStore;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-symbolstore-scopo"></a>
### Scopo

Contratti e tipi di token per archivi di simboli di debug.

Tipo rappresentativo `SymbolToken`.

<a name="entry-csharp-using-system-diagnostics-symbolstore-quando-usarlo"></a>
### Quando usarlo

Passa o esamina un token di simbolo in uno strumento precedente di elaborazione dei simboli.

<a name="entry-csharp-using-system-diagnostics-symbolstore-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Diagnostics.SymbolStore;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Diagnostics.StackTrace.dll`, `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Diagnostics.StackTrace.dll`, `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-diagnostics-symbolstore-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Diagnostics.SymbolStore;

System.Console.WriteLine(typeof(SymbolToken).Name);
```

<a name="entry-csharp-using-system-diagnostics-symbolstore-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Diagnostics.SymbolStore;

var token = new SymbolToken(0x06000001);
Console.WriteLine($"0x{token.GetToken():X8}");
```

<a name="entry-csharp-using-system-diagnostics-symbolstore-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Diagnostics.SymbolStore](https://learn.microsoft.com/dotnet/api/system.diagnostics.symbolstore?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.symbolstore?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-tracing"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-tracing) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-tracing) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-tracing) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing)

<a name="entry-csharp-using-system-diagnostics-tracing-using-systemdiagnosticstracing"></a>
## `using System.Diagnostics.Tracing;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-tracing-scopo"></a>
### Scopo

Pubblicazione di eventi strutturati, listener e tipi di payload.

Tipo rappresentativo `EventSource`.

<a name="entry-csharp-using-system-diagnostics-tracing-quando-usarlo"></a>
### Quando usarlo

Emetti un evento con nome per la diagnostica locale quando un listener è attivo.

<a name="entry-csharp-using-system-diagnostics-tracing-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Diagnostics.Tracing;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Diagnostics.Tracing.dll`, `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-diagnostics-tracing-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Diagnostics.Tracing;

System.Console.WriteLine(typeof(EventSource).Name);
```

<a name="entry-csharp-using-system-diagnostics-tracing-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Diagnostics.Tracing;

using var trace = new EventSource("Example-Inventory");
if (trace.IsEnabled()) trace.Write("Refresh", new { Count = 42 });
Console.WriteLine(trace.Name);
```

<a name="entry-csharp-using-system-diagnostics-tracing-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Diagnostics.Tracing](https://learn.microsoft.com/dotnet/api/system.diagnostics.tracing?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.tracing?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics)

<a name="entry-csharp-using-system-diagnostics-using-systemdiagnostics"></a>
## `using System.Diagnostics;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-scopo"></a>
### Scopo

Misurazione del tempo, tracciamento e diagnostica di processo.

Tipo rappresentativo `Stopwatch`.

<a name="entry-csharp-using-system-diagnostics-quando-usarlo"></a>
### Quando usarlo

Misura la durata di un passaggio con Stopwatch.

<a name="entry-csharp-using-system-diagnostics-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Diagnostics;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Diagnostics.DiagnosticSource.dll`, `System.Diagnostics.FileVersionInfo.dll`, `System.Diagnostics.Process.dll`, `System.Diagnostics.TextWriterTraceListener.dll`, `System.Diagnostics.TraceSource.dll`, `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Diagnostics.EventLog.dll`, `System.Diagnostics.FileVersionInfo.dll`, `System.Diagnostics.PerformanceCounter.dll`, `System.Diagnostics.Process.dll`, `System.Diagnostics.StackTrace.dll`, `System.Diagnostics.TextWriterTraceListener.dll`, `System.Diagnostics.TraceSource.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-diagnostics-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Diagnostics;

System.Console.WriteLine(typeof(Stopwatch).Name);
```

<a name="entry-csharp-using-system-diagnostics-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Diagnostics;

var stopwatch = Stopwatch.StartNew();
int squared = 42 * 42;
stopwatch.Stop();
Console.WriteLine($"{squared}: {stopwatch.Elapsed.TotalMilliseconds:F3} ms");
```

<a name="entry-csharp-using-system-diagnostics-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Diagnostics](https://learn.microsoft.com/dotnet/api/system.diagnostics?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics?view=net-10.0`


<a name="entry-csharp-using-system-drawing-configuration"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-configuration) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-configuration) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-configuration) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-configuration) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration)

<a name="entry-csharp-using-system-drawing-configuration-using-systemdrawingconfiguration"></a>
## `using System.Drawing.Configuration;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-configuration-scopo"></a>
### Scopo

Metadati di configurazione precedenti relativi a System.Drawing.

Tipo rappresentativo `SystemDrawingSection`.

<a name="entry-csharp-using-system-drawing-configuration-quando-usarlo"></a>
### Quando usarlo

Identifica le vecchie impostazioni grafiche durante una migrazione da .NET Framework e verifica il riferimento richiesto.

<a name="entry-csharp-using-system-drawing-configuration-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.Drawing.Configuration;`
- Assembly `System.Configuration.ConfigurationManager.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Configuration.ConfigurationManager.dll`

<a name="entry-csharp-using-system-drawing-configuration-esempio-breve--cs"></a>
### Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.Drawing.Configuration;

System.Console.WriteLine(typeof(SystemDrawingSection).Name);
```

<a name="entry-csharp-using-system-drawing-configuration-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Drawing.Configuration;

Console.WriteLine(typeof(SystemDrawingSection).FullName);
```

<a name="entry-csharp-using-system-drawing-configuration-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Drawing.Configuration](https://learn.microsoft.com/dotnet/api/system.drawing.configuration?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.configuration?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing-design"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-design) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-design) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-design) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-design) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design)

<a name="entry-csharp-using-system-drawing-design-using-systemdrawingdesign"></a>
## `using System.Drawing.Design;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-design-scopo"></a>
### Scopo

Editor grafici in fase di progettazione e tipi di categorie degli strumenti.

Tipo rappresentativo `CategoryNameCollection`.

<a name="entry-csharp-using-system-drawing-design-quando-usarlo"></a>
### Quando usarlo

Riferisciti a un tipo di categoria grafica nella manutenzione di un host di progettazione Windows.

<a name="entry-csharp-using-system-drawing-design-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.Drawing.Design;`
- Assembly `System.Drawing.Common.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Drawing.Common.dll`

<a name="entry-csharp-using-system-drawing-design-esempio-breve--cs"></a>
### Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.Drawing.Design;

System.Console.WriteLine(typeof(CategoryNameCollection).Name);
```

<a name="entry-csharp-using-system-drawing-design-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Drawing.Design;

Console.WriteLine(typeof(CategoryNameCollection).Assembly.GetName().Name);
```

<a name="entry-csharp-using-system-drawing-design-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Drawing.Design](https://learn.microsoft.com/dotnet/api/system.drawing.design?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.design?view=dotnet-plat-ext-10.0`


