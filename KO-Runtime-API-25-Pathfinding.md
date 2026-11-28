[Українська](Runtime-API-25-Pathfinding) · [Русский](RU-Runtime-API-25-Pathfinding) · [English](EN-Runtime-API-25-Pathfinding) · [Deutsch](DE-Runtime-API-25-Pathfinding) · [Français](FR-Runtime-API-25-Pathfinding) · [Italiano](IT-Runtime-API-25-Pathfinding) · [Español](ES-Runtime-API-25-Pathfinding) · [繁體中文](ZH-TW-Runtime-API-25-Pathfinding) · [日本語](JA-Runtime-API-25-Pathfinding) · [한국어](KO-Runtime-API-25-Pathfinding)

# 런타임 API — 경로 검색

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-movexy"></a>
### [UO.MoveXY](KO-UO-Topic-movement#uo-movexy)

[이동](KO-UO-Topic-movement)

5개의 필수 매개변수를 사용하여 캐릭터를 X/Y로 이동하고 결과를 기다립니다. 필수 인수 5개 다음에 표시된 순서대로 선택 인수를 최대 8개까지 전달할 수 있습니다.


<a id="api-uo-getscriptpath"></a>
### [UO.GetScriptPath](KO-UO-Topic-scripts-runtime#uo-getscriptpath)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

활성 시작 소스 파일의 경로를 읽습니다.


<a id="api-uo-setmulpath"></a>
### [UO.SetMulPath](KO-UO-Topic-profiles-configuration#uo-setmulpath)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

런타임에 경로 문자열 mulPath을 저장합니다.


<a id="api-uo-shardpath"></a>
### [UO.ShardPath](KO-UO-Topic-client-connection#uo-shardpath)

[클라이언트 및 연결](KO-UO-Topic-client-connection)

현재 프로필의 경로를 읽습니다.


<a id="api-uo-stealthpath"></a>
### [UO.ClientPath](KO-UO-Topic-profiles-configuration#uo-clientpath)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

클라이언트 설치/실행 가능 디렉터리를 반환합니다.


<a id="api-uo-stealthprofilepath"></a>
### [UO.ClientProfilePath](KO-UO-Topic-profiles-configuration#uo-clientprofilepath)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

현재 클라이언트 프로필 디렉터리를 반환합니다.


<a id="api-uo-track"></a>
### [UO.Track](KO-UO-Topic-skills#uo-track)

[스킬](KO-UO-Topic-skills)

좌표에 대한 로컬 화살표를 생성하거나 제거합니다. 반환 장소를 표시하는 데 도움이 됩니다. 추적 스킬을 발동하지 않으며, 생물을 검색하지 않으며, 캐릭터를 움직이지 않습니다.

[UO.LimitMove](KO-API-UO-LimitMove) — 이동 거리 제한. UO.LimitMove는 목적지 거리를 제한합니다. 기본값은 2000이고 0은 무제한입니다. 숨겨진 4096걸음/노드 및 10000노드 제한은 없습니다. 작업은 중단 가능한 단위로 나뉩니다. GetPathArray는 moveThroughNPC 체력 기준과 moveOpenDoor를 따릅니다.
