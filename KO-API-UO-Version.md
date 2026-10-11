[Українська](API-UO-Version) · [Русский](RU-API-UO-Version) · [English](EN-API-UO-Version) · [Deutsch](DE-API-UO-Version) · [Français](FR-API-UO-Version) · [Italiano](IT-API-UO-Version) · [Español](ES-API-UO-Version) · [繁體中文](ZH-TW-API-UO-Version) · [日本語](JA-API-UO-Version) · [한국어](KO-API-UO-Version)

# UO.Version

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.Version();
```

제품의 이름과 런타임 버전을 인쇄합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ExecuteLegacyManualAlias는 브리지RuntimeProductName 및 브리지RuntimeProductVersion를 SystemMessage를 통해 출력합니다. 이는 반환된 버전 번호가 아닌 로그 문자열입니다.
- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 제품의 이름과 런타임 버전을 인쇄합니다.

```csharp
UO.Version();
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias는 브리지RuntimeProductName 및 브리지RuntimeProductVersion를 SystemMessage를 통해 출력합니다. 이는 반환된 버전 번호가 아닌 로그 문자열입니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Version();
    UO.Help();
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
        UO.Version();
        UO.Print(UO.GetUserCodepage());
        return null;
    }
}
```
