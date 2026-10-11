[Українська](API-UO-EmptyContainer) · [Русский](RU-API-UO-EmptyContainer) · [English](EN-API-UO-EmptyContainer) · [Deutsch](DE-API-UO-EmptyContainer) · [Français](FR-API-UO-EmptyContainer) · [Italiano](IT-API-UO-EmptyContainer) · [Español](ES-API-UO-EmptyContainer) · [繁體中文](ZH-TW-API-UO-EmptyContainer) · [日本語](JA-API-UO-EmptyContainer) · [한국어](KO-API-UO-EmptyContainer)

# UO.EmptyContainer

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.EmptyContainer(object? arg0);
int UO.EmptyContainer(object? arg0, object? arg1);
int UO.EmptyContainer(object? arg0, object? arg1, object? arg2);
```

상자, 가방, 시체 등의 직접적인 내용물을 모두 지정된 용기로 옮깁니다. 첫 번째 매개변수는 항상 밀리초 단위의 지연입니다. 소스가 지정되지 않으면 로컬 범위가 나타납니다. 소스 컨테이너를 선택합니다. 기본 목적지는 현재 캐릭터의 배낭입니다.

## 매개변수

- `delay` — 첫 번째 필수 매개변수: 전송 간 지연(밀리초). 예를 들어 350 - 0,35 초입니다. 정수 값이 사용됩니다. 부정적인 것은 0로 줄어듭니다. GrabDelay는 이 지연에 별도로 추가되지 않습니다. 다음 줄이 마지막 요청을 따라잡지 않도록 마지막 일시 중지가 저장됩니다.
- `source` — 두 번째 선택적 매개변수: 소스 컨테이너의 serial, 숫자/16진수 문자열 또는 저장된 개체 이름. lastobject, lastcontainer, lasttarget, lastcorpse, backpack/my가 지원됩니다. 매개변수가 없거나 0와 같으면 십자선이 나타납니다. 컨테이너 아이템이나 시체를 선택하세요. Esc는 작업을 취소합니다.
- `destination` - 세 번째 선택적 매개변수는 serial 또는 대상 컨테이너의 저장된 이름입니다. backpack/self/my 캐릭터의 배낭을 선택하세요. receiving/catchbag 설치된 SetCatchBag 컨테이너(또는 설치되지 않은 경우 배낭)를 선택합니다. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus는 액세스 가능한 컨테이너로 확인되는 경우 유효합니다. 알 수 없거나 설정되지 않은 별칭으로 인해 오류가 발생합니다. 매개변수가 지정되지 않으면 배낭이 사용됩니다. receiving 컨테이너 설정은 이 선택을 변경하지 않습니다. 대상은 존재해야 하며 소스와 달라야 합니다. Ground/0는 여기서 유효한 대상 컨테이너가 아닙니다.

## 반환값

int: 1 소스가 비어 있지 않았고 선택한 각 직접 항목에 대해 전송 요청을 보낼 수 있는 경우; 0 소스가 비어 있거나, 범위가 취소되었거나, 대상이 올바르지 않거나, 다운로드 시간이 초과되었거나, 부분/전체 전송 실패가 발생한 경우입니다. 이는 클라이언트 요청의 결과이지 서버에서 비움을 확인했다는 보장은 없습니다.

## 동작

- 정확한 형식: EmptyContainer(지연), EmptyContainer(지연, 소스), EmptyContainer(지연, 소스, 대상). 표준 접두사를 사용하는 게임 채팅: ,emptycontainer 350; 스크립트에서: UO.EmptyContainer(350).
- 조준 시 명령은 선택, 취소 또는 비상 정지를 기다립니다. 클라이언트는 계속해서 이미지와 네트워크를 업데이트합니다. Esc는 캐리를 보내지 않고 이전 개체를 사용하지 않으며 0를 반환합니다. 다른 조준경이 이 선택 사항을 대체하는 경우 작업도 취소됩니다.
- 콘텐츠가 아직 다운로드되지 않은 경우 클라이언트는 소스를 열고 서버가 응답할 때까지 3000 ms까지 기다립니다. 클라이언트에서 숨겨진 콘텐츠는 서버 데이터를 얻지 않으면 전송할 수 없습니다. 접근할 수 없거나 상자가 너무 멀거나 서버가 금지되면 다른 상자를 선택하는 대신 실패하게 됩니다.
- 데이터를 받은 후 직접 항목 목록이 생성됩니다. 각 스택은 한 번에 하나의 캡처 및 재설정 요청을 통해 전체적으로 마이그레이션됩니다. 동봉된 가방은 완전히 휴대됩니다. 그 내용은 별도로 검색되지 않습니다. 나중에 추가된 새 항목은 현재 목록에 포함되지 않습니다.
- 각 요청 전에 해당 항목이 원래 컨테이너에 아직 있는지 다시 확인합니다. 컨테이너 자체 또는 자체 하위 컨테이너를 중첩할 수 없습니다. 커서가 다른 항목에 의해 점유되어 있는 경우 명령은 사용자를 대신하여 커서를 재설정하지 않습니다.
- 누락된 목적지 컨테이너는 배낭으로 대체되지 않습니다. 1 결과는 서버가 모든 작업을 수락했다는 의미는 아닙니다. 필요한 경우 서버를 업데이트한 후 내용을 확인하세요. 비상 정지는 대기를 중단합니다. 이미 전송된 작업은 롤백되지 않습니다.
- 알 수 없는 저장된 이름이나 잘못된 인수 형식으로 인해 0 반환이 아닌 API 오류가 발생합니다. 이를 유효한 serial 누락 개체와 구별하세요. 이에 대해 작업은 0를 반환합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 조준경이 있는 상자나 시체를 선택하고 배낭으로 옮깁니다. - 직접 스크립트

**매개변수와 실행 흐름:**

- 유일한 매개변수인 Delay=350는 간격 350 ms를 지정합니다. 소스가 누락되어 십자선이 나타납니다.
- 목적지도 누락되었습니다. 내용물이 캐릭터의 배낭으로 이동합니다. 그 안에 있는 하나의 항목이 아니라 용기/시체 자체를 선택하십시오.
- 전송된 내용은 1 또는 0을 수신합니다. 0의 의미는 취소, 공허함, 실패를 결합합니다. 자세한 내용은 잡지를 참조하세요.

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 유명한 가슴부터 스코프 없는 백팩까지 - 스크립트 기능

**매개변수와 실행 흐름:**

- 지연=350; 소스는 가슴의 실제 serial입니다. 대략적인 ID를 귀하의 것으로 바꾸세요. 광경은 나타나지 않습니다.
- 세 번째 매개변수는 지정되지 않았으므로 대상=backpack입니다. 모든 종류의 직접 아이템과 풀 스택이 이월에 포함됩니다.
- Print에는 항목 수나 서버의 확인이 아닌 클라이언트의 제출 결과가 표시됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var source = "0x40001234";
    var sent = UO.EmptyContainer(350, source);
    UO.Print("Client request result: " + Convert.ToString(sent));
    return null;
}
```

### 3. 선택한 두 컨테이너 사이 - 스크립트 클래스

**매개변수와 실행 흐름:**

- AddObject 매개변수가 하나 있으면 개체를 선택하라는 메시지가 표시되고 해당 이름이 저장됩니다. 두 가지 선택이 순차적으로 이루어집니다.
- 유 EmptyContainer delay=350; 소스=source_bag; 목적지=destination_bag. 세 번째 매개변수는 배낭 대신 특정 가방을 지정합니다.
- 이름은 다른 컨테이너를 참조해야 합니다. 취소된 AddObject는 이름의 이전 의미를 제거하므로 이전 가방이 실수로 사용되는 일이 없습니다.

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
        UO.Print("Select source");
        UO.AddObject("source_bag");
        UO.Print("Select destination");
        UO.AddObject("destination_bag");
        var sent = UO.EmptyContainer(350, "source_bag", "destination_bag");
        UO.Print("Client request result: " + Convert.ToString(sent));
        return null;
    }
}
```

### 4. 마지막으로 열린 컨테이너부터 특정 상자까지 - 직접 스크립트

**매개변수와 실행 흐름:**

- Delay=500 — 0.5초 간격. source=lastcontainer - 이 클라이언트에서 서버가 연 마지막 컨테이너입니다.
- 목적지 - 가슴의 명시적인 ID; 예를 교체하십시오. lastcontainer 및 lastobject는 마지막으로 열린 컨테이너와 마지막으로 사용된 개체라는 의미가 다릅니다.
- 시작하기 전에 마지막으로 열어본 소스가 필요한 소스인지 확인하세요. 캐리는 중첩된 백을 재귀적으로 열지 않습니다.

```csharp
var destination = "0x40005678";
UO.EmptyContainer(500, "lastcontainer", destination);
```

### 5. 소스를 눈으로 선택하고 목적지를 미리 지정 - 스크립트 기능

**매개변수와 실행 흐름:**

- 지연=350; source=0는 세 번째 매개변수를 전달하는 기능을 유지하면서 구체적으로 범위를 호출합니다.
- 목적지=저장소는 이전에 저장된 상자를 가리킵니다. 소스를 선택하면 콘텐츠가 해당 소스로 전송됩니다.
- Esc는 래핑 없이 sent=0를 반환합니다. 스토리지를 알 수 없거나 존재하지 않는 경우 다른 컨테이너가 자동으로 선택되지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddObject("storage", "0x40005678");
    var sent = UO.EmptyContainer(350, 0, "storage");
    return null;
}
```
