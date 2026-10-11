[Українська](API-UO-HighJournal) · [Русский](RU-API-UO-HighJournal) · [English](EN-API-UO-HighJournal) · [Deutsch](DE-API-UO-HighJournal) · [Français](FR-API-UO-HighJournal) · [Italiano](IT-API-UO-HighJournal) · [Español](ES-API-UO-HighJournal) · [繁體中文](ZH-TW-API-UO-HighJournal) · [日本語](JA-API-UO-HighJournal) · [한국어](KO-API-UO-HighJournal)

# UO.HighJournal

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.HighJournal();
```

사용 가능한 최대 로그 인덱스를 반환합니다.

## 매개변수

매개변수가 없습니다.

## 반환값
int: -1 매거진이 비어 있을 때; 그렇지 않으면 저장된 레코드 수에서 1를 뺀 값이 사용 가능한 가장 오래된 레코드의 인덱스입니다. Journal/GetJournal 새 레코드부터 이전 레코드까지 0 인덱스를 사용합니다. 긍정적인 결과 InJournal는 다른 단일 카운트를 사용합니다.

## 동작

- 새로운 메시지와 정리는 경계를 바꿉니다. 여기서 순서는 신기록부터 구기록 순으로 Journal(0) 입니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 항목 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 음수 경계는 빈 버퍼를 의미합니다.
- 버퍼가 비어 있지 않으면 Journal(0)은 새 항목을 읽습니다.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 사용 가능한 라인 수 - 스크립트 기능

**매개변수와 실행 흐름:**

- HighJournal=-1 로그가 비어 있으면 total=0입니다. LowJournal는 줄 수가 아닌 하한을 설명합니다.
- 이는 로컬에 저장된 총 행 수입니다. LineCount는 마지막 검색을 의미합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var total = UO.HighJournal() + 1;
    UO.Print("Rows: " + Convert.ToString(total));
    return null;
}
```

### 3. 경계선 읽기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 인덱스는 1을 빼지 않고 Journal에 직접 전달됩니다.
- 색인은 들어오는 메시지에 따라 이동할 수 있습니다. 버퍼는 호출 사이에 고정되지 않습니다.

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
        var index = UO.HighJournal();
        if (Truth(index >= 0))
        {
            var text = UO.Journal(index);
            UO.Print(text);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
