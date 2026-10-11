[Українська](API-UO-SetReceivingContainer) · [Русский](RU-API-UO-SetReceivingContainer) · [English](EN-API-UO-SetReceivingContainer) · [Deutsch](DE-API-UO-SetReceivingContainer) · [Français](FR-API-UO-SetReceivingContainer) · [Italiano](IT-API-UO-SetReceivingContainer) · [Español](ES-API-UO-SetReceivingContainer) · [繁體中文](ZH-TW-API-UO-SetReceivingContainer) · [日本語](JA-API-UO-SetReceivingContainer) · [한국어](KO-API-UO-SetReceivingContainer)

# UO.SetReceivingContainer

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.SetReceivingContainer();
void UO.SetReceivingContainer(object? arg0);
```

향후 Grab에 대한 수신 컨테이너를 지정합니다.

## 매개변수

- `id` - 선택사항 serial/별칭. "my"/"backpack" - 현재 배낭. 긍정 ID은 존재 확인 없이 유지됩니다. 0/negative/no 인수는 설정을 지웁니다.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- 특수한 my/backpack를 제외하고 문자열은 GetObject로 확인됩니다. Bridge.SetReceivingContainer는 State.ReceivingContainer를 할당합니다. 이 호출로는 항목이 전송되지 않습니다.
- 클리어 후 Grab는 명시적인 목적 없이 배낭을 사용합니다. 긍정적인 ID 자체만으로는 컨테이너가 로드되었거나 서버에 액세스할 수 있음을 확인하지 않습니다.
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 향후 Grab에 대한 수신 컨테이너를 지정합니다.

```csharp
UO.SetReceivingContainer("backpack");
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 특수한 my/backpack를 제외하고 문자열은 GetObject로 확인됩니다. Bridge.SetReceivingContainer는 State.ReceivingContainer를 할당합니다. 이 호출로는 항목이 전송되지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetReceivingContainer();
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 클리어 후 Grab는 명시적인 목적 없이 배낭을 사용합니다. 긍정적인 ID 자체만으로는 컨테이너가 로드되었거나 서버에 액세스할 수 있음을 확인하지 않습니다.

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
        var bag = UO.GetSerial("lastcontainer");
        if (Truth(UO.IsContainer(bag)))
        {
            UO.SetReceivingContainer(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
