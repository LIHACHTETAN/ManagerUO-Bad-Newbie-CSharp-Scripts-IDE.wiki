# C#-Namespaces 1

<a name="entry-csharp-using-cuo_api"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api)

<a name="entry-csharp-using-cuo_api-using-cuo_api"></a>
## `using CUO_API;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-cuo_api-zweck"></a>
### Zweck

Definiert systemnahe Plugin-Rückrufe und Datentypen für die Interoperabilität im Clientadapter.

Beispieltyp `OnCastSpell`.

<a name="entry-csharp-using-cuo_api-wann-verwenden"></a>
### Wann verwenden

Prüfe die Signatur von `OnCastSpell`, wenn der Zauber-Callback eines Plugins zur Clientversion passen muss.

<a name="entry-csharp-using-cuo_api-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using CUO_API;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `cuoapi.dll`

<a name="entry-csharp-using-cuo_api-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using CUO_API;

System.Console.WriteLine(typeof(OnCastSpell).Name);
```

<a name="entry-csharp-using-cuo_api-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using CUO_API;
using System;

var signature = typeof(OnCastSpell).GetMethod("Invoke");
Console.WriteLine(signature?.GetParameters().Length);
```

<a name="entry-csharp-using-cuo_api-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-cuo_apinetpipes"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes)

<a name="entry-csharp-using-cuo_apinetpipes-using-cuo_apinetpipes"></a>
## `using CUO_APINetPipes;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-cuo_apinetpipes-zweck"></a>
### Zweck

Enthält Bausteine des Protokolls für die interne Pipe des Clientadapters.

Beispieltyp `PacketTypes`.

<a name="entry-csharp-using-cuo_apinetpipes-wann-verwenden"></a>
### Wann verwenden

Prüfe `PacketTypes` bei Änderungen an beiden Enden des internen Adapterkanals, damit die Nachrichtentypen übereinstimmen.

<a name="entry-csharp-using-cuo_apinetpipes-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using CUO_APINetPipes;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `cuoapi.dll`

<a name="entry-csharp-using-cuo_apinetpipes-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using CUO_APINetPipes;

System.Console.WriteLine(typeof(PacketTypes).Name);
```

<a name="entry-csharp-using-cuo_apinetpipes-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using CUO_APINetPipes;
using System;

Console.WriteLine(typeof(PacketTypes).IsEnum);
```

<a name="entry-csharp-using-cuo_apinetpipes-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-assets"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets)

<a name="entry-csharp-using-classicuo-assets-using-classicuoassets"></a>
## `using ClassicUO.Assets;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-assets-zweck"></a>
### Zweck

Lader für Spielgrafiken, Animationen, Karten, Paletten und Kacheldaten.

Beispieltyp `TileFlag`.

<a name="entry-csharp-using-classicuo-assets-wann-verwenden"></a>
### Wann verwenden

Untersuche Kacheleigenschaften mit TileFlag in einem Werkzeug für Clientressourcen.

<a name="entry-csharp-using-classicuo-assets-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Assets;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.Assets.dll`

<a name="entry-csharp-using-classicuo-assets-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using ClassicUO.Assets;

System.Console.WriteLine(typeof(TileFlag).Name);
```

<a name="entry-csharp-using-classicuo-assets-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Assets;

var flags = TileFlag.Surface | TileFlag.Impassable;
Console.WriteLine((flags & TileFlag.Surface) != 0);
```

<a name="entry-csharp-using-classicuo-assets-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-configuration-json"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json)

<a name="entry-csharp-using-classicuo-configuration-json-using-classicuoconfigurationjson"></a>
## `using ClassicUO.Configuration.Json;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-classicuo-configuration-json-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.Client/Configuration/Profile.cs`
- `Project_Full/src/ClassicUO.Client/Configuration/Settings.cs`

<a name="entry-csharp-using-classicuo-configuration-json-importbeispiel"></a>
### Importbeispiel

```csharp
using ClassicUO.Configuration.Json;
```


<a name="entry-csharp-using-classicuo-configuration"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration)

<a name="entry-csharp-using-classicuo-configuration-using-classicuoconfiguration"></a>
## `using ClassicUO.Configuration;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-classicuo-configuration-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.Client/Client.cs`
- `Project_Full/src/ClassicUO.Client/Game/Data/NotorietyFlag.cs`
- `Project_Full/src/ClassicUO.Client/Game/Data/StaticFilters.cs`

<a name="entry-csharp-using-classicuo-configuration-importbeispiel"></a>
### Importbeispiel

```csharp
using ClassicUO.Configuration;
```


<a name="entry-csharp-using-classicuo-game-data"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data)

<a name="entry-csharp-using-classicuo-game-data-using-classicuogamedata"></a>
## `using ClassicUO.Game.Data;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-classicuo-game-data-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.Client/Client.cs`
- `Project_Full/src/ClassicUO.Client/Configuration/Profile.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameActions.cs`

<a name="entry-csharp-using-classicuo-game-data-importbeispiel"></a>
### Importbeispiel

```csharp
using ClassicUO.Game.Data;
```


<a name="entry-csharp-using-classicuo-game-gameobjects"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects)

<a name="entry-csharp-using-classicuo-game-gameobjects-using-classicuogamegameobjects"></a>
## `using ClassicUO.Game.GameObjects;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-classicuo-game-gameobjects-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.Client/Configuration/Profile.cs`
- `Project_Full/src/ClassicUO.Client/Game/Data/PaperdollAppearance.cs`
- `Project_Full/src/ClassicUO.Client/Game/Data/PaperdollOrder.cs`

<a name="entry-csharp-using-classicuo-game-gameobjects-importbeispiel"></a>
### Importbeispiel

```csharp
using ClassicUO.Game.GameObjects;
```


<a name="entry-csharp-using-classicuo-game-managers"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers)

<a name="entry-csharp-using-classicuo-game-managers-using-classicuogamemanagers"></a>
## `using ClassicUO.Game.Managers;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-game-managers-zweck"></a>
### Zweck

Clientverwaltung für die Auswahlhistorie der Spielfiguren.

Beispieltyp `LastCharacterInfo`.

<a name="entry-csharp-using-classicuo-game-managers-wann-verwenden"></a>
### Wann verwenden

Erzeuge einen Eintrag für die letzte Spielfigur in Testdaten.

<a name="entry-csharp-using-classicuo-game-managers-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Game.Managers;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `cuo.dll`

<a name="entry-csharp-using-classicuo-game-managers-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using ClassicUO.Game.Managers;

System.Console.WriteLine(typeof(LastCharacterInfo).Name);
```

<a name="entry-csharp-using-classicuo-game-managers-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Game.Managers;

var entry = new LastCharacterInfo { LastCharacterName = "Test Mage" };
Console.WriteLine(entry.LastCharacterName);
```

<a name="entry-csharp-using-classicuo-game-managers-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-game-map"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map)

<a name="entry-csharp-using-classicuo-game-map-using-classicuogamemap"></a>
## `using ClassicUO.Game.Map;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-classicuo-game-map-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.Client/Game/GameObjects/GameObject.cs`
- `Project_Full/src/ClassicUO.Client/Game/Scenes/GameSceneDrawingSorting.cs`
- `Project_Full/src/ClassicUO.Client/Game/Scenes/RenderLists.cs`

<a name="entry-csharp-using-classicuo-game-map-importbeispiel"></a>
### Importbeispiel

```csharp
using ClassicUO.Game.Map;
```


<a name="entry-csharp-using-classicuo-game-scenes"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes)

<a name="entry-csharp-using-classicuo-game-scenes-using-classicuogamescenes"></a>
## `using ClassicUO.Game.Scenes;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-classicuo-game-scenes-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.Bootstrap/src/CuoInternal.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameActions.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameCursor.cs`

<a name="entry-csharp-using-classicuo-game-scenes-importbeispiel"></a>
### Importbeispiel

```csharp
using ClassicUO.Game.Scenes;
```


<a name="entry-csharp-using-classicuo-game-sessions"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions)

<a name="entry-csharp-using-classicuo-game-sessions-using-classicuogamesessions"></a>
## `using ClassicUO.Game.Sessions;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-classicuo-game-sessions-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieAutoloadControlState.cs`
- `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs`
- `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`

<a name="entry-csharp-using-classicuo-game-sessions-importbeispiel"></a>
### Importbeispiel

```csharp
using ClassicUO.Game.Sessions;
```


<a name="entry-csharp-using-classicuo-game-ui-controls"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls)

<a name="entry-csharp-using-classicuo-game-ui-controls-using-classicuogameuicontrols"></a>
## `using ClassicUO.Game.UI.Controls;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-classicuo-game-ui-controls-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.Client/Game/GameObjects/RenderedText.cs`
- `Project_Full/src/ClassicUO.Client/Game/Managers/AnchorManager.cs`
- `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs`

<a name="entry-csharp-using-classicuo-game-ui-controls-importbeispiel"></a>
### Importbeispiel

```csharp
using ClassicUO.Game.UI.Controls;
```


<a name="entry-csharp-using-classicuo-game-ui-gumps-charcreation"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation)

<a name="entry-csharp-using-classicuo-game-ui-gumps-charcreation-using-classicuogameuigumpscharcreation"></a>
## `using ClassicUO.Game.UI.Gumps.CharCreation;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-classicuo-game-ui-gumps-charcreation-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.Client/Game/Scenes/LoginScene.cs`
- `Project_Full/src/ClassicUO.Client/Game/Sessions/HeadlessSession.cs`

<a name="entry-csharp-using-classicuo-game-ui-gumps-charcreation-importbeispiel"></a>
### Importbeispiel

```csharp
using ClassicUO.Game.UI.Gumps.CharCreation;
```


<a name="entry-csharp-using-classicuo-game-ui-gumps-login"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login)

<a name="entry-csharp-using-classicuo-game-ui-gumps-login-using-classicuogameuigumpslogin"></a>
## `using ClassicUO.Game.UI.Gumps.Login;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-classicuo-game-ui-gumps-login-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.Client/Game/Scenes/LoginScene.cs`
- `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/CharCreation/CharCreationGump.cs`

<a name="entry-csharp-using-classicuo-game-ui-gumps-login-importbeispiel"></a>
### Importbeispiel

```csharp
using ClassicUO.Game.UI.Gumps.Login;
```


<a name="entry-csharp-using-classicuo-game-ui-gumps"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps)

<a name="entry-csharp-using-classicuo-game-ui-gumps-using-classicuogameuigumps"></a>
## `using ClassicUO.Game.UI.Gumps;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-classicuo-game-ui-gumps-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.Client/Client.cs`
- `Project_Full/src/ClassicUO.Client/Configuration/Profile.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameActions.cs`

<a name="entry-csharp-using-classicuo-game-ui-gumps-importbeispiel"></a>
### Importbeispiel

```csharp
using ClassicUO.Game.UI.Gumps;
```


<a name="entry-csharp-using-classicuo-game-ui"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui)

<a name="entry-csharp-using-classicuo-game-ui-using-classicuogameui"></a>
## `using ClassicUO.Game.UI;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-classicuo-game-ui-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.Client/Game/GameCursor.cs`
- `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/BadNewbieInfoGump.cs`

<a name="entry-csharp-using-classicuo-game-ui-importbeispiel"></a>
### Importbeispiel

```csharp
using ClassicUO.Game.UI;
```


<a name="entry-csharp-using-classicuo-game"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game)

<a name="entry-csharp-using-classicuo-game-using-classicuogame"></a>
## `using ClassicUO.Game;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-game-zweck"></a>
### Zweck

Clientintegration in die Spielwelt, einschließlich dynamischer Karten.

Beispieltyp `UltimaLive`.

<a name="entry-csharp-using-classicuo-game-wann-verwenden"></a>
### Wann verwenden

Lies UltimaLiveActive in einem Statusbericht des Clients aus.

<a name="entry-csharp-using-classicuo-game-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Game;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `cuo.dll`

<a name="entry-csharp-using-classicuo-game-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using ClassicUO.Game;

System.Console.WriteLine(typeof(UltimaLive).Name);
```

<a name="entry-csharp-using-classicuo-game-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Game;

Console.WriteLine(UltimaLive.UltimaLiveActive);
```

<a name="entry-csharp-using-classicuo-game-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-io-audio"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio)

<a name="entry-csharp-using-classicuo-io-audio-using-classicuoioaudio"></a>
## `using ClassicUO.IO.Audio;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-io-audio-zweck"></a>
### Zweck

Clienttypen für Sound- und Musikquellen.

Beispieltyp `UOSound`.

<a name="entry-csharp-using-classicuo-io-audio-wann-verwenden"></a>
### Wann verwenden

Erkenne UOSound in einem lokal gelesenen Ressourcenregister.

<a name="entry-csharp-using-classicuo-io-audio-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.IO.Audio;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.IO.dll`

<a name="entry-csharp-using-classicuo-io-audio-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using ClassicUO.IO.Audio;

System.Console.WriteLine(typeof(UOSound).Name);
```

<a name="entry-csharp-using-classicuo-io-audio-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.IO.Audio;

Type assetType = typeof(UOSound);
Console.WriteLine(assetType.IsSubclassOf(typeof(Sound)));
```

<a name="entry-csharp-using-classicuo-io-audio-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-io"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io)

<a name="entry-csharp-using-classicuo-io-using-classicuoio"></a>
## `using ClassicUO.IO;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-io-zweck"></a>
### Zweck

Byte-Leser, Byte-Schreiber und Strukturen für Spielarchive.

Beispieltyp `StackDataReader`.

<a name="entry-csharp-using-classicuo-io-wann-verwenden"></a>
### Wann verwenden

Dekodiere Felder bekannter Binärformate in der festgelegten Byte-Reihenfolge.

<a name="entry-csharp-using-classicuo-io-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.IO;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.IO.dll`

<a name="entry-csharp-using-classicuo-io-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using ClassicUO.IO;

System.Console.WriteLine(typeof(StackDataReader).Name);
```

<a name="entry-csharp-using-classicuo-io-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.IO;

ReadOnlySpan<byte> data = new byte[] { 0x2A, 0x00 };
var reader = new StackDataReader(data);
Console.WriteLine(reader.ReadUInt16LE());
```

<a name="entry-csharp-using-classicuo-io-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-input"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input)

<a name="entry-csharp-using-classicuo-input-using-classicuoinput"></a>
## `using ClassicUO.Input;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-classicuo-input-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.Client/Game/GameActions.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameCursor.cs`
- `Project_Full/src/ClassicUO.Client/Game/Managers/AuraManager.cs`

<a name="entry-csharp-using-classicuo-input-importbeispiel"></a>
### Importbeispiel

```csharp
using ClassicUO.Input;
```


<a name="entry-csharp-using-classicuo-lifetime"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime)

<a name="entry-csharp-using-classicuo-lifetime-using-classicuolifetime"></a>
## `using ClassicUO.Lifetime;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-lifetime-zweck"></a>
### Zweck

Besitz und Lebenszyklus der gemeinsamen Editorlaufzeit.

Beispieltyp `SharedRuntimeLifetime`.

<a name="entry-csharp-using-classicuo-lifetime-wann-verwenden"></a>
### Wann verwenden

Vergleiche die Katalogkennungen zweier Editoreigentümer.

<a name="entry-csharp-using-classicuo-lifetime-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Lifetime;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.CSharp.dll`

<a name="entry-csharp-using-classicuo-lifetime-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using ClassicUO.Lifetime;

System.Console.WriteLine(typeof(SharedRuntimeLifetime).Name);
```

<a name="entry-csharp-using-classicuo-lifetime-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Lifetime;

Console.WriteLine(SharedRuntimeLifetime.SameCatalogOwner("test", "test"));
```

<a name="entry-csharp-using-classicuo-lifetime-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-manager-core"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core)

<a name="entry-csharp-using-classicuo-manager-core-using-classicuomanagercore"></a>
## `using ClassicUO.Manager.Core;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-manager-core-zweck"></a>
### Zweck

Datenmodelle und Dienste für Profile, Sitzungen und Managerdiagnose.

Beispieltyp `ManagerBuildInfo`.

<a name="entry-csharp-using-classicuo-manager-core-wann-verwenden"></a>
### Wann verwenden

Lies die veröffentlichte Manager-Version in einem Integrationsbericht.

<a name="entry-csharp-using-classicuo-manager-core-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Manager.Core;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.Manager.Core.dll`

<a name="entry-csharp-using-classicuo-manager-core-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using ClassicUO.Manager.Core;

System.Console.WriteLine(typeof(ManagerBuildInfo).Name);
```

<a name="entry-csharp-using-classicuo-manager-core-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Manager.Core;

Console.WriteLine(ManagerBuildInfo.DisplayVersion);
```

<a name="entry-csharp-using-classicuo-manager-core-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-network-encryption"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption)

<a name="entry-csharp-using-classicuo-network-encryption-using-classicuonetworkencryption"></a>
## `using ClassicUO.Network.Encryption;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-classicuo-network-encryption-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.Client/Game/Managers/WorldMapEntityManager.cs`
- `Project_Full/src/ClassicUO.Client/Game/Sessions/HeadlessSession.cs`
- `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`

<a name="entry-csharp-using-classicuo-network-encryption-importbeispiel"></a>
### Importbeispiel

```csharp
using ClassicUO.Network.Encryption;
```


<a name="entry-csharp-using-classicuo-network-socket"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket)

<a name="entry-csharp-using-classicuo-network-socket-using-classicuonetworksocket"></a>
## `using ClassicUO.Network.Socket;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-network-socket-zweck"></a>
### Zweck

Transporttypen für die Socket-Schicht des Clients.

Beispieltyp `SocketWrapperType`.

<a name="entry-csharp-using-classicuo-network-socket-wann-verwenden"></a>
### Wann verwenden

Lies die unterstützten Transportnamen für einen Diagnosebericht aus.

<a name="entry-csharp-using-classicuo-network-socket-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Network.Socket;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `cuo.dll`

<a name="entry-csharp-using-classicuo-network-socket-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using ClassicUO.Network.Socket;

System.Console.WriteLine(typeof(SocketWrapperType).Name);
```

<a name="entry-csharp-using-classicuo-network-socket-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Network.Socket;

Console.WriteLine(string.Join(", ", Enum.GetNames<SocketWrapperType>()));
```

<a name="entry-csharp-using-classicuo-network-socket-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-network"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network)

<a name="entry-csharp-using-classicuo-network-using-classicuonetwork"></a>
## `using ClassicUO.Network;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-classicuo-network-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.Client/Game/Data/PopupMenuData.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameActions.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameObjects/Entity.cs`

<a name="entry-csharp-using-classicuo-network-importbeispiel"></a>
### Importbeispiel

```csharp
using ClassicUO.Network;
```


<a name="entry-csharp-using-classicuo-renderer-animations"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations)

<a name="entry-csharp-using-classicuo-renderer-animations-using-classicuorendereranimations"></a>
## `using ClassicUO.Renderer.Animations;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-animations-zweck"></a>
### Zweck

Richtungs- und Bilddaten von Spielanimationen.

Beispieltyp `AnimationDirection`.

<a name="entry-csharp-using-classicuo-renderer-animations-wann-verwenden"></a>
### Wann verwenden

Prüfe die Bildanzahl einer Animationsrichtung im Renderdiagnosetool.

<a name="entry-csharp-using-classicuo-renderer-animations-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Renderer.Animations;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-animations-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using ClassicUO.Renderer.Animations;

System.Console.WriteLine(typeof(AnimationDirection).Name);
```

<a name="entry-csharp-using-classicuo-renderer-animations-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Renderer.Animations;

var direction = new AnimationDirection { FrameCount = 4 };
Console.WriteLine(direction.FrameCount);
```

<a name="entry-csharp-using-classicuo-renderer-animations-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-arts"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts)

<a name="entry-csharp-using-classicuo-renderer-arts-using-classicuorendererarts"></a>
## `using ClassicUO.Renderer.Arts;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-arts-zweck"></a>
### Zweck

Grafiken für Weltobjekte und Gelände im Renderer.

Beispieltyp `Art`.

<a name="entry-csharp-using-classicuo-renderer-arts-wann-verwenden"></a>
### Wann verwenden

Frage einen initialisierten Atlas nach einem Objekt-Sprite ab. Die Offlineprobe verwendet null.

<a name="entry-csharp-using-classicuo-renderer-arts-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Renderer.Arts;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-arts-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using ClassicUO.Renderer.Arts;

System.Console.WriteLine(typeof(Art).Name);
```

<a name="entry-csharp-using-classicuo-renderer-arts-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Renderer.Arts;

static bool HasArt(Art? atlas, uint id) =>
    atlas is not null && atlas.GetArt(id).Texture is not null;

Console.WriteLine(HasArt(null, 42));
```

<a name="entry-csharp-using-classicuo-renderer-arts-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-batching"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching)

<a name="entry-csharp-using-classicuo-renderer-batching-using-classicuorendererbatching"></a>
## `using ClassicUO.Renderer.Batching;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-batching-zweck"></a>
### Zweck

Zu Paketen zusammengefasste Befehle für das Grafiksystem.

Beispieltyp `BatchCommand`.

<a name="entry-csharp-using-classicuo-renderer-batching-wann-verwenden"></a>
### Wann verwenden

Prüfe die Befehlsgröße bei der Untersuchung eines Grafikpakets.

<a name="entry-csharp-using-classicuo-renderer-batching-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Renderer.Batching;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-batching-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using ClassicUO.Renderer.Batching;

System.Console.WriteLine(typeof(BatchCommand).Name);
```

<a name="entry-csharp-using-classicuo-renderer-batching-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Renderer.Batching;

Console.WriteLine($"One batch command: {BatchCommand.SIZE} bytes");
```

<a name="entry-csharp-using-classicuo-renderer-batching-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-effects"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects)

<a name="entry-csharp-using-classicuo-renderer-effects-using-classicuorenderereffects"></a>
## `using ClassicUO.Renderer.Effects;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-classicuo-renderer-effects-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.Renderer/Batcher2D.cs`

<a name="entry-csharp-using-classicuo-renderer-effects-importbeispiel"></a>
### Importbeispiel

```csharp
using ClassicUO.Renderer.Effects;
```


<a name="entry-csharp-using-classicuo-renderer-gumps"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps)

<a name="entry-csharp-using-classicuo-renderer-gumps-using-classicuorenderergumps"></a>
## `using ClassicUO.Renderer.Gumps;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-gumps-zweck"></a>
### Zweck

Texturen und Sprites für Gump-Fenster im Client.

Beispieltyp `Gump`.

<a name="entry-csharp-using-classicuo-renderer-gumps-wann-verwenden"></a>
### Wann verwenden

Lies die Breite eines Gump-Sprites aus dem initialisierten Atlas, um ein Panel anzuordnen.

<a name="entry-csharp-using-classicuo-renderer-gumps-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Renderer.Gumps;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-gumps-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using ClassicUO.Renderer.Gumps;

System.Console.WriteLine(typeof(Gump).Name);
```

<a name="entry-csharp-using-classicuo-renderer-gumps-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Renderer.Gumps;

static int PanelWidth(Gump? atlas, uint id) =>
    atlas is null ? 0 : atlas.GetGump(id).UV.Width;

Console.WriteLine(PanelWidth(null, 42));
```

<a name="entry-csharp-using-classicuo-renderer-gumps-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-lights"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights)

<a name="entry-csharp-using-classicuo-renderer-lights-using-classicuorendererlights"></a>
## `using ClassicUO.Renderer.Lights;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-lights-zweck"></a>
### Zweck

Texturen für die Beleuchtung der Spielwelt.

Beispieltyp `Light`.

<a name="entry-csharp-using-classicuo-renderer-lights-wann-verwenden"></a>
### Wann verwenden

Prüfe vor einem Lichteffekt, ob ein Lichteintrag im initialisierten Atlas verfügbar ist.

<a name="entry-csharp-using-classicuo-renderer-lights-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Renderer.Lights;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-lights-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using ClassicUO.Renderer.Lights;

System.Console.WriteLine(typeof(Light).Name);
```

<a name="entry-csharp-using-classicuo-renderer-lights-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Renderer.Lights;

static bool HasLightTexture(Light? atlas, uint id) =>
    atlas is not null && atlas.GetLight(id).Texture is not null;

Console.WriteLine(HasLightTexture(null, 42));
```

<a name="entry-csharp-using-classicuo-renderer-lights-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-multimaps"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps)

<a name="entry-csharp-using-classicuo-renderer-multimaps-using-classicuorenderermultimaps"></a>
## `using ClassicUO.Renderer.MultiMaps;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-multimaps-zweck"></a>
### Zweck

Grafikressourcen für die erweiterte Kartendarstellung.

Beispieltyp `MultiMap`.

<a name="entry-csharp-using-classicuo-renderer-multimaps-wann-verwenden"></a>
### Wann verwenden

Erzeuge mit initialisierter Karte und Grafikgerät eine Vorschau und gib ihre Textur danach frei.

<a name="entry-csharp-using-classicuo-renderer-multimaps-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Renderer.MultiMaps;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-multimaps-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using ClassicUO.Renderer.MultiMaps;

System.Console.WriteLine(typeof(MultiMap).Name);
```

<a name="entry-csharp-using-classicuo-renderer-multimaps-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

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

<a name="entry-csharp-using-classicuo-renderer-multimaps-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-sounds"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds)

<a name="entry-csharp-using-classicuo-renderer-sounds-using-classicuorenderersounds"></a>
## `using ClassicUO.Renderer.Sounds;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-sounds-zweck"></a>
### Zweck

Zugriff auf Klangressourcen des Clients.

Beispieltyp `Sound`.

<a name="entry-csharp-using-classicuo-renderer-sounds-wann-verwenden"></a>
### Wann verwenden

Suche einen geladenen Effekt nach ID vor der Wiedergabe.

<a name="entry-csharp-using-classicuo-renderer-sounds-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Renderer.Sounds;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-sounds-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using ClassicUO.Renderer.Sounds;

System.Console.WriteLine(typeof(Sound).Name);
```

<a name="entry-csharp-using-classicuo-renderer-sounds-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Renderer.Sounds;

static bool HasEffect(Sound? assets, int id) => assets?.GetSound(id) is not null;

Console.WriteLine(HasEffect(null, 42));
```

<a name="entry-csharp-using-classicuo-renderer-sounds-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-texmaps"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps)

<a name="entry-csharp-using-classicuo-renderer-texmaps-using-classicuorenderertexmaps"></a>
## `using ClassicUO.Renderer.Texmaps;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-texmaps-zweck"></a>
### Zweck

Oberflächentexturen für das Rendern des Geländes.

Beispieltyp `Texmap`.

<a name="entry-csharp-using-classicuo-renderer-texmaps-wann-verwenden"></a>
### Wann verwenden

Prüfe vor der Darstellung, ob der initialisierte Atlas eine Textur für die Kachel enthält.

<a name="entry-csharp-using-classicuo-renderer-texmaps-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Renderer.Texmaps;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-texmaps-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using ClassicUO.Renderer.Texmaps;

System.Console.WriteLine(typeof(Texmap).Name);
```

<a name="entry-csharp-using-classicuo-renderer-texmaps-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Renderer.Texmaps;

static bool HasTerrain(Texmap? atlas, uint id) =>
    atlas is not null && atlas.GetTexmap(id).Texture is not null;

Console.WriteLine(HasTerrain(null, 42));
```

<a name="entry-csharp-using-classicuo-renderer-texmaps-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer)

<a name="entry-csharp-using-classicuo-renderer-using-classicuorenderer"></a>
## `using ClassicUO.Renderer;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-zweck"></a>
### Zweck

Spritebeschreibungen, Texturatlanten und Helfer des Renderers.

Beispieltyp `SpriteInfo`.

<a name="entry-csharp-using-classicuo-renderer-wann-verwenden"></a>
### Wann verwenden

Prüfe vor dem Zeichnen, ob eine Spritebeschreibung eine Textur enthält.

<a name="entry-csharp-using-classicuo-renderer-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Renderer;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using ClassicUO.Renderer;

System.Console.WriteLine(typeof(SpriteInfo).Name);
```

<a name="entry-csharp-using-classicuo-renderer-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Renderer;

SpriteInfo sprite = SpriteInfo.Empty;
Console.WriteLine(sprite.Texture is not null);
```

<a name="entry-csharp-using-classicuo-renderer-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-resources"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources)

<a name="entry-csharp-using-classicuo-resources-using-classicuoresources"></a>
## `using ClassicUO.Resources;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-resources-zweck"></a>
### Zweck

Zugriff auf übersetzte Meldungen und Beschriftungen des Clients.

Beispieltyp `ResGeneral`.

<a name="entry-csharp-using-classicuo-resources-wann-verwenden"></a>
### Wann verwenden

Lies beispielsweise die Rucksackbeschriftung gemäß der gewählten Ressourcenkultur.

<a name="entry-csharp-using-classicuo-resources-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Resources;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `cuo.dll`

<a name="entry-csharp-using-classicuo-resources-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using ClassicUO.Resources;

System.Console.WriteLine(typeof(ResGeneral).Name);
```

<a name="entry-csharp-using-classicuo-resources-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Resources;

Console.WriteLine(ResGeneral.Backpack);
```

<a name="entry-csharp-using-classicuo-resources-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-sessionhost"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost)

<a name="entry-csharp-using-classicuo-sessionhost-using-classicuosessionhost"></a>
## `using ClassicUO.SessionHost;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-sessionhost-zweck"></a>
### Zweck

Öffentliche Einstiegstypen für Sitzungswerkzeuge im Host.

Beispieltyp `SessionTools`.

<a name="entry-csharp-using-classicuo-sessionhost-wann-verwenden"></a>
### Wann verwenden

Ermittle, welche Prozessbaugruppe SessionTools bereitstellt.

<a name="entry-csharp-using-classicuo-sessionhost-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.SessionHost;`
- Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.SessionHost.dll`

<a name="entry-csharp-using-classicuo-sessionhost-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using ClassicUO.SessionHost;

System.Console.WriteLine(typeof(SessionTools).Name);
```

<a name="entry-csharp-using-classicuo-sessionhost-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.SessionHost;

Console.WriteLine(typeof(SessionTools).Assembly.GetName().Name);
```

<a name="entry-csharp-using-classicuo-sessionhost-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-utility-collections"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections)

<a name="entry-csharp-using-classicuo-utility-collections-using-classicuoutilitycollections"></a>
## `using ClassicUO.Utility.Collections;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-utility-collections-zweck"></a>
### Zweck

Spezielle Clientcontainer einschließlich Deque und gepoolter Listen.

Beispieltyp `Deque<T>`.

<a name="entry-csharp-using-classicuo-utility-collections-wann-verwenden"></a>
### Wann verwenden

Verwende eine Deque, wenn Arbeitselemente an beiden Enden eingefügt oder entnommen werden.

<a name="entry-csharp-using-classicuo-utility-collections-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Utility.Collections;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.Utility.dll`

<a name="entry-csharp-using-classicuo-utility-collections-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using ClassicUO.Utility.Collections;

System.Console.WriteLine(typeof(Deque<int>).Name);
```

<a name="entry-csharp-using-classicuo-utility-collections-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Utility.Collections;

var route = new Deque<int>(new[] { 12, 15 });
Console.WriteLine(route.Count);
```

<a name="entry-csharp-using-classicuo-utility-collections-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-utility-logging"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging)

<a name="entry-csharp-using-classicuo-utility-logging-using-classicuoutilitylogging"></a>
## `using ClassicUO.Utility.Logging;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-utility-logging-zweck"></a>
### Zweck

Clientprotokoll mit Flags für Meldungsstufen.

Beispieltyp `LogTypes`.

<a name="entry-csharp-using-classicuo-utility-logging-wann-verwenden"></a>
### Wann verwenden

Setze mit LogTypes die gewünschte Maske für einen vorhandenen Logger.

<a name="entry-csharp-using-classicuo-utility-logging-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Utility.Logging;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.Utility.dll`

<a name="entry-csharp-using-classicuo-utility-logging-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using ClassicUO.Utility.Logging;

System.Console.WriteLine(typeof(LogTypes).Name);
```

<a name="entry-csharp-using-classicuo-utility-logging-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Utility.Logging;

LogTypes severity = LogTypes.Warning | LogTypes.Error;
Console.WriteLine(severity.HasFlag(LogTypes.Error));
```

<a name="entry-csharp-using-classicuo-utility-logging-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-utility-platforms"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms)

<a name="entry-csharp-using-classicuo-utility-platforms-using-classicuoutilityplatforms"></a>
## `using ClassicUO.Utility.Platforms;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-utility-platforms-zweck"></a>
### Zweck

Plattformerkennung und betriebssystemspezifische Hilfstypen des Clients.

Beispieltyp `PlatformHelper`.

<a name="entry-csharp-using-classicuo-utility-platforms-wann-verwenden"></a>
### Wann verwenden

Wähle eine Betriebssystemfunktion anhand von PlatformHelper.

<a name="entry-csharp-using-classicuo-utility-platforms-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Utility.Platforms;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.Utility.dll`

<a name="entry-csharp-using-classicuo-utility-platforms-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using ClassicUO.Utility.Platforms;

System.Console.WriteLine(typeof(PlatformHelper).Name);
```

<a name="entry-csharp-using-classicuo-utility-platforms-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Utility.Platforms;

Console.WriteLine(PlatformHelper.IsWindows ? "Windows" : "Other platform");
```

<a name="entry-csharp-using-classicuo-utility-platforms-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-utility"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility)

<a name="entry-csharp-using-classicuo-utility-using-classicuoutility"></a>
## `using ClassicUO.Utility;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-utility-zweck"></a>
### Zweck

Gemeinsame Hilfen für Clientversionen, Text, Farben und Speicher.

Beispieltyp `ClientVersion`.

<a name="entry-csharp-using-classicuo-utility-wann-verwenden"></a>
### Wann verwenden

Prüfe Versionskennungen, wenn ein Werkzeug mehrere Clientformate unterstützt.

<a name="entry-csharp-using-classicuo-utility-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Utility;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.Utility.dll`

<a name="entry-csharp-using-classicuo-utility-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using ClassicUO.Utility;

System.Console.WriteLine(typeof(ClientVersion).Name);
```

<a name="entry-csharp-using-classicuo-utility-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Utility;

Console.WriteLine(Enum.GetNames<ClientVersion>().Length);
```

<a name="entry-csharp-using-classicuo-utility-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo)

<a name="entry-csharp-using-classicuo-using-classicuo"></a>
## `using ClassicUO;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-zweck"></a>
### Zweck

Basistypen zur Einbindung des grafischen Clients in seinen Host.

Beispieltyp `HostBindings`.

<a name="entry-csharp-using-classicuo-wann-verwenden"></a>
### Wann verwenden

Identifiziere den Clientadapter eines Builds mit HostBindings.

<a name="entry-csharp-using-classicuo-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `cuo.dll`

<a name="entry-csharp-using-classicuo-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using ClassicUO;

System.Console.WriteLine(typeof(HostBindings).Name);
```

<a name="entry-csharp-using-classicuo-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO;

Console.WriteLine(typeof(HostBindings).Assembly.GetName().Name);
```

<a name="entry-csharp-using-classicuo-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-icsharpcode-decompiler-csharp-transforms"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms)

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-transforms-using-icsharpcodedecompilercsharptransforms"></a>
## `using ICSharpCode.Decompiler.CSharp.Transforms;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-transforms-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.CompilerHost/CSharpDecompilationService.cs`

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-transforms-importbeispiel"></a>
### Importbeispiel

```csharp
using ICSharpCode.Decompiler.CSharp.Transforms;
```


<a name="entry-csharp-using-icsharpcode-decompiler-csharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp)

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-using-icsharpcodedecompilercsharp"></a>
## `using ICSharpCode.Decompiler.CSharp;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.CompilerHost/CSharpDecompilationService.cs`

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-importbeispiel"></a>
### Importbeispiel

```csharp
using ICSharpCode.Decompiler.CSharp;
```


<a name="entry-csharp-using-icsharpcode-decompiler-metadata"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata)

<a name="entry-csharp-using-icsharpcode-decompiler-metadata-using-icsharpcodedecompilermetadata"></a>
## `using ICSharpCode.Decompiler.Metadata;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-icsharpcode-decompiler-metadata-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.CompilerHost/CSharpDecompilationService.cs`

<a name="entry-csharp-using-icsharpcode-decompiler-metadata-importbeispiel"></a>
### Importbeispiel

```csharp
using ICSharpCode.Decompiler.Metadata;
```


<a name="entry-csharp-using-icsharpcode-decompiler"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler)

<a name="entry-csharp-using-icsharpcode-decompiler-using-icsharpcodedecompiler"></a>
## `using ICSharpCode.Decompiler;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-icsharpcode-decompiler-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.CompilerHost/CSharpDecompilationService.cs`

<a name="entry-csharp-using-icsharpcode-decompiler-importbeispiel"></a>
### Importbeispiel

```csharp
using ICSharpCode.Decompiler;
```


<a name="entry-csharp-using-injectionscript-debugging"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging)

<a name="entry-csharp-using-injectionscript-debugging-using-injectionscriptdebugging"></a>
## `using InjectionScript.Debugging;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-injectionscript-debugging-zweck"></a>
### Zweck

Stellt Debugger-Momentaufnahmen, beobachtete Aufrufe und Haltepunkte dar.

Beispieltyp `DebugVariableSnapshot`.

<a name="entry-csharp-using-injectionscript-debugging-wann-verwenden"></a>
### Wann verwenden

Zeige im Debugger mit `DebugVariableSnapshot` den an einem Haltepunkt erfassten Variablenwert an.

<a name="entry-csharp-using-injectionscript-debugging-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using InjectionScript.Debugging;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `InjectionScript.dll`

<a name="entry-csharp-using-injectionscript-debugging-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using InjectionScript.Debugging;

System.Console.WriteLine(typeof(DebugVariableSnapshot).Name);
```

<a name="entry-csharp-using-injectionscript-debugging-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using InjectionScript.Debugging;
using System;

Console.WriteLine(typeof(DebugVariableSnapshot).GetProperties().Length);
```

<a name="entry-csharp-using-injectionscript-debugging-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-injectionscript-runtime-objecttypes"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes)

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-using-injectionscriptruntimeobjecttypes"></a>
## `using InjectionScript.Runtime.ObjectTypes;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-zweck"></a>
### Zweck

Beschreibt Typen und Member im nativen Objektkatalog der Engine.

Beispieltyp `NativeObjectTypeInfo`.

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-wann-verwenden"></a>
### Wann verwenden

Lies `NativeObjectTypeInfo`, wenn Autovervollständigung oder Dokumentation die registrierte Factory und die Member eines Engine-Objekts anzeigen sollen.

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using InjectionScript.Runtime.ObjectTypes;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `InjectionScript.dll`

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using InjectionScript.Runtime.ObjectTypes;

System.Console.WriteLine(typeof(NativeObjectTypeInfo).Name);
```

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using InjectionScript.Runtime.ObjectTypes;
using System;

Console.WriteLine(typeof(NativeObjectTypeInfo).GetProperties().Length);
```

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-injectionscript-runtime-state"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state)

<a name="entry-csharp-using-injectionscript-runtime-state-using-injectionscriptruntimestate"></a>
## `using InjectionScript.Runtime.State;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-injectionscript-runtime-state-zweck"></a>
### Zweck

Enthält den Skriptzustand, benannte Listen und gespeicherte Ausrüstungssätze.

Beispieltyp `InjectionRuntimeState`.

<a name="entry-csharp-using-injectionscript-runtime-state-wann-verwenden"></a>
### Wann verwenden

Prüfe `InjectionRuntimeState` in Engine-Tests zur Lebensdauer benannter Skriptlisten und gespeicherter Ausrüstungssätze.

<a name="entry-csharp-using-injectionscript-runtime-state-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using InjectionScript.Runtime.State;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `InjectionScript.dll`

<a name="entry-csharp-using-injectionscript-runtime-state-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using InjectionScript.Runtime.State;

System.Console.WriteLine(typeof(InjectionRuntimeState).Name);
```

<a name="entry-csharp-using-injectionscript-runtime-state-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using InjectionScript.Runtime.State;
using System;

Console.WriteLine(typeof(InjectionRuntimeState).GetProperties().Length);
```

<a name="entry-csharp-using-injectionscript-runtime-state-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-injectionscript-runtime"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime)

<a name="entry-csharp-using-injectionscript-runtime-using-injectionscriptruntime"></a>
## `using InjectionScript.Runtime;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-injectionscript-runtime-zweck"></a>
### Zweck

Enthält die Injection-Kompatibilitätsverträge für Spielaufrufe, Zustand und Bewegung.

Beispieltyp `FollowComparison`.

<a name="entry-csharp-using-injectionscript-runtime-wann-verwenden"></a>
### Wann verwenden

Verwende `FollowComparison`, wenn eine `Follow`-Stoppbedingung Höhe oder Abstand mit einem Grenzwert vergleicht.

<a name="entry-csharp-using-injectionscript-runtime-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using InjectionScript.Runtime;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `InjectionScript.dll`

<a name="entry-csharp-using-injectionscript-runtime-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using InjectionScript.Runtime;

System.Console.WriteLine(typeof(FollowComparison).Name);
```

<a name="entry-csharp-using-injectionscript-runtime-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using InjectionScript.Runtime;
using System;

Console.WriteLine(typeof(FollowComparison).GetEnumNames().Length);
```

<a name="entry-csharp-using-injectionscript-runtime-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-internal"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-internal)

<a name="entry-csharp-using-internal-using-internal"></a>
## `using Internal;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-internal-zweck"></a>
### Zweck

Enthält Konsolenfunktionen für die interne CLR-Implementierung.

Beispieltyp `Internal.Console`.

<a name="entry-csharp-using-internal-wann-verwenden"></a>
### Wann verwenden

Prüfe bei der CLR-Abhängigkeitsdiagnose die Assembly von `Internal.Console`. Für Konsolenausgaben der Anwendung dient `System.Console`.

<a name="entry-csharp-using-internal-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using Internal;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`

<a name="entry-csharp-using-internal-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using Internal;

System.Console.WriteLine(typeof(Internal.Console).Name);
```

<a name="entry-csharp-using-internal-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using Internal;
using System;

System.Console.WriteLine(typeof(Internal.Console).Assembly.GetName().Name);
```

<a name="entry-csharp-using-internal-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · .NET 10](https://learn.microsoft.com/dotnet/api/?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-using-mp3sharpdecodingdecoderslayeri"></a>
## `using MP3Sharp.Decoding.Decoders.LayerI;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-zweck"></a>
### Zweck

Enthält die Implementierung der MPEG-Layer-I-Teilbanddecodierung.

Beispieltyp `SubbandLayer1`.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-wann-verwenden"></a>
### Wann verwenden

Untersuche `SubbandLayer1` mit einer MPEG-Layer-I-Testdatei, wenn der Fehler die Subbandverarbeitung betrifft.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using MP3Sharp.Decoding.Decoders.LayerI;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerI;

System.Console.WriteLine(typeof(SubbandLayer1).Name);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using MP3Sharp.Decoding.Decoders.LayerI;
using System;

Console.WriteLine(typeof(SubbandLayer1).GetConstructors().Length);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-verwandte-themen"></a>
### Verwandte Themen

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-using-mp3sharpdecodingdecoderslayerii"></a>
## `using MP3Sharp.Decoding.Decoders.LayerII;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-zweck"></a>
### Zweck

Enthält die Implementierung der MPEG-Layer-II-Teilbanddecodierung.

Beispieltyp `SubbandLayer2`.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-wann-verwenden"></a>
### Wann verwenden

Prüfe `SubbandLayer2` mit einer MPEG-Layer-II-Testdatei, wenn du Bitzuweisung und Subbanddekodierung untersuchst.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using MP3Sharp.Decoding.Decoders.LayerII;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerII;

System.Console.WriteLine(typeof(SubbandLayer2).Name);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using MP3Sharp.Decoding.Decoders.LayerII;
using System;

Console.WriteLine(typeof(SubbandLayer2).GetConstructors().Length);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-verwandte-themen"></a>
### Verwandte Themen

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-using-mp3sharpdecodingdecoderslayeriii"></a>
## `using MP3Sharp.Decoding.Decoders.LayerIII;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-zweck"></a>
### Zweck

Definiert Metadaten zu Granulen und Skalierungsfaktoren in MPEG Layer III.

Beispieltyp `GranuleInfo`.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-wann-verwenden"></a>
### Wann verwenden

Nutze `GranuleInfo`, um bei der MPEG-Layer-III-Diagnose Granulen-Metadaten eines bestimmten Frames und Kanals zu vergleichen.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using MP3Sharp.Decoding.Decoders.LayerIII;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerIII;

System.Console.WriteLine(typeof(GranuleInfo).Name);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using MP3Sharp.Decoding.Decoders.LayerIII;
using System;

Console.WriteLine(typeof(GranuleInfo).GetFields().Length);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-verwandte-themen"></a>
### Verwandte Themen

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-decoding-decoders"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-using-mp3sharpdecodingdecoders"></a>
## `using MP3Sharp.Decoding.Decoders;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-zweck"></a>
### Zweck

Definiert die Decoder-Schnittstelle und die Implementierungen für einzelne MPEG-Schichten.

Beispieltyp `IFrameDecoder`.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-wann-verwenden"></a>
### Wann verwenden

Prüfe die `IFrameDecoder`-Implementierung, um den Decoder für einen bestimmten MPEG-Layer zu ermitteln.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using MP3Sharp.Decoding.Decoders;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-decoding-decoders-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using MP3Sharp.Decoding.Decoders;

System.Console.WriteLine(typeof(IFrameDecoder).Name);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using MP3Sharp.Decoding.Decoders;
using System;

Console.WriteLine(typeof(IFrameDecoder).IsAssignableFrom(typeof(LayerIDecoder)));
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-verwandte-themen"></a>
### Verwandte Themen

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-decoding"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding)

<a name="entry-csharp-using-mp3sharp-decoding-using-mp3sharpdecoding"></a>
## `using MP3Sharp.Decoding;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-decoding-zweck"></a>
### Zweck

Enthält den Bitstream-Reader, den Decoder und die Frame-Metadaten für MP3.

Beispieltyp `Decoder`.

<a name="entry-csharp-using-mp3sharp-decoding-wann-verwenden"></a>
### Wann verwenden

Teste `Decoder` mit einem bekannten MP3-Frame, um einen Lese- oder Dekodierfehler einzugrenzen.

<a name="entry-csharp-using-mp3sharp-decoding-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using MP3Sharp.Decoding;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-decoding-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using MP3Sharp.Decoding;

System.Console.WriteLine(typeof(Decoder).Name);
```

<a name="entry-csharp-using-mp3sharp-decoding-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using MP3Sharp.Decoding;
using System;

Console.WriteLine(typeof(Decoder).GetConstructors().Length);
```

<a name="entry-csharp-using-mp3sharp-decoding-verwandte-themen"></a>
### Verwandte Themen

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-io"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io)

<a name="entry-csharp-using-mp3sharp-io-using-mp3sharpio"></a>
## `using MP3Sharp.IO;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-io-zweck"></a>
### Zweck

Enthält Hilfsfunktionen für RIFF/WAV-Daten und gepufferte Audioausgabe.

Beispieltyp `WaveFile`.

<a name="entry-csharp-using-mp3sharp-io-wann-verwenden"></a>
### Wann verwenden

Verwende `WaveFile`, wenn ein Decoder-Test PCM-Daten zum Anhören oder Vergleichen als RIFF/WAV speichern soll.

<a name="entry-csharp-using-mp3sharp-io-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using MP3Sharp.IO;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-io-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using MP3Sharp.IO;

System.Console.WriteLine(typeof(WaveFile).Name);
```

<a name="entry-csharp-using-mp3sharp-io-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using MP3Sharp.IO;
using System;

Console.WriteLine(typeof(WaveFile).BaseType?.Name);
```

<a name="entry-csharp-using-mp3sharp-io-verwandte-themen"></a>
### Verwandte Themen

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-support"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support)

<a name="entry-csharp-using-mp3sharp-support-using-mp3sharpsupport"></a>
## `using MP3Sharp.Support;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-support-zweck"></a>
### Zweck

Enthält Kompatibilitätshilfen für die MP3-Decoder-Implementierung.

Beispieltyp `SupportClass`.

<a name="entry-csharp-using-mp3sharp-support-wann-verwenden"></a>
### Wann verwenden

Schlage `SupportClass` nach, wenn übernommener MP3-Decoder-Code weiterhin ihre Kompatibilitätsmethoden nutzt.

<a name="entry-csharp-using-mp3sharp-support-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using MP3Sharp.Support;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-support-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using MP3Sharp.Support;

System.Console.WriteLine(typeof(SupportClass).Name);
```

<a name="entry-csharp-using-mp3sharp-support-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using MP3Sharp.Support;
using System;

Console.WriteLine(typeof(SupportClass).Assembly.GetName().Name);
```

<a name="entry-csharp-using-mp3sharp-support-verwandte-themen"></a>
### Verwandte Themen

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp)

<a name="entry-csharp-using-mp3sharp-using-mp3sharp"></a>
## `using MP3Sharp;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-zweck"></a>
### Zweck

Stellt einen Stream bereit, der MP3-Frames in PCM-Daten decodiert.

Beispieltyp `MP3Stream`.

<a name="entry-csharp-using-mp3sharp-wann-verwenden"></a>
### Wann verwenden

Nutze `MP3Stream`, wenn eine Audiokomponente aus komprimierten MP3-Frames einen `Stream` mit PCM-Daten lesen soll.

<a name="entry-csharp-using-mp3sharp-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using MP3Sharp;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using MP3Sharp;

System.Console.WriteLine(typeof(MP3Stream).Name);
```

<a name="entry-csharp-using-mp3sharp-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using MP3Sharp;
using System;

Console.WriteLine(typeof(System.IO.Stream).IsAssignableFrom(typeof(MP3Stream)));
```

<a name="entry-csharp-using-mp3sharp-verwandte-themen"></a>
### Verwandte Themen

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-microsoft-csharp-runtimebinder"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder)

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-using-microsoftcsharpruntimebinder"></a>
## `using Microsoft.CSharp.RuntimeBinder;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-zweck"></a>
### Zweck

Laufzeitbindung für dynamische Operationen in C#.

Beispieltyp `RuntimeBinderException`.

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-wann-verwenden"></a>
### Wann verwenden

Fange RuntimeBinderException ab, wenn ein erwartetes Member eines dynamischen Objekts fehlt.

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using Microsoft.CSharp.RuntimeBinder;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `Microsoft.CSharp.dll`

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using Microsoft.CSharp.RuntimeBinder;

System.Console.WriteLine(typeof(RuntimeBinderException).Name);
```

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using Microsoft.CSharp.RuntimeBinder;

dynamic value = "ore";
try { Console.WriteLine(value.MissingName); }
catch (RuntimeBinderException) { Console.WriteLine("Member unavailable"); }
```

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · Microsoft.CSharp.RuntimeBinder](https://learn.microsoft.com/dotnet/api/microsoft.csharp.runtimebinder?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.csharp.runtimebinder?view=net-10.0`


<a name="entry-csharp-using-microsoft-csharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp)

<a name="entry-csharp-using-microsoft-csharp-using-microsoftcsharp"></a>
## `using Microsoft.CSharp;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-csharp-zweck"></a>
### Zweck

C#-Provider für ältere CodeDOM-Generatoren.

Beispieltyp `CSharpCodeProvider`.

<a name="entry-csharp-using-microsoft-csharp-wann-verwenden"></a>
### Wann verwenden

Verwende ihn in einer bestehenden CodeDOM-Pipeline mit dem Paket System.CodeDom. FileExtension lässt sich ohne Compilerprozess lesen.

<a name="entry-csharp-using-microsoft-csharp-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using Microsoft.CSharp;`
- Assemblys `System.CodeDom.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.CodeDom.dll`

<a name="entry-csharp-using-microsoft-csharp-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using Microsoft.CSharp;

System.Console.WriteLine(typeof(CSharpCodeProvider).Name);
```

<a name="entry-csharp-using-microsoft-csharp-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using Microsoft.CSharp;

using var provider = new CSharpCodeProvider();
Console.WriteLine(provider.FileExtension);
```

<a name="entry-csharp-using-microsoft-csharp-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · Microsoft.CSharp](https://learn.microsoft.com/dotnet/api/microsoft.csharp?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.csharp?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-microsoft-codeanalysis-csharp-scripting"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting)

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-scripting-using-microsoftcodeanalysiscsharpscripting"></a>
## `using Microsoft.CodeAnalysis.CSharp.Scripting;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-scripting-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.CompilerHost/CSharpScriptCompiler.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-scripting-importbeispiel"></a>
### Importbeispiel

```csharp
using Microsoft.CodeAnalysis.CSharp.Scripting;
```


<a name="entry-csharp-using-microsoft-codeanalysis-csharp-syntax"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax)

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-syntax-using-microsoftcodeanalysiscsharpsyntax"></a>
## `using Microsoft.CodeAnalysis.CSharp.Syntax;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-syntax-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceAnalysis.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceSymbols.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CSharpApiCallCatalog.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-syntax-importbeispiel"></a>
### Importbeispiel

```csharp
using Microsoft.CodeAnalysis.CSharp.Syntax;
```


<a name="entry-csharp-using-microsoft-codeanalysis-csharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp)

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-using-microsoftcodeanalysiscsharp"></a>
## `using Microsoft.CodeAnalysis.CSharp;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceAnalysis.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceSymbols.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CSharpApiCallCatalog.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-importbeispiel"></a>
### Importbeispiel

```csharp
using Microsoft.CodeAnalysis.CSharp;
```


<a name="entry-csharp-using-microsoft-codeanalysis-completion"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion)

<a name="entry-csharp-using-microsoft-codeanalysis-completion-using-microsoftcodeanalysiscompletion"></a>
## `using Microsoft.CodeAnalysis.Completion;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-microsoft-codeanalysis-completion-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.CompilerHost/CSharpLanguageService.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-completion-importbeispiel"></a>
### Importbeispiel

```csharp
using Microsoft.CodeAnalysis.Completion;
```


<a name="entry-csharp-using-microsoft-codeanalysis-findsymbols"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols)

<a name="entry-csharp-using-microsoft-codeanalysis-findsymbols-using-microsoftcodeanalysisfindsymbols"></a>
## `using Microsoft.CodeAnalysis.FindSymbols;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-microsoft-codeanalysis-findsymbols-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.CompilerHost/CSharpLanguageService.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-findsymbols-importbeispiel"></a>
### Importbeispiel

```csharp
using Microsoft.CodeAnalysis.FindSymbols;
```


<a name="entry-csharp-using-microsoft-codeanalysis-operations"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations)

<a name="entry-csharp-using-microsoft-codeanalysis-operations-using-microsoftcodeanalysisoperations"></a>
## `using Microsoft.CodeAnalysis.Operations;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-microsoft-codeanalysis-operations-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.CompilerHost/CSharpCancellationRewriter.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-operations-importbeispiel"></a>
### Importbeispiel

```csharp
using Microsoft.CodeAnalysis.Operations;
```


<a name="entry-csharp-using-microsoft-codeanalysis-quickinfo"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo)

<a name="entry-csharp-using-microsoft-codeanalysis-quickinfo-using-microsoftcodeanalysisquickinfo"></a>
## `using Microsoft.CodeAnalysis.QuickInfo;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-microsoft-codeanalysis-quickinfo-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.CompilerHost/CSharpLanguageService.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-quickinfo-importbeispiel"></a>
### Importbeispiel

```csharp
using Microsoft.CodeAnalysis.QuickInfo;
```


<a name="entry-csharp-using-microsoft-codeanalysis-scripting"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting)

<a name="entry-csharp-using-microsoft-codeanalysis-scripting-using-microsoftcodeanalysisscripting"></a>
## `using Microsoft.CodeAnalysis.Scripting;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-microsoft-codeanalysis-scripting-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.CompilerHost/CompilerContext.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CSharpScriptCompiler.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-scripting-importbeispiel"></a>
### Importbeispiel

```csharp
using Microsoft.CodeAnalysis.Scripting;
```


<a name="entry-csharp-using-microsoft-codeanalysis-text"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text)

<a name="entry-csharp-using-microsoft-codeanalysis-text-using-microsoftcodeanalysistext"></a>
## `using Microsoft.CodeAnalysis.Text;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-microsoft-codeanalysis-text-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceAnalysis.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CSharpLanguageService.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-text-importbeispiel"></a>
### Importbeispiel

```csharp
using Microsoft.CodeAnalysis.Text;
```


<a name="entry-csharp-using-microsoft-codeanalysis"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis)

<a name="entry-csharp-using-microsoft-codeanalysis-using-microsoftcodeanalysis"></a>
## `using Microsoft.CodeAnalysis;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-microsoft-codeanalysis-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.CompilerHost/CompilerContext.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceAnalysis.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceSymbols.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-importbeispiel"></a>
### Importbeispiel

```csharp
using Microsoft.CodeAnalysis;
```


<a name="entry-csharp-using-microsoft-sqlserver-server"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server)

<a name="entry-csharp-using-microsoft-sqlserver-server-using-microsoftsqlserverserver"></a>
## `using Microsoft.SqlServer.Server;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-sqlserver-server-zweck"></a>
### Zweck

Ältere Hilfstypen für SQL-Server-Datensätze, Metadaten und benutzerdefinierte Typen.

Beispieltyp `SqlMetaData`.

<a name="entry-csharp-using-microsoft-sqlserver-server-wann-verwenden"></a>
### Wann verwenden

Beschreibe das Schema eines Tabellenparameters in einem bestehenden System.Data.SqlClient-Projekt. Prüfe das Providerpaket.

<a name="entry-csharp-using-microsoft-sqlserver-server-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using Microsoft.SqlServer.Server;`
- Assemblys `System.Data.SqlClient.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Data.SqlClient.dll`

<a name="entry-csharp-using-microsoft-sqlserver-server-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using Microsoft.SqlServer.Server;

System.Console.WriteLine(typeof(SqlMetaData).Name);
```

<a name="entry-csharp-using-microsoft-sqlserver-server-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using Microsoft.SqlServer.Server;

var column = new SqlMetaData("Quantity", System.Data.SqlDbType.Int);
Console.WriteLine(column.Name);
```

<a name="entry-csharp-using-microsoft-sqlserver-server-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · Microsoft.SqlServer.Server](https://learn.microsoft.com/dotnet/api/microsoft.sqlserver.server?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.sqlserver.server?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-microsoft-visualbasic-compilerservices"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices)

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-using-microsoftvisualbasiccompilerservices"></a>
## `using Microsoft.VisualBasic.CompilerServices;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-zweck"></a>
### Zweck

Laufzeithelfer für die Regeln des Visual-Basic-Compilers.

Beispieltyp `Conversions`.

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-wann-verwenden"></a>
### Wann verwenden

Verwende sie in einem Adapter, der frühere Visual-Basic-Konvertierungen exakt nachbildet.

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using Microsoft.VisualBasic.CompilerServices;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `Microsoft.VisualBasic.Core.dll`
- Assembly leitet Typen an eine andere DLL weiter `Microsoft.VisualBasic.Core.dll`

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using Microsoft.VisualBasic.CompilerServices;

System.Console.WriteLine(typeof(Conversions).Name);
```

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using Microsoft.VisualBasic.CompilerServices;

int count = Conversions.ToInteger("42");
Console.WriteLine(count + 1);
```

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · Microsoft.VisualBasic.CompilerServices](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic.compilerservices?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic.compilerservices?view=net-10.0`


<a name="entry-csharp-using-microsoft-visualbasic-fileio"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio)

<a name="entry-csharp-using-microsoft-visualbasic-fileio-using-microsoftvisualbasicfileio"></a>
## `using Microsoft.VisualBasic.FileIO;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-visualbasic-fileio-zweck"></a>
### Zweck

Textparser und Dateioperationen aus Visual Basic.

Beispieltyp `TextFieldParser`.

<a name="entry-csharp-using-microsoft-visualbasic-fileio-wann-verwenden"></a>
### Wann verwenden

Lies CSV-Felder mit Anführungszeichen über TextFieldParser.

<a name="entry-csharp-using-microsoft-visualbasic-fileio-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using Microsoft.VisualBasic.FileIO;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `Microsoft.VisualBasic.Core.dll`
- Assembly leitet Typen an eine andere DLL weiter `Microsoft.VisualBasic.Core.dll`

<a name="entry-csharp-using-microsoft-visualbasic-fileio-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using Microsoft.VisualBasic.FileIO;

System.Console.WriteLine(typeof(TextFieldParser).Name);
```

<a name="entry-csharp-using-microsoft-visualbasic-fileio-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using Microsoft.VisualBasic.FileIO;

using var input = new System.IO.StringReader("\"Iron, pure\",42");
using var parser = new TextFieldParser(input);
parser.SetDelimiters(",");
Console.WriteLine(parser.ReadFields()![0]);
```

<a name="entry-csharp-using-microsoft-visualbasic-fileio-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · Microsoft.VisualBasic.FileIO](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic.fileio?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic.fileio?view=net-10.0`


<a name="entry-csharp-using-microsoft-visualbasic"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic)

<a name="entry-csharp-using-microsoft-visualbasic-using-microsoftvisualbasic"></a>
## `using Microsoft.VisualBasic;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-visualbasic-zweck"></a>
### Zweck

Wiederverwendbare Zeichenfolgen- und Konvertierungsfunktionen aus Visual Basic.

Beispieltyp `Strings`.

<a name="entry-csharp-using-microsoft-visualbasic-wann-verwenden"></a>
### Wann verwenden

Übernimm die Semantik einer portierten VB-Routine, die die letzten Zeichen einer Kennung extrahiert.

<a name="entry-csharp-using-microsoft-visualbasic-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using Microsoft.VisualBasic;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `Microsoft.VisualBasic.Core.dll`
- Assembly leitet Typen an eine andere DLL weiter `Microsoft.VisualBasic.Core.dll`, `System.CodeDom.dll`

<a name="entry-csharp-using-microsoft-visualbasic-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using Microsoft.VisualBasic;

System.Console.WriteLine(typeof(Strings).Name);
```

<a name="entry-csharp-using-microsoft-visualbasic-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using Microsoft.VisualBasic;

Console.WriteLine(Strings.Right("ore-0042", 4));
```

<a name="entry-csharp-using-microsoft-visualbasic-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · Microsoft.VisualBasic](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic?view=net-10.0`


<a name="entry-csharp-using-microsoft-web-webview2-core"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core)

<a name="entry-csharp-using-microsoft-web-webview2-core-using-microsoftwebwebview2core"></a>
## `using Microsoft.Web.WebView2.Core;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-microsoft-web-webview2-core-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.TheiaHost/Program.cs`
- `Project_Manager/src/ClassicUO.Manager/ManagerWebViewResources.cs`
- `Project_Manager/src/ClassicUO.Manager/Program.cs`

<a name="entry-csharp-using-microsoft-web-webview2-core-importbeispiel"></a>
### Importbeispiel

```csharp
using Microsoft.Web.WebView2.Core;
```


<a name="entry-csharp-using-microsoft-web-webview2-winforms"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms)

<a name="entry-csharp-using-microsoft-web-webview2-winforms-using-microsoftwebwebview2winforms"></a>
## `using Microsoft.Web.WebView2.WinForms;`

[C#](DE-CSharp-Using-Index)

Der Namespace wird im Projektquellcode verwendet. Für den Import muss die zugehörige Assembly referenziert sein.

<a name="entry-csharp-using-microsoft-web-webview2-winforms-verwendung"></a>
### Verwendung

- `Project_Full/src/ClassicUO.TheiaHost/Program.cs`
- `Project_Manager/src/ClassicUO.Manager/ManagerWebViewLifecycle.cs`
- `Project_Manager/src/ClassicUO.Manager/Program.cs`

<a name="entry-csharp-using-microsoft-web-webview2-winforms-importbeispiel"></a>
### Importbeispiel

```csharp
using Microsoft.Web.WebView2.WinForms;
```


<a name="entry-csharp-using-microsoft-win32-safehandles"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles)

<a name="entry-csharp-using-microsoft-win32-safehandles-using-microsoftwin32safehandles"></a>
## `using Microsoft.Win32.SafeHandles;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-win32-safehandles-zweck"></a>
### Zweck

Verwaltete Wrapper für native Handles.

Beispieltyp `SafeFileHandle`.

<a name="entry-csharp-using-microsoft-win32-safehandles-wann-verwenden"></a>
### Wann verwenden

Lege beim Einbinden eines nativen Handles die Lebensdauer fest. Setze ownsHandle, wenn der Wrapper für die Freigabe zuständig ist.

<a name="entry-csharp-using-microsoft-win32-safehandles-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using Microsoft.Win32.SafeHandles;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `Microsoft.Win32.Registry.dll`, `System.Diagnostics.Process.dll`, `System.IO.MemoryMappedFiles.dll`, `System.IO.Pipes.dll`, `System.Private.CoreLib.dll`, `System.Security.Cryptography.dll`, `System.Security.Principal.Windows.dll`
- Assembly leitet Typen an eine andere DLL weiter `Microsoft.Win32.Registry.dll`, `System.Diagnostics.Process.dll`, `System.IO.MemoryMappedFiles.dll`, `System.IO.Pipes.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Cryptography.dll`, `System.Security.Principal.Windows.dll`

<a name="entry-csharp-using-microsoft-win32-safehandles-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using Microsoft.Win32.SafeHandles;

System.Console.WriteLine(typeof(SafeFileHandle).Name);
```

<a name="entry-csharp-using-microsoft-win32-safehandles-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using Microsoft.Win32.SafeHandles;

using var sentinel = new SafeFileHandle(IntPtr.Zero, ownsHandle: false);
Console.WriteLine(sentinel.IsInvalid);
```

<a name="entry-csharp-using-microsoft-win32-safehandles-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · Microsoft.Win32.SafeHandles](https://learn.microsoft.com/dotnet/api/microsoft.win32.safehandles?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.win32.safehandles?view=net-10.0`


<a name="entry-csharp-using-microsoft-win32"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32)

<a name="entry-csharp-using-microsoft-win32-using-microsoftwin32"></a>
## `using Microsoft.Win32;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-win32-zweck"></a>
### Zweck

Windows-Registrierung mit Schlüsseln, Stammknoten und Ansichten.

Beispieltyp `RegistryHive`.

<a name="entry-csharp-using-microsoft-win32-wann-verwenden"></a>
### Wann verwenden

Beschreibe den Speicherbereich einer Einstellung mit RegistryHive in einem Windows-Werkzeug.

<a name="entry-csharp-using-microsoft-win32-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using Microsoft.Win32;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `Microsoft.Win32.Registry.dll`
- Assembly leitet Typen an eine andere DLL weiter `Microsoft.Win32.Registry.dll`, `Microsoft.Win32.SystemEvents.dll`

<a name="entry-csharp-using-microsoft-win32-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using Microsoft.Win32;

System.Console.WriteLine(typeof(RegistryHive).Name);
```

<a name="entry-csharp-using-microsoft-win32-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using Microsoft.Win32;

if (OperatingSystem.IsWindows())
{
    RegistryHive scope = RegistryHive.CurrentUser;
    Console.WriteLine(scope);
}
```

<a name="entry-csharp-using-microsoft-win32-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · Microsoft.Win32](https://learn.microsoft.com/dotnet/api/microsoft.win32?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.win32?view=net-10.0`


<a name="entry-csharp-using-microsoft-xna-framework-audio"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio)

<a name="entry-csharp-using-microsoft-xna-framework-audio-using-microsoftxnaframeworkaudio"></a>
## `using Microsoft.Xna.Framework.Audio;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-audio-zweck"></a>
### Zweck

Soundeffekte, gestreamtes Audio und Kanalkonfigurationen in FNA.

Beispieltyp `AudioChannels`.

<a name="entry-csharp-using-microsoft-xna-framework-audio-wann-verwenden"></a>
### Wann verwenden

Speichere das erwartete Kanallayout in den Metadaten eines Audioclips.

<a name="entry-csharp-using-microsoft-xna-framework-audio-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using Microsoft.Xna.Framework.Audio;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-audio-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using Microsoft.Xna.Framework.Audio;

System.Console.WriteLine(typeof(AudioChannels).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-audio-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using Microsoft.Xna.Framework.Audio;

AudioChannels layout = AudioChannels.Stereo;
Console.WriteLine((int)layout);
```

<a name="entry-csharp-using-microsoft-xna-framework-audio-verwandte-themen"></a>
### Verwandte Themen

- [FNA](https://fna-xna.github.io/)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-content"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content)

<a name="entry-csharp-using-microsoft-xna-framework-content-using-microsoftxnaframeworkcontent"></a>
## `using Microsoft.Xna.Framework.Content;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-content-zweck"></a>
### Zweck

Asset-Laden und Serialisierungsmetadaten für kompilierte XNA/FNA-Inhalte.

Beispieltyp `ContentSerializerAttribute`.

<a name="entry-csharp-using-microsoft-xna-framework-content-wann-verwenden"></a>
### Wann verwenden

Lies die Optionen eines Inhaltsmodells vor dem Start der Grafik- oder Audio-Laufzeit.

<a name="entry-csharp-using-microsoft-xna-framework-content-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using Microsoft.Xna.Framework.Content;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-content-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using Microsoft.Xna.Framework.Content;

System.Console.WriteLine(typeof(ContentSerializerAttribute).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-content-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using Microsoft.Xna.Framework.Content;

var field = new ContentSerializerAttribute { Optional = true };
Console.WriteLine(field.Optional);
```

<a name="entry-csharp-using-microsoft-xna-framework-content-verwandte-themen"></a>
### Verwandte Themen

- [FNA](https://fna-xna.github.io/)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-design"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design)

<a name="entry-csharp-using-microsoft-xna-framework-design-using-microsoftxnaframeworkdesign"></a>
## `using Microsoft.Xna.Framework.Design;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-design-zweck"></a>
### Zweck

Konverter für mathematische FNA-Typen und Entwurfszeitwerte.

Beispieltyp `Vector2Converter`.

<a name="entry-csharp-using-microsoft-xna-framework-design-wann-verwenden"></a>
### Wann verwenden

Untersuche oder konvertiere einen Vektor in einer Eigenschaftenansicht mit TypeConverter-Unterstützung.

<a name="entry-csharp-using-microsoft-xna-framework-design-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using Microsoft.Xna.Framework.Design;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-design-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using Microsoft.Xna.Framework.Design;

System.Console.WriteLine(typeof(Vector2Converter).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-design-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using Microsoft.Xna.Framework.Design;

var converter = new Vector2Converter();
Console.WriteLine(converter.CanConvertTo(typeof(string)));
```

<a name="entry-csharp-using-microsoft-xna-framework-design-verwandte-themen"></a>
### Verwandte Themen

- [FNA](https://fna-xna.github.io/)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector)

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-using-microsoftxnaframeworkgraphicspackedvector"></a>
## `using Microsoft.Xna.Framework.Graphics.PackedVector;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-zweck"></a>
### Zweck

Kompakte Darstellungen von Vertex- und Pixelkomponenten.

Beispieltyp `HalfVector2`.

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-wann-verwenden"></a>
### Wann verwenden

Speichere zwei Gleitkommawerte im Halbpräzisionsformat eines Assets und entpacke sie zur Prüfung.

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using Microsoft.Xna.Framework.Graphics.PackedVector;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using Microsoft.Xna.Framework.Graphics.PackedVector;

System.Console.WriteLine(typeof(HalfVector2).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using Microsoft.Xna.Framework.Graphics.PackedVector;

var packed = new HalfVector2(0.5f, 1f);
Console.WriteLine(packed.ToVector2().X);
```

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-verwandte-themen"></a>
### Verwandte Themen

- [FNA](https://fna-xna.github.io/)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-graphics"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics)

<a name="entry-csharp-using-microsoft-xna-framework-graphics-using-microsoftxnaframeworkgraphics"></a>
## `using Microsoft.Xna.Framework.Graphics;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-graphics-zweck"></a>
### Zweck

Grafikgeräte, Texturen, Effekte, Kameraprojektion und Zeichenaufrufe.

Beispieltyp `Viewport`.

<a name="entry-csharp-using-microsoft-xna-framework-graphics-wann-verwenden"></a>
### Wann verwenden

Beschreibe den sichtbaren Bereich eines Overlays und berechne sein Seitenverhältnis.

<a name="entry-csharp-using-microsoft-xna-framework-graphics-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using Microsoft.Xna.Framework.Graphics;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.Renderer.dll`, `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-graphics-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using Microsoft.Xna.Framework.Graphics;

System.Console.WriteLine(typeof(Viewport).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-graphics-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using Microsoft.Xna.Framework.Graphics;

var viewport = new Viewport(0, 0, 1920, 1080);
Console.WriteLine(viewport.AspectRatio);
```

<a name="entry-csharp-using-microsoft-xna-framework-graphics-verwandte-themen"></a>
### Verwandte Themen

- [FNA](https://fna-xna.github.io/)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-input-touch"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch)

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-using-microsoftxnaframeworkinputtouch"></a>
## `using Microsoft.Xna.Framework.Input.Touch;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-zweck"></a>
### Zweck

Berührungspunkte, Gesten und Geräteeigenschaften für Touch-Eingaben.

Beispieltyp `TouchLocationState`.

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-wann-verwenden"></a>
### Wann verwenden

Verarbeite im Eingabeadapter Tippen, Ziehen und Loslassen als Zustandswechsel.

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using Microsoft.Xna.Framework.Input.Touch;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using Microsoft.Xna.Framework.Input.Touch;

System.Console.WriteLine(typeof(TouchLocationState).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using Microsoft.Xna.Framework.Input.Touch;

TouchLocationState state = TouchLocationState.Pressed;
Console.WriteLine(state == TouchLocationState.Pressed);
```

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-verwandte-themen"></a>
### Verwandte Themen

- [FNA](https://fna-xna.github.io/)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-input"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input)

<a name="entry-csharp-using-microsoft-xna-framework-input-using-microsoftxnaframeworkinput"></a>
## `using Microsoft.Xna.Framework.Input;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-input-zweck"></a>
### Zweck

Tastatur, Gamepad, Maus und zugehörige Zustände.

Beispieltyp `Keys`.

<a name="entry-csharp-using-microsoft-xna-framework-input-wann-verwenden"></a>
### Wann verwenden

Speichere die ausgewählte Kurztaste in einer Tastenbelegung vor der Abfrage der Hardware.

<a name="entry-csharp-using-microsoft-xna-framework-input-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using Microsoft.Xna.Framework.Input;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-input-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using Microsoft.Xna.Framework.Input;

System.Console.WriteLine(typeof(Keys).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-input-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using Microsoft.Xna.Framework.Input;

Keys hotkey = Keys.F5;
Console.WriteLine(hotkey);
```

<a name="entry-csharp-using-microsoft-xna-framework-input-verwandte-themen"></a>
### Verwandte Themen

- [FNA](https://fna-xna.github.io/)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-media"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media)

<a name="entry-csharp-using-microsoft-xna-framework-media-using-microsoftxnaframeworkmedia"></a>
## `using Microsoft.Xna.Framework.Media;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-media-zweck"></a>
### Zweck

Medienwiedergabe und Zustände von Audiodateien oder Videos.

Beispieltyp `MediaState`.

<a name="entry-csharp-using-microsoft-xna-framework-media-wann-verwenden"></a>
### Wann verwenden

Aktualisiere eine Anzeige anhand des Wiedergabestatus. Das Beispiel beschreibt eine Wiedergabepause.

<a name="entry-csharp-using-microsoft-xna-framework-media-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using Microsoft.Xna.Framework.Media;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-media-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using Microsoft.Xna.Framework.Media;

System.Console.WriteLine(typeof(MediaState).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-media-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using Microsoft.Xna.Framework.Media;

MediaState state = MediaState.Paused;
Console.WriteLine(state == MediaState.Playing ? "Playing" : "Idle");
```

<a name="entry-csharp-using-microsoft-xna-framework-media-verwandte-themen"></a>
### Verwandte Themen

- [FNA](https://fna-xna.github.io/)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-storage"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage)

<a name="entry-csharp-using-microsoft-xna-framework-storage-using-microsoftxnaframeworkstorage"></a>
## `using Microsoft.Xna.Framework.Storage;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-storage-zweck"></a>
### Zweck

XNA-kompatible Speichergeräte und Container für Sicherungsdaten.

Beispieltyp `StorageContainer`.

<a name="entry-csharp-using-microsoft-xna-framework-storage-wann-verwenden"></a>
### Wann verwenden

Prüfe die Speicher-API einer Portierung. Der Zugriff auf Sicherungsdaten erfordert einen initialisierten Container.

<a name="entry-csharp-using-microsoft-xna-framework-storage-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using Microsoft.Xna.Framework.Storage;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-storage-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using Microsoft.Xna.Framework.Storage;

System.Console.WriteLine(typeof(StorageContainer).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-storage-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using Microsoft.Xna.Framework.Storage;

Console.WriteLine(typeof(StorageContainer).FullName);
```

<a name="entry-csharp-using-microsoft-xna-framework-storage-verwandte-themen"></a>
### Verwandte Themen

- [FNA](https://fna-xna.github.io/)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework)

<a name="entry-csharp-using-microsoft-xna-framework-using-microsoftxnaframework"></a>
## `using Microsoft.Xna.Framework;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-zweck"></a>
### Zweck

XNA-kompatible Geometrie-, Farb- und Mathematiktypen in FNA.

Beispieltyp `Vector2`.

<a name="entry-csharp-using-microsoft-xna-framework-wann-verwenden"></a>
### Wann verwenden

Berechne einen 2D-Abstand mit Vector2 in einer Karten- oder Layoutfunktion.

<a name="entry-csharp-using-microsoft-xna-framework-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using Microsoft.Xna.Framework;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using Microsoft.Xna.Framework;

System.Console.WriteLine(typeof(Vector2).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using Microsoft.Xna.Framework;

Console.WriteLine(Vector2.Distance(new Vector2(0, 0), new Vector2(3, 4)));
```

<a name="entry-csharp-using-microsoft-xna-framework-verwandte-themen"></a>
### Verwandte Themen

- [FNA](https://fna-xna.github.io/)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-sdl2"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2)

<a name="entry-csharp-using-sdl2-using-sdl2"></a>
## `using SDL2;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-sdl2-zweck"></a>
### Zweck

Stellt die native SDL-2-Schnittstelle für die Grafik- und Eingabekomponente bereit.

Beispieltyp `SDL`.

<a name="entry-csharp-using-sdl2-wann-verwenden"></a>
### Wann verwenden

Prüfe die `SDL`-Bindung von SDL 2, wenn ein Grafikclient-Test den nativen Provider für Fenster und Eingabe ermitteln soll.

<a name="entry-csharp-using-sdl2-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using SDL2;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `FNA.dll`

<a name="entry-csharp-using-sdl2-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using SDL2;

System.Console.WriteLine(typeof(SDL).Name);
```

<a name="entry-csharp-using-sdl2-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using SDL2;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

<a name="entry-csharp-using-sdl2-verwandte-themen"></a>
### Verwandte Themen

- [FNA](https://fna-xna.github.io/)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-sdl3"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3)

<a name="entry-csharp-using-sdl3-using-sdl3"></a>
## `using SDL3;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-sdl3-zweck"></a>
### Zweck

Stellt die native SDL-3-Schnittstelle für eine unterstützte Grafik- und Eingabekomponente bereit.

Beispieltyp `SDL`.

<a name="entry-csharp-using-sdl3-wann-verwenden"></a>
### Wann verwenden

Prüfe die `SDL`-Bindung von SDL 3 bei der Validierung des konfigurierten Providers und der nativen Bibliothekskompatibilität.

<a name="entry-csharp-using-sdl3-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using SDL3;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `FNA.dll`

<a name="entry-csharp-using-sdl3-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using SDL3;

System.Console.WriteLine(typeof(SDL).Name);
```

<a name="entry-csharp-using-sdl3-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using SDL3;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

<a name="entry-csharp-using-sdl3-verwandte-themen"></a>
### Verwandte Themen

- [FNA](https://fna-xna.github.io/)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-stbrectpacksharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp)

<a name="entry-csharp-using-stbrectpacksharp-using-stbrectpacksharp"></a>
## `using StbRectPackSharp;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-stbrectpacksharp-zweck"></a>
### Zweck

Stellt Bausteine zum Packen von Rechtecken für Texturatlanten bereit.

Beispieltyp `Packer`.

<a name="entry-csharp-using-stbrectpacksharp-wann-verwenden"></a>
### Wann verwenden

Setze `Packer` im Renderer ein, um rechteckige Bereiche für mehrere kleine Sprites in einem Texturatlas zu vergeben.

<a name="entry-csharp-using-stbrectpacksharp-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using StbRectPackSharp;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.Utility.dll`

<a name="entry-csharp-using-stbrectpacksharp-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using StbRectPackSharp;

System.Console.WriteLine(typeof(Packer).Name);
```

<a name="entry-csharp-using-stbrectpacksharp-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using StbRectPackSharp;
using System;

Console.WriteLine(typeof(Packer).Assembly.GetName().Name);
```

<a name="entry-csharp-using-stbrectpacksharp-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-stbtexteditsharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp)

<a name="entry-csharp-using-stbtexteditsharp-using-stbtexteditsharp"></a>
## `using StbTextEditSharp;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-stbtexteditsharp-zweck"></a>
### Zweck

Stellt Bausteine für Bearbeitungszustand, Cursor, Auswahl und Rückgängig-Funktion in Textfeldern bereit.

Beispieltyp `TextEdit`.

<a name="entry-csharp-using-stbtexteditsharp-wann-verwenden"></a>
### Wann verwenden

Verwende `TextEdit` für ein eigenes Eingabefeld, dessen Cursor, Auswahl und Rückgängig-Verlauf unabhängig vom Rendern verwaltet werden.

<a name="entry-csharp-using-stbtexteditsharp-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using StbTextEditSharp;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.Utility.dll`

<a name="entry-csharp-using-stbtexteditsharp-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using StbTextEditSharp;

System.Console.WriteLine(typeof(TextEdit).Name);
```

<a name="entry-csharp-using-stbtexteditsharp-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using StbTextEditSharp;
using System;

Console.WriteLine(typeof(TextEdit).Assembly.GetName().Name);
```

<a name="entry-csharp-using-stbtexteditsharp-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-buffers-binary"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary)

<a name="entry-csharp-using-system-buffers-binary-using-systembuffersbinary"></a>
## `using System.Buffers.Binary;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-buffers-binary-zweck"></a>
### Zweck

Lesen und Schreiben binärer Werte in definierter Byte-Reihenfolge.

Beispieltyp `BinaryPrimitives`.

<a name="entry-csharp-using-system-buffers-binary-wann-verwenden"></a>
### Wann verwenden

Lies ein Kopfzeilenfeld entsprechend der Reihenfolge des Dateiformats.

<a name="entry-csharp-using-system-buffers-binary-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Buffers.Binary;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Memory.dll`, `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-buffers-binary-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Buffers.Binary;

System.Console.WriteLine(typeof(BinaryPrimitives).Name);
```

<a name="entry-csharp-using-system-buffers-binary-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Buffers.Binary;

byte[] field = [0x01, 0x2C];
Console.WriteLine(BinaryPrimitives.ReadUInt16BigEndian(field));
```

<a name="entry-csharp-using-system-buffers-binary-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Buffers.Binary](https://learn.microsoft.com/dotnet/api/system.buffers.binary?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers.binary?view=net-10.0`


<a name="entry-csharp-using-system-buffers-text"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text)

<a name="entry-csharp-using-system-buffers-text-using-systembufferstext"></a>
## `using System.Buffers.Text;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-buffers-text-zweck"></a>
### Zweck

Parser und Formatierer für UTF-8-Puffer.

Beispieltyp `Utf8Parser`.

<a name="entry-csharp-using-system-buffers-text-wann-verwenden"></a>
### Wann verwenden

Lies einen numerischen Präfix und verwende die verbrauchte Byte-Anzahl für das nächste Feld.

<a name="entry-csharp-using-system-buffers-text-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Buffers.Text;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-buffers-text-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Buffers.Text;

System.Console.WriteLine(typeof(Utf8Parser).Name);
```

<a name="entry-csharp-using-system-buffers-text-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Buffers.Text;

if (Utf8Parser.TryParse("42,iron"u8, out int amount, out int consumed))
    Console.WriteLine($"{amount} ({consumed} bytes)");
```

<a name="entry-csharp-using-system-buffers-text-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Buffers.Text](https://learn.microsoft.com/dotnet/api/system.buffers.text?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers.text?view=net-10.0`


<a name="entry-csharp-using-system-buffers"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers)

<a name="entry-csharp-using-system-buffers-using-systembuffers"></a>
## `using System.Buffers;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-buffers-zweck"></a>
### Zweck

Pufferpools und Speicherabstraktionen.

Beispieltyp `ArrayPool<T>`.

<a name="entry-csharp-using-system-buffers-wann-verwenden"></a>
### Wann verwenden

Leihe kurzzeitig benötigte Arrays aus und gib sie im finally-Block zurück.

<a name="entry-csharp-using-system-buffers-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Buffers;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Memory.dll`, `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-buffers-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Buffers;

System.Console.WriteLine(typeof(ArrayPool<int>).Name);
```

<a name="entry-csharp-using-system-buffers-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Buffers;

byte[] buffer = ArrayPool<byte>.Shared.Rent(16);
try { buffer[0] = 42; Console.WriteLine(buffer[0]); }
finally { ArrayPool<byte>.Shared.Return(buffer); }
```

<a name="entry-csharp-using-system-buffers-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Buffers](https://learn.microsoft.com/dotnet/api/system.buffers?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers?view=net-10.0`


<a name="entry-csharp-using-system-codedom-compiler"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler)

<a name="entry-csharp-using-system-codedom-compiler-using-systemcodedomcompiler"></a>
## `using System.CodeDom.Compiler;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-codedom-compiler-zweck"></a>
### Zweck

Metadaten und Werkzeugtypen für Quellcodegeneratoren. GeneratedCodeAttribute gehört zur Laufzeitbibliothek.

Beispieltyp `GeneratedCodeAttribute`.

<a name="entry-csharp-using-system-codedom-compiler-wann-verwenden"></a>
### Wann verwenden

Gib den Namen und die Version des Generators in generierten Deklarationen an.

<a name="entry-csharp-using-system-codedom-compiler-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.CodeDom.Compiler;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.CodeDom.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-codedom-compiler-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.CodeDom.Compiler;

System.Console.WriteLine(typeof(GeneratedCodeAttribute).Name);
```

<a name="entry-csharp-using-system-codedom-compiler-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.CodeDom.Compiler;

var origin = new GeneratedCodeAttribute("ExampleGenerator", "1.0");
Console.WriteLine(origin.Tool);
```

<a name="entry-csharp-using-system-codedom-compiler-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.CodeDom.Compiler](https://learn.microsoft.com/dotnet/api/system.codedom.compiler?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.codedom.compiler?view=net-10.0`


<a name="entry-csharp-using-system-codedom"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom)

<a name="entry-csharp-using-system-codedom-using-systemcodedom"></a>
## `using System.CodeDom;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-codedom-zweck"></a>
### Zweck

Typen, die Quellcode als Objektbaum darstellen.

Beispieltyp `CodeTypeDeclaration`.

<a name="entry-csharp-using-system-codedom-wann-verwenden"></a>
### Wann verwenden

Beschreibe eine Klasse und ihre Member, bevor eine bestehende CodeDOM-Pipeline daraus Quelltext rendert. Benötigt System.CodeDom.

<a name="entry-csharp-using-system-codedom-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.CodeDom;`
- Assemblys `System.CodeDom.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.CodeDom.dll`

<a name="entry-csharp-using-system-codedom-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.CodeDom;

System.Console.WriteLine(typeof(CodeTypeDeclaration).Name);
```

<a name="entry-csharp-using-system-codedom-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.CodeDom;

var model = new CodeTypeDeclaration("LootSummary");
model.Members.Add(new CodeMemberField(typeof(int), "Count"));
Console.WriteLine(model.Members.Count);
```

<a name="entry-csharp-using-system-codedom-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.CodeDom](https://learn.microsoft.com/dotnet/api/system.codedom?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.codedom?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-collections-concurrent"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent)

<a name="entry-csharp-using-system-collections-concurrent-using-systemcollectionsconcurrent"></a>
## `using System.Collections.Concurrent;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-concurrent-zweck"></a>
### Zweck

Threadsichere Sammlungen.

Beispieltyp `ConcurrentQueue<T>`.

<a name="entry-csharp-using-system-collections-concurrent-wann-verwenden"></a>
### Wann verwenden

Übergebe Meldungen zwischen gleichzeitig arbeitenden Aufgaben über ConcurrentQueue.

<a name="entry-csharp-using-system-collections-concurrent-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Collections.Concurrent;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Collections.Concurrent.dll`, `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Collections.Concurrent.dll`, `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-collections-concurrent-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Collections.Concurrent;

System.Console.WriteLine(typeof(ConcurrentQueue<int>).Name);
```

<a name="entry-csharp-using-system-collections-concurrent-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Collections.Concurrent;

var queue = new ConcurrentQueue<string>();
queue.Enqueue("Inventory refreshed");
if (queue.TryDequeue(out var message)) Console.WriteLine(message);
```

<a name="entry-csharp-using-system-collections-concurrent-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Collections.Concurrent](https://learn.microsoft.com/dotnet/api/system.collections.concurrent?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.concurrent?view=net-10.0`


<a name="entry-csharp-using-system-collections-frozen"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen)

<a name="entry-csharp-using-system-collections-frozen-using-systemcollectionsfrozen"></a>
## `using System.Collections.Frozen;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-frozen-zweck"></a>
### Zweck

Nach dem Aufbau schreibgeschützte Sammlungen für schnelle Abfragen.

Beispieltyp `FrozenDictionary<TKey,TValue>`.

<a name="entry-csharp-using-system-collections-frozen-wann-verwenden"></a>
### Wann verwenden

Baue einen festen Katalog einmal auf und nutze ihn für viele Lesezugriffe.

<a name="entry-csharp-using-system-collections-frozen-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Collections.Frozen;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Collections.Immutable.dll`

<a name="entry-csharp-using-system-collections-frozen-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Collections.Frozen;

System.Console.WriteLine(typeof(FrozenDictionary<string,int>).Name);
```

<a name="entry-csharp-using-system-collections-frozen-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Collections.Frozen;
using System.Collections.Generic;

var items = new Dictionary<int, string> { [42] = "iron" }.ToFrozenDictionary();
Console.WriteLine(items[42]);
```

<a name="entry-csharp-using-system-collections-frozen-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Collections.Frozen](https://learn.microsoft.com/dotnet/api/system.collections.frozen?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.frozen?view=net-10.0`


<a name="entry-csharp-using-system-collections-immutable"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable)

<a name="entry-csharp-using-system-collections-immutable-using-systemcollectionsimmutable"></a>
## `using System.Collections.Immutable;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-immutable-zweck"></a>
### Zweck

Unveränderliche Sammlungen mit neuen Versionen bei Änderungen.

Beispieltyp `ImmutableArray<T>`.

<a name="entry-csharp-using-system-collections-immutable-wann-verwenden"></a>
### Wann verwenden

Halte den alten Inventar-Schnappschuss verfügbar, während der nächste entsteht.

<a name="entry-csharp-using-system-collections-immutable-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Collections.Immutable;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Collections.Immutable.dll`

<a name="entry-csharp-using-system-collections-immutable-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Collections.Immutable;

System.Console.WriteLine(typeof(ImmutableArray<int>).Name);
```

<a name="entry-csharp-using-system-collections-immutable-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Collections.Immutable;

var before = ImmutableArray.Create(12, 18);
var after = before.Add(25);
Console.WriteLine($"{before.Length} -> {after.Length}");
```

<a name="entry-csharp-using-system-collections-immutable-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Collections.Immutable](https://learn.microsoft.com/dotnet/api/system.collections.immutable?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable?view=net-10.0`


<a name="entry-csharp-using-system-collections-objectmodel"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel)

<a name="entry-csharp-using-system-collections-objectmodel-using-systemcollectionsobjectmodel"></a>
## `using System.Collections.ObjectModel;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-objectmodel-zweck"></a>
### Zweck

Sammlungs-Wrapper mit Änderungsbenachrichtigungen.

Beispieltyp `ObservableCollection<T>`.

<a name="entry-csharp-using-system-collections-objectmodel-wann-verwenden"></a>
### Wann verwenden

Aktualisiere eine UI-Liste, sobald ein Eintrag hinzukommt.

<a name="entry-csharp-using-system-collections-objectmodel-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Collections.ObjectModel;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.ObjectModel.dll`, `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-collections-objectmodel-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Collections.ObjectModel;

System.Console.WriteLine(typeof(ObservableCollection<int>).Name);
```

<a name="entry-csharp-using-system-collections-objectmodel-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Collections.ObjectModel;

var lines = new ObservableCollection<string>();
lines.CollectionChanged += (_, change) => Console.WriteLine(change.Action);
lines.Add("Ready");
```

<a name="entry-csharp-using-system-collections-objectmodel-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Collections.ObjectModel](https://learn.microsoft.com/dotnet/api/system.collections.objectmodel?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.objectmodel?view=net-10.0`


<a name="entry-csharp-using-system-collections-specialized"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized)

<a name="entry-csharp-using-system-collections-specialized-using-systemcollectionsspecialized"></a>
## `using System.Collections.Specialized;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-specialized-zweck"></a>
### Zweck

Spezialisierte Listen und Schlüssel-Wert-Sammlungen.

Beispieltyp `NameValueCollection`.

<a name="entry-csharp-using-system-collections-specialized-wann-verwenden"></a>
### Wann verwenden

Verarbeite mehrere Werte eines Schlüssels in alten Einstellungen mit NameValueCollection.

<a name="entry-csharp-using-system-collections-specialized-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Collections.Specialized;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Collections.NonGeneric.dll`, `System.Collections.Specialized.dll`, `System.ObjectModel.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Collections.NonGeneric.dll`, `System.Collections.Specialized.dll`, `System.ObjectModel.dll`

<a name="entry-csharp-using-system-collections-specialized-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Collections.Specialized;

System.Console.WriteLine(typeof(NameValueCollection).Name);
```

<a name="entry-csharp-using-system-collections-specialized-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Collections.Specialized;

var options = new NameValueCollection();
options.Add("filter", "ore");
options.Add("filter", "wood");
Console.WriteLine(string.Join(", ", options.GetValues("filter")!));
```

<a name="entry-csharp-using-system-collections-specialized-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Collections.Specialized](https://learn.microsoft.com/dotnet/api/system.collections.specialized?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.specialized?view=net-10.0`


<a name="entry-csharp-using-system-collections"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections)

<a name="entry-csharp-using-system-collections-using-systemcollections"></a>
## `using System.Collections;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-zweck"></a>
### Zweck

Nicht generische Sammlungsschnittstellen und Container.

Beispieltyp `ArrayList`.

<a name="entry-csharp-using-system-collections-wann-verwenden"></a>
### Wann verwenden

Binde eine ältere API an, die IList annimmt und ihre Elemente als object zurückgibt.

<a name="entry-csharp-using-system-collections-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Collections;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Collections.NonGeneric.dll`, `System.Collections.dll`, `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Collections.NonGeneric.dll`, `System.Collections.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-collections-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Collections;

System.Console.WriteLine(typeof(ArrayList).Name);
```

<a name="entry-csharp-using-system-collections-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Collections;

IList oldList = new ArrayList { "iron", "copper" };
Console.WriteLine(oldList.Count);
```

<a name="entry-csharp-using-system-collections-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Collections](https://learn.microsoft.com/dotnet/api/system.collections?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections?view=net-10.0`


<a name="entry-csharp-using-system-componentmodel-dataannotations-schema"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema)

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-using-systemcomponentmodeldataannotationsschema"></a>
## `using System.ComponentModel.DataAnnotations.Schema;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-zweck"></a>
### Zweck

Metadaten zur Zuordnung von Modellmembern zu Datenbankschemas und Spalten.

Beispieltyp `ColumnAttribute`.

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-wann-verwenden"></a>
### Wann verwenden

Gib den vorhandenen Spaltennamen an, wenn der eingesetzte relationale Mapper das Attribut auswertet.

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.ComponentModel.DataAnnotations.Schema;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.ComponentModel.Annotations.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.ComponentModel.Annotations.dll`

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.ComponentModel.DataAnnotations.Schema;

System.Console.WriteLine(typeof(ColumnAttribute).Name);
```

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.ComponentModel.DataAnnotations.Schema;

var mapping = new ColumnAttribute("quantity");
Console.WriteLine(mapping.Name);
```

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.ComponentModel.DataAnnotations.Schema](https://learn.microsoft.com/dotnet/api/system.componentmodel.dataannotations.schema?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.schema?view=net-10.0`


<a name="entry-csharp-using-system-componentmodel-dataannotations"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations)

<a name="entry-csharp-using-system-componentmodel-dataannotations-using-systemcomponentmodeldataannotations"></a>
## `using System.ComponentModel.DataAnnotations;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-componentmodel-dataannotations-zweck"></a>
### Zweck

Deklarative Prüfregeln und Anzeigeinformationen für Datenmodelle.

Beispieltyp `RangeAttribute`.

<a name="entry-csharp-using-system-componentmodel-dataannotations-wann-verwenden"></a>
### Wann verwenden

Prüfe eine Intervallgrenze beim Übernehmen von Einstellungen.

<a name="entry-csharp-using-system-componentmodel-dataannotations-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.ComponentModel.DataAnnotations;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.ComponentModel.Annotations.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.ComponentModel.Annotations.dll`

<a name="entry-csharp-using-system-componentmodel-dataannotations-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.ComponentModel.DataAnnotations;

System.Console.WriteLine(typeof(RangeAttribute).Name);
```

<a name="entry-csharp-using-system-componentmodel-dataannotations-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.ComponentModel.DataAnnotations;

var allowed = new RangeAttribute(1, 60);
Console.WriteLine(allowed.IsValid(30));
```

<a name="entry-csharp-using-system-componentmodel-dataannotations-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.ComponentModel.DataAnnotations](https://learn.microsoft.com/dotnet/api/system.componentmodel.dataannotations?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations?view=net-10.0`


<a name="entry-csharp-using-system-componentmodel-design-serialization"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization)

<a name="entry-csharp-using-system-componentmodel-design-serialization-using-systemcomponentmodeldesignserialization"></a>
## `using System.ComponentModel.Design.Serialization;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-componentmodel-design-serialization-zweck"></a>
### Zweck

Entwurfszeitbeschreibungen zur Rekonstruktion von Komponentenwerten.

Beispieltyp `InstanceDescriptor`.

<a name="entry-csharp-using-system-componentmodel-design-serialization-wann-verwenden"></a>
### Wann verwenden

Halte fest, wie ein Serializer oder Eigenschaftenexporter einen TimeSpan wiederherstellt.

<a name="entry-csharp-using-system-componentmodel-design-serialization-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.ComponentModel.Design.Serialization;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`

<a name="entry-csharp-using-system-componentmodel-design-serialization-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.ComponentModel.Design.Serialization;

System.Console.WriteLine(typeof(InstanceDescriptor).Name);
```

<a name="entry-csharp-using-system-componentmodel-design-serialization-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.ComponentModel.Design.Serialization;

var ctor = typeof(TimeSpan).GetConstructor(new[] { typeof(long) })!;
var recipe = new InstanceDescriptor(ctor, new object[] { TimeSpan.TicksPerSecond });
Console.WriteLine(recipe.Invoke());
```

<a name="entry-csharp-using-system-componentmodel-design-serialization-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.ComponentModel.Design.Serialization](https://learn.microsoft.com/dotnet/api/system.componentmodel.design.serialization?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.design.serialization?view=net-10.0`


<a name="entry-csharp-using-system-componentmodel-design"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design)

<a name="entry-csharp-using-system-componentmodel-design-using-systemcomponentmodeldesign"></a>
## `using System.ComponentModel.Design;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-componentmodel-design-zweck"></a>
### Zweck

Dienste und Erweiterungspunkte für Komponentendesigner.

Beispieltyp `ServiceContainer`.

<a name="entry-csharp-using-system-componentmodel-design-wann-verwenden"></a>
### Wann verwenden

Stelle einen Entwurfshelfer über einen Dienstcontainer bereit, den der Editor beim Schließen freigibt.

<a name="entry-csharp-using-system-componentmodel-design-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.ComponentModel.Design;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.ComponentModel.TypeConverter.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.ComponentModel.TypeConverter.dll`

<a name="entry-csharp-using-system-componentmodel-design-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.ComponentModel.Design;

System.Console.WriteLine(typeof(ServiceContainer).Name);
```

<a name="entry-csharp-using-system-componentmodel-design-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.ComponentModel.Design;

using var services = new ServiceContainer();
services.AddService(typeof(System.Globalization.CultureInfo),
    System.Globalization.CultureInfo.InvariantCulture);
Console.WriteLine(services.GetService(typeof(System.Globalization.CultureInfo)) is not null);
```

<a name="entry-csharp-using-system-componentmodel-design-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.ComponentModel.Design](https://learn.microsoft.com/dotnet/api/system.componentmodel.design?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.design?view=net-10.0`


<a name="entry-csharp-using-system-componentmodel"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel)

<a name="entry-csharp-using-system-componentmodel-using-systemcomponentmodel"></a>
## `using System.ComponentModel;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-componentmodel-zweck"></a>
### Zweck

Komponenten, Eigenschaftsdeskriptoren und Konverter.

Beispieltyp `TypeDescriptor`.

<a name="entry-csharp-using-system-componentmodel-wann-verwenden"></a>
### Wann verwenden

Wandle einen Einstellungswert mit registrierter Typkonvertierung und fester Kultur um.

<a name="entry-csharp-using-system-componentmodel-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.ComponentModel;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.ComponentModel.EventBasedAsync.dll`, `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.ObjectModel.dll`, `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `Microsoft.Win32.Primitives.dll`, `System.ComponentModel.EventBasedAsync.dll`, `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-componentmodel-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.ComponentModel;

System.Console.WriteLine(typeof(TypeDescriptor).Name);
```

<a name="entry-csharp-using-system-componentmodel-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.ComponentModel;

var converter = TypeDescriptor.GetConverter(typeof(int));
Console.WriteLine(converter.ConvertFromInvariantString("42"));
```

<a name="entry-csharp-using-system-componentmodel-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.ComponentModel](https://learn.microsoft.com/dotnet/api/system.componentmodel?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel?view=net-10.0`


<a name="entry-csharp-using-system-configuration-assemblies"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies)

<a name="entry-csharp-using-system-configuration-assemblies-using-systemconfigurationassemblies"></a>
## `using System.Configuration.Assemblies;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-configuration-assemblies-zweck"></a>
### Zweck

Historische Hash- und Kompatibilitätskennungen für Assemblys.

Beispieltyp `AssemblyHashAlgorithm`.

<a name="entry-csharp-using-system-configuration-assemblies-wann-verwenden"></a>
### Wann verwenden

Prüfe die Einträge in den Metadaten eines älteren Pakets oder einer alten Assembly.

<a name="entry-csharp-using-system-configuration-assemblies-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Configuration.Assemblies;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-configuration-assemblies-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Configuration.Assemblies;

System.Console.WriteLine(typeof(AssemblyHashAlgorithm).Name);
```

<a name="entry-csharp-using-system-configuration-assemblies-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Configuration.Assemblies;

Console.WriteLine(string.Join(", ", Enum.GetNames<AssemblyHashAlgorithm>()));
```

<a name="entry-csharp-using-system-configuration-assemblies-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Configuration.Assemblies](https://learn.microsoft.com/dotnet/api/system.configuration.assemblies?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.assemblies?view=net-10.0`


<a name="entry-csharp-using-system-configuration-internal"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal)

<a name="entry-csharp-using-system-configuration-internal-using-systemconfigurationinternal"></a>
## `using System.Configuration.Internal;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-configuration-internal-zweck"></a>
### Zweck

Verträge zur Integration eines Hosts in System.Configuration.

Beispieltyp `IConfigErrorInfo`.

<a name="entry-csharp-using-system-configuration-internal-wann-verwenden"></a>
### Wann verwenden

Identifiziere die Schnittstelle für Fehlerinformationen in einem älteren Konfigurationshost anhand ihres Typs.

<a name="entry-csharp-using-system-configuration-internal-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.Configuration.Internal;`
- Assemblys `System.Configuration.ConfigurationManager.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Configuration.ConfigurationManager.dll`

<a name="entry-csharp-using-system-configuration-internal-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.Configuration.Internal;

System.Console.WriteLine(typeof(IConfigErrorInfo).Name);
```

<a name="entry-csharp-using-system-configuration-internal-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Configuration.Internal;

Console.WriteLine(typeof(IConfigErrorInfo).IsInterface);
```

<a name="entry-csharp-using-system-configuration-internal-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Configuration.Internal](https://learn.microsoft.com/dotnet/api/system.configuration.internal?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.internal?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-configuration-provider"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider)

<a name="entry-csharp-using-system-configuration-provider-using-systemconfigurationprovider"></a>
## `using System.Configuration.Provider;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-configuration-provider-zweck"></a>
### Zweck

Ältere Erweiterungstypen für Registrierungen von Konfigurationsprovidern.

Beispieltyp `ProviderCollection`.

<a name="entry-csharp-using-system-configuration-provider-wann-verwenden"></a>
### Wann verwenden

Erstelle in einer bestehenden .NET-Anwendung eine Registrierung benannter Konfigurationsprovider.

<a name="entry-csharp-using-system-configuration-provider-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.Configuration.Provider;`
- Assemblys `System.Configuration.ConfigurationManager.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Configuration.ConfigurationManager.dll`

<a name="entry-csharp-using-system-configuration-provider-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.Configuration.Provider;

System.Console.WriteLine(typeof(ProviderCollection).Name);
```

<a name="entry-csharp-using-system-configuration-provider-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Configuration.Provider;

var entries = new ProviderCollection();
Console.WriteLine(entries.Count);
```

<a name="entry-csharp-using-system-configuration-provider-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Configuration.Provider](https://learn.microsoft.com/dotnet/api/system.configuration.provider?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.provider?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-configuration"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration)

<a name="entry-csharp-using-system-configuration-using-systemconfiguration"></a>
## `using System.Configuration;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-configuration-zweck"></a>
### Zweck

Kompatibilitätstypen für XML-Anwendungskonfigurationen.

Beispieltyp `AppSettingsSection`.

<a name="entry-csharp-using-system-configuration-wann-verwenden"></a>
### Wann verwenden

Pflege Code für app.config-Abschnitte. Füge das Paket System.Configuration.ConfigurationManager hinzu, falls der Zielrahmen es erfordert.

<a name="entry-csharp-using-system-configuration-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.Configuration;`
- Assemblys `System.Configuration.ConfigurationManager.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Configuration.ConfigurationManager.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-configuration-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.Configuration;

System.Console.WriteLine(typeof(AppSettingsSection).Name);
```

<a name="entry-csharp-using-system-configuration-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Configuration;

var section = new AppSettingsSection();
section.Settings.Add("interval", "15");
Console.WriteLine(section.Settings["interval"].Value);
```

<a name="entry-csharp-using-system-configuration-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Configuration](https://learn.microsoft.com/dotnet/api/system.configuration?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-data-common"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common)

<a name="entry-csharp-using-system-data-common-using-systemdatacommon"></a>
## `using System.Data.Common;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-common-zweck"></a>
### Zweck

Providerneutrale ADO.NET-Basisklassen und Hilfstypen.

Beispieltyp `DbConnectionStringBuilder`.

<a name="entry-csharp-using-system-data-common-wann-verwenden"></a>
### Wann verwenden

Erstelle benannte Verbindungsoptionen mit einem Builder. Das Beispiel verwaltet nur Einstellungen.

<a name="entry-csharp-using-system-data-common-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Data.Common;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Data.Common.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Data.Common.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-data-common-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Data.Common;

System.Console.WriteLine(typeof(DbConnectionStringBuilder).Name);
```

<a name="entry-csharp-using-system-data-common-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Data.Common;

var options = new DbConnectionStringBuilder { ["Application Name"] = "Loot report" };
Console.WriteLine(options.ConnectionString);
```

<a name="entry-csharp-using-system-data-common-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Data.Common](https://learn.microsoft.com/dotnet/api/system.data.common?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.common?view=net-10.0`


<a name="entry-csharp-using-system-data-odbc"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc)

<a name="entry-csharp-using-system-data-odbc-using-systemdataodbc"></a>
## `using System.Data.Odbc;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-odbc-zweck"></a>
### Zweck

ADO.NET-Provider für über ODBC konfigurierte Datenquellen.

Beispieltyp `OdbcParameter`.

<a name="entry-csharp-using-system-data-odbc-wann-verwenden"></a>
### Wann verwenden

Lege einen typisierten Parameter an. Die Zielanwendung benötigt das ODBC-Paket und einen passenden Betriebssystemtreiber.

<a name="entry-csharp-using-system-data-odbc-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.Data.Odbc;`
- Assemblys `System.Data.Odbc.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Data.Odbc.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-data-odbc-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.Data.Odbc;

System.Console.WriteLine(typeof(OdbcParameter).Name);
```

<a name="entry-csharp-using-system-data-odbc-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Data.Odbc;

var quantity = new OdbcParameter("quantity", OdbcType.Int) { Value = 42 };
Console.WriteLine(quantity.OdbcType);
```

<a name="entry-csharp-using-system-data-odbc-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Data.Odbc](https://learn.microsoft.com/dotnet/api/system.data.odbc?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.odbc?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-data-oledb"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-data-oledb) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb)

<a name="entry-csharp-using-system-data-oledb-using-systemdataoledb"></a>
## `using System.Data.OleDb;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-oledb-zweck"></a>
### Zweck

ADO.NET-Typen für vorhandene Windows-OLE-DB-Provider.

Beispieltyp `OleDbType`.

<a name="entry-csharp-using-system-data-oledb-wann-verwenden"></a>
### Wann verwenden

Wähle einen OLE-DB-Spaltentyp für ein Werkzeug, das lokale Access-Dateien liest. Referenziere das Providerpaket.

<a name="entry-csharp-using-system-data-oledb-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.Data.OleDb;`
- Assemblys `System.Data.OleDb.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Data.OleDb.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-data-oledb-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.Data.OleDb;

System.Console.WriteLine(typeof(OleDbType).Name);
```

<a name="entry-csharp-using-system-data-oledb-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Data.OleDb;

OleDbType quantity = OleDbType.Integer;
Console.WriteLine(quantity);
```

<a name="entry-csharp-using-system-data-oledb-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Data.OleDb](https://learn.microsoft.com/dotnet/api/system.data.oledb?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.oledb?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-data-sql"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sql) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sql) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql)

<a name="entry-csharp-using-system-data-sql-using-systemdatasql"></a>
## `using System.Data.Sql;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-sql-zweck"></a>
### Zweck

Historische Metadaten für SQL-Befehlsbenachrichtigungen.

Beispieltyp `SqlNotificationRequest`.

<a name="entry-csharp-using-system-data-sql-wann-verwenden"></a>
### Wann verwenden

Prüfe eine Anforderung aus einer vorhandenen SQL-Server-Integration, bevor du sie mit einem Befehl verknüpfst.

<a name="entry-csharp-using-system-data-sql-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.Data.Sql;`
- Assemblys `System.Data.SqlClient.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Data.SqlClient.dll`

<a name="entry-csharp-using-system-data-sql-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.Data.Sql;

System.Console.WriteLine(typeof(SqlNotificationRequest).Name);
```

<a name="entry-csharp-using-system-data-sql-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Data.Sql;

var request = new SqlNotificationRequest { Timeout = 30 };
Console.WriteLine(request.Timeout);
```

<a name="entry-csharp-using-system-data-sql-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Data.Sql](https://learn.microsoft.com/dotnet/api/system.data.sql?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sql?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-data-sqlclient"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sqlclient) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sqlclient) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient)

<a name="entry-csharp-using-system-data-sqlclient-using-systemdatasqlclient"></a>
## `using System.Data.SqlClient;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-sqlclient-zweck"></a>
### Zweck

Älterer ADO.NET-Provider für SQL Server.

Beispieltyp `SqlConnectionStringBuilder`.

<a name="entry-csharp-using-system-data-sqlclient-wann-verwenden"></a>
### Wann verwenden

Nutze den Verbindungszeichenfolgen-Builder in einem bestehenden Projekt, um providerspezifische Optionsnamen zu prüfen.

<a name="entry-csharp-using-system-data-sqlclient-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.Data.SqlClient;`
- Assemblys `System.Data.SqlClient.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Data.SqlClient.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-data-sqlclient-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.Data.SqlClient;

System.Console.WriteLine(typeof(SqlConnectionStringBuilder).Name);
```

<a name="entry-csharp-using-system-data-sqlclient-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Data.SqlClient;

var profile = new SqlConnectionStringBuilder { InitialCatalog = "Inventory", ConnectTimeout = 5 };
Console.WriteLine(profile.ConnectTimeout);
```

<a name="entry-csharp-using-system-data-sqlclient-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Data.SqlClient](https://learn.microsoft.com/dotnet/api/system.data.sqlclient?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sqlclient?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-data-sqltypes"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sqltypes) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sqltypes) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes)

<a name="entry-csharp-using-system-data-sqltypes-using-systemdatasqltypes"></a>
## `using System.Data.SqlTypes;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-sqltypes-zweck"></a>
### Zweck

SQL-kompatible Skalartypen wie nullfähige Ganz- und Dezimalzahlen.

Beispieltyp `SqlInt32`.

<a name="entry-csharp-using-system-data-sqltypes-wann-verwenden"></a>
### Wann verwenden

Unterscheide bei der Verarbeitung von Datenbankergebnissen SQL NULL und numerische Null.

<a name="entry-csharp-using-system-data-sqltypes-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Data.SqlTypes;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Data.Common.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Data.Common.dll`, `System.Data.SqlClient.dll`

<a name="entry-csharp-using-system-data-sqltypes-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Data.SqlTypes;

System.Console.WriteLine(typeof(SqlInt32).Name);
```

<a name="entry-csharp-using-system-data-sqltypes-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Data.SqlTypes;

SqlInt32 quantity = SqlInt32.Null;
Console.WriteLine(quantity.IsNull ? "Missing" : quantity.Value.ToString());
```

<a name="entry-csharp-using-system-data-sqltypes-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Data.SqlTypes](https://learn.microsoft.com/dotnet/api/system.data.sqltypes?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sqltypes?view=net-10.0`


<a name="entry-csharp-using-system-data"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-data) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-data) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data)

<a name="entry-csharp-using-system-data-using-systemdata"></a>
## `using System.Data;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-zweck"></a>
### Zweck

Relationale Tabellen und Datasets im Arbeitsspeicher sowie Datenenumerationen.

Beispieltyp `DataTable`.

<a name="entry-csharp-using-system-data-wann-verwenden"></a>
### Wann verwenden

Sammle tabellarische Ergebnisse, während ein Werkzeug einen Bericht oder Export vorbereitet.

<a name="entry-csharp-using-system-data-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Data;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Data.Common.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Data.Common.dll`, `System.Data.SqlClient.dll`

<a name="entry-csharp-using-system-data-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Data;

System.Console.WriteLine(typeof(DataTable).Name);
```

<a name="entry-csharp-using-system-data-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Data;

using var table = new DataTable("Loot");
table.Columns.Add("Quantity", typeof(int));
table.Rows.Add(42);
Console.WriteLine(table.Rows.Count);
```

<a name="entry-csharp-using-system-data-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Data](https://learn.microsoft.com/dotnet/api/system.data?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-codeanalysis"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-codeanalysis) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-codeanalysis) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis)

<a name="entry-csharp-using-system-diagnostics-codeanalysis-using-systemdiagnosticscodeanalysis"></a>
## `using System.Diagnostics.CodeAnalysis;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-codeanalysis-zweck"></a>
### Zweck

Attribute für Compileranalysen, etwa Nullable-Referenzen.

Beispieltyp `NotNullWhenAttribute`.

<a name="entry-csharp-using-system-diagnostics-codeanalysis-wann-verwenden"></a>
### Wann verwenden

Markiere einen Try-Ausgabeparameter mit NotNullWhen, wenn Erfolg einen Wert garantiert.

<a name="entry-csharp-using-system-diagnostics-codeanalysis-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Diagnostics.CodeAnalysis;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-diagnostics-codeanalysis-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Diagnostics.CodeAnalysis;

System.Console.WriteLine(typeof(NotNullWhenAttribute).Name);
```

<a name="entry-csharp-using-system-diagnostics-codeanalysis-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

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

<a name="entry-csharp-using-system-diagnostics-codeanalysis-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Diagnostics.CodeAnalysis](https://learn.microsoft.com/dotnet/api/system.diagnostics.codeanalysis?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-contracts"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-contracts) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-contracts) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts)

<a name="entry-csharp-using-system-diagnostics-contracts-using-systemdiagnosticscontracts"></a>
## `using System.Diagnostics.Contracts;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-contracts-zweck"></a>
### Zweck

Ältere Code-Contracts-Annotationen und Fehlerkategorien.

Beispieltyp `ContractFailureKind`.

<a name="entry-csharp-using-system-diagnostics-contracts-wann-verwenden"></a>
### Wann verwenden

Deute Fehler in altem Code mit Vorbedingungen, Nachbedingungen oder Invarianten.

<a name="entry-csharp-using-system-diagnostics-contracts-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Diagnostics.Contracts;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Diagnostics.Contracts.dll`, `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-diagnostics-contracts-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Diagnostics.Contracts;

System.Console.WriteLine(typeof(ContractFailureKind).Name);
```

<a name="entry-csharp-using-system-diagnostics-contracts-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Diagnostics.Contracts;

ContractFailureKind failure = ContractFailureKind.Precondition;
Console.WriteLine(failure);
```

<a name="entry-csharp-using-system-diagnostics-contracts-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Diagnostics.Contracts](https://learn.microsoft.com/dotnet/api/system.diagnostics.contracts?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.contracts?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-eventing-reader"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-eventing-reader) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-eventing-reader) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader)

<a name="entry-csharp-using-system-diagnostics-eventing-reader-using-systemdiagnosticseventingreader"></a>
## `using System.Diagnostics.Eventing.Reader;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-eventing-reader-zweck"></a>
### Zweck

Leser, Abfragen und Metadaten für Windows-Ereignisprotokolle.

Beispieltyp `PathType`.

<a name="entry-csharp-using-system-diagnostics-eventing-reader-wann-verwenden"></a>
### Wann verwenden

Wähle für die Diagnose ein benanntes oder dateibasiertes Protokoll. Für den Zugriff sind Windows und die EventLog-Bibliothek erforderlich.

<a name="entry-csharp-using-system-diagnostics-eventing-reader-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.Diagnostics.Eventing.Reader;`
- Assemblys `System.Diagnostics.EventLog.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Diagnostics.EventLog.dll`

<a name="entry-csharp-using-system-diagnostics-eventing-reader-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.Diagnostics.Eventing.Reader;

System.Console.WriteLine(typeof(PathType).Name);
```

<a name="entry-csharp-using-system-diagnostics-eventing-reader-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Diagnostics.Eventing.Reader;

if (OperatingSystem.IsWindows())
{
    PathType location = PathType.FilePath;
    Console.WriteLine(location);
}
```

<a name="entry-csharp-using-system-diagnostics-eventing-reader-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Diagnostics.Eventing.Reader](https://learn.microsoft.com/dotnet/api/system.diagnostics.eventing.reader?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.eventing.reader?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-diagnostics-metrics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-metrics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-metrics) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics)

<a name="entry-csharp-using-system-diagnostics-metrics-using-systemdiagnosticsmetrics"></a>
## `using System.Diagnostics.Metrics;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-metrics-zweck"></a>
### Zweck

Zähler, Histogramme und Instrumente für Messwerte.

Beispieltyp `Meter`.

<a name="entry-csharp-using-system-diagnostics-metrics-wann-verwenden"></a>
### Wann verwenden

Melde verarbeitete Inventarzeilen an eine vorhandene Metriküberwachung.

<a name="entry-csharp-using-system-diagnostics-metrics-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Diagnostics.Metrics;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Diagnostics.DiagnosticSource.dll`

<a name="entry-csharp-using-system-diagnostics-metrics-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Diagnostics.Metrics;

System.Console.WriteLine(typeof(Meter).Name);
```

<a name="entry-csharp-using-system-diagnostics-metrics-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Diagnostics.Metrics;

using var meter = new Meter("Example.Inventory", "1.0");
var counter = meter.CreateCounter<int>("inventory.checked");
counter.Add(1);
Console.WriteLine(counter.Name);
```

<a name="entry-csharp-using-system-diagnostics-metrics-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Diagnostics.Metrics](https://learn.microsoft.com/dotnet/api/system.diagnostics.metrics?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.metrics?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-performancedata"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-performancedata) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-performancedata) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-performancedata) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata)

<a name="entry-csharp-using-system-diagnostics-performancedata-using-systemdiagnosticsperformancedata"></a>
## `using System.Diagnostics.PerformanceData;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-performancedata-zweck"></a>
### Zweck

Definitionen und Datentypen für Windows-Leistungsindikatoren.

Beispieltyp `CounterSetInstanceType`.

<a name="entry-csharp-using-system-diagnostics-performancedata-wann-verwenden"></a>
### Wann verwenden

Wähle das Instanzmodell eines Leistungsindikator-Providers. Das Beispiel betrachtet Metadaten.

<a name="entry-csharp-using-system-diagnostics-performancedata-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.Diagnostics.PerformanceData;`
- Assemblys `System.Diagnostics.PerformanceCounter.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Diagnostics.PerformanceCounter.dll`

<a name="entry-csharp-using-system-diagnostics-performancedata-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.Diagnostics.PerformanceData;

System.Console.WriteLine(typeof(CounterSetInstanceType).Name);
```

<a name="entry-csharp-using-system-diagnostics-performancedata-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Diagnostics.PerformanceData;

Console.WriteLine(string.Join(", ", Enum.GetNames<CounterSetInstanceType>()));
```

<a name="entry-csharp-using-system-diagnostics-performancedata-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Diagnostics.PerformanceData](https://learn.microsoft.com/dotnet/api/system.diagnostics.performancedata?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.performancedata?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-diagnostics-symbolstore"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-symbolstore) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-symbolstore) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-symbolstore) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore)

<a name="entry-csharp-using-system-diagnostics-symbolstore-using-systemdiagnosticssymbolstore"></a>
## `using System.Diagnostics.SymbolStore;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-symbolstore-zweck"></a>
### Zweck

Verträge und Tokentypen für Debugsymbolspeicher.

Beispieltyp `SymbolToken`.

<a name="entry-csharp-using-system-diagnostics-symbolstore-wann-verwenden"></a>
### Wann verwenden

Übergib oder untersuche ein Metadaten-Symboltoken bei der Wartung alter Symbolwerkzeuge.

<a name="entry-csharp-using-system-diagnostics-symbolstore-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Diagnostics.SymbolStore;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Diagnostics.StackTrace.dll`, `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Diagnostics.StackTrace.dll`, `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-diagnostics-symbolstore-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Diagnostics.SymbolStore;

System.Console.WriteLine(typeof(SymbolToken).Name);
```

<a name="entry-csharp-using-system-diagnostics-symbolstore-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Diagnostics.SymbolStore;

var token = new SymbolToken(0x06000001);
Console.WriteLine($"0x{token.GetToken():X8}");
```

<a name="entry-csharp-using-system-diagnostics-symbolstore-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Diagnostics.SymbolStore](https://learn.microsoft.com/dotnet/api/system.diagnostics.symbolstore?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.symbolstore?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-tracing"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-tracing) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-tracing) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-tracing) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing)

<a name="entry-csharp-using-system-diagnostics-tracing-using-systemdiagnosticstracing"></a>
## `using System.Diagnostics.Tracing;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-tracing-zweck"></a>
### Zweck

Strukturierte Ereignisse, Ereignislistener und Nutzdatentypen.

Beispieltyp `EventSource`.

<a name="entry-csharp-using-system-diagnostics-tracing-wann-verwenden"></a>
### Wann verwenden

Sende ein benanntes Ereignis zur lokalen Diagnose, wenn ein Listener aktiv ist.

<a name="entry-csharp-using-system-diagnostics-tracing-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Diagnostics.Tracing;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Diagnostics.Tracing.dll`, `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-diagnostics-tracing-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Diagnostics.Tracing;

System.Console.WriteLine(typeof(EventSource).Name);
```

<a name="entry-csharp-using-system-diagnostics-tracing-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Diagnostics.Tracing;

using var trace = new EventSource("Example-Inventory");
if (trace.IsEnabled()) trace.Write("Refresh", new { Count = 42 });
Console.WriteLine(trace.Name);
```

<a name="entry-csharp-using-system-diagnostics-tracing-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Diagnostics.Tracing](https://learn.microsoft.com/dotnet/api/system.diagnostics.tracing?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.tracing?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics)

<a name="entry-csharp-using-system-diagnostics-using-systemdiagnostics"></a>
## `using System.Diagnostics;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-zweck"></a>
### Zweck

Zeitmessung, Ablaufverfolgung und Prozessdiagnose.

Beispieltyp `Stopwatch`.

<a name="entry-csharp-using-system-diagnostics-wann-verwenden"></a>
### Wann verwenden

Miss Dauern mit einer monotonen Stoppuhr.

<a name="entry-csharp-using-system-diagnostics-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Diagnostics;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Diagnostics.DiagnosticSource.dll`, `System.Diagnostics.FileVersionInfo.dll`, `System.Diagnostics.Process.dll`, `System.Diagnostics.TextWriterTraceListener.dll`, `System.Diagnostics.TraceSource.dll`, `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Diagnostics.EventLog.dll`, `System.Diagnostics.FileVersionInfo.dll`, `System.Diagnostics.PerformanceCounter.dll`, `System.Diagnostics.Process.dll`, `System.Diagnostics.StackTrace.dll`, `System.Diagnostics.TextWriterTraceListener.dll`, `System.Diagnostics.TraceSource.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-diagnostics-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Diagnostics;

System.Console.WriteLine(typeof(Stopwatch).Name);
```

<a name="entry-csharp-using-system-diagnostics-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Diagnostics;

var stopwatch = Stopwatch.StartNew();
int squared = 42 * 42;
stopwatch.Stop();
Console.WriteLine($"{squared}: {stopwatch.Elapsed.TotalMilliseconds:F3} ms");
```

<a name="entry-csharp-using-system-diagnostics-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Diagnostics](https://learn.microsoft.com/dotnet/api/system.diagnostics?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics?view=net-10.0`


<a name="entry-csharp-using-system-drawing-configuration"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-configuration) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-configuration) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-configuration) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-configuration) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration)

<a name="entry-csharp-using-system-drawing-configuration-using-systemdrawingconfiguration"></a>
## `using System.Drawing.Configuration;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-configuration-zweck"></a>
### Zweck

Historische Konfigurationsmetadaten für System.Drawing.

Beispieltyp `SystemDrawingSection`.

<a name="entry-csharp-using-system-drawing-configuration-wann-verwenden"></a>
### Wann verwenden

Identifiziere alte Zeicheneinstellungen bei der Portierung einer .NET-Framework-Anwendung und prüfe die benötigte Referenz.

<a name="entry-csharp-using-system-drawing-configuration-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.Drawing.Configuration;`
- Assemblys `System.Configuration.ConfigurationManager.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Configuration.ConfigurationManager.dll`

<a name="entry-csharp-using-system-drawing-configuration-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.Drawing.Configuration;

System.Console.WriteLine(typeof(SystemDrawingSection).Name);
```

<a name="entry-csharp-using-system-drawing-configuration-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Drawing.Configuration;

Console.WriteLine(typeof(SystemDrawingSection).FullName);
```

<a name="entry-csharp-using-system-drawing-configuration-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Drawing.Configuration](https://learn.microsoft.com/dotnet/api/system.drawing.configuration?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.configuration?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing-design"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-design) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-design) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-design) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-design) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design)

<a name="entry-csharp-using-system-drawing-design-using-systemdrawingdesign"></a>
## `using System.Drawing.Design;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-design-zweck"></a>
### Zweck

Grafikeditoren zur Entwurfszeit und Typen für Werkzeugkategorien.

Beispieltyp `CategoryNameCollection`.

<a name="entry-csharp-using-system-drawing-design-wann-verwenden"></a>
### Wann verwenden

Verwende einen Grafikkategorietyp bei der Wartung eines Windows-Designhosts.

<a name="entry-csharp-using-system-drawing-design-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.Drawing.Design;`
- Assemblys `System.Drawing.Common.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Drawing.Common.dll`

<a name="entry-csharp-using-system-drawing-design-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.Drawing.Design;

System.Console.WriteLine(typeof(CategoryNameCollection).Name);
```

<a name="entry-csharp-using-system-drawing-design-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Drawing.Design;

Console.WriteLine(typeof(CategoryNameCollection).Assembly.GetName().Name);
```

<a name="entry-csharp-using-system-drawing-design-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Drawing.Design](https://learn.microsoft.com/dotnet/api/system.drawing.design?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.design?view=dotnet-plat-ext-10.0`


