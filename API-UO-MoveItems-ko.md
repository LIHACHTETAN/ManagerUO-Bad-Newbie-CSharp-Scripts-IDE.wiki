# UO.MoveItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

모든 적합한 품목을 한 컨테이너에서 다른 컨테이너로 또는 지상으로 직접 옮깁니다. 항목은 graphic 및 hue에 의해 선택됩니다. 각 스택은 완전히 전송됩니다. 이는 캐릭터가 걷는 것이 아니라 MassMove의 대화형 포함이 아닌 물건을 운반하는 것입니다.

## 정확한 구문

```text
UO.MoveItems(Container:Any, ItemsType:Any, ItemsColor:Any, MoveIntoID:Any, X:Any, Y:Any, Z:Any, DelayMS:Any) -> Any
```

## 매개변수

- `Container` — 원래 컨테이너의 Serial(예: backpack, "backpack", 이름 AddObject 또는 hex-ID) 콘텐츠가 이미 다운로드되어 있어야 합니다. 0는 유효한 소스가 아닙니다. ground는 캐릭터 주변의 사물을 선택하지 않습니다. 배낭의 경우 self가 아닌 backpack를 지정하세요.
- `ItemsType` — 아이템의 Graphic(예: 0x0EED - 금) ID 물건도 아니고 mobile의 본체도 아닙니다. 음수 또는 0xFFFF - 모든 유형. 배열/유형 마스크는 허용되지 않습니다.
- `ItemsColor` — Hue 것들. -1(또는 다른 음수) 및 0xFFFF - 모두; 0 - hue 0만 해당됩니다. serial도 아니고 notoriety도 아닙니다.
- `MoveIntoID` — 대상 컨테이너 또는 개체 별칭의 Serial입니다. 배낭용 - backpack. 토지의 경우 - 숫자 0 (또한 ground/"ground"/UO.Ground()). 소스와 대상이 달라야 합니다. 이 명령에서 -1는 backpack의 약자가 아닙니다. Self - serial mobile, 배낭을 자동으로 교체하지 않습니다.
- `X` — 컨테이너가 0이 아닌 경우 위치는 검프 내부입니다. -1,-1 배치는 서버에 맡기세요. 지상에서 세계 좌표는 0..65535이며 둘 다 필수이며 음수가 아닙니다. 게임 세계의 화면 픽셀도 아니고 경로의 끝점도 아닙니다.
- `Y` — 컨테이너가 0이 아닌 경우 위치는 검프 내부입니다. -1,-1 배치는 서버에 맡기세요. 지상에서 세계 좌표는 0..65535이며 둘 다 필수이며 음수가 아닙니다. 게임 세계의 화면 픽셀도 아니고 경로의 끝점도 아닙니다.
- `Z` — 지상에 펼쳐졌을 때 세계의 높이. 사이트의 실제 고도를 사용합니다(프로토콜 범위 -128..127). 컨테이너 예에서는 0가 표시됩니다. 이것은 장비 레이어 인덱스가 아닙니다.
- `DelayMS` — 승인된 요청 간 지연 시간(밀리초)입니다. 실제로는 max(GrabDelay, max(0, DelayMS)); 마지막 전송이 전송된 후에도 대기 시간이 있습니다. 350는 350 항목을 의미하지 않으며 350 ms 이내에 확인을 보장하지 않습니다.

## 반환값

Any 등록은 하나 이상의 전송 요청이 승인되면 실제로 Integer 1/TRUE를 반환하고, 그렇지 않으면 0/FALSE를 반환합니다. 이는 항목 수나 모든 경기가 이월된다는 보장이 아닙니다. 서버가 응답한 후 내용을 확인하세요. 긴급 취소는 절차를 중단하며 FALSE를 반환할 필요가 없습니다.

## 동작

- 8개의 인수가 모두 필요합니다. 원래 컨테이너의 직계 하위 목록은 한 번 생성됩니다. 재귀 순회가 없습니다. 가방이 목록에 포함되면 포장을 풀지 않고 내용물과 함께 하나의 항목으로 이동됩니다.
- 각 경기의 현재 스택 전체를 가져옵니다. 항목 또는 단위 수에 대한 제한은 이 명령으로 설정되지 않습니다. 이러한 시나리오는 [UO.MassMove](API-UO-MassMove-ko)를 참조하세요. Ignore는 이 샘플의 추가 필터로 사용되지 않습니다.
- 각 작업 전에 항목이 여전히 원래 컨테이너에 있는지 다시 확인합니다. 컨테이너 자체/하위 항목을 중첩하는 것을 금지하고 항목을 사용할 수 없으면 건너뛰게 될 수 있습니다. 대기열은 트랜잭션이 아닙니다. 이미 제출된 작업은 롤백되지 않습니다.
- source=0인 경우 동일한 source/destination 또는 음수 X/Y가 있는 접지는 0를 반환하고 오류를 보고합니다. 서버는 해상도, 범위, 용량 및 최종 결과를 결정합니다. 들어 올려진 물건과 동시에 다른 작업을 수행하지 마십시오.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

분기에서 MoveItems는 8개의 인수를 변환하고 bridge.MoveItems를 호출합니다.

스크립트 자체는 경로를 구축하지 않으며 걷지도 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. MoveContainerItems

type/hue로 직접 콘텐츠를 선택합니다. 사용 가능한 각 항목에 대해 전송을 요청하고 지연을 허용합니다.

선택하고 보낸 항목 수를 계산합니다. 외부 MoveItems는 Sent > 0만 1/0로 반환합니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `MoveContainerItems`.

#### 3. TryMoveItemRequest

항목/할당을 확인하고 전체 스택을 선택하여 DropItem를 보냅니다.

좌표는 컨테이너가 serial인지 ground=0인지에 따라 달라집니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `TryMoveItemRequest`.

예제에서는 기존 컨테이너와 명시적인 좌표를 지정합니다. 최종 내용은 서버 업데이트를 통해 확인됩니다.


## 예제

### 선택한 상자에서 배낭으로 금을 모으십시오.

```vb
SUB Main()
    # 원래 상자를 미리 열어서 target를 선택하세요.
    VAR source = ASC(UO.GetSerial("lasttarget"), 0)
    IF source = 0 OrElse source = backpack OrElse NOT UO.Exists(source) THEN
        RETURN
    END IF
    # source, gold type, any hue, backpack, auto X/Y, Z, delay ms.
    VAR sent = UO.MoveItems(source, 0x0EED, -1, backpack, -1, -1, 0, 350)
    IF sent = FALSE THEN
        UO.Print("No gold transfer request was accepted")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 0x0EED - type 금; -1 ~ ItemsColor - 모든 hue. backpack 이후 -1,-1는 지면이 아닌 검프에서 자동 위치를 지정합니다. 350 ms - GrabDelay를 고려한 최소 원하는 지연입니다. 모든 직선 더미의 금은 전체로 간주됩니다.

### 가슴 검파의 지정된 위치에 붕대를 놓습니다.

```vb
SUB Main()
    # 시작하기 전에 대상 상자를 열고 target를 선택하세요.
    VAR destination = ASC(UO.GetSerial("lasttarget"), 0)
    IF destination = 0 OrElse destination = backpack OrElse NOT UO.Exists(destination) THEN
        RETURN
    END IF
    # 30,40 - destination 창 내부에서 좌표를 지정합니다.
    VAR sent = UO.MoveItems(backpack, 0x0E21, -1, destination, 30, 40, 0, 350)
    IF sent <> 0 THEN
        UO.Print("Transfer requested; verify the destination contents")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 0x0E21 - 인체가 아닌 붕대. backpack - 소스, destination - serial 가슴. 모든 일치 항목은 30,40 한 지점으로 전송됩니다. 서버는 스택을 병합하거나 위치를 조정할 수 있습니다.

### 선택한 type의 모든 직선 스택을 바닥에 나란히 놓습니다.

```vb
FUNCTION DropTypeBesideMe(itemType)
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN FALSE
    END IF
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    # 0 - 지구. X/Y/Z는 검프가 아닌 월드의 좌표입니다.
    RETURN UO.MoveItems(backpack, itemType, -1, 0, x, y, z, 350)
END FUNCTION

SUB Main()
    # 예는 금을 배치합니다. 시작하기 전에 프리 셀 X+1/Y를 확인하세요.
    IF NOT DropTypeBesideMe(0x0EED) THEN
        UO.Print("No ground drop request was accepted")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- itemType는 수량이 아닌 유형을 지정합니다. 모든 직선 스택은 배낭에 들어 있습니다. X+1/Y/Z는 동일한 높이에 있는 인접 점의 예입니다. 경사면/벽의 경우 올바른 좌표를 선택하세요. 월드 모드에는 0 할당이 필요합니다. TRUE는 출시된 백팩에 관한 것이 아니라 수락된 요청에 대해서만 말합니다.

---

[ru](API-UO-MoveItems) · [en](API-UO-MoveItems-en) · [uk](API-UO-MoveItems-uk) · [de](API-UO-MoveItems-de) · [fr](API-UO-MoveItems-fr) · [it](API-UO-MoveItems-it) · [es](API-UO-MoveItems-es) · [zh-tw](API-UO-MoveItems-zh-tw) · [ja](API-UO-MoveItems-ja) · [ko](API-UO-MoveItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
