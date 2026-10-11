[Українська](API-UO-ClearChatUserIgnore) · [Русский](RU-API-UO-ClearChatUserIgnore) · [English](EN-API-UO-ClearChatUserIgnore) · [Deutsch](DE-API-UO-ClearChatUserIgnore) · [Français](FR-API-UO-ClearChatUserIgnore) · [Italiano](IT-API-UO-ClearChatUserIgnore) · [Español](ES-API-UO-ClearChatUserIgnore) · [繁體中文](ZH-TW-API-UO-ClearChatUserIgnore) · [日本語](JA-API-UO-ClearChatUserIgnore) · [한국어](KO-API-UO-ClearChatUserIgnore)

# UO.ClearChatUserIgnore

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.ClearChatUserIgnore();
```

대소문자를 구분하지 않는 모든 보낸 사람 이름 필터 JournalManager를 제거합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

void - 반환 값이 없습니다.

## 동작

- 필터를 제거해도 기록 항목이 삭제되거나 AddJournalIgnore 텍스트 필터가 취소되지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 상태 지우기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 대소문자를 구분하지 않는 모든 보낸 사람 이름 필터 JournalManager를 제거합니다.

```csharp
UO.ClearChatUserIgnore();
```

### 2. 설정 후 지우기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 공급업체를 대신하여 메시지 표시를 다시 활성화합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddChatUserIgnore("Vendor");
    UO.ClearChatUserIgnore();
    return null;
}
```

### 3. 재제거 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.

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
        UO.ClearChatUserIgnore();
        UO.ClearChatUserIgnore();
        return null;
    }
}
```
