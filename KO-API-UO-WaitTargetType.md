[Українська](API-UO-WaitTargetType) · [Русский](RU-API-UO-WaitTargetType) · [English](EN-API-UO-WaitTargetType) · [Deutsch](DE-API-UO-WaitTargetType) · [Français](FR-API-UO-WaitTargetType) · [Italiano](IT-API-UO-WaitTargetType) · [Español](ES-API-UO-WaitTargetType) · [繁體中文](ZH-TW-API-UO-WaitTargetType) · [日本語](JA-API-UO-WaitTargetType) · [한국어](KO-API-UO-WaitTargetType)

# UO.WaitTargetType

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.WaitTargetType(object? arg0);
void UO.WaitTargetType(object? arg0, object? arg1);
```

graphic/hue에서 항목을 검색하여 다음 대상의 대기열에 배치합니다.

## 매개변수

- `type` - 그래픽/type int, 16진수 문자열 또는 이름이 type인 세트. serial 아이템이 아닙니다.
- `color` - 선택사항 int hue; 기본값 -1 - 모든 색상.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- 범위: 재귀 검색 기능이 있는 배낭. Bridge.FindType는 발견된 serial를 반환합니다. serial>0 브리지.WaitTargetObject가 호출될 때. 이러한 메서드는 런타임 TicksTarget를 직접 업데이트하지 않습니다.
- 항목 없음 - 메시지 및 CancelNextTarget. 검색 결과 일반 FindItem/FoundItems가 변경될 수 있습니다. 이 명령은 발견된 항목을 사용하지 않으며 커서를 기다리지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- graphic/hue에서 항목을 검색하여 다음 대상의 대기열에 배치합니다.

```csharp
UO.WaitTargetType("0x0E21");
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 범위: 재귀 검색 기능이 있는 배낭. Bridge.FindType는 발견된 serial를 반환합니다. serial>0 브리지.WaitTargetObject가 호출될 때. 이러한 메서드는 런타임 TicksTarget를 직접 업데이트하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetType("0x0E21", -1);
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 항목 없음 - 메시지 및 CancelNextTarget. 검색 결과 일반 FindItem/FoundItems가 변경될 수 있습니다. 이 명령은 발견된 항목을 사용하지 않으며 커서를 기다리지 않습니다.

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
        UO.WaitTargetType("0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
