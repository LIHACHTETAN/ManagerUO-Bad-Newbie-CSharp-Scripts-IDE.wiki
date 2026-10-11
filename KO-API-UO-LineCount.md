[Українська](API-UO-LineCount) · [Русский](RU-API-UO-LineCount) · [English](EN-API-UO-LineCount) · [Deutsch](DE-API-UO-LineCount) · [Français](FR-API-UO-LineCount) · [Italiano](IT-API-UO-LineCount) · [Español](ES-API-UO-LineCount) · [繁體中文](ZH-TW-API-UO-LineCount) · [日本語](JA-API-UO-LineCount) · [한국어](KO-API-UO-LineCount)

# UO.LineCount

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.LineCount();
```

마지막 검색에서 일치하는 행 수를 읽습니다.

## 매개변수

매개변수가 없습니다.

## 반환값

int은 마지막으로 확인한 영역에서 일치하는 레코드 수입니다. 0 일치하는 항목이 없는 경우; newestOnly=true의 경우 1 이하입니다. 이는 전체 로그의 줄 수, 한 메시지의 하위 문자열 발생 횟수, 발견된 텍스트의 위치가 아닙니다.

## 동작

- 검색에는 제한, 시간, serial, hue 및 단일 인수 SetJournalLine가 고려됩니다. 직접 Journal/GetJournal는 카운터를 다시 계산하지 않습니다. 청소하면 재설정됩니다. 카운터는 현재 스크립트의 브리지에 속합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 모든 일치 항목은 직접 스크립트입니다.

**매개변수와 실행 흐름:**

- 무제한으로 검색하고 등록하세요. 라인 내의 광석 수가 아니라 라인을 계산합니다.
- 결과 — 위치 더하기 1; 일치 - 별도의 수량입니다.

```csharp
var result = UO.InJournal("ore", -1);
var matches = UO.LineCount();
UO.Print(Convert.ToString(matches));
```

### 2. 마지막 10줄 간의 일치 항목은 스크립트의 기능입니다.

**매개변수와 실행 흐름:**

- 10 — 확인할 최대 줄; 경우가 고려됩니다.
- 이전 일치 항목이 더 많더라도 개수의 범위는 0부터 10까지입니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var result = UO.InJournal("ore", 10);
    UO.Print(Convert.ToString(UO.LineCount()));
    return null;
}
```

### 3. 조기 완료 검색 - 스크립트 수업

**매개변수와 실행 흐름:**

- serial/color=-1, time=0/0 — 필터가 비활성화됩니다. true 첫 번째 일치하는 줄에서 검색을 중지합니다.
- checkedMatches는 0 또는 1와 동일하며 전체 로그의 총 일치 수를 나타내지는 않습니다.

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
        var result = UO.InJournal("ore", -1, -1, 0, 0, true, false);
        var checkedMatches = UO.LineCount();
        UO.Print(Convert.ToString(checkedMatches));
        return null;
    }
}
```
