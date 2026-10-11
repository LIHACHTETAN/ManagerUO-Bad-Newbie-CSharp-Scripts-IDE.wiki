[Українська](API-UO-FilterWeather) · [Русский](RU-API-UO-FilterWeather) · [English](EN-API-UO-FilterWeather) · [Deutsch](DE-API-UO-FilterWeather) · [Français](FR-API-UO-FilterWeather) · [Italiano](IT-API-UO-FilterWeather) · [Español](ES-API-UO-FilterWeather) · [繁體中文](ZH-TW-API-UO-FilterWeather) · [日本語](JA-API-UO-FilterWeather) · [한국어](KO-API-UO-FilterWeather)

# UO.FilterWeather

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.FilterWeather();
void UO.FilterWeather(object? arg0);
```

클라이언트 날씨 필터를 활성화하거나 비활성화합니다.

## 매개변수

- `enabled` — 선택 값: 인수가 없으면 필터가 켜집니다. 0가 꺼지고 0이 아닌 int가 켜집니다.

## 반환값

void - 반환 값이 없습니다.

## 동작

- 정규화된 플래그를 런타임 상태에 쓰고 이를 관리자에게 전달합니다. 필터는 클라이언트의 처리에 영향을 미칩니다. 서버 이벤트와 기타 로그 설정은 별도로 유지됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 인수 없이 활성화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수 수가 0이면 읽기가 아닌 포함을 의미합니다.

```csharp
UO.FilterWeather();
```

### 2. 끄기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 명시적인 0는 클라이언트 필터를 끕니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.FilterWeather(0);
    return null;
}
```

### 3. 켜고 끄기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 필터가 켜지고 명확하게 꺼진 상태로 돌아갑니다.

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
        UO.FilterWeather(1);
        UO.FilterWeather(0);
        return null;
    }
}
```
