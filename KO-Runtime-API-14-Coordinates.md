[Українська](Runtime-API-14-Coordinates) · [Русский](RU-Runtime-API-14-Coordinates) · [English](EN-Runtime-API-14-Coordinates) · [Deutsch](DE-Runtime-API-14-Coordinates) · [Français](FR-Runtime-API-14-Coordinates) · [Italiano](IT-Runtime-API-14-Coordinates) · [Español](ES-Runtime-API-14-Coordinates) · [繁體中文](ZH-TW-Runtime-API-14-Coordinates) · [日本語](JA-Runtime-API-14-Coordinates) · [한국어](KO-Runtime-API-14-Coordinates)

# 런타임 API — 좌표

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-getx"></a>
### [UO.GetX](KO-UO-Topic-world-geometry#uo-getx)

[세계 및 기하학](KO-UO-Topic-world-geometry)

지정된 ObjID를 가진 객체 또는 모바일의 X 좌표를 반환합니다.

<a id="api-uo-gety"></a>
### [UO.GetY](KO-UO-Topic-world-geometry#uo-gety)

[세계 및 기하학](KO-UO-Topic-world-geometry)

지정된 ObjID를 가진 객체 또는 모바일의 Y 좌표를 반환합니다.

<a id="api-uo-getyellowbar"></a>
### [UO.GetYellowBar](KO-UO-Topic-character-Part-3#uo-getyellowbar)

[캐릭터](KO-UO-Topic-character)

로드된 캐릭터에 노란색 체력 표시줄 플래그가 설정되어 있으면(IsYellowHits) 1를 반환하고, 그렇지 않으면 0를 반환합니다. 이는 클라이언트 플래그이며, 서버 무적성에 대한 독립적인 증거가 아닙니다.

<a id="api-uo-getz"></a>
### [UO.GetZ](KO-UO-Topic-world-geometry-Part-2#uo-getz)

[세계 및 기하학](KO-UO-Topic-world-geometry)

지정된 ObjID를 가진 객체 또는 모바일의 Z 좌표(높이)를 반환합니다.

<a id="api-uo-lasttargetx"></a>
### [UO.LastTargetX](KO-UO-Topic-targeting#uo-lasttargetx)

[Targeting](KO-UO-Topic-targeting)

로드된 객체 LastTarget의 게임 X 좌표를 반환합니다.

<a id="api-uo-lasttargety"></a>
### [UO.LastTargetY](KO-UO-Topic-targeting#uo-lasttargety)

[Targeting](KO-UO-Topic-targeting)

로드된 객체 LastTarget의 게임 Y 좌표를 반환합니다.

<a id="api-uo-waittargetxyz"></a>
### [UO.WaitTargetXYZ](KO-UO-Topic-targeting#uo-waittargetxyz)

[Targeting](KO-UO-Topic-targeting)

graphic/type=0를 사용하여 서버 시야에 대한 응답 대기열의 x,y,z 좌표를 배치합니다. 화면 픽셀이 아닌 게임 맵 좌표가 사용됩니다.
