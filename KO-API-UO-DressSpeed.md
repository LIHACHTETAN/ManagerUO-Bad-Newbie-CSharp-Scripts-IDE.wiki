[Українська](API-UO-DressSpeed) · [Русский](RU-API-UO-DressSpeed) · [English](EN-API-UO-DressSpeed) · [Deutsch](DE-API-UO-DressSpeed) · [Français](FR-API-UO-DressSpeed) · [Italiano](IT-API-UO-DressSpeed) · [Español](ES-API-UO-DressSpeed) · [繁體中文](ZH-TW-API-UO-DressSpeed) · [日本語](JA-API-UO-DressSpeed) · [한국어](KO-API-UO-DressSpeed)

# UO.DressSpeed

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.DressSpeed();
dynamic UO.DressSpeed(object? arg0);
```

현재 런타임에서 옷 입기/벗기 작업 사이의 일시 중지를 읽거나 설정합니다. 서버 규칙에 대해 일련의 작업을 너무 빨리 보내는 것을 방지하는 데 도움이 됩니다.

## 매개변수

- `value` - 선택적인 밀리초입니다. 논쟁 없이 - 읽기; 인수를 사용하면 값이 10..10000로 제한됩니다. 지연이 아직 설정되지 않은 경우 런타임의 초기 값은 0일 수 있습니다. 이 명령을 사용하여 0를 쓸 수 없습니다.

## 반환값

인수 없음: int, 현재 밀리초. 인수 포함: null, 반환 값 없음; 그런 다음 UO.DressSpeed()를 별도로 읽으십시오. 이것은 bool가 아닙니다.

## 동작

- EquipItems/UnequipItems는 승인된 작업 이후 다음 요소 이전에 DressSpeed를 적용합니다. Disarm/Undress - 각 점유 레이어 다음. 출금은 캐리가 허용되는 경우 DropDelay를 추가로 존중합니다. 다른 런타임의 동일한 설정은 변경되지 않습니다. 가속은 서버 제한을 ​​무시하지 않습니다.
- [UO.EquipItems](KO-API-UO-EquipItems) · [UO.UnequipItems](KO-API-UO-UnequipItems) · [UO.DressSpeed](KO-API-UO-DressSpeed) · [UO.DropDelay](KO-API-UO-DropDelay) · [UO.ObjAtLayerEx](KO-API-UO-ObjAtLayerEx)

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. DressSpeed - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 일시 정지를 읽고 다음 세트의 최소값을 선택하십시오. 0는 아직 설정되지 않은 지연을 의미합니다.

```csharp
var delay = UO.DressSpeed();
if (Truth(delay < 350))
{
    UO.DressSpeed(350);
}
return UO.DressSpeed();

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. DressSpeed — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- 350 ms 로 설정하고 저장된 값을 별도로 확인합니다. setter의 결과를 변수에 할당할 수 없습니다. setter는 단위를 반환합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DressSpeed(350);
    return UO.DressSpeed();
    return null;
}
```

### 3. DressSpeed - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- ConfigureDressDelay는 스크립트 설정을 수락합니다. 15000는 10000ms로 제한됩니다. 도우미는 실제 저장된 밀리초를 반환합니다.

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
        return ConfigureDressDelay(15000);
        return null;
    }

    dynamic ConfigureDressDelay(dynamic requested)
    {
        UO.DressSpeed(requested);
        return UO.DressSpeed();
    }
}
```
