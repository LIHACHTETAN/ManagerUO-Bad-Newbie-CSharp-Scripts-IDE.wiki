[Українська](API-UO-MassMove) · [Русский](RU-API-UO-MassMove) · [English](EN-API-UO-MassMove) · [Deutsch](DE-API-UO-MassMove) · [Français](FR-API-UO-MassMove) · [Italiano](IT-API-UO-MassMove) · [Español](ES-API-UO-MassMove) · [繁體中文](ZH-TW-API-UO-MassMove) · [日本語](JA-API-UO-MassMove) · [한국어](KO-API-UO-MassMove)

# UO.MassMove

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.MassMove();
void UO.MassMove(object? arg0);
void UO.MassMove(object? arg0, object? arg1);
void UO.MassMove(object? arg0, object? arg1, object? arg2);
void UO.MassMove(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.MassMove(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

선택한 유형의 항목을 일회성으로 대량 전송할 수 있습니다. MassMove를 활성화한 후 마우스로 적절한 항목 하나를 드래그하면 소스 컨테이너가 결정됩니다. 동일한 소스에서 이 유형의 다른 항목이 자동으로 이어집니다. 세 번째 매개변수는 항목의 ID가 아닌 TYPE/Graphic입니다. 모든 양식에는 첫 번째 수동 전송을 기다리는 것이 포함됩니다. 명시적인 목적지는 어디로 갈지 지정합니다.

## 매개변수

- `delay` — 첫 번째 매개변수는 전송 요청 간 지연 시간(밀리초)으로, 0부터 2147483647까지의 정수입니다. 350는 0,35초를 의미합니다. 0를 사용하면 게임 프레임당 다음 캐리가 하나만 전송됩니다. GrabDelay에는 지연이 추가되지 않습니다. 음수 값은 모드를 비활성화하고 대기열을 지웁니다. 끄려면 명확한 UO.MassMove() 표기가 선호됩니다.
- `quantity` - 두 번째 매개변수는 첫 번째 수동 전송을 포함한 개별 항목(항목)의 총 한도입니다. 하나의 스택/스택은 내부 수량에 관계없이 하나의 품목으로 간주됩니다. 50는 최대 50 전체 스택 또는 50 단일 항목을 의미합니다. 스택은 이 제한으로 분할되지 않습니다. 0 또는 매개변수 없음 - 모든 적합한 항목. 음수 값은 허용되지 않습니다.
- `type` - 세 번째 매개변수는 아이템 유형 코드(그래픽/유형), 정수 0..65535(예: 0x0EED 또는 금의 경우 "0x0EED" 문자열)입니다. 이것은 serial/ID도 아니고 이름 AddObject도 아닙니다. 0 유무에 따라 첫 번째 수동 전송으로 유형이 결정됩니다. 명시적 유형을 사용하면 다른 유형을 드래그해도 대기열이 활성화되지 않습니다. 모드는 적합한 항목을 계속해서 기다립니다.
- `destination` — 네 번째 매개변수가 목적입니다. 가슴 일련번호(숫자/16진수 문자열) 또는 저장된 이름 AddObject은 컨테이너를 선택합니다. X/Y는 창 안쪽에 있는 공간입니다. backpack, self 및 my 현재 캐릭터의 배낭을 선택하고 배낭 내부의 좌표도 선택합니다. ground 또는 0 토지 선택: X/Y/Z - 지도의 절대 위치, 세 가지 매개변수가 모두 필요합니다. lastcontainer — 마지막으로 열린 컨테이너; lastobject, lasttarget, lastcorpse, finditem, laststatus는 사용 가능한 컨테이너를 가리키는 경우 유효합니다. receiving 및 catchbag는 설치된 SetCatchBag 컨테이너를 선택하고, 설치되지 않은 경우 백팩을 선택합니다. self/my 여기서는 배낭을 의미하지만 GetX(self)는 캐릭터의 위치를 ​​읽습니다. 이름은 대소문자를 구분하지 않고 비교됩니다. 알 수 없거나 아직 설정되지 않은 이름은 항목을 땅에 떨어뜨리는 대신 오류를 발생시킵니다. 대상이 없으면 첫 번째 수동 재설정부터 위치가 기억됩니다. 샘플을 컨테이너 내부에 놓거나 바닥에 놓을 수 있습니다. 지구에게는 첫 번째 초기화의 세계 X/Y/Z가 기억됩니다.
- `x` — 다섯 번째 매개변수. 컨테이너의 경우 컨테이너 내부의 좌표입니다. -1 또는 65535는 자동 배치를 의미합니다. 토지의 경우 0부터 65535까지의 절대 지도 좌표입니다. X/Y/Z가 없는 양식의 경우 -1가 명시적 컨테이너에 사용됩니다.
- `y` — 여섯 번째 매개변수. 컨테이너의 경우 - 컨테이너 내부 좌표, 자동 배치의 경우 -1/65535; 지상의 경우 - 절대 지도 좌표 0..65535. 명시적 컨테이너에 좌표가 없는 양식의 경우 -1를 사용하세요.
- `z` — 일곱 번째 매개변수는 대상 높이, 정수 -128..127입니다. 컨테이너에는 일반적으로 0가 포함됩니다. 지상에 실제 높이를 나타냅니다. 짧은 형식에서는 높이와 X/Y가 수동 전송에서 가져옵니다.

## 반환값

void: 값이 없습니다. MassMove 활성화는 수동 환승 대기를 활성화한다는 의미입니다. 총계 행은 첫 번째 항목을 포함하여 요청이 전송된 개별 항목의 수를 보고합니다. 스택은 하나의 항목으로 간주됩니다. 결과는 서버의 각 요청 수락을 확인하지 않습니다.

## 동작

- 0, 1, 2, 3, 4 및 7 인수가 포함된 양식이 등록됩니다. X/Y/Z는 함께만 지정됩니다. 5, 6 또는 8 인수가 포함된 양식은 지원되지 않습니다. 주문: 지연, 수량, type, 목적지, x, y, z.
- BEFORE 마우스 캡처 모드를 활성화하십시오. 첫 번째 수동 전송은 하나의 항목으로 간주됩니다. 1000의 스택이 완전히 전송되고 한도 50에서 한 공간만 소비합니다. 활성화된 모드는 분할 대화 상자 없이 전체 스택을 사용합니다. 포함하기 전에 스택의 일부를 가져온 경우 전송이 거부됩니다. 해당 부분을 다시 넣고 다시 시작하십시오.
- 활성화 1회는 수동 전송 1회를 의미합니다. 샘플을 선택한 후 선택 모드가 꺼집니다. 나머지 대기열은 자동으로 처리됩니다. 다른 스크립트에서 MoveItem에 대한 일반적인 호출은 수동 샘플 선택으로 간주되지 않습니다.
- 그래픽 유형이 비교됩니다. 이 명령에서는 색상이 필터링되지 않습니다. 소스 컨테이너의 직접 콘텐츠만 처리됩니다. 동봉된 가방은 열리지 않습니다. 대기열이 생성된 후에 나타나는 새 항목은 대기열에 추가되지 않습니다. 샘플이 바닥에 놓여 있는 경우 캡처 반경 내에서 동일한 유형의 로드된 물체가 고려됩니다.
- 수량은 요청의 상한선입니다. 이 명령은 서버에서 거부한 전송을 자동으로 재시도하지 않습니다. 서버 장애, 목적지 이용 불가, 캐릭터 사망, 다음 아이템 획득 불가 등의 경우 작업이 종료됩니다. 커서가 사용 중이면 대기열은 사용 가능해질 때까지 최대 5초까지 기다립니다.
- UO.MassMove() 모드를 끄고 남은 대기열을 취소합니다. UO.TerminateAll() 및 캐릭터 탈퇴도 취소됩니다. 이미 전송된 요청은 취소로 인해 롤백되지 않습니다. 큐는 명령이 반환된 후 클라이언트에 의해 실행됩니다. 스크립트의 다음 줄은 서버가 이미 전송을 완료했음을 의미하지 않습니다.
- 다양한 유형의 콘텐츠를 완전히 이전하려면 EmptyContainer를 사용하세요. 특정 품목 하나를 운반하려면 - MoveItem. 8개의 인수 source, type, color, Destination, x, y, z, Delay는 MassMove가 아니라 MoveItems를 참조합니다.
- 모드가 첫 번째 마우스 드래그를 기다리는 동안 동일한 명령을 올바르게 반복적으로 호출하면 대기가 꺼집니다. 비활성화 MassMove/MassPriceMove가 게임 창에 직접 나타납니다. 다음 호출은 모드를 다시 켭니다. 첫 번째 전송 후 인수 없는 형식을 사용하여 나머지 대기열을 중지합니다. 이미 전송된 요청은 롤백되지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 수 제한 없이 마우스 전송 활성화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 지연=350: 다음 요청은 최소 350 ms만큼 분리됩니다. 수량=0: 상한 사용자 제한이 없습니다.
- type, 목적지 및 X/Y/Z는 전송되지 않습니다. MassMove를 활성화한 후 샘플을 가방에서 상자로 드래그하세요. 유형과 소스는 샘플에서 가져오고 대상은 드롭 위치에서 가져옵니다.
- 샘플이 금인 경우 동일한 원래 용기에 로드된 금 더미가 이동됩니다. 다른 유형의 항목은 그대로 유지됩니다. Print는 후속 직접 조치만 설명합니다.

```csharp
UO.MassMove(350, 0);
UO.Print("Drag one sample item to the destination container");
```

### 2. 100에서 50 전체 스택 전송 - 스크립트 기능

**매개변수와 실행 흐름:**

- 지연은 350 ms로 설정됩니다. 총계는 두 번째 수량 매개변수로 전달되고 전체 연산 50을 개별 항목으로 제한합니다.
- 소스에 동일한 유형의 100 스택이 포함된 경우 50 전체 스택이 전송됩니다(첫 번째 수동 스택과 다른 스택 49). 각 스택에는 서로 다른 양이 포함될 수 있습니다. 카운터에는 영향을 미치지 않습니다. 단품인 경우 50 단품으로 이전됩니다.
- 다른 옵션은 없습니다. 첫 번째 캡처 및 할당은 호출 후 마우스로 선택됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var delay = 350;
    var total = 50;
    UO.MassMove(delay, total);
    return null;
}
```

### 3. 금 종류 선택 및 상자 미리 세팅 - 시나리오 수업

**매개변수와 실행 흐름:**

- goldType - TYPE 골드, ID 별도의 스택이 아닙니다. AddObject는 가슴의 serial를 가슴에 저장합니다. 0x40005678를 ID로 바꾸세요.
- 지연=350 ms, 수량=50 개별 품목, type=0x0EED, 목적지=가슴. 한도에는 첫 번째 더미가 포함되며 49 이하입니다. 모든 것.
- x=-1 및 y=-1는 가슴에 자동 배치를 설정합니다(z=0). 이는 모두 7개의 매개변수입니다.
- 금을 수동으로 드래그하면 대기열이 시작됩니다. 그의 원래 가방이 소스가 될 것입니다. 명시적인 상자가 마우스 재설정 위치를 대체합니다. 다른 유형의 항목은 대기열을 시작하지 않습니다.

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
        var goldType = "0x0EED";
        UO.AddObject("chest", "0x40005678");
        UO.MassMove(350, 50, goldType, "chest", -1, -1, 0);
        UO.Print("Now drag one gold stack from the source bag");
        return null;
    }
}
```

### 4. 마우스로 샘플을 선택하되 사전에 기반을 설정 - 직접 스크립트

**매개변수와 실행 흐름:**

- 지연=350 ms, 수량=0 — 모든 적합한 항목. type=0는 향후 수동 전송에서 유형을 가져옵니다.
- 목적지=0는 토지를 의미하므로 전체 삼중 x,y,z가 제공됩니다. GetX/GetY/GetZ 여기서는 캐릭터의 현재 위치를 반환합니다.
- 호출 후 마우스로 샘플을 집어서 떨어뜨립니다. 이 명령은 마우스가 컨테이너 위에 있더라도 해당 항목과 일치하는 다른 항목을 지정된 좌표로 보냅니다. 서버는 토지의 가용성을 확인합니다.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
UO.MassMove(350, 0, 0, 0, x, y, z);
```

### 5. 알려진 유형의 항목을 최대 10개까지 배낭으로 이동 - 스크립트 기능

**매개변수와 실행 흐름:**

- Delay=500 — 0.5초; 수량=10 - 전체 작업에 대한 10개의 개별 항목/스택.
- type=0x0F7A — 항목의 그래픽 유형. 귀하의 유형을 표시해 주십시오. 0x40001234 형식의 일련번호는 여기에 허용되지 않습니다.
- 목적지=backpack — 캐릭터의 배낭. 좌표는 전송되지 않으므로 그 내부에는 x=-1, y=-1, z=0가 사용됩니다.
- 소스는 먼저 적절한 항목을 수동으로 전송하여 선택됩니다. 소스가 이미 배낭인 경우 유용하게 휴대할 수 있는 다른 소스 가방을 선택하세요.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MassMove(500, 10, "0x0F7A", "backpack");
    UO.Print("Drag one matching item from the source chest");
    return null;
}
```

### 6. 이미 놓여 있는 아이템을 기준으로 상자 안의 장소를 선택하세요 - 시나리오 클래스

**매개변수와 실행 흐름:**

- 먼저, 가슴의 원하는 위치에 항목을 수동으로 배치합니다. 첫 번째 AddObject는 가슴 자체를 선택하고 이를 가슴에 ID 저장합니다. 두 번째는 그 안에 있는 항목을 선택하고 position_sample에 ID를 저장합니다.
- 컨테이너 내부 항목의 GetX/GetY는 해당 컨테이너 내부의 좌표를 반환합니다. 가슴 창이 화면에서 어디에 위치하는지에 따라 달라지지 않습니다.
- 지연=350 ms, 수량=50 정수 항목, type=0 소스에서 향후 수동 전송에 의해 결정됨, 대상=chest.
- x와 y는 가슴 내부의 선택된 위치를 정의하며, 마지막 z=0입니다. position_sample 객체는 좌표를 읽는 역할만 합니다. 마이그레이션되는 소스와 유형은 후속 수동 마이그레이션에 의해 결정됩니다.
- 배낭의 경우 가슴을 backpack 또는 self로 바꾸세요. 육지의 경우 캐릭터의 현재 위치에 대한 인수 없이 ground 및 UO.GetX(), UO.GetY(), UO.GetZ()와 같은 지도 좌표를 사용합니다.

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
        UO.Print("Select the destination chest");
        UO.AddObject("chest");
        UO.Print("Select an item already at the desired position inside that chest");
        UO.AddObject("position_sample");
        var x = UO.GetX("position_sample");
        var y = UO.GetY("position_sample");
        UO.MassMove(350, 50, 0, "chest", x, y, 0);
        UO.Print("Drag one source item to start the transfer");
        return null;
    }
}
```

### 7. 가슴에서 땅바닥까지: 마우스로 장소 선택 - 직접 스크립트

**매개변수와 실행 흐름:**

- 지연=350 — 후속 요청 사이에 최소 350ms가 걸립니다. 수량=50 - 샘플을 포함하여 최대 50 개별 항목/전체 스택; 이는 동일한 스택의 50 장치가 아닙니다.
- MassMove를 활성화한 후 열린 상자에서 아이템을 집어 마우스로 바닥에 놓습니다. 그 유형과 원래 가슴은 패턴에 따라 결정됩니다. 세계 X/Y/Z 목적지는 이 재설정 위치에 기억됩니다.
- 이 상자에서 로드된 동일한 유형의 나머지 아이템은 지상의 동일한 지점으로 보내집니다. 중첩된 가방 및 기타 유형의 내용물은 영향을 받지 않습니다. 일치하는 모든 항목에 대해 50를 0로 바꿉니다.
- MassMove에는 반환 값이 없습니다. 모드가 활성화된 후 절차가 종료되고 대기열은 클라이언트에서 계속 작동합니다. 최종 메시지에는 서버 확인이 아닌 전송된 요청이 포함됩니다. 남은 대기열을 취소하려면 UO.MassMove()를 호출하세요.

```csharp
UO.MassMove(350, 50);
UO.Print("Drag one item from the chest onto the ground");
```
