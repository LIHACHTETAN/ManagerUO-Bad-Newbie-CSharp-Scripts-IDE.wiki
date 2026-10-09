# UO.MassPriceMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

공급업체 재고의 자동 가격 책정을 통해 하나의 TYPE에서 품목을 대량 전송할 수 있습니다. 소스는 첫 번째 수동 전송에 의해 결정됩니다. 각 스택은 전체적으로 전송되며 하나의 item로 간주됩니다. 가격을 요청한 후 클라이언트는 응답하고 그 후에야 대기열을 계속합니다.

## 정확한 구문

```text
UO.MassPriceMove() -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

## 매개변수

- `delay` — 첫 번째 매개변수는 전송 요청 간의 지연(밀리초)이며 0에서 2147483647까지의 정수입니다. 350는 0,35 초를 의미합니다. 0를 사용하면 게임 프레임당 다음 전송이 한 번만 전송됩니다. GrabDelay에는 지연이 추가되지 않습니다. 음수 값은 모드를 비활성화하고 대기열을 지웁니다. 종료의 경우 명확한 표기법 UO.MassPriceMove()가 선호됩니다.
- `quantity` — 두 번째 매개변수는 첫 번째 수동 전송을 포함하여 개별 개체 항목의 총 한도(items)입니다. 1개의 스택/스택은 내부 수량에 관계없이 1개의 item로 계산됩니다. 50는 최대 50 전체 스택 또는 50 단일 항목을 의미합니다. 스택은 이 제한으로 분할되지 않습니다. 0 - 모두 적합한 items입니다. 음수 값은 허용되지 않습니다.
- `type` — 세 번째 매개변수는 아이템 유형 코드(Graphic/Type), 정수 0..65535(예: 0x0EED 또는 금의 경우 문자열 "0x0EED")입니다. 이것은 serial/ID도 아니고 AddObject라는 이름도 아닙니다. 0는 첫 번째 수동 전송으로 유형을 결정합니다. 명시적 유형을 사용하면 다른 유형을 드래그해도 대기열이 활성화되지 않습니다. 모드는 적합한 항목을 계속해서 기다립니다.
- `price` — 네 번째 필수 매개변수는 전체 노출된 각 item/스택에 대한 전체 가격 0..2147483647입니다. 0는 무료, 종료 없음을 의미합니다. 마이너스 가격은 거부됩니다.
- `destination` — 다섯 번째 선택 매개변수는 serial 또는 공급업체 인벤토리에 저장된 컨테이너 이름입니다. 없으면 수동 재설정에서 가져옵니다. 일반 배낭, 땅에 있는 상자, destination=0는 여기에서 벗어났습니다. 땅에 가격을 책정하는 것은 불가능합니다.
- `x` — 여섯 번째 매개변수는 공급업체 컨테이너 내부의 X입니다. 자동 배치의 경우 -1 또는 65535이고, 그렇지 않으면 0..65535입니다. Y, Z와 함께만 표시됩니다.
- `y` — 일곱 번째 매개변수는 공급업체 컨테이너 내부의 Y입니다. 자동 배치의 경우 -1/65535이고, 그렇지 않으면 0..65535입니다. X, Z와 함께만 표시됩니다.
- `z` — 여덟 번째 매개변수는 높이 -128..127이며, 일반적으로 컨테이너 내부에서는 0입니다. 명시적인 X/Y/Z가 없으면 지정된 destination, -1,-1,0가 사용됩니다. 수동으로 할당하면 재설정 위치가 적용됩니다.

## 반환값

Unit: 값이 없습니다. Activate MassPriceMove에는 수동 샘플 대기가 포함됩니다. 전송 및 가격 메시지는 제출된 요청을 나타내지만 서버 승인을 보장하지는 않습니다.

## 동작

- 0, 4, 5 또는 8 인수가 포함된 양식입니다. 정확한 순서: delay, quantity, type, price, destination, x, y, z. 부분 좌표 트리플은 지원되지 않습니다.
- 먼저 명령을 호출한 다음 해당 항목 전체를 선택하여 드래그합니다. 0를 입력하면 TYPE를 기억합니다. 명시적 유형은 다른 유형의 수동 래핑을 건너뜁니다. 소스는 항상 첫 번째로 적합한 항목에서 가져옵니다.
- 수량에는 첫 번째 수동 item가 포함됩니다. 50는 스택의 50 장치가 아니라 100의 50 전체 스택을 의미합니다. 0 - 모든 적합한 직선 물체. 색상은 필터링되지 않으며 중첩된 컨테이너는 확장되지 않습니다.
- ASCII/Unicode 및 10-초 대기를 포함하여 AllPrice 가격 요청 인식 규칙이 적용됩니다. delay 일시 중지 - 최소 간격: 느린 서버로 인해 가격이 혼동되지 않도록 간격이 늘어납니다.
- 일반 모드 AllPrice를 활성화할 필요가 없습니다. 이 작업의 가격은 AllPrice보다 우선합니다. AllPrice의 가격을 변경하거나 대기열 중에 추가 항목을 수동으로 전송하는 것은 권장되지 않습니다. 알 수 없는 응답이나 서버 오류로 인해 대기열이 중단됩니다.
- MassPriceMove()는 현재 전송 대기열을 끄고 보류 중인 가격 응답을 취소합니다. 일반 AllPrice는 별도로 활성화된 경우 유지됩니다. TerminateAll()는 두 모드를 모두 끕니다. 이는 MassMove와 동일한 대기열입니다. 새 활성화가 이전 활성화를 대체합니다.
- 가격 요청이 인식되지 않으면 명령은 수동 입력을 위한 대화 상자를 종료하고 추가 전송을 중지합니다. 서버 장애, 사망, 맵 변경, 사용할 수 없는 아이템/컨테이너도 작동을 멈춥니다.
- 모드가 첫 번째 마우스 끌기를 기다리는 동안 동일한 명령을 올바르게 반복적으로 호출하면 대기가 꺼집니다. Deactivate MassMove/MassPriceMove가 게임 창에 직접 나타납니다. 다음 호출은 모드를 다시 켭니다. 첫 번째 전송 후 인수 없는 형식을 사용하여 나머지 대기열을 중지합니다. 이미 전송된 요청은 롤백되지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

공급업체 재고의 자동 가격 책정을 통해 하나의 TYPE에서 품목을 대량 전송할 수 있습니다. 소스는 첫 번째 수동 전송에 의해 결정됩니다. 각 스택은 전체적으로 전송되며 하나의 item로 간주됩니다. 가격을 요청한 후 클라이언트는 응답하고 그 후에야 대기열을 계속합니다.

등록된 양식:
```text
UO.MassPriceMove() -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

0, 4, 5 또는 8 인수가 포함된 양식입니다. 정확한 순서: delay, quantity, type, price, destination, x, y, z. 부분 좌표 트리플은 지원되지 않습니다.

확인된 조각 C#:
```csharp
case "masspricemove":
                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);
                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),
                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),
                        NumberConversions.ToInt(arguments[3]),
                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,
                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,
                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,
                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);
                    break;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. MassPriceMove

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

먼저 명령을 호출한 다음 해당 항목 전체를 선택하여 드래그합니다. 0를 입력하면 TYPE를 기억합니다. 명시적 유형은 다른 유형의 수동 래핑을 건너뜁니다. 소스는 항상 첫 번째로 적합한 항목에서 가져옵니다.

테스트된 조각 C#:
```csharp
public void MassPriceMove(int delayMs, int quantity, int type, int price, int destination, int x, int y, int z)
            => Invoke(() =>
            {
                _manager.CancelVendorPrices();
                _manager.MassMover.Configure(delayMs, quantity, type, destination, x, y, z, price);
            });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `MassPriceMove`.

Unit: 값이 없습니다. Activate MassPriceMove에는 수동 샘플 대기가 포함됩니다. 전송 및 가격 메시지는 제출된 요청을 나타내지만 서버 승인을 보장하지는 않습니다.


## 예제

### 가격에 따라 50 스택을 이동하고 마우스로 유형을 결정합니다.

```vb
# 가격에 따라 50 스택을 이동하고 마우스로 유형을 결정합니다.
#
# 재고 자동 가격 책정을 통해 하나의 TYPE 품목 대량 이전 가능
# 당신의 공급 업체. 소스는 첫 번째 수동 전송에 의해 결정됩니다. 각 스택은 완전히 전송됩니다.
# 하나의 item로 간주됩니다. 가격을 요청한 후 고객이 응답한 다음 계속합니다.
# 대기열.
#
# Unit: 값이 없습니다. Activate MassPriceMove에는 수동 샘플 대기가 포함됩니다. 다음에 대한 메시지
# 전송 및 가격은 전송된 요청을 의미하며 서버의 수락을 보장하지는 않습니다.

# delay=350 ms; quantity=50 개별 items, 첫 번째 매뉴얼 포함; type=0는 TYPE를 기억합니다
# 샘플; 각 item 전체에 대해 price=125입니다.
# destination 및 좌표가 누락되었습니다. 샘플을 공급업체의 인벤토리로 직접 드래그하세요.
# 원래 스택이 100인 경우 최대 50 전체 스택이 전송됩니다. 각각은 125의 가격을 받습니다.
# 서버 요청 후.

SUB StockVendor()
    UO.MassPriceMove(350, 50, 0, 125)
    UO.Print('Drag one complete stack into your vendor bag')
END SUB
```

**매개변수 및 실행 설명:**

- delay=350 ms; quantity=50 개별 items, 첫 번째 매뉴얼 포함; type=0는 TYPE 샘플을 기억합니다. 모든 item 전체에 대해 price=125입니다.
- destination 및 좌표가 누락되었습니다. 샘플을 공급업체의 인벤토리로 직접 드래그하세요.
- 원래 스택이 100인 경우 최대 50 전체 스택이 전송됩니다. 각각은 서버 요청 후 125의 가격을 받습니다.

### 알려진 유형의 모든 항목을 선택한 공급업체 가방에 넣습니다.

```vb
# 알려진 유형의 모든 항목을 선택한 공급업체 가방에 넣습니다.
#
# 재고 자동 가격 책정을 통해 하나의 TYPE 품목 대량 이전 가능
# 당신의 공급 업체. 소스는 첫 번째 수동 전송에 의해 결정됩니다. 각 스택은 완전히 전송됩니다.
# 하나의 item로 간주됩니다. 가격을 요청한 후 고객이 응답한 다음 계속합니다.
# 대기열.
#
# Unit: 값이 없습니다. Activate MassPriceMove에는 수동 샘플 대기가 포함됩니다. 다음에 대한 메시지
# 전송 및 가격은 전송된 요청을 의미하며 서버의 수락을 보장하지는 않습니다.

# AddObject는 벤더 백을 선택하라는 메시지를 표시하고 이를 vendor_bag로 저장합니다. 이것은 ID 목적지입니다.
# type는 코드 0x0F7A로 유지됩니다.
# delay=500, quantity=0 제한 없음, type=0x0F7A, price=250, destination=vendor_bag.
# X/Y/Z 누락: -1,-1,0. 대기열을 시작하려면 항목 하나를 수동으로 드래그하세요.
# 적절한 유형; 그것으로부터 원래의 가방이 결정됩니다.

SUB StockKnownType()
    UO.AddObject('vendor_bag')
    UO.MassPriceMove(500, 0, '0x0F7A', 250, 'vendor_bag')
    UO.Print('Now drag one matching item from the source')
END SUB
```

**매개변수 및 실행 설명:**

- AddObject는 벤더 백을 선택하라는 메시지를 표시하고 이를 vendor_bag로 저장합니다. 이것은 ID 목적지입니다. type는 코드 0x0F7A로 유지됩니다.
- delay=500, quantity=0 제한 없음, type=0x0F7A, price=250, destination=vendor_bag.
- X/Y/Z 누락: -1,-1,0. 대기열을 시작하려면 적절한 유형의 항목 하나를 수동으로 드래그합니다. 그것으로부터 원래 가방이 결정됩니다.

### 8개의 매개변수를 모두 지정하고 백 안에 넣습니다.

```vb
# 8개의 매개변수를 모두 지정하고 백 안에 넣습니다.
#
# 재고 자동 가격 책정을 통해 하나의 TYPE 품목 대량 이전 가능
# 당신의 공급 업체. 소스는 첫 번째 수동 전송에 의해 결정됩니다. 각 스택은 완전히 전송됩니다.
# 하나의 item로 간주됩니다. 가격을 요청한 후 고객이 응답한 다음 계속합니다.
# 대기열.
#
# Unit: 값이 없습니다. Activate MassPriceMove에는 수동 샘플 대기가 포함됩니다. 다음에 대한 메시지
# 전송 및 가격은 전송된 요청을 의미하며 서버의 수락을 보장하지는 않습니다.

# delay=350 ms; quantity=10 전체 items; type=itemType=0x0EED; 각 전체에 대해 price=1000
# 스택
# destination=vendorBag - 공급업체의 실제 ID 백으로, 예시를 대체하세요. 다섯 번째 매개변수입니다.
# 네 번째는 아닙니다.
# x=60, y=70 - 이 가방 내부의 공간, z=0. 이는 지도상의 캐릭터 좌표가 아닙니다.
# 호출되면 소스에서 적절한 샘플을 수동으로 끌어서 놓습니다. 서버가 거부하는 경우
# 배치가 완료되면 추가 요청이 종료됩니다.

SUB StockAtPosition()
    VAR itemType = '0x0EED'
    VAR vendorBag = '0x40005678'
    UO.MassPriceMove(350, 10, itemType, 1000, vendorBag, 60, 70, 0)
END SUB
```

**매개변수 및 실행 설명:**

- delay=350 ms; quantity=10 전체 items; type=itemType=0x0EED; 각 풀 스택에 대해 price=1000입니다.
- destination=vendorBag - 공급업체의 실제 ID 백으로, 예시를 대체하세요. 이것은 네 번째 매개변수가 아닌 다섯 번째 매개변수입니다.
- x=60, y=70 - 이 가방 내부의 공간, z=0. 이는 지도상의 캐릭터 좌표가 아닙니다.
- 호출되면 소스에서 적절한 샘플을 수동으로 끌어서 놓습니다. 서버가 배치를 거부하면 추가 요청이 중지됩니다.

### 대기열 취소 및 보류 중인 가격 응답

```vb
# 대기열 취소 및 보류 중인 가격 응답
#
# 재고 자동 가격 책정을 통해 하나의 TYPE 품목 대량 이전 가능
# 당신의 공급 업체. 소스는 첫 번째 수동 전송에 의해 결정됩니다. 각 스택은 완전히 전송됩니다.
# 하나의 item로 간주됩니다. 가격을 요청한 후 고객이 응답한 다음 계속합니다.
# 대기열.
#
# Unit: 값이 없습니다. Activate MassPriceMove에는 수동 샘플 대기가 포함됩니다. 다음에 대한 메시지
# 전송 및 가격은 전송된 요청을 의미하며 서버의 수락을 보장하지는 않습니다.

# 인수가 없으면 이 명령은 공유 대량 전송 큐를 끄고 보류 중인 큐를 지웁니다.
# 가격반응.
# 서버에서 이미 수락한 가격과 전송은 롤백되지 않습니다. 다른 절차를 중지하려면
# 별도로 포함된 AllPrice는 UO.TerminateAll()를 사용하세요.

SUB StopVendorTransfer()
    UO.MassPriceMove()
END SUB
```

**매개변수 및 실행 설명:**

- 인수가 없으면 이 명령은 일반 대량 전송 대기열을 끄고 보류 중인 가격 응답을 지웁니다.
- 서버에서 이미 수락한 가격과 전송은 롤백되지 않습니다. 다른 프로시저를 중지하고 AllPrice를 별도로 활성화하려면 UO.TerminateAll()를 사용합니다.

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-MassPriceMove) · [en](API-UO-MassPriceMove-en) · [uk](API-UO-MassPriceMove-uk) · [de](API-UO-MassPriceMove-de) · [fr](API-UO-MassPriceMove-fr) · [it](API-UO-MassPriceMove-it) · [es](API-UO-MassPriceMove-es) · [zh-tw](API-UO-MassPriceMove-zh-tw) · [ja](API-UO-MassPriceMove-ja) · [ko](API-UO-MassPriceMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
