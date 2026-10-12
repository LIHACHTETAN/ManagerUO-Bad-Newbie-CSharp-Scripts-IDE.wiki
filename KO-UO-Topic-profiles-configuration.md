[Українська](UO-Topic-profiles-configuration) · [Русский](RU-UO-Topic-profiles-configuration) · [English](EN-UO-Topic-profiles-configuration) · [Deutsch](DE-UO-Topic-profiles-configuration) · [Français](FR-UO-Topic-profiles-configuration) · [Italiano](IT-UO-Topic-profiles-configuration) · [Español](ES-UO-Topic-profiles-configuration) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration) · [日本語](JA-UO-Topic-profiles-configuration) · [한국어](KO-UO-Topic-profiles-configuration)

# 프로필 및 구성

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

프로필, 설정 저장, 전역 값 및 단축키. 전역 런타임 값과 로컬 프로시저 변수의 수명은 다릅니다.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| GetProfile | [UO.GetProfile](KO-UO-Topic-profiles-configuration#uo-getprofile) |
| ProfileName | [UO.ProfileName](KO-UO-Topic-profiles-configuration#uo-profilename) |
| ProfileShardName | [UO.ProfileShardName](KO-UO-Topic-profiles-configuration#uo-profileshardname) |
| ChangeProfile | [UO.ChangeProfile](KO-UO-Topic-profiles-configuration#uo-changeprofile) |
| ExtChangeProfile | [UO.ExtChangeProfile](KO-UO-Topic-profiles-configuration#uo-extchangeprofile) |
| ResetProfile | [UO.ResetProfile](KO-UO-Topic-profiles-configuration#uo-resetprofile) |
| SaveConfig | [UO.SaveConfig](KO-UO-Topic-profiles-configuration#uo-saveconfig) |
| Global Variables | [UO.GetGlobal](KO-UO-Topic-profiles-configuration#uo-getglobal) · [UO.SetGlobal](KO-UO-Topic-profiles-configuration#uo-setglobal) · [UO.GListGet](KO-UO-Topic-profiles-configuration#uo-glistget) · [UO.GListSet](KO-UO-Topic-profiles-configuration#uo-glistset) · [UO.GListSize](KO-UO-Topic-profiles-configuration#uo-glistsize) |
| EasyUO Variables | [UO.GetEasyUO](KO-UO-Topic-profiles-configuration#uo-geteasyuo) · [UO.SetEasyUO](KO-UO-Topic-profiles-configuration#uo-seteasyuo) |
| MUL Path | [UO.SetMulPath](KO-UO-Topic-profiles-configuration#uo-setmulpath) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 프로필

[UO.GetProfile](KO-UO-Topic-profiles-configuration#uo-getprofile) · [UO.ProfileName](KO-UO-Topic-profiles-configuration#uo-profilename) · [UO.ProfileShardName](KO-UO-Topic-profiles-configuration#uo-profileshardname) · [UO.ChangeProfile](KO-UO-Topic-profiles-configuration#uo-changeprofile) · [UO.ExtChangeProfile](KO-UO-Topic-profiles-configuration#uo-extchangeprofile) · [UO.ResetProfile](KO-UO-Topic-profiles-configuration#uo-resetprofile) · [UO.SaveConfig](KO-UO-Topic-profiles-configuration#uo-saveconfig) · [UO.ReqProfile](KO-UO-Topic-profiles-configuration#uo-reqprofile) · [UO.ClientProfilePath](KO-UO-Topic-profiles-configuration#uo-clientprofilepath) · [UO.ClientPath](KO-UO-Topic-profiles-configuration#uo-clientpath) · [UO.SetMulPath](KO-UO-Topic-profiles-configuration#uo-setmulpath)

### 전역 변수

[UO.GetGlobal](KO-UO-Topic-profiles-configuration#uo-getglobal) · [UO.SetGlobal](KO-UO-Topic-profiles-configuration#uo-setglobal) · [UO.GetEasyUO](KO-UO-Topic-profiles-configuration#uo-geteasyuo) · [UO.SetEasyUO](KO-UO-Topic-profiles-configuration#uo-seteasyuo) · [UO.GListClear](KO-UO-Topic-profiles-configuration#uo-glistclear) · [UO.GListGet](KO-UO-Topic-profiles-configuration#uo-glistget) · [UO.GListPosName](KO-UO-Topic-profiles-configuration#uo-glistposname) · [UO.GListPosValue](KO-UO-Topic-profiles-configuration#uo-glistposvalue) · [UO.GListSet](KO-UO-Topic-profiles-configuration#uo-glistset) · [UO.GListSize](KO-UO-Topic-profiles-configuration#uo-glistsize)

### 단축키/설정

[UO.LoadHotkeys](KO-UO-Topic-profiles-configuration#uo-loadhotkeys) · [UO.SaveHotkeys](KO-UO-Topic-profiles-configuration#uo-savehotkeys) · [UO.Set](KO-UO-Topic-profiles-configuration#uo-set) · [UO.SetDefault](KO-UO-Topic-profiles-configuration#uo-setdefault)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.GetGlobal

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-profiles-configuration#uo-getglobal)

```csharp
var text = UO.GetGlobal("manual.delay");
var delayMs = 350;
if (Truth(text != "N/A") && Truth(IsNumeric(text)))
{
    var parsed = Val(text);
    if (Truth(parsed >= 50) && Truth(parsed <= 5000))
    {
        delayMs = checked((int)parsed);
    }
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

### UO.SetGlobal

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-profiles-configuration#uo-setglobal)

```csharp
UO.SetGlobal("manual.delay", 350);
UO.SetGlobal("manual.delay", 600);
var text = UO.GetGlobal("manual.delay");
if (Truth(IsNumeric(text)))
{
    await Delay(Val(text));
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

## 전체 명령 참조

---

<a name="uo-changeprofile"></a>
## UO.ChangeProfile

[Українська](UO-Topic-profiles-configuration#uo-changeprofile) · [Русский](RU-UO-Topic-profiles-configuration#uo-changeprofile) · [English](EN-UO-Topic-profiles-configuration#uo-changeprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-changeprofile) · [Français](FR-UO-Topic-profiles-configuration#uo-changeprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uo-changeprofile) · [Español](ES-UO-Topic-profiles-configuration#uo-changeprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-changeprofile) · [日本語](JA-UO-Topic-profiles-configuration#uo-changeprofile) · [한국어](KO-UO-Topic-profiles-configuration#uo-changeprofile)

<a name="uo-changeprofile-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.ChangeProfile(object? name);
```

세션 연결이 끊어지면 다음 셀프 클라이언트 연결을 위해 선택한 프로필을 변경합니다.

<a name="uo-changeprofile-매개변수"></a>
### 매개변수

- `name` — 선택된 샤드에 대해 TryResolveProfileCharacter로 확인된 저장된 프로필/캐릭터 이름입니다. 비어 있거나 알 수 없는 이름은 -4를 제공합니다.

<a name="uo-changeprofile-반환값"></a>
### 반환값

int: 0 — 선택 항목이 준비되었습니다. -2 — 관리자 세션 또는 연결/게임 세계가 활성화되어 있습니다. -3 — 둘 이상의 스크립트가 실행됩니다. -4 - 프로필 이름/샤드가 허용되지 않습니다.

<a name="uo-changeprofile-동작"></a>
### 동작

- ChangeProfile는 빈 샤드/문자를 전달합니다. ExtChangeProfile는 명시적인 샤드와 문자를 허용합니다. 관리자 세션에서는 ClassicUO Manager에서 다른 세션을 선택해야 합니다. 실행 중인 세션은 해당 프로필을 저장합니다.
- 성공하면 현재 프로필을 저장 및 언로드하고 LastServerName를 변경하고 설정을 저장하고 다음 문자를 할당합니다. 연결 자체가 시작되지 않습니다. Connect는 별도로 호출됩니다.

<a name="uo-changeprofile-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-changeprofile-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.ChangeProfile("ExampleProfile");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-changeprofile-1-실패-코드-확인---직접-스크립트"></a>
#### 1. 실패 코드 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 실제 저장된 프로필 이름을 사용하세요. 음수 코드는 실패를 나타냅니다.

```csharp
var status = UO.ChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

<a name="uo-changeprofile-2-빈-이름---스크립트-기능"></a>
#### 2. 빈 이름 - 스크립트 기능

**매개변수와 실행 흐름:**

- 다른 위반 사항이 없는 비활성화된 독립 실행형 클라이언트는 빈 이름에 대해 -4를 반환합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = UO.ChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

<a name="uo-changeprofile-3-성공적인-선택-후-연결---스크립트-클래스"></a>
#### 3. 성공적인 선택 후 연결 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Connect는 코드 0 다음에만 호출됩니다. 아직 서버 응답이 확인되지 않았습니다.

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
        var status = UO.ChangeProfile("ExampleProfile");
        if (Truth(status == 0))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-changeprofile-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-changeprofile-uochangeprofilename--uochangeprofileany"></a>
#### `UO.ChangeProfile(name)` — `UO.ChangeProfile(Any)`

**매개변수:** `name` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-4#helper-48e2e9ffdaced83c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](KO-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "changeprofile":

                    return new InjectionValue(bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientpath"></a>
## UO.ClientPath

[Українська](UO-Topic-profiles-configuration#uo-clientpath) · [Русский](RU-UO-Topic-profiles-configuration#uo-clientpath) · [English](EN-UO-Topic-profiles-configuration#uo-clientpath) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-clientpath) · [Français](FR-UO-Topic-profiles-configuration#uo-clientpath) · [Italiano](IT-UO-Topic-profiles-configuration#uo-clientpath) · [Español](ES-UO-Topic-profiles-configuration#uo-clientpath) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-clientpath) · [日本語](JA-UO-Topic-profiles-configuration#uo-clientpath) · [한국어](KO-UO-Topic-profiles-configuration#uo-clientpath)

<a name="uo-clientpath-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.ClientPath();
```

클라이언트 설치/실행 가능 디렉터리를 반환합니다.

<a name="uo-clientpath-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-clientpath-반환값"></a>
### 반환값

string — 디렉터리 경로. bool도 아니고, 배열도 아니고, ID도 아닙니다. 빈 경로는 값을 사용할 수 없음을 의미합니다. 기본 현재 작업 폴더로 사용하지 마십시오.

<a name="uo-clientpath-동작"></a>
### 동작

- CUOEnviroment.ExecutablePath를 읽어보세요. 이는 운전 경로, 경유지 목록, 스크립트 폴더 또는 게임 데이터 경로가 아닙니다.
- 이 명령은 경로를 읽기만 하고 아무것도 열거나 생성하거나 저장하지 않습니다. 후행 구분 기호를 가정하면 안 됩니다. 도우미 예제에서는 필요한 경우 이를 추가합니다.
- 이름은 게임/클라이언트 이름 API이고 철자는 UO입니다. ClientPath는 클라이언트 디렉터리를 반환하고, ClientProfilePath는 활성 프로필 디렉터리를 반환합니다.

<a name="uo-clientpath-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-clientpath-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.ClientPath();
UO.Print("ClientPath: " + Convert.ToString(result));
```

<a name="uo-clientpath-1-읽기-경로---직접-스크립트"></a>
#### 1. 읽기 경로 - 직접 스크립트

**매개변수와 실행 흐름:**

- 논쟁이 없습니다. 폴더 - 문자열; 빈 값은 별도로 처리됩니다.

```csharp
var folder = UO.ClientPath();
if (Truth(folder == ""))
{
    UO.Print("Folder is not available");
    return null;
}
UO.Print(folder);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientpath-2-클라이언트-폴더를-프로필-폴더와-비교---스크립트-기능"></a>
#### 2. 클라이언트 폴더를 프로필 폴더와 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이러한 폴더는 다른 목적을 가지고 있습니다. 스크립트는 구성이나 프로필을 변경하지 않고 두 줄을 모두 출력합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var client = UO.ClientPath();
    var profile = UO.ClientProfilePath();
    UO.Print("Client: " + client);
    if (Truth(profile == ""))
    {
        UO.Print("No current profile");
    }
    else
    {
        UO.Print("Profile: " + profile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientpath-3-파일-경로를-구축하기-위한-완전한-기능---스크립트-클래스"></a>
#### 3. 파일 경로를 구축하기 위한 완전한 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- ChildPath 전체가 표시됩니다. 폴더는 결과 디렉터리이고 리프는 파일 이름입니다. 이는 범용 경로 정규화가 아닌 특정 이름에 대한 문자열 연결입니다.
- 파일이 생성되거나 읽혀지지 않습니다. 먼저 결과 문자열을 확인할 수 있습니다.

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
        var folder = UO.ClientPath();
        var filePath = ChildPath(folder, "sample.json");
        if (Truth(filePath != ""))
        {
            UO.Print("Example path: " + filePath);
        }

        return null;
    }

    dynamic ChildPath(dynamic folder, dynamic leaf)
    {
        if (Truth(folder == ""))
        {
            return "";
        }

        var last = Right(folder, 1);
        if (Truth(last == "/") || Truth(last == "\\"))
        {
            return folder + leaf;
        }

        return folder + "/" + leaf;
    }

    string Right(object? value, int count)
    {
        string text = Convert.ToString(value) ?? "";
        return text[Math.Max(0, text.Length - count)..];
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientpath-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-clientpath-uoclientpath--uoclientpath"></a>
#### `UO.ClientPath()` — `UO.ClientPath()`

**매개변수:** 매개변수가 없습니다.

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-C#helper-cd6115196f08b7e0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](KO-Runtime-Helpers-3#helper-3422af6b90270cdd): `bridge.ClientPath`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "clientpath": return new InjectionValue(bridge.ClientPath);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientprofilepath"></a>
## UO.ClientProfilePath

[Українська](UO-Topic-profiles-configuration#uo-clientprofilepath) · [Русский](RU-UO-Topic-profiles-configuration#uo-clientprofilepath) · [English](EN-UO-Topic-profiles-configuration#uo-clientprofilepath) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-clientprofilepath) · [Français](FR-UO-Topic-profiles-configuration#uo-clientprofilepath) · [Italiano](IT-UO-Topic-profiles-configuration#uo-clientprofilepath) · [Español](ES-UO-Topic-profiles-configuration#uo-clientprofilepath) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-clientprofilepath) · [日本語](JA-UO-Topic-profiles-configuration#uo-clientprofilepath) · [한국어](KO-UO-Topic-profiles-configuration#uo-clientprofilepath)

<a name="uo-clientprofilepath-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.ClientProfilePath();
```

현재 클라이언트 프로필 디렉터리를 반환합니다.

<a name="uo-clientprofilepath-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-clientprofilepath-반환값"></a>
### 반환값

string — 디렉터리 경로. bool도 아니고, 배열도 아니고, ID도 아닙니다. 빈 경로는 값을 사용할 수 없음을 의미합니다. 기본 현재 작업 폴더로 사용하지 마십시오.

<a name="uo-clientprofilepath-동작"></a>
### 동작

- ProfileManager.ProfilePath 읽기; 프로필이 아직 선택되지 않은 경우 빈 문자열이 반환됩니다. 통화 자체는 프로필을 생성하지 않으며 설정을 전송하지 않습니다.
- 이 명령은 경로를 읽기만 하고 아무것도 열거나 생성하거나 저장하지 않습니다. 후행 구분 기호를 가정하면 안 됩니다. 도우미 예제에서는 필요한 경우 이를 추가합니다.
- 이름은 게임/클라이언트 이름 API이고 철자는 UO입니다. ClientPath는 클라이언트 디렉터리를 반환하고, ClientProfilePath는 활성 프로필 디렉터리를 반환합니다.

<a name="uo-clientprofilepath-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-clientprofilepath-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.ClientProfilePath();
UO.Print("ClientProfilePath: " + Convert.ToString(result));
```

<a name="uo-clientprofilepath-1-읽기-경로---직접-스크립트"></a>
#### 1. 읽기 경로 - 직접 스크립트

**매개변수와 실행 흐름:**

- 논쟁이 없습니다. 폴더 - 문자열; 빈 값은 별도로 처리됩니다.

```csharp
var folder = UO.ClientProfilePath();
if (Truth(folder == ""))
{
    UO.Print("Folder is not available");
    return null;
}
UO.Print(folder);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientprofilepath-2-클라이언트-폴더를-프로필-폴더와-비교---스크립트-기능"></a>
#### 2. 클라이언트 폴더를 프로필 폴더와 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이러한 폴더는 다른 목적을 가지고 있습니다. 스크립트는 구성이나 프로필을 변경하지 않고 두 줄을 모두 출력합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var client = UO.ClientPath();
    var profile = UO.ClientProfilePath();
    UO.Print("Client: " + client);
    if (Truth(profile == ""))
    {
        UO.Print("No current profile");
    }
    else
    {
        UO.Print("Profile: " + profile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientprofilepath-3-파일-경로를-구축하기-위한-완전한-기능---스크립트-클래스"></a>
#### 3. 파일 경로를 구축하기 위한 완전한 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- ChildPath 전체가 표시됩니다. 폴더는 결과 디렉터리이고 리프는 파일 이름입니다. 이는 범용 경로 정규화가 아닌 특정 이름에 대한 문자열 연결입니다.
- 파일이 생성되거나 읽혀지지 않습니다. 먼저 결과 문자열을 확인할 수 있습니다.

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
        var folder = UO.ClientProfilePath();
        var filePath = ChildPath(folder, "sample.json");
        if (Truth(filePath != ""))
        {
            UO.Print("Example path: " + filePath);
        }

        return null;
    }

    dynamic ChildPath(dynamic folder, dynamic leaf)
    {
        if (Truth(folder == ""))
        {
            return "";
        }

        var last = Right(folder, 1);
        if (Truth(last == "/") || Truth(last == "\\"))
        {
            return folder + leaf;
        }

        return folder + "/" + leaf;
    }

    string Right(object? value, int count)
    {
        string text = Convert.ToString(value) ?? "";
        return text[Math.Max(0, text.Length - count)..];
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientprofilepath-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-clientprofilepath-uoclientprofilepath--uoclientprofilepath"></a>
#### `UO.ClientProfilePath()` — `UO.ClientProfilePath()`

**매개변수:** 매개변수가 없습니다.

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-A#helper-a7ddadfc918f28b2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](KO-Runtime-Helpers-0#helper-03791d9cd245078e): `bridge.CurrentProfilePath`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "shardpath":

                case "clientprofilepath": return new InjectionValue(bridge.CurrentProfilePath);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-extchangeprofile"></a>
## UO.ExtChangeProfile

[Українська](UO-Topic-profiles-configuration#uo-extchangeprofile) · [Русский](RU-UO-Topic-profiles-configuration#uo-extchangeprofile) · [English](EN-UO-Topic-profiles-configuration#uo-extchangeprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-extchangeprofile) · [Français](FR-UO-Topic-profiles-configuration#uo-extchangeprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uo-extchangeprofile) · [Español](ES-UO-Topic-profiles-configuration#uo-extchangeprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-extchangeprofile) · [日本語](JA-UO-Topic-profiles-configuration#uo-extchangeprofile) · [한국어](KO-UO-Topic-profiles-configuration#uo-extchangeprofile)

<a name="uo-extchangeprofile-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.ExtChangeProfile(object? profileName);
dynamic UO.ExtChangeProfile(object? profileName, object? shardName);
dynamic UO.ExtChangeProfile(object? profileName, object? shardName, object? charName);
```

세션 연결이 끊어지면 다음 셀프 클라이언트 연결을 위해 선택한 프로필을 변경합니다.

<a name="uo-extchangeprofile-매개변수"></a>
### 매개변수

- `profileName` — 선택된 샤드에 대해 TryResolveProfileCharacter로 확인된 저장된 프로필/캐릭터 이름입니다. 비어 있거나 알 수 없는 이름은 -4를 제공합니다.
- `shardName` — 선택적 샤드 이름. 빈 값은 CurrentProfile.ServerName, World.ServerName 또는 LastServerName를 사용합니다.
- `charName` - 선택적인 캐릭터 이름입니다. 빈 값은 저장된 프로필 이름을 사용합니다.

<a name="uo-extchangeprofile-반환값"></a>
### 반환값

int: 0 — 선택 항목이 준비되었습니다. -2 — 관리자 세션 또는 연결/게임 세계가 활성화되어 있습니다. -3 — 둘 이상의 스크립트가 실행됩니다. -4 - 프로필 이름/샤드가 허용되지 않습니다.

<a name="uo-extchangeprofile-동작"></a>
### 동작

- ChangeProfile는 빈 샤드/문자를 전달합니다. ExtChangeProfile는 명시적인 샤드와 문자를 허용합니다. 관리자 세션에서는 ClassicUO Manager에서 다른 세션을 선택해야 합니다. 실행 중인 세션은 해당 프로필을 저장합니다.
- 성공하면 현재 프로필을 저장 및 언로드하고 LastServerName를 변경하고 설정을 저장하고 다음 문자를 할당합니다. 연결 자체가 시작되지 않습니다. Connect는 별도로 호출됩니다.

<a name="uo-extchangeprofile-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-extchangeprofile-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.ExtChangeProfile("ExampleProfile");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-extchangeprofile-1-실패-코드-확인---직접-스크립트"></a>
#### 1. 실패 코드 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 실제 저장된 프로필 이름을 사용하세요. 음수 코드는 실패를 나타냅니다.

```csharp
var status = UO.ExtChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

<a name="uo-extchangeprofile-2-빈-이름---스크립트-기능"></a>
#### 2. 빈 이름 - 스크립트 기능

**매개변수와 실행 흐름:**

- 다른 위반 사항이 없는 비활성화된 독립 실행형 클라이언트는 빈 이름에 대해 -4를 반환합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = UO.ExtChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

<a name="uo-extchangeprofile-3-성공적인-선택-후-연결---스크립트-클래스"></a>
#### 3. 성공적인 선택 후 연결 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Connect는 코드 0 다음에만 호출됩니다. 아직 서버 응답이 확인되지 않았습니다.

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
        var status = UO.ExtChangeProfile("ExampleProfile");
        if (Truth(status == 0))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-extchangeprofile-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-extchangeprofile-uoextchangeprofileprofilename--uoextchangeprofileany"></a>
#### `UO.ExtChangeProfile(profileName)` — `UO.ExtChangeProfile(Any)`

**매개변수:** `profileName` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-0#helper-01a1be0f4a8d445a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](KO-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<a name="uo-extchangeprofile-uoextchangeprofileprofilename-shardname--uoextchangeprofileanyany"></a>
#### `UO.ExtChangeProfile(profileName, shardName)` — `UO.ExtChangeProfile(Any,Any)`

**매개변수:** `profileName` (Any), `shardName` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-0#helper-01a1be0f4a8d445a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](KO-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<a name="uo-extchangeprofile-uoextchangeprofileprofilename-shardname-charname--uoextchangeprofileanyanyany"></a>
#### `UO.ExtChangeProfile(profileName, shardName, charName)` — `UO.ExtChangeProfile(Any,Any,Any)`

**매개변수:** `profileName` (Any), `shardName` (Any), `charName` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-0#helper-01a1be0f4a8d445a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](KO-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistclear"></a>
## UO.GListClear

[Українська](UO-Topic-profiles-configuration#uo-glistclear) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistclear) · [English](EN-UO-Topic-profiles-configuration#uo-glistclear) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistclear) · [Français](FR-UO-Topic-profiles-configuration#uo-glistclear) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistclear) · [Español](ES-UO-Topic-profiles-configuration#uo-glistclear) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistclear) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistclear) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistclear)

<a name="uo-glistclear-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.GListClear();
```

새로운 일련의 작업을 수행하기 전에 전체 임시 목록을 지웁니다.

<a name="uo-glistclear-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-glistclear-반환값"></a>
### 반환값

void - 결과가 없습니다. 지우고 나면 GListSize()는 0를 반환합니다.

<a name="uo-glistclear-동작"></a>
### 동작

- 목록은 런타임 인스턴스에 속합니다. 다른 스크립트 실행에는 자체 목록이 있습니다. GList는 공유된 프로필 간 저장소가 아닙니다. 이러한 명령은 파일을 쓰지 않으며 저장된 프로필 상태로 들어가지 않습니다. 새 런타임은 빈 목록을 가져옵니다. 또한 var/변수 선언도 아니고 UO.SetGlobal도 아닙니다.
- 새 이름이 끝에 추가됩니다. 대소문자를 구분하지 않는 이름을 반복하면 원래 위치에서 이름의 의미와 철자가 대체됩니다. 읽어도 아무것도 삭제되지 않습니다. 안정적인 색인이 필요한 경우 검색 도중에 레코드를 삭제하거나 추가할 수 없습니다.
- 작업은 로컬에서 수행됩니다. 패킷이 없고 개체 검색이 없으며 대기 시간이 없습니다. Set/이름을 순차적으로 검색합니다. 더 큰 세트의 경우 사전을 사용하십시오. 이 계열에서 하나의 키를 삭제하기 위한 별도의 명령은 없습니다. 지우기는 모든 항목을 지웁니다.

<a name="uo-glistclear-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-glistclear-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.GListClear");
UO.GListClear();
```

<a name="uo-glistclear-1-glistclear---1---직접-스크립트"></a>
#### 1. GListClear - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- Clear는 두 규칙을 모두 제거하고 Size는 비어 있음을 확인합니다. 캐릭터의 아이템은 그대로 유지됩니다.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
UO.GListClear();
if (Truth(UO.GListSize() == 0))
{
    UO.Print("Batch rules cleared");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistclear-2-glistclear--2--스크립트-기능"></a>
#### 2. GListClear — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- 광석이 추가되기 전에 이전 규칙이 제거됩니다. 검색에는 graphic 0x19B9가 포함된 새 규칙만 표시됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    UO.GListClear();
    UO.GListSet("ore", 0x19B9);
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        var name = UO.GListPosName(i);
        var graphic = UO.GListPosValue(i);
        UO.Print(name + " | graphic: " + Convert.ToString(graphic));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistclear-3-glistclear---3---시나리오-수업"></a>
#### 3. GListClear - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- 이전에 읽은 숫자는 목록이 지워진 후에도 계속 사용할 수 있습니다. 목록에 이미 0 항목이 포함되어 있습니다.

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
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        var retained = UO.GListGet("bandage");
        UO.GListClear();
        UO.Print("Retained graphic: " + Convert.ToString(retained));
        UO.Print("Remaining entries: " + Convert.ToString(UO.GListSize()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistclear-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-glistclear-uoglistclear--uoglistclear"></a>
#### `UO.GListClear()` — `UO.GListClear()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GListClear`](KO-Runtime-Helpers-0#helper-0185522eca3ac0ef).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void GListClear() => globalList.Clear();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistget"></a>
## UO.GListGet

[Українська](UO-Topic-profiles-configuration#uo-glistget) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistget) · [English](EN-UO-Topic-profiles-configuration#uo-glistget) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistget) · [Français](FR-UO-Topic-profiles-configuration#uo-glistget) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistget) · [Español](ES-UO-Topic-profiles-configuration#uo-glistget) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistget) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistget) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistget)

<a name="uo-glistget-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GListGet(object? nameValue);
```

규칙 또는 카운터 이름별로 임시 목록에서 값을 읽습니다.

<a name="uo-glistget-매개변수"></a>
### 매개변수

- `nameValue` — object? 문자열로 변환됩니다. 이름은 대소문자를 구분하지 않고 비교됩니다. "bandage"와 "BANDAGE"가 하나의 키입니다. 비어 있지 않은 문자열 이름을 사용하는 것이 좋습니다. 빈 이름도 허용됩니다.

<a name="uo-glistget-반환값"></a>
### 반환값

object? — 동일한 유형의 저장된 값입니다. 열쇠가 없으면 int 0. 보존된 0는 없는 GListGet와 구별할 수 없습니다. 이름을 확인하세요.

<a name="uo-glistget-동작"></a>
### 동작

- 목록은 런타임 인스턴스에 속합니다. 다른 스크립트 실행에는 자체 목록이 있습니다. GList는 공유된 프로필 간 저장소가 아닙니다. 이러한 명령은 파일을 쓰지 않으며 저장된 프로필 상태로 들어가지 않습니다. 새 런타임은 빈 목록을 가져옵니다. 또한 var/변수 선언도 아니고 UO.SetGlobal도 아닙니다.
- 새 이름이 끝에 추가됩니다. 대소문자를 구분하지 않는 이름을 반복하면 원래 위치에서 이름의 의미와 철자가 대체됩니다. 읽어도 아무것도 삭제되지 않습니다. 안정적인 색인이 필요한 경우 검색 도중에 레코드를 삭제하거나 추가할 수 없습니다.
- 작업은 로컬에서 수행됩니다. 패킷이 없고 개체 검색이 없으며 대기 시간이 없습니다. Set/이름을 순차적으로 검색합니다. 더 큰 세트의 경우 사전을 사용하십시오. 이 계열에서 하나의 키를 삭제하기 위한 별도의 명령은 없습니다. 지우기는 모든 항목을 지웁니다.

<a name="uo-glistget-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-glistget-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
UO.GListSet("simple_value", 42);
object? result = UO.GListGet("simple_value");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-glistget-1-glistget---1---직접-스크립트"></a>
#### 1. GListGet - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- BANDAGE는 붕대 열쇠를 찾습니다. 0x0E21 - graphic 붕대, 그의 고유한 serial가 아님.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
var graphic = UO.GListGet("BANDAGE");
if (Truth(graphic == 0x0E21))
{
    UO.Print("Bandage rule selected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistget-2-glistget--2--스크립트-기능"></a>
#### 2. GListGet — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- 완전한 함수 HasEntry는 이름을 통해 반복됩니다. 따라서 처리된 0는 누락된 것과 다릅니다. 자체 키의 경우 여기에서 ASCII 이름이 사용됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    if (Truth(HasEntry("processed")))
    {
        var count = UO.GListGet("processed");
        UO.Print("Recorded count: " + Convert.ToString(count));
    }

    if (!(Truth(HasEntry("missing"))))
    {
        UO.Print("No entry named missing");
    }

    return null;
}

dynamic HasEntry(dynamic name)
{
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        if (Truth(Convert.ToString(UO.GListPosName(i)) == Convert.ToString(name)))
        {
            return true;
        }

        i = i + 1;
    }

    return false;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistget-3-glistget---3---시나리오-수업"></a>
#### 3. GListGet - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- 지연 — 밀리초 수; UO.Wait는 50–5000 범위의 값에 대해서만 호출됩니다. 이 예에서는 350ms 동안 기다립니다.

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
        UO.GListClear();
        UO.GListSet("delay", 350);
        var delayMs = UO.GListGet("delay");
        if (Truth(delayMs >= 50) && Truth(delayMs <= 5000))
        {
            await Delay(delayMs);
        }
        else
        {
            UO.Print("Delay outside the accepted range");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistget-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-glistget-uoglistgetnamevalue--uoglistgetany"></a>
#### `UO.GListGet(nameValue)` — `UO.GListGet(Any)`

**매개변수:** `nameValue` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GListGet`](KO-Runtime-Helpers-0#helper-07e0ea2a2ee1cbee).
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `nameValue.ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GListGet(InjectionValue nameValue)

        {

            string name = nameValue.ToString();

            int index = globalList.FindIndex(pair => pair.Key.Equals(name, StringComparison.OrdinalIgnoreCase));

            return index >= 0 ? globalList[index].Value : InjectionValue.Zero;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistposname"></a>
## UO.GListPosName

[Українська](UO-Topic-profiles-configuration#uo-glistposname) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistposname) · [English](EN-UO-Topic-profiles-configuration#uo-glistposname) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistposname) · [Français](FR-UO-Topic-profiles-configuration#uo-glistposname) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistposname) · [Español](ES-UO-Topic-profiles-configuration#uo-glistposname) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistposname) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistposname) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistposname)

<a name="uo-glistposname-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.GListPosName(object? index);
```

규칙을 열거하기 위해 위치별로 레코드 이름을 읽습니다.

<a name="uo-glistposname-매개변수"></a>
### 매개변수

- `index` - int: 0부터 GListSize()-1까지의 인덱스입니다. serial, graphic 또는 스택의 단위 수가 아닙니다.

<a name="uo-glistposname-반환값"></a>
### 반환값

string는 등록부의 마지막 기록 형식에 있는 이름입니다. 잘못된 인덱스는 ""를 반환합니다. 빈 키도 ""를 반환합니다.

<a name="uo-glistposname-동작"></a>
### 동작

- 목록은 런타임 인스턴스에 속합니다. 다른 스크립트 실행에는 자체 목록이 있습니다. GList는 공유된 프로필 간 저장소가 아닙니다. 이러한 명령은 파일을 쓰지 않으며 저장된 프로필 상태로 들어가지 않습니다. 새 런타임은 빈 목록을 가져옵니다. 또한 var/변수 선언도 아니고 UO.SetGlobal도 아닙니다.
- 새 이름이 끝에 추가됩니다. 대소문자를 구분하지 않는 이름을 반복하면 원래 위치에서 이름의 의미와 철자가 대체됩니다. 읽어도 아무것도 삭제되지 않습니다. 안정적인 색인이 필요한 경우 검색 도중에 레코드를 삭제하거나 추가할 수 없습니다.
- 작업은 로컬에서 수행됩니다. 패킷이 없고 개체 검색이 없으며 대기 시간이 없습니다. Set/이름을 순차적으로 검색합니다. 더 큰 세트의 경우 사전을 사용하십시오. 이 계열에서 하나의 키를 삭제하기 위한 별도의 명령은 없습니다. 지우기는 모든 항목을 지웁니다.

<a name="uo-glistposname-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-glistposname-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
UO.GListClear();
UO.GListSet("simple_value", 42);
var result = UO.GListPosName(0);
UO.Print("GListPosName: " + Convert.ToString(result));
```

<a name="uo-glistposname-1-glistposname---1---직접-스크립트"></a>
#### 1. GListPosName - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- 색인 0은 첫 번째 규칙을 의미합니다. 읽기 전에 목록이 비어 있지 않은지 확인합니다.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
if (Truth(UO.GListSize() > 0))
{
    var first = UO.GListPosName(0);
    UO.Print("First rule: " + first);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistposname-2-glistposname--2--스크립트-기능"></a>
#### 2. GListPosName — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- HasEntry는 기록된 0 카운터에 대해 true를 반환하고 이름이 누락된 경우 false를 반환합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    if (Truth(HasEntry("processed")))
    {
        var count = UO.GListGet("processed");
        UO.Print("Recorded count: " + Convert.ToString(count));
    }

    if (!(Truth(HasEntry("missing"))))
    {
        UO.Print("No entry named missing");
    }

    return null;
}

dynamic HasEntry(dynamic name)
{
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        if (Truth(Convert.ToString(UO.GListPosName(i)) == Convert.ToString(name)))
        {
            return true;
        }

        i = i + 1;
    }

    return false;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistposname-3-glistposname---3---시나리오-수업"></a>
#### 3. GListPosName - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- BANDAGE를 반복하면 첫 번째 위치에 있는 이름의 철자가 변경됩니다. 금은 여전히 ​​2위다.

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
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        UO.GListSet("BANDAGE", 0x0E21);
        var i = 0;
        while (Truth(i < UO.GListSize()))
        {
            var name = UO.GListPosName(i);
            var graphic = UO.GListPosValue(i);
            UO.Print(name + " | graphic: " + Convert.ToString(graphic));
            i = i + 1;
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistposname-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-glistposname-uoglistposnameindex--uoglistposnameinteger"></a>
#### `UO.GListPosName(index)` — `UO.GListPosName(Integer)`

**매개변수:** `index` (Integer)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GListPosName`](KO-Runtime-Helpers-1#helper-149313f30e67ae7e).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string GListPosName(int index) => index >= 0 && index < globalList.Count ? globalList[index].Key : string.Empty;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistposvalue"></a>
## UO.GListPosValue

[Українська](UO-Topic-profiles-configuration#uo-glistposvalue) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistposvalue) · [English](EN-UO-Topic-profiles-configuration#uo-glistposvalue) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistposvalue) · [Français](FR-UO-Topic-profiles-configuration#uo-glistposvalue) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistposvalue) · [Español](ES-UO-Topic-profiles-configuration#uo-glistposvalue) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistposvalue) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistposvalue) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistposvalue)

<a name="uo-glistposvalue-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GListPosValue(object? index);
```

미리 채워진 목록에서 graphic와 같은 위치별 항목 값을 읽습니다.

<a name="uo-glistposvalue-매개변수"></a>
### 매개변수

- `index` - int: 0부터 GListSize()-1까지의 인덱스입니다. serial, graphic 또는 스택의 단위 수가 아닙니다.

<a name="uo-glistposvalue-반환값"></a>
### 반환값

object? — 보존된 유형의 값; 잘못된 인덱스는 int 0를 반환합니다. true 0가 허용되므로 경계를 확인하세요.

<a name="uo-glistposvalue-동작"></a>
### 동작

- 목록은 런타임 인스턴스에 속합니다. 다른 스크립트 실행에는 자체 목록이 있습니다. GList는 공유된 프로필 간 저장소가 아닙니다. 이러한 명령은 파일을 쓰지 않으며 저장된 프로필 상태로 들어가지 않습니다. 새 런타임은 빈 목록을 가져옵니다. 또한 var/변수 선언도 아니고 UO.SetGlobal도 아닙니다.
- 새 이름이 끝에 추가됩니다. 대소문자를 구분하지 않는 이름을 반복하면 원래 위치에서 이름의 의미와 철자가 대체됩니다. 읽어도 아무것도 삭제되지 않습니다. 안정적인 색인이 필요한 경우 검색 도중에 레코드를 삭제하거나 추가할 수 없습니다.
- 작업은 로컬에서 수행됩니다. 패킷이 없고 개체 검색이 없으며 대기 시간이 없습니다. Set/이름을 순차적으로 검색합니다. 더 큰 세트의 경우 사전을 사용하십시오. 이 계열에서 하나의 키를 삭제하기 위한 별도의 명령은 없습니다. 지우기는 모든 항목을 지웁니다.

<a name="uo-glistposvalue-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-glistposvalue-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
UO.GListClear();
UO.GListSet("simple_value", 42);
object? result = UO.GListPosValue(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-glistposvalue-1-glistposvalue---1---직접-스크립트"></a>
#### 1. GListPosValue - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- 지수 1는 두 번째 금칙칙을 선택합니다. 값을 읽기 전에 경계 검사를 수행합니다.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
var index = 1;
if (Truth(index >= 0) && Truth(index < UO.GListSize()))
{
    var graphic = UO.GListPosValue(index);
    UO.Print("Second rule graphic: " + Convert.ToString(graphic));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistposvalue-2-glistposvalue--2--스크립트-기능"></a>
#### 2. GListPosValue — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- graphic 붕대는 월드에 있는 아이템이 아닌 규칙에 있는 무차별 대입 검색입니다. 게임 요청이 전송되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    var total = UO.GListSize();
    var i = 0;
    while (Truth(i < total))
    {
        var graphic = UO.GListPosValue(i);
        if (Truth(graphic == 0x0E21))
        {
            UO.Print("Bandage rule at index " + Convert.ToString(i));
        }

        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistposvalue-3-glistposvalue---3---시나리오-수업"></a>
#### 3. GListPosValue - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- 인덱스 0가 존재하므로 0 값이 유효한 카운터입니다. 여기서는 null이 아닌 값을 확인하는 것이 오류입니다.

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
        UO.GListClear();
        UO.GListSet("processed", 0);
        var index = 0;
        if (Truth(index < UO.GListSize()))
        {
            var count = UO.GListPosValue(index);
            UO.Print("Valid zero count: " + Convert.ToString(count));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistposvalue-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-glistposvalue-uoglistposvalueindex--uoglistposvalueinteger"></a>
#### `UO.GListPosValue(index)` — `UO.GListPosValue(Integer)`

**매개변수:** `index` (Integer)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GListPosValue`](KO-Runtime-Helpers-A#helper-ae7ded435b32a801).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GListPosValue(int index) => index >= 0 && index < globalList.Count ? globalList[index].Value : InjectionValue.Zero;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistset"></a>
## UO.GListSet

[Українська](UO-Topic-profiles-configuration#uo-glistset) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistset) · [English](EN-UO-Topic-profiles-configuration#uo-glistset) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistset) · [Français](FR-UO-Topic-profiles-configuration#uo-glistset) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistset) · [Español](ES-UO-Topic-profiles-configuration#uo-glistset) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistset) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistset) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistset)

<a name="uo-glistset-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.GListSet(object? nameValue, object? value);
```

임시 목록에 명명된 값을 씁니다(예: graphic 전리품 규칙 또는 항목 처리 카운터).

<a name="uo-glistset-매개변수"></a>
### 매개변수

- `nameValue` — object? 문자열로 변환됩니다. 이름은 대소문자를 구분하지 않고 비교됩니다. "bandage"와 "BANDAGE"가 하나의 키입니다. 비어 있지 않은 문자열 이름을 사용하는 것이 좋습니다. 빈 이름도 허용됩니다.

<a name="uo-glistset-반환값"></a>
### 반환값

void - 결과가 없습니다. 할당 없이 별도의 명령을 사용합니다.

<a name="uo-glistset-동작"></a>
### 동작

- 목록은 런타임 인스턴스에 속합니다. 다른 스크립트 실행에는 자체 목록이 있습니다. GList는 공유된 프로필 간 저장소가 아닙니다. 이러한 명령은 파일을 쓰지 않으며 저장된 프로필 상태로 들어가지 않습니다. 새 런타임은 빈 목록을 가져옵니다. 또한 var/변수 선언도 아니고 UO.SetGlobal도 아닙니다.
- 새 이름이 끝에 추가됩니다. 대소문자를 구분하지 않는 이름을 반복하면 원래 위치에서 이름의 의미와 철자가 대체됩니다. 읽어도 아무것도 삭제되지 않습니다. 안정적인 색인이 필요한 경우 검색 도중에 레코드를 삭제하거나 추가할 수 없습니다.
- 작업은 로컬에서 수행됩니다. 패킷이 없고 개체 검색이 없으며 대기 시간이 없습니다. Set/이름을 순차적으로 검색합니다. 더 큰 세트의 경우 사전을 사용하십시오. 이 계열에서 하나의 키를 삭제하기 위한 별도의 명령은 없습니다. 지우기는 모든 항목을 지웁니다.

<a name="uo-glistset-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-glistset-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.GListSet");
UO.GListSet("gold", 0x0EED);
```

<a name="uo-glistset-1-glistset---1---직접-스크립트"></a>
#### 1. GListSet - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- 붕대와 금은 규칙의 이름이고 숫자는 graphic입니다. BANDAGE는 첫 번째 항목을 대체하고 세 번째 항목을 생성하지 않습니다. 출력에 순서가 표시됩니다.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
UO.GListSet("BANDAGE", 0x0E21);
var i = 0;
while (Truth(i < UO.GListSize()))
{
    var name = UO.GListPosName(i);
    var graphic = UO.GListPosValue(i);
    UO.Print(name + " | graphic: " + Convert.ToString(graphic));
    i = i + 1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistset-2-glistset--2--스크립트-기능"></a>
#### 2. GListSet — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- 처리는 0로 시작됩니다. 3단계는 저장된 카운터를 3로 증가시킵니다. 게임 아이템은 여기로 이동하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    for (int i = (int)(1); i <= 3; i += (int)(1))
    {
        UO.GListSet("processed", UO.GListGet("processed") + 1);
    }

    UO.Print("Recorded count: " + Convert.ToString(UO.GListGet("processed")));
    return null;
}
```

<a name="uo-glistset-3-glistset---3---시나리오-수업"></a>
#### 3. GListSet - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- 모드 — 문자열, 제한 — 숫자 2. 모드는 분기를 선택하고 숫자는 처리를 두 단계로 제한합니다.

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
        UO.GListClear();
        UO.GListSet("mode", "inspect");
        UO.GListSet("limit", 2);
        if (Truth(UO.GListGet("mode") == "inspect"))
        {
            for (int i = (int)(1); i <= UO.GListGet("limit"); i += (int)(1))
            {
                UO.Print("Inspect batch: " + Convert.ToString(i));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistset-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-glistset-uoglistsetnamevalue-value--uoglistsetanyany"></a>
#### `UO.GListSet(nameValue, value)` — `UO.GListSet(Any,Any)`

**매개변수:** `nameValue` (Any), `value` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GListSet`](KO-Runtime-Helpers-C#helper-c6196ee8d35de5e7).
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `nameValue.ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void GListSet(InjectionValue nameValue, InjectionValue value)

        {

            string name = nameValue.ToString();

            int index = globalList.FindIndex(pair => pair.Key.Equals(name, StringComparison.OrdinalIgnoreCase));

            var entry = new KeyValuePair<string, InjectionValue>(name, value);

            if (index >= 0)

                globalList[index] = entry;

            else

                globalList.Add(entry);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistsize"></a>
## UO.GListSize

[Українська](UO-Topic-profiles-configuration#uo-glistsize) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistsize) · [English](EN-UO-Topic-profiles-configuration#uo-glistsize) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistsize) · [Français](FR-UO-Topic-profiles-configuration#uo-glistsize) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistsize) · [Español](ES-UO-Topic-profiles-configuration#uo-glistsize) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistsize) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistsize) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistsize)

<a name="uo-glistsize-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GListSize();
```

비어 있는지 확인하거나 무차별 대입을 제한하기 위해 임시 목록에서 명명된 항목의 수를 계산합니다.

<a name="uo-glistsize-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-glistsize-반환값"></a>
### 반환값

int >= 0 — 스택에 있는 아이템이나 유닛의 수가 아니라 고유한 이름의 수입니다.

<a name="uo-glistsize-동작"></a>
### 동작

- 목록은 런타임 인스턴스에 속합니다. 다른 스크립트 실행에는 자체 목록이 있습니다. GList는 공유된 프로필 간 저장소가 아닙니다. 이러한 명령은 파일을 쓰지 않으며 저장된 프로필 상태로 들어가지 않습니다. 새 런타임은 빈 목록을 가져옵니다. 또한 var/변수 선언도 아니고 UO.SetGlobal도 아닙니다.
- 새 이름이 끝에 추가됩니다. 대소문자를 구분하지 않는 이름을 반복하면 원래 위치에서 이름의 의미와 철자가 대체됩니다. 읽어도 아무것도 삭제되지 않습니다. 안정적인 색인이 필요한 경우 검색 도중에 레코드를 삭제하거나 추가할 수 없습니다.
- 작업은 로컬에서 수행됩니다. 패킷이 없고 개체 검색이 없으며 대기 시간이 없습니다. Set/이름을 순차적으로 검색합니다. 더 큰 세트의 경우 사전을 사용하십시오. 이 계열에서 하나의 키를 삭제하기 위한 별도의 명령은 없습니다. 지우기는 모든 항목을 지웁니다.

<a name="uo-glistsize-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-glistsize-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GListSize();
UO.Print("GListSize: " + Convert.ToString(result));
```

<a name="uo-glistsize-1-glistsize---1---직접-스크립트"></a>
#### 1. GListSize - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- 빈 세트는 규칙이 처리되기 전에 절차를 중지합니다.

```csharp
UO.GListClear();
if (Truth(UO.GListSize() == 0))
{
    UO.Print("No batch rules; stop here");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistsize-2-glistsize--2--스크립트-기능"></a>
#### 2. GListSize — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- 두 규칙은 인덱스 0 및 1에 대해 반복됩니다. i < Size 조건은 인덱스 2에 대한 액세스를 허용하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        var name = UO.GListPosName(i);
        var graphic = UO.GListPosValue(i);
        UO.Print(name + " | graphic: " + Convert.ToString(graphic));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistsize-3-glistsize---3---시나리오-수업"></a>
#### 3. GListSize - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- 대체 BANDAGE는 이름 수를 늘리지 않습니다. 전후 크기는 2입니다.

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
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        var before = UO.GListSize();
        UO.GListSet("BANDAGE", 0x0E21);
        if (Truth(UO.GListSize() == before))
        {
            UO.Print("Existing rule updated without an extra entry");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistsize-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-glistsize-uoglistsize--uoglistsize"></a>
#### `UO.GListSize()` — `UO.GListSize()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GListSize`](KO-Runtime-Helpers-D#helper-d377d3de4a07781d).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GListSize() => globalList.Count;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-geteasyuo"></a>
## UO.GetEasyUO

[Українська](UO-Topic-profiles-configuration#uo-geteasyuo) · [Русский](RU-UO-Topic-profiles-configuration#uo-geteasyuo) · [English](EN-UO-Topic-profiles-configuration#uo-geteasyuo) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-geteasyuo) · [Français](FR-UO-Topic-profiles-configuration#uo-geteasyuo) · [Italiano](IT-UO-Topic-profiles-configuration#uo-geteasyuo) · [Español](ES-UO-Topic-profiles-configuration#uo-geteasyuo) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-geteasyuo) · [日本語](JA-UO-Topic-profiles-configuration#uo-geteasyuo) · [한국어](KO-UO-Topic-profiles-configuration#uo-geteasyuo)

<a name="uo-geteasyuo-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.GetEasyUO(object? number);
```

사용자의 Windows 레지스트리 EasyUO에서 문자열을 읽습니다.

<a name="uo-geteasyuo-매개변수"></a>
### 매개변수

- `number` - int/NumberConversions.ToInt로 변환된 값. 10진수 이름 레지스트리 값을 구성합니다.

<a name="uo-geteasyuo-반환값"></a>
### 반환값

string — 값 HKCU\Software\EasyUO\<번호>; 존재하지 않는 경우 *<number> 이름이 확인됩니다. 키/값이 누락되었거나 Windows 외부에 있는 경우 빈 문자열이 반환됩니다.

<a name="uo-geteasyuo-동작"></a>
### 동작

- 독서는 열쇠를 생성하거나 게임 세계에 접근하지 않습니다. 레거시 레지스트리 인터페이스는 GetGlobal와 다릅니다. 시스템 레지스트리 액세스 오류가 퍼질 수 있습니다. 브릿지에는 별도의 캐치가 없습니다.

<a name="uo-geteasyuo-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-geteasyuo-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetEasyUO(1);
UO.Print("GetEasyUO: " + Convert.ToString(result));
```

<a name="uo-geteasyuo-1-항목-읽기-1---직접-스크립트"></a>
#### 1. 항목 읽기 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- 이름을 먼저 읽고(1), 그 다음 *1을 읽습니다.

```csharp
var value = UO.GetEasyUO(1);
UO.Print(value);
```

<a name="uo-geteasyuo-2-빈-결과-확인---스크립트-기능"></a>
#### 2. 빈 결과 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- 빈 문자열은 값이 없거나 빈 텍스트로 저장될 수 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetEasyUO(999);
    if (Truth(Len(value) == 0))
    {
        UO.Print("empty");
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-geteasyuo-3-저장된-번호---스크립트-클래스"></a>
#### 3. 저장된 번호 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 숫자는 개체의 serial가 아닌 레지스트리 값을 정의합니다.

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
        var number = 2;
        var value = UO.GetEasyUO(number);
        UO.Print(value);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-geteasyuo-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-geteasyuo-uogeteasyuonumber--uogeteasyuoany"></a>
#### `UO.GetEasyUO(number)` — `UO.GetEasyUO(Any)`

**매개변수:** `number` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetEasyUO`](KO-Runtime-Helpers-2#helper-205e7a43f3e4400d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEasyUO`](KO-Runtime-Helpers-8#helper-8487d2f608321491): `bridge.GetEasyUO(NumberConversions.ToInt(number))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(number)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string GetEasyUO(InjectionValue number) => bridge.GetEasyUO(NumberConversions.ToInt(number));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getglobal"></a>
## UO.GetGlobal

[Українська](UO-Topic-profiles-configuration#uo-getglobal) · [Русский](RU-UO-Topic-profiles-configuration#uo-getglobal) · [English](EN-UO-Topic-profiles-configuration#uo-getglobal) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-getglobal) · [Français](FR-UO-Topic-profiles-configuration#uo-getglobal) · [Italiano](IT-UO-Topic-profiles-configuration#uo-getglobal) · [Español](ES-UO-Topic-profiles-configuration#uo-getglobal) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-getglobal) · [日本語](JA-UO-Topic-profiles-configuration#uo-getglobal) · [한국어](KO-UO-Topic-profiles-configuration#uo-getglobal)

<a name="uo-getglobal-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.GetGlobal(object? name);
dynamic UO.GetGlobal(object? globalRegion, object? varName);
```

<a name="uo-getglobal-매개변수"></a>
### 매개변수

- `name` — 짧은 형식의 이름입니다. 대소문자가 중요합니다. "Loot"와 "loot"는 서로 다른 키입니다. 이것은 파일 경로가 아닙니다.
- `globalRegion` - GlobalRegion - 사용자 정의 영역 라벨, VarName - 내부 이름; 둘 다 문자열로 변환됩니다. 이 형식에서는 두 부분의 경우가 모두 중요하지 않습니다. 0 및 1 라벨은 유효하지만 프로필 간 공유를 활성화하지 않으며 서버 저장소를 선택하지 않습니다. 이러한 이름에는 U+001F 제어 구분 기호를 사용하지 마십시오.
- `varName` - GlobalRegion - 사용자 정의 영역 라벨, VarName - 내부 이름; 둘 다 문자열로 변환됩니다. 이 형식에서는 두 부분의 경우가 모두 중요하지 않습니다. 0 및 1 라벨은 유효하지만 프로필 간 공유를 활성화하지 않으며 서버 저장소를 선택하지 않습니다. 이러한 이름에는 U+001F 제어 구분 기호를 사용하지 마십시오.

<a name="uo-getglobal-반환값"></a>
### 반환값

항상 string: GetGlobal(name)은 저장된 문자열을 반환하거나 키가 누락된 경우 "N/A"를 반환합니다. GetGlobal(GlobalRegion, VarName)는 object?로 등록되어 있지만 실제로는 문자열을 반환하거나 없으면 ""를 반환합니다. bool 또는 자동으로 복구된 번호가 아닙니다.

<a name="uo-getglobal-동작"></a>
### 동작

- 약식 형식과 영역 형식은 현재 런타임 상태에서 두 개의 독립적인 저장소입니다. SetGlobal("x", value)는 GetGlobal(0, "x")에 쓰지 않습니다. 스냅샷에는 두 저장소가 모두 포함되어 있지만 호출 자체는 파일을 저장하지 않습니다. 디스크에 쓰는 작업은 프로필 저장 메커니즘을 통해 수행됩니다. 다른 프로필은 이러한 값을 자동으로 받지 않습니다. 전역 var/변수 선언과 GList는 별도의 메커니즘입니다.
- 유지된 "N/A"(약식) 및 ""(지역 형식)은 하나의 GetGlobal가 없는 것과 구별할 수 없습니다. 설정은 부재 표시 이외의 유효한 값을 선택하거나 별도의 현재 상태 키를 생성하세요. 먼저 문자열을 확인한 후 숫자를 변환하세요.
- [UO.GetGlobal](KO-UO-Topic-profiles-configuration#uo-getglobal) · [UO.SetGlobal](KO-UO-Topic-profiles-configuration#uo-setglobal) · [UO.GListGet](KO-UO-Topic-profiles-configuration#uo-glistget)

<a name="uo-getglobal-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getglobal-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetGlobal("manual.delay");
UO.Print("GetGlobal: " + Convert.ToString(result));
```

<a name="uo-getglobal-1-getglobal---1---직접-스크립트"></a>
#### 1. GetGlobal - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- 지연: manual.delay - 이름; 350/600 - 밀리초. GetGlobal는 줄을 읽고, IsNumeric는 Val보다 먼저 확인합니다. UO.Wait는 이 스크립트만 일시 중지합니다. 이 예에서는 네트워크 속도를 변경하지 않습니다.

```csharp
var text = UO.GetGlobal("manual.delay");
var delayMs = 350;
if (Truth(text != "N/A") && Truth(IsNumeric(text)))
{
    var parsed = Val(text);
    if (Truth(parsed >= 50) && Truth(parsed <= 5000))
    {
        delayMs = checked((int)parsed);
    }
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

<a name="uo-getglobal-2-getglobal--2--스크립트-기능"></a>
#### 2. GetGlobal — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- 모드: 수동 및 수집 - 다른 영역 라벨; 모드 - 키. MANUAL/MODE를 읽으면 수동/모드를 찾습니다. 숨기기 모드에서만 숨기기 스킬이 발동됩니다. SetGlobal 자체는 게임에서 아무 것도 하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetGlobal("manual", "mode", "hide");
    UO.SetGlobal("gather", "mode", "idle");
    var mode = UO.GetGlobal("MANUAL", "MODE");
    if (Truth(mode == "hide"))
    {
        UO.UseSkill("Hiding");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getglobal-3-getglobal---3---시나리오-수업"></a>
#### 3. GetGlobal - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- ReadDelay(이름, 대체)가 전체로 표시됩니다. 누락되었거나 숫자가 아니거나 50–5000 설정 범위를 벗어난 경우 예비 350ms를 반환합니다. 주기는 무한이 아닌 3번의 대기 시도로 제한됩니다.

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
        for (int attempt = (int)(1); attempt <= 3; attempt += (int)(1))
        {
            await Delay(ReadDelay("manual.delay", 350));
        }

        return null;
    }

    dynamic ReadDelay(dynamic name, dynamic fallback)
    {
        var text = UO.GetGlobal(name);
        if (Truth(text == "N/A"))
        {
            return fallback;
        }

        if (!(Truth(IsNumeric(text))))
        {
            return fallback;
        }

        var value = Val(text);
        if (Truth(value < 50) || Truth(value > 5000))
        {
            return fallback;
        }

        return value;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getglobal-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getglobal-uogetglobalname--uogetglobalstring"></a>
#### `UO.GetGlobal(name)` — `UO.GetGlobal(String)`

**매개변수:** `name` (String)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.State.Globals.GetGlobal`](KO-Runtime-Helpers-6#helper-61d113cb989c02d8).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string GetGlobal(string name)
        {
            lock (globalsLock)
                return globals.TryGetValue(name, out var value) ? value : "N/A";
        }
```

<a name="uo-getglobal-uogetglobalglobalregion-varname--uogetglobalanyany"></a>
#### `UO.GetGlobal(globalRegion, varName)` — `UO.GetGlobal(Any,Any)`

**매개변수:** `globalRegion` (Any), `varName` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-A#helper-a666d9f923c5829a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getglobal":

                    return new InjectionValue(state.GlobalVariables.TryGetValue(Text(0) + "\u001F" + Text(1), out string globalValue)

                        ? globalValue : string.Empty);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getprofile"></a>
## UO.GetProfile

[Українська](UO-Topic-profiles-configuration#uo-getprofile) · [Русский](RU-UO-Topic-profiles-configuration#uo-getprofile) · [English](EN-UO-Topic-profiles-configuration#uo-getprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-getprofile) · [Français](FR-UO-Topic-profiles-configuration#uo-getprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uo-getprofile) · [Español](ES-UO-Topic-profiles-configuration#uo-getprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-getprofile) · [日本語](JA-UO-Topic-profiles-configuration#uo-getprofile) · [한국어](KO-UO-Topic-profiles-configuration#uo-getprofile)

<a name="uo-getprofile-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.GetProfile(object? serial);
```

프로필 창에 대해 서버가 보내는 공개 문자 설명을 읽습니다. 메모를 읽거나 선택한 캐릭터의 설명에서 텍스트를 검색하는 데 유용합니다. 이는 관리자 프로필 설정이 아닙니다.

<a name="uo-getprofile-매개변수"></a>
### 매개변수

- `serial` — 연속 문자: 숫자, ID 0x가 포함된 문자열... 또는 "self" 또는 "lasttarget"과 같은 개체 선택기. 이것은 체형도, 파일명도, 관리자 프로필도 아닙니다.

<a name="uo-getprofile-반환값"></a>
### 반환값

string — 제목과 서명이 없는 기본 설명 텍스트입니다. 빈 설명은 허용됩니다. 3초 동안 응답이 없으면 공백 결과도 가능합니다. 이것은 true/false가 아닙니다. 호출할 때마다 요청이 전송됩니다. 설명이 이미 세션에 저장되어 있는 경우 열려 있는 창의 초안을 포함하여 즉시 반환됩니다. 이는 새로운 서버 응답을 보장하지 않습니다.

<a name="uo-getprofile-동작"></a>
### 동작

- 설명과 초안은 세션에 속합니다. 게임 창을 닫으면 게시하지 않고 저장되며, 열면 프로필 창이 복원됩니다. 자신의 프로필을 명시적으로 닫으면 수정된 텍스트가 한 번 전송됩니다. 다른 사람의 문자는 전송되지 않습니다. 새 서버 응답은 이전 데이터를 대체하고 연결을 끊으면 데이터가 지워집니다. GetProfile 자체는 아무것도 편집하지 않습니다.

<a name="uo-getprofile-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getprofile-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetProfile("self");
UO.Print("GetProfile: " + Convert.ToString(result));
```

<a name="uo-getprofile-1-직접-신청---직접-스크립트"></a>
#### 1. 직접 신청 - 직접 스크립트

**매개변수와 실행 흐름:**

- "self" - 캐릭터에 대한 설명입니다. 계정 구성이 아닙니다. 서버로부터 수신되었거나 이미 세션에 저장된 텍스트가 표시됩니다.

```csharp
var note = UO.GetProfile("self");
if (Truth(note != ""))
{
    UO.Print(note);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getprofile-2-게임-조건---시나리오-기능"></a>
#### 2. 게임 조건 - 시나리오 기능

**매개변수와 실행 흐름:**

- 기존 lasttarget가 필요합니다. FindText 자유 텍스트에서 대소문자를 구분하여 "Healer"라는 단어를 검색합니다. 일치하는 항목이 있으면 AddObject는 선택한 serial를 healerNote라는 이름으로 저장합니다. 이것은 직업 증명이 아닌 사용자 메모입니다 NPC.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (!(Truth(UO.Exists("lasttarget"))))
    {
        return null;
    }

    var note = UO.GetProfile("lasttarget");
    if (Truth(FindText(note, "Healer") > 0))
    {
        UO.AddObject("healerNote", "lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

<a name="uo-getprofile-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 전체 기능 HasPublicNote은 다음과 같습니다. 객체와 하위 문자열의 존재를 테스트하여 true/false를 반환합니다. "길드" - 데모 텍스트; 빈 응답은 서버에 해당 레코드가 없음을 확인하지 않습니다.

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
        if (Truth(HasPublicNote("lasttarget", "Guild")))
        {
            UO.AddObject("guildNote", "lasttarget");
        }

        return null;
    }

    dynamic HasPublicNote(dynamic serial, dynamic phrase)
    {
        if (!(Truth(UO.Exists(serial))))
        {
            return false;
        }

        return FindText(UO.GetProfile(serial), phrase) > 0;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
    int FindText(int start, object? text, object? value)
    {
        string input = Convert.ToString(text) ?? "";
        return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getprofile-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getprofile-uogetprofileserial--uogetprofileany"></a>
#### `UO.GetProfile(serial)` — `UO.GetProfile(Any)`

**매개변수:** `serial` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](KO-Runtime-Helpers-B#helper-b2188aa159bbcf8f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetProfile`](KO-Runtime-Helpers-5#helper-5990082e102ee666): `bridge.GetProfile(GetObject(serial))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(serial)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string GetProfile(InjectionValue serial) => bridge.GetProfile(GetObject(serial));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-loadhotkeys"></a>
## UO.LoadHotkeys

[Українська](UO-Topic-profiles-configuration#uo-loadhotkeys) · [Русский](RU-UO-Topic-profiles-configuration#uo-loadhotkeys) · [English](EN-UO-Topic-profiles-configuration#uo-loadhotkeys) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-loadhotkeys) · [Français](FR-UO-Topic-profiles-configuration#uo-loadhotkeys) · [Italiano](IT-UO-Topic-profiles-configuration#uo-loadhotkeys) · [Español](ES-UO-Topic-profiles-configuration#uo-loadhotkeys) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-loadhotkeys) · [日本語](JA-UO-Topic-profiles-configuration#uo-loadhotkeys) · [한국어](KO-UO-Topic-profiles-configuration#uo-loadhotkeys)

<a name="uo-loadhotkeys-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.LoadHotkeys();
```

저장된 매크로와 단축키를 로드합니다.

<a name="uo-loadhotkeys-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-loadhotkeys-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-loadhotkeys-동작"></a>
### 동작

- LoadHotkeys는 Invoke를 통해 _world.Macros.Load를 호출합니다. 현재 매크로 테이블은 로컬 프로필 데이터로 대체됩니다.
- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

<a name="uo-loadhotkeys-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-loadhotkeys-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.LoadHotkeys");
UO.LoadHotkeys();
```

<a name="uo-loadhotkeys-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 저장된 매크로와 단축키를 로드합니다.

```csharp
UO.LoadHotkeys();
```

<a name="uo-loadhotkeys-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- LoadHotkeys는 Invoke를 통해 _world.Macros.Load를 호출합니다. 현재 매크로 테이블은 로컬 프로필 데이터로 대체됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.LoadHotkeys();
    return null;
}
```

<a name="uo-loadhotkeys-3-전체-도우미-기능---스크립트-클래스"></a>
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
        UO.LoadHotkeys();
        UO.Print("Macros loaded");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-loadhotkeys-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-loadhotkeys-uoloadhotkeys--uoloadhotkeys"></a>
#### `UO.LoadHotkeys()` — `UO.LoadHotkeys()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-2#helper-28cf5f8d3d289284).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LoadHotkeys`](KO-Runtime-Helpers-F#helper-f64758d6b573bfc5): `bridge.LoadHotkeys()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "loadhotkeys": bridge.LoadHotkeys(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-profilename"></a>
## UO.ProfileName

[Українська](UO-Topic-profiles-configuration#uo-profilename) · [Русский](RU-UO-Topic-profiles-configuration#uo-profilename) · [English](EN-UO-Topic-profiles-configuration#uo-profilename) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-profilename) · [Français](FR-UO-Topic-profiles-configuration#uo-profilename) · [Italiano](IT-UO-Topic-profiles-configuration#uo-profilename) · [Español](ES-UO-Topic-profiles-configuration#uo-profilename) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-profilename) · [日本語](JA-UO-Topic-profiles-configuration#uo-profilename) · [한국어](KO-UO-Topic-profiles-configuration#uo-profilename)

<a name="uo-profilename-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.ProfileName();
```

현재 프로필의 이름을 읽습니다.

<a name="uo-profilename-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-profilename-반환값"></a>
### 반환값

string — 브리지 필드의 텍스트.ProfileName; 사용 가능한 데이터가 없으면 빈 문자열이 가능합니다. 이것은 연결 기호가 아니며 숫자 ID도 아닙니다.

<a name="uo-profilename-동작"></a>
### 동작

- ExecuteClientApiCompatibility는 프로필이나 서버 선택을 변경하지 않고 브리지를 반환합니다.ProfileName.
- 현재 로컬 상태를 읽습니다. 패키지, 대상 또는 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

<a name="uo-profilename-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-profilename-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.ProfileName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-profilename-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 프로필의 이름을 읽습니다.

```csharp
var value = UO.ProfileName();
UO.Print(value);
```

<a name="uo-profilename-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteClientApiCompatibility는 프로필이나 서버 선택을 변경하지 않고 브리지를 반환합니다.ProfileName.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.ProfileName();
    if (Truth(Len(value) > 0))
    {
        UO.TextPrint(value);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-profilename-3-전체-도우미-기능---스크립트-클래스"></a>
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
        var before = UO.ProfileName();
        UO.Wait(500);
        var after = UO.ProfileName();
        UO.Print(before = after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-profilename-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-profilename-uoprofilename--uoprofilename"></a>
#### `UO.ProfileName()` — `UO.ProfileName()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-f388616b2852ce1d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ProfileName`](KO-Runtime-Helpers-A#helper-afe83dff6caaf76f): `bridge.ProfileName`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "profilename": return new InjectionValue(bridge.ProfileName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-profileshardname"></a>
## UO.ProfileShardName

[Українська](UO-Topic-profiles-configuration#uo-profileshardname) · [Русский](RU-UO-Topic-profiles-configuration#uo-profileshardname) · [English](EN-UO-Topic-profiles-configuration#uo-profileshardname) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-profileshardname) · [Français](FR-UO-Topic-profiles-configuration#uo-profileshardname) · [Italiano](IT-UO-Topic-profiles-configuration#uo-profileshardname) · [Español](ES-UO-Topic-profiles-configuration#uo-profileshardname) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-profileshardname) · [日本語](JA-UO-Topic-profiles-configuration#uo-profileshardname) · [한국어](KO-UO-Topic-profiles-configuration#uo-profileshardname)

<a name="uo-profileshardname-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.ProfileShardName();
```

샤드 이름을 읽습니다.

<a name="uo-profileshardname-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-profileshardname-반환값"></a>
### 반환값

string — 브리지 필드의 텍스트.ShardName; 사용 가능한 데이터가 없으면 빈 문자열이 가능합니다. 이것은 연결 기호가 아니며 숫자 ID도 아닙니다.

<a name="uo-profileshardname-동작"></a>
### 동작

- ExecuteClientApiCompatibility는 프로필이나 서버 선택을 변경하지 않고 브리지를 반환합니다.ShardName.
- 현재 로컬 상태를 읽습니다. 패키지, 대상 또는 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

<a name="uo-profileshardname-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-profileshardname-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.ProfileShardName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-profileshardname-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 샤드 이름을 읽습니다.

```csharp
var value = UO.ProfileShardName();
UO.Print(value);
```

<a name="uo-profileshardname-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteClientApiCompatibility는 프로필이나 서버 선택을 변경하지 않고 브리지를 반환합니다.ShardName.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.ProfileShardName();
    if (Truth(Len(value) > 0))
    {
        UO.TextPrint(value);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-profileshardname-3-전체-도우미-기능---스크립트-클래스"></a>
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
        var before = UO.ProfileShardName();
        UO.Wait(500);
        var after = UO.ProfileShardName();
        UO.Print(before = after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-profileshardname-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-profileshardname-uoprofileshardname--uoprofileshardname"></a>
#### `UO.ProfileShardName()` — `UO.ProfileShardName()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-A#helper-af6cc269e52fb6a8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](KO-Runtime-Helpers-5#helper-5684d2f5dc1b72c2): `bridge.ShardName`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "shardname":

                case "profileshardname": return new InjectionValue(bridge.ShardName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-reqprofile"></a>
## UO.ReqProfile

[Українська](UO-Topic-profiles-configuration#uo-reqprofile) · [Русский](RU-UO-Topic-profiles-configuration#uo-reqprofile) · [English](EN-UO-Topic-profiles-configuration#uo-reqprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-reqprofile) · [Français](FR-UO-Topic-profiles-configuration#uo-reqprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uo-reqprofile) · [Español](ES-UO-Topic-profiles-configuration#uo-reqprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-reqprofile) · [日本語](JA-UO-Topic-profiles-configuration#uo-reqprofile) · [한국어](KO-UO-Topic-profiles-configuration#uo-reqprofile)

<a name="uo-reqprofile-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.ReqProfile();
void UO.ReqProfile(object? mobile);
```

캐릭터의 알려진 프로필 텍스트를 인쇄합니다.

<a name="uo-reqprofile-매개변수"></a>
### 매개변수

- `mobile` - 선택사항 serial/별칭. 인수 없음 - "lasttarget". 이것은 로컬 설정 프로필 ClassicUO이 아닙니다.

<a name="uo-reqprofile-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-reqprofile-동작"></a>
### 동작

- ExecuteLegacyManualAlias가 GetProfile을 호출한 다음 SystemMessage를 호출합니다. Bridge.GetProfile는 RequestProfile를 보낸 다음 최대 3초 동안 CharacterPanels.Profile.CurrentText를 확인하고 25 ms를 일시 중지합니다. 이미 존재하는 텍스트는 즉시 반환될 수 있습니다. 시간 초과를 사용하면 메시지가 표시되고 빈 줄이 표시됩니다. 이 명령은 텍스트를 인쇄하지만 반환하지는 않습니다.
- string 값에는 UO.GetProfile를 사용하세요. 텍스트의 존재는 성공적인 이름 변경이나 캐릭터 상태의 증거가 아닙니다.

<a name="uo-reqprofile-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-reqprofile-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.ReqProfile");
UO.ReqProfile();
```

<a name="uo-reqprofile-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 캐릭터의 알려진 프로필 텍스트를 인쇄합니다.

```csharp
UO.ReqProfile();
```

<a name="uo-reqprofile-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias가 GetProfile을 호출한 다음 SystemMessage를 호출합니다. Bridge.GetProfile는 RequestProfile를 보낸 다음 최대 3초 동안 CharacterPanels.Profile.CurrentText를 확인하고 25 ms를 일시 중지합니다. 이미 존재하는 텍스트는 즉시 반환될 수 있습니다. 시간 초과를 사용하면 메시지가 표시되고 빈 줄이 표시됩니다. 이 명령은 텍스트를 인쇄하지만 반환하지는 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ReqProfile("self");
    return null;
}
```

<a name="uo-reqprofile-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- string 값에는 UO.GetProfile를 사용하세요. 텍스트의 존재는 성공적인 이름 변경이나 캐릭터 상태의 증거가 아닙니다.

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
            UO.ReqProfile(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-reqprofile-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-reqprofile-uoreqprofile--uoreqprofile"></a>
#### `UO.ReqProfile()` — `UO.ReqProfile()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-0#helper-0e597eef8a2f6657).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](KO-Runtime-Helpers-B#helper-b2188aa159bbcf8f): `GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget"))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "reqprofile":

                    SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")));

                    break;
```

<a name="uo-reqprofile-uoreqprofilemobile--uoreqprofileany"></a>
#### `UO.ReqProfile(mobile)` — `UO.ReqProfile(Any)`

**매개변수:** `mobile` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-0#helper-0e597eef8a2f6657).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](KO-Runtime-Helpers-B#helper-b2188aa159bbcf8f): `GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget"))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "reqprofile":

                    SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-resetprofile"></a>
## UO.ResetProfile

[Українська](UO-Topic-profiles-configuration#uo-resetprofile) · [Русский](RU-UO-Topic-profiles-configuration#uo-resetprofile) · [English](EN-UO-Topic-profiles-configuration#uo-resetprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-resetprofile) · [Français](FR-UO-Topic-profiles-configuration#uo-resetprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uo-resetprofile) · [Español](ES-UO-Topic-profiles-configuration#uo-resetprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-resetprofile) · [日本語](JA-UO-Topic-profiles-configuration#uo-resetprofile) · [한국어](KO-UO-Topic-profiles-configuration#uo-resetprofile)

<a name="uo-resetprofile-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.ResetProfile();
```

활성 프로필을 기본값으로 재설정합니다.

<a name="uo-resetprofile-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-resetprofile-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-resetprofile-동작"></a>
### 동작

- ResetProfile가 ProfileManager.ResetCurrentProfileToDefault를 호출합니다. 활성 프로필이 없으면 오류가 표시됩니다. 로컬 설정을 변경하므로 저장된 사용자 값이 손실될 수 있습니다.
- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

<a name="uo-resetprofile-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-resetprofile-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.ResetProfile");
UO.ResetProfile();
```

<a name="uo-resetprofile-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 활성 프로필을 기본값으로 재설정합니다.

```csharp
UO.ResetProfile();
```

<a name="uo-resetprofile-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ResetProfile가 ProfileManager.ResetCurrentProfileToDefault를 호출합니다. 활성 프로필이 없으면 오류가 표시됩니다. 로컬 설정을 변경하므로 저장된 사용자 값이 손실될 수 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.ResetProfile();
    return null;
}
```

<a name="uo-resetprofile-3-전체-도우미-기능---스크립트-클래스"></a>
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
        UO.ResetProfile();
        UO.SaveConfig();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-resetprofile-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-resetprofile-uoresetprofile--uoresetprofile"></a>
#### `UO.ResetProfile()` — `UO.ResetProfile()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-C#helper-c9cec2dc5efa45f3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResetProfile`](KO-Runtime-Helpers-0#helper-0b4cbedf06f0c46b): `bridge.ResetProfile()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "resetprofile": bridge.ResetProfile(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-saveconfig"></a>
## UO.SaveConfig

[Українська](UO-Topic-profiles-configuration#uo-saveconfig) · [Русский](RU-UO-Topic-profiles-configuration#uo-saveconfig) · [English](EN-UO-Topic-profiles-configuration#uo-saveconfig) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-saveconfig) · [Français](FR-UO-Topic-profiles-configuration#uo-saveconfig) · [Italiano](IT-UO-Topic-profiles-configuration#uo-saveconfig) · [Español](ES-UO-Topic-profiles-configuration#uo-saveconfig) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-saveconfig) · [日本語](JA-UO-Topic-profiles-configuration#uo-saveconfig) · [한국어](KO-UO-Topic-profiles-configuration#uo-saveconfig)

<a name="uo-saveconfig-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SaveConfig();
```

현재 ClassicUO 프로필을 저장합니다.

<a name="uo-saveconfig-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-saveconfig-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-saveconfig-동작"></a>
### 동작

- SaveConfig는 Invoke를 통해 ProfileManager.SaveCurrentProfile를 호출합니다. 이 명령은 로컬 프로필 설정을 기록합니다. 경로는 ProfileManager에서 가져옵니다.
- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

<a name="uo-saveconfig-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-saveconfig-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SaveConfig");
UO.SaveConfig();
```

<a name="uo-saveconfig-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 ClassicUO 프로필을 저장합니다.

```csharp
UO.SaveConfig();
```

<a name="uo-saveconfig-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- SaveConfig는 Invoke를 통해 ProfileManager.SaveCurrentProfile를 호출합니다. 이 명령은 로컬 프로필 설정을 기록합니다. 경로는 ProfileManager에서 가져옵니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.SaveConfig();
    return null;
}
```

<a name="uo-saveconfig-3-전체-도우미-기능---스크립트-클래스"></a>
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
        UO.SaveConfig();
        UO.Print(UO.ShardPath());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-saveconfig-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-saveconfig-uosaveconfig--uosaveconfig"></a>
#### `UO.SaveConfig()` — `UO.SaveConfig()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SaveConfig`](KO-Runtime-Helpers-D#helper-d550dc34614cab80).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveConfig`](KO-Runtime-Helpers-5#helper-5a556197256f5342): `bridge.SaveConfig()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SaveConfig() => bridge.SaveConfig();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-savehotkeys"></a>
## UO.SaveHotkeys

[Українська](UO-Topic-profiles-configuration#uo-savehotkeys) · [Русский](RU-UO-Topic-profiles-configuration#uo-savehotkeys) · [English](EN-UO-Topic-profiles-configuration#uo-savehotkeys) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-savehotkeys) · [Français](FR-UO-Topic-profiles-configuration#uo-savehotkeys) · [Italiano](IT-UO-Topic-profiles-configuration#uo-savehotkeys) · [Español](ES-UO-Topic-profiles-configuration#uo-savehotkeys) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-savehotkeys) · [日本語](JA-UO-Topic-profiles-configuration#uo-savehotkeys) · [한국어](KO-UO-Topic-profiles-configuration#uo-savehotkeys)

<a name="uo-savehotkeys-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SaveHotkeys();
```

매크로와 단축키를 저장합니다.

<a name="uo-savehotkeys-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-savehotkeys-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-savehotkeys-동작"></a>
### 동작

- SaveHotkeys는 Invoke를 통해 _world.Macros.Save를 호출합니다. 현재 프로필의 로컬 매크로 테이블이 저장됩니다.
- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

<a name="uo-savehotkeys-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-savehotkeys-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SaveHotkeys");
UO.SaveHotkeys();
```

<a name="uo-savehotkeys-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 매크로와 단축키를 저장합니다.

```csharp
UO.SaveHotkeys();
```

<a name="uo-savehotkeys-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- SaveHotkeys는 Invoke를 통해 _world.Macros.Save를 호출합니다. 현재 프로필의 로컬 매크로 테이블이 저장됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.SaveHotkeys();
    return null;
}
```

<a name="uo-savehotkeys-3-전체-도우미-기능---스크립트-클래스"></a>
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
        UO.SaveHotkeys();
        UO.LoadHotkeys();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-savehotkeys-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-savehotkeys-uosavehotkeys--uosavehotkeys"></a>
#### `UO.SaveHotkeys()` — `UO.SaveHotkeys()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-3#helper-3a60414d2527c7fc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveHotkeys`](KO-Runtime-Helpers-A#helper-a3639fbb024ad35f): `bridge.SaveHotkeys()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "savehotkeys": bridge.SaveHotkeys(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-set"></a>
## UO.Set

[Українська](UO-Topic-profiles-configuration#uo-set) · [Русский](RU-UO-Topic-profiles-configuration#uo-set) · [English](EN-UO-Topic-profiles-configuration#uo-set) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-set) · [Français](FR-UO-Topic-profiles-configuration#uo-set) · [Italiano](IT-UO-Topic-profiles-configuration#uo-set) · [Español](ES-UO-Topic-profiles-configuration#uo-set) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-set) · [日本語](JA-UO-Topic-profiles-configuration#uo-set) · [한국어](KO-UO-Topic-profiles-configuration#uo-set)

<a name="uo-set-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Set(object? name, object? value);
```

세 가지 레거시 설정 중 하나를 변경합니다.

<a name="uo-set-매개변수"></a>
### 매개변수

- `name` — 대소문자를 구분하지 않는 문자열: "finddistance", "grabdelay" 또는 "equipfordress". 알 수 없는 이름은 자동으로 무시됩니다.
- `value` - int 또는 double/0x-텍스트. 문자열 형식의 경우 TryStr2Int; 잘못된 텍스트는 오류가 아닌 0가 됩니다.

<a name="uo-set-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-set-동작"></a>
### 동작

- finddistance가 브리지를 호출합니다.SetFindDistance, Grabdelay가 브리지를 호출합니다.SetGrabDelay, 장비fordress가 상태를 할당합니다.UseEquipForDress. 이는 세 가지 개별 설정입니다. 임의의 속성에 대한 범용 설정자는 없습니다.
- 문자열 값은 먼저 fallback=0를 사용하여 TryStr2Int로 변환됩니다. 따라서 인식된 설정에 오타로 인해 0가 기록될 수 있습니다. Set 자신은 물건을 찾지 않으며, 옷도 갈아입지 않습니다.

<a name="uo-set-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-set-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Set");
UO.Set("finddistance", 10);
```

<a name="uo-set-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 세 가지 레거시 설정 중 하나를 변경합니다.

```csharp
UO.Set("finddistance", 10);
```

<a name="uo-set-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- finddistance가 브리지를 호출합니다.SetFindDistance, Grabdelay가 브리지를 호출합니다.SetGrabDelay, 장비fordress가 상태를 할당합니다.UseEquipForDress. 이는 세 가지 개별 설정입니다. 임의의 속성에 대한 범용 설정자는 없습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("grabdelay", "250");
    return null;
}
```

<a name="uo-set-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 문자열 값은 먼저 fallback=0를 사용하여 TryStr2Int로 변환됩니다. 따라서 인식된 설정에 오타로 인해 0가 기록될 수 있습니다. Set 자신은 물건을 찾지 않으며, 옷도 갈아입지 않습니다.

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
        UO.Set("equipfordress", 1);
        UO.Print(UO.FindDistance());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-set-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-set-uosetname-value--uosetstringinteger"></a>
#### `UO.Set(name, value)` — `UO.Set(String,Integer)`

**매개변수:** `name` (String), `value` (Integer/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Set`](KO-Runtime-Helpers-4#helper-4024f7cce074d2cc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindDistance`](KO-Runtime-Helpers-9#helper-9e86f2c1751a8fb7): `bridge.SetFindDistance(value)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGrabDelay`](KO-Runtime-Helpers-9#helper-99c1232bc8992938): `bridge.SetGrabDelay(value)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Set(string name, int value)

        {

            if (name.Equals("finddistance", StringComparison.OrdinalIgnoreCase))

            {

                bridge.SetFindDistance(value);

            }

            else if (name.Equals("grabdelay", StringComparison.OrdinalIgnoreCase))

            {

                bridge.SetGrabDelay(value);

            }

            else if (name.Equals("equipfordress", StringComparison.OrdinalIgnoreCase))

            {

                state.UseEquipForDress = value;

            }

        }
```

<a name="uo-set-uosetname-value--uosetstringstring"></a>
#### `UO.Set(name, value)` — `UO.Set(String,String)`

**매개변수:** `name` (String), `value` (Integer/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Set`](KO-Runtime-Helpers-A#helper-ae035b8db8f18f06).
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](KO-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(valueStr, out var value)`.
- [`InjectionScript.Runtime.InjectionApiUO.Set`](KO-Runtime-Helpers-4#helper-4024f7cce074d2cc): `Set(name, valueInt)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Set(string name, string valueStr)

        {

            int valueInt = NumberConversions.TryStr2Int(valueStr, out var value) ? value : 0;

            Set(name, valueInt);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setdefault"></a>
## UO.SetDefault

[Українська](UO-Topic-profiles-configuration#uo-setdefault) · [Русский](RU-UO-Topic-profiles-configuration#uo-setdefault) · [English](EN-UO-Topic-profiles-configuration#uo-setdefault) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-setdefault) · [Français](FR-UO-Topic-profiles-configuration#uo-setdefault) · [Italiano](IT-UO-Topic-profiles-configuration#uo-setdefault) · [Español](ES-UO-Topic-profiles-configuration#uo-setdefault) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-setdefault) · [日本語](JA-UO-Topic-profiles-configuration#uo-setdefault) · [한국어](KO-UO-Topic-profiles-configuration#uo-setdefault)

<a name="uo-setdefault-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetDefault(object? name, object? @object);
```

런타임 상태에 명명된 별칭 serial을 저장합니다.

<a name="uo-setdefault-매개변수"></a>
### 매개변수

- `name` — 별칭을 텍스트로 지정하고 사례는 개체 사전을 처리합니다.
- `object` — Arg/GetObject을 통한 직렬/별칭. 이름과 serial 순서대로 입력하세요.

<a name="uo-setdefault-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-setdefault-동작"></a>
### 동작

- ExecuteLegacyManualAlias는 state.Objects.Set(Text(0),Arg(1))를 호출합니다. 대화식 선택은 없습니다. serial의 존재는 확인되지 않았습니다.
- 이는 프로필을 재설정하거나 모든 설정을 기본값으로 변경하는 것이 아니라 개체 이름을 기록하는 것입니다. 후속 호출에서는 별칭이 다시 확인됩니다.
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.

<a name="uo-setdefault-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-setdefault-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetDefault");
UO.SetDefault("manualObject", UO.Self());
```

<a name="uo-setdefault-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 런타임 상태에 명명된 별칭 serial을 저장합니다.

```csharp
UO.SetDefault("manualObject", UO.Self());
```

<a name="uo-setdefault-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias는 state.Objects.Set(Text(0),Arg(1))를 호출합니다. 대화식 선택은 없습니다. serial의 존재는 확인되지 않았습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetDefault("manualBag", UO.Backpack());
    UO.Print(UO.GetSerial("manualBag"));
    return null;
}
```

<a name="uo-setdefault-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이는 프로필을 재설정하거나 모든 설정을 기본값으로 변경하는 것이 아니라 개체 이름을 기록하는 것입니다. 후속 호출에서는 별칭이 다시 확인됩니다.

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
            UO.SetDefault("manualTarget", id);
            UO.Print(UO.GetName("manualTarget"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setdefault-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-setdefault-uosetdefaultname-object--uosetdefaultanyany"></a>
#### `UO.SetDefault(name, object)` — `UO.SetDefault(Any,Any)`

**매개변수:** `name` (Any), `object` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-1#helper-1d212f3bf5c64e7c).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](KO-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setdefault":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-seteasyuo"></a>
## UO.SetEasyUO

[Українська](UO-Topic-profiles-configuration#uo-seteasyuo) · [Русский](RU-UO-Topic-profiles-configuration#uo-seteasyuo) · [English](EN-UO-Topic-profiles-configuration#uo-seteasyuo) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-seteasyuo) · [Français](FR-UO-Topic-profiles-configuration#uo-seteasyuo) · [Italiano](IT-UO-Topic-profiles-configuration#uo-seteasyuo) · [Español](ES-UO-Topic-profiles-configuration#uo-seteasyuo) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-seteasyuo) · [日本語](JA-UO-Topic-profiles-configuration#uo-seteasyuo) · [한국어](KO-UO-Topic-profiles-configuration#uo-seteasyuo)

<a name="uo-seteasyuo-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetEasyUO(object? number, object? value);
```

Windows 레지스트리 EasyUO에 문자열 값을 씁니다.

<a name="uo-seteasyuo-매개변수"></a>
### 매개변수

- `number` — int 값 번호, *-접두사 없이 double 형식.
- `value` — ToString을 통한 텍스트; 전송된 상태로 저장됩니다.

<a name="uo-seteasyuo-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-seteasyuo-동작"></a>
### 동작

- Windows에서는 쓰기 권한 SetValue(decimalNumber,value,RegistryValueKind.string)이 있는 HKCU\Software\EasyUO를 열거나 생성합니다. 다른 OS에서는 메시지를 표시하고 기록하지 않습니다.
- 이는 현재 사용자 레지스트리의 외부 영구 항목이며, 범위가 지정된 전역 런타임이 아니며 게임 serial도 아닙니다. 이 기능은 레지스트리 액세스 오류를 숨기지 않습니다.

<a name="uo-seteasyuo-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-seteasyuo-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetEasyUO");
UO.SetEasyUO(9001, "manual-example");
```

<a name="uo-seteasyuo-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- Windows 레지스트리 EasyUO에 문자열 값을 씁니다.

```csharp
UO.SetEasyUO(9001, "manual-example");
```

<a name="uo-seteasyuo-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Windows에서는 쓰기 권한 SetValue(decimalNumber,value,RegistryValueKind.String)이 있는 HKCU\Software\EasyUO를 열거나 생성합니다. 다른 OS에서는 메시지를 표시하고 기록하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetEasyUO(9001, "");
    return null;
}
```

<a name="uo-seteasyuo-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이는 현재 사용자 레지스트리의 외부 영구 항목이며, 범위가 지정된 전역 런타임이 아니며 게임 serial도 아닙니다. 이 기능은 레지스트리 액세스 오류를 숨기지 않습니다.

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
        UO.SetEasyUO(9001, "manual-example");
        UO.Print(UO.GetEasyUO(9001));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-seteasyuo-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-seteasyuo-uoseteasyuonumber-value--uoseteasyuoanyany"></a>
#### `UO.SetEasyUO(number, value)` — `UO.SetEasyUO(Any,Any)`

**매개변수:** `number` (Any), `value` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SetEasyUO`](KO-Runtime-Helpers-A#helper-a3c6ad4e4efe6b33).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetEasyUO`](KO-Runtime-Helpers-5#helper-52a91cc86def7a37): `bridge.SetEasyUO(NumberConversions.ToInt(number), value.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(number)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetEasyUO(InjectionValue number, InjectionValue value)

            => bridge.SetEasyUO(NumberConversions.ToInt(number), value.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setglobal"></a>
## UO.SetGlobal

[Українська](UO-Topic-profiles-configuration#uo-setglobal) · [Русский](RU-UO-Topic-profiles-configuration#uo-setglobal) · [English](EN-UO-Topic-profiles-configuration#uo-setglobal) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-setglobal) · [Français](FR-UO-Topic-profiles-configuration#uo-setglobal) · [Italiano](IT-UO-Topic-profiles-configuration#uo-setglobal) · [Español](ES-UO-Topic-profiles-configuration#uo-setglobal) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-setglobal) · [日本語](JA-UO-Topic-profiles-configuration#uo-setglobal) · [한국어](KO-UO-Topic-profiles-configuration#uo-setglobal)

<a name="uo-setglobal-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetGlobal(object? name, object? value);
void UO.SetGlobal(object? globalRegion, object? varName, object? varValue);
```

UO.GetGlobal를 통해 나중에 읽을 수 있도록 명명된 스크립트 설정을 작성합니다. 반복되는 항목은 동일한 키의 값을 대체합니다.

<a name="uo-setglobal-매개변수"></a>
### 매개변수

- `name` — 짧은 형식의 이름입니다. 대소문자가 중요합니다. "Loot"와 "loot"는 서로 다른 키입니다. 이것은 파일 경로가 아닙니다.
- `globalRegion` - GlobalRegion - 사용자 정의 영역 라벨, VarName - 내부 이름; 둘 다 문자열로 변환됩니다. 이 형식에서는 두 부분의 경우가 모두 중요하지 않습니다. 0 및 1 라벨은 유효하지만 프로필 간 공유를 활성화하지 않으며 서버 저장소를 선택하지 않습니다. 이러한 이름에는 U+001F 제어 구분 기호를 사용하지 마십시오.
- `varName` - GlobalRegion - 사용자 정의 영역 라벨, VarName - 내부 이름; 둘 다 문자열로 변환됩니다. 이 형식에서는 두 부분의 경우가 모두 중요하지 않습니다. 0 및 1 라벨은 유효하지만 프로필 간 공유를 활성화하지 않으며 서버 저장소를 선택하지 않습니다. 이러한 이름에는 U+001F 제어 구분 기호를 사용하지 마십시오.

<a name="uo-setglobal-반환값"></a>
### 반환값

void - 반환 값이 없습니다. 결과를 할당하고 true와 비교하지 않고 별도의 회선으로 호출합니다.

<a name="uo-setglobal-동작"></a>
### 동작

- 약식 형식과 영역 형식은 현재 런타임 상태에서 두 개의 독립적인 저장소입니다. SetGlobal("x", value)는 GetGlobal(0, "x")에 쓰지 않습니다. 스냅샷에는 두 저장소가 모두 포함되어 있지만 호출 자체는 파일을 저장하지 않습니다. 디스크에 쓰는 작업은 프로필 저장 메커니즘을 통해 수행됩니다. 다른 프로필은 이러한 값을 자동으로 받지 않습니다. 전역 var/변수 선언과 GList는 별도의 메커니즘입니다.
- 유지된 "N/A"(약식) 및 ""(지역 형식)은 하나의 GetGlobal가 없는 것과 구별할 수 없습니다. 설정은 부재 표시 이외의 유효한 값을 선택하거나 별도의 현재 상태 키를 생성하세요. 먼저 문자열을 확인한 후 숫자를 변환하세요.
- [UO.GetGlobal](KO-UO-Topic-profiles-configuration#uo-getglobal) · [UO.SetGlobal](KO-UO-Topic-profiles-configuration#uo-setglobal) · [UO.GListGet](KO-UO-Topic-profiles-configuration#uo-glistget)
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.

<a name="uo-setglobal-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-setglobal-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetGlobal");
UO.SetGlobal("manual.delay", 350);
```

<a name="uo-setglobal-1-setglobal---1---직접-스크립트"></a>
#### 1. SetGlobal - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- 지연: manual.delay - 이름; 350/600 - 밀리초. GetGlobal는 줄을 읽고, IsNumeric는 Val보다 먼저 확인합니다. UO.Wait는 이 스크립트만 일시 중지합니다. 이 예에서는 네트워크 속도를 변경하지 않습니다.

```csharp
UO.SetGlobal("manual.delay", 350);
UO.SetGlobal("manual.delay", 600);
var text = UO.GetGlobal("manual.delay");
if (Truth(IsNumeric(text)))
{
    await Delay(Val(text));
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

<a name="uo-setglobal-2-setglobal--2--스크립트-기능"></a>
#### 2. SetGlobal — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- 모드: 수동 및 수집 - 다른 영역 라벨; 모드 - 키. MANUAL/MODE를 읽으면 수동/모드를 찾습니다. 숨기기 모드에서만 숨기기 스킬이 발동됩니다. SetGlobal 자체는 게임에서 아무 것도 하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetGlobal("manual", "mode", "idle");
    UO.SetGlobal("gather", "mode", "hide");
    UO.SetGlobal("MANUAL", "MODE", "hide");
    if (Truth(UO.GetGlobal("manual", "mode") == "hide"))
    {
        UO.UseSkill("Hiding");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setglobal-3-setglobal---3---시나리오-수업"></a>
#### 3. SetGlobal - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- ReadDelay(이름, 대체)가 전체로 표시됩니다. 누락되었거나 숫자가 아니거나 50–5000 설정 범위를 벗어난 경우 예비 350ms를 반환합니다. 주기는 무한이 아닌 3번의 대기 시도로 제한됩니다.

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
        UO.SetGlobal("manual.delay", "invalid");
        for (int attempt = (int)(1); attempt <= 3; attempt += (int)(1))
        {
            await Delay(ReadDelay("manual.delay", 350));
        }

        return null;
    }

    dynamic ReadDelay(dynamic name, dynamic fallback)
    {
        var text = UO.GetGlobal(name);
        if (Truth(text == "N/A"))
        {
            return fallback;
        }

        if (!(Truth(IsNumeric(text))))
        {
            return fallback;
        }

        var value = Val(text);
        if (Truth(value < 50) || Truth(value > 5000))
        {
            return fallback;
        }

        return value;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setglobal-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-setglobal-uosetglobalname-value--uosetglobalstringdecimal"></a>
#### `UO.SetGlobal(name, value)` — `UO.SetGlobal(String,Decimal)`

**매개변수:** `name` (String), `value` (Decimal/Integer/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.State.Globals.SetGlobal`](KO-Runtime-Helpers-9#helper-98cdec48a161e9fc).
- [`InjectionScript.Runtime.State.Globals.SetGlobal`](KO-Runtime-Helpers-E#helper-e96b85587a5d39f9): `SetGlobal(name, value.ToString())`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetGlobal(string name, double value) => SetGlobal(name, value.ToString());
```

<a name="uo-setglobal-uosetglobalname-value--uosetglobalstringinteger"></a>
#### `UO.SetGlobal(name, value)` — `UO.SetGlobal(String,Integer)`

**매개변수:** `name` (String), `value` (Decimal/Integer/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.State.Globals.SetGlobal`](KO-Runtime-Helpers-8#helper-8e4e8203568b126e).
- [`InjectionScript.Runtime.State.Globals.SetGlobal`](KO-Runtime-Helpers-E#helper-e96b85587a5d39f9): `SetGlobal(name, value.ToString())`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetGlobal(string name, int value) => SetGlobal(name, value.ToString());
```

<a name="uo-setglobal-uosetglobalname-value--uosetglobalstringstring"></a>
#### `UO.SetGlobal(name, value)` — `UO.SetGlobal(String,String)`

**매개변수:** `name` (String), `value` (Decimal/Integer/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.State.Globals.SetGlobal`](KO-Runtime-Helpers-E#helper-e96b85587a5d39f9).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetGlobal(string name, string value)
        {
            lock (globalsLock)
                globals[name] = value;
        }
```

<a name="uo-setglobal-uosetglobalglobalregion-varname-varvalue--uosetglobalanyanyany"></a>
#### `UO.SetGlobal(globalRegion, varName, varValue)` — `UO.SetGlobal(Any,Any,Any)`

**매개변수:** `globalRegion` (Any), `varName` (Any), `varValue` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-fdb48d3c8e2796ee).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setglobal":

                    state.GlobalVariables[Text(0) + "\u001F" + Text(1)] = Text(2);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setmulpath"></a>
## UO.SetMulPath

[Українська](UO-Topic-profiles-configuration#uo-setmulpath) · [Русский](RU-UO-Topic-profiles-configuration#uo-setmulpath) · [English](EN-UO-Topic-profiles-configuration#uo-setmulpath) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-setmulpath) · [Français](FR-UO-Topic-profiles-configuration#uo-setmulpath) · [Italiano](IT-UO-Topic-profiles-configuration#uo-setmulpath) · [Español](ES-UO-Topic-profiles-configuration#uo-setmulpath) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-setmulpath) · [日本語](JA-UO-Topic-profiles-configuration#uo-setmulpath) · [한국어](KO-UO-Topic-profiles-configuration#uo-setmulpath)

<a name="uo-setmulpath-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetMulPath(object? pathValue);
```

런타임에 경로 문자열 mulPath을 저장합니다.

<a name="uo-setmulpath-매개변수"></a>
### 매개변수

- `pathValue` — ToString을 통한 텍스트; 전송된 상태로 저장됩니다.

<a name="uo-setmulpath-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-setmulpath-동작"></a>
### 동작

- mulPath = ToString 또는 빈 문자열을 할당합니다. 파일이 열리지 않고 지도 데이터가 다시 로드되지 않으며 이 기능으로 경로 가용성을 확인하지 않습니다.
- 이는 현재 런타임의 호환성 저장소입니다. 프로젝트 비공개 mulPath/showZ에는 소비자가 없습니다. 변경 사항은 자산을 다시 로드하거나 높이 표시를 변경하지 않습니다.

<a name="uo-setmulpath-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-setmulpath-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetMulPath");
UO.SetMulPath("C:\\Ultima Online");
```

<a name="uo-setmulpath-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 런타임에 경로 문자열 mulPath을 저장합니다.

```csharp
UO.SetMulPath("C:\\Ultima Online");
```

<a name="uo-setmulpath-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- mulPath = ToString 또는 빈 문자열을 할당합니다. 파일이 열리지 않고 지도 데이터가 다시 로드되지 않으며 이 기능으로 경로 가용성을 확인하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetMulPath("");
    return null;
}
```

<a name="uo-setmulpath-3-전체-도우미-기능---스크립트-클래스"></a>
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
        ApplyValue("C:\\Ultima Online");
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetMulPath(value);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setmulpath-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-setmulpath-uosetmulpathpathvalue--uosetmulpathany"></a>
#### `UO.SetMulPath(pathValue)` — `UO.SetMulPath(Any)`

**매개변수:** `pathValue` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SetMulPath`](KO-Runtime-Helpers-4#helper-4dc7a96757270342).
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `pathValue.ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetMulPath(InjectionValue pathValue) => mulPath = pathValue.ToString() ?? string.Empty;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
