[Українська](UO-Topic-diagnostics-introspection) · [Русский](RU-UO-Topic-diagnostics-introspection) · [English](EN-UO-Topic-diagnostics-introspection) · [Deutsch](DE-UO-Topic-diagnostics-introspection) · [Français](FR-UO-Topic-diagnostics-introspection) · [Italiano](IT-UO-Topic-diagnostics-introspection) · [Español](ES-UO-Topic-diagnostics-introspection) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection) · [日本語](JA-UO-Topic-diagnostics-introspection) · [한국어](KO-UO-Topic-diagnostics-introspection)

# 진단 및 성찰

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

물체, 타일 및 검프 검사, 이름, 매개변수 및 서명 확인 API. 서명이 있다고 해서 현재 상태에서 게임 작업의 가능성이 확인되는 것은 아닙니다.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| Help | [UO.Help](KO-UO-Topic-diagnostics-introspection#uo-help) |
| Dump | [UO.Dump](KO-UO-Topic-diagnostics-introspection#uo-dump) |
| Info | [UO.Info](KO-UO-Topic-diagnostics-introspection#uo-info) |
| InfoTile | [UO.InfoTile](KO-UO-Topic-diagnostics-introspection#uo-infotile) |
| InfoGump | [UO.InfoGump](KO-UO-Topic-diagnostics-introspection#uo-infogump) |
| API Name Exists | [UO.ApiNameExists](KO-UO-Topic-diagnostics-introspection#uo-apinameexists) |
| API Signature Exists | [UO.ApiSignatureExists](KO-UO-Topic-diagnostics-introspection#uo-apisignatureexists) |
| API Parameter Exists | [UO.ApiParameterExists](KO-UO-Topic-diagnostics-introspection#uo-apiparameterexists) |
| Version | [UO.Version](KO-UO-Topic-diagnostics-introspection#uo-version) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 점검

[UO.Help](KO-UO-Topic-diagnostics-introspection#uo-help) · [UO.Dump](KO-UO-Topic-diagnostics-introspection#uo-dump) · [UO.Info](KO-UO-Topic-diagnostics-introspection#uo-info) · [UO.InfoColor](KO-UO-Topic-diagnostics-introspection#uo-infocolor) · [UO.GetInfo](KO-UO-Topic-diagnostics-introspection#uo-getinfo) · [UO.ExtendedInfo](KO-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [UO.InfoTile](KO-UO-Topic-diagnostics-introspection#uo-infotile) · [UO.InfoGump](KO-UO-Topic-diagnostics-introspection#uo-infogump) · [UO.InfoGumps](KO-UO-Topic-diagnostics-introspection#uo-infogumps) · [UO.ApiNameExists](KO-UO-Topic-diagnostics-introspection#uo-apinameexists) · [UO.ApiParameterExists](KO-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [UO.ApiSignatureExists](KO-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [UO.Version](KO-UO-Topic-diagnostics-introspection#uo-version) · [UO.ClientInfo](KO-UO-Topic-diagnostics-introspection#uo-clientinfo)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.InfoGump

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-diagnostics-introspection#uo-infogump)

```csharp
UO.InfoGump();
```

### UO.ApiNameExists

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-diagnostics-introspection#uo-apinameexists)

```csharp
return UO.ApiNameExists("UO.GetType");
```

## 전체 명령 참조

---

<a name="uo-apinameexists"></a>
## UO.ApiNameExists

[Українська](UO-Topic-diagnostics-introspection#uo-apinameexists) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-apinameexists) · [English](EN-UO-Topic-diagnostics-introspection#uo-apinameexists) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-apinameexists) · [Français](FR-UO-Topic-diagnostics-introspection#uo-apinameexists) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-apinameexists) · [Español](ES-UO-Topic-diagnostics-introspection#uo-apinameexists) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-apinameexists) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-apinameexists) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-apinameexists)

<a name="uo-apinameexists-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.ApiNameExists(object? name);
```

호출되는 네이티브 함수의 이름이 등록되었는지 확인합니다.

<a name="uo-apinameexists-매개변수"></a>
### 매개변수

- `name` - 필수 string: 호출 표현식이 아닌 등록된 정확한 이름입니다. 케이스와 가장자리 공간은 중요하지 않습니다. UO. 자동으로 추가되지 않습니다. 비어 있거나 알 수 없는 이름은 0를 나타냅니다. 사용자 절차는 고려되지 않습니다.

<a name="uo-apinameexists-반환값"></a>
### 반환값

`int`: `1`은 이름이 등록되었다는 뜻이고 `0`은 등록되지 않았다는 뜻입니다. C#에서는 `result != 0` 또는 `result == 0`을 사용하세요. `int`를 `true`나 `false`와 비교할 수 없습니다. 등록 여부는 서버 동작의 완료를 확인하지 않습니다.

<a name="uo-apinameexists-동작"></a>
### 동작

<a name="uo-apinameexists-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-apinameexists-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.ApiNameExists("UO.GetType");
UO.Print("ApiNameExists: " + Convert.ToString(result));
```

<a name="uo-apinameexists-1-uoapinameexists---1---직접-스크립트"></a>
#### 1. UO.ApiNameExists - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- 첫 번째 예에서는 명시적인 UO를 사용하여 게임 이름을 테스트합니다. 1을 반환합니다. 테스트 중인 정확한 이름과 필요한 경우 인수 수가 호출에 표시됩니다.

```csharp
return UO.ApiNameExists("UO.GetType");
```

<a name="uo-apinameexists-2-uoapinameexists--2--스크립트-기능"></a>
#### 2. UO.ApiNameExists — 2 — 스크립트 기능

네이티브 이름의 등록만 확인합니다. `Convert.ToInt32`는 .NET 메서드이며 UO API 항목이 아니므로 `ApiNameExists`는 `0`을 반환합니다. 이 메서드는 일반 C#에서 계속 사용할 수 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var name = "Convert.ToInt32";
    return UO.ApiNameExists(name);
    return null;
}
```

<a name="uo-apinameexists-3-uoapinameexists---3---시나리오-수업"></a>
#### 3. UO.ApiNameExists - 3 - 시나리오 수업

각 숫자 결과를 `0`과 비교한 다음 `&&`로 두 `bool` 값을 결합합니다. 이 이름들의 결과는 `false`입니다.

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
        return HasBoth("GetType", "UO.GetType");
        return null;
    }

    dynamic HasBoth(dynamic first, dynamic second)
    {
        return UO.ApiNameExists(first) != 0 && UO.ApiNameExists(second) != 0;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-apinameexists-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-apinameexists-uoapinameexistsname--uoapinameexistsstring"></a>
#### `UO.ApiNameExists(name)` — `UO.ApiNameExists(String)`

**매개변수:** `name` (String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ApiNameExists`](KO-Runtime-Helpers-0#helper-0b04464a550f85ad).
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeApiName`](KO-Runtime-Helpers-6#helper-64f147eab42c6214): `NormalizeApiName(name)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int ApiNameExists(string name)

        {

            string normalized = NormalizeApiName(name);

            return metadata.NativeSubrutines.Any(definition =>

                definition.Name.Equals(normalized, StringComparison.OrdinalIgnoreCase)) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-apiparameterexists"></a>
## UO.ApiParameterExists

[Українська](UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [English](EN-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Français](FR-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Español](ES-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-apiparameterexists)

<a name="uo-apiparameterexists-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.ApiParameterExists(object? name);
```

런타임 값이나 명명된 개체가 등록되어 있는지 확인합니다.

<a name="uo-apiparameterexists-매개변수"></a>
### 매개변수

- `name` - 필수 string: 호출 표현식이 아닌 등록된 정확한 이름입니다. 케이스와 가장자리 공간은 중요하지 않습니다. UO. 자동으로 추가되지 않습니다. 비어 있거나 알 수 없는 이름은 0를 나타냅니다. 사용자 절차는 고려되지 않습니다.

<a name="uo-apiparameterexists-반환값"></a>
### 반환값

`int`: `1`은 이름이 등록되었다는 뜻이고 `0`은 등록되지 않았다는 뜻입니다. C#에서는 `result != 0` 또는 `result == 0`을 사용하세요. `int`를 `true`나 `false`와 비교할 수 없습니다. 등록 여부는 서버 동작의 완료를 확인하지 않습니다.

<a name="uo-apiparameterexists-동작"></a>
### 동작

<a name="uo-apiparameterexists-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-apiparameterexists-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.ApiParameterExists("backpack");
UO.Print("ApiParameterExists: " + Convert.ToString(result));
```

<a name="uo-apiparameterexists-1-uoapiparameterexists---1---직접-스크립트"></a>
#### 1. UO.ApiParameterExists - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- 첫 번째 예에서는 명시적인 UO를 사용하여 게임 이름을 테스트합니다. 1을 반환합니다. 테스트 중인 정확한 이름과 필요한 경우 인수 수가 호출에 표시됩니다.

```csharp
return UO.ApiParameterExists("UO.GetHP");
```

<a name="uo-apiparameterexists-2-uoapiparameterexists--2--스크립트-기능"></a>
#### 2. UO.ApiParameterExists — 2 — 스크립트 기능

등록된 `backpack` 선택자를 확인하며 결과는 `1`입니다. C# 메서드의 매개변수나 게임 세계에서 배낭의 존재를 확인하는 기능은 아닙니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var name = "backpack";
    return UO.ApiParameterExists(name);
    return null;
}
```

<a name="uo-apiparameterexists-3-uoapiparameterexists---3---시나리오-수업"></a>
#### 3. UO.ApiParameterExists - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- 세 번째 예에는 완전한 도우미 함수가 포함되어 있습니다. 제거된 짧은 형식이나 지원되지 않는 형식을 사용 가능한 형식과 비교합니다. 매개변수 이름, 첫 번째, 두 번째 및 개수 패스 이름/개수는 변경되지 않습니다. 결과는 호출 확인의 경우 0이고 값 확인의 경우 0:1입니다.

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
        return CompareNames("GetHP", "UO.GetHP");
        return null;
    }

    dynamic CompareNames(dynamic first, dynamic second)
    {
        return Convert.ToString(UO.ApiParameterExists(first)) + ":" + Convert.ToString(UO.ApiParameterExists(second));
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-apiparameterexists-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-apiparameterexists-uoapiparameterexistsname--uoapiparameterexistsstring"></a>
#### `UO.ApiParameterExists(name)` — `UO.ApiParameterExists(String)`

**매개변수:** `name` (String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ApiParameterExists`](KO-Runtime-Helpers-5#helper-5a06539c0d471ef3).
- [`InjectionScript.Runtime.Metadata.IntrinsicVariableExists`](KO-Runtime-Helpers-B#helper-b2372a7e4d1be25e): `metadata.IntrinsicVariableExists(value)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int ApiParameterExists(string name)

        {

            string value = (name ?? string.Empty).Trim();

            if (value.Length == 0)

                return 0;



            if (Metadata.ShortcutVariables.Any(item => item.Equals(value, StringComparison.OrdinalIgnoreCase)))

                return 1;



            return metadata.IntrinsicVariableExists(value) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-apisignatureexists"></a>
## UO.ApiSignatureExists

[Українська](UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [English](EN-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Français](FR-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Español](ES-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-apisignatureexists)

<a name="uo-apisignatureexists-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.ApiSignatureExists(object? name, object? argumentCount);
```

주어진 개수의 인수로 이름 등록을 테스트합니다.

<a name="uo-apisignatureexists-매개변수"></a>
### 매개변수

- `name` - 필수 string: 호출 표현식이 아닌 등록된 정확한 이름입니다. 케이스와 가장자리 공간은 중요하지 않습니다. UO. 자동으로 추가되지 않습니다. 비어 있거나 알 수 없는 이름은 0를 나타냅니다. 사용자 절차는 고려되지 않습니다.
- `argumentCount` — 필수 int: 명시적으로 전달된 선택적 인수를 포함한 위치 인수의 총 개수입니다. 음수이거나 지원되지 않는 수량은 0입니다. 인수 자체의 유형은 확인되지 않습니다.

<a name="uo-apisignatureexists-반환값"></a>
### 반환값

`int`: `1`은 이름이 등록되었다는 뜻이고 `0`은 등록되지 않았다는 뜻입니다. C#에서는 `result != 0` 또는 `result == 0`을 사용하세요. `int`를 `true`나 `false`와 비교할 수 없습니다. 등록 여부는 서버 동작의 완료를 확인하지 않습니다.

<a name="uo-apisignatureexists-동작"></a>
### 동작

<a name="uo-apisignatureexists-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-apisignatureexists-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.ApiSignatureExists("UO.GetType", 1);
UO.Print("ApiSignatureExists: " + Convert.ToString(result));
```

<a name="uo-apisignatureexists-1-uoapisignatureexists---1---직접-스크립트"></a>
#### 1. UO.ApiSignatureExists - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- 첫 번째 예에서는 명시적인 UO를 사용하여 게임 이름을 테스트합니다. 1을 반환합니다. 테스트 중인 정확한 이름과 필요한 경우 인수 수가 호출에 표시됩니다.

```csharp
return UO.ApiSignatureExists("UO.GetType",1);
```

<a name="uo-apisignatureexists-2-uoapisignatureexists--2--스크립트-기능"></a>
#### 2. UO.ApiSignatureExists — 2 — 스크립트 기능

`UO.FindType`의 인수가 하나인 형식과 없는 형식을 확인합니다. 결과는 문자열 `"1:0"`이며, 인수가 없는 형식은 등록되지 않았습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    return Convert.ToString(UO.ApiSignatureExists("UO.FindType", 1)) + ":" + Convert.ToString(UO.ApiSignatureExists("UO.FindType", 0));
    return null;
}
```

<a name="uo-apisignatureexists-3-uoapisignatureexists---3---시나리오-수업"></a>
#### 3. UO.ApiSignatureExists - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- 세 번째 예에는 완전한 도우미 함수가 포함되어 있습니다. 제거된 짧은 형식이나 지원되지 않는 형식을 사용 가능한 형식과 비교합니다. 매개변수 이름, 첫 번째, 두 번째 및 개수 패스 이름/개수는 변경되지 않습니다. 결과는 호출 확인의 경우 0이고 값 확인의 경우 0:1입니다.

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
        return CheckForm("UO.GetType", 0);
        return null;
    }

    dynamic CheckForm(dynamic name, dynamic count)
    {
        return UO.ApiSignatureExists(name, count);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-apisignatureexists-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-apisignatureexists-uoapisignatureexistsname-argumentcount--uoapisignatureexistsstringinteger"></a>
#### `UO.ApiSignatureExists(name, argumentCount)` — `UO.ApiSignatureExists(String,Integer)`

**매개변수:** `name` (String), `argumentCount` (Integer)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ApiSignatureExists`](KO-Runtime-Helpers-3#helper-300ad5ea123b474b).
- [`InjectionScript.Runtime.Metadata.NativeSubrutineExists`](KO-Runtime-Helpers-D#helper-d277bd32545f6cd4): `metadata.NativeSubrutineExists(NormalizeApiName(name), argumentCount)`.
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeApiName`](KO-Runtime-Helpers-6#helper-64f147eab42c6214): `NormalizeApiName(name)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int ApiSignatureExists(string name, int argumentCount)

            => metadata.NativeSubrutineExists(NormalizeApiName(name), argumentCount) ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientinfo"></a>
## UO.ClientInfo

[Українська](UO-Topic-diagnostics-introspection#uo-clientinfo) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-clientinfo) · [English](EN-UO-Topic-diagnostics-introspection#uo-clientinfo) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-clientinfo) · [Français](FR-UO-Topic-diagnostics-introspection#uo-clientinfo) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-clientinfo) · [Español](ES-UO-Topic-diagnostics-introspection#uo-clientinfo) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-clientinfo) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-clientinfo) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-clientinfo)

<a name="uo-clientinfo-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.ClientInfo();
```

실행 중인 클라이언트에 대한 간략한 정보를 읽습니다.

<a name="uo-clientinfo-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-clientinfo-반환값"></a>
### 반환값

3개의 배열 string: [0] - 제품 이름, [1] - 실행 중인 클라이언트 버전, [2] - 클라이언트 디렉터리. 인덱스는 0로 시작합니다. 이것은 문자열 JSON도 아니고 사전도 아닙니다.

<a name="uo-clientinfo-동작"></a>
### 동작

- RuntimeProductName, RuntimeProductVersion 및 ClientPath에서 데이터를 읽습니다. 이 명령은 아무것도 변경하지 않으며 서버에 아무것도 보내지 않습니다.
- 일반 도우미 함수에서 색인을 생성하기 전에 ArrayLength를 사용하세요. 클라이언트 정보를 캐릭터 능력치나 서버 버전과 혼동하지 마세요.
- 현재 ClassicUO 클라이언트에 대한 정보를 읽습니다.

<a name="uo-clientinfo-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-clientinfo-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.ClientInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-clientinfo-1-세-가지-필드-모두-읽기---직접-스크립트"></a>
#### 1. 세 가지 필드 모두 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0 - 제품, 1 - 버전, 2 - 카탈로그. 버전 값은 시작 시 가져옵니다. 이 예에서는 수정되지 않았습니다.

```csharp
var info = UO.ClientInfo();
UO.Print("Product: " + info[0]);
UO.Print("Client version: " + info[1]);
UO.Print("Client folder: " + info[2]);
```

<a name="uo-clientinfo-2-배열을-통한-루프---스크립트-기능"></a>
#### 2. 배열을 통한 루프 - 스크립트 기능

**매개변수와 실행 흐름:**

- ArrayLength는 필드 수를 반환합니다. 마지막 유효한 인덱스는 길이에서 1을 뺀 값과 같습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var info = UO.ClientInfo();
    var i = 0;
    while (Truth(i < ArrayLength(info)))
    {
        UO.Print(Convert.ToString(i) + ": " + info[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientinfo-3-완전한-클라이언트-서명-검색-기능---스크립트-클래스"></a>
#### 3. 완전한 클라이언트 서명 검색 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- ClientCaption는 제목과 버전 문자열을 반환합니다. 원래 배열은 변경되지 않습니다.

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
        UO.Print(ClientCaption());
        return null;
    }

    dynamic ClientCaption()
    {
        var info = UO.ClientInfo();
        if (Truth(ArrayLength(info) < 2))
        {
            return "Client information unavailable";
        }

        return info[0] + " / " + info[1];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientinfo-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-clientinfo-uoclientinfo--uoclientinfo"></a>
#### `UO.ClientInfo()` — `UO.ClientInfo()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Array`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-f163501b231ae31c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductName`](KO-Runtime-Helpers-A#helper-a0531e710e3c33a8): `bridge.RuntimeProductName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductVersion`](KO-Runtime-Helpers-0#helper-0582d841b89f6032): `bridge.RuntimeProductVersion`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](KO-Runtime-Helpers-3#helper-3422af6b90270cdd): `bridge.ClientPath`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "clientinfo":

                    return new InjectionValue(new[]

                    {

                        new InjectionValue(bridge.RuntimeProductName),

                        new InjectionValue(bridge.RuntimeProductVersion),

                        new InjectionValue(bridge.ClientPath)

                    });
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dump"></a>
## UO.Dump

[Українська](UO-Topic-diagnostics-introspection#uo-dump) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-dump) · [English](EN-UO-Topic-diagnostics-introspection#uo-dump) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-dump) · [Français](FR-UO-Topic-diagnostics-introspection#uo-dump) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-dump) · [Español](ES-UO-Topic-diagnostics-introspection#uo-dump) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-dump) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-dump) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-dump)

<a name="uo-dump-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Dump();
void UO.Dump(object? @object);
```

클라이언트에 알려진 개체의 진단 스냅샷을 인쇄합니다.

<a name="uo-dump-매개변수"></a>
### 매개변수

- `object` - 선택사항 serial/링크. 인수가 없으면 bridge.LastTarget가 사용됩니다.

<a name="uo-dump-반환값"></a>
### 반환값

void - 반환 값이 없습니다.

<a name="uo-dump-동작"></a>
### 동작

- 메시지에는 serial(0xXXXXXXXX), 이름, graphic/type, hue 및 X/Y/Z가 포함됩니다. 필드는 로컬 모델에서 읽혀집니다. 누락된 객체는 빈 이름과 null 필드를 제공합니다. 이 명령은 최신 서버 속성을 요청하지 않습니다.

<a name="uo-dump-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-dump-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Dump");
UO.Dump();
```

<a name="uo-dump-1-마지막-대상의-스냅샷---직접-스크립트"></a>
#### 1. 마지막 대상의 스냅샷 - 직접 스크립트

**매개변수와 실행 흐름:**

- 누락된 인수는 LastTarget를 의미합니다.

```csharp
UO.Dump();
```

<a name="uo-dump-2-셀프샷---스크립트-기능"></a>
#### 2. 셀프샷 - 스크립트 기능

**매개변수와 실행 흐름:**

- 모든 필드는 자신의 캐릭터에 따라 다릅니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Dump("self");
    return null;
}
```

<a name="uo-dump-3-검사된-개체의-스냅샷---스크립트-클래스"></a>
#### 3. 검사된 개체의 스냅샷 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Exists 테스트는 필드가 0인 객체에서 누락된 모델을 분리합니다.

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
        var id = UO.LastTarget();
        if (Truth(UO.Exists(id)))
        {
            UO.Dump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-dump-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-dump-uodump--uodump"></a>
#### `UO.Dump()` — `UO.Dump()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-5#helper-5878b956269590c4).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](KO-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](KO-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](KO-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](KO-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](KO-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](KO-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](KO-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "dump":

                {

                    int id = Arg(0, bridge.LastTarget);

                    SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}");

                    break;

                }
```

<a name="uo-dump-uodumpobject--uodumpany"></a>
#### `UO.Dump(object)` — `UO.Dump(Any)`

**매개변수:** `object` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-5#helper-5878b956269590c4).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](KO-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](KO-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](KO-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](KO-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](KO-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](KO-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](KO-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "dump":

                {

                    int id = Arg(0, bridge.LastTarget);

                    SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}");

                    break;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-extendedinfo"></a>
## UO.ExtendedInfo

[Українська](UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [English](EN-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Français](FR-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Español](ES-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-extendedinfo)

<a name="uo-extendedinfo-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.ExtendedInfo();
```

현재 클라이언트 연결 구성의 4개 필드를 반환합니다.

<a name="uo-extendedinfo-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-extendedinfo-반환값"></a>
### 반환값

Array [ClientPath:string, CurrentProfilePath:string, GameServerAddress:string, GameServerPort:int].

<a name="uo-extendedinfo-동작"></a>
### 동작

- 필드의 순서는 고정되어 있습니다. ClientPath 및 CurrentProfilePath은 클라이언트 경로입니다. GameServerAddress 및 GameServerPort는 전역 설정을 읽습니다.GlobalSettings.IP/Port: 실제 피어 관리자 세션을 확인하지 않고 구성된 주소입니다. 목록에는 비밀번호가 포함되어 있지 않으며 서버에 정보를 묻는 메시지를 표시하지 않습니다. 프로필/연결을 선택하기 전에 공백 값이 가능합니다.

<a name="uo-extendedinfo-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-extendedinfo-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.ExtendedInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-extendedinfo-1-출력-필드---직접-스크립트"></a>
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

<a name="uo-extendedinfo-2-주소-및-포트-인쇄---스크립트-기능"></a>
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

<a name="uo-extendedinfo-3-프로필-경로-읽기---스크립트-클래스"></a>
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
<a name="uo-extendedinfo-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-extendedinfo-uoextendedinfo--uoextendedinfo"></a>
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

---

<a name="uo-getinfo"></a>
## UO.GetInfo

[Українська](UO-Topic-diagnostics-introspection#uo-getinfo) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-getinfo) · [English](EN-UO-Topic-diagnostics-introspection#uo-getinfo) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-getinfo) · [Français](FR-UO-Topic-diagnostics-introspection#uo-getinfo) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-getinfo) · [Español](ES-UO-Topic-diagnostics-introspection#uo-getinfo) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-getinfo) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-getinfo) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-getinfo)

<a name="uo-getinfo-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.GetInfo(object? arg);
```

정확한 문자 선택기에 대해서만 문자 이름을 반환합니다.

<a name="uo-getinfo-매개변수"></a>
### 매개변수

- `arg` - string. 문자 호출의 정확한 대소문자 구분 값 GetName("self"); 다른 값은 인식되지 않습니다.

<a name="uo-getinfo-반환값"></a>
### 반환값

string — 캐릭터의 캐릭터 이름입니다. 다른 모든 인수의 경우 문자열 리터럴 UNKNOWN. 문자가 없으면 이름이 비어 있을 수 있습니다.

<a name="uo-getinfo-동작"></a>
### 동작

- 비교 StringComparison.Ordinal은 대소문자를 구분합니다. 문자 선택기만 지원됩니다. 이 명령은 네트워크를 요청하지 않으며 로컬 문자 모델에서 이름을 읽습니다. 창 FillInfoWindow은 별도로 제어됩니다.

<a name="uo-getinfo-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getinfo-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetInfo("character");
UO.Print("GetInfo: " + Convert.ToString(result));
```

<a name="uo-getinfo-1-캐릭터-이름---직접-스크립트"></a>
#### 1. 캐릭터 이름 - 직접 스크립트

**매개변수와 실행 흐름:**

- 정확한 문자 리터럴은 self입니다.

```csharp
var name = UO.GetInfo("character");
UO.Print(name);
```

<a name="uo-getinfo-2-기타-사례---스크립트-기능"></a>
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

<a name="uo-getinfo-3-알-수-없는-선택기---스크립트-클래스"></a>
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
<a name="uo-getinfo-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getinfo-uogetinfoarg--uogetinfostring"></a>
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

---

<a name="uo-help"></a>
## UO.Help

[Українська](UO-Topic-diagnostics-introspection#uo-help) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-help) · [English](EN-UO-Topic-diagnostics-introspection#uo-help) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-help) · [Français](FR-UO-Topic-diagnostics-introspection#uo-help) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-help) · [Español](ES-UO-Topic-diagnostics-introspection#uo-help) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-help) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-help) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-help)

<a name="uo-help-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Help();
```

<a name="uo-help-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-help-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-help-동작"></a>
### 동작

- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

<a name="uo-help-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-help-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Help");
UO.Help();
```

<a name="uo-help-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- C# IDE에 대한 로컬 힌트를 표시합니다.

```csharp
UO.Help();
```

<a name="uo-help-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias는 UO.*, 구성된 채팅 접두사 및 옵션 > C# IDE > SystemMessage를 통한 수동에 대한 줄을 표시합니다. 도움 요청은 서버로 전송되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Help();
    UO.OpenIDE();
    return null;
}
```

<a name="uo-help-3-전체-도우미-기능---스크립트-클래스"></a>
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
        UO.Help();
        UO.Print("Options > C# IDE > Manual");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-help-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-help-uohelp--uohelp"></a>
#### `UO.Help()` — `UO.Help()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-F#helper-f515f9c3254e6c2f).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("C# Scripts IDE: use UO.* in scripts or the configured chat prefix. Open Options > C# Scripts IDE > Manual.")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "help": SystemMessage("C# Scripts IDE: use UO.* in scripts or the configured chat prefix. Open Options > C# Scripts IDE > Manual."); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-info"></a>
## UO.Info

## C# 시그니처

```csharp
string UO.Info();
string UO.Info(object? serial);
string UO.Info(object? type, object? x, object? y);
string UO.Info(object? type, object? x, object? y, object? z);
```

### 동작 및 반환값

Info 쿼리는 데이터를 스크립트에 반환하며 게임 창이 열려 있으면 필드 이름과 값을 분리한 표도 엽니다. 구분선, 선택, Ctrl+C와 스크롤을 지원합니다. 그래픽 창이 없으면 GUI를 만들지 않습니다. 클라이언트가 아는 정보만 제공하며 서버의 비공개 상태는 조회할 수 없습니다.

Info는 아이템이나 캐릭터, InfoTile은 지형과 정적 개체, InfoGump는 지정 서버 창, InfoGumps는 활성 서버 창 목록을 조사합니다. Info와 InfoTile에 인수가 없으면 그래픽 대상 커서를 요청합니다. 창이 없으면 serial 또는 좌표를 지정하세요. 인수 없는 반환 문자열은 대상 선택 안내입니다.

### 매개변수

- `serial` — 객체 시리얼 번호 또는 저장된 별칭.
- `type` — 아이템 그래픽 ID. -1은 지정 위치의 모든 종류와 일치.
- `x` — 월드 X 좌표.
- `y` — 월드 Y 좌표.
- `z` — Z 높이. 짧은 형식은 0 사용.

접두사는 C# Scripts IDE에서 설정하며 #은 예시입니다. 인수는 공백으로 구분하고 따옴표 안의 텍스트는 하나의 인수입니다. id는 serial, type은 graphic입니다. xy x y [z]는 해당 위치의 첫 로드 개체, type만 쓰면 첫 일치 개체를 선택합니다. InfoTile(x,y,map)의 세 번째 인수는 Z가 아니라 지도입니다.

### 채팅 명령

```text
#info
#UO.Info id 0x40001234
#info type 0x0EED
#info xy 1450 1690
#info type 0x0EED xy 1450 1690 0
```

### 완전한 C# 예제

각 코드 블록은 완전한 독립 .csx입니다. 예시 serial, type과 좌표를 바꾸세요. 인수 순서와 C# 명명된 인수는 시그니처를 따릅니다.

### 1

```csharp
string report = UO.Info(0x40001234);
UO.Print(report);
```

### 2

```csharp
string InspectSelf() => UO.Info("self");
UO.Print(InspectSelf());
```

### 3

```csharp
foreach (int serial in new[] { 0x40001234, 0x40005678 })
{
    string report = UO.Info(serial);
    UO.Print(report);
}
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        string report = api.Info(0x40001234);
        api.Print(report);
    }
}
```

### 내부 호출

```text
CSharpGameApi.Info
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.Info
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```

<a name="uo-info-c-시그니처"></a>
<a name="uo-info-매개변수"></a>
<a name="uo-info-반환값"></a>
<a name="uo-info-동작"></a>
<a name="uo-info-독립-실행-c-스크립트"></a>
<a name="uo-info-간단한-예제"></a>
<a name="uo-info-1-스크립트에서-자신에-대한-정보---직접-스크립트"></a>
<a name="uo-info-2-명명된-개체-확인---스크립트-기능"></a>
<a name="uo-info-3-마지막-타겟과-별도의-독서-type---시나리오-수업"></a>
<a name="uo-info-명령-구현"></a>
<a name="uo-info-uoinfo--uoinfo"></a>
<a name="uo-info-uoinfoobject--uoinfoany"></a>

---

<a name="uo-infocolor"></a>
## UO.InfoColor

## C# 시그니처

```csharp
string UO.InfoColor();
string UO.InfoColor(object? serial);
```

### 동작 및 반환값

Info 쿼리는 데이터를 스크립트에 반환하며 게임 창이 열려 있으면 필드 이름과 값을 분리한 표도 엽니다. 구분선, 선택, Ctrl+C와 스크롤을 지원합니다. 그래픽 창이 없으면 GUI를 만들지 않습니다. 클라이언트가 아는 정보만 제공하며 서버의 비공개 상태는 조회할 수 없습니다.

Info는 아이템이나 캐릭터, InfoTile은 지형과 정적 개체, InfoGump는 지정 서버 창, InfoGumps는 활성 서버 창 목록을 조사합니다. Info와 InfoTile에 인수가 없으면 그래픽 대상 커서를 요청합니다. 창이 없으면 serial 또는 좌표를 지정하세요. 인수 없는 반환 문자열은 대상 선택 안내입니다.

### 매개변수

- `serial` — 객체 시리얼 번호 또는 저장된 별칭.

접두사는 C# Scripts IDE에서 설정하며 #은 예시입니다. 인수는 공백으로 구분하고 따옴표 안의 텍스트는 하나의 인수입니다. id는 serial, type은 graphic입니다. xy x y [z]는 해당 위치의 첫 로드 개체, type만 쓰면 첫 일치 개체를 선택합니다. InfoTile(x,y,map)의 세 번째 인수는 Z가 아니라 지도입니다.

### 채팅 명령

```text
#infocolor 0x40001234
```

### 완전한 C# 예제

각 코드 블록은 완전한 독립 .csx입니다. 예시 serial, type과 좌표를 바꾸세요. 인수 순서와 C# 명명된 인수는 시그니처를 따릅니다.

### 1

```csharp
UO.Print(UO.InfoColor(0x40001234));
```

### 2

```csharp
string report = UO.InfoColor();
UO.Print(report);
```

### 3

```csharp
foreach (int serial in new[] { 0x40001234, 0x40005678 })
    UO.Print(UO.InfoColor(serial));
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoColor(0x40001234));
    }
}
```

### 내부 호출

```text
CSharpGameApi.InfoColor
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoColor
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```

<a name="uo-infocolor-c-시그니처"></a>
<a name="uo-infocolor-매개변수"></a>
<a name="uo-infocolor-반환값"></a>
<a name="uo-infocolor-동작"></a>
<a name="uo-infocolor-독립-실행-c-스크립트"></a>
<a name="uo-infocolor-간단한-예제"></a>
<a name="uo-infocolor-1-직접-통화---직접-스크립트"></a>
<a name="uo-infocolor-2-명시적-옵션---스크립트-기능"></a>
<a name="uo-infocolor-3-전체-도우미-기능---스크립트-클래스"></a>
<a name="uo-infocolor-명령-구현"></a>
<a name="uo-infocolor-uoinfocolor--uoinfocolor"></a>
<a name="uo-infocolor-uoinfocolorobject--uoinfocolorany"></a>

---

<a name="uo-infogump"></a>
## UO.InfoGump

## C# 시그니처

```csharp
string UO.InfoGump();
string UO.InfoGump(object? gump);
```

### 동작 및 반환값

Info 쿼리는 데이터를 스크립트에 반환하며 게임 창이 열려 있으면 필드 이름과 값을 분리한 표도 엽니다. 구분선, 선택, Ctrl+C와 스크롤을 지원합니다. 그래픽 창이 없으면 GUI를 만들지 않습니다. 클라이언트가 아는 정보만 제공하며 서버의 비공개 상태는 조회할 수 없습니다.

InfoGump()와 InfoGump last / Info Gump Last Gump는 마지막 활성 서버 창을 읽습니다. 명시적 ID로 특정 창을 선택할 수 있습니다. 정보 창은 마지막 서버 gump를 대체하지 않습니다. InfoGumps는 목록을 반환하고 그래픽 창이 있으면 표로 표시합니다.

### 매개변수

- `gump` — 서버 창 ID 또는 인덱스. -1은 마지막 활성 창.

접두사는 C# Scripts IDE에서 설정하며 #은 예시입니다. 인수는 공백으로 구분하고 따옴표 안의 텍스트는 하나의 인수입니다. id는 serial, type은 graphic입니다. xy x y [z]는 해당 위치의 첫 로드 개체, type만 쓰면 첫 일치 개체를 선택합니다. InfoTile(x,y,map)의 세 번째 인수는 Z가 아니라 지도입니다.

### 채팅 명령

```text
#infogump
#infogump last
#info gump last gump
#infogump 0x12345678
```

### 완전한 C# 예제

각 코드 블록은 완전한 독립 .csx입니다. 예시 serial, type과 좌표를 바꾸세요. 인수 순서와 C# 명명된 인수는 시그니처를 따릅니다.

### 1

```csharp
string report = UO.InfoGump();
UO.Print(report);
```

### 2

```csharp
UO.Print(UO.InfoGump(0x12345678));
```

### 3

```csharp
string ReadLatestWindow() => UO.InfoGump();
UO.Print(ReadLatestWindow());
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        string report = api.InfoGump();
        api.Print(report);
    }
}
```

### 내부 호출

```text
CSharpGameApi.InfoGump
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoGump
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```

<a name="uo-infogump-c-시그니처"></a>
<a name="uo-infogump-매개변수"></a>
<a name="uo-infogump-반환값"></a>
<a name="uo-infogump-동작"></a>
<a name="uo-infogump-독립-실행-c-스크립트"></a>
<a name="uo-infogump-간단한-예제"></a>
<a name="uo-infogump-1-검사기-열기---직접-스크립트"></a>
<a name="uo-infogump-2-특정-id-탐색---스크립트-기능"></a>
<a name="uo-infogump-3-목록을-본-다음-특정-창을-봅니다---스크립트-클래스"></a>
<a name="uo-infogump-명령-구현"></a>
<a name="uo-infogump-uoinfogump--uoinfogump"></a>
<a name="uo-infogump-uoinfogumpgump--uoinfogumpany"></a>

---

<a name="uo-infogumps"></a>
## UO.InfoGumps

## C# 시그니처

```csharp
string UO.InfoGumps();
string UO.InfoGumps(object? gump);
```

### 동작 및 반환값

Info 쿼리는 데이터를 스크립트에 반환하며 게임 창이 열려 있으면 필드 이름과 값을 분리한 표도 엽니다. 구분선, 선택, Ctrl+C와 스크롤을 지원합니다. 그래픽 창이 없으면 GUI를 만들지 않습니다. 클라이언트가 아는 정보만 제공하며 서버의 비공개 상태는 조회할 수 없습니다.

InfoGump()와 InfoGump last / Info Gump Last Gump는 마지막 활성 서버 창을 읽습니다. 명시적 ID로 특정 창을 선택할 수 있습니다. 정보 창은 마지막 서버 gump를 대체하지 않습니다. InfoGumps는 목록을 반환하고 그래픽 창이 있으면 표로 표시합니다.

### 매개변수

- `gump` — 서버 창 ID 또는 인덱스. -1은 마지막 활성 창.

접두사는 C# Scripts IDE에서 설정하며 #은 예시입니다. 인수는 공백으로 구분하고 따옴표 안의 텍스트는 하나의 인수입니다. id는 serial, type은 graphic입니다. xy x y [z]는 해당 위치의 첫 로드 개체, type만 쓰면 첫 일치 개체를 선택합니다. InfoTile(x,y,map)의 세 번째 인수는 Z가 아니라 지도입니다.

### 채팅 명령

```text
#infogumps
```

### 완전한 C# 예제

각 코드 블록은 완전한 독립 .csx입니다. 예시 serial, type과 좌표를 바꾸세요. 인수 순서와 C# 명명된 인수는 시그니처를 따릅니다.

### 1

```csharp
UO.Print(UO.InfoGumps());
```

### 2

```csharp
string report = UO.InfoGumps(0x12345678);
UO.Print(report);
```

### 3

```csharp
string ReadAllWindows() => UO.InfoGumps();
UO.Print(ReadAllWindows());
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoGumps());
    }
}
```

### 내부 호출

```text
CSharpGameApi.InfoGumps
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoGumps
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```

<a name="uo-infogumps-c-시그니처"></a>
<a name="uo-infogumps-매개변수"></a>
<a name="uo-infogumps-반환값"></a>
<a name="uo-infogumps-동작"></a>
<a name="uo-infogumps-독립-실행-c-스크립트"></a>
<a name="uo-infogumps-간단한-예제"></a>
<a name="uo-infogumps-1-검사기-열기---직접-스크립트"></a>
<a name="uo-infogumps-2-특정-id-탐색---스크립트-기능"></a>
<a name="uo-infogumps-3-목록을-본-다음-특정-창을-봅니다---스크립트-클래스"></a>
<a name="uo-infogumps-명령-구현"></a>
<a name="uo-infogumps-uoinfogumps--uoinfogumps"></a>
<a name="uo-infogumps-uoinfogumpsgump--uoinfogumpsany"></a>

---

<a name="uo-infotile"></a>
## UO.InfoTile

## C# 시그니처

```csharp
string UO.InfoTile();
string UO.InfoTile(object? x);
string UO.InfoTile(object? x, object? y);
string UO.InfoTile(object? x, object? y, object? map);
string UO.InfoTile(object? type, object? x, object? y, object? z);
string UO.InfoTile(object? type, object? x, object? y, object? z, object? map);
```

### 동작 및 반환값

Info 쿼리는 데이터를 스크립트에 반환하며 게임 창이 열려 있으면 필드 이름과 값을 분리한 표도 엽니다. 구분선, 선택, Ctrl+C와 스크롤을 지원합니다. 그래픽 창이 없으면 GUI를 만들지 않습니다. 클라이언트가 아는 정보만 제공하며 서버의 비공개 상태는 조회할 수 없습니다.

Info는 아이템이나 캐릭터, InfoTile은 지형과 정적 개체, InfoGump는 지정 서버 창, InfoGumps는 활성 서버 창 목록을 조사합니다. Info와 InfoTile에 인수가 없으면 그래픽 대상 커서를 요청합니다. 창이 없으면 serial 또는 좌표를 지정하세요. 인수 없는 반환 문자열은 대상 선택 안내입니다.

### 매개변수

- `map` — 맵 번호. 생략하면 현재 맵 사용.
- `type` — 아이템 그래픽 ID. -1은 지정 위치의 모든 종류와 일치.
- `x` — 월드 X 좌표.
- `y` — 월드 Y 좌표.
- `z` — Z 높이. 짧은 형식은 0 사용.

접두사는 C# Scripts IDE에서 설정하며 #은 예시입니다. 인수는 공백으로 구분하고 따옴표 안의 텍스트는 하나의 인수입니다. id는 serial, type은 graphic입니다. xy x y [z]는 해당 위치의 첫 로드 개체, type만 쓰면 첫 일치 개체를 선택합니다. InfoTile(x,y,map)의 세 번째 인수는 Z가 아니라 지도입니다.

### 채팅 명령

```text
#infotile
#info tile xy 1450 1690
#infotile 1450 1690 0
#infotile type 0x0EED 1450 1690 0 0
```

### 완전한 C# 예제

각 코드 블록은 완전한 독립 .csx입니다. 예시 serial, type과 좌표를 바꾸세요. 인수 순서와 C# 명명된 인수는 시그니처를 따릅니다.

### 1

```csharp
UO.Print(UO.InfoTile(1450, 1690));
```

### 2

```csharp
string report = UO.InfoTile(1450, 1690, 0);
UO.Print(report);
```

### 3

```csharp
UO.Print(UO.InfoTile(0x0EED, 1450, 1690, 0, 0));
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoTile(1450, 1690));
    }
}
```

### 내부 호출

```text
CSharpGameApi.InfoTile
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoTile
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```

<a name="uo-infotile-c-시그니처"></a>
<a name="uo-infotile-매개변수"></a>
<a name="uo-infotile-반환값"></a>
<a name="uo-infotile-동작"></a>
<a name="uo-infotile-독립-실행-c-스크립트"></a>
<a name="uo-infotile-간단한-예제"></a>
<a name="uo-infotile-1-캐릭터-밑바닥---직접-대본"></a>
<a name="uo-infotile-2-주어진-셀은-스크립트-함수입니다"></a>
<a name="uo-infotile-3-x의-이웃-셀시나리오-클래스"></a>
<a name="uo-infotile-명령-구현"></a>
<a name="uo-infotile-uoinfotile--uoinfotile"></a>
<a name="uo-infotile-uoinfotilex--uoinfotileany"></a>
<a name="uo-infotile-uoinfotilex-y--uoinfotileanyany"></a>

---

<a name="uo-version"></a>
## UO.Version

[Українська](UO-Topic-diagnostics-introspection#uo-version) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-version) · [English](EN-UO-Topic-diagnostics-introspection#uo-version) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-version) · [Français](FR-UO-Topic-diagnostics-introspection#uo-version) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-version) · [Español](ES-UO-Topic-diagnostics-introspection#uo-version) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-version) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-version) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-version)

<a name="uo-version-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Version();
```

제품의 이름과 런타임 버전을 인쇄합니다.

<a name="uo-version-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-version-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-version-동작"></a>
### 동작

- ExecuteLegacyManualAlias는 브리지RuntimeProductName 및 브리지RuntimeProductVersion를 SystemMessage를 통해 출력합니다. 이는 반환된 버전 번호가 아닌 로그 문자열입니다.
- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

<a name="uo-version-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-version-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Version");
UO.Version();
```

<a name="uo-version-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 제품의 이름과 런타임 버전을 인쇄합니다.

```csharp
UO.Version();
```

<a name="uo-version-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias는 브리지RuntimeProductName 및 브리지RuntimeProductVersion를 SystemMessage를 통해 출력합니다. 이는 반환된 버전 번호가 아닌 로그 문자열입니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Version();
    UO.Help();
    return null;
}
```

<a name="uo-version-3-전체-도우미-기능---스크립트-클래스"></a>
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
        UO.Version();
        UO.Print(UO.GetUserCodepage());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-version-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-version-uoversion--uoversion"></a>
#### `UO.Version()` — `UO.Version()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-0#helper-00ae4218cfb47a48).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductName`](KO-Runtime-Helpers-A#helper-a0531e710e3c33a8): `bridge.RuntimeProductName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductVersion`](KO-Runtime-Helpers-0#helper-0582d841b89f6032): `bridge.RuntimeProductVersion`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "version": SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}"); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
