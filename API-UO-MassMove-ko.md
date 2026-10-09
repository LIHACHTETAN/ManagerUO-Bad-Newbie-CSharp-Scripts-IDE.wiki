# UO.MassMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

선택한 유형의 항목을 일회성으로 대량 전송할 수 있습니다. Activate MassMove 다음에 마우스로 적합한 항목 하나를 드래그하면 소스 컨테이너가 결정됩니다. 동일한 소스에서 이 유형의 다른 항목이 자동으로 이어집니다. 세 번째 매개변수는 항목의 ID가 아닌 TYPE/Graphic입니다. 모든 양식에는 첫 번째 수동 전송을 기다리는 것이 포함됩니다. 명시적인 목적지는 어디로 갈지 지정합니다.

## 정확한 구문

```text
UO.MassMove() -> Unit
UO.MassMove(delay:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

## 매개변수

- `delay` — 첫 번째 매개변수는 전송 요청 간의 지연(밀리초)이며 0에서 2147483647까지의 정수입니다. 350는 0,35 초를 의미합니다. 0를 사용하면 게임 프레임당 다음 전송이 한 번만 전송됩니다. GrabDelay에는 지연이 추가되지 않습니다. 음수 값은 모드를 비활성화하고 대기열을 지웁니다. 종료의 경우 명확한 표기법 UO.MassMove()가 선호됩니다.
- `quantity` — 두 번째 매개변수는 첫 번째 수동 전송을 포함하여 개별 개체 항목의 총 한도(items)입니다. 1개의 스택/스택은 내부 수량에 관계없이 1개의 item로 계산됩니다. 50는 최대 50 전체 스택 또는 50 단일 항목을 의미합니다. 스택은 이 제한으로 분할되지 않습니다. 0 또는 매개변수 없음 - 모두 적합한 items입니다. 음수 값은 허용되지 않습니다.
- `type` — 세 번째 매개변수는 아이템 유형 코드(Graphic/Type), 정수 0..65535(예: 0x0EED 또는 금의 경우 문자열 "0x0EED")입니다. 이것은 serial/ID도 아니고 AddObject라는 이름도 아닙니다. 0 또는 부재는 첫 번째 수동 전송으로 유형을 결정합니다. 명시적 유형을 사용하면 다른 유형을 드래그해도 대기열이 활성화되지 않습니다. 모드는 적합한 항목을 계속해서 기다립니다.
- `destination` — 네 번째 매개변수는 목적지입니다. Chest Serial(번호/hex-문자열) 또는 저장된 이름 AddObject는 컨테이너를 선택합니다. X/Y - 창문 안의 장소. backpack, self 및 my는 ​​현재 캐릭터의 배낭을 선택하고 배낭 내부의 좌표도 선택합니다. ground 또는 0는 토지를 선택합니다: X/Y/Z - 지도의 절대 위치, 세 가지 매개변수가 모두 필요합니다. lastcontainer - 마지막으로 열린 컨테이너; lastobject, lasttarget, lastcorpse, finditem, laststatus는 ​​사용 가능한 컨테이너를 가리키는 경우 유효합니다. receiving 및 catchbag는 설치된 SetCatchBag 컨테이너를 선택하고, 설치되지 않은 경우 백팩을 선택합니다. 여기서 self/my는 정확히 배낭을 의미하지만, GetX(self)는 캐릭터의 위치를 ​​읽습니다. 이름은 대소문자를 구분하지 않고 비교됩니다. 알 수 없거나 아직 설정되지 않은 이름은 항목을 땅에 떨어뜨리는 대신 오류를 발생시킵니다. destination가 없으면 첫 번째 수동 재설정에서 위치가 기억됩니다. 샘플을 컨테이너 내부에 놓거나 바닥에 놓을 수 있습니다. 지구에게는 첫 번째 리셋의 세계 X/Y/Z가 기억됩니다.
- `x` — 다섯 번째 매개변수. 컨테이너의 경우 컨테이너 내부의 좌표입니다. -1 또는 65535는 자동 배치를 의미합니다. 지상의 경우 - 0에서 65535까지의 절대 지도 좌표입니다. X/Y/Z가 없는 양식의 경우 -1가 명시적 컨테이너에 사용됩니다.
- `y` — 여섯 번째 매개변수. 컨테이너의 경우 - 컨테이너 내부 좌표, 자동 배치를 위한 -1/65535; 지상의 경우 - 절대 지도 좌표 0..65535입니다. 명시적 컨테이너에 좌표가 없는 양식의 경우 -1가 사용됩니다.
- `z` — 일곱 번째 매개변수는 대상 높이(정수 -128..127)입니다. 컨테이너에는 일반적으로 0가 포함됩니다. 지상에 실제 높이를 나타냅니다. 짧은 형식에서는 높이와 X/Y가 수동 전송에서 가져옵니다.

## 반환값

Unit: 값이 없습니다. Activate MassMove는 수동 전송 대기를 활성화한다는 의미입니다. 총계 줄은 첫 번째 요청을 포함하여 요청이 전송된 개별 items의 수를 보고합니다. 스택은 하나의 item로 간주됩니다. 결과는 서버의 각 요청 수락을 확인하지 않습니다.

## 동작

- 0, 1, 2, 3, 4 및 7 인수를 사용하여 등록된 양식입니다. X/Y/Z는 함께만 지정할 수 있습니다. 5, 6 또는 8 인수가 있는 양식은 지원되지 않습니다. 주문: delay, quantity, type, destination, x, y, z.
- UO.MassMove(350, 0) 및 콘솔 명령 massmove 350 0는 모드를 활성화합니다. 게임 채팅의 표준 클라이언트 접두사를 사용하여 ,massmove 350 0를 입력합니다. 매크로 Basic Command의 동작을 통해 명령을 키에 할당할 수 있습니다.
- BEFORE 마우스 캡처 모드를 활성화하십시오. 첫 번째 수동 전송은 하나의 item로 계산됩니다. 1000의 전체 스택이 전송되고 50 제한에서 하나의 공간만 소비합니다. 활성화된 모드는 분할 대화 상자 없이 전체 스택을 사용합니다. 포함하기 전에 스택의 일부를 가져온 경우 전송이 거부됩니다. 해당 부분을 다시 넣고 다시 시작하십시오.
- 활성화 1회는 수동 전송 1회를 의미합니다. 샘플을 선택한 후 선택 모드가 꺼집니다. 나머지 대기열은 자동으로 처리됩니다. 단순히 다른 스크립트에서 MoveItem를 호출하는 것은 수동 샘플 선택으로 간주되지 않습니다.
- Graphic 유형이 비교됩니다. 이 명령에서는 색상이 필터링되지 않습니다. 소스 컨테이너의 직접 콘텐츠만 처리됩니다. 동봉된 가방은 열리지 않습니다. 대기열이 생성된 후에 나타나는 새 항목은 대기열에 추가되지 않습니다. 샘플이 바닥에 놓여 있는 경우 캡처 반경 내에서 동일한 유형의 로드된 물체가 고려됩니다.
- 수량은 요청의 상한선입니다. 이 명령은 서버에서 거부한 전송을 자동으로 재시도하지 않습니다. 서버 장애, 목적지 이용 불가, 캐릭터 사망, 다음 아이템 획득 불가 등의 경우 작업이 종료됩니다. 커서가 사용 중이면 대기열은 사용 가능해질 때까지 최대 5초까지 기다립니다.
- UO.MassMove()는 모드를 끄고 나머지 대기열을 취소합니다. UO.TerminateAll() 및 캐릭터 종료도 취소됩니다. 이미 전송된 요청은 취소로 인해 롤백되지 않습니다. 명령이 반환된 후 클라이언트에 의해 대기열이 실행됩니다. 스크립트의 다음 줄은 서버가 이미 전송을 완료했음을 의미하지 않습니다.
- 다양한 유형의 콘텐츠를 완전히 마이그레이션하려면 EmptyContainer를 사용하세요. 하나의 특정 항목을 전송하려면 - MoveItem. 8개의 인수 source, type, color, destination, x, y, z, delay는 MassMove가 아니라 MoveItems를 참조합니다.
- 모드가 첫 번째 마우스 끌기를 기다리는 동안 동일한 명령을 올바르게 반복적으로 호출하면 대기가 꺼집니다. Deactivate MassMove/MassPriceMove가 게임 창에 직접 나타납니다. 다음 호출은 모드를 다시 켭니다. 첫 번째 전송 후 인수 없는 형식을 사용하여 나머지 대기열을 중지합니다. 이미 전송된 요청은 롤백되지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

선택한 유형의 항목을 일회성으로 대량 전송할 수 있습니다. Activate MassMove 다음에 마우스로 적합한 항목 하나를 드래그하면 소스 컨테이너가 결정됩니다. 동일한 소스에서 이 유형의 다른 항목이 자동으로 이어집니다. 세 번째 매개변수는 항목의 ID가 아닌 TYPE/Graphic입니다. 모든 양식에는 첫 번째 수동 전송을 기다리는 것이 포함됩니다. 명시적인 목적지는 어디로 갈지 지정합니다.

등록된 양식:
```text
UO.MassMove() -> Unit
UO.MassMove(delay:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

0, 1, 2, 3, 4 및 7 인수를 사용하여 등록된 양식입니다. X/Y/Z는 함께만 지정할 수 있습니다. 5, 6 또는 8 인수가 있는 양식은 지원되지 않습니다. 주문: delay, quantity, type, destination, x, y, z.

테스트된 조각 C#:
```csharp
case "massmove":
                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);
                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),
                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,
                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,
                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,
                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,
                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,
                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);
                    break;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. MassMove

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

UO.MassMove(350, 0) 및 콘솔 명령 massmove 350 0는 모드를 활성화합니다. 게임 채팅의 표준 클라이언트 접두사를 사용하여 ,massmove 350 0를 입력합니다. 매크로 동작 Basic Command를 통해 명령을 키에 할당할 수 있습니다.

테스트된 조각 C#:
```csharp
public void MassMove(int delayMs, int quantity, int type, int destination, int x, int y, int z)
            => Invoke(() => _manager.MassMover.Configure(delayMs, quantity, type, destination, x, y, z));
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `MassMove`.

Unit: 값이 없습니다. Activate MassMove는 수동 전송 대기를 활성화한다는 의미입니다. 총계 줄은 첫 번째 요청을 포함하여 요청이 전송된 개별 items의 수를 보고합니다. 스택은 하나의 item로 간주됩니다. 결과는 서버의 각 요청 수락을 확인하지 않습니다.


## 예제

### 제한 없이 마우스 드래그 활성화

```vb
# 제한 없이 마우스 드래그 활성화
#
# 선택한 유형의 항목을 일회성으로 대량 전송할 수 있습니다. Activate MassMove 이후
# 마우스로 적절한 항목 하나를 드래그하면 초기 컨테이너가 결정됩니다. 나머지
# 동일한 소스의 이러한 유형의 항목은 자동으로 따라옵니다. 세 번째 매개변수 -
# TYPE/Graphic, ID 항목이 아닙니다. 모든 양식에는 첫 번째 수동 전송을 기다리는 것이 포함됩니다. 명시적인
# 목적지가 그가 어디로 갈지 결정합니다.
#
# Unit: 값이 없습니다. Activate MassMove는 수동 전송 대기를 활성화한다는 의미입니다. 최종
# 이 줄은 첫 번째 요청을 포함하여 요청이 전송된 개별 items의 수를 보고합니다. 스택
# 하나의 item로 계산됩니다. 결과는 서버의 각 요청 수락을 확인하지 않습니다.

# delay=350: 다음 요청은 최소 350 ms만큼 구분됩니다. quantity=0: 상단 맞춤
# 제한이 없습니다.
# type, destination 및 X/Y/Z는 전송되지 않습니다. Activate MassMove 후 가방에서 샘플을 드래그하여
# 가슴: 유형과 소스는 여기에서 가져오고, 대상은 덤프 위치에서 가져옵니다.
# 샘플이 금인 경우 동일한 원래 용기에 로드된 금 더미가 이동됩니다.
# 다른 유형의 항목은 그대로 유지됩니다. Print는 후속 수동 조치만 설명합니다.

SUB SortGold()
    UO.MassMove(350, 0)
    UO.Print('Drag one sample item to the destination container')
END SUB
```

**매개변수 및 실행 설명:**

- delay=350: 다음 요청은 최소 350 ms만큼 구분됩니다. quantity=0: 상한 사용자 제한이 없습니다.
- type, destination 및 X/Y/Z는 전송되지 않습니다. Activate MassMove 후에 샘플을 가방에서 상자로 드래그합니다. 유형과 소스는 샘플에서 가져오고 대상은 드롭 위치에서 가져옵니다.
- 샘플이 금인 경우 동일한 원래 용기에 로드된 금 더미가 이동됩니다. 다른 유형의 항목은 그대로 유지됩니다. Print는 후속 수동 조치만 설명합니다.

### 100에서 50 전체 스택을 이동합니다.

```vb
# 100에서 50 전체 스택을 이동합니다.
#
# 선택한 유형의 항목을 일회성으로 대량 전송할 수 있습니다. Activate MassMove 이후
# 마우스로 적절한 항목 하나를 드래그하면 초기 컨테이너가 결정됩니다. 나머지
# 동일한 소스의 이러한 유형의 항목은 자동으로 따라옵니다. 세 번째 매개변수 -
# TYPE/Graphic, ID 항목이 아닙니다. 모든 양식에는 첫 번째 수동 전송을 기다리는 것이 포함됩니다. 명시적인
# 목적지가 그가 어디로 갈지 결정합니다.
#
# Unit: 값이 없습니다. Activate MassMove는 수동 전송 대기를 활성화한다는 의미입니다. 최종
# 이 줄은 첫 번째 요청을 포함하여 요청이 전송된 개별 items의 수를 보고합니다. 스택
# 하나의 item로 계산됩니다. 결과는 서버의 각 요청 수락을 확인하지 않습니다.

# delay는 350 ms를 설정합니다. total는 두 번째 매개변수 quantity에 전달되어 전체 작업을 제한합니다.
# 50는 items를 분리합니다.
# 소스에 동일한 유형의 100 스택이 포함된 경우 전체 50 스택이 전송됩니다.
# 설명서 및 49. 각 스택에는 서로 다른 양이 포함될 수 있습니다. 카운터에는 영향을 미치지 않습니다. 만약에
# 이것들은 단품이며, 50 단품이 배송됩니다.
# 다른 옵션은 없습니다. 첫 번째 캡처 및 할당은 호출 후 마우스로 선택됩니다.

SUB MoveFifty()
    VAR delay = 350
    VAR total = 50
    UO.MassMove(delay, total)
END SUB
```

**매개변수 및 실행 설명:**

- delay는 350 ms를 설정합니다. total는 두 번째 매개변수 quantity에 전달되며 50의 전체 작업을 개별 items로 제한합니다.
- 소스에 동일한 유형의 100 스택이 포함된 경우 전체 50 스택(첫 번째 수동 스택과 다른 49)이 전송됩니다. 각 스택에는 서로 다른 양이 포함될 수 있습니다. 카운터에는 영향을 미치지 않습니다. 단일 항목인 경우 50 단일 항목이 전송됩니다.
- 다른 옵션은 없습니다. 첫 번째 캡처 및 할당은 호출 후 마우스로 선택됩니다.

### 금 종류를 선택하고 상자를 미리 세팅해주세요

```vb
# 금 종류를 선택하고 상자를 미리 세팅해주세요
#
# 선택한 유형의 항목을 일회성으로 대량 전송할 수 있습니다. Activate MassMove 이후
# 마우스로 적절한 항목 하나를 드래그하면 초기 컨테이너가 결정됩니다. 나머지
# 동일한 소스의 이러한 유형의 항목은 자동으로 따라옵니다. 세 번째 매개변수 -
# TYPE/Graphic, ID 항목이 아닙니다. 모든 양식에는 첫 번째 수동 전송을 기다리는 것이 포함됩니다. 명시적인
# 목적지가 그가 어디로 갈지 결정합니다.
#
# Unit: 값이 없습니다. Activate MassMove는 수동 전송 대기를 활성화한다는 의미입니다. 최종
# 이 줄은 첫 번째 요청을 포함하여 요청이 전송된 개별 items의 수를 보고합니다. 스택
# 하나의 item로 계산됩니다. 결과는 서버의 각 요청 수락을 확인하지 않습니다.

# goldType - TYPE 골드, ID 별도 스택이 아닙니다. AddObject는 serial 상자를 chest에 저장합니다.
# 0x40005678를 ID로 교체하세요.
# delay=350 ms, quantity=50 개별 items, type=0x0EED, destination=chest. 한도에는 다음이 포함됩니다.
# 첫 번째 스택이고 더 이상 49가 없습니다. 모든 것.
# x=-1 및 y=-1는 가슴에 자동 배치를 설정합니다(z=0). 이는 모두 7개의 매개변수입니다.
# 금을 수동으로 드래그하면 대기열이 시작됩니다. 그의 원래 가방이 소스가 될 것입니다.
# 명시적인 chest는 마우스 재설정 위치를 대체합니다. 다른 유형의 항목은 대기열을 시작하지 않습니다.

SUB MoveGoldToChest()
    VAR goldType = '0x0EED'
    UO.AddObject('chest', '0x40005678')
    UO.MassMove(350, 50, goldType, 'chest', -1, -1, 0)
    UO.Print('Now drag one gold stack from the source bag')
END SUB
```

**매개변수 및 실행 설명:**

- goldType - TYPE 골드, ID 별도 스택이 아닙니다. AddObject는 serial 상자를 chest에 저장합니다. 0x40005678를 ID로 교체하세요.
- delay=350 ms, quantity=50 개별 items, type=0x0EED, destination=chest. 제한에는 첫 번째 스택이 포함되며 49 이하입니다. 모든 것.
- x=-1 및 y=-1는 가슴에 자동 배치를 설정합니다(z=0). 이는 모두 7개의 매개변수입니다.
- 금을 수동으로 드래그하면 대기열이 시작됩니다. 그의 원래 가방이 소스가 될 것입니다. 명시적인 chest는 마우스 재설정 위치를 대체합니다. 다른 유형의 항목은 대기열을 시작하지 않습니다.

### 마우스로 샘플을 선택하되 미리 그라운드를 설정하세요.

```vb
# 마우스로 샘플을 선택하되 미리 그라운드를 설정하세요.
#
# 선택한 유형의 항목을 일회성으로 대량 전송할 수 있습니다. Activate MassMove 이후
# 마우스로 적절한 항목 하나를 드래그하면 초기 컨테이너가 결정됩니다. 나머지
# 동일한 소스의 이러한 유형의 항목은 자동으로 따라옵니다. 세 번째 매개변수 -
# TYPE/Graphic, ID 항목이 아닙니다. 모든 양식에는 첫 번째 수동 전송을 기다리는 것이 포함됩니다. 명시적인
# 목적지가 그가 어디로 갈지 결정합니다.
#
# Unit: 값이 없습니다. Activate MassMove는 수동 전송 대기를 활성화한다는 의미입니다. 최종
# 이 줄은 첫 번째 요청을 포함하여 요청이 전송된 개별 items의 수를 보고합니다. 스택
# 하나의 item로 계산됩니다. 결과는 서버의 각 요청 수락을 확인하지 않습니다.

# delay=350 ms, quantity=0 - 모두 적합한 items입니다. type=0는 향후 매뉴얼에서 유형을 가져옵니다.
# 양도.
# destination=0는 지구를 의미하므로 완전한 삼중 x,y,z가 표시됩니다. GetX/GetY/GetZ 여기
# 캐릭터의 현재 위치를 반환합니다.
# 호출 후 마우스로 샘플을 집어서 떨어뜨립니다. 팀은 그와 나머지 적절한 사람들을 보낼 것입니다
# items는 마우스가 컨테이너 위에 있더라도 지정된 좌표로 이동합니다. 서버 점검
# 토지 가용성.

SUB MoveToGround()
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    UO.MassMove(350, 0, 0, 0, x, y, z)
END SUB
```

**매개변수 및 실행 설명:**

- delay=350 ms, quantity=0 - 모두 적합한 items입니다. type=0는 향후 수동 전송에서 유형을 가져옵니다.
- destination=0는 지구를 의미하므로 완전한 삼중 x,y,z가 표시됩니다. 여기서 GetX/GetY/GetZ는 문자의 현재 위치를 반환합니다.
- 호출 후 마우스로 샘플을 집어서 떨어뜨립니다. 이 명령은 마우스가 컨테이너 위에 있더라도 해당 좌표와 일치하는 다른 items를 지정된 좌표로 보냅니다. 서버는 토지의 가용성을 확인합니다.

### 알려진 유형의 품목을 최대 10개까지 배낭에 휴대할 수 있습니다.

```vb
# 알려진 유형의 품목을 최대 10개까지 배낭에 휴대할 수 있습니다.
#
# 선택한 유형의 항목을 일회성으로 대량 전송할 수 있습니다. Activate MassMove 이후
# 마우스로 적절한 항목 하나를 드래그하면 초기 컨테이너가 결정됩니다. 나머지
# 동일한 소스의 이러한 유형의 항목은 자동으로 따라옵니다. 세 번째 매개변수 -
# TYPE/Graphic, ID 항목이 아닙니다. 모든 양식에는 첫 번째 수동 전송을 기다리는 것이 포함됩니다. 명시적인
# 목적지가 그가 어디로 갈지 결정합니다.
#
# Unit: 값이 없습니다. Activate MassMove는 수동 전송 대기를 활성화한다는 의미입니다. 최종
# 이 줄은 첫 번째 요청을 포함하여 요청이 전송된 개별 items의 수를 보고합니다. 스택
# 하나의 item로 계산됩니다. 결과는 서버의 각 요청 수락을 확인하지 않습니다.

# delay=500 - 0.5초; quantity=10 - 전체 작업에 대한 10개의 개별 항목/스택.
# type=0x0F7A - 항목의 그래픽 유형. 귀하의 유형을 표시해 주십시오. 0x40001234종의 일련번호는 여기에 있습니다.
# 받아들일 수 없다.
# destination=backpack — 캐릭터의 배낭. 좌표는 전송되지 않으니 그 안에
# x=-1, y=-1, z=0가 사용됩니다.
# 소스는 먼저 적절한 항목을 수동으로 전송하여 선택됩니다. 소스가 이미 백팩인 경우,
# 유용한 휴대를 위해 다른 소스 가방을 선택하세요.

SUB MoveTenToBackpack()
    UO.MassMove(500, 10, '0x0F7A', 'backpack')
    UO.Print('Drag one matching item from the source chest')
END SUB
```

**매개변수 및 실행 설명:**

- delay=500 - 0.5초; quantity=10 - 전체 작업에 대한 10개의 개별 항목/스택.
- type=0x0F7A - 항목의 그래픽 유형. 귀하의 유형을 표시해 주십시오. 여기에는 0x40001234 형식의 일련번호가 허용되지 않습니다.
- destination=backpack — 캐릭터의 배낭. 좌표는 전송되지 않으므로 내부에서는 x=-1, y=-1, z=0를 사용합니다.
- 소스는 먼저 적절한 항목을 수동으로 전송하여 선택됩니다. 소스가 이미 배낭인 경우 유용하게 휴대할 수 있는 다른 소스 가방을 선택하세요.

### 남은 이체 중지

```text
UO.MassMove()
```

**매개변수 및 실행 설명:**

- 인수 없음: 이 양식은 모드를 끄고 대기열을 취소하도록 특별히 설계되었습니다.
- Basic Command를 통해 별도의 키에 문자열을 할당합니다. 동시에 다른 프로시저를 중지하려면 UO.TerminateAll()를 사용하십시오.
- 이미 서버에 전송된 요청은 회수되지 않습니다. 중지된 모드는 다음 수동 드래그 이후 자동으로 다시 시작되지 않습니다.

### 이미 놓여 있는 항목을 기준으로 상자 내부의 위치를 선택합니다.

```vb
# 이미 놓여 있는 항목을 기준으로 상자 내부의 위치를 선택합니다.
#
# 선택한 유형의 항목을 일회성으로 대량 전송할 수 있습니다. Activate MassMove 이후
# 마우스로 적절한 항목 하나를 드래그하면 초기 컨테이너가 결정됩니다. 나머지
# 동일한 소스의 이러한 유형의 항목은 자동으로 따라옵니다. 세 번째 매개변수 -
# TYPE/Graphic, ID 항목이 아닙니다. 모든 양식에는 첫 번째 수동 전송을 기다리는 것이 포함됩니다. 명시적인
# 목적지가 그가 어디로 갈지 결정합니다.
#
# Unit: 값이 없습니다. Activate MassMove는 수동 전송 대기를 활성화한다는 의미입니다. 최종
# 이 줄은 첫 번째 요청을 포함하여 요청이 전송된 개별 items의 수를 보고합니다. 스택
# 하나의 item로 계산됩니다. 결과는 서버의 각 요청 수락을 확인하지 않습니다.

# 먼저, 가슴의 원하는 위치에 항목을 수동으로 배치합니다. 첫 번째 AddObject는 가슴 자체를 선택합니다.
# ID를 chest에 저장합니다. 두 번째는 그 안의 항목을 선택하고 ID를 다음에 저장합니다.
# position_sample.
# 컨테이너 내부의 항목에 대한 GetX/GetY는 해당 컨테이너 내부의 좌표를 반환합니다.
# 가슴 창이 화면에서 어디에 위치하는지에 따라 달라지지 않습니다.
# delay=350 ms, quantity=50 정수 items, type=0는 다음에서 향후 수동 전송에 의해 결정됩니다.
# 소스, destination=chest.
# x 및 y는 가슴 내부에서 선택한 위치를 설정하고 후자는 z=0를 설정합니다. 아이템 position_sample 서브
# 읽기 전용 좌표; 소스와 전송 유형은 후속 매뉴얼에 따라 결정됩니다.
# 양도.
# 백팩의 경우 chest를 backpack 또는 self로 교체하세요. 지상용 ground 및 좌표용
# 카드(예: UO.GetX(), UO.GetY(), UO.GetZ())는 문자의 현재 위치에 대한 인수가 없습니다.

SUB CopyContainerPosition()
    UO.Print('Select the destination chest')
    UO.AddObject('chest')
    UO.Print('Select an item already at the desired position inside that chest')
    UO.AddObject('position_sample')
    VAR x = UO.GetX('position_sample')
    VAR y = UO.GetY('position_sample')
    UO.MassMove(350, 50, 0, 'chest', x, y, 0)
    UO.Print('Drag one source item to start the transfer')
END SUB
```

**매개변수 및 실행 설명:**

- 먼저, 가슴의 원하는 위치에 항목을 수동으로 배치합니다. 첫 번째 AddObject는 상자 자체를 선택하고 ID를 chest에 저장합니다. 두 번째는 그 안의 항목을 선택하고 ID를 position_sample에 저장합니다.
- 컨테이너 내부의 항목에 대한 GetX/GetY는 해당 컨테이너 내부의 좌표를 반환합니다. 가슴 창이 화면에서 어디에 위치하는지에 따라 달라지지 않습니다.
- delay=350 ms, quantity=50 정수 items, type=0는 소스 destination=chest로부터의 향후 수동 전송에 의해 결정됩니다.
- x 및 y는 가슴 내부에서 선택한 위치를 설정하고 후자는 z=0를 설정합니다. position_sample 항목은 좌표를 읽는 데에만 사용됩니다. 마이그레이션되는 소스와 유형은 후속 수동 마이그레이션에 의해 결정됩니다.
- 백팩의 경우 chest를 backpack 또는 self로 교체하세요. 토지의 경우 캐릭터의 현재 위치에 대한 인수 없이 ground 및 UO.GetX(), UO.GetY(), UO.GetZ()와 같은 지도 좌표를 사용합니다.

### 가슴에서 땅바닥까지: 마우스로 위치 선택

```vb
# 가슴에서 땅바닥까지: 마우스로 위치 선택
#
# 선택한 유형의 항목을 일회성으로 대량 전송할 수 있습니다. Activate MassMove 이후
# 마우스로 적절한 항목 하나를 드래그하면 초기 컨테이너가 결정됩니다. 나머지
# 동일한 소스의 이러한 유형의 항목은 자동으로 따라옵니다. 세 번째 매개변수 -
# TYPE/Graphic, ID 항목이 아닙니다. 모든 양식에는 첫 번째 수동 전송을 기다리는 것이 포함됩니다. 명시적인
# 목적지가 그가 어디로 갈지 결정합니다.
#
# Unit: 값이 없습니다. Activate MassMove는 수동 전송 대기를 활성화한다는 의미입니다. 최종
# 이 줄은 첫 번째 요청을 포함하여 요청이 전송된 개별 items의 수를 보고합니다. 스택
# 하나의 item로 계산됩니다. 결과는 서버의 각 요청 수락을 확인하지 않습니다.

# delay=350 - 후속 요청 사이에 최소 350 ms. quantity=50 - 최대 50 개별
# 샘플을 포함한 items/전체 스택; 이는 단일 스택의 50 장치가 아닙니다.
# Activate MassMove 이후 열린 상자에서 아이템을 꺼내 마우스로 바닥에 내려 놓습니다. 그의 유형
# 원래 가슴은 샘플에 의해 결정됩니다. 세계 X/Y/Z 목적지는 로컬로 기억됩니다
# 이번 재설정.
# 이 상자에 들어 있는 나머지 같은 종류의 아이템은 같은 지점으로 보내집니다.
# 땅. 중첩된 가방 및 기타 유형의 내용물은 영향을 받지 않습니다. 모든 적합한 items에 대해
# 50 대신 0를 입력합니다.
# MassMove에는 반환 값이 없습니다. 모드를 켠 후 절차가 종료됩니다.
# 클라이언트에서 계속 작동합니다. 마지막 메시지는 전송된 요청 수를 계산합니다.
# 서버 확인. 남은 대기열을 취소하려면 UO.MassMove()를 호출합니다.

SUB ChestToGroundByMouse()
    ' Arm the mode before picking up the first item.
    UO.MassMove(350, 50)
    ' Drag one stack from the chest onto a nearby world tile.
    UO.Print('Drag one item from the chest onto the ground')
END SUB
```

**매개변수 및 실행 설명:**

- delay=350 - 후속 요청 사이에 최소 350 ms. quantity=50 - 샘플을 포함하여 최대 50 개별 items/전체 스택; 이는 단일 스택의 50 장치가 아닙니다.
- Activate MassMove 이후 열린 상자에서 아이템을 꺼내 마우스로 바닥에 내려 놓습니다. 그 유형과 원래 가슴은 패턴에 따라 결정됩니다. 세계 X/Y/Z 목적지는 이 재설정 위치에 기억됩니다.
- 이 상자에서 로드된 동일한 유형의 나머지 아이템은 지상의 동일한 지점으로 보내집니다. 중첩된 가방 및 기타 유형의 내용물은 영향을 받지 않습니다. 적용 가능한 모든 items에 대해 50를 0로 교체합니다.
- MassMove에는 반환 값이 없습니다. 모드가 활성화된 후 절차가 종료되고 대기열은 클라이언트에서 계속 작동합니다. 최종 메시지에는 서버 확인이 아닌 전송된 요청이 포함됩니다. 남은 대기열을 취소하려면 UO.MassMove()를 호출합니다.

---

[ru](API-UO-MassMove) · [en](API-UO-MassMove-en) · [uk](API-UO-MassMove-uk) · [de](API-UO-MassMove-de) · [fr](API-UO-MassMove-fr) · [it](API-UO-MassMove-it) · [es](API-UO-MassMove-es) · [zh-tw](API-UO-MassMove-zh-tw) · [ja](API-UO-MassMove-ja) · [ko](API-UO-MassMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
