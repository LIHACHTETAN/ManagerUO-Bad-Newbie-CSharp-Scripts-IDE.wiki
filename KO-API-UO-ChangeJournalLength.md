[Українська](API-UO-ChangeJournalLength) · [Русский](RU-API-UO-ChangeJournalLength) · [English](EN-API-UO-ChangeJournalLength) · [Deutsch](DE-API-UO-ChangeJournalLength) · [Français](FR-API-UO-ChangeJournalLength) · [Italiano](IT-API-UO-ChangeJournalLength) · [Español](ES-API-UO-ChangeJournalLength) · [繁體中文](ZH-TW-API-UO-ChangeJournalLength) · [日本語](JA-API-UO-ChangeJournalLength) · [한국어](KO-API-UO-ChangeJournalLength)

# UO.ChangeJournalLength

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.ChangeJournalLength(object? arg0);
```

유지되는 클라이언트 로그 기록 제한을 변경합니다.

## 매개변수

- `newLength` — int로 변환할 레코드 수. 런타임 제한은 1까지입니다. JournalManager 상수 위의 한계.MAX_JOURNAL_HISTORY_COUNT.

## 반환값

void - 반환 값이 없습니다.

## 동작

- 상태를 저장합니다.JournalLength, 그런 다음 SetJournalLength를 호출합니다. JournalManager는 가장 오래된 항목을 새로운 제한으로 제거하여 기존 기록을 줄입니다. 필터링된 항목과 로그 표시는 별도의 메커니즘입니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 100 레코드 기록 - 직접 스크립트

**매개변수와 실행 흐름:**

- 새로운 제한은 저장되는 레코드 수를 제한합니다.

```csharp
UO.ChangeJournalLength(100);
```

### 2. 최소 기록 - 스크립트 기능

**매개변수와 실행 흐름:**

- 제한이 줄어들면 오래된 항목이 삭제됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ChangeJournalLength(1);
    return null;
}
```

### 3. Null 입력 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 로그를 지우는 대신 0이 1로 정규화됩니다.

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
        UO.ChangeJournalLength(0);
        return null;
    }
}
```
