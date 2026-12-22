# UO 명령 6

<a name="entry-api-uo-dye"></a>

[Українська](UO-Commands-06#entry-api-uo-dye) · [Русский](RU-UO-Commands-06#entry-api-uo-dye) · [English](EN-UO-Commands-05#entry-api-uo-dye) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dye) · [Français](FR-UO-Commands-05#entry-api-uo-dye) · [Italiano](IT-UO-Commands-05#entry-api-uo-dye) · [Español](ES-UO-Commands-05#entry-api-uo-dye) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dye) · [日本語](JA-UO-Commands-06#entry-api-uo-dye) · [한국어](KO-UO-Commands-06#entry-api-uo-dye)

<a name="entry-api-uo-dye-uodye"></a>
## UO.Dye

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-dye-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Dye(object? dyeObject);
void UO.Dye(object? dyeObject, object? target);
```

전송된 컬러링 아이템을 사용합니다. 두 번째 인수는 UO.Wait-target 객체를 미리 설정합니다.

<a name="entry-api-uo-dye-매개변수"></a>
### 매개변수

- `dyeObject` — self/backpack/lasttarget/저장된 객체의 객체 일련번호 또는 지원되는 이름입니다. 숫자 문자열과 0x 문자열은 런타임에 의해 해결됩니다.
- `target` - 선택적 개체/serial 다음 대상. 두 번째 인수가 없으면 새 목표가 설정되지 않습니다.

<a name="entry-api-uo-dye-반환값"></a>
### 반환값

void - 반환 값이 없습니다.

<a name="entry-api-uo-dye-동작"></a>
### 동작

- 두 개의 인수 형식은 먼저 WaitTargetObject(target)을 호출한 다음 UseObject(dyeObject)를 호출합니다. 단일 인수 형식은 주어만 사용합니다. 이는 조치를 보내는 것입니다. 색상, 색상권, 합계는 서버에 의해 결정됩니다.

<a name="entry-api-uo-dye-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-dye-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Dye");
UO.Dye(UO.LastObject());
```

<a name="entry-api-uo-dye-1-염색-아이템-사용---다이렉트-스크립트"></a>
#### 1. 염색 아이템 사용 - 다이렉트 스크립트

**매개변수와 실행 흐름:**

- 단일 인수 호출은 대상을 지정하지 않습니다.

```csharp
var dye = UO.LastObject();
if (Truth(UO.Exists(dye)))
{
    UO.Dye(dye);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dye-2-색상이-선택된-대상---스크립트-기능"></a>
#### 2. 색상이 선택된 대상 - 스크립트 기능

**매개변수와 실행 흐름:**

- Target는 염료를 더블클릭하기 전에 배치됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var dye = UO.LastObject();
    var target = UO.LastTarget();
    if (Truth(UO.Exists(dye)) && Truth(UO.Exists(target)))
    {
        UO.Dye(dye, target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dye-3-저장된-이름---스크립트-클래스"></a>
#### 3. 저장된 이름 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이 예에서는 이전에 저장된 이름인 염료와 천을 사용합니다.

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
        if (Truth(UO.Exists("dye")) && Truth(UO.Exists("cloth")))
        {
            UO.Dye("dye", "cloth");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dye-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-dye-uodyedyeobject--uodyeany"></a>
#### `UO.Dye(dyeObject)` — `UO.Dye(Any)`

**매개변수:** `dyeObject` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-2#helper-2425c091fcb37c46).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](KO-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](KO-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.GetLastObject()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](KO-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "dye":

                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));

                    bridge.UseObject(Arg(0, bridge.GetLastObject()));

                    break;
```

<a name="entry-api-uo-dye-uodyedyeobject-target--uodyeanyany"></a>
#### `UO.Dye(dyeObject, target)` — `UO.Dye(Any,Any)`

**매개변수:** `dyeObject` (Any), `target` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-2#helper-2425c091fcb37c46).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](KO-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](KO-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.GetLastObject()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](KO-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "dye":

                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));

                    bridge.UseObject(Arg(0, bridge.GetLastObject()));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-euo2id"></a>

[Українська](UO-Commands-06#entry-api-uo-euo2id) · [Русский](RU-UO-Commands-06#entry-api-uo-euo2id) · [English](EN-UO-Commands-05#entry-api-uo-euo2id) · [Deutsch](DE-UO-Commands-05#entry-api-uo-euo2id) · [Français](FR-UO-Commands-06#entry-api-uo-euo2id) · [Italiano](IT-UO-Commands-05#entry-api-uo-euo2id) · [Español](ES-UO-Commands-05#entry-api-uo-euo2id) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-euo2id) · [日本語](JA-UO-Commands-06#entry-api-uo-euo2id) · [한국어](KO-UO-Commands-06#entry-api-uo-euo2id)

<a name="entry-api-uo-euo2id-uoeuo2id"></a>
## UO.EUO2ID

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-euo2id-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.EUO2ID(object? euo);
```

A=0를 사용하여 기수 26의 EasyUO 리터럴 표기법을 디코딩합니다.

<a name="entry-api-uo-euo2id-매개변수"></a>
### 매개변수

- `euo` — EasyUO 문자열/값. 문자는 대문자로 변환됩니다. 문자가 아닌 문자는 건너뜁니다.

<a name="entry-api-uo-euo2id-반환값"></a>
### 반환값

int — 결과 32 비트 숫자 값; 이것은 16진수 문자열이 아닙니다.

<a name="entry-api-uo-euo2id-동작"></a>
### 동작

- value=value*26+(letter-A)를 순차적으로 계산합니다. 누산기 uint는 검사되지 않은 상태로 실행되므로 오버플로는 32 비트를 둘러쌉니다. 빈 문자열과 문자가 없는 문자열은 0을 제공합니다. 세상의 어떤 물건도 찾지 않습니다.

<a name="entry-api-uo-euo2id-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-euo2id-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.EUO2ID("B");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-euo2id-1-단일-문자-값---직접-스크립트"></a>
#### 1. 단일 문자 값 - 직접 스크립트

**매개변수와 실행 흐름:**

- B는 숫자 1를 인코딩합니다.

```csharp
var value = UO.EUO2ID("B");
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-euo2id-2-문자가-아닌-문자---스크립트-기능"></a>
#### 2. 문자가 아닌 문자 - 스크립트 기능

**매개변수와 실행 흐름:**

- 대소문자는 중요하지 않습니다. 하이픈과 느낌표는 건너뜁니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.EUO2ID("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

<a name="entry-api-uo-euo2id-3-null-항목---스크립트-클래스"></a>
#### 3. Null 항목 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 코드 0; 결과는 발견된 개체를 나타내지 않습니다.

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
        var value = UO.EUO2ID("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-euo2id-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-euo2id-uoeuo2ideuo--uoeuo2idany"></a>
#### `UO.EUO2ID(euo)` — `UO.EUO2ID(Any)`

**매개변수:** `euo` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-B#helper-b32bf6513d81c2d9).
- [`InjectionScript.Runtime.InjectionApiUO.DecodeEasyUoId`](KO-Runtime-Helpers-7#helper-7e2f3bcc3adc75c3): `DecodeEasyUoId(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "euo2id":

                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-euo2inj"></a>

[Українська](UO-Commands-06#entry-api-uo-euo2inj) · [Русский](RU-UO-Commands-06#entry-api-uo-euo2inj) · [English](EN-UO-Commands-05#entry-api-uo-euo2inj) · [Deutsch](DE-UO-Commands-05#entry-api-uo-euo2inj) · [Français](FR-UO-Commands-06#entry-api-uo-euo2inj) · [Italiano](IT-UO-Commands-05#entry-api-uo-euo2inj) · [Español](ES-UO-Commands-05#entry-api-uo-euo2inj) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-euo2inj) · [日本語](JA-UO-Commands-06#entry-api-uo-euo2inj) · [한국어](KO-UO-Commands-06#entry-api-uo-euo2inj)

<a name="entry-api-uo-euo2inj-uoeuo2inj"></a>
## UO.EUO2Inj

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-euo2inj-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.EUO2Inj(object? easyValue);
```

A=0를 사용하여 기수 26의 EasyUO 리터럴 표기법을 디코딩합니다.

<a name="entry-api-uo-euo2inj-매개변수"></a>
### 매개변수

- `easyValue` — EasyUO 문자열/값. 문자는 대문자로 변환됩니다. 문자가 아닌 문자는 건너뜁니다.

<a name="entry-api-uo-euo2inj-반환값"></a>
### 반환값

string는 결과 serial 주입의 16진수 문자열입니다.

<a name="entry-api-uo-euo2inj-동작"></a>
### 동작

- value=value*26+(letter-A)를 순차적으로 계산합니다. 누산기 uint는 검사되지 않은 상태로 실행되므로 오버플로는 32 비트를 둘러쌉니다. 빈 문자열과 문자가 없는 문자열은 0을 제공합니다. 세상의 어떤 물건도 찾지 않습니다.

<a name="entry-api-uo-euo2inj-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-euo2inj-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.EUO2Inj("B");
UO.Print("EUO2Inj: " + Convert.ToString(result));
```

<a name="entry-api-uo-euo2inj-1-단일-문자-값---직접-스크립트"></a>
#### 1. 단일 문자 값 - 직접 스크립트

**매개변수와 실행 흐름:**

- B는 숫자 1를 인코딩합니다.

```csharp
var value = UO.EUO2Inj("B");
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-euo2inj-2-문자가-아닌-문자---스크립트-기능"></a>
#### 2. 문자가 아닌 문자 - 스크립트 기능

**매개변수와 실행 흐름:**

- 대소문자는 중요하지 않습니다. 하이픈과 느낌표는 건너뜁니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.EUO2Inj("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

<a name="entry-api-uo-euo2inj-3-null-항목---스크립트-클래스"></a>
#### 3. Null 항목 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 코드 0; 결과는 발견된 개체를 나타내지 않습니다.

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
        var value = UO.EUO2Inj("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-euo2inj-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-euo2inj-uoeuo2injeasyvalue--uoeuo2injany"></a>
#### `UO.EUO2Inj(easyValue)` — `UO.EUO2Inj(Any)`

**매개변수:** `easyValue` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.EUO2Inj`](KO-Runtime-Helpers-7#helper-799f5b754d15a611).
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `easyValue.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToHex`](KO-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(unchecked((int)value))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string EUO2Inj(InjectionValue easyValue)

        {

            uint value = 0;

            foreach (char c in easyValue.ToString().ToUpperInvariant())

            {

                if (c < 'A' || c > 'Z')

                    continue;

                value = unchecked(value * 26 + (uint)(c - 'A'));

            }

            return NumberConversions.ToHex(unchecked((int)value));

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-euo2type"></a>

[Українська](UO-Commands-07#entry-api-uo-euo2type) · [Русский](RU-UO-Commands-07#entry-api-uo-euo2type) · [English](EN-UO-Commands-05#entry-api-uo-euo2type) · [Deutsch](DE-UO-Commands-05#entry-api-uo-euo2type) · [Français](FR-UO-Commands-06#entry-api-uo-euo2type) · [Italiano](IT-UO-Commands-05#entry-api-uo-euo2type) · [Español](ES-UO-Commands-05#entry-api-uo-euo2type) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-euo2type) · [日本語](JA-UO-Commands-06#entry-api-uo-euo2type) · [한국어](KO-UO-Commands-06#entry-api-uo-euo2type)

<a name="entry-api-uo-euo2type-uoeuo2type"></a>
## UO.EUO2Type

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-euo2type-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.EUO2Type(object? euo);
```

A=0를 사용하여 기수 26의 EasyUO 리터럴 표기법을 디코딩합니다.

<a name="entry-api-uo-euo2type-매개변수"></a>
### 매개변수

- `euo` — EasyUO 문자열/값. 문자는 대문자로 변환됩니다. 문자가 아닌 문자는 건너뜁니다.

<a name="entry-api-uo-euo2type-반환값"></a>
### 반환값

int — 결과 32 비트 숫자 값; 이것은 16진수 문자열이 아닙니다.

<a name="entry-api-uo-euo2type-동작"></a>
### 동작

- value=value*26+(letter-A)를 순차적으로 계산합니다. 누산기 uint는 검사되지 않은 상태로 실행되므로 오버플로는 32 비트를 둘러쌉니다. 빈 문자열과 문자가 없는 문자열은 0을 제공합니다. 세상의 어떤 물건도 찾지 않습니다.

<a name="entry-api-uo-euo2type-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-euo2type-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.EUO2Type("B");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-euo2type-1-단일-문자-값---직접-스크립트"></a>
#### 1. 단일 문자 값 - 직접 스크립트

**매개변수와 실행 흐름:**

- B는 숫자 1를 인코딩합니다.

```csharp
var value = UO.EUO2Type("B");
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-euo2type-2-문자가-아닌-문자---스크립트-기능"></a>
#### 2. 문자가 아닌 문자 - 스크립트 기능

**매개변수와 실행 흐름:**

- 대소문자는 중요하지 않습니다. 하이픈과 느낌표는 건너뜁니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.EUO2Type("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

<a name="entry-api-uo-euo2type-3-null-항목---스크립트-클래스"></a>
#### 3. Null 항목 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 코드 0; 결과는 발견된 개체를 나타내지 않습니다.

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
        var value = UO.EUO2Type("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-euo2type-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-euo2type-uoeuo2typeeuo--uoeuo2typeany"></a>
#### `UO.EUO2Type(euo)` — `UO.EUO2Type(Any)`

**매개변수:** `euo` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-C#helper-ce33b78a55472106).
- [`InjectionScript.Runtime.InjectionApiUO.DecodeEasyUoId`](KO-Runtime-Helpers-7#helper-7e2f3bcc3adc75c3): `DecodeEasyUoId(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "euo2id":

                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-easyobject"></a>

[Українська](UO-Commands-07#entry-api-uo-easyobject) · [Русский](RU-UO-Commands-07#entry-api-uo-easyobject) · [English](EN-UO-Commands-05#entry-api-uo-easyobject) · [Deutsch](DE-UO-Commands-05#entry-api-uo-easyobject) · [Français](FR-UO-Commands-06#entry-api-uo-easyobject) · [Italiano](IT-UO-Commands-05#entry-api-uo-easyobject) · [Español](ES-UO-Commands-05#entry-api-uo-easyobject) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-easyobject) · [日本語](JA-UO-Commands-06#entry-api-uo-easyobject) · [한국어](KO-UO-Commands-06#entry-api-uo-easyobject)

<a name="entry-api-uo-easyobject-uoeasyobject"></a>
## UO.EasyObject

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-easyobject-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.EasyObject(object? name);
void UO.EasyObject(object? name, object? @object);
```

대화형 대상 쿼리 없이 개체 이름을 저장합니다.

<a name="entry-api-uo-easyobject-매개변수"></a>
### 매개변수

- `name` — string로 확인되는 런타임 개체 항목의 이름입니다.
- `object` - 선택사항 serial/링크. 그렇지 않으면 GetLastObject가 보존됩니다.

<a name="entry-api-uo-easyobject-반환값"></a>
### 반환값

void - 반환 값이 없습니다.

<a name="entry-api-uo-easyobject-동작"></a>
### 동작

- State.Objects.Set는 이름 항목을 대체합니다. 단일 인수 형식은 LastTarget 대신 마지막으로 사용된 개체를 사용합니다. 이 분기에서는 세계에 객체가 있는지 별도로 확인하지 않습니다.

<a name="entry-api-uo-easyobject-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-easyobject-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.EasyObject");
UO.EasyObject("last-used");
```

<a name="entry-api-uo-easyobject-1-마지막-개체-저장---직접-스크립트"></a>
#### 1. 마지막 개체 저장 - 직접 스크립트

**매개변수와 실행 흐름:**

- 이름은 현재 LastObject에 부여됩니다.

```csharp
UO.EasyObject("last-used");
```

<a name="entry-api-uo-easyobject-2-자신을-구하세요---스크립트-기능"></a>
#### 2. 자신을 구하세요 - 스크립트 기능

**매개변수와 실행 흐름:**

- 두 개의 인수 형식은 전달된 serial를 유지합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.EasyObject("me", UO.Self());
    return null;
}
```

<a name="entry-api-uo-easyobject-3-임시-항목-삭제---스크립트-클래스"></a>
#### 3. 임시 항목 삭제 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Forget는 저장된 이름 연관만 삭제합니다.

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
        UO.EasyObject("temporary", UO.Self());
        UO.Forget("temporary");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-easyobject-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-easyobject-uoeasyobjectname--uoeasyobjectany"></a>
#### `UO.EasyObject(name)` — `UO.EasyObject(Any)`

**매개변수:** `name` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-D#helper-dd4b65ede3d144f8).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](KO-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](KO-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "easyobject":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());

                    break;
```

<a name="entry-api-uo-easyobject-uoeasyobjectname-object--uoeasyobjectanyany"></a>
#### `UO.EasyObject(name, object)` — `UO.EasyObject(Any,Any)`

**매개변수:** `name` (Any), `object` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-D#helper-dd4b65ede3d144f8).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](KO-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](KO-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "easyobject":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-emoteaction"></a>

[Українська](UO-Commands-07#entry-api-uo-emoteaction) · [Русский](RU-UO-Commands-07#entry-api-uo-emoteaction) · [English](EN-UO-Commands-05#entry-api-uo-emoteaction) · [Deutsch](DE-UO-Commands-06#entry-api-uo-emoteaction) · [Français](FR-UO-Commands-06#entry-api-uo-emoteaction) · [Italiano](IT-UO-Commands-05#entry-api-uo-emoteaction) · [Español](ES-UO-Commands-06#entry-api-uo-emoteaction) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-emoteaction) · [日本語](JA-UO-Commands-06#entry-api-uo-emoteaction) · [한국어](KO-UO-Commands-06#entry-api-uo-emoteaction)

<a name="entry-api-uo-emoteaction-uoemoteaction"></a>
## UO.EmoteAction

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-emoteaction-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.EmoteAction(object? action);
```

캐릭터 액션/애니메이션 문자열 이름을 GameActions.EmoteAction로 보냅니다.

<a name="entry-api-uo-emoteaction-매개변수"></a>
### 매개변수

- `action` — 인사나 경례와 같은 동작 이름. string로 변환되었습니다. 동작 인식은 GameActions에 의해 수행됩니다.

<a name="entry-api-uo-emoteaction-반환값"></a>
### 반환값

void - 반환 값이 없습니다.

<a name="entry-api-uo-emoteaction-동작"></a>
### 동작

- 이것은 잡지에 문구를 인쇄하는 것이 아니라 캐릭터 액션입니다. 이 명령은 서버 확인을 반환하지 않으며 애니메이션을 기다리지 않습니다.

<a name="entry-api-uo-emoteaction-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-emoteaction-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.EmoteAction");
UO.EmoteAction("bow");
```

<a name="entry-api-uo-emoteaction-1-활---직접-스크립트"></a>
#### 1. 활 - 직접 스크립트

**매개변수와 실행 흐름:**

- 액션 이름은 활입니다.

```csharp
UO.EmoteAction("bow");
```

<a name="entry-api-uo-emoteaction-2-환영합니다--스크립트-기능"></a>
#### 2. 환영합니다 — 스크립트 기능

**매개변수와 실행 흐름:**

- 작업 이름 경례가 전달되었습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.EmoteAction("salute");
    return null;
}
```

<a name="entry-api-uo-emoteaction-3-변수의-이름---스크립트-클래스"></a>
#### 3. 변수의 이름 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 작업 문자열은 개체 대상을 할당하지 않고 전달됩니다.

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
        var action = "bow";
        UO.EmoteAction(action);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-emoteaction-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-emoteaction-uoemoteactionaction--uoemoteactionany"></a>
#### `UO.EmoteAction(action)` — `UO.EmoteAction(Any)`

**매개변수:** `action` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-B#helper-b444e90bbe174b77).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EmoteAction`](KO-Runtime-Helpers-5#helper-51064afdc3c824fd): `bridge.EmoteAction(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "emoteaction": bridge.EmoteAction(Text(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-emptycontainer"></a>

[Українська](UO-Commands-07#entry-api-uo-emptycontainer) · [Русский](RU-UO-Commands-07#entry-api-uo-emptycontainer) · [English](EN-UO-Commands-05#entry-api-uo-emptycontainer) · [Deutsch](DE-UO-Commands-06#entry-api-uo-emptycontainer) · [Français](FR-UO-Commands-06#entry-api-uo-emptycontainer) · [Italiano](IT-UO-Commands-06#entry-api-uo-emptycontainer) · [Español](ES-UO-Commands-06#entry-api-uo-emptycontainer) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-emptycontainer) · [日本語](JA-UO-Commands-06#entry-api-uo-emptycontainer) · [한국어](KO-UO-Commands-06#entry-api-uo-emptycontainer)

<a name="entry-api-uo-emptycontainer-uoemptycontainer"></a>
## UO.EmptyContainer

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-emptycontainer-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.EmptyContainer(object? delay);
int UO.EmptyContainer(object? delay, object? source);
int UO.EmptyContainer(object? delay, object? source, object? destination);
```

상자, 가방, 시체 등의 직접적인 내용물을 모두 지정된 용기로 옮깁니다. 첫 번째 매개변수는 항상 밀리초 단위의 지연입니다. 소스가 지정되지 않으면 로컬 범위가 나타납니다. 소스 컨테이너를 선택합니다. 기본 목적지는 현재 캐릭터의 배낭입니다.

<a name="entry-api-uo-emptycontainer-매개변수"></a>
### 매개변수

- `delay` — 첫 번째 필수 매개변수: 전송 간 지연(밀리초). 예를 들어 350 - 0,35 초입니다. 정수 값이 사용됩니다. 부정적인 것은 0로 줄어듭니다. GrabDelay는 이 지연에 별도로 추가되지 않습니다. 다음 줄이 마지막 요청을 따라잡지 않도록 마지막 일시 중지가 저장됩니다.
- `source` — 두 번째 선택적 매개변수: 소스 컨테이너의 serial, 숫자/16진수 문자열 또는 저장된 개체 이름. lastobject, lastcontainer, lasttarget, lastcorpse, backpack/my가 지원됩니다. 매개변수가 없거나 0와 같으면 십자선이 나타납니다. 컨테이너 아이템이나 시체를 선택하세요. Esc는 작업을 취소합니다.
- `destination` - 세 번째 선택적 매개변수는 serial 또는 대상 컨테이너의 저장된 이름입니다. backpack/self/my 캐릭터의 배낭을 선택하세요. receiving/catchbag 설치된 SetCatchBag 컨테이너(또는 설치되지 않은 경우 배낭)를 선택합니다. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus는 액세스 가능한 컨테이너로 확인되는 경우 유효합니다. 알 수 없거나 설정되지 않은 별칭으로 인해 오류가 발생합니다. 매개변수가 지정되지 않으면 배낭이 사용됩니다. receiving 컨테이너 설정은 이 선택을 변경하지 않습니다. 대상은 존재해야 하며 소스와 달라야 합니다. Ground/0는 여기서 유효한 대상 컨테이너가 아닙니다.

<a name="entry-api-uo-emptycontainer-반환값"></a>
### 반환값

int: 1 소스가 비어 있지 않았고 선택한 각 직접 항목에 대해 전송 요청을 보낼 수 있는 경우; 0 소스가 비어 있거나, 범위가 취소되었거나, 대상이 올바르지 않거나, 다운로드 시간이 초과되었거나, 부분/전체 전송 실패가 발생한 경우입니다. 이는 클라이언트 요청의 결과이지 서버에서 비움을 확인했다는 보장은 없습니다.

<a name="entry-api-uo-emptycontainer-동작"></a>
### 동작

- 정확한 형식: EmptyContainer(지연), EmptyContainer(지연, 소스), EmptyContainer(지연, 소스, 대상). 표준 접두사를 사용하는 게임 채팅: ,emptycontainer 350; 스크립트에서: UO.EmptyContainer(350).
- 조준 시 명령은 선택, 취소 또는 비상 정지를 기다립니다. 클라이언트는 계속해서 이미지와 네트워크를 업데이트합니다. Esc는 캐리를 보내지 않고 이전 개체를 사용하지 않으며 0를 반환합니다. 다른 조준경이 이 선택 사항을 대체하는 경우 작업도 취소됩니다.
- 콘텐츠가 아직 다운로드되지 않은 경우 클라이언트는 소스를 열고 서버가 응답할 때까지 3000 ms까지 기다립니다. 클라이언트에서 숨겨진 콘텐츠는 서버 데이터를 얻지 않으면 전송할 수 없습니다. 접근할 수 없거나 상자가 너무 멀거나 서버가 금지되면 다른 상자를 선택하는 대신 실패하게 됩니다.
- 데이터를 받은 후 직접 항목 목록이 생성됩니다. 각 스택은 한 번에 하나의 캡처 및 재설정 요청을 통해 전체적으로 마이그레이션됩니다. 동봉된 가방은 완전히 휴대됩니다. 그 내용은 별도로 검색되지 않습니다. 나중에 추가된 새 항목은 현재 목록에 포함되지 않습니다.
- 각 요청 전에 해당 항목이 원래 컨테이너에 아직 있는지 다시 확인합니다. 컨테이너 자체 또는 자체 하위 컨테이너를 중첩할 수 없습니다. 커서가 다른 항목에 의해 점유되어 있는 경우 명령은 사용자를 대신하여 커서를 재설정하지 않습니다.
- 누락된 목적지 컨테이너는 배낭으로 대체되지 않습니다. 1 결과는 서버가 모든 작업을 수락했다는 의미는 아닙니다. 필요한 경우 서버를 업데이트한 후 내용을 확인하세요. 비상 정지는 대기를 중단합니다. 이미 전송된 작업은 롤백되지 않습니다.
- 알 수 없는 저장된 이름이나 잘못된 인수 형식으로 인해 0 반환이 아닌 API 오류가 발생합니다. 이를 유효한 serial 누락 개체와 구별하세요. 이에 대해 작업은 0를 반환합니다.

<a name="entry-api-uo-emptycontainer-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-emptycontainer-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.EmptyContainer(350);
UO.Print("EmptyContainer: " + Convert.ToString(result));
```

<a name="entry-api-uo-emptycontainer-1-조준경이-있는-상자나-시체를-선택하고-배낭으로-옮깁니다---직접-스크립트"></a>
#### 1. 조준경이 있는 상자나 시체를 선택하고 배낭으로 옮깁니다. - 직접 스크립트

**매개변수와 실행 흐름:**

- 유일한 매개변수인 Delay=350는 간격 350 ms를 지정합니다. 소스가 누락되어 십자선이 나타납니다.
- 목적지도 누락되었습니다. 내용물이 캐릭터의 배낭으로 이동합니다. 그 안에 있는 하나의 항목이 아니라 용기/시체 자체를 선택하십시오.
- 전송된 내용은 1 또는 0을 수신합니다. 0의 의미는 취소, 공허함, 실패를 결합합니다. 자세한 내용은 잡지를 참조하세요.

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-emptycontainer-2-유명한-가슴부터-스코프-없는-백팩까지---스크립트-기능"></a>
#### 2. 유명한 가슴부터 스코프 없는 백팩까지 - 스크립트 기능

**매개변수와 실행 흐름:**

- 지연=350; 소스는 가슴의 실제 serial입니다. 대략적인 ID를 귀하의 것으로 바꾸세요. 광경은 나타나지 않습니다.
- 세 번째 매개변수는 지정되지 않았으므로 대상=backpack입니다. 모든 종류의 직접 아이템과 풀 스택이 이월에 포함됩니다.
- Print에는 항목 수나 서버의 확인이 아닌 클라이언트의 제출 결과가 표시됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var source = "0x40001234";
    var sent = UO.EmptyContainer(350, source);
    UO.Print("Client request result: " + Convert.ToString(sent));
    return null;
}
```

<a name="entry-api-uo-emptycontainer-3-선택한-두-컨테이너-사이---스크립트-클래스"></a>
#### 3. 선택한 두 컨테이너 사이 - 스크립트 클래스

**매개변수와 실행 흐름:**

- AddObject 매개변수가 하나 있으면 개체를 선택하라는 메시지가 표시되고 해당 이름이 저장됩니다. 두 가지 선택이 순차적으로 이루어집니다.
- 유 EmptyContainer delay=350; 소스=source_bag; 목적지=destination_bag. 세 번째 매개변수는 배낭 대신 특정 가방을 지정합니다.
- 이름은 다른 컨테이너를 참조해야 합니다. 취소된 AddObject는 이름의 이전 의미를 제거하므로 이전 가방이 실수로 사용되는 일이 없습니다.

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
        UO.Print("Select source");
        UO.AddObject("source_bag");
        UO.Print("Select destination");
        UO.AddObject("destination_bag");
        var sent = UO.EmptyContainer(350, "source_bag", "destination_bag");
        UO.Print("Client request result: " + Convert.ToString(sent));
        return null;
    }
}
```

<a name="entry-api-uo-emptycontainer-4-마지막으로-열린-컨테이너부터-특정-상자까지---직접-스크립트"></a>
#### 4. 마지막으로 열린 컨테이너부터 특정 상자까지 - 직접 스크립트

**매개변수와 실행 흐름:**

- Delay=500 — 0.5초 간격. source=lastcontainer - 이 클라이언트에서 서버가 연 마지막 컨테이너입니다.
- 목적지 - 가슴의 명시적인 ID; 예를 교체하십시오. lastcontainer 및 lastobject는 마지막으로 열린 컨테이너와 마지막으로 사용된 개체라는 의미가 다릅니다.
- 시작하기 전에 마지막으로 열어본 소스가 필요한 소스인지 확인하세요. 캐리는 중첩된 백을 재귀적으로 열지 않습니다.

```csharp
var destination = "0x40005678";
UO.EmptyContainer(500, "lastcontainer", destination);
```

<a name="entry-api-uo-emptycontainer-5-소스를-눈으로-선택하고-목적지를-미리-지정---스크립트-기능"></a>
#### 5. 소스를 눈으로 선택하고 목적지를 미리 지정 - 스크립트 기능

**매개변수와 실행 흐름:**

- 지연=350; source=0는 세 번째 매개변수를 전달하는 기능을 유지하면서 구체적으로 범위를 호출합니다.
- 목적지=저장소는 이전에 저장된 상자를 가리킵니다. 소스를 선택하면 콘텐츠가 해당 소스로 전송됩니다.
- Esc는 래핑 없이 sent=0를 반환합니다. 스토리지를 알 수 없거나 존재하지 않는 경우 다른 컨테이너가 자동으로 선택되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddObject("storage", "0x40005678");
    var sent = UO.EmptyContainer(350, 0, "storage");
    return null;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-emptycontainer-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-emptycontainer-uoemptycontainerdelay--uoemptycontainerany"></a>
#### `UO.EmptyContainer(delay)` — `UO.EmptyContainer(Any)`

**매개변수:** `delay` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](KO-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<a name="entry-api-uo-emptycontainer-uoemptycontainerdelay-source--uoemptycontaineranyany"></a>
#### `UO.EmptyContainer(delay, source)` — `UO.EmptyContainer(Any,Any)`

**매개변수:** `delay` (Any), `source` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](KO-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<a name="entry-api-uo-emptycontainer-uoemptycontainerdelay-source-destination--uoemptycontaineranyanyany"></a>
#### `UO.EmptyContainer(delay, source, destination)` — `UO.EmptyContainer(Any,Any,Any)`

**매개변수:** `delay` (Any), `source` (Any), `destination` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](KO-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-energyresist"></a>

[Українська](UO-Commands-07#entry-api-uo-energyresist) · [Русский](RU-UO-Commands-07#entry-api-uo-energyresist) · [English](EN-UO-Commands-05#entry-api-uo-energyresist) · [Deutsch](DE-UO-Commands-06#entry-api-uo-energyresist) · [Français](FR-UO-Commands-06#entry-api-uo-energyresist) · [Italiano](IT-UO-Commands-06#entry-api-uo-energyresist) · [Español](ES-UO-Commands-06#entry-api-uo-energyresist) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-energyresist) · [日本語](JA-UO-Commands-06#entry-api-uo-energyresist) · [한국어](KO-UO-Commands-06#entry-api-uo-energyresist)

<a name="entry-api-uo-energyresist-uoenergyresist"></a>
## UO.EnergyResist

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-energyresist-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.EnergyResist();
```

현재 캐릭터의 저항장인 에너지를 읽습니다.

<a name="entry-api-uo-energyresist-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-energyresist-반환값"></a>
### 반환값

int는 클라이언트 모델의 서명된 상태 값, -32768..32767입니다. 음수 값이 유지됩니다. 0는 실제 저항, 데이터 부족 또는 플레이어 누락/파괴일 수 있습니다. GetResist는 알 수 없는 선택기에 대해 0도 제공합니다. bool, ID, 스킬 한계나 저항 한계가 아닙니다. 1는 성공이 아닌 1점을 의미합니다.

<a name="entry-api-uo-energyresist-동작"></a>
### 동작

- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- 게임 스레드에서 읽으면 Player가 필요합니다.EnergyResistance 현재 플레이어가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 장비가 정렬되지 않고, 보너스가 다시 계산되지 않으며, 상태가 요청되지 않으며, 업데이트를 기다리지 않습니다. 현재 유령은 파괴된 플레이어와 동일하지 않습니다.
- 요소 필드는 확장된 CharacterStatus (0x11), type >= 4로 제공됩니다. 명령 자체는 서버 시대를 확인하지 않습니다. 이러한 필드가 없는 압축/이전 상태는 이전 캐시를 그대로 유지합니다. 새 플레이어는 처음에는 0입니다. 독 저항은 Poisoned 플래그가 아닙니다. 또한 주문 저항 스킬도 아닙니다.
- CharacterStatus는 이름, 체력, 자신의 특성을 변경하기 전에 필요한 신체를 확인한 다음 각 저항 단어를 서명된 Int16으로 변환합니다. 잘린 필수 본문은 이전 데이터를 변경하지 않습니다. 선택적 꼬리 type 6는 동일한 규칙을 유지합니다. 저항 명령은 최대 한계를 읽지 않습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.
- 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다. C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-energyresist-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-energyresist-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.EnergyResist();
UO.Print("EnergyResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-energyresist-1-저장된-값-인쇄---직접-스크립트"></a>
#### 1. 저장된 값 인쇄 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값은 한 번의 호출 결과를 저장합니다. Convert.ToString는 로그 번호의 형식을 지정합니다. 논쟁은 없습니다. 자신의 성격을 읽을 수 있습니다.

```csharp
var value = UO.EnergyResist();
UO.Print("EnergyResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-energyresist-2-두-이미지-비교---스크립트-기능"></a>
#### 2. 두 이미지 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 전후 사이에는 UO.Wait(500) 밀리초가 있습니다. 차이는 음수가 될 수 있습니다. 중간 업데이트가 누락될 수 있습니다. 일시 정지는 지연 API이 아닌 예를 나타냅니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.EnergyResist();
    await Delay(500);
    var after = UO.EnergyResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-energyresist-3-최소-저항-테스트-기능-완료---스크립트-클래스"></a>
#### 3. 최소 저항 테스트 기능 완료 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 최소=50는 클라이언트 제한이 아닌 요구 사항의 예입니다. ResistanceAtLeast는 누락된 플레이어를 거부하고 하나의 값을 읽고 bool를 반환합니다: true 또는 값 >= 최소인 경우 false. 저항 자체는 bool가 아닙니다. 함수는 아래에 완전히 선언되어 있습니다.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.EnergyResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-energyresist-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-energyresist-uoenergyresist--uoenergyresist"></a>
#### `UO.EnergyResist()` — `UO.EnergyResist()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-E#helper-eb80d9c1ba6cced9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](KO-Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "energyresist": return new InjectionValue(bridge.EnergyResistance);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equip"></a>

[Українська](UO-Commands-07#entry-api-uo-equip) · [Русский](RU-UO-Commands-07#entry-api-uo-equip) · [English](EN-UO-Commands-05#entry-api-uo-equip) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equip) · [Français](FR-UO-Commands-06#entry-api-uo-equip) · [Italiano](IT-UO-Commands-06#entry-api-uo-equip) · [Español](ES-UO-Commands-06#entry-api-uo-equip) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equip) · [日本語](JA-UO-Commands-06#entry-api-uo-equip) · [한국어](KO-UO-Commands-06#entry-api-uo-equip)

<a name="entry-api-uo-equip-uoequip"></a>
## UO.Equip

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-equip-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Equip(object? layer, object? id);
```

선택한 아이템을 캐릭터의 지정된 레이어에 장착합니다.

<a name="entry-api-uo-equip-매개변수"></a>
### 매개변수

- `layer` - 레이어 번호(예: 1 - 오른쪽, 2 - 왼쪽) Equip 및 Unequip도 "Rhand"와 같은 레이어 이름을 허용합니다. WearItem는 숫자 레이어를 사용합니다. 레이어는 아이템의 웨어러블 레이어와 일치해야 합니다. graphic도 아니고 ID도 아닙니다.
- `id` - 로드된 특정 항목의 ID: 정수, 16진수 문자열, "lasttarget" 또는 이름 AddObject. 이것은 type가 아닙니다. 0x0F5E가 먼저 graphic의 검을 찾고 ID로 가져오는 예입니다.

<a name="entry-api-uo-equip-반환값"></a>
### 반환값

숫자 플래그 int: 1 (조건 충족) - 로컬 작업 허용, 0 (조건 충족 안 됨) - 거부. 이는 서버 확인도 아니고 ID도 아니고, 수량도 아닙니다. 나중에 서버가 실패할 수 있습니다. 답변 후 실제 장비를 확인하세요.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-equip-동작"></a>
### 동작

- 로드된 항목과 자유로운 손 드래그가 필요합니다. 제거할 때는 실제 배낭 self가 필요하며 예비 배낭 GrabBag은 사용되지 않습니다. 알 수 없거나 파손되었거나 부적합한 품목은 거부됩니다. 다른 사람의 항목은 UnequipItems를 통해 제거할 수 없습니다. 세트는 원자성 트랜잭션이 아닙니다.
- EquipItems/UnequipItems는 승인된 작업 이후 다음 요소 이전에 DressSpeed를 적용합니다. Disarm/Undress - 각 점유 레이어 다음. 출금은 캐리가 허용되는 경우 DropDelay를 추가로 존중합니다. 다른 런타임의 동일한 설정은 변경되지 않습니다. 가속은 서버 제한을 ​​무시하지 않습니다.
- 잘못된 호출 형식, 알 수 없는 레이어 이름 또는 숫자로 변환할 수 없는 값으로 인해 0 대신 스크립트 오류가 발생할 수 있습니다. 장비 스냅샷에는 이미 로드된 데이터만 포함됩니다. 어시스턴트에서는 ChangeAndConfirm 레이어=1가 오른손입니다. 또 다른 점은 실제 레이어를 전달하는 것입니다.
- [UO.EquipItems](KO-UO-Commands-06#entry-api-uo-equipitems) · [UO.UnequipItems](KO-UO-Commands-26#entry-api-uo-unequipitems) · [UO.DressSpeed](KO-UO-Commands-05#entry-api-uo-dressspeed) · [UO.DropDelay](KO-UO-Commands-05#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](KO-UO-Commands-20#entry-api-uo-objatlayerex)

<a name="entry-api-uo-equip-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-equip-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

```csharp
int item = UO.LastTarget();
if (item != 0)
    UO.Print("Accepted flag: " + UO.Equip(1, item));
```

<a name="entry-api-uo-equip-1-equip---하나의-선택된-항목-또는-레이어---직접-스크립트"></a>
#### 1. Equip - 하나의 선택된 항목 또는 레이어 - 직접 스크립트

**매개변수와 실행 흐름:**

- 먼저, 게임에서 적절한 항목을 선택하세요: lasttarget - ID. Equip/WearItem 예에서 1 레이어에는 보조 무기가 필요합니다. Unequip(1)는 오른손을 제거합니다. Disarm/Undress 자체 고정 레이어를 사용하여 작동합니다. 거절 후에는 자동 재생이 되지 않습니다.

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.Equip(1, item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equip-2-equip---두-개의-항목을-저장하고-id---스크립트-기능"></a>
#### 2. Equip - 두 개의 항목을 저장하고 ID - 스크립트 기능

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
    var firstOk = UO.Equip(1, first);
    var secondOk = UO.Equip(2, second);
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

<a name="entry-api-uo-equip-3-equip---대기가-제한된-전체-기능---스크립트-클래스"></a>
#### 3. Equip - 대기가 제한된 전체 기능 - 스크립트 클래스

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

        if (!(Truth(UO.Equip(layer, item))))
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
<a name="entry-api-uo-equip-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-equip-uoequiplayer-id--uoequipanyany"></a>
#### `UO.Equip(layer, id)` — `UO.Equip(Any,Any)`

**매개변수:** `layer` (Any/String), `id` (Any/Integer/String)

**결과:** `int` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-D#helper-de65dd14de7e6575).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](KO-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](KO-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(Arg(0), Arg(1))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "equip":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Equip(Text(0), Arg(1)) : bridge.Equip(Arg(0), Arg(1)));
```

<a name="entry-api-uo-equip-uoequiplayer-id--uoequipstringinteger"></a>
#### `UO.Equip(layer, id)` — `UO.Equip(String,Integer)`

**매개변수:** `layer` (Any/String), `id` (Any/Integer/String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](KO-Runtime-Helpers-9#helper-9d5e9b97e85974f0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](KO-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(ConvertLayer(layer), id)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](KO-Runtime-Helpers-6#helper-690790caec713dac): `ConvertLayer(layer)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Equip(string layer, int id) => bridge.Equip(ConvertLayer(layer), id);
```

<a name="entry-api-uo-equip-uoequiplayer-id--uoequipstringstring"></a>
#### `UO.Equip(layer, id)` — `UO.Equip(String,String)`

**매개변수:** `layer` (Any/String), `id` (Any/Integer/String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](KO-Runtime-Helpers-F#helper-fc00d50d9cab870e).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](KO-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(layer, GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Equip(string layer, string id) => Equip(layer, GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equipdressset"></a>

[Українська](UO-Commands-07#entry-api-uo-equipdressset) · [Русский](RU-UO-Commands-07#entry-api-uo-equipdressset) · [English](EN-UO-Commands-05#entry-api-uo-equipdressset) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equipdressset) · [Français](FR-UO-Commands-06#entry-api-uo-equipdressset) · [Italiano](IT-UO-Commands-06#entry-api-uo-equipdressset) · [Español](ES-UO-Commands-06#entry-api-uo-equipdressset) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equipdressset) · [日本語](JA-UO-Commands-06#entry-api-uo-equipdressset) · [한국어](KO-UO-Commands-06#entry-api-uo-equipdressset)

<a name="entry-api-uo-equipdressset-uoequipdressset"></a>
## UO.EquipDressSet

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-equipdressset-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.EquipDressSet();
```

대체 이름 DressSavedSet: 이름이 지정되지 않은 동일한 옷 세트를 복원합니다.

<a name="entry-api-uo-equipdressset-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-equipdressset-반환값"></a>
### 반환값

실제로 숫자 플래그 int: 1 (조건 충족) - 필요한 모든 요청이 로컬에서 승인되었거나 필요한 레이어가 이미 일치했습니다. 0 (조건이 충족되지 않음) - 전화 걸기, 연결 없음 또는 하나 이상의 요청이 거부되었습니다. 등록 object? 이것을 허용합니다 int. 이는 ID, 착용 아이템 개수, 서버 확인이 아닙니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-equipdressset-동작"></a>
### 동작

- 의류: 레이어드 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. 무기: 1 및 2만 해당. 머리카락, 수염, 배낭, 동물, 은행은 이 세트에 포함되지 않습니다.
- 이미 로드된 특정 serial 항목은 자체 레이어에 기록됩니다. 동일한 이름을 다시 저장하면 항목이 대체됩니다. 빈 레이어도 의미가 있습니다. 복원되면 해당 점유 레이어가 자체 백팩으로 해제됩니다. 따라서 저장된 완전히 비어 있는 세트는 해당 레이어에서 항목을 제거합니다.
- 세트는 런타임 상태로 저장됩니다. 호출 자체는 파일을 생성하지 않으며 세트가 다른 프로필이나 새 런타임으로 전송된다는 것을 보장하지 않습니다. 먼저 원하는 세트를 사용된 상태로 저장합니다. 클라이언트의 일반 상태를 로드/저장하는 것은 별도의 메커니즘입니다.
- 현재와 ​​저장된 ID 사이의 정확한 일치는 다시 사용되거나 발생하지 않고 건너뜁니다. 누락된 항목은 유사한 type로 대체되지 않습니다. 한 작업이 실패해도 성공한 작업이 취소되지 않으며 다른 작업의 시도를 방해하지 않습니다. 자동 롤백은 없습니다. 연결과 로드된 내용이 필요합니다. 제거하면 실제 배낭이 사용됩니다.
- UO.Set("equipfordress", 0)는 아이템 사용 요청을 선택합니다(초기 모드). 0이 아닌 값 - 픽업/장착. 두 모드 모두에서 원하는 웨어러블 레이어를 확인합니다. 이미 착용한 아이템은 반복 사용으로 전환할 수 없습니다. DressSpeed은 요청 수락 이후 유효하며, 철회는 DropDelay를 추가로 존중합니다.
- Dress 및 Arm는 실패 시에도 null를 반환합니다. 요청이 수락되었다는 메시지는 서버의 확인을 의미하지 않습니다. 착용에 따라 계속 진행하려면 기대치가 제한된 실제 레이어를 확인하세요.
- [UO.SetDress](KO-UO-Commands-23#entry-api-uo-setdress) · [UO.Dress](KO-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](KO-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](KO-UO-Commands-23#entry-api-uo-setarm) · [UO.Arm](KO-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](KO-UO-Commands-05#entry-api-uo-dressspeed)

<a name="entry-api-uo-equipdressset-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-equipdressset-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.EquipDressSet();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-equipdressset-1-직접-사용---직접-스크립트"></a>
#### 1. 직접 사용 - 직접 스크립트

**매개변수와 실행 흐름:**

- 필수 세트는 동일한 런타임 상태에서 이전에 저장되어야 합니다. 각 복원 직전에 SetDress/SetArm를 호출하지 마세요. 이렇게 하면 현재 항목으로 대상을 덮어쓰게 됩니다.

```csharp
return UO.EquipDressSet();
```

<a name="entry-api-uo-equipdressset-2-이름-및-쿼리-모드---스크립트-기능"></a>
#### 2. 이름 및 쿼리 모드 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0이 아닌 장비는 픽업/장비를 선택합니다. 350 — 밀리초 DressSpeed. 이러한 설정은 예제 이후 런타임에도 유지됩니다. 제거 및 착용은 서버에서 결정됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    return UO.EquipDressSet();
    return null;
}
```

<a name="entry-api-uo-equipdressset-3-완전한-도우미-스크립트---스크립트-클래스"></a>
#### 3. 완전한 도우미 스크립트 - 스크립트 클래스

**매개변수와 실행 흐름:**

- lasttarget — ID 이전에 저장된 세트에 포함되어야 하는 항목입니다. 컨트롤 레이어 3는 신발을 의미하고, 1는 오른손을 의미합니다. AwaitSlot는 100 ms 일시 중지를 통해 최대 20 검사를 수행하고 명령을 반복하지 않습니다. 이는 전체 세트가 아닌 선택한 항목만 확인합니다.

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
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        if (!(Truth(UO.EquipDressSet())))
        {
            return 0;
        }

        return AwaitSlot(3, expected);
        return null;
    }

    dynamic AwaitSlot(dynamic layer, dynamic expected)
    {
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == expected))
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
<a name="entry-api-uo-equipdressset-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-equipdressset-uoequipdressset--uoequipdressset"></a>
#### `UO.EquipDressSet()` — `UO.EquipDressSet()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-2#helper-2cda8d429a6a3bed).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](KO-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "dresssavedset":

                case "equipdressset": return new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equipitems"></a>

[Українська](UO-Commands-07#entry-api-uo-equipitems) · [Русский](RU-UO-Commands-07#entry-api-uo-equipitems) · [English](EN-UO-Commands-05#entry-api-uo-equipitems) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equipitems) · [Français](FR-UO-Commands-06#entry-api-uo-equipitems) · [Italiano](IT-UO-Commands-06#entry-api-uo-equipitems) · [Español](ES-UO-Commands-06#entry-api-uo-equipitems) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equipitems) · [日本語](JA-UO-Commands-06#entry-api-uo-equipitems) · [한국어](KO-UO-Commands-06#entry-api-uo-equipitems)

<a name="entry-api-uo-equipitems-uoequipitems"></a>
## UO.EquipItems

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-equipitems-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.EquipItems(object? items);
```

하나의 아이템 또는 여러 아이템을 장착하세요. 각 아이템의 레이어는 웨어러블 데이터에 따라 결정되므로 백팩에도 착용할 수 있습니다.

<a name="entry-api-uo-equipitems-매개변수"></a>
### 매개변수

- `items` - 필수 ID 또는 항목 배열 ID. 배열 요소는 숫자 또는 숫자형 16진수 문자열입니다. 단일 인수에는 "lasttarget"/name AddObject도 허용됩니다. 배열의 경우 인덱스 0 및 1에 있는 두 요소에 대해 변수 선언 항목[1]을 사용합니다. 레이어 번호나 type가 아닌 사물이 전송됩니다.

<a name="entry-api-uo-equipitems-반환값"></a>
### 반환값

숫자 플래그 int: 1 (조건 충족) - 로컬 작업 허용, 0 (조건 충족 안 됨) - 거부. 이는 서버 확인도 아니고 ID도 아니고, 수량도 아닙니다. 나중에 서버가 실패할 수 있습니다. 답변 후 실제 장비를 확인하세요.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-equipitems-동작"></a>
### 동작

- 로드된 항목과 자유로운 손 드래그가 필요합니다. 제거할 때는 실제 배낭 self가 필요하며 예비 배낭 GrabBag은 사용되지 않습니다. 알 수 없거나 파손되었거나 부적합한 품목은 거부됩니다. 다른 사람의 항목은 UnequipItems를 통해 제거할 수 없습니다. 세트는 원자성 트랜잭션이 아닙니다.
- EquipItems/UnequipItems는 승인된 작업 이후 다음 요소 이전에 DressSpeed를 적용합니다. Disarm/Undress - 각 점유 레이어 다음. 출금은 캐리가 허용되는 경우 DropDelay를 추가로 존중합니다. 다른 런타임의 동일한 설정은 변경되지 않습니다. 가속은 서버 제한을 ​​무시하지 않습니다.
- 잘못된 호출 형식, 알 수 없는 레이어 이름 또는 숫자로 변환할 수 없는 값으로 인해 0 대신 스크립트 오류가 발생할 수 있습니다. 장비 스냅샷에는 이미 로드된 데이터만 포함됩니다. 어시스턴트에서는 ChangeAndConfirm 레이어=1가 오른손입니다. 또 다른 점은 실제 레이어를 전달하는 것입니다.
- 배열의 경우 1는 나열된 모든 작업이 허용됨을 의미합니다. 거부하는 경우 0가 반환됩니다. 나머지 요소는 계속 처리되며 롤백은 없습니다. 빈 배열은 아무런 작업 없이 1를 생성합니다. Disarm/Undress 필요한 레이어가 이미 비어 있는 경우에도 1를 제공합니다. 부분적인 실패는 0를 제공합니다.
- [UO.EquipItems](KO-UO-Commands-06#entry-api-uo-equipitems) · [UO.UnequipItems](KO-UO-Commands-26#entry-api-uo-unequipitems) · [UO.DressSpeed](KO-UO-Commands-05#entry-api-uo-dressspeed) · [UO.DropDelay](KO-UO-Commands-05#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](KO-UO-Commands-20#entry-api-uo-objatlayerex)

<a name="entry-api-uo-equipitems-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-equipitems-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.EquipItems(UO.LastTarget());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-equipitems-1-equipitems---하나의-선택된-항목-또는-레이어---직접-스크립트"></a>
#### 1. EquipItems - 하나의 선택된 항목 또는 레이어 - 직접 스크립트

**매개변수와 실행 흐름:**

- 먼저, 게임에서 적절한 항목을 선택하세요: lasttarget - ID. Equip/WearItem 예에서 1 레이어에는 보조 무기가 필요합니다. Unequip(1)는 오른손을 제거합니다. Disarm/Undress 자체 고정 레이어를 사용하여 작동합니다. 거절 후에는 자동 재생이 되지 않습니다.

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.EquipItems(item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equipitems-2-equipitems---두-개의-항목-및-저장됨-id---스크립트-기능"></a>
#### 2. EquipItems - 두 개의 항목 및 저장됨 ID - 스크립트 기능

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
    dynamic[] items = new dynamic[checked((int)(1) + 1)];
    items[0] = first;
    items[1] = second;
    return UO.EquipItems(items);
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

<a name="entry-api-uo-equipitems-3-equipitems---대기가-제한된-전체-기능---스크립트-클래스"></a>
#### 3. EquipItems - 대기가 제한된 전체 기능 - 스크립트 클래스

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

        if (!(Truth(UO.EquipItems(item))))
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
<a name="entry-api-uo-equipitems-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-equipitems-uoequipitemsitems--uoequipitemsany"></a>
#### `UO.EquipItems(items)` — `UO.EquipItems(Any)`

**매개변수:** `items` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-6#helper-6abed0424b1dcdf9).
- [`InjectionScript.Runtime.InjectionApiUO.ChangeEquipmentItems`](KO-Runtime-Helpers-5#helper-5f5c00389279fed9): `ChangeEquipmentItems(ArrayArg(0), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](KO-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "equipitems":

                    return new InjectionValue(ChangeEquipmentItems(ArrayArg(0), true));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equiplastweapon"></a>

[Українська](UO-Commands-07#entry-api-uo-equiplastweapon) · [Русский](RU-UO-Commands-07#entry-api-uo-equiplastweapon) · [English](EN-UO-Commands-05#entry-api-uo-equiplastweapon) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equiplastweapon) · [Français](FR-UO-Commands-06#entry-api-uo-equiplastweapon) · [Italiano](IT-UO-Commands-06#entry-api-uo-equiplastweapon) · [Español](ES-UO-Commands-06#entry-api-uo-equiplastweapon) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equiplastweapon) · [日本語](JA-UO-Commands-06#entry-api-uo-equiplastweapon) · [한국어](KO-UO-Commands-06#entry-api-uo-equiplastweapon)

<a name="entry-api-uo-equiplastweapon-uoequiplastweapon"></a>
## UO.EquipLastWeapon

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-equiplastweapon-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.EquipLastWeapon();
```

마지막으로 저장된 오른손, 왼손 아이템의 재장착을 요청합니다.

<a name="entry-api-uo-equiplastweapon-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-equiplastweapon-반환값"></a>
### 반환값

void - 반환 값이 없습니다.

<a name="entry-api-uo-equiplastweapon-동작"></a>
### 동작

- Bridge는 _lastRightHand 및 _lastLeftHand를 저장합니다. 0이 아닌 오른쪽 serial는 Equip(OneHanded), 0이 아닌 왼쪽은 Equip(TwoHanded)로 전송됩니다. 빈 항목은 건너뜁니다. 이는 서버에 의한 원자 확인 복구가 아닌 두 가지 가능한 요청입니다.

<a name="entry-api-uo-equiplastweapon-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-equiplastweapon-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.EquipLastWeapon");
UO.EquipLastWeapon();
```

<a name="entry-api-uo-equiplastweapon-1-무기-복원---직접-스크립트"></a>
#### 1. 무기 복원 - 직접 스크립트

**매개변수와 실행 흐름:**

- 저장된 브릿지 serial 손만 사용됩니다.

```csharp
UO.EquipLastWeapon();
```

<a name="entry-api-uo-equiplastweapon-2-연결이-있는-경우---스크립트-기능"></a>
#### 2. 연결이 있는 경우 - 스크립트 기능

**매개변수와 실행 흐름:**

- 요청이 전송되기 전에 연결 테스트가 수행됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.EquipLastWeapon();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equiplastweapon-3-복구-절차---스크립트-클래스"></a>
#### 3. 복구 절차 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 완전히 선언된 도우미는 한 세트의 손이 복원되도록 합니다.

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
        RestoreWeapons();
        return null;
    }

    void RestoreWeapons()
    {
        UO.EquipLastWeapon();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equiplastweapon-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-equiplastweapon-uoequiplastweapon--uoequiplastweapon"></a>
#### `UO.EquipLastWeapon()` — `UO.EquipLastWeapon()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-D#helper-defb9d7b84fbdaf5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EquipLastWeapon`](KO-Runtime-Helpers-2#helper-21164259d1e26d57): `bridge.EquipLastWeapon()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "equiplastweapon": bridge.EquipLastWeapon(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equipt"></a>

[Українська](UO-Commands-07#entry-api-uo-equipt) · [Русский](RU-UO-Commands-07#entry-api-uo-equipt) · [English](EN-UO-Commands-05#entry-api-uo-equipt) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equipt) · [Français](FR-UO-Commands-06#entry-api-uo-equipt) · [Italiano](IT-UO-Commands-06#entry-api-uo-equipt) · [Español](ES-UO-Commands-06#entry-api-uo-equipt) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equipt) · [日本語](JA-UO-Commands-06#entry-api-uo-equipt) · [한국어](KO-UO-Commands-06#entry-api-uo-equipt)

<a name="entry-api-uo-equipt-uoequipt"></a>
## UO.EquipT

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-equipt-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.EquipT(object? layer, object? @type);
int UO.Equipt(object? layer, object? @type);
```

<a name="entry-api-uo-equipt-매개변수"></a>
### 매개변수

- `layer` — 장비 레이어. "Rhand" 줄은 오른손(1)이고, "Lhand"는 왼손(2)입니다. 숫자도 허용됩니다. 인식된 모든 이름은 레이어 테이블에 나열됩니다. 문자열 "1"은 숫자 1를 대체하지 않습니다. 알 수 없는 문자열 이름으로 인해 오류가 발생합니다. 사물 자체의 실제 레이어를 선택합니다. 명령은 유효한 슬롯을 변경하지 않습니다.
- `type` - 하나의 graphic 항목(예: 0x0F51) - 단검. 그것은 특정 사물의 serial도 아니고 신체 mobile의 graphic도 아닙니다. 숫자 또는 숫자 16진수 문자열입니다. 색상이 지정되지 않았습니다. hue가 검색됩니다. 검색에는 배낭에 로드된 하위 컨테이너가 반복적으로 포함됩니다. -1/0xFFFF 여기서 와일드카드 검색은 무기 선택에 거의 쓸모가 없으므로 레이어와 일치하지 않는 첫 번째 항목이 선택됩니다.

<a name="entry-api-uo-equipt-반환값"></a>
### 반환값

void: 이 C# 형식은 값을 반환하지 않습니다. 호출을 변수에 할당하지 말고 if에서 사용하지 마세요. 두 개의 정수 인수를 사용하여 요청 수락을 테스트하려면 UO.Equipt을 사용하세요. 두 경우 모두 ObjAtLayer, GetType를 통해 서버가 응답한 후 실제 장비를 확인합니다.

<a name="entry-api-uo-equipt-동작"></a>
### 동작

- 두 인수가 모두 필요합니다. 먼저 FindType가 배낭에서 항목을 찾은 다음 Equip가 적합성을 확인합니다. 검색은 전체 결과 FindItem/FindCount/GetFoundItems를 업데이트합니다. 일치하는 항목이 여러 개인 경우 검색에 적합한 첫 번째 항목이 선택됩니다. 품질이나 hue, 이름은 별도로 선택하실 수 없습니다.
- 클라이언트는 웨어러블 플래그, 아이템의 실제 레이어(1..29) 및 리프팅 능력을 확인합니다. 항목을 로드해야 합니다. 서버는 착용 허용 여부를 추가로 결정합니다. 수락된 로컬 요청이 성공을 증명하지는 않습니다.
- 항목이 누락된 경우 void 양식에 항목을 찾을 수 없습니다.라는 메시지가 표시됩니다. 숫자 형식은 0을 반환합니다. 색상/serial별로 특정 항목을 선택해야 하는 경우 FindType와 Equip를 구분하여 사용하세요. [UO.Equip](KO-UO-Commands-06#entry-api-uo-equip)는 찾은 항목의 ID를 가져옵니다.
- 응답을 기다리는 동안 동시에 다른 항목 전송을 시작하지 마십시오. 동작을 끝없이 반복하기보다는 레이어의 변화를 확인해보세요.

<a name="entry-api-uo-equipt-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-equipt-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.EquipT");
UO.EquipT("Rhand", 0x0F51);
```

<a name="entry-api-uo-equipt-1-문자열-레이어-이름으로-단검-장착---직접-스크립트"></a>
#### 1. 문자열 레이어 이름으로 단검 장착 - 직접 스크립트

**매개변수와 실행 흐름:**

- Rhand 라인은 오른쪽 레이어를 선택합니다. 단검은 짐을 실은 배낭에 넣어 접근할 수 있어야 합니다. 모든 색상; 인수의 수는 항상 2입니다.

```csharp
if (Truth(UO.Connected()))
{
    UO.EquipT("Rhand", 0x0F51);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equipt-2-번호-양식-오류-처리---스크립트-기능"></a>
#### 2. 번호 양식 오류 처리 - 스크립트 기능

**매개변수와 실행 흐름:**

- 1 - 레이어, 0x0F51 - type. 문자열 C# 형식 EquipT는 void를 반환합니다. 요청의 수락 여부는 결과로 확인할 수 없습니다. 300 ms - 예를 들어 잠시 기다리세요. 이후에 아무것도 없다고 해서 확실한 서버 오류가 입증되지는 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.EquipT("Rhand", 0x0F51);
    await Delay(300);
    var worn = UO.ObjAtLayer(1);
    if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
    {
        UO.AddObject("equipped_dagger", worn);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equipt-3-전체-기능-원하는-type를-착용하고-기다립니다---시나리오-수업"></a>
#### 3. 전체 기능: 원하는 type를 착용하고 기다립니다 - 시나리오 수업

**매개변수와 실행 흐름:**

- timeoutMs=2000는 최대 대기 시간을 밀리초 단위로 지정합니다. 50ms마다 확인하면 재장비가 전송되지 않습니다. 이 사용자 정의 기능의 true는 클라이언트가 이미 레이어에서 원하는 type를 보고 있음을 의미합니다. 이는 반환된 Equipt 요청 수락보다 더 강력한 확인입니다.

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
        if (Truth(UO.Connected()) && !(Truth(await EnsureDagger(2000))))
        {
            UO.Print("Dagger was not confirmed within the timeout");
        }

        return null;
    }

    async Task<dynamic> EnsureDagger(dynamic timeoutMs)
    {
        var worn = UO.ObjAtLayer(1);
        if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
        {
            return true;
        }

        UO.EquipT("Rhand", 0x0F51);
        var started = Now();
        while (Truth(Now() - started < timeoutMs))
        {
            await Delay(50);
            worn = UO.ObjAtLayer(1);
            if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
            {
                return true;
            }
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equipt-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-equipt-uoequiptlayer-type--uoequiptanyany"></a>
#### `UO.EquipT(layer, type)` — `UO.EquipT(Any,Any)`

**매개변수:** `layer` (Any), `type` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.EquipT`](KO-Runtime-Helpers-1#helper-13b8a975b4fcde7d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](KO-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), -1, bridge.Backpack, -1, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No item found.")`.
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](KO-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(layer.String, obj)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](KO-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(NumberConversions.ToInt(layer), obj)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(layer)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](KO-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void EquipT(InjectionValue layer, InjectionValue type)

        {

            var obj = bridge.FindType(ResolveType(type), -1, bridge.Backpack, -1, true);

            if (obj == 0)

            {

                SystemMessage("No item found.");

                return;

            }



            if (layer.Kind == InjectionValueKind.String)

                Equip(layer.String, obj);

            else

                bridge.Equip(NumberConversions.ToInt(layer), obj);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equipt-integer"></a>

[Українська](UO-Commands-07#entry-api-uo-equipt-integer) · [Русский](RU-UO-Commands-07#entry-api-uo-equipt-integer) · [English](EN-UO-Commands-05#entry-api-uo-equipt-integer) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equipt-integer) · [Français](FR-UO-Commands-06#entry-api-uo-equipt-integer) · [Italiano](IT-UO-Commands-06#entry-api-uo-equipt-integer) · [Español](ES-UO-Commands-06#entry-api-uo-equipt-integer) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equipt-integer) · [日本語](JA-UO-Commands-06#entry-api-uo-equipt-integer) · [한국어](KO-UO-Commands-06#entry-api-uo-equipt-integer)

<a name="entry-api-uo-equipt-integer-uoequipt"></a>
## UO.Equipt

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-equipt-integer-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Equipt(object? layer, object? @type);
```

<a name="entry-api-uo-equipt-integer-매개변수"></a>
### 매개변수

- `layer` / 레이어 - 장비 레이어의 정수입니다. 오른손 - 1, 왼쪽 - 2. 실제 아이템 슬롯을 선택하세요.
- `type` / type - 아이템의 전체 graphic(예: 단검의 경우 0x0F51). 이것은 serial가 아닙니다. 배낭과 중첩된 컨테이너에 적재된 내용물에서 hue를 검색합니다.

<a name="entry-api-uo-equipt-integer-반환값"></a>
### 반환값

이 C# 양식은 int를 반환합니다. 클라이언트가 복장 요청을 수락한 경우 1, 그렇지 않은 경우 0를 반환합니다. 두 개의 정수(레이어 번호 및 graphic)를 전달합니다. 문자열 값은 다른 런타임 계약을 선택하므로 이 형식에는 적합하지 않습니다. 호출은 서버 확인을 기다리지 않습니다. 문자열 레이어 이름의 경우 [UO.EquipT](KO-UO-Commands-06#entry-api-uo-equipt)를 사용하면 void가 반환됩니다.

<a name="entry-api-uo-equipt-integer-동작"></a>
### 동작

- 두 인수가 모두 필요합니다. 먼저 FindType가 배낭에서 항목을 찾은 다음 Equip가 적합성을 확인합니다. 검색은 전체 결과 FindItem/FindCount/GetFoundItems를 업데이트합니다. 일치하는 항목이 여러 개인 경우 검색에 적합한 첫 번째 항목이 선택됩니다. 품질이나 hue, 이름은 별도로 선택하실 수 없습니다.
- 클라이언트는 웨어러블 플래그, 아이템의 실제 레이어(1..29) 및 리프팅 능력을 확인합니다. 항목을 로드해야 합니다. 서버는 착용 허용 여부를 추가로 결정합니다. 수락된 로컬 요청이 성공을 증명하지는 않습니다.
- 항목이 누락된 경우 null 양식에 항목을 찾을 수 없습니다.라는 메시지가 표시됩니다. 숫자 형식은 0을 반환합니다. 색상/serial별로 특정 항목을 선택해야 하는 경우 FindType와 Equip를 구분하여 사용하세요. [UO.Equip](KO-UO-Commands-06#entry-api-uo-equip)는 찾은 항목의 ID를 가져옵니다.
- 응답을 기다리는 동안 동시에 다른 항목 전송을 시작하지 마십시오. 동작을 끝없이 반복하기보다는 레이어의 변화를 확인해보세요.

<a name="entry-api-uo-equipt-integer-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-equipt-integer-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Equipt(1, 0x0F51);
UO.Print("Equipt: " + Convert.ToString(result));
```

<a name="entry-api-uo-equipt-integer-1-graphic로-단검-장비-요청---직접-스크립트"></a>
#### 1. graphic로 단검 장비 요청 - 직접 스크립트

**매개변수와 실행 흐름:**

- 두 인수는 모두 정수입니다(단검의 레이어 1 및 graphic). 1 값은 서버가 아닌 클라이언트가 요청을 수락했음을 확인합니다.

```csharp
int accepted = UO.Equipt(1, 0x0F51);
UO.Print(accepted != 0 ? "Equip request accepted locally" : "Equip request not accepted");
```

<a name="entry-api-uo-equipt-integer-2-요청-후-슬롯-확인---스크립트-기능"></a>
#### 2. 요청 후 슬롯 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- 기다리는 것은 확인을 대체하지 않습니다. 레이어의 실제 내용을 읽습니다. 스크립트는 전송을 끝없이 반복하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int accepted = UO.Equipt(1, 0x0F51);
    if (accepted == 0)
        return false;
    await WaitAsync(300);
    int worn = UO.ObjAtLayer(1);
    return worn != 0 && UO.GetType(worn) == 0x0F51;
    return null;
}
```

<a name="entry-api-uo-equipt-integer-3-필수아이템이-없을-때만-착용---시나리오-수업"></a>
#### 3. 필수아이템이 없을 때만 착용 - 시나리오 수업

**매개변수와 실행 흐름:**

- 먼저 현재 장비를 확인합니다. 한 번의 요청 이후에는 확인 시도가 20번으로 제한됩니다.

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
        return await EnsureDagger();
        return null;
    }

    async Task<bool> EnsureDagger()
    {
        int current = UO.ObjAtLayer(1);
        if (current != 0 && UO.GetType(current) == 0x0F51)
            return true;
        if (UO.Equipt(1, 0x0F51) == 0)
            return false;
        for (int attempt = 0; attempt < 20; attempt++)
        {
            await WaitAsync(100);
            current = UO.ObjAtLayer(1);
            if (current != 0 && UO.GetType(current) == 0x0F51)
                return true;
        }

        return false;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equipt-integer-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-equipt-integer-uoequiptlayer-type--uoequiptintegerinteger"></a>
#### `UO.Equipt(layer, type)` — `UO.Equipt(Integer,Integer)`

**매개변수:** `layer` (Integer), `type` (Integer)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Equipt`](KO-Runtime-Helpers-1#helper-1f0eda73e8f5ca13).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](KO-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(type, -1, bridge.Backpack, -1, true)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](KO-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(layer, item)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](KO-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Equipt(int layer, int type)

        {

            int item = bridge.FindType(type, -1, bridge.Backpack, -1, true);

            return item == 0 ? 0 : bridge.Equip(layer, item);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-exec"></a>

[Українська](UO-Commands-07#entry-api-uo-exec) · [Русский](RU-UO-Commands-07#entry-api-uo-exec) · [English](EN-UO-Commands-06#entry-api-uo-exec) · [Deutsch](DE-UO-Commands-06#entry-api-uo-exec) · [Français](FR-UO-Commands-06#entry-api-uo-exec) · [Italiano](IT-UO-Commands-06#entry-api-uo-exec) · [Español](ES-UO-Commands-06#entry-api-uo-exec) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-exec) · [日本語](JA-UO-Commands-06#entry-api-uo-exec) · [한국어](KO-UO-Commands-06#entry-api-uo-exec)

<a name="entry-api-uo-exec-uoexec"></a>
## UO.Exec

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-exec-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Exec(object? parameters);
```

텍스트 게임 명령을 실행하거나 등록된 C# 대리자 또는 로드된 C# 파일을 실행합니다.

<a name="entry-api-uo-exec-매개변수"></a>
### 매개변수

- `parameters` - 명령 문자열: 예: "useskill Hiding", "exec Worker 42" 또는 "exec Child.csx::Main 'northgate' 42". 문자열 내부의 2+3와 같은 표현식 C#은 자동으로 평가되지 않습니다.

<a name="entry-api-uo-exec-반환값"></a>
### 반환값

void: 결과가 없습니다. 제어권을 반환한다고 해서 게임 시작이 종료되거나 서버에서 게임 작업이 확인되는 것은 아닙니다.

<a name="entry-api-uo-exec-동작"></a>
### 동작

`UO.FunRunning(name) == 0`은 취소 요청 직후에도 나타날 수 있습니다. 이전 callback의 `finally` 블록이 끝났다는 뜻은 아닙니다. 이전 작업자가 실제로 종료할 때까지 같은 로컬 이름에 대한 다른 `CallSub` 또는 `Exec`는 건너뜁니다.

- 로컬 레지스트리 RegisterRoutine가 먼저 확인됩니다. "Name args", "exec Name args" 및 "_exec Name args"가 지원됩니다. 대리자는 string[]를 받습니다. 인수 42는 문자열 "42"로 유지되고 '00123'은 선행 0을 유지합니다. 작은따옴표나 큰따옴표는 인수를 공백으로 연결합니다. ''는 빈 문자열을 지정합니다. 닫히지 않은 견적으로 인해 오류가 발생합니다. 이 경로에서는 백슬래시가 그대로 유지됩니다. 미리 작성된 명령 텍스트 내에서는 C# 이스케이프 구문을 사용하지 마세요.
- 로컬 대리자는 비동기적으로 실행됩니다. 완료될 때까지 기다리려면 FunRunning 및 WaitAsync를 사용하세요. 활성 이름을 다시 시작해도 복사본이 생성되지 않으며 일시 중지가 제거되지 않습니다. 도우미 오류는 체크포인트에서 기본 스크립트로 전달됩니다.
- 명시적으로 로드된 파일 항목은 자체 Args 및 수명을 사용하여 현재 관리자에 의해 시작됩니다. 시작 요청을 수락한다고 해서 파일 작업이 완료된 것은 아닙니다.
- 일반 게임 명령은 기본 디스패처에 전달됩니다. 해당 UO 명령의 매개변수 계약이 여기에 저장됩니다. Print/Msg/Say/ConsolePrint/TextPrint 줄의 나머지 부분을 텍스트로 결합합니다. 정확한 C# 유형 및 표현을 위해서는 UO.UseSkill("Hiding")와 같은 직접 호출을 사용하세요. 알 수 없는 명령, 잘못된 인수 또는 따옴표로 인해 try/catch에서 예외가 포착될 수 있습니다.
- 콘솔 별칭: sayu → Say, closeuo → CloseHandle, CountOnGround → CountGround,clearignorelist → IgnoreReset, canceltarget → CancelTarget, cancelmove → MoveOff.

<a name="entry-api-uo-exec-업로드된-c-파일"></a>
### 업로드된 C# 파일

로컬 대리자 외에도 현재 관리자는 Child.csx::Main과 같은 키를 사용하여 명시적으로 로드된 C# 항목을 지원합니다. SubExists 및 FunRunning는 이러한 키를 허용합니다. CallSub는 Args 없이 파일을 실행하고 Exec("exec Child.csx::Main 'northgate' 42")는 Args를 전달합니다. 공백이 있는 키는 Exec 안에 따옴표로 묶여 있습니다. 고유한 짧은 이름이 허용되며, 모호한 이름은 임의의 파일을 선택하지 않습니다. 로컬 등록이 우선적으로 적용됩니다. 파일 실행은 현재 월드/관리자에서 고유한 컨텍스트와 수명을 갖습니다. 로컬 대리자는 이를 등록한 실행에 속합니다.

<a name="entry-api-uo-exec-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-exec-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

```csharp
RegisterRoutine("Hello", () => UO.Print("Hello from a routine"));
UO.Exec("exec Hello");
while (UO.FunRunning("Hello") != 0) await WaitAsync(25);
```

<a name="entry-api-uo-exec-1-선택한-스킬-사용---직접-스크립트"></a>
#### 1. 선택한 스킬 사용 - 직접 스크립트

**매개변수와 실행 흐름:**

- 숨기기는 UseSkill에 대한 유일한 주장입니다. 세계에 입장하면 클라이언트는 스킬 사용 요청을 보냅니다. 숨기기 성공 여부는 서버에 의해 결정됩니다. 직접 호출로 동일한 작업: UO.UseSkill("Hiding").

```csharp
UO.Exec("useskill Hiding");
```

<a name="entry-api-uo-exec-2-문자열-레이블을-로컬-프로시저에-전달---스크립트-함수"></a>
#### 2. 문자열 레이블을 로컬 프로시저에 전달 - 스크립트 함수

**매개변수와 실행 흐름:**

- SelectSavedRoute는 아래에 정의되어 있으며 선택한 경로의 이름을 기록합니다. 00123 주위의 따옴표는 선행 0을 유지합니다. Exec 등록된 대리자를 비동기적으로 실행합니다. FunRunning 및 WaitAsync가 포함된 루프는 명시적으로 루프가 완료될 때까지 기다린 다음 스크립트에서 00123 문자열을 반환합니다. 이는 이동 명령이 아닌 훈련 이름 저장입니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registration = RegisterRoutine("SelectSavedRoute", (Action<string[]>)(arguments =>
    {
        if (arguments.Length == 1)
            SelectSavedRoute(arguments[0]);
    }));
    UO.Exec("SelectSavedRoute '00123'");
    while (UO.FunRunning("SelectSavedRoute") != 0)
        await WaitAsync(25);
    return UO.GetGlobal("manual", "savedRoute");
    return null;
}

void SelectSavedRoute(dynamic name)
{
    UO.SetGlobal("manual", "savedRoute", name);
}
```

<a name="entry-api-uo-exec-3-별도의-관찰자-실행---스크립트-클래스"></a>
#### 3. 별도의 관찰자 실행 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이 C# 스크립트를 실행하세요. RegisterRoutine는 이름 WeightWatch를 현재 실행에서 선언된 함수와 연결합니다. exec WeightWatch는 1000 ms 간격으로 3개의 가중치 측정을 시작하고 완료될 때까지 기다리지 않습니다. 로컬 어시스턴트가 실행되는 동안 기본 스크립트는 활성 상태로 유지됩니다. 보조자는 별도의 관리자 색인을 가지고 있지 않습니다. 작업이 이미 일시 중지된 경우 Exec는 다시 시작하지 않습니다.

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
        var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
        UO.Exec("exec WeightWatch");
        while (UO.FunRunning("WeightWatch") != 0)
            await WaitAsync(25);
        return null;
    }

    void WeightWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Weight: " + Convert.ToString(UO.Weight()));
            }

            UO.Wait(1000);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

<a name="entry-api-uo-exec-4-공백이-있는-폴더에서-스크립트-로드---직접-스크립트"></a>
#### 4. 공백이 있는 폴더에서 스크립트 로드 - 직접 스크립트

**매개변수와 실행 흐름:**

- Main 프로시저를 사용하여 경로를 기존 C# 파일로 바꿉니다. startscript는 파일을 로드하고 Main에게 실행을 요청합니다. 따옴표는 text 명령에 속합니다. 경로 백슬래시는 유지됩니다. 시작 오류의 경우 IDE을 참조하세요. Exec는 승인을 반환하지 않기 때문입니다.

```csharp
UO.Exec("startscript 'C:\\UO Scripts\\Gather.csx'");
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-exec-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-exec-uoexecparameters--uoexecstring"></a>
#### `UO.Exec(parameters)` — `UO.Exec(String)`

**매개변수:** `parameters` (String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](KO-Runtime-Helpers-2#helper-29a2deba6b49fe23).
- [`InjectionScript.Runtime.InjectionRuntime.Exec`](KO-Runtime-Helpers-6#helper-6751cde95d7a6bca).
- [`InjectionScript.Runtime.InjectionRuntime.Tokenize`](KO-Runtime-Helpers-5#helper-54572e913ee302db): `Tokenize(parameters)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exec`](KO-Runtime-Helpers-6#helper-69fd37d20bf83ac7): `bridge.Exec(parts[1].Text)`.
- [`InjectionScript.Runtime.InjectionRuntime.TryHandleLegacyConsoleCommand`](KO-Runtime-Helpers-4#helper-4f59834924636595): `TryHandleLegacyConsoleCommand(command, rawArguments)`.
- [`InjectionScript.Runtime.InjectionRuntime.NormalizeConsoleAlias`](KO-Runtime-Helpers-C#helper-c203c9d1727f4137): `NormalizeConsoleAlias(command)`.
- [`InjectionScript.Runtime.InjectionRuntime.IsRemainderTextCommand`](KO-Runtime-Helpers-0#helper-00d4e9f87cda2172): `IsRemainderTextCommand(command)`.
- [`InjectionScript.Runtime.InjectionRuntime.ToConsoleValue`](KO-Runtime-Helpers-C#helper-c19541b157b986d7): `ToConsoleValue(token.Text)`.
- [`InjectionScript.Runtime.InjectionRuntime.CallNativeSubrutine`](KO-Runtime-Helpers-6#helper-6deb2edd03db077c): `CallNativeSubrutine(command, args)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "Exec":
                var words = CommandWords(Convert.ToString(arguments[0]) ?? "");
                if (words.Length == 0) return false;
                int offset = words[0].Equals("exec", StringComparison.OrdinalIgnoreCase) || words[0].Equals("_exec", StringComparison.OrdinalIgnoreCase) ? 1 : 0;
                if (words.Length > offset && Exists(words[offset]))
                { Start(words[offset], words.Skip(offset + 1).ToArray()); return true; }
                if (words.Length > offset && events is ICSharpScriptHost scriptHost
                    && (offset == 1 || scriptHost.HasCSharpScript(words[offset])))
                {
                    string command = Convert.ToString(arguments[0]) ?? "";
                    if (words[0].Equals("_exec", StringComparison.OrdinalIgnoreCase)) command = "exec" + command.TrimStart()[5..];
                    scriptHost.ExecuteCSharpScript(command); return true;
                }
                return false;
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Exec(string parameters)
        {
            ConsoleToken[] parts = Tokenize(parameters).ToArray();
            if (parts.Length == 0)
                return;

            string command = parts[0].Text;
            if (command.Equals("exec", StringComparison.OrdinalIgnoreCase))
            {
                if (parts.Length != 2 || string.IsNullOrWhiteSpace(parts[1].Text))
                    throw new NativeSubrutineException("Usage: exec script_function");
                bridge.Exec(parts[1].Text);
                return;
            }

            ConsoleToken[] arguments = parts.Skip(1).ToArray();
            string[] rawArguments = arguments.Select(token => token.Text).ToArray();
            if (TryHandleLegacyConsoleCommand(command, rawArguments))
                return;

            command = NormalizeConsoleAlias(command);
            if (IsRemainderTextCommand(command) && rawArguments.Length > 0)
                arguments = new[] { new ConsoleToken(string.Join(" ", rawArguments), true) };
            else if (command.Equals("ColorPrint", StringComparison.OrdinalIgnoreCase) && rawArguments.Length > 1)
                arguments = new[] { arguments[0], new ConsoleToken(string.Join(" ", rawArguments.Skip(1)), true) };
            else if (command.Equals("CharPrint", StringComparison.OrdinalIgnoreCase) && rawArguments.Length > 2)
                arguments = new[] { arguments[0], arguments[1], new ConsoleToken(string.Join(" ", rawArguments.Skip(2)), true) };

            InjectionValue[] args = arguments.Select(token => token.Quoted
                ? new InjectionValue(token.Text) : ToConsoleValue(token.Text)).ToArray();
            CallNativeSubrutine(command, args);
        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-exists"></a>

[Українська](UO-Commands-07#entry-api-uo-exists) · [Русский](RU-UO-Commands-07#entry-api-uo-exists) · [English](EN-UO-Commands-06#entry-api-uo-exists) · [Deutsch](DE-UO-Commands-06#entry-api-uo-exists) · [Français](FR-UO-Commands-06#entry-api-uo-exists) · [Italiano](IT-UO-Commands-06#entry-api-uo-exists) · [Español](ES-UO-Commands-06#entry-api-uo-exists) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-exists) · [日本語](JA-UO-Commands-06#entry-api-uo-exists) · [한국어](KO-UO-Commands-06#entry-api-uo-exists)

<a name="entry-api-uo-exists-uoexists"></a>
## UO.Exists

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-exists-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Exists(object? id);
```

클라이언트의 로컬 세계에 삭제되지 않은 개체가 있는지 확인합니다.

<a name="entry-api-uo-exists-매개변수"></a>
### 매개변수

- `id` — 특정 개체의 필수 serial/ID: int, 16진수 문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type이 아닙니다. 지정되지 않은 이름은 0로 해석됩니다. 이 명령은 새 대상을 열지 않습니다.

<a name="entry-api-uo-exists-반환값"></a>
### 반환값

int 1 - serial는 이제 로드된 항목 또는 mobile로 확인됩니다. int 0 - 개체가 클라이언트에 알려지지 않았거나 삭제되었거나 별칭이 설정되지 않았습니다. 이는 객체의 존재에 대한 서버 응답이 아닙니다. 가시 영역 외부의 항목이 서버에 존재할 수 있으며 여기에 0가 표시됩니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-exists-동작"></a>
### 동작

- 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동할 필요도 없습니다.
- 결과는 읽는 순간을 가리킨다. UO.Wait 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.

<a name="entry-api-uo-exists-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-exists-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Exists("backpack");
UO.Print("Exists: " + Convert.ToString(result));
```

<a name="entry-api-uo-exists-1-배낭이-사용-가능한지-확인---직접-스크립트"></a>
#### 1. 배낭이 사용 가능한지 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수 backpack는 자신의 캐릭터 배낭의 별칭 serial입니다.
- 1는 백팩의 내용물이 이미 완전히 수령되었거나 개봉되었다는 의미가 아닙니다.

```csharp
var present = UO.Exists("backpack");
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

<a name="entry-api-uo-exists-2-저장된-serial-다시-확인---스크립트-기능"></a>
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
    if (Truth(UO.Exists(target)))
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

<a name="entry-api-uo-exists-3-id-형식과-객체-존재-구별---스크립트-클래스"></a>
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
        var present = UO.Exists(serial);
        UO.Print("Present 1/0: " + Convert.ToString(present));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-exists-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-exists-uoexistsid--uoexistsinteger"></a>
#### `UO.Exists(id)` — `UO.Exists(Integer)`

**매개변수:** `id` (Integer/String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Exists`](KO-Runtime-Helpers-6#helper-6fc26f41fe0801c4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](KO-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Exists(int id) => bridge.Exists(id);
```

<a name="entry-api-uo-exists-uoexistsid--uoexistsstring"></a>
#### `UO.Exists(id)` — `UO.Exists(String)`

**매개변수:** `id` (Integer/String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Exists`](KO-Runtime-Helpers-9#helper-9b01f9bd1963d6a2).
- [`InjectionScript.Runtime.InjectionApiUO.Exists`](KO-Runtime-Helpers-6#helper-6fc26f41fe0801c4): `Exists(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Exists(string id) => Exists(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-extchangeprofile"></a>

[Українська](UO-Commands-07#entry-api-uo-extchangeprofile) · [Русский](RU-UO-Commands-07#entry-api-uo-extchangeprofile) · [English](EN-UO-Commands-06#entry-api-uo-extchangeprofile) · [Deutsch](DE-UO-Commands-06#entry-api-uo-extchangeprofile) · [Français](FR-UO-Commands-06#entry-api-uo-extchangeprofile) · [Italiano](IT-UO-Commands-06#entry-api-uo-extchangeprofile) · [Español](ES-UO-Commands-06#entry-api-uo-extchangeprofile) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-extchangeprofile) · [日本語](JA-UO-Commands-07#entry-api-uo-extchangeprofile) · [한국어](KO-UO-Commands-06#entry-api-uo-extchangeprofile)

<a name="entry-api-uo-extchangeprofile-uoextchangeprofile"></a>
## UO.ExtChangeProfile

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-extchangeprofile-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.ExtChangeProfile(object? profileName);
dynamic UO.ExtChangeProfile(object? profileName, object? shardName);
dynamic UO.ExtChangeProfile(object? profileName, object? shardName, object? charName);
```

세션 연결이 끊어지면 다음 셀프 클라이언트 연결을 위해 선택한 프로필을 변경합니다.

<a name="entry-api-uo-extchangeprofile-매개변수"></a>
### 매개변수

- `profileName` — 선택된 샤드에 대해 TryResolveProfileCharacter로 확인된 저장된 프로필/캐릭터 이름입니다. 비어 있거나 알 수 없는 이름은 -4를 제공합니다.
- `shardName` — 선택적 샤드 이름. 빈 값은 CurrentProfile.ServerName, World.ServerName 또는 LastServerName를 사용합니다.
- `charName` - 선택적인 캐릭터 이름입니다. 빈 값은 저장된 프로필 이름을 사용합니다.

<a name="entry-api-uo-extchangeprofile-반환값"></a>
### 반환값

int: 0 — 선택 항목이 준비되었습니다. -2 — 관리자 세션 또는 연결/게임 세계가 활성화되어 있습니다. -3 — 둘 이상의 스크립트가 실행됩니다. -4 - 프로필 이름/샤드가 허용되지 않습니다.

<a name="entry-api-uo-extchangeprofile-동작"></a>
### 동작

- ChangeProfile는 빈 샤드/문자를 전달합니다. ExtChangeProfile는 명시적인 샤드와 문자를 허용합니다. 관리자 세션에서는 ClassicUO Manager에서 다른 세션을 선택해야 합니다. 실행 중인 세션은 해당 프로필을 저장합니다.
- 성공하면 현재 프로필을 저장 및 언로드하고 LastServerName를 변경하고 설정을 저장하고 다음 문자를 할당합니다. 연결 자체가 시작되지 않습니다. Connect는 별도로 호출됩니다.

<a name="entry-api-uo-extchangeprofile-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-extchangeprofile-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.ExtChangeProfile("ExampleProfile");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-extchangeprofile-1-실패-코드-확인---직접-스크립트"></a>
#### 1. 실패 코드 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 실제 저장된 프로필 이름을 사용하세요. 음수 코드는 실패를 나타냅니다.

```csharp
var status = UO.ExtChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

<a name="entry-api-uo-extchangeprofile-2-빈-이름---스크립트-기능"></a>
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

<a name="entry-api-uo-extchangeprofile-3-성공적인-선택-후-연결---스크립트-클래스"></a>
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
<a name="entry-api-uo-extchangeprofile-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-extchangeprofile-uoextchangeprofileprofilename--uoextchangeprofileany"></a>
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

<a name="entry-api-uo-extchangeprofile-uoextchangeprofileprofilename-shardname--uoextchangeprofileanyany"></a>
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

<a name="entry-api-uo-extchangeprofile-uoextchangeprofileprofilename-shardname-charname--uoextchangeprofileanyanyany"></a>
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


<a name="entry-api-uo-extendedinfo"></a>

[Українська](UO-Commands-07#entry-api-uo-extendedinfo) · [Русский](RU-UO-Commands-07#entry-api-uo-extendedinfo) · [English](EN-UO-Commands-06#entry-api-uo-extendedinfo) · [Deutsch](DE-UO-Commands-06#entry-api-uo-extendedinfo) · [Français](FR-UO-Commands-06#entry-api-uo-extendedinfo) · [Italiano](IT-UO-Commands-06#entry-api-uo-extendedinfo) · [Español](ES-UO-Commands-06#entry-api-uo-extendedinfo) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-extendedinfo) · [日本語](JA-UO-Commands-07#entry-api-uo-extendedinfo) · [한국어](KO-UO-Commands-06#entry-api-uo-extendedinfo)

<a name="entry-api-uo-extendedinfo-uoextendedinfo"></a>
## UO.ExtendedInfo

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-extendedinfo-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.ExtendedInfo();
```

현재 클라이언트 연결 구성의 4개 필드를 반환합니다.

<a name="entry-api-uo-extendedinfo-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-extendedinfo-반환값"></a>
### 반환값

Array [ClientPath:string, CurrentProfilePath:string, GameServerAddress:string, GameServerPort:int].

<a name="entry-api-uo-extendedinfo-동작"></a>
### 동작

- 필드의 순서는 고정되어 있습니다. ClientPath 및 CurrentProfilePath은 클라이언트 경로입니다. GameServerAddress 및 GameServerPort는 전역 설정을 읽습니다.GlobalSettings.IP/Port: 실제 피어 관리자 세션을 확인하지 않고 구성된 주소입니다. 목록에는 비밀번호가 포함되어 있지 않으며 서버에 정보를 묻는 메시지를 표시하지 않습니다. 프로필/연결을 선택하기 전에 공백 값이 가능합니다.

<a name="entry-api-uo-extendedinfo-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-extendedinfo-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.ExtendedInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-extendedinfo-1-출력-필드---직접-스크립트"></a>
#### 1. 출력 필드 - 직접 스크립트

**매개변수와 실행 흐름:**

- 배열에는 혼합 유형이 포함되어 있으므로 Convert.ToString가 사용됩니다.

```csharp
var info = UO.ExtendedInfo();
for (int i = (int)(0); i <= ArrayLength(info)-1; i += (int)(1))
{
    UO.Print(Convert.ToString(info[i]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-extendedinfo-2-주소-및-포트-인쇄---스크립트-기능"></a>
#### 2. 주소 및 포트 인쇄 - 스크립트 기능

**매개변수와 실행 흐름:**

- 색인 2 및 3은 주소와 포트입니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var info = UO.ExtendedInfo();
    UO.Print(Convert.ToString(info[2]) + ":" + Convert.ToString(info[3]));
    return null;
}
```

<a name="entry-api-uo-extendedinfo-3-프로필-경로-읽기---스크립트-클래스"></a>
#### 3. 프로필 경로 읽기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 색인 1 — CurrentProfilePath, ClientPath 아님.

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
        var info = UO.ExtendedInfo();
        var path = info[1];
        UO.Print(path);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-extendedinfo-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-extendedinfo-uoextendedinfo--uoextendedinfo"></a>
#### `UO.ExtendedInfo()` — `UO.ExtendedInfo()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-6#helper-6a2694280753a353).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](KO-Runtime-Helpers-3#helper-3422af6b90270cdd): `bridge.ClientPath`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](KO-Runtime-Helpers-0#helper-03791d9cd245078e): `bridge.CurrentProfilePath`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerAddress`](KO-Runtime-Helpers-0#helper-0b4808ae21b970c2): `bridge.GameServerAddress`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerPort`](KO-Runtime-Helpers-7#helper-7e99ac1c31c5224d): `bridge.GameServerPort`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "extendedinfo":

                    return new InjectionValue(new[] { new InjectionValue(bridge.ClientPath), new InjectionValue(bridge.CurrentProfilePath), new InjectionValue(bridge.GameServerAddress), new InjectionValue(bridge.GameServerPort) });
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-fillinfowindow"></a>

[Українська](UO-Commands-07#entry-api-uo-fillinfowindow) · [Русский](RU-UO-Commands-07#entry-api-uo-fillinfowindow) · [English](EN-UO-Commands-06#entry-api-uo-fillinfowindow) · [Deutsch](DE-UO-Commands-06#entry-api-uo-fillinfowindow) · [Français](FR-UO-Commands-06#entry-api-uo-fillinfowindow) · [Italiano](IT-UO-Commands-06#entry-api-uo-fillinfowindow) · [Español](ES-UO-Commands-06#entry-api-uo-fillinfowindow) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-fillinfowindow) · [日本語](JA-UO-Commands-07#entry-api-uo-fillinfowindow) · [한국어](KO-UO-Commands-06#entry-api-uo-fillinfowindow)

<a name="entry-api-uo-fillinfowindow-uofillinfowindow"></a>
## UO.FillInfoWindow

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-fillinfowindow-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.FillInfoWindow(object? s);
```

텍스트 창에 한 줄을 추가하여 표시합니다.

<a name="entry-api-uo-fillinfowindow-매개변수"></a>
### 매개변수

- `s` — 줄 텍스트; 값은 string로 변환됩니다.

<a name="entry-api-uo-fillinfowindow-반환값"></a>
### 반환값

void - 반환 값이 없습니다.

<a name="entry-api-uo-fillinfowindow-동작"></a>
### 동작

- 이전에 누적된 행은 MaxTextWindowLines 한도까지 유지됩니다.
- TextPrint는 한 줄을 추가하고 BadNewbieTextWindowGump 자체를 표시합니다. TextOpen는 열린 상태를 확보합니다. 버퍼가 오버플로되면 가장 오래된 줄이 삭제됩니다. 이것은 서버 검프도 아니고 UO.GetInfo도 아닌 별도의 텍스트 창입니다.

<a name="entry-api-uo-fillinfowindow-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-fillinfowindow-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.FillInfoWindow");
UO.FillInfoWindow("Status ready");
```

<a name="entry-api-uo-fillinfowindow-1-라인-표시---직접-스크립트"></a>
#### 1. 라인 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 텍스트가 클라이언트 텍스트 창으로 전송됩니다.

```csharp
UO.FillInfoWindow("Status ready");
```

<a name="entry-api-uo-fillinfowindow-2-변수의-텍스트---스크립트-기능"></a>
#### 2. 변수의 텍스트 - 스크립트 기능

**매개변수와 실행 흐름:**

- 스트링은 국부 전류 HP로 구성됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillInfoWindow(status);
    return null;
}
```

<a name="entry-api-uo-fillinfowindow-3-연속된-두-줄---스크립트-클래스"></a>
#### 3. 연속된 두 줄 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 두 번째 명령은 첫 번째 뒤에 두 번째를 추가합니다.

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
        UO.FillInfoWindow("first");
        UO.FillInfoWindow("second");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-fillinfowindow-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-fillinfowindow-uofillinfowindows--uofillinfowindowany"></a>
#### `UO.FillInfoWindow(s)` — `UO.FillInfoWindow(Any)`

**매개변수:** `s` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-8#helper-80c5f9c3300a8c95).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](KO-Runtime-Helpers-7#helper-7ea4efb7a9a3052c): `bridge.TextPrint(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](KO-Runtime-Helpers-1#helper-1a586c0558acf8ce): `bridge.TextOpen()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "fillinfowindow":

                    bridge.TextPrint(Text(0));

                    bridge.TextOpen();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-fillnewwindow"></a>

[Українська](UO-Commands-07#entry-api-uo-fillnewwindow) · [Русский](RU-UO-Commands-07#entry-api-uo-fillnewwindow) · [English](EN-UO-Commands-06#entry-api-uo-fillnewwindow) · [Deutsch](DE-UO-Commands-06#entry-api-uo-fillnewwindow) · [Français](FR-UO-Commands-06#entry-api-uo-fillnewwindow) · [Italiano](IT-UO-Commands-06#entry-api-uo-fillnewwindow) · [Español](ES-UO-Commands-06#entry-api-uo-fillnewwindow) · [繁體中文](ZH-TW-UO-Commands-06#entry-api-uo-fillnewwindow) · [日本語](JA-UO-Commands-07#entry-api-uo-fillnewwindow) · [한국어](KO-UO-Commands-06#entry-api-uo-fillnewwindow)

<a name="entry-api-uo-fillnewwindow-uofillnewwindow"></a>
## UO.FillNewWindow

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-fillnewwindow-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.FillNewWindow(object? s);
```

클라이언트 텍스트 창의 내용을 지정한 텍스트로 바꾸고 창을 표시합니다.

<a name="entry-api-uo-fillnewwindow-매개변수"></a>
### 매개변수

- `s` — 줄 텍스트; 값은 string로 변환됩니다.

<a name="entry-api-uo-fillnewwindow-반환값"></a>
### 반환값

void - 반환 값이 없습니다.

<a name="entry-api-uo-fillnewwindow-동작"></a>
### 동작

- 한 번의 창 업데이트로 기존 줄을 새 텍스트로 바꿉니다.
- 줄을 추가하려면 `UO.FillInfoWindow(s)`를 사용합니다. 열린 창을 비우려면 `UO.ClearInfoWindow()`를 사용합니다.

<a name="entry-api-uo-fillnewwindow-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-fillnewwindow-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.FillNewWindow");
UO.FillNewWindow("Status ready");
```

<a name="entry-api-uo-fillnewwindow-1-라인-표시---직접-스크립트"></a>
#### 1. 라인 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 텍스트가 클라이언트 텍스트 창으로 전송됩니다.

```csharp
UO.FillNewWindow("Status ready");
```

<a name="entry-api-uo-fillnewwindow-2-변수의-텍스트---스크립트-기능"></a>
#### 2. 변수의 텍스트 - 스크립트 기능

**매개변수와 실행 흐름:**

- 스트링은 국부 전류 HP로 구성됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillNewWindow(status);
    return null;
}
```

<a name="entry-api-uo-fillnewwindow-3-연속된-두-줄---스크립트-클래스"></a>
#### 3. 연속된 두 줄 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 두 번째 명령은 내용을 대체합니다. 남은 것은 두 번째입니다.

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
        UO.FillNewWindow("first");
        UO.FillNewWindow("second");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-fillnewwindow-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-fillnewwindow-uofillnewwindows--uofillnewwindowany"></a>
#### `UO.FillNewWindow(s)` — `UO.FillNewWindow(Any)`

**매개변수:** `s` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-A#helper-a1d9f645af88ef54).
- `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextReplace` — `bridge.TextReplace(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "fillnewwindow": bridge.TextReplace(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-filterspeech"></a>

[Українська](UO-Commands-07#entry-api-uo-filterspeech) · [Русский](RU-UO-Commands-07#entry-api-uo-filterspeech) · [English](EN-UO-Commands-06#entry-api-uo-filterspeech) · [Deutsch](DE-UO-Commands-06#entry-api-uo-filterspeech) · [Français](FR-UO-Commands-06#entry-api-uo-filterspeech) · [Italiano](IT-UO-Commands-06#entry-api-uo-filterspeech) · [Español](ES-UO-Commands-06#entry-api-uo-filterspeech) · [繁體中文](ZH-TW-UO-Commands-06#entry-api-uo-filterspeech) · [日本語](JA-UO-Commands-07#entry-api-uo-filterspeech) · [한국어](KO-UO-Commands-06#entry-api-uo-filterspeech)

<a name="entry-api-uo-filterspeech-uofilterspeech"></a>
## UO.FilterSpeech

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-filterspeech-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.FilterSpeech();
void UO.FilterSpeech(object? enabled);
```

클라이언트 음성 필터를 활성화하거나 비활성화합니다.

<a name="entry-api-uo-filterspeech-매개변수"></a>
### 매개변수

- `enabled` — 선택 값: 인수가 없으면 필터가 켜집니다. 0가 꺼지고 0이 아닌 int가 켜집니다.

<a name="entry-api-uo-filterspeech-반환값"></a>
### 반환값

void - 반환 값이 없습니다.

<a name="entry-api-uo-filterspeech-동작"></a>
### 동작

- 정규화된 플래그를 런타임 상태에 쓰고 이를 관리자에게 전달합니다. 필터는 클라이언트의 처리에 영향을 미칩니다. 서버 이벤트와 기타 로그 설정은 별도로 유지됩니다.

<a name="entry-api-uo-filterspeech-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-filterspeech-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.FilterSpeech");
UO.FilterSpeech();
```

<a name="entry-api-uo-filterspeech-1-인수-없이-활성화---직접-스크립트"></a>
#### 1. 인수 없이 활성화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수 수가 0이면 읽기가 아닌 포함을 의미합니다.

```csharp
UO.FilterSpeech();
```

<a name="entry-api-uo-filterspeech-2-끄기---스크립트-기능"></a>
#### 2. 끄기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 명시적인 0는 클라이언트 필터를 끕니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FilterSpeech(0);
    return null;
}
```

<a name="entry-api-uo-filterspeech-3-켜고-끄기---스크립트-클래스"></a>
#### 3. 켜고 끄기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 필터가 켜지고 명확하게 꺼진 상태로 돌아갑니다.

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
        UO.FilterSpeech(1);
        UO.FilterSpeech(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-filterspeech-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-filterspeech-uofilterspeech--uofilterspeech"></a>
#### `UO.FilterSpeech()` — `UO.FilterSpeech()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-E#helper-e816ec42616b9761).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSpeechFilter`](KO-Runtime-Helpers-8#helper-86f8746f23acdc2f): `bridge.SetSpeechFilter(state.SpeechFilter)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "filterspeech": state.SpeechFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetSpeechFilter(state.SpeechFilter); break;
```

<a name="entry-api-uo-filterspeech-uofilterspeechenabled--uofilterspeechany"></a>
#### `UO.FilterSpeech(enabled)` — `UO.FilterSpeech(Any)`

**매개변수:** `enabled` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-E#helper-e816ec42616b9761).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSpeechFilter`](KO-Runtime-Helpers-8#helper-86f8746f23acdc2f): `bridge.SetSpeechFilter(state.SpeechFilter)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "filterspeech": state.SpeechFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetSpeechFilter(state.SpeechFilter); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-filterweather"></a>

[Українська](UO-Commands-07#entry-api-uo-filterweather) · [Русский](RU-UO-Commands-07#entry-api-uo-filterweather) · [English](EN-UO-Commands-06#entry-api-uo-filterweather) · [Deutsch](DE-UO-Commands-06#entry-api-uo-filterweather) · [Français](FR-UO-Commands-06#entry-api-uo-filterweather) · [Italiano](IT-UO-Commands-06#entry-api-uo-filterweather) · [Español](ES-UO-Commands-06#entry-api-uo-filterweather) · [繁體中文](ZH-TW-UO-Commands-06#entry-api-uo-filterweather) · [日本語](JA-UO-Commands-07#entry-api-uo-filterweather) · [한국어](KO-UO-Commands-06#entry-api-uo-filterweather)

<a name="entry-api-uo-filterweather-uofilterweather"></a>
## UO.FilterWeather

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-filterweather-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.FilterWeather();
void UO.FilterWeather(object? enabled);
```

클라이언트 날씨 필터를 활성화하거나 비활성화합니다.

<a name="entry-api-uo-filterweather-매개변수"></a>
### 매개변수

- `enabled` — 선택 값: 인수가 없으면 필터가 켜집니다. 0가 꺼지고 0이 아닌 int가 켜집니다.

<a name="entry-api-uo-filterweather-반환값"></a>
### 반환값

void - 반환 값이 없습니다.

<a name="entry-api-uo-filterweather-동작"></a>
### 동작

- 정규화된 플래그를 런타임 상태에 쓰고 이를 관리자에게 전달합니다. 필터는 클라이언트의 처리에 영향을 미칩니다. 서버 이벤트와 기타 로그 설정은 별도로 유지됩니다.

<a name="entry-api-uo-filterweather-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-filterweather-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.FilterWeather");
UO.FilterWeather();
```

<a name="entry-api-uo-filterweather-1-인수-없이-활성화---직접-스크립트"></a>
#### 1. 인수 없이 활성화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수 수가 0이면 읽기가 아닌 포함을 의미합니다.

```csharp
UO.FilterWeather();
```

<a name="entry-api-uo-filterweather-2-끄기---스크립트-기능"></a>
#### 2. 끄기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 명시적인 0는 클라이언트 필터를 끕니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FilterWeather(0);
    return null;
}
```

<a name="entry-api-uo-filterweather-3-켜고-끄기---스크립트-클래스"></a>
#### 3. 켜고 끄기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 필터가 켜지고 명확하게 꺼진 상태로 돌아갑니다.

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
        UO.FilterWeather(1);
        UO.FilterWeather(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-filterweather-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-filterweather-uofilterweather--uofilterweather"></a>
#### `UO.FilterWeather()` — `UO.FilterWeather()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-D#helper-d3563e5a8bb96ad2).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetWeatherFilter`](KO-Runtime-Helpers-5#helper-5b46c764fe89922a): `bridge.SetWeatherFilter(state.WeatherFilter)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

<a name="entry-api-uo-filterweather-uofilterweatherenabled--uofilterweatherany"></a>
#### `UO.FilterWeather(enabled)` — `UO.FilterWeather(Any)`

**매개변수:** `enabled` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-D#helper-d3563e5a8bb96ad2).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetWeatherFilter`](KO-Runtime-Helpers-5#helper-5b46c764fe89922a): `bridge.SetWeatherFilter(state.WeatherFilter)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


