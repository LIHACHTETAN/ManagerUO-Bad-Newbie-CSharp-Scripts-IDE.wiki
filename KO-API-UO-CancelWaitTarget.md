[Українська](API-UO-CancelWaitTarget) · [Русский](RU-API-UO-CancelWaitTarget) · [English](EN-API-UO-CancelWaitTarget) · [Deutsch](DE-API-UO-CancelWaitTarget) · [Français](FR-API-UO-CancelWaitTarget) · [Italiano](IT-API-UO-CancelWaitTarget) · [Español](ES-API-UO-CancelWaitTarget) · [繁體中文](ZH-TW-API-UO-CancelWaitTarget) · [日本語](JA-API-UO-CancelWaitTarget) · [한국어](KO-API-UO-CancelWaitTarget)

# UO.CancelWaitTarget

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.CancelWaitTarget();
```

준비된 십자선 반응을 지웁니다.

## 매개변수

매개변수가 없습니다.

## 반환값

void - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false, serial 또는 type로 사용하지 마세요. 메타데이터 object? 호환되는 양식의 경우 실제 결과는 변경되지 않습니다 void.

## 동작

- 이미 서버에 전송된 응답은 회수되지 않습니다.
- 열린 커서는 활성 상태로 유지됩니다. 나중에 수동으로 처리할 수 있습니다.
- 대기열은 클라이언트에 공통적입니다. 대기열 삭제는 모든 절차의 준비된 응답에 적용됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 준비되지 않음 - 직접 스크립트

**매개변수와 실행 흐름:**

- 논쟁이 없습니다.
- self에 대한 대기 중인 응답이 삭제됩니다.

```csharp
UO.WaitTargetSelf();
UO.CancelWaitTarget();
```

### 2. 미리 준비한 포인트 교체 - 스크립트 기능

**매개변수와 실행 흐름:**

- 1445/1690/0는 세계의 새로운 지점의 예입니다.
- 새로운 목표를 설정하기 전에 이전 답변이 제거됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelWaitTarget();
    UO.WaitTargetXYZ(1445, 1690, 0);
    return null;
}
```

### 3. 시간 초과 후 거부 - 스크립트 클래스

**매개변수와 실행 흐름:**

- UO.Wait=1000ms는 이 예의 제한 사항입니다.
- 스킬 성공 여부가 아닌 남은 대기열을 확인합니다. 서버 십자선이 없으면 다음 외부 명령은 이전 응답을 수신하지 않습니다.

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
        UO.WaitTargetSelf();
        UO.UseSkill("Anatomy");
        await Delay(1000);
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
