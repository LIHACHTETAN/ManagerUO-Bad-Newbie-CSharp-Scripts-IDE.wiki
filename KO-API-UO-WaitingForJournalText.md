[Українська](API-UO-WaitingForJournalText) · [Русский](RU-API-UO-WaitingForJournalText) · [English](EN-API-UO-WaitingForJournalText) · [Deutsch](DE-API-UO-WaitingForJournalText) · [Français](FR-API-UO-WaitingForJournalText) · [Italiano](IT-API-UO-WaitingForJournalText) · [Español](ES-API-UO-WaitingForJournalText) · [繁體中文](ZH-TW-API-UO-WaitingForJournalText) · [日本語](JA-API-UO-WaitingForJournalText) · [한국어](KO-API-UO-WaitingForJournalText)

# UO.WaitingForJournalText

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.WaitingForJournalText(object? arg0, object? arg1, object? arg2);
void UO.WaitingForJournalText(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitingForJournalText(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.WaitingForJournalText(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

추가 비교 모드와 선택적 스킬/아이템 실행이 포함된 텍스트가 필요합니다.

## 매개변수

- `startTime` — 필수 라벨 Now(), int 런타임 시작부터 밀리초. startTime 이상의 라벨이 있는 라인이 검사됩니다. 0에는 라벨이 0인 항목이 포함되어 있습니다.
- `maxDelay` — 필수 최대 대기 시간(밀리초)입니다. 0 및 음수 값은 무한 대기가 아닌 즉시 1회 통과를 의미합니다.
- `text` — |를 통해 검색된 하위 문자열 또는 여러 대안(예: 성공|실패). 각 대안의 가장자리에 있는 공백은 제거되고, 빈 대안은 건너뜁니다. 이는 정규식이 아닌 일반 텍스트입니다. 비어 있지 않은 템플릿을 사용하세요.
- `equals` - 선택 사항 int: 0 (기본값) - 하위 문자열; 0이 아닌 값 - 모든 텍스트는 하나의 대안과 일치해야 합니다.
- `ignoreCase` — 선택적 int: 0 (기본값) — 대소문자를 구분합니다. 0이 아님 - 무시합니다.
- `skillNameOrObjectId` - Optional skill by name, serial/hex string or resolvable object alias. The name of the skill is recognized first, otherwise the object is used. 0/빈 줄은 작업을 비활성화합니다. The skill/item is triggered once before searching.

## 반환값

void - 반환 값이 없습니다. 호출을 변수에 할당하지 않습니다. 완료되면 GetFoundedTextIndex >= 0는 선택한 항목을 계속 사용할 수 있음을 의미합니다. -1 - 찾을 수 없음/기록이 삭제되었습니다. GetFoundedTextID 선택이 성공한 경우에만 일치하는 대안을 표시합니다.

## 동작

- 검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에서 단일 항목의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 잘못된 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.
- 최대 25 ms 동안 일시 정지하여 폴링합니다. 스크립트를 중지하면 스크립트가 중단됩니다. 빈 대안 목록에서는 텍스트를 찾을 수 없습니다. bool 결과를 얻으려면 자체 매개변수와 제로 타임아웃의 의미와 함께 WaitJournalLine를 사용하세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 하나의 하위 문자열이 필요합니다 - 직접 스크립트

**매개변수와 실행 흐름:**

- startTime — 기다리기 전에 표시합니다. maxDelay=2000 ms; 대소문자를 구분하는 하위 문자열 비교.
- 명령이 true/false을 반환하지 않습니다. 선택한 항목이 확인됩니다.

```csharp
var started = Now();
UO.WaitingForJournalText(started, 2000, "notice");
if (Truth(UO.GetFoundedTextIndex() >= 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 대소문자 없이 정확히 일치 - 스크립트 기능

**매개변수와 실행 흐름:**

- startTime=0; maxDelay=0 - 1회 통과. 같음=1 — 모든 텍스트, ignoreCase=1 — 대소문자 없음.
- 대체 번호 0 또는 1가 표시됩니다. 추가 단어가 포함된 긴 줄은 작동하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitingForJournalText(0, 0, "success|failed", 1, 1);
    if (Truth(UO.GetFoundedTextIndex() >= 0))
    {
        UO.Print(Convert.ToString(UO.GetFoundedTextID()));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 스킬을 실행하고 결과를 기대하세요 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Hiding의 여섯 번째 인수는 스킬을 한 번 실행합니다. 같음=0 — 하위 문자열, ignoreCase=1 — 대소문자 없음.
- 숨김/실패라는 단어는 예시이므로 서버의 텍스트로 바꾸세요. 스킬 대신 serial 또는 lastobject를 지정하여 아이템을 사용할 수 있습니다.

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
        UO.WaitingForJournalText(started, 3000, "hidden|failed", 0, 1, "Hiding");
        if (Truth(UO.GetFoundedTextIndex() >= 0))
        {
            UO.Print(UO.GetFoundedText());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```
