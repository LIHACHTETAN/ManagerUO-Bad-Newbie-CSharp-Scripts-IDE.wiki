[Українська](API-UO-GetFlags) · [Русский](RU-API-UO-GetFlags) · [English](EN-API-UO-GetFlags) · [Deutsch](DE-API-UO-GetFlags) · [Français](FR-API-UO-GetFlags) · [Italiano](IT-API-UO-GetFlags) · [Español](ES-API-UO-GetFlags) · [繁體中文](ZH-TW-API-UO-GetFlags) · [日本語](JA-API-UO-GetFlags) · [한국어](KO-API-UO-GetFlags)

# UO.GetFlags

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.GetFlags(object? arg0);
```

알려진 로컬 개체에서 Entity.Flags 비트마스크를 읽습니다.

## 매개변수

- `id` — self/backpack/lasttarget/저장된 객체의 객체 일련번호 또는 지원되는 이름입니다. 숫자 문자열과 0x 문자열은 런타임에 의해 해결됩니다.

## 반환값

int - 원본 Entity.Flags. 알 수 없거나 누락된 엔터티가 0를 반환합니다. 그것은 논리적 결과가 아니라 마스크입니다.

## 동작

- GetObject가 링크를 확인한 다음 bridge.World.Get이 게임 스트림에서 Entity.Flags를 읽습니다. null 값은 플래그나 모델이 없는 객체를 의미할 수 있습니다. Exists는 이러한 경우를 구분합니다. 이 명령은 상태 업데이트를 요청하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 스스로 플래그 지정 - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 캐릭터의 마스크가 표시됩니다.

```csharp
var flags = UO.GetFlags("self");
UO.Print(Convert.ToString(flags));
```

### 2. 알려진 대상 플래그 - 스크립트 기능

**매개변수와 실행 흐름:**

- Exists 테스트는 누락된 모델을 구별합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.LastTarget();
    if (Truth(UO.Exists(id)))
    {
        var flags = UO.GetFlags(id);
        UO.Print(Convert.ToString(flags));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. serial 누락 - 스크립트 클래스

**매개변수와 실행 흐름:**

- null serial는 일반적으로 엔터티와 일치하지 않으며 0를 반환합니다.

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
        var flags = UO.GetFlags(0);
        UO.Print(Convert.ToString(flags));
        return null;
    }
}
```
