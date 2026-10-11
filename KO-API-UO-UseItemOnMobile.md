[Українська](API-UO-UseItemOnMobile) · [Русский](RU-API-UO-UseItemOnMobile) · [English](EN-API-UO-UseItemOnMobile) · [Deutsch](DE-API-UO-UseItemOnMobile) · [Français](FR-API-UO-UseItemOnMobile) · [Italiano](IT-API-UO-UseItemOnMobile) · [Español](ES-API-UO-UseItemOnMobile) · [繁體中文](ZH-TW-API-UO-UseItemOnMobile) · [日本語](JA-API-UO-UseItemOnMobile) · [한국어](KO-API-UO-UseItemOnMobile)

# UO.UseItemOnMobile

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.UseItemOnMobile(object? arg0, object? arg1);
```

캐릭터의 타겟을 준비하고 아이템을 사용합니다.

## 매개변수

- `ItemSerial` — 직렬/ID 개체: int, 숫자/16진수 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `TargetSerial` — 직렬/ID 개체: int, 숫자/16진수 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ExecuteClientApiCompatibility 먼저 브리지WaitTargetObject(TargetSerial)를 호출한 다음 브리지UseObject(ItemSerial)를 호출합니다. 인수는 교환되지 않습니다. 이러한 직접 브리지 호출은 TicksTarget/TicksUse 런타임을 업데이트하지 않습니다.
- 대상/항목 유형을 확인하지 않으며 커서를 기다리지 않습니다. 사용하기 전에 대상을 준비하면 빠르게 도착하는 대상이 누락되는 것을 방지할 수 있지만 서버는 여전히 해당 작업이 유효한지 여부를 판단합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 캐릭터의 타겟을 준비하고 아이템을 사용합니다.

```csharp
UO.UseItemOnMobile("0x40001234", "self");
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteClientApiCompatibility 먼저 브리지WaitTargetObject(TargetSerial)를 호출한 다음 브리지UseObject(ItemSerial)를 호출합니다. 인수는 교환되지 않습니다. 이러한 직접 브리지 호출은 TicksTarget/TicksUse 런타임을 업데이트하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.GetSerial("lastobject");
    var mobile = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(item)) && Truth(UO.Exists(mobile)))
    {
        UO.UseItemOnMobile(item, mobile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 대상/항목 유형을 확인하지 않으며 커서를 기다리지 않습니다. 사용하기 전에 대상을 준비하면 빠르게 도착하는 대상이 누락되는 것을 방지할 수 있지만 서버는 여전히 해당 작업이 유효한지 여부를 판단합니다.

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
        var item = UO.GetSerial("lastobject");
        if (Truth(UO.Exists(item)))
        {
            UO.UseItemOnMobile(item, "self");
            UO.Print(UO.Waiting());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
