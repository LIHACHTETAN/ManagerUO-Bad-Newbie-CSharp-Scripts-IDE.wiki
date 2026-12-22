# UO 명령 24

<a name="entry-api-uo-setseason"></a>

[Українська](UO-Commands-28#entry-api-uo-setseason) · [Русский](RU-UO-Commands-28#entry-api-uo-setseason) · [English](EN-UO-Commands-21#entry-api-uo-setseason) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setseason) · [Français](FR-UO-Commands-23#entry-api-uo-setseason) · [Italiano](IT-UO-Commands-23#entry-api-uo-setseason) · [Español](ES-UO-Commands-23#entry-api-uo-setseason) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-setseason) · [日本語](JA-UO-Commands-25#entry-api-uo-setseason) · [한국어](KO-UO-Commands-24#entry-api-uo-setseason)

<a name="entry-api-uo-setseason-uosetseason"></a>
## UO.SetSeason

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-setseason-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetSeason(object? season);
```

표시된 계절을 로컬에서 변경합니다.

<a name="entry-api-uo-setseason-매개변수"></a>
### 매개변수

- `season` - int: 0..4; 0/위 4 아래의 값은 가장 가까운 경계로 제한됩니다. 숫자는 클라이언트의 열거형 시즌에 해당합니다.

<a name="entry-api-uo-setseason-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-setseason-동작"></a>
### 동작

- Bridge.SetSeason는 _world.ChangeSeason((Season)clamp(season,0,4), -1)를 호출합니다. 이것은 클라이언트의 세계를 보여주는 것이지, 서버 시즌을 변경하라는 요청이 아닙니다.
- 서버 데이터로 인해 나중에 시즌이 다시 변경될 수 있습니다. 이 명령은 지도, 서버 날씨 또는 달력 날짜를 변경하지 않습니다.

<a name="entry-api-uo-setseason-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setseason-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetSeason");
UO.SetSeason(0);
```

<a name="entry-api-uo-setseason-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 표시된 계절을 로컬에서 변경합니다.

```csharp
UO.SetSeason(0);
```

<a name="entry-api-uo-setseason-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Bridge.SetSeason는 _world.ChangeSeason((Season)clamp(season,0,4), -1)를 호출합니다. 이것은 클라이언트의 세계를 보여주는 것이지, 서버 시즌을 변경하라는 요청이 아닙니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSeason(4);
    return null;
}
```

<a name="entry-api-uo-setseason-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 서버 데이터로 인해 나중에 시즌이 다시 변경될 수 있습니다. 이 명령은 지도, 서버 날씨 또는 달력 날짜를 변경하지 않습니다.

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
        UO.SetSeason(99);
        UO.Print("Season clamped to 4");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setseason-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setseason-uosetseasonseason--uosetseasonany"></a>
#### `UO.SetSeason(season)` — `UO.SetSeason(Any)`

**매개변수:** `season` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-5#helper-58f150932377d959).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSeason`](KO-Runtime-Helpers-1#helper-1a8ab3f50f01fd2c): `bridge.SetSeason(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setseason": bridge.SetSeason(Arg(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setshowz"></a>

[Українська](UO-Commands-28#entry-api-uo-setshowz) · [Русский](RU-UO-Commands-28#entry-api-uo-setshowz) · [English](EN-UO-Commands-21#entry-api-uo-setshowz) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setshowz) · [Français](FR-UO-Commands-23#entry-api-uo-setshowz) · [Italiano](IT-UO-Commands-23#entry-api-uo-setshowz) · [Español](ES-UO-Commands-23#entry-api-uo-setshowz) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-setshowz) · [日本語](JA-UO-Commands-25#entry-api-uo-setshowz) · [한국어](KO-UO-Commands-24#entry-api-uo-setshowz)

<a name="entry-api-uo-setshowz-uosetshowz"></a>
## UO.SetShowZ

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-setshowz-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetShowZ(object? stateValue);
```

로컬 플래그 showZ 런타임을 변경합니다.

<a name="entry-api-uo-setshowz-매개변수"></a>
### 매개변수

- `stateValue` - 0가 꺼집니다. 0이 아닌 모든 정수가 포함됩니다.

<a name="entry-api-uo-setshowz-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-setshowz-동작"></a>
### 동작

- showZ에 NumberConversions.ToInt 뒤에 0 또는 1 값을 할당합니다. 이 함수 자체는 좌표를 변경하지 않으며 패킷을 보내지도 않습니다.
- 이는 현재 런타임의 호환성 저장소입니다. 프로젝트 비공개 mulPath/showZ에는 소비자가 없습니다. 변경 사항은 자산을 다시 로드하거나 높이 표시를 변경하지 않습니다.

<a name="entry-api-uo-setshowz-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setshowz-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetShowZ");
UO.SetShowZ(1);
```

<a name="entry-api-uo-setshowz-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 로컬 플래그 showZ 런타임을 변경합니다.

```csharp
UO.SetShowZ(1);
```

<a name="entry-api-uo-setshowz-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- showZ에 NumberConversions.ToInt 뒤에 0 또는 1 값을 할당합니다. 이 함수 자체는 좌표를 변경하지 않으며 패킷을 보내지도 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetShowZ(0);
    return null;
}
```

<a name="entry-api-uo-setshowz-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이는 현재 런타임의 호환성 저장소입니다. 프로젝트 비공개 mulPath/showZ에는 소비자가 없습니다. 변경 사항은 자산을 다시 로드하거나 높이 표시를 변경하지 않습니다.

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
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetShowZ(value);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setshowz-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setshowz-uosetshowzstatevalue--uosetshowzany"></a>
#### `UO.SetShowZ(stateValue)` — `UO.SetShowZ(Any)`

**매개변수:** `stateValue` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SetShowZ`](KO-Runtime-Helpers-0#helper-0001c359ff180853).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(stateValue)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetShowZ(InjectionValue stateValue) => showZ = NumberConversions.ToInt(stateValue) != 0 ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setsilentmode"></a>

[Українська](UO-Commands-28#entry-api-uo-setsilentmode) · [Русский](RU-UO-Commands-28#entry-api-uo-setsilentmode) · [English](EN-UO-Commands-21#entry-api-uo-setsilentmode) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setsilentmode) · [Français](FR-UO-Commands-23#entry-api-uo-setsilentmode) · [Italiano](IT-UO-Commands-23#entry-api-uo-setsilentmode) · [Español](ES-UO-Commands-23#entry-api-uo-setsilentmode) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-setsilentmode) · [日本語](JA-UO-Commands-25#entry-api-uo-setsilentmode) · [한국어](KO-UO-Commands-24#entry-api-uo-setsilentmode)

<a name="entry-api-uo-setsilentmode-uosetsilentmode"></a>
## UO.SetSilentMode

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-setsilentmode-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetSilentMode(object? value);
```

로컬 플래그 SilentMode 런타임을 변경합니다.

<a name="entry-api-uo-setsilentmode-매개변수"></a>
### 매개변수

- `value` - 0가 꺼집니다. 0이 아닌 모든 정수가 포함됩니다.

<a name="entry-api-uo-setsilentmode-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-setsilentmode-동작"></a>
### 동작

- SilentMode를 0/1로 저장합니다. GumpLinesResult는 플래그를 읽습니다. 0를 사용하면 비어 있지 않은 결과 GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription가 추가로 텍스트 창에 인쇄되어 열립니다. 1를 사용하면 이 추가 표시가 억제됩니다. 반환된 배열은 변경되지 않습니다. 기타 Print 사운드와 서버 메시지는 억제되지 않습니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-setsilentmode-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setsilentmode-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetSilentMode");
UO.SetSilentMode(1);
```

<a name="entry-api-uo-setsilentmode-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- SilentMode를 0/1로 저장합니다. GumpLinesResult는 플래그를 읽습니다. 0를 사용하면 비어 있지 않은 결과 GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription가 추가로 텍스트 창에 인쇄되어 열립니다. 1를 사용하면 이 추가 표시가 억제됩니다. 반환된 배열은 변경되지 않습니다. 기타 Print 사운드와 서버 메시지는 억제되지 않습니다.

```csharp
UO.SetSilentMode(1);
```

<a name="entry-api-uo-setsilentmode-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- SilentMode를 0/1로 저장합니다. GumpLinesResult는 플래그를 읽습니다. 0를 사용하면 비어 있지 않은 결과 GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription가 추가로 텍스트 창에 인쇄되어 열립니다. 1를 사용하면 이 추가 표시가 억제됩니다. 반환된 배열은 변경되지 않습니다. 기타 Print 사운드와 서버 메시지는 억제되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSilentMode(0);
    return null;
}
```

<a name="entry-api-uo-setsilentmode-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- SilentMode를 0/1로 저장합니다. GumpLinesResult는 플래그를 읽습니다. 0를 사용하면 비어 있지 않은 결과 GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription가 추가로 텍스트 창에 인쇄되어 열립니다. 1를 사용하면 이 추가 표시가 억제됩니다. 반환된 배열은 변경되지 않습니다. 기타 Print 사운드와 서버 메시지는 억제되지 않습니다.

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
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetSilentMode(value);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setsilentmode-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setsilentmode-uosetsilentmodevalue--uosetsilentmodeany"></a>
#### `UO.SetSilentMode(value)` — `UO.SetSilentMode(Any)`

**매개변수:** `value` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-6#helper-647432a633a9e16d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setsilentmode": state.SilentMode = Arg(0) != 0 ? 1 : 0; return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setskilllockstate"></a>

[Українська](UO-Commands-28#entry-api-uo-setskilllockstate) · [Русский](RU-UO-Commands-28#entry-api-uo-setskilllockstate) · [English](EN-UO-Commands-22#entry-api-uo-setskilllockstate) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setskilllockstate) · [Français](FR-UO-Commands-23#entry-api-uo-setskilllockstate) · [Italiano](IT-UO-Commands-23#entry-api-uo-setskilllockstate) · [Español](ES-UO-Commands-23#entry-api-uo-setskilllockstate) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-setskilllockstate) · [日本語](JA-UO-Commands-25#entry-api-uo-setskilllockstate) · [한국어](KO-UO-Commands-24#entry-api-uo-setskilllockstate)

<a name="entry-api-uo-setskilllockstate-uosetskilllockstate"></a>
## UO.SetSkillLockState

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-setskilllockstate-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetSkillLockState(object? skillName, object? skillState);
```

스킬 모드로의 변경을 요청합니다.

<a name="entry-api-uo-setskilllockstate-매개변수"></a>
### 매개변수

- `skillName` - 필수 기술: "Mining" 또는 "Animal Lore"와 같은 클라이언트 데이터의 이름 또는 0에서 Skills.Length−1까지의 십진수 색인, 숫자 또는 문자열. 이름의 대/소문자는 중요하지 않으며 후행 공백이 제거되고 _가 공백으로 대체됩니다. 색인이 주제의 ID 또는 1의 색인이 아닙니다. 숫자 문자열은 항상 색인을 의미합니다.
- `skillState` — 필수 모드: 0 — 증가, 1 — 감소, 2 — 차단. 이는 bool이 아닌 세 가지 코드입니다. true/false 모든 모드의 이름을 바꾸지 마세요.

<a name="entry-api-uo-setskilllockstate-반환값"></a>
### 반환값

void - 반환 값이 없습니다. 결과는 성공/실패로 사용되거나 true와 비교할 수 없습니다. 후속 읽기에서는 서버의 확인이 아닌 로컬 모델을 보여줍니다.

<a name="entry-api-uo-setskilllockstate-동작"></a>
### 동작

- 유효한 요청은 GameActions를 통해 하나의 패킷을 전송하고 즉시 로컬 모드를 변경합니다. 서버는 자체 제한 사항을 적용할 수 있습니다. 스킬이나 스텟의 증가는 보장되지 않습니다. 알 수 없는 스킬, 잘못된 인덱스/모드 및 누락된 문자는 패키지 없이 무시됩니다.
- 필수 기술: "Mining" 또는 "Animal Lore"와 같은 클라이언트 데이터의 이름 또는 0에서 Skills.Length−1까지의 십진수 색인, 숫자 또는 문자열. 이름의 대/소문자는 중요하지 않으며 후행 공백이 제거되고 _가 공백으로 대체됩니다. 색인이 주제의 ID 또는 1의 색인이 아닙니다. 숫자 문자열은 항상 색인을 의미합니다.
- ExecuteClientApiCompatibility는 명령 분기를 선택합니다. Text는 스킬 선택기를 읽고, Arg는 숫자와 모드를 읽습니다. 변환할 수 없는 인수는 변환 오류로 인해 호출이 실패할 수 있습니다.

<a name="entry-api-uo-setskilllockstate-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setskilllockstate-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetSkillLockState");
UO.SetSkillLockState("Mining", 2);
```

<a name="entry-api-uo-setskilllockstate-1-읽기-및-출력---직접-스크립트"></a>
#### 1. 읽기 및 출력 - 직접 스크립트

**매개변수와 실행 흐름:**

- 이 예에서는 선택기와 녹음 시 모드가 명시적으로 지정됩니다. 첫 번째 줄에서는 이름으로 스킬을 선택하거나 숫자로 특성을 선택합니다. Print 결과만 표시됩니다.

```csharp
var selector = "Mining";
var mode = 2;
UO.SetSkillLockState(selector, mode);
UO.Print(Convert.ToString(UO.GetSkillLockState(selector)));
```

<a name="entry-api-uo-setskilllockstate-2-조건-또는-비교에-적용---스크립트-기능"></a>
#### 2. 조건 또는 비교에 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 임계값 95.1 및 모드 0/1/2가 예로 제공됩니다. −1는 모드 변경 전 확인됩니다. 쓴 후에는 로컬 복사본만 읽혀집니다. 서버가 응답할 때까지 기다리지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var selector = "Mining";
    var before = UO.GetSkillLockState(selector);
    if (Truth(before >= 0) && Truth(before <= 2))
    {
        UO.SetSkillLockState(selector, 0);
        UO.Print(Convert.ToString(UO.GetSkillLockState(selector)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setskilllockstate-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 모든 도우미 코드는 Main 아래에 제공됩니다. 셀렉터는 스킬/특성을 선택하고, 모드는 녹화 모드를 설정합니다. ReadValue/ReadMode 원래 번호를 반환합니다. ApplyMode는 인수를 확인하고 작업을 수행하며 값을 반환하지 않습니다. 읽기 예시에서 UO.Wait(1000)는 두 장의 그림을 분리합니다.

<a name="entry-api-uo-setskilllockstate-기술"></a>
### 기술

[스킬](KO-Skill-Catalog)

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
        ApplyMode("Mining", 2);
        return null;
    }

    void ApplyMode(dynamic selector, dynamic mode)
    {
        if (Truth(mode < 0) || Truth(mode > 2))
        {
            return;
        }

        if (Truth(UO.GetSkillLockState(selector) < 0))
        {
            return;
        }

        UO.SetSkillLockState(selector, mode);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setskilllockstate-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setskilllockstate-uosetskilllockstateskillname-skillstate--uosetskilllockstateanyany"></a>
#### `UO.SetSkillLockState(skillName, skillState)` — `UO.SetSkillLockState(Any,Any)`

**매개변수:** `skillName` (Any), `skillState` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#helper-9a257937f8dcf08e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSkillLockState`](KO-Runtime-Helpers-E#helper-ed1b5b511a5836cd): `bridge.SetSkillLockState(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setskilllockstate":

                case "skilllockstate": bridge.SetSkillLockState(Text(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setstatlockstate"></a>

[Українська](UO-Commands-28#entry-api-uo-setstatlockstate) · [Русский](RU-UO-Commands-28#entry-api-uo-setstatlockstate) · [English](EN-UO-Commands-22#entry-api-uo-setstatlockstate) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setstatlockstate) · [Français](FR-UO-Commands-24#entry-api-uo-setstatlockstate) · [Italiano](IT-UO-Commands-23#entry-api-uo-setstatlockstate) · [Español](ES-UO-Commands-23#entry-api-uo-setstatlockstate) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-setstatlockstate) · [日本語](JA-UO-Commands-25#entry-api-uo-setstatlockstate) · [한국어](KO-UO-Commands-24#entry-api-uo-setstatlockstate)

<a name="entry-api-uo-setstatlockstate-uosetstatlockstate"></a>
## UO.SetStatLockState

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-setstatlockstate-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetStatLockState(object? statNum, object? statState);
```

특성 모드로의 변경을 요청합니다.

<a name="entry-api-uo-setstatlockstate-매개변수"></a>
### 매개변수

- `statNum` - 필수 특성번호: 0 - 변환.ToString, 1 - DEX, 2 - INT. 이는 현재 값이 아니며 문자열 이름도 아닙니다.
- `statState` — 필수 모드: 0 — 증가, 1 — 감소, 2 — 차단. 이는 bool이 아닌 세 가지 코드입니다. true/false 모든 모드의 이름을 바꾸지 마세요.

<a name="entry-api-uo-setstatlockstate-반환값"></a>
### 반환값

void - 반환 값이 없습니다. 결과는 성공/실패로 사용되거나 true와 비교할 수 없습니다. 후속 읽기에서는 서버의 확인이 아닌 로컬 모델을 보여줍니다.

<a name="entry-api-uo-setstatlockstate-동작"></a>
### 동작

- 유효한 요청은 GameActions를 통해 하나의 패킷을 전송하고 즉시 로컬 모드를 변경합니다. 서버는 자체 제한 사항을 적용할 수 있습니다. 스킬이나 스텟의 증가는 보장되지 않습니다. 알 수 없는 스킬, 잘못된 인덱스/모드 및 누락된 문자는 패키지 없이 무시됩니다.
- 필수 특성 번호: 0 - 변환.ToString, 1 - DEX, 2 - INT. 이는 현재 값이 아니며 문자열 이름도 아닙니다.
- ExecuteClientApiCompatibility는 명령 분기를 선택합니다. Text는 스킬 선택기를 읽고, Arg는 숫자와 모드를 읽습니다. 변환할 수 없는 인수는 변환 오류로 인해 호출이 실패할 수 있습니다.

<a name="entry-api-uo-setstatlockstate-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setstatlockstate-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetStatLockState");
UO.SetStatLockState(0, 2);
```

<a name="entry-api-uo-setstatlockstate-1-읽기-및-출력---직접-스크립트"></a>
#### 1. 읽기 및 출력 - 직접 스크립트

**매개변수와 실행 흐름:**

- 이 예에서는 선택기와 녹음 시 모드가 명시적으로 지정됩니다. 첫 번째 줄에서는 이름으로 스킬을 선택하거나 숫자로 특성을 선택합니다. Print 결과만 표시됩니다.

```csharp
var selector = 0;
var mode = 2;
UO.SetStatLockState(selector, mode);
UO.Print(Convert.ToString(UO.GetStatLockState(selector)));
```

<a name="entry-api-uo-setstatlockstate-2-조건-또는-비교에-적용---스크립트-기능"></a>
#### 2. 조건 또는 비교에 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 임계값 95.1 및 모드 0/1/2가 예로 제공됩니다. −1는 모드 변경 전 확인됩니다. 쓴 후에는 로컬 복사본만 읽혀집니다. 서버가 응답할 때까지 기다리지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var selector = 0;
    var before = UO.GetStatLockState(selector);
    if (Truth(before >= 0) && Truth(before <= 2))
    {
        UO.SetStatLockState(selector, 0);
        UO.Print(Convert.ToString(UO.GetStatLockState(selector)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setstatlockstate-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 모든 도우미 코드는 Main 아래에 제공됩니다. 셀렉터는 스킬/특성을 선택하고, 모드는 녹화 모드를 설정합니다. ReadValue/ReadMode 원래 번호를 반환합니다. ApplyMode는 인수를 확인하고 작업을 수행하며 값을 반환하지 않습니다. 읽기 예시에서 UO.Wait(1000)는 두 장의 그림을 분리합니다.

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
        ApplyMode(0, 2);
        return null;
    }

    void ApplyMode(dynamic selector, dynamic mode)
    {
        if (Truth(mode < 0) || Truth(mode > 2))
        {
            return;
        }

        if (Truth(UO.GetStatLockState(selector) < 0))
        {
            return;
        }

        UO.SetStatLockState(selector, mode);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setstatlockstate-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setstatlockstate-uosetstatlockstatestatnum-statstate--uosetstatlockstateanyany"></a>
#### `UO.SetStatLockState(statNum, statState)` — `UO.SetStatLockState(Any,Any)`

**매개변수:** `statNum` (Any), `statState` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-A#helper-ab5aff54196d1699).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetStatLockState`](KO-Runtime-Helpers-0#helper-0ef80484f0dfc9e0): `bridge.SetStatLockState(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setstatlockstate":

                case "setstatstate": bridge.SetStatLockState(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setstatstate"></a>

[Українська](UO-Commands-28#entry-api-uo-setstatstate) · [Русский](RU-UO-Commands-28#entry-api-uo-setstatstate) · [English](EN-UO-Commands-22#entry-api-uo-setstatstate) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setstatstate) · [Français](FR-UO-Commands-24#entry-api-uo-setstatstate) · [Italiano](IT-UO-Commands-23#entry-api-uo-setstatstate) · [Español](ES-UO-Commands-23#entry-api-uo-setstatstate) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-setstatstate) · [日本語](JA-UO-Commands-25#entry-api-uo-setstatstate) · [한국어](KO-UO-Commands-24#entry-api-uo-setstatstate)

<a name="entry-api-uo-setstatstate-uosetstatstate"></a>
## UO.SetStatState

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-setstatstate-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetStatState(object? statNum, object? statState);
```

특성 모드로의 변경을 요청합니다.

<a name="entry-api-uo-setstatstate-매개변수"></a>
### 매개변수

- `statNum` - 필수 특성번호: 0 - 변환.ToString, 1 - DEX, 2 - INT. 이는 현재 값이 아니며 문자열 이름도 아닙니다.
- `statState` — 필수 모드: 0 — 증가, 1 — 감소, 2 — 차단. 이는 bool이 아닌 세 가지 코드입니다. true/false 모든 모드의 이름을 바꾸지 마세요.

<a name="entry-api-uo-setstatstate-반환값"></a>
### 반환값

void - 반환 값이 없습니다. 결과는 성공/실패로 사용되거나 true와 비교할 수 없습니다. 후속 읽기에서는 서버의 확인이 아닌 로컬 모델을 보여줍니다.

<a name="entry-api-uo-setstatstate-동작"></a>
### 동작

- 유효한 요청은 GameActions를 통해 하나의 패킷을 전송하고 즉시 로컬 모드를 변경합니다. 서버는 자체 제한 사항을 적용할 수 있습니다. 스킬이나 스텟의 증가는 보장되지 않습니다. 알 수 없는 스킬, 잘못된 인덱스/모드 및 누락된 문자는 패키지 없이 무시됩니다.
- 필수 특성 번호: 0 - 변환.ToString, 1 - DEX, 2 - INT. 이는 현재 값이 아니며 문자열 이름도 아닙니다.
- ExecuteClientApiCompatibility는 명령 분기를 선택합니다. Text는 스킬 선택기를 읽고, Arg는 숫자와 모드를 읽습니다. 변환할 수 없는 인수는 변환 오류로 인해 호출이 실패할 수 있습니다.

<a name="entry-api-uo-setstatstate-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setstatstate-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetStatState");
UO.SetStatState(0, 2);
```

<a name="entry-api-uo-setstatstate-1-읽기-및-출력---직접-스크립트"></a>
#### 1. 읽기 및 출력 - 직접 스크립트

**매개변수와 실행 흐름:**

- 이 예에서는 선택기와 녹음 시 모드가 명시적으로 지정됩니다. 첫 번째 줄에서는 이름으로 스킬을 선택하거나 숫자로 특성을 선택합니다. Print 결과만 표시됩니다.

```csharp
var selector = 0;
var mode = 2;
UO.SetStatState(selector, mode);
UO.Print(Convert.ToString(UO.GetStatLockState(selector)));
```

<a name="entry-api-uo-setstatstate-2-조건-또는-비교에-적용---스크립트-기능"></a>
#### 2. 조건 또는 비교에 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 임계값 95.1 및 모드 0/1/2가 예로 제공됩니다. −1는 모드 변경 전 확인됩니다. 쓴 후에는 로컬 복사본만 읽혀집니다. 서버가 응답할 때까지 기다리지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var selector = 0;
    var before = UO.GetStatLockState(selector);
    if (Truth(before >= 0) && Truth(before <= 2))
    {
        UO.SetStatState(selector, 0);
        UO.Print(Convert.ToString(UO.GetStatLockState(selector)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setstatstate-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 모든 도우미 코드는 Main 아래에 제공됩니다. 셀렉터는 스킬/특성을 선택하고, 모드는 녹화 모드를 설정합니다. ReadValue/ReadMode 원래 번호를 반환합니다. ApplyMode는 인수를 확인하고 작업을 수행하며 값을 반환하지 않습니다. 읽기 예시에서 UO.Wait(1000)는 두 장의 그림을 분리합니다.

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
        ApplyMode(0, 2);
        return null;
    }

    void ApplyMode(dynamic selector, dynamic mode)
    {
        if (Truth(mode < 0) || Truth(mode > 2))
        {
            return;
        }

        if (Truth(UO.GetStatLockState(selector) < 0))
        {
            return;
        }

        UO.SetStatState(selector, mode);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setstatstate-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setstatstate-uosetstatstatestatnum-statstate--uosetstatstateanyany"></a>
#### `UO.SetStatState(statNum, statState)` — `UO.SetStatState(Any,Any)`

**매개변수:** `statNum` (Any), `statState` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-D#helper-d00762d3636a1d0e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetStatLockState`](KO-Runtime-Helpers-0#helper-0ef80484f0dfc9e0): `bridge.SetStatLockState(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setstatlockstate":

                case "setstatstate": bridge.SetStatLockState(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setwalkmounttimer"></a>

<a name="entry-api-uo-setwalkmounttimer-uosetwalkmounttimer"></a>
## UO.SetWalkMountTimer

[Українська](UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setwalkmounttimer)

<a name="entry-api-uo-setwalkmounttimer-uo-setwalkmounttimer-c-시그니처"></a>
<a name="entry-api-uo-setwalkmounttimer-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetWalkMountTimer(object? value);
```

말을 타고 걷기 위한 걸음 간격을 설정합니다. 의도적으로 속도를 줄이거나 표준 속도로 돌아갈 때 사용합니다. 이 명령을 사용하면 표준 템포 이상으로 이동 속도를 높일 수 없습니다.

<a name="entry-api-uo-setwalkmounttimer-uo-setwalkmounttimer-매개변수"></a>
<a name="entry-api-uo-setwalkmounttimer-매개변수"></a>
### 매개변수

- `value` — 필수 정수 밀리초입니다. 범위 200..2000; 0 및 음수 값을 포함한 작은 값은 200로 올라가고, 큰 값은 2000로 감소합니다.

<a name="entry-api-uo-setwalkmounttimer-uo-setwalkmounttimer-반환값"></a>
<a name="entry-api-uo-setwalkmounttimer-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 적용된 간격을 읽으려면 UO.GetWalkMountTimer()를 사용하세요. 이는 서버에서 단계를 확인하는 것이 아닙니다.

<a name="entry-api-uo-setwalkmounttimer-uo-setwalkmounttimer-동작"></a>
<a name="entry-api-uo-setwalkmounttimer-동작"></a>
### 동작

- 설정은 라이딩 모드에 적용됩니다. 표준 및 최소 허용 값은 200 ms입니다. 상한은 2000ms입니다. 다른 세 가지 모드에는 별도의 설정이 있습니다.
- 이는 핑, FPS, 경로 찾기 시간 초과 또는 측정된 서버 단계 지속 시간이 아닌 캐릭터의 로컬 이동 간격입니다. 숫자를 늘리면 움직임이 느려집니다. 표준 간격 아래로 줄이면 패킷 전송 속도가 빨라지지 않습니다.
- 팀 자체는 움직이지 않고, 탈것을 장착하지 않으며, 걷기/달리기 모드를 변경하지 않습니다. 운전 중에 모드가 선택됩니다. 서버에서 지정한 속도 모드와 비행도 클라이언트에서 고려됩니다.
- 설정은 이 클라이언트의 이동에 대한 일반적인 것입니다. 수동 제어, 지도 경로 및 기타 스크립트에서 사용할 수 있습니다. 일시적으로 변경하여 이전 값을 유지하고 작업 후 복원합니다. 여러 절차에서 동시에 하나의 모드를 변경하지 마십시오.
- 회전 및 이탈 단계는 일반적인 동작과 다릅니다. 서버 확인, 통신 지연 및 장애로 인해 실제 시간이 늘어날 수 있습니다. 클라이언트는 누락된 프레임을 따라잡기 위해 일련의 가속화된 단계를 보내지 않습니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-setwalkmounttimer-uo-setwalkmounttimer-독립-실행-c-스크립트"></a>
<a name="entry-api-uo-setwalkmounttimer-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setwalkmounttimer-uo-setwalkmounttimer-간단한-예제"></a>
<a name="entry-api-uo-setwalkmounttimer-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetWalkMountTimer");
UO.SetWalkMountTimer(200);
```

<a name="entry-api-uo-setwalkmounttimer-uo-setwalkmounttimer-1-표준-템포-복원---직접-스크립트"></a>
<a name="entry-api-uo-setwalkmounttimer-1-표준-템포-복원---직접-스크립트"></a>
#### 1. 표준 템포 복원 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값=200 — 밀리초. 호출은 후속 이동을 설정하지만 경로를 시작하지는 않습니다.

```csharp
UO.SetWalkMountTimer(200);
```

<a name="entry-api-uo-setwalkmounttimer-uo-setwalkmounttimer-2-하나의-모션-요청을-일시적으로-느리게---스크립트-기능"></a>
<a name="entry-api-uo-setwalkmounttimer-2-하나의-모션-요청을-일시적으로-느리게---스크립트-기능"></a>
#### 2. 하나의 모션 요청을 일시적으로 느리게 - 스크립트 기능

**매개변수와 실행 흐름:**

- 값=300은 표준 간격에 100ms를 추가합니다. 변경 사항은 승마에만 적용됩니다. 예를 들어 자유 방향을 선택합니다.
- UO.Step은 Direction=2 및 Running=false을 얻습니다. 코드 7는 회전만을 의미할 수 있습니다. 다른 코드는 true/false가 아닙니다. `finally` 정상 종료 또는 오류 처리 시 이전 설정을 복원합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetWalkMountTimer();
    try
    {
        UO.SetWalkMountTimer(300);
        var stepResult = UO.Step(2, false);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetWalkMountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setwalkmounttimer-uo-setwalkmounttimer-3-너무-낮은-값에-대한-보호-확인---스크립트-클래스"></a>
<a name="entry-api-uo-setwalkmounttimer-3-너무-낮은-값에-대한-보호-확인---스크립트-클래스"></a>
#### 3. 너무 낮은 값에 대한 보호 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 적용된 값=1 이후는 200과 같습니다. 이 예에서는 문자를 이동하지 않고 원래 간격을 복원합니다.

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
        var previous = UO.GetWalkMountTimer();
        try
        {
            UO.SetWalkMountTimer(1);
            var applied = UO.GetWalkMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetWalkMountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setwalkmounttimer-uo-setwalkmounttimer-명령-구현"></a>
<a name="entry-api-uo-setwalkmounttimer-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setwalkmounttimer-uo-setwalkmounttimer-uosetwalkmounttimervalue--uosetwalkmounttimerany"></a>
<a name="entry-api-uo-setwalkmounttimer-uosetwalkmounttimervalue--uosetwalkmounttimerany"></a>
#### `UO.SetWalkMountTimer(value)` — `UO.SetWalkMountTimer(Any)`

**매개변수:** `value` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-A#helper-a0626f26deffd451).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](KO-Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 200)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](KO-Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setwalkmounttimer":

                    state.WalkMountTimer = ClampMoveTimer(Arg(0), 200);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-setwalkmounttimer-uo-setwalkunmounttimer"></a>


<a name="entry-api-uo-setwalkunmounttimer"></a>

<a name="entry-api-uo-setwalkunmounttimer-uosetwalkunmounttimer"></a>
## UO.SetWalkUnmountTimer

[Українська](UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setwalkunmounttimer)

<a name="entry-api-uo-setwalkunmounttimer-uo-setwalkunmounttimer-c-시그니처"></a>
<a name="entry-api-uo-setwalkunmounttimer-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetWalkUnmountTimer(object? value);
```

걷는 단계 간격을 설정합니다. 의도적으로 속도를 줄이거나 표준 속도로 돌아갈 때 사용합니다. 이 명령을 사용하면 표준 템포 이상으로 이동 속도를 높일 수 없습니다.

<a name="entry-api-uo-setwalkunmounttimer-uo-setwalkunmounttimer-매개변수"></a>
<a name="entry-api-uo-setwalkunmounttimer-매개변수"></a>
### 매개변수

- `value` — 필수 정수 밀리초입니다. 범위 400..2000; 0 및 음수 값을 포함한 작은 값은 400로 올라가고, 큰 값은 2000로 감소합니다.

<a name="entry-api-uo-setwalkunmounttimer-uo-setwalkunmounttimer-반환값"></a>
<a name="entry-api-uo-setwalkunmounttimer-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 적용된 간격을 읽으려면 UO.GetWalkUnmountTimer()를 사용하세요. 이는 서버에서 단계를 확인하는 것이 아닙니다.

<a name="entry-api-uo-setwalkunmounttimer-uo-setwalkunmounttimer-동작"></a>
<a name="entry-api-uo-setwalkunmounttimer-동작"></a>
### 동작

- 설정은 걷기 모드에 적용됩니다. 표준 및 최소 허용 값은 400 ms입니다. 상한은 2000ms입니다. 다른 세 가지 모드에는 별도의 설정이 있습니다.
- 이는 핑, FPS, 경로 찾기 시간 초과 또는 측정된 서버 단계 지속 시간이 아닌 캐릭터의 로컬 이동 간격입니다. 숫자를 늘리면 움직임이 느려집니다. 표준 간격 아래로 줄이면 패킷 전송 속도가 빨라지지 않습니다.
- 팀 자체는 움직이지 않고, 탈것을 장착하지 않으며, 걷기/달리기 모드를 변경하지 않습니다. 운전 중에 모드가 선택됩니다. 서버에서 지정한 속도 모드와 비행도 클라이언트에서 고려됩니다.
- 설정은 이 클라이언트의 이동에 대한 일반적인 것입니다. 수동 제어, 지도 경로 및 기타 스크립트에서 사용할 수 있습니다. 일시적으로 변경하여 이전 값을 유지하고 작업 후 복원합니다. 여러 절차에서 동시에 하나의 모드를 변경하지 마십시오.
- 회전 및 이탈 단계는 일반적인 동작과 다릅니다. 서버 확인, 통신 지연 및 장애로 인해 실제 시간이 늘어날 수 있습니다. 클라이언트는 누락된 프레임을 따라잡기 위해 일련의 가속화된 단계를 보내지 않습니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-setwalkunmounttimer-uo-setwalkunmounttimer-독립-실행-c-스크립트"></a>
<a name="entry-api-uo-setwalkunmounttimer-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setwalkunmounttimer-uo-setwalkunmounttimer-간단한-예제"></a>
<a name="entry-api-uo-setwalkunmounttimer-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetWalkUnmountTimer");
UO.SetWalkUnmountTimer(400);
```

<a name="entry-api-uo-setwalkunmounttimer-uo-setwalkunmounttimer-1-표준-템포-복원---직접-스크립트"></a>
<a name="entry-api-uo-setwalkunmounttimer-1-표준-템포-복원---직접-스크립트"></a>
#### 1. 표준 템포 복원 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값=400 — 밀리초. 호출은 후속 이동을 설정하지만 경로를 시작하지는 않습니다.

```csharp
UO.SetWalkUnmountTimer(400);
```

<a name="entry-api-uo-setwalkunmounttimer-uo-setwalkunmounttimer-2-하나의-모션-요청을-일시적으로-느리게---스크립트-기능"></a>
<a name="entry-api-uo-setwalkunmounttimer-2-하나의-모션-요청을-일시적으로-느리게---스크립트-기능"></a>
#### 2. 하나의 모션 요청을 일시적으로 느리게 - 스크립트 기능

**매개변수와 실행 흐름:**

- 값=500은 표준 간격에 100ms를 추가합니다. 변경 사항은 걷기에만 적용됩니다. 예를 들어 자유 방향을 선택합니다.
- UO.Step은 Direction=2 및 Running=false을 얻습니다. 코드 7는 회전만을 의미할 수 있습니다. 다른 코드는 true/false가 아닙니다. `finally` 정상 종료 또는 오류 처리 시 이전 설정을 복원합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetWalkUnmountTimer();
    try
    {
        UO.SetWalkUnmountTimer(500);
        var stepResult = UO.Step(2, false);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetWalkUnmountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setwalkunmounttimer-uo-setwalkunmounttimer-3-너무-낮은-값에-대한-보호-확인---스크립트-클래스"></a>
<a name="entry-api-uo-setwalkunmounttimer-3-너무-낮은-값에-대한-보호-확인---스크립트-클래스"></a>
#### 3. 너무 낮은 값에 대한 보호 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 적용된 값=1 이후는 400과 같습니다. 이 예에서는 문자를 이동하지 않고 원래 간격을 복원합니다.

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
        var previous = UO.GetWalkUnmountTimer();
        try
        {
            UO.SetWalkUnmountTimer(1);
            var applied = UO.GetWalkUnmountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetWalkUnmountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setwalkunmounttimer-uo-setwalkunmounttimer-명령-구현"></a>
<a name="entry-api-uo-setwalkunmounttimer-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setwalkunmounttimer-uo-setwalkunmounttimer-uosetwalkunmounttimervalue--uosetwalkunmounttimerany"></a>
<a name="entry-api-uo-setwalkunmounttimer-uosetwalkunmounttimervalue--uosetwalkunmounttimerany"></a>
#### `UO.SetWalkUnmountTimer(value)` — `UO.SetWalkUnmountTimer(Any)`

**매개변수:** `value` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-B#helper-b560dc2de798ee58).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](KO-Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 400)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](KO-Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setwalkunmounttimer":

                    state.WalkUnmountTimer = ClampMoveTimer(Arg(0), 400);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-setwalkunmounttimer-uo-step"></a>


<a name="entry-api-uo-setwarmode"></a>

[Українська](UO-Commands-28#entry-api-uo-setwarmode) · [Русский](RU-UO-Commands-28#entry-api-uo-setwarmode) · [English](EN-UO-Commands-22#entry-api-uo-setwarmode) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setwarmode) · [Français](FR-UO-Commands-24#entry-api-uo-setwarmode) · [Italiano](IT-UO-Commands-23#entry-api-uo-setwarmode) · [Español](ES-UO-Commands-23#entry-api-uo-setwarmode) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-setwarmode) · [日本語](JA-UO-Commands-25#entry-api-uo-setwarmode) · [한국어](KO-UO-Commands-24#entry-api-uo-setwarmode)

<a name="entry-api-uo-setwarmode-uosetwarmode"></a>
## UO.SetWarMode

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-setwarmode-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetWarMode(object? value);
```

캐릭터의 전투 모드 또는 평화 모드를 요청합니다.

<a name="entry-api-uo-setwarmode-매개변수"></a>
### 매개변수

- `value` - 0 - 평화 모드; 0이 아닌 정수는 전투 모드입니다.

<a name="entry-api-uo-setwarmode-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-setwarmode-동작"></a>
### 동작

- WarMode는 모드를 GameActions로 전달합니다.ToggleWarMode: 0는 비활성화되고 0이 아닌 값은 활성화됩니다. 플레이어가 없으면 아무 작업도 수행되지 않습니다.
- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

<a name="entry-api-uo-setwarmode-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setwarmode-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetWarMode");
UO.SetWarMode(1);
```

<a name="entry-api-uo-setwarmode-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 캐릭터의 전투 모드 또는 평화 모드를 요청합니다.

```csharp
UO.SetWarMode(1);
```

<a name="entry-api-uo-setwarmode-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- WarMode는 모드를 GameActions로 전달합니다.ToggleWarMode: 0는 비활성화되고 0이 아닌 값은 활성화됩니다. 플레이어가 없으면 아무 작업도 수행되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetWarMode(0);
    return null;
}
```

<a name="entry-api-uo-setwarmode-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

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
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.SetWarMode(mode);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setwarmode-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setwarmode-uosetwarmodevalue--uosetwarmodeany"></a>
#### `UO.SetWarMode(value)` — `UO.SetWarMode(Any)`

**매개변수:** `value` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-6#helper-6ecae46e8bf2dcf7).
- [`InjectionScript.Runtime.InjectionApiUO.WarMode`](KO-Runtime-Helpers-5#helper-5d3d2d95f9f743bd): `WarMode(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setwarmode": WarMode(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-sex"></a>

[Українська](UO-Commands-28#entry-api-uo-sex) · [Русский](RU-UO-Commands-28#entry-api-uo-sex) · [English](EN-UO-Commands-22#entry-api-uo-sex) · [Deutsch](DE-UO-Commands-23#entry-api-uo-sex) · [Français](FR-UO-Commands-24#entry-api-uo-sex) · [Italiano](IT-UO-Commands-23#entry-api-uo-sex) · [Español](ES-UO-Commands-23#entry-api-uo-sex) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-sex) · [日本語](JA-UO-Commands-25#entry-api-uo-sex) · [한국어](KO-UO-Commands-24#entry-api-uo-sex)

<a name="entry-api-uo-sex-uosex"></a>
## UO.Sex

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-sex-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.Sex();
```

클라이언트 모델에서 성별 및 인종 코드를 읽습니다.

<a name="entry-api-uo-sex-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-sex-반환값"></a>
### 반환값

int - 호환 코드: 0=인간 남성, 1=인간 여성, 2=엘프 남성, 3=엘프 여성, 4=가고일 남성, 5=가고일 여성. 문자가 없는 경우에도 0이므로 Exists(self)에서 사용 가능 여부를 확인하세요. 이것은 단순한 bool 암컷이 아닙니다.

<a name="entry-api-uo-sex-동작"></a>
### 동작

- 이미 수신된 로컬 데이터를 읽습니다. 요청은 공개 상태가 아니며 서버가 업데이트를 보내도록 강제하지 않습니다. 사망, 맵 전환 또는 객체 삭제 후 두 호출 사이에 값이 변경될 수 있습니다.
- C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-sex-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-sex-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.Sex();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-sex-1-캐릭터의-현재-값-표시---직접-스크립트"></a>
#### 1. 캐릭터의 현재 값 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self를 참조합니다. 성별과 인종 코드는 값에 저장됩니다.
- Convert.ToString는 출력할 숫자를 변환하며 결과의 의미를 변경하지 않습니다.

```csharp
var value = UO.Sex();
UO.Print("Sex: " + Convert.ToString(value));
```

<a name="entry-api-uo-sex-2-응용-프로그램-유효성-검사에-값-사용---스크립트-기능"></a>
#### 2. 응용 프로그램 유효성 검사에 값 사용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 인수 없이 값을 한 번 읽습니다. 성별 및 인종 코드는 표시된 계산 또는 조건에 사용됩니다.
- 숫자 임계값은 스크립트 조건의 예이며 새로운 클라이언트 제한이 아닙니다. 필드에는 위에 설명된 서버 단위 및 제한 사항이 저장됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Sex();
    if (Truth(value == 4) || Truth(value == 5))
    {
        UO.Print("Gargoyle sex/race code");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-sex-3-1초만에-변화를-지켜보세요---스크립트-클래스"></a>
#### 3. 1초만에 변화를 지켜보세요 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 인수가 없는 두 호출 모두 현재 값을 읽습니다. UO.Wait(1000)는 샷 사이에 밀리초 단위로 일시 중지를 제공합니다.
- 변경 사항이 비교됩니다: 성별 및 인종 코드. 예는 세상의 어떤 것도 바꾸지 않으며 끝없이 기다리지도 않습니다. 이 초 내의 이벤트가 누락될 수 있습니다.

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
        var before = UO.Sex();
        await Delay(1000);
        var after = UO.Sex();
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
<a name="entry-api-uo-sex-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-sex-uosex--uosex"></a>
#### `UO.Sex()` — `UO.Sex()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-A#helper-a943393601a7ed0b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Sex`](KO-Runtime-Helpers-1#helper-1d76d6b205b0b213): `bridge.Sex`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "sex": return new InjectionValue(bridge.Sex);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-shop"></a>

[Українська](UO-Commands-28#entry-api-uo-shop) · [Русский](RU-UO-Commands-28#entry-api-uo-shop) · [English](EN-UO-Commands-22#entry-api-uo-shop) · [Deutsch](DE-UO-Commands-23#entry-api-uo-shop) · [Français](FR-UO-Commands-24#entry-api-uo-shop) · [Italiano](IT-UO-Commands-23#entry-api-uo-shop) · [Español](ES-UO-Commands-23#entry-api-uo-shop) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-shop) · [日本語](JA-UO-Commands-25#entry-api-uo-shop) · [한국어](KO-UO-Commands-24#entry-api-uo-shop)

<a name="entry-api-uo-shop-uoshop"></a>
## UO.Shop

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-shop-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Shop();
```

지역 무역 라인 목록을 인쇄합니다.

<a name="entry-api-uo-shop-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-shop-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-shop-동작"></a>
### 동작

- ExecuteLegacyManualAlias는 브리지를 읽고 GetShopList는 "|"를 통해 행을 연결합니다. SystemMessage용. 판매자 메뉴가 열리지 않으며, 매수/매도가 이루어지지 않습니다.
- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

<a name="entry-api-uo-shop-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-shop-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Shop");
UO.Shop();
```

<a name="entry-api-uo-shop-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 지역 무역 라인 목록을 인쇄합니다.

```csharp
UO.Shop();
```

<a name="entry-api-uo-shop-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias는 브리지를 읽고 GetShopList는 "|"를 통해 행을 연결합니다. SystemMessage용. 판매자 메뉴가 열리지 않으며, 매수/매도가 이루어지지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Shop();
    UO.Print(UO.GetArrayLength(UO.GetShopList()));
    return null;
}
```

<a name="entry-api-uo-shop-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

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
        UO.Shop();
        UO.TextOpen();
        UO.TextPrint("Shop list was printed in the journal");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-shop-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-shop-uoshop--uoshop"></a>
#### `UO.Shop()` — `UO.Shop()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-4#helper-4d33b58c3cd2975f).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(string.Join(" | ", bridge.GetShopList()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](KO-Runtime-Helpers-B#helper-b861abcc841afd40): `bridge.GetShopList()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "shop": SystemMessage(string.Join(" | ", bridge.GetShopList())); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-showjournal"></a>

[Українська](UO-Commands-28#entry-api-uo-showjournal) · [Русский](RU-UO-Commands-28#entry-api-uo-showjournal) · [English](EN-UO-Commands-22#entry-api-uo-showjournal) · [Deutsch](DE-UO-Commands-23#entry-api-uo-showjournal) · [Français](FR-UO-Commands-24#entry-api-uo-showjournal) · [Italiano](IT-UO-Commands-23#entry-api-uo-showjournal) · [Español](ES-UO-Commands-23#entry-api-uo-showjournal) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-showjournal) · [日本語](JA-UO-Commands-25#entry-api-uo-showjournal) · [한국어](KO-UO-Commands-24#entry-api-uo-showjournal)

<a name="entry-api-uo-showjournal-uoshowjournal"></a>
## UO.ShowJournal

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-showjournal-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.ShowJournal();
```

로컬 클라이언트 로그 창을 엽니다.

<a name="entry-api-uo-showjournal-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-showjournal-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-showjournal-동작"></a>
### 동작

- ShowJournal는 GameActions.OpenJournal(_world)를 호출합니다. 기록이 지워지지 않으며 텍스트가 서버로 전송되지 않습니다.
- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

<a name="entry-api-uo-showjournal-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-showjournal-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.ShowJournal");
UO.ShowJournal();
```

<a name="entry-api-uo-showjournal-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 로컬 클라이언트 로그 창을 엽니다.

```csharp
UO.ShowJournal();
```

<a name="entry-api-uo-showjournal-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ShowJournal는 GameActions.OpenJournal(_world)를 호출합니다. 기록이 지워지지 않으며 텍스트가 서버로 전송되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print("Journal example");
    UO.ShowJournal();
    return null;
}
```

<a name="entry-api-uo-showjournal-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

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
        UO.ShowJournal();
        UO.Print(UO.LineCount());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-showjournal-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-showjournal-uoshowjournal--uoshowjournal"></a>
#### `UO.ShowJournal()` — `UO.ShowJournal()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-1#helper-1eba0520ab4ebf71).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowJournal`](KO-Runtime-Helpers-B#helper-b1efd5ddca8003bd): `bridge.ShowJournal()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "showjournal": bridge.ShowJournal(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-shutdownwindows"></a>

[Українська](UO-Commands-28#entry-api-uo-shutdownwindows) · [Русский](RU-UO-Commands-28#entry-api-uo-shutdownwindows) · [English](EN-UO-Commands-22#entry-api-uo-shutdownwindows) · [Deutsch](DE-UO-Commands-23#entry-api-uo-shutdownwindows) · [Français](FR-UO-Commands-24#entry-api-uo-shutdownwindows) · [Italiano](IT-UO-Commands-23#entry-api-uo-shutdownwindows) · [Español](ES-UO-Commands-23#entry-api-uo-shutdownwindows) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-shutdownwindows) · [日本語](JA-UO-Commands-25#entry-api-uo-shutdownwindows) · [한국어](KO-UO-Commands-24#entry-api-uo-shutdownwindows)

<a name="entry-api-uo-shutdownwindows-uoshutdownwindows"></a>
## UO.ShutdownWindows

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-shutdownwindows-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.ShutdownWindows(object? state);
```

스크립트에서 Windows를 종료하려는 시도를 항상 거부합니다.

<a name="entry-api-uo-shutdownwindows-매개변수"></a>
### 매개변수

- `state` - 레거시 인수가 서명에 저장되지만 사용되지 않습니다. 모든 호출이 차단됩니다.

<a name="entry-api-uo-shutdownwindows-반환값"></a>
### 반환값

정상적인 결과는 없습니다. NativeSubrutineException에 "shutdownwindows가 의도적으로 차단되었습니다. 스크립트가 Windows를 종료할 수 없습니다."라는 메시지가 표시됩니다.

<a name="entry-api-uo-shutdownwindows-동작"></a>
### 동작

- ExecuteLegacyManualAlias는 즉시 예외를 발생시킵니다. 종료, 재부팅 또는 외부 프로세스 시작이 수행되지 않습니다.
- 세 가지 예제 모두 의도적으로 금지된 호출을 표시하고 실행 시 실패합니다. 성공적인 종료를 위한 조건으로 사용할 수 없습니다.

<a name="entry-api-uo-shutdownwindows-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-shutdownwindows-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

```csharp
try { UO.ShutdownWindows(0); }
catch (Exception error) { UO.Print(error.Message); }
```

<a name="entry-api-uo-shutdownwindows-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 스크립트에서 Windows를 종료하려는 시도를 항상 거부합니다.

```csharp
UO.ShutdownWindows(0);
```

<a name="entry-api-uo-shutdownwindows-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias는 즉시 예외를 발생시킵니다. 종료, 재부팅 또는 외부 프로세스 시작이 수행되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ShutdownWindows(1);
    return null;
}
```

<a name="entry-api-uo-shutdownwindows-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 세 가지 예제 모두 의도적으로 금지된 호출을 표시하고 실행 시 실패합니다. 성공적인 종료를 위한 조건으로 사용할 수 없습니다.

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
        UO.Print("The next command is expected to fail");
        UO.ShutdownWindows(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-shutdownwindows-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-shutdownwindows-uoshutdownwindowsstate--uoshutdownwindowsany"></a>
#### `UO.ShutdownWindows(state)` — `UO.ShutdownWindows(Any)`

**매개변수:** `state` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-1#helper-1a75130fcbd459ed).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "shutdownwindows":

                    throw new NativeSubrutineException("shutdownwindows is intentionally blocked: scripts may not shut down Windows.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-skilllockstate"></a>

[Українська](UO-Commands-28#entry-api-uo-skilllockstate) · [Русский](RU-UO-Commands-28#entry-api-uo-skilllockstate) · [English](EN-UO-Commands-22#entry-api-uo-skilllockstate) · [Deutsch](DE-UO-Commands-23#entry-api-uo-skilllockstate) · [Français](FR-UO-Commands-24#entry-api-uo-skilllockstate) · [Italiano](IT-UO-Commands-23#entry-api-uo-skilllockstate) · [Español](ES-UO-Commands-23#entry-api-uo-skilllockstate) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-skilllockstate) · [日本語](JA-UO-Commands-26#entry-api-uo-skilllockstate) · [한국어](KO-UO-Commands-24#entry-api-uo-skilllockstate)

<a name="entry-api-uo-skilllockstate-uoskilllockstate"></a>
## UO.SkillLockState

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-skilllockstate-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SkillLockState(object? skillName, object? skillState);
```

스킬 모드로의 변경을 요청합니다.

<a name="entry-api-uo-skilllockstate-매개변수"></a>
### 매개변수

- `skillName` - 필수 기술: "Mining" 또는 "Animal Lore"와 같은 클라이언트 데이터의 이름 또는 0에서 Skills.Length−1까지의 십진수 색인, 숫자 또는 문자열. 이름의 대/소문자는 중요하지 않으며 후행 공백이 제거되고 _가 공백으로 대체됩니다. 색인이 주제의 ID 또는 1의 색인이 아닙니다. 숫자 문자열은 항상 색인을 의미합니다.
- `skillState` — 필수 모드: 0 — 증가, 1 — 감소, 2 — 차단. 이는 bool이 아닌 세 가지 코드입니다. true/false 모든 모드의 이름을 바꾸지 마세요.

<a name="entry-api-uo-skilllockstate-반환값"></a>
### 반환값

void - 반환 값이 없습니다. 결과는 성공/실패로 사용되거나 true와 비교할 수 없습니다. 후속 읽기에서는 서버의 확인이 아닌 로컬 모델을 보여줍니다.

<a name="entry-api-uo-skilllockstate-동작"></a>
### 동작

- 유효한 요청은 GameActions를 통해 하나의 패킷을 전송하고 즉시 로컬 모드를 변경합니다. 서버는 자체 제한 사항을 적용할 수 있습니다. 스킬이나 스텟의 증가는 보장되지 않습니다. 알 수 없는 스킬, 잘못된 인덱스/모드 및 누락된 문자는 패키지 없이 무시됩니다.
- 필수 기술: "Mining" 또는 "Animal Lore"와 같은 클라이언트 데이터의 이름 또는 0에서 Skills.Length−1까지의 십진수 색인, 숫자 또는 문자열. 이름의 대/소문자는 중요하지 않으며 후행 공백이 제거되고 _가 공백으로 대체됩니다. 색인이 주제의 ID 또는 1의 색인이 아닙니다. 숫자 문자열은 항상 색인을 의미합니다.
- ExecuteClientApiCompatibility는 명령 분기를 선택합니다. Text는 스킬 선택기를 읽고, Arg는 숫자와 모드를 읽습니다. 변환할 수 없는 인수는 변환 오류로 인해 호출이 실패할 수 있습니다.

<a name="entry-api-uo-skilllockstate-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-skilllockstate-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SkillLockState");
UO.SkillLockState("Mining", 2);
```

<a name="entry-api-uo-skilllockstate-1-읽기-및-출력---직접-스크립트"></a>
#### 1. 읽기 및 출력 - 직접 스크립트

**매개변수와 실행 흐름:**

- 이 예에서는 선택기와 녹음 시 모드가 명시적으로 지정됩니다. 첫 번째 줄에서는 이름으로 스킬을 선택하거나 숫자로 특성을 선택합니다. Print 결과만 표시됩니다.

```csharp
var selector = "Mining";
var mode = 2;
UO.SkillLockState(selector, mode);
UO.Print(Convert.ToString(UO.GetSkillLockState(selector)));
```

<a name="entry-api-uo-skilllockstate-2-조건-또는-비교에-적용---스크립트-기능"></a>
#### 2. 조건 또는 비교에 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 임계값 95.1 및 모드 0/1/2가 예로 제공됩니다. −1는 모드 변경 전 확인됩니다. 쓴 후에는 로컬 복사본만 읽혀집니다. 서버가 응답할 때까지 기다리지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var selector = "Mining";
    var before = UO.GetSkillLockState(selector);
    if (Truth(before >= 0) && Truth(before <= 2))
    {
        UO.SkillLockState(selector, 0);
        UO.Print(Convert.ToString(UO.GetSkillLockState(selector)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-skilllockstate-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 모든 도우미 코드는 Main 아래에 제공됩니다. 셀렉터는 스킬/특성을 선택하고, 모드는 녹화 모드를 설정합니다. ReadValue/ReadMode 원래 번호를 반환합니다. ApplyMode는 인수를 확인하고 작업을 수행하며 값을 반환하지 않습니다. 읽기 예시에서 UO.Wait(1000)는 두 장의 그림을 분리합니다.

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
        ApplyMode("Mining", 2);
        return null;
    }

    void ApplyMode(dynamic selector, dynamic mode)
    {
        if (Truth(mode < 0) || Truth(mode > 2))
        {
            return;
        }

        if (Truth(UO.GetSkillLockState(selector) < 0))
        {
            return;
        }

        UO.SkillLockState(selector, mode);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-skilllockstate-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-skilllockstate-uoskilllockstateskillname-skillstate--uoskilllockstateanyany"></a>
#### `UO.SkillLockState(skillName, skillState)` — `UO.SkillLockState(Any,Any)`

**매개변수:** `skillName` (Any), `skillState` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-A#helper-a6bbf283af267e7a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSkillLockState`](KO-Runtime-Helpers-E#helper-ed1b5b511a5836cd): `bridge.SetSkillLockState(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setskilllockstate":

                case "skilllockstate": bridge.SetSkillLockState(Text(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-skillval"></a>

[Українська](UO-Commands-28#entry-api-uo-skillval) · [Русский](RU-UO-Commands-28#entry-api-uo-skillval) · [English](EN-UO-Commands-22#entry-api-uo-skillval) · [Deutsch](DE-UO-Commands-23#entry-api-uo-skillval) · [Français](FR-UO-Commands-24#entry-api-uo-skillval) · [Italiano](IT-UO-Commands-23#entry-api-uo-skillval) · [Español](ES-UO-Commands-23#entry-api-uo-skillval) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-skillval) · [日本語](JA-UO-Commands-26#entry-api-uo-skillval) · [한국어](KO-UO-Commands-24#entry-api-uo-skillval)

<a name="entry-api-uo-skillval-uoskillval"></a>
## UO.SkillVal

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-skillval-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.SkillVal(object? skillName);
int UO.SkillVal(object? skill, object? variant);
```

스킬이나 모드/성장의 레거시 가치를 읽습니다.

<a name="entry-api-uo-skillval-매개변수"></a>
### 매개변수

- `variant` - 선택 사항 int: 0 - 유효 값(기본값), 1 - 기본 값, 2 - 런타임에서 이 스킬을 처음 읽을 때 기본 값 증가, 3 - 차단 모드.
- `skillName` — 런타임 사전 skillNameToSkillId의 이름(예: "Mining") 대소문자는 중요하지 않지만 공백은 잘리지 않으며 _는 대체되지 않습니다. 이 레거시 함수의 숫자 텍스트는 색인이 아닙니다. 알 수 없는 이름은 메시지를 표시하고 0를 제공합니다.
- `skill` — 런타임 사전 skillNameToSkillId의 이름(예: "Mining") 대소문자는 중요하지 않지만 공백은 잘리지 않으며 _는 대체되지 않습니다. 이 레거시 함수의 숫자 텍스트는 색인이 아닙니다. 알 수 없는 이름은 메시지를 표시하고 0를 제공합니다.

<a name="entry-api-uo-skillval-반환값"></a>
### 반환값

int: 옵션 0/1/2 - 스킬 포인트의 10분의 1 (951 = 95.1); 옵션 3 - 모드 0/1/2 또는 -1 플레이어/스킬이 없는 경우. 알 수 없는 이름/변종은 0를 제공합니다. Player가 없고 base=0인 경우를 포함하여 base가 저장된 기본 런타임보다 낮을 경우 옵션 2은 음수가 될 수 있습니다. 이것은 bool이 아닙니다.

<a name="entry-api-uo-skillval-동작"></a>
### 동작

- 변형을 선택하기 전에 SkillBaseVal를 취하고, 스킬을 처음 읽는 경우 기준선이 저장됩니다. 따라서 변종=0/1/3을 읽어도 미래 성장 변종=2의 출발점이 설정됩니다.
- 잘못된 변형은 메시지를 표시하고 0을 제공하지만 기준선이 이미 생성되었을 수 있습니다. GetSkillValue/GetSkillCurrentValue 값은 double 안경으로 측정되며 척도가 다릅니다.

<a name="entry-api-uo-skillval-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-skillval-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.SkillVal("Mining");
UO.Print("SkillVal: " + Convert.ToString(result));
```

<a name="entry-api-uo-skillval-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 스킬이나 모드/성장의 레거시 가치를 읽습니다.

```csharp
UO.Print(UO.SkillVal("Mining"));
UO.Print(UO.SkillVal("Mining", 1));
```

<a name="entry-api-uo-skillval-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 변형을 선택하기 전에 SkillBaseVal를 취하고, 스킬을 처음 읽는 경우 기준선이 저장됩니다. 따라서 변종=0/1/3을 읽어도 미래 성장 변종=2의 출발점이 설정됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var baseline = UO.SkillVal("Mining", 2);
    UO.Wait(1000);
    UO.Print(UO.SkillVal("Mining", 2) - baseline);
    return null;
}
```

<a name="entry-api-uo-skillval-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 잘못된 변형은 메시지를 표시하고 0을 제공하지만 기준선이 이미 생성되었을 수 있습니다. GetSkillValue/GetSkillCurrentValue 값은 double 안경으로 측정되며 척도가 다릅니다.

<a name="entry-api-uo-skillval-기술"></a>
### 기술

[스킬](KO-Skill-Catalog)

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
        var lockMode = UO.SkillVal("Mining", 3);
        if (Truth(lockMode == 2))
        {
            UO.Print("Skill locked");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-skillval-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-skillval-uoskillvalskillname--uoskillvalstring"></a>
#### `UO.SkillVal(skillName)` — `UO.SkillVal(String)`

**매개변수:** `skillName` (String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SkillVal`](KO-Runtime-Helpers-C#helper-cd2c5ac597adcd0a).
- [`InjectionScript.Runtime.InjectionApiUO.SkillVal`](KO-Runtime-Helpers-F#helper-ffca0e5f05af8228): `SkillVal(skillName, 0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int SkillVal(string skillName) => SkillVal(skillName, 0);
```

<a name="entry-api-uo-skillval-uoskillvalskill-variant--uoskillvalanyany"></a>
#### `UO.SkillVal(skill, variant)` — `UO.SkillVal(Any,Any)`

**매개변수:** `skill` (Any), `variant` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [SkillVal]`](KO-Runtime-Helpers-6#helper-6aed10a9d1f6aee8).
- [`InjectionScript.Runtime.InjectionApiUO.SkillVal`](KO-Runtime-Helpers-F#helper-ffca0e5f05af8228): `SkillVal(values[0].ToString(), NumberConversions.ToInt(values[1]))`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `values[0].ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(SkillVal(values[0].ToString(), NumberConversions.ToInt(values[1])))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-snap"></a>

[Українська](UO-Commands-28#entry-api-uo-snap) · [Русский](RU-UO-Commands-28#entry-api-uo-snap) · [English](EN-UO-Commands-22#entry-api-uo-snap) · [Deutsch](DE-UO-Commands-23#entry-api-uo-snap) · [Français](FR-UO-Commands-24#entry-api-uo-snap) · [Italiano](IT-UO-Commands-23#entry-api-uo-snap) · [Español](ES-UO-Commands-23#entry-api-uo-snap) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-snap) · [日本語](JA-UO-Commands-26#entry-api-uo-snap) · [한국어](KO-UO-Commands-24#entry-api-uo-snap)

<a name="entry-api-uo-snap-uosnap"></a>
## UO.Snap

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-snap-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Snap();
int UO.Snap(object? name);
int UO.Snap(object? name, object? quality);
int UO.Snap(object? file, object? quality, object? includeUI);
```

클라이언트 그래픽 창의 스냅샷을 저장합니다.

<a name="entry-api-uo-snap-매개변수"></a>
### 매개변수

- `name` — 선택적 파일 이름. .jpg/.jpeg는 JPEG를 선택하고, 기타/없음은 PNG를 선택합니다. 이름의 디렉토리가 제거됩니다. 기본 이름만 사용됩니다.
- `file` — 선택적 파일 이름. .jpg/.jpeg는 JPEG를 선택하고, 기타/없음은 PNG를 선택합니다. 이름의 디렉토리가 제거됩니다. 기본 이름만 사용됩니다.
- `quality` — 선택 사항 int, 기본값은 100, 1..100로 제한됩니다. JPEG에 영향을 미칩니다. PNG는 손실 품질을 사용하지 않습니다.
- `includeUI` - 선택 사항 bool, 기본값 true. false는 UI 없이 세계/조명을 그립니다.

<a name="entry-api-uo-snap-반환값"></a>
### 반환값

숫자 플래그 int: 1 - 이미지 파일이 저장됨, 0 - 캡처/쓰기 오류. 그래픽 창이 없으면 RequireGameView는 TakeScreenshot 이전에 오류를 발생시킵니다.

<a name="entry-api-uo-snap-동작"></a>
### 동작

- TakeScreenshot는 ExecutablePath/Data/Client/Screenshots에 기록하고, 잘못된 이름 문자를 삭제하고, 비어 있는 경우 자동으로 날짜별로 이름을 선택하고, 기존 파일이 있는 경우 _2/_3을 추가합니다. 임의의 절대 경로는 사용되지 않습니다.
- UI를 사용하면 백버퍼를 읽습니다. UI 없이 RenderTarget2D를 만들고 세상을 렌더링합니다. JPEG는 복원을 통해 FNA_GRAPHICS_JPEG_SAVE_QUALITY를 임시로 설정합니다. PNG SaveAsPng. TakeScreenshot 내부의 오류는 기록되어 0로 표시됩니다.

<a name="entry-api-uo-snap-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-snap-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Snap();
UO.Print("Snap: " + Convert.ToString(result));
```

<a name="entry-api-uo-snap-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 클라이언트 그래픽 창의 스냅샷을 저장합니다.

```csharp
UO.Print(UO.Snap());
```

<a name="entry-api-uo-snap-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- TakeScreenshot는 ExecutablePath/Data/Client/Screenshots에 기록하고, 잘못된 이름 문자를 삭제하고, 비어 있는 경우 자동으로 날짜별로 이름을 선택하고, 기존 파일이 있는 경우 _2/_3을 추가합니다. 임의의 절대 경로는 사용되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Snap("manual-example.jpg", 85));
    return null;
}
```

<a name="entry-api-uo-snap-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- UI를 사용하면 백버퍼를 읽습니다. UI 없이 RenderTarget2D를 만들고 세상을 렌더링합니다. JPEG는 복원을 통해 FNA_GRAPHICS_JPEG_SAVE_QUALITY를 임시로 설정합니다. PNG SaveAsPng. TakeScreenshot 내부의 오류는 기록되어 0로 표시됩니다.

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
        UO.Print(UO.Snap("manual-world.png", 100, false));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-snap-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-snap-uosnap--uosnap"></a>
#### `UO.Snap()` — `UO.Snap()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](KO-Runtime-Helpers-D#helper-dc807891033dd955).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](KO-Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(null, 100, true)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Snap() => bridge.Snap(null, 100, true);
```

<a name="entry-api-uo-snap-uosnapname--uosnapstring"></a>
#### `UO.Snap(name)` — `UO.Snap(String)`

**매개변수:** `name` (String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](KO-Runtime-Helpers-D#helper-df92ca5d6a13eed2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](KO-Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(name, 100, true)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name) => bridge.Snap(name, 100, true);
```

<a name="entry-api-uo-snap-uosnapname-quality--uosnapstringinteger"></a>
#### `UO.Snap(name, quality)` — `UO.Snap(String,Integer)`

**매개변수:** `name` (String), `quality` (Integer)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](KO-Runtime-Helpers-7#helper-73e809a5f83cd494).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](KO-Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name, int quality) => bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true);
```

<a name="entry-api-uo-snap-uosnapfile-quality-includeui--uosnapanyanyany"></a>
#### `UO.Snap(file, quality, includeUI)` — `UO.Snap(Any,Any,Any)`

**매개변수:** `file` (Any), `quality` (Any), `includeUI` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Snap]`](KO-Runtime-Helpers-B#helper-bd5c7087ebd39f47).
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](KO-Runtime-Helpers-7#helper-7a14a2c9e3eca7f4): `Snap(values[0].ToString(), NumberConversions.ToInt(values[1]), ToBoolean(values[2]))`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `values[0].ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](KO-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[2])`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(Snap(values[0].ToString(), NumberConversions.ToInt(values[1]), ToBoolean(values[2])))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-snoop"></a>

[Українська](UO-Commands-28#entry-api-uo-snoop) · [Русский](RU-UO-Commands-28#entry-api-uo-snoop) · [English](EN-UO-Commands-22#entry-api-uo-snoop) · [Deutsch](DE-UO-Commands-23#entry-api-uo-snoop) · [Français](FR-UO-Commands-24#entry-api-uo-snoop) · [Italiano](IT-UO-Commands-23#entry-api-uo-snoop) · [Español](ES-UO-Commands-23#entry-api-uo-snoop) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-snoop) · [日本語](JA-UO-Commands-26#entry-api-uo-snoop) · [한국어](KO-UO-Commands-24#entry-api-uo-snoop)

<a name="entry-api-uo-snoop-uosnoop"></a>
## UO.Snoop

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-snoop-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Snoop();
void UO.Snoop(object? container);
```

일반적으로 열도록 요청하는 컨테이너/객체를 사용합니다.

<a name="entry-api-uo-snoop-매개변수"></a>
### 매개변수

- `container` - 선택사항 serial/별칭. 기본값은 브리지입니다.LastTarget. 이 명령은 IsContainer 또는 소속을 확인하지 않습니다.

<a name="entry-api-uo-snoop-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-snoop-동작"></a>
### 동작

- ExecuteLegacyManualAlias는 브리지.UseObject(Arg(0,bridge.LastTarget))을 호출합니다. 이는 스누핑 스킬을 위한 별도의 클라이언트 알고리즘이 아닌 일반적인 double-클릭 요청입니다.
- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

<a name="entry-api-uo-snoop-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-snoop-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Snoop");
UO.Snoop();
```

<a name="entry-api-uo-snoop-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 일반적으로 열도록 요청하는 컨테이너/객체를 사용합니다.

```csharp
UO.Snoop();
```

<a name="entry-api-uo-snoop-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias는 브리지.UseObject(Arg(0,bridge.LastTarget))을 호출합니다. 이는 스누핑 스킬을 위한 별도의 클라이언트 알고리즘이 아닌 일반적인 double-클릭 요청입니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsContainer("lasttarget")))
    {
        UO.Snoop("lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-snoop-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.Snoop(id);
            UO.Wait(500);
            UO.Print(UO.GetContent(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-snoop-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-snoop-uosnoop--uosnoop"></a>
#### `UO.Snoop()` — `UO.Snoop()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-1#helper-1cab56e6adce20d0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](KO-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](KO-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "snoop": bridge.UseObject(Arg(0, bridge.LastTarget)); break;
```

<a name="entry-api-uo-snoop-uosnoopcontainer--uosnoopany"></a>
#### `UO.Snoop(container)` — `UO.Snoop(Any)`

**매개변수:** `container` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-1#helper-1cab56e6adce20d0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](KO-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](KO-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "snoop": bridge.UseObject(Arg(0, bridge.LastTarget)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-sound"></a>

[Українська](UO-Commands-28#entry-api-uo-sound) · [Русский](RU-UO-Commands-28#entry-api-uo-sound) · [English](EN-UO-Commands-22#entry-api-uo-sound) · [Deutsch](DE-UO-Commands-23#entry-api-uo-sound) · [Français](FR-UO-Commands-24#entry-api-uo-sound) · [Italiano](IT-UO-Commands-23#entry-api-uo-sound) · [Español](ES-UO-Commands-23#entry-api-uo-sound) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-sound) · [日本語](JA-UO-Commands-26#entry-api-uo-sound) · [한국어](KO-UO-Commands-24#entry-api-uo-sound)

<a name="entry-api-uo-sound-uosound"></a>
## UO.Sound

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-sound-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Sound(object? soundId);
```

클라이언트 리소스의 ID에서 사운드를 재생합니다.

<a name="entry-api-uo-sound-매개변수"></a>
### 매개변수

- `soundId` - int ID 음원 UO; WAV로의 경로나 기간이 아닙니다.

<a name="entry-api-uo-sound-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-sound-동작"></a>
### 동작

- ExecuteLegacyManualAlias는 bridge.PlaySound를 호출합니다. 여기서 RequireGameView("PlaySound").Audio.PlaySound(sound)는 게임 스레드에서 실행됩니다.
- 오디오가 포함된 열린 그래픽 창이 필요합니다. 누락된 오류 GUI로 인해 통화가 종료될 수 있습니다. 이 void 명령은 재생 결과를 반환하지 않습니다. 로컬 파일의 경우 PlayWav을 사용하세요.

<a name="entry-api-uo-sound-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-sound-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Sound");
UO.Sound(0x0040);
```

<a name="entry-api-uo-sound-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 클라이언트 리소스의 ID에서 사운드를 재생합니다.

```csharp
UO.Sound(0x0040);
```

<a name="entry-api-uo-sound-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias는 bridge.PlaySound를 호출합니다. 여기서 RequireGameView("PlaySound").Audio.PlaySound(sound)는 게임 스레드에서 실행됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var soundId = 0x0040;
    UO.Sound(soundId);
    return null;
}
```

<a name="entry-api-uo-sound-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 오디오가 포함된 열린 그래픽 창이 필요합니다. 누락된 오류 GUI로 인해 통화가 종료될 수 있습니다. 이 단위 명령은 재생 결과를 반환하지 않습니다. 로컬 파일의 경우 PlayWav을 사용하세요.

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
        UO.Sound(0x0040);
        UO.Wait(250);
        UO.Print("Sound request made");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-sound-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-sound-uosoundsoundid--uosoundany"></a>
#### `UO.Sound(soundId)` — `UO.Sound(Any)`

**매개변수:** `soundId` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-3#helper-37309b211b6d5c48).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlaySound`](KO-Runtime-Helpers-A#helper-abbca7b8e344f051): `bridge.PlaySound(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "sound": bridge.PlaySound(Arg(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-specmove"></a>

[Українська](UO-Commands-28#entry-api-uo-specmove) · [Русский](RU-UO-Commands-28#entry-api-uo-specmove) · [English](EN-UO-Commands-22#entry-api-uo-specmove) · [Deutsch](DE-UO-Commands-23#entry-api-uo-specmove) · [Français](FR-UO-Commands-24#entry-api-uo-specmove) · [Italiano](IT-UO-Commands-23#entry-api-uo-specmove) · [Español](ES-UO-Commands-23#entry-api-uo-specmove) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-specmove) · [日本語](JA-UO-Commands-26#entry-api-uo-specmove) · [한국어](KO-UO-Commands-24#entry-api-uo-specmove)

<a name="entry-api-uo-specmove-uospecmove"></a>
## UO.Specmove

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-specmove-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Specmove(object? direction);
void UO.Specmove(object? direction, object? running);
```

한 단계 요청을 브리지에 직접 보냅니다.

<a name="entry-api-uo-specmove-매개변수"></a>
### 매개변수

- `direction` — int; 방향 및 7 daët 0..7 N,NE,E,SE,S,SW,W,NW.
- `running` - 선택적 숫자 플래그 int: 0/none - 걷기, 0이 아닌 - 달리기.

<a name="entry-api-uo-specmove-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-specmove-동작"></a>
### 동작

- ExecuteLegacyManualAlias 브리지를 호출합니다.Step(방향 & 7, 실행 != 0) 모든 결과 코드 0/2/3/4/5/7; void는 밖으로 돌아옵니다. 이것은 경로가 아닌 한 단계/회전입니다. Step~10000 ms 이내의 대기는 유지되지만 스크립트는 승인, 실패 또는 타임아웃 코드를 받지 못합니다.
- 분기가 UO.Step의 런타임 조건 MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor을 충족하지 않습니다. Bridge/Player.Walk 자체와 서버는 여전히 움직임을 확인합니다.
- 게임 스트림의 QueueStep는 플레이어, 연결, 방향, 대기열, 템포 및 로컬 트래픽을 확인합니다. Player.Walk 이전에는 각 호출이 해당 시퀀스와 Walker의 확인/거부 세대를 별도로 기록합니다. 그런 다음 이 스냅샷과 함께 Result를 반환합니다. Step 및 보류 중 StepControlled 다음 요청의 공통 필드가 아닌 이 저장된 쌍만 확인합니다. 교체 플레이어/워커는 일반적인 거부로 대기를 종료합니다. 다른 일반 명령을 확인한다고 해서 이 단계가 확인되는 것은 아닙니다. 움직임이 없는 회전은 별도의 경우로 유지됩니다.

<a name="entry-api-uo-specmove-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-specmove-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Specmove");
UO.Specmove(0);
```

<a name="entry-api-uo-specmove-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 한 단계 요청을 브리지에 직접 보냅니다.

```csharp
UO.Specmove(0);
```

<a name="entry-api-uo-specmove-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias는 bridge.Step(direction&7,running!=0)을 호출한 다음 반환된 1/0를 삭제합니다. 이는 한 단계이지 좌표로 가는 경로가 아닙니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Specmove(2, 1);
    return null;
}
```

<a name="entry-api-uo-specmove-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 분기가 UO.Step의 런타임 조건 MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor을 충족하지 않습니다. Bridge/Player.Walk 자체와 서버는 여전히 움직임을 확인합니다.

<a name="entry-api-uo-specmove-표준-주행-속도"></a>
### 표준 주행 속도

최소 걸음 간격: 걷기 - 걷기 400 ms, 달리기 200 ms; 라이딩 - 걷기 200 ms, 달리기 100 ms.

이는 샤드에 대해 자동으로 정의된 설정이 아닌 표준 클라이언트 제한입니다. 서버 속도와 비행 모드는 별도로 계산됩니다. 스크립트 타이머는 이동 속도를 늦출 수 있지만 이러한 제한을 줄이지는 않습니다.

단계, 경로, Follow, 마우스/키 제어 및 지도는 캐릭터의 공유 대기열을 사용합니다. 서버가 경로를 바꾸거나 방향을 바꾸거나 위치를 조정해도 걸음 요청 후 남은 일시정지는 취소되지 않습니다. 지연 후에는 손실된 프레임을 보상할 빠른 버스트가 없습니다. 확인을 기다리는 동안 장애물, 의사소통 불량으로 인해 움직임이 느려질 수 있습니다.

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
        var before = UO.GetX();
        UO.Specmove(2, 0);
        UO.Wait(500);
        UO.Print(UO.GetX() - before);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-specmove-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-specmove-uospecmovedirection--uospecmoveany"></a>
#### `UO.Specmove(direction)` — `UO.Specmove(Any)`

**매개변수:** `direction` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-B#helper-b8c13070340c2688).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step`](KO-Runtime-Helpers-C#helper-c70034395d6b6275): `bridge.Step(Arg(0) & 7, arguments.Length > 1 && Arg(1) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "specmove": bridge.Step(Arg(0) & 7, arguments.Length > 1 && Arg(1) != 0); break;
```

<a name="entry-api-uo-specmove-uospecmovedirection-running--uospecmoveanyany"></a>
#### `UO.Specmove(direction, running)` — `UO.Specmove(Any,Any)`

**매개변수:** `direction` (Any), `running` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-B#helper-b8c13070340c2688).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step`](KO-Runtime-Helpers-C#helper-c70034395d6b6275): `bridge.Step(Arg(0) & 7, arguments.Length > 1 && Arg(1) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "specmove": bridge.Step(Arg(0) & 7, arguments.Length > 1 && Arg(1) != 0); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-stam"></a>

[Українська](UO-Commands-28#entry-api-uo-stam) · [Русский](RU-UO-Commands-28#entry-api-uo-stam) · [English](EN-UO-Commands-22#entry-api-uo-stam) · [Deutsch](DE-UO-Commands-23#entry-api-uo-stam) · [Français](FR-UO-Commands-24#entry-api-uo-stam) · [Italiano](IT-UO-Commands-23#entry-api-uo-stam) · [Español](ES-UO-Commands-23#entry-api-uo-stam) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-stam) · [日本語](JA-UO-Commands-26#entry-api-uo-stam) · [한국어](KO-UO-Commands-24#entry-api-uo-stam)

<a name="entry-api-uo-stam-uostam"></a>
## UO.Stam

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-stam-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.Stam();
```

로컬 모델에서 현재 체력을 읽습니다.

<a name="entry-api-uo-stam-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-stam-반환값"></a>
### 반환값

int는 백분율이나 bool가 아닌 Stamina 필드의 값입니다. 0는 실제 값이거나 누락된 데이터를 나타낼 수 있습니다. 최대값 0은 제수로 사용할 수 없습니다. 다른 사람의 mobile의 경우 의미가 알려지지 않았을 수 있습니다. HP/HitsMax에는 정확한 포인트 대신 상대적인 서버 규모가 포함될 수 있습니다. HP=0는 사망을 증명하지 않습니다. Dead/IsDead가 있습니다.

<a name="entry-api-uo-stam-동작"></a>
### 동작

- 이 명령은 상태를 열지 않으며 서버 업데이트를 요청하지 않습니다. 클라이언트는 이미 로드된 데이터만 읽습니다. 특성을 변경하지 않으며 패킷을 보내지 않습니다.
- 결과는 별도의 독서입니다. Exists와 다음 도전 사이에 세상이 바뀔 수도 있습니다. 여러 쿼리는 원자성 스냅샷을 형성하지 않습니다.
- 객체를 읽을 때 World.Get은 누락된 또는 IsDestroyed를 거부하고 결과는 0입니다. HP/HitsMax는 이러한 필드가 있는 항목을 포함하여 엔터티에서 읽습니다. Mana/Stamina - 모바일 전용입니다. 논쟁 없이 self을 읽으세요. 매개변수가 없는 동일한 이름의 변형이 반드시 ID를 포함한 변형을 가질 필요는 없습니다. 서명을 참조하세요.
- 인수 없이 읽으면 누락되거나 파괴된 플레이어에 대해 0도 반환됩니다. 이는 World.Get을 통한 형식뿐만 아니라 직접 Mana/Stamina 및 최대값에 적용됩니다. 현재 죽은 캐릭터는 값을 유지할 수 있습니다.

<a name="entry-api-uo-stam-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-stam-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.Stam();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-stam-1-캐릭터의-가치를-인쇄하세요---직접-스크립트"></a>
#### 1. 캐릭터의 가치를 인쇄하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self로 표시됩니다. 값은 하나의 숫자를 저장하고 변환합니다.ToString는 메시지용으로만 변환합니다.

```csharp
var value = UO.Stam();
UO.Print("Stam: " + Convert.ToString(value));
```

<a name="entry-api-uo-stam-2-확인-또는-계산-시-값-적용---스크립트-기능"></a>
#### 2. 확인 또는 계산 시 값 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이 필드에 적용된 임계값 또는 계산이 표시됩니다. 조건의 숫자는 서버 제한이 아닌 예시 설정입니다. 최대값으로 나누기 전에 양성 여부를 확인합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Stam();
    if (Truth(value < 15))
    {
        UO.Print("Known stamina is below the movement threshold of 15");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stam-3-전체-도우미-기능-readvalue---스크립트-클래스"></a>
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
        return UO.Stam();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-stam-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-stam-uostam--uostam"></a>
#### `UO.Stam()` — `UO.Stam()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-C#helper-c9871fdc0f4a45d2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](KO-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "stam": return new InjectionValue(bridge.Stamina);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-stamina"></a>

[Українська](UO-Commands-28#entry-api-uo-stamina) · [Русский](RU-UO-Commands-29#entry-api-uo-stamina) · [English](EN-UO-Commands-22#entry-api-uo-stamina) · [Deutsch](DE-UO-Commands-23#entry-api-uo-stamina) · [Français](FR-UO-Commands-24#entry-api-uo-stamina) · [Italiano](IT-UO-Commands-23#entry-api-uo-stamina) · [Español](ES-UO-Commands-23#entry-api-uo-stamina) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-stamina) · [日本語](JA-UO-Commands-26#entry-api-uo-stamina) · [한국어](KO-UO-Commands-24#entry-api-uo-stamina)

<a name="entry-api-uo-stamina-uostamina"></a>
## UO.Stamina

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-stamina-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Stamina();
```

로컬 모델에서 현재 체력을 읽습니다.

<a name="entry-api-uo-stamina-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-stamina-반환값"></a>
### 반환값

int는 백분율이나 bool가 아닌 Stamina 필드의 값입니다. 0는 실제 값이거나 누락된 데이터를 나타낼 수 있습니다. 최대값 0은 제수로 사용할 수 없습니다. 다른 사람의 mobile의 경우 의미가 알려지지 않았을 수 있습니다. HP/HitsMax에는 정확한 포인트 대신 상대적인 서버 규모가 포함될 수 있습니다. HP=0는 사망을 증명하지 않습니다. Dead/IsDead가 있습니다.

<a name="entry-api-uo-stamina-동작"></a>
### 동작

- 이 명령은 상태를 열지 않으며 서버 업데이트를 요청하지 않습니다. 클라이언트는 이미 로드된 데이터만 읽습니다. 특성을 변경하지 않으며 패킷을 보내지 않습니다.
- 결과는 별도의 독서입니다. Exists와 다음 도전 사이에 세상이 바뀔 수도 있습니다. 여러 쿼리는 원자성 스냅샷을 형성하지 않습니다.
- 객체를 읽을 때 World.Get은 누락된 또는 IsDestroyed를 거부하고 결과는 0입니다. HP/HitsMax는 이러한 필드가 있는 항목을 포함하여 엔터티에서 읽습니다. Mana/Stamina - 모바일 전용입니다. 논쟁 없이 self을 읽으세요. 매개변수가 없는 동일한 이름의 변형이 반드시 ID를 포함한 변형을 가질 필요는 없습니다. 서명을 참조하세요.
- 인수 없이 읽으면 누락되거나 파괴된 플레이어에 대해 0도 반환됩니다. 이는 World.Get을 통한 형식뿐만 아니라 직접 Mana/Stamina 및 최대값에 적용됩니다. 현재 죽은 캐릭터는 값을 유지할 수 있습니다.

<a name="entry-api-uo-stamina-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-stamina-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Stamina();
UO.Print("Stamina: " + Convert.ToString(result));
```

<a name="entry-api-uo-stamina-1-캐릭터의-가치를-인쇄하세요---직접-스크립트"></a>
#### 1. 캐릭터의 가치를 인쇄하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self로 표시됩니다. 값은 하나의 숫자를 저장하고 변환합니다.ToString는 메시지용으로만 변환합니다.

```csharp
var value = UO.Stamina();
UO.Print("Stamina: " + Convert.ToString(value));
```

<a name="entry-api-uo-stamina-2-확인-또는-계산-시-값-적용---스크립트-기능"></a>
#### 2. 확인 또는 계산 시 값 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이 필드에 적용된 임계값 또는 계산이 표시됩니다. 조건의 숫자는 서버 제한이 아닌 예시 설정입니다. 최대값으로 나누기 전에 양성 여부를 확인합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Stamina();
    if (Truth(value < 15))
    {
        UO.Print("Known stamina is below the movement threshold of 15");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stamina-3-전체-도우미-기능-readvalue---스크립트-클래스"></a>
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
        return UO.Stamina();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-stamina-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-stamina-uostamina--uostamina"></a>
#### `UO.Stamina()` — `UO.Stamina()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Stamina]`](KO-Runtime-Helpers-6#helper-6e3f4347ce17cca1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](KO-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.Stamina
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-startscript"></a>

[Українська](UO-Commands-28#entry-api-uo-startscript) · [Русский](RU-UO-Commands-29#entry-api-uo-startscript) · [English](EN-UO-Commands-22#entry-api-uo-startscript) · [Deutsch](DE-UO-Commands-24#entry-api-uo-startscript) · [Français](FR-UO-Commands-24#entry-api-uo-startscript) · [Italiano](IT-UO-Commands-23#entry-api-uo-startscript) · [Español](ES-UO-Commands-23#entry-api-uo-startscript) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-startscript) · [日本語](JA-UO-Commands-26#entry-api-uo-startscript) · [한국어](KO-UO-Commands-24#entry-api-uo-startscript)

<a name="entry-api-uo-startscript-uostartscript"></a>
## UO.StartScript

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-startscript-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.StartScript(object? scriptPath);
```

<a name="entry-api-uo-startscript-매개변수"></a>
### 매개변수

<a name="entry-api-uo-startscript-반환값"></a>
### 반환값

int: 실행이 승인된 후 활성 실행 횟수; 65535 (0xFFFF) = 시작 오류. 이는 새로운 스크립트의 인덱스도 아니고, bool도 아니고, 완성된 결과도 아닙니다.

<a name="entry-api-uo-startscript-동작"></a>
### 동작

- 실행 중 및 일시 중지된 실행이 고려됩니다. 완료 후 취소요청을 받은 경우는 제외됩니다. 실행 중인 스크립트는 일반적으로 자체를 고려합니다. 단순히 IDE 탭을 로드하는 것은 실행으로 간주되지 않습니다.
- 인덱스는 시작 순서의 현재 위치입니다. 시작/중지 스크립트는 위치를 이동할 수 있습니다. 서로 다른 호출은 공통 원자 스냅샷을 형성하지 않습니다. 다음 제어 명령 전에 목록을 다시 읽으십시오.
- GetScriptsList는 지수, GetScriptsCount 수량, GetScriptState 3가지 상태 코드를 제공합니다. 하나를 다른 것으로 대체하거나 0이 아닌 결과를 true 값으로 처리하지 마십시오.

<a name="entry-api-uo-startscript-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-startscript-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.StartScript("Scripts/Worker.csx");
UO.Print("StartScript: " + Convert.ToString(result));
```

<a name="entry-api-uo-startscript-1-첫-번째-호출-및-결과---직접-스크립트"></a>
#### 1. 첫 번째 호출 및 결과 - 직접 스크립트

**매개변수와 실행 흐름:**

- 주어진 C# 스크립트를 실행하세요. 전달된 숫자 0는 인덱스를 나타냅니다. 빈 괄호는 인수가 없음을 의미합니다. Print 텍스트는 예시 메시지일 뿐입니다.
- 예제에 앞서 지정된 Worker.csx 파일을 별도로 생성합니다. 유효하지 않거나 액세스할 수 없는 경로, 부적절한 Main, 비활성화된 C# 또는 비활성화된 병렬 실행은 오류를 초래합니다. 이전 실행이 여전히 중지된 경우 지연된 재시도가 가능합니다. 시작을 받아들인다고 해서 완성이 되는 것은 아닙니다. 반환된 수량을 읽기 전에 짧은 스크립트가 완료될 수 있습니다.
- int: 실행이 승인된 후 활성 실행 횟수; 65535 (0xFFFF) = 시작 오류. 이는 새로운 스크립트의 인덱스도 아니고, bool도 아니고, 완성된 결과도 아닙니다.
- 필수 ScriptPath는 문자열입니다. 상대 경로는 이 클라이언트의 AutoLoad 폴더에서 시작됩니다. 절대 경로가 허용됩니다. 공백이 있는 경로를 따옴표로 묶습니다. 최상위 코드가 있는 .csx 또는 지원되는 진입점 C#가 있는 일반 .cs/.csproj가 필요합니다.

```csharp
var count = UO.StartScript("Scripts/Worker.csx");
if (Truth(count==65535))
{
    UO.Print("launch failed");
}
else
{
    UO.Print("Active executions: " + Convert.ToString(count));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-startscript-2-루프-또는-조건에서-사용---스크립트-기능"></a>
#### 2. 루프 또는 조건에서 사용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이는 명령 공유의 구체적인 예입니다. 배열 인덱싱은 0부터 시작됩니다. 취급하기 전에 길이를 확인하십시오. UO.Wait(250)가 사용되는 경우 250 밀리초를 기다립니다.
- 예제에 앞서 지정된 Worker.csx 파일을 별도로 생성합니다. 유효하지 않거나 액세스할 수 없는 경로, 부적절한 Main, 비활성화된 C# 또는 비활성화된 병렬 실행은 오류를 초래합니다. 이전 실행이 여전히 중지된 경우 지연된 재시도가 가능합니다. 시작을 받아들인다고 해서 완성이 되는 것은 아닙니다. 반환된 수량을 읽기 전에 짧은 스크립트가 완료될 수 있습니다.
- int: 실행이 승인된 후 활성 실행 횟수; 65535 (0xFFFF) = 시작 오류. 이는 새로운 스크립트의 인덱스도 아니고, bool도 아니고, 완성된 결과도 아닙니다.
- 필수 ScriptPath는 문자열입니다. 상대 경로는 이 클라이언트의 AutoLoad 폴더에서 시작됩니다. 절대 경로가 허용됩니다. 공백이 있는 경로를 따옴표로 묶습니다. 최상위 코드가 있는 .csx 또는 지원되는 진입점 C#가 있는 일반 .cs/.csproj가 필요합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var count = UO.StartScript("Scripts/My Worker.csx");
    if (Truth(count != 65535))
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            UO.Print(Convert.ToString(index) + ": " + UO.GetScriptPath(index));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-startscript-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Main 아래에는 전체 기능이 있습니다. 해당 매개변수와 결과는 호출하는 API 명령과 별도로 설명됩니다.
- TryStartCSharp는 결과를 65535와 비교하고 true/false를 반환합니다. 완료를 기다리지 않고 수량을 인덱스로 변환하지 않습니다.
- int: 실행이 승인된 후 활성 실행 횟수; 65535 (0xFFFF) = 시작 오류. 이는 새로운 스크립트의 인덱스도 아니고, bool도 아니고, 완성된 결과도 아닙니다.
- 필수 ScriptPath는 문자열입니다. 상대 경로는 이 클라이언트의 AutoLoad 폴더에서 시작됩니다. 절대 경로가 허용됩니다. 공백이 있는 경로를 따옴표로 묶습니다. 최상위 코드가 있는 .csx 또는 지원되는 진입점 C#가 있는 일반 .cs/.csproj가 필요합니다.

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
        if (Truth(TryStartCSharp("Scripts/Worker.csx")))
        {
            UO.Print("launch accepted");
        }
        else
        {
            UO.Print("check file, Main and execution settings");
        }

        return null;
    }

    dynamic TryStartCSharp(dynamic fileName)
    {
        var count = UO.StartScript(fileName);
        return Truth(count != 65535);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-startscript-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-startscript-uostartscriptscriptpath--uostartscriptany"></a>
#### `UO.StartScript(scriptPath)` — `UO.StartScript(Any)`

**매개변수:** `scriptPath` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-f1b52d1eb691c526).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StartScript`](KO-Runtime-Helpers-6#helper-6daa5764082c0242): `bridge.StartScript(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "startscript": return new InjectionValue(bridge.StartScript(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-stealthcnt"></a>

[Українська](UO-Commands-28#entry-api-uo-stealthcnt) · [Русский](RU-UO-Commands-29#entry-api-uo-stealthcnt) · [English](EN-UO-Commands-22#entry-api-uo-stealthcnt) · [Deutsch](DE-UO-Commands-24#entry-api-uo-stealthcnt) · [Français](FR-UO-Commands-24#entry-api-uo-stealthcnt) · [Italiano](IT-UO-Commands-23#entry-api-uo-stealthcnt) · [Español](ES-UO-Commands-23#entry-api-uo-stealthcnt) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-stealthcnt) · [日本語](JA-UO-Commands-26#entry-api-uo-stealthcnt) · [한국어](KO-UO-Commands-24#entry-api-uo-stealthcnt)

<a name="entry-api-uo-stealthcnt-uostealthcnt"></a>
## UO.StealthCnt

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-stealthcnt-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.StealthCnt();
```

캐릭터의 로컬 스텔스 오프셋 카운터를 읽습니다.

<a name="entry-api-uo-stealthcnt-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-stealthcnt-반환값"></a>
### 반환값

int — IsHidden 호출 간 누적 합계 max(abs(deltaX),abs(deltaY)). 이는 보장된 서버 스텔스 단계 수나 남은 한도가 아닙니다.

<a name="entry-api-uo-stealthcnt-동작"></a>
### 동작

- 플레이어가 없거나 플레이어가 숨겨져 있지 않으면 count=0를 재설정하고 현재 X/Y(또는 -1)을 저장합니다. 스텔스 시 이전에 저장된 X/Y와 비교하여 오프셋을 추가하고 좌표를 업데이트합니다.
- 카운터는 읽혀지면서 변경됩니다. 통화 간 앞뒤 이동을 건너뛸 수 있습니다. X/Y 없이 Z을 변경해도 카운터가 증가하지 않습니다.

<a name="entry-api-uo-stealthcnt-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-stealthcnt-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.StealthCnt();
UO.Print("StealthCnt: " + Convert.ToString(result));
```

<a name="entry-api-uo-stealthcnt-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 캐릭터의 로컬 스텔스 오프셋 카운터를 읽습니다.

```csharp
UO.Print(UO.StealthCnt());
```

<a name="entry-api-uo-stealthcnt-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 플레이어가 없거나 플레이어가 숨겨져 있지 않으면 count=0를 재설정하고 현재 X/Y(또는 -1)을 저장합니다. 스텔스 시 이전에 저장된 X/Y와 비교하여 오프셋을 추가하고 좌표를 업데이트합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var before = UO.StealthCnt();
    UO.Wait(500);
    UO.Print(UO.StealthCnt() - before);
    return null;
}
```

<a name="entry-api-uo-stealthcnt-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 카운터는 읽혀지면서 변경됩니다. 통화 간 앞뒤 이동을 건너뛸 수 있습니다. X/Y 없이 Z을 변경해도 카운터가 증가하지 않습니다.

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
        if (Truth(UO.Hidden()))
        {
            UO.Print(UO.StealthCnt());
        }
        else
        {
            UO.Print(UO.StealthCnt());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-stealthcnt-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-stealthcnt-uostealthcnt--uostealthcnt"></a>
#### `UO.StealthCnt()` — `UO.StealthCnt()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.StealthCnt`](KO-Runtime-Helpers-2#helper-23e4362d84b102fd).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StealthCnt`](KO-Runtime-Helpers-3#helper-3943568c1fcaa32b): `bridge.StealthCnt()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int StealthCnt() => bridge.StealthCnt();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-step"></a>

<a name="entry-api-uo-step-uostep"></a>
## UO.Step

[Українська](UO-Topic-movement-Part-2#uo-step) · [Русский](RU-UO-Topic-movement-Part-2#uo-step) · [English](EN-UO-Topic-movement-Part-2#uo-step) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-step) · [Français](FR-UO-Topic-movement-Part-2#uo-step) · [Italiano](IT-UO-Topic-movement-Part-2#uo-step) · [Español](ES-UO-Topic-movement-Part-2#uo-step) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-step) · [日本語](JA-UO-Topic-movement-Part-2#uo-step) · [한국어](KO-UO-Topic-movement-Part-2#uo-step)

<a name="entry-api-uo-step-uo-step-c-시그니처"></a>
<a name="entry-api-uo-step-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.Step(object? direction, object? running);
```

단일 단계/회전을 요청하고 단계가 전송된 경우 서버 확인을 기다립니다.

<a name="entry-api-uo-step-uo-step-매개변수"></a>
<a name="entry-api-uo-step-매개변수"></a>
### 매개변수

- `direction` — 방향 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. 구현에서는 비트별 &7; 명확성을 위해 0..7를 사용하세요.
- `running` - true/1 - 실행 요청, false/0 - 단계. 서버 동작 지연이 지속됩니다. 속도 승수가 아닙니다.

<a name="entry-api-uo-step-uo-step-반환값"></a>
<a name="entry-api-uo-step-반환값"></a>
### 반환값

int: 7 — 단계가 확인되거나 회전만 수행됩니다. 5 — 서버가 단계를 거부했습니다. 4 — 확인 시간이 초과되었습니다(최대 10000ms). 3 — 클라이언트에 의해 차단된 단계; 2 — 대기열이 꽉 찼습니다. 0 - 일반적인 고장, 종료 또는 불충분한 내구성. true/false가 아닙니다. 예를 들어 0이 아닌 코드 5는 실패를 의미합니다.

<a name="entry-api-uo-step-uo-step-동작"></a>
<a name="entry-api-uo-step-동작"></a>
### 동작

- 한 팀은 먼저 캐릭터를 회전할 수 있습니다. 이것이 반드시 다음 사각형으로 이동한다는 의미는 아닙니다.
- moveCheckStamina, moveExitOnDisconnect 및 moveOpenDoor가 고려됩니다. 서버 금지와 로컬 금지는 다릅니다.
- 결과를 분석하지 않고 루프에서 명령을 반복하지 마십시오. UO.Wait: 모션 큐와 서버 속도가 제한됩니다.
- 게임 스트림의 QueueStep는 플레이어, 연결, 방향, 대기열, 템포 및 로컬 트래픽을 확인합니다. Player.Walk 이전에는 각 호출이 해당 시퀀스와 Walker의 확인/거부 세대를 별도로 기록합니다. 그런 다음 이 스냅샷과 함께 Result를 반환합니다. Step 및 보류 중 StepControlled 다음 요청의 공통 필드가 아닌 이 저장된 쌍만 확인합니다. 교체 플레이어/워커는 일반적인 거부로 대기를 종료합니다. 다른 일반 명령을 확인한다고 해서 이 단계가 확인되는 것은 아닙니다. 움직임이 없는 회전은 별도의 경우로 유지됩니다.

<a name="entry-api-uo-step-uo-step-독립-실행-c-스크립트"></a>
<a name="entry-api-uo-step-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-step-uo-step-간단한-예제"></a>
<a name="entry-api-uo-step-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.Step(2, false);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-step-uo-step-1-step-east---직접-스크립트"></a>
<a name="entry-api-uo-step-1-step-east---직접-스크립트"></a>
#### 1. Step East - 직접 스크립트

**매개변수와 실행 흐름:**

- Direction=2 — E, 달리기=false — 걸음.
- 정확한 코드 7가 확인됩니다. 움직임을 확인하려면 X/Y 전후를 비교해 보세요.

```csharp
var result = UO.Step(2, false);
if (Truth(result == 7))
{
    UO.Print("Step accepted or turn completed");
}
else
{
    UO.Print("Movement status: " + Convert.ToString(result));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-step-uo-step-2-회전과-번역-구별---스크립트-기능"></a>
<a name="entry-api-uo-step-2-회전과-번역-구별---스크립트-기능"></a>
#### 2. 회전과 번역 구별 - 스크립트 기능

**매개변수와 실행 흐름:**

- Direction=0 — N. 호출 전후에 좌표를 읽습니다.
- 회전이나 ​​실패 시 위치가 변경되지 않을 수 있으므로 결과가 별도로 필요합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var result = UO.Step(0, false);
    if (Truth(UO.GetX() == x) && Truth(UO.GetY() == y))
    {
        UO.Print("Position unchanged; status=" + Convert.ToString(result));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-step-uo-step-3-실행-시-서버-오류-처리---스크립트-클래스"></a>
<a name="entry-api-uo-step-3-실행-시-서버-오류-처리---스크립트-클래스"></a>
#### 3. 실행 시 서버 오류 처리 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Direction=4 — S, Running=true.
- 코드 5—서버 오류. UO.Wait=250 ms는 스크립트의 일시 중지를 지정하며 다음 시도의 성공을 보장하지 않습니다.

<a name="entry-api-uo-step-uo-step-표준-주행-속도"></a>
<a name="entry-api-uo-step-표준-주행-속도"></a>
### 표준 주행 속도

최소 걸음 간격: 걷기 - 걷기 400 ms, 달리기 200 ms; 라이딩 - 걷기 200 ms, 달리기 100 ms.

이는 샤드에 대해 자동으로 정의된 설정이 아닌 표준 클라이언트 제한입니다. 서버 속도와 비행 모드는 별도로 계산됩니다. 스크립트 타이머는 이동 속도를 늦출 수 있지만 이러한 제한을 줄이지는 않습니다.

단계, 경로, Follow, 마우스/키 제어 및 지도는 캐릭터의 공유 대기열을 사용합니다. 서버가 경로를 바꾸거나 방향을 바꾸거나 위치를 조정해도 걸음 요청 후 남은 일시정지는 취소되지 않습니다. 지연 후에는 손실된 프레임을 보상할 빠른 버스트가 없습니다. 확인을 기다리는 동안 장애물, 의사소통 불량으로 인해 움직임이 느려질 수 있습니다.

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
        var result = UO.Step(4, true);
        if (Truth(result == 5))
        {
            UO.Print("Server denied the step");
            await Delay(250);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-step-uo-step-명령-구현"></a>
<a name="entry-api-uo-step-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-step-uo-step-uostepdirection-running--uostepanyany"></a>
<a name="entry-api-uo-step-uostepdirection-running--uostepanyany"></a>
#### `UO.Step(direction, running)` — `UO.Step(Any,Any)`

**매개변수:** `direction` (Any), `running` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-8#helper-89f6b9c79991faa6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](KO-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`](KO-Runtime-Helpers-D#helper-ddf8ee58689cc375): `bridge.OpenDoor()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step`](KO-Runtime-Helpers-C#helper-c70034395d6b6275): `bridge.Step(Arg(0) & 7, Arg(1) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](KO-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "step":

                    if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)

                        return new InjectionValue(0);

                    if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)

                        return new InjectionValue(0);

                    if (state.MoveOpenDoor != 0)

                        bridge.OpenDoor();

                    return new InjectionValue(bridge.Step(Arg(0) & 7, Arg(1) != 0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-step-uo-stepq"></a>


<a name="entry-api-uo-stepq"></a>

<a name="entry-api-uo-stepq-uostepq"></a>
## UO.StepQ

[Українська](UO-Topic-movement-Part-2#uo-stepq) · [Русский](RU-UO-Topic-movement-Part-2#uo-stepq) · [English](EN-UO-Topic-movement-Part-2#uo-stepq) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-stepq) · [Français](FR-UO-Topic-movement-Part-2#uo-stepq) · [Italiano](IT-UO-Topic-movement-Part-2#uo-stepq) · [Español](ES-UO-Topic-movement-Part-2#uo-stepq) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-stepq) · [日本語](JA-UO-Topic-movement-Part-2#uo-stepq) · [한국어](KO-UO-Topic-movement-Part-2#uo-stepq)

<a name="entry-api-uo-stepq-uo-stepq-c-시그니처"></a>
<a name="entry-api-uo-stepq-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.StepQ(object? direction, object? run);
int UO.StepQ(object? direction, object? run, object? timeout);
int UO.StepQ(object? direction, object? run, object? timeout, object? queue);
int UO.StepQ(object? direction, object? run, object? timeout, object? queue, object? waitForAck);
```

대기열의 한 단계를 요청합니다. 추가 양식은 대기열이 비어 있고 확인될 때까지 기다릴 수 있습니다.

<a name="entry-api-uo-stepq-uo-stepq-매개변수"></a>
<a name="entry-api-uo-stepq-매개변수"></a>
### 매개변수

- `direction` — 방향 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. 구현에서는 비트별 &7; 명확성을 위해 0..7를 사용하세요.
- `run` - true/1 - 실행 요청, false/0 - 단계. 서버 동작 지연이 지속됩니다. 속도 승수가 아닙니다.
- `timeout` — 선택적 대기열 대기 시간(밀리초)입니다. 0/negative는 출시를 기다리지 않습니다. waitForAck=true 및 timeout=0인 경우 10000ms 전에 확인이 예상됩니다. 값이 양수인 경우 확인 대기는 동일한 기간의 별도 기간을 받습니다.
- `queue` — 선택적 플래그, 기본값은 true입니다. false는 단계를 요청할 때 forcePacket를 전송합니다. 서버 제한을 ​​무시하거나 누적된 대기열을 지우지 않습니다.
- `waitForAck` - false/absent - 문의 결과를 즉시 반환합니다. true — 전송된 단계에 대해 확인/거절을 기다립니다.

<a name="entry-api-uo-stepq-uo-stepq-반환값"></a>
<a name="entry-api-uo-stepq-반환값"></a>
### 반환값

int waitForAck 없음: 0..255 — 유효한 0를 포함하여 전송된 요청의 순서; 256 - 회전만 가능; -2 — 클라이언트의 장애물; -1 - 일반 오류/전체 대기열/종료/지속성. waitForAck=true 사용: 7 - 확인, 5 - 서버 오류, 4 - 시간 초과; -1/-2/256는 이전 의미를 유지합니다. 기다리지 않고 양식에 나오는 숫자 7는 확인이 아닌 순서입니다. 특정 숫자 코드를 확인하세요. C#의 int에 대한 if(결과)가 유효하지 않습니다.

<a name="entry-api-uo-stepq-uo-stepq-동작"></a>
<a name="entry-api-uo-stepq-동작"></a>
### 동작

- 한 팀은 먼저 캐릭터를 회전할 수 있습니다. 이것이 반드시 다음 사각형으로 이동한다는 의미는 아닙니다.
- moveCheckStamina, moveExitOnDisconnect 및 moveOpenDoor가 고려됩니다. 서버 금지와 로컬 금지는 다릅니다.
- 결과를 분석하지 않고 루프에서 명령을 반복하지 마십시오. UO.Wait: 모션 큐와 서버 속도가 제한됩니다.
- 기다리지 않고 명령은 위치 변경을 확인하지 않습니다. LastStepQUsedDoor는 단계의 결과가 아니라 문을 열려고 시도했음을 나타냅니다.
- 게임 스트림의 QueueStep는 플레이어, 연결, 방향, 대기열, 템포 및 로컬 트래픽을 확인합니다. Player.Walk 이전에는 각 호출이 해당 시퀀스와 Walker의 확인/거부 세대를 별도로 기록합니다. 그런 다음 이 스냅샷과 함께 Result를 반환합니다. Step 및 보류 중 StepControlled 다음 요청의 공통 필드가 아닌 이 저장된 쌍만 확인합니다. 교체 플레이어/워커는 일반적인 거부로 대기를 종료합니다. 다른 일반 명령을 확인한다고 해서 이 단계가 확인되는 것은 아닙니다. 움직임이 없는 회전은 별도의 경우로 유지됩니다.

<a name="entry-api-uo-stepq-uo-stepq-독립-실행-c-스크립트"></a>
<a name="entry-api-uo-stepq-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-stepq-uo-stepq-간단한-예제"></a>
<a name="entry-api-uo-stepq-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.StepQ(2, false);
UO.Print("StepQ: " + Convert.ToString(result));
```

<a name="entry-api-uo-stepq-uo-stepq-1-기다리지-않고-시퀀스-가져오기---직접-스크립트"></a>
<a name="entry-api-uo-stepq-1-기다리지-않고-시퀀스-가져오기---직접-스크립트"></a>
#### 1. 기다리지 않고 시퀀스 가져오기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 방향=2 — E, 실행=false. 두 개의 인수는 확인을 기다리지 않고 정상적인 설정을 의미합니다.
- 시퀀스=0는 유효한 스테이징 성공입니다. 시퀀스=256는 회전을 의미합니다.

```csharp
var sequence = UO.StepQ(2, false);
if (Truth(sequence >= 0) && Truth(sequence <= 255))
{
    UO.Print("Queued sequence: " + Convert.ToString(sequence));
}
else
{
    UO.Print("Queue status: " + Convert.ToString(sequence));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stepq-uo-stepq-2-확인-대기---스크립트-기능"></a>
<a name="entry-api-uo-stepq-2-확인-대기---스크립트-기능"></a>
#### 2. 확인 대기 - 스크립트 기능

**매개변수와 실행 흐름:**

- direction=4 — S, run=true, timeout=1500 ms. 대기열=true, waitForAck=true.
- 좌석을 기다린 후 확인하는 데 최대 2개의 1500ms 간격이 걸릴 수 있습니다. 256 회전에 대한 별도의 고려가 필요합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = UO.StepQ(4, true, 1500, true, true);
    if (Truth(status == 7))
    {
        UO.Print("Server confirmed");
    }
    else
    {
        UO.Print("Step status: " + Convert.ToString(status));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stepq-uo-stepq-3-로컬-월-별도-처리---스크립트-클래스"></a>
<a name="entry-api-uo-stepq-3-로컬-월-별도-처리---스크립트-클래스"></a>
#### 3. 로컬 월 별도 처리 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 방향=6 — W, 실행=false; timeout=0는 줄을 서서 기다리지 않습니다. queue=false 요청 forcePacket, waitForAck=false.
- ForcePacket는 벽을 통과할 수 있는 권한을 부여하지 않습니다. -2의 경우 동일한 셀로 다시 보내는 대신 다른 경로를 계산합니다.

<a name="entry-api-uo-stepq-uo-stepq-표준-주행-속도"></a>
<a name="entry-api-uo-stepq-표준-주행-속도"></a>
### 표준 주행 속도

최소 걸음 간격: 걷기 - 걷기 400 ms, 달리기 200 ms; 라이딩 - 걷기 200 ms, 달리기 100 ms.

이는 샤드에 대해 자동으로 정의된 설정이 아닌 표준 클라이언트 제한입니다. 서버 속도와 비행 모드는 별도로 계산됩니다. 스크립트 타이머는 이동 속도를 늦출 수 있지만 이러한 제한을 줄이지는 않습니다.

단계, 경로, Follow, 마우스/키 제어 및 지도는 캐릭터의 공유 대기열을 사용합니다. 서버가 경로를 바꾸거나 방향을 바꾸거나 위치를 조정해도 걸음 요청 후 남은 일시정지는 취소되지 않습니다. 지연 후에는 손실된 프레임을 보상할 빠른 버스트가 없습니다. 확인을 기다리는 동안 장애물, 의사소통 불량으로 인해 움직임이 느려질 수 있습니다.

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
        var status = UO.StepQ(6, false, 0, false, false);
        if (Truth(status == -2))
        {
            UO.Print("Local obstacle; calculate another route");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-stepq-uo-stepq-명령-구현"></a>
<a name="entry-api-uo-stepq-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-stepq-uo-stepq-uostepqdirection-run--uostepqanyany"></a>
<a name="entry-api-uo-stepq-uostepqdirection-run--uostepqanyany"></a>
#### `UO.StepQ(direction, run)` — `UO.StepQ(Any,Any)`

**매개변수:** `direction` (Any), `run` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](KO-Runtime-Helpers-5#helper-549cdc104f16c78d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](KO-Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a name="entry-api-uo-stepq-uo-stepq-uostepqdirection-run-timeout--uostepqanyanyany"></a>
<a name="entry-api-uo-stepq-uostepqdirection-run-timeout--uostepqanyanyany"></a>
#### `UO.StepQ(direction, run, timeout)` — `UO.StepQ(Any,Any,Any)`

**매개변수:** `direction` (Any), `run` (Any), `timeout` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](KO-Runtime-Helpers-5#helper-549cdc104f16c78d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](KO-Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a name="entry-api-uo-stepq-uo-stepq-uostepqdirection-run-timeout-queue--uostepqanyanyanyany"></a>
<a name="entry-api-uo-stepq-uostepqdirection-run-timeout-queue--uostepqanyanyanyany"></a>
#### `UO.StepQ(direction, run, timeout, queue)` — `UO.StepQ(Any,Any,Any,Any)`

**매개변수:** `direction` (Any), `run` (Any), `timeout` (Any), `queue` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](KO-Runtime-Helpers-5#helper-549cdc104f16c78d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](KO-Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a name="entry-api-uo-stepq-uo-stepq-uostepqdirection-run-timeout-queue-waitforack--uostepqanyanyanyanyany"></a>
<a name="entry-api-uo-stepq-uostepqdirection-run-timeout-queue-waitforack--uostepqanyanyanyanyany"></a>
#### `UO.StepQ(direction, run, timeout, queue, waitForAck)` — `UO.StepQ(Any,Any,Any,Any,Any)`

**매개변수:** `direction` (Any), `run` (Any), `timeout` (Any), `queue` (Any), `waitForAck` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](KO-Runtime-Helpers-5#helper-549cdc104f16c78d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](KO-Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-stepq-uo-movebetweentwocorners"></a>


<a name="entry-api-uo-stopallscripts"></a>

[Українська](UO-Commands-29#entry-api-uo-stopallscripts) · [Русский](RU-UO-Commands-29#entry-api-uo-stopallscripts) · [English](EN-UO-Commands-22#entry-api-uo-stopallscripts) · [Deutsch](DE-UO-Commands-24#entry-api-uo-stopallscripts) · [Français](FR-UO-Commands-24#entry-api-uo-stopallscripts) · [Italiano](IT-UO-Commands-23#entry-api-uo-stopallscripts) · [Español](ES-UO-Commands-24#entry-api-uo-stopallscripts) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-stopallscripts) · [日本語](JA-UO-Commands-26#entry-api-uo-stopallscripts) · [한국어](KO-UO-Commands-24#entry-api-uo-stopallscripts)

<a name="entry-api-uo-stopallscripts-uostopallscripts"></a>
## UO.StopAllScripts

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-stopallscripts-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.StopAllScripts();
```

<a name="entry-api-uo-stopallscripts-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-stopallscripts-반환값"></a>
### 반환값

void - 반환 값이 없습니다. 호출을 true/1와 비교하지 마세요. GetScriptState를 별도로 읽어서 상태를 확인하세요. 이러한 판독 결과는 0(시작 없음), 1(실행 중), 2(일시 중지)입니다.

<a name="entry-api-uo-stopallscripts-동작"></a>
### 동작

- 현재 세션 실행에서만 작동합니다. 실행되지 않은 열린 탭은 활성 실행이 아닙니다. 중지해도 원본 파일이 삭제되거나 서버 연결이 끊어지지는 않습니다.
- 인덱스는 동적입니다. 다른 실행이 완료된 후 위치가 이동할 수 있습니다. 다중 API 호출은 원자적 작업이 아닙니다. 예제는 목록에 대한 병렬 변경이 없도록 설계되었습니다. 작업 전에 원하는 실행을 다시 찾고 UO.Wait를 통해 인덱스를 저장하지 마십시오.
- 논쟁이 없습니다. 실행 중이거나 일시 중단된 프로시저, 보류 중인 쿼리 및 재실행 대기열이 취소됩니다. 호출 스크립트도 취소됩니다. 이 명령 뒤에 필요한 저장/보고를 넣지 마십시오. 다른 프로필과 프로세스는 영향을 받지 않습니다.

<a name="entry-api-uo-stopallscripts-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-stopallscripts-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.StopAllScripts");
UO.StopAllScripts();
```

<a name="entry-api-uo-stopallscripts-1-무조건-일반-중지---직접-스크립트"></a>
#### 1. 무조건 일반 중지 - 직접 스크립트

**매개변수와 실행 흐름:**

- 명령에 빈 괄호가 있습니다. 호출하기 전에 원하는 저장을 수행하십시오. 컨트롤러 자체도 중지됩니다.
- 인덱스는 동적입니다. 다른 실행이 완료된 후 위치가 이동할 수 있습니다. 다중 API 호출은 원자적 작업이 아닙니다. 예제는 목록에 대한 병렬 변경이 없도록 설계되었습니다. 작업 전에 원하는 실행을 다시 찾고 UO.Wait를 통해 인덱스를 저장하지 마십시오.

```csharp
UO.StopAllScripts();
```

<a name="entry-api-uo-stopallscripts-2-캐릭터-사망-시-중지---스크립트-기능"></a>
#### 2. 캐릭터 사망 시 중지 - 스크립트 기능

**매개변수와 실행 흐름:**

- Connected는 세계의 입구를 확인하고, Dead는 죽음을 확인합니다. StopAllScripts는 두 조건이 모두 충족되는 경우에만 호출됩니다. 예제에서는 이를 한 번 확인합니다.
- 인덱스는 동적입니다. 다른 실행이 완료된 후 위치가 이동할 수 있습니다. 다중 API 호출은 원자적 작업이 아닙니다. 예제는 목록에 대한 병렬 변경이 없도록 설계되었습니다. 작업 전에 원하는 실행을 다시 찾고 UO.Wait를 통해 인덱스를 저장하지 마십시오.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        if (Truth(UO.Dead()))
        {
            UO.StopAllScripts();
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stopallscripts-3-5초-후-일반-중지---스크립트-클래스"></a>
#### 3. 5초 후 일반 중지 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 5000는 StopAllScripts 매개변수가 아니라 UO.Wait의 밀리초입니다. 수동 또는 자동 컨트롤러 일시 중지로 인해 실행이 지연될 수 있습니다. 이것은 독립된 타이머가 아닙니다.
- 인덱스는 동적입니다. 다른 실행이 완료된 후 위치가 이동할 수 있습니다. 다중 API 호출은 원자적 작업이 아닙니다. 예제는 목록에 대한 병렬 변경이 없도록 설계되었습니다. 작업 전에 원하는 실행을 다시 찾고 UO.Wait를 통해 인덱스를 저장하지 마십시오.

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
        var delayMs = 5000;
        UO.Wait(delayMs);
        UO.StopAllScripts();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-stopallscripts-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-stopallscripts-uostopallscripts--uostopallscripts"></a>
#### `UO.StopAllScripts()` — `UO.StopAllScripts()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-8#helper-80a311c6a670e078).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopAllScripts`](KO-Runtime-Helpers-2#helper-26c16927859ea765): `bridge.StopAllScripts()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "stopallscripts": bridge.StopAllScripts(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-stopboat"></a>

[Українська](UO-Commands-29#entry-api-uo-stopboat) · [Русский](RU-UO-Commands-29#entry-api-uo-stopboat) · [English](EN-UO-Commands-22#entry-api-uo-stopboat) · [Deutsch](DE-UO-Commands-24#entry-api-uo-stopboat) · [Français](FR-UO-Commands-24#entry-api-uo-stopboat) · [Italiano](IT-UO-Commands-23#entry-api-uo-stopboat) · [Español](ES-UO-Commands-24#entry-api-uo-stopboat) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-stopboat) · [日本語](JA-UO-Commands-26#entry-api-uo-stopboat) · [한국어](KO-UO-Commands-24#entry-api-uo-stopboat)

<a name="entry-api-uo-stopboat-uostopboat"></a>
## UO.StopBoat

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-stopboat-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.StopBoat();
```

보트의 이동을 중지하도록 요청합니다.

<a name="entry-api-uo-stopboat-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-stopboat-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-stopboat-동작"></a>
### 동작

- StopBoat는 Player.Direction(또는 플레이어가 없는 북쪽) 및 속도=0를 사용하여 BoatMovingManager.MoveRequest를 호출합니다. 요청은 보트의 서버 위치를 반환하지 않습니다.
- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

<a name="entry-api-uo-stopboat-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-stopboat-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.StopBoat");
UO.StopBoat();
```

<a name="entry-api-uo-stopboat-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 보트의 이동을 중지하도록 요청합니다.

```csharp
UO.StopBoat();
```

<a name="entry-api-uo-stopboat-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- StopBoat는 Player.Direction(또는 플레이어가 없는 북쪽) 및 속도=0를 사용하여 BoatMovingManager.MoveRequest를 호출합니다. 요청은 보트의 서버 위치를 반환하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.StopBoat();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stopboat-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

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
        UO.StopBoat();
        UO.Wait(250);
        UO.Print(UO.GetX());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-stopboat-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-stopboat-uostopboat--uostopboat"></a>
#### `UO.StopBoat()` — `UO.StopBoat()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-E#helper-e460f47bf939d01c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopBoat`](KO-Runtime-Helpers-3#helper-37051420ade6521c): `bridge.StopBoat()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "stopboat": bridge.StopBoat(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-stopscript"></a>

[Українська](UO-Commands-29#entry-api-uo-stopscript) · [Русский](RU-UO-Commands-29#entry-api-uo-stopscript) · [English](EN-UO-Commands-22#entry-api-uo-stopscript) · [Deutsch](DE-UO-Commands-24#entry-api-uo-stopscript) · [Français](FR-UO-Commands-24#entry-api-uo-stopscript) · [Italiano](IT-UO-Commands-24#entry-api-uo-stopscript) · [Español](ES-UO-Commands-24#entry-api-uo-stopscript) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-stopscript) · [日本語](JA-UO-Commands-26#entry-api-uo-stopscript) · [한국어](KO-UO-Commands-24#entry-api-uo-stopscript)

<a name="entry-api-uo-stopscript-uostopscript"></a>
## UO.StopScript

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-stopscript-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.StopScript(object? scriptIndex);
```

일시 중지된 실행을 포함하여 하나의 활성 실행 취소를 요청합니다. 나중에 계속하기보다는 이 실행을 완료해야 할 때 사용합니다.

<a name="entry-api-uo-stopscript-매개변수"></a>
### 매개변수

- `scriptIndex` - 필수 ScriptIndex - 현재 실행 인덱스: 0는 첫 번째를 의미하고 그 다음은 1, 2... GetScriptsList를 통해 가져옵니다. 파일 이름인 serial도 아니고 StartScript의 결과도 아닙니다. 음수/누락 색인은 아무 것도 변경하지 않습니다.

<a name="entry-api-uo-stopscript-반환값"></a>
### 반환값

void - 반환 값이 없습니다. 호출을 true/1와 비교하지 마세요. GetScriptState를 별도로 읽어서 상태를 확인하세요. 이러한 판독 결과는 0(시작 없음), 1(실행 중), 2(일시 중지)입니다.

<a name="entry-api-uo-stopscript-동작"></a>
### 동작

- 현재 세션 실행에서만 작동합니다. 실행되지 않은 열린 탭은 활성 실행이 아닙니다. 중지해도 원본 파일이 삭제되거나 서버 연결이 끊어지지는 않습니다.
- 인덱스는 동적입니다. 다른 실행이 완료된 후 위치가 이동할 수 있습니다. 다중 API 호출은 원자적 작업이 아닙니다. 예제는 목록에 대한 병렬 변경이 없도록 설계되었습니다. 작업 전에 원하는 실행을 다시 찾고 UO.Wait를 통해 인덱스를 저장하지 마십시오.
- 취소는 협력적입니다. 일시 중지를 기다렸다가 엔진에서 확인합니다. 이미 서버로 전송된 작업은 취소되지 않습니다. 취소된 실행은 활성 목록에서 즉시 제거되지만 리소스 릴리스는 계속될 수 있습니다. 이전 인덱스에 대해 완료를 확인하지 마십시오. 이미 그 아래에 다른 실행이 있을 수 있습니다.

<a name="entry-api-uo-stopscript-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-stopscript-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

```csharp
for (int index = 0; index < UO.GetScriptsCount(); index++)
    if (UO.GetScriptName(index) == "Worker")
    { UO.StopScript(index); break; }
```

<a name="entry-api-uo-stopscript-1-하나의-프로시저-중지---직접-스크립트"></a>
#### 1. 하나의 프로시저 중지 - 직접 스크립트

**매개변수와 실행 흐름:**

- MineOre — 실행 이름. -1는 StopScript로 이전되지 않습니다. 중지 후에는 저장된 인덱스가 더 이상 사용되지 않습니다.
- 인덱스는 동적입니다. 다른 실행이 완료된 후 위치가 이동할 수 있습니다. 다중 API 호출은 원자적 작업이 아닙니다. 예제는 목록에 대한 병렬 변경이 없도록 설계되었습니다. 작업 전에 원하는 실행을 다시 찾고 UO.Wait를 통해 인덱스를 저장하지 마십시오.

```csharp
var index = FindNamedRun("MineOre");
if (Truth(index >= 0))
{
    UO.StopScript(index);
}

dynamic FindNamedRun(dynamic wanted)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptName(index) == wanted))
        {
            return index;
        }
    }
    return -1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stopscript-2-일시-중지된-시작-중지---스크립트-기능"></a>
#### 2. 일시 중지된 시작 중지 - 스크립트 기능

**매개변수와 실행 흐름:**

- 코드 2는 일시 중지된 실행을 선택합니다. StopScript 일시중지를 해제하지 않고 종료합니다. 다른 작업은 계속됩니다.
- 인덱스는 동적입니다. 다른 실행이 완료된 후 위치가 이동할 수 있습니다. 다중 API 호출은 원자적 작업이 아닙니다. 예제는 목록에 대한 병렬 변경이 없도록 설계되었습니다. 작업 전에 원하는 실행을 다시 찾고 UO.Wait를 통해 인덱스를 저장하지 마십시오.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var index = FindNamedRun("MineOre");
    if (Truth(index >= 0))
    {
        if (Truth(UO.GetScriptState(index) == 2))
        {
            UO.StopScript(index);
        }
    }

    return null;
}

dynamic FindNamedRun(dynamic wanted)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptName(index) == wanted))
        {
            return index;
        }
    }

    return -1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stopscript-3-특정-파일에서-실행-중지---스크립트-클래스"></a>
#### 3. 특정 파일에서 실행 중지 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 절대 경로는 파일의 첫 번째 활성 실행을 선택합니다. 이는 파일을 삭제하거나 해당 파일에서 모든 절차를 중지하는 것이 아닙니다.
- 인덱스는 동적입니다. 다른 실행이 완료된 후 위치가 이동할 수 있습니다. 다중 API 호출은 원자적 작업이 아닙니다. 예제는 목록에 대한 병렬 변경이 없도록 설계되었습니다. 작업 전에 원하는 실행을 다시 찾고 UO.Wait를 통해 인덱스를 저장하지 마십시오.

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
        var wantedPath = "D:/Game/AutoLoad/Scripts/Worker.csx";
        var index = FindFileRun(wantedPath);
        if (Truth(index >= 0))
        {
            UO.StopScript(index);
        }

        return null;
    }

    dynamic FindFileRun(dynamic wantedPath)
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            if (Truth(Convert.ToString(ReplaceText(UO.GetScriptPath(index), Chr(92), "/")) == Convert.ToString(ReplaceText(wantedPath, Chr(92), "/"))))
            {
                return index;
            }
        }

        return -1;
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReplaceText(object? value, object? oldValue, object? newValue) => (Convert.ToString(value) ?? "").Replace(Convert.ToString(oldValue) ?? "", Convert.ToString(newValue) ?? "");
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-stopscript-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-stopscript-uostopscriptscriptindex--uostopscriptany"></a>
#### `UO.StopScript(scriptIndex)` — `UO.StopScript(Any)`

**매개변수:** `scriptIndex` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-D#helper-dda0275558da7740).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopScript`](KO-Runtime-Helpers-0#helper-0f2495420db3eec3): `bridge.StopScript(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "stopscript": bridge.StopScript(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-strength"></a>

[Українська](UO-Commands-29#entry-api-uo-strength) · [Русский](RU-UO-Commands-29#entry-api-uo-strength) · [English](EN-UO-Commands-22#entry-api-uo-strength) · [Deutsch](DE-UO-Commands-24#entry-api-uo-strength) · [Français](FR-UO-Commands-24#entry-api-uo-strength) · [Italiano](IT-UO-Commands-24#entry-api-uo-strength) · [Español](ES-UO-Commands-24#entry-api-uo-strength) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-strength) · [日本語](JA-UO-Commands-26#entry-api-uo-strength) · [한국어](KO-UO-Commands-24#entry-api-uo-strength)

<a name="entry-api-uo-strength-uostrength"></a>
## UO.Strength

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-strength-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Strength();
```

캐릭터의 현재 파워(Strength, Str)를 읽어옵니다.

<a name="entry-api-uo-strength-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-strength-반환값"></a>
### 반환값

int — 클라이언트 모델의 현재 통계 포인트, 0..65535; 백분율, ID, 스킬, 잠금 모드 또는 bool가 아닙니다. 0는 누락/삭제된 문자 또는 접근할 수 없는 객체를 의미하기도 합니다. == true가 아닌 수치 요구 사항과 비교하십시오. 이는 스텟 한도나 수정 없이 보장된 기본 값이 아닙니다.

<a name="entry-api-uo-strength-동작"></a>
### 동작

- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- Player를 읽습니다.Strength Player가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 존재하는 죽은 캐릭터는 제거된 개체가 아닙니다. 스텟은 HP, 마나, 체력으로 계산되지 않습니다.
- GetStr/GetInt/GetDex ObjID를 수락합니다. PlayerMobile 데이터는 self에서만 사용할 수 있습니다. 다른 serial - 0의 경우, 로드된 mobile의 경우에도 마찬가지입니다. 다른 사람의 특성은 대체되거나 추측되지 않습니다.
- Invoke는 스크립트로 대기를 취소하는 기능을 통해 게임 스트림에서 읽기를 수행합니다. 상태를 쿼리하지 않으며, 대상을 열지 않으며, 패킷을 보내지 않으며, 특성을 변경하지 않으며 지연을 추가하지 않습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.
- C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요. `UO.Str()`, `UO.Strength()`, `UO.GetStr()`, `UO.GetStrength()`.

<a name="entry-api-uo-strength-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-strength-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Strength();
UO.Print("Strength: " + Convert.ToString(result));
```

<a name="entry-api-uo-strength-1-포인트-읽기-및-표시---직접-스크립트"></a>
#### 1. 포인트 읽기 및 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- value는 숫자 결과를 저장합니다. 변환합니다.ToString 잡지용으로 포맷합니다. 논쟁이나 캐릭터 행동이 없습니다.

```csharp
var value = UO.Strength();
UO.Print("Strength: " + Convert.ToString(value));
```

<a name="entry-api-uo-strength-2-두-이미지-비교---스크립트-기능"></a>
#### 2. 두 이미지 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 별도의 1000 ms 전후; UO.Wait 예시에 추가되었습니다. Change=after-before는 양수, 0 또는 음수일 수 있습니다. 그 자체로는 모든 중간 업데이트와 월드 종료를 구분하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Strength();
    await Delay(1000);
    var after = UO.Strength();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-strength-3-완전한-요구사항-검증-기능---스크립트-클래스"></a>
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

        var value = UO.Strength();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-strength-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-strength-uostrength--uostrength"></a>
#### `UO.Strength()` — `UO.Strength()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Strength]`](KO-Runtime-Helpers-6#helper-6d2d251fa027ae36).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](KO-Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.Strength
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


