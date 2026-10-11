[Українська](API-UO-UseSelfPaperdollScroll) · [Русский](RU-API-UO-UseSelfPaperdollScroll) · [English](EN-API-UO-UseSelfPaperdollScroll) · [Deutsch](DE-API-UO-UseSelfPaperdollScroll) · [Français](FR-API-UO-UseSelfPaperdollScroll) · [Italiano](IT-API-UO-UseSelfPaperdollScroll) · [Español](ES-API-UO-UseSelfPaperdollScroll) · [繁體中文](ZH-TW-API-UO-UseSelfPaperdollScroll) · [日本語](JA-API-UO-UseSelfPaperdollScroll) · [한국어](KO-API-UO-UseSelfPaperdollScroll)

# UO.UseSelfPaperdollScroll

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.UseSelfPaperdollScroll();
```

현재 캐릭터를 사용하며 일반적으로 종이인형을 엽니다.

## 매개변수

매개변수가 없습니다.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ExecuteClientApiCompatibility는 브리지.UseObject(브리지.Self)을 호출합니다. 종이인형 요소를 별도로 읽거나 클릭하지 않습니다. 이는 self에 대한 일반적인 요청 UseObject입니다.
- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 캐릭터를 사용하며 일반적으로 종이인형을 엽니다.

```csharp
UO.UseSelfPaperdollScroll();
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteClientApiCompatibility는 브리지.UseObject(브리지.Self)을 호출합니다. 종이인형 요소를 별도로 읽거나 클릭하지 않습니다. 이는 self에 대한 일반적인 요청 UseObject입니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Self() != 0))
    {
        UO.UseSelfPaperdollScroll();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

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
        UO.UseSelfPaperdollScroll();
        UO.Wait(500);
        UO.Print(UO.Name());
        return null;
    }
}
```
