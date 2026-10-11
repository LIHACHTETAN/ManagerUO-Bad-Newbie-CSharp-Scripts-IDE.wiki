[Українська](API-UO-GetStatus) · [Русский](RU-API-UO-GetStatus) · [English](EN-API-UO-GetStatus) · [Deutsch](DE-API-UO-GetStatus) · [Français](FR-API-UO-GetStatus) · [Italiano](IT-API-UO-GetStatus) · [Español](ES-API-UO-GetStatus) · [繁體中文](ZH-TW-API-UO-GetStatus) · [日本語](JA-API-UO-GetStatus) · [한국어](KO-API-UO-GetStatus)

# UO.GetStatus

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.GetStatus(object? arg0);
```

지정된 mobile의 상태에 대한 서버 요청을 보냅니다.

## 매개변수

- `id` — self/backpack/lasttarget/저장된 객체의 객체 일련번호 또는 지원되는 이름입니다. 숫자 문자열과 0x 문자열은 런타임에 의해 해결됩니다.

## 반환값

void - 반환 값이 없습니다.

## 동작

- string-양식은 GetObject를 통해 이름을 확인합니다. int 형식은 serial를 직접 렌더링합니다. 브리지 호출 GameActions.RequestMobileStatus(world,serial,true). 명령은 데이터를 반환하지 않으며 응답을 기다리지 않습니다. 월드 업데이트 후 GetHP/GetMaxHP 및 기타 getter를 별도로 읽어보세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 자체 상태 요청 - 직접 스크립트

**매개변수와 실행 흐름:**

- 상태 요청은 응답을 기다리지 않고 전송됩니다.

```csharp
UO.GetStatus("self");
```

### 2. serial로 쿼리 - 스크립트 기능

**매개변수와 실행 흐름:**

- int 양식은 동일한 요청을 보냅니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.Self();
    UO.GetStatus(id);
    return null;
}
```

### 3. 잠시 멈춘 후 읽기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 일시 중지가 새로운 답변을 보장하지는 않습니다. getter는 현재 로컬 모델을 반환합니다.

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
        UO.GetStatus("self");
        await Delay(500);
        UO.Print(Convert.ToString(UO.GetHP()) + "/" + Convert.ToString(UO.GetMaxHP()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
