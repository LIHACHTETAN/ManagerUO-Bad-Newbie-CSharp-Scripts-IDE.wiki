# UO 명령 27

<a name="entry-api-uo-waitgumpentry"></a>

[Українська](UO-Commands-31#entry-api-uo-waitgumpentry) · [Русский](RU-UO-Commands-31#entry-api-uo-waitgumpentry) · [English](EN-UO-Commands-24#entry-api-uo-waitgumpentry) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waitgumpentry) · [Français](FR-UO-Commands-26#entry-api-uo-waitgumpentry) · [Italiano](IT-UO-Commands-26#entry-api-uo-waitgumpentry) · [Español](ES-UO-Commands-26#entry-api-uo-waitgumpentry) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waitgumpentry) · [日本語](JA-UO-Commands-28#entry-api-uo-waitgumpentry) · [한국어](KO-UO-Commands-27#entry-api-uo-waitgumpentry)

<a name="entry-api-uo-waitgumpentry-uowaitgumpentry"></a>
## UO.WaitGumpEntry

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-waitgumpentry-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.WaitGumpEntry(object? index, object? text);
void UO.WaitGumpEntry(object? index, object? text, object? index2, object? text2);
void UO.WaitGumpEntry(object? index, object? text, object? index2, object? text2, object? index3, object? text3);
```

현재 검프의 텍스트 입력 필드를 최대 3개까지 변경합니다.

<a name="entry-api-uo-waitgumpentry-매개변수"></a>
### 매개변수

- `index` — int ID 요소 또는 SetGump와 같은 0 인덱스입니다. 인수는 선택자, 값 쌍으로 제공됩니다.
- `index2` — int ID 요소 또는 SetGump와 같은 0 인덱스입니다. 인수는 선택자, 값 쌍으로 제공됩니다.
- `index3` — int ID 요소 또는 SetGump와 같은 0 인덱스입니다. 인수는 선택자, 값 쌍으로 제공됩니다.
- `text` — ToString까지의 필드 값입니다. 확인란에는 "선택됨"/"true"/0이 아닌 숫자가 포함됩니다. textentry는 텍스트를 허용합니다.
- `text2` — ToString까지의 필드 값입니다. 확인란에는 "선택됨"/"true"/0이 아닌 숫자가 포함됩니다. textentry는 텍스트를 허용합니다.
- `text3` — ToString까지의 필드 값입니다. 확인란에는 "선택됨"/"true"/0이 아닌 숫자가 포함됩니다. textentry는 텍스트를 허용합니다.

<a name="entry-api-uo-waitgumpentry-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-waitgumpentry-동작"></a>
### 동작

- ExecuteLegacyManualAlias는 쌍으로 인수를 검토하고 각각에 대해 SetGumpValue(-1, "textentry", selector, value)를 호출합니다. 등록된 모든 양식은 2, 4 또는 6 인수입니다.
- UO.Wait라는 이름은 대기를 의미하지 않습니다. 차단도 없고 향후 검프를 위한 대기열도 없습니다. 필드가 누락되면 오류가 표시됩니다. 버튼 응답이 전송되지 않습니다.

<a name="entry-api-uo-waitgumpentry-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-waitgumpentry-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.WaitGumpEntry");
UO.WaitGumpEntry(0, "Example");
```

<a name="entry-api-uo-waitgumpentry-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 검프의 텍스트 입력 필드를 최대 3개까지 변경합니다.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.WaitGumpEntry(0, "Example");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitgumpentry-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias는 쌍으로 인수를 검토하고 각각에 대해 SetGumpValue(-1, "textentry", selector, value)를 호출합니다. 등록된 모든 양식은 2, 4 또는 6 인수입니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitGumpEntry(0, "First", 1, "Second");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitgumpentry-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- UO.Wait라는 이름은 대기를 의미하지 않습니다. 차단도 없고 향후 검프를 위한 대기열도 없습니다. 필드가 누락되면 오류가 표시됩니다. 버튼 응답이 전송되지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.WaitGumpEntry(0, "First", 1, "Second", 2, "Third");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waitgumpentry-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-waitgumpentry-uowaitgumpentryindex-text--uowaitgumpentryanyany"></a>
#### `UO.WaitGumpEntry(index, text)` — `UO.WaitGumpEntry(Any,Any)`

**매개변수:** `index` (Any), `text` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-1#helper-13f003c9fc271734).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](KO-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "waitgumpentry":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1));

                    break;
```

<a name="entry-api-uo-waitgumpentry-uowaitgumpentryindex-text-index2-text2--uowaitgumpentryanyanyanyany"></a>
#### `UO.WaitGumpEntry(index, text, index2, text2)` — `UO.WaitGumpEntry(Any,Any,Any,Any)`

**매개변수:** `index` (Any), `text` (Any), `index2` (Any), `text2` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-1#helper-13f003c9fc271734).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](KO-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "waitgumpentry":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1));

                    break;
```

<a name="entry-api-uo-waitgumpentry-uowaitgumpentryindex-text-index2-text2-index3-text3--uowaitgumpentryanyanyanyanyanyany"></a>
#### `UO.WaitGumpEntry(index, text, index2, text2, index3, text3)` — `UO.WaitGumpEntry(Any,Any,Any,Any,Any,Any)`

**매개변수:** `index` (Any), `text` (Any), `index2` (Any), `text2` (Any), `index3` (Any), `text3` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-1#helper-13f003c9fc271734).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](KO-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "waitgumpentry":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waitjournalline"></a>

[Українська](UO-Commands-31#entry-api-uo-waitjournalline) · [Русский](RU-UO-Commands-31#entry-api-uo-waitjournalline) · [English](EN-UO-Commands-24#entry-api-uo-waitjournalline) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waitjournalline) · [Français](FR-UO-Commands-26#entry-api-uo-waitjournalline) · [Italiano](IT-UO-Commands-26#entry-api-uo-waitjournalline) · [Español](ES-UO-Commands-26#entry-api-uo-waitjournalline) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waitjournalline) · [日本語](JA-UO-Commands-28#entry-api-uo-waitjournalline) · [한국어](KO-UO-Commands-27#entry-api-uo-waitjournalline)

<a name="entry-api-uo-waitjournalline-uowaitjournalline"></a>
## UO.WaitJournalLine

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-waitjournalline-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.WaitJournalLine(object? startTime, object? str, object? maxWaitTimeMS);
```

로컬 로그에서 적절한 메시지를 기다립니다.

<a name="entry-api-uo-waitjournalline-매개변수"></a>
### 매개변수

- `startTime` - 필수 시작 라벨: int Now()(밀리초 단위), 0 - 실행 시작. 또한 LineTime 이후의 double OLE 날짜(현대 날짜 20000…100000일)도 허용됩니다. 전체 20000…100000는 항상 날짜가 아닌 밀리초입니다. 참가 연령을 알려주지 마세요.
- `str` — |를 통해 검색된 하위 문자열 또는 여러 대안(예: 성공|실패). 각 대안의 가장자리에 있는 공백은 제거되고, 빈 대안은 건너뜁니다. 이는 정규식이 아닌 일반 텍스트입니다. 비어 있지 않은 템플릿을 사용하세요. 대소문자를 구분하지 않는 검색.
- `maxWaitTimeMS` — 필수 int 시간 초과(밀리초). 양수 값은 대기를 제한하고, 0는 제한 없는 대기를 의미합니다. 음수 값은 0로 제한됩니다. 스크립트를 중지하면 대기가 중단됩니다.

<a name="entry-api-uo-waitjournalline-반환값"></a>
### 반환값

bool - true 텍스트가 발견되면 false 일치하지 않고 긍정적인 시간 초과가 발생한 경우입니다. 이것은 지수나 양이 아닙니다. 불리언 값은 스크립트에서 1/0로 표시할 수도 있습니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-waitjournalline-동작"></a>
### 동작

- 검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에서 단일 항목의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 잘못된 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.
- 일반 또는 시스템 저널에서 텍스트를 기다립니다. `startTime`은 검색 시작점입니다. 제한 시간은 경과 시간으로 계산합니다. 저널이 바뀌면 클라이언트가 깨어납니다. 대체 조회는 최대 25밀리초이며 남은 시간을 넘지 않습니다.
- 시스템 문자열만 필터링하려면 WaitJournalLineSystem를 사용하세요.

<a name="entry-api-uo-waitjournalline-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-waitjournalline-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.WaitJournalLine(Now(), "success|failed", 3000);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-waitjournalline-1-저장된-라벨-이후-대기---직접-스크립트"></a>
#### 1. 저장된 라벨 이후 대기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 시작됨 — 기다리기 전의 한도입니다. 3000 — 최대 대기 시간(밀리초). 패턴에는 두 가지 결과가 포함됩니다.
- false — 이 기간 내에 텍스트를 찾을 수 없습니다. 서버가 다른 표현을 사용했을 수도 있습니다.

```csharp
var started = Now();
var found = UO.WaitJournalLine(started, "success|failed", 3000);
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

<a name="entry-api-uo-waitjournalline-2-실행-시작부터-간단한-확인---스크립트-기능"></a>
#### 2. 실행 시작부터 간단한 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0 - 타임아웃을 비활성화하지 않고 런타임을 시작합니다. 100 - 시간 초과.
- 찾은 줄은 통화 전에 이미 로그에 있을 수 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitJournalLine(0, "notice", 100)))
    {
        var author = UO.LineName();
        UO.Print(author);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitjournalline-3-선택한-행의-달력-경계---스크립트-클래스"></a>
#### 3. 선택한 행의 달력 경계 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 스탬프는 Convert.ToInt32/Convert.ToString 없이 double LineTime를 저장합니다. 이는 Now()가 아닌 달력 날짜입니다. 1500 — 대기 시간은 밀리초입니다.
- 테두리가 켜져 있습니다. 선택한 문자열 자체에 응답이 포함되어 있으면 적합할 수 있습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var text = UO.Journal(0);
        if (Truth(UO.LineIndex() >= 0))
        {
            var stamp = UO.LineTime();
            var found = UO.WaitJournalLine(stamp, "response", 1500);
            UO.Print(Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-waitjournalline-uo-waitjournalline-execution"></a>
<a name="entry-api-uo-waitjournalline-엔진-실행-과정"></a>
### 엔진 실행 과정

- [`WaitJournalLine`](KO-Runtime-Helpers-A#helper-ac3cd057f080e6dd). 일반 또는 시스템 저널에서 텍스트를 기다립니다. `startTime`은 검색 시작점입니다. 제한 시간은 경과 시간으로 계산합니다. 저널이 바뀌면 클라이언트가 깨어납니다. 대체 조회는 최대 25밀리초이며 남은 시간을 넘지 않습니다.

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waitjournalline-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-waitjournalline-uowaitjournallinestarttime-str-maxwaittimems--uowaitjournallineanyanyany"></a>
#### `UO.WaitJournalLine(startTime, str, maxWaitTimeMS)` — `UO.WaitJournalLine(Any,Any,Any)`

**매개변수:** `startTime` (Any), `str` (Any), `maxWaitTimeMS` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#helper-911c15a87399e5ef).
- [`InjectionScript.Runtime.InjectionApiUO.WaitJournalLine`](KO-Runtime-Helpers-A#helper-ac3cd057f080e6dd): `WaitJournalLine(arguments, false)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "waitjournalline": return WaitJournalLine(arguments, false);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waitjournallinesystem"></a>

[Українська](UO-Commands-31#entry-api-uo-waitjournallinesystem) · [Русский](RU-UO-Commands-31#entry-api-uo-waitjournallinesystem) · [English](EN-UO-Commands-24#entry-api-uo-waitjournallinesystem) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waitjournallinesystem) · [Français](FR-UO-Commands-26#entry-api-uo-waitjournallinesystem) · [Italiano](IT-UO-Commands-26#entry-api-uo-waitjournallinesystem) · [Español](ES-UO-Commands-26#entry-api-uo-waitjournallinesystem) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waitjournallinesystem) · [日本語](JA-UO-Commands-28#entry-api-uo-waitjournallinesystem) · [한국어](KO-UO-Commands-27#entry-api-uo-waitjournallinesystem)

<a name="entry-api-uo-waitjournallinesystem-uowaitjournallinesystem"></a>
## UO.WaitJournalLineSystem

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-waitjournallinesystem-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.WaitJournalLineSystem(object? startTime, object? str, object? maxWaitTimeMS);
```

작성자 시스템의 이름이 포함된 적절한 메시지를 기다립니다.

<a name="entry-api-uo-waitjournallinesystem-매개변수"></a>
### 매개변수

- `startTime` - 필수 시작 라벨: int Now()(밀리초 단위), 0 - 실행 시작. 또한 LineTime 이후의 double OLE 날짜(현대 날짜 20000…100000일)도 허용됩니다. 전체 20000…100000는 항상 날짜가 아닌 밀리초입니다. 참가 연령을 알려주지 마세요.
- `str` — |를 통해 검색된 하위 문자열 또는 여러 대안(예: 성공|실패). 각 대안의 가장자리에 있는 공백은 제거되고, 빈 대안은 건너뜁니다. 이는 정규식이 아닌 일반 텍스트입니다. 비어 있지 않은 템플릿을 사용하세요. 대소문자를 구분하지 않는 검색.
- `maxWaitTimeMS` — 필수 int 시간 초과(밀리초). 양수 값은 대기를 제한하고, 0는 제한 없는 대기를 의미합니다. 음수 값은 0로 제한됩니다. 스크립트를 중지하면 대기가 중단됩니다.

<a name="entry-api-uo-waitjournallinesystem-반환값"></a>
### 반환값

bool - true 텍스트가 발견되면 false 일치하지 않고 긍정적인 시간 초과가 발생한 경우입니다. 이것은 지수나 양이 아닙니다. 불리언 값은 스크립트에서 1/0로 표시할 수도 있습니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-waitjournallinesystem-동작"></a>
### 동작

- 검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에서 단일 항목의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 잘못된 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.
- 일반 또는 시스템 저널에서 텍스트를 기다립니다. `startTime`은 검색 시작점입니다. 제한 시간은 경과 시간으로 계산합니다. 저널이 바뀌면 클라이언트가 깨어납니다. 대체 조회는 최대 25밀리초이며 남은 시간을 넘지 않습니다.
- 이 적응에서 시스템은 대소문자를 구분하지 않고 작성자 이름으로 식별됩니다. 이 명령은 일반 저널 ClassicUO에서 작동합니다.

<a name="entry-api-uo-waitjournallinesystem-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-waitjournallinesystem-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.WaitJournalLineSystem(Now(), "success|failed", 3000);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-waitjournallinesystem-1-저장된-라벨-이후-대기---직접-스크립트"></a>
#### 1. 저장된 라벨 이후 대기 - 직접 스크립트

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

<a name="entry-api-uo-waitjournallinesystem-2-실행-시작부터-간단한-확인---스크립트-기능"></a>
#### 2. 실행 시작부터 간단한 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0 - 타임아웃을 비활성화하지 않고 런타임을 시작합니다. 100 - 시간 초과.
- 찾은 줄은 통화 전에 이미 로그에 있을 수 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-waitjournallinesystem-3-선택한-행의-달력-경계---스크립트-클래스"></a>
#### 3. 선택한 행의 달력 경계 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 스탬프는 Convert.ToInt32/Convert.ToString 없이 double LineTime를 저장합니다. 이는 Now()가 아닌 달력 날짜입니다. 1500 — 대기 시간은 밀리초입니다.
- 테두리가 켜져 있습니다. 선택한 문자열 자체에 응답이 포함되어 있으면 적합할 수 있습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<a name="entry-api-uo-waitjournallinesystem-uo-waitjournallinesystem-execution"></a>
<a name="entry-api-uo-waitjournallinesystem-엔진-실행-과정"></a>
### 엔진 실행 과정

- [`WaitJournalLine`](KO-Runtime-Helpers-A#helper-ac3cd057f080e6dd). 일반 또는 시스템 저널에서 텍스트를 기다립니다. `startTime`은 검색 시작점입니다. 제한 시간은 경과 시간으로 계산합니다. 저널이 바뀌면 클라이언트가 깨어납니다. 대체 조회는 최대 25밀리초이며 남은 시간을 넘지 않습니다.

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waitjournallinesystem-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-waitjournallinesystem-uowaitjournallinesystemstarttime-str-maxwaittimems--uowaitjournallinesystemanyanyany"></a>
#### `UO.WaitJournalLineSystem(startTime, str, maxWaitTimeMS)` — `UO.WaitJournalLineSystem(Any,Any,Any)`

**매개변수:** `startTime` (Any), `str` (Any), `maxWaitTimeMS` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-E#helper-e4dd831d14b438d2).
- [`InjectionScript.Runtime.InjectionApiUO.WaitJournalLine`](KO-Runtime-Helpers-A#helper-ac3cd057f080e6dd): `WaitJournalLine(arguments, true)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "waitjournallinesystem": return WaitJournalLine(arguments, true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waitmenu"></a>

[Українська](UO-Commands-31#entry-api-uo-waitmenu) · [Русский](RU-UO-Commands-32#entry-api-uo-waitmenu) · [English](EN-UO-Commands-24#entry-api-uo-waitmenu) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waitmenu) · [Français](FR-UO-Commands-27#entry-api-uo-waitmenu) · [Italiano](IT-UO-Commands-26#entry-api-uo-waitmenu) · [Español](ES-UO-Commands-26#entry-api-uo-waitmenu) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waitmenu) · [日本語](JA-UO-Commands-28#entry-api-uo-waitmenu) · [한국어](KO-UO-Commands-27#entry-api-uo-waitmenu)

<a name="entry-api-uo-waitmenu-uowaitmenu"></a>
## UO.WaitMenu

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-waitmenu-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.WaitMenu(object? menuCaption, object? elementCaption);
void UO.WaitMenu(object? prompt1, object? choice1, object? prompt2, object? choice2);
void UO.WaitMenu(object? prompt1, object? choice1, object? prompt2, object? choice2, object? prompt3, object? choice3);
```

제목/항목 쌍마다 일회용 규칙 하나를 추가합니다. 2/4/6개 인수 형식은 각각 1/2/3개 규칙을 만듭니다.

<a name="entry-api-uo-waitmenu-매개변수"></a>
### 매개변수

- `menuCaption / prompt1 / prompt2 / prompt3` — 서버 메뉴 제목 템플릿 문자열. 쌍은 헤더, 요소 순서대로 전달됩니다.
- `menuCaption` — 서버 메뉴 제목 템플릿 문자열. 쌍은 헤더, 요소 순서대로 전달됩니다.
- `prompt1` — 서버 메뉴 제목 템플릿 문자열. 쌍은 헤더, 요소 순서대로 전달됩니다.
- `prompt2` — 서버 메뉴 제목 템플릿 문자열. 쌍은 헤더, 요소 순서대로 전달됩니다.
- `prompt3` — 서버 메뉴 제목 템플릿 문자열. 쌍은 헤더, 요소 순서대로 전달됩니다.
- `elementCaption / choice1 / choice2 / choice3` — 해당 헤더의 요소를 선택하는 라인입니다. ID 일반 검프 버튼이 아닙니다.
- `elementCaption` — 해당 헤더의 요소를 선택하는 라인입니다. ID 일반 검프 버튼이 아닙니다.
- `choice1` — 해당 헤더의 요소를 선택하는 라인입니다. ID 일반 검프 버튼이 아닙니다.
- `choice2` — 해당 헤더의 요소를 선택하는 라인입니다. ID 일반 검프 버튼이 아닙니다.
- `choice3` — 해당 헤더의 요소를 선택하는 라인입니다. ID 일반 검프 버튼이 아닙니다.

<a name="entry-api-uo-waitmenu-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-waitmenu-동작"></a>
### 동작

- 각 쌍은 _manager.AddMenuHook(프롬프트, 선택, false)로 전달됩니다. 등록된 양식은 2/4/6 인수입니다. false는 일회용 후크를 나타냅니다. AutoMenu/두 인수 VendorMenu 상수 후크를 사용합니다.
- 메뉴가 나타날 때까지 스크립트를 차단하지 않습니다. 메뉴가 적합할 경우 관리자가 Hook을 소비합니다. 서버의 실행 결과는 반환되지 않습니다. 메뉴의 경우 WaitingMenu를 사용하고 후크의 경우 - MenuHookPresent를 사용하세요.
- 대소문자를 구분하지 않는 부분 문자열로 첫 번째 열린 메뉴와 첫 번째 항목을 선택합니다. 빈 문자열은 모든 텍스트와 일치하며 숫자 텍스트도 인덱스가 아닌 부분 문자열입니다. 선택에 성공하면 응답을 보내고 메뉴를 닫습니다. 일회용 규칙은 소모되고 반복 규칙은 다시 응답할 수 있습니다. 둘 다 소유자가 종료되거나 명시적으로 취소되면 만료됩니다.


<!-- MENU-HOOK-OWNER-LIFETIME -->
<a name="entry-api-uo-waitmenu-메뉴-자동-응답의-유효-기간"></a>
### 메뉴 자동 응답의 유효 기간

스크립트가 만든 규칙은 해당 실행과 현재 이름 있는 백그라운드 프로시저 호출에 속합니다. 소유자가 중지되거나 정상 종료하거나 처리되지 않은 예외로 종료하면 해당 규칙이 자동으로 만료됩니다.

`UO.WaitMenu`는 선택에 성공하면 각 규칙을 소모합니다. `UO.AutoMenu`와 인수가 두 개인 `UO.VendorMenu`는 소유자가 활성 상태인 동안만 반복 응답할 수 있습니다. “영구”는 이 유효 기간 안에서 반복 가능하다는 뜻입니다.

백그라운드 프로시저를 중지해도 주 프로시저, 다른 스크립트 및 수동 콘솔 설정의 규칙은 유지됩니다. `UO.CancelMenu()`는 여전히 이 클라이언트의 모든 자동 응답을 명시적으로 지웁니다. 소유자 정리를 위해 `finally`에 추가하지 마세요.

`UO.MenuHookPresent()`는 만료된 등록을 제거하고 이 클라이언트에 어느 소유자의 활성 규칙이라도 있으면 `1`, 없으면 `0`을 반환합니다.

규칙을 등록하는 예제의 `UO.Wait(10000)`는 10초 대기 중 소유자를 활성 상태로 유지합니다. 이 호출은 메뉴를 열지 않습니다. 그동안 적절한 게임 오브젝트를 여세요. 소유자가 종료되면 사용하지 않은 규칙도 만료됩니다.

<!-- END-MENU-HOOK-OWNER-LIFETIME -->

<a name="entry-api-uo-waitmenu-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-waitmenu-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.WaitMenu");
UO.WaitMenu("Craft", "Tools");
// 메뉴를 기다리는 동안 소유자를 활성 상태로 유지합니다.
UO.Wait(10000);
```

<a name="entry-api-uo-waitmenu-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 제목/항목 쌍마다 일회용 규칙 하나를 추가합니다. 2/4/6개 인수 형식은 각각 1/2/3개 규칙을 만듭니다.

```csharp
UO.WaitMenu("Craft", "Tools");
// 메뉴를 기다리는 동안 소유자를 활성 상태로 유지합니다.
UO.Wait(10000);
```

<a name="entry-api-uo-waitmenu-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 각 쌍은 _manager.AddMenuHook(프롬프트, 선택, false)로 전달됩니다. 등록된 양식은 2/4/6 인수입니다. false는 일회용 후크를 나타냅니다. AutoMenu/두 인수 VendorMenu 상수 후크를 사용합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel");
    // 메뉴를 기다리는 동안 소유자를 활성 상태로 유지합니다.
    UO.Wait(10000);
    return null;
}
```

<a name="entry-api-uo-waitmenu-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 메뉴가 나타날 때까지 스크립트를 차단하지 않습니다. 메뉴가 적합할 경우 관리자가 Hook을 소비합니다. 서버의 실행 결과는 반환되지 않습니다. 메뉴의 경우 WaitingMenu를 사용하고 후크의 경우 - MenuHookPresent를 사용하세요.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.WaitMenu("Craft", "Tools", "Tools", "Shovel", "Amount", "One");
        UO.Print(UO.MenuHookPresent());
        // 메뉴를 기다리는 동안 소유자를 활성 상태로 유지합니다.
        UO.Wait(10000);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waitmenu-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-waitmenu-uowaitmenumenucaption-elementcaption--uowaitmenuanyany"></a>
#### `UO.WaitMenu(menuCaption, elementCaption)` — `UO.WaitMenu(Any,Any)`

**매개변수:** `menuCaption` (Any/String), `elementCaption` (Any/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-C#helper-ca2bf5c629352996).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitMenu`](KO-Runtime-Helpers-4#helper-4f492f6405e8fa07): `bridge.WaitMenu(arguments.Select(value => value.ToString()).ToArray())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "waitmenu": bridge.WaitMenu(arguments.Select(value => value.ToString()).ToArray()); return InjectionValue.Unit;
```

<a name="entry-api-uo-waitmenu-uowaitmenumenucaption-elementcaption--uowaitmenustringstring"></a>
#### `UO.WaitMenu(menuCaption, elementCaption)` — `UO.WaitMenu(String,String)`

**매개변수:** `menuCaption` (Any/String), `elementCaption` (Any/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitMenu`](KO-Runtime-Helpers-1#helper-1dd638591e5553ef).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt, string choice)

            => bridge.WaitMenu(prompt, choice);
```

<a name="entry-api-uo-waitmenu-uowaitmenuprompt1-choice1-prompt2-choice2--uowaitmenustringstringstringstring"></a>
#### `UO.WaitMenu(prompt1, choice1, prompt2, choice2)` — `UO.WaitMenu(String,String,String,String)`

**매개변수:** `prompt1` (String), `choice1` (String), `prompt2` (String), `choice2` (String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitMenu`](KO-Runtime-Helpers-2#helper-20cd9b71fe8a3996).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2)

            => bridge.WaitMenu(prompt1, choice1, prompt2, choice2);
```

<a name="entry-api-uo-waitmenu-uowaitmenuprompt1-choice1-prompt2-choice2-prompt3-choice3--uowaitmenustringstringstringstringstringstring"></a>
#### `UO.WaitMenu(prompt1, choice1, prompt2, choice2, prompt3, choice3)` — `UO.WaitMenu(String,String,String,String,String,String)`

**매개변수:** `prompt1` (String), `choice1` (String), `prompt2` (String), `choice2` (String), `prompt3` (String), `choice3` (String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitMenu`](KO-Runtime-Helpers-5#helper-54212fbd911f8ed9).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2, string prompt3, string choice3)

            => bridge.WaitMenu(prompt1, choice1, prompt2, choice2, prompt3, choice3);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittarget"></a>

[Українська](UO-Commands-31#entry-api-uo-waittarget) · [Русский](RU-UO-Commands-32#entry-api-uo-waittarget) · [English](EN-UO-Commands-24#entry-api-uo-waittarget) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittarget) · [Français](FR-UO-Commands-27#entry-api-uo-waittarget) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittarget) · [Español](ES-UO-Commands-26#entry-api-uo-waittarget) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waittarget) · [日本語](JA-UO-Commands-29#entry-api-uo-waittarget) · [한국어](KO-UO-Commands-27#entry-api-uo-waittarget)

<a name="entry-api-uo-waittarget-uowaittarget"></a>
## UO.WaitTarget

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-waittarget-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.WaitTarget(object? target);
void UO.WaitTarget(object? target, object? @type);
void UO.WaitTarget(object? target, object? @type, object? color);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance, object? notoriety);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance, object? notoriety, object? nearest);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance, object? notoriety, object? nearest, object? maxZ);
```

serial를 다음 대상 요청 대기열에 넣거나 필터를 사용하여 대상을 선택합니다.

<a name="entry-api-uo-waittarget-매개변수"></a>
### 매개변수

- `target` — 양수 허용 serial/alias가 직접 설정되고 다른 매개변수는 무시됩니다. 0 또는 -1를 사용하면 검색이 가능합니다. 다른 숫자 파수꾼이 다음 목표를 취소합니다.
- `type` - 선택 사항 graphic/type 또는 유형 마스크; -1 제한 없음. 명명된 유형은 ResolveType/ParseTypeMask로 해결됩니다.
- `color` - 선택 사항 hue: -1 또는 0xFFFF(제한 없음).
- `distance` — 선택적으로 셀 내 최대 거리. 기본값은 GetFindDistance입니다. ResolveCompactDistance를 파싱하면 검색 설정에 따라 특별한 값을 허용합니다.
- `notoriety` - 선택적 숫자/마스크 악명. 비어 있지 않은 마스크는 모바일 후보자를 제한합니다. 그것이 없으면 휴대폰과 world 항목이 고려됩니다.
- `nearest` - 선택 사항 bool, 기본값 true: 거리순으로 정렬한 다음 serial로 정렬합니다.
- `maxZ` — 옵션 최대 절대값(Z-selfZ), 기본값 GetFindVertical.

<a name="entry-api-uo-waittarget-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-waittarget-동작"></a>
### 동작

- 검색 시 self, serial=0, 일반 무시 목록 및 선택된 명명된 type 필터를 제외합니다. 중복이 제거됩니다. 직접 양성 serial은 이러한 필터를 통과하지 않습니다.
- 검색에서는 로드된 개체만 읽습니다. 일치하지 않음/잘못된 센티널 - 메시지 및 CancelNextTarget. 성공적인 선택은 WaitTargetObject을 호출하고 TicksTarget를 업데이트합니다. WaitTarget 자체는 아이템을 사용하지 않고, 대상을 열지 않으며, 서버가 처리할 때까지 기다리지 않습니다.

<a name="entry-api-uo-waittarget-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-waittarget-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.WaitTarget");
UO.WaitTarget("self");
```

<a name="entry-api-uo-waittarget-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- serial를 다음 대상 요청 대기열에 넣거나 필터를 사용하여 대상을 선택합니다.

```csharp
UO.WaitTarget("self");
```

<a name="entry-api-uo-waittarget-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 검색 시 self, serial=0, 일반 무시 목록 및 선택된 명명된 type 필터를 제외합니다. 중복이 제거됩니다. 직접 양성 serial은 이러한 필터를 통과하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitTarget(0, -1, -1, 10, 3, true, 20);
    return null;
}
```

<a name="entry-api-uo-waittarget-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 검색에서는 로드된 개체만 읽습니다. 일치하지 않음/잘못된 센티널 - 메시지 및 CancelNextTarget. 성공적인 선택은 WaitTargetObject을 호출하고 TicksTarget를 업데이트합니다. WaitTarget 자체는 아이템을 사용하지 않고, 대상을 열지 않으며, 서버가 처리할 때까지 기다리지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.WaitTarget("lasttarget");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittarget-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-waittarget-uowaittargettarget--uowaittargetany"></a>
#### `UO.WaitTarget(target)` — `UO.WaitTarget(Any)`

**매개변수:** `target` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](KO-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](KO-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type--uowaittargetanyany"></a>
#### `UO.WaitTarget(target, type)` — `UO.WaitTarget(Any,Any)`

**매개변수:** `target` (Any), `type` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](KO-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](KO-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type-color--uowaittargetanyanyany"></a>
#### `UO.WaitTarget(target, type, color)` — `UO.WaitTarget(Any,Any,Any)`

**매개변수:** `target` (Any), `type` (Any), `color` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](KO-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](KO-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type-color-distance--uowaittargetanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance)` — `UO.WaitTarget(Any,Any,Any,Any)`

**매개변수:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](KO-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](KO-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type-color-distance-notoriety--uowaittargetanyanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance, notoriety)` — `UO.WaitTarget(Any,Any,Any,Any,Any)`

**매개변수:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any), `notoriety` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](KO-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](KO-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type-color-distance-notoriety-nearest--uowaittargetanyanyanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance, notoriety, nearest)` — `UO.WaitTarget(Any,Any,Any,Any,Any,Any)`

**매개변수:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](KO-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](KO-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type-color-distance-notoriety-nearest-maxz--uowaittargetanyanyanyanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance, notoriety, nearest, maxZ)` — `UO.WaitTarget(Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](KO-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](KO-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittargetground"></a>

[Українська](UO-Commands-31#entry-api-uo-waittargetground) · [Русский](RU-UO-Commands-32#entry-api-uo-waittargetground) · [English](EN-UO-Commands-24#entry-api-uo-waittargetground) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittargetground) · [Français](FR-UO-Commands-27#entry-api-uo-waittargetground) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittargetground) · [Español](ES-UO-Commands-26#entry-api-uo-waittargetground) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waittargetground) · [日本語](JA-UO-Commands-29#entry-api-uo-waittargetground) · [한국어](KO-UO-Commands-27#entry-api-uo-waittargetground)

<a name="entry-api-uo-waittargetground-uowaittargetground"></a>
## UO.WaitTargetGround

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-waittargetground-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.WaitTargetGround(object? @type);
void UO.WaitTargetGround(object? @type, object? color);
```

graphic/hue에서 항목을 검색하여 다음 대상의 대기열에 배치합니다.

<a name="entry-api-uo-waittargetground-매개변수"></a>
### 매개변수

- `type` - 그래픽/type int, 16진수 문자열 또는 이름이 type인 세트. serial 아이템이 아닙니다.
- `color` - 선택사항 int hue; 기본값 -1 - 모든 색상.

<a name="entry-api-uo-waittargetground-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-waittargetground-동작"></a>
### 동작

- 범위: 재귀 검색이 없는 ground/컨테이너 선택기 1. Bridge.FindType는 찾은 serial를 반환합니다. serial>0 브리지.WaitTargetObject이 호출될 때. 이러한 메서드는 런타임 TicksTarget를 직접 업데이트하지 않습니다.
- 항목 없음 - 메시지 및 CancelNextTarget. 검색 결과 일반 FindItem/FoundItems가 변경될 수 있습니다. 이 명령은 발견된 항목을 사용하지 않으며 커서를 기다리지 않습니다.

<a name="entry-api-uo-waittargetground-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-waittargetground-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.WaitTargetGround");
UO.WaitTargetGround("0x0E21");
```

<a name="entry-api-uo-waittargetground-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- graphic/hue에서 항목을 검색하여 다음 대상의 대기열에 배치합니다.

```csharp
UO.WaitTargetGround("0x0E21");
```

<a name="entry-api-uo-waittargetground-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 범위: 재귀 검색이 없는 ground/컨테이너 선택기 1. Bridge.FindType는 찾은 serial를 반환합니다. serial>0 브리지.WaitTargetObject이 호출될 때. 이러한 메서드는 런타임 TicksTarget를 직접 업데이트하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitTargetGround("0x0E21", -1);
    return null;
}
```

<a name="entry-api-uo-waittargetground-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 항목 없음 - 메시지 및 CancelNextTarget. 검색 결과 일반 FindItem/FoundItems가 변경될 수 있습니다. 이 명령은 발견된 항목을 사용하지 않으며 커서를 기다리지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.WaitTargetGround("0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittargetground-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-waittargetground-uowaittargetgroundtype--uowaittargetgroundany"></a>
#### `UO.WaitTargetGround(type)` — `UO.WaitTargetGround(Any)`

**매개변수:** `type` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`](KO-Runtime-Helpers-2#helper-2b069287c7aaf367).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`](KO-Runtime-Helpers-C#helper-c58b187a00fd3fc5): `WaitTargetGround(type, new InjectionValue(-1))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetGround(InjectionValue type) => WaitTargetGround(type, new InjectionValue(-1));
```

<a name="entry-api-uo-waittargetground-uowaittargetgroundtype-color--uowaittargetgroundanyany"></a>
#### `UO.WaitTargetGround(type, color)` — `UO.WaitTargetGround(Any,Any)`

**매개변수:** `type` (Any), `color` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`](KO-Runtime-Helpers-C#helper-c58b187a00fd3fc5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](KO-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No ground item found. Next target request will be canceled")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelNextTarget`](KO-Runtime-Helpers-1#helper-144c9f8a441eb698): `bridge.CancelNextTarget()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](KO-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(item)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetGround(InjectionValue type, InjectionValue color)

        {

            int item = bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false);

            if (item <= 0)

            {

                SystemMessage("No ground item found. Next target request will be canceled");

                bridge.CancelNextTarget();

            }

            else

                bridge.WaitTargetObject(item);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittargetlast"></a>

[Українська](UO-Commands-31#entry-api-uo-waittargetlast) · [Русский](RU-UO-Commands-32#entry-api-uo-waittargetlast) · [English](EN-UO-Commands-24#entry-api-uo-waittargetlast) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittargetlast) · [Français](FR-UO-Commands-27#entry-api-uo-waittargetlast) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittargetlast) · [Español](ES-UO-Commands-26#entry-api-uo-waittargetlast) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waittargetlast) · [日本語](JA-UO-Commands-29#entry-api-uo-waittargetlast) · [한국어](KO-UO-Commands-27#entry-api-uo-waittargetlast)

<a name="entry-api-uo-waittargetlast-uowaittargetlast"></a>
## UO.WaitTargetLast

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-waittargetlast-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.WaitTargetLast();
```

별칭 lasttarget를 통해 다음 서버 대상에 대한 응답을 준비합니다.

<a name="entry-api-uo-waittargetlast-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-waittargetlast-반환값"></a>
### 반환값

void - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false, serial 또는 type로 사용하지 마세요. 메타데이터 object? 호환되는 양식의 경우 실제 결과는 변경되지 않습니다 void.

<a name="entry-api-uo-waittargetlast-동작"></a>
### 동작

- 팀은 대응만 준비합니다. 아이템, 스킬, 주문 자체를 사용하지 않습니다. 다음 서버 대상은 클라이언트 프레임을 처리할 때 준비된 대상을 받습니다.
- 연속 호출은 공통 클라이언트 대기열을 형성합니다. 객체와 좌표 대상은 한 번에 하나씩 처리됩니다. 로컬 선택 창 ClientRequest*/Info/container는 이를 소비하지 않습니다.
- CancelWaitTarget 대기열을 지웁니다. TerminateAll 전체를 청소합니다. 아직 실행 중인 프로시저를 중지하면 자체 보류 중인 응답도 무효화됩니다. 짧은 절차를 완료해도 일반적으로 준비된 대상이 취소되지 않습니다.
- 응답을 보내도 서버에서의 작업이 보장되지는 않습니다. 응답은 범위, 개체의 접근성, 가시성 및 작업 규칙을 확인합니다. 제어하려면 게임 결과와 로그를 사용하세요.

<a name="entry-api-uo-waittargetlast-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-waittargetlast-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.WaitTargetLast");
UO.WaitTargetLast();
```

<a name="entry-api-uo-waittargetlast-1-대상-준비---직접-스크립트"></a>
#### 1. 대상 준비 - 직접 스크립트

**매개변수와 실행 흐름:**

- 논쟁이 없습니다. lasttarget가 사용됩니다.
- 이 명령은 시력을 열지 않고 작업 자체를 수행하지 않습니다.

```csharp
UO.WaitTargetLast();
```

<a name="entry-api-uo-waittargetlast-2-선택한-개체의-존재-여부-확인---스크립트-기능"></a>
#### 2. 선택한 개체의 존재 여부 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이 스킬을 사용하려면 로드된 캐릭터에서 lasttarget가 허용되어야 합니다.
- Exists 검사는 알 수 없는 개체를 제거합니다. 개체 유형 및 기술 유효성의 선택은 스크립트 조건으로 유지됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.CancelWaitTarget();
        UO.WaitTargetLast();
        UO.UseSkill("Anatomy");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waittargetlast-3-준비된-대상-취소---스크립트-클래스"></a>
#### 3. 준비된 대상 취소 - 스크립트 클래스

**매개변수와 실행 흐름:**

- IsWaitTargetActive는 응답 큐를 확인합니다.
- CancelWaitTarget 이미 열려 있는 맞춤 십자선을 닫지 않고 준비를 취소합니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.WaitTargetLast();
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittargetlast-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-waittargetlast-uowaittargetlast--uowaittargetlast"></a>
#### `UO.WaitTargetLast()` — `UO.WaitTargetLast()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetLast`](KO-Runtime-Helpers-9#helper-9343a34c9dfd2c69).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](KO-Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject("lasttarget")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetLast() => WaitTargetObject("lasttarget");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittargetobject"></a>

[Українська](UO-Commands-32#entry-api-uo-waittargetobject) · [Русский](RU-UO-Commands-32#entry-api-uo-waittargetobject) · [English](EN-UO-Commands-24#entry-api-uo-waittargetobject) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittargetobject) · [Français](FR-UO-Commands-27#entry-api-uo-waittargetobject) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittargetobject) · [Español](ES-UO-Commands-26#entry-api-uo-waittargetobject) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waittargetobject) · [日本語](JA-UO-Commands-29#entry-api-uo-waittargetobject) · [한국어](KO-UO-Commands-27#entry-api-uo-waittargetobject)

<a name="entry-api-uo-waittargetobject-uowaittargetobject"></a>
## UO.WaitTargetObject

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-waittargetobject-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.WaitTargetObject(object? objID);
void UO.WaitTargetObject(object? id1, object? id2);
```

서버 시야에 대해 하나 또는 두 개의 연속 serial 응답을 준비합니다.

<a name="entry-api-uo-waittargetobject-매개변수"></a>
### 매개변수

- `objID / id1 / id2` — 항목 또는 문자의 일련번호/ID, 숫자 또는 16진수/10진수 문자열, self/backpack/lasttarget/lastobject 또는 저장된 이름 AddObject. 이것은 type이 아닙니다. 명명된 개체에 작업을 수행하기 전에 Exists를 확인하세요. 해결되지 않은 별칭은 serial 0을 제공합니다. 단일 인수는 하나의 목표를 지정합니다. 숫자 및 문자열 형식은 동일한 방식으로 TicksTarget를 업데이트합니다.
- `objID` — 항목 또는 문자의 일련번호/ID, 숫자 또는 16진수/10진수 문자열, self/backpack/lasttarget/lastobject 또는 저장된 이름 AddObject. 이것은 type이 아닙니다. 명명된 개체에 작업을 수행하기 전에 Exists를 확인하세요. 해결되지 않은 별칭은 serial 0을 제공합니다. 단일 인수는 하나의 목표를 지정합니다. 숫자 및 문자열 형식은 동일한 방식으로 TicksTarget를 업데이트합니다.
- `id1` — 항목 또는 문자의 일련번호/ID, 숫자 또는 16진수/10진수 문자열, self/backpack/lasttarget/lastobject 또는 저장된 이름 AddObject. 이것은 type이 아닙니다. 명명된 개체에 작업을 수행하기 전에 Exists를 확인하세요. 해결되지 않은 별칭은 serial 0을 제공합니다. 양식의 첫 번째 목표는 두 줄을 사용하는 것입니다.
- `id2` — 항목 또는 문자의 일련번호/ID, 숫자 또는 16진수/10진수 문자열, self/backpack/lasttarget/lastobject 또는 저장된 이름 AddObject. 이것은 type이 아닙니다. 명명된 개체에 작업을 수행하기 전에 Exists를 확인하세요. 해결되지 않은 별칭은 serial 0을 제공합니다. 양식의 두 번째 목적은 두 줄을 사용하는 것입니다. 다음 개별 범위에 적용됩니다.

<a name="entry-api-uo-waittargetobject-반환값"></a>
### 반환값

void - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false, serial 또는 type로 사용하지 마세요. 메타데이터 object? 호환되는 양식의 경우 실제 결과는 변경되지 않습니다 void.

<a name="entry-api-uo-waittargetobject-동작"></a>
### 동작

- 팀은 대응만 준비합니다. 아이템, 스킬, 주문 자체를 사용하지 않습니다. 다음 서버 대상은 클라이언트 프레임을 처리할 때 준비된 대상을 받습니다.
- 연속 호출은 공통 클라이언트 대기열을 형성합니다. 객체와 좌표 대상은 한 번에 하나씩 처리됩니다. 로컬 선택 창 ClientRequest*/Info/container는 이를 소비하지 않습니다.
- CancelWaitTarget 대기열을 지웁니다. TerminateAll 전체를 청소합니다. 아직 실행 중인 프로시저를 중지하면 자체 보류 중인 응답도 무효화됩니다. 짧은 절차를 완료해도 일반적으로 준비된 대상이 취소되지 않습니다.
- 응답을 보내도 서버에서의 작업이 보장되지는 않습니다. 응답은 범위, 개체의 접근성, 가시성 및 작업 규칙을 확인합니다. 제어하려면 게임 결과와 로그를 사용하세요.

<a name="entry-api-uo-waittargetobject-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-waittargetobject-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.WaitTargetObject");
UO.WaitTargetObject("self");
```

<a name="entry-api-uo-waittargetobject-1-기술을-미리-선택하세요---직접-스크립트"></a>
#### 1. 기술을 미리 선택하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- id="self" - 캐릭터의 serial. CancelWaitTarget는 이전에 준비된 답변을 제거합니다.
- UseSkill 스킬을 요청합니다. 그의 서버 시야는 준비된 목표를 받습니다.

```csharp
UO.CancelWaitTarget();
UO.WaitTargetObject("self");
UO.UseSkill("Anatomy");
```

<a name="entry-api-uo-waittargetobject-2-숫자-serial로-알려진-개체-선택---스크립트-기능"></a>
#### 2. 숫자 serial로 알려진 개체 선택 - 스크립트 기능

**매개변수와 실행 흐름:**

- objectId - 예 serial: 귀하의 것으로 바꾸세요. 이것은 graphic/type가 아닙니다.
- 여기서 목표가 방금 준비되었습니다. 스크립트의 다음 단계에서는 실제로 대상을 예상하는 작업을 호출해야 합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var objectId = 0x40001234;
    if (Truth(UO.Exists(objectId)))
    {
        UO.WaitTargetObject(objectId);
        UO.Print("Object target prepared");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waittargetobject-3-두-가지-광경-첫-번째-개체와-두-번째-개체---스크립트-클래스"></a>
#### 3. 두 가지 광경: 첫 번째 개체와 두 번째 개체 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 소스와 대상은 미리 정의된 이름 AddObject입니다. GetSerial는 id1/id2 형식과 일치하는 행을 반환합니다.
- 첫 번째 서버 시력은 첫 번째, 두 번째 - 두 번째를 사용합니다. 두 개의 연속 조준경을 사용하는 작업에만 적합합니다. 다른 조치를 취하기 전에 불필요한 두 번째 대상을 제거하세요.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var first = UO.GetSerial("source");
        var second = UO.GetSerial("destination");
        if (Truth(UO.Exists(first)) && Truth(UO.Exists(second)))
        {
            UO.CancelWaitTarget();
            UO.WaitTargetObject(first, second);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittargetobject-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-waittargetobject-uowaittargetobjectobjid--uowaittargetobjectany"></a>
#### `UO.WaitTargetObject(objID)` — `UO.WaitTargetObject(Any)`

**매개변수:** `objID` (Any/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-8#helper-87940edd095a8ce0).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](KO-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "waittargetobject": WaitTargetObject(Arg(0)); return InjectionValue.Unit;
```

<a name="entry-api-uo-waittargetobject-uowaittargetobjectobjid--uowaittargetobjectstring"></a>
#### `UO.WaitTargetObject(objID)` — `UO.WaitTargetObject(String)`

**매개변수:** `objID` (Any/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](KO-Runtime-Helpers-2#helper-2ffb92e92dd69aeb).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](KO-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(string id) => WaitTargetObject(GetObject(id));
```

<a name="entry-api-uo-waittargetobject-uowaittargetobjectid1-id2--uowaittargetobjectstringstring"></a>
#### `UO.WaitTargetObject(id1, id2)` — `UO.WaitTargetObject(String,String)`

**매개변수:** `id1` (String), `id2` (String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](KO-Runtime-Helpers-B#helper-bc82b8d5576134d1).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](KO-Runtime-Helpers-7#helper-781ec0078ea6e9dd): `WaitTargetObject(GetObject(id1), GetObject(id2))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(string id1, string id2) => WaitTargetObject(GetObject(id1), GetObject(id2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittargetobjecttype"></a>

[Українська](UO-Commands-32#entry-api-uo-waittargetobjecttype) · [Русский](RU-UO-Commands-32#entry-api-uo-waittargetobjecttype) · [English](EN-UO-Commands-25#entry-api-uo-waittargetobjecttype) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittargetobjecttype) · [Français](FR-UO-Commands-27#entry-api-uo-waittargetobjecttype) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittargetobjecttype) · [Español](ES-UO-Commands-26#entry-api-uo-waittargetobjecttype) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-waittargetobjecttype) · [日本語](JA-UO-Commands-29#entry-api-uo-waittargetobjecttype) · [한국어](KO-UO-Commands-27#entry-api-uo-waittargetobjecttype)

<a name="entry-api-uo-waittargetobjecttype-uowaittargetobjecttype"></a>
## UO.WaitTargetObjectType

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-waittargetobjecttype-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.WaitTargetObjectType(object? id, object? @type);
void UO.WaitTargetObjectType(object? id, object? @type, object? color);
```

주어진 물체와 땅에서 발견된 물체라는 두 개의 연속된 표적을 준비합니다.

<a name="entry-api-uo-waittargetobjecttype-매개변수"></a>
### 매개변수

- `id` — 직렬/ID 개체: int, 숫자/16진수 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `type` - 두 번째 항목의 그래픽/type, int/hex/named type.
- `color` - 두 번째 주제의 선택 사항 hue; -1 기본적으로 모두 가능합니다.

<a name="entry-api-uo-waittargetobjecttype-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-waittargetobjecttype-동작"></a>
### 동작

- 먼저 serial부터 GetObject까지 허용합니다. 두 번째는 FindType(type,color,1,-1,false)를 찾습니다. 둘 다 긍정적이면 브리지를 호출합니다.WaitTargetObject(첫 번째, 두 번째). 대상의 순서가 유지됩니다.
- 하나 이상의 목표가 누락되거나 긍정적이지 않은 경우(메시지 및 CancelNextTarget) 두 목표가 모두 설정되지 않습니다. 해당 브랜치는 TicksTarget을 업데이트하지 않으며 아이템을 사용하지 않습니다.

<a name="entry-api-uo-waittargetobjecttype-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-waittargetobjecttype-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.WaitTargetObjectType");
UO.WaitTargetObjectType("self", "0x0E21");
```

<a name="entry-api-uo-waittargetobjecttype-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 주어진 물체와 땅에서 발견된 물체라는 두 개의 연속된 표적을 준비합니다.

```csharp
UO.WaitTargetObjectType("self", "0x0E21");
```

<a name="entry-api-uo-waittargetobjecttype-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 먼저 serial부터 GetObject까지 허용합니다. 두 번째는 FindType(type,color,1,-1,false)를 찾습니다. 둘 다 긍정적이면 브리지를 호출합니다.WaitTargetObject(첫 번째, 두 번째). 대상의 순서가 유지됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitTargetObjectType("lasttarget", "0x0E21", -1);
    return null;
}
```

<a name="entry-api-uo-waittargetobjecttype-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 하나 이상의 목표가 누락되거나 긍정적이지 않은 경우(메시지 및 CancelNextTarget) 두 목표가 모두 설정되지 않습니다. 해당 브랜치는 TicksTarget을 업데이트하지 않으며 아이템을 사용하지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.WaitTargetObjectType("self", "0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittargetobjecttype-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-waittargetobjecttype-uowaittargetobjecttypeid-type--uowaittargetobjecttypeanyany"></a>
#### `UO.WaitTargetObjectType(id, type)` — `UO.WaitTargetObjectType(Any,Any)`

**매개변수:** `id` (Any), `type` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType`](KO-Runtime-Helpers-4#helper-4765b1a464e17a90).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType`](KO-Runtime-Helpers-8#helper-8cc3fe90ea182ad3): `WaitTargetObjectType(id, type, new InjectionValue(-1))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObjectType(InjectionValue id, InjectionValue type)

            => WaitTargetObjectType(id, type, new InjectionValue(-1));
```

<a name="entry-api-uo-waittargetobjecttype-uowaittargetobjecttypeid-type-color--uowaittargetobjecttypeanyanyany"></a>
#### `UO.WaitTargetObjectType(id, type, color)` — `UO.WaitTargetObjectType(Any,Any,Any)`

**매개변수:** `id` (Any), `type` (Any), `color` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType`](KO-Runtime-Helpers-8#helper-8cc3fe90ea182ad3).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](KO-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.WaitTargetObjectType: object or ground item not found")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelNextTarget`](KO-Runtime-Helpers-1#helper-144c9f8a441eb698): `bridge.CancelNextTarget()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](KO-Runtime-Helpers-F#helper-f8090edc466b00b8): `bridge.WaitTargetObject(first, second)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObjectType(InjectionValue id, InjectionValue type, InjectionValue color)

        {

            int first = GetObject(id);

            int second = bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false);

            if (first <= 0 || second <= 0)

            {

                SystemMessage("UO.WaitTargetObjectType: object or ground item not found");

                bridge.CancelNextTarget();

                return;

            }

            bridge.WaitTargetObject(first, second);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittargetself"></a>

[Українська](UO-Commands-32#entry-api-uo-waittargetself) · [Русский](RU-UO-Commands-32#entry-api-uo-waittargetself) · [English](EN-UO-Commands-25#entry-api-uo-waittargetself) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittargetself) · [Français](FR-UO-Commands-27#entry-api-uo-waittargetself) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittargetself) · [Español](ES-UO-Commands-26#entry-api-uo-waittargetself) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-waittargetself) · [日本語](JA-UO-Commands-29#entry-api-uo-waittargetself) · [한국어](KO-UO-Commands-27#entry-api-uo-waittargetself)

<a name="entry-api-uo-waittargetself-uowaittargetself"></a>
## UO.WaitTargetSelf

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-waittargetself-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.WaitTargetSelf();
```

별칭 self를 통해 다음 서버 대상에 대한 응답을 준비합니다.

<a name="entry-api-uo-waittargetself-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-waittargetself-반환값"></a>
### 반환값

void - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false, serial 또는 type로 사용하지 마세요. 메타데이터 object? 호환되는 양식의 경우 실제 결과는 변경되지 않습니다 void.

<a name="entry-api-uo-waittargetself-동작"></a>
### 동작

- 팀은 대응만 준비합니다. 아이템, 스킬, 주문 자체를 사용하지 않습니다. 다음 서버 대상은 클라이언트 프레임을 처리할 때 준비된 대상을 받습니다.
- 연속 호출은 공통 클라이언트 대기열을 형성합니다. 객체와 좌표 대상은 한 번에 하나씩 처리됩니다. 로컬 선택 창 ClientRequest*/Info/container는 이를 소비하지 않습니다.
- CancelWaitTarget 대기열을 지웁니다. TerminateAll 전체를 청소합니다. 아직 실행 중인 프로시저를 중지하면 자체 보류 중인 응답도 무효화됩니다. 짧은 절차를 완료해도 일반적으로 준비된 대상이 취소되지 않습니다.
- 응답을 보내도 서버에서의 작업이 보장되지는 않습니다. 응답은 범위, 개체의 접근성, 가시성 및 작업 규칙을 확인합니다. 제어하려면 게임 결과와 로그를 사용하세요.

<a name="entry-api-uo-waittargetself-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-waittargetself-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.WaitTargetSelf");
UO.WaitTargetSelf();
```

<a name="entry-api-uo-waittargetself-1-대상-준비---직접-스크립트"></a>
#### 1. 대상 준비 - 직접 스크립트

**매개변수와 실행 흐름:**

- 논쟁이 없습니다. self가 사용됩니다.
- 이 명령은 시력을 열지 않고 작업 자체를 수행하지 않습니다.

```csharp
UO.WaitTargetSelf();
```

<a name="entry-api-uo-waittargetself-2-선택한-개체의-존재-여부-확인---스크립트-기능"></a>
#### 2. 선택한 개체의 존재 여부 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이 스킬을 사용하려면 로드된 캐릭터에서 self가 허용되어야 합니다.
- Exists 검사는 알 수 없는 개체를 제거합니다. 개체 유형 및 기술 유효성의 선택은 스크립트 조건으로 유지됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("self")))
    {
        UO.CancelWaitTarget();
        UO.WaitTargetSelf();
        UO.UseSkill("Anatomy");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waittargetself-3-준비된-대상-취소---스크립트-클래스"></a>
#### 3. 준비된 대상 취소 - 스크립트 클래스

**매개변수와 실행 흐름:**

- IsWaitTargetActive는 응답 큐를 확인합니다.
- CancelWaitTarget 이미 열려 있는 맞춤 십자선을 닫지 않고 준비를 취소합니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.WaitTargetSelf();
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittargetself-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-waittargetself-uowaittargetself--uowaittargetself"></a>
#### `UO.WaitTargetSelf()` — `UO.WaitTargetSelf()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetSelf`](KO-Runtime-Helpers-D#helper-d4c5fc651b84da08).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](KO-Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject("self")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetSelf() => WaitTargetObject("self");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittargettile"></a>

[Українська](UO-Commands-32#entry-api-uo-waittargettile) · [Русский](RU-UO-Commands-32#entry-api-uo-waittargettile) · [English](EN-UO-Commands-25#entry-api-uo-waittargettile) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittargettile) · [Français](FR-UO-Commands-27#entry-api-uo-waittargettile) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittargettile) · [Español](ES-UO-Commands-26#entry-api-uo-waittargettile) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-waittargettile) · [日本語](JA-UO-Commands-29#entry-api-uo-waittargettile) · [한국어](KO-UO-Commands-27#entry-api-uo-waittargettile)

<a name="entry-api-uo-waittargettile-uowaittargettile"></a>
## UO.WaitTargetTile

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-waittargettile-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.WaitTargetTile(object? selector);
void UO.WaitTargetTile(object? x, object? y, object? z);
void UO.WaitTargetTile(object? @type, object? x, object? y, object? z);
```

선택적 타일 그래픽을 사용하여 좌표 대상을 준비합니다.

<a name="entry-api-uo-waittargettile-매개변수"></a>
### 매개변수

- `selector` - 단일 인수 형식에서만: 저장된 지점을 반복하는 "lasttile" 문자열입니다.
- `type` - 그래픽/type 타일, 0..65535, serial 아님. 0은 지정된 그래픽이 없는 좌표 대상을 나타냅니다. 4개의 인수 형식으로 제공됩니다. x/y/z 형식은 0와 같습니다.
- `x` — 현재 지도의 세계 X 좌표 0..65535. 이는 화면 픽셀이나 검프 좌표가 아닙니다.
- `y` — 현재 지도의 세계 Y 좌표 0..65535.
- `z` - 네트워크 대상 사용을 위한 게임 포인트 높이 -128..127. 이것은 바닥이나 장비의 층이 아닙니다.

<a name="entry-api-uo-waittargettile-반환값"></a>
### 반환값

void - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false, serial 또는 type로 사용하지 마세요. 메타데이터 object? 호환되는 양식의 경우 실제 결과는 변경되지 않습니다 void.

<a name="entry-api-uo-waittargettile-동작"></a>
### 동작

- 팀은 대응만 준비합니다. 아이템, 스킬, 주문 자체를 사용하지 않습니다. 다음 서버 대상은 클라이언트 프레임을 처리할 때 준비된 대상을 받습니다.
- 연속 호출은 공통 클라이언트 대기열을 형성합니다. 객체와 좌표 대상은 한 번에 하나씩 처리됩니다. 로컬 선택 창 ClientRequest*/Info/container는 이를 소비하지 않습니다.
- CancelWaitTarget 대기열을 지웁니다. TerminateAll 전체를 청소합니다. 아직 실행 중인 프로시저를 중지하면 자체 보류 중인 응답도 무효화됩니다. 짧은 절차를 완료해도 일반적으로 준비된 대상이 취소되지 않습니다.
- 응답을 보내도 서버에서의 작업이 보장되지는 않습니다. 응답은 범위, 개체의 접근성, 가시성 및 작업 규칙을 확인합니다. 제어하려면 게임 결과와 로그를 사용하세요.

<a name="entry-api-uo-waittargettile-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-waittargettile-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.WaitTargetTile");
UO.WaitTargetTile("lasttile");
```

<a name="entry-api-uo-waittargettile-1-graphic-없는-좌표---직접-스크립트"></a>
#### 1. graphic 없는 좌표 - 직접 스크립트

**매개변수와 실행 흐름:**

- x=1445, y=1690, z=0; 누락된 type는 0와 같습니다.
- 이것이 세상의 요점이다. 이 명령은 캐릭터를 이동하거나 검프에 아이템을 배치하지 않습니다.

```csharp
UO.CancelWaitTarget();
UO.WaitTargetTile(1445, 1690, 0);
```

<a name="entry-api-uo-waittargettile-2-graphic-타일을-명시적으로-지정---스크립트-기능"></a>
#### 2. graphic 타일을 명시적으로 지정 - 스크립트 기능

**매개변수와 실행 흐름:**

- type=0x0CCA — 그래픽의 예; 선택한 타일의 실제 type를 사용하세요. x/y/z는 월드 위치입니다.
- 그래픽과 좌표는 원하는 지도 객체를 설명해야 합니다. 서버는 대상의 유효성을 확인합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelWaitTarget();
    UO.WaitTargetTile(0x0CCA, 1445, 1690, 0);
    return null;
}
```

<a name="entry-api-uo-waittargettile-3-마지막-대상의-저장된-지점-반복---스크립트-클래스"></a>
#### 3. 마지막 대상의 저장된 지점 반복 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 선택기는 대소문자를 구분하지 않고 마지막 문자열만 허용합니다. 단일 인수 형식의 다른 문자열이나 숫자로 인해 오류가 발생합니다.
- TargetManager 타일의 마지막 필드가 사용됩니다. 첫 번째 선택 전에는 0이 될 수 있습니다. 먼저 게임에서 원하는 지점을 선택합니다. 3개 또는 4개의 인수를 사용하면 명시적으로 설정할 수 있습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.WaitTargetTile("lasttile");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittargettile-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-waittargettile-uowaittargettileselector--uowaittargettileany"></a>
#### `UO.WaitTargetTile(selector)` — `UO.WaitTargetTile(Any)`

**매개변수:** `selector` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`](KO-Runtime-Helpers-8#helper-8ab9f78c6f8a4f9f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile`](KO-Runtime-Helpers-6#helper-6b1024548571bd2e): `bridge.LastTile()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.WaitTargetTile: lasttile is unavailable; next target request canceled.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelNextTarget`](KO-Runtime-Helpers-1#helper-144c9f8a441eb698): `bridge.CancelNextTarget()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetTile`](KO-Runtime-Helpers-0#helper-0272bb374f8ce9dc): `bridge.WaitTargetTile(tile[0], tile[1], tile[2], tile[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](KO-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetTile(InjectionValue selector)

        {

            string name = selector.Kind == InjectionValueKind.String

                ? (selector.String ?? string.Empty).Trim()

                : string.Empty;

            if (!name.Equals("lasttile", StringComparison.OrdinalIgnoreCase))

                throw new NativeSubrutineException("UO.WaitTargetTile(one argument) accepts only 'lasttile'.");



            int[] tile = bridge.LastTile() ?? Array.Empty<int>();

            if (tile.Length < 4)

            {

                SystemMessage("UO.WaitTargetTile: lasttile is unavailable; next target request canceled.");

                bridge.CancelNextTarget();

                return;

            }

            bridge.WaitTargetTile(tile[0], tile[1], tile[2], tile[3]);

            ticksTarget = Timer();

        }
```

<a name="entry-api-uo-waittargettile-uowaittargettilex-y-z--uowaittargettileanyanyany"></a>
#### `UO.WaitTargetTile(x, y, z)` — `UO.WaitTargetTile(Any,Any,Any)`

**매개변수:** `x` (Any), `y` (Any), `z` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`](KO-Runtime-Helpers-C#helper-cbbadbdf9fb639ac).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`](KO-Runtime-Helpers-A#helper-a9bda87af54bd258): `WaitTargetTile(new InjectionValue(0), x, y, z)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetTile(InjectionValue x, InjectionValue y, InjectionValue z)

            => WaitTargetTile(new InjectionValue(0), x, y, z);
```

<a name="entry-api-uo-waittargettile-uowaittargettiletype-x-y-z--uowaittargettileanyanyanyany"></a>
#### `UO.WaitTargetTile(type, x, y, z)` — `UO.WaitTargetTile(Any,Any,Any,Any)`

**매개변수:** `type` (Any), `x` (Any), `y` (Any), `z` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`](KO-Runtime-Helpers-A#helper-a9bda87af54bd258).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetTile`](KO-Runtime-Helpers-0#helper-0272bb374f8ce9dc): `bridge.WaitTargetTile(ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](KO-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetTile(InjectionValue type, InjectionValue x, InjectionValue y, InjectionValue z)

        {

            bridge.WaitTargetTile(ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z));

            ticksTarget = Timer();

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittargettype"></a>

[Українська](UO-Commands-32#entry-api-uo-waittargettype) · [Русский](RU-UO-Commands-32#entry-api-uo-waittargettype) · [English](EN-UO-Commands-25#entry-api-uo-waittargettype) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittargettype) · [Français](FR-UO-Commands-27#entry-api-uo-waittargettype) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittargettype) · [Español](ES-UO-Commands-26#entry-api-uo-waittargettype) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-waittargettype) · [日本語](JA-UO-Commands-29#entry-api-uo-waittargettype) · [한국어](KO-UO-Commands-27#entry-api-uo-waittargettype)

<a name="entry-api-uo-waittargettype-uowaittargettype"></a>
## UO.WaitTargetType

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-waittargettype-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.WaitTargetType(object? @type);
void UO.WaitTargetType(object? @type, object? color);
```

graphic/hue에서 항목을 검색하여 다음 대상의 대기열에 배치합니다.

<a name="entry-api-uo-waittargettype-매개변수"></a>
### 매개변수

- `type` - 그래픽/type int, 16진수 문자열 또는 이름이 type인 세트. serial 아이템이 아닙니다.
- `color` - 선택사항 int hue; 기본값 -1 - 모든 색상.

<a name="entry-api-uo-waittargettype-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-waittargettype-동작"></a>
### 동작

- 범위: 재귀 검색 기능이 있는 배낭. Bridge.FindType는 발견된 serial를 반환합니다. serial>0 브리지.WaitTargetObject가 호출될 때. 이러한 메서드는 런타임 TicksTarget를 직접 업데이트하지 않습니다.
- 항목 없음 - 메시지 및 CancelNextTarget. 검색 결과 일반 FindItem/FoundItems가 변경될 수 있습니다. 이 명령은 발견된 항목을 사용하지 않으며 커서를 기다리지 않습니다.

<a name="entry-api-uo-waittargettype-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-waittargettype-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.WaitTargetType");
UO.WaitTargetType("0x0E21");
```

<a name="entry-api-uo-waittargettype-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- graphic/hue에서 항목을 검색하여 다음 대상의 대기열에 배치합니다.

```csharp
UO.WaitTargetType("0x0E21");
```

<a name="entry-api-uo-waittargettype-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 범위: 재귀 검색 기능이 있는 배낭. Bridge.FindType는 발견된 serial를 반환합니다. serial>0 브리지.WaitTargetObject가 호출될 때. 이러한 메서드는 런타임 TicksTarget를 직접 업데이트하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitTargetType("0x0E21", -1);
    return null;
}
```

<a name="entry-api-uo-waittargettype-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 항목 없음 - 메시지 및 CancelNextTarget. 검색 결과 일반 FindItem/FoundItems가 변경될 수 있습니다. 이 명령은 발견된 항목을 사용하지 않으며 커서를 기다리지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.WaitTargetType("0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittargettype-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-waittargettype-uowaittargettypetype--uowaittargettypeany"></a>
#### `UO.WaitTargetType(type)` — `UO.WaitTargetType(Any)`

**매개변수:** `type` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetType`](KO-Runtime-Helpers-0#helper-0ea55e88db2a87cd).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetType`](KO-Runtime-Helpers-4#helper-4cb2d937f897bccb): `WaitTargetType(ResolveType(type), -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetType(InjectionValue type) => WaitTargetType(ResolveType(type), -1);
```

<a name="entry-api-uo-waittargettype-uowaittargettypetype-color--uowaittargettypeanyany"></a>
#### `UO.WaitTargetType(type, color)` — `UO.WaitTargetType(Any,Any)`

**매개변수:** `type` (Any), `color` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetType`](KO-Runtime-Helpers-B#helper-b15f43fecd5b6920).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetType`](KO-Runtime-Helpers-4#helper-4cb2d937f897bccb): `WaitTargetType(ResolveType(type), NumberConversions.ToInt(color))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetType(InjectionValue type, InjectionValue color)

            => WaitTargetType(ResolveType(type), NumberConversions.ToInt(color));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittargetxyz"></a>

[Українська](UO-Commands-32#entry-api-uo-waittargetxyz) · [Русский](RU-UO-Commands-32#entry-api-uo-waittargetxyz) · [English](EN-UO-Commands-25#entry-api-uo-waittargetxyz) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittargetxyz) · [Français](FR-UO-Commands-27#entry-api-uo-waittargetxyz) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittargetxyz) · [Español](ES-UO-Commands-26#entry-api-uo-waittargetxyz) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-waittargetxyz) · [日本語](JA-UO-Commands-29#entry-api-uo-waittargetxyz) · [한국어](KO-UO-Commands-27#entry-api-uo-waittargetxyz)

<a name="entry-api-uo-waittargetxyz-uowaittargetxyz"></a>
## UO.WaitTargetXYZ

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-waittargetxyz-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.WaitTargetXYZ(object? x, object? y, object? z);
```

다음 서버 시각을 위해 graphic=0로 좌표 대상을 준비합니다.

<a name="entry-api-uo-waittargetxyz-매개변수"></a>
### 매개변수

- `x` — 현재 지도의 세계 X 좌표 0..65535. 이는 화면 픽셀이나 검프 좌표가 아닙니다.
- `y` — 현재 지도의 세계 Y 좌표 0..65535.
- `z` - 네트워크 대상 사용을 위한 게임 포인트 높이 -128..127. 이것은 바닥이나 장비의 층이 아닙니다.

<a name="entry-api-uo-waittargetxyz-반환값"></a>
### 반환값

void - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false, serial 또는 type로 사용하지 마세요. 메타데이터 object? 호환되는 양식의 경우 실제 결과는 변경되지 않습니다 void.

<a name="entry-api-uo-waittargetxyz-동작"></a>
### 동작

- 팀은 대응만 준비합니다. 아이템, 스킬, 주문 자체를 사용하지 않습니다. 다음 서버 대상은 클라이언트 프레임을 처리할 때 준비된 대상을 받습니다.
- 연속 호출은 공통 클라이언트 대기열을 형성합니다. 객체와 좌표 대상은 한 번에 하나씩 처리됩니다. 로컬 선택 창 ClientRequest*/Info/container는 이를 소비하지 않습니다.
- CancelWaitTarget 대기열을 지웁니다. TerminateAll 전체를 청소합니다. 아직 실행 중인 프로시저를 중지하면 자체 보류 중인 응답도 무효화됩니다. 짧은 절차를 완료해도 일반적으로 준비된 대상이 취소되지 않습니다.
- 응답을 보내도 서버에서의 작업이 보장되지는 않습니다. 응답은 범위, 개체의 접근성, 가시성 및 작업 규칙을 확인합니다. 제어하려면 게임 결과와 로그를 사용하세요.

<a name="entry-api-uo-waittargetxyz-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-waittargetxyz-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.WaitTargetXYZ");
UO.WaitTargetXYZ(1445, 1690, 0);
```

<a name="entry-api-uo-waittargetxyz-1-세계의-한-지점-지정---직접-스크립트"></a>
#### 1. 세계의 한 지점 지정 - 직접 스크립트

**매개변수와 실행 흐름:**

- X=1445, Y=1690, Z=0. 그래픽은 0와 같습니다.
- 서버 좌표계가 나타나면 응답이 전송됩니다.

```csharp
UO.WaitTargetXYZ(1445, 1690, 0);
```

<a name="entry-api-uo-waittargetxyz-2-문자-아래에-점-사용---스크립트-기능"></a>
#### 2. 문자 아래에 점 사용 - 스크립트 기능

**매개변수와 실행 흐름:**

- X/Y/Z는 자신의 캐릭터에서 읽어옵니다.
- 이는 캐릭터 serial의 object 타겟이 아닌 좌표 타겟입니다. 후자의 경우 WaitTargetSelf가 필요합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    UO.WaitTargetXYZ(x, y, z);
    return null;
}
```

<a name="entry-api-uo-waittargetxyz-3-도구-포인트-준비---스크립트-클래스"></a>
#### 3. 도구 포인트 준비 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 좌표를 추출 지점으로 바꿉니다. UseType는 배낭에서 어떤 색깔의 삽 type=0x0F39을 찾고 있습니다.
- 적절한 도구를 사용할 수 없는 경우 다른 작업으로 이동하기 전에 CancelWaitTarget를 통해 프렙을 제거하십시오.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.CancelWaitTarget();
        UO.WaitTargetXYZ(1445, 1690, 0);
        UO.UseType(0x0F39, -1);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittargetxyz-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-waittargetxyz-uowaittargetxyzx-y-z--uowaittargetxyzanyanyany"></a>
#### `UO.WaitTargetXYZ(x, y, z)` — `UO.WaitTargetXYZ(Any,Any,Any)`

**매개변수:** `x` (Any), `y` (Any), `z` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-C#helper-cef153fea5fceef5).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`](KO-Runtime-Helpers-A#helper-a9bda87af54bd258): `WaitTargetTile(new InjectionValue(0), arguments[0], arguments[1], arguments[2])`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "waittargetxyz": WaitTargetTile(new InjectionValue(0), arguments[0], arguments[1], arguments[2]); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittextentry"></a>

[Українська](UO-Commands-32#entry-api-uo-waittextentry) · [Русский](RU-UO-Commands-32#entry-api-uo-waittextentry) · [English](EN-UO-Commands-25#entry-api-uo-waittextentry) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittextentry) · [Français](FR-UO-Commands-27#entry-api-uo-waittextentry) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittextentry) · [Español](ES-UO-Commands-26#entry-api-uo-waittextentry) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-waittextentry) · [日本語](JA-UO-Commands-29#entry-api-uo-waittextentry) · [한국어](KO-UO-Commands-27#entry-api-uo-waittextentry)

<a name="entry-api-uo-waittextentry-uowaittextentry"></a>
## UO.WaitTextEntry

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-waittextentry-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.WaitTextEntry(object? value);
```

현재 검프의 텍스트 항목에 텍스트를 쓰려고 합니다.

<a name="entry-api-uo-waittextentry-매개변수"></a>
### 매개변수

- `value` — ToString을 통한 텍스트; 전송된 상태로 저장됩니다.

<a name="entry-api-uo-waittextentry-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-waittextentry-동작"></a>
### 동작

- ExecuteClientApiCompatibility는 SetGumpValue(-1, "textentry", -1, Text(0))를 호출합니다. key=-1는 일반적인 null 인덱스가 아닙니다. 검프 구현에서 기존 필드가 ID에 매핑되는 경우에만 쓰기가 가능합니다.
- 향후 검프를 기다리지 않고 프롬프트를 열지 않으며 후크를 등록하지 않습니다. 일치하는 필드가 없으면 SetGumpValue 메시지가 표시됩니다. 알려진 필드의 경우 명시적인 ID/index와 함께 SetGump를 사용하세요.

<a name="entry-api-uo-waittextentry-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-waittextentry-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.WaitTextEntry");
UO.WaitTextEntry("Example");
```

<a name="entry-api-uo-waittextentry-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 검프의 텍스트 항목에 텍스트를 쓰려고 합니다.

```csharp
UO.WaitTextEntry("Example");
```

<a name="entry-api-uo-waittextentry-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteClientApiCompatibility는 SetGumpValue(-1, "textentry", -1, Text(0))를 호출합니다. key=-1는 일반적인 null 인덱스가 아닙니다. 검프 구현에서 기존 필드가 ID에 매핑되는 경우에만 쓰기가 가능합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitTextEntry("Example");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waittextentry-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 향후 검프를 기다리지 않고 프롬프트를 열지 않으며 후크를 등록하지 않습니다. 일치하는 필드가 없으면 SetGumpValue 메시지가 표시됩니다. 알려진 필드의 경우 명시적인 ID/index와 함께 SetGump를 사용하세요.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.WaitTextEntry("Example");
        UO.Print("Check the target field in the current gump");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittextentry-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-waittextentry-uowaittextentryvalue--uowaittextentryany"></a>
#### `UO.WaitTextEntry(value)` — `UO.WaitTextEntry(Any)`

**매개변수:** `value` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-B#helper-b7165142cbef3cf4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](KO-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "textentry", -1, Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "waittextentry": bridge.SetGumpValue(-1, "textentry", -1, Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waiting"></a>

[Українська](UO-Commands-32#entry-api-uo-waiting) · [Русский](RU-UO-Commands-32#entry-api-uo-waiting) · [English](EN-UO-Commands-25#entry-api-uo-waiting) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waiting) · [Français](FR-UO-Commands-27#entry-api-uo-waiting) · [Italiano](IT-UO-Commands-26#entry-api-uo-waiting) · [Español](ES-UO-Commands-26#entry-api-uo-waiting) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-waiting) · [日本語](JA-UO-Commands-29#entry-api-uo-waiting) · [한국어](KO-UO-Commands-27#entry-api-uo-waiting)

<a name="entry-api-uo-waiting-uowaiting"></a>
## UO.Waiting

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-waiting-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Waiting();
```

준비된 응답이 대상 대기열에 남아 있는지 확인합니다.

<a name="entry-api-uo-waiting-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-waiting-반환값"></a>
### 반환값

int 1 - 취소되지 않은 지연된 물체, 타일 또는 다음 광경의 ​​취소가 있습니다. 0 - 대기열이 비어 있습니다. 열린 커서가 없습니다. 커서 사용의 경우 TargetPresent/Targeting.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-waiting-동작"></a>
### 동작

- 전체 클라이언트의 대기열을 읽습니다. 여러 프로시저가 동시에 실행되는 경우 각 프로시저의 응답이 고려됩니다.
- 0은 보류 중인 응답이 없음을 의미합니다. 서버에서 스킬이나 주문의 성공적인 사용을 확인하지는 않습니다.

<a name="entry-api-uo-waiting-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-waiting-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Waiting();
UO.Print("Waiting: " + Convert.ToString(result));
```

<a name="entry-api-uo-waiting-1-준비-확인---직접-스크립트"></a>
#### 1. 준비 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- WaitTargetSelf 이후 및 서버 대상 1 이전이 예상됩니다.
- CancelWaitTarget 대기열을 지웁니다. 다음 테스트는 0을 제공합니다.

```csharp
UO.WaitTargetSelf();
UO.Print(Convert.ToString(UO.Waiting()));
UO.CancelWaitTarget();
```

<a name="entry-api-uo-waiting-2-응답이-소비될-때까지-제한적으로-대기---스크립트-기능"></a>
#### 2. 응답이 소비될 때까지 제한적으로 대기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 수표에는 매개변수가 없습니다. UO.Wait=50ms, 최대 20 기대치.
- 답변이 남아 있으면 취소됩니다. 서버 액션 결과에 대한 확인을 별도로 추가합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var attempts = 0;
    while (Truth(UO.Waiting()) && Truth(attempts < 20))
    {
        await Delay(50);
        attempts = attempts + 1;
    }

    if (Truth(UO.Waiting()))
    {
        UO.CancelWaitTarget();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waiting-3-대기열과-시력의-차이점-표시---스크립트-클래스"></a>
#### 3. 대기열과 시력의 차이점 표시 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 첫 번째 줄에는 지연된 응답이 표시되고 두 번째 줄에는 시력 상태가 표시됩니다.
- 커서가 없는 큐와 큐가 없는 커서가 가능합니다. 이 값은 서로 바꿔 사용할 수 없습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.Print("Queued: " + Convert.ToString(UO.Waiting()));
        UO.Print("Cursor: " + Convert.ToString(UO.TargetPresent()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waiting-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-waiting-uowaiting--uowaiting"></a>
#### `UO.Waiting()` — `UO.Waiting()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Waiting`](KO-Runtime-Helpers-E#helper-e1bada92fcb5c152).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWaitTargetQueue`](KO-Runtime-Helpers-6#helper-645bfb722a27829f): `bridge.GetWaitTargetQueue()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Waiting() => bridge.GetWaitTargetQueue().Length > 0 ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waitingmenu"></a>

[Українська](UO-Commands-32#entry-api-uo-waitingmenu) · [Русский](RU-UO-Commands-32#entry-api-uo-waitingmenu) · [English](EN-UO-Commands-25#entry-api-uo-waitingmenu) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waitingmenu) · [Français](FR-UO-Commands-27#entry-api-uo-waitingmenu) · [Italiano](IT-UO-Commands-26#entry-api-uo-waitingmenu) · [Español](ES-UO-Commands-26#entry-api-uo-waitingmenu) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-waitingmenu) · [日本語](JA-UO-Commands-29#entry-api-uo-waitingmenu) · [한국어](KO-UO-Commands-27#entry-api-uo-waitingmenu)

<a name="entry-api-uo-waitingmenu-uowaitingmenu"></a>
## UO.WaitingMenu

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-waitingmenu-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.WaitingMenu();
```

_world.ServerMenus.Snapshot().Length != 0을 읽습니다.

<a name="entry-api-uo-waitingmenu-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-waitingmenu-반환값"></a>
### 반환값

숫자 플래그 int: 1 - ServerMenus에는 하나 이상의 메뉴가 있고, 0 -에는 없습니다. 이것은 스크립트를 기다리지 않고 메뉴를 갖는 것입니다.

<a name="entry-api-uo-waitingmenu-동작"></a>
### 동작

- _world.ServerMenus.Snapshot().Length != 0을 읽습니다. 레거시 서버 메뉴는 일반 서버 검프 및 상황에 맞는 메뉴와 별개입니다.
- 현재 로컬 상태를 읽습니다. 패키지, 대상 또는 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

<a name="entry-api-uo-waitingmenu-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-waitingmenu-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.WaitingMenu();
UO.Print("WaitingMenu: " + Convert.ToString(result));
```

<a name="entry-api-uo-waitingmenu-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- _world.ServerMenus.Snapshot().Length != 0을 읽습니다.

```csharp
UO.Print(UO.WaitingMenu());
```

<a name="entry-api-uo-waitingmenu-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- _world.ServerMenus.Snapshot().Length != 0을 읽습니다. 레거시 서버 메뉴는 일반 서버 검프 및 상황에 맞는 메뉴와 별개입니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitingMenu()))
    {
        UO.Print(UO.GetLastMenuItems());
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitingmenu-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 현재 로컬 상태를 읽습니다. 패키지, 대상 또는 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var before = UO.WaitingMenu();
        UO.Wait(500);
        var after = UO.WaitingMenu();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waitingmenu-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-waitingmenu-uowaitingmenu--uowaitingmenu"></a>
#### `UO.WaitingMenu()` — `UO.WaitingMenu()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingMenu`](KO-Runtime-Helpers-6#helper-65f2988ae4ec998c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitingMenu`](KO-Runtime-Helpers-A#helper-aaf35b54c1fdea1d): `bridge.WaitingMenu()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int WaitingMenu() => bridge.WaitingMenu();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-warmode"></a>

[Українська](UO-Commands-32#entry-api-uo-warmode) · [Русский](RU-UO-Commands-32#entry-api-uo-warmode) · [English](EN-UO-Commands-25#entry-api-uo-warmode) · [Deutsch](DE-UO-Commands-26#entry-api-uo-warmode) · [Français](FR-UO-Commands-27#entry-api-uo-warmode) · [Italiano](IT-UO-Commands-26#entry-api-uo-warmode) · [Español](ES-UO-Commands-26#entry-api-uo-warmode) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-warmode) · [日本語](JA-UO-Commands-29#entry-api-uo-warmode) · [한국어](KO-UO-Commands-27#entry-api-uo-warmode)

<a name="entry-api-uo-warmode-uowarmode"></a>
## UO.WarMode

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-warmode-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.WarMode();
void UO.WarMode(object? mode);
```

캐릭터의 전투 모드를 읽거나 쿼리합니다.

<a name="entry-api-uo-warmode-매개변수"></a>
### 매개변수

- `mode` — 선택적 int: 0는 비활성화되고 0이 아닌 값은 활성화됩니다. 인수가 없는 형식은 읽기만 합니다.

<a name="entry-api-uo-warmode-반환값"></a>
### 반환값

인수 없음 숫자 플래그 int: 1 - 현재 플레이어가 전투 모드에 있음, 0 - 평화 모드/플레이어 없음. 모드 - null에서는 결과가 없습니다.

<a name="entry-api-uo-warmode-동작"></a>
### 동작

- WarMode()는 Player.InWarMode를 로컬에서 읽습니다. WarMode(모드)는 선택한 모드로 GameActions.ToggleWarMode를 호출합니다. 플레이어가 없으면 요청이 실행되지 않습니다.
- 인수가 있는 양식의 결과를 변수에 할당하지 마십시오. 즉시 다시 읽는 것은 온라인 확인이 아닙니다.

<a name="entry-api-uo-warmode-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-warmode-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.WarMode();
UO.Print("WarMode: " + Convert.ToString(result));
```

<a name="entry-api-uo-warmode-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 캐릭터의 전투 모드를 읽거나 쿼리합니다.

```csharp
var active = UO.WarMode();
UO.Print(active);
```

<a name="entry-api-uo-warmode-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- WarMode()는 Player.InWarMode를 로컬에서 읽습니다. WarMode(모드)는 선택한 모드로 GameActions.ToggleWarMode를 호출합니다. 플레이어가 없으면 요청이 실행되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WarMode(1);
    UO.Wait(250);
    UO.Print(UO.WarMode());
    return null;
}
```

<a name="entry-api-uo-warmode-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 인수가 있는 양식의 결과를 변수에 할당하지 마십시오. 즉시 다시 읽는 것은 온라인 확인이 아닙니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var before = UO.WarMode();
        UO.WarMode(0);
        UO.Print(before);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-warmode-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-warmode-uowarmode--uowarmode"></a>
#### `UO.WarMode()` — `UO.WarMode()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.WarMode`](KO-Runtime-Helpers-2#helper-2663962ee080d5f2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarMode`](KO-Runtime-Helpers-0#helper-082bc053fa3c8409): `bridge.WarMode()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int WarMode() => bridge.WarMode();
```

<a name="entry-api-uo-warmode-uowarmodemode--uowarmodeinteger"></a>
#### `UO.WarMode(mode)` — `UO.WarMode(Integer)`

**매개변수:** `mode` (Integer)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.WarMode`](KO-Runtime-Helpers-5#helper-5d3d2d95f9f743bd).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarMode`](KO-Runtime-Helpers-E#helper-e56382f78bba2379): `bridge.WarMode(mode)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WarMode(int mode) => bridge.WarMode(mode);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-wearitem"></a>

[Українська](UO-Commands-32#entry-api-uo-wearitem) · [Русский](RU-UO-Commands-32#entry-api-uo-wearitem) · [English](EN-UO-Commands-25#entry-api-uo-wearitem) · [Deutsch](DE-UO-Commands-26#entry-api-uo-wearitem) · [Français](FR-UO-Commands-27#entry-api-uo-wearitem) · [Italiano](IT-UO-Commands-26#entry-api-uo-wearitem) · [Español](ES-UO-Commands-26#entry-api-uo-wearitem) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-wearitem) · [日本語](JA-UO-Commands-29#entry-api-uo-wearitem) · [한국어](KO-UO-Commands-27#entry-api-uo-wearitem)

<a name="entry-api-uo-wearitem-uowearitem"></a>
## UO.WearItem

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-wearitem-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.WearItem(object? layer, object? objID);
```

선택한 아이템을 캐릭터의 넘버 레이어에 장착합니다.

<a name="entry-api-uo-wearitem-매개변수"></a>
### 매개변수

- `layer` - 레이어 번호(예: 1 - 오른쪽, 2 - 왼쪽) Equip 및 Unequip도 "Rhand"와 같은 레이어 이름을 허용합니다. WearItem는 숫자 레이어를 사용합니다. 레이어는 아이템의 웨어러블 레이어와 일치해야 합니다. graphic도 아니고 ID도 아닙니다.
- `objID` - 로드된 특정 항목의 ID: 정수, 16진수 문자열, "lasttarget" 또는 이름 AddObject. 이것은 type가 아닙니다. 0x0F5E가 먼저 graphic의 검을 찾고 ID로 가져오는 예입니다.

<a name="entry-api-uo-wearitem-반환값"></a>
### 반환값

숫자 플래그 int: 1 (조건 충족) - 로컬 작업 허용, 0 (조건 충족 안 됨) - 거부. 이는 서버 확인도 아니고 ID도 아니고, 수량도 아닙니다. 나중에 서버가 실패할 수 있습니다. 답변 후 실제 장비를 확인하세요.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-wearitem-동작"></a>
### 동작

- 로드된 항목과 자유로운 손 드래그가 필요합니다. 제거할 때는 실제 배낭 self가 필요하며 예비 배낭 GrabBag은 사용되지 않습니다. 알 수 없거나 파손되었거나 부적합한 품목은 거부됩니다. 다른 사람의 항목은 UnequipItems를 통해 제거할 수 없습니다. 세트는 원자성 트랜잭션이 아닙니다.
- EquipItems/UnequipItems는 승인된 작업 이후 다음 요소 이전에 DressSpeed를 적용합니다. Disarm/Undress - 각 점유 레이어 다음. 출금은 캐리가 허용되는 경우 DropDelay를 추가로 존중합니다. 다른 런타임의 동일한 설정은 변경되지 않습니다. 가속은 서버 제한을 ​​무시하지 않습니다.
- 잘못된 호출 형식, 알 수 없는 레이어 이름 또는 숫자로 변환할 수 없는 값으로 인해 0 대신 스크립트 오류가 발생할 수 있습니다. 장비 스냅샷에는 이미 로드된 데이터만 포함됩니다. 어시스턴트에서는 ChangeAndConfirm 레이어=1가 오른손입니다. 또 다른 점은 실제 레이어를 전달하는 것입니다.
- [UO.EquipItems](KO-UO-Commands-06#entry-api-uo-equipitems) · [UO.UnequipItems](KO-UO-Commands-26#entry-api-uo-unequipitems) · [UO.DressSpeed](KO-UO-Commands-05#entry-api-uo-dressspeed) · [UO.DropDelay](KO-UO-Commands-05#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](KO-UO-Commands-20#entry-api-uo-objatlayerex)

<a name="entry-api-uo-wearitem-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-wearitem-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

```csharp
int item = UO.LastTarget();
if (item != 0)
    UO.Print("Accepted flag: " + Convert.ToString(UO.WearItem(1, item)));
```

<a name="entry-api-uo-wearitem-1-wearitem---하나의-선택된-항목-또는-레이어---직접-스크립트"></a>
#### 1. WearItem - 하나의 선택된 항목 또는 레이어 - 직접 스크립트

**매개변수와 실행 흐름:**

- 먼저, 게임에서 적절한 항목을 선택하세요: lasttarget - ID. Equip/WearItem 예에서 1 레이어에는 보조 무기가 필요합니다. Unequip(1)는 오른손을 제거합니다. Disarm/Undress 자체 고정 레이어를 사용하여 작동합니다. 거절 후에는 자동 재생이 되지 않습니다.

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.WearItem(1, item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-wearitem-2-wearitem---두-개의-항목-및-저장됨-id---스크립트-기능"></a>
#### 2. WearItem - 두 개의 항목 및 저장됨 ID - 스크립트 기능

**매개변수와 실행 흐름:**

- 장착 방법에 있어서 0x0F5E는 검의 예시이고, 0x1B76는 방패의 예시입니다. FindType는 배낭에 로드된 항목 중에서 해당 항목을 찾고, ASC는 반환된 16진수-ID를 변환합니다. 제거하려면 현재 레이어를 읽어야 합니다. 필요한 항목을 사용할 수 없으면 스크립트가 종료됩니다. 배열은 두 개의 ID를 저장합니다. 각 항목은 완전히 전송됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = Asc(UO.FindType(0x0F5E, -1, "backpack"), 0);
    var second = Asc(UO.FindType(0x1B76, -1, "backpack"), 0);
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    var firstOk = UO.WearItem(1, first);
    var secondOk = UO.WearItem(2, second);
    return firstOk != 0 && secondOk != 0;
    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-wearitem-3-wearitem---대기가-제한된-전체-기능---스크립트-클래스"></a>
#### 3. WearItem - 대기가 제한된 전체 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- ChangeAndConfirm는 명령을 한 번 실행합니다. 그런 다음 100ms의 일시 중지를 통해 최대 20회까지 실제 상태를 확인합니다. 1 - 검사 결과 예상 상태가 확인되었습니다. 0 - 실패 또는 만료된 대기입니다. 이는 새로운 내장 명령이 아닌 도우미의 결과입니다. 작업 자체를 호출하는 데에도 시간이 걸릴 수 있습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var item = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(item == 0))
        {
            return 0;
        }

        return ChangeAndConfirm(1, item);
        return null;
    }

    dynamic ChangeAndConfirm(dynamic layer, dynamic item)
    {
        if (Truth(item == 0))
        {
            return 0;
        }

        if (!(Truth(UO.WearItem(layer, item))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == item))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-wearitem-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-wearitem-uowearitemlayer-objid--uowearitemanyany"></a>
#### `UO.WearItem(layer, objID)` — `UO.WearItem(Any,Any)`

**매개변수:** `layer` (Any), `objID` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-A#helper-a3af1f402d37b20e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](KO-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "wearitem": return new InjectionValue(bridge.Equip(Arg(0), Arg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-weight"></a>

[Українська](UO-Commands-32#entry-api-uo-weight) · [Русский](RU-UO-Commands-32#entry-api-uo-weight) · [English](EN-UO-Commands-25#entry-api-uo-weight) · [Deutsch](DE-UO-Commands-26#entry-api-uo-weight) · [Français](FR-UO-Commands-27#entry-api-uo-weight) · [Italiano](IT-UO-Commands-26#entry-api-uo-weight) · [Español](ES-UO-Commands-26#entry-api-uo-weight) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-weight) · [日本語](JA-UO-Commands-29#entry-api-uo-weight) · [한국어](KO-UO-Commands-27#entry-api-uo-weight)

<a name="entry-api-uo-weight-uoweight"></a>
## UO.Weight

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-weight-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Weight();
```

캐릭터의 상태 카운터(현재 돌의 무게)를 읽습니다.

<a name="entry-api-uo-weight-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-weight-반환값"></a>
### 반환값

int — 돌의 현재 무게, 클라이언트 모델의 0..65535. 0는 실제 값이거나, 데이터가 없거나, 누락/파괴된 플레이어일 수 있습니다. 이는 bool, ID 또는 type가 아닌 수량입니다. 1는 성공이 아니라 하나의 단위를 의미합니다. 이 명령은 개체를 반복하지 않으며 배열을 반환하지 않습니다.

<a name="entry-api-uo-weight-동작"></a>
### 동작

- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- 게임 스레드에서 읽으면 Player가 필요합니다.Weight 현재 플레이어가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 장비가 정렬되지 않고, 보너스가 다시 계산되지 않으며, 상태가 요청되지 않으며, 업데이트를 기다리지 않습니다. 현재 유령은 파괴된 플레이어와 동일하지 않습니다.
- Weight는 서버가 보고한 총 무게를 돌로 읽습니다. 금액에 포함되는 신체, 장비 및 가방의 무게는 샤드의 규칙에 따라 결정됩니다. 팀은 컨테이너를 살펴보거나 품목 중량을 합산하거나 닫힌 가방을 업데이트하지 않습니다. 이는 개별 항목의 Weight 속성도 아니고 항목 개수도 아닙니다.
- CharacterStatus는 업데이트하기 전에 필요한 본문을 확인합니다. Weight는 자체 확장 상태인 슬롯 - type 3, Luck - type 4, 서버 WeightMax - type 5에서 사용할 수 있습니다. 선택적 카운터가 없는 컴팩트/오래된 패키지는 이전 캐시를 그대로 유지합니다. 새 플레이어는 처음부터 시작됩니다. 통화는 새로운 상태를 받았다는 것을 증명하지 않습니다.
- 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다. C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.

<a name="entry-api-uo-weight-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-weight-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Weight();
UO.Print("Weight: " + Convert.ToString(result));
```

<a name="entry-api-uo-weight-1-저장된-카운터-표시---직접-스크립트"></a>
#### 1. 저장된 카운터 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- value는 자신의 문자에 대한 인수 없는 호출을 한 번 저장합니다. Convert.ToString는 의미를 변경하지 않고 로그 번호의 형식을 지정합니다.

```csharp
var value = UO.Weight();
UO.Print("Weight: " + Convert.ToString(value));
```

<a name="entry-api-uo-weight-2-변화-관찰---스크립트-기능"></a>
#### 2. 변화 관찰 - 스크립트 기능

**매개변수와 실행 흐름:**

- UO.Wait(500)는 500 밀리초 단위로 전후를 구분합니다. 차이는 양수, 0 또는 음수일 수 있습니다. 중간 업데이트 및 캐릭터 변경은 생략될 수 있습니다. 일시 정지가 그 예입니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Weight();
    await Delay(500);
    var after = UO.Weight();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-weight-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- CanCarry(extra)는 스톤에 추가 가중치를 부여합니다. 10는 예시이며 스택 개수는 아닙니다. 음수 추가, 플레이어 없음 또는 최대 <= 0를 거부하고 현재 무게와 제한을 읽은 다음 bool를 반환합니다: true 또는 false를 추가 <= 최대 - 현재로 반환합니다. 빼기는 현재 + 추가 오버플로를 방지합니다. 오버로드되면 extra=0의 경우에도 결과는 false입니다. 이는 서버 확인이 아닌 로컬 평가입니다. 읽기는 원자적이지 않으며 0 가중치를 알 수 없습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(Truth(CanCarry(10)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic CanCarry(dynamic extra)
    {
        if (Truth(extra < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.Weight();
        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extra <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-weight-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-weight-uoweight--uoweight"></a>
#### `UO.Weight()` — `UO.Weight()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-6#helper-6e37075a9fed271e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Weight`](KO-Runtime-Helpers-B#helper-ba8d744b2c98ef05): `bridge.Weight`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "weight": return new InjectionValue(bridge.Weight);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-worldnum"></a>

[Українська](UO-Commands-32#entry-api-uo-worldnum) · [Русский](RU-UO-Commands-32#entry-api-uo-worldnum) · [English](EN-UO-Commands-25#entry-api-uo-worldnum) · [Deutsch](DE-UO-Commands-26#entry-api-uo-worldnum) · [Français](FR-UO-Commands-27#entry-api-uo-worldnum) · [Italiano](IT-UO-Commands-26#entry-api-uo-worldnum) · [Español](ES-UO-Commands-26#entry-api-uo-worldnum) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-worldnum) · [日本語](JA-UO-Commands-29#entry-api-uo-worldnum) · [한국어](KO-UO-Commands-27#entry-api-uo-worldnum)

<a name="entry-api-uo-worldnum-uoworldnum"></a>
## UO.WorldNum

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-worldnum-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.WorldNum();
```

클라이언트 모델에서 현재 카드 번호를 읽습니다.

<a name="entry-api-uo-worldnum-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-worldnum-반환값"></a>
### 반환값

int — 클라이언트의 현재 카드 색인, 일반적으로 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas, 4=Tokuno, 5=Ter Mur. 사용자 서버는 다른 카드 세트를 사용할 수 있습니다. 0는 오류 징후가 아닌 본격적인 지도입니다.

<a name="entry-api-uo-worldnum-동작"></a>
### 동작

- 이미 수신된 로컬 데이터를 읽습니다. 요청은 공개 상태가 아니며 서버가 업데이트를 보내도록 강제하지 않습니다. 사망, 맵 전환 또는 객체 삭제 후 두 호출 사이에 값이 변경될 수 있습니다.
- C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-worldnum-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-worldnum-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.WorldNum();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-worldnum-1-캐릭터의-현재-값-표시---직접-스크립트"></a>
#### 1. 캐릭터의 현재 값 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self를 참조합니다. 현재 카드 번호가 값에 저장됩니다.
- Convert.ToString는 출력할 숫자를 변환하며 결과의 의미를 변경하지 않습니다.

```csharp
var value = UO.WorldNum();
UO.Print("WorldNum: " + Convert.ToString(value));
```

<a name="entry-api-uo-worldnum-2-응용-프로그램-유효성-검사에-값-사용---스크립트-기능"></a>
#### 2. 응용 프로그램 유효성 검사에 값 사용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 인수 없이 값을 한 번 읽습니다. 표시된 계산이나 조건에는 현재 카드 번호가 사용됩니다.
- 숫자 임계값은 스크립트 조건의 예이며 새로운 클라이언트 제한이 아닙니다. 필드에는 위에 설명된 서버 단위 및 제한 사항이 저장됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.WorldNum();
    var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), value);
    UO.Print("Land record length: " + Convert.ToString(ArrayLength(land)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-worldnum-3-1초만에-변화를-지켜보세요---스크립트-클래스"></a>
#### 3. 1초만에 변화를 지켜보세요 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 인수가 없는 두 호출 모두 현재 값을 읽습니다. UO.Wait(1000)는 샷 사이에 밀리초 단위로 일시 중지를 제공합니다.
- 비교되는 변경 사항은 현재 카드의 번호입니다. 예는 세상의 어떤 것도 바꾸지 않으며 끝없이 기다리지도 않습니다. 이 초 내의 이벤트가 누락될 수 있습니다.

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
        var before = UO.WorldNum();
        await Delay(1000);
        var after = UO.WorldNum();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-worldnum-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-worldnum-uoworldnum--uoworldnum"></a>
#### `UO.WorldNum()` — `UO.WorldNum()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#helper-9e8aa075762c2ad0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](KO-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "worldnum": return new InjectionValue(bridge.WorldNumber);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-x"></a>

[Українська](UO-Commands-32#entry-api-uo-x) · [Русский](RU-UO-Commands-32#entry-api-uo-x) · [English](EN-UO-Commands-25#entry-api-uo-x) · [Deutsch](DE-UO-Commands-27#entry-api-uo-x) · [Français](FR-UO-Commands-27#entry-api-uo-x) · [Italiano](IT-UO-Commands-26#entry-api-uo-x) · [Español](ES-UO-Commands-26#entry-api-uo-x) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-x) · [日本語](JA-UO-Commands-29#entry-api-uo-x) · [한국어](KO-UO-Commands-27#entry-api-uo-x)

<a name="entry-api-uo-x-uox"></a>
## UO.X

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-x-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.X();
```

클라이언트 모델에서 X 좌표를 읽습니다.

<a name="entry-api-uo-x-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-x-반환값"></a>
### 반환값

int — 로드된 객체의 좌표 X. 캐릭터/월드 아이템의 경우 이는 월드 셀입니다. 가방에 들어 있는 품목의 경우 이는 컨테이너 내부의 좌표입니다. 알 수 없는 개체는 0을 제공하지만 X=0도 허용됩니다.

<a name="entry-api-uo-x-동작"></a>
### 동작

- 이미 수신된 로컬 데이터를 읽습니다. 요청은 공개 상태가 아니며 서버가 업데이트를 보내도록 강제하지 않습니다. 사망, 맵 전환 또는 객체 삭제 후 두 호출 사이에 값이 변경될 수 있습니다.
- C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-x-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-x-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.X();
UO.Print("X: " + Convert.ToString(result));
```

<a name="entry-api-uo-x-1-캐릭터의-현재-값-표시---직접-스크립트"></a>
#### 1. 캐릭터의 현재 값 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self를 참조합니다. x 좌표는 value에 저장됩니다.
- Convert.ToString는 출력할 숫자를 변환하며 결과의 의미를 변경하지 않습니다.

```csharp
var value = UO.X();
UO.Print("X: " + Convert.ToString(value));
```

<a name="entry-api-uo-x-2-응용-프로그램-유효성-검사에-값-사용---스크립트-기능"></a>
#### 2. 응용 프로그램 유효성 검사에 값 사용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 인수 없이 값을 한 번 읽습니다. x 좌표는 표시된 계산 또는 조건에 사용됩니다.
- 숫자 임계값은 스크립트 조건의 예이며 새로운 클라이언트 제한이 아닙니다. 필드에는 위에 설명된 서버 단위 및 제한 사항이 저장됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.X();
    UO.Print("Two tiles east would be X=" + Convert.ToString(value + 2));
    return null;
}
```

<a name="entry-api-uo-x-3-1초만에-변화를-지켜보세요---스크립트-클래스"></a>
#### 3. 1초만에 변화를 지켜보세요 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 인수가 없는 두 호출 모두 현재 값을 읽습니다. UO.Wait(1000)는 샷 사이에 밀리초 단위로 일시 중지를 제공합니다.
- 변경 사항은 X 좌표와 비교됩니다. 이 예는 세상의 어떤 것도 바꾸지 않으며 무한정 기다리지 않습니다. 이 초 내의 이벤트가 누락될 수 있습니다.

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
        var before = UO.X();
        await Delay(1000);
        var after = UO.X();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-x-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-x-uox--uox"></a>
#### `UO.X()` — `UO.X()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [X]`](KO-Runtime-Helpers-2#helper-2bb7984554dd8617).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](KO-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetX(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-y"></a>

[Українська](UO-Commands-32#entry-api-uo-y) · [Русский](RU-UO-Commands-32#entry-api-uo-y) · [English](EN-UO-Commands-25#entry-api-uo-y) · [Deutsch](DE-UO-Commands-27#entry-api-uo-y) · [Français](FR-UO-Commands-27#entry-api-uo-y) · [Italiano](IT-UO-Commands-26#entry-api-uo-y) · [Español](ES-UO-Commands-26#entry-api-uo-y) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-y) · [日本語](JA-UO-Commands-29#entry-api-uo-y) · [한국어](KO-UO-Commands-27#entry-api-uo-y)

<a name="entry-api-uo-y-uoy"></a>
## UO.Y

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-y-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Y();
```

클라이언트 모델에서 Y 좌표를 읽습니다.

<a name="entry-api-uo-y-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-y-반환값"></a>
### 반환값

int — 로드된 객체의 Y 좌표입니다. 캐릭터/월드 아이템의 경우 월드 셀이고, 가방에 있는 아이템의 경우 컨테이너 내부 위치입니다. 알 수 없는 개체는 0를 제공합니다.

<a name="entry-api-uo-y-동작"></a>
### 동작

- 이미 수신된 로컬 데이터를 읽습니다. 요청은 공개 상태가 아니며 서버가 업데이트를 보내도록 강제하지 않습니다. 사망, 맵 전환 또는 객체 삭제 후 두 호출 사이에 값이 변경될 수 있습니다.
- C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-y-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-y-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Y();
UO.Print("Y: " + Convert.ToString(result));
```

<a name="entry-api-uo-y-1-캐릭터의-현재-값-표시---직접-스크립트"></a>
#### 1. 캐릭터의 현재 값 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self를 참조합니다. y 좌표는 값에 저장됩니다.
- Convert.ToString는 출력할 숫자를 변환하며 결과의 의미를 변경하지 않습니다.

```csharp
var value = UO.Y();
UO.Print("Y: " + Convert.ToString(value));
```

<a name="entry-api-uo-y-2-응용-프로그램-유효성-검사에-값-사용---스크립트-기능"></a>
#### 2. 응용 프로그램 유효성 검사에 값 사용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 인수 없이 값을 한 번 읽습니다. y 좌표는 표시된 계산 또는 조건에 사용됩니다.
- 숫자 임계값은 스크립트 조건의 예이며 새로운 클라이언트 제한이 아닙니다. 필드에는 위에 설명된 서버 단위 및 제한 사항이 저장됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Y();
    UO.Print("Two tiles south would be Y=" + Convert.ToString(value + 2));
    return null;
}
```

<a name="entry-api-uo-y-3-1초만에-변화를-지켜보세요---스크립트-클래스"></a>
#### 3. 1초만에 변화를 지켜보세요 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 인수가 없는 두 호출 모두 현재 값을 읽습니다. UO.Wait(1000)는 샷 사이에 밀리초 단위로 일시 중지를 제공합니다.
- 변경 사항은 Y 좌표와 비교됩니다. 이 예는 세상의 어떤 것도 바꾸지 않으며 무한정 기다리지 않습니다. 이 초 내의 이벤트가 누락될 수 있습니다.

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
        var before = UO.Y();
        await Delay(1000);
        var after = UO.Y();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-y-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-y-uoy--uoy"></a>
#### `UO.Y()` — `UO.Y()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Y]`](KO-Runtime-Helpers-2#helper-257d48171c4454ff).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](KO-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetY(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-z"></a>

[Українська](UO-Commands-32#entry-api-uo-z) · [Русский](RU-UO-Commands-32#entry-api-uo-z) · [English](EN-UO-Commands-25#entry-api-uo-z) · [Deutsch](DE-UO-Commands-27#entry-api-uo-z) · [Français](FR-UO-Commands-27#entry-api-uo-z) · [Italiano](IT-UO-Commands-26#entry-api-uo-z) · [Español](ES-UO-Commands-26#entry-api-uo-z) · [繁體中文](ZH-TW-UO-Commands-24#entry-api-uo-z) · [日本語](JA-UO-Commands-29#entry-api-uo-z) · [한국어](KO-UO-Commands-27#entry-api-uo-z)

<a name="entry-api-uo-z-uoz"></a>
## UO.Z

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-z-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Z();
```

클라이언트 모델에서 Z 높이를 읽습니다.

<a name="entry-api-uo-z-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-z-반환값"></a>
### 반환값

int는 월드 단위로 나타낸 객체의 높이이며 일반적으로 -128..127입니다. 이것은 층수나 장비의 레이어가 아닙니다. 0는 실제 높이일 수도 있고 물체가 없는 결과일 수도 있습니다.

<a name="entry-api-uo-z-동작"></a>
### 동작

- 이미 수신된 로컬 데이터를 읽습니다. 요청은 공개 상태가 아니며 서버가 업데이트를 보내도록 강제하지 않습니다. 사망, 맵 전환 또는 객체 삭제 후 두 호출 사이에 값이 변경될 수 있습니다.
- C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-z-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-z-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Z();
UO.Print("Z: " + Convert.ToString(result));
```

<a name="entry-api-uo-z-1-캐릭터의-현재-값-표시---직접-스크립트"></a>
#### 1. 캐릭터의 현재 값 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self를 참조합니다. z 높이는 값에 저장됩니다.
- Convert.ToString는 출력할 숫자를 변환하며 결과의 의미를 변경하지 않습니다.

```csharp
var value = UO.Z();
UO.Print("Z: " + Convert.ToString(value));
```

<a name="entry-api-uo-z-2-응용-프로그램-유효성-검사에-값-사용---스크립트-기능"></a>
#### 2. 응용 프로그램 유효성 검사에 값 사용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 인수 없이 값을 한 번 읽습니다. z 높이는 표시된 계산 또는 조건에 사용됩니다.
- 숫자 임계값은 스크립트 조건의 예이며 새로운 클라이언트 제한이 아닙니다. 필드에는 위에 설명된 서버 단위 및 제한 사항이 저장됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Z();
    var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
    if (Truth(ArrayLength(land) >= 3))
    {
        UO.Print("Height above land: " + Convert.ToString(value - land[1]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-z-3-1초만에-변화를-지켜보세요---스크립트-클래스"></a>
#### 3. 1초만에 변화를 지켜보세요 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 인수가 없는 두 호출 모두 현재 값을 읽습니다. UO.Wait(1000)는 샷 사이에 밀리초 단위로 일시 중지를 제공합니다.
- 비교된 변경 사항은 높이 Z입니다. 예는 세상의 어떤 것도 바꾸지 않으며 끝없이 기다리지도 않습니다. 이 초 내의 이벤트가 누락될 수 있습니다.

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
        var before = UO.Z();
        await Delay(1000);
        var after = UO.Z();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-z-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-z-uoz--uoz"></a>
#### `UO.Z()` — `UO.Z()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Z]`](KO-Runtime-Helpers-4#helper-459ab911d199795e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](KO-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetZ(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-movebetweentwocorners"></a>

<a name="entry-api-uo-movebetweentwocorners-uomovebetweentwocorners"></a>
## UO.moveBetweenTwoCorners

[Українська](UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Русский](RU-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [English](EN-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Français](FR-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Español](ES-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [日本語](JA-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [한국어](KO-UO-Topic-movement-Part-2#uo-movebetweentwocorners)

<a name="entry-api-uo-movebetweentwocorners-uo-movebetweentwocorners-c-시그니처"></a>
<a name="entry-api-uo-movebetweentwocorners-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.moveBetweenTwoCorners();
dynamic UO.moveBetweenTwoCorners(object? value);
```

두 개의 측면 사각형이 차단된 대각선 해상도입니다.

<a name="entry-api-uo-movebetweentwocorners-uo-movebetweentwocorners-매개변수"></a>
<a name="entry-api-uo-movebetweentwocorners-매개변수"></a>
### 매개변수

- `value` — 선택적인 새 값입니다. 0 금지, 0이 아닌 값은 1가 됩니다. 서버는 클라이언트 구성에 관계없이 이러한 전달을 거부할 수 있습니다.

<a name="entry-api-uo-movebetweentwocorners-uo-movebetweentwocorners-반환값"></a>
<a name="entry-api-uo-movebetweentwocorners-반환값"></a>
### 반환값

int - 현재 저장된 값. 인수 없이는 읽기만 합니다. 인수를 사용하면 위의 규칙을 적용한 후 값을 반환합니다. 이것은 움직임의 결과가 아니라 설정입니다.

<a name="entry-api-uo-movebetweentwocorners-uo-movebetweentwocorners-동작"></a>
<a name="entry-api-uo-movebetweentwocorners-동작"></a>
### 동작

- 설정은 런타임 상태에 저장되며 시작 시 해당 명령에 의해 사용됩니다. 변경 사항은 이미 빌드된 경로를 자동으로 덮어쓰지 않습니다.
- 정상적으로 완료되면 원래 값을 반환하는 것으로 표시됩니다. 충돌 후에는 다음 복구 라인이 실행되지 않습니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-movebetweentwocorners-uo-movebetweentwocorners-독립-실행-c-스크립트"></a>
<a name="entry-api-uo-movebetweentwocorners-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-movebetweentwocorners-uo-movebetweentwocorners-간단한-예제"></a>
<a name="entry-api-uo-movebetweentwocorners-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.moveBetweenTwoCorners();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-movebetweentwocorners-uo-movebetweentwocorners-1-읽기-설정---직접-스크립트"></a>
<a name="entry-api-uo-movebetweentwocorners-1-읽기-설정---직접-스크립트"></a>
#### 1. 읽기 설정 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없으며 상태가 변경되지 않습니다.
- value는 이 설정의 숫자 값입니다.

```csharp
var value = UO.moveBetweenTwoCorners();
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-movebetweentwocorners-uo-movebetweentwocorners-2-명시적-값-설정---스크립트-기능"></a>
<a name="entry-api-uo-movebetweentwocorners-2-명시적-값-설정---스크립트-기능"></a>
#### 2. 명시적 값 설정 - 스크립트 기능

**매개변수와 실행 흐름:**

- 값=0. 0 금지, 0이 아닌 값은 1가 됩니다. 서버는 클라이언트 구성에 관계없이 이러한 전달을 거부할 수 있습니다.
- 적용된 값은 목표의 성공적인 달성이 아닌 저장된 값을 나타냅니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveBetweenTwoCorners(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="entry-api-uo-movebetweentwocorners-uo-movebetweentwocorners-명령-구현"></a>
<a name="entry-api-uo-movebetweentwocorners-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-movebetweentwocorners-uo-movebetweentwocorners-uomovebetweentwocorners--uomovebetweentwocorners"></a>
<a name="entry-api-uo-movebetweentwocorners-uomovebetweentwocorners--uomovebetweentwocorners"></a>
#### `UO.moveBetweenTwoCorners()` — `UO.moveBetweenTwoCorners()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#helper-95999ac8bffaeeb1).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "movebetweentwocorners":

                    if (arguments.Length > 0) state.MoveBetweenTwoCorners = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.MoveBetweenTwoCorners);
```

<a name="entry-api-uo-movebetweentwocorners-uo-movebetweentwocorners-uomovebetweentwocornersvalue--uomovebetweentwocornersany"></a>
<a name="entry-api-uo-movebetweentwocorners-uomovebetweentwocornersvalue--uomovebetweentwocornersany"></a>
#### `UO.moveBetweenTwoCorners(value)` — `UO.moveBetweenTwoCorners(Any)`

**매개변수:** `value` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#helper-95999ac8bffaeeb1).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "movebetweentwocorners":

                    if (arguments.Length > 0) state.MoveBetweenTwoCorners = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.MoveBetweenTwoCorners);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-movebetweentwocorners-uo-movecheckstamina"></a>


<a name="entry-api-uo-movecheckstamina"></a>

<a name="entry-api-uo-movecheckstamina-uo-movecheckstamina"></a>
<a name="entry-api-uo-movecheckstamina-uomovecheckstamina"></a>
## UO.moveCheckStamina

[진입점 구현](KO-Runtime-Entry-Points#entry-uo-movecheckstamina)

[Українська](UO-Topic-movement-Part-2#uo-movecheckstamina) · [English](EN-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Русский](RU-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Français](FR-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Español](ES-UO-Topic-movement-Part-2#uo-movecheckstamina) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movecheckstamina) · [日本語](JA-UO-Topic-movement-Part-2#uo-movecheckstamina) · [한국어](KO-UO-Topic-movement-Part-2#uo-movecheckstamina)

<a name="entry-api-uo-movecheckstamina-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.moveCheckStamina();
dynamic UO.moveCheckStamina(object? value);
```

<a name="entry-api-uo-movecheckstamina-목적"></a>
### 목적

이 실행의 이동 최소 기력.

<a name="entry-api-uo-movecheckstamina-매개변수"></a>
### 매개변수

`value` — 이 실행의 이동 최소 기력. `0…int.MaxValue`.

<a name="entry-api-uo-movecheckstamina-반환값"></a>
### 반환값

`dynamic` → CLR `int`: `UO.moveCheckStamina()` / `UO.moveCheckStamina(value)`.

기본값: `0`.

<a name="entry-api-uo-movecheckstamina-적용-범위"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-movecheckstamina-실제-동작"></a>
### 실제 동작

`InjectionRuntimeState.MoveCheckStamina → Pathfinder / PlayerMobile.Walk`.

이 실행에서 true는 `moveCheckStamina=0`, false는 1을 설정합니다. 캐릭터 통과는 별도의 `moveThroughNPC` 기준을 사용하며 GUI IgnoreStamina가 명시값을 대체하지 않습니다. 서버는 이동을 거부할 수 있습니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="entry-api-uo-movecheckstamina-독립-실행-예제"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
int threshold = Convert.ToInt32(UO.moveCheckStamina());
UO.Print("Local minimum stamina: " + threshold);
```

```csharp
UO.moveCheckStamina(25);
UO.Print("Explicit minimum: " + UO.moveCheckStamina());
UO.IgnoreStaminaCheck(true);
UO.Print("Ignore maps to zero: " + UO.moveCheckStamina());
```

<a name="entry-api-uo-movecheckstamina-채팅에서-실행"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,moveCheckStamina 0
```


<a name="entry-api-uo-moveheuristicmult"></a>

<a name="entry-api-uo-moveheuristicmult-uomoveheuristicmult"></a>
## UO.moveHeuristicMult

[Українська](UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [English](EN-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Français](FR-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Español](ES-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveheuristicmult)

<a name="entry-api-uo-moveheuristicmult-uo-moveheuristicmult-c-시그니처"></a>
<a name="entry-api-uo-moveheuristicmult-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.moveHeuristicMult();
dynamic UO.moveHeuristicMult(object? value);
```

패스파인더 경험적 승수(%)입니다.

<a name="entry-api-uo-moveheuristicmult-uo-moveheuristicmult-매개변수"></a>
<a name="entry-api-uo-moveheuristicmult-매개변수"></a>
### 매개변수

- `value` — 선택적인 새 값입니다. 정수 >=0는 보존됩니다. 적어도 1를 검색하기 전에. 100 값은 일반적인 추정치에 해당합니다. >100는 최소 비용 보장 없이 더 빠른 검색을 선호할 수 있습니다. Optimized=false인 경우 1가 사용됩니다.

<a name="entry-api-uo-moveheuristicmult-uo-moveheuristicmult-반환값"></a>
<a name="entry-api-uo-moveheuristicmult-반환값"></a>
### 반환값

int - 현재 저장된 값. 인수 없이는 읽기만 합니다. 인수를 사용하면 위의 규칙을 적용한 후 값을 반환합니다. 이것은 움직임의 결과가 아니라 설정입니다.

<a name="entry-api-uo-moveheuristicmult-uo-moveheuristicmult-동작"></a>
<a name="entry-api-uo-moveheuristicmult-동작"></a>
### 동작

- 설정은 런타임 상태에 저장되며 시작 시 해당 명령에 의해 사용됩니다. 변경 사항은 이미 빌드된 경로를 자동으로 덮어쓰지 않습니다.
- 정상적으로 완료되면 원래 값을 반환하는 것으로 표시됩니다. 충돌 후에는 다음 복구 라인이 실행되지 않습니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-moveheuristicmult-uo-moveheuristicmult-독립-실행-c-스크립트"></a>
<a name="entry-api-uo-moveheuristicmult-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-moveheuristicmult-uo-moveheuristicmult-간단한-예제"></a>
<a name="entry-api-uo-moveheuristicmult-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.moveHeuristicMult();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-moveheuristicmult-uo-moveheuristicmult-1-읽기-설정---직접-스크립트"></a>
<a name="entry-api-uo-moveheuristicmult-1-읽기-설정---직접-스크립트"></a>
#### 1. 읽기 설정 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없으며 상태가 변경되지 않습니다.
- value는 이 설정의 숫자 값입니다.

```csharp
var value = UO.moveHeuristicMult();
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-moveheuristicmult-uo-moveheuristicmult-2-명시적-값-설정---스크립트-기능"></a>
<a name="entry-api-uo-moveheuristicmult-2-명시적-값-설정---스크립트-기능"></a>
#### 2. 명시적 값 설정 - 스크립트 기능

**매개변수와 실행 흐름:**

- 값=100. 정수 >=0는 보존됩니다. 적어도 1를 검색하기 전에. 100 값은 일반적인 추정치에 해당합니다. >100는 최소 비용 보장 없이 더 빠른 검색을 선호할 수 있습니다. Optimized=false인 경우 1가 사용됩니다.
- 적용된 값은 목표의 성공적인 달성이 아닌 저장된 값을 나타냅니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveHeuristicMult(100);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="entry-api-uo-moveheuristicmult-uo-moveheuristicmult-명령-구현"></a>
<a name="entry-api-uo-moveheuristicmult-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-moveheuristicmult-uo-moveheuristicmult-uomoveheuristicmult--uomoveheuristicmult"></a>
<a name="entry-api-uo-moveheuristicmult-uomoveheuristicmult--uomoveheuristicmult"></a>
#### `UO.moveHeuristicMult()` — `UO.moveHeuristicMult()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#helper-9c7bfc3f94bf2071).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "moveheuristicmult": if (arguments.Length > 0) state.MoveHeuristicMultiplier = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveHeuristicMultiplier);
```

<a name="entry-api-uo-moveheuristicmult-uo-moveheuristicmult-uomoveheuristicmultvalue--uomoveheuristicmultany"></a>
<a name="entry-api-uo-moveheuristicmult-uomoveheuristicmultvalue--uomoveheuristicmultany"></a>
#### `UO.moveHeuristicMult(value)` — `UO.moveHeuristicMult(Any)`

**매개변수:** `value` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#helper-9c7bfc3f94bf2071).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "moveheuristicmult": if (arguments.Length > 0) state.MoveHeuristicMultiplier = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveHeuristicMultiplier);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-moveheuristicmult-uo-moveopendoor"></a>


<a name="entry-api-uo-moveopendoor"></a>

<a name="entry-api-uo-moveopendoor-uomoveopendoor"></a>
## UO.moveOpenDoor

[Українська](UO-Topic-movement-Part-2#uo-moveopendoor) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveopendoor) · [English](EN-UO-Topic-movement-Part-2#uo-moveopendoor) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveopendoor) · [Français](FR-UO-Topic-movement-Part-2#uo-moveopendoor) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveopendoor) · [Español](ES-UO-Topic-movement-Part-2#uo-moveopendoor) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveopendoor) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveopendoor) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveopendoor)

<a name="entry-api-uo-moveopendoor-uo-moveopendoor-c-시그니처"></a>
<a name="entry-api-uo-moveopendoor-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.moveOpenDoor();
dynamic UO.moveOpenDoor(object? value);
```

이동 방향으로 문을 열려고 시도합니다.

<a name="entry-api-uo-moveopendoor-uo-moveopendoor-매개변수"></a>
<a name="entry-api-uo-moveopendoor-매개변수"></a>
### 매개변수

- `value` — 선택적인 새 값입니다. 0가 꺼지고 0이 아닌 값은 1가 됩니다. MoveXYZ의 명시적인 openDoors는 호출 기간 동안 이 플래그를 대체합니다.

<a name="entry-api-uo-moveopendoor-uo-moveopendoor-반환값"></a>
<a name="entry-api-uo-moveopendoor-반환값"></a>
### 반환값

int - 현재 저장된 값. 인수 없이는 읽기만 합니다. 인수를 사용하면 위의 규칙을 적용한 후 값을 반환합니다. 이것은 움직임의 결과가 아니라 설정입니다.

<a name="entry-api-uo-moveopendoor-uo-moveopendoor-동작"></a>
<a name="entry-api-uo-moveopendoor-동작"></a>
### 동작

- 설정은 런타임 상태에 저장되며 시작 시 해당 명령에 의해 사용됩니다. 변경 사항은 이미 빌드된 경로를 자동으로 덮어쓰지 않습니다.
- 정상적으로 완료되면 원래 값을 반환하는 것으로 표시됩니다. 충돌 후에는 다음 복구 라인이 실행되지 않습니다.
- 기본값은 0입니다. 1에서 도어 셀은 A* 동안 통과 가능한 것으로 간주됩니다. 특정 인접한 문을 열려고 하는 시도는 계단 이전에 이루어집니다. 알려진 문 객체가 없으면 OpenDoor 쿼리가 사용됩니다.
- 이 플래그 자체는 문을 닫지 않습니다. `UO.AutoCloseDoors(true)`는 이 실행이 이동할 때 자동으로 문을 닫고, `UO.AutoCloseDoorDelayMs(...)`는 지연 시간을 설정합니다. 이 스크립트 설정은 GUI와 독립적입니다. 잠긴 문이나 서버의 거부로 경로를 완료하지 못할 수 있습니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-moveopendoor-uo-moveopendoor-독립-실행-c-스크립트"></a>
<a name="entry-api-uo-moveopendoor-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-moveopendoor-uo-moveopendoor-간단한-예제"></a>
<a name="entry-api-uo-moveopendoor-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.moveOpenDoor();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-moveopendoor-uo-moveopendoor-1-읽기-설정---직접-스크립트"></a>
<a name="entry-api-uo-moveopendoor-1-읽기-설정---직접-스크립트"></a>
#### 1. 읽기 설정 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없으며 상태가 변경되지 않습니다.
- value는 이 설정의 숫자 값입니다.

```csharp
var value = UO.moveOpenDoor();
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-moveopendoor-uo-moveopendoor-2-명시적-값-설정---스크립트-기능"></a>
<a name="entry-api-uo-moveopendoor-2-명시적-값-설정---스크립트-기능"></a>
#### 2. 명시적 값 설정 - 스크립트 기능

**매개변수와 실행 흐름:**

- 값=1. 0가 꺼지고 0이 아닌 값은 1가 됩니다. MoveXYZ의 명시적인 openDoors는 통화 기간 동안 이 플래그를 대체합니다.
- 적용된 값은 목표의 성공적인 달성이 아닌 저장된 값을 나타냅니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveOpenDoor(1);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="entry-api-uo-moveopendoor-uo-moveopendoor-autoclose-example"></a>
<a name="entry-api-uo-moveopendoor-예제-문-열기와-자동-닫기"></a>
### 예제: 문 열기와 자동 닫기


<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moveopendoor-uo-moveopendoor-명령-구현"></a>
<a name="entry-api-uo-moveopendoor-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-moveopendoor-uo-moveopendoor-uomoveopendoor--uomoveopendoor"></a>
<a name="entry-api-uo-moveopendoor-uomoveopendoor--uomoveopendoor"></a>
#### `UO.moveOpenDoor()` — `UO.moveOpenDoor()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-0#helper-02921e12b30a84e0).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "moveopendoor": if (arguments.Length > 0) state.MoveOpenDoor = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveOpenDoor);
```

<a name="entry-api-uo-moveopendoor-uo-moveopendoor-uomoveopendoorvalue--uomoveopendoorany"></a>
<a name="entry-api-uo-moveopendoor-uomoveopendoorvalue--uomoveopendoorany"></a>
#### `UO.moveOpenDoor(value)` — `UO.moveOpenDoor(Any)`

**매개변수:** `value` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-0#helper-02921e12b30a84e0).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "moveopendoor": if (arguments.Length > 0) state.MoveOpenDoor = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveOpenDoor);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-moveopendoor-uo-movethroughcorner"></a>


<a name="entry-api-uo-movethroughcorner"></a>

<a name="entry-api-uo-movethroughcorner-uomovethroughcorner"></a>
## UO.moveThroughCorner

[Українська](UO-Topic-movement-Part-2#uo-movethroughcorner) · [Русский](RU-UO-Topic-movement-Part-2#uo-movethroughcorner) · [English](EN-UO-Topic-movement-Part-2#uo-movethroughcorner) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movethroughcorner) · [Français](FR-UO-Topic-movement-Part-2#uo-movethroughcorner) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movethroughcorner) · [Español](ES-UO-Topic-movement-Part-2#uo-movethroughcorner) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movethroughcorner) · [日本語](JA-UO-Topic-movement-Part-2#uo-movethroughcorner) · [한국어](KO-UO-Topic-movement-Part-2#uo-movethroughcorner)

<a name="entry-api-uo-movethroughcorner-uo-movethroughcorner-c-시그니처"></a>
<a name="entry-api-uo-movethroughcorner-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.moveThroughCorner();
dynamic UO.moveThroughCorner(object? value);
```

한쪽 셀이 차단된 셀 사이의 대각선 해상도입니다.

<a name="entry-api-uo-movethroughcorner-uo-movethroughcorner-매개변수"></a>
<a name="entry-api-uo-movethroughcorner-매개변수"></a>
### 매개변수

- `value` — 선택적인 새 값입니다. 0 금지, 0이 아닌 값은 1가 됩니다. 양쪽 사각형이 막히면 moveBetweenTwoCorners가 적용됩니다.

<a name="entry-api-uo-movethroughcorner-uo-movethroughcorner-반환값"></a>
<a name="entry-api-uo-movethroughcorner-반환값"></a>
### 반환값

int - 현재 저장된 값. 인수 없이는 읽기만 합니다. 인수를 사용하면 위의 규칙을 적용한 후 값을 반환합니다. 이것은 움직임의 결과가 아니라 설정입니다.

<a name="entry-api-uo-movethroughcorner-uo-movethroughcorner-동작"></a>
<a name="entry-api-uo-movethroughcorner-동작"></a>
### 동작

- 설정은 런타임 상태에 저장되며 시작 시 해당 명령에 의해 사용됩니다. 변경 사항은 이미 빌드된 경로를 자동으로 덮어쓰지 않습니다.
- 정상적으로 완료되면 원래 값을 반환하는 것으로 표시됩니다. 충돌 후에는 다음 복구 라인이 실행되지 않습니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-movethroughcorner-uo-movethroughcorner-독립-실행-c-스크립트"></a>
<a name="entry-api-uo-movethroughcorner-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-movethroughcorner-uo-movethroughcorner-간단한-예제"></a>
<a name="entry-api-uo-movethroughcorner-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.moveThroughCorner();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-movethroughcorner-uo-movethroughcorner-1-읽기-설정---직접-스크립트"></a>
<a name="entry-api-uo-movethroughcorner-1-읽기-설정---직접-스크립트"></a>
#### 1. 읽기 설정 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없으며 상태가 변경되지 않습니다.
- value는 이 설정의 숫자 값입니다.

```csharp
var value = UO.moveThroughCorner();
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-movethroughcorner-uo-movethroughcorner-2-명시적-값-설정---스크립트-기능"></a>
<a name="entry-api-uo-movethroughcorner-2-명시적-값-설정---스크립트-기능"></a>
#### 2. 명시적 값 설정 - 스크립트 기능

**매개변수와 실행 흐름:**

- 값=0. 0 금지, 0이 아닌 값은 1가 됩니다. 양쪽 사각형이 막히면 moveBetweenTwoCorners가 적용됩니다.
- 적용된 값은 목표의 성공적인 달성이 아닌 저장된 값을 나타냅니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveThroughCorner(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="entry-api-uo-movethroughcorner-uo-movethroughcorner-명령-구현"></a>
<a name="entry-api-uo-movethroughcorner-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-movethroughcorner-uo-movethroughcorner-uomovethroughcorner--uomovethroughcorner"></a>
<a name="entry-api-uo-movethroughcorner-uomovethroughcorner--uomovethroughcorner"></a>
#### `UO.moveThroughCorner()` — `UO.moveThroughCorner()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-1#helper-178059224763d02d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "movethroughcorner": if (arguments.Length > 0) state.MoveThroughCorner = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveThroughCorner);
```

<a name="entry-api-uo-movethroughcorner-uo-movethroughcorner-uomovethroughcornervalue--uomovethroughcornerany"></a>
<a name="entry-api-uo-movethroughcorner-uomovethroughcornervalue--uomovethroughcornerany"></a>
#### `UO.moveThroughCorner(value)` — `UO.moveThroughCorner(Any)`

**매개변수:** `value` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-1#helper-178059224763d02d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "movethroughcorner": if (arguments.Length > 0) state.MoveThroughCorner = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveThroughCorner);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-movethroughcorner-uo-movethroughnpc"></a>


