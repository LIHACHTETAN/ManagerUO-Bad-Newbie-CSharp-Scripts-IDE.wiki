# UO.GetNextStepZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

지정된 방향에서 다음 단계의 예상 높이를 계산합니다.

## 정확한 구문

```text
UO.GetNextStepZ(CurrX:Any, CurrY:Any, DestX:Any, DestY:Any, WorldNum:Any, CurrZ:Any) -> Integer
```

## 매개변수

- `CurrX` — 초기 세계 X, 일반적으로 UO.GetX().
- `CurrY` — 초기 세계 Y, 일반적으로 UO.GetY().
- `DestX` — X 목적지. 특정 단계 하나를 확인하려면 인접한 셀을 전달하세요.
- `DestY` — Y 목적지; DestX와 함께 전체 경로가 아닌 한 단계의 방향을 지정합니다.
- `WorldNum` — 카드/패싯 번호 UO.WorldNum()를 사용하세요. 현재 로드된 카드만 읽습니다.
- `CurrZ` — 초기 높이 Z, 일반적으로 UO.GetZ(); 기하학적 계산에서는 -128..127 범위를 사용합니다.

## 반환값

Integer — 다음 단계의 Z를 계산합니다. 0 및 음수는 유효한 높이입니다. 캐릭터 또는 다른 0 카드가 비활성화된 경우. 이 메서드는 통과할 수 없는 경우에도 Z 검사 구성 요소를 반환합니다. 번호 자체는 통과 확인이 아닙니다. 플래그와 높이를 함께 사용하려면 IsWorldCellPassable를 사용하고 [0]/[1]를 읽으세요.

## 동작

- 이 명령은 로컬 지도를 읽고 이동이나 target를 트리거하지 않습니다. 맵 크기를 벗어난 셀은 인접한 열의 셀로 대체되지 않습니다.
- Z, graphic/type의 높이, hue의 색상, 깃발 및 장비 레이어는 서로 다른 의미를 갖습니다. Null graphic 또는 Z=0는 유효한 데이터일 수 있습니다. 결과 양식을 확인하세요.
- 계산은 한 걸음도 떼지 않고 문을 열지 않습니다. 로컬 지오메트리를 확인합니다. 서버는 실제 이동을 거부할 수 있습니다. bridge가 Z를 반환하지 않으면 CurrZ가 사용됩니다.

### 내부 기능: 호출부터 결과까지

이것은 실제 C# 클라이언트 메소드의 체인입니다. 내부 메소드의 이름은 추가 UO 명령이 아닙니다. 실행할 코드와 모든 지원 절차는 다음과 같습니다.

#### 1. ExecuteClientApiCompatibility

GetNextStepZ 분기는 6개의 인수를 구문 분석합니다. 연결이 없거나 다른 카드가 0를 반환하는 경우.

CurrX/CurrY/CurrZ/DestX/DestY/WorldNum를 CheckWorldStep로 전송합니다. [0]가 아닌 [1]를 선택합니다. 결과가 짧으면 CurrZ를 반환합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. CheckWorldStep

게임 스트림에서는 지도/Pathfinder를 확인하고 좌표 차이의 부호를 기반으로 방향을 결정하고 원래 Z를 sbyte 범위로 제한합니다.

CanWalkForQuery는 이웃 셀과 Z를 계산합니다. [passable, z]를 반환합니다. 누락된 카드/Pathfinder는 X/Y - [1,CurrZ]와 일치하는 [0,CurrZ]를 제공합니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `CheckWorldStep`.

#### 3. CanWalkForQuery

자동 경로를 실행하지 않고 로컬 기하학 규칙에 대해 단일 전환을 테스트합니다.

통과성을 반환하고 참조로 X/Y/Z를 변경합니다. 검사는 다른 사람의 활성 스크립트 경로 필터를 상속하지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CanWalkForQuery`.

#### 4. GetChunk2

맵 블록의 X/Y 및 load 플래그를 가져옵니다. 선형 인덱스를 계산하기 전에 두 축을 모두 확인합니다. 음수이고 너무 큰 좌표는 null를 제공합니다.

로드/재사용된 Chunk 또는 null를 반환합니다. load=true가 리소스에서 블록을 읽을 수 있는 경우; 콜드 리딩에는 엄격한 시간 보장이 없습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

읽기는 캐릭터를 이동시키거나 서버에 명령을 보내지 않습니다. 요청 간에 기하학이 변경됩니다. 결과 배열은 이 읽기의 결과이며 변경 사항에 대한 구독이 아닙니다.


## 예제

### 동쪽 계단의 예상 높이를 알아보세요.

```vb
# 동쪽 계단의 예상 높이를 알아보세요.
#
# 지정된 방향에서 다음 단계의 예상 높이를 계산합니다.
#
# Integer — 다음 단계의 Z를 계산합니다. 0 및 음수는 유효한 높이입니다. 캐릭터 또는 다른 0 카드가 비활성화된 경우. 이 메서드는 통과할 수 없는 경우에도 Z
# 검사 구성 요소를 반환합니다. 번호 자체는 통과 확인이 아닙니다. 플래그와 높이를 함께 사용하려면 IsWorldCellPassable를 사용하고 [0]/[1]를
# 읽으세요.

SUB Main()
    # 6개의 매개변수: 원본 X/Y, 인접 X/Y, 지도 및 원본 Z. nextZ - 높이, TRUE/FALSE 아님.

    # 6개의 매개변수: 원본 X/Y, 인접 X/Y, 지도 및 원본 Z. nextZ - 높이, TRUE/FALSE 아님.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z)
    UO.Print('Candidate Z: ' + CStr(nextZ))
END SUB
```

**매개변수 및 실행 설명:**

- 6개의 매개변수: 원본 X/Y, 인접 X/Y, 지도 및 원본 Z. nextZ - 높이, TRUE/FALSE 아님.

### 지형 플래그와 고도를 함께 가져옵니다.

```vb
# 지형 플래그와 고도를 함께 가져옵니다.
#
# 지정된 방향에서 다음 단계의 예상 높이를 계산합니다.
#
# Integer — 다음 단계의 Z를 계산합니다. 0 및 음수는 유효한 높이입니다. 캐릭터 또는 다른 0 카드가 비활성화된 경우. 이 메서드는 통과할 수 없는 경우에도 Z
# 검사 구성 요소를 반환합니다. 번호 자체는 통과 확인이 아닙니다. 플래그와 높이를 함께 사용하려면 IsWorldCellPassable를 사용하고 [0]/[1]를
# 읽으세요.

SUB Main()
    # IsWorldCellPassable에는 CurrX,CurrY,CurrZ,DestX,DestY,DestZ,WorldNum 등 7개의 인수 순서가 다릅니다.
    # 논리 1/0 - stepResult[0]만 해당. stepResult[1] 및 결과 GetNextStepZ는 높이를 유지합니다.

    # IsWorldCellPassable에는 CurrX,CurrY,CurrZ,DestX,DestY,DestZ,WorldNum 등 7개의 인수 순서가 다릅니다.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR stepResult = UO.IsWorldCellPassable(x, y, z, x + 1, y, z, UO.WorldNum())
    IF GetArrayLength(stepResult) = 2 THEN
        IF stepResult[0] = TRUE THEN
            UO.Print('Passable, Z: ' + CStr(stepResult[1]))
        ELSE
            UO.Print('Blocked')
        END IF
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- IsWorldCellPassable에는 CurrX,CurrY,CurrZ,DestX,DestY,DestZ,WorldNum 등 7개의 인수 순서가 다릅니다.
- 논리 1/0 - stepResult[0]만 해당. stepResult[1] 및 결과 GetNextStepZ는 높이를 유지합니다.

### 실제 고도 0에서 별도의 종료

```vb
# 실제 고도 0에서 별도의 종료
#
# 지정된 방향에서 다음 단계의 예상 높이를 계산합니다.
#
# Integer — 다음 단계의 Z를 계산합니다. 0 및 음수는 유효한 높이입니다. 캐릭터 또는 다른 0 카드가 비활성화된 경우. 이 메서드는 통과할 수 없는 경우에도 Z
# 검사 구성 요소를 반환합니다. 번호 자체는 통과 확인이 아닙니다. 플래그와 높이를 함께 사용하려면 IsWorldCellPassable를 사용하고 [0]/[1]를
# 읽으세요.

SUB Main()
    # 연결이 알려진 경우에만 호출이 이루어집니다. 확인과 읽기 사이에 연결이 끊어질 수 있습니다. Z=0는 아직 성공 코드가 아닙니다.

    # 연결이 알려진 경우에만 호출이 이루어집니다. 확인과 읽기 사이에 연결이 끊어질 수 있습니다. Z=0는 아직 성공 코드가 아닙니다.
    IF UO.Connected() = TRUE THEN
        VAR x = UO.GetX()
        VAR y = UO.GetY()
        VAR z = UO.GetNextStepZ(x, y, x, y + 1, UO.WorldNum(), UO.GetZ())
        UO.Print('South candidate Z: ' + CStr(z))
    ELSE
        UO.Print('Character disconnected')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 연결이 알려진 경우에만 호출이 이루어집니다. 확인과 읽기 사이에 연결이 끊어질 수 있습니다. Z=0는 아직 성공 코드가 아닙니다.

---

[ru](API-UO-GetNextStepZ) · [en](API-UO-GetNextStepZ-en) · [uk](API-UO-GetNextStepZ-uk) · [de](API-UO-GetNextStepZ-de) · [fr](API-UO-GetNextStepZ-fr) · [it](API-UO-GetNextStepZ-it) · [es](API-UO-GetNextStepZ-es) · [zh-tw](API-UO-GetNextStepZ-zh-tw) · [ja](API-UO-GetNextStepZ-ja) · [ko](API-UO-GetNextStepZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
