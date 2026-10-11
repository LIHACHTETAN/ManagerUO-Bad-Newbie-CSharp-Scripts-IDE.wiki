[Українська](API-UO-ReceiveObjectName) · [Русский](RU-API-UO-ReceiveObjectName) · [English](EN-API-UO-ReceiveObjectName) · [Deutsch](DE-API-UO-ReceiveObjectName) · [Français](FR-API-UO-ReceiveObjectName) · [Italiano](IT-API-UO-ReceiveObjectName) · [Español](ES-API-UO-ReceiveObjectName) · [繁體中文](ZH-TW-API-UO-ReceiveObjectName) · [日本語](JA-API-UO-ReceiveObjectName) · [한국어](KO-API-UO-ReceiveObjectName)

# UO.ReceiveObjectName

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.ReceiveObjectName(object? arg0);
void UO.ReceiveObjectName(object? arg0, object? arg1);
```

원클릭 요청으로 객체의 이름을 요청합니다.

## 매개변수

- `id` — 직렬/ID 개체: int, 숫자/16진수 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `timeout` — 선택 사항 int, 밀리초; 기본값은 0입니다. 음수 값은 기대감을 추가하지 않습니다.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- Bridge.ReceiveObjectName는 Click(id)를 호출한 다음 GetName(id)가 비어 있을 때까지 max(0,timeout)까지 기다립니다. 25ms 이상 일시 중지하지 마세요. 이미 잘 알려진 이름이 있으면 대기가 즉시 종료됩니다.
- 타임아웃이 없으면 Click만 실행됩니다. 반환 이름이 없습니다. GetName를 별도로 읽으세요. 대기가 끝나면 시간 초과가 발생할 수 있습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 원클릭 요청으로 객체의 이름을 요청합니다.

```csharp
UO.ReceiveObjectName("lasttarget");
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Bridge.ReceiveObjectName는 Click(id)를 호출한 다음 GetName(id)가 비어 있을 때까지 max(0,timeout)까지 기다립니다. 25ms 이상 일시 중지하지 마세요. 이미 잘 알려진 이름이 있으면 대기가 즉시 종료됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.ReceiveObjectName("lasttarget", 1000);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 타임아웃이 없으면 Click만 실행됩니다. 반환 이름이 없습니다. GetName를 별도로 읽으세요. 대기가 끝나면 시간 초과가 발생할 수 있습니다.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ReceiveObjectName(id, 1000);
            UO.Print(UO.GetName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
