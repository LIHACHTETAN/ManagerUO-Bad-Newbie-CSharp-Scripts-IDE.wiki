[Українська](API-UO-JournalTimer) · [Русский](RU-API-UO-JournalTimer) · [English](EN-API-UO-JournalTimer) · [Deutsch](DE-API-UO-JournalTimer) · [Français](FR-API-UO-JournalTimer) · [Italiano](IT-API-UO-JournalTimer) · [Español](ES-API-UO-JournalTimer) · [繁體中文](ZH-TW-API-UO-JournalTimer) · [日本語](JA-API-UO-JournalTimer) · [한국어](KO-API-UO-JournalTimer)

# UO.JournalTimer

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.JournalTimer(object? arg0);
```

선택한 항목을 변경하지 않고 현재 인덱스에 있는 행의 타임스탬프 필드를 읽습니다.

## 매개변수

- `index` - 필수 int - 현재 색인: 0는 최신 줄을 의미하고, 1 - 이전 줄을 의미합니다. 메시지가 도착하면 인덱스가 이동됩니다. 이는 serial도 아니고 패턴의 ID 변형도 아니며 InJournal의 긍정적인 결과도 아닙니다.

## 반환값

int — 런타임 시작부터 밀리초 단위로 레이블을 기록하며 Now()와 호환됩니다. 0 런타임 전 녹화용; -1: 잘못된 인덱스/시간. 이것은 기록의 나이도 아니고 10분의 1초 UO.Timer()도 아닙니다.

## 동작

- 각 호출은 현재 위치를 읽습니다. 동일한 레코드의 일치하는 텍스트 및 필드의 경우 먼저 Journal(색인)을 입력한 다음 GetFoundedText/Line*을 입력하세요. Null 값은 실제 데이터일 수 있습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 새 레코드 필드 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0는 새 줄의 인덱스입니다. 버퍼의 존재가 확인됩니다.
- int — 런타임 시작부터 밀리초 단위로 레이블을 기록하며 Now()와 호환됩니다. 0 런타임 전 녹화용; -1: 잘못된 인덱스/시간. 이것은 기록의 나이도 아니고 10분의 1초 UO.Timer()도 아닙니다.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.JournalTimer(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 이전 레코드 필드 - 스크립트 기능

**매개변수와 실행 흐름:**

- 1는 serial=1이 아닌 이전 줄입니다.
- 검색에서 선택한 항목 GetFoundedText/Line*은 변경되지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.JournalTimer(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 다음 작업 전에 값 저장 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 값은 호출 시 필드를 복사합니다. 기다리는 동안 변수가 업데이트되지 않습니다.
- 현재 줄 0을 다시 읽으려면 명령을 다시 호출하세요. 이것은 이미 다른 항목일 수 있습니다.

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
        var value = UO.JournalTimer(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```
