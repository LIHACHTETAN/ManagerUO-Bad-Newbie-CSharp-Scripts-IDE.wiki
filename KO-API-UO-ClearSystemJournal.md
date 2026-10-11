[Українська](API-UO-ClearSystemJournal) · [Русский](RU-API-UO-ClearSystemJournal) · [English](EN-API-UO-ClearSystemJournal) · [Deutsch](DE-API-UO-ClearSystemJournal) · [Français](FR-API-UO-ClearSystemJournal) · [Italiano](IT-API-UO-ClearSystemJournal) · [Español](ES-API-UO-ClearSystemJournal) · [繁體中文](ZH-TW-API-UO-ClearSystemJournal) · [日本語](JA-API-UO-ClearSystemJournal) · [한국어](KO-API-UO-ClearSystemJournal)

# UO.ClearSystemJournal

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.ClearSystemJournal();
```

작성자 이름이 System인 줄을 제거합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

void - 반환 값이 없습니다. 삭제된 행 수를 반환하지 않습니다. 적중 횟수 카운터와 현재 스크립트 선택이 재설정됩니다.

## 동작

- 공유 버퍼는 모든 스크립트에서 사용할 수 있습니다. 삭제된 줄은 더 이상 존재하지 않습니다. 이전에 다른 스크립트에 의해 저장된 스냅샷은 남아 있을 수 있지만 해당 인덱스는 -1가 됩니다.
- 시스템은 작성자 이름으로 인식되며 대소문자를 구분하지 않습니다. ClassicUO 일반 저널 필터입니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 선택한 로그 영역 지우기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 논쟁이 없습니다. 시스템 행만 제거됩니다.
- 마지막 검색 카운터는 0가 됩니다. Print는 삭제 후 새 행을 추가할 수 있습니다.

```csharp
UO.ClearSystemJournal();
var count = UO.LineCount();
UO.Print("Search matches after clear: " + Convert.ToString(count));
```

### 2. 대기 전 지우기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 타임스탬프가 저장되기 전에 지워집니다. 1000 - 밀리초 단위로 대기가 제한됩니다.
- 일반적으로 타임스탬프는 오래된 메시지를 제외하는 데 충분합니다. 정리는 다른 스크립트에도 영향을 미칩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearSystemJournal();
    var started = Now();
    var found = UO.WaitJournalLine(started, "notice", 1000);
    UO.Print(Convert.ToString(found));
    return null;
}
```

### 3. 선택한 항목 재설정 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 현재 스크립트 index=-1를 통해 정리한 후, 버퍼의 일부만 삭제된 경우에도 마찬가지입니다.
- 텍스트 변수는 이전에 읽은 복사본을 저장하며 GetFoundedText는 이미 지워졌습니다.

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
        var text = UO.Journal(0);
        UO.ClearSystemJournal();
        var index = UO.LineIndex();
        UO.Print(Convert.ToString(index));
        return null;
    }
}
```
