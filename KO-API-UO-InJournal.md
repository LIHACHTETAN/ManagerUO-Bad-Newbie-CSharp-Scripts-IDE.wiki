[Українська](API-UO-InJournal) · [Русский](RU-API-UO-InJournal) · [English](EN-API-UO-InJournal) · [Deutsch](DE-API-UO-InJournal) · [Français](FR-API-UO-InJournal) · [Italiano](IT-API-UO-InJournal) · [Español](ES-API-UO-InJournal) · [繁體中文](ZH-TW-API-UO-InJournal) · [日本語](JA-API-UO-InJournal) · [한국어](KO-API-UO-InJournal)

# UO.InJournal

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.InJournal(object? arg0);
int UO.InJournal(object? arg0, object? arg1);
int UO.InJournal(object? arg0, object? arg1, object? arg2);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

로컬 로그에서 메시지를 검색하고 찾은 레코드를 해당 필드와 함께 저장합니다.

## 매개변수

- `pattern` — |를 통해 검색된 하위 문자열 또는 여러 대안(예: 성공|실패). 각 대안의 가장자리에 있는 공백은 제거되고, 빈 대안은 건너뜁니다. 이는 정규식이 아닌 일반 텍스트입니다. 비어 있지 않은 템플릿을 사용하세요.
- `Convert.ToString` — |를 통해 검색된 하위 문자열 또는 여러 대안(예: 성공|실패). 각 대안의 가장자리에 있는 공백은 제거되고, 빈 대안은 건너뜁니다. 이는 정규식이 아닌 일반 텍스트입니다. 비어 있지 않은 템플릿을 사용하세요.
- `maxLinesOrIgnoreCase` — 두 개의 인수 형식만 사용됩니다. -1 — 대소문자를 구분하지 않고 사용 가능한 전체 로그입니다. 0 - 어떤 줄도 확인하지 마세요. 양수 - 이 마지막 줄 수 이하로 확인하세요. 대소문자를 구분합니다. 다른 음수 값은 0로 제한됩니다.
- `serial` — 세 번째 및 후속 인수에는 확장 형식이 포함됩니다. 이 형식의 두 번째 인수는 graphic/type가 아니라 메시지 작성자의 숫자 serial입니다. -1는 필터를 비활성화합니다. 0는 serial=0을 선택합니다. 숫자를 포함하는 16진수 문자열도 숫자로 변환됩니다. 여기서는 개체 별칭 이름이 허용되지 않습니다.
- `color` — 확장 형식의 세 번째 인수는 숫자입니다. UO hue; -1 또는 0xFFFF는 필터를 비활성화합니다. 0는 hue=0을 선택합니다. 이것은 RGB가 아닙니다.
- `startTime` — 선택적 시작 레이블 Now(), int(밀리초). 양수 endTime가 주어지면 startTime=0 값은 실행 시작을 의미합니다. 두 표시가 모두 누락되거나 양수가 아닌 경우 시간 필터가 없습니다.
- `endTime` — 선택적 끝 레이블 Now(), int(밀리초). 부재 또는 0 - 현재 시간. 양수 경계의 순서는 중요하지 않습니다. 미래 라벨은 현재 시간으로 제한됩니다.
- `newestOnly` - 선택 사항 bool, 기본값 false. true 첫 번째 일치 후 검색을 중지합니다. LineCount 다음 0 또는 1. false는 일치하는 모든 줄을 계산하고 여전히 최신 줄을 선택합니다.
- `caseSensitive` - 선택 사항 bool 확장 형식, 기본값 false. true는 대소문자를 구분합니다. 반면, 패턴 전용 양식은 항상 대소문자를 구분합니다.

## 반환값
int: 0 – 적합한 라인이 없습니다. 양수는 1로 시작하여 전체 로그의 끝부터 계산하여 가장 최근에 일치하는 항목의 위치입니다. 이는 일치하는 숫자나 패턴 대체 숫자가 아닙니다. 0 인덱스에는 LineIndex/GetFoundedTextIndex을 사용하고, 일치 개수에는 LineCount를 사용하고, 대체 숫자에는 GetFoundedTextID를 사용합니다. 후속 새 메시지로 인해 색인이 변경될 수 있지만 선택한 기록의 저장된 필드는 계속 사용할 수 있습니다.

## 동작

- 검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에서 단일 항목의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 잘못된 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.
- 검색에서는 새 텍스트가 필요하지 않습니다. 현재 InJournal의 빈 패턴은 모든 문자열과 일치하지만 ID에 대안을 제공하지 않습니다. 문자열을 확인하려면 HighJournal/LowJournal를 사용하세요.
- 두 인수 형식은 serial이 아닌 한계/사례를 지정합니다. serial의 경우 색상도 필수로 통과해야 합니다. 단일 인수 SetJournalLine는 검색 영역을 제한할 수 있습니다.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

Now()는 현재 실행의 호스트를 제공합니다. 이는 로그가 사용하는 동일한 기본 시계의 정수 밀리초입니다. Environment.TickCount, Unix 시간 또는 자신의 스톱워치로 바꾸지 마십시오. 출처가 다릅니다. 일반 .cs/.csproj 프로그램에서는 전달된 CSharpScriptGlobals에서 context.Now()를 호출합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 메시지 대소문자 구분 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 패턴=부분 문자열이므로 대소문자가 중요합니다. found=0는 부재를 의미합니다.
- 찾은 항목에서 텍스트가 복사됩니다. 새 메시지 도착은 이를 대체하지 않습니다.

```csharp
var found = UO.InJournal("You see");
if (Truth(found > 0))
{
    var text = UO.GetFoundedText();
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 다중 선택은 대소문자를 구분하지 않습니다. - 스크립트 기능

**매개변수와 실행 흐름:**

- 두 번째 인수 -1는 줄 제한을 제거하고 대소문자 구분을 비활성화합니다.
- results=0 성공, 1 실패; 이것은 화자의 ID가 아닌 대안의 숫자입니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.InJournal("success|failed", -1);
    if (Truth(found > 0))
    {
        var outcome = UO.GetFoundedTextID();
        UO.Print("Alternative: " + Convert.ToString(outcome));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 마지막 20줄만 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 20 - 확인할 최대 줄 수, 대소문자가 중요합니다. 일치 - 검사된 영역에서 일치하는 줄의 수입니다.
- 발견된 위치에는 일치하지 않는 1 플러스 위치가 포함되어 있습니다. 진단 텍스트를 작성하면 로그에 추가될 수도 있습니다.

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
        var found = UO.InJournal("bank", 20);
        var matches = UO.LineCount();
        UO.Print("Matches: " + Convert.ToString(matches));
        return null;
    }
}
```

### 4. 모든 고급 옵션 - 직접 스크립트

**매개변수와 실행 흐름:**

- serial=0x00001234 — 작성자의 예, color=0x0044 — hue. 실제 값으로 바꿉니다. start/endTime — 밀리초 표시.
- true 첫 번째 줄에서 검색을 중지합니다. false는 대소문자를 구분하지 않습니다. 350ms를 따로 기다리며, InJournal는 스스로 기다리지 않습니다.

```csharp
var started = Now();
UO.Wait(350);
var found = UO.InJournal("hello", 0x00001234, 0x0044, started, Now(), true, false);
if (Truth(found > 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 5. 시간별로만 필터링 - 스크립트 기능

**매개변수와 실행 흐름:**

- serial=-1 및 color=-1 두 필터를 모두 비활성화합니다. 두 개의 마커가 시간을 제한합니다.
- newestOnly 및 caseSensitive 생략: false 및 false. 일치하는 항목이 없으면 0가 반환됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var started = Now();
    UO.Wait(100);
    var found = UO.InJournal("notice", -1, -1, started, Now());
    if (Truth(found == 0))
    {
        UO.Print("No matching message");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
