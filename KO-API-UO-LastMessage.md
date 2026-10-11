[Українська](API-UO-LastMessage) · [Русский](RU-API-UO-LastMessage) · [English](EN-API-UO-LastMessage) · [Deutsch](DE-API-UO-LastMessage) · [Français](FR-API-UO-LastMessage) · [Italiano](IT-API-UO-LastMessage) · [Español](ES-API-UO-LastMessage) · [繁體中文](ZH-TW-API-UO-LastMessage) · [日本語](JA-API-UO-LastMessage) · [한국어](KO-API-UO-LastMessage)

# UO.LastMessage

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
string UO.LastMessage();
```

최신 로컬 로그 항목의 텍스트를 읽습니다.

## 매개변수

매개변수가 없습니다.

## 반환값

string — 새 항목의 텍스트입니다. 로그가 없거나 항목 자체에 빈 텍스트가 포함된 경우 빈 문자열입니다.

## 동작

- 이 getter는 새 항목을 읽지만 이전 선택 항목인 GetFoundedText/Line*을 유지합니다. 마지막 항목을 선택하려면 LastJournalMessage 또는 Journal(0)를 사용하세요.
- 기본 디렉터리: https://forum.yoko.com.ua/viewtopic.php?p=27633.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 텍스트 읽기 및 저장 - 직접 스크립트

**매개변수와 실행 흐름:**

- 논쟁이 없습니다. text는 현재 마지막 줄을 복사합니다.
- 읽은 후 인쇄된 내용 자체가 마지막 메시지가 될 수 있습니다.

```csharp
var text = UO.LastMessage();
UO.Print(text);
```

### 2. 하위 문자열 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- FindText는 1 또는 0의 위치를 ​​반환합니다. 마지막 줄만 확인됩니다.
- 전체 로그를 검색하려면 InJournal를 사용하세요.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.LastMessage();
    if (Truth(FindText(text, "bank") > 0))
    {
        UO.Print("Text contains bank");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

### 3. 검색결과와 비교 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 일치하는 항목은 최신 항목을 읽을 때까지 저장되므로 새 선택 항목으로 변경되지 않습니다.
- 마지막 메시지는 발견된 메시지와 다를 수 있습니다. 발견 > 0는 검색 성공을 의미합니다.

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
        var found = UO.InJournal("needle");
        var matched = UO.GetFoundedText();
        var latest = UO.LastMessage();
        UO.Print("Found: " + matched);
        UO.Print("Latest: " + latest);
        return null;
    }
}
```
