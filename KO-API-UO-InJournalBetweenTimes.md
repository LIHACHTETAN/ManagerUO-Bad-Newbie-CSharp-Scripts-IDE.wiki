[Українська](API-UO-InJournalBetweenTimes) · [Русский](RU-API-UO-InJournalBetweenTimes) · [English](EN-API-UO-InJournalBetweenTimes) · [Deutsch](DE-API-UO-InJournalBetweenTimes) · [Français](FR-API-UO-InJournalBetweenTimes) · [Italiano](IT-API-UO-InJournalBetweenTimes) · [Español](ES-API-UO-InJournalBetweenTimes) · [繁體中文](ZH-TW-API-UO-InJournalBetweenTimes) · [日本語](JA-API-UO-InJournalBetweenTimes) · [한국어](KO-API-UO-InJournalBetweenTimes)

# UO.InJournalBetweenTimes

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.InJournalBetweenTimes(object? arg0, object? arg1);
int UO.InJournalBetweenTimes(object? arg0, object? arg1, object? arg2);
int UO.InJournalBetweenTimes(object? arg0, object? arg1, object? arg2, object? arg3);
```

두 실행 타임스탬프 사이의 문자열을 검색하고 일치하는 최신 항목을 저장합니다.

## 매개변수

- `pattern` — |를 통해 검색된 하위 문자열 또는 여러 대안(예: 성공|실패). 각 대안의 가장자리에 있는 공백은 제거되고, 빈 대안은 건너뜁니다. 이는 정규식이 아닌 일반 텍스트입니다. 비어 있지 않은 템플릿을 사용하세요.
- `text` — |를 통해 검색된 하위 문자열 또는 여러 대안(예: 성공|실패). 각 대안의 가장자리에 있는 공백은 제거되고, 빈 대안은 건너뜁니다. 이는 정규식이 아닌 일반 텍스트입니다. 비어 있지 않은 템플릿을 사용하세요.
- `startTime` — 필수 라벨 Now(): 런타임 시작부터 int 밀리초입니다. 0 - 실행 시작. 이는 기록의 연대나 분수 날짜 LineTime가 아닙니다.
- `endTime` — 선택 사항 Now() 종료 라벨. 생략되거나 양수가 아닌 경우 현재 시간이 사용됩니다. 양의 경계는 역순으로 전달될 수 있습니다. 미래 경계는 현재 시간으로 제한됩니다.
- `limit` - 선택적인 네 번째 인수: -1 - 제한이 없으며 대소문자를 구분하지 않습니다. 양수 — 간격의 최대 줄, 대소문자를 구분합니다. 0 및 -1를 제외한 음수 값 - 문자열을 확인하지 않습니다.
- `maxLinesOrIgnoreCase` — 호환 등록에서 제한할 네 번째 인수의 또 다른 이름: -1는 제한과 대소문자 구분을 비활성화합니다. 그렇지 않으면 음수가 아닌 행 제한을 사용합니다.

## 반환값
int: 0 – 적합한 라인이 없습니다. 양수는 1로 시작하여 전체 로그의 끝부터 계산하여 가장 최근에 일치하는 항목의 위치입니다. 이는 일치하는 숫자나 패턴 대체 숫자가 아닙니다. 0 인덱스에는 LineIndex/GetFoundedTextIndex을 사용하고, 일치 개수에는 LineCount를 사용하고, 대체 숫자에는 GetFoundedTextID를 사용합니다. 후속 새 메시지로 인해 색인이 변경될 수 있지만 선택한 기록의 저장된 필드는 계속 사용할 수 있습니다.

## 동작

- 검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에서 단일 항목의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 잘못된 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.
- 2개 또는 3개의 인수가 있는 양식은 대소문자를 구분합니다. 테두리가 포함되어 있습니다. 간격을 계산해도 스크립트는 일시 중지되지 않습니다.
- 여기에서는 전체 레이블을 Now()에 전달합니다. LineTime는 다른 단위를 반환합니다. 기본 디렉토리: .

Now()는 현재 실행의 호스트를 제공합니다. 이는 로그가 사용하는 동일한 기본 시계의 정수 밀리초입니다. Environment.TickCount, Unix 시간 또는 자신의 스톱워치로 바꾸지 마십시오. 출처가 다릅니다. 일반 .cs/.csproj 프로그램에서는 전달된 CSharpScriptGlobals에서 context.Now()를 호출합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 작업 후 메시지 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 시작된 내용은 UseSkill까지 저장됩니다. endTime 생략 - 현재 시간까지; Hidden은 서버 측 텍스트의 예입니다.
- 사례가 고려됩니다. 메시지는 현재 상태를 증명하지 않습니다. UO.Hidden()는 캐릭터의 상태를 읽습니다.

```csharp
var started = Now();
UO.UseSkill("Hiding");
UO.Wait(500);
if (Truth(UO.InJournalBetweenTimes("hidden", started) > 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 시작부터 고정 간격 - 스크립트 기능

**매개변수와 실행 흐름:**

- startTime=0 — 실행 시작; 종료 — 밀리초 단위로 저장된 종료 레이블입니다.
- 종료된 이후의 새 메시지는 포함되지 않습니다. 런타임 이전의 오래된 레코드도 간격을 벗어났습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ended = Now();
    var found = UO.InJournalBetweenTimes("notice", 0, ended);
    UO.Print("Search result: " + Convert.ToString(found));
    return null;
}
```

### 3. 간격 및 대소문자를 구분하지 않는 대안 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 마지막 -1은 줄 제한을 제거하고 대소문자를 비활성화합니다. 세 번째 인수는 지연이 아닌 종료 레이블입니다.
- 결과 ID: 성공의 경우 0, 실패의 경우 1. 발견 확인 > 0가 필요합니다.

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
        var started = Now();
        UO.Wait(350);
        var found = UO.InJournalBetweenTimes("success|failed", started, Now(), -1);
        if (Truth(found > 0))
        {
            UO.Print(Convert.ToString(UO.GetFoundedTextID()));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```
