[Українська](API-UO-BoxHack) · [Русский](RU-API-UO-BoxHack) · [English](EN-API-UO-BoxHack) · [Deutsch](DE-API-UO-BoxHack) · [Français](FR-API-UO-BoxHack) · [Italiano](IT-API-UO-BoxHack) · [Español](ES-API-UO-BoxHack) · [繁體中文](ZH-TW-API-UO-BoxHack) · [日本語](JA-API-UO-BoxHack) · [한국어](KO-API-UO-BoxHack)

# UO.BoxHack

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.BoxHack();
```

레거시 네이티브 클라이언트 패치 BoxHack가 필요하지 않음 ClassicUO을 알리는 알림을 인쇄합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

void - 반환 값이 없습니다.

## 동작

- ExecuteLegacyManualAlias 분기는 SystemMessage만 호출합니다. 동작, 음성, 컨테이너 또는 네트워크 프로토콜은 수정되지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 호환성 공지 - 직접 스크립트

**매개변수와 실행 흐름:**

- 메시지는 이전 패치가 필요하지 않음을 설명합니다.

```csharp
UO.BoxHack();
```

### 2. 호출 절차 - 스크립트 기능

**매개변수와 실행 흐름:**

- 호환성 절차는 게임 세계를 바꾸지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    CompatibilityNotice();
    return null;
}

void CompatibilityNotice()
{
    UO.BoxHack();
}
```

### 3. 스크립트 연속 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 진단 메시지 후에 실행이 계속됩니다.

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
        UO.BoxHack();
        UO.Print("continued");
        return null;
    }
}
```
