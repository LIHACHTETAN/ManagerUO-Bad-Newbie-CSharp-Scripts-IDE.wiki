[Українська](API-UO-StopAllScripts) · [Русский](RU-API-UO-StopAllScripts) · [English](EN-API-UO-StopAllScripts) · [Deutsch](DE-API-UO-StopAllScripts) · [Français](FR-API-UO-StopAllScripts) · [Italiano](IT-API-UO-StopAllScripts) · [Español](ES-API-UO-StopAllScripts) · [繁體中文](ZH-TW-API-UO-StopAllScripts) · [日本語](JA-API-UO-StopAllScripts) · [한국어](KO-API-UO-StopAllScripts)

# UO.StopAllScripts

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.StopAllScripts();
```

## 매개변수

매개변수가 없습니다.

## 반환값

void - 반환 값이 없습니다. 호출을 true/1와 비교하지 마세요. GetScriptState를 별도로 읽어서 상태를 확인하세요. 이러한 판독 결과는 0(시작 없음), 1(실행 중), 2(일시 중지)입니다.

## 동작

- 현재 세션 실행에서만 작동합니다. 실행되지 않은 열린 탭은 활성 실행이 아닙니다. 중지해도 원본 파일이 삭제되거나 서버 연결이 끊어지지는 않습니다.
- 인덱스는 동적입니다. 다른 실행이 완료된 후 위치가 이동할 수 있습니다. 다중 API 호출은 원자적 작업이 아닙니다. 예제는 목록에 대한 병렬 변경이 없도록 설계되었습니다. 작업 전에 원하는 실행을 다시 찾고 UO.Wait를 통해 인덱스를 저장하지 마십시오.
- 논쟁이 없습니다. 실행 중이거나 일시 중단된 프로시저, 보류 중인 쿼리 및 재실행 대기열이 취소됩니다. 호출 스크립트도 취소됩니다. 이 명령 뒤에 필요한 저장/보고를 넣지 마십시오. 다른 프로필과 프로세스는 영향을 받지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 무조건 일반 중지 - 직접 스크립트

**매개변수와 실행 흐름:**

- 명령에 빈 괄호가 있습니다. 호출하기 전에 원하는 저장을 수행하십시오. 컨트롤러 자체도 중지됩니다.
- 인덱스는 동적입니다. 다른 실행이 완료된 후 위치가 이동할 수 있습니다. 다중 API 호출은 원자적 작업이 아닙니다. 예제는 목록에 대한 병렬 변경이 없도록 설계되었습니다. 작업 전에 원하는 실행을 다시 찾고 UO.Wait를 통해 인덱스를 저장하지 마십시오.

```csharp
UO.StopAllScripts();
```

### 2. 캐릭터 사망 시 중지 - 스크립트 기능

**매개변수와 실행 흐름:**

- Connected는 세계의 입구를 확인하고, Dead는 죽음을 확인합니다. StopAllScripts는 두 조건이 모두 충족되는 경우에만 호출됩니다. 예제에서는 이를 한 번 확인합니다.
- 인덱스는 동적입니다. 다른 실행이 완료된 후 위치가 이동할 수 있습니다. 다중 API 호출은 원자적 작업이 아닙니다. 예제는 목록에 대한 병렬 변경이 없도록 설계되었습니다. 작업 전에 원하는 실행을 다시 찾고 UO.Wait를 통해 인덱스를 저장하지 마십시오.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        if (Truth(UO.Dead()))
        {
            UO.StopAllScripts();
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 5초 후 일반 중지 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 5000는 StopAllScripts 매개변수가 아니라 UO.Wait의 밀리초입니다. 수동 또는 자동 컨트롤러 일시 중지로 인해 실행이 지연될 수 있습니다. 이것은 독립된 타이머가 아닙니다.
- 인덱스는 동적입니다. 다른 실행이 완료된 후 위치가 이동할 수 있습니다. 다중 API 호출은 원자적 작업이 아닙니다. 예제는 목록에 대한 병렬 변경이 없도록 설계되었습니다. 작업 전에 원하는 실행을 다시 찾고 UO.Wait를 통해 인덱스를 저장하지 마십시오.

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
        var delayMs = 5000;
        UO.Wait(delayMs);
        UO.StopAllScripts();
        return null;
    }
}
```
