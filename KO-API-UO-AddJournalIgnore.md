[Українська](API-UO-AddJournalIgnore) · [Русский](RU-API-UO-AddJournalIgnore) · [English](EN-API-UO-AddJournalIgnore) · [Deutsch](DE-API-UO-AddJournalIgnore) · [Français](FR-API-UO-AddJournalIgnore) · [Italiano](IT-API-UO-AddJournalIgnore) · [Español](ES-API-UO-AddJournalIgnore) · [繁體中文](ZH-TW-API-UO-AddJournalIgnore) · [日本語](JA-API-UO-AddJournalIgnore) · [한국어](KO-API-UO-AddJournalIgnore)

# UO.AddJournalIgnore

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.AddJournalIgnore(object? arg0);
```

ClassicUO 게임 로그 항목에 대한 로컬 텍스트 필터를 추가합니다.

## 매개변수

- `Convert.ToString` - 저널 항목의 텍스트에서 검색할 비어 있지 않은 텍스트 조각입니다.

## 반환값

`void`. 이 명령은 일치 항목 수를 반환하지 않습니다.

## 동작

- 텍스트가 가장자리에서 잘립니다. 빈 줄이 추가되지 않습니다. 레코드를 확인할 때 하위 문자열 검색은 대소문자를 구분하지 않고 수행됩니다. 일치하는 항목은 클라이언트 로그에 로컬로 숨겨집니다. 서버가 필터를 받지 못합니다. `UO.ClearJournalIgnore()` 추가된 모든 텍스트 필터를 지웁니다. 이미 표시된 항목은 지워도 복원되지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 이 문구가 포함된 새 게시물을 숨깁니다. - 직접 스크립트

**매개변수와 실행 흐름:**

- 이 문구가 포함된 새 게시물을 숨깁니다.

```csharp
UO.AddJournalIgnore("You see");
```

### 2. 필터는 대소문자를 구분하지 않는 하위 문자열을 검색합니다. - 스크립트 기능

**매개변수와 실행 흐름:**

- 필터는 대소문자를 구분하지 않는 하위 문자열을 검색합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var phrase = "vendor";
    UO.AddJournalIgnore(phrase);
    return null;
}
```

### 3. 여러 통화를 하면 독립적인 텍스트 필터가 추가됩니다. - 스크립트 클래스

**매개변수와 실행 흐름:**

- 여러 통화를 하면 독립적인 텍스트 필터가 추가됩니다.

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
        UO.AddJournalIgnore("You see");
        UO.AddJournalIgnore("vendor");
        return null;
    }
}
```
