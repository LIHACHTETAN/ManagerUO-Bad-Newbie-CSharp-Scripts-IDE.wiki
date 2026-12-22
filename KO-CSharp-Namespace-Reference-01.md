# C# 네임스페이스 1

<a name="entry-csharp-using-cuo_api"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_api)

<a name="entry-csharp-using-cuo_api-using-cuo_api"></a>
## `using CUO_API;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-cuo_api-용도"></a>
### 용도

클라이언트 어댑터의 저수준 플러그인 콜백과 상호 운용 데이터 형식을 정의합니다.

대표 형식 `OnCastSpell`.

<a name="entry-csharp-using-cuo_api-사용-시점"></a>
### 사용 시점

플러그인의 주문 시전 콜백을 클라이언트 버전에 맞출 때 `OnCastSpell`의 시그니처를 확인합니다.

<a name="entry-csharp-using-cuo_api-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using CUO_API;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `cuoapi.dll`

<a name="entry-csharp-using-cuo_api-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using CUO_API;

System.Console.WriteLine(typeof(OnCastSpell).Name);
```

<a name="entry-csharp-using-cuo_api-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using CUO_API;
using System;

var signature = typeof(OnCastSpell).GetMethod("Invoke");
Console.WriteLine(signature?.GetParameters().Length);
```

<a name="entry-csharp-using-cuo_api-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-cuo_apinetpipes"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-cuo_apinetpipes)

<a name="entry-csharp-using-cuo_apinetpipes-using-cuo_apinetpipes"></a>
## `using CUO_APINetPipes;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-cuo_apinetpipes-용도"></a>
### 용도

클라이언트 어댑터 내부 파이프 프로토콜의 구성 요소를 담습니다.

대표 형식 `PacketTypes`.

<a name="entry-csharp-using-cuo_apinetpipes-사용-시점"></a>
### 사용 시점

어댑터 내부 채널의 양쪽을 유지보수할 때 `PacketTypes`로 메시지 형식이 일치하는지 확인합니다.

<a name="entry-csharp-using-cuo_apinetpipes-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using CUO_APINetPipes;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `cuoapi.dll`

<a name="entry-csharp-using-cuo_apinetpipes-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using CUO_APINetPipes;

System.Console.WriteLine(typeof(PacketTypes).Name);
```

<a name="entry-csharp-using-cuo_apinetpipes-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using CUO_APINetPipes;
using System;

Console.WriteLine(typeof(PacketTypes).IsEnum);
```

<a name="entry-csharp-using-cuo_apinetpipes-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-assets"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-assets)

<a name="entry-csharp-using-classicuo-assets-using-classicuoassets"></a>
## `using ClassicUO.Assets;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-assets-용도"></a>
### 용도

그래픽, 애니메이션, 지도, 팔레트, 타일 로더를 제공합니다.

대표 형식 `TileFlag`.

<a name="entry-csharp-using-classicuo-assets-사용-시점"></a>
### 사용 시점

클라이언트 리소스를 분석할 때 TileFlag로 타일 속성을 확인합니다.

<a name="entry-csharp-using-classicuo-assets-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.Assets;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.Assets.dll`

<a name="entry-csharp-using-classicuo-assets-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using ClassicUO.Assets;

System.Console.WriteLine(typeof(TileFlag).Name);
```

<a name="entry-csharp-using-classicuo-assets-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.Assets;

var flags = TileFlag.Surface | TileFlag.Impassable;
Console.WriteLine((flags & TileFlag.Surface) != 0);
```

<a name="entry-csharp-using-classicuo-assets-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-configuration-json"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration-json)

<a name="entry-csharp-using-classicuo-configuration-json-using-classicuoconfigurationjson"></a>
## `using ClassicUO.Configuration.Json;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-classicuo-configuration-json-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.Client/Configuration/Profile.cs`
- `Project_Full/src/ClassicUO.Client/Configuration/Settings.cs`

<a name="entry-csharp-using-classicuo-configuration-json-가져오기-예제"></a>
### 가져오기 예제

```csharp
using ClassicUO.Configuration.Json;
```


<a name="entry-csharp-using-classicuo-configuration"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-configuration)

<a name="entry-csharp-using-classicuo-configuration-using-classicuoconfiguration"></a>
## `using ClassicUO.Configuration;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-classicuo-configuration-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.Client/Client.cs`
- `Project_Full/src/ClassicUO.Client/Game/Data/NotorietyFlag.cs`
- `Project_Full/src/ClassicUO.Client/Game/Data/StaticFilters.cs`

<a name="entry-csharp-using-classicuo-configuration-가져오기-예제"></a>
### 가져오기 예제

```csharp
using ClassicUO.Configuration;
```


<a name="entry-csharp-using-classicuo-game-data"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-data)

<a name="entry-csharp-using-classicuo-game-data-using-classicuogamedata"></a>
## `using ClassicUO.Game.Data;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-classicuo-game-data-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.Client/Client.cs`
- `Project_Full/src/ClassicUO.Client/Configuration/Profile.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameActions.cs`

<a name="entry-csharp-using-classicuo-game-data-가져오기-예제"></a>
### 가져오기 예제

```csharp
using ClassicUO.Game.Data;
```


<a name="entry-csharp-using-classicuo-game-gameobjects"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-gameobjects)

<a name="entry-csharp-using-classicuo-game-gameobjects-using-classicuogamegameobjects"></a>
## `using ClassicUO.Game.GameObjects;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-classicuo-game-gameobjects-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.Client/Configuration/Profile.cs`
- `Project_Full/src/ClassicUO.Client/Game/Data/PaperdollAppearance.cs`
- `Project_Full/src/ClassicUO.Client/Game/Data/PaperdollOrder.cs`

<a name="entry-csharp-using-classicuo-game-gameobjects-가져오기-예제"></a>
### 가져오기 예제

```csharp
using ClassicUO.Game.GameObjects;
```


<a name="entry-csharp-using-classicuo-game-managers"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-managers)

<a name="entry-csharp-using-classicuo-game-managers-using-classicuogamemanagers"></a>
## `using ClassicUO.Game.Managers;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-game-managers-용도"></a>
### 용도

캐릭터 선택 이력을 관리하는 클라이언트 형식입니다.

대표 형식 `LastCharacterInfo`.

<a name="entry-csharp-using-classicuo-game-managers-사용-시점"></a>
### 사용 시점

테스트 데이터에 마지막으로 선택한 캐릭터 항목을 만듭니다.

<a name="entry-csharp-using-classicuo-game-managers-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.Game.Managers;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `cuo.dll`

<a name="entry-csharp-using-classicuo-game-managers-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using ClassicUO.Game.Managers;

System.Console.WriteLine(typeof(LastCharacterInfo).Name);
```

<a name="entry-csharp-using-classicuo-game-managers-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.Game.Managers;

var entry = new LastCharacterInfo { LastCharacterName = "Test Mage" };
Console.WriteLine(entry.LastCharacterName);
```

<a name="entry-csharp-using-classicuo-game-managers-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-game-map"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-map)

<a name="entry-csharp-using-classicuo-game-map-using-classicuogamemap"></a>
## `using ClassicUO.Game.Map;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-classicuo-game-map-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.Client/Game/GameObjects/GameObject.cs`
- `Project_Full/src/ClassicUO.Client/Game/Scenes/GameSceneDrawingSorting.cs`
- `Project_Full/src/ClassicUO.Client/Game/Scenes/RenderLists.cs`

<a name="entry-csharp-using-classicuo-game-map-가져오기-예제"></a>
### 가져오기 예제

```csharp
using ClassicUO.Game.Map;
```


<a name="entry-csharp-using-classicuo-game-scenes"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-scenes)

<a name="entry-csharp-using-classicuo-game-scenes-using-classicuogamescenes"></a>
## `using ClassicUO.Game.Scenes;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-classicuo-game-scenes-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.Bootstrap/src/CuoInternal.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameActions.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameCursor.cs`

<a name="entry-csharp-using-classicuo-game-scenes-가져오기-예제"></a>
### 가져오기 예제

```csharp
using ClassicUO.Game.Scenes;
```


<a name="entry-csharp-using-classicuo-game-sessions"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-sessions)

<a name="entry-csharp-using-classicuo-game-sessions-using-classicuogamesessions"></a>
## `using ClassicUO.Game.Sessions;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-classicuo-game-sessions-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieAutoloadControlState.cs`
- `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs`
- `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`

<a name="entry-csharp-using-classicuo-game-sessions-가져오기-예제"></a>
### 가져오기 예제

```csharp
using ClassicUO.Game.Sessions;
```


<a name="entry-csharp-using-classicuo-game-ui-controls"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-controls)

<a name="entry-csharp-using-classicuo-game-ui-controls-using-classicuogameuicontrols"></a>
## `using ClassicUO.Game.UI.Controls;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-classicuo-game-ui-controls-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.Client/Game/GameObjects/RenderedText.cs`
- `Project_Full/src/ClassicUO.Client/Game/Managers/AnchorManager.cs`
- `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs`

<a name="entry-csharp-using-classicuo-game-ui-controls-가져오기-예제"></a>
### 가져오기 예제

```csharp
using ClassicUO.Game.UI.Controls;
```


<a name="entry-csharp-using-classicuo-game-ui-gumps-charcreation"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-charcreation)

<a name="entry-csharp-using-classicuo-game-ui-gumps-charcreation-using-classicuogameuigumpscharcreation"></a>
## `using ClassicUO.Game.UI.Gumps.CharCreation;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-classicuo-game-ui-gumps-charcreation-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.Client/Game/Scenes/LoginScene.cs`
- `Project_Full/src/ClassicUO.Client/Game/Sessions/HeadlessSession.cs`

<a name="entry-csharp-using-classicuo-game-ui-gumps-charcreation-가져오기-예제"></a>
### 가져오기 예제

```csharp
using ClassicUO.Game.UI.Gumps.CharCreation;
```


<a name="entry-csharp-using-classicuo-game-ui-gumps-login"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps-login)

<a name="entry-csharp-using-classicuo-game-ui-gumps-login-using-classicuogameuigumpslogin"></a>
## `using ClassicUO.Game.UI.Gumps.Login;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-classicuo-game-ui-gumps-login-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.Client/Game/Scenes/LoginScene.cs`
- `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/CharCreation/CharCreationGump.cs`

<a name="entry-csharp-using-classicuo-game-ui-gumps-login-가져오기-예제"></a>
### 가져오기 예제

```csharp
using ClassicUO.Game.UI.Gumps.Login;
```


<a name="entry-csharp-using-classicuo-game-ui-gumps"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui-gumps)

<a name="entry-csharp-using-classicuo-game-ui-gumps-using-classicuogameuigumps"></a>
## `using ClassicUO.Game.UI.Gumps;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-classicuo-game-ui-gumps-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.Client/Client.cs`
- `Project_Full/src/ClassicUO.Client/Configuration/Profile.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameActions.cs`

<a name="entry-csharp-using-classicuo-game-ui-gumps-가져오기-예제"></a>
### 가져오기 예제

```csharp
using ClassicUO.Game.UI.Gumps;
```


<a name="entry-csharp-using-classicuo-game-ui"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game-ui)

<a name="entry-csharp-using-classicuo-game-ui-using-classicuogameui"></a>
## `using ClassicUO.Game.UI;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-classicuo-game-ui-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.Client/Game/GameCursor.cs`
- `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/BadNewbieInfoGump.cs`

<a name="entry-csharp-using-classicuo-game-ui-가져오기-예제"></a>
### 가져오기 예제

```csharp
using ClassicUO.Game.UI;
```


<a name="entry-csharp-using-classicuo-game"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-game)

<a name="entry-csharp-using-classicuo-game-using-classicuogame"></a>
## `using ClassicUO.Game;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-game-용도"></a>
### 용도

동적 지도를 비롯한 게임 월드와 클라이언트 연동 형식입니다.

대표 형식 `UltimaLive`.

<a name="entry-csharp-using-classicuo-game-사용-시점"></a>
### 사용 시점

클라이언트 상태 보고서에서 UltimaLiveActive를 읽습니다.

<a name="entry-csharp-using-classicuo-game-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.Game;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `cuo.dll`

<a name="entry-csharp-using-classicuo-game-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using ClassicUO.Game;

System.Console.WriteLine(typeof(UltimaLive).Name);
```

<a name="entry-csharp-using-classicuo-game-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.Game;

Console.WriteLine(UltimaLive.UltimaLiveActive);
```

<a name="entry-csharp-using-classicuo-game-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-io-audio"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io-audio)

<a name="entry-csharp-using-classicuo-io-audio-using-classicuoioaudio"></a>
## `using ClassicUO.IO.Audio;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-io-audio-용도"></a>
### 용도

클라이언트의 효과음 및 음악 소스 형식입니다.

대표 형식 `UOSound`.

<a name="entry-csharp-using-classicuo-io-audio-사용-시점"></a>
### 사용 시점

로컬 리소스 인덱스에서 UOSound 유형을 판별합니다.

<a name="entry-csharp-using-classicuo-io-audio-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.IO.Audio;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.IO.dll`

<a name="entry-csharp-using-classicuo-io-audio-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using ClassicUO.IO.Audio;

System.Console.WriteLine(typeof(UOSound).Name);
```

<a name="entry-csharp-using-classicuo-io-audio-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.IO.Audio;

Type assetType = typeof(UOSound);
Console.WriteLine(assetType.IsSubclassOf(typeof(Sound)));
```

<a name="entry-csharp-using-classicuo-io-audio-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-io"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-io)

<a name="entry-csharp-using-classicuo-io-using-classicuoio"></a>
## `using ClassicUO.IO;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-io-용도"></a>
### 용도

바이트 판독기와 기록기, 게임 아카이브 구조를 제공합니다.

대표 형식 `StackDataReader`.

<a name="entry-csharp-using-classicuo-io-사용-시점"></a>
### 사용 시점

알려진 바이너리 형식의 필드를 사양에 정해진 바이트 순서로 읽습니다.

<a name="entry-csharp-using-classicuo-io-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.IO;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.IO.dll`

<a name="entry-csharp-using-classicuo-io-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using ClassicUO.IO;

System.Console.WriteLine(typeof(StackDataReader).Name);
```

<a name="entry-csharp-using-classicuo-io-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.IO;

ReadOnlySpan<byte> data = new byte[] { 0x2A, 0x00 };
var reader = new StackDataReader(data);
Console.WriteLine(reader.ReadUInt16LE());
```

<a name="entry-csharp-using-classicuo-io-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-input"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-input)

<a name="entry-csharp-using-classicuo-input-using-classicuoinput"></a>
## `using ClassicUO.Input;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-classicuo-input-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.Client/Game/GameActions.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameCursor.cs`
- `Project_Full/src/ClassicUO.Client/Game/Managers/AuraManager.cs`

<a name="entry-csharp-using-classicuo-input-가져오기-예제"></a>
### 가져오기 예제

```csharp
using ClassicUO.Input;
```


<a name="entry-csharp-using-classicuo-lifetime"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-lifetime)

<a name="entry-csharp-using-classicuo-lifetime-using-classicuolifetime"></a>
## `using ClassicUO.Lifetime;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-lifetime-용도"></a>
### 용도

공유 편집기 런타임의 소유권과 수명 주기 기능입니다.

대표 형식 `SharedRuntimeLifetime`.

<a name="entry-csharp-using-classicuo-lifetime-사용-시점"></a>
### 사용 시점

카탈로그 식별자를 비교하여 편집기 소유자가 같은지 확인합니다.

<a name="entry-csharp-using-classicuo-lifetime-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.Lifetime;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.CSharp.dll`

<a name="entry-csharp-using-classicuo-lifetime-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using ClassicUO.Lifetime;

System.Console.WriteLine(typeof(SharedRuntimeLifetime).Name);
```

<a name="entry-csharp-using-classicuo-lifetime-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.Lifetime;

Console.WriteLine(SharedRuntimeLifetime.SameCatalogOwner("test", "test"));
```

<a name="entry-csharp-using-classicuo-lifetime-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-manager-core"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-manager-core)

<a name="entry-csharp-using-classicuo-manager-core-using-classicuomanagercore"></a>
## `using ClassicUO.Manager.Core;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-manager-core-용도"></a>
### 용도

프로필, 세션, Manager 진단용 모델과 서비스입니다.

대표 형식 `ManagerBuildInfo`.

<a name="entry-csharp-using-classicuo-manager-core-사용-시점"></a>
### 사용 시점

통합 도구 보고서에서 Manager의 표시 버전을 읽습니다.

<a name="entry-csharp-using-classicuo-manager-core-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.Manager.Core;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.Manager.Core.dll`

<a name="entry-csharp-using-classicuo-manager-core-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using ClassicUO.Manager.Core;

System.Console.WriteLine(typeof(ManagerBuildInfo).Name);
```

<a name="entry-csharp-using-classicuo-manager-core-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.Manager.Core;

Console.WriteLine(ManagerBuildInfo.DisplayVersion);
```

<a name="entry-csharp-using-classicuo-manager-core-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-network-encryption"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-encryption)

<a name="entry-csharp-using-classicuo-network-encryption-using-classicuonetworkencryption"></a>
## `using ClassicUO.Network.Encryption;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-classicuo-network-encryption-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.Client/Game/Managers/WorldMapEntityManager.cs`
- `Project_Full/src/ClassicUO.Client/Game/Sessions/HeadlessSession.cs`
- `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`

<a name="entry-csharp-using-classicuo-network-encryption-가져오기-예제"></a>
### 가져오기 예제

```csharp
using ClassicUO.Network.Encryption;
```


<a name="entry-csharp-using-classicuo-network-socket"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network-socket)

<a name="entry-csharp-using-classicuo-network-socket-using-classicuonetworksocket"></a>
## `using ClassicUO.Network.Socket;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-network-socket-용도"></a>
### 용도

클라이언트 소켓 계층의 전송 형식입니다.

대표 형식 `SocketWrapperType`.

<a name="entry-csharp-using-classicuo-network-socket-사용-시점"></a>
### 사용 시점

진단 보고서에 전송 형식 이름을 표시합니다.

<a name="entry-csharp-using-classicuo-network-socket-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.Network.Socket;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `cuo.dll`

<a name="entry-csharp-using-classicuo-network-socket-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using ClassicUO.Network.Socket;

System.Console.WriteLine(typeof(SocketWrapperType).Name);
```

<a name="entry-csharp-using-classicuo-network-socket-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.Network.Socket;

Console.WriteLine(string.Join(", ", Enum.GetNames<SocketWrapperType>()));
```

<a name="entry-csharp-using-classicuo-network-socket-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-network"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-network)

<a name="entry-csharp-using-classicuo-network-using-classicuonetwork"></a>
## `using ClassicUO.Network;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-classicuo-network-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.Client/Game/Data/PopupMenuData.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameActions.cs`
- `Project_Full/src/ClassicUO.Client/Game/GameObjects/Entity.cs`

<a name="entry-csharp-using-classicuo-network-가져오기-예제"></a>
### 가져오기 예제

```csharp
using ClassicUO.Network;
```


<a name="entry-csharp-using-classicuo-renderer-animations"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-animations)

<a name="entry-csharp-using-classicuo-renderer-animations-using-classicuorendereranimations"></a>
## `using ClassicUO.Renderer.Animations;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-animations-용도"></a>
### 용도

게임 애니메이션의 방향과 프레임 데이터입니다.

대표 형식 `AnimationDirection`.

<a name="entry-csharp-using-classicuo-renderer-animations-사용-시점"></a>
### 사용 시점

렌더러 진단에서 한 방향의 프레임 수를 확인합니다.

<a name="entry-csharp-using-classicuo-renderer-animations-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.Renderer.Animations;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-animations-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using ClassicUO.Renderer.Animations;

System.Console.WriteLine(typeof(AnimationDirection).Name);
```

<a name="entry-csharp-using-classicuo-renderer-animations-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.Renderer.Animations;

var direction = new AnimationDirection { FrameCount = 4 };
Console.WriteLine(direction.FrameCount);
```

<a name="entry-csharp-using-classicuo-renderer-animations-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-arts"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-arts)

<a name="entry-csharp-using-classicuo-renderer-arts-using-classicuorendererarts"></a>
## `using ClassicUO.Renderer.Arts;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-arts-용도"></a>
### 용도

렌더러의 지형 및 오브젝트 그래픽입니다.

대표 형식 `Art`.

<a name="entry-csharp-using-classicuo-renderer-arts-사용-시점"></a>
### 사용 시점

초기화된 아틀라스에서 오브젝트 스프라이트를 조회합니다. 오프라인 예제는 null을 전달합니다。

<a name="entry-csharp-using-classicuo-renderer-arts-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.Renderer.Arts;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-arts-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using ClassicUO.Renderer.Arts;

System.Console.WriteLine(typeof(Art).Name);
```

<a name="entry-csharp-using-classicuo-renderer-arts-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.Renderer.Arts;

static bool HasArt(Art? atlas, uint id) =>
    atlas is not null && atlas.GetArt(id).Texture is not null;

Console.WriteLine(HasArt(null, 42));
```

<a name="entry-csharp-using-classicuo-renderer-arts-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-batching"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-batching)

<a name="entry-csharp-using-classicuo-renderer-batching-using-classicuorendererbatching"></a>
## `using ClassicUO.Renderer.Batching;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-batching-용도"></a>
### 용도

그래픽 시스템에 일괄 전송하는 렌더링 명령입니다.

대표 형식 `BatchCommand`.

<a name="entry-csharp-using-classicuo-renderer-batching-사용-시점"></a>
### 사용 시점

그래픽 배치를 검사할 때 명령 크기를 확인합니다.

<a name="entry-csharp-using-classicuo-renderer-batching-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.Renderer.Batching;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-batching-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using ClassicUO.Renderer.Batching;

System.Console.WriteLine(typeof(BatchCommand).Name);
```

<a name="entry-csharp-using-classicuo-renderer-batching-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.Renderer.Batching;

Console.WriteLine($"One batch command: {BatchCommand.SIZE} bytes");
```

<a name="entry-csharp-using-classicuo-renderer-batching-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-effects"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-effects)

<a name="entry-csharp-using-classicuo-renderer-effects-using-classicuorenderereffects"></a>
## `using ClassicUO.Renderer.Effects;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-classicuo-renderer-effects-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.Renderer/Batcher2D.cs`

<a name="entry-csharp-using-classicuo-renderer-effects-가져오기-예제"></a>
### 가져오기 예제

```csharp
using ClassicUO.Renderer.Effects;
```


<a name="entry-csharp-using-classicuo-renderer-gumps"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-gumps)

<a name="entry-csharp-using-classicuo-renderer-gumps-using-classicuorenderergumps"></a>
## `using ClassicUO.Renderer.Gumps;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-gumps-용도"></a>
### 용도

클라이언트의 검프 창 텍스처와 스프라이트입니다.

대표 형식 `Gump`.

<a name="entry-csharp-using-classicuo-renderer-gumps-사용-시점"></a>
### 사용 시점

패널 배치를 위해 초기화된 아틀라스에서 스프라이트 폭을 읽습니다.

<a name="entry-csharp-using-classicuo-renderer-gumps-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.Renderer.Gumps;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-gumps-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using ClassicUO.Renderer.Gumps;

System.Console.WriteLine(typeof(Gump).Name);
```

<a name="entry-csharp-using-classicuo-renderer-gumps-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.Renderer.Gumps;

static int PanelWidth(Gump? atlas, uint id) =>
    atlas is null ? 0 : atlas.GetGump(id).UV.Width;

Console.WriteLine(PanelWidth(null, 42));
```

<a name="entry-csharp-using-classicuo-renderer-gumps-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-lights"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-lights)

<a name="entry-csharp-using-classicuo-renderer-lights-using-classicuorendererlights"></a>
## `using ClassicUO.Renderer.Lights;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-lights-용도"></a>
### 용도

게임 월드의 조명 텍스처입니다.

대표 형식 `Light`.

<a name="entry-csharp-using-classicuo-renderer-lights-사용-시점"></a>
### 사용 시점

조명 효과를 그리기 전에 초기화된 아틀라스에서 항목이 있는지 확인합니다.

<a name="entry-csharp-using-classicuo-renderer-lights-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.Renderer.Lights;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-lights-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using ClassicUO.Renderer.Lights;

System.Console.WriteLine(typeof(Light).Name);
```

<a name="entry-csharp-using-classicuo-renderer-lights-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.Renderer.Lights;

static bool HasLightTexture(Light? atlas, uint id) =>
    atlas is not null && atlas.GetLight(id).Texture is not null;

Console.WriteLine(HasLightTexture(null, 42));
```

<a name="entry-csharp-using-classicuo-renderer-lights-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-multimaps"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-multimaps)

<a name="entry-csharp-using-classicuo-renderer-multimaps-using-classicuorenderermultimaps"></a>
## `using ClassicUO.Renderer.MultiMaps;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-multimaps-용도"></a>
### 용도

확장 지도 표시용 그래픽 리소스입니다.

대표 형식 `MultiMap`.

<a name="entry-csharp-using-classicuo-renderer-multimaps-사용-시점"></a>
### 사용 시점

초기화된 지도와 그래픽 장치로 미리보기를 만들고 사용 후 텍스처를 해제합니다.

<a name="entry-csharp-using-classicuo-renderer-multimaps-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.Renderer.MultiMaps;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-multimaps-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using ClassicUO.Renderer.MultiMaps;

System.Console.WriteLine(typeof(MultiMap).Name);
```

<a name="entry-csharp-using-classicuo-renderer-multimaps-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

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

<a name="entry-csharp-using-classicuo-renderer-multimaps-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-sounds"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-sounds)

<a name="entry-csharp-using-classicuo-renderer-sounds-using-classicuorenderersounds"></a>
## `using ClassicUO.Renderer.Sounds;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-sounds-용도"></a>
### 용도

클라이언트 사운드 리소스에 접근합니다.

대표 형식 `Sound`.

<a name="entry-csharp-using-classicuo-renderer-sounds-사용-시점"></a>
### 사용 시점

재생 전에 ID로 로드된 효과음을 조회합니다.

<a name="entry-csharp-using-classicuo-renderer-sounds-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.Renderer.Sounds;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-sounds-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using ClassicUO.Renderer.Sounds;

System.Console.WriteLine(typeof(Sound).Name);
```

<a name="entry-csharp-using-classicuo-renderer-sounds-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.Renderer.Sounds;

static bool HasEffect(Sound? assets, int id) => assets?.GetSound(id) is not null;

Console.WriteLine(HasEffect(null, 42));
```

<a name="entry-csharp-using-classicuo-renderer-sounds-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer-texmaps"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer-texmaps)

<a name="entry-csharp-using-classicuo-renderer-texmaps-using-classicuorenderertexmaps"></a>
## `using ClassicUO.Renderer.Texmaps;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-texmaps-용도"></a>
### 용도

지형 렌더링에 사용하는 표면 텍스처입니다.

대표 형식 `Texmap`.

<a name="entry-csharp-using-classicuo-renderer-texmaps-사용-시점"></a>
### 사용 시점

그리기 전에 초기화된 아틀라스에서 지형 타일을 제공하는지 확인합니다。

<a name="entry-csharp-using-classicuo-renderer-texmaps-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.Renderer.Texmaps;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-texmaps-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using ClassicUO.Renderer.Texmaps;

System.Console.WriteLine(typeof(Texmap).Name);
```

<a name="entry-csharp-using-classicuo-renderer-texmaps-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.Renderer.Texmaps;

static bool HasTerrain(Texmap? atlas, uint id) =>
    atlas is not null && atlas.GetTexmap(id).Texture is not null;

Console.WriteLine(HasTerrain(null, 42));
```

<a name="entry-csharp-using-classicuo-renderer-texmaps-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-renderer"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-renderer)

<a name="entry-csharp-using-classicuo-renderer-using-classicuorenderer"></a>
## `using ClassicUO.Renderer;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-renderer-용도"></a>
### 용도

스프라이트 설명자, 텍스처 아틀라스와 렌더링 보조 기능입니다.

대표 형식 `SpriteInfo`.

<a name="entry-csharp-using-classicuo-renderer-사용-시점"></a>
### 사용 시점

스프라이트를 그리기 전에 텍스처가 있는지 확인합니다.

<a name="entry-csharp-using-classicuo-renderer-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.Renderer;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.Renderer.dll`

<a name="entry-csharp-using-classicuo-renderer-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using ClassicUO.Renderer;

System.Console.WriteLine(typeof(SpriteInfo).Name);
```

<a name="entry-csharp-using-classicuo-renderer-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.Renderer;

SpriteInfo sprite = SpriteInfo.Empty;
Console.WriteLine(sprite.Texture is not null);
```

<a name="entry-csharp-using-classicuo-renderer-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-resources"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-resources)

<a name="entry-csharp-using-classicuo-resources-using-classicuoresources"></a>
## `using ClassicUO.Resources;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-resources-용도"></a>
### 용도

클라이언트의 현지화된 메시지와 화면 레이블에 접근합니다.

대표 형식 `ResGeneral`.

<a name="entry-csharp-using-classicuo-resources-사용-시점"></a>
### 사용 시점

선택된 리소스 문화권으로 배낭 레이블을 읽습니다.

<a name="entry-csharp-using-classicuo-resources-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.Resources;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `cuo.dll`

<a name="entry-csharp-using-classicuo-resources-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using ClassicUO.Resources;

System.Console.WriteLine(typeof(ResGeneral).Name);
```

<a name="entry-csharp-using-classicuo-resources-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.Resources;

Console.WriteLine(ResGeneral.Backpack);
```

<a name="entry-csharp-using-classicuo-resources-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-sessionhost"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-sessionhost)

<a name="entry-csharp-using-classicuo-sessionhost-using-classicuosessionhost"></a>
## `using ClassicUO.SessionHost;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-sessionhost-용도"></a>
### 용도

호스트의 세션 도구가 공개하는 진입 형식입니다.

대표 형식 `SessionTools`.

<a name="entry-csharp-using-classicuo-sessionhost-사용-시점"></a>
### 사용 시점

SessionTools를 제공하는 프로세스 어셈블리를 확인합니다.

<a name="entry-csharp-using-classicuo-sessionhost-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.SessionHost;`
- 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.SessionHost.dll`

<a name="entry-csharp-using-classicuo-sessionhost-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using ClassicUO.SessionHost;

System.Console.WriteLine(typeof(SessionTools).Name);
```

<a name="entry-csharp-using-classicuo-sessionhost-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.SessionHost;

Console.WriteLine(typeof(SessionTools).Assembly.GetName().Name);
```

<a name="entry-csharp-using-classicuo-sessionhost-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-utility-collections"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-collections)

<a name="entry-csharp-using-classicuo-utility-collections-using-classicuoutilitycollections"></a>
## `using ClassicUO.Utility.Collections;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-utility-collections-용도"></a>
### 용도

덱과 풀링된 목록 같은 클라이언트 전용 컨테이너입니다.

대표 형식 `Deque<T>`.

<a name="entry-csharp-using-classicuo-utility-collections-사용-시점"></a>
### 사용 시점

작업 항목을 양쪽 끝에서 추가하고 제거할 때 Deque를 사용합니다.

<a name="entry-csharp-using-classicuo-utility-collections-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.Utility.Collections;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.Utility.dll`

<a name="entry-csharp-using-classicuo-utility-collections-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using ClassicUO.Utility.Collections;

System.Console.WriteLine(typeof(Deque<int>).Name);
```

<a name="entry-csharp-using-classicuo-utility-collections-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.Utility.Collections;

var route = new Deque<int>(new[] { 12, 15 });
Console.WriteLine(route.Count);
```

<a name="entry-csharp-using-classicuo-utility-collections-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-utility-logging"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-logging)

<a name="entry-csharp-using-classicuo-utility-logging-using-classicuoutilitylogging"></a>
## `using ClassicUO.Utility.Logging;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-utility-logging-용도"></a>
### 용도

클라이언트 로그와 메시지 수준 플래그입니다.

대표 형식 `LogTypes`.

<a name="entry-csharp-using-classicuo-utility-logging-사용-시점"></a>
### 사용 시점

기존 로거에 필요한 LogTypes 마스크를 지정합니다.

<a name="entry-csharp-using-classicuo-utility-logging-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.Utility.Logging;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.Utility.dll`

<a name="entry-csharp-using-classicuo-utility-logging-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using ClassicUO.Utility.Logging;

System.Console.WriteLine(typeof(LogTypes).Name);
```

<a name="entry-csharp-using-classicuo-utility-logging-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.Utility.Logging;

LogTypes severity = LogTypes.Warning | LogTypes.Error;
Console.WriteLine(severity.HasFlag(LogTypes.Error));
```

<a name="entry-csharp-using-classicuo-utility-logging-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-utility-platforms"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility-platforms)

<a name="entry-csharp-using-classicuo-utility-platforms-using-classicuoutilityplatforms"></a>
## `using ClassicUO.Utility.Platforms;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-utility-platforms-용도"></a>
### 용도

클라이언트의 플랫폼 감지와 운영체제 통합 기능입니다.

대표 형식 `PlatformHelper`.

<a name="entry-csharp-using-classicuo-utility-platforms-사용-시점"></a>
### 사용 시점

PlatformHelper로 운영체제별 기능을 선택합니다.

<a name="entry-csharp-using-classicuo-utility-platforms-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.Utility.Platforms;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.Utility.dll`

<a name="entry-csharp-using-classicuo-utility-platforms-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using ClassicUO.Utility.Platforms;

System.Console.WriteLine(typeof(PlatformHelper).Name);
```

<a name="entry-csharp-using-classicuo-utility-platforms-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.Utility.Platforms;

Console.WriteLine(PlatformHelper.IsWindows ? "Windows" : "Other platform");
```

<a name="entry-csharp-using-classicuo-utility-platforms-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo-utility"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo-utility)

<a name="entry-csharp-using-classicuo-utility-using-classicuoutility"></a>
## `using ClassicUO.Utility;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-utility-용도"></a>
### 용도

클라이언트 버전, 문자열, 색상, 메모리 관련 공통 기능입니다.

대표 형식 `ClientVersion`.

<a name="entry-csharp-using-classicuo-utility-사용-시점"></a>
### 사용 시점

여러 클라이언트 형식을 처리하는 도구에서 버전 식별자를 확인합니다.

<a name="entry-csharp-using-classicuo-utility-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.Utility;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.Utility.dll`

<a name="entry-csharp-using-classicuo-utility-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using ClassicUO.Utility;

System.Console.WriteLine(typeof(ClientVersion).Name);
```

<a name="entry-csharp-using-classicuo-utility-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.Utility;

Console.WriteLine(Enum.GetNames<ClientVersion>().Length);
```

<a name="entry-csharp-using-classicuo-utility-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-classicuo"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-classicuo)

<a name="entry-csharp-using-classicuo-using-classicuo"></a>
## `using ClassicUO;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-classicuo-용도"></a>
### 용도

그래픽 클라이언트와 호스트를 연결하는 기본 형식입니다.

대표 형식 `HostBindings`.

<a name="entry-csharp-using-classicuo-사용-시점"></a>
### 사용 시점

HostBindings로 빌드에 포함된 클라이언트 어댑터를 확인합니다.

<a name="entry-csharp-using-classicuo-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `cuo.dll`

<a name="entry-csharp-using-classicuo-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using ClassicUO;

System.Console.WriteLine(typeof(HostBindings).Name);
```

<a name="entry-csharp-using-classicuo-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO;

Console.WriteLine(typeof(HostBindings).Assembly.GetName().Name);
```

<a name="entry-csharp-using-classicuo-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-icsharpcode-decompiler-csharp-transforms"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp-transforms)

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-transforms-using-icsharpcodedecompilercsharptransforms"></a>
## `using ICSharpCode.Decompiler.CSharp.Transforms;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-transforms-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.CompilerHost/CSharpDecompilationService.cs`

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-transforms-가져오기-예제"></a>
### 가져오기 예제

```csharp
using ICSharpCode.Decompiler.CSharp.Transforms;
```


<a name="entry-csharp-using-icsharpcode-decompiler-csharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-csharp)

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-using-icsharpcodedecompilercsharp"></a>
## `using ICSharpCode.Decompiler.CSharp;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.CompilerHost/CSharpDecompilationService.cs`

<a name="entry-csharp-using-icsharpcode-decompiler-csharp-가져오기-예제"></a>
### 가져오기 예제

```csharp
using ICSharpCode.Decompiler.CSharp;
```


<a name="entry-csharp-using-icsharpcode-decompiler-metadata"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler-metadata)

<a name="entry-csharp-using-icsharpcode-decompiler-metadata-using-icsharpcodedecompilermetadata"></a>
## `using ICSharpCode.Decompiler.Metadata;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-icsharpcode-decompiler-metadata-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.CompilerHost/CSharpDecompilationService.cs`

<a name="entry-csharp-using-icsharpcode-decompiler-metadata-가져오기-예제"></a>
### 가져오기 예제

```csharp
using ICSharpCode.Decompiler.Metadata;
```


<a name="entry-csharp-using-icsharpcode-decompiler"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-icsharpcode-decompiler)

<a name="entry-csharp-using-icsharpcode-decompiler-using-icsharpcodedecompiler"></a>
## `using ICSharpCode.Decompiler;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-icsharpcode-decompiler-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.CompilerHost/CSharpDecompilationService.cs`

<a name="entry-csharp-using-icsharpcode-decompiler-가져오기-예제"></a>
### 가져오기 예제

```csharp
using ICSharpCode.Decompiler;
```


<a name="entry-csharp-using-injectionscript-debugging"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-debugging)

<a name="entry-csharp-using-injectionscript-debugging-using-injectionscriptdebugging"></a>
## `using InjectionScript.Debugging;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-injectionscript-debugging-용도"></a>
### 용도

디버거 스냅샷, 관찰한 호출 및 중단점을 나타냅니다.

대표 형식 `DebugVariableSnapshot`.

<a name="entry-csharp-using-injectionscript-debugging-사용-시점"></a>
### 사용 시점

디버거에서 중단점에 캡처된 변수 값을 표시할 때 `DebugVariableSnapshot`을 사용합니다.

<a name="entry-csharp-using-injectionscript-debugging-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using InjectionScript.Debugging;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `InjectionScript.dll`

<a name="entry-csharp-using-injectionscript-debugging-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using InjectionScript.Debugging;

System.Console.WriteLine(typeof(DebugVariableSnapshot).Name);
```

<a name="entry-csharp-using-injectionscript-debugging-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using InjectionScript.Debugging;
using System;

Console.WriteLine(typeof(DebugVariableSnapshot).GetProperties().Length);
```

<a name="entry-csharp-using-injectionscript-debugging-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-injectionscript-runtime-objecttypes"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-objecttypes)

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-using-injectionscriptruntimeobjecttypes"></a>
## `using InjectionScript.Runtime.ObjectTypes;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-용도"></a>
### 용도

엔진의 네이티브 개체 카탈로그에 포함된 형식과 멤버를 설명합니다.

대표 형식 `NativeObjectTypeInfo`.

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-사용-시점"></a>
### 사용 시점

자동 완성이나 문서에서 엔진 객체의 등록된 팩터리와 멤버를 표시할 때 `NativeObjectTypeInfo`를 읽습니다.

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using InjectionScript.Runtime.ObjectTypes;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `InjectionScript.dll`

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using InjectionScript.Runtime.ObjectTypes;

System.Console.WriteLine(typeof(NativeObjectTypeInfo).Name);
```

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using InjectionScript.Runtime.ObjectTypes;
using System;

Console.WriteLine(typeof(NativeObjectTypeInfo).GetProperties().Length);
```

<a name="entry-csharp-using-injectionscript-runtime-objecttypes-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-injectionscript-runtime-state"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime-state)

<a name="entry-csharp-using-injectionscript-runtime-state-using-injectionscriptruntimestate"></a>
## `using InjectionScript.Runtime.State;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-injectionscript-runtime-state-용도"></a>
### 용도

스크립트 실행 상태, 이름이 있는 목록 및 저장된 장비 세트를 담습니다.

대표 형식 `InjectionRuntimeState`.

<a name="entry-csharp-using-injectionscript-runtime-state-사용-시점"></a>
### 사용 시점

스크립트의 이름 있는 목록이나 저장된 장비 세트의 유지 범위를 엔진에서 테스트할 때 `InjectionRuntimeState`를 확인합니다.

<a name="entry-csharp-using-injectionscript-runtime-state-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using InjectionScript.Runtime.State;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `InjectionScript.dll`

<a name="entry-csharp-using-injectionscript-runtime-state-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using InjectionScript.Runtime.State;

System.Console.WriteLine(typeof(InjectionRuntimeState).Name);
```

<a name="entry-csharp-using-injectionscript-runtime-state-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using InjectionScript.Runtime.State;
using System;

Console.WriteLine(typeof(InjectionRuntimeState).GetProperties().Length);
```

<a name="entry-csharp-using-injectionscript-runtime-state-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-injectionscript-runtime"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-injectionscript-runtime)

<a name="entry-csharp-using-injectionscript-runtime-using-injectionscriptruntime"></a>
## `using InjectionScript.Runtime;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-injectionscript-runtime-용도"></a>
### 용도

게임 호출, 상태 및 이동을 위한 Injection 호환 계약을 담습니다.

대표 형식 `FollowComparison`.

<a name="entry-csharp-using-injectionscript-runtime-사용-시점"></a>
### 사용 시점

`Follow` 중지 조건에서 높이나 거리를 임곗값과 비교할 때 `FollowComparison`을 사용합니다.

<a name="entry-csharp-using-injectionscript-runtime-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using InjectionScript.Runtime;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `InjectionScript.dll`

<a name="entry-csharp-using-injectionscript-runtime-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using InjectionScript.Runtime;

System.Console.WriteLine(typeof(FollowComparison).Name);
```

<a name="entry-csharp-using-injectionscript-runtime-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using InjectionScript.Runtime;
using System;

Console.WriteLine(typeof(FollowComparison).GetEnumNames().Length);
```

<a name="entry-csharp-using-injectionscript-runtime-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-internal"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-internal) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-internal)

<a name="entry-csharp-using-internal-using-internal"></a>
## `using Internal;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-internal-용도"></a>
### 용도

CLR 내부 구현에서 사용하는 콘솔 기능을 담습니다.

대표 형식 `Internal.Console`.

<a name="entry-csharp-using-internal-사용-시점"></a>
### 사용 시점

CLR 종속성을 추적할 때 `Internal.Console`을 선언한 어셈블리를 확인합니다. 애플리케이션 콘솔 출력에는 `System.Console`을 사용합니다.

<a name="entry-csharp-using-internal-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using Internal;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Private.CoreLib.dll`

<a name="entry-csharp-using-internal-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using Internal;

System.Console.WriteLine(typeof(Internal.Console).Name);
```

<a name="entry-csharp-using-internal-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using Internal;
using System;

System.Console.WriteLine(typeof(Internal.Console).Assembly.GetName().Name);
```

<a name="entry-csharp-using-internal-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · .NET 10](https://learn.microsoft.com/dotnet/api/?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeri)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-using-mp3sharpdecodingdecoderslayeri"></a>
## `using MP3Sharp.Decoding.Decoders.LayerI;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-용도"></a>
### 용도

MPEG Layer I 부대역 디코딩 구현을 담습니다.

대표 형식 `SubbandLayer1`.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-사용-시점"></a>
### 사용 시점

서브밴드 처리에 문제가 있을 때 MPEG Layer I 테스트 자료로 `SubbandLayer1`을 확인합니다.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using MP3Sharp.Decoding.Decoders.LayerI;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerI;

System.Console.WriteLine(typeof(SubbandLayer1).Name);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using MP3Sharp.Decoding.Decoders.LayerI;
using System;

Console.WriteLine(typeof(SubbandLayer1).GetConstructors().Length);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeri-관련-항목"></a>
### 관련 항목

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layerii)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-using-mp3sharpdecodingdecoderslayerii"></a>
## `using MP3Sharp.Decoding.Decoders.LayerII;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-용도"></a>
### 용도

MPEG Layer II 부대역 디코딩 구현을 담습니다.

대표 형식 `SubbandLayer2`.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-사용-시점"></a>
### 사용 시점

비트 할당과 서브밴드 디코딩을 디버그할 때 MPEG Layer II 테스트 자료로 `SubbandLayer2`를 확인합니다.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using MP3Sharp.Decoding.Decoders.LayerII;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerII;

System.Console.WriteLine(typeof(SubbandLayer2).Name);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using MP3Sharp.Decoding.Decoders.LayerII;
using System;

Console.WriteLine(typeof(SubbandLayer2).GetConstructors().Length);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layerii-관련-항목"></a>
### 관련 항목

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders-layeriii)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-using-mp3sharpdecodingdecoderslayeriii"></a>
## `using MP3Sharp.Decoding.Decoders.LayerIII;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-용도"></a>
### 용도

MPEG Layer III의 그래뉼과 스케일 팩터 메타데이터를 정의합니다.

대표 형식 `GranuleInfo`.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-사용-시점"></a>
### 사용 시점

MPEG Layer III를 디버그하면서 특정 프레임과 채널의 그래뉼 메타데이터를 비교할 때 `GranuleInfo`를 사용합니다.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using MP3Sharp.Decoding.Decoders.LayerIII;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerIII;

System.Console.WriteLine(typeof(GranuleInfo).Name);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using MP3Sharp.Decoding.Decoders.LayerIII;
using System;

Console.WriteLine(typeof(GranuleInfo).GetFields().Length);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-layeriii-관련-항목"></a>
### 관련 항목

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-decoding-decoders"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding-decoders)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-using-mp3sharpdecodingdecoders"></a>
## `using MP3Sharp.Decoding.Decoders;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-decoding-decoders-용도"></a>
### 용도

디코더 인터페이스와 각 MPEG 계층용 구현을 정의합니다.

대표 형식 `IFrameDecoder`.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-사용-시점"></a>
### 사용 시점

특정 MPEG 레이어를 처리하는 디코더를 식별할 때 `IFrameDecoder` 구현을 확인합니다.

<a name="entry-csharp-using-mp3sharp-decoding-decoders-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using MP3Sharp.Decoding.Decoders;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-decoding-decoders-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using MP3Sharp.Decoding.Decoders;

System.Console.WriteLine(typeof(IFrameDecoder).Name);
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using MP3Sharp.Decoding.Decoders;
using System;

Console.WriteLine(typeof(IFrameDecoder).IsAssignableFrom(typeof(LayerIDecoder)));
```

<a name="entry-csharp-using-mp3sharp-decoding-decoders-관련-항목"></a>
### 관련 항목

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-decoding"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-decoding)

<a name="entry-csharp-using-mp3sharp-decoding-using-mp3sharpdecoding"></a>
## `using MP3Sharp.Decoding;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-decoding-용도"></a>
### 용도

MP3 비트스트림 리더, 디코더 및 프레임 메타데이터를 담습니다.

대표 형식 `Decoder`.

<a name="entry-csharp-using-mp3sharp-decoding-사용-시점"></a>
### 사용 시점

읽기 또는 디코딩 문제의 범위를 좁힐 때 알려진 MP3 프레임으로 `Decoder`를 테스트합니다.

<a name="entry-csharp-using-mp3sharp-decoding-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using MP3Sharp.Decoding;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-decoding-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using MP3Sharp.Decoding;

System.Console.WriteLine(typeof(Decoder).Name);
```

<a name="entry-csharp-using-mp3sharp-decoding-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using MP3Sharp.Decoding;
using System;

Console.WriteLine(typeof(Decoder).GetConstructors().Length);
```

<a name="entry-csharp-using-mp3sharp-decoding-관련-항목"></a>
### 관련 항목

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-io"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-io)

<a name="entry-csharp-using-mp3sharp-io-using-mp3sharpio"></a>
## `using MP3Sharp.IO;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-io-용도"></a>
### 용도

RIFF/WAV 데이터와 버퍼링된 오디오 출력을 위한 도구를 제공합니다.

대표 형식 `WaveFile`.

<a name="entry-csharp-using-mp3sharp-io-사용-시점"></a>
### 사용 시점

디코더 테스트에서 PCM 출력을 RIFF/WAV로 저장해 들어보거나 비교할 때 `WaveFile`을 사용합니다.

<a name="entry-csharp-using-mp3sharp-io-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using MP3Sharp.IO;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-io-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using MP3Sharp.IO;

System.Console.WriteLine(typeof(WaveFile).Name);
```

<a name="entry-csharp-using-mp3sharp-io-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using MP3Sharp.IO;
using System;

Console.WriteLine(typeof(WaveFile).BaseType?.Name);
```

<a name="entry-csharp-using-mp3sharp-io-관련-항목"></a>
### 관련 항목

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp-support"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp-support)

<a name="entry-csharp-using-mp3sharp-support-using-mp3sharpsupport"></a>
## `using MP3Sharp.Support;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-support-용도"></a>
### 용도

MP3 디코더 구현에서 사용하는 호환성 도구를 담습니다.

대표 형식 `SupportClass`.

<a name="entry-csharp-using-mp3sharp-support-사용-시점"></a>
### 사용 시점

호환성 도우미를 계속 사용하는 이식된 MP3 디코더 코드를 유지보수할 때 `SupportClass`를 확인합니다.

<a name="entry-csharp-using-mp3sharp-support-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using MP3Sharp.Support;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-support-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using MP3Sharp.Support;

System.Console.WriteLine(typeof(SupportClass).Name);
```

<a name="entry-csharp-using-mp3sharp-support-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using MP3Sharp.Support;
using System;

Console.WriteLine(typeof(SupportClass).Assembly.GetName().Name);
```

<a name="entry-csharp-using-mp3sharp-support-관련-항목"></a>
### 관련 항목

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-mp3sharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-mp3sharp)

<a name="entry-csharp-using-mp3sharp-using-mp3sharp"></a>
## `using MP3Sharp;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-mp3sharp-용도"></a>
### 용도

MP3 프레임을 PCM 데이터로 디코딩하는 스트림을 제공합니다.

대표 형식 `MP3Stream`.

<a name="entry-csharp-using-mp3sharp-사용-시점"></a>
### 사용 시점

오디오 구성 요소가 압축된 MP3 프레임을 PCM으로 변환해 `Stream`으로 읽을 때 `MP3Stream`을 사용합니다.

<a name="entry-csharp-using-mp3sharp-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using MP3Sharp;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `MP3Sharp.dll`

<a name="entry-csharp-using-mp3sharp-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using MP3Sharp;

System.Console.WriteLine(typeof(MP3Stream).Name);
```

<a name="entry-csharp-using-mp3sharp-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using MP3Sharp;
using System;

Console.WriteLine(typeof(System.IO.Stream).IsAssignableFrom(typeof(MP3Stream)));
```

<a name="entry-csharp-using-mp3sharp-관련-항목"></a>
### 관련 항목

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-microsoft-csharp-runtimebinder"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp-runtimebinder)

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-using-microsoftcsharpruntimebinder"></a>
## `using Microsoft.CSharp.RuntimeBinder;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-용도"></a>
### 용도

C# 동적 연산을 런타임에 바인딩합니다.

대표 형식 `RuntimeBinderException`.

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-사용-시점"></a>
### 사용 시점

예상한 멤버가 없을 때 RuntimeBinderException을 처리합니다.

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using Microsoft.CSharp.RuntimeBinder;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `Microsoft.CSharp.dll`

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using Microsoft.CSharp.RuntimeBinder;

System.Console.WriteLine(typeof(RuntimeBinderException).Name);
```

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using Microsoft.CSharp.RuntimeBinder;

dynamic value = "ore";
try { Console.WriteLine(value.MissingName); }
catch (RuntimeBinderException) { Console.WriteLine("Member unavailable"); }
```

<a name="entry-csharp-using-microsoft-csharp-runtimebinder-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · Microsoft.CSharp.RuntimeBinder](https://learn.microsoft.com/dotnet/api/microsoft.csharp.runtimebinder?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.csharp.runtimebinder?view=net-10.0`


<a name="entry-csharp-using-microsoft-csharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-csharp)

<a name="entry-csharp-using-microsoft-csharp-using-microsoftcsharp"></a>
## `using Microsoft.CSharp;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-csharp-용도"></a>
### 용도

기존 CodeDOM 소스 생성기용 C# 공급자입니다.

대표 형식 `CSharpCodeProvider`.

<a name="entry-csharp-using-microsoft-csharp-사용-시점"></a>
### 사용 시점

System.CodeDom 패키지를 참조하는 기존 코드 생성 흐름에서 사용합니다. FileExtension은 컴파일러 실행 없이 확인할 수 있습니다.

<a name="entry-csharp-using-microsoft-csharp-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 추가 어셈블리 참조 필요 `using Microsoft.CSharp;`
- 어셈블리 `System.CodeDom.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.CodeDom.dll`

<a name="entry-csharp-using-microsoft-csharp-짧은-예제--cs"></a>
### 짧은 예제 · .cs

외부 어셈블리 예제를 실행하려면 배포본에 추가 종속성이 필요합니다.

```csharp
using Microsoft.CSharp;

System.Console.WriteLine(typeof(CSharpCodeProvider).Name);
```

<a name="entry-csharp-using-microsoft-csharp-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using Microsoft.CSharp;

using var provider = new CSharpCodeProvider();
Console.WriteLine(provider.FileExtension);
```

<a name="entry-csharp-using-microsoft-csharp-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · Microsoft.CSharp](https://learn.microsoft.com/dotnet/api/microsoft.csharp?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.csharp?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-microsoft-codeanalysis-csharp-scripting"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-scripting)

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-scripting-using-microsoftcodeanalysiscsharpscripting"></a>
## `using Microsoft.CodeAnalysis.CSharp.Scripting;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-scripting-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.CompilerHost/CSharpScriptCompiler.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-scripting-가져오기-예제"></a>
### 가져오기 예제

```csharp
using Microsoft.CodeAnalysis.CSharp.Scripting;
```


<a name="entry-csharp-using-microsoft-codeanalysis-csharp-syntax"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp-syntax)

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-syntax-using-microsoftcodeanalysiscsharpsyntax"></a>
## `using Microsoft.CodeAnalysis.CSharp.Syntax;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-syntax-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceAnalysis.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceSymbols.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CSharpApiCallCatalog.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-syntax-가져오기-예제"></a>
### 가져오기 예제

```csharp
using Microsoft.CodeAnalysis.CSharp.Syntax;
```


<a name="entry-csharp-using-microsoft-codeanalysis-csharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-csharp)

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-using-microsoftcodeanalysiscsharp"></a>
## `using Microsoft.CodeAnalysis.CSharp;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceAnalysis.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceSymbols.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CSharpApiCallCatalog.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-csharp-가져오기-예제"></a>
### 가져오기 예제

```csharp
using Microsoft.CodeAnalysis.CSharp;
```


<a name="entry-csharp-using-microsoft-codeanalysis-completion"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-completion)

<a name="entry-csharp-using-microsoft-codeanalysis-completion-using-microsoftcodeanalysiscompletion"></a>
## `using Microsoft.CodeAnalysis.Completion;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-microsoft-codeanalysis-completion-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.CompilerHost/CSharpLanguageService.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-completion-가져오기-예제"></a>
### 가져오기 예제

```csharp
using Microsoft.CodeAnalysis.Completion;
```


<a name="entry-csharp-using-microsoft-codeanalysis-findsymbols"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-findsymbols)

<a name="entry-csharp-using-microsoft-codeanalysis-findsymbols-using-microsoftcodeanalysisfindsymbols"></a>
## `using Microsoft.CodeAnalysis.FindSymbols;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-microsoft-codeanalysis-findsymbols-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.CompilerHost/CSharpLanguageService.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-findsymbols-가져오기-예제"></a>
### 가져오기 예제

```csharp
using Microsoft.CodeAnalysis.FindSymbols;
```


<a name="entry-csharp-using-microsoft-codeanalysis-operations"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-operations)

<a name="entry-csharp-using-microsoft-codeanalysis-operations-using-microsoftcodeanalysisoperations"></a>
## `using Microsoft.CodeAnalysis.Operations;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-microsoft-codeanalysis-operations-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.CompilerHost/CSharpCancellationRewriter.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-operations-가져오기-예제"></a>
### 가져오기 예제

```csharp
using Microsoft.CodeAnalysis.Operations;
```


<a name="entry-csharp-using-microsoft-codeanalysis-quickinfo"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-quickinfo)

<a name="entry-csharp-using-microsoft-codeanalysis-quickinfo-using-microsoftcodeanalysisquickinfo"></a>
## `using Microsoft.CodeAnalysis.QuickInfo;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-microsoft-codeanalysis-quickinfo-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.CompilerHost/CSharpLanguageService.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-quickinfo-가져오기-예제"></a>
### 가져오기 예제

```csharp
using Microsoft.CodeAnalysis.QuickInfo;
```


<a name="entry-csharp-using-microsoft-codeanalysis-scripting"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-scripting)

<a name="entry-csharp-using-microsoft-codeanalysis-scripting-using-microsoftcodeanalysisscripting"></a>
## `using Microsoft.CodeAnalysis.Scripting;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-microsoft-codeanalysis-scripting-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.CompilerHost/CompilerContext.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CSharpScriptCompiler.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-scripting-가져오기-예제"></a>
### 가져오기 예제

```csharp
using Microsoft.CodeAnalysis.Scripting;
```


<a name="entry-csharp-using-microsoft-codeanalysis-text"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis-text)

<a name="entry-csharp-using-microsoft-codeanalysis-text-using-microsoftcodeanalysistext"></a>
## `using Microsoft.CodeAnalysis.Text;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-microsoft-codeanalysis-text-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceAnalysis.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CSharpLanguageService.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-text-가져오기-예제"></a>
### 가져오기 예제

```csharp
using Microsoft.CodeAnalysis.Text;
```


<a name="entry-csharp-using-microsoft-codeanalysis"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-codeanalysis)

<a name="entry-csharp-using-microsoft-codeanalysis-using-microsoftcodeanalysis"></a>
## `using Microsoft.CodeAnalysis;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-microsoft-codeanalysis-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.CompilerHost/CompilerContext.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceAnalysis.cs`
- `Project_Full/src/ClassicUO.CompilerHost/CompilerSourceSymbols.cs`

<a name="entry-csharp-using-microsoft-codeanalysis-가져오기-예제"></a>
### 가져오기 예제

```csharp
using Microsoft.CodeAnalysis;
```


<a name="entry-csharp-using-microsoft-sqlserver-server"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-sqlserver-server)

<a name="entry-csharp-using-microsoft-sqlserver-server-using-microsoftsqlserverserver"></a>
## `using Microsoft.SqlServer.Server;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-sqlserver-server-용도"></a>
### 용도

기존 SQL Server 레코드, 메타데이터, 사용자 정의 형식을 다루는 보조 형식입니다.

대표 형식 `SqlMetaData`.

<a name="entry-csharp-using-microsoft-sqlserver-server-사용-시점"></a>
### 사용 시점

기존 System.Data.SqlClient 프로젝트에서 테이블 값 매개 변수의 스키마를 나타낼 때 사용합니다. 공급자 패키지를 확인합니다.

<a name="entry-csharp-using-microsoft-sqlserver-server-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 추가 어셈블리 참조 필요 `using Microsoft.SqlServer.Server;`
- 어셈블리 `System.Data.SqlClient.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Data.SqlClient.dll`

<a name="entry-csharp-using-microsoft-sqlserver-server-짧은-예제--cs"></a>
### 짧은 예제 · .cs

외부 어셈블리 예제를 실행하려면 배포본에 추가 종속성이 필요합니다.

```csharp
using Microsoft.SqlServer.Server;

System.Console.WriteLine(typeof(SqlMetaData).Name);
```

<a name="entry-csharp-using-microsoft-sqlserver-server-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using Microsoft.SqlServer.Server;

var column = new SqlMetaData("Quantity", System.Data.SqlDbType.Int);
Console.WriteLine(column.Name);
```

<a name="entry-csharp-using-microsoft-sqlserver-server-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · Microsoft.SqlServer.Server](https://learn.microsoft.com/dotnet/api/microsoft.sqlserver.server?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.sqlserver.server?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-microsoft-visualbasic-compilerservices"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-compilerservices)

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-using-microsoftvisualbasiccompilerservices"></a>
## `using Microsoft.VisualBasic.CompilerServices;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-용도"></a>
### 용도

Visual Basic 컴파일러 규칙을 런타임에 구현하는 보조 기능입니다.

대표 형식 `Conversions`.

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-사용-시점"></a>
### 사용 시점

이전 Visual Basic 변환 규칙을 재현하는 호환 어댑터에서 사용합니다.

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using Microsoft.VisualBasic.CompilerServices;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `Microsoft.VisualBasic.Core.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `Microsoft.VisualBasic.Core.dll`

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using Microsoft.VisualBasic.CompilerServices;

System.Console.WriteLine(typeof(Conversions).Name);
```

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using Microsoft.VisualBasic.CompilerServices;

int count = Conversions.ToInteger("42");
Console.WriteLine(count + 1);
```

<a name="entry-csharp-using-microsoft-visualbasic-compilerservices-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · Microsoft.VisualBasic.CompilerServices](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic.compilerservices?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic.compilerservices?view=net-10.0`


<a name="entry-csharp-using-microsoft-visualbasic-fileio"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic-fileio)

<a name="entry-csharp-using-microsoft-visualbasic-fileio-using-microsoftvisualbasicfileio"></a>
## `using Microsoft.VisualBasic.FileIO;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-visualbasic-fileio-용도"></a>
### 용도

Visual Basic에서 제공하는 텍스트 구문 분석과 파일 작업입니다.

대표 형식 `TextFieldParser`.

<a name="entry-csharp-using-microsoft-visualbasic-fileio-사용-시점"></a>
### 사용 시점

TextFieldParser로 따옴표가 있는 CSV 필드를 읽습니다.

<a name="entry-csharp-using-microsoft-visualbasic-fileio-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using Microsoft.VisualBasic.FileIO;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `Microsoft.VisualBasic.Core.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `Microsoft.VisualBasic.Core.dll`

<a name="entry-csharp-using-microsoft-visualbasic-fileio-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using Microsoft.VisualBasic.FileIO;

System.Console.WriteLine(typeof(TextFieldParser).Name);
```

<a name="entry-csharp-using-microsoft-visualbasic-fileio-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using Microsoft.VisualBasic.FileIO;

using var input = new System.IO.StringReader("\"Iron, pure\",42");
using var parser = new TextFieldParser(input);
parser.SetDelimiters(",");
Console.WriteLine(parser.ReadFields()![0]);
```

<a name="entry-csharp-using-microsoft-visualbasic-fileio-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · Microsoft.VisualBasic.FileIO](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic.fileio?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic.fileio?view=net-10.0`


<a name="entry-csharp-using-microsoft-visualbasic"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-visualbasic)

<a name="entry-csharp-using-microsoft-visualbasic-using-microsoftvisualbasic"></a>
## `using Microsoft.VisualBasic;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-visualbasic-용도"></a>
### 용도

Visual Basic과 공유하는 문자열 및 변환 함수입니다.

대표 형식 `Strings`.

<a name="entry-csharp-using-microsoft-visualbasic-사용-시점"></a>
### 사용 시점

식별자 끝부분을 추출하는 Visual Basic 코드를 이식하고 기존 동작을 유지할 때 사용합니다.

<a name="entry-csharp-using-microsoft-visualbasic-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using Microsoft.VisualBasic;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `Microsoft.VisualBasic.Core.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `Microsoft.VisualBasic.Core.dll`, `System.CodeDom.dll`

<a name="entry-csharp-using-microsoft-visualbasic-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using Microsoft.VisualBasic;

System.Console.WriteLine(typeof(Strings).Name);
```

<a name="entry-csharp-using-microsoft-visualbasic-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using Microsoft.VisualBasic;

Console.WriteLine(Strings.Right("ore-0042", 4));
```

<a name="entry-csharp-using-microsoft-visualbasic-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · Microsoft.VisualBasic](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic?view=net-10.0`


<a name="entry-csharp-using-microsoft-web-webview2-core"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-core)

<a name="entry-csharp-using-microsoft-web-webview2-core-using-microsoftwebwebview2core"></a>
## `using Microsoft.Web.WebView2.Core;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-microsoft-web-webview2-core-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.TheiaHost/Program.cs`
- `Project_Manager/src/ClassicUO.Manager/ManagerWebViewResources.cs`
- `Project_Manager/src/ClassicUO.Manager/Program.cs`

<a name="entry-csharp-using-microsoft-web-webview2-core-가져오기-예제"></a>
### 가져오기 예제

```csharp
using Microsoft.Web.WebView2.Core;
```


<a name="entry-csharp-using-microsoft-web-webview2-winforms"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-web-webview2-winforms)

<a name="entry-csharp-using-microsoft-web-webview2-winforms-using-microsoftwebwebview2winforms"></a>
## `using Microsoft.Web.WebView2.WinForms;`

[C#](KO-CSharp-Using-Index)

프로젝트 소스에서 사용하는 네임스페이스입니다. 가져오려면 해당 어셈블리 참조가 필요합니다.

<a name="entry-csharp-using-microsoft-web-webview2-winforms-사용-위치"></a>
### 사용 위치

- `Project_Full/src/ClassicUO.TheiaHost/Program.cs`
- `Project_Manager/src/ClassicUO.Manager/ManagerWebViewLifecycle.cs`
- `Project_Manager/src/ClassicUO.Manager/Program.cs`

<a name="entry-csharp-using-microsoft-web-webview2-winforms-가져오기-예제"></a>
### 가져오기 예제

```csharp
using Microsoft.Web.WebView2.WinForms;
```


<a name="entry-csharp-using-microsoft-win32-safehandles"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32-safehandles)

<a name="entry-csharp-using-microsoft-win32-safehandles-using-microsoftwin32safehandles"></a>
## `using Microsoft.Win32.SafeHandles;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-win32-safehandles-용도"></a>
### 용도

네이티브 핸들용 관리 래퍼입니다.

대표 형식 `SafeFileHandle`.

<a name="entry-csharp-using-microsoft-win32-safehandles-사용-시점"></a>
### 사용 시점

상호 운용 코드에서 받은 핸들의 해제 주체를 정합니다. 래퍼가 해제할 때 ownsHandle을 설정합니다.

<a name="entry-csharp-using-microsoft-win32-safehandles-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using Microsoft.Win32.SafeHandles;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `Microsoft.Win32.Registry.dll`, `System.Diagnostics.Process.dll`, `System.IO.MemoryMappedFiles.dll`, `System.IO.Pipes.dll`, `System.Private.CoreLib.dll`, `System.Security.Cryptography.dll`, `System.Security.Principal.Windows.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `Microsoft.Win32.Registry.dll`, `System.Diagnostics.Process.dll`, `System.IO.MemoryMappedFiles.dll`, `System.IO.Pipes.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Cryptography.dll`, `System.Security.Principal.Windows.dll`

<a name="entry-csharp-using-microsoft-win32-safehandles-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using Microsoft.Win32.SafeHandles;

System.Console.WriteLine(typeof(SafeFileHandle).Name);
```

<a name="entry-csharp-using-microsoft-win32-safehandles-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using Microsoft.Win32.SafeHandles;

using var sentinel = new SafeFileHandle(IntPtr.Zero, ownsHandle: false);
Console.WriteLine(sentinel.IsInvalid);
```

<a name="entry-csharp-using-microsoft-win32-safehandles-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · Microsoft.Win32.SafeHandles](https://learn.microsoft.com/dotnet/api/microsoft.win32.safehandles?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.win32.safehandles?view=net-10.0`


<a name="entry-csharp-using-microsoft-win32"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-win32)

<a name="entry-csharp-using-microsoft-win32-using-microsoftwin32"></a>
## `using Microsoft.Win32;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-win32-용도"></a>
### 용도

Windows 레지스트리의 키, 하이브, 뷰를 제공합니다.

대표 형식 `RegistryHive`.

<a name="entry-csharp-using-microsoft-win32-사용-시점"></a>
### 사용 시점

Windows 도구에서 RegistryHive로 설정의 저장 범위를 표현합니다.

<a name="entry-csharp-using-microsoft-win32-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using Microsoft.Win32;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `Microsoft.Win32.Registry.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `Microsoft.Win32.Registry.dll`, `Microsoft.Win32.SystemEvents.dll`

<a name="entry-csharp-using-microsoft-win32-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using Microsoft.Win32;

System.Console.WriteLine(typeof(RegistryHive).Name);
```

<a name="entry-csharp-using-microsoft-win32-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using Microsoft.Win32;

if (OperatingSystem.IsWindows())
{
    RegistryHive scope = RegistryHive.CurrentUser;
    Console.WriteLine(scope);
}
```

<a name="entry-csharp-using-microsoft-win32-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · Microsoft.Win32](https://learn.microsoft.com/dotnet/api/microsoft.win32?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.win32?view=net-10.0`


<a name="entry-csharp-using-microsoft-xna-framework-audio"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-audio)

<a name="entry-csharp-using-microsoft-xna-framework-audio-using-microsoftxnaframeworkaudio"></a>
## `using Microsoft.Xna.Framework.Audio;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-audio-용도"></a>
### 용도

FNA의 효과음, 스트리밍 오디오 및 오디오 채널 정의입니다.

대표 형식 `AudioChannels`.

<a name="entry-csharp-using-microsoft-xna-framework-audio-사용-시점"></a>
### 사용 시점

오디오 메타데이터에 예상 채널 구성을 기록할 때 사용합니다.

<a name="entry-csharp-using-microsoft-xna-framework-audio-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using Microsoft.Xna.Framework.Audio;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-audio-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using Microsoft.Xna.Framework.Audio;

System.Console.WriteLine(typeof(AudioChannels).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-audio-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using Microsoft.Xna.Framework.Audio;

AudioChannels layout = AudioChannels.Stereo;
Console.WriteLine((int)layout);
```

<a name="entry-csharp-using-microsoft-xna-framework-audio-관련-항목"></a>
### 관련 항목

- [FNA](https://fna-xna.github.io/)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-content"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-content)

<a name="entry-csharp-using-microsoft-xna-framework-content-using-microsoftxnaframeworkcontent"></a>
## `using Microsoft.Xna.Framework.Content;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-content-용도"></a>
### 용도

컴파일된 XNA/FNA 자산 로드와 직렬화 메타데이터를 제공합니다.

대표 형식 `ContentSerializerAttribute`.

<a name="entry-csharp-using-microsoft-xna-framework-content-사용-시점"></a>
### 사용 시점

그래픽 또는 오디오 런타임을 시작하기 전에 콘텐츠 모델의 직렬화 옵션을 확인합니다.

<a name="entry-csharp-using-microsoft-xna-framework-content-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using Microsoft.Xna.Framework.Content;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-content-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using Microsoft.Xna.Framework.Content;

System.Console.WriteLine(typeof(ContentSerializerAttribute).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-content-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using Microsoft.Xna.Framework.Content;

var field = new ContentSerializerAttribute { Optional = true };
Console.WriteLine(field.Optional);
```

<a name="entry-csharp-using-microsoft-xna-framework-content-관련-항목"></a>
### 관련 항목

- [FNA](https://fna-xna.github.io/)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-design"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-design)

<a name="entry-csharp-using-microsoft-xna-framework-design-using-microsoftxnaframeworkdesign"></a>
## `using Microsoft.Xna.Framework.Design;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-design-용도"></a>
### 용도

FNA 수학 형식과 디자인 타임 값의 변환기입니다.

대표 형식 `Vector2Converter`.

<a name="entry-csharp-using-microsoft-xna-framework-design-사용-시점"></a>
### 사용 시점

TypeConverter를 지원하는 속성 창에서 벡터를 확인하거나 변환합니다.

<a name="entry-csharp-using-microsoft-xna-framework-design-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using Microsoft.Xna.Framework.Design;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-design-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using Microsoft.Xna.Framework.Design;

System.Console.WriteLine(typeof(Vector2Converter).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-design-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using Microsoft.Xna.Framework.Design;

var converter = new Vector2Converter();
Console.WriteLine(converter.CanConvertTo(typeof(string)));
```

<a name="entry-csharp-using-microsoft-xna-framework-design-관련-항목"></a>
### 관련 항목

- [FNA](https://fna-xna.github.io/)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics-packedvector)

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-using-microsoftxnaframeworkgraphicspackedvector"></a>
## `using Microsoft.Xna.Framework.Graphics.PackedVector;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-용도"></a>
### 용도

정점 및 픽셀 구성 요소를 압축해 표현하는 형식입니다.

대표 형식 `HalfVector2`.

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-사용-시점"></a>
### 사용 시점

부동 소수점 값 두 개를 반정밀도로 저장한 다음 자산 검증에서 풀어 확인합니다.

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using Microsoft.Xna.Framework.Graphics.PackedVector;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using Microsoft.Xna.Framework.Graphics.PackedVector;

System.Console.WriteLine(typeof(HalfVector2).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using Microsoft.Xna.Framework.Graphics.PackedVector;

var packed = new HalfVector2(0.5f, 1f);
Console.WriteLine(packed.ToVector2().X);
```

<a name="entry-csharp-using-microsoft-xna-framework-graphics-packedvector-관련-항목"></a>
### 관련 항목

- [FNA](https://fna-xna.github.io/)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-graphics"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-graphics)

<a name="entry-csharp-using-microsoft-xna-framework-graphics-using-microsoftxnaframeworkgraphics"></a>
## `using Microsoft.Xna.Framework.Graphics;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-graphics-용도"></a>
### 용도

그래픽 장치, 텍스처, 효과, 카메라 투영 및 그리기 API입니다.

대표 형식 `Viewport`.

<a name="entry-csharp-using-microsoft-xna-framework-graphics-사용-시점"></a>
### 사용 시점

오버레이의 뷰포트를 표시하고 가로세로 비율을 계산합니다.

<a name="entry-csharp-using-microsoft-xna-framework-graphics-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using Microsoft.Xna.Framework.Graphics;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.Renderer.dll`, `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-graphics-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using Microsoft.Xna.Framework.Graphics;

System.Console.WriteLine(typeof(Viewport).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-graphics-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using Microsoft.Xna.Framework.Graphics;

var viewport = new Viewport(0, 0, 1920, 1080);
Console.WriteLine(viewport.AspectRatio);
```

<a name="entry-csharp-using-microsoft-xna-framework-graphics-관련-항목"></a>
### 관련 항목

- [FNA](https://fna-xna.github.io/)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-input-touch"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input-touch)

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-using-microsoftxnaframeworkinputtouch"></a>
## `using Microsoft.Xna.Framework.Input.Touch;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-용도"></a>
### 용도

터치 접점, 제스처, 터치 장치 기능 형식입니다.

대표 형식 `TouchLocationState`.

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-사용-시점"></a>
### 사용 시점

입력 어댑터에서 누름, 움직임, 해제 상태 변화를 처리합니다.

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using Microsoft.Xna.Framework.Input.Touch;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using Microsoft.Xna.Framework.Input.Touch;

System.Console.WriteLine(typeof(TouchLocationState).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using Microsoft.Xna.Framework.Input.Touch;

TouchLocationState state = TouchLocationState.Pressed;
Console.WriteLine(state == TouchLocationState.Pressed);
```

<a name="entry-csharp-using-microsoft-xna-framework-input-touch-관련-항목"></a>
### 관련 항목

- [FNA](https://fna-xna.github.io/)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-input"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-input)

<a name="entry-csharp-using-microsoft-xna-framework-input-using-microsoftxnaframeworkinput"></a>
## `using Microsoft.Xna.Framework.Input;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-input-용도"></a>
### 용도

키보드, 게임패드, 마우스와 그 상태 형식입니다.

대표 형식 `Keys`.

<a name="entry-csharp-using-microsoft-xna-framework-input-사용-시점"></a>
### 사용 시점

장치 입력을 읽기 전에 선택한 단축키를 키 바인딩 모델에 저장합니다.

<a name="entry-csharp-using-microsoft-xna-framework-input-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using Microsoft.Xna.Framework.Input;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-input-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using Microsoft.Xna.Framework.Input;

System.Console.WriteLine(typeof(Keys).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-input-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using Microsoft.Xna.Framework.Input;

Keys hotkey = Keys.F5;
Console.WriteLine(hotkey);
```

<a name="entry-csharp-using-microsoft-xna-framework-input-관련-항목"></a>
### 관련 항목

- [FNA](https://fna-xna.github.io/)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-media"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-media)

<a name="entry-csharp-using-microsoft-xna-framework-media-using-microsoftxnaframeworkmedia"></a>
## `using Microsoft.Xna.Framework.Media;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-media-용도"></a>
### 용도

미디어 재생과 음악 또는 영상의 상태 형식입니다.

대표 형식 `MediaState`.

<a name="entry-csharp-using-microsoft-xna-framework-media-사용-시점"></a>
### 사용 시점

재생 상태에 따라 표시기를 갱신합니다. 예제는 일시 정지 상태를 나타냅니다.

<a name="entry-csharp-using-microsoft-xna-framework-media-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using Microsoft.Xna.Framework.Media;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-media-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using Microsoft.Xna.Framework.Media;

System.Console.WriteLine(typeof(MediaState).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-media-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using Microsoft.Xna.Framework.Media;

MediaState state = MediaState.Paused;
Console.WriteLine(state == MediaState.Playing ? "Playing" : "Idle");
```

<a name="entry-csharp-using-microsoft-xna-framework-media-관련-항목"></a>
### 관련 항목

- [FNA](https://fna-xna.github.io/)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework-storage"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework-storage)

<a name="entry-csharp-using-microsoft-xna-framework-storage-using-microsoftxnaframeworkstorage"></a>
## `using Microsoft.Xna.Framework.Storage;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-storage-용도"></a>
### 용도

XNA 호환 저장 장치와 저장 데이터 컨테이너입니다.

대표 형식 `StorageContainer`.

<a name="entry-csharp-using-microsoft-xna-framework-storage-사용-시점"></a>
### 사용 시점

이식된 앱에서 사용하는 저장 API를 확인합니다. 실제 데이터에 접근하려면 컨테이너를 초기화해야 합니다.

<a name="entry-csharp-using-microsoft-xna-framework-storage-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using Microsoft.Xna.Framework.Storage;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-storage-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using Microsoft.Xna.Framework.Storage;

System.Console.WriteLine(typeof(StorageContainer).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-storage-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using Microsoft.Xna.Framework.Storage;

Console.WriteLine(typeof(StorageContainer).FullName);
```

<a name="entry-csharp-using-microsoft-xna-framework-storage-관련-항목"></a>
### 관련 항목

- [FNA](https://fna-xna.github.io/)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-microsoft-xna-framework"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-microsoft-xna-framework)

<a name="entry-csharp-using-microsoft-xna-framework-using-microsoftxnaframework"></a>
## `using Microsoft.Xna.Framework;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-microsoft-xna-framework-용도"></a>
### 용도

FNA의 XNA 호환 기하, 색상, 수학 형식입니다.

대표 형식 `Vector2`.

<a name="entry-csharp-using-microsoft-xna-framework-사용-시점"></a>
### 사용 시점

지도나 화면 배치에서 Vector2로 두 점 사이의 거리를 구합니다.

<a name="entry-csharp-using-microsoft-xna-framework-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using Microsoft.Xna.Framework;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `FNA.dll`

<a name="entry-csharp-using-microsoft-xna-framework-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using Microsoft.Xna.Framework;

System.Console.WriteLine(typeof(Vector2).Name);
```

<a name="entry-csharp-using-microsoft-xna-framework-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using Microsoft.Xna.Framework;

Console.WriteLine(Vector2.Distance(new Vector2(0, 0), new Vector2(3, 4)));
```

<a name="entry-csharp-using-microsoft-xna-framework-관련-항목"></a>
### 관련 항목

- [FNA](https://fna-xna.github.io/)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`


<a name="entry-csharp-using-sdl2"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-sdl2)

<a name="entry-csharp-using-sdl2-using-sdl2"></a>
## `using SDL2;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-sdl2-용도"></a>
### 용도

렌더링과 입력 구성 요소가 사용하는 SDL 2 네이티브 인터페이스를 제공합니다.

대표 형식 `SDL`.

<a name="entry-csharp-using-sdl2-사용-시점"></a>
### 사용 시점

그래픽 클라이언트 테스트에서 창과 입력을 처리하는 네이티브 공급자를 식별할 때 SDL 2의 `SDL` 바인딩을 확인합니다.

<a name="entry-csharp-using-sdl2-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using SDL2;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `FNA.dll`

<a name="entry-csharp-using-sdl2-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using SDL2;

System.Console.WriteLine(typeof(SDL).Name);
```

<a name="entry-csharp-using-sdl2-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using SDL2;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

<a name="entry-csharp-using-sdl2-관련-항목"></a>
### 관련 항목

- [FNA](https://fna-xna.github.io/)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-sdl3"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-sdl3)

<a name="entry-csharp-using-sdl3-using-sdl3"></a>
## `using SDL3;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-sdl3-용도"></a>
### 용도

지원되는 그래픽 및 입력 구성 요소를 위한 SDL 3 네이티브 인터페이스를 제공합니다.

대표 형식 `SDL`.

<a name="entry-csharp-using-sdl3-사용-시점"></a>
### 사용 시점

클라이언트의 SDL 3 공급자 설정과 네이티브 라이브러리 호환성을 검증할 때 `SDL` 바인딩을 확인합니다.

<a name="entry-csharp-using-sdl3-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using SDL3;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `FNA.dll`

<a name="entry-csharp-using-sdl3-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using SDL3;

System.Console.WriteLine(typeof(SDL).Name);
```

<a name="entry-csharp-using-sdl3-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using SDL3;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

<a name="entry-csharp-using-sdl3-관련-항목"></a>
### 관련 항목

- [FNA](https://fna-xna.github.io/)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-stbrectpacksharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-stbrectpacksharp)

<a name="entry-csharp-using-stbrectpacksharp-using-stbrectpacksharp"></a>
## `using StbRectPackSharp;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-stbrectpacksharp-용도"></a>
### 용도

텍스처 아틀라스에 직사각형을 배치하기 위한 구성 요소를 제공합니다.

대표 형식 `Packer`.

<a name="entry-csharp-using-stbrectpacksharp-사용-시점"></a>
### 사용 시점

여러 작은 스프라이트에 공유 텍스처 아틀라스의 사각형 영역을 할당할 때 `Packer`를 사용합니다.

<a name="entry-csharp-using-stbrectpacksharp-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using StbRectPackSharp;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.Utility.dll`

<a name="entry-csharp-using-stbrectpacksharp-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using StbRectPackSharp;

System.Console.WriteLine(typeof(Packer).Name);
```

<a name="entry-csharp-using-stbrectpacksharp-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using StbRectPackSharp;
using System;

Console.WriteLine(typeof(Packer).Assembly.GetName().Name);
```

<a name="entry-csharp-using-stbrectpacksharp-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-stbtexteditsharp"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-stbtexteditsharp)

<a name="entry-csharp-using-stbtexteditsharp-using-stbtexteditsharp"></a>
## `using StbTextEditSharp;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-stbtexteditsharp-용도"></a>
### 용도

텍스트 컨트롤의 편집 상태, 커서, 선택 및 실행 취소를 위한 구성 요소를 제공합니다.

대표 형식 `TextEdit`.

<a name="entry-csharp-using-stbtexteditsharp-사용-시점"></a>
### 사용 시점

사용자 지정 입력란에서 커서 이동, 선택, 실행 취소를 텍스트 렌더링과 별도로 관리할 때 `TextEdit`를 사용합니다.

<a name="entry-csharp-using-stbtexteditsharp-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using StbTextEditSharp;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.Utility.dll`

<a name="entry-csharp-using-stbtexteditsharp-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using StbTextEditSharp;

System.Console.WriteLine(typeof(TextEdit).Name);
```

<a name="entry-csharp-using-stbtexteditsharp-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using StbTextEditSharp;
using System;

Console.WriteLine(typeof(TextEdit).Assembly.GetName().Name);
```

<a name="entry-csharp-using-stbtexteditsharp-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-buffers-binary"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-binary)

<a name="entry-csharp-using-system-buffers-binary-using-systembuffersbinary"></a>
## `using System.Buffers.Binary;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-buffers-binary-용도"></a>
### 용도

바이트 순서를 명시하여 기본 값을 읽고 씁니다.

대표 형식 `BinaryPrimitives`.

<a name="entry-csharp-using-system-buffers-binary-사용-시점"></a>
### 사용 시점

파일 형식에 지정된 순서로 헤더 필드를 읽습니다.

<a name="entry-csharp-using-system-buffers-binary-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Buffers.Binary;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Private.CoreLib.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Memory.dll`, `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-buffers-binary-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using System.Buffers.Binary;

System.Console.WriteLine(typeof(BinaryPrimitives).Name);
```

<a name="entry-csharp-using-system-buffers-binary-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Buffers.Binary;

byte[] field = [0x01, 0x2C];
Console.WriteLine(BinaryPrimitives.ReadUInt16BigEndian(field));
```

<a name="entry-csharp-using-system-buffers-binary-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.Buffers.Binary](https://learn.microsoft.com/dotnet/api/system.buffers.binary?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers.binary?view=net-10.0`


<a name="entry-csharp-using-system-buffers-text"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers-text)

<a name="entry-csharp-using-system-buffers-text-using-systembufferstext"></a>
## `using System.Buffers.Text;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-buffers-text-용도"></a>
### 용도

UTF-8 버퍼를 구문 분석하고 서식을 지정합니다.

대표 형식 `Utf8Parser`.

<a name="entry-csharp-using-system-buffers-text-사용-시점"></a>
### 사용 시점

앞부분의 정수와 소비한 바이트 수를 얻어 다음 필드를 읽습니다.

<a name="entry-csharp-using-system-buffers-text-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Buffers.Text;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Private.CoreLib.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-buffers-text-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using System.Buffers.Text;

System.Console.WriteLine(typeof(Utf8Parser).Name);
```

<a name="entry-csharp-using-system-buffers-text-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Buffers.Text;

if (Utf8Parser.TryParse("42,iron"u8, out int amount, out int consumed))
    Console.WriteLine($"{amount} ({consumed} bytes)");
```

<a name="entry-csharp-using-system-buffers-text-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.Buffers.Text](https://learn.microsoft.com/dotnet/api/system.buffers.text?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers.text?view=net-10.0`


<a name="entry-csharp-using-system-buffers"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-buffers)

<a name="entry-csharp-using-system-buffers-using-systembuffers"></a>
## `using System.Buffers;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-buffers-용도"></a>
### 용도

버퍼 풀과 메모리 추상화를 제공합니다.

대표 형식 `ArrayPool<T>`.

<a name="entry-csharp-using-system-buffers-사용-시점"></a>
### 사용 시점

임시 배열을 대여하고 finally 블록에서 반환합니다.

<a name="entry-csharp-using-system-buffers-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Buffers;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Memory.dll`, `System.Private.CoreLib.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-buffers-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using System.Buffers;

System.Console.WriteLine(typeof(ArrayPool<int>).Name);
```

<a name="entry-csharp-using-system-buffers-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Buffers;

byte[] buffer = ArrayPool<byte>.Shared.Rent(16);
try { buffer[0] = 42; Console.WriteLine(buffer[0]); }
finally { ArrayPool<byte>.Shared.Return(buffer); }
```

<a name="entry-csharp-using-system-buffers-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.Buffers](https://learn.microsoft.com/dotnet/api/system.buffers?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers?view=net-10.0`


<a name="entry-csharp-using-system-codedom-compiler"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom-compiler)

<a name="entry-csharp-using-system-codedom-compiler-using-systemcodedomcompiler"></a>
## `using System.CodeDom.Compiler;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-codedom-compiler-용도"></a>
### 용도

소스 생성기용 메타데이터 및 도구 형식입니다. GeneratedCodeAttribute는 핵심 런타임에 포함됩니다.

대표 형식 `GeneratedCodeAttribute`.

<a name="entry-csharp-using-system-codedom-compiler-사용-시점"></a>
### 사용 시점

생성된 선언에 생성 도구 이름과 버전을 표시합니다.

<a name="entry-csharp-using-system-codedom-compiler-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.CodeDom.Compiler;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Private.CoreLib.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.CodeDom.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-codedom-compiler-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using System.CodeDom.Compiler;

System.Console.WriteLine(typeof(GeneratedCodeAttribute).Name);
```

<a name="entry-csharp-using-system-codedom-compiler-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.CodeDom.Compiler;

var origin = new GeneratedCodeAttribute("ExampleGenerator", "1.0");
Console.WriteLine(origin.Tool);
```

<a name="entry-csharp-using-system-codedom-compiler-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.CodeDom.Compiler](https://learn.microsoft.com/dotnet/api/system.codedom.compiler?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.codedom.compiler?view=net-10.0`


<a name="entry-csharp-using-system-codedom"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-codedom)

<a name="entry-csharp-using-system-codedom-using-systemcodedom"></a>
## `using System.CodeDom;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-codedom-용도"></a>
### 용도

소스 코드를 객체 트리로 표현하는 형식입니다.

대표 형식 `CodeTypeDeclaration`.

<a name="entry-csharp-using-system-codedom-사용-시점"></a>
### 사용 시점

기존 CodeDOM 파이프라인에서 소스를 생성하기 전에 클래스와 멤버를 기술합니다. System.CodeDom이 필요합니다.

<a name="entry-csharp-using-system-codedom-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 추가 어셈블리 참조 필요 `using System.CodeDom;`
- 어셈블리 `System.CodeDom.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.CodeDom.dll`

<a name="entry-csharp-using-system-codedom-짧은-예제--cs"></a>
### 짧은 예제 · .cs

외부 어셈블리 예제를 실행하려면 배포본에 추가 종속성이 필요합니다.

```csharp
using System.CodeDom;

System.Console.WriteLine(typeof(CodeTypeDeclaration).Name);
```

<a name="entry-csharp-using-system-codedom-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.CodeDom;

var model = new CodeTypeDeclaration("LootSummary");
model.Members.Add(new CodeMemberField(typeof(int), "Count"));
Console.WriteLine(model.Members.Count);
```

<a name="entry-csharp-using-system-codedom-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.CodeDom](https://learn.microsoft.com/dotnet/api/system.codedom?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.codedom?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-collections-concurrent"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-concurrent)

<a name="entry-csharp-using-system-collections-concurrent-using-systemcollectionsconcurrent"></a>
## `using System.Collections.Concurrent;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-concurrent-용도"></a>
### 용도

동시 접근에 안전한 컬렉션입니다.

대표 형식 `ConcurrentQueue<T>`.

<a name="entry-csharp-using-system-collections-concurrent-사용-시점"></a>
### 사용 시점

ConcurrentQueue로 동시에 실행되는 작업 간에 메시지를 전달합니다.

<a name="entry-csharp-using-system-collections-concurrent-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Collections.Concurrent;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Collections.Concurrent.dll`, `System.Private.CoreLib.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Collections.Concurrent.dll`, `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-collections-concurrent-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using System.Collections.Concurrent;

System.Console.WriteLine(typeof(ConcurrentQueue<int>).Name);
```

<a name="entry-csharp-using-system-collections-concurrent-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Collections.Concurrent;

var queue = new ConcurrentQueue<string>();
queue.Enqueue("Inventory refreshed");
if (queue.TryDequeue(out var message)) Console.WriteLine(message);
```

<a name="entry-csharp-using-system-collections-concurrent-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.Collections.Concurrent](https://learn.microsoft.com/dotnet/api/system.collections.concurrent?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.concurrent?view=net-10.0`


<a name="entry-csharp-using-system-collections-frozen"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-frozen)

<a name="entry-csharp-using-system-collections-frozen-using-systemcollectionsfrozen"></a>
## `using System.Collections.Frozen;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-frozen-용도"></a>
### 용도

생성 후 빠른 조회를 위해 최적화된 읽기 전용 컬렉션입니다.

대표 형식 `FrozenDictionary<TKey,TValue>`.

<a name="entry-csharp-using-system-collections-frozen-사용-시점"></a>
### 사용 시점

자주 조회하는 고정 카탈로그를 한 번 만들어 재사용합니다.

<a name="entry-csharp-using-system-collections-frozen-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Collections.Frozen;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Collections.Immutable.dll`

<a name="entry-csharp-using-system-collections-frozen-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using System.Collections.Frozen;

System.Console.WriteLine(typeof(FrozenDictionary<string,int>).Name);
```

<a name="entry-csharp-using-system-collections-frozen-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Collections.Frozen;
using System.Collections.Generic;

var items = new Dictionary<int, string> { [42] = "iron" }.ToFrozenDictionary();
Console.WriteLine(items[42]);
```

<a name="entry-csharp-using-system-collections-frozen-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.Collections.Frozen](https://learn.microsoft.com/dotnet/api/system.collections.frozen?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.frozen?view=net-10.0`


<a name="entry-csharp-using-system-collections-immutable"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-immutable)

<a name="entry-csharp-using-system-collections-immutable-using-systemcollectionsimmutable"></a>
## `using System.Collections.Immutable;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-immutable-용도"></a>
### 용도

변경 시 새 값을 반환하는 불변 컬렉션입니다.

대표 형식 `ImmutableArray<T>`.

<a name="entry-csharp-using-system-collections-immutable-사용-시점"></a>
### 사용 시점

인벤토리의 다음 스냅샷을 만들면서 이전 값을 유지합니다.

<a name="entry-csharp-using-system-collections-immutable-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Collections.Immutable;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Collections.Immutable.dll`

<a name="entry-csharp-using-system-collections-immutable-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using System.Collections.Immutable;

System.Console.WriteLine(typeof(ImmutableArray<int>).Name);
```

<a name="entry-csharp-using-system-collections-immutable-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Collections.Immutable;

var before = ImmutableArray.Create(12, 18);
var after = before.Add(25);
Console.WriteLine($"{before.Length} -> {after.Length}");
```

<a name="entry-csharp-using-system-collections-immutable-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.Collections.Immutable](https://learn.microsoft.com/dotnet/api/system.collections.immutable?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable?view=net-10.0`


<a name="entry-csharp-using-system-collections-objectmodel"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-objectmodel)

<a name="entry-csharp-using-system-collections-objectmodel-using-systemcollectionsobjectmodel"></a>
## `using System.Collections.ObjectModel;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-objectmodel-용도"></a>
### 용도

변경 알림이 있는 컬렉션 래퍼입니다.

대표 형식 `ObservableCollection<T>`.

<a name="entry-csharp-using-system-collections-objectmodel-사용-시점"></a>
### 사용 시점

요소가 추가되면 화면 목록을 갱신합니다.

<a name="entry-csharp-using-system-collections-objectmodel-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Collections.ObjectModel;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.ObjectModel.dll`, `System.Private.CoreLib.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-collections-objectmodel-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using System.Collections.ObjectModel;

System.Console.WriteLine(typeof(ObservableCollection<int>).Name);
```

<a name="entry-csharp-using-system-collections-objectmodel-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Collections.ObjectModel;

var lines = new ObservableCollection<string>();
lines.CollectionChanged += (_, change) => Console.WriteLine(change.Action);
lines.Add("Ready");
```

<a name="entry-csharp-using-system-collections-objectmodel-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.Collections.ObjectModel](https://learn.microsoft.com/dotnet/api/system.collections.objectmodel?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.objectmodel?view=net-10.0`


<a name="entry-csharp-using-system-collections-specialized"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections-specialized)

<a name="entry-csharp-using-system-collections-specialized-using-systemcollectionsspecialized"></a>
## `using System.Collections.Specialized;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-specialized-용도"></a>
### 용도

특수한 목록과 키-값 컬렉션을 제공합니다.

대표 형식 `NameValueCollection`.

<a name="entry-csharp-using-system-collections-specialized-사용-시점"></a>
### 사용 시점

기존 설정의 같은 키에 값이 여러 개면 NameValueCollection으로 읽습니다.

<a name="entry-csharp-using-system-collections-specialized-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Collections.Specialized;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Collections.NonGeneric.dll`, `System.Collections.Specialized.dll`, `System.ObjectModel.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Collections.NonGeneric.dll`, `System.Collections.Specialized.dll`, `System.ObjectModel.dll`

<a name="entry-csharp-using-system-collections-specialized-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using System.Collections.Specialized;

System.Console.WriteLine(typeof(NameValueCollection).Name);
```

<a name="entry-csharp-using-system-collections-specialized-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Collections.Specialized;

var options = new NameValueCollection();
options.Add("filter", "ore");
options.Add("filter", "wood");
Console.WriteLine(string.Join(", ", options.GetValues("filter")!));
```

<a name="entry-csharp-using-system-collections-specialized-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.Collections.Specialized](https://learn.microsoft.com/dotnet/api/system.collections.specialized?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.specialized?view=net-10.0`


<a name="entry-csharp-using-system-collections"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-collections)

<a name="entry-csharp-using-system-collections-using-systemcollections"></a>
## `using System.Collections;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-collections-용도"></a>
### 용도

제네릭이 아닌 컬렉션 인터페이스와 컨테이너입니다.

대표 형식 `ArrayList`.

<a name="entry-csharp-using-system-collections-사용-시점"></a>
### 사용 시점

IList를 받고 요소를 object로 반환하는 이전 API에 연결할 때 사용합니다.

<a name="entry-csharp-using-system-collections-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Collections;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Collections.NonGeneric.dll`, `System.Collections.dll`, `System.Private.CoreLib.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Collections.NonGeneric.dll`, `System.Collections.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-collections-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using System.Collections;

System.Console.WriteLine(typeof(ArrayList).Name);
```

<a name="entry-csharp-using-system-collections-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Collections;

IList oldList = new ArrayList { "iron", "copper" };
Console.WriteLine(oldList.Count);
```

<a name="entry-csharp-using-system-collections-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.Collections](https://learn.microsoft.com/dotnet/api/system.collections?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections?view=net-10.0`


<a name="entry-csharp-using-system-componentmodel-dataannotations-schema"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations-schema)

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-using-systemcomponentmodeldataannotationsschema"></a>
## `using System.ComponentModel.DataAnnotations.Schema;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-용도"></a>
### 용도

모델 멤버를 데이터베이스 스키마 및 열에 매핑하는 메타데이터입니다.

대표 형식 `ColumnAttribute`.

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-사용-시점"></a>
### 사용 시점

관계형 매퍼가 특성을 지원할 때 기존 열 이름을 선언합니다.

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.ComponentModel.DataAnnotations.Schema;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.ComponentModel.Annotations.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.ComponentModel.Annotations.dll`

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using System.ComponentModel.DataAnnotations.Schema;

System.Console.WriteLine(typeof(ColumnAttribute).Name);
```

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.ComponentModel.DataAnnotations.Schema;

var mapping = new ColumnAttribute("quantity");
Console.WriteLine(mapping.Name);
```

<a name="entry-csharp-using-system-componentmodel-dataannotations-schema-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.ComponentModel.DataAnnotations.Schema](https://learn.microsoft.com/dotnet/api/system.componentmodel.dataannotations.schema?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.schema?view=net-10.0`


<a name="entry-csharp-using-system-componentmodel-dataannotations"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-dataannotations)

<a name="entry-csharp-using-system-componentmodel-dataannotations-using-systemcomponentmodeldataannotations"></a>
## `using System.ComponentModel.DataAnnotations;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-componentmodel-dataannotations-용도"></a>
### 용도

선언적 유효성 검사 규칙과 표시 메타데이터입니다.

대표 형식 `RangeAttribute`.

<a name="entry-csharp-using-system-componentmodel-dataannotations-사용-시점"></a>
### 사용 시점

설정을 적용하기 전에 간격이 범위 안에 있는지 확인합니다.

<a name="entry-csharp-using-system-componentmodel-dataannotations-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.ComponentModel.DataAnnotations;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.ComponentModel.Annotations.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.ComponentModel.Annotations.dll`

<a name="entry-csharp-using-system-componentmodel-dataannotations-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using System.ComponentModel.DataAnnotations;

System.Console.WriteLine(typeof(RangeAttribute).Name);
```

<a name="entry-csharp-using-system-componentmodel-dataannotations-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.ComponentModel.DataAnnotations;

var allowed = new RangeAttribute(1, 60);
Console.WriteLine(allowed.IsValid(30));
```

<a name="entry-csharp-using-system-componentmodel-dataannotations-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.ComponentModel.DataAnnotations](https://learn.microsoft.com/dotnet/api/system.componentmodel.dataannotations?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations?view=net-10.0`


<a name="entry-csharp-using-system-componentmodel-design-serialization"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design-serialization)

<a name="entry-csharp-using-system-componentmodel-design-serialization-using-systemcomponentmodeldesignserialization"></a>
## `using System.ComponentModel.Design.Serialization;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-componentmodel-design-serialization-용도"></a>
### 용도

디자인 타임에 컴포넌트 값을 재구성하는 설명입니다.

대표 형식 `InstanceDescriptor`.

<a name="entry-csharp-using-system-componentmodel-design-serialization-사용-시점"></a>
### 사용 시점

디자인 직렬화기 또는 속성 내보내기 기능이 TimeSpan을 다시 만드는 방법을 기록합니다.

<a name="entry-csharp-using-system-componentmodel-design-serialization-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.ComponentModel.Design.Serialization;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`

<a name="entry-csharp-using-system-componentmodel-design-serialization-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using System.ComponentModel.Design.Serialization;

System.Console.WriteLine(typeof(InstanceDescriptor).Name);
```

<a name="entry-csharp-using-system-componentmodel-design-serialization-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.ComponentModel.Design.Serialization;

var ctor = typeof(TimeSpan).GetConstructor(new[] { typeof(long) })!;
var recipe = new InstanceDescriptor(ctor, new object[] { TimeSpan.TicksPerSecond });
Console.WriteLine(recipe.Invoke());
```

<a name="entry-csharp-using-system-componentmodel-design-serialization-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.ComponentModel.Design.Serialization](https://learn.microsoft.com/dotnet/api/system.componentmodel.design.serialization?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.design.serialization?view=net-10.0`


<a name="entry-csharp-using-system-componentmodel-design"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel-design)

<a name="entry-csharp-using-system-componentmodel-design-using-systemcomponentmodeldesign"></a>
## `using System.ComponentModel.Design;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-componentmodel-design-용도"></a>
### 용도

컴포넌트 디자이너의 서비스와 검색 확장점입니다.

대표 형식 `ServiceContainer`.

<a name="entry-csharp-using-system-componentmodel-design-사용-시점"></a>
### 사용 시점

편집기와 함께 해제할 수 있는 서비스 컨테이너에서 디자인 도우미를 제공합니다.

<a name="entry-csharp-using-system-componentmodel-design-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.ComponentModel.Design;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.ComponentModel.TypeConverter.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.ComponentModel.TypeConverter.dll`

<a name="entry-csharp-using-system-componentmodel-design-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using System.ComponentModel.Design;

System.Console.WriteLine(typeof(ServiceContainer).Name);
```

<a name="entry-csharp-using-system-componentmodel-design-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.ComponentModel.Design;

using var services = new ServiceContainer();
services.AddService(typeof(System.Globalization.CultureInfo),
    System.Globalization.CultureInfo.InvariantCulture);
Console.WriteLine(services.GetService(typeof(System.Globalization.CultureInfo)) is not null);
```

<a name="entry-csharp-using-system-componentmodel-design-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.ComponentModel.Design](https://learn.microsoft.com/dotnet/api/system.componentmodel.design?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.design?view=net-10.0`


<a name="entry-csharp-using-system-componentmodel"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-componentmodel)

<a name="entry-csharp-using-system-componentmodel-using-systemcomponentmodel"></a>
## `using System.ComponentModel;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-componentmodel-용도"></a>
### 용도

구성 요소의 속성 설명자와 변환기입니다.

대표 형식 `TypeDescriptor`.

<a name="entry-csharp-using-system-componentmodel-사용-시점"></a>
### 사용 시점

등록된 변환기에 명시적인 문화권을 적용하여 설정값을 변환합니다.

<a name="entry-csharp-using-system-componentmodel-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.ComponentModel;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.ComponentModel.EventBasedAsync.dll`, `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.ObjectModel.dll`, `System.Private.CoreLib.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `Microsoft.Win32.Primitives.dll`, `System.ComponentModel.EventBasedAsync.dll`, `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-componentmodel-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using System.ComponentModel;

System.Console.WriteLine(typeof(TypeDescriptor).Name);
```

<a name="entry-csharp-using-system-componentmodel-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.ComponentModel;

var converter = TypeDescriptor.GetConverter(typeof(int));
Console.WriteLine(converter.ConvertFromInvariantString("42"));
```

<a name="entry-csharp-using-system-componentmodel-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.ComponentModel](https://learn.microsoft.com/dotnet/api/system.componentmodel?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel?view=net-10.0`


<a name="entry-csharp-using-system-configuration-assemblies"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-assemblies)

<a name="entry-csharp-using-system-configuration-assemblies-using-systemconfigurationassemblies"></a>
## `using System.Configuration.Assemblies;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-configuration-assemblies-용도"></a>
### 용도

기존 어셈블리의 해시 및 호환성 식별자입니다.

대표 형식 `AssemblyHashAlgorithm`.

<a name="entry-csharp-using-system-configuration-assemblies-사용-시점"></a>
### 사용 시점

이전 패키지를 검토할 때 어셈블리 메타데이터의 이름을 확인합니다.

<a name="entry-csharp-using-system-configuration-assemblies-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Configuration.Assemblies;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Private.CoreLib.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-configuration-assemblies-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using System.Configuration.Assemblies;

System.Console.WriteLine(typeof(AssemblyHashAlgorithm).Name);
```

<a name="entry-csharp-using-system-configuration-assemblies-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Configuration.Assemblies;

Console.WriteLine(string.Join(", ", Enum.GetNames<AssemblyHashAlgorithm>()));
```

<a name="entry-csharp-using-system-configuration-assemblies-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.Configuration.Assemblies](https://learn.microsoft.com/dotnet/api/system.configuration.assemblies?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.assemblies?view=net-10.0`


<a name="entry-csharp-using-system-configuration-internal"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-internal)

<a name="entry-csharp-using-system-configuration-internal-using-systemconfigurationinternal"></a>
## `using System.Configuration.Internal;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-configuration-internal-용도"></a>
### 용도

System.Configuration의 호스트 통합 계약입니다.

대표 형식 `IConfigErrorInfo`.

<a name="entry-csharp-using-system-configuration-internal-사용-시점"></a>
### 사용 시점

기존 구성 호스트가 사용하는 오류 정보 인터페이스를 형식으로 확인합니다.

<a name="entry-csharp-using-system-configuration-internal-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 추가 어셈블리 참조 필요 `using System.Configuration.Internal;`
- 어셈블리 `System.Configuration.ConfigurationManager.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Configuration.ConfigurationManager.dll`

<a name="entry-csharp-using-system-configuration-internal-짧은-예제--cs"></a>
### 짧은 예제 · .cs

외부 어셈블리 예제를 실행하려면 배포본에 추가 종속성이 필요합니다.

```csharp
using System.Configuration.Internal;

System.Console.WriteLine(typeof(IConfigErrorInfo).Name);
```

<a name="entry-csharp-using-system-configuration-internal-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Configuration.Internal;

Console.WriteLine(typeof(IConfigErrorInfo).IsInterface);
```

<a name="entry-csharp-using-system-configuration-internal-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.Configuration.Internal](https://learn.microsoft.com/dotnet/api/system.configuration.internal?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.internal?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-configuration-provider"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration-provider)

<a name="entry-csharp-using-system-configuration-provider-using-systemconfigurationprovider"></a>
## `using System.Configuration.Provider;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-configuration-provider-용도"></a>
### 용도

기존 구성 공급자 등록을 확장하는 형식입니다.

대표 형식 `ProviderCollection`.

<a name="entry-csharp-using-system-configuration-provider-사용-시점"></a>
### 사용 시점

기존 .NET 설정 앱을 유지할 때 이름이 지정된 공급자 목록을 만듭니다.

<a name="entry-csharp-using-system-configuration-provider-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 추가 어셈블리 참조 필요 `using System.Configuration.Provider;`
- 어셈블리 `System.Configuration.ConfigurationManager.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Configuration.ConfigurationManager.dll`

<a name="entry-csharp-using-system-configuration-provider-짧은-예제--cs"></a>
### 짧은 예제 · .cs

외부 어셈블리 예제를 실행하려면 배포본에 추가 종속성이 필요합니다.

```csharp
using System.Configuration.Provider;

System.Console.WriteLine(typeof(ProviderCollection).Name);
```

<a name="entry-csharp-using-system-configuration-provider-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Configuration.Provider;

var entries = new ProviderCollection();
Console.WriteLine(entries.Count);
```

<a name="entry-csharp-using-system-configuration-provider-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.Configuration.Provider](https://learn.microsoft.com/dotnet/api/system.configuration.provider?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.provider?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-configuration"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-configuration)

<a name="entry-csharp-using-system-configuration-using-systemconfiguration"></a>
## `using System.Configuration;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-configuration-용도"></a>
### 용도

XML 앱 구성 섹션과 호환되는 형식입니다.

대표 형식 `AppSettingsSection`.

<a name="entry-csharp-using-system-configuration-사용-시점"></a>
### 사용 시점

app.config 섹션을 다루는 코드를 유지할 때 사용하며, 필요한 경우 System.Configuration.ConfigurationManager 패키지를 추가합니다.

<a name="entry-csharp-using-system-configuration-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 추가 어셈블리 참조 필요 `using System.Configuration;`
- 어셈블리 `System.Configuration.ConfigurationManager.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Configuration.ConfigurationManager.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-configuration-짧은-예제--cs"></a>
### 짧은 예제 · .cs

외부 어셈블리 예제를 실행하려면 배포본에 추가 종속성이 필요합니다.

```csharp
using System.Configuration;

System.Console.WriteLine(typeof(AppSettingsSection).Name);
```

<a name="entry-csharp-using-system-configuration-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Configuration;

var section = new AppSettingsSection();
section.Settings.Add("interval", "15");
Console.WriteLine(section.Settings["interval"].Value);
```

<a name="entry-csharp-using-system-configuration-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.Configuration](https://learn.microsoft.com/dotnet/api/system.configuration?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-data-common"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-common)

<a name="entry-csharp-using-system-data-common-using-systemdatacommon"></a>
## `using System.Data.Common;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-common-용도"></a>
### 용도

공급자에 독립적인 ADO.NET 기본 클래스와 도우미입니다.

대표 형식 `DbConnectionStringBuilder`.

<a name="entry-csharp-using-system-data-common-사용-시점"></a>
### 사용 시점

빌더를 사용해 이름이 지정된 연결 옵션을 구성합니다. 예제는 설정만 다룹니다.

<a name="entry-csharp-using-system-data-common-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Data.Common;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Data.Common.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Data.Common.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-data-common-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using System.Data.Common;

System.Console.WriteLine(typeof(DbConnectionStringBuilder).Name);
```

<a name="entry-csharp-using-system-data-common-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Data.Common;

var options = new DbConnectionStringBuilder { ["Application Name"] = "Loot report" };
Console.WriteLine(options.ConnectionString);
```

<a name="entry-csharp-using-system-data-common-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.Data.Common](https://learn.microsoft.com/dotnet/api/system.data.common?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.common?view=net-10.0`


<a name="entry-csharp-using-system-data-odbc"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [Русский](RU-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-odbc)

<a name="entry-csharp-using-system-data-odbc-using-systemdataodbc"></a>
## `using System.Data.Odbc;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-odbc-용도"></a>
### 용도

ODBC로 구성한 데이터 원본용 ADO.NET 공급자입니다.

대표 형식 `OdbcParameter`.

<a name="entry-csharp-using-system-data-odbc-사용-시점"></a>
### 사용 시점

ODBC 패키지와 적합한 운영체제 드라이버가 있는 앱에서 형식이 지정된 매개 변수를 사용합니다.

<a name="entry-csharp-using-system-data-odbc-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 추가 어셈블리 참조 필요 `using System.Data.Odbc;`
- 어셈블리 `System.Data.Odbc.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Data.Odbc.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-data-odbc-짧은-예제--cs"></a>
### 짧은 예제 · .cs

외부 어셈블리 예제를 실행하려면 배포본에 추가 종속성이 필요합니다.

```csharp
using System.Data.Odbc;

System.Console.WriteLine(typeof(OdbcParameter).Name);
```

<a name="entry-csharp-using-system-data-odbc-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Data.Odbc;

var quantity = new OdbcParameter("quantity", OdbcType.Int) { Value = 42 };
Console.WriteLine(quantity.OdbcType);
```

<a name="entry-csharp-using-system-data-odbc-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.Data.Odbc](https://learn.microsoft.com/dotnet/api/system.data.odbc?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.odbc?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-data-oledb"></a>

[Українська](CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-data-oledb) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-oledb)

<a name="entry-csharp-using-system-data-oledb-using-systemdataoledb"></a>
## `using System.Data.OleDb;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-oledb-용도"></a>
### 용도

기존 Windows OLE DB 공급자용 ADO.NET 형식입니다.

대표 형식 `OleDbType`.

<a name="entry-csharp-using-system-data-oledb-사용-시점"></a>
### 사용 시점

로컬 Access 데이터베이스를 읽는 도구에서 OLE DB 열 형식을 지정합니다. 공급자를 별도로 참조합니다.

<a name="entry-csharp-using-system-data-oledb-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 추가 어셈블리 참조 필요 `using System.Data.OleDb;`
- 어셈블리 `System.Data.OleDb.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Data.OleDb.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-data-oledb-짧은-예제--cs"></a>
### 짧은 예제 · .cs

외부 어셈블리 예제를 실행하려면 배포본에 추가 종속성이 필요합니다.

```csharp
using System.Data.OleDb;

System.Console.WriteLine(typeof(OleDbType).Name);
```

<a name="entry-csharp-using-system-data-oledb-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Data.OleDb;

OleDbType quantity = OleDbType.Integer;
Console.WriteLine(quantity);
```

<a name="entry-csharp-using-system-data-oledb-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.Data.OleDb](https://learn.microsoft.com/dotnet/api/system.data.oledb?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.oledb?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-data-sql"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sql) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sql) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sql)

<a name="entry-csharp-using-system-data-sql-using-systemdatasql"></a>
## `using System.Data.Sql;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-sql-용도"></a>
### 용도

기존 SQL 명령 알림 요청의 메타데이터입니다.

대표 형식 `SqlNotificationRequest`.

<a name="entry-csharp-using-system-data-sql-사용-시점"></a>
### 사용 시점

기존 SQL Server 연동에서 알림 요청을 명령에 연결하기 전에 요청 내용을 확인합니다.

<a name="entry-csharp-using-system-data-sql-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 추가 어셈블리 참조 필요 `using System.Data.Sql;`
- 어셈블리 `System.Data.SqlClient.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Data.SqlClient.dll`

<a name="entry-csharp-using-system-data-sql-짧은-예제--cs"></a>
### 짧은 예제 · .cs

외부 어셈블리 예제를 실행하려면 배포본에 추가 종속성이 필요합니다.

```csharp
using System.Data.Sql;

System.Console.WriteLine(typeof(SqlNotificationRequest).Name);
```

<a name="entry-csharp-using-system-data-sql-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Data.Sql;

var request = new SqlNotificationRequest { Timeout = 30 };
Console.WriteLine(request.Timeout);
```

<a name="entry-csharp-using-system-data-sql-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.Data.Sql](https://learn.microsoft.com/dotnet/api/system.data.sql?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sql?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-data-sqlclient"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sqlclient) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sqlclient) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqlclient)

<a name="entry-csharp-using-system-data-sqlclient-using-systemdatasqlclient"></a>
## `using System.Data.SqlClient;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-sqlclient-용도"></a>
### 용도

SQL Server용 기존 ADO.NET 공급자입니다.

대표 형식 `SqlConnectionStringBuilder`.

<a name="entry-csharp-using-system-data-sqlclient-사용-시점"></a>
### 사용 시점

기존 System.Data.SqlClient 프로젝트에서 빌더를 통해 공급자별 옵션 이름을 검증합니다.

<a name="entry-csharp-using-system-data-sqlclient-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 추가 어셈블리 참조 필요 `using System.Data.SqlClient;`
- 어셈블리 `System.Data.SqlClient.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Data.SqlClient.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-data-sqlclient-짧은-예제--cs"></a>
### 짧은 예제 · .cs

외부 어셈블리 예제를 실행하려면 배포본에 추가 종속성이 필요합니다.

```csharp
using System.Data.SqlClient;

System.Console.WriteLine(typeof(SqlConnectionStringBuilder).Name);
```

<a name="entry-csharp-using-system-data-sqlclient-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Data.SqlClient;

var profile = new SqlConnectionStringBuilder { InitialCatalog = "Inventory", ConnectTimeout = 5 };
Console.WriteLine(profile.ConnectTimeout);
```

<a name="entry-csharp-using-system-data-sqlclient-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.Data.SqlClient](https://learn.microsoft.com/dotnet/api/system.data.sqlclient?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sqlclient?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-data-sqltypes"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sqltypes) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-data-sqltypes) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data-sqltypes)

<a name="entry-csharp-using-system-data-sqltypes-using-systemdatasqltypes"></a>
## `using System.Data.SqlTypes;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-sqltypes-용도"></a>
### 용도

null을 허용하는 정수와 소수 등 SQL 호환 스칼라 형식입니다.

대표 형식 `SqlInt32`.

<a name="entry-csharp-using-system-data-sqltypes-사용-시점"></a>
### 사용 시점

데이터베이스 결과를 처리할 때 SQL NULL과 숫자 0을 구분합니다.

<a name="entry-csharp-using-system-data-sqltypes-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Data.SqlTypes;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Data.Common.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Data.Common.dll`, `System.Data.SqlClient.dll`

<a name="entry-csharp-using-system-data-sqltypes-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using System.Data.SqlTypes;

System.Console.WriteLine(typeof(SqlInt32).Name);
```

<a name="entry-csharp-using-system-data-sqltypes-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Data.SqlTypes;

SqlInt32 quantity = SqlInt32.Null;
Console.WriteLine(quantity.IsNull ? "Missing" : quantity.Value.ToString());
```

<a name="entry-csharp-using-system-data-sqltypes-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.Data.SqlTypes](https://learn.microsoft.com/dotnet/api/system.data.sqltypes?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sqltypes?view=net-10.0`


<a name="entry-csharp-using-system-data"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-data) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-data) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-data) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-data)

<a name="entry-csharp-using-system-data-using-systemdata"></a>
## `using System.Data;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-data-용도"></a>
### 용도

메모리 내 관계형 테이블, 데이터 집합 및 데이터 관련 열거형입니다.

대표 형식 `DataTable`.

<a name="entry-csharp-using-system-data-사용-시점"></a>
### 사용 시점

도구에서 보고서나 내보내기를 준비할 때 표 형식 결과를 수집합니다.

<a name="entry-csharp-using-system-data-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Data;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Data.Common.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Data.Common.dll`, `System.Data.SqlClient.dll`

<a name="entry-csharp-using-system-data-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using System.Data;

System.Console.WriteLine(typeof(DataTable).Name);
```

<a name="entry-csharp-using-system-data-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Data;

using var table = new DataTable("Loot");
table.Columns.Add("Quantity", typeof(int));
table.Rows.Add(42);
Console.WriteLine(table.Rows.Count);
```

<a name="entry-csharp-using-system-data-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.Data](https://learn.microsoft.com/dotnet/api/system.data?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-codeanalysis"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-codeanalysis) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-codeanalysis) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-codeanalysis)

<a name="entry-csharp-using-system-diagnostics-codeanalysis-using-systemdiagnosticscodeanalysis"></a>
## `using System.Diagnostics.CodeAnalysis;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-codeanalysis-용도"></a>
### 용도

널 가능성 등 컴파일러 분석을 위한 특성입니다.

대표 형식 `NotNullWhenAttribute`.

<a name="entry-csharp-using-system-diagnostics-codeanalysis-사용-시점"></a>
### 사용 시점

성공 시 값이 제공되는 Try 메서드의 출력에 NotNullWhen을 표시합니다。

<a name="entry-csharp-using-system-diagnostics-codeanalysis-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Diagnostics.CodeAnalysis;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Private.CoreLib.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-diagnostics-codeanalysis-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using System.Diagnostics.CodeAnalysis;

System.Console.WriteLine(typeof(NotNullWhenAttribute).Name);
```

<a name="entry-csharp-using-system-diagnostics-codeanalysis-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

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

<a name="entry-csharp-using-system-diagnostics-codeanalysis-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.Diagnostics.CodeAnalysis](https://learn.microsoft.com/dotnet/api/system.diagnostics.codeanalysis?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-contracts"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-contracts) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-contracts) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-contracts)

<a name="entry-csharp-using-system-diagnostics-contracts-using-systemdiagnosticscontracts"></a>
## `using System.Diagnostics.Contracts;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-contracts-용도"></a>
### 용도

기존 Code Contracts 주석과 실패 분류입니다.

대표 형식 `ContractFailureKind`.

<a name="entry-csharp-using-system-diagnostics-contracts-사용-시점"></a>
### 사용 시점

사전 조건, 사후 조건 또는 불변식을 사용하는 이전 코드의 실패를 해석합니다.

<a name="entry-csharp-using-system-diagnostics-contracts-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Diagnostics.Contracts;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Private.CoreLib.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Diagnostics.Contracts.dll`, `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-diagnostics-contracts-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using System.Diagnostics.Contracts;

System.Console.WriteLine(typeof(ContractFailureKind).Name);
```

<a name="entry-csharp-using-system-diagnostics-contracts-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Diagnostics.Contracts;

ContractFailureKind failure = ContractFailureKind.Precondition;
Console.WriteLine(failure);
```

<a name="entry-csharp-using-system-diagnostics-contracts-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.Diagnostics.Contracts](https://learn.microsoft.com/dotnet/api/system.diagnostics.contracts?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.contracts?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-eventing-reader"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-eventing-reader) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-eventing-reader) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-eventing-reader)

<a name="entry-csharp-using-system-diagnostics-eventing-reader-using-systemdiagnosticseventingreader"></a>
## `using System.Diagnostics.Eventing.Reader;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-eventing-reader-용도"></a>
### 용도

Windows 이벤트 로그의 읽기, 쿼리 및 메타데이터 유형입니다.

대표 형식 `PathType`.

<a name="entry-csharp-using-system-diagnostics-eventing-reader-사용-시점"></a>
### 사용 시점

진단 쿼리에서 파일 기반 로그나 이름이 지정된 로그를 선택합니다. 실제 접근에는 Windows와 EventLog 라이브러리가 필요합니다.

<a name="entry-csharp-using-system-diagnostics-eventing-reader-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 추가 어셈블리 참조 필요 `using System.Diagnostics.Eventing.Reader;`
- 어셈블리 `System.Diagnostics.EventLog.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Diagnostics.EventLog.dll`

<a name="entry-csharp-using-system-diagnostics-eventing-reader-짧은-예제--cs"></a>
### 짧은 예제 · .cs

외부 어셈블리 예제를 실행하려면 배포본에 추가 종속성이 필요합니다.

```csharp
using System.Diagnostics.Eventing.Reader;

System.Console.WriteLine(typeof(PathType).Name);
```

<a name="entry-csharp-using-system-diagnostics-eventing-reader-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Diagnostics.Eventing.Reader;

if (OperatingSystem.IsWindows())
{
    PathType location = PathType.FilePath;
    Console.WriteLine(location);
}
```

<a name="entry-csharp-using-system-diagnostics-eventing-reader-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.Diagnostics.Eventing.Reader](https://learn.microsoft.com/dotnet/api/system.diagnostics.eventing.reader?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.eventing.reader?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-diagnostics-metrics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-metrics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-metrics) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [日本語](JA-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-metrics)

<a name="entry-csharp-using-system-diagnostics-metrics-using-systemdiagnosticsmetrics"></a>
## `using System.Diagnostics.Metrics;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-metrics-용도"></a>
### 용도

카운터, 히스토그램 등 측정 도구를 제공합니다.

대표 형식 `Meter`.

<a name="entry-csharp-using-system-diagnostics-metrics-사용-시점"></a>
### 사용 시점

처리한 인벤토리 행 수를 기존 메트릭 리스너에 전달합니다。

<a name="entry-csharp-using-system-diagnostics-metrics-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Diagnostics.Metrics;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Diagnostics.DiagnosticSource.dll`

<a name="entry-csharp-using-system-diagnostics-metrics-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using System.Diagnostics.Metrics;

System.Console.WriteLine(typeof(Meter).Name);
```

<a name="entry-csharp-using-system-diagnostics-metrics-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Diagnostics.Metrics;

using var meter = new Meter("Example.Inventory", "1.0");
var counter = meter.CreateCounter<int>("inventory.checked");
counter.Add(1);
Console.WriteLine(counter.Name);
```

<a name="entry-csharp-using-system-diagnostics-metrics-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.Diagnostics.Metrics](https://learn.microsoft.com/dotnet/api/system.diagnostics.metrics?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.metrics?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-performancedata"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-performancedata) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-performancedata) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-performancedata) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-performancedata)

<a name="entry-csharp-using-system-diagnostics-performancedata-using-systemdiagnosticsperformancedata"></a>
## `using System.Diagnostics.PerformanceData;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-performancedata-용도"></a>
### 용도

Windows 성능 카운터 집합의 정의 및 데이터 형식입니다.

대표 형식 `CounterSetInstanceType`.

<a name="entry-csharp-using-system-diagnostics-performancedata-사용-시점"></a>
### 사용 시점

카운터를 게시하는 공급자의 인스턴스 모델을 고릅니다. 예제는 메타데이터를 사용합니다.

<a name="entry-csharp-using-system-diagnostics-performancedata-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 추가 어셈블리 참조 필요 `using System.Diagnostics.PerformanceData;`
- 어셈블리 `System.Diagnostics.PerformanceCounter.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Diagnostics.PerformanceCounter.dll`

<a name="entry-csharp-using-system-diagnostics-performancedata-짧은-예제--cs"></a>
### 짧은 예제 · .cs

외부 어셈블리 예제를 실행하려면 배포본에 추가 종속성이 필요합니다.

```csharp
using System.Diagnostics.PerformanceData;

System.Console.WriteLine(typeof(CounterSetInstanceType).Name);
```

<a name="entry-csharp-using-system-diagnostics-performancedata-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Diagnostics.PerformanceData;

Console.WriteLine(string.Join(", ", Enum.GetNames<CounterSetInstanceType>()));
```

<a name="entry-csharp-using-system-diagnostics-performancedata-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.Diagnostics.PerformanceData](https://learn.microsoft.com/dotnet/api/system.diagnostics.performancedata?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.performancedata?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-diagnostics-symbolstore"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-symbolstore) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-symbolstore) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-symbolstore) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-symbolstore)

<a name="entry-csharp-using-system-diagnostics-symbolstore-using-systemdiagnosticssymbolstore"></a>
## `using System.Diagnostics.SymbolStore;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-symbolstore-용도"></a>
### 용도

디버그 기호 저장소의 계약 및 토큰 형식입니다.

대표 형식 `SymbolToken`.

<a name="entry-csharp-using-system-diagnostics-symbolstore-사용-시점"></a>
### 사용 시점

이전 기호 처리 코드에서 메타데이터 기호 토큰을 전달하거나 확인합니다.

<a name="entry-csharp-using-system-diagnostics-symbolstore-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Diagnostics.SymbolStore;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Diagnostics.StackTrace.dll`, `System.Private.CoreLib.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Diagnostics.StackTrace.dll`, `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-diagnostics-symbolstore-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using System.Diagnostics.SymbolStore;

System.Console.WriteLine(typeof(SymbolToken).Name);
```

<a name="entry-csharp-using-system-diagnostics-symbolstore-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Diagnostics.SymbolStore;

var token = new SymbolToken(0x06000001);
Console.WriteLine($"0x{token.GetToken():X8}");
```

<a name="entry-csharp-using-system-diagnostics-symbolstore-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.Diagnostics.SymbolStore](https://learn.microsoft.com/dotnet/api/system.diagnostics.symbolstore?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.symbolstore?view=net-10.0`


<a name="entry-csharp-using-system-diagnostics-tracing"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-tracing) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-tracing) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [Français](FR-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [Español](ES-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-diagnostics-tracing) · [한국어](KO-CSharp-Namespace-Reference-01#entry-csharp-using-system-diagnostics-tracing)

<a name="entry-csharp-using-system-diagnostics-tracing-using-systemdiagnosticstracing"></a>
## `using System.Diagnostics.Tracing;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-system-diagnostics-tracing-용도"></a>
### 용도

구조화된 이벤트 게시, 이벤트 수신기 및 페이로드 형식입니다.

대표 형식 `EventSource`.

<a name="entry-csharp-using-system-diagnostics-tracing-사용-시점"></a>
### 사용 시점

수신기가 활성화된 경우 로컬 진단을 위해 이름이 지정된 이벤트를 기록합니다.

<a name="entry-csharp-using-system-diagnostics-tracing-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Diagnostics.Tracing;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Private.CoreLib.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Diagnostics.Tracing.dll`, `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-diagnostics-tracing-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using System.Diagnostics.Tracing;

System.Console.WriteLine(typeof(EventSource).Name);
```

<a name="entry-csharp-using-system-diagnostics-tracing-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Diagnostics.Tracing;

using var trace = new EventSource("Example-Inventory");
if (trace.IsEnabled()) trace.Write("Refresh", new { Count = 42 });
Console.WriteLine(trace.Name);
```

<a name="entry-csharp-using-system-diagnostics-tracing-관련-항목"></a>
### 관련 항목

- [Microsoft Learn · System.Diagnostics.Tracing](https://learn.microsoft.com/dotnet/api/system.diagnostics.tracing?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.tracing?view=net-10.0`


