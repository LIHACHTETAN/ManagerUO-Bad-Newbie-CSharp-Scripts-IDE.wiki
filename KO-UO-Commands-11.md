# UO 명령 11

<a name="entry-api-uo-getgumptextlines"></a>

[Українська](UO-Commands-12#entry-api-uo-getgumptextlines) · [Русский](RU-UO-Commands-12#entry-api-uo-getgumptextlines) · [English](EN-UO-Commands-09#entry-api-uo-getgumptextlines) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgumptextlines) · [Français](FR-UO-Commands-11#entry-api-uo-getgumptextlines) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgumptextlines) · [Español](ES-UO-Commands-10#entry-api-uo-getgumptextlines) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgumptextlines) · [日本語](JA-UO-Commands-11#entry-api-uo-getgumptextlines) · [한국어](KO-UO-Commands-11#entry-api-uo-getgumptextlines)

<a name="entry-api-uo-getgumptextlines-uogetgumptextlines"></a>
## UO.GetGumpTextLines

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-getgumptextlines-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetGumpTextLines(object? gumpIndex);
```

레이블, HTML, 입력 필드 및 서버 검프 스위치 레이블의 비어 있지 않은 텍스트를 반환합니다.

<a name="entry-api-uo-getgumptextlines-매개변수"></a>
### 매개변수

- `gumpIndex` — 필수 int — 0부터 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 행동하기 전에 GetGumpID/GetGumpSerial를 확인하세요.

<a name="entry-api-uo-getgumptextlines-반환값"></a>
### 반환값

Array<string> — 라벨, HTML, 입력 필드 및 스위치 라벨의 비어 있지 않은 텍스트입니다. [] - 인덱스가 잘못되었거나 일치하는 요소가 없습니다. 행 인덱스는 0로 시작합니다. ID 제어가 아닙니다.

<a name="entry-api-uo-getgumptextlines-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 텍스트만; ButtonID, 크기 및 구조는 포함되지 않습니다. 추가로 아무것도 인쇄하지 않습니다.
- GetGumpTextLines는 텍스트 창을 열지 않습니다.

<a name="entry-api-uo-getgumptextlines-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-getgumptextlines-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetGumpTextLines(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getgumptextlines-1-첫-번째-줄-읽기---직접-스크립트"></a>
#### 1. 첫 번째 줄 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0 — 창 색인. ArrayLength는 라인[0]을 호출하기 전에 라인이 있는지 확인합니다.

```csharp
var lines = UO.GetGumpTextLines(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumptextlines-2-자동-창-없이-모든-라인을-순회---스크립트-기능"></a>
#### 2. 자동 창 없이 모든 라인을 순회 - 스크립트 기능

**매개변수와 실행 흐름:**

- SetSilentMode(1)는 추가 텍스트 창을 비활성화합니다. 예제에서 명시적인 Print는 여전히 해당 행을 출력합니다.
- i는 배열 인덱스입니다. 해당 설명에서 원하는 버튼/스위치의 ID를 선택하세요.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpTextLines(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumptextlines-3-마지막으로-열린-서버-창-데이터-읽기---스크립트-클래스"></a>
#### 3. 마지막으로 열린 서버 창 데이터 읽기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 개수는 마지막 창의 인덱스로 변환됩니다. 로드된 서버 Gump에서 데이터를 읽습니다. 로컬 창은 여기에 포함되지 않습니다.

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpTextLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgumptextlines-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-getgumptextlines-uogetgumptextlinesgumpindex--uogetgumptextlinesany"></a>
#### `UO.GetGumpTextLines(gumpIndex)` — `UO.GetGumpTextLines(Any)`

**매개변수:** `gumpIndex` (Any)

**결과:** `dynamic` / `Array`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-E#helper-e929db72c8b3576f).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](KO-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetGumpTextLines(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpTextLines`](KO-Runtime-Helpers-B#helper-be77d177108fe6c2): `bridge.GetGumpTextLines(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getgumptextlines": return StringArray(bridge.GetGumpTextLines(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgumpscount"></a>

[Українська](UO-Commands-12#entry-api-uo-getgumpscount) · [Русский](RU-UO-Commands-12#entry-api-uo-getgumpscount) · [English](EN-UO-Commands-09#entry-api-uo-getgumpscount) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgumpscount) · [Français](FR-UO-Commands-11#entry-api-uo-getgumpscount) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgumpscount) · [Español](ES-UO-Commands-10#entry-api-uo-getgumpscount) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgumpscount) · [日本語](JA-UO-Commands-11#entry-api-uo-getgumpscount) · [한국어](KO-UO-Commands-11#entry-api-uo-getgumpscount)

<a name="entry-api-uo-getgumpscount-uogetgumpscount"></a>
## UO.GetGumpsCount

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-getgumpscount-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetGumpsCount();
```

활성 서버 검프 수를 반환합니다.

<a name="entry-api-uo-getgumpscount-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-getgumpscount-반환값"></a>
### 반환값

int >= 0 — 마지막 창의 인덱스가 아닌 창 수입니다. 0 — 목록이 비어 있습니다.

<a name="entry-api-uo-getgumpscount-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.

<a name="entry-api-uo-getgumpscount-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-getgumpscount-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetGumpsCount();
UO.Print("GetGumpsCount: " + Convert.ToString(result));
```

<a name="entry-api-uo-getgumpscount-1-창-확인---직접-스크립트"></a>
#### 1. 창 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 논쟁이 없습니다. count=0는 현재 목록에 서버 창이 없음을 의미합니다.

```csharp
var count = UO.GetGumpsCount();
if (Truth(count == 0))
{
    UO.Print("No server gumps");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumpscount-2-목록-id---스크립트-기능"></a>
#### 2. 목록 ID - 스크립트 기능

**매개변수와 실행 흐름:**

- i는 0의 색인입니다. 결과 ID는 목록의 위치가 아닌 창 유형을 식별합니다.
- 이동 중에 창이 변경되면 목록을 다시 읽어야 합니다. count는 인터페이스를 차단하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var count = UO.GetGumpsCount();
    var i = 0;
    while (Truth(i < count))
    {
        UO.Print(Hex(UO.GetGumpID(i)));
        i = i + 1;
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumpscount-3-목록의-마지막-요소-읽기---스크립트-클래스"></a>
#### 3. 목록의 마지막 요소 읽기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- count-1는 현재 목록의 마지막 색인이며 최신 창을 보장하지는 않습니다. 읽기 전에 창이 사라진 경우 정보는 비어 있습니다.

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
        var count = UO.GetGumpsCount();
        if (Truth(count > 0))
        {
            var info = UO.GetGumpInfo(count - 1);
            UO.Print(ArrayLength(info));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgumpscount-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-getgumpscount-uogetgumpscount--uogetgumpscount"></a>
#### `UO.GetGumpsCount()` — `UO.GetGumpsCount()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-3#helper-3787d50e993604b3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount`](KO-Runtime-Helpers-6#helper-64621b9650b3e924): `bridge.GetGumpCount()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getgumpscount": return new InjectionValue(bridge.GetGumpCount());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gethp"></a>

[Українська](UO-Commands-12#entry-api-uo-gethp) · [Русский](RU-UO-Commands-12#entry-api-uo-gethp) · [English](EN-UO-Commands-10#entry-api-uo-gethp) · [Deutsch](DE-UO-Commands-10#entry-api-uo-gethp) · [Français](FR-UO-Commands-11#entry-api-uo-gethp) · [Italiano](IT-UO-Commands-10#entry-api-uo-gethp) · [Español](ES-UO-Commands-10#entry-api-uo-gethp) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-gethp) · [日本語](JA-UO-Commands-11#entry-api-uo-gethp) · [한국어](KO-UO-Commands-11#entry-api-uo-gethp)

<a name="entry-api-uo-gethp-uogethp"></a>
## UO.GetHP

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-gethp-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetHP();
int UO.GetHP(object? id);
```

로컬 모델에서 현재 상태를 읽습니다.

<a name="entry-api-uo-gethp-매개변수"></a>
### 매개변수

- `id` — 표시된 형식의 선택적 개체: serial 숫자/16진수 문자열, self, lasttarget 또는 등록된 이름 AddObject. 이것은 type가 아닙니다. 논쟁 없이 self을 읽으세요. 일부 형식의 알 수 없는 텍스트로 인해 변환 오류가 발생합니다. 전화하기 전에 이름을 확인하세요.

<a name="entry-api-uo-gethp-반환값"></a>
### 반환값

int는 bool나 백분율이 아닌 Hits 필드의 값입니다. 0는 실제 값이거나 누락된 데이터를 나타낼 수 있습니다. 최대값 0은 제수로 사용할 수 없습니다. 다른 사람의 mobile의 경우 의미가 알려지지 않았을 수 있습니다. HP/HitsMax에는 정확한 포인트 대신 상대적인 서버 규모가 포함될 수 있습니다. HP=0는 사망을 증명하지 않습니다. 이에 대한 Dead/IsDead이 있습니다.

<a name="entry-api-uo-gethp-동작"></a>
### 동작

- 이 명령은 상태를 열지 않으며 서버 업데이트를 요청하지 않습니다. 클라이언트는 이미 로드된 데이터만 읽습니다. 특성을 변경하지 않으며 패킷을 보내지 않습니다.
- 결과는 별도의 독서입니다. Exists와 다음 도전 사이에 세상이 바뀔 수도 있습니다. 여러 쿼리는 원자성 스냅샷을 형성하지 않습니다.
- 객체를 읽을 때 World.Get은 누락된 또는 IsDestroyed를 거부하고 결과는 0입니다. HP/HitsMax는 이러한 필드가 있는 항목을 포함하여 엔터티에서 읽습니다. Mana/Stamina - 모바일 전용입니다. 논쟁 없이 self을 읽으세요. 매개변수가 없는 동일한 이름의 변형이 반드시 ID를 포함한 변형을 가질 필요는 없습니다. 서명을 참조하세요.
- 인수 없이 읽으면 누락되거나 파괴된 플레이어에 대해 0도 반환됩니다. 이는 World.Get을 통한 형식뿐만 아니라 직접 Mana/Stamina 및 최대값에 적용됩니다. 현재 죽은 캐릭터는 값을 유지할 수 있습니다.

<a name="entry-api-uo-gethp-예시-csx"></a>
### 예시 .csx

```csharp
int hp = UO.GetHP();
UO.Print($"HP = {hp}");
```

<a name="entry-api-uo-gethp-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-gethp-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetHP();
UO.Print("GetHP: " + Convert.ToString(result));
```

<a name="entry-api-uo-gethp-1-캐릭터의-가치를-인쇄하세요---직접-스크립트"></a>
#### 1. 캐릭터의 가치를 인쇄하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self로 표시됩니다. 값은 하나의 숫자를 저장하고 변환합니다.ToString는 메시지용으로만 변환합니다.

```csharp
var value = UO.GetHP();
UO.Print("GetHP: " + Convert.ToString(value));
```

<a name="entry-api-uo-gethp-2-확인-또는-계산-시-값-적용---스크립트-기능"></a>
#### 2. 확인 또는 계산 시 값 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이 필드에 적용된 임계값 또는 계산이 표시됩니다. 조건의 숫자는 서버 제한이 아닌 예시 설정입니다. 최대값으로 나누기 전에 양성 여부를 확인합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetHP();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gethp-3-전체-도우미-기능-readvalue---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 ReadValue - 스크립트 클래스

**매개변수와 실행 흐름:**

- lasttarget — 이전에 선택한 개체; Exists는 가용성을 확인합니다. obj는 ReadValue의 유일한 매개변수입니다. 이 함수는 명령 번호를 변경하지 않고 반환하며 전체 내용이 제공됩니다.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetHP(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gethp-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-gethp-uogethp--uogethp"></a>
#### `UO.GetHP()` — `UO.GetHP()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](KO-Runtime-Helpers-B#helper-b164bb20724f34d7).
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](KO-Runtime-Helpers-5#helper-598b9c96f2cbf2d3): `GetHP("self")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetHP() => GetHP("self");
```

<a name="entry-api-uo-gethp-uogethpid--uogethpany"></a>
#### `UO.GetHP(id)` — `UO.GetHP(Any)`

**매개변수:** `id` (Any/Integer/String)

**결과:** `int` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-2#helper-2e7fc7566c0f8715).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](KO-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "gethp": return new InjectionValue(bridge.GetHP(Arg(0, bridge.Self)));
```

<a name="entry-api-uo-gethp-uogethpid--uogethpinteger"></a>
#### `UO.GetHP(id)` — `UO.GetHP(Integer)`

**매개변수:** `id` (Any/Integer/String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](KO-Runtime-Helpers-9#helper-9edd066e9d76d807).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](KO-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetHP(int id) => bridge.GetHP(id);
```

<a name="entry-api-uo-gethp-uogethpid--uogethpstring"></a>
#### `UO.GetHP(id)` — `UO.GetHP(String)`

**매개변수:** `id` (Any/Integer/String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](KO-Runtime-Helpers-5#helper-598b9c96f2cbf2d3).
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](KO-Runtime-Helpers-9#helper-9edd066e9d76d807): `GetHP(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetHP(string id) => GetHP(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gethidden"></a>

[Українська](UO-Commands-12#entry-api-uo-gethidden) · [Русский](RU-UO-Commands-12#entry-api-uo-gethidden) · [English](EN-UO-Commands-10#entry-api-uo-gethidden) · [Deutsch](DE-UO-Commands-10#entry-api-uo-gethidden) · [Français](FR-UO-Commands-11#entry-api-uo-gethidden) · [Italiano](IT-UO-Commands-10#entry-api-uo-gethidden) · [Español](ES-UO-Commands-10#entry-api-uo-gethidden) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-gethidden) · [日本語](JA-UO-Commands-11#entry-api-uo-gethidden) · [한국어](KO-UO-Commands-11#entry-api-uo-gethidden)

<a name="entry-api-uo-gethidden-uogethidden"></a>
## UO.GetHidden

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-gethidden-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetHidden();
int UO.GetHidden(object? value);
```

캐릭터의 스텔스를 테스트합니다.

<a name="entry-api-uo-gethidden-매개변수"></a>
### 매개변수

- `value` — 표시된 형식의 선택적 개체: serial 숫자/16진수 문자열, self, lasttarget 또는 등록된 이름 AddObject. 이것은 type가 아닙니다. 논쟁 없이 self을 읽으세요. 일부 형식의 알 수 없는 텍스트로 인해 변환 오류가 발생합니다. 전화하기 전에 이름을 확인하세요.

<a name="entry-api-uo-gethidden-반환값"></a>
### 반환값

숫자 플래그 int: 1(조건 충족), 0(조건 충족되지 않음). 이것은 숫자 플래그입니다. C#에서 결과를 확인하세요!= 0 또는 결과 == 0입니다. int와 true/false 및 if(결과)를 직접 비교하는 것은 허용되지 않습니다. 1 - mobile에는 IsHidden이 있고, 0에는 플래그가 없거나 mobile가 없습니다. 이것은 벽 뒤의 가시성이 아닌 서버 플래그입니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-gethidden-동작"></a>
### 동작

- 로컬 모델을 읽습니다. 대상을 열지 않고, 상태를 요청하지 않으며, 플래그를 변경하지 않으며, 패킷을 보내지 않습니다. 삭제된 개체는 해당 항목이 사전에서 삭제되기 전에도 누락된 것으로 간주됩니다.
- 결과는 별도의 독서입니다. Exists와 다음 도전 사이에 세상이 바뀔 수도 있습니다. 여러 쿼리는 원자성 스냅샷을 형성하지 않습니다.

<a name="entry-api-uo-gethidden-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-gethidden-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetHidden();
UO.Print("GetHidden: " + Convert.ToString(result));
```

<a name="entry-api-uo-gethidden-1-자신의-상태를-확인하세요---직접-스크립트"></a>
#### 1. 자신의 상태를 확인하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 빈 괄호는 self로 읽습니다. active는 결과를 한 번 저장합니다. true 및 false는 두 개의 분기를 정의합니다. Print 예시 메시지만 표시됩니다.

```csharp
var active = UO.GetHidden();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gethidden-2-선택한-개체-및-전체-기능-readstate---스크립트-기능"></a>
#### 2. 선택한 개체 및 전체 기능 ReadState - 스크립트 기능

**매개변수와 실행 흐름:**

- lasttarget – 이전에 선택한 개체. Exists는 존재 여부를 확인합니다. obj가 유일한 매개변수 ReadState입니다. 이 함수는 수정 없이 명령 결과를 반환합니다. 해당 정의는 복사된 코드에 포함되어 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.GetHidden(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gethidden-3-05초-만에-변경-사항-확인---스크립트-클래스"></a>
#### 3. 0.5초 만에 변경 사항 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 인수가 없는 두 번의 호출은 self, UO.Wait(500)를 읽고 500 밀리초를 설정합니다. 두 이미지가 비교됩니다. 중간 전환을 건너뛸 수 있습니다. 끝없는 기다림은 없습니다.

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
        var before = UO.GetHidden();
        await Delay(500);
        var after = UO.GetHidden();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gethidden-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-gethidden-uogethidden--uogethidden"></a>
#### `UO.GetHidden()` — `UO.GetHidden()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetHidden]`](KO-Runtime-Helpers-F#helper-fb415a648c9de4cd).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-D#helper-d11307f8bb1ac9c9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](KO-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Hidden(serial)
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-gethidden-uogethiddenvalue--uogethiddenany"></a>
#### `UO.GetHidden(value)` — `UO.GetHidden(Any)`

**매개변수:** `value` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetHidden]`](KO-Runtime-Helpers-F#helper-fb415a648c9de4cd).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-6#helper-6b134ee3752c3ee2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](KO-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Hidden(serial)
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getignorelist"></a>

[Українська](UO-Commands-12#entry-api-uo-getignorelist) · [Русский](RU-UO-Commands-12#entry-api-uo-getignorelist) · [English](EN-UO-Commands-10#entry-api-uo-getignorelist) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getignorelist) · [Français](FR-UO-Commands-11#entry-api-uo-getignorelist) · [Italiano](IT-UO-Commands-10#entry-api-uo-getignorelist) · [Español](ES-UO-Commands-10#entry-api-uo-getignorelist) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getignorelist) · [日本語](JA-UO-Commands-11#entry-api-uo-getignorelist) · [한국어](KO-UO-Commands-11#entry-api-uo-getignorelist)

<a name="entry-api-uo-getignorelist-uogetignorelist"></a>
## UO.GetIgnoreList

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-getignorelist-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetIgnoreList();
```

Ignore를 통해 serial 필터에 추가된 특정 ID을 보여줍니다. 이미 처리되어 재검색에서 제외된 항목을 확인하는데 도움이 됩니다. AddIgnoreList의 명명된 규칙 type/hue은 이 배열에 포함되지 않습니다.

<a name="entry-api-uo-getignorelist-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-getignorelist-반환값"></a>
### 반환값

배열<int> - Ignore 목록의 serial(숫자 ID의 오름차순). 목록이 비어 있으면 배열이 비어 있습니다. ID은 세상에 더 이상 존재하지 않을 수도 있습니다. 이는 표시되는 항목 목록이 아닌 검색 규칙입니다.

<a name="entry-api-uo-getignorelist-동작"></a>
### 동작

- 클라이언트가 이미 다운로드한 데이터를 읽습니다. 이 명령은 전체 서버에서 컨테이너를 열거나 항목을 이동하거나 개체를 다운로드하지 않습니다.
- 배열 - 0부터 시작하는 인덱스가 있는 배열입니다. var에 저장하고, ArrayLength를 확인한 후 접속하세요. 스냅샷을 찍은 후 요소가 세계에서 사라질 수 있습니다. 조치를 취하기 전에 Exists(serial)를 확인하세요.
- 클라이언트에서 세트는 프로필 스크립트의 일반 상태에 속합니다. 배열은 복사본입니다. IgnoreOff(serial)는 하나의 예외를 지우고, IgnoreReset는 모든 serial를 지웁니다. 선택한 규칙 type/hue은 비활성화되지 않습니다. SelectIgnoreList, DeleteIgnoreList 또는 ClearIgnoreList가 필요합니다. 인수가 없는 GetContent/GetEquipment 및 GetWorldItems에는 이 필터 자체가 적용되지 않습니다.

<a name="entry-api-uo-getignorelist-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-getignorelist-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetIgnoreList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getignorelist-1-목록-크기-가져오기---직접-스크립트"></a>
#### 1. 목록 크기 가져오기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 매개변수가 없습니다. 명백한 serial 예외의 스냅샷을 읽습니다. 빈 배열이 명명된 규칙 type/hue이 누락되었음을 의미하지는 않습니다.
- 길이 - 레코드 수/ID. 이것은 스택의 양이 아닙니다. 빈 목록은 0을 제공합니다.

```csharp
var items = UO.GetIgnoreList();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getignorelist-2-발견된-모든-항목-탐색-id---스크립트-기능"></a>
#### 2. 발견된 모든 항목 탐색 ID - 스크립트 기능

**매개변수와 실행 흐름:**

- 매개변수가 없습니다. 명백한 serial 예외의 스냅샷을 읽습니다. 빈 배열이 명명된 규칙 type/hue이 누락되었음을 의미하지는 않습니다.
- items[i] — 숫자 serial. 16진수는 출력에만 사용됩니다. 루프는 마지막 인덱스에 액세스하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetIgnoreList();
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getignorelist-3-읽기-전에-첫-번째-기록을-확인하세요---스크립트-수업"></a>
#### 3. 읽기 전에 첫 번째 기록을 확인하세요 - 스크립트 수업

**매개변수와 실행 흐름:**

- 매개변수가 없습니다. 명백한 serial 예외의 스냅샷을 읽습니다. 빈 배열이 명명된 규칙 type/hue이 누락되었음을 의미하지는 않습니다.
- 두 가지 다른 사항, 즉 스냅샷의 기록과 현재 개체의 존재 여부를 확인합니다. 명시적인 정렬이 없는 순서는 친밀함을 의미하지 않습니다.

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
        var items = UO.GetIgnoreList();
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getignorelist-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-getignorelist-uogetignorelist--uogetignorelist"></a>
#### `UO.GetIgnoreList()` — `UO.GetIgnoreList()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-4#helper-4b08700f5a626ef4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`](KO-Runtime-Helpers-F#helper-f63415c959555d7e): `bridge.GetIgnoreList()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getignorelist":

                    return new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getinfo"></a>

[Українська](UO-Commands-12#entry-api-uo-getinfo) · [Русский](RU-UO-Commands-12#entry-api-uo-getinfo) · [English](EN-UO-Commands-10#entry-api-uo-getinfo) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getinfo) · [Français](FR-UO-Commands-11#entry-api-uo-getinfo) · [Italiano](IT-UO-Commands-10#entry-api-uo-getinfo) · [Español](ES-UO-Commands-10#entry-api-uo-getinfo) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getinfo) · [日本語](JA-UO-Commands-11#entry-api-uo-getinfo) · [한국어](KO-UO-Commands-11#entry-api-uo-getinfo)

<a name="entry-api-uo-getinfo-uogetinfo"></a>
## UO.GetInfo

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-getinfo-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.GetInfo(object? arg);
```

정확한 문자 선택기에 대해서만 문자 이름을 반환합니다.

<a name="entry-api-uo-getinfo-매개변수"></a>
### 매개변수

- `arg` - string. 문자 호출의 정확한 대소문자 구분 값 GetName("self"); 다른 값은 인식되지 않습니다.

<a name="entry-api-uo-getinfo-반환값"></a>
### 반환값

string — 캐릭터의 캐릭터 이름입니다. 다른 모든 인수의 경우 문자열 리터럴 UNKNOWN. 문자가 없으면 이름이 비어 있을 수 있습니다.

<a name="entry-api-uo-getinfo-동작"></a>
### 동작

- 비교 StringComparison.Ordinal은 대소문자를 구분합니다. 문자 선택기만 지원됩니다. 이 명령은 네트워크를 요청하지 않으며 로컬 문자 모델에서 이름을 읽습니다. 창 FillInfoWindow은 별도로 제어됩니다.

<a name="entry-api-uo-getinfo-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-getinfo-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetInfo("character");
UO.Print("GetInfo: " + Convert.ToString(result));
```

<a name="entry-api-uo-getinfo-1-캐릭터-이름---직접-스크립트"></a>
#### 1. 캐릭터 이름 - 직접 스크립트

**매개변수와 실행 흐름:**

- 정확한 문자 리터럴은 self입니다.

```csharp
var name = UO.GetInfo("character");
UO.Print(name);
```

<a name="entry-api-uo-getinfo-2-기타-사례---스크립트-기능"></a>
#### 2. 기타 사례 - 스크립트 기능

**매개변수와 실행 흐름:**

- 문자가 일치하지 않고 UNKNOWN를 반환합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetInfo("Character");
    UO.Print(value);
    return null;
}
```

<a name="entry-api-uo-getinfo-3-알-수-없는-선택기---스크립트-클래스"></a>
#### 3. 알 수 없는 선택기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 프로필은 이 구현에서 지원되지 않습니다.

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
        var value = UO.GetInfo("profile");
        UO.Print(value);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getinfo-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-getinfo-uogetinfoarg--uogetinfostring"></a>
#### `UO.GetInfo(arg)` — `UO.GetInfo(String)`

**매개변수:** `arg` (String)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetInfo`](KO-Runtime-Helpers-F#helper-f4bc12154782bfdc).
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](KO-Runtime-Helpers-B#helper-b0effe3373382b8d): `GetName("self")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private string GetInfo(string arg)

        {

            if (arg.Equals("character", StringComparison.Ordinal))

                return GetName("self");



            return "UNKNOWN";

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getint"></a>

[Українська](UO-Commands-12#entry-api-uo-getint) · [Русский](RU-UO-Commands-12#entry-api-uo-getint) · [English](EN-UO-Commands-10#entry-api-uo-getint) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getint) · [Français](FR-UO-Commands-11#entry-api-uo-getint) · [Italiano](IT-UO-Commands-10#entry-api-uo-getint) · [Español](ES-UO-Commands-10#entry-api-uo-getint) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getint) · [日本語](JA-UO-Commands-11#entry-api-uo-getint) · [한국어](KO-UO-Commands-11#entry-api-uo-getint)

<a name="entry-api-uo-getint-uogetint"></a>
## UO.GetInt

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-getint-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetInt();
int UO.GetInt(object? objID);
```

캐릭터의 현재 지능(Intelligence, INT)을 읽어옵니다.

<a name="entry-api-uo-getint-매개변수"></a>
### 매개변수

- `objID` — 하나의 인수(serial 문자 번호, 10진수/0x 16진수 문자열, "self", "lasttarget" 또는 이름 AddObject)가 포함된 표시된 형식의 ObjID입니다. graphic/type 이외의 개체를 선택합니다. 인수가 없으면 현재 문자를 읽습니다.

<a name="entry-api-uo-getint-반환값"></a>
### 반환값

int — 클라이언트 모델의 현재 통계 포인트, 0..65535; 백분율, ID, 스킬, 잠금 모드 또는 bool가 아닙니다. 0는 누락/삭제된 문자 또는 접근할 수 없는 객체를 의미하기도 합니다. == true가 아닌 수치 요구 사항과 비교하십시오. 이는 스텟 한도나 수정 없이 보장된 기본 값이 아닙니다.

<a name="entry-api-uo-getint-동작"></a>
### 동작

- self의 경우 (), 명시적 개체의 경우 (ObjID)가 지원됩니다. 다른 선택적 인수는 없습니다.
- Player를 읽습니다.Intelligence Player가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 존재하는 죽은 캐릭터는 제거된 개체가 아닙니다. 스텟은 HP, 마나, 체력으로 계산되지 않습니다.
- GetStr/GetInt/GetDex ObjID를 수락합니다. PlayerMobile 데이터는 self에서만 사용할 수 있습니다. 다른 serial - 0의 경우, 로드된 mobile의 경우에도 마찬가지입니다. 다른 사람의 특성은 대체되거나 추측되지 않습니다.
- Invoke는 스크립트로 대기를 취소하는 기능을 통해 게임 스트림에서 읽기를 수행합니다. 상태를 쿼리하지 않으며, 대상을 열지 않으며, 패킷을 보내지 않으며, 특성을 변경하지 않으며 지연을 추가하지 않습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.
- C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요. `UO.Int()`, `UO.Intelligence()`, `UO.GetInt()`, `UO.GetIntelligence()`.
- ExecuteClientApiCompatibility.Arg는 먼저 개체 이름을 확인한 다음 숫자를 변환합니다. 알 수 없는 숫자가 아닌 문자열로 인해 대상이 아닌 변환 오류가 발생합니다. double은 int로 줄어들고, Array/void는 0로 줄어듭니다. 문자를 선택하려면 이러한 변환이 아닌 올바른 serial를 사용하세요.

<a name="entry-api-uo-getint-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-getint-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetInt();
UO.Print("GetInt: " + Convert.ToString(result));
```

<a name="entry-api-uo-getint-1-포인트-읽기-및-표시---직접-스크립트"></a>
#### 1. 포인트 읽기 및 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- value는 숫자 결과를 저장합니다. 변환합니다.ToString 잡지용으로 포맷합니다. 논쟁이나 캐릭터 행동이 없습니다.

```csharp
var value = UO.GetInt();
UO.Print("Intelligence: " + Convert.ToString(value));
```

<a name="entry-api-uo-getint-2-두-이미지-비교---스크립트-기능"></a>
#### 2. 두 이미지 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 별도의 1000 ms 전후; UO.Wait 예시에 추가되었습니다. Change=after-before는 양수, 0 또는 음수일 수 있습니다. 그 자체로는 모든 중간 업데이트와 월드 종료를 구분하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetInt();
    await Delay(1000);
    var after = UO.GetInt();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getint-3-완전한-요구사항-검증-기능---스크립트-클래스"></a>
#### 3. 완전한 요구사항 검증 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 최소=80는 클라이언트 제한이 아닌 요구 사항의 예입니다. AttributeAtLeast(최소)는 누락된 문자를 거부하고 특성을 한 번 읽고 bool를 반환합니다: true 또는 >= 최소인 경우 false. 논리적 의미는 특성 자체가 아닌 비교에 의해 부여됩니다.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetInt();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-getint-4-serial-및-개체-이름으로-문자-선택---직접-스크립트"></a>
#### 4. serial 및 개체 이름으로 문자 선택 - 직접 스크립트

**매개변수와 실행 흐름:**

- id는 type가 아니라 UO.Self()의 결과입니다. AddObject는 두 번째 인수가 지정되었기 때문에 ID를 범위 없이 statSubject로 저장합니다. 두 호출 모두 동일한 문자를 선택하지만 판독값은 원자적이지 않습니다.

```csharp
var id = UO.Self();
if (Truth(id != 0))
{
    UO.AddObject("statSubject", id);
    var direct = UO.GetInt(id);
    var byName = UO.GetInt("statSubject");
    UO.Print("Direct: " + Convert.ToString(direct) + "; alias: " + Convert.ToString(byName));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getint-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-getint-uogetint--uogetint"></a>
#### `UO.GetInt()` — `UO.GetInt()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetInt]`](KO-Runtime-Helpers-3#helper-32d7aea6182bd4ef).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](KO-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.Intelligence
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="entry-api-uo-getint-uogetintobjid--uogetintany"></a>
#### `UO.GetInt(objID)` — `UO.GetInt(Any)`

**매개변수:** `objID` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-7#helper-7cb9ade25d5acaf0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIntelligence`](KO-Runtime-Helpers-D#helper-d4242322ce171f1b): `bridge.GetIntelligence(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](KO-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getint": return new InjectionValue(arguments.Length > 0 ? bridge.GetIntelligence(Arg(0)) : bridge.Intelligence);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getintelligence"></a>

[Українська](UO-Commands-12#entry-api-uo-getintelligence) · [Русский](RU-UO-Commands-13#entry-api-uo-getintelligence) · [English](EN-UO-Commands-10#entry-api-uo-getintelligence) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getintelligence) · [Français](FR-UO-Commands-11#entry-api-uo-getintelligence) · [Italiano](IT-UO-Commands-10#entry-api-uo-getintelligence) · [Español](ES-UO-Commands-10#entry-api-uo-getintelligence) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getintelligence) · [日本語](JA-UO-Commands-11#entry-api-uo-getintelligence) · [한국어](KO-UO-Commands-11#entry-api-uo-getintelligence)

<a name="entry-api-uo-getintelligence-uogetintelligence"></a>
## UO.GetIntelligence

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-getintelligence-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetIntelligence();
```

캐릭터의 현재 지능(Intelligence, INT)을 읽어옵니다.

<a name="entry-api-uo-getintelligence-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-getintelligence-반환값"></a>
### 반환값

int — 클라이언트 모델의 현재 통계 포인트, 0..65535; 백분율, ID, 스킬, 잠금 모드 또는 bool가 아닙니다. 0는 누락/삭제된 문자 또는 접근할 수 없는 객체를 의미하기도 합니다. == true가 아닌 수치 요구 사항과 비교하십시오. 이는 스텟 한도나 수정 없이 보장된 기본 값이 아닙니다.

<a name="entry-api-uo-getintelligence-동작"></a>
### 동작

- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- Player를 읽습니다.Intelligence Player가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 존재하는 죽은 캐릭터는 제거된 개체가 아닙니다. 스텟은 HP, 마나, 체력으로 계산되지 않습니다.
- GetStr/GetInt/GetDex ObjID를 수락합니다. PlayerMobile 데이터는 self에서만 사용할 수 있습니다. 다른 serial - 0의 경우, 로드된 mobile의 경우에도 마찬가지입니다. 다른 사람의 특성은 대체되거나 추측되지 않습니다.
- Invoke는 스크립트로 대기를 취소하는 기능을 통해 게임 스트림에서 읽기를 수행합니다. 상태를 쿼리하지 않으며, 대상을 열지 않으며, 패킷을 보내지 않으며, 특성을 변경하지 않으며 지연을 추가하지 않습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.
- C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요. `UO.Int()`, `UO.Intelligence()`, `UO.GetInt()`, `UO.GetIntelligence()`.

<a name="entry-api-uo-getintelligence-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-getintelligence-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetIntelligence();
UO.Print("GetIntelligence: " + Convert.ToString(result));
```

<a name="entry-api-uo-getintelligence-1-포인트-읽기-및-표시---직접-스크립트"></a>
#### 1. 포인트 읽기 및 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- value는 숫자 결과를 저장합니다. 변환합니다.ToString 잡지용으로 포맷합니다. 논쟁이나 캐릭터 행동이 없습니다.

```csharp
var value = UO.GetIntelligence();
UO.Print("Intelligence: " + Convert.ToString(value));
```

<a name="entry-api-uo-getintelligence-2-두-이미지-비교---스크립트-기능"></a>
#### 2. 두 이미지 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 별도의 1000 ms 전후; UO.Wait 예시에 추가되었습니다. Change=after-before는 양수, 0 또는 음수일 수 있습니다. 그 자체로는 모든 중간 업데이트와 월드 종료를 구분하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetIntelligence();
    await Delay(1000);
    var after = UO.GetIntelligence();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getintelligence-3-완전한-요구사항-검증-기능---스크립트-클래스"></a>
#### 3. 완전한 요구사항 검증 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 최소=80는 클라이언트 제한이 아닌 요구 사항의 예입니다. AttributeAtLeast(최소)는 누락된 문자를 거부하고 특성을 한 번 읽고 bool를 반환합니다: true 또는 >= 최소인 경우 false. 논리적 의미는 특성 자체가 아닌 비교에 의해 부여됩니다.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetIntelligence();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getintelligence-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-getintelligence-uogetintelligence--uogetintelligence"></a>
#### `UO.GetIntelligence()` — `UO.GetIntelligence()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetIntelligence]`](KO-Runtime-Helpers-6#helper-6b9b014aeeb20658).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](KO-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.Intelligence
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getjournal"></a>

[Українська](UO-Commands-12#entry-api-uo-getjournal) · [Русский](RU-UO-Commands-13#entry-api-uo-getjournal) · [English](EN-UO-Commands-10#entry-api-uo-getjournal) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getjournal) · [Français](FR-UO-Commands-11#entry-api-uo-getjournal) · [Italiano](IT-UO-Commands-10#entry-api-uo-getjournal) · [Español](ES-UO-Commands-10#entry-api-uo-getjournal) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getjournal) · [日本語](JA-UO-Commands-11#entry-api-uo-getjournal) · [한국어](KO-UO-Commands-11#entry-api-uo-getjournal)

<a name="entry-api-uo-getjournal-uogetjournal"></a>
## UO.GetJournal

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-getjournal-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.GetJournal(object? index);
```

현재 인덱스에 있는 줄의 텍스트를 읽고 GetFoundedText/Line*에 대한 해당 항목을 선택합니다.

<a name="entry-api-uo-getjournal-매개변수"></a>
### 매개변수

- `index` - 필수 int - 현재 색인: 0는 최신 줄을 의미하고, 1 - 이전 줄을 의미합니다. 메시지가 도착하면 인덱스가 이동됩니다. 이는 serial도 아니고 패턴의 ID 변형도 아니며 InJournal의 긍정적인 결과도 아닙니다.

<a name="entry-api-uo-getjournal-반환값"></a>
### 반환값

string — 문자열의 텍스트이거나 색인이 올바르지 않거나 저널이 비어 있는 경우 빈 문자열입니다. 기존 행에는 빈 텍스트가 있을 수도 있습니다. 읽은 후 LineIndex >= 0는 항목이 선택되었음을 확인합니다. 줄 수는 아닙니다.

<a name="entry-api-uo-getjournal-동작"></a>
### 동작

- 검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에서 단일 항목의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 잘못된 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.
- 직접 읽기는 ID 대안을 재설정합니다. GetFoundedTextID/FoundedParamId 뒤에는 0가 옵니다. Journal 자체는 LineCount를 다시 계산하지 않습니다.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

<a name="entry-api-uo-getjournal-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-getjournal-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetJournal(0);
UO.Print("GetJournal: " + Convert.ToString(result));
```

<a name="entry-api-uo-getjournal-1-마지막-줄과-그-작성자는-직접-스크립트입니다"></a>
#### 1. 마지막 줄과 그 작성자는 직접 스크립트입니다.

**매개변수와 실행 흐름:**

- 0는 최신 라인입니다. 먼저 텍스트와 저자를 읽은 다음 결과를 표시합니다.
- Print는 메시지를 추가할 수 있습니다. 저장된 텍스트/작성자는 이전에 선택한 항목을 참조합니다.

```csharp
var text = UO.GetJournal(0);
var author = UO.LineName();
UO.Print(author + ": " + text);
```

<a name="entry-api-uo-getjournal-2-이전-줄이-존재하는-경우-스크립트-함수입니다"></a>
#### 2. 이전 줄이 존재하는 경우 스크립트 함수입니다.

**매개변수와 실행 흐름:**

- 1는 이전 항목이고, HighJournal는 사용 가능한 최대 인덱스입니다.
- 통화 간에 로그가 변경될 수 있습니다. 이미 발견된 행의 데이터에 대해서는 GetFoundedText를 사용하세요.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var text = UO.GetJournal(1);
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getjournal-3-문자열이-없는-것과-빈-텍스트-구별---스크립트-클래스"></a>
#### 3. 문자열이 없는 것과 빈 텍스트 구별 - 스크립트 클래스

**매개변수와 실행 흐름:**

- LineIndex=-1는 선택한 항목이 누락/삭제되었음을 의미합니다. Len(text)=0 자체는 이것을 의미하지 않습니다.
- 진단 출력이 로그에 추가될 때까지 테스트 결과를 저장합니다.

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
        var text = UO.GetJournal(0);
        var index = UO.LineIndex();
        if (Truth(index < 0))
        {
            UO.Print("No record");
        }
        else
        {
            UO.Print("Text length: " + Convert.ToString(Len(text)));
        }

        return null;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getjournal-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-getjournal-uogetjournalindex--uogetjournalinteger"></a>
#### `UO.GetJournal(index)` — `UO.GetJournal(Integer)`

**매개변수:** `index` (Integer)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetJournalText`](KO-Runtime-Helpers-0#helper-06acf6150c9a526d).
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`](KO-Runtime-Helpers-F#helper-f235666fb4823fd4): `SelectJournalEntry(ReadJournalSnapshot(index))`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadJournalSnapshot`](KO-Runtime-Helpers-F#helper-f57873b3e2886c31): `ReadJournalSnapshot(index)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string GetJournalText(int index)

        {

            SelectJournalEntry(ReadJournalSnapshot(index));

            return selectedJournalEntry?.Text ?? string.Empty;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getjournalcolor"></a>

[Українська](UO-Commands-12#entry-api-uo-getjournalcolor) · [Русский](RU-UO-Commands-13#entry-api-uo-getjournalcolor) · [English](EN-UO-Commands-10#entry-api-uo-getjournalcolor) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getjournalcolor) · [Français](FR-UO-Commands-11#entry-api-uo-getjournalcolor) · [Italiano](IT-UO-Commands-10#entry-api-uo-getjournalcolor) · [Español](ES-UO-Commands-10#entry-api-uo-getjournalcolor) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getjournalcolor) · [日本語](JA-UO-Commands-11#entry-api-uo-getjournalcolor) · [한국어](KO-UO-Commands-11#entry-api-uo-getjournalcolor)

<a name="entry-api-uo-getjournalcolor-uogetjournalcolor"></a>
## UO.GetJournalColor

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-getjournalcolor-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.GetJournalColor(object? index);
```

선택한 항목을 변경하지 않고 현재 인덱스에 있는 행의 hue 필드를 읽습니다.

<a name="entry-api-uo-getjournalcolor-매개변수"></a>
### 매개변수

- `index` - 필수 int - 현재 색인: 0는 최신 줄을 의미하고, 1 - 이전 줄을 의미합니다. 메시지가 도착하면 인덱스가 이동됩니다. 이는 serial도 아니고 패턴의 ID 변형도 아니며 InJournal의 긍정적인 결과도 아닙니다.

<a name="entry-api-uo-getjournalcolor-반환값"></a>
### 반환값

string - UO hue 0x0044; 색인 0x0000가 잘못된 경우. 이것은 RGB이 아닙니다.

<a name="entry-api-uo-getjournalcolor-동작"></a>
### 동작

- 각 호출은 현재 위치를 읽습니다. 동일한 레코드의 일치하는 텍스트 및 필드의 경우 먼저 Journal(색인)을 입력한 다음 GetFoundedText/Line*을 입력하세요. Null 값은 실제 데이터일 수 있습니다.

<a name="entry-api-uo-getjournalcolor-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-getjournalcolor-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetJournalColor(0);
UO.Print("GetJournalColor: " + Convert.ToString(result));
```

<a name="entry-api-uo-getjournalcolor-1-새-레코드-필드---직접-스크립트"></a>
#### 1. 새 레코드 필드 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0는 새 줄의 인덱스입니다. 버퍼의 존재가 확인됩니다.
- string - UO hue 0x0044; 색인 0x0000가 잘못된 경우. 이것은 RGB이 아닙니다.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.GetJournalColor(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getjournalcolor-2-이전-레코드-필드---스크립트-기능"></a>
#### 2. 이전 레코드 필드 - 스크립트 기능

**매개변수와 실행 흐름:**

- 1는 serial=1이 아닌 이전 줄입니다.
- 검색에서 선택한 항목 GetFoundedText/Line*은 변경되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.GetJournalColor(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getjournalcolor-3-다음-작업-전에-값-저장---스크립트-클래스"></a>
#### 3. 다음 작업 전에 값 저장 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 값은 호출 시 필드를 복사합니다. 기다리는 동안 변수가 업데이트되지 않습니다.
- 현재 줄 0을 다시 읽으려면 명령을 다시 호출하세요. 이것은 이미 다른 항목일 수 있습니다.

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
        var value = UO.GetJournalColor(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getjournalcolor-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-getjournalcolor-uogetjournalcolorindex--uogetjournalcolorinteger"></a>
#### `UO.GetJournalColor(index)` — `UO.GetJournalColor(Integer)`

**매개변수:** `index` (Integer)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.JournalColor`](KO-Runtime-Helpers-8#helper-83a282b59164d61f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalColor`](KO-Runtime-Helpers-D#helper-d9a8be7a6f1f9354): `bridge.JournalColor(index)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string JournalColor(int index) => bridge.JournalColor(index);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getjournalserial"></a>

[Українська](UO-Commands-12#entry-api-uo-getjournalserial) · [Русский](RU-UO-Commands-13#entry-api-uo-getjournalserial) · [English](EN-UO-Commands-10#entry-api-uo-getjournalserial) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getjournalserial) · [Français](FR-UO-Commands-11#entry-api-uo-getjournalserial) · [Italiano](IT-UO-Commands-10#entry-api-uo-getjournalserial) · [Español](ES-UO-Commands-10#entry-api-uo-getjournalserial) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getjournalserial) · [日本語](JA-UO-Commands-11#entry-api-uo-getjournalserial) · [한국어](KO-UO-Commands-11#entry-api-uo-getjournalserial)

<a name="entry-api-uo-getjournalserial-uogetjournalserial"></a>
## UO.GetJournalSerial

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-getjournalserial-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.GetJournalSerial(object? index);
```

선택한 항목을 변경하지 않고 현재 인덱스에 있는 행의 serial 필드를 읽습니다.

<a name="entry-api-uo-getjournalserial-매개변수"></a>
### 매개변수

- `index` - 필수 int - 현재 색인: 0는 최신 줄을 의미하고, 1 - 이전 줄을 의미합니다. 메시지가 도착하면 인덱스가 이동됩니다. 이는 serial도 아니고 패턴의 ID 변형도 아니며 InJournal의 긍정적인 결과도 아닙니다.

<a name="entry-api-uo-getjournalserial-반환값"></a>
### 반환값

string - serial 저자의 0x00001234; 색인 0x00000000이 잘못된 경우.

<a name="entry-api-uo-getjournalserial-동작"></a>
### 동작

- 각 호출은 현재 위치를 읽습니다. 동일한 레코드의 일치하는 텍스트 및 필드의 경우 먼저 Journal(색인)을 입력한 다음 GetFoundedText/Line*을 입력하세요. Null 값은 실제 데이터일 수 있습니다.

<a name="entry-api-uo-getjournalserial-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-getjournalserial-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetJournalSerial(0);
UO.Print("GetJournalSerial: " + Convert.ToString(result));
```

<a name="entry-api-uo-getjournalserial-1-새-레코드-필드---직접-스크립트"></a>
#### 1. 새 레코드 필드 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0는 새 줄의 인덱스입니다. 버퍼의 존재가 확인됩니다.
- string - serial 저자의 0x00001234; 색인 0x00000000이 잘못된 경우.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.GetJournalSerial(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getjournalserial-2-이전-레코드-필드---스크립트-기능"></a>
#### 2. 이전 레코드 필드 - 스크립트 기능

**매개변수와 실행 흐름:**

- 1는 serial=1이 아닌 이전 줄입니다.
- 검색에서 선택한 항목 GetFoundedText/Line*은 변경되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.GetJournalSerial(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getjournalserial-3-다음-작업-전에-값-저장---스크립트-클래스"></a>
#### 3. 다음 작업 전에 값 저장 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 값은 호출 시 필드를 복사합니다. 기다리는 동안 변수가 업데이트되지 않습니다.
- 현재 줄 0을 다시 읽으려면 명령을 다시 호출하세요. 이것은 이미 다른 항목일 수 있습니다.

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
        var value = UO.GetJournalSerial(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getjournalserial-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-getjournalserial-uogetjournalserialindex--uogetjournalserialinteger"></a>
#### `UO.GetJournalSerial(index)` — `UO.GetJournalSerial(Integer)`

**매개변수:** `index` (Integer)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.JournalSerial`](KO-Runtime-Helpers-1#helper-14f838d465e5408e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalSerial`](KO-Runtime-Helpers-D#helper-d1c5e4d2e9f5248f): `bridge.JournalSerial(index)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string JournalSerial(int index) => bridge.JournalSerial(index);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getlandtileat"></a>

[Українська](UO-Commands-13#entry-api-uo-getlandtileat) · [Русский](RU-UO-Commands-13#entry-api-uo-getlandtileat) · [English](EN-UO-Commands-10#entry-api-uo-getlandtileat) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getlandtileat) · [Français](FR-UO-Commands-11#entry-api-uo-getlandtileat) · [Italiano](IT-UO-Commands-10#entry-api-uo-getlandtileat) · [Español](ES-UO-Commands-10#entry-api-uo-getlandtileat) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getlandtileat) · [日本語](JA-UO-Commands-11#entry-api-uo-getlandtileat) · [한국어](KO-UO-Commands-11#entry-api-uo-getlandtileat)

<a name="entry-api-uo-getlandtileat-uogetlandtileat"></a>
## UO.GetLandTileAt

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-getlandtileat-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetLandTileAt(object? x, object? y);
dynamic UO.GetLandTileAt(object? x, object? y, object? map);
```

선택한 셀의 확장된 토지 기록을 반환합니다.

<a name="entry-api-uo-getlandtileat-매개변수"></a>
### 매개변수

- `x` — 현재 로드된 지도의 X 셀. 검프 내부 위치가 아닌 세계 좌표입니다.
- `y` — 현재 로드된 지도의 Y 셀. 검프 내부 위치가 아닌 세계 좌표입니다.
- `map` — 카드 번호. 이 인수가 선택한 양식에 없으면 현재 맵이 사용됩니다. 실제 클라이언트는 현재 로드된 지도에서만 타일을 읽습니다.

<a name="entry-api-uo-getlandtileat-반환값"></a>
### 반환값

한 레코드의 11 필드 배열. 인덱스는 0로 시작합니다.

- `[0] kind` — string: "랜드", "정적" 또는 "object".
- `[1] serial` - int: serial 동적 아이템; 육상/정적의 경우 0입니다.
- `[2] graphic` - int: type 그래픽.
- `[3] x`, `[4] y` - int: 셀의 세계 좌표.
- `[5] z` - int: 월드의 베이스 높이.
- `[6] hue` - int: 색상, 지면 근처 0.
- `[7] flags` - int: 타일 데이터 플래그의 낮은 32 비트입니다.
- `[8] name` - string: 타일데이터의 이름입니다.
- `[9] layer` - int: 타일 데이터의 장비 레이어, 지상 근처 0; 정적 인덱스가 아닙니다.
- `[10] height` - int: 타일 데이터의 높이 graphic, 지면 근처 0; 좌표 Z가 아닙니다.

빈 배열 `[]`은 항목이 없거나 접근할 수 없는 카드/셀을 의미합니다. GetStaticTileAt의 경우 음수이거나 너무 큰 인덱스는 `[]`도 생성합니다. 인덱스 오버플로는 다른 사람의 항목을 선택하지 않습니다.

<a name="entry-api-uo-getlandtileat-동작"></a>
### 동작

- 데이터는 현재 로드된 지도를 참조합니다. 다른 카드나 연결할 수 없는 셀은 빈 배열이 됩니다. 직접 타일 쿼리는 지도 불일치를 추가로 보고할 수 있습니다. GetWorldCell 및 GetWorldTilesArray는 이러한 메시지 없이 즉시 빈 배열을 반환합니다.
- 배열 인덱스는 0로 시작합니다. 필드를 읽기 전에 ArrayLength를 확인하세요. Z은 세계 고도를 의미합니다. 레이어는 타일데이터의 장비 속성이고 인덱스는 셀 항목의 일련번호입니다.

<a name="entry-api-uo-getlandtileat-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-getlandtileat-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetLandTileAt(UO.GetX(), UO.GetY());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getlandtileat-1-type-z-및-레이어를-별도로-읽고---직접-스크립트"></a>
#### 1. type, Z 및 레이어를 별도로 읽고 - 직접 스크립트

**매개변수와 실행 흐름:**

- x/y — 문자 위치; 카드가 내려지고 자동으로 선택됩니다. GetStaticTileAt index=0의 경우 첫 번째 항목을 의미합니다.
- [2], [5], [9] 필드는 서로 다른 의미를 갖습니다. 모두 11의 길이를 확인한 후에만 읽혀집니다.

```csharp
var tile = UO.GetLandTileAt(UO.GetX(), UO.GetY());
if (Truth(ArrayLength(tile) == 11))
{
    UO.Print("Type: " + Convert.ToString(tile[2]));
    UO.Print("World Z: " + Convert.ToString(tile[5]));
    UO.Print("Equipment layer: " + Convert.ToString(tile[9]));
}
else
{
    UO.Print("Tile is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlandtileat-2-이름과-키-가져오기-graphic---스크립트-기능"></a>
#### 2. 이름과 키 가져오기 graphic - 스크립트 기능

**매개변수와 실행 흐름:**

- 동일한 좌표가 사용됩니다. GetStaticTileAt는 인덱스=0를 읽습니다.
- 타일[8]은 이름 문자열이고, 타일[10]은 Z 베이스가 아닌 타일 데이터의 높이 치수입니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tile = UO.GetLandTileAt(UO.GetX(), UO.GetY());
    if (Truth(ArrayLength(tile) == 11))
    {
        UO.Print(tile[8]);
        UO.Print("Graphic height: " + Convert.ToString(tile[10]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlandtileat-3-type-및-좌표별-타겟-준비---시나리오-수업"></a>
#### 3. type 및 좌표별 타겟 준비 - 시나리오 수업

**매개변수와 실행 흐름:**

- WaitTargetTile는 2…5 필드에서 graphic, x, y, z를 수신합니다.
- 이것은 단지 다음 목표를 위한 준비일 뿐입니다. 이 예는 도구나 주문을 발동시키지 않습니다. statics에 대한 serial=0는 항목의 ID로 전달되어서는 안 됩니다.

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
        var tile = UO.GetLandTileAt(UO.GetX(), UO.GetY());
        if (Truth(ArrayLength(tile) == 11))
        {
            UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5]);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getlandtileat-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-getlandtileat-uogetlandtileatx-y--uogetlandtileatanyany"></a>
#### `UO.GetLandTileAt(x, y)` — `UO.GetLandTileAt(Any,Any)`

**매개변수:** `x` (Any), `y` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetLandTileAt`](KO-Runtime-Helpers-6#helper-64a8627a832abeb4).
- [`InjectionScript.Runtime.InjectionApiUO.GetLandTileAt`](KO-Runtime-Helpers-A#helper-aacb1df14a10e80c): `GetLandTileAt(x, y, new InjectionValue(bridge.WorldNumber))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](KO-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetLandTileAt(InjectionValue x, InjectionValue y)

            => GetLandTileAt(x, y, new InjectionValue(bridge.WorldNumber));
```

<a name="entry-api-uo-getlandtileat-uogetlandtileatx-y-map--uogetlandtileatanyanyany"></a>
#### `UO.GetLandTileAt(x, y, map)` — `UO.GetLandTileAt(Any,Any,Any)`

**매개변수:** `x` (Any), `y` (Any), `map` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetLandTileAt`](KO-Runtime-Helpers-A#helper-aacb1df14a10e80c).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile`](KO-Runtime-Helpers-C#helper-cf7e778e683274b1): `bridge.GetLandscapeTile(cellX, cellY, world)`.
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldTileRecord`](KO-Runtime-Helpers-3#helper-326cd9f5f9963fb3): `BuildWorldTileRecord("land", 0, land[0], cellX, cellY, land[1], 0, 0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetLandTileAt(InjectionValue x, InjectionValue y, InjectionValue map)

        {

            int cellX = NumberConversions.ToInt(x);

            int cellY = NumberConversions.ToInt(y);

            int world = NumberConversions.ToInt(map);

            int[] land = bridge.GetLandscapeTile(cellX, cellY, world) ?? Array.Empty<int>();

            return land.Length >= 2

                ? BuildWorldTileRecord("land", 0, land[0], cellX, cellY, land[1], 0, 0)

                : new InjectionValue(Array.Empty<InjectionValue>());

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getlandtiledata"></a>

[Українська](UO-Commands-13#entry-api-uo-getlandtiledata) · [Русский](RU-UO-Commands-13#entry-api-uo-getlandtiledata) · [English](EN-UO-Commands-10#entry-api-uo-getlandtiledata) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getlandtiledata) · [Français](FR-UO-Commands-11#entry-api-uo-getlandtiledata) · [Italiano](IT-UO-Commands-10#entry-api-uo-getlandtiledata) · [Español](ES-UO-Commands-11#entry-api-uo-getlandtiledata) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getlandtiledata) · [日本語](JA-UO-Commands-11#entry-api-uo-getlandtiledata) · [한국어](KO-UO-Commands-11#entry-api-uo-getlandtiledata)

<a name="entry-api-uo-getlandtiledata-uogetlandtiledata"></a>
## UO.GetLandTileData

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-getlandtiledata-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetLandTileData(object? tile);
```

타일데이터에서 확장된 토지 참조 레코드를 읽습니다.

<a name="entry-api-uo-getlandtiledata-매개변수"></a>
### 매개변수

- `tile`는 serial가 아닌 그래픽/type 항목이며 셀 내의 인덱스도 아닙니다. 랜드 테이블은 팀 이름 자체로 선택됩니다.

<a name="entry-api-uo-getlandtiledata-반환값"></a>
### 반환값

유효한 graphic에 대한 7 필드 배열. 이름(string)을 제외한 모든 필드 int:

- `[0] graphic` — graphic/type 기록.
- `[1] flags` — 하위 32 플래그 비트.
- `[2] name` - 타일 데이터의 이름(string).
- `[3] texId` - ID 지상 텍스처.
- `[4] wet` — 1 습식 설치인 경우, 그렇지 않은 경우 0.
- `[5] impassable` — 통과할 수 없는 경우 1, 그렇지 않은 경우 0.
- `[6] noDiagonal` — 1이면 noDiagonal이고, 그렇지 않으면 0입니다.

잘못된 graphic의 경우 참조 속성이 없습니다. 짧은 배열 `[переданный graphic, 0, ""]`이 반환됩니다. 속성을 읽기 전에 전체 길이를 확인하세요. 이것은 파스칼 레코드나 객체 목록이 아닙니다.

<a name="entry-api-uo-getlandtiledata-동작"></a>
### 동작

- 이 명령은 타일 데이터를 읽고 세계에서 graphic가 있는 항목이 필요하지 않습니다. 플래그는 리소스를 설명합니다. 결과는 전체 경로 확인을 대체하지 않습니다.

<a name="entry-api-uo-getlandtiledata-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-getlandtiledata-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetLandTileData(0x0003);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getlandtiledata-1-항목-이름-읽기---직접-스크립트"></a>
#### 1. 항목 이름 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 타일은 선택한 테이블의 숫자 graphic입니다.
- data[2]에는 이름이 포함됩니다. 길이 확인은 유효하지 않은 graphic의 짧은 항목과 전체 항목을 구분합니다.

```csharp
var data = UO.GetLandTileData(0x0003);
if (Truth(ArrayLength(data) == 7))
{
    UO.Print(data[2]);
}
else
{
    UO.Print("Tiledata entry is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlandtiledata-2-개별-부울-플래그-확인---스크립트-기능"></a>
#### 2. 개별 부울 플래그 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- data[5]는 별도의 전달 불가능한 필드입니다: 1(조건 충족), 0(조건 충족되지 않음).
- 이 검사는 셀의 다른 개체나 캐릭터의 능력을 고려하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var data = UO.GetLandTileData(0x0003);
    if (Truth(ArrayLength(data) == 7))
    {
        if (Truth(data[5]))
        {
            UO.Print("Impassable flag is set");
        }
        else
        {
            UO.Print("Impassable flag is not set");
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlandtiledata-3-graphic-및-일반-플래그-마스크-인쇄---스크립트-클래스"></a>
#### 3. graphic 및 일반 플래그 마스크 인쇄 - 스크립트 클래스

**매개변수와 실행 흐름:**

- data[0]는 전송된 graphic를 반복하며, data[1]는 일반 플래그 마스크입니다.
- 마스크에는 동시에 여러 비트가 포함될 수 있습니다. 그 수치는 serial가 아닙니다.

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
        var data = UO.GetLandTileData(0x0003);
        if (Truth(ArrayLength(data) == 7))
        {
            UO.Print("Graphic: " + Convert.ToString(data[0]));
            UO.Print("Flags: " + Convert.ToString(data[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getlandtiledata-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-getlandtiledata-uogetlandtiledatatile--uogetlandtiledataany"></a>
#### `UO.GetLandTileData(tile)` — `UO.GetLandTileData(Any)`

**매개변수:** `tile` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-5#helper-5f176945d5e54cda).
- [`InjectionScript.Runtime.InjectionApiUO.BuildTileData`](KO-Runtime-Helpers-A#helper-aead358980b7fa11): `BuildTileData(0, Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getlandtiledata":

                    return BuildTileData(0, Arg(0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getlandtilesarray"></a>

[Українська](UO-Commands-13#entry-api-uo-getlandtilesarray) · [Русский](RU-UO-Commands-13#entry-api-uo-getlandtilesarray) · [English](EN-UO-Commands-10#entry-api-uo-getlandtilesarray) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getlandtilesarray) · [Français](FR-UO-Commands-11#entry-api-uo-getlandtilesarray) · [Italiano](IT-UO-Commands-10#entry-api-uo-getlandtilesarray) · [Español](ES-UO-Commands-11#entry-api-uo-getlandtilesarray) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getlandtilesarray) · [日本語](JA-UO-Commands-11#entry-api-uo-getlandtilesarray) · [한국어](KO-UO-Commands-11#entry-api-uo-getlandtilesarray)

<a name="entry-api-uo-getlandtilesarray-uogetlandtilesarray"></a>
## UO.GetLandTilesArray

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-getlandtilesarray-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetLandTilesArray(object? xmin, object? ymin, object? xmax, object? ymax, object? worldNum, object? tileType);
```

직사각형의 graphic/type에 있는 육지 타일을 검색합니다.

<a name="entry-api-uo-getlandtilesarray-매개변수"></a>
### 매개변수

- `xmin` — 두 각도를 포함한 세계 좌표입니다. 0..65535. 재배열된 각도는 정규화됩니다. 영역은 1 000 000 셀 이하입니다. 잘못된 경계로 인해 지도를 읽기 전에 스크립트 오류가 발생합니다.
- `ymin` — 두 각도를 포함한 세계 좌표입니다. 0..65535. 재배열된 각도는 정규화됩니다. 영역은 1 000 000 셀 이하입니다. 잘못된 경계로 인해 지도를 읽기 전에 스크립트 오류가 발생합니다.
- `xmax` — 두 각도를 포함한 세계 좌표입니다. 0..65535. 재배열된 각도는 정규화됩니다. 영역은 1 000 000 셀 이하입니다. 잘못된 경계로 인해 지도를 읽기 전에 스크립트 오류가 발생합니다.
- `ymax` — 두 각도를 포함한 세계 좌표입니다. 0..65535. 재배열된 각도는 정규화됩니다. 영역은 1 000 000 셀 이하입니다. 잘못된 경계로 인해 지도를 읽기 전에 스크립트 오류가 발생합니다.
- `worldNum` — 지도/패싯 0..255; UO.WorldNum()를 사용하세요. 또 다른 맵은 빈 배열을 제공합니다. 청크 간에 맵이 변경되면 부분 결과가 삭제됩니다.
- `tileType` - 하나의 graphic/type 타일, 일반적으로 0..65535; 이건 serial가 아닙니다. 0는 정확한 graphic 0이고, -1는 type를 의미하지 않습니다. 일치하지 않는 type는 빈 결과를 제공합니다.

<a name="entry-api-uo-getlandtilesarray-반환값"></a>
### 반환값

항목 배열 [graphic, X, Y, Z]; 모든 분야 int. graphic - 지구의 type, Z - 기초. 일치 항목 없음: 빈 배열. 수량은 결과 자체가 아니라 ArrayLength(결과)입니다. 색인은 0로 시작합니다. 이는 bool, serial 또는 Pascal 레코드가 아닙니다. 일곱 번째 출력 매개변수가 없습니다.

<a name="entry-api-uo-getlandtilesarray-동작"></a>
### 동작

- 로컬 데이터를 읽습니다. 검색은 FindItem/FindCount을 변경하지 않으며 이동, 대상 또는 네트워크 명령을 수행하지 않습니다.
- 순서: X 오름차순, X - Y 오름차순. 한 셀의 기록은 브리지의 순서를 보존합니다. 거리나 높이를 기준으로 정렬되지 않습니다.
- 검색은 약 1ms의 소프트 예산으로 최대 32 셀 단위로 처리됩니다. 취소는 서빙 사이에 확인됩니다. 복잡한 셀이나 콜드 읽기는 예산을 초과할 수 있습니다. 넓은 영역을 나누는 것이 좋습니다. 책을 읽는 동안 세상은 바뀔 수 있다.

<a name="entry-api-uo-getlandtilesarray-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-getlandtilesarray-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetLandTilesArray(UO.GetX(), UO.GetY(), UO.GetX() + 2, UO.GetY() + 2, UO.WorldNum(), 0x0003);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getlandtilesarray-1-문자-근처-검색---직접-스크립트"></a>
#### 1. 문자 근처 검색 - 직접 스크립트

**매개변수와 실행 흐름:**

- x/y — 위치 self, 지도 — 현재 지도. 3×3 영역에는 경계가 포함됩니다. Ex 2에서는 type가 일반 형식 1로 전송됩니다. 귀하의 리소스에 맞게 샘플을 변경하십시오. 이것은 ID 객체가 아닌 graphic 객체입니다.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetLandTilesArray(x, y, x + 2, y + 2, map, 0x0003);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getlandtilesarray-2-재배치된-각도-및-모든-필드-출력---스크립트-기능"></a>
#### 2. 재배치된 각도 및 모든 필드 출력 - 스크립트 기능

**매개변수와 실행 흐름:**

- 2×2 영역은 큰 각도에서 작은 각도로 이동됩니다. 알고리즘 자체는 경계를 정규화합니다. 행 - 하나의 레코드; PrintTile는 전체적으로 선언되었으며 아무것도 이동하지 않고 숫자 형식만 지정합니다. graphic - type, x/y - 좌표, z - 높이, hue - 색상. 토지의 경우 조건부 hue=0가 전달됩니다. 토지 기록에 색상 필드가 없습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetLandTilesArray(x + 1, y + 1, x, y, map, 0x0003);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], 0);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlandtilesarray-3-재시도-제한을-사용하여-다시-폴링---스크립트-클래스"></a>
#### 3. 재시도 제한을 사용하여 다시 폴링 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 하나의 셀에 대해 최대 3번의 검색이 가능합니다. 시도 사이 WaitAsync(250). 호출할 때마다 새로운 결과가 생성됩니다. 길이가 0인 것은 객체가 서버에서 영구적으로 누락된 것이 아니라 현재 일치하는 항목이 없음을 의미합니다.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetLandTilesArray(x, y, x, y, map, 0x0003);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getlandtilesarray-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-getlandtilesarray-uogetlandtilesarrayxmin-ymin-xmax-ymax-worldnum-tiletype--uogetlandtilesarrayanyanyanyanyanyany"></a>
#### `UO.GetLandTilesArray(xmin, ymin, xmax, ymax, worldNum, tileType)` — `UO.GetLandTilesArray(Any,Any,Any,Any,Any,Any)`

**매개변수:** `xmin` (Any), `ymin` (Any), `xmax` (Any), `ymax` (Any), `worldNum` (Any), `tileType` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-0#helper-06d02ec5b669d141).
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](KO-Runtime-Helpers-F#helper-fdd414f5fdb81c43): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getlandtilesarray":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, false);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getlandtilesarrayex"></a>

[Українська](UO-Commands-13#entry-api-uo-getlandtilesarrayex) · [Русский](RU-UO-Commands-13#entry-api-uo-getlandtilesarrayex) · [English](EN-UO-Commands-10#entry-api-uo-getlandtilesarrayex) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getlandtilesarrayex) · [Français](FR-UO-Commands-11#entry-api-uo-getlandtilesarrayex) · [Italiano](IT-UO-Commands-11#entry-api-uo-getlandtilesarrayex) · [Español](ES-UO-Commands-11#entry-api-uo-getlandtilesarrayex) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getlandtilesarrayex) · [日本語](JA-UO-Commands-12#entry-api-uo-getlandtilesarrayex) · [한국어](KO-UO-Commands-11#entry-api-uo-getlandtilesarrayex)

<a name="entry-api-uo-getlandtilesarrayex-uogetlandtilesarrayex"></a>
## UO.GetLandTilesArrayEx

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-getlandtilesarrayex-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetLandTilesArrayEx(object? xmin, object? ymin, object? xmax, object? ymax, object? worldNum, object? tileTypes);
```

직사각형의 graphic/type에 있는 육지 타일을 검색합니다.

<a name="entry-api-uo-getlandtilesarrayex-매개변수"></a>
### 매개변수

- `xmin` — 두 각도를 포함한 세계 좌표입니다. 0..65535. 재배열된 각도는 정규화됩니다. 영역은 1 000 000 셀 이하입니다. 잘못된 경계로 인해 지도를 읽기 전에 스크립트 오류가 발생합니다.
- `ymin` — 두 각도를 포함한 세계 좌표입니다. 0..65535. 재배열된 각도는 정규화됩니다. 영역은 1 000 000 셀 이하입니다. 잘못된 경계로 인해 지도를 읽기 전에 스크립트 오류가 발생합니다.
- `xmax` — 두 각도를 포함한 세계 좌표입니다. 0..65535. 재배열된 각도는 정규화됩니다. 영역은 1 000 000 셀 이하입니다. 잘못된 경계로 인해 지도를 읽기 전에 스크립트 오류가 발생합니다.
- `ymax` — 두 각도를 포함한 세계 좌표입니다. 0..65535. 재배열된 각도는 정규화됩니다. 영역은 1 000 000 셀 이하입니다. 잘못된 경계로 인해 지도를 읽기 전에 스크립트 오류가 발생합니다.
- `worldNum` — 지도/패싯 0..255; UO.WorldNum()를 사용하세요. 또 다른 맵은 빈 배열을 제공합니다. 청크 간에 맵이 변경되면 부분 결과가 삭제됩니다.
- `tileTypes` — 숫자 배열 graphic/type; 일치하는 각 type가 켜집니다. type를 반복해도 항목이 중복되지 않습니다. 스칼라도 하나의 type로 간주됩니다. 빈 배열은 모든 것을 의미합니다 type; 하나의 0 배열은 0만 검색합니다.

<a name="entry-api-uo-getlandtilesarrayex-반환값"></a>
### 반환값

항목 배열 [graphic, X, Y, Z]; 모든 분야 int. graphic - 지구의 type, Z - 기초. 일치 항목 없음: 빈 배열. 수량은 결과 자체가 아니라 ArrayLength(결과)입니다. 색인은 0로 시작합니다. 이는 bool, serial 또는 Pascal 레코드가 아닙니다. 일곱 번째 출력 매개변수가 없습니다.

<a name="entry-api-uo-getlandtilesarrayex-동작"></a>
### 동작

- 로컬 데이터를 읽습니다. 검색은 FindItem/FindCount을 변경하지 않으며 이동, 대상 또는 네트워크 명령을 수행하지 않습니다.
- 순서: X 오름차순, X - Y 오름차순. 한 셀의 기록은 브리지의 순서를 보존합니다. 거리나 높이를 기준으로 정렬되지 않습니다.
- 검색은 약 1ms의 소프트 예산으로 최대 32 셀 단위로 처리됩니다. 취소는 서빙 사이에 확인됩니다. 복잡한 셀이나 콜드 읽기는 예산을 초과할 수 있습니다. 넓은 영역을 나누는 것이 좋습니다. 책을 읽는 동안 세상은 바뀔 수 있다.

<a name="entry-api-uo-getlandtilesarrayex-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-getlandtilesarrayex-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetLandTilesArrayEx(UO.X(), UO.Y(), UO.X() + 1, UO.Y() + 1, UO.WorldNum(), new[] { 0x0003 });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getlandtilesarrayex-1-문자-근처-검색---직접-스크립트"></a>
#### 1. 문자 근처 검색 - 직접 스크립트

**매개변수와 실행 흐름:**

- x/y — 위치 self, 지도 — 현재 지도. 3×3 영역에는 경계가 포함됩니다. Ex 2에서는 type가 일반 형식 1로 전송됩니다. 귀하의 리소스에 맞게 샘플을 변경하십시오. 이것은 ID 객체가 아닌 graphic 객체입니다.

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0003;
types[1] = 0x0004;
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetLandTilesArrayEx(x, y, x + 2, y + 2, map, types);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getlandtilesarrayex-2-재배치된-각도-및-모든-필드-출력---스크립트-기능"></a>
#### 2. 재배치된 각도 및 모든 필드 출력 - 스크립트 기능

**매개변수와 실행 흐름:**

- 2×2 영역은 큰 각도에서 작은 각도로 이동됩니다. 알고리즘 자체는 경계를 정규화합니다. 행 - 하나의 레코드; PrintTile는 전체적으로 선언되었으며 아무것도 이동하지 않고 숫자 형식만 지정합니다. graphic - type, x/y - 좌표, z - 높이, hue - 색상. 토지의 경우 조건부 hue=0가 전달됩니다. 토지 기록에 색상 필드가 없습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] types = new dynamic[checked((int)(1) + 1)];
    types[0] = 0x0003;
    types[1] = 0x0004;
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetLandTilesArrayEx(x + 1, y + 1, x, y, map, types);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], 0);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlandtilesarrayex-3-재시도-제한을-사용하여-다시-폴링---스크립트-클래스"></a>
#### 3. 재시도 제한을 사용하여 다시 폴링 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 하나의 셀에 대해 최대 3번의 검색이 가능합니다. 시도 사이 WaitAsync(250). 호출할 때마다 새로운 결과가 생성됩니다. 길이가 0인 것은 객체가 서버에서 영구적으로 누락된 것이 아니라 현재 일치하는 항목이 없음을 의미합니다.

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
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = 0x0003;
        types[1] = 0x0004;
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetLandTilesArrayEx(x, y, x, y, map, types);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getlandtilesarrayex-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-getlandtilesarrayex-uogetlandtilesarrayexxmin-ymin-xmax-ymax-worldnum-tiletypes--uogetlandtilesarrayexanyanyanyanyanyany"></a>
#### `UO.GetLandTilesArrayEx(xmin, ymin, xmax, ymax, worldNum, tileTypes)` — `UO.GetLandTilesArrayEx(Any,Any,Any,Any,Any,Any)`

**매개변수:** `xmin` (Any), `ymin` (Any), `xmax` (Any), `ymax` (Any), `worldNum` (Any), `tileTypes` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-E#helper-e7fa1105e25b6d7c).
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](KO-Runtime-Helpers-F#helper-fdd414f5fdb81c43): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](KO-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(5)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getlandtilesarrayex":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), false);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getlandscapetile"></a>

[Українська](UO-Commands-13#entry-api-uo-getlandscapetile) · [Русский](RU-UO-Commands-13#entry-api-uo-getlandscapetile) · [English](EN-UO-Commands-10#entry-api-uo-getlandscapetile) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getlandscapetile) · [Français](FR-UO-Commands-11#entry-api-uo-getlandscapetile) · [Italiano](IT-UO-Commands-11#entry-api-uo-getlandscapetile) · [Español](ES-UO-Commands-11#entry-api-uo-getlandscapetile) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getlandscapetile) · [日本語](JA-UO-Commands-12#entry-api-uo-getlandscapetile) · [한국어](KO-UO-Commands-11#entry-api-uo-getlandscapetile)

<a name="entry-api-uo-getlandscapetile-uogetlandscapetile"></a>
## UO.GetLandscapeTile

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-getlandscapetile-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetLandscapeTile(object? x, object? y, object? map);
```

현재 카드의 한 셀의 토지를 읽습니다.

<a name="entry-api-uo-getlandscapetile-매개변수"></a>
### 매개변수

- `x` — 현재 로드된 지도의 X 셀. 검프 내부 위치가 아닌 세계 좌표입니다.
- `y` — 현재 로드된 지도의 Y 셀. 검프 내부 위치가 아닌 세계 좌표입니다.
- `map` — 카드 번호. 이 인수가 선택한 양식에 없으면 현재 맵이 사용됩니다. 실제 클라이언트는 현재 로드된 지도에서만 타일을 읽습니다.

<a name="entry-api-uo-getlandscapetile-반환값"></a>
### 반환값

3개의 배열 int: `[0] graphic` - type 토지; `[1] z` — 지구의 세계 고도; `[2] flags` — 타일 데이터 플래그의 낮은 32 비트. 카드/타일을 사용할 수 없거나 토지가 없으면 빈 배열 `[]`이 반환됩니다. 이것은 세 개의 타일 목록이 아닌 단순한 기록입니다.

<a name="entry-api-uo-getlandscapetile-동작"></a>
### 동작

- 데이터는 현재 로드된 지도를 참조합니다. 다른 카드나 연결할 수 없는 셀은 빈 배열이 됩니다. 직접 타일 쿼리는 지도 불일치를 추가로 보고할 수 있습니다. GetWorldCell 및 GetWorldTilesArray는 이러한 메시지 없이 즉시 빈 배열을 반환합니다.
- 배열 인덱스는 0로 시작합니다. 필드를 읽기 전에 ArrayLength를 확인하세요. Z은 세계 고도를 의미합니다. 레이어는 타일데이터의 장비 속성이고 인덱스는 셀 항목의 일련번호입니다.

<a name="entry-api-uo-getlandscapetile-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-getlandscapetile-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getlandscapetile-1-캐릭터-아래의-땅을-보여주세요---직접-스크립트"></a>
#### 1. 캐릭터 아래의 땅을 보여주세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- x/y는 캐릭터의 위치에서 가져옵니다. map=WorldNum() 현재 지도를 선택합니다.
- 인덱싱하기 전에 세 개의 필드가 있는지 확인합니다. 토지[0] - graphic, 토지[1] - Z.

```csharp
var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
if (Truth(ArrayLength(land) >= 3))
{
    UO.Print("Graphic: " + Convert.ToString(land[0]));
    UO.Print("Ground Z: " + Convert.ToString(land[1]));
}
else
{
    UO.Print("Land is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlandscapetile-2-인접한-셀의-높이-비교---스크립트-기능"></a>
#### 2. 인접한 셀의 높이 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- x+1는 이웃 셀이고, y와 지도는 보존됩니다.
- deltaZ 토지와 캐릭터를 비교합니다. 이것은 통과성 테스트가 아닙니다. 브리지와 정적 장치는 별도로 계산됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var land = UO.GetLandscapeTile(UO.GetX() + 1, UO.GetY(), UO.WorldNum());
    if (Truth(ArrayLength(land) >= 3))
    {
        var deltaZ = land[1] - UO.GetZ();
        UO.Print("Ground height difference: " + Convert.ToString(deltaZ));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlandscapetile-3-발견한-땅의-이름-읽기---시나리오-수업"></a>
#### 3. 발견한 땅의 이름 읽기 - 시나리오 수업

**매개변수와 실행 흐름:**

- group=0 토지를 선택합니다. 땅[0] — graphic.
- GetTileName는 텍스트를 반환하고 GetLandscapeTile는 배열을 반환합니다.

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
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var name = UO.GetTileName(0, land[0]);
            UO.Print(name);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getlandscapetile-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-getlandscapetile-uogetlandscapetilex-y-map--uogetlandscapetileanyanyany"></a>
#### `UO.GetLandscapeTile(x, y, map)` — `UO.GetLandscapeTile(Any,Any,Any)`

**매개변수:** `x` (Any), `y` (Any), `map` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetLandscapeTile`](KO-Runtime-Helpers-3#helper-3483b7adf5b7a959).
- [`InjectionScript.Runtime.InjectionApiUO.ToArray`](KO-Runtime-Helpers-C#helper-c195d1df47f93812): `ToArray(bridge.GetLandscapeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile`](KO-Runtime-Helpers-C#helper-cf7e778e683274b1): `bridge.GetLandscapeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetLandscapeTile(InjectionValue x, InjectionValue y, InjectionValue map)

            => ToArray(bridge.GetLandscapeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getlastmenuitems"></a>

[Українська](UO-Commands-13#entry-api-uo-getlastmenuitems) · [Русский](RU-UO-Commands-13#entry-api-uo-getlastmenuitems) · [English](EN-UO-Commands-10#entry-api-uo-getlastmenuitems) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getlastmenuitems) · [Français](FR-UO-Commands-11#entry-api-uo-getlastmenuitems) · [Italiano](IT-UO-Commands-11#entry-api-uo-getlastmenuitems) · [Español](ES-UO-Commands-11#entry-api-uo-getlastmenuitems) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getlastmenuitems) · [日本語](JA-UO-Commands-12#entry-api-uo-getlastmenuitems) · [한국어](KO-UO-Commands-11#entry-api-uo-getlastmenuitems)

<a name="entry-api-uo-getlastmenuitems-uogetlastmenuitems"></a>
## UO.GetLastMenuItems

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-getlastmenuitems-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetLastMenuItems();
```

이미 열려 있는 기존 서버 메뉴의 항목을 읽어옵니다.

<a name="entry-api-uo-getlastmenuitems-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-getlastmenuitems-반환값"></a>
### 반환값

문자열 배열. 품목 이름/설명 줄 GetBadNewbieItems. 적합한 메뉴가 없으면 빈 배열이 생성됩니다.

<a name="entry-api-uo-getlastmenuitems-동작"></a>
### 동작

- 마지막 사진 메뉴 ServerMenus가 선택되었습니다. 이 명령은 메뉴를 열지 않고, 후크를 배치하지 않으며, 항목을 선택하지 않습니다. 이것은 상황에 맞는 메뉴나 일반 서버 검프가 아닙니다.
- 순서는 모델의 포인트에 해당합니다. 목록은 스냅샷입니다. 후속 메뉴 변경은 저장된 배열을 업데이트하지 않습니다.

<a name="entry-api-uo-getlastmenuitems-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-getlastmenuitems-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetLastMenuItems();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getlastmenuitems-1-모든-항목-표시---직접-스크립트"></a>
#### 1. 모든 항목 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 빈 배열은 루프로부터 안전합니다.

```csharp
var items = UO.GetLastMenuItems();
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getlastmenuitems-2-첫-번째-포인트는-스크립트-기능입니다"></a>
#### 2. 첫 번째 포인트는 스크립트 기능입니다.

**매개변수와 실행 흐름:**

- 인덱스 0는 크기를 확인한 후에만 읽습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetLastMenuItems();
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlastmenuitems-3-닫기-전에-스냅샷-저장---스크립트-클래스"></a>
#### 3. 닫기 전에 스냅샷 저장 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 서버 메뉴를 취소한 후에도 어레이는 계속 사용 가능합니다.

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
        var items = UO.GetLastMenuItems();
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getlastmenuitems-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-getlastmenuitems-uogetlastmenuitems--uogetlastmenuitems"></a>
#### `UO.GetLastMenuItems()` — `UO.GetLastMenuItems()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-D#helper-d43a5d5e58f4574b).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](KO-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetLastMenuItems())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuItems`](KO-Runtime-Helpers-E#helper-e9ab1447f350d576): `bridge.GetLastMenuItems()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getlastmenuitems": return StringArray(bridge.GetLastMenuItems());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getlayer"></a>

[Українська](UO-Commands-13#entry-api-uo-getlayer) · [Русский](RU-UO-Commands-13#entry-api-uo-getlayer) · [English](EN-UO-Commands-10#entry-api-uo-getlayer) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getlayer) · [Français](FR-UO-Commands-11#entry-api-uo-getlayer) · [Italiano](IT-UO-Commands-11#entry-api-uo-getlayer) · [Español](ES-UO-Commands-11#entry-api-uo-getlayer) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getlayer) · [日本語](JA-UO-Commands-12#entry-api-uo-getlayer) · [한국어](KO-UO-Commands-11#entry-api-uo-getlayer)

<a name="entry-api-uo-getlayer-uogetlayer"></a>
## UO.GetLayer

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-getlayer-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.GetLayer();
string UO.GetLayer(object? id);
```

<a name="entry-api-uo-getlayer-매개변수"></a>
### 매개변수

- `id` — 특정 개체의 일련 번호 또는 확인 가능한 별칭(예: "self", "backpack", "lasttarget" 또는 AddObject에서 저장한 이름)입니다. 그래픽/type는 여기로 전송되지 않습니다. 인수 없는 형식에서는 self를 사용합니다.

<a name="entry-api-uo-getlayer-반환값"></a>
### 반환값

string는 "Rhand", "Lhand", "Hat", "Bpack" 또는 "Mount"과 같은 레이어 이름입니다. 레이어 번호의 첫 번째 정식 이름이 반환되므로 헬멧은 "Hat"으로, Backpack는 "Bpack"으로 출력됩니다. 레이어 0, 알 수 없는 항목 또는 self는 "잘못됨"을 제공합니다. 0이 아닌 알 수 없는 숫자는 "0xNN" 형식으로 지정됩니다. serial도 아니고 graphic도 아니고 높이 Z도 아닙니다.

<a name="entry-api-uo-getlayer-동작"></a>
### 동작

- 이 명령은 클라이언트의 로컬 데이터를 읽습니다. 대상을 보내지 않으며 서버의 개체를 변경하지 않습니다.
- 숫자 0는 유효한 데이터 값일 수 있습니다. 해당 속성 값뿐만 아니라 Exists(serial)를 통해 객체가 없는지 확인합니다.

<a name="entry-api-uo-getlayer-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-getlayer-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetLayer("backpack");
UO.Print("GetLayer: " + Convert.ToString(result));
```

<a name="entry-api-uo-getlayer-1-오른손에-있는-객체의-레이어-결정---직접-스크립트"></a>
#### 1. 오른손에 있는 객체의 레이어 결정 - 직접 스크립트

**매개변수와 실행 흐름:**

- ObjAtLayer("Rhand")는 오른쪽에 있는 항목을 선택합니다. 0은 빈 슬롯을 의미합니다.
- GetLayer는 발견된 항목의 serial을 수신하고 "Rhand" 문자열을 반환합니다.

```csharp
object? item = UO.ObjAtLayer("Rhand");
if (item is string serial)
{
    var layer = UO.GetLayer(serial);
    UO.Print(layer);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlayer-2-backpack-레이어-이름-확인---스크립트-기능"></a>
#### 2. Backpack 레이어 이름 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- id="backpack" — 현재 캐릭터 배낭의 serial
- 별칭 Backpack이 아닌 표준 이름 Bpack이 확인됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var layer = UO.GetLayer("backpack");
    if (Truth(layer == "Bpack"))
    {
        UO.Print("Player backpack layer");
    }
    else
    {
        UO.Print("Layer: " + layer);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlayer-3-장비-부족-처리---스크립트-클래스"></a>
#### 3. 장비 부족 ​​처리 - 스크립트 클래스

**매개변수와 실행 흐름:**

- lastobject는 유효한 항목 별칭이어야 합니다.
- 유효하지 않음은 레이어 0을 의미합니다. 이것 자체만으로는 아이템이 분실되었음을 증명할 수 없습니다. 가방에 있는 아이템도 장착되어 있지 않습니다.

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
        var layer = UO.GetLayer("lastobject");
        if (Truth(layer == "Invalid"))
        {
            UO.Print("No equipment layer");
        }
        else
        {
            UO.Print("Equipment layer: " + layer);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getlayer-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-getlayer-uogetlayer--uogetlayer"></a>
#### `UO.GetLayer()` — `UO.GetLayer()`

**매개변수:** 매개변수가 없습니다.

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetLayer`](KO-Runtime-Helpers-5#helper-5a8ffc9d0e17bfde).
- [`InjectionScript.Runtime.InjectionApiUO.GetLayer`](KO-Runtime-Helpers-7#helper-731645e8f7334e3c): `GetLayer(new InjectionValue(bridge.Self))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string GetLayer() => GetLayer(new InjectionValue(bridge.Self));
```

<a name="entry-api-uo-getlayer-uogetlayerid--uogetlayerany"></a>
#### `UO.GetLayer(id)` — `UO.GetLayer(Any)`

**매개변수:** `id` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetLayer`](KO-Runtime-Helpers-7#helper-731645e8f7334e3c).
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](KO-Runtime-Helpers-F#helper-f2f5e82fcd56a770): `ConvertLayer(bridge.GetLayer(GetObject(id)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLayer`](KO-Runtime-Helpers-A#helper-a622243a4c42b56c): `bridge.GetLayer(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getlayercount"></a>

[Українська](UO-Commands-13#entry-api-uo-getlayercount) · [Русский](RU-UO-Commands-13#entry-api-uo-getlayercount) · [English](EN-UO-Commands-10#entry-api-uo-getlayercount) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getlayercount) · [Français](FR-UO-Commands-11#entry-api-uo-getlayercount) · [Italiano](IT-UO-Commands-11#entry-api-uo-getlayercount) · [Español](ES-UO-Commands-11#entry-api-uo-getlayercount) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getlayercount) · [日本語](JA-UO-Commands-12#entry-api-uo-getlayercount) · [한국어](KO-UO-Commands-11#entry-api-uo-getlayercount)

<a name="entry-api-uo-getlayercount-uogetlayercount"></a>
## UO.GetLayerCount

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-getlayercount-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetLayerCount(object? x, object? y, object? worldNum);
```

하나의 셀에 있는 비지구 기하학 기록을 계산합니다.

<a name="entry-api-uo-getlayercount-매개변수"></a>
### 매개변수

- `x` — 검프의 위치가 아닌 현재 지도 셀의 세계 좌표 X입니다.
- `y` — 현재 지도 셀의 월드 Y 좌표입니다.
- `worldNum` — 카드/패싯 번호; UO.WorldNum()를 사용하세요. 현재 로드된 카드만 읽습니다.

<a name="entry-api-uo-getlayercount-반환값"></a>
### 반환값

int — GetStaticTiles가 수신한 트리플 graphic/Z/hue 수. 현재 클라이언트에서는 Static, Multi 및 Item이 고려됩니다. 동일한 높이의 여러 레코드가 별도로 계산됩니다. 빈 사각형/다른 카드는 0을 제공합니다. 이는 장비 레이어 번호, 층수, 고유 높이 수, bool가 아닙니다.

<a name="entry-api-uo-getlayercount-동작"></a>
### 동작

- 이 명령은 로컬 지도를 읽고 이동이나 대상을 트리거하지 않습니다. 맵 크기를 벗어난 셀은 인접한 열의 셀로 대체되지 않습니다.
- Z, graphic/type의 높이, hue의 색상, 깃발 및 장비 레이어는 서로 다른 의미를 갖습니다. Null graphic 또는 Z=0는 유효한 데이터일 수 있습니다. 결과 양식을 확인하세요.
- 구성은 GetLayer 또는 ObjAtLayer가 아닌 ReadStaticsXY에 해당합니다. 이 클라이언트에는 동적 항목과 다중 부품이 포함되어 있습니다.

<a name="entry-api-uo-getlayercount-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-getlayercount-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetLayerCount(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getlayercount-1-문자-아래의-레코드-수-계산---직접-스크립트"></a>
#### 1. 문자 아래의 레코드 수 계산 - 직접 스크립트

**매개변수와 실행 흐름:**

- 개수 - 셀 레코드 수 1는 논리적인 성공이 아니라 하나의 항목을 의미합니다.

```csharp
var count = UO.GetLayerCount(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print("Tile records: " + Convert.ToString(count));
```

<a name="entry-api-uo-getlayercount-2-인접한-셀-확인---스크립트-기능"></a>
#### 2. 인접한 셀 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- 기록이 없다고 해서 토지의 통행이 증명되는 것은 아닙니다. 녹음이 있다고 해서 그것이 벽이라는 것을 증명하는 것도 아니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    var count = UO.GetLayerCount(x, y, UO.WorldNum());
    if (Truth(count > 0))
    {
        UO.Print("Non-land geometry exists: " + Convert.ToString(count));
    }
    else
    {
        UO.Print("No loaded non-land records");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlayercount-3-두-맵-레이어의-콘텐츠-비교---스크립트-클래스"></a>
#### 3. 두 맵 레이어의 콘텐츠 비교 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 같은 월드에 있는 현재 셀과 주변 셀을 확인합니다. 레이어 수는 높이나 graphic가 아닙니다.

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
        int x = UO.GetX();
        int y = UO.GetY();
        int world = UO.WorldNum();
        int land = UO.GetLayerCount(x, y, world);
        int nearby = UO.GetLayerCount(x + 1, y, world);
        UO.Print($"Layers here: {land}; adjacent tile: {nearby}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getlayercount-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-getlayercount-uogetlayercountx-y-worldnum--uogetlayercountanyanyany"></a>
#### `UO.GetLayerCount(x, y, worldNum)` — `UO.GetLayerCount(Any,Any,Any)`

**매개변수:** `x` (Any), `y` (Any), `worldNum` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-5#helper-58ffa8c0595d94bd).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](KO-Runtime-Helpers-D#helper-dd71c8c75041b3cd): `bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getlayercount":

                    // Stealth's deprecated GetLayerCount(X,Y,WorldNum) is the

                    // number of static records at a map cell.  The portable

                    // bridge returns each record as Graphic/Z/Hue triples.

                    return new InjectionValue(bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2)).Length / 3);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getlife"></a>

[Українська](UO-Commands-13#entry-api-uo-getlife) · [Русский](RU-UO-Commands-13#entry-api-uo-getlife) · [English](EN-UO-Commands-10#entry-api-uo-getlife) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getlife) · [Français](FR-UO-Commands-11#entry-api-uo-getlife) · [Italiano](IT-UO-Commands-11#entry-api-uo-getlife) · [Español](ES-UO-Commands-11#entry-api-uo-getlife) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getlife) · [日本語](JA-UO-Commands-12#entry-api-uo-getlife) · [한국어](KO-UO-Commands-11#entry-api-uo-getlife)

<a name="entry-api-uo-getlife-uogetlife"></a>
## UO.GetLife

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-getlife-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetLife();
```

로컬 모델에서 현재 상태를 읽습니다.

<a name="entry-api-uo-getlife-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-getlife-반환값"></a>
### 반환값

int는 bool나 백분율이 아닌 Hits 필드의 값입니다. 0는 실제 값이거나 누락된 데이터를 나타낼 수 있습니다. 최대값 0은 제수로 사용할 수 없습니다. 다른 사람의 mobile의 경우 의미가 알려지지 않았을 수 있습니다. HP/HitsMax에는 정확한 포인트 대신 상대적인 서버 규모가 포함될 수 있습니다. HP=0는 사망을 증명하지 않습니다. 이에 대한 Dead/IsDead이 있습니다.

<a name="entry-api-uo-getlife-동작"></a>
### 동작

- 이 명령은 상태를 열지 않으며 서버 업데이트를 요청하지 않습니다. 클라이언트는 이미 로드된 데이터만 읽습니다. 특성을 변경하지 않으며 패킷을 보내지 않습니다.
- 결과는 별도의 독서입니다. Exists와 다음 도전 사이에 세상이 바뀔 수도 있습니다. 여러 쿼리는 원자성 스냅샷을 형성하지 않습니다.
- 객체를 읽을 때 World.Get은 누락된 또는 IsDestroyed를 거부하고 결과는 0입니다. HP/HitsMax는 이러한 필드가 있는 항목을 포함하여 엔터티에서 읽습니다. Mana/Stamina - 모바일 전용입니다. 논쟁 없이 self을 읽으세요. 매개변수가 없는 동일한 이름의 변형이 반드시 ID를 포함한 변형을 가질 필요는 없습니다. 서명을 참조하세요.
- 인수 없이 읽으면 누락되거나 파괴된 플레이어에 대해 0도 반환됩니다. 이는 World.Get을 통한 형식뿐만 아니라 직접 Mana/Stamina 및 최대값에 적용됩니다. 현재 죽은 캐릭터는 값을 유지할 수 있습니다.

<a name="entry-api-uo-getlife-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-getlife-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetLife();
UO.Print("GetLife: " + Convert.ToString(result));
```

<a name="entry-api-uo-getlife-1-캐릭터의-가치를-인쇄하세요---직접-스크립트"></a>
#### 1. 캐릭터의 가치를 인쇄하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self로 표시됩니다. 값은 하나의 숫자를 저장하고 변환합니다.ToString는 메시지용으로만 변환합니다.

```csharp
var value = UO.GetLife();
UO.Print("GetLife: " + Convert.ToString(value));
```

<a name="entry-api-uo-getlife-2-확인-또는-계산-시-값-적용---스크립트-기능"></a>
#### 2. 확인 또는 계산 시 값 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이 필드에 적용된 임계값 또는 계산이 표시됩니다. 조건의 숫자는 서버 제한이 아닌 예시 설정입니다. 최대값으로 나누기 전에 양성 여부를 확인합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetLife();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlife-3-전체-도우미-기능-readvalue---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 ReadValue - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이 이름에는 ID 형식이 없습니다. ReadValue 매개변수가 없으면 self를 읽습니다. 두 호출은 UO.Wait(1000)로 구분됩니다. 두 개의 스냅샷을 비교하면 중간 변경 사항이 누락될 수 있습니다.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.GetLife();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getlife-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-getlife-uogetlife--uogetlife"></a>
#### `UO.GetLife()` — `UO.GetLife()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetLife]`](KO-Runtime-Helpers-1#helper-12c2c25ce65e439f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](KO-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetHP(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getlocked"></a>

[Українська](UO-Commands-13#entry-api-uo-getlocked) · [Русский](RU-UO-Commands-13#entry-api-uo-getlocked) · [English](EN-UO-Commands-10#entry-api-uo-getlocked) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getlocked) · [Français](FR-UO-Commands-11#entry-api-uo-getlocked) · [Italiano](IT-UO-Commands-11#entry-api-uo-getlocked) · [Español](ES-UO-Commands-11#entry-api-uo-getlocked) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getlocked) · [日本語](JA-UO-Commands-12#entry-api-uo-getlocked) · [한국어](KO-UO-Commands-11#entry-api-uo-getlocked)

<a name="entry-api-uo-getlocked-uogetlocked"></a>
## UO.GetLocked

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-getlocked-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetLocked(object? id);
```

mobile 마비를 확인합니다.

<a name="entry-api-uo-getlocked-매개변수"></a>
### 매개변수

- `id` — 특정 개체의 필수 serial/ID: int, 16진수 문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type이 아닙니다. 지정되지 않은 이름은 0로 해석됩니다. 이 명령은 새 대상을 열지 않습니다. 인수는 필수입니다. 직접 self를 통과하세요.

<a name="entry-api-uo-getlocked-반환값"></a>
### 반환값

int 1 - 로드됨 mobile에는 IsParalyzed 속성이 있습니다. int 0 - 속성이 누락되었거나 객체가 mobile가 아니거나 알 수 없거나 삭제되었습니다. Locked라는 이름에도 불구하고 이것은 가슴 자물쇠나 물건이 고정되어 있거나 움직일 수 없는 어떤 이유도 아닙니다. 동일한 플래그는 Paralyzed로 읽혀집니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-getlocked-동작"></a>
### 동작

- 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동할 필요도 없습니다.
- 결과는 읽는 순간을 가리킨다. UO.Wait 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.
- Locked라는 이름에도 불구하고 이것은 가슴 자물쇠나 물건이 고정되어 있거나 움직일 수 없는 어떤 이유도 아닙니다. Paralyzed와 동일한 플래그를 읽습니다.

<a name="entry-api-uo-getlocked-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-getlocked-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetLocked("self");
UO.Print("GetLocked: " + Convert.ToString(result));
```

<a name="entry-api-uo-getlocked-1-자신의-상태를-확인하세요---직접-스크립트"></a>
#### 1. 자신의 상태를 확인하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- self 인수는 해당 문자를 명시적으로 선택합니다. 상태 - 1/0에만 해당됩니다.
- Locked라는 이름에도 불구하고 이것은 가슴 자물쇠나 물건이 고정되어 있거나 움직일 수 없는 어떤 이유도 아닙니다. Paralyzed와 동일한 플래그를 읽습니다.

```csharp
var state = UO.GetLocked("self");
var paralyzed = UO.Paralyzed();
UO.Print("GetLocked: " + Convert.ToString(state));
UO.Print("Paralyzed: " + Convert.ToString(paralyzed));
```

<a name="entry-api-uo-getlocked-2-선택됨-확인-mobile---스크립트-기능"></a>
#### 2. 선택됨 확인 mobile - 스크립트 기능

**매개변수와 실행 흐름:**

- IsNpc 제목 및 알 수 없는 개체는 제외됩니다. target은 변경되는 lasttarget에 대한 실시간 참조가 아닌 단일 serial을 저장합니다.
- 결과는 IsParalyzed 필드를 참조합니다. 클라이언트가 적절한 상태를 수신한 후에만 데이터가 업데이트됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetLocked(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlocked-3-일시-중지-전과-후의-상태-비교---스크립트-클래스"></a>
#### 3. 일시 중지 전과 후의 상태 비교 - 스크립트 클래스

**매개변수와 실행 흐름:**

- UO.Wait(500) — 밀리초 단위로 일시 중지됩니다. 이후에는 mobile이 여전히 존재하는지 별도로 확인합니다.
- 두 이미지가 비교됩니다. 중간 변경 사항이 누락될 수 있으며 이는 서버 이벤트에 대한 지속적인 구독이 아닙니다.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.GetLocked(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.GetLocked(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getlocked-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-getlocked-uogetlockedid--uogetlockedany"></a>
#### `UO.GetLocked(id)` — `UO.GetLocked(Any)`

**매개변수:** `id` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetLocked`](KO-Runtime-Helpers-4#helper-44f0788249c91f56).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](KO-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetLocked(InjectionValue id) => bridge.GetLocked(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getluck"></a>

[Українська](UO-Commands-13#entry-api-uo-getluck) · [Русский](RU-UO-Commands-13#entry-api-uo-getluck) · [English](EN-UO-Commands-10#entry-api-uo-getluck) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getluck) · [Français](FR-UO-Commands-11#entry-api-uo-getluck) · [Italiano](IT-UO-Commands-11#entry-api-uo-getluck) · [Español](ES-UO-Commands-11#entry-api-uo-getluck) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getluck) · [日本語](JA-UO-Commands-12#entry-api-uo-getluck) · [한국어](KO-UO-Commands-11#entry-api-uo-getluck)

<a name="entry-api-uo-getluck-uogetluck"></a>
## UO.GetLuck

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-getluck-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetLuck();
```

캐릭터의 상태 카운터(행운 포인트)를 읽습니다.

<a name="entry-api-uo-getluck-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-getluck-반환값"></a>
### 반환값

int — 행운 포인트, 클라이언트 모델의 0..65535. 0는 실제 값이거나, 데이터가 없거나, 누락/파괴된 플레이어일 수 있습니다. 이는 bool, ID 또는 type가 아닌 수량입니다. 1는 성공이 아니라 하나의 단위를 의미합니다. 이 명령은 개체를 반복하지 않으며 배열을 반환하지 않습니다.

<a name="entry-api-uo-getluck-동작"></a>
### 동작

- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- 게임 스레드에서 읽으면 Player가 필요합니다.Luck 현재 플레이어가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 장비가 정렬되지 않고, 보너스가 다시 계산되지 않으며, 상태가 요청되지 않으며, 업데이트를 기다리지 않습니다. 현재 유령은 파괴된 플레이어와 동일하지 않습니다.
- Luck 상태 type >= 4에서 UInt16으로 저장된 서버 행운 포인트를 읽습니다. 이는 백분율, 임의의 숫자 또는 전리품 품질을 보장하지 않습니다. 읽을 때 클라이언트는 드롭률을 계산하지 않으며 장비 보너스를 추가하지 않습니다.
- CharacterStatus는 업데이트하기 전에 필요한 본문을 확인합니다. Weight는 자체 확장 상태인 슬롯 - type 3, Luck - type 4, 서버 WeightMax - type 5에서 사용할 수 있습니다. 선택적 카운터가 없는 컴팩트/오래된 패키지는 이전 캐시를 그대로 유지합니다. 새 플레이어는 처음부터 시작됩니다. 통화는 새로운 상태를 받았다는 것을 증명하지 않습니다.
- 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다. C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.

<a name="entry-api-uo-getluck-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-getluck-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetLuck();
UO.Print("GetLuck: " + Convert.ToString(result));
```

<a name="entry-api-uo-getluck-1-저장된-카운터-표시---직접-스크립트"></a>
#### 1. 저장된 카운터 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- value는 자신의 문자에 대한 인수 없는 호출을 한 번 저장합니다. Convert.ToString는 의미를 변경하지 않고 로그 번호의 형식을 지정합니다.

```csharp
var value = UO.GetLuck();
UO.Print("Luck: " + Convert.ToString(value));
```

<a name="entry-api-uo-getluck-2-변화-관찰---스크립트-기능"></a>
#### 2. 변화 관찰 - 스크립트 기능

**매개변수와 실행 흐름:**

- UO.Wait(500)는 500 밀리초 단위로 전후를 구분합니다. 차이는 양수, 0 또는 음수일 수 있습니다. 중간 업데이트 및 캐릭터 변경은 생략될 수 있습니다. 일시 정지가 그 예입니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetLuck();
    await Delay(500);
    var after = UO.GetLuck();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getluck-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- LuckAtLeast(최소) 숫자 요구 사항을 받습니다. 1000는 예시이지 한도나 비율이 아닙니다. 플레이어 부재를 거부하고 행운을 한 번 읽고 bool: true 또는 false 값 >= 최소값으로 반환합니다. 행운 자체는 bool가 아닙니다. 캐시된 포인트를 비교하여 전리품 드롭을 예측하지 않습니다.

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
        if (Truth(Truth(LuckAtLeast(1000)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic LuckAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetLuck();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getluck-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-getluck-uogetluck--uogetluck"></a>
#### `UO.GetLuck()` — `UO.GetLuck()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetLuck]`](KO-Runtime-Helpers-A#helper-ab80724025fec0e7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Luck`](KO-Runtime-Helpers-E#helper-e85e223d751ec801): `bridge.Luck`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.Luck
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getmana"></a>

[Українська](UO-Commands-13#entry-api-uo-getmana) · [Русский](RU-UO-Commands-13#entry-api-uo-getmana) · [English](EN-UO-Commands-10#entry-api-uo-getmana) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getmana) · [Français](FR-UO-Commands-11#entry-api-uo-getmana) · [Italiano](IT-UO-Commands-11#entry-api-uo-getmana) · [Español](ES-UO-Commands-11#entry-api-uo-getmana) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getmana) · [日本語](JA-UO-Commands-12#entry-api-uo-getmana) · [한국어](KO-UO-Commands-11#entry-api-uo-getmana)

<a name="entry-api-uo-getmana-uogetmana"></a>
## UO.GetMana

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-getmana-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetMana();
dynamic UO.GetMana(object? objID);
```

로컬 모델에서 현재 마나를 읽습니다.

<a name="entry-api-uo-getmana-매개변수"></a>
### 매개변수

- `objID` — 표시된 형식의 선택적 개체: serial 숫자/16진수 문자열, self, lasttarget 또는 등록된 이름 AddObject. 이것은 type가 아닙니다. 논쟁 없이 self을 읽으세요. 일부 형식의 알 수 없는 텍스트로 인해 변환 오류가 발생합니다. 전화하기 전에 이름을 확인하세요.

<a name="entry-api-uo-getmana-반환값"></a>
### 반환값

int는 백분율이나 bool가 아닌 Mana 필드의 값입니다. 0는 실제 값이거나 누락된 데이터를 나타낼 수 있습니다. 최대값 0은 제수로 사용할 수 없습니다. 다른 사람의 mobile의 경우 의미가 알려지지 않았을 수 있습니다. HP/HitsMax에는 정확한 포인트 대신 상대적인 서버 규모가 포함될 수 있습니다. HP=0는 사망을 증명하지 않습니다. Dead/IsDead가 있습니다.

<a name="entry-api-uo-getmana-동작"></a>
### 동작

- 이 명령은 상태를 열지 않으며 서버 업데이트를 요청하지 않습니다. 클라이언트는 이미 로드된 데이터만 읽습니다. 특성을 변경하지 않으며 패킷을 보내지 않습니다.
- 결과는 별도의 독서입니다. Exists와 다음 도전 사이에 세상이 바뀔 수도 있습니다. 여러 쿼리는 원자성 스냅샷을 형성하지 않습니다.
- 객체를 읽을 때 World.Get은 누락된 또는 IsDestroyed를 거부하고 결과는 0입니다. HP/HitsMax는 이러한 필드가 있는 항목을 포함하여 엔터티에서 읽습니다. Mana/Stamina - 모바일 전용입니다. 논쟁 없이 self을 읽으세요. 매개변수가 없는 동일한 이름의 변형이 반드시 ID를 포함한 변형을 가질 필요는 없습니다. 서명을 참조하세요.
- 인수 없이 읽으면 누락되거나 파괴된 플레이어에 대해 0도 반환됩니다. 이는 World.Get을 통한 형식뿐만 아니라 직접 Mana/Stamina 및 최대값에 적용됩니다. 현재 죽은 캐릭터는 값을 유지할 수 있습니다.

<a name="entry-api-uo-getmana-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-getmana-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetMana();
UO.Print("GetMana: " + Convert.ToString(result));
```

<a name="entry-api-uo-getmana-1-캐릭터의-가치를-인쇄하세요---직접-스크립트"></a>
#### 1. 캐릭터의 가치를 인쇄하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self로 표시됩니다. 값은 하나의 숫자를 저장하고 변환합니다.ToString는 메시지용으로만 변환합니다.

```csharp
var value = UO.GetMana();
UO.Print("GetMana: " + Convert.ToString(value));
```

<a name="entry-api-uo-getmana-2-확인-또는-계산-시-값-적용---스크립트-기능"></a>
#### 2. 확인 또는 계산 시 값 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이 필드에 적용된 임계값 또는 계산이 표시됩니다. 조건의 숫자는 서버 제한이 아닌 예시 설정입니다. 최대값으로 나누기 전에 양성 여부를 확인합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetMana();
    if (Truth(value >= 10))
    {
        UO.Print("At least ten mana points are known");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getmana-3-전체-도우미-기능-readvalue---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 ReadValue - 스크립트 클래스

**매개변수와 실행 흐름:**

- lasttarget — 이전에 선택한 개체; Exists는 가용성을 확인합니다. obj는 ReadValue의 유일한 매개변수입니다. 이 함수는 명령 번호를 변경하지 않고 반환하며 전체 내용이 제공됩니다.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetMana(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getmana-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-getmana-uogetmana--uogetmana"></a>
#### `UO.GetMana()` — `UO.GetMana()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMana]`](KO-Runtime-Helpers-9#helper-99588d78f0b610ed).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`](KO-Runtime-Helpers-3#helper-3233fd8bd13bf59f): `bridge.Mana`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.Mana
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="entry-api-uo-getmana-uogetmanaobjid--uogetmanaany"></a>
#### `UO.GetMana(objID)` — `UO.GetMana(Any)`

**매개변수:** `objID` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-8#helper-80354b79a52f9eac).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMana`](KO-Runtime-Helpers-1#helper-155ae2b4d7d0e9b1): `bridge.GetMana(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`](KO-Runtime-Helpers-3#helper-3233fd8bd13bf59f): `bridge.Mana`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getmana": return new InjectionValue(arguments.Length > 0 ? bridge.GetMana(Arg(0)) : bridge.Mana);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getmapcell"></a>

[Українська](UO-Commands-13#entry-api-uo-getmapcell) · [Русский](RU-UO-Commands-13#entry-api-uo-getmapcell) · [English](EN-UO-Commands-10#entry-api-uo-getmapcell) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getmapcell) · [Français](FR-UO-Commands-11#entry-api-uo-getmapcell) · [Italiano](IT-UO-Commands-11#entry-api-uo-getmapcell) · [Español](ES-UO-Commands-11#entry-api-uo-getmapcell) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getmapcell) · [日本語](JA-UO-Commands-12#entry-api-uo-getmapcell) · [한국어](KO-UO-Commands-11#entry-api-uo-getmapcell)

<a name="entry-api-uo-getmapcell-uogetmapcell"></a>
## UO.GetMapCell

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-getmapcell-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetMapCell(object? x, object? y, object? worldNum);
```

하나의 지도 사각형에서 graphic, 높이 및 토지 플래그를 읽습니다.

<a name="entry-api-uo-getmapcell-매개변수"></a>
### 매개변수

- `x` — 검프의 위치가 아닌 현재 지도 셀의 세계 좌표 X입니다.
- `y` — 현재 지도 셀의 월드 Y 좌표입니다.
- `worldNum` — 카드/패싯 번호; UO.WorldNum()를 사용하세요. 현재 로드된 카드만 읽습니다.

<a name="entry-api-uo-getmapcell-반환값"></a>
### 반환값

3개의 int 배열: [0] graphic/type 토지, [1] 세계 Z 기지 토지, [2] 보조 32 타일데이터 플래그 비트. 액세스할 수 없는 셀이나 다른 카드로 인해 빈 배열이 생성됩니다. 이는 serial, bool 또는 Pascal 레코드가 아닙니다. .Tile/.Z 필드를 사용하지 마세요. 필드 수는 ArrayLength(cell)을 호출하세요.

<a name="entry-api-uo-getmapcell-동작"></a>
### 동작

- 이 명령은 로컬 지도를 읽고 이동이나 대상을 트리거하지 않습니다. 맵 크기를 벗어난 셀은 인접한 열의 셀로 대체되지 않습니다.
- Z, graphic/type의 높이, hue의 색상, 깃발 및 장비 레이어는 서로 다른 의미를 갖습니다. Null graphic 또는 Z=0는 유효한 데이터일 수 있습니다. 결과 양식을 확인하세요.

<a name="entry-api-uo-getmapcell-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-getmapcell-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetMapCell(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getmapcell-1-캐릭터의-밑바닥을-읽어보세요---직접-대본"></a>
#### 1. 캐릭터의 밑바닥을 읽어보세요 - 직접 대본

**매개변수와 실행 흐름:**

- X/Y는 self에서 가져오고, WorldNum는 현재 카드입니다. cell은 한 호출의 모든 필드를 저장합니다.
- 인덱스는 0로 시작합니다. cell[1]은 성공적인 검색을 나타내는 것이 아니라 높이입니다. 인덱싱하기 전에 빈 배열을 확인합니다.

```csharp
var cell = UO.GetMapCell(UO.GetX(), UO.GetY(), UO.WorldNum());
if (Truth(ArrayLength(cell) == 3))
{
    UO.Print("Type: " + Convert.ToString(cell[0]));
    UO.Print("Land Z: " + Convert.ToString(cell[1]));
    UO.Print("Flags: " + Convert.ToString(cell[2]));
}
else
{
    UO.Print("Map cell unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getmapcell-2-인접한-두-셀-비교---스크립트-기능"></a>
#### 2. 인접한 두 셀 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 두 번째 호출은 모두 동일한 카드를 사용하여 동쪽의 사각형을 읽습니다.
- 지면 높이의 차이는 통행 가능성을 증명하지 않습니다. 벽, 정체 장치 및 기타 물체를 별도로 확인합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var here = UO.GetMapCell(x, y, map);
    var east = UO.GetMapCell(x + 1, y, map);
    if (Truth(ArrayLength(here) == 3) && Truth(ArrayLength(east) == 3))
    {
        UO.Print("Land difference: " + Convert.ToString(east[1] - here[1]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getmapcell-3-지구의-바닥과-평균-표면-비교---스크립트-클래스"></a>
#### 3. 지구의 바닥과 평균 표면 비교 - 스크립트 클래스

**매개변수와 실행 흐름:**

- GetMapCell는 Land를 읽습니다.Z; GetSurfaceZ은 Land.AverageZ를 읽습니다.
- 두 값 모두 높이입니다. 경사진 곳에서는 다양할 수 있습니다. 이것은 집 바닥의 높이가 아닙니다.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var cell = UO.GetMapCell(x, y, map);
        if (Truth(ArrayLength(cell) == 3))
        {
            var average = UO.GetSurfaceZ(x, y, map);
            UO.Print("Base: " + Convert.ToString(cell[1]) + ", average: " + Convert.ToString(average));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getmapcell-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-getmapcell-uogetmapcellx-y-worldnum--uogetmapcellanyanyany"></a>
#### `UO.GetMapCell(x, y, worldNum)` — `UO.GetMapCell(Any,Any,Any)`

**매개변수:** `x` (Any), `y` (Any), `worldNum` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-3#helper-3dea6746a82d7400).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile`](KO-Runtime-Helpers-C#helper-cf7e778e683274b1): `bridge.GetLandscapeTile(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getmapcell":

                    return new InjectionValue(bridge.GetLandscapeTile(Arg(0), Arg(1), Arg(2))

                        .Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getmaxhp"></a>

[Українська](UO-Commands-13#entry-api-uo-getmaxhp) · [Русский](RU-UO-Commands-13#entry-api-uo-getmaxhp) · [English](EN-UO-Commands-10#entry-api-uo-getmaxhp) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getmaxhp) · [Français](FR-UO-Commands-11#entry-api-uo-getmaxhp) · [Italiano](IT-UO-Commands-11#entry-api-uo-getmaxhp) · [Español](ES-UO-Commands-11#entry-api-uo-getmaxhp) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getmaxhp) · [日本語](JA-UO-Commands-12#entry-api-uo-getmaxhp) · [한국어](KO-UO-Commands-11#entry-api-uo-getmaxhp)

<a name="entry-api-uo-getmaxhp-uogetmaxhp"></a>
## UO.GetMaxHP

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-getmaxhp-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetMaxHP();
int UO.GetMaxHP(object? id);
```

로컬 모델에서 최대 상태를 읽습니다.

<a name="entry-api-uo-getmaxhp-매개변수"></a>
### 매개변수

- `id` — 표시된 형식의 선택적 개체: serial 숫자/16진수 문자열, self, lasttarget 또는 등록된 이름 AddObject. 이것은 type가 아닙니다. 논쟁 없이 self을 읽으세요. 일부 형식의 알 수 없는 텍스트로 인해 변환 오류가 발생합니다. 전화하기 전에 이름을 확인하세요.

<a name="entry-api-uo-getmaxhp-반환값"></a>
### 반환값

int는 백분율이나 bool가 아닌 HitsMax 필드의 값입니다. 0는 실제 값이거나 누락된 데이터를 나타낼 수 있습니다. 최대값 0은 제수로 사용할 수 없습니다. 다른 사람의 mobile의 경우 의미가 알려지지 않았을 수 있습니다. HP/HitsMax에는 정확한 포인트 대신 상대적인 서버 규모가 포함될 수 있습니다. HP=0는 사망을 증명하지 않습니다. Dead/IsDead가 있습니다.

<a name="entry-api-uo-getmaxhp-동작"></a>
### 동작

- 이 명령은 상태를 열지 않으며 서버 업데이트를 요청하지 않습니다. 클라이언트는 이미 로드된 데이터만 읽습니다. 특성을 변경하지 않으며 패킷을 보내지 않습니다.
- 결과는 별도의 독서입니다. Exists와 다음 도전 사이에 세상이 바뀔 수도 있습니다. 여러 쿼리는 원자성 스냅샷을 형성하지 않습니다.
- 객체를 읽을 때 World.Get은 누락된 또는 IsDestroyed를 거부하고 결과는 0입니다. HP/HitsMax는 이러한 필드가 있는 항목을 포함하여 엔터티에서 읽습니다. Mana/Stamina - 모바일 전용입니다. 논쟁 없이 self을 읽으세요. 매개변수가 없는 동일한 이름의 변형이 반드시 ID를 포함한 변형을 가질 필요는 없습니다. 서명을 참조하세요.
- 인수 없이 읽으면 누락되거나 파괴된 플레이어에 대해 0도 반환됩니다. 이는 World.Get을 통한 형식뿐만 아니라 직접 Mana/Stamina 및 최대값에 적용됩니다. 현재 죽은 캐릭터는 값을 유지할 수 있습니다.

<a name="entry-api-uo-getmaxhp-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-getmaxhp-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetMaxHP();
UO.Print("GetMaxHP: " + Convert.ToString(result));
```

<a name="entry-api-uo-getmaxhp-1-캐릭터의-가치를-인쇄하세요---직접-스크립트"></a>
#### 1. 캐릭터의 가치를 인쇄하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self로 표시됩니다. 값은 하나의 숫자를 저장하고 변환합니다.ToString는 메시지용으로만 변환합니다.

```csharp
var value = UO.GetMaxHP();
UO.Print("GetMaxHP: " + Convert.ToString(value));
```

<a name="entry-api-uo-getmaxhp-2-확인-또는-계산-시-값-적용---스크립트-기능"></a>
#### 2. 확인 또는 계산 시 값 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이 필드에 적용된 임계값 또는 계산이 표시됩니다. 조건의 숫자는 서버 제한이 아닌 예시 설정입니다. 최대값으로 나누기 전에 양성 여부를 확인합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetMaxHP();
    if (Truth(value > 0))
    {
        UO.Print("Known HP percent: " + Convert.ToString(UO.GetHP() * 100 / value));
    }
    else
    {
        UO.Print("HP maximum unavailable");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getmaxhp-3-전체-도우미-기능-readvalue---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 ReadValue - 스크립트 클래스

**매개변수와 실행 흐름:**

- lasttarget — 이전에 선택한 개체; Exists는 가용성을 확인합니다. obj는 ReadValue의 유일한 매개변수입니다. 이 함수는 명령 번호를 변경하지 않고 반환하며 전체 내용이 제공됩니다.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetMaxHP(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getmaxhp-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-getmaxhp-uogetmaxhp--uogetmaxhp"></a>
#### `UO.GetMaxHP()` — `UO.GetMaxHP()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetMaxHP`](KO-Runtime-Helpers-E#helper-ebc128cac63c03e4).
- [`InjectionScript.Runtime.InjectionApiUO.GetMaxHP`](KO-Runtime-Helpers-B#helper-bcc512da59f1e98f): `GetMaxHP("self")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetMaxHP() => GetMaxHP("self");
```

<a name="entry-api-uo-getmaxhp-uogetmaxhpid--uogetmaxhpany"></a>
#### `UO.GetMaxHP(id)` — `UO.GetMaxHP(Any)`

**매개변수:** `id` (Any/Integer/String)

**결과:** `int` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-2#helper-219b571561e31f7c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](KO-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getmaxhp": return new InjectionValue(bridge.GetMaxHP(Arg(0, bridge.Self)));
```

<a name="entry-api-uo-getmaxhp-uogetmaxhpid--uogetmaxhpinteger"></a>
#### `UO.GetMaxHP(id)` — `UO.GetMaxHP(Integer)`

**매개변수:** `id` (Any/Integer/String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetMaxHP`](KO-Runtime-Helpers-9#helper-9e920aba57bdf223).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](KO-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetMaxHP(int id) => bridge.GetMaxHP(id);
```

<a name="entry-api-uo-getmaxhp-uogetmaxhpid--uogetmaxhpstring"></a>
#### `UO.GetMaxHP(id)` — `UO.GetMaxHP(String)`

**매개변수:** `id` (Any/Integer/String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetMaxHP`](KO-Runtime-Helpers-B#helper-bcc512da59f1e98f).
- [`InjectionScript.Runtime.InjectionApiUO.GetMaxHP`](KO-Runtime-Helpers-9#helper-9e920aba57bdf223): `GetMaxHP(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetMaxHP(string id) => GetMaxHP(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getmaxlife"></a>

[Українська](UO-Commands-13#entry-api-uo-getmaxlife) · [Русский](RU-UO-Commands-13#entry-api-uo-getmaxlife) · [English](EN-UO-Commands-10#entry-api-uo-getmaxlife) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getmaxlife) · [Français](FR-UO-Commands-11#entry-api-uo-getmaxlife) · [Italiano](IT-UO-Commands-11#entry-api-uo-getmaxlife) · [Español](ES-UO-Commands-11#entry-api-uo-getmaxlife) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getmaxlife) · [日本語](JA-UO-Commands-12#entry-api-uo-getmaxlife) · [한국어](KO-UO-Commands-11#entry-api-uo-getmaxlife)

<a name="entry-api-uo-getmaxlife-uogetmaxlife"></a>
## UO.GetMaxLife

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-getmaxlife-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetMaxLife();
```

로컬 모델에서 최대 상태를 읽습니다.

<a name="entry-api-uo-getmaxlife-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-getmaxlife-반환값"></a>
### 반환값

int는 백분율이나 bool가 아닌 HitsMax 필드의 값입니다. 0는 실제 값이거나 누락된 데이터를 나타낼 수 있습니다. 최대값 0은 제수로 사용할 수 없습니다. 다른 사람의 mobile의 경우 의미가 알려지지 않았을 수 있습니다. HP/HitsMax에는 정확한 포인트 대신 상대적인 서버 규모가 포함될 수 있습니다. HP=0는 사망을 증명하지 않습니다. Dead/IsDead가 있습니다.

<a name="entry-api-uo-getmaxlife-동작"></a>
### 동작

- 이 명령은 상태를 열지 않으며 서버 업데이트를 요청하지 않습니다. 클라이언트는 이미 로드된 데이터만 읽습니다. 특성을 변경하지 않으며 패킷을 보내지 않습니다.
- 결과는 별도의 독서입니다. Exists와 다음 도전 사이에 세상이 바뀔 수도 있습니다. 여러 쿼리는 원자성 스냅샷을 형성하지 않습니다.
- 객체를 읽을 때 World.Get은 누락된 또는 IsDestroyed를 거부하고 결과는 0입니다. HP/HitsMax는 이러한 필드가 있는 항목을 포함하여 엔터티에서 읽습니다. Mana/Stamina - 모바일 전용입니다. 논쟁 없이 self을 읽으세요. 매개변수가 없는 동일한 이름의 변형이 반드시 ID를 포함한 변형을 가질 필요는 없습니다. 서명을 참조하세요.
- 인수 없이 읽으면 누락되거나 파괴된 플레이어에 대해 0도 반환됩니다. 이는 World.Get을 통한 형식뿐만 아니라 직접 Mana/Stamina 및 최대값에 적용됩니다. 현재 죽은 캐릭터는 값을 유지할 수 있습니다.

<a name="entry-api-uo-getmaxlife-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-getmaxlife-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetMaxLife();
UO.Print("GetMaxLife: " + Convert.ToString(result));
```

<a name="entry-api-uo-getmaxlife-1-캐릭터의-가치를-인쇄하세요---직접-스크립트"></a>
#### 1. 캐릭터의 가치를 인쇄하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self로 표시됩니다. 값은 하나의 숫자를 저장하고 변환합니다.ToString는 메시지용으로만 변환합니다.

```csharp
var value = UO.GetMaxLife();
UO.Print("GetMaxLife: " + Convert.ToString(value));
```

<a name="entry-api-uo-getmaxlife-2-확인-또는-계산-시-값-적용---스크립트-기능"></a>
#### 2. 확인 또는 계산 시 값 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이 필드에 적용된 임계값 또는 계산이 표시됩니다. 조건의 숫자는 서버 제한이 아닌 예시 설정입니다. 최대값으로 나누기 전에 양성 여부를 확인합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetMaxLife();
    if (Truth(value > 0))
    {
        UO.Print("Known HP percent: " + Convert.ToString(UO.GetHP() * 100 / value));
    }
    else
    {
        UO.Print("HP maximum unavailable");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getmaxlife-3-전체-도우미-기능-readvalue---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 ReadValue - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이 이름에는 ID 형식이 없습니다. ReadValue 매개변수가 없으면 self를 읽습니다. 두 호출은 UO.Wait(1000)로 구분됩니다. 두 개의 스냅샷을 비교하면 중간 변경 사항이 누락될 수 있습니다.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.GetMaxLife();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getmaxlife-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-getmaxlife-uogetmaxlife--uogetmaxlife"></a>
#### `UO.GetMaxLife()` — `UO.GetMaxLife()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxLife]`](KO-Runtime-Helpers-2#helper-2f88967e5a13c513).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](KO-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetMaxHP(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getmaxmana"></a>

[Українська](UO-Commands-13#entry-api-uo-getmaxmana) · [Русский](RU-UO-Commands-13#entry-api-uo-getmaxmana) · [English](EN-UO-Commands-10#entry-api-uo-getmaxmana) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getmaxmana) · [Français](FR-UO-Commands-11#entry-api-uo-getmaxmana) · [Italiano](IT-UO-Commands-11#entry-api-uo-getmaxmana) · [Español](ES-UO-Commands-11#entry-api-uo-getmaxmana) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getmaxmana) · [日本語](JA-UO-Commands-12#entry-api-uo-getmaxmana) · [한국어](KO-UO-Commands-11#entry-api-uo-getmaxmana)

<a name="entry-api-uo-getmaxmana-uogetmaxmana"></a>
## UO.GetMaxMana

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-getmaxmana-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetMaxMana();
dynamic UO.GetMaxMana(object? objID);
```

로컬 모델에서 최대 마나를 읽습니다.

<a name="entry-api-uo-getmaxmana-매개변수"></a>
### 매개변수

- `objID` — 표시된 형식의 선택적 개체: serial 숫자/16진수 문자열, self, lasttarget 또는 등록된 이름 AddObject. 이것은 type가 아닙니다. 논쟁 없이 self을 읽으세요. 일부 형식의 알 수 없는 텍스트로 인해 변환 오류가 발생합니다. 전화하기 전에 이름을 확인하세요.

<a name="entry-api-uo-getmaxmana-반환값"></a>
### 반환값

int는 백분율이나 bool가 아닌 ManaMax 필드의 값입니다. 0는 실제 값이거나 누락된 데이터를 나타낼 수 있습니다. 최대값 0은 제수로 사용할 수 없습니다. 다른 사람의 mobile의 경우 의미가 알려지지 않았을 수 있습니다. HP/HitsMax에는 정확한 포인트 대신 상대적인 서버 규모가 포함될 수 있습니다. HP=0는 사망을 증명하지 않습니다. Dead/IsDead가 있습니다.

<a name="entry-api-uo-getmaxmana-동작"></a>
### 동작

- 이 명령은 상태를 열지 않으며 서버 업데이트를 요청하지 않습니다. 클라이언트는 이미 로드된 데이터만 읽습니다. 특성을 변경하지 않으며 패킷을 보내지 않습니다.
- 결과는 별도의 독서입니다. Exists와 다음 도전 사이에 세상이 바뀔 수도 있습니다. 여러 쿼리는 원자성 스냅샷을 형성하지 않습니다.
- 객체를 읽을 때 World.Get은 누락된 또는 IsDestroyed를 거부하고 결과는 0입니다. HP/HitsMax는 이러한 필드가 있는 항목을 포함하여 엔터티에서 읽습니다. Mana/Stamina - 모바일 전용입니다. 논쟁 없이 self을 읽으세요. 매개변수가 없는 동일한 이름의 변형이 반드시 ID를 포함한 변형을 가질 필요는 없습니다. 서명을 참조하세요.
- 인수 없이 읽으면 누락되거나 파괴된 플레이어에 대해 0도 반환됩니다. 이는 World.Get을 통한 형식뿐만 아니라 직접 Mana/Stamina 및 최대값에 적용됩니다. 현재 죽은 캐릭터는 값을 유지할 수 있습니다.

<a name="entry-api-uo-getmaxmana-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-getmaxmana-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetMaxMana();
UO.Print("GetMaxMana: " + Convert.ToString(result));
```

<a name="entry-api-uo-getmaxmana-1-캐릭터의-가치를-인쇄하세요---직접-스크립트"></a>
#### 1. 캐릭터의 가치를 인쇄하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self로 표시됩니다. 값은 하나의 숫자를 저장하고 변환합니다.ToString는 메시지용으로만 변환합니다.

```csharp
var value = UO.GetMaxMana();
UO.Print("GetMaxMana: " + Convert.ToString(value));
```

<a name="entry-api-uo-getmaxmana-2-확인-또는-계산-시-값-적용---스크립트-기능"></a>
#### 2. 확인 또는 계산 시 값 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이 필드에 적용된 임계값 또는 계산이 표시됩니다. 조건의 숫자는 서버 제한이 아닌 예시 설정입니다. 최대값으로 나누기 전에 양성 여부를 확인합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetMaxMana();
    if (Truth(value > 0))
    {
        UO.Print("Mana percent: " + Convert.ToString(UO.Mana() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getmaxmana-3-전체-도우미-기능-readvalue---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 ReadValue - 스크립트 클래스

**매개변수와 실행 흐름:**

- lasttarget — 이전에 선택한 개체; Exists는 가용성을 확인합니다. obj는 ReadValue의 유일한 매개변수입니다. 이 함수는 명령 번호를 변경하지 않고 반환하며 전체 내용이 제공됩니다.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetMaxMana(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getmaxmana-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-getmaxmana-uogetmaxmana--uogetmaxmana"></a>
#### `UO.GetMaxMana()` — `UO.GetMaxMana()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxMana]`](KO-Runtime-Helpers-0#helper-0d404dcbaea10516).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxMana`](KO-Runtime-Helpers-7#helper-761d2d1a6c5d63f8): `bridge.MaxMana`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxMana
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="entry-api-uo-getmaxmana-uogetmaxmanaobjid--uogetmaxmanaany"></a>
#### `UO.GetMaxMana(objID)` — `UO.GetMaxMana(Any)`

**매개변수:** `objID` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-C#helper-c35942ad08c6c1e4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxMana`](KO-Runtime-Helpers-B#helper-bf70d11a7da50361): `bridge.GetMaxMana(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getmaxmana": return new InjectionValue(bridge.GetMaxMana(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


