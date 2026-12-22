# UO 명령 17

<a name="entry-api-uo-int"></a>

[Українська](UO-Commands-19#entry-api-uo-int) · [Русский](RU-UO-Commands-19#entry-api-uo-int) · [English](EN-UO-Commands-15#entry-api-uo-int) · [Deutsch](DE-UO-Commands-16#entry-api-uo-int) · [Français](FR-UO-Commands-16#entry-api-uo-int) · [Italiano](IT-UO-Commands-16#entry-api-uo-int) · [Español](ES-UO-Commands-16#entry-api-uo-int) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-int) · [日本語](JA-UO-Commands-17#entry-api-uo-int) · [한국어](KO-UO-Commands-17#entry-api-uo-int)

<a name="entry-api-uo-int-uoint"></a>
## UO.Int

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-int-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Int();
```

캐릭터의 현재 지능(Intelligence, INT)을 읽어옵니다.

<a name="entry-api-uo-int-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-int-반환값"></a>
### 반환값

int — 클라이언트 모델의 현재 통계 포인트, 0..65535; 백분율, ID, 스킬, 잠금 모드 또는 bool가 아닙니다. 0는 누락/삭제된 문자 또는 접근할 수 없는 객체를 의미하기도 합니다. == true가 아닌 수치 요구 사항과 비교하십시오. 이는 스텟 한도나 수정 없이 보장된 기본 값이 아닙니다.

<a name="entry-api-uo-int-동작"></a>
### 동작

- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- Player를 읽습니다.Intelligence Player가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 존재하는 죽은 캐릭터는 제거된 개체가 아닙니다. 스텟은 HP, 마나, 체력으로 계산되지 않습니다.
- GetStr/GetInt/GetDex ObjID를 수락합니다. PlayerMobile 데이터는 self에서만 사용할 수 있습니다. 다른 serial - 0의 경우, 로드된 mobile의 경우에도 마찬가지입니다. 다른 사람의 특성은 대체되거나 추측되지 않습니다.
- Invoke는 스크립트로 대기를 취소하는 기능을 통해 게임 스트림에서 읽기를 수행합니다. 상태를 쿼리하지 않으며, 대상을 열지 않으며, 패킷을 보내지 않으며, 특성을 변경하지 않으며 지연을 추가하지 않습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.
- C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요. `UO.Int()`, `UO.Intelligence()`, `UO.GetInt()`, `UO.GetIntelligence()`.

<a name="entry-api-uo-int-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-int-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Int();
UO.Print("Int: " + Convert.ToString(result));
```

<a name="entry-api-uo-int-1-포인트-읽기-및-표시---직접-스크립트"></a>
#### 1. 포인트 읽기 및 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- value는 숫자 결과를 저장합니다. 변환합니다.ToString 잡지용으로 포맷합니다. 논쟁이나 캐릭터 행동이 없습니다.

```csharp
var value = UO.Int();
UO.Print("Intelligence: " + Convert.ToString(value));
```

<a name="entry-api-uo-int-2-두-이미지-비교---스크립트-기능"></a>
#### 2. 두 이미지 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 별도의 1000 ms 전후; UO.Wait 예시에 추가되었습니다. Change=after-before는 양수, 0 또는 음수일 수 있습니다. 그 자체로는 모든 중간 업데이트와 월드 종료를 구분하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Int();
    await Delay(1000);
    var after = UO.Int();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-int-3-완전한-요구사항-검증-기능---스크립트-클래스"></a>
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

        var value = UO.Int();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-int-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-int-uoint--uoint"></a>
#### `UO.Int()` — `UO.Int()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-E#helper-ea8e5b28b58951f3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](KO-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "int": return new InjectionValue(bridge.Intelligence);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-int2hex"></a>

[Українська](UO-Commands-19#entry-api-uo-int2hex) · [Русский](RU-UO-Commands-19#entry-api-uo-int2hex) · [English](EN-UO-Commands-15#entry-api-uo-int2hex) · [Deutsch](DE-UO-Commands-16#entry-api-uo-int2hex) · [Français](FR-UO-Commands-17#entry-api-uo-int2hex) · [Italiano](IT-UO-Commands-16#entry-api-uo-int2hex) · [Español](ES-UO-Commands-16#entry-api-uo-int2hex) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-int2hex) · [日本語](JA-UO-Commands-17#entry-api-uo-int2hex) · [한국어](KO-UO-Commands-17#entry-api-uo-int2hex)

<a name="entry-api-uo-int2hex-uoint2hex"></a>
## UO.Int2Hex

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-int2hex-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.Int2Hex(object? value);
```

int 형식을 16진수 serial 문자열로 지정합니다.

<a name="entry-api-uo-int2hex-매개변수"></a>
### 매개변수

- `value` - int 또는 숫자/16진수 텍스트; double는 오버플로 검사를 통해 0으로 잘립니다. 개체 별칭을 찾을 수 없습니다.

<a name="entry-api-uo-int2hex-반환값"></a>
### 반환값

string "0xXXXXXXXX": 8자리 16진수, 모두 32 비트 int. 음수 값은 2의 보수로 표시됩니다.

<a name="entry-api-uo-int2hex-동작"></a>
### 동작

- NumberConversions.ToInt가 변환을 수행한 다음 ToHex가 X8 형식을 사용합니다. 예를 들어 -1는 "0xFFFFFFFF"를 제공합니다. 잘못된 숫자 텍스트로 인해 오류가 발생합니다. 이것은 serial의 존재 여부를 테스트하는 것이 아닙니다.
- 숫자를 표현하려면 변환만으로 충분합니다. 물체의 존재 여부는 UO.Exists로 별도로 확인됩니다.

<a name="entry-api-uo-int2hex-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-int2hex-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Int2Hex(1073746484);
UO.Print("Int2Hex: " + Convert.ToString(result));
```

<a name="entry-api-uo-int2hex-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- int 형식을 16진수 serial 문자열로 지정합니다.

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

<a name="entry-api-uo-int2hex-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- NumberConversions.ToInt가 변환을 수행한 다음 ToHex가 X8 형식을 사용합니다. 예를 들어 -1는 "0xFFFFFFFF"를 제공합니다. 잘못된 숫자 텍스트로 인해 오류가 발생합니다. 이것은 serial의 존재 여부를 테스트하는 것이 아닙니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Int2Hex(-1));
    return null;
}
```

<a name="entry-api-uo-int2hex-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 숫자를 표현하려면 변환만으로 충분합니다. 물체의 존재 여부는 UO.Exists로 별도로 확인됩니다.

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
        var encoded = UO.Int2Hex(255);
        UO.Print(encoded);
        UO.Print(UO.Hex2Int(encoded));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-int2hex-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-int2hex-uoint2hexvalue--uoint2hexany"></a>
#### `UO.Int2Hex(value)` — `UO.Int2Hex(Any)`

**매개변수:** `value` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Int2Hex`](KO-Runtime-Helpers-1#helper-19f8a4eace7437b6).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](KO-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(NumberConversions.ToInt(value))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string Int2Hex(InjectionValue value) => NumberConversions.ToHex(NumberConversions.ToInt(value));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-intelligence"></a>

[Українська](UO-Commands-19#entry-api-uo-intelligence) · [Русский](RU-UO-Commands-19#entry-api-uo-intelligence) · [English](EN-UO-Commands-15#entry-api-uo-intelligence) · [Deutsch](DE-UO-Commands-16#entry-api-uo-intelligence) · [Français](FR-UO-Commands-17#entry-api-uo-intelligence) · [Italiano](IT-UO-Commands-16#entry-api-uo-intelligence) · [Español](ES-UO-Commands-16#entry-api-uo-intelligence) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-intelligence) · [日本語](JA-UO-Commands-18#entry-api-uo-intelligence) · [한국어](KO-UO-Commands-17#entry-api-uo-intelligence)

<a name="entry-api-uo-intelligence-uointelligence"></a>
## UO.Intelligence

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-intelligence-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Intelligence();
```

캐릭터의 현재 지능(Intelligence, INT)을 읽어옵니다.

<a name="entry-api-uo-intelligence-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-intelligence-반환값"></a>
### 반환값

int — 클라이언트 모델의 현재 통계 포인트, 0..65535; 백분율, ID, 스킬, 잠금 모드 또는 bool가 아닙니다. 0는 누락/삭제된 문자 또는 접근할 수 없는 객체를 의미하기도 합니다. == true가 아닌 수치 요구 사항과 비교하십시오. 이는 스텟 한도나 수정 없이 보장된 기본 값이 아닙니다.

<a name="entry-api-uo-intelligence-동작"></a>
### 동작

- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- Player를 읽습니다.Intelligence Player가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 존재하는 죽은 캐릭터는 제거된 개체가 아닙니다. 스텟은 HP, 마나, 체력으로 계산되지 않습니다.
- GetStr/GetInt/GetDex ObjID를 수락합니다. PlayerMobile 데이터는 self에서만 사용할 수 있습니다. 다른 serial - 0의 경우, 로드된 mobile의 경우에도 마찬가지입니다. 다른 사람의 특성은 대체되거나 추측되지 않습니다.
- Invoke는 스크립트로 대기를 취소하는 기능을 통해 게임 스트림에서 읽기를 수행합니다. 상태를 쿼리하지 않으며, 대상을 열지 않으며, 패킷을 보내지 않으며, 특성을 변경하지 않으며 지연을 추가하지 않습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.
- C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요. `UO.Int()`, `UO.Intelligence()`, `UO.GetInt()`, `UO.GetIntelligence()`.

<a name="entry-api-uo-intelligence-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-intelligence-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Intelligence();
UO.Print("Intelligence: " + Convert.ToString(result));
```

<a name="entry-api-uo-intelligence-1-포인트-읽기-및-표시---직접-스크립트"></a>
#### 1. 포인트 읽기 및 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- value는 숫자 결과를 저장합니다. 변환합니다.ToString 잡지용으로 포맷합니다. 논쟁이나 캐릭터 행동이 없습니다.

```csharp
var value = UO.Intelligence();
UO.Print("Intelligence: " + Convert.ToString(value));
```

<a name="entry-api-uo-intelligence-2-두-이미지-비교---스크립트-기능"></a>
#### 2. 두 이미지 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 별도의 1000 ms 전후; UO.Wait 예시에 추가되었습니다. Change=after-before는 양수, 0 또는 음수일 수 있습니다. 그 자체로는 모든 중간 업데이트와 월드 종료를 구분하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Intelligence();
    await Delay(1000);
    var after = UO.Intelligence();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-intelligence-3-완전한-요구사항-검증-기능---스크립트-클래스"></a>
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

        var value = UO.Intelligence();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-intelligence-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-intelligence-uointelligence--uointelligence"></a>
#### `UO.Intelligence()` — `UO.Intelligence()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Intelligence]`](KO-Runtime-Helpers-5#helper-5302cdcf012ea22f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](KO-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.Intelligence
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-invitetoparty"></a>

[Українська](UO-Commands-19#entry-api-uo-invitetoparty) · [Русский](RU-UO-Commands-20#entry-api-uo-invitetoparty) · [English](EN-UO-Commands-15#entry-api-uo-invitetoparty) · [Deutsch](DE-UO-Commands-16#entry-api-uo-invitetoparty) · [Français](FR-UO-Commands-17#entry-api-uo-invitetoparty) · [Italiano](IT-UO-Commands-16#entry-api-uo-invitetoparty) · [Español](ES-UO-Commands-16#entry-api-uo-invitetoparty) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-invitetoparty) · [日本語](JA-UO-Commands-18#entry-api-uo-invitetoparty) · [한국어](KO-UO-Commands-17#entry-api-uo-invitetoparty)

<a name="entry-api-uo-invitetoparty-uoinvitetoparty"></a>
## UO.InviteToParty

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-invitetoparty-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.InviteToParty(object? objID);
```

그룹에 가입할 캐릭터의 초대를 요청합니다.

<a name="entry-api-uo-invitetoparty-매개변수"></a>
### 매개변수

- `objID` — 직렬/ID 개체: int, 숫자/16진수 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.

<a name="entry-api-uo-invitetoparty-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-invitetoparty-동작"></a>
### 동작

- PartyInvite는 serial를 _manager.QueueTarget에 넣은 다음 RequestPartyInviteByTarget를 호출합니다. 먼저 대상의 대기열이 준비된 다음 초대 요청이 전송됩니다.
- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

<a name="entry-api-uo-invitetoparty-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-invitetoparty-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.InviteToParty");
UO.InviteToParty(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-invitetoparty-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 그룹에 가입할 캐릭터의 초대를 요청합니다.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.InviteToParty(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-invitetoparty-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- PartyInvite는 serial를 _manager.QueueTarget에 넣은 다음 RequestPartyInviteByTarget를 호출합니다. 먼저 대상의 대기열이 준비된 다음 초대 요청이 전송됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.InviteToParty(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-invitetoparty-3-전체-도우미-기능---스크립트-클래스"></a>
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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.InviteToParty(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-invitetoparty-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-invitetoparty-uoinvitetopartyobjid--uoinvitetopartyany"></a>
#### `UO.InviteToParty(objID)` — `UO.InviteToParty(Any)`

**매개변수:** `objID` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-5#helper-5f7c0c873d001ef9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyInvite`](KO-Runtime-Helpers-E#helper-e1e5a090ee2ceb80): `bridge.PartyInvite(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "invitetoparty": bridge.PartyInvite(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isactivespellability"></a>

[Українська](UO-Commands-19#entry-api-uo-isactivespellability) · [Русский](RU-UO-Commands-20#entry-api-uo-isactivespellability) · [English](EN-UO-Commands-15#entry-api-uo-isactivespellability) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isactivespellability) · [Français](FR-UO-Commands-17#entry-api-uo-isactivespellability) · [Italiano](IT-UO-Commands-16#entry-api-uo-isactivespellability) · [Español](ES-UO-Commands-16#entry-api-uo-isactivespellability) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isactivespellability) · [日本語](JA-UO-Commands-18#entry-api-uo-isactivespellability) · [한국어](KO-UO-Commands-17#entry-api-uo-isactivespellability)

<a name="entry-api-uo-isactivespellability-uoisactivespellability"></a>
## UO.IsActiveSpellAbility

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-isactivespellability-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.IsActiveSpellAbility(object? spellName);
```

서버가 선택한 능력/주문의 활성 상태를 보고했는지 확인합니다. 채널링 능력을 다시 활성화하기 전에 유용합니다. 아무 것도 켜지지 않으며, 대상을 시전하거나 선택하지도 않습니다.

<a name="entry-api-uo-isactivespellability-매개변수"></a>
### 매개변수

- `spellName` - 유일한 필수 매개변수: 철자 카탈로그의 영어 이름 또는 전체 ID. 예를 들어, "Confidence"와 402는 동일한 Bushido 주문을 나타냅니다. 대소문자는 중요하지 않습니다. 이름의 밑줄은 공백으로 대체됩니다. 수직선도 인식됩니다. ID 캐릭터, type 아이템, 스킬번호를 넘기지 마세요.

<a name="entry-api-uo-isactivespellability-반환값"></a>
### 반환값

int: 1 - 서버가 이 ID의 활성 상태를 보고했습니다. 0 - 현재는 그러한 활성 상태가 없습니다. C#에서 숫자 결과를 확인합니다: if (UO.IsActiveSpellAbility(402) != 0) { ... }. 이는 마지막 시전 횟수, 시간, 결과가 아닌 논리적 기호입니다. 알 수 없는 이름, ID 외부 1…65535 및 결과 상태도 0를 제공하지 않습니다.

<a name="entry-api-uo-isactivespellability-동작"></a>
### 동작

- 목록은 서버 패키지 0xBF/0x25를 업데이트합니다. 활성화하면 ID가 추가되고, 비활성화하면 제거됩니다. 그래픽 창이나 화면의 맞춤법 버튼 없이 작동합니다. 창을 닫으면 상태가 저장됩니다. 연결을 끊으면 연결이 지워집니다. 0라고 대답한다고 해서 캐릭터가 주문을 시전할 수 없다는 것을 증명하는 것은 아닙니다. 서버는 이 상태를 보내야 합니다. 이는 모든 버프에 대한 보편적인 검사가 아닙니다. 즉시 치유/귀환의 경우 이러한 예시는 시전 성공을 확인하지 않습니다. 주문의 지속 시간, 남은 마나, 가용성 및 성공 여부는 이 명령에 의해 결정되지 않습니다.

<a name="entry-api-uo-isactivespellability-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-isactivespellability-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.IsActiveSpellAbility(402);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-isactivespellability-1-id를-사용하여-상태-확인---직접-스크립트"></a>
#### 1. ID를 사용하여 상태 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 402 - ID 자신감. 활성 변수에는 1 또는 0가 포함됩니다. 여기서 true은 1와 동일합니다. 메시지는 캐스트 시도의 결과가 아니라 수신된 상태를 설명합니다.

```csharp
var active = UO.IsActiveSpellAbility(402);
if (Truth(Truth(active) == true))
{
    UO.Print("Confidence is active");
}
else
{
    UO.Print("No active Confidence state received");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isactivespellability-2-액티브-능력을-반복하지-마십시오---스크립트-기능"></a>
#### 2. 액티브 능력을 반복하지 마십시오 - 스크립트 기능

**매개변수와 실행 흐름:**

- "신뢰" - 동일 ID 402. Cast 이름만 허용됩니다. 활성 상태가 없으면 요청이 한 번 전송됩니다. 서버에서의 성공을 보장하지는 않습니다. 빠른 루프에서 이 코드 조각을 실행하지 마세요. 서버 응답이 지연될 수 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsActiveSpellAbility("Confidence") == 0))
    {
        UO.Cast("Confidence");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isactivespellability-3-제한이-있는-승인-대기-중---스크립트-클래스"></a>
#### 3. 제한이 있는 승인 대기 중 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 철자 - 이름 또는 ID; 예상 — true 켜기, false 끄기; timeoutMs — 대기 제한(밀리초). Main은 25ms마다 확인하여 500ms까지 기다리며 아무것도 전송하지 않습니다. 이 함수는 일치하는 항목이 있으면 true를 반환하고, 그렇지 않으면 false를 반환합니다. 이는 지방정부의 제한된 기대일 뿐, 변경 이유를 입증하는 것은 아닙니다. 스크립트가 일시 중지되거나 로드 중인 경우 실제 시간이 늘어날 수 있습니다.

<a name="entry-api-uo-isactivespellability-주문--주문"></a>
### 주문 / 주문

[주문/주문](KO-Spell-Catalog)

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
        if (Truth(WaitAbilityState("Confidence", true, 500)))
        {
            UO.Print("Active state received");
        }
        else
        {
            UO.Print("No active state before timeout");
        }

        return null;
    }

    dynamic WaitAbilityState(dynamic spell, dynamic expected, dynamic timeoutMs)
    {
        var elapsed = 0;
        while (Truth(elapsed < timeoutMs))
        {
            if (Truth((UO.IsActiveSpellAbility(spell) == 1) == expected))
            {
                return true;
            }

            UO.Wait(25);
            elapsed = elapsed + 25;
        }

        return Truth((UO.IsActiveSpellAbility(spell) == 1) == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isactivespellability-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-isactivespellability-uoisactivespellabilityspellname--uoisactivespellabilityany"></a>
#### `UO.IsActiveSpellAbility(spellName)` — `UO.IsActiveSpellAbility(Any)`

**매개변수:** `spellName` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-A#helper-a0ef094f08888bdb).
- [`InjectionScript.Runtime.InjectionApiUO.ConvertSpellName`](KO-Runtime-Helpers-7#helper-7443d91d56d78e93): `ConvertSpellName(Text(0).Replace('_', ' '))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsActiveSpell`](KO-Runtime-Helpers-4#helper-44f3cc04fa63cc80): `bridge.IsActiveSpell(spellId.Value)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "isactivespellability":

                {

                    int? spellId = arguments[0].Kind == InjectionValueKind.String

                        ? ConvertSpellName(Text(0).Replace('_', ' '))

                        : (int?)Arg(0);

                    return new InjectionValue(spellId.HasValue ? bridge.IsActiveSpell(spellId.Value) : 0);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isalive"></a>

[Українська](UO-Commands-19#entry-api-uo-isalive) · [Русский](RU-UO-Commands-20#entry-api-uo-isalive) · [English](EN-UO-Commands-15#entry-api-uo-isalive) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isalive) · [Français](FR-UO-Commands-17#entry-api-uo-isalive) · [Italiano](IT-UO-Commands-16#entry-api-uo-isalive) · [Español](ES-UO-Commands-16#entry-api-uo-isalive) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isalive) · [日本語](JA-UO-Commands-18#entry-api-uo-isalive) · [한국어](KO-UO-Commands-17#entry-api-uo-isalive)

<a name="entry-api-uo-isalive-uoisalive"></a>
## UO.IsAlive

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-isalive-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsAlive();
int UO.IsAlive(object? value);
```

사망 흔적이 없는 물체의 존재 여부를 확인합니다.

<a name="entry-api-uo-isalive-매개변수"></a>
### 매개변수

- `value` — 표시된 형식의 선택적 개체: serial 숫자/16진수 문자열, self, lasttarget 또는 등록된 이름 AddObject. 이것은 type가 아닙니다. 논쟁 없이 self을 읽으세요. 일부 형식의 알 수 없는 텍스트로 인해 변환 오류가 발생합니다. 전화하기 전에 이름을 확인하세요.

<a name="entry-api-uo-isalive-반환값"></a>
### 반환값

숫자 플래그 int: 1(조건 충족), 0(조건 충족되지 않음). 이것은 숫자 플래그입니다: C#에서 결과를 확인하세요!= 0 또는 결과 == 0. int와 true/false 및 if(결과)를 직접 비교하는 것은 허용되지 않습니다. 1 - 양성 serial이 존재하며 죽은 것으로 표시되지 않습니다. 유명한 항목은 1도 제공합니다. 이는 mobile 필터가 아닙니다. 죽었거나 없어진 객체는 0을 제공합니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-isalive-동작"></a>
### 동작

- 로컬 모델을 읽습니다. 대상을 열지 않고, 상태를 요청하지 않으며, 플래그를 변경하지 않으며, 패킷을 보내지 않습니다. 삭제된 개체는 해당 항목이 사전에서 삭제되기 전에도 누락된 것으로 간주됩니다.
- 결과는 별도의 독서입니다. Exists와 다음 도전 사이에 세상이 바뀔 수도 있습니다. 여러 쿼리는 원자성 스냅샷을 형성하지 않습니다.

<a name="entry-api-uo-isalive-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-isalive-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsAlive();
UO.Print("IsAlive: " + Convert.ToString(result));
```

<a name="entry-api-uo-isalive-1-자신의-상태를-확인하세요---직접-스크립트"></a>
#### 1. 자신의 상태를 확인하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 빈 괄호는 self로 읽습니다. active는 결과를 한 번 저장합니다. true 및 false는 두 개의 분기를 정의합니다. Print 예시 메시지만 표시됩니다.

```csharp
var active = UO.IsAlive();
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

<a name="entry-api-uo-isalive-2-선택한-개체-및-전체-기능-readstate---스크립트-기능"></a>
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
    return UO.IsAlive(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isalive-3-05초-만에-변경-사항-확인---스크립트-클래스"></a>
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
        var before = UO.IsAlive();
        await Delay(500);
        var after = UO.IsAlive();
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
<a name="entry-api-uo-isalive-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-isalive-uoisalive--uoisalive"></a>
#### `UO.IsAlive()` — `UO.IsAlive()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsAlive]`](KO-Runtime-Helpers-B#helper-ba55d768f289fa3b).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-D#helper-d27c0376e06b53de).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](KO-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](KO-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-isalive-uoisalivevalue--uoisaliveany"></a>
#### `UO.IsAlive(value)` — `UO.IsAlive(Any)`

**매개변수:** `value` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsAlive]`](KO-Runtime-Helpers-B#helper-ba55d768f289fa3b).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-F#helper-f87b1785b761fc95).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](KO-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](KO-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-iscontainer"></a>

[Українська](UO-Commands-20#entry-api-uo-iscontainer) · [Русский](RU-UO-Commands-20#entry-api-uo-iscontainer) · [English](EN-UO-Commands-15#entry-api-uo-iscontainer) · [Deutsch](DE-UO-Commands-16#entry-api-uo-iscontainer) · [Français](FR-UO-Commands-17#entry-api-uo-iscontainer) · [Italiano](IT-UO-Commands-16#entry-api-uo-iscontainer) · [Español](ES-UO-Commands-16#entry-api-uo-iscontainer) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-iscontainer) · [日本語](JA-UO-Commands-18#entry-api-uo-iscontainer) · [한국어](KO-UO-Commands-17#entry-api-uo-iscontainer)

<a name="entry-api-uo-iscontainer-uoiscontainer"></a>
## UO.IsContainer

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-iscontainer-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsContainer(object? objID);
```

로드된 항목의 그래픽 유형 타일데이터에서 컨테이너 플래그를 확인합니다.

<a name="entry-api-uo-iscontainer-매개변수"></a>
### 매개변수

- `objID` — 특정 개체의 필수 serial/ID: int, 16진수 문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type이 아닙니다. 지정되지 않은 이름은 0로 해석됩니다. 이 명령은 새 대상을 열지 않습니다.

<a name="entry-api-uo-iscontainer-반환값"></a>
### 반환값

int 1 - 알려진 항목의 graphic 데이터에 컨테이너 속성이 있습니다. int 0 - 해당 기호가 없으며 개체는 mobile이며 알 수 없거나 삭제되었습니다. 이는 용기에 담긴 물건의 개수도 아니고, 열린 검프의 표시도 아니며, 내용물에 대한 접근 확인도 아닙니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-iscontainer-동작"></a>
### 동작

- 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동할 필요도 없습니다.
- 결과는 읽는 순간을 가리킨다. UO.Wait 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.

<a name="entry-api-uo-iscontainer-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-iscontainer-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsContainer(UO.GetSerial("lastobject"));
UO.Print("IsContainer: " + Convert.ToString(result));
```

<a name="entry-api-uo-iscontainer-1-마지막으로-사용한-항목-확인---직접-스크립트"></a>
#### 1. 마지막으로 사용한 항목 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 항목은 개체 type가 아니라 개체 lastobject의 serial입니다.
- 이 명령은 컨테이너 속성만 읽고 열지는 않습니다.

```csharp
var item = UO.GetSerial("lastobject");
if (Truth(UO.IsContainer(item)))
{
    UO.Print("Known container: " + item);
}
else
{
    UO.Print("Not a known container");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-iscontainer-2-검색-전-컨테이너-선택---스크립트-기능"></a>
#### 2. 검색 전 컨테이너 선택 - 스크립트 기능

**매개변수와 실행 흐름:**

- 가방은 사전에 선택해야 하며, 내용물을 고객에게 알려야 합니다.
- FindType는 type 골드, hue 및 serial 컨테이너를 받습니다. 빈 결과는 서버 컨테이너가 비어 있음을 증명하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bag = UO.GetSerial("lasttarget");
    if (Truth(UO.IsContainer(bag)))
    {
        var found = UO.FindType(0x0EED, -1, bag);
        UO.Print("Known gold item: " + found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-iscontainer-3-유무-및-분류-별도-확인---시나리오-등급"></a>
#### 3. 유무 및 분류 별도 확인 - 시나리오 등급

**매개변수와 실행 흐름:**

- Exists과 IsContainer는 동일한 serial에 대한 다른 질문에 답합니다.
- 타일 ​​데이터가 적합하지 않거나 아직 사용할 수 없는 경우 분류가 예상과 다를 수 있습니다. 가슴 권리를 확인하는 데 사용하지 마십시오.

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
        var bag = UO.GetSerial("backpack");
        var exists = UO.Exists(bag);
        var container = UO.IsContainer(bag);
        UO.Print("Loaded: " + Convert.ToString(exists));
        UO.Print("Container flag: " + Convert.ToString(container));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-iscontainer-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-iscontainer-uoiscontainerobjid--uoiscontainerany"></a>
#### `UO.IsContainer(objID)` — `UO.IsContainer(Any)`

**매개변수:** `objID` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-f9cab30a51909ffd).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsContainer`](KO-Runtime-Helpers-8#helper-88b67d2b832dbfba): `bridge.IsContainer(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "iscontainer": return new InjectionValue(bridge.IsContainer(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isdead"></a>

[Українська](UO-Commands-20#entry-api-uo-isdead) · [Русский](RU-UO-Commands-20#entry-api-uo-isdead) · [English](EN-UO-Commands-15#entry-api-uo-isdead) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isdead) · [Français](FR-UO-Commands-17#entry-api-uo-isdead) · [Italiano](IT-UO-Commands-16#entry-api-uo-isdead) · [Español](ES-UO-Commands-16#entry-api-uo-isdead) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isdead) · [日本語](JA-UO-Commands-18#entry-api-uo-isdead) · [한국어](KO-UO-Commands-17#entry-api-uo-isdead)

<a name="entry-api-uo-isdead-uoisdead"></a>
## UO.IsDead

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-isdead-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsDead();
dynamic UO.IsDead(object? objID);
```

캐릭터 사망을 확인합니다.

<a name="entry-api-uo-isdead-매개변수"></a>
### 매개변수

- `objID` — 표시된 형식의 선택적 개체: serial 숫자/16진수 문자열, self, lasttarget 또는 등록된 이름 AddObject. 이것은 type가 아닙니다. 논쟁 없이 self을 읽으세요. 일부 형식의 알 수 없는 텍스트로 인해 변환 오류가 발생합니다. 전화하기 전에 이름을 확인하세요.

<a name="entry-api-uo-isdead-반환값"></a>
### 반환값

숫자 플래그 int: 1(조건 충족), 0(조건 충족 안 됨). 이것은 숫자 플래그입니다: C#에서 결과를 확인하세요!= 0 또는 결과 == 0. int와 true/false 및 if(결과)를 직접 비교하는 것은 허용되지 않습니다. 1 - mobile에는 IsDead이 있고, 0에는 부호가 없거나 mobile가 없습니다. HP=0 그 자체가 죽음을 의미하는 것은 아닙니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-isdead-동작"></a>
### 동작

- 로컬 모델을 읽습니다. 대상을 열지 않고, 상태를 요청하지 않으며, 플래그를 변경하지 않으며, 패킷을 보내지 않습니다. 삭제된 개체는 해당 항목이 사전에서 삭제되기 전에도 누락된 것으로 간주됩니다.
- 결과는 별도의 독서입니다. Exists와 다음 도전 사이에 세상이 바뀔 수도 있습니다. 여러 쿼리는 원자성 스냅샷을 형성하지 않습니다.

<a name="entry-api-uo-isdead-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-isdead-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsDead();
UO.Print("IsDead: " + Convert.ToString(result));
```

<a name="entry-api-uo-isdead-1-자신의-상태를-확인하세요---직접-스크립트"></a>
#### 1. 자신의 상태를 확인하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 빈 괄호는 self로 읽습니다. active는 결과를 한 번 저장합니다. true 및 false는 두 개의 분기를 정의합니다. Print 예시 메시지만 표시됩니다.

```csharp
var active = UO.IsDead();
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

<a name="entry-api-uo-isdead-2-선택한-개체-및-전체-기능-readstate---스크립트-기능"></a>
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
    return UO.IsDead(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isdead-3-05초-만에-변경-사항-확인---스크립트-클래스"></a>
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
        var before = UO.IsDead();
        await Delay(500);
        var after = UO.IsDead();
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
<a name="entry-api-uo-isdead-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-isdead-uoisdead--uoisdead"></a>
#### `UO.IsDead()` — `UO.IsDead()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsDead]`](KO-Runtime-Helpers-9#helper-96941adfa07041f7).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-D#helper-ded22418210aa33d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
IsDeadState
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-isdead-uoisdeadobjid--uoisdeadany"></a>
#### `UO.IsDead(objID)` — `UO.IsDead(Any)`

**매개변수:** `objID` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-A#helper-a5b0db07c0e3ce69).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsDead`](KO-Runtime-Helpers-C#helper-cb32827cbd39bb26): `bridge.IsDead(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](KO-Runtime-Helpers-C#helper-c9210c4308db32c5): `bridge.Dead()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "isdead": return new InjectionValue(arguments.Length > 0 ? bridge.IsDead(Arg(0)) : bridge.Dead());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isfemale"></a>

[Українська](UO-Commands-20#entry-api-uo-isfemale) · [Русский](RU-UO-Commands-20#entry-api-uo-isfemale) · [English](EN-UO-Commands-15#entry-api-uo-isfemale) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isfemale) · [Français](FR-UO-Commands-17#entry-api-uo-isfemale) · [Italiano](IT-UO-Commands-16#entry-api-uo-isfemale) · [Español](ES-UO-Commands-16#entry-api-uo-isfemale) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isfemale) · [日本語](JA-UO-Commands-18#entry-api-uo-isfemale) · [한국어](KO-UO-Commands-17#entry-api-uo-isfemale)

<a name="entry-api-uo-isfemale-uoisfemale"></a>
## UO.IsFemale

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-isfemale-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsFemale(object? objID);
```

여성 성별 속성 mobile을 확인합니다.

<a name="entry-api-uo-isfemale-매개변수"></a>
### 매개변수

- `objID` — 특정 개체의 필수 serial/ID: int, 16진수 문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type이 아닙니다. 지정되지 않은 이름은 0로 해석됩니다. 이 명령은 새 대상을 열지 않습니다. 인수는 필수입니다. 직접 self를 통과하세요.

<a name="entry-api-uo-isfemale-반환값"></a>
### 반환값

int 1 - 로드됨 mobile에는 IsFemale 속성이 있습니다. int 0 - 속성이 누락되었거나 개체가 mobile가 아니거나 알 수 없거나 삭제되었습니다. 개체 소유자의 인종, 이름, 나이 또는 유형을 결정하지 않습니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-isfemale-동작"></a>
### 동작

- 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동할 필요도 없습니다.
- 결과는 읽는 순간을 가리킨다. UO.Wait 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.
- 개체 소유자의 인종, 이름, 나이 또는 유형을 결정하지 않습니다.

<a name="entry-api-uo-isfemale-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-isfemale-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsFemale("self");
UO.Print("IsFemale: " + Convert.ToString(result));
```

<a name="entry-api-uo-isfemale-1-자신의-상태를-확인하세요---직접-스크립트"></a>
#### 1. 자신의 상태를 확인하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- self 인수는 해당 문자를 명시적으로 선택합니다. 상태 - 1/0에만 해당됩니다.
- 개체 소유자의 인종, 이름, 나이 또는 유형을 결정하지 않습니다.

```csharp
var state = UO.IsFemale("self");
if (Truth(state))
{
    UO.Print("Female flag is set");
}
else
{
    UO.Print("Female flag is not set");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isfemale-2-선택됨-확인-mobile---스크립트-기능"></a>
#### 2. 선택됨 확인 mobile - 스크립트 기능

**매개변수와 실행 흐름:**

- IsNpc 제목 및 알 수 없는 개체는 제외됩니다. target은 변경되는 lasttarget에 대한 실시간 참조가 아닌 단일 serial을 저장합니다.
- 결과는 IsFemale 필드를 참조합니다. 클라이언트가 적절한 상태를 수신한 후에만 데이터가 업데이트됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsFemale(target);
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

<a name="entry-api-uo-isfemale-3-일시-중지-전과-후의-상태-비교---스크립트-클래스"></a>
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
            var before = UO.IsFemale(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsFemale(target);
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
<a name="entry-api-uo-isfemale-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-isfemale-uoisfemaleobjid--uoisfemaleany"></a>
#### `UO.IsFemale(objID)` — `UO.IsFemale(Any)`

**매개변수:** `objID` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-1#helper-1b6cddb396f31ce2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsFemale`](KO-Runtime-Helpers-E#helper-e2579705171399fd): `bridge.IsFemale(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "isfemale": return new InjectionValue(bridge.IsFemale(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isflying"></a>

[Українська](UO-Commands-20#entry-api-uo-isflying) · [Русский](RU-UO-Commands-20#entry-api-uo-isflying) · [English](EN-UO-Commands-15#entry-api-uo-isflying) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isflying) · [Français](FR-UO-Commands-17#entry-api-uo-isflying) · [Italiano](IT-UO-Commands-16#entry-api-uo-isflying) · [Español](ES-UO-Commands-16#entry-api-uo-isflying) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isflying) · [日本語](JA-UO-Commands-18#entry-api-uo-isflying) · [한국어](KO-UO-Commands-17#entry-api-uo-isflying)

<a name="entry-api-uo-isflying-uoisflying"></a>
## UO.IsFlying

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-isflying-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsFlying();
int UO.IsFlying(object? value);
```

캐릭터가 현재 날고 있는지 확인합니다. 이는 일반적으로 Gargoyle에 필요합니다. 예를 들어 경로를 시작하기 전이나 비행 활성화를 요청하기 전입니다. "내 캐릭터가 지금 날고 있나요?"라는 질문에 답합니다. 논쟁없이. 이 명령은 상태만 읽습니다. 비행, 착륙 또는 캐릭터 이동을 활성화하지 않습니다.

<a name="entry-api-uo-isflying-매개변수"></a>
### 매개변수

- `value` - 선택 사항 serial 문자: 숫자, 16진수 문자열, self, lasttarget 또는 UO.AddObject을 통해 저장된 이름. 인수가 없으면 귀하의 캐릭터가 사용됩니다. 이것은 특정 mobile의 ID이며, graphic/type도 아니고 Z의 좌표도 아닙니다. 알 수 없는 이름, 누락/제거된 mobile 또는 항목에 0이 표시됩니다.

<a name="entry-api-uo-isflying-반환값"></a>
### 반환값

숫자 플래그 int: 1(조건 충족), 0(조건 충족되지 않음). 이것은 숫자 플래그입니다: C#에서 결과를 확인하세요!= 0 또는 결과 == 0. int와 true/false 및 if(결과)를 직접 비교하는 것은 허용되지 않습니다. 1 - mobile에는 IsFlying이 있고, 0에는 플래그가 없거나 mobile가 없습니다. 고도 Z 자체가 비행을 의미하는 것은 아닙니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-isflying-동작"></a>
### 동작

- 주요 게임 응용 프로그램은 가고일의 비행입니다. 그러나 getter는 경합을 확인하지 않습니다. 이 클라이언트에서는 프로토콜 버전 7.0.0.0 이상을 사용하여 mobile에서 0x04 비트를 읽습니다. 이전 프로토콜에서는 0를 반환합니다. 지붕 위에 서기, 높은 Z, 날개 애니메이션 또는 가고일 경주 자체는 비행이 가능하다는 증거가 아닙니다.
- 상태 변경을 위한 별도의 UO.ToggleFly()가 있습니다. "켜기" 명령이 아닌 스위치 요청을 보냅니다. 이미 비행 중이라면 착륙을 요청하는 전화가 반복됩니다. 서버가 실패할 수 있습니다. 메시지가 표시된 후 제한적으로 기다리면서 Flying을 다시 읽으세요. false도 캐릭터/데이터가 없어도 가능하므로 액션 플레이 전 Connected를 확인하세요.
- 로컬 모델을 읽습니다. 대상을 열지 않고, 상태를 요청하지 않으며, 플래그를 변경하지 않으며, 패킷을 보내지 않습니다. 삭제된 개체는 해당 항목이 사전에서 삭제되기 전에도 누락된 것으로 간주됩니다.
- 결과는 별도의 독서입니다. Exists와 다음 도전 사이에 세상이 바뀔 수도 있습니다. 여러 쿼리는 원자성 스냅샷을 형성하지 않습니다.

<a name="entry-api-uo-isflying-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-isflying-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsFlying();
UO.Print("IsFlying: " + Convert.ToString(result));
```

<a name="entry-api-uo-isflying-1-다음-스크립트-단계-전-모드-확인---직접-스크립트"></a>
#### 1. 다음 스크립트 단계 전 모드 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 빈 괄호는 self을 나타냅니다. true는 1와 같고, false는 0와 같습니다. UO.Flying() { ... }가 허용되는 경우. 이 예에서는 아무것도 전환하지 않습니다.

```csharp
var active = UO.IsFlying();
if (Truth(Truth(active) == true))
{
    UO.Print("Flying mode active");
}
else
{
    UO.Print("Ground mode or character data unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isflying-2-이전에-선택한-캐릭터-확인---스크립트-기능"></a>
#### 2. 이전에 선택한 캐릭터 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- ReadState(obj)는 serial/alias를 취하고 상태를 반환합니다. 전체 정의는 아래와 같습니다. 객체가 없으면 읽기 전에 처리됩니다. 다른 사람의 캐릭터도 클라이언트가 이미 받은 데이터와 비교하여 확인됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(target != 0) && Truth(UO.Exists(target)))
    {
        if (Truth(ReadState(target)))
        {
            UO.AddObject("flying_mobile", target);
        }
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    if (!(Truth(UO.Exists(obj))))
    {
        return false;
    }

    return UO.IsFlying(obj);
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

<a name="entry-api-uo-isflying-3-한-번-비행을-요청하고-결과를-기다리세요---시나리오-수업"></a>
#### 3. 한 번 비행을 요청하고 결과를 기다리세요 - 시나리오 수업

**매개변수와 실행 흐름:**

- 비행 지원 서버의 가고일에 대한 예입니다. EnsureFlight(timeoutMs)는 비행이 관찰되면 1/true를 반환하고, 그렇지 않으면 0/false를 반환합니다. 2000 — 대기 제한(밀리초); 50 ms마다 확인합니다. 이미 비행 중이라면 ToggleFly가 호출되지 않습니다. 최대 1개의 요청이 전송되면 응답 상태가 확인됩니다. 스크립트 일시 중지/스케줄러 지연으로 인해 실시간이 늘어날 수 있습니다.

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
        if (Truth(await EnsureFlight(2000)))
        {
            UO.Print("Flight confirmed; ready for the next stage");
        }
        else
        {
            UO.Print("Flight not confirmed; route was not started");
        }

        return null;
    }

    async Task<dynamic> EnsureFlight(dynamic timeoutMs)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        if (Truth(UO.IsFlying()))
        {
            return true;
        }

        UO.ToggleFly();
        var waited = 0;
        while (Truth(waited < timeoutMs))
        {
            if (!(Truth(UO.Connected())))
            {
                return false;
            }

            if (Truth(UO.IsFlying()))
            {
                return true;
            }

            await Delay(50);
            waited += 50;
        }

        return UO.IsFlying();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isflying-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-isflying-uoisflying--uoisflying"></a>
#### `UO.IsFlying()` — `UO.IsFlying()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsFlying]`](KO-Runtime-Helpers-E#helper-eae99420bc1ba841).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-3#helper-3e35189ea9b694e5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](KO-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Flying(serial)
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-isflying-uoisflyingvalue--uoisflyingany"></a>
#### `UO.IsFlying(value)` — `UO.IsFlying(Any)`

**매개변수:** `value` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsFlying]`](KO-Runtime-Helpers-E#helper-eae99420bc1ba841).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-D#helper-d63df6285de649f8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](KO-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Flying(serial)
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isfrozen"></a>

[Українська](UO-Commands-20#entry-api-uo-isfrozen) · [Русский](RU-UO-Commands-20#entry-api-uo-isfrozen) · [English](EN-UO-Commands-15#entry-api-uo-isfrozen) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isfrozen) · [Français](FR-UO-Commands-17#entry-api-uo-isfrozen) · [Italiano](IT-UO-Commands-16#entry-api-uo-isfrozen) · [Español](ES-UO-Commands-16#entry-api-uo-isfrozen) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isfrozen) · [日本語](JA-UO-Commands-18#entry-api-uo-isfrozen) · [한국어](KO-UO-Commands-17#entry-api-uo-isfrozen)

<a name="entry-api-uo-isfrozen-uoisfrozen"></a>
## UO.IsFrozen

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-isfrozen-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsFrozen();
int UO.IsFrozen(object? value);
```

클라이언트에 알려진 캐릭터의 마비 플래그를 확인합니다.

<a name="entry-api-uo-isfrozen-매개변수"></a>
### 매개변수

- `value` - 선택 사항 serial/ID mobile: 숫자, 16진수 문자열, self, lasttarget 또는 기타 표준 개체 이름 또는 AddObject 이름. 이것은 graphic/type이 아닙니다. 인수가 없으면 self가 사용됩니다. 알 수 없는 이름은 0에서 해결됩니다. 타겟이 열리지 않습니다.

<a name="entry-api-uo-isfrozen-반환값"></a>
### 반환값

숫자 플래그 int: 1 (조건 충족) - 로드됨 mobile에는 플래그 IsParalyzed이 있습니다. 0 (조건이 충족되지 않음) - 플래그 없음, mobile 알 수 없음, 삭제되었거나 개체가 항목입니다. 이는 마비 시간이 아니며 0 결과로 이동 능력을 보장하지 않습니다.

<a name="entry-api-uo-isfrozen-동작"></a>
### 동작

- 마비 플래그를 확인하려면 Paralyzed를 사용하세요. Is/Get, GetParalisa, Frozen 및 GetLocked 옵션은 동일한 플래그를 읽습니다.
- 이 명령은 로컬 데이터만 읽습니다. 마비를 적용하거나 제거하지 않으며, 마비가 끝날 때까지 기다리지 않으며, 서버에 업데이트 요청을 보내지 않습니다.
- 이 명령의 결과는 int 유형입니다. if (value != 0) 또는 if (value == 0)를 사용하세요. true/false 및 C#의 if (값)과의 직접 비교는 허용되지 않습니다. 값은 수량이나 ID이 아닌 플래그의 의미를 유지합니다.

<a name="entry-api-uo-isfrozen-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-isfrozen-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsFrozen();
UO.Print("IsFrozen: " + Convert.ToString(result));
```

<a name="entry-api-uo-isfrozen-1-true---직접-스크립트를-통해-자신을-테스트해-보세요"></a>
#### 1. true - 직접 스크립트를 통해 자신을 테스트해 보세요.

**매개변수와 실행 흐름:**

- 빈 괄호는 self를 선택합니다. 상태는 플래그의 하나의 스냅샷을 저장합니다. true은 수치상수 1입니다.
- false 결과는 벽, 체력 부족 또는 기타 정지 이유를 배제하지 않습니다.

```csharp
var state = UO.IsFrozen();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isfrozen-2-선택됨-확인-mobile---스크립트-기능"></a>
#### 2. 선택됨 확인 mobile - 스크립트 기능

**매개변수와 실행 흐름:**

- target은 마지막 타겟의 16진수 문자열 serial을 저장합니다. IsNpc는 플레이어를 포함하여 로드된 mobile인지 확인합니다.
- 인수가 포함된 명령은 대상을 읽습니다. 그녀는 새로운 캐릭터를 선택하거나 변경하지 않습니다 lasttarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsFrozen(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isfrozen-3-마비가-제거될-때까지-제한된-대기---시나리오-수업"></a>
#### 3. 마비가 제거될 때까지 제한된 대기 - 시나리오 수업

**매개변수와 실행 흐름:**

- 100ms 동안 10 이상 일시 중지되지 않습니다. 인수 없이 호출할 때마다 self를 다시 읽습니다.
- 루프 후에는 self 존재 여부를 별도로 확인합니다. 이는 약 1초 동안의 관찰과 명령 실행을 합한 것이며 마비가 완전히 제거된다는 보장은 없습니다.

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
        var attempts = 0;
        while (Truth(Truth(UO.IsFrozen()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.IsFrozen()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isfrozen-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-isfrozen-uoisfrozen--uoisfrozen"></a>
#### `UO.IsFrozen()` — `UO.IsFrozen()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsFrozen]`](KO-Runtime-Helpers-5#helper-53f9b1237827b20e).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-D#helper-d7ddb55b1954e5a9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](KO-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-isfrozen-uoisfrozenvalue--uoisfrozenany"></a>
#### `UO.IsFrozen(value)` — `UO.IsFrozen(Any)`

**매개변수:** `value` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsFrozen]`](KO-Runtime-Helpers-5#helper-53f9b1237827b20e).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-2#helper-20411d1e34bf6bde).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](KO-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isgump"></a>

[Українська](UO-Commands-20#entry-api-uo-isgump) · [Русский](RU-UO-Commands-20#entry-api-uo-isgump) · [English](EN-UO-Commands-15#entry-api-uo-isgump) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isgump) · [Français](FR-UO-Commands-17#entry-api-uo-isgump) · [Italiano](IT-UO-Commands-16#entry-api-uo-isgump) · [Español](ES-UO-Commands-16#entry-api-uo-isgump) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isgump) · [日本語](JA-UO-Commands-18#entry-api-uo-isgump) · [한국어](KO-UO-Commands-17#entry-api-uo-isgump)

<a name="entry-api-uo-isgump-uoisgump"></a>
## UO.IsGump

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-isgump-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsGump();
```

활성 서버 검프가 하나 이상 있는지 확인합니다.

<a name="entry-api-uo-isgump-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-isgump-반환값"></a>
### 반환값

int — 1, 목록이 비어 있지 않은 경우; 0 비어 있는 경우. 이는 창 수가 아니라 가용성을 나타내는 표시입니다.

<a name="entry-api-uo-isgump-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.

<a name="entry-api-uo-isgump-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-isgump-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsGump();
UO.Print("IsGump: " + Convert.ToString(result));
```

<a name="entry-api-uo-isgump-1-조건부-읽기---직접-스크립트"></a>
#### 1. 조건부 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 논쟁이 없습니다. GetGumpInfo(0)는 첫 번째 요소를 읽고 창이 이미 닫혀 있으면 빈 배열을 반환할 수 있습니다.

```csharp
if (Truth(UO.IsGump()))
{
    var info = UO.GetGumpInfo(0);
    UO.Print(ArrayLength(info));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isgump-2-양과-존재를-구별---스크립트-기능"></a>
#### 2. 양과 존재를 구별 - 스크립트 기능

**매개변수와 실행 흐름:**

- 세 개의 안정적인 창이 있는 경우=1, 개수=3.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var present = UO.IsGump();
    var count = UO.GetGumpsCount();
    UO.Print(Convert.ToString(present) + "/" + Convert.ToString(count));
    return null;
}
```

<a name="entry-api-uo-isgump-3-제한된-대기---스크립트-클래스"></a>
#### 3. 제한된 대기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 약 3000ms 이상 기다리지 말고 50ms마다 확인하세요. 최종 현재는 대기 후의 상태를 보여줍니다.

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
        while (Truth(UO.IsGump() == 0) && Truth(Now() - started < 3000))
        {
            await Delay(50);
        }

        var present = UO.IsGump();
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isgump-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-isgump-uoisgump--uoisgump"></a>
#### `UO.IsGump()` — `UO.IsGump()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-1#helper-1cbb65a27becb975).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount`](KO-Runtime-Helpers-6#helper-64621b9650b3e924): `bridge.GetGumpCount()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "isgump": return new InjectionValue(bridge.GetGumpCount() > 0 ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isgumpcanbeclosed"></a>

[Українська](UO-Commands-20#entry-api-uo-isgumpcanbeclosed) · [Русский](RU-UO-Commands-20#entry-api-uo-isgumpcanbeclosed) · [English](EN-UO-Commands-15#entry-api-uo-isgumpcanbeclosed) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isgumpcanbeclosed) · [Français](FR-UO-Commands-17#entry-api-uo-isgumpcanbeclosed) · [Italiano](IT-UO-Commands-16#entry-api-uo-isgumpcanbeclosed) · [Español](ES-UO-Commands-16#entry-api-uo-isgumpcanbeclosed) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isgumpcanbeclosed) · [日本語](JA-UO-Commands-18#entry-api-uo-isgumpcanbeclosed) · [한국어](KO-UO-Commands-17#entry-api-uo-isgumpcanbeclosed)

<a name="entry-api-uo-isgumpcanbeclosed-uoisgumpcanbeclosed"></a>
## UO.IsGumpCanBeClosed

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-isgumpcanbeclosed-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsGumpCanBeClosed(object? gumpIndex);
```

서버 검프의 로컬 마우스 오른쪽 버튼 클릭 닫기가 허용되는지 확인합니다.

<a name="entry-api-uo-isgumpcanbeclosed-매개변수"></a>
### 매개변수

- `gumpIndex` — 필수 int — 0부터 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 행동하기 전에 GetGumpID/GetGumpSerial를 확인하세요.

<a name="entry-api-uo-isgumpcanbeclosed-반환값"></a>
### 반환값

int — 1, 창이 존재하고 CanCloseWithRightClick가 활성화된 경우; 그렇지 않으면 0. 이는 닫았거나 취소 버튼이 있어서 발생하는 것이 아닙니다.

<a name="entry-api-uo-isgumpcanbeclosed-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- NoClose는 CloseSimpleGump을 금지합니다. ButtonID를 서버에 보내는 기능은 별도의 작업입니다.

<a name="entry-api-uo-isgumpcanbeclosed-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-isgumpcanbeclosed-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsGumpCanBeClosed(0);
UO.Print("IsGumpCanBeClosed: " + Convert.ToString(result));
```

<a name="entry-api-uo-isgumpcanbeclosed-1-조건부-닫기---직접-스크립트"></a>
#### 1. 조건부 닫기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0 — 창 색인. 검증과 종결은 서로 다른 과제입니다. 인덱스는 그들 사이에서 변경될 수 있습니다.

```csharp
if (Truth(UO.IsGumpCanBeClosed(0)))
{
    UO.CloseSimpleGump(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isgumpcanbeclosed-2-닫기-표시-비활성화---스크립트-기능"></a>
#### 2. 닫기 표시 비활성화 - 스크립트 기능

**매개변수와 실행 흐름:**

- 기존 창에서 closable=0는 창이 없는 것이 아니라 창을 닫을 수 없다는 의미입니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var closable = UO.IsGumpCanBeClosed(0);
        UO.Print(Convert.ToString(closable));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isgumpcanbeclosed-3-잘못된-인덱스---스크립트-클래스"></a>
#### 3. 잘못된 인덱스 - 스크립트 클래스

**매개변수와 실행 흐름:**

- -1는 이 인덱스 명령에 유효하지 않으며 0를 제공합니다. 이것은 마지막 창 선택이 아닙니다.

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
        var result = UO.IsGumpCanBeClosed(-1);
        UO.Print(Convert.ToString(result));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isgumpcanbeclosed-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-isgumpcanbeclosed-uoisgumpcanbeclosedgumpindex--uoisgumpcanbeclosedany"></a>
#### `UO.IsGumpCanBeClosed(gumpIndex)` — `UO.IsGumpCanBeClosed(Any)`

**매개변수:** `gumpIndex` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-0#helper-0852acc1d32907ac).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsGumpCanBeClosed`](KO-Runtime-Helpers-0#helper-0593190361cf805b): `bridge.IsGumpCanBeClosed(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "isgumpcanbeclosed": return new InjectionValue(bridge.IsGumpCanBeClosed(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ishidden"></a>

[Українська](UO-Commands-20#entry-api-uo-ishidden) · [Русский](RU-UO-Commands-20#entry-api-uo-ishidden) · [English](EN-UO-Commands-15#entry-api-uo-ishidden) · [Deutsch](DE-UO-Commands-16#entry-api-uo-ishidden) · [Français](FR-UO-Commands-17#entry-api-uo-ishidden) · [Italiano](IT-UO-Commands-16#entry-api-uo-ishidden) · [Español](ES-UO-Commands-16#entry-api-uo-ishidden) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-ishidden) · [日本語](JA-UO-Commands-18#entry-api-uo-ishidden) · [한국어](KO-UO-Commands-17#entry-api-uo-ishidden)

<a name="entry-api-uo-ishidden-uoishidden"></a>
## UO.IsHidden

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-ishidden-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsHidden();
dynamic UO.IsHidden(object? objID);
```

캐릭터의 스텔스를 테스트합니다.

<a name="entry-api-uo-ishidden-매개변수"></a>
### 매개변수

- `objID` — 표시된 형식의 선택적 개체: serial 숫자/16진수 문자열, self, lasttarget 또는 등록된 이름 AddObject. 이것은 type가 아닙니다. 논쟁 없이 self을 읽으세요. 일부 형식의 알 수 없는 텍스트로 인해 변환 오류가 발생합니다. 전화하기 전에 이름을 확인하세요.

<a name="entry-api-uo-ishidden-반환값"></a>
### 반환값

숫자 플래그 int: 1(조건 충족), 0(조건 충족되지 않음). 이것은 숫자 플래그입니다. C#에서 결과를 확인하세요!= 0 또는 결과 == 0입니다. int와 true/false 및 if(결과)를 직접 비교하는 것은 허용되지 않습니다. 1 - mobile에는 IsHidden이 있고, 0에는 플래그가 없거나 mobile가 없습니다. 이것은 벽 뒤의 가시성이 아닌 서버 플래그입니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-ishidden-동작"></a>
### 동작

- 로컬 모델을 읽습니다. 대상을 열지 않고, 상태를 요청하지 않으며, 플래그를 변경하지 않으며, 패킷을 보내지 않습니다. 삭제된 개체는 해당 항목이 사전에서 삭제되기 전에도 누락된 것으로 간주됩니다.
- 결과는 별도의 독서입니다. Exists와 다음 도전 사이에 세상이 바뀔 수도 있습니다. 여러 쿼리는 원자성 스냅샷을 형성하지 않습니다.

<a name="entry-api-uo-ishidden-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-ishidden-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsHidden();
UO.Print("IsHidden: " + Convert.ToString(result));
```

<a name="entry-api-uo-ishidden-1-자신의-상태를-확인하세요---직접-스크립트"></a>
#### 1. 자신의 상태를 확인하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 빈 괄호는 self로 읽습니다. active는 결과를 한 번 저장합니다. true 및 false는 두 개의 분기를 정의합니다. Print 예시 메시지만 표시됩니다.

```csharp
var active = UO.IsHidden();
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

<a name="entry-api-uo-ishidden-2-선택한-개체-및-전체-기능-readstate---스크립트-기능"></a>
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
    return UO.IsHidden(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ishidden-3-05초-만에-변경-사항-확인---스크립트-클래스"></a>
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
        var before = UO.IsHidden();
        await Delay(500);
        var after = UO.IsHidden();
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
<a name="entry-api-uo-ishidden-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-ishidden-uoishidden--uoishidden"></a>
#### `UO.IsHidden()` — `UO.IsHidden()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsHidden]`](KO-Runtime-Helpers-4#helper-4469d9c3922925cf).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-7#helper-7cd04e3477019c82).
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

<a name="entry-api-uo-ishidden-uoishiddenobjid--uoishiddenany"></a>
#### `UO.IsHidden(objID)` — `UO.IsHidden(Any)`

**매개변수:** `objID` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-E#helper-e5c948ce33aa8324).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](KO-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "ishidden": return new InjectionValue(bridge.Hidden(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ishouse"></a>

[Українська](UO-Commands-20#entry-api-uo-ishouse) · [Русский](RU-UO-Commands-20#entry-api-uo-ishouse) · [English](EN-UO-Commands-16#entry-api-uo-ishouse) · [Deutsch](DE-UO-Commands-17#entry-api-uo-ishouse) · [Français](FR-UO-Commands-17#entry-api-uo-ishouse) · [Italiano](IT-UO-Commands-16#entry-api-uo-ishouse) · [Español](ES-UO-Commands-16#entry-api-uo-ishouse) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-ishouse) · [日本語](JA-UO-Commands-18#entry-api-uo-ishouse) · [한국어](KO-UO-Commands-17#entry-api-uo-ishouse)

<a name="entry-api-uo-ishouse-uoishouse"></a>
## UO.IsHouse

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-ishouse-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsHouse(object? objID);
```

로드된 개체(집, 배 또는 기타 다중 타일 구조)에 대한 다중 플래그를 확인합니다.

<a name="entry-api-uo-ishouse-매개변수"></a>
### 매개변수

- `objID` — 특정 개체의 필수 serial/ID: int, 16진수 문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type이 아닙니다. 지정되지 않은 이름은 0로 해석됩니다. 이 명령은 새 대상을 열지 않습니다.

<a name="entry-api-uo-ishouse-반환값"></a>
### 반환값

int 1 - IsMulti 속성을 가진 아이템. int 0 - 일반 개체, mobile, 알 수 없거나 원격 개체입니다. 이름은 결과를 주택으로 제한하지 않습니다. 배는 1도 제공할 수 있습니다. 팀은 집주인, 지역 또는 지역을 반환하지 않습니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-ishouse-동작"></a>
### 동작

- 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동할 필요도 없습니다.
- 결과는 읽는 순간을 가리킨다. UO.Wait 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.

<a name="entry-api-uo-ishouse-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-ishouse-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsHouse(UO.GetSerial("lasttarget"));
UO.Print("IsHouse: " + Convert.ToString(result));
```

<a name="entry-api-uo-ishouse-1-선택한-디자인-확인---다이렉트-스크립트"></a>
#### 1. 선택한 디자인 확인 - 다이렉트 스크립트

**매개변수와 실행 흐름:**

- 타겟은 개별 벽의 graphic이 아닌 다중 객체의 serial를 포함해야 합니다.
- 1는 클래스 멀티를 의미합니다. 이는 해당 구조물이 주거용 건물이라는 증거가 아닙니다.

```csharp
var target = UO.GetSerial("lasttarget");
if (Truth(UO.IsHouse(target)))
{
    UO.Print("Loaded multi structure");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ishouse-2-멀티와-일반-아이템-분리---스크립트-기능"></a>
#### 2. 멀티와 일반 아이템 분리 - 스크립트 기능

**매개변수와 실행 흐름:**

- 먼저 존재 여부를 확인한 다음 mobile를 제거합니다.
- Exists가 없는 0은 일반 개체가 아니라 개체가 없음을 의미할 수 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        if (Truth(UO.IsNPC(target) == 0))
        {
            if (Truth(UO.IsHouse(target)))
            {
                UO.Print("Multi");
            }
            else
            {
                UO.Print("Ordinary item");
            }
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ishouse-3-캐릭터의-위치와-집-개체를-혼동하지-마세요---시나리오-클래스"></a>
#### 3. 캐릭터의 위치와 집 개체를 혼동하지 마세요 - 시나리오 클래스

**매개변수와 실행 흐름:**

- self는 mobile이므로 집 안에서도 첫 번째 결과는 0입니다.
- 구문을 테스트하려면 자체 serial를 전달하세요. 팀은 캐릭터 주변의 집을 찾고 있지 않습니다.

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
        var selfIsMulti = UO.IsHouse("self");
        var selectedIsMulti = UO.IsHouse("lasttarget");
        UO.Print("Self: " + Convert.ToString(selfIsMulti));
        UO.Print("Selected object: " + Convert.ToString(selectedIsMulti));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ishouse-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-ishouse-uoishouseobjid--uoishouseany"></a>
#### `UO.IsHouse(objID)` — `UO.IsHouse(Any)`

**매개변수:** `objID` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-3#helper-31ceefd5d2745d00).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse`](KO-Runtime-Helpers-8#helper-83a7a9a92f5dce8e): `bridge.IsHouse(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "ishouse": return new InjectionValue(bridge.IsHouse(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isminetile"></a>

[Українська](UO-Commands-20#entry-api-uo-isminetile) · [Русский](RU-UO-Commands-20#entry-api-uo-isminetile) · [English](EN-UO-Commands-16#entry-api-uo-isminetile) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isminetile) · [Français](FR-UO-Commands-17#entry-api-uo-isminetile) · [Italiano](IT-UO-Commands-16#entry-api-uo-isminetile) · [Español](ES-UO-Commands-16#entry-api-uo-isminetile) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isminetile) · [日本語](JA-UO-Commands-18#entry-api-uo-isminetile) · [한국어](KO-UO-Commands-17#entry-api-uo-isminetile)

<a name="entry-api-uo-isminetile-uoisminetile"></a>
## UO.IsMineTile

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-isminetile-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsMineTile(object? x, object? y);
```

로컬 지도 데이터와 비교하여 셀의 특성을 확인합니다.

<a name="entry-api-uo-isminetile-매개변수"></a>
### 매개변수

- `x` — 현재 카드의 int X 셀; 화면 픽셀이 아닌 세계 좌표.
- `y` — 현재 카드의 int Y 셀; 화면 픽셀이 아닌 세계 좌표.

<a name="entry-api-uo-isminetile-반환값"></a>
### 반환값

숫자 플래그 int: 1 — 조건과 일치하는 개체가 발견되었습니다. 0 - 그러한 물체가 없거나 셀/카드에 접근할 수 없습니다.

<a name="entry-api-uo-isminetile-동작"></a>
### 동작

- AnyTileAt는 로드된 셀의 TNext 체인을 우회합니다. 조건 IsMineTile: StaticFilters.IsRock 또는 동굴, 산 또는 바위가 포함된 이름의 정적/다중, 대소문자를 구분하지 않습니다.
- 검사에서는 로컬 타일 데이터/필터를 설명합니다. 채굴된 자원의 가용성, 국가 간 능력, 채굴 범위 또는 서버 권한을 약속하지 않습니다.

<a name="entry-api-uo-isminetile-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-isminetile-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsMineTile(UO.GetX(), UO.GetY());
UO.Print("IsMineTile: " + Convert.ToString(result));
```

<a name="entry-api-uo-isminetile-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 로컬 지도 데이터와 비교하여 셀의 특성을 확인합니다.

```csharp
UO.Print(UO.IsMineTile(UO.GetX(), UO.GetY()));
```

<a name="entry-api-uo-isminetile-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- AnyTileAt는 로드된 셀의 TNext 체인을 우회합니다. 조건 IsMineTile: StaticFilters.IsRock 또는 동굴, 산 또는 바위가 포함된 이름의 정적/다중, 대소문자를 구분하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsMineTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isminetile-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 검사에서는 로컬 타일 데이터/필터를 설명합니다. 채굴된 자원의 가용성, 국가 간 능력, 채굴 범위 또는 서버 권한을 약속하지 않습니다.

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
        var before = UO.IsMineTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsMineTile(x, y));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isminetile-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-isminetile-uoisminetilex-y--uoisminetileanyany"></a>
#### `UO.IsMineTile(x, y)` — `UO.IsMineTile(Any,Any)`

**매개변수:** `x` (Any), `y` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.IsMineTile`](KO-Runtime-Helpers-3#helper-3488b2e2badf1f09).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMineTile`](KO-Runtime-Helpers-5#helper-51970045b9265b56): `bridge.IsMineTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int IsMineTile(InjectionValue x, InjectionValue y) => bridge.IsMineTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ismovable"></a>

[Українська](UO-Commands-20#entry-api-uo-ismovable) · [Русский](RU-UO-Commands-20#entry-api-uo-ismovable) · [English](EN-UO-Commands-16#entry-api-uo-ismovable) · [Deutsch](DE-UO-Commands-17#entry-api-uo-ismovable) · [Français](FR-UO-Commands-17#entry-api-uo-ismovable) · [Italiano](IT-UO-Commands-16#entry-api-uo-ismovable) · [Español](ES-UO-Commands-17#entry-api-uo-ismovable) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-ismovable) · [日本語](JA-UO-Commands-18#entry-api-uo-ismovable) · [한국어](KO-UO-Commands-17#entry-api-uo-ismovable)

<a name="entry-api-uo-ismovable-uoismovable"></a>
## UO.IsMovable

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-ismovable-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsMovable(object? objID);
```

클래식 UO 선택 규칙을 사용하여 알려진 항목의 이식성의 로컬 징후를 확인합니다.

<a name="entry-api-uo-ismovable-매개변수"></a>
### 매개변수

- `objID` — 특정 개체의 필수 serial/ID: int, 16진수 문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type이 아닙니다. 지정되지 않은 이름은 0로 해석됩니다. 이 명령은 새 대상을 열지 않습니다.

<a name="entry-api-uo-ismovable-반환값"></a>
### 반환값

int 1 - 아이템이 제거되지 않고, 멀티가 되지 않으며, 지상에 있는 아이템에 대한 로컬 무게/이동 규칙에 의해 차단되지 않습니다. int 0 - mobile, 지상에 있는 다중, 알 수 없는/제거된 물체 또는 막힌 물체. 1는 성공적인 Drag/MoveItem을 보장하지 않습니다. 범위, 액세스, 커서 상태 및 최종 서버 결정은 별도로 확인됩니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-ismovable-동작"></a>
### 동작

- 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동할 필요도 없습니다.
- 결과는 읽는 순간을 가리킨다. UO.Wait 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.
- 지상에서는 타일 데이터 항목의 가중치가 90보다 크고 이동 가능한 서버 플래그가 누락된 경우 항목이 잠긴 것으로 간주됩니다. 가중치 90 이하에는 이 플래그가 필요하지 않습니다.
- 컨테이너 내부에서는 바닥에 있는 물건을 막는 규칙이 적용되지 않습니다. 여기서 타일데이터의 가중치는 서비스 속성으로, GetQuantity도 아니고 현재 캐릭터의 가중치도 아닙니다.
- 다른 고객 문서에는 무게 설명이 다를 수 있습니다. 이는 이 클라이언트의 실제 규칙 GameActions.PickUp을 설명합니다.

<a name="entry-api-uo-ismovable-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-ismovable-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsMovable(UO.GetSerial("lastobject"));
UO.Print("IsMovable: " + Convert.ToString(result));
```

<a name="entry-api-uo-ismovable-1-이동하지-않고-마지막-항목-확인---직접-스크립트"></a>
#### 1. 이동하지 않고 마지막 항목 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- item — 마지막으로 사용한 아이템의 serial. 움직일 수 있는 수는 그 수량이 아닙니다.
- 이 예제에서는 아무것도 선택하지 않으며 서버에 아무것도 보내지 않습니다.

```csharp
var item = UO.GetSerial("lastobject");
var movable = UO.IsMovable(item);
UO.Print("Locally movable 1/0: " + Convert.ToString(movable));
```

<a name="entry-api-uo-ismovable-2-부호와-거리를-별도로-추정---스크립트-기능"></a>
#### 2. 부호와 거리를 별도로 추정 - 스크립트 기능

**매개변수와 실행 흐름:**

- 지상에 있는 아이템의 경우 GetDistance는 클라이언트의 알려진 범위를 표시합니다.
- moveable=1을 사용해도 항목이 너무 멀리 떨어져 있을 수 있습니다. 긍정적인 결과는 서버의 전송 권한을 의미하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(item)))
    {
        var movable = UO.IsMovable(item);
        var distance = UO.GetDistance(item);
        UO.Print("Movable: " + Convert.ToString(movable));
        UO.Print("Distance: " + Convert.ToString(distance));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ismovable-3-발견된-전체-스택-확인---스크립트-클래스"></a>
#### 3. 발견된 전체 스택 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- FindType는 배낭에서 원하는 색상의 금색 serial 하나를 선택합니다.
- IsMovable 전체 항목을 확인합니다. GetQuantity는 단위 수를 별도로 읽습니다. 결과 IsMovable는 이 카운터를 대체하지 않습니다.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            if (Truth(UO.IsMovable(item)))
            {
                var units = UO.GetQuantity(item);
                UO.Print("Selected stack units: " + Convert.ToString(units));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ismovable-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-ismovable-uoismovableobjid--uoismovableany"></a>
#### `UO.IsMovable(objID)` — `UO.IsMovable(Any)`

**매개변수:** `objID` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-0#helper-002b01986a2e192e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMovable`](KO-Runtime-Helpers-A#helper-afe81d0015a0c741): `bridge.IsMovable(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "ismovable": return new InjectionValue(bridge.IsMovable(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ismoving"></a>

<a name="entry-api-uo-ismoving-uoismoving"></a>
## UO.IsMoving

[Українська](UO-Topic-movement#uo-ismoving) · [Русский](RU-UO-Topic-movement#uo-ismoving) · [English](EN-UO-Topic-movement#uo-ismoving) · [Deutsch](DE-UO-Topic-movement#uo-ismoving) · [Français](FR-UO-Topic-movement#uo-ismoving) · [Italiano](IT-UO-Topic-movement#uo-ismoving) · [Español](ES-UO-Topic-movement#uo-ismoving) · [繁體中文](ZH-TW-UO-Topic-movement#uo-ismoving) · [日本語](JA-UO-Topic-movement#uo-ismoving) · [한국어](KO-UO-Topic-movement#uo-ismoving)

<a name="entry-api-uo-ismoving-uo-ismoving-c-시그니처"></a>
<a name="entry-api-uo-ismoving-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsMoving();
```

클라이언트 지도에서 캐릭터의 현재 이동 상태를 읽습니다.

<a name="entry-api-uo-ismoving-uo-ismoving-매개변수"></a>
<a name="entry-api-uo-ismoving-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-ismoving-uo-ismoving-반환값"></a>
<a name="entry-api-uo-ismoving-반환값"></a>
### 반환값

정수를 반환합니다. `1`은 다른 칸으로 이동 중임을 뜻합니다. `0`은 정지, 제자리 방향 전환 또는 경로 계산 대기를 뜻합니다.

스크립트 편집기에서 `UO.IsMoving() == 1`과 `UO.IsMoving() == true`는 같습니다. `UO.IsMoving() == 0`과 `UO.IsMoving() == false`도 같습니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-ismoving-uo-ismoving-동작"></a>
<a name="entry-api-uo-ismoving-동작"></a>
### 동작

- 이미 수신된 로컬 데이터를 읽습니다. 요청은 공개 상태가 아니며 서버가 업데이트를 보내도록 강제하지 않습니다. 사망, 맵 전환 또는 객체 삭제 후 두 호출 사이에 값이 변경될 수 있습니다.
- C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-ismoving-uo-ismoving-독립-실행-c-스크립트"></a>
<a name="entry-api-uo-ismoving-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-ismoving-uo-ismoving-간단한-예제"></a>
<a name="entry-api-uo-ismoving-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsMoving();
UO.Print("IsMoving: " + Convert.ToString(result));
```

<a name="entry-api-uo-ismoving-uo-ismoving-1-자신의-상태를-확인하세요---직접-스크립트"></a>
<a name="entry-api-uo-ismoving-1-자신의-상태를-확인하세요---직접-스크립트"></a>
#### 1. 자신의 상태를 확인하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 빈 괄호는 self로 읽습니다. 활성 — 숫자 1 또는 0; 메시지 텍스트는 분기 처리의 예입니다.
- 정수를 반환합니다. `1`은 다른 칸으로 이동 중임을 뜻합니다. `0`은 정지, 제자리 방향 전환 또는 경로 계산 대기를 뜻합니다.

```csharp
var active = UO.IsMoving();
if (Truth(active))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ismoving-uo-ismoving-2-문자의-존재-여부를-확인하는-것은-스크립트의-기능입니다"></a>
<a name="entry-api-uo-ismoving-2-문자의-존재-여부를-확인하는-것은-스크립트의-기능입니다"></a>
#### 2. 문자의 존재 여부를 확인하는 것은 스크립트의 기능입니다.

**매개변수와 실행 흐름:**

- 명령에는 개체 인수가 없습니다. Exists(self) 이후에도 자체 상태만 읽습니다.
- Exists(self)는 요청된 플래그와 별도로 플레이어의 로드를 확인합니다. 세상은 수표 사이에 바뀔 수 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("self")))
    {
        var state = UO.IsMoving();
        UO.Print("State 1/0: " + Convert.ToString(state));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ismoving-uo-ismoving-3-무기한-기다리지-않고-상태-변경-알림---스크립트-클래스"></a>
<a name="entry-api-uo-ismoving-3-무기한-기다리지-않고-상태-변경-알림---스크립트-클래스"></a>
#### 3. 무기한 기다리지 않고 상태 변경 알림 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 인수가 없는 두 호출은 self; UO.Wait(500) - 0.5초 동안 멈춥니다.
- 두 개의 플래그 스냅샷이 비교됩니다. 샷 간의 전환을 건너뛸 수 있습니다. 모든 서버 이벤트를 구독하는 것은 아닙니다.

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
        var before = UO.IsMoving();
        await Delay(500);
        var after = UO.IsMoving();
        if (Truth(before != after))
        {
            UO.Print("State changed from " + Convert.ToString(before) + " to " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ismoving-uo-ismoving-명령-구현"></a>
<a name="entry-api-uo-ismoving-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-ismoving-uo-ismoving-uoismoving--uoismoving"></a>
<a name="entry-api-uo-ismoving-uoismoving--uoismoving"></a>
#### `UO.IsMoving()` — `UO.IsMoving()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.IsMoving`](KO-Runtime-Helpers-3#helper-3926f7f50155d8c9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMoving`](KO-Runtime-Helpers-F#helper-f441b7694ce5c2a7): `bridge.IsMoving()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int IsMoving() => bridge.IsMoving();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-ismoving-uo-isrunning"></a>


<a name="entry-api-uo-isnpc-explicit"></a>

[Українська](UO-Commands-20#entry-api-uo-isnpc-explicit) · [Русский](RU-UO-Commands-20#entry-api-uo-isnpc-explicit) · [English](EN-UO-Commands-16#entry-api-uo-isnpc-explicit) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isnpc-explicit) · [Français](FR-UO-Commands-17#entry-api-uo-isnpc-explicit) · [Italiano](IT-UO-Commands-17#entry-api-uo-isnpc-explicit) · [Español](ES-UO-Commands-17#entry-api-uo-isnpc-explicit) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isnpc-explicit) · [日本語](JA-UO-Commands-18#entry-api-uo-isnpc-explicit) · [한국어](KO-UO-Commands-17#entry-api-uo-isnpc-explicit)

<a name="entry-api-uo-isnpc-explicit-uoisnpc"></a>
## UO.IsNPC

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-isnpc-explicit-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsNPC(object? objID);
```

로드된 mobile를 명시적으로 전달된 serial와 비교하여 확인합니다.

<a name="entry-api-uo-isnpc-explicit-매개변수"></a>
### 매개변수

- `objID` - 특정 개체의 필수 serial/ID: int, 16진수 문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type가 아닙니다. 지정되지 않은 이름은 0로 해석됩니다. 이 명령은 새 대상을 열지 않습니다. IsNpc만 등록된 인수가 없는 형식도 있습니다. self가 사용됩니다.

<a name="entry-api-uo-isnpc-explicit-반환값"></a>
### 반환값

int 1 - 로드되었으나 삭제되지 않음 mobile. int 0 - 알 수 없는 개체 serial 또는 원격 개체입니다. IsNPC라는 이름은 "비플레이어 캐릭터 전용"을 의미하지 않습니다. 자신의 캐릭터와 다른 플레이어도 1를 제공합니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-isnpc-explicit-동작"></a>
### 동작

- 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동할 필요도 없습니다.
- 결과는 읽는 순간을 가리킨다. UO.Wait 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.
- 게임 관리자는 IsNpc 및 IsNPC를 동일한 이름의 변형으로 처리합니다. C# 소스 코드에서는 공개 형식의 정확한 철자를 사용하세요. 이 결과는 플레이어를 NPC와 확실하게 구별할 수 없습니다. 이 구별 규칙은 서버에 따라 다릅니다.

C#에서 이름의 문자는 대소문자를 구분합니다. UO.IsNPC에는 인수가 필요합니다. 인수가 없는 UO.IsNpc() 형식은 self를 선택합니다. 두 이름 모두 NPC만을 확인하는 것이 아니라 플레이어를 포함하여 mobile를 확인합니다.

<a name="entry-api-uo-isnpc-explicit-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-isnpc-explicit-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsNPC(UO.Self());
UO.Print("IsNPC: " + Convert.ToString(result));
```

<a name="entry-api-uo-isnpc-explicit-1-자신의-캐릭터-serial-확인---직접-스크립트"></a>
#### 1. 자신의 캐릭터 serial 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 이 C# 형식에는 인수가 필요합니다. 자신의 캐릭터도 1를 제공합니다. 이는 mobile에 대한 테스트이지 NPC에만 국한된 테스트는 아닙니다.

```csharp
int mobile = UO.IsNPC(UO.Self());
UO.Print($"Self is a loaded mobile: {mobile != 0}");
```

<a name="entry-api-uo-isnpc-explicit-2-좌표를-읽기-전에-로드된-타겟-선택---스크립트-기능"></a>
#### 2. 좌표를 읽기 전에 로드된 타겟 선택 - 스크립트 기능

**매개변수와 실행 흐름:**

- 일련번호는 lasttarget에서 가져옵니다. 클라이언트에 알려진 mobile가 있는 경우에만 좌표를 읽습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    string target = UO.GetSerial("lasttarget");
    if (UO.IsNPC(target) == 0)
        return false;
    UO.Print($"Mobile coordinates: {UO.GetX(target)}, {UO.GetY(target)}, {UO.GetZ(target)}");
    return true;
    return null;
}
```

<a name="entry-api-uo-isnpc-explicit-3-캐릭터와-배낭-비교---시나리오-수업"></a>
#### 3. 캐릭터와 배낭 비교 - 시나리오 수업

**매개변수와 실행 흐름:**

- 월드에 입장하는 캐릭터는 mobile이며, 배낭은 아이템입니다. 결과는 로컬 읽기의 순간을 나타냅니다.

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
        int character = UO.IsNPC(UO.Self());
        int bag = UO.IsNPC(UO.Backpack());
        UO.Print($"Character mobile flag: {character}; backpack mobile flag: {bag}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isnpc-explicit-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-isnpc-explicit-uoisnpcobjid--uoisnpcany"></a>
#### `UO.IsNPC(objID)` — `UO.IsNPC(Any)`

**매개변수:** `objID` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-4#helper-4f9734a5644faf2e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsNpc`](KO-Runtime-Helpers-0#helper-00a76c3e63d68c20): `bridge.IsNpc(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "isnpc": return new InjectionValue(bridge.IsNpc(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isnpc"></a>

[Українська](UO-Commands-20#entry-api-uo-isnpc) · [Русский](RU-UO-Commands-20#entry-api-uo-isnpc) · [English](EN-UO-Commands-16#entry-api-uo-isnpc) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isnpc) · [Français](FR-UO-Commands-17#entry-api-uo-isnpc) · [Italiano](IT-UO-Commands-17#entry-api-uo-isnpc) · [Español](ES-UO-Commands-17#entry-api-uo-isnpc) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isnpc) · [日本語](JA-UO-Commands-18#entry-api-uo-isnpc) · [한국어](KO-UO-Commands-17#entry-api-uo-isnpc)

<a name="entry-api-uo-isnpc-uoisnpc"></a>
## UO.IsNpc

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-isnpc-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsNpc();
int UO.IsNpc(object? id);
int UO.IsNPC(object? objID);
```

<a name="entry-api-uo-isnpc-매개변수"></a>
### 매개변수

- `id` - 특정 개체의 필수 serial/ID: int, 16진수 문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type가 아닙니다. 지정되지 않은 이름은 0로 해석됩니다. 이 명령은 새 대상을 열지 않습니다. IsNpc만 등록된 인수가 없는 형식도 있습니다. self가 사용됩니다.

<a name="entry-api-uo-isnpc-반환값"></a>
### 반환값

int 1 - 로드되었으나 삭제되지 않음 mobile. int 0 - 알 수 없는 개체 serial 또는 원격 개체입니다. IsNPC라는 이름은 "비플레이어 캐릭터 전용"을 의미하지 않습니다. 자신의 캐릭터와 다른 플레이어도 1를 제공합니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-isnpc-동작"></a>
### 동작

- 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동할 필요도 없습니다.
- 결과는 읽는 순간을 가리킨다. UO.Wait 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.
- 게임 관리자는 IsNpc 및 IsNPC를 동일한 이름의 변형으로 처리합니다. C# 소스 코드에서는 공개 형식의 정확한 철자를 사용하세요. 이 결과는 플레이어를 NPC와 확실하게 구별할 수 없습니다. 이 구별 규칙은 서버에 따라 다릅니다.

<a name="entry-api-uo-isnpc-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-isnpc-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsNpc();
UO.Print("IsNpc: " + Convert.ToString(result));
```

<a name="entry-api-uo-isnpc-1-자신의-캐릭터를-테스트해보세요---직접-스크립트"></a>
#### 1. 자신의 캐릭터를 테스트해보세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수 없는 형식에서는 self을 선택합니다. 결과 1/0는 serial가 아니며 플레이어와 NPC를 구별하지 않습니다.

```csharp
int mobile = UO.IsNpc();
if (mobile != 0) UO.Print("Self is a loaded mobile");
```

<a name="entry-api-uo-isnpc-2-mobile-개체와-알-수-없는-대상을-구별하는-것은-스크립트의-기능입니다"></a>
#### 2. mobile, 개체와 알 수 없는 대상을 구별하는 것은 스크립트의 기능입니다.

**매개변수와 실행 흐름:**

- lasttarget를 미리 선택하세요. 먼저, 객체의 로딩이 확인됩니다. mobile 분류는 그의 적대감을 정의하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    string target = UO.GetSerial("lasttarget");
    if (UO.Exists(target) == 0)
        UO.Print("Target is not loaded");
    else
        UO.Print(UO.IsNpc(target) != 0 ? "Mobile: NPC or player" : "Loaded item");
    return null;
}
```

<a name="entry-api-uo-isnpc-3-mobile에서만-클라이언트에-알려진-히트-읽기---스크립트-클래스"></a>
#### 3. mobile에서만 클라이언트에 알려진 히트 읽기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 다른 사람의 조회수는 서버에 의해 정규화될 수 있습니다. 수표에서는 전체 상태를 묻지 않습니다.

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
        string target = UO.GetSerial("lasttarget");
        if (UO.IsNpc(target) != 0)
            UO.Print($"Known hits: {UO.GetHP(target)}/{UO.GetMaxHP(target)}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isnpc-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-isnpc-uoisnpc--uoisnpc"></a>
#### `UO.IsNpc()` — `UO.IsNpc()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](KO-Runtime-Helpers-C#helper-cced734cec54aba1).
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](KO-Runtime-Helpers-1#helper-1c54dea33128cbd9): `IsNpc(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int IsNpc() => IsNpc(bridge.Self);
```

<a name="entry-api-uo-isnpc-uoisnpcid--uoisnpcinteger"></a>
#### `UO.IsNpc(id)` — `UO.IsNpc(Integer)`

**매개변수:** `id` (Integer/String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](KO-Runtime-Helpers-1#helper-1c54dea33128cbd9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsNpc`](KO-Runtime-Helpers-0#helper-00a76c3e63d68c20): `bridge.IsNpc(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int IsNpc(int id) => bridge.IsNpc(id);
```

<a name="entry-api-uo-isnpc-uoisnpcid--uoisnpcstring"></a>
#### `UO.IsNpc(id)` — `UO.IsNpc(String)`

**매개변수:** `id` (Integer/String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](KO-Runtime-Helpers-9#helper-98435102d41d37e9).
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](KO-Runtime-Helpers-1#helper-1c54dea33128cbd9): `IsNpc(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int IsNpc(string id) => IsNpc(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isobjectexists"></a>

[Українська](UO-Commands-20#entry-api-uo-isobjectexists) · [Русский](RU-UO-Commands-20#entry-api-uo-isobjectexists) · [English](EN-UO-Commands-16#entry-api-uo-isobjectexists) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isobjectexists) · [Français](FR-UO-Commands-17#entry-api-uo-isobjectexists) · [Italiano](IT-UO-Commands-17#entry-api-uo-isobjectexists) · [Español](ES-UO-Commands-17#entry-api-uo-isobjectexists) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isobjectexists) · [日本語](JA-UO-Commands-18#entry-api-uo-isobjectexists) · [한국어](KO-UO-Commands-17#entry-api-uo-isobjectexists)

<a name="entry-api-uo-isobjectexists-uoisobjectexists"></a>
## UO.IsObjectExists

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-isobjectexists-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsObjectExists(object? objID);
```

클라이언트의 로컬 세계에 삭제되지 않은 개체가 있는지 확인합니다.

<a name="entry-api-uo-isobjectexists-매개변수"></a>
### 매개변수

- `objID` — 특정 개체의 필수 serial/ID: int, 16진수 문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type이 아닙니다. 지정되지 않은 이름은 0로 해석됩니다. 이 명령은 새 대상을 열지 않습니다.

<a name="entry-api-uo-isobjectexists-반환값"></a>
### 반환값

int 1 - serial는 이제 로드된 항목 또는 mobile로 확인됩니다. int 0 - 개체가 클라이언트에 알려지지 않았거나 삭제되었거나 별칭이 설정되지 않았습니다. 이는 객체의 존재에 대한 서버 응답이 아닙니다. 가시 영역 외부의 항목이 서버에 존재할 수 있으며 여기에 0가 표시됩니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-isobjectexists-동작"></a>
### 동작

- 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동할 필요도 없습니다.
- 결과는 읽는 순간을 가리킨다. UO.Wait 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.

<a name="entry-api-uo-isobjectexists-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-isobjectexists-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsObjectExists("backpack");
UO.Print("IsObjectExists: " + Convert.ToString(result));
```

<a name="entry-api-uo-isobjectexists-1-배낭이-사용-가능한지-확인---직접-스크립트"></a>
#### 1. 배낭이 사용 가능한지 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수 backpack는 자신의 캐릭터 배낭의 별칭 serial입니다.
- 1는 백팩의 내용물이 이미 완전히 수령되었거나 개봉되었다는 의미가 아닙니다.

```csharp
var present = UO.IsObjectExists("backpack");
if (Truth(present))
{
    UO.Print("Backpack is loaded");
}
else
{
    UO.Print("Backpack is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isobjectexists-2-저장된-serial-다시-확인---스크립트-기능"></a>
#### 2. 저장된 serial 다시 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- target은 특정 serial를 저장합니다. 새로운 값 lasttarget은 이를 대체하지 않습니다.
- 일시정지 500ms 이후에는 객체가 표시되지 않을 수 있으므로 검사가 다시 수행됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    await Delay(500);
    if (Truth(UO.IsObjectExists(target)))
    {
        UO.Print(UO.GetName(target));
    }
    else
    {
        UO.Print("Saved target is no longer loaded");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isobjectexists-3-id-형식과-객체-존재-구별---스크립트-클래스"></a>
#### 3. ID 형식과 객체 존재 구별 - 스크립트 클래스

**매개변수와 실행 흐름:**

- GetSerial는 개체가 없더라도 숫자 1073746484를 0x40001234로 형식화합니다.
- 다음 확인에서만 현재 로컬 세계에 이 serial가 있음을 보고합니다.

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
        var serial = UO.GetSerial("1073746484");
        UO.Print("Serial: " + serial);
        var present = UO.IsObjectExists(serial);
        UO.Print("Present 1/0: " + Convert.ToString(present));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isobjectexists-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-isobjectexists-uoisobjectexistsobjid--uoisobjectexistsany"></a>
#### `UO.IsObjectExists(objID)` — `UO.IsObjectExists(Any)`

**매개변수:** `objID` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-7#helper-77c6b6b10f4b9960).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](KO-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "isobjectexists": return new InjectionValue(bridge.Exists(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isonline"></a>

[Українська](UO-Commands-20#entry-api-uo-isonline) · [Русский](RU-UO-Commands-20#entry-api-uo-isonline) · [English](EN-UO-Commands-16#entry-api-uo-isonline) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isonline) · [Français](FR-UO-Commands-17#entry-api-uo-isonline) · [Italiano](IT-UO-Commands-17#entry-api-uo-isonline) · [Español](ES-UO-Commands-17#entry-api-uo-isonline) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isonline) · [日本語](JA-UO-Commands-18#entry-api-uo-isonline) · [한국어](KO-UO-Commands-17#entry-api-uo-isonline)

<a name="entry-api-uo-isonline-uoisonline"></a>
## UO.IsOnline

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-isonline-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsOnline();
```

현재 세션이 게임 세계에 있는지, 게임 연결이 열려 있는지 확인합니다. 캐릭터 행동 전이나 입장 대기 중에 사용하세요.

<a name="entry-api-uo-isonline-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-isonline-반환값"></a>
### 반환값

int. 1 - 플레이어, 로드된 카드 및 활성 게임 소켓이 동시에 있습니다. 그렇지 않으면 0. 열린 클라이언트 창, 캐릭터 목록 또는 로그인 단계의 TCP 연결은 1를 의미하지 않습니다. 숫자 플래그 int: 1(조건 충족), 0(조건 충족되지 않음). 이는 숫자 플래그입니다. C#에서 결과를 확인하세요!= 0 또는 결과 == 0입니다. int와 true/false 및 if(결과)를 직접 비교하는 것은 허용되지 않습니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-isonline-동작"></a>
### 동작

- 매개변수가 없습니다: serial, type, 캐릭터 이름 및 IP는 전송할 수 없습니다. UO.Online(), UO.Connected(), UO.IsOnline()도 같은 것을 확인하세요. 이는 다른 관리자 프로필이 아닌 해당 세션 소유자의 상태입니다.
- 이 명령은 로컬 상태만 읽습니다. 핑을 보내지 않고, 연결하지 않고, 일시 중지하지 않으며, 인터넷 가용성을 확인하지 않습니다. 읽은 후 연결이 변경될 수 있습니다. 1는 다음 작업의 성공을 보장하지 않습니다.
- UO.Wait에는 밀리초가 걸립니다. 연결이 끊어지면 자동 일시 중지하고 예제 실행을 수동으로 일시 중지합니다. 시간 초과 확인은 일시 중지가 제거된 후에만 계속됩니다. 이러한 명령은 일시 중지를 해제하지 않으며 자동 재연결을 활성화하지 않습니다.

<a name="entry-api-uo-isonline-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-isonline-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsOnline();
UO.Print("IsOnline: " + Convert.ToString(result));
```

<a name="entry-api-uo-isonline-1-게임-스킬을-오프라인으로-수행하지-마세요---직접-스크립트"></a>
#### 1. 게임 스킬을 오프라인으로 수행하지 마세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- false는 0와 동일합니다. return은 Main을 UseSkill로 종료합니다. 스킬 이름인 UseSkill의 유일한 매개변수는 하이드입니다. 1를 사용하면 스크립트는 스킬 사용만을 요청합니다. 결과는 캐릭터와 서버의 상태에 따라 달라집니다.
- 이 명령은 로컬 상태만 읽습니다. 핑을 보내지 않고, 연결하지 않고, 일시 중지하지 않으며, 인터넷 가용성을 확인하지 않습니다. 읽은 후 연결이 변경될 수 있습니다. 1는 다음 작업의 성공을 보장하지 않습니다.

```csharp
if (Truth(Truth(UO.IsOnline()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isonline-2-연결이-없을-때-연결-요청---스크립트-기능"></a>
#### 2. 연결이 없을 때 연결 요청 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0과의 비교는 자동 재연결 설정이 아닌 현재 연결 상태를 확인합니다. 인수가 없는 Connect는 저장된 설정을 사용하고 로그인이 완료될 때까지 기다리지 않습니다. 이미 시작된 로그인 중에 명령을 반복해도 두 번째 세션이 생성되어서는 안 됩니다.
- 이 명령은 로컬 상태만 읽습니다. 핑을 보내지 않고, 연결하지 않고, 일시 중지하지 않으며, 인터넷 가용성을 확인하지 않습니다. 읽은 후 연결이 변경될 수 있습니다. 1는 다음 작업의 성공을 보장하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isonline-3-시간-제한으로-세상이-준비될-때까지-기다리기---시나리오-수업"></a>
#### 3. 시간 제한으로 세상이 준비될 때까지 기다리기 - 시나리오 수업

**매개변수와 실행 흐름:**

- WaitForWorld(timeoutMs)는 내장 명령이 아닌 완전히 표시된 사용자 정의 함수입니다. 5000 — 예산(밀리초), UO.Wait(50) — 확인 간격. 음수 값은 false를 제공합니다. 0 기성 세계만 허용됩니다. Timer는 초를 측정하므로 그 차이에 1000을 곱합니다. 자동 일시중지는 미리 꺼야 하며, 그렇지 않으면 기본 종료됩니다. 이 함수는 Connect를 호출하지 않으며 시간이 만료되어도 시작된 입력을 취소하지 않습니다.
- 이 명령은 로컬 상태만 읽습니다. 핑을 보내지 않고, 연결하지 않고, 일시 중지하지 않으며, 인터넷 가용성을 확인하지 않습니다. 읽은 후 연결이 변경될 수 있습니다. 1는 다음 작업의 성공을 보장하지 않습니다.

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.IsOnline())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isonline-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-isonline-uoisonline--uoisonline"></a>
#### `UO.IsOnline()` — `UO.IsOnline()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.IsOnline`](KO-Runtime-Helpers-E#helper-e487a1d4bacc6e0f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](KO-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int IsOnline() => bridge.IsOnline();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isparalysed"></a>

[Українська](UO-Commands-20#entry-api-uo-isparalysed) · [Русский](RU-UO-Commands-20#entry-api-uo-isparalysed) · [English](EN-UO-Commands-16#entry-api-uo-isparalysed) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isparalysed) · [Français](FR-UO-Commands-17#entry-api-uo-isparalysed) · [Italiano](IT-UO-Commands-17#entry-api-uo-isparalysed) · [Español](ES-UO-Commands-17#entry-api-uo-isparalysed) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isparalysed) · [日本語](JA-UO-Commands-18#entry-api-uo-isparalysed) · [한국어](KO-UO-Commands-17#entry-api-uo-isparalysed)

<a name="entry-api-uo-isparalysed-uoisparalysed"></a>
## UO.IsParalysed

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-isparalysed-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsParalysed();
int UO.IsParalysed(object? value);
```

클라이언트에 알려진 캐릭터의 마비 플래그를 확인합니다.

<a name="entry-api-uo-isparalysed-매개변수"></a>
### 매개변수

- `value` - 선택 사항 serial/ID mobile: 숫자, 16진수 문자열, self, lasttarget 또는 기타 표준 개체 이름 또는 AddObject 이름. 이것은 graphic/type이 아닙니다. 인수가 없으면 self가 사용됩니다. 알 수 없는 이름은 0에서 해결됩니다. 타겟이 열리지 않습니다.

<a name="entry-api-uo-isparalysed-반환값"></a>
### 반환값

숫자 플래그 int: 1 (조건 충족) - 로드됨 mobile에는 플래그 IsParalyzed이 있습니다. 0 (조건이 충족되지 않음) - 플래그 없음, mobile 알 수 없음, 삭제되었거나 개체가 항목입니다. 이는 마비 시간이 아니며 0 결과로 이동 능력을 보장하지 않습니다.

<a name="entry-api-uo-isparalysed-동작"></a>
### 동작

- 마비 플래그를 확인하려면 Paralyzed를 사용하세요. Is/Get, GetParalisa, Frozen 및 GetLocked 옵션은 동일한 플래그를 읽습니다.
- 이 명령은 로컬 데이터만 읽습니다. 마비를 적용하거나 제거하지 않으며, 마비가 끝날 때까지 기다리지 않으며, 서버에 업데이트 요청을 보내지 않습니다.
- 이 명령의 결과는 int 유형입니다. if (value != 0) 또는 if (value == 0)를 사용하세요. true/false 및 C#의 if (값)과의 직접 비교는 허용되지 않습니다. 값은 수량이나 ID이 아닌 플래그의 의미를 유지합니다.

<a name="entry-api-uo-isparalysed-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-isparalysed-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsParalysed();
UO.Print("IsParalysed: " + Convert.ToString(result));
```

<a name="entry-api-uo-isparalysed-1-true---직접-스크립트를-통해-자신을-테스트해-보세요"></a>
#### 1. true - 직접 스크립트를 통해 자신을 테스트해 보세요.

**매개변수와 실행 흐름:**

- 빈 괄호는 self를 선택합니다. 상태는 플래그의 하나의 스냅샷을 저장합니다. true은 수치상수 1입니다.
- false 결과는 벽, 체력 부족 또는 기타 정지 이유를 배제하지 않습니다.

```csharp
var state = UO.IsParalysed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isparalysed-2-선택됨-확인-mobile---스크립트-기능"></a>
#### 2. 선택됨 확인 mobile - 스크립트 기능

**매개변수와 실행 흐름:**

- target은 마지막 타겟의 16진수 문자열 serial을 저장합니다. IsNpc는 플레이어를 포함하여 로드된 mobile인지 확인합니다.
- 인수가 포함된 명령은 대상을 읽습니다. 그녀는 새로운 캐릭터를 선택하거나 변경하지 않습니다 lasttarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsParalysed(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isparalysed-3-마비가-제거될-때까지-제한된-대기---시나리오-수업"></a>
#### 3. 마비가 제거될 때까지 제한된 대기 - 시나리오 수업

**매개변수와 실행 흐름:**

- 100ms 동안 10 이상 일시 중지되지 않습니다. 인수 없이 호출할 때마다 self를 다시 읽습니다.
- 루프 후에는 self 존재 여부를 별도로 확인합니다. 이는 약 1초 동안의 관찰과 명령 실행을 합한 것이며 마비가 완전히 제거된다는 보장은 없습니다.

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
        var attempts = 0;
        while (Truth(Truth(UO.IsParalysed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.IsParalysed()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isparalysed-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-isparalysed-uoisparalysed--uoisparalysed"></a>
#### `UO.IsParalysed()` — `UO.IsParalysed()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsParalysed]`](KO-Runtime-Helpers-A#helper-a91c321795602930).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-1#helper-1fb103c9689c01b3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](KO-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-isparalysed-uoisparalysedvalue--uoisparalysedany"></a>
#### `UO.IsParalysed(value)` — `UO.IsParalysed(Any)`

**매개변수:** `value` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsParalysed]`](KO-Runtime-Helpers-A#helper-a91c321795602930).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-B#helper-bcd8eec7928b096b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](KO-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isparalyzed"></a>

[Українська](UO-Commands-20#entry-api-uo-isparalyzed) · [Русский](RU-UO-Commands-20#entry-api-uo-isparalyzed) · [English](EN-UO-Commands-16#entry-api-uo-isparalyzed) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isparalyzed) · [Français](FR-UO-Commands-17#entry-api-uo-isparalyzed) · [Italiano](IT-UO-Commands-17#entry-api-uo-isparalyzed) · [Español](ES-UO-Commands-17#entry-api-uo-isparalyzed) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isparalyzed) · [日本語](JA-UO-Commands-18#entry-api-uo-isparalyzed) · [한국어](KO-UO-Commands-17#entry-api-uo-isparalyzed)

<a name="entry-api-uo-isparalyzed-uoisparalyzed"></a>
## UO.IsParalyzed

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-isparalyzed-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsParalyzed();
int UO.IsParalyzed(object? objID);
```

클라이언트에 알려진 캐릭터의 마비 플래그를 확인합니다.

<a name="entry-api-uo-isparalyzed-매개변수"></a>
### 매개변수

- `objID` - 선택 사항 serial/ID mobile: 숫자, 16진수 문자열, self, lasttarget 또는 기타 표준 개체 이름 또는 AddObject 이름. 이것은 graphic/type이 아닙니다. 인수가 없으면 self가 사용됩니다. 알 수 없는 이름은 0에서 해결됩니다. 타겟이 열리지 않습니다.

<a name="entry-api-uo-isparalyzed-반환값"></a>
### 반환값

숫자 플래그 int: 1 (조건 충족) - 로드됨 mobile에는 플래그 IsParalyzed이 있습니다. 0 (조건이 충족되지 않음) - 플래그 없음, mobile 알 수 없음, 삭제되었거나 개체가 항목입니다. 이는 마비 시간이 아니며 0 결과로 이동 능력을 보장하지 않습니다.

<a name="entry-api-uo-isparalyzed-동작"></a>
### 동작

- 마비 플래그를 확인하려면 Paralyzed를 사용하세요. Is/Get, GetParalisa, Frozen 및 GetLocked 옵션은 동일한 플래그를 읽습니다.
- 이 명령은 로컬 데이터만 읽습니다. 마비를 적용하거나 제거하지 않으며, 마비가 끝날 때까지 기다리지 않으며, 서버에 업데이트 요청을 보내지 않습니다.
- 이 명령의 결과는 int 유형입니다. if (value != 0) 또는 if (value == 0)를 사용하세요. true/false 및 C#의 if (값)과의 직접 비교는 허용되지 않습니다. 값은 수량이나 ID이 아닌 플래그의 의미를 유지합니다.

<a name="entry-api-uo-isparalyzed-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-isparalyzed-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsParalyzed();
UO.Print("IsParalyzed: " + Convert.ToString(result));
```

<a name="entry-api-uo-isparalyzed-1-true---직접-스크립트를-통해-자신을-테스트해-보세요"></a>
#### 1. true - 직접 스크립트를 통해 자신을 테스트해 보세요.

**매개변수와 실행 흐름:**

- 빈 괄호는 self를 선택합니다. 상태는 플래그의 하나의 스냅샷을 저장합니다. true은 수치상수 1입니다.
- false 결과는 벽, 체력 부족 또는 기타 정지 이유를 배제하지 않습니다.

```csharp
var state = UO.IsParalyzed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isparalyzed-2-선택됨-확인-mobile---스크립트-기능"></a>
#### 2. 선택됨 확인 mobile - 스크립트 기능

**매개변수와 실행 흐름:**

- target은 마지막 타겟의 16진수 문자열 serial을 저장합니다. IsNpc는 플레이어를 포함하여 로드된 mobile인지 확인합니다.
- 인수가 포함된 명령은 대상을 읽습니다. 그녀는 새로운 캐릭터를 선택하거나 변경하지 않습니다 lasttarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsParalyzed(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isparalyzed-3-마비가-제거될-때까지-제한된-대기---시나리오-수업"></a>
#### 3. 마비가 제거될 때까지 제한된 대기 - 시나리오 수업

**매개변수와 실행 흐름:**

- 100ms 동안 10 이상 일시 중지되지 않습니다. 인수 없이 호출할 때마다 self를 다시 읽습니다.
- 루프 후에는 self 존재 여부를 별도로 확인합니다. 이는 약 1초 동안의 관찰과 명령 실행을 합한 것이며 마비가 완전히 제거된다는 보장은 없습니다.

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
        var attempts = 0;
        while (Truth(Truth(UO.IsParalyzed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.IsParalyzed()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isparalyzed-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-isparalyzed-uoisparalyzed--uoisparalyzed"></a>
#### `UO.IsParalyzed()` — `UO.IsParalyzed()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsParalyzed]`](KO-Runtime-Helpers-1#helper-17490af25722c9a0).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-B#helper-b3451cd307baea21).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](KO-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-isparalyzed-uoisparalyzedobjid--uoisparalyzedany"></a>
#### `UO.IsParalyzed(objID)` — `UO.IsParalyzed(Any)`

**매개변수:** `objID` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-f92edbe70ba8eb0f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](KO-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "isparalyzed": return new InjectionValue(bridge.GetLocked(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ispoisoned"></a>

[Українська](UO-Commands-20#entry-api-uo-ispoisoned) · [Русский](RU-UO-Commands-20#entry-api-uo-ispoisoned) · [English](EN-UO-Commands-16#entry-api-uo-ispoisoned) · [Deutsch](DE-UO-Commands-17#entry-api-uo-ispoisoned) · [Français](FR-UO-Commands-17#entry-api-uo-ispoisoned) · [Italiano](IT-UO-Commands-17#entry-api-uo-ispoisoned) · [Español](ES-UO-Commands-17#entry-api-uo-ispoisoned) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-ispoisoned) · [日本語](JA-UO-Commands-18#entry-api-uo-ispoisoned) · [한국어](KO-UO-Commands-17#entry-api-uo-ispoisoned)

<a name="entry-api-uo-ispoisoned-uoispoisoned"></a>
## UO.IsPoisoned

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-ispoisoned-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsPoisoned();
dynamic UO.IsPoisoned(object? objID);
```

캐릭터의 중독 상태를 확인합니다.

<a name="entry-api-uo-ispoisoned-매개변수"></a>
### 매개변수

- `objID` — 표시된 형식의 선택적 개체: serial 숫자/16진수 문자열, self, lasttarget 또는 등록된 이름 AddObject. 이것은 type가 아닙니다. 논쟁 없이 self을 읽으세요. 일부 형식의 알 수 없는 텍스트로 인해 변환 오류가 발생합니다. 전화하기 전에 이름을 확인하세요.

<a name="entry-api-uo-ispoisoned-반환값"></a>
### 반환값

숫자 플래그 int: 1(조건 충족), 0(조건 충족되지 않음). 이것은 숫자 플래그입니다. C#에서 결과를 확인하세요!= 0 또는 결과 == 0입니다. int와 true/false 및 if(결과)를 직접 비교하는 것은 허용되지 않습니다. 1 - mobile에는 IsPoisoned이 있고, 0에는 플래그가 없거나 mobile가 없습니다. 독의 정도와 남은 시간은 반환되지 않습니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-ispoisoned-동작"></a>
### 동작

- 로컬 모델을 읽습니다. 대상을 열지 않고, 상태를 요청하지 않으며, 플래그를 변경하지 않으며, 패킷을 보내지 않습니다. 삭제된 개체는 해당 항목이 사전에서 삭제되기 전에도 누락된 것으로 간주됩니다.
- 결과는 별도의 독서입니다. Exists와 다음 도전 사이에 세상이 바뀔 수도 있습니다. 여러 쿼리는 원자성 스냅샷을 형성하지 않습니다.
- Poisoned/Flying의 경우 프로토콜 버전이 고려됩니다. 최대 7.0.0.0까지 0x04 비트는 독을 의미합니다. 7.0.0.0로 시작하면 비행을 의미하며, 독은 별도로 보관됩니다. Z에서 항공편이 계산되지 않습니다.

<a name="entry-api-uo-ispoisoned-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-ispoisoned-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsPoisoned();
UO.Print("IsPoisoned: " + Convert.ToString(result));
```

<a name="entry-api-uo-ispoisoned-1-자신의-상태를-확인하세요---직접-스크립트"></a>
#### 1. 자신의 상태를 확인하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 빈 괄호는 self로 읽습니다. active는 결과를 한 번 저장합니다. true 및 false는 두 개의 분기를 정의합니다. Print 예시 메시지만 표시됩니다.

```csharp
var active = UO.IsPoisoned();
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

<a name="entry-api-uo-ispoisoned-2-선택한-개체-및-전체-기능-readstate---스크립트-기능"></a>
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
    return UO.IsPoisoned(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ispoisoned-3-05초-만에-변경-사항-확인---스크립트-클래스"></a>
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
        var before = UO.IsPoisoned();
        await Delay(500);
        var after = UO.IsPoisoned();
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
<a name="entry-api-uo-ispoisoned-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-ispoisoned-uoispoisoned--uoispoisoned"></a>
#### `UO.IsPoisoned()` — `UO.IsPoisoned()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsPoisoned]`](KO-Runtime-Helpers-1#helper-18776c6d5ec0923c).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-7#helper-77179be6b00a1085).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](KO-Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Poisoned(serial)
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-ispoisoned-uoispoisonedobjid--uoispoisonedany"></a>
#### `UO.IsPoisoned(objID)` — `UO.IsPoisoned(Any)`

**매개변수:** `objID` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-2#helper-26170c6b86d7e983).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](KO-Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "ispoisoned": return new InjectionValue(bridge.Poisoned(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isrunning"></a>

<a name="entry-api-uo-isrunning-uoisrunning"></a>
## UO.IsRunning

[Українська](UO-Topic-movement#uo-isrunning) · [Русский](RU-UO-Topic-movement#uo-isrunning) · [English](EN-UO-Topic-movement#uo-isrunning) · [Deutsch](DE-UO-Topic-movement#uo-isrunning) · [Français](FR-UO-Topic-movement#uo-isrunning) · [Italiano](IT-UO-Topic-movement#uo-isrunning) · [Español](ES-UO-Topic-movement#uo-isrunning) · [繁體中文](ZH-TW-UO-Topic-movement#uo-isrunning) · [日本語](JA-UO-Topic-movement#uo-isrunning) · [한국어](KO-UO-Topic-movement#uo-isrunning)

<a name="entry-api-uo-isrunning-uo-isrunning-c-시그니처"></a>
<a name="entry-api-uo-isrunning-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsRunning(object? objID);
```

마지막으로 알려진 방향 mobile에서 실행 플래그를 확인합니다.

<a name="entry-api-uo-isrunning-uo-isrunning-매개변수"></a>
<a name="entry-api-uo-isrunning-매개변수"></a>
### 매개변수

- `objID` — 특정 개체의 필수 serial/ID: int, 16진수 문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type이 아닙니다. 지정되지 않은 이름은 0로 해석됩니다. 이 명령은 새 대상을 열지 않습니다. 인수는 필수입니다. 직접 self를 통과하세요.

<a name="entry-api-uo-isrunning-uo-isrunning-반환값"></a>
<a name="entry-api-uo-isrunning-반환값"></a>
### 반환값

int 1 - 로드됨 mobile에는 Direction.Running 속성이 있습니다. int 0 - 속성이 누락되었거나 객체가 mobile가 아니거나 알 수 없거나 삭제되었습니다. 마지막 실행 플래그는 중지 후에도 유지될 수 있습니다. 이는 경로의 활동이 아니며 속도나 남은 걸음 수가 아닙니다. self를 이동하려면 Moving()도 사용하세요.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-isrunning-uo-isrunning-동작"></a>
<a name="entry-api-uo-isrunning-동작"></a>
### 동작

- 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동할 필요도 없습니다.
- 결과는 읽는 순간을 가리킨다. UO.Wait 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.
- 마지막 실행 플래그는 중지 후에도 유지될 수 있습니다. 이는 경로의 활동이 아니며 속도나 남은 걸음 수가 아닙니다. self를 이동하려면 Moving()도 사용하세요.

<a name="entry-api-uo-isrunning-uo-isrunning-독립-실행-c-스크립트"></a>
<a name="entry-api-uo-isrunning-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-isrunning-uo-isrunning-간단한-예제"></a>
<a name="entry-api-uo-isrunning-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsRunning("self");
UO.Print("IsRunning: " + Convert.ToString(result));
```

<a name="entry-api-uo-isrunning-uo-isrunning-1-자신의-상태를-확인하세요---직접-스크립트"></a>
<a name="entry-api-uo-isrunning-1-자신의-상태를-확인하세요---직접-스크립트"></a>
#### 1. 자신의 상태를 확인하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- self 인수는 해당 문자를 명시적으로 선택합니다. 상태 - 1/0에만 해당됩니다.
- 마지막 실행 플래그는 중지 후에도 유지될 수 있습니다. 이는 경로의 활동이 아니며 속도나 남은 걸음 수가 아닙니다. self를 이동하려면 Moving()도 사용하세요.

```csharp
var state = UO.IsRunning("self");
var moving = UO.Moving();
UO.Print("Running flag: " + Convert.ToString(state));
UO.Print("Self movement active: " + Convert.ToString(moving));
```

<a name="entry-api-uo-isrunning-uo-isrunning-2-선택됨-확인-mobile---스크립트-기능"></a>
<a name="entry-api-uo-isrunning-2-선택됨-확인-mobile---스크립트-기능"></a>
#### 2. 선택됨 확인 mobile - 스크립트 기능

**매개변수와 실행 흐름:**

- IsNpc 제목 및 알 수 없는 개체는 제외됩니다. target은 변경되는 lasttarget에 대한 실시간 참조가 아닌 단일 serial을 저장합니다.
- 결과는 Direction.Running 필드를 참조합니다. 클라이언트가 적절한 상태를 수신한 후에만 데이터가 업데이트됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsRunning(target);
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

<a name="entry-api-uo-isrunning-uo-isrunning-3-일시-중지-전과-후의-상태-비교---스크립트-클래스"></a>
<a name="entry-api-uo-isrunning-3-일시-중지-전과-후의-상태-비교---스크립트-클래스"></a>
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
            var before = UO.IsRunning(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsRunning(target);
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
<a name="entry-api-uo-isrunning-uo-isrunning-명령-구현"></a>
<a name="entry-api-uo-isrunning-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-isrunning-uo-isrunning-uoisrunningobjid--uoisrunningany"></a>
<a name="entry-api-uo-isrunning-uoisrunningobjid--uoisrunningany"></a>
#### `UO.IsRunning(objID)` — `UO.IsRunning(Any)`

**매개변수:** `objID` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-5#helper-5e617299a76d225d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun`](KO-Runtime-Helpers-A#helper-a10a815b62b6f713): `bridge.GetRun(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "isrunning": return new InjectionValue(bridge.GetRun(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-isrunning-uo-laststepquseddoor"></a>


