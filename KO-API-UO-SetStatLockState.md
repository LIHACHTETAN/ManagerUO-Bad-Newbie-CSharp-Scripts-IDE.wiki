[Українська](API-UO-SetStatLockState) · [Русский](RU-API-UO-SetStatLockState) · [English](EN-API-UO-SetStatLockState) · [Deutsch](DE-API-UO-SetStatLockState) · [Français](FR-API-UO-SetStatLockState) · [Italiano](IT-API-UO-SetStatLockState) · [Español](ES-API-UO-SetStatLockState) · [繁體中文](ZH-TW-API-UO-SetStatLockState) · [日本語](JA-API-UO-SetStatLockState) · [한국어](KO-API-UO-SetStatLockState)

# UO.SetStatLockState

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.SetStatLockState(object? arg0, object? arg1);
```

특성 모드로의 변경을 요청합니다.

## 매개변수

- `statNum` - 필수 특성번호: 0 - 변환.ToString, 1 - DEX, 2 - INT. 이는 현재 값이 아니며 문자열 이름도 아닙니다.
- `statState` — 필수 모드: 0 — 증가, 1 — 감소, 2 — 차단. 이는 bool이 아닌 세 가지 코드입니다. true/false 모든 모드의 이름을 바꾸지 마세요.

## 반환값

void - 반환 값이 없습니다. 결과는 성공/실패로 사용되거나 true와 비교할 수 없습니다. 후속 읽기에서는 서버의 확인이 아닌 로컬 모델을 보여줍니다.

## 동작

- 유효한 요청은 GameActions를 통해 하나의 패킷을 전송하고 즉시 로컬 모드를 변경합니다. 서버는 자체 제한 사항을 적용할 수 있습니다. 스킬이나 스텟의 증가는 보장되지 않습니다. 알 수 없는 스킬, 잘못된 인덱스/모드 및 누락된 문자는 패키지 없이 무시됩니다.
- 필수 특성 번호: 0 - 변환.ToString, 1 - DEX, 2 - INT. 이는 현재 값이 아니며 문자열 이름도 아닙니다.
- ExecuteClientApiCompatibility는 명령 분기를 선택합니다. Text는 스킬 선택기를 읽고, Arg는 숫자와 모드를 읽습니다. 변환할 수 없는 인수는 변환 오류로 인해 호출이 실패할 수 있습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 읽기 및 출력 - 직접 스크립트

**매개변수와 실행 흐름:**

- 이 예에서는 선택기와 녹음 시 모드가 명시적으로 지정됩니다. 첫 번째 줄에서는 이름으로 스킬을 선택하거나 숫자로 특성을 선택합니다. Print 결과만 표시됩니다.

```csharp
var selector = 0;
var mode = 2;
UO.SetStatLockState(selector, mode);
UO.Print(Convert.ToString(UO.GetStatLockState(selector)));
```

### 2. 조건 또는 비교에 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 임계값 95.1 및 모드 0/1/2가 예로 제공됩니다. −1는 모드 변경 전 확인됩니다. 쓴 후에는 로컬 복사본만 읽혀집니다. 서버가 응답할 때까지 기다리지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 모든 도우미 코드는 Main 아래에 제공됩니다. 셀렉터는 스킬/특성을 선택하고, 모드는 녹화 모드를 설정합니다. ReadValue/ReadMode 원래 번호를 반환합니다. ApplyMode는 인수를 확인하고 작업을 수행하며 값을 반환하지 않습니다. 읽기 예시에서 UO.Wait(1000)는 두 장의 그림을 분리합니다.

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
