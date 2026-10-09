# UO.GetPathArray3D

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

높이 제어 및 추가 필터를 사용하여 세계의 두 지점 사이의 전체 경로 배열을 계산합니다.

## 정확한 구문

```text
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any, allowDoors:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any, allowDoors:Any, allowDiagonal:Any) -> Array
```

## 매개변수

- `startX` — 초기 세계 X, 0..65535.
- `startY` — 초기 세계 Y, 0..65535.
- `startZ` — 초기 높이 -128..127.
- `finishX` — 대상 세계 X, 0..65535.
- `finishY` — 대상 세계 Y, 0..65535.
- `finishZ` — 타겟 높이 -128..127.
- `map` — 현재 로드된 맵의 번호(예: UO.WorldNum()) 다른 맵은 일치하는 X/Y/Z를 포함하는 빈 배열을 제공합니다.
- `accuracyXY` — 셀의 X 및 Y에 대한 공차: 두 편차가 모두 그 안에 맞아야 합니다. 값은 0..20 범위로 제한됩니다. 0에는 정확한 X/Y가 필요합니다.
- `accuracyZ` — 높이 공차: abs(실제 Z - 필수 Z), 0..255로 제한됩니다. 0에는 정확한 고도가 필요합니다. 255는 실제로 Z의 제한을 비활성화합니다.
- `run` — 필수 호환 실행 플래그입니다. 요청은 아무것도 이동하지 않습니다. 이 형식에서 Optimized는 항상 TRUE이므로 run는 셀 순서나 단계 수를 변경하지 않습니다.
- `maxSteps` — 시작점 없이 경로 가장자리 수에 대한 선택적 제한입니다. 0/음수/부재는 일반 한계 4096를 사용합니다. NewMoveXY에서 관찰된 변화와 달리 여기에서는 세포가 계산됩니다.
- `maxDistance` — 대상까지의 초기 거리 max(abs(dx),abs(dy))에 대한 선택적 제한입니다. 0/absence는 이를 비활성화합니다. 이는 탐색 중에 허용되는 편차가 아니며 발견된 경로의 길이도 아닙니다.
- `avoidMobiles` — TRUE는 호출 시작 시 스냅샷을 통해 self를 제외한 X/Y 로드 문자를 제외합니다. 이 필터의 높이는 고려되지 않습니다. 기본 FALSE. 일반 클라이언트 통관 확인은 계속 적용됩니다.
- `avoidStatics` — TRUE는 통과 가능하거나 다른 고도에 있는 셀을 포함하여 static 항목이 있는 셀을 제외합니다. 기본 FALSE. 이것은 통과할 수 없는 벽을 금지하는 것이 아니라 엄격한 필터입니다.
- `allowDoors` — TRUE는 닫힌 문이 정상적인 검사에 실패하더라도 발견된 문 타일을 통해 임시 경로를 허용합니다. 기본값은 FALSE입니다. 문이 열리지 않습니다. 액세스, Z 및 실행 중 개통성을 다시 확인해야 합니다.
- `allowDiagonal` — TRUE/absence는 각도 확인을 통해 8방향을 허용합니다. FALSE - 앞으로 4방향만 가능합니다.

## 반환값

`[x,y,z]` 레코드의 Array, 각 필드는 Integer입니다. 외부 배열의 `[0]`가 시작점입니다. 마지막 항목은 지정된 목표 허용오차 내에 있습니다. 단계 수는 비어 있지 않은 배열의 경우에만 GetArrayLength(path)-1와 같습니다. 빈 `[]` 배열은 유효한 전체 경로를 얻지 못했음을 의미합니다(도달할 수 없는 대상/맵, 제한 사항 또는 검색 제한). 시작점이 이미 적합한 경우 하나의 레코드가 반환되고 단계 수는 0입니다. 부분 경로는 반환되지 않습니다.

## 동작

- 팀은 경로만 계산합니다. 움직이거나 문을 열지 않습니다. 실행하려면 NewMoveXY/MoveXYZ를 사용하고 자체 결과를 확인하세요.
- 검색은 인접한 이동을 동일한 비용으로 고려하여 장애물을 피합니다. 상수 맵에서는 단계 수가 가장 적은 경로를 찾습니다. 고객의 대각선 높이와 한계를 포함하여 각 갈비뼈의 실제 개방성을 확인합니다.
- 열린 노드는 4096개 이하, 단계는 4096개 이하입니다. 길고 복잡한 경로가 있더라도 작업 제한으로 인해 빈 배열이 생성될 수 있습니다. 긴 경로를 여러 섹션으로 나눕니다.
- 클라이언트에서 계산은 노드 간 약 1 ms의 예산 확인을 통해 최대 32 노드 부분으로 나뉩니다. 취소는 서빙 사이에 확인됩니다. 카드 읽기는 게임 스레드에 남아 있습니다. 고정된 개별 디스크 읽기 시간을 약속하는 것은 아닙니다.
- 확인 후 지도가 변경될 수 있습니다. 캐릭터가 움직이고, 문이 닫히고, 서버가 상황을 수정합니다. 결과 배열은 서버 확인이 아닌 사용 가능한 로컬 데이터에 대한 계획입니다.
- SetBadLocation는 셀을 제외하고, SetBadObject는 로드된 적합한 월드 객체 주변 영역을 제외합니다. 요청 당시 runtime 목록의 스냅샷이 사용됩니다. 다른 출시의 금지 사항은 상속되지 않습니다. 시작 셀은 대기 상태인지 확인되지 않습니다. 호출 코드에 의해 지정됩니다. 벽 내부의 임의의 Z를 유효한 시작 위치로 사용할 수 없습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. Register

높이 제어 및 추가 필터를 사용하여 세계의 두 지점 사이의 전체 경로 배열을 계산합니다. 팀은 경로만 계산합니다. 움직이거나 문을 열지 않습니다. 실행하려면 NewMoveXY/MoveXYZ를 사용하고 자체 결과를 확인하세요. 검색은 인접한 이동을 동일한 비용으로 고려하여 장애물을 피합니다. 상수 맵에서는 단계 수가 가장 적은 경로를 찾습니다. 고객의 대각선 높이와 한계를 포함하여 각 갈비뼈의 실제 개방성을 확인합니다. 열린 노드는 4096 이하, 4096 단계 이하입니다. 길고 복잡한 경로가 있더라도 작업 제한으로 인해 빈 배열이 생성될 수 있습니다. 긴 경로를 여러 섹션으로 나눕니다. 클라이언트에서 계산은 노드 간 약 1 ms의 예산 확인을 통해 최대 32 노드 부분으로 나뉩니다. 취소는 서빙 사이에 확인됩니다. 카드 읽기는 게임 스레드에 남아 있습니다. 고정된 개별 디스크 읽기 시간을 약속하는 것은 아닙니다. 확인 후 지도가 변경될 수 있습니다. 캐릭터가 움직이고, 문이 닫히고, 서버가 상황을 수정합니다. 결과 배열은 서버 확인이 아닌 사용 가능한 로컬 데이터에 대한 계획입니다. SetBadLocation는 셀을 제외하고, SetBadObject는 로드된 적합한 월드 객체 주변 영역을 제외합니다. 요청 당시 runtime 목록의 스냅샷이 사용됩니다. 다른 출시의 금지 사항은 상속되지 않습니다. 시작 셀은 대기 상태인지 확인되지 않습니다. 호출 코드에 의해 지정됩니다. 벽 내부의 임의의 Z를 유효한 시작 위치로 사용할 수 없습니다.

```csharp
                string[] names = { "startX", "startY", "startZ", "finishX", "finishY", "finishZ", "map", "accuracyXY", "accuracyZ", "run", "maxSteps", "maxDistance", "avoidMobiles", "avoidStatics", "allowDoors", "allowDiagonal" };
                metadata.Add(new NativeSubrutineDefinition("UO.GetPathArray3D", capturedArity,
                    values => CompactGetPathArray3D(values),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactGetPathArray3D", names, capturedArity,
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Register`.

외부 명령의 결과는 `[x,y,z]` 레코드의 Array이고 각 필드는 Integer입니다. 외부 배열의 `[0]`가 시작점입니다. 마지막 항목은 지정된 목표 허용오차 내에 있습니다. 단계 수는 비어 있지 않은 배열의 경우에만 GetArrayLength(path)-1와 같습니다. 빈 `[]` 배열은 유효한 전체 경로를 얻지 못했음을 의미합니다(도달할 수 없는 대상/맵, 제한 사항 또는 검색 제한). 시작점이 이미 적합한 경우 하나의 레코드가 반환되고 단계 수는 0입니다. 부분 경로는 반환되지 않습니다.


## 예제

### 정확한 공차를 지닌 동일한 높이의 경로

```vb
# 정확한 공차를 지닌 동일한 높이의 경로
#
# 높이 제어 및 추가 필터를 사용하여 세계의 두 지점 사이의 전체 경로 배열을 계산합니다.
#
# `[x,y,z]` 레코드의 Array, 각 필드는 Integer입니다. 외부 배열의 `[0]`가 시작점입니다. 마지막 항목은 지정된 목표 허용오차 내에 있습니다. 단계
# 수는 비어 있지 않은 배열의 경우에만 GetArrayLength(path)-1와 같습니다. 빈 `[]` 배열은 유효한 전체 경로를 얻지 못했음을 의미합니다(도달할 수
# 없는 대상/맵, 제한 사항 또는 검색 제한). 시작점이 이미 적합한 경우 하나의 레코드가 반환되고 단계 수는 0입니다. 부분 경로는 반환되지 않습니다.

SUB Main()
    # 처음 세 값은 원래 X/Y/Z입니다. 다음 세 가지가 목적입니다.
    # map=WorldNum(), accuracyXY=0, accuracyZ=0는 정확한 위치가 필요합니다. run=FALSE는 걷기를 트리거하지 않습니다.

    # 처음 세 값은 원래 X/Y/Z입니다. 다음 세 가지가 목적입니다.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, FALSE)
    IF GetArrayLength(path) > 0 THEN
        UO.Print('Steps: ' + STR(GetArrayLength(path) - 1))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 처음 세 값은 원래 X/Y/Z입니다. 다음 세 가지가 목적입니다.
- map=WorldNum(), accuracyXY=0, accuracyZ=0는 정확한 위치가 필요합니다. run=FALSE는 걷기를 트리거하지 않습니다.

### 필터가 있는 모든 매개변수

```vb
# 필터가 있는 모든 매개변수
#
# 높이 제어 및 추가 필터를 사용하여 세계의 두 지점 사이의 전체 경로 배열을 계산합니다.
#
# `[x,y,z]` 레코드의 Array, 각 필드는 Integer입니다. 외부 배열의 `[0]`가 시작점입니다. 마지막 항목은 지정된 목표 허용오차 내에 있습니다. 단계
# 수는 비어 있지 않은 배열의 경우에만 GetArrayLength(path)-1와 같습니다. 빈 `[]` 배열은 유효한 전체 경로를 얻지 못했음을 의미합니다(도달할 수
# 없는 대상/맵, 제한 사항 또는 검색 제한). 시작점이 이미 적합한 경우 하나의 레코드가 반환되고 단계 수는 0입니다. 부분 경로는 반환되지 않습니다.

SUB Main()
    # 대상 1445/1690/20; accuracyXY=1, accuracyZ=2; run=TRUE는 호환성 플래그로 유지됩니다.
    # maxSteps=80, maxDistance=30; avoidMobiles=TRUE, avoidStatics=FALSE, allowDoors=TRUE,
    # allowDiagonal=FALSE. 배열이 비어 있을 수 있습니다.
    # 문 정리는 계획상의 가정입니다. 개방 및 통과에 대한 보장은 없습니다.

    # 대상 1445/1690/20; accuracyXY=1, accuracyZ=2; run=TRUE는 호환성 플래그로 유지됩니다.
    VAR path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 20, UO.WorldNum(), 1, 2, TRUE, 80, 30, TRUE, FALSE, TRUE, FALSE)
    UO.Print('Points: ' + STR(GetArrayLength(path)))
END SUB
```

**매개변수 및 실행 설명:**

- 대상 1445/1690/20; accuracyXY=1, accuracyZ=2; run=TRUE는 호환성 플래그로 유지됩니다.
- maxSteps=80, maxDistance=30; avoidMobiles=TRUE, avoidStatics=FALSE, allowDoors=TRUE, allowDiagonal=FALSE. 배열이 비어 있을 수 있습니다.
- 문 정리는 계획상의 가정입니다. 개방 및 통과에 대한 보장은 없습니다.

### 마지막 도달 지점 읽기

```vb
# 마지막 도달 지점 읽기
#
# 높이 제어 및 추가 필터를 사용하여 세계의 두 지점 사이의 전체 경로 배열을 계산합니다.
#
# `[x,y,z]` 레코드의 Array, 각 필드는 Integer입니다. 외부 배열의 `[0]`가 시작점입니다. 마지막 항목은 지정된 목표 허용오차 내에 있습니다. 단계
# 수는 비어 있지 않은 배열의 경우에만 GetArrayLength(path)-1와 같습니다. 빈 `[]` 배열은 유효한 전체 경로를 얻지 못했음을 의미합니다(도달할 수
# 없는 대상/맵, 제한 사항 또는 검색 제한). 시작점이 이미 적합한 경우 하나의 레코드가 반환되고 단계 수는 0입니다. 부분 경로는 반환되지 않습니다.

SUB Main()
    # accuracyXY=2/accuracyZ=5 가장 가까운 적합한 지점을 해결합니다. maxSteps=100.
    # last는 캐릭터의 현재 위치가 아닌 계획의 마지막 항목입니다. 팀은 그를 움직이지 않는다.

    # accuracyXY=2/accuracyZ=5 가장 가까운 적합한 지점을 해결합니다. maxSteps=100.
    VAR path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 0, UO.WorldNum(), 2, 5, FALSE, 100)
    VAR count = GetArrayLength(path)
    IF count > 0 THEN
        VAR last = path[count - 1]
        UO.Print('X=' + STR(last[0]) + ' Y=' + STR(last[1]) + ' Z=' + STR(last[2]))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- accuracyXY=2/accuracyZ=5 가장 가까운 적합한 지점을 해결합니다. maxSteps=100.
- last는 캐릭터의 현재 위치가 아닌 계획의 마지막 항목입니다. 팀은 그를 움직이지 않는다.

---

[ru](API-UO-GetPathArray3D) · [en](API-UO-GetPathArray3D-en) · [uk](API-UO-GetPathArray3D-uk) · [de](API-UO-GetPathArray3D-de) · [fr](API-UO-GetPathArray3D-fr) · [it](API-UO-GetPathArray3D-it) · [es](API-UO-GetPathArray3D-es) · [zh-tw](API-UO-GetPathArray3D-zh-tw) · [ja](API-UO-GetPathArray3D-ja) · [ko](API-UO-GetPathArray3D-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
