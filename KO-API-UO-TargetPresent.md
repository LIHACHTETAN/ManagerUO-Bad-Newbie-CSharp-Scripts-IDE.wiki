[Українська](API-UO-TargetPresent) · [Русский](RU-API-UO-TargetPresent) · [English](EN-API-UO-TargetPresent) · [Deutsch](DE-API-UO-TargetPresent) · [Français](FR-API-UO-TargetPresent) · [Italiano](IT-API-UO-TargetPresent) · [Español](ES-API-UO-TargetPresent) · [繁體中文](ZH-TW-API-UO-TargetPresent) · [日本語](JA-API-UO-TargetPresent) · [한국어](KO-API-UO-TargetPresent)

# UO.TargetPresent

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.TargetPresent();
```

클라이언트에서 활성 대상 선택 커서를 확인합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

int 1 - TargetManager.IsTargeting 설치; 0 - 활성 커서가 없습니다. 로컬 콜백 대상도 고려됩니다. 이는 serial 또는 대기열 상태 WaitTarget가 아닙니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

## 동작

- 상태를 한 번 읽습니다. 커서가 나타날 때까지 기다리지 않습니다.
- 게임 작업 후 서버 십자선을 기다리려면 WaitForTarget를 사용하세요. 로컬 ClientRequest* - WaitForClientTargetResponse의 결과입니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.TargetPresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

### 1. 상태 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 논쟁이 없습니다.
- 1 또는 0이 표시됩니다.

```csharp
UO.Print(Convert.ToString(UO.TargetPresent()));
```

### 2. 열린 커서 취소 - 스크립트 기능

**매개변수와 실행 흐름:**

- 조건은 활성 커서로 확인됩니다.
- CancelTarget 이 클라이언트에서는 준비된 응답도 삭제됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.TargetPresent()))
    {
        UO.CancelTarget();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 게임 액션 요청 후 - 스크립트 클래스

**매개변수와 실행 흐름:**

- UseSkill가 스킬을 요청하고, WaitForTarget가 3000ms까지 기다립니다.
- TargetToObject는 활성 서버 대상에만 응답합니다. 시간 초과가 있으면 분기가 실행되지 않습니다.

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
        UO.UseSkill("Anatomy");
        if (Truth(UO.WaitForTarget(3000)))
        {
            if (Truth(UO.TargetPresent()))
            {
                UO.TargetToObject("self");
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

### `UO.TargetPresent()` — `UO.TargetPresent()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-0#helper-08fc82ffa4885afa).
- [`InjectionScript.Runtime.InjectionApiUO.IsTargeting`](KO-Runtime-Helpers-9#helper-9b373f1db195c12b): `IsTargeting()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "targetpresent": return new InjectionValue(IsTargeting());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
