[Українська](API-UO-UnsetReceivingContainer) · [Русский](RU-API-UO-UnsetReceivingContainer) · [English](EN-API-UO-UnsetReceivingContainer) · [Deutsch](DE-API-UO-UnsetReceivingContainer) · [Français](FR-API-UO-UnsetReceivingContainer) · [Italiano](IT-API-UO-UnsetReceivingContainer) · [Español](ES-API-UO-UnsetReceivingContainer) · [繁體中文](ZH-TW-API-UO-UnsetReceivingContainer) · [日本語](JA-API-UO-UnsetReceivingContainer) · [한국어](KO-API-UO-UnsetReceivingContainer)

# UO.UnsetReceivingContainer

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.UnsetReceivingContainer();
```

저장된 수신 컨테이너를 지웁니다.

## 매개변수

매개변수가 없습니다.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- UnsetReceivingContainer는 ReceivingContainer=0을 할당합니다. 이어지는 Grab에서는 명시적인 목적 없이 배낭을 사용합니다. 항목이 전송되지 않습니다.
- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 저장된 수신 컨테이너를 지웁니다.

```csharp
UO.UnsetReceivingContainer();
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- UnsetReceivingContainer는 ReceivingContainer=0을 할당합니다. 이어지는 Grab에서는 명시적인 목적 없이 배낭을 사용합니다. 항목이 전송되지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetReceivingContainer("backpack");
    UO.UnsetReceivingContainer();
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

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
        UO.UnsetReceivingContainer();
        UO.Print(UO.Backpack());
        return null;
    }
}
```
