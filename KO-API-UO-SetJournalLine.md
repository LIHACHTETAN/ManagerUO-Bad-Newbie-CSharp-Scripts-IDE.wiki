[Українська](API-UO-SetJournalLine) · [Русский](RU-API-UO-SetJournalLine) · [English](EN-API-UO-SetJournalLine) · [Deutsch](DE-API-UO-SetJournalLine) · [Français](FR-API-UO-SetJournalLine) · [Italiano](IT-API-UO-SetJournalLine) · [Español](ES-API-UO-SetJournalLine) · [繁體中文](ZH-TW-API-UO-SetJournalLine) · [日本語](JA-API-UO-SetJournalLine) · [한국어](KO-API-UO-SetJournalLine)

# UO.SetJournalLine

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.SetJournalLine(object? arg0);
void UO.SetJournalLine(object? arg0, object? arg1);
```

줄의 텍스트를 변경합니다. 별도의 단일 인수 형식은 검색의 하한을 지정합니다.

## 매개변수

- `index` — 양식(색인,텍스트)의 경우: 0의 현재 색인입니다. 여기서 0은 새 줄입니다. 형식(색인)의 경우: 내부 버퍼의 시작 부분에서 건너뛴 이전 줄 수, 색인 Journal 아님; 0는 제한을 제거합니다. 음수 단일 인수 범위는 0로 제한됩니다.
- `StringIndex` — 호환되는 두 인수 로깅의 인덱스 이름: 0의 현재 인덱스 Journal.
- `text` — 빈 줄을 포함하여 기존 줄의 새 텍스트입니다. 텍스트 대체 양식에 필요합니다.
- `Text` — 호환 등록에서 동일한 텍스트 값입니다.

## 반환값

void - 반환 값이 없습니다. 인덱스가 유효하지 않은 경우 두 인수 형식은 아무 것도 변경하지 않습니다. 단일 인수 형식은 텍스트를 변경하지 않습니다.

## 동작

- 교체는 로컬이며 서버로 아무 것도 전송되지 않습니다. 작성자/시간 필드는 유지됩니다. 이미 선택된 텍스트 스냅샷은 Journal 또는 검색이 반복될 때까지 동일하게 유지됩니다.
- 단일 인수 경계는 더 이상 사용되지 않는 확장입니다. 현재 버퍼의 이전 행 수입니다. 기록이 축출/삭제되면 그 의미가 달라집니다. 작업 간의 안정적인 경계를 위해 Now()와 함께 InJournalBetweenTimes를 사용하세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 마지막 줄 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0 — 새 줄; 두 번째 인수는 새로운 전체 텍스트입니다.
- 그러면 로컬 버퍼가 변경됩니다. 읽고 쓰는 사이에 새로운 메시지가 도착할 수 있습니다. 인덱스가 일정하지 않습니다 ID.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.SetJournalLine(0, "[read] " + text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 텍스트를 빈 문자열로 바꾸기 - 스크립트 함수

**매개변수와 실행 흐름:**

- 빈 줄은 텍스트를 대체하지만 항목이나 작성자를 제거하지는 않습니다.
- 잘못된 인덱스는 건너뜁니다. 존재하는 것은 text=""인 경우에도 true일 수 있습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetJournalLine(0, "");
    var text = UO.Journal(0);
    var exists = UO.LineIndex() >= 0;
    UO.Print(Convert.ToString(exists));
    return null;
}
```

### 3. 검색 제한 제거 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 한 가지 인수 0는 이전 줄을 건너뛰지 말라는 의미입니다. 이것은 또 다른 형태의 명령이다.
- 제한 없이 검색하고 대소문자를 구분하지 않습니다. 이 양식으로 대체되는 텍스트는 없습니다.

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
        UO.SetJournalLine(0);
        var found = UO.InJournal("notice", -1);
        UO.Print(Convert.ToString(found));
        return null;
    }
}
```
