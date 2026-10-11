[Українська](API-UO-WaitJournalLineSystem) · [Русский](RU-API-UO-WaitJournalLineSystem) · [English](EN-API-UO-WaitJournalLineSystem) · [Deutsch](DE-API-UO-WaitJournalLineSystem) · [Français](FR-API-UO-WaitJournalLineSystem) · [Italiano](IT-API-UO-WaitJournalLineSystem) · [Español](ES-API-UO-WaitJournalLineSystem) · [繁體中文](ZH-TW-API-UO-WaitJournalLineSystem) · [日本語](JA-API-UO-WaitJournalLineSystem) · [한국어](KO-API-UO-WaitJournalLineSystem)

# UO.WaitJournalLineSystem

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.WaitJournalLineSystem(object? arg0, object? arg1, object? arg2);
```

작성자 시스템의 이름이 포함된 적절한 메시지를 기다립니다.

## 매개변수

- `StartTime` - 필수 시작 라벨: int Now()(밀리초 단위), 0 - 실행 시작. 또한 LineTime 이후의 double OLE 날짜(현대 날짜 20000…100000일)도 허용됩니다. 전체 20000…100000는 항상 날짜가 아닌 밀리초입니다. 참가 연령을 알려주지 마세요.
- `Convert.ToString` — |를 통해 검색된 하위 문자열 또는 여러 대안(예: 성공|실패). 각 대안의 가장자리에 있는 공백은 제거되고, 빈 대안은 건너뜁니다. 이는 정규식이 아닌 일반 텍스트입니다. 비어 있지 않은 템플릿을 사용하세요. 대소문자를 구분하지 않는 검색.
- `MaxWaitTimeMS` — 필수 int 시간 초과(밀리초). 양수 값은 대기를 제한하고, 0는 제한 없는 대기를 의미합니다. 음수 값은 0로 제한됩니다. 스크립트를 중지하면 대기가 중단됩니다.

## 반환값

bool - true 텍스트가 발견되면 false 일치하지 않고 긍정적인 시간 초과가 발생한 경우입니다. 이것은 지수나 양이 아닙니다. 불리언 값은 스크립트에서 1/0로 표시할 수도 있습니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

## 동작

- 검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에서 단일 항목의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 잘못된 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.
- 호출 시 초기 경계는 고정되며 폴링은 대략 25ms마다 발생합니다. 기대 자체가 스킬이나 아이템을 발동시키지는 않습니다. LineCount 대기 후 마지막 검색을 의미합니다.
- 이 적응에서 시스템은 대소문자를 구분하지 않고 작성자 이름으로 식별됩니다. 이 명령은 일반 저널 ClassicUO에서 작동합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 저장된 라벨 이후 대기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 시작됨 — 기다리기 전의 한도입니다. 3000 — 최대 대기 시간(밀리초). 패턴에는 두 가지 결과가 포함됩니다.
- false — 이 기간 내에 텍스트를 찾을 수 없습니다. 서버가 다른 표현을 사용했을 수도 있습니다.

```csharp
var started = Now();
var found = UO.WaitJournalLineSystem(started, "success|failed", 3000);
if (Truth(found))
{
    UO.Print(UO.GetFoundedText());
}
else
{
    UO.Print("Timeout");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 실행 시작부터 간단한 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0 - 타임아웃을 비활성화하지 않고 런타임을 시작합니다. 100 - 시간 초과.
- 찾은 줄은 통화 전에 이미 로그에 있을 수 있습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.WaitJournalLineSystem(0, "notice", 100)))
    {
        var author = UO.LineName();
        UO.Print(author);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 선택한 행의 달력 경계 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 스탬프는 Convert.ToInt32/Convert.ToString 없이 double LineTime를 저장합니다. 이는 Now()가 아닌 달력 날짜입니다. 1500 — 대기 시간은 밀리초입니다.
- 테두리가 켜져 있습니다. 선택한 문자열 자체에 응답이 포함되어 있으면 적합할 수 있습니다.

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
        if (Truth(UO.LineIndex() >= 0))
        {
            var stamp = UO.LineTime();
            var found = UO.WaitJournalLineSystem(stamp, "response", 1500);
            UO.Print(Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
