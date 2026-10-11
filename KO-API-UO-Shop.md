[Українська](API-UO-Shop) · [Русский](RU-API-UO-Shop) · [English](EN-API-UO-Shop) · [Deutsch](DE-API-UO-Shop) · [Français](FR-API-UO-Shop) · [Italiano](IT-API-UO-Shop) · [Español](ES-API-UO-Shop) · [繁體中文](ZH-TW-API-UO-Shop) · [日本語](JA-API-UO-Shop) · [한국어](KO-API-UO-Shop)

# UO.Shop

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.Shop();
```

지역 무역 라인 목록을 인쇄합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ExecuteLegacyManualAlias는 브리지를 읽고 GetShopList는 "|"를 통해 행을 연결합니다. SystemMessage용. 판매자 메뉴가 열리지 않으며, 매수/매도가 이루어지지 않습니다.
- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 지역 무역 라인 목록을 인쇄합니다.

```csharp
UO.Shop();
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias는 브리지를 읽고 GetShopList는 "|"를 통해 행을 연결합니다. SystemMessage용. 판매자 메뉴가 열리지 않으며, 매수/매도가 이루어지지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Shop();
    UO.Print(UO.GetArrayLength(UO.GetShopList()));
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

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
        UO.Shop();
        UO.TextOpen();
        UO.TextPrint("Shop list was printed in the journal");
        return null;
    }
}
```
