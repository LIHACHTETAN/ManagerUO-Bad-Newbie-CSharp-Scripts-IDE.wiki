[Українська](API-UO-DeleteObject) · [Русский](RU-API-UO-DeleteObject) · [English](EN-API-UO-DeleteObject) · [Deutsch](DE-API-UO-DeleteObject) · [Français](FR-API-UO-DeleteObject) · [Italiano](IT-API-UO-DeleteObject) · [Español](ES-API-UO-DeleteObject) · [繁體中文](ZH-TW-API-UO-DeleteObject) · [日本語](JA-API-UO-DeleteObject) · [한국어](KO-API-UO-DeleteObject)

# UO.DeleteObject

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.DeleteObject(object? arg0);
```

런타임 테이블에서 저장된 개체 이름을 제거합니다.

## 매개변수

- `name` - string 개체 테이블의 이름입니다. 이 항목만 삭제됩니다.

## 반환값

void - 반환 값이 없습니다.

## 동작

- 이름이 발견되면 항목을 삭제하고 확인 메시지를 인쇄합니다. 이름이 없으면 찾을 수 없다는 메시지를 인쇄합니다. 서버 개체와 해당 내용은 삭제되지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 생성된 이름 삭제 - 직접 스크립트

**매개변수와 실행 흐름:**

- 해당 캐릭터의 serial와의 임시 연결만 해제됩니다.

```csharp
UO.AddObject("temporary",UO.Self());
UO.DeleteObject("temporary");
```

### 2. 이름 누락 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이름이 누락되면 진단 메시지가 나타납니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DeleteObject("missing-example-name");
    return null;
}
```

### 3. 변수에 이름 저장 - 스크립트 클래스

**매개변수와 실행 흐름:**

- string 변수는 삭제할 정확한 항목을 지정합니다.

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
        var name = "temporary";
        UO.AddObject(name, UO.Self());
        UO.DeleteObject(name);
        return null;
    }
}
```
