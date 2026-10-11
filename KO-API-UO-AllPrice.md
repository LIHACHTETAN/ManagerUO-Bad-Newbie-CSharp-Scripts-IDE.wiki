[Українська](API-UO-AllPrice) · [Русский](RU-API-UO-AllPrice) · [English](EN-API-UO-AllPrice) · [Deutsch](DE-API-UO-AllPrice) · [Français](FR-API-UO-AllPrice) · [Italiano](IT-API-UO-AllPrice) · [Español](ES-API-UO-AllPrice) · [繁體中文](ZH-TW-API-UO-AllPrice) · [日本語](JA-API-UO-AllPrice) · [한국어](KO-API-UO-AllPrice)

# UO.AllPrice

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.AllPrice();
void UO.AllPrice(object? arg0);
void UO.AllPrice(object? arg0, object? arg1);
```

공급업체의 인벤토리에 품목을 배치한 후 자동 가격 입력을 활성화합니다. 팀은 아이템 자체를 가지고 다니지 않습니다. 먼저 모드를 켠 다음 항목을 드래그하세요. 가격은 해당 서버 요청 후에만 전송됩니다. 두 번째 매개변수는 항목의 TYPE를 필터링합니다.

## 매개변수

- `price` — 첫 번째 매개변수는 0부터 2147483647까지 노출된 전체 아이템/스택의 전체 가격입니다. 125는 가격 125를 의미합니다. 0 - 확실히 가격이 0입니다(서버에서 허용하는 경우 무료). 종료되지 않습니다. 음수 값은 모드를 끕니다. 인수가 없는 UO.AllPrice()을 권장합니다.
- `type` — 두 번째 선택 매개변수는 TYPE/Graphic(0부터 65535까지), 숫자 또는 16진수 문자열(예: 0x0EED)입니다. 0 또는 부재 - 모든 유형. 품목 일련번호 및 개체 이름이 적절하지 않습니다. 색상이 필터링되지 않습니다.

## 반환값

void: 값이 없습니다. 활성화 AllPrice는 활성화를 보고합니다. 전송된 가격 라인은 서버에서 확인한 가격을 수락한 것이 아니라 응답이 전송되었음을 나타냅니다.

## 동작

- 모드는 꺼질 때까지 후속 전송에 적용됩니다. 포함/이전 전에 이미 보류 중인 가격 요청은 자동으로 채워지지 않습니다. 공급업체/매장 이름 변경 요청에 응답하지 않습니다.
- 컨테이너가 클라이언트에 알려진 다른 문자/NPC에 속해야 합니다. 판매자 관리 권한과 가격 수용 여부는 서버에서 확인합니다. 캐릭터의 일반 배낭, 지상의 상자, 대지는 자동 가격을 받지 않습니다.
- 표준 공급업체의 경우 cliloc 1043303 가격 요청은 고객의 언어에 관계없이 인식됩니다. 가격 입력, 가격 입력, 가격 입력, 가격 입력 또는 가격 입력으로 시작하는 시스템 텍스트 프롬프트도 지원됩니다. 수동 응답을 위해 알 수 없는 초대가 남아 있습니다.
- ASCII 및 유니코드 서버 쿼리가 지원됩니다. 10초 이내에 초대장이 도착하지 않으면 지연된 답변이 취소됩니다. 대량 전송 중에는 대기열도 중지됩니다. 이미 보낸 답장은 회수되지 않습니다.
- 다른 TYPE 품목은 가격을 받지 않습니다. MassMove이 활성화된 경우 다음 제출은 가격 요청이 처리될 때까지 기다립니다. 알 수 없거나 부적절한 요청은 항목이 섞이는 것을 방지하기 위해 대기열을 중지합니다.
- AllPrice()는 보류 가격을 지우고 모드를 끕니다. TerminateAll(), 종료, 사망, 카드 변경 시에도 자동 가격이 재설정됩니다. 이 명령은 이미 나열된 제품의 가격을 변경하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 모든 유형의 후속 항목에 대한 단일 가격 - 직접 스크립트

**매개변수와 실행 흐름:**

- 가격=125 — 각 품목의 전체 가격. type 없음: 모든 유형이 적합합니다.
- 출시 후 공급업체의 인벤토리에 항목을 수동으로 추가하세요. 고객은 가격 요청에 125로 응답합니다. 각 후속 품목은 꺼질 때까지 동일한 가격을 받습니다.
- Print 동작만 기억합니다. 이 절차 자체는 아무것도 전송하지 않습니다.

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

### 2. 특정 유형에 대해서만 자동 가격 - 스크립트 기능

**매개변수와 실행 흐름:**

- salePrice는 가격=250로 전송됩니다. itemType은 별도의 상품의 serial가 아닌 type=0x0F7A로 전송됩니다.
- 가격 250은 표시되는 전체 스택을 나타냅니다. 이 명령은 가격에 그 안에 포함된 단위 수를 곱하지 않습니다.
- 다른 유형은 자동 응답 없이 유지됩니다. 이러한 경우 가격을 수동으로 입력하거나 다른 필터를 사용하여 AllPrice를 포함하세요.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var itemType = "0x0F7A";
    var salePrice = 250;
    UO.AllPrice(salePrice, itemType);
    return null;
}
```

### 3. 무료로 항목을 명시적으로 노출 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 가격=0 — 0 문자열을 서버에 가격으로 보냅니다. 이것은 대화를 취소하거나 종료하는 것이 아닙니다.
- type=0x0F7A는 무료 가격을 이 유형으로 제한합니다. 무료 판매의 동작은 서버 규칙에 따라 다릅니다.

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
        UO.AllPrice(0, "0x0F7A");
        return null;
    }
}
```

### 4. 자동 가격 책정 비활성화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수 없음: 모드가 꺼지고 보류 중인 응답이 삭제됩니다.
- 서버가 이미 설정한 가격은 변경되지 않습니다. 사용자는 다음 가격 요청을 직접 작성합니다.

## Shop 목록 / 구매 및 판매 목록

[Shop 목록 / 매수 및 매도 목록](KO-Shop-Lists)

```csharp
UO.AllPrice();
```
