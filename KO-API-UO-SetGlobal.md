[Українська](API-UO-SetGlobal) · [Русский](RU-API-UO-SetGlobal) · [English](EN-API-UO-SetGlobal) · [Deutsch](DE-API-UO-SetGlobal) · [Français](FR-API-UO-SetGlobal) · [Italiano](IT-API-UO-SetGlobal) · [Español](ES-API-UO-SetGlobal) · [繁體中文](ZH-TW-API-UO-SetGlobal) · [日本語](JA-API-UO-SetGlobal) · [한국어](KO-API-UO-SetGlobal)

# UO.SetGlobal

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.SetGlobal(object? arg0, object? arg1);
void UO.SetGlobal(object? arg0, object? arg1, object? arg2);
```

UO.GetGlobal를 통해 나중에 읽을 수 있도록 명명된 스크립트 설정을 작성합니다. 반복되는 항목은 동일한 키의 값을 대체합니다.

## 매개변수

- `name` — 짧은 형식의 이름입니다. 대소문자가 중요합니다. "Loot"와 "loot"는 서로 다른 키입니다. 이것은 파일 경로가 아닙니다.
- `GlobalRegion` - GlobalRegion - 사용자 정의 영역 라벨, VarName - 내부 이름; 둘 다 문자열로 변환됩니다. 이 형식에서는 두 부분의 경우가 모두 중요하지 않습니다. 0 및 1 라벨은 유효하지만 프로필 간 공유를 활성화하지 않으며 서버 저장소를 선택하지 않습니다. 이러한 이름에는 U+001F 제어 구분 기호를 사용하지 마십시오.
- `VarName` - GlobalRegion - 사용자 정의 영역 라벨, VarName - 내부 이름; 둘 다 문자열로 변환됩니다. 이 형식에서는 두 부분의 경우가 모두 중요하지 않습니다. 0 및 1 라벨은 유효하지만 프로필 간 공유를 활성화하지 않으며 서버 저장소를 선택하지 않습니다. 이러한 이름에는 U+001F 제어 구분 기호를 사용하지 마십시오.

## 반환값

void - 반환 값이 없습니다. 결과를 할당하고 true와 비교하지 않고 별도의 회선으로 호출합니다.

## 동작

- 약식 형식과 영역 형식은 현재 런타임 상태에서 두 개의 독립적인 저장소입니다. SetGlobal("x", value)는 GetGlobal(0, "x")에 쓰지 않습니다. 스냅샷에는 두 저장소가 모두 포함되어 있지만 호출 자체는 파일을 저장하지 않습니다. 디스크에 쓰는 작업은 프로필 저장 메커니즘을 통해 수행됩니다. 다른 프로필은 이러한 값을 자동으로 받지 않습니다. 전역 var/변수 선언과 GList는 별도의 메커니즘입니다.
- 유지된 "N/A"(약식) 및 ""(지역 형식)은 하나의 GetGlobal가 없는 것과 구별할 수 없습니다. 설정은 부재 표시 이외의 유효한 값을 선택하거나 별도의 현재 상태 키를 생성하세요. 먼저 문자열을 확인한 후 숫자를 변환하세요.
- [UO.GetGlobal](KO-API-UO-GetGlobal) · [UO.SetGlobal](KO-API-UO-SetGlobal) · [UO.GListGet](KO-API-UO-GListGet)
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. SetGlobal - 1 - 직접 스크립트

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

### 2. SetGlobal — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- 모드: 수동 및 수집 - 다른 영역 라벨; 모드 - 키. MANUAL/MODE를 읽으면 수동/모드를 찾습니다. 숨기기 모드에서만 숨기기 스킬이 발동됩니다. SetGlobal 자체는 게임에서 아무 것도 하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

### 3. SetGlobal - 3 - 시나리오 수업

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
