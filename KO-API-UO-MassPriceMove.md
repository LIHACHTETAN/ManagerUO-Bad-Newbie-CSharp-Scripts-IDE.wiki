[Українська](API-UO-MassPriceMove) · [Русский](RU-API-UO-MassPriceMove) · [English](EN-API-UO-MassPriceMove) · [Deutsch](DE-API-UO-MassPriceMove) · [Français](FR-API-UO-MassPriceMove) · [Italiano](IT-API-UO-MassPriceMove) · [Español](ES-API-UO-MassPriceMove) · [繁體中文](ZH-TW-API-UO-MassPriceMove) · [日本語](JA-API-UO-MassPriceMove) · [한국어](KO-API-UO-MassPriceMove)

# UO.MassPriceMove

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.MassPriceMove();
void UO.MassPriceMove(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.MassPriceMove(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.MassPriceMove(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

공급업체 재고의 자동 가격 책정을 통해 하나의 TYPE 품목을 대량으로 이전할 수 있습니다. 소스는 첫 번째 수동 전송에 의해 결정됩니다. 각 스택은 완전히 전송되며 하나의 항목으로 간주됩니다. 가격을 요청한 후 클라이언트는 응답하고 그 후에야 대기열을 계속합니다.

## 매개변수

- `delay` — 첫 번째 매개변수는 전송 요청 간 지연 시간(밀리초)으로, 0부터 2147483647까지의 정수입니다. 350는 0,35초를 의미합니다. 0를 사용하면 게임 프레임당 다음 캐리가 하나만 전송됩니다. GrabDelay에는 지연이 추가되지 않습니다. 음수 값은 모드를 비활성화하고 대기열을 지웁니다. 끄려면 명확한 UO.MassPriceMove() 표기가 선호됩니다.
- `quantity` - 두 번째 매개변수는 첫 번째 수동 전송을 포함한 개별 항목(항목)의 총 한도입니다. 하나의 스택/스택은 내부 수량에 관계없이 하나의 품목으로 간주됩니다. 50는 최대 50 전체 스택 또는 50 단일 항목을 의미합니다. 스택은 이 제한으로 분할되지 않습니다. 0 - 모든 적합한 항목. 음수 값은 허용되지 않습니다.
- `type` - 세 번째 매개변수는 아이템 유형 코드(그래픽/유형), 정수 0..65535(예: 0x0EED 또는 금의 경우 "0x0EED" 문자열)입니다. 이것은 serial/ID도 아니고 이름 AddObject도 아닙니다. 0 첫 번째 수동 전송으로 유형을 결정합니다. 명시적 유형을 사용하면 다른 유형을 드래그해도 대기열이 활성화되지 않습니다. 모드는 적합한 항목을 계속해서 기다립니다.
- `price` — 네 번째 필수 매개변수는 표시된 각 전체 항목/스택에 대한 전체 가격 0..2147483647입니다. 0는 무료, 종료 없음을 의미합니다. 마이너스 가격은 거부됩니다.
- `destination` - 다섯 번째 선택 매개변수는 serial 또는 공급업체 인벤토리에 저장된 컨테이너 이름입니다. 없으면 수동 재설정에서 가져옵니다. 일반 배낭, 지상에 있는 상자, 목적지=0는 여기에서 벗어나 지상에서는 가격을 책정하는 것이 불가능합니다.
- `x` — 여섯 번째 매개변수는 공급업체 컨테이너 내부의 X입니다. 자동 배치의 경우 -1 또는 65535이고, 그렇지 않은 경우 0..65535입니다. Y 및 Z와 함께만 표시됩니다.
- `y` - 일곱 번째 매개변수 - 공급업체 컨테이너 내부 Y: -1/65535 자동 배치용, 그렇지 않은 경우 0..65535. X 및 Z와 함께만 표시됩니다.
- `z` — 여덟 번째 매개변수는 높이 -128..127이며, 컨테이너 내부는 일반적으로 0입니다. 명시적인 X/Y/Z가 없으면 지정된 대상과 함께 -1,-1,0가 사용됩니다. 수동으로 할당하면 재설정 위치가 적용됩니다.

## 반환값

void: 값이 없습니다. MassPriceMove를 활성화하면 수동 샘플 대기가 활성화됩니다. 전송 및 가격 메시지는 제출된 요청을 나타내지만 서버 승인을 보장하지는 않습니다.

## 동작

- 0, 4, 5 또는 8 인수가 포함된 양식입니다. 정확한 순서: 지연, 수량, type, 가격, 목적지, x, y, z. 부분 좌표 트리플은 지원되지 않습니다.
- 먼저 명령을 호출한 다음 해당 항목 전체를 선택하여 드래그합니다. 0를 입력하면 이를 기억합니다 TYPE; 명시적 유형은 다른 유형의 수동 래핑을 건너뜁니다. 소스는 항상 첫 번째로 적합한 항목에서 가져옵니다.
- 수량에는 첫 번째 수동 항목이 포함됩니다. 50는 스택의 50 유닛이 아니라 100의 50 전체 스택을 의미합니다. 0 - 적합한 모든 직선 개체. 색상은 필터링되지 않으며 중첩된 컨테이너는 확장되지 않습니다.
- ASCII/유니코드 및 10초 대기를 포함하여 AllPrice 가격 요청 인식 규칙이 적용됩니다. 일시 중지 지연 - 최소 간격: 느린 서버는 가격을 혼동하지 않도록 간격을 늘립니다.
- 일반 모드 AllPrice를 활성화할 필요가 없습니다. 이 작업의 가격은 AllPrice보다 우선합니다. 대기열 중에 가격을 변경하거나(AllPrice) 추가 항목을 수동으로 전송하는 것은 권장되지 않습니다. 알 수 없는 응답이나 서버 오류로 인해 대기열이 중단됩니다.
- MassPriceMove()는 현재 전송 대기열을 끄고 보류 중인 가격 응답을 취소합니다. 일반 AllPrice은 별도로 활성화된 경우 유지됩니다. TerminateAll()는 두 모드를 모두 끕니다. 이는 MassMove와 공통된 대기열입니다. 새 활성화가 이전 활성화를 대체합니다.
- 가격 요청이 인식되지 않으면 명령은 수동 입력을 위한 대화 상자를 종료하고 추가 전송을 중지합니다. 서버 장애, 사망, 맵 변경, 사용할 수 없는 아이템/컨테이너도 작동을 멈춥니다.
- 모드가 첫 번째 마우스 드래그를 기다리는 동안 동일한 명령을 올바르게 반복적으로 호출하면 대기가 꺼집니다. 비활성화 MassMove/MassPriceMove가 게임 창에 직접 나타납니다. 다음 호출은 모드를 다시 켭니다. 첫 번째 전송 후 인수 없는 형식을 사용하여 나머지 대기열을 중지합니다. 이미 전송된 요청은 롤백되지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 가격으로 50 스택을 이동하고 마우스로 유형을 결정 - 직접 스크립트

**매개변수와 실행 흐름:**

- 지연=350ms; 첫 번째 수동 항목을 포함하여 개별 항목의 수량=50; type=0는 TYPE 샘플을 기억합니다. 전체 품목당 가격=125.
- 목적지와 좌표가 누락되었습니다. 샘플을 공급업체의 인벤토리로 직접 드래그하세요.
- 원래 스택이 100인 경우 최대 50 전체 스택이 전송됩니다. 각각은 서버 요청 후 가격 125를 받습니다.

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```

### 2. 선택한 벤더 백에 알려진 유형의 모든 항목 - 스크립트 기능

**매개변수와 실행 흐름:**

- AddObject는 Vendor Bag을 선택하라는 메시지를 표시하고 Vendor_bag로 저장합니다. 이것이 ID 목적지입니다. type는 코드 0x0F7A로 유지됩니다.
- 지연=500, 수량=0 무제한, type=0x0F7A, 가격=250, 목적지=vendor_bag.
- X/Y/Z 누락: -1,-1,0. 대기열을 시작하려면 적절한 유형의 항목 하나를 수동으로 드래그합니다. 그것으로부터 원래의 가방이 결정됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddObject("vendor_bag");
    UO.MassPriceMove(500, 0, "0x0F7A", 250, "vendor_bag");
    UO.Print("Now drag one matching item from the source");
    return null;
}
```

### 3. 8개의 매개변수를 모두 지정하고 백 내부 위치 - 시나리오 클래스

**매개변수와 실행 흐름:**

- 지연=350ms; 수량=10 전체 품목; type=itemType=0x0EED; 가격=1000 각 풀 스택.
- 목적지=vendorBag는 공급업체 가방의 실제 ID입니다. 예를 바꾸세요. 이것은 네 번째 매개변수가 아닌 다섯 번째 매개변수입니다.
- x=60, y=70는 이 가방 안에 있는 곳이고, z=0입니다. 이는 지도상의 캐릭터 좌표가 아닙니다.
- 호출되면 소스에서 적절한 샘플을 수동으로 끌어서 놓습니다. 서버가 배치를 거부하면 추가 요청이 중지됩니다.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var itemType = "0x0EED";
        var vendorBag = "0x40005678";
        UO.MassPriceMove(350, 10, itemType, 1000, vendorBag, 60, 70, 0);
        return null;
    }
}
```

### 4. 대기열 취소 및 보류 중인 가격 응답 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없으면 이 명령은 일반 대량 전송 대기열을 끄고 보류 중인 가격 응답을 지웁니다.
- 서버에서 이미 수락한 가격과 전송은 롤백되지 않습니다. 다른 절차를 중지하고 AllPrice를 별도로 활성화하려면 UO.TerminateAll()를 사용하세요.

## Shop 목록 / 구매 및 판매 목록

[Shop 목록 / 매수 및 매도 목록](KO-Shop-Lists)

```csharp
UO.MassPriceMove();
```
