[Українська](API-UO-Grab) · [Русский](RU-API-UO-Grab) · [English](EN-API-UO-Grab) · [Deutsch](DE-API-UO-Grab) · [Français](FR-API-UO-Grab) · [Italiano](IT-API-UO-Grab) · [Español](ES-API-UO-Grab) · [繁體中文](ZH-TW-API-UO-Grab) · [日本語](JA-API-UO-Grab) · [한국어](KO-API-UO-Grab)

# UO.Grab

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.Grab();
int UO.Grab(object? arg0);
int UO.Grab(object? arg0, object? arg1);
int UO.Grab(object? arg0, object? arg1, object? arg2);
int UO.Grab(object? arg0, object? arg1, object? arg2, object? arg3);
```

지정된/수신 컨테이너로 항목을 전송하거나 항목 선택을 엽니다.

## 매개변수

- `id` — 항목의 일련번호/별칭입니다. 인수가 없으면 대화형 선택이 시작됩니다. 정확히 하나의 인수로 1 이 항목의 단위가 사용됩니다.
- `item` — 항목의 일련번호/별칭입니다. 인수가 없으면 대화형 선택이 시작됩니다. 정확히 하나의 인수로 1 이 항목의 단위가 사용됩니다.
- `ObjID` — 항목의 일련번호/별칭입니다. 인수가 없으면 대화형 선택이 시작됩니다. 정확히 하나의 인수로 1 이 항목의 단위가 사용됩니다.
- `amount` - 양식 2..4 - 첫 번째 인수로 수량, 그다음 항목. 0는 MoveItem 규칙에 따른 전체 스택을 의미합니다. Grab(item) 형식으로 순서를 변경하지 마세요.
- `Count` - 양식 2..4 - 첫 번째 인수로 수량, 그다음 항목. 0는 MoveItem 규칙에 따른 전체 스택을 의미합니다. Grab(item) 형식으로 순서를 변경하지 마세요.
- `container` - 양식 3/4에만 해당: 명시적 할당. 그것이 없으면 상태.ReceivingContainer, >0이면, 그렇지 않으면 backpack입니다. 목적지의 self/my/backpack 선은 배낭을 의미합니다. ground - 지상.
- `timeout` - 4 형식만, 밀리초입니다. 확인을 기다리는 동안 CompactMoveItem로 전송되었습니다. 좌표 ground는 self, 컨테이너 - 0xFFFF/0xFFFF/0에서 가져옵니다.

## 반환값

숫자 플래그 int: 1 — 대화형 선택이 허용되거나 선택한 양식에 따라 전송이 허용/확인됩니다. 0 - 실패/적합한 항목 없음. 인수가 없다는 결과가 항목이 이미 전송되었음을 의미하지는 않습니다.

## 동작

- CompactGrab는 Grab(항목)=1 단위의 역사적 형태를 유지합니다. 시간 초과가 없는 양식은 확인 대기를 강제하지 않고 CompactMoveItem를 사용합니다. 시간 초과가 있는 양식은 UO.Wait=true를 지정합니다.
- 직렬 0은 즉시 0를 제공합니다. 해결되지 않은/부적절한 개체는 MoveItem를 통해 추가로 확인됩니다. 서버 규칙, 스택 양 및 현재 컨테이너가 결과에 영향을 미칩니다. 3/4개의 인수는 놓기 좌표가 아닙니다.
- amount<=0는 전체 스택을 요청합니다. 시간 초과가 있는 형식에서는 부정적인 일시 중지가 0가 되지만 최소한 하나의 로컬 확인이 수행됩니다. 수표 사이 UO.Wait(10). 부분 이전은 초기 수량 감소로 확정되며, 완전 이전은 과제 및 ground X/Y/Z에 대해 확정됩니다. 이는 ID 요청의 새로운 프로토콜 응답이 아니라 세계 상태를 관찰한 것입니다. 이미 적합한 상태는 즉시 1를 제공할 수 있습니다. 요청이 이미 전송되었더라도 시간 초과로 인해 0가 발생합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 지정된/수신 컨테이너로 항목을 전송하거나 항목 선택을 엽니다.

```csharp
var accepted = UO.Grab();
UO.Print(accepted);
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- CompactGrab는 Grab(항목)=1 단위의 역사적 형태를 유지합니다. 시간 초과가 없는 양식은 확인 대기를 강제하지 않고 CompactMoveItem를 사용합니다. 시간 초과가 있는 양식은 UO.Wait=true를 지정합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lastobject")))
    {
        UO.Print(UO.Grab("lastobject"));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 직렬 0은 즉시 0를 제공합니다. 해결되지 않은/부적절한 개체는 MoveItem를 통해 추가로 확인됩니다. 서버 규칙, 스택 양 및 현재 컨테이너가 결과에 영향을 미칩니다. 3/4개의 인수는 놓기 좌표가 아닙니다.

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
        if (Truth(UO.Exists("lastobject")))
        {
            UO.Print(UO.Grab(0, "lastobject", "backpack", 2000));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
