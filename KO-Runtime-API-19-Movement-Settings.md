[Українська](Runtime-API-19-Movement-Settings) · [Русский](RU-Runtime-API-19-Movement-Settings) · [English](EN-Runtime-API-19-Movement-Settings) · [Deutsch](DE-Runtime-API-19-Movement-Settings) · [Français](FR-Runtime-API-19-Movement-Settings) · [Italiano](IT-Runtime-API-19-Movement-Settings) · [Español](ES-Runtime-API-19-Movement-Settings) · [繁體中文](ZH-TW-Runtime-API-19-Movement-Settings) · [日本語](JA-Runtime-API-19-Movement-Settings) · [한국어](KO-Runtime-API-19-Movement-Settings)

# 런타임 API — 모션 설정

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.



<!-- PATHFINDING-INITIAL-SETTINGS -->
### 경로 탐색 초기 설정

새 스크립트 실행 컨텍스트에서 `UO.moveHeuristicMult()`는 `120`, `UO.moveTurnCost()`는 `14`입니다. 스크립트가 명시적으로 설정한 값은 이후 이동 명령에도 유지됩니다. 배수 `100`은 대각선을 고려하는 일반 거리 추정을 사용합니다. 더 큰 배수는 보통 탐색을 빠르게 하지만 최단 경로를 보장하지 않습니다. 더 작은 값은 계산 시간을 크게 늘릴 수 있습니다. 회전 비용 `0`은 방향 변경에 대한 추가 비용을 없앱니다. 이 설정은 경로 탐색에만 영향을 주며 캐릭터 속도나 `UO.LimitMove` 거리 제한과는 별개입니다.

```csharp
int previousHeuristic = (int)UO.moveHeuristicMult();
int previousTurnCost = (int)UO.moveTurnCost();
try
{
    UO.moveHeuristicMult(120);
    UO.moveTurnCost(14);
    UO.Print($"Heuristic: {UO.moveHeuristicMult()}, turn cost: {UO.moveTurnCost()}");
}
finally
{
    UO.moveHeuristicMult(previousHeuristic);
    UO.moveTurnCost(previousTurnCost);
}
```
<!-- /PATHFINDING-INITIAL-SETTINGS -->

<a id="api-uo-movecheckstamina"></a>
### [UO.moveCheckStamina](KO-UO-Topic-movement-Part-2#uo-movecheckstamina)

[이동](KO-UO-Topic-movement)

이동 명령을 위한 최소 체력.


<a id="api-uo-moveopendoor"></a>
### [UO.moveOpenDoor](KO-UO-Topic-movement-Part-2#uo-moveopendoor)

[이동](KO-UO-Topic-movement)

이동 방향으로 문을 열려고 시도합니다.


<a id="api-uo-movethroughcorner"></a>
### [UO.moveThroughCorner](KO-UO-Topic-movement-Part-2#uo-movethroughcorner)

[이동](KO-UO-Topic-movement)

한쪽 셀이 차단된 셀 사이의 대각선 해상도입니다.


<a id="api-uo-movethroughnpc"></a>
### [UO.moveThroughNPC](KO-UO-Topic-movement-Part-2#uo-movethroughnpc)

[이동](KO-UO-Topic-movement)

문자 통과 시도를 허용합니다.


<a id="api-uo-setwalkmounttimer"></a>
### [UO.SetWalkMountTimer](KO-UO-Topic-movement-Part-2#uo-setwalkmounttimer)

[이동](KO-UO-Topic-movement)

말을 타고 걷기 위한 걸음 간격을 설정합니다. 의도적으로 속도를 줄이거나 표준 속도로 돌아갈 때 사용합니다. 이 명령을 사용하면 표준 템포 이상으로 이동 속도를 높일 수 없습니다.


<a id="api-uo-setwalkunmounttimer"></a>
### [UO.SetWalkUnmountTimer](KO-UO-Topic-movement-Part-2#uo-setwalkunmounttimer)

[이동](KO-UO-Topic-movement)

걷는 단계 간격을 설정합니다. 의도적으로 속도를 줄이거나 표준 속도로 돌아갈 때 사용합니다. 이 명령을 사용하면 표준 템포 이상으로 이동 속도를 높일 수 없습니다.
<!-- EXECUTION-OWNERSHIP -->

## 실행 상태와 게임 설정

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

GUI의 C# IDE 체크 상자는 편집기만 제어하며 엔진 실행은 제어하지 않습니다. Manager의 명시적인 세션 모듈 권한은 별도 제어입니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)
