[Українська](API-UO-Target) · [Русский](RU-API-UO-Target) · [English](EN-API-UO-Target) · [Deutsch](DE-API-UO-Target) · [Français](FR-API-UO-Target) · [Italiano](IT-API-UO-Target) · [Español](ES-API-UO-Target) · [繁體中文](ZH-TW-API-UO-Target) · [日本語](JA-API-UO-Target) · [한국어](KO-API-UO-Target)

# UO.Target

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.Target();
void UO.Target(object? arg0);
void UO.Target(object? arg0, object? arg1);
void UO.Target(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

예상 대상을 취소/설정하거나 명시적인 대상 패킷을 보냅니다.

## 매개변수

- `object` — 인수 1개: serial/alias는 WaitTargetObject을 통해 배치됩니다. 인수 없음 - CancelTarget.
- `targetKey` — ID 대상 쿼리의 int 인수의 2/7 형식에서 일반적으로 UO.TargetID()입니다. 패키지에 직접 전달되며 키를 누르지 않습니다.
- `target` — 양식 2: serial/별칭 또는 "lasttile". 모양 7: serial 개체; "ground"은 serial=0을 남깁니다.
- `targetType` - 7 형식만 해당: 프로토콜 유형 대상, 일반적으로 0 객체, 1 타일. byte로 축소 가능.
- `type` - 7 모양만 해당: graphic 및 타일/알 수 없는 개체의 세계 좌표; graphic/X/Y는 ushort로, Z는 sbyte로 축소됩니다. 알려진 엔터티 브리지의 경우 이를 실제 엔터티 필드로 바꿉니다.
- `x` - 7 모양만 해당: graphic 및 타일/알 수 없는 개체의 세계 좌표; graphic/X/Y는 ushort로, Z는 sbyte로 축소됩니다. 알려진 엔터티 브리지의 경우 이를 실제 엔터티 필드로 바꿉니다.
- `y` - 7 모양만 해당: graphic 및 타일/알 수 없는 개체의 세계 좌표; graphic/X/Y는 ushort로, Z는 sbyte로 축소됩니다. 알려진 엔터티 브리지의 경우 이를 실제 엔터티 필드로 바꿉니다.
- `z` - 7 모양만 해당: graphic 및 타일/알 수 없는 개체의 세계 좌표; graphic/X/Y는 ushort로, Z는 sbyte로 축소됩니다. 알려진 엔터티 브리지의 경우 이를 실제 엔터티 필드로 바꿉니다.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- 인수가 없거나 하나인 양식은 ExecuteLegacyManualAlias를 따라 진행되고 대기열을 제어합니다. 2/7 양식은 Target를 직접 호출하고 다음 대상의 대기열이 아닌 Send_TargetObject를 보냅니다.
- 2 형식에서 "lasttile"은 저장된 대상 타일의 graphic/X/Y/Z를 사용합니다. 부재하면 메시지가 표시됩니다. 알 수 없는 개체 별칭도 메시지를 표시합니다. targetType=0가 있는 7 형식은 serial를 해결하려고 시도합니다. 다른 유형은 serial=0을 떠나세요.
- Bridge.Target는 활성 커서/일치 targetKey를 확인하지 않습니다. 현재 ID를 전달합니다. 이전 요청의 이전 키를 사용하지 마세요. 호출은 서버에서 수락될 때까지 기다리지 않습니다.
- 2/7 인수의 명시적 형식은 패킷을 직접 보냅니다. 음수 serial는 0이 되고, targetKey는 uint로 줄어듭니다. 이 분기는 로컬 커서/큐를 지우거나 TicksTarget를 업데이트하지 않습니다. TargetToObject/TargetToTile 클라이언트의 활성 조준에 대해 다른 경로를 사용합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 예상 대상을 취소/설정하거나 명시적인 대상 패킷을 보냅니다.

```csharp
UO.Target("self");
UO.Print(UO.Waiting());
UO.Target();
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 인수가 없거나 하나인 양식은 ExecuteLegacyManualAlias를 따라 진행되고 대기열을 제어합니다. 2/7 양식은 Target를 직접 호출하고 다음 대상의 대기열이 아닌 Send_TargetObject를 보냅니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.TargetPresent()))
    {
        UO.Target(UO.TargetID(), "self");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Bridge.Target는 활성 커서/일치 targetKey를 확인하지 않습니다. 현재 ID를 전달합니다. 이전 요청의 이전 키를 사용하지 마세요. 호출은 서버에서 수락될 때까지 기다리지 않습니다.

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
        if (Truth(UO.TargetPresent()))
        {
            UO.Target(UO.TargetID(), "ground", 1, 0, UO.GetX(), UO.GetY(), UO.GetZ());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
