[Українська](API-UO-ClearShopList) · [Русский](RU-API-UO-ClearShopList) · [English](EN-API-UO-ClearShopList) · [Deutsch](DE-API-UO-ClearShopList) · [Français](FR-API-UO-ClearShopList) · [Italiano](IT-API-UO-ClearShopList) · [Español](ES-API-UO-ClearShopList) · [繁體中文](ZH-TW-API-UO-ClearShopList) · [日本語](JA-API-UO-ClearShopList) · [한국어](KO-API-UO-ClearShopList)

# UO.ClearShopList

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.ClearShopList();
```

활성 프로필의 자동 구매 및 판매 규칙을 제거합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

void - 반환 값이 없습니다.

## 동작

- BackNewbieAutoBuyRules 및 BackNewbieAutoSellRules을 지우고 공유 AutoBuy/AutoSell를 끄고 OptionsGump를 업데이트하고 프로필을 저장합니다. 전리품 목록은 변경되지 않습니다. 프로필이 없으면 빈 작업이 제공됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 상태 지우기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 활성 프로필의 자동 구매 및 판매 규칙을 제거합니다.

```csharp
UO.ClearShopList();
```

### 2. 설정 후 지우기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 나머지 거래 규칙과 함께 붕대 구매 규칙을 제거합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AutoBuy(0x0E21, -1, 10);
    UO.ClearShopList();
    return null;
}
```

### 3. 재제거 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.

## Shop 목록 / 구매 및 판매 목록

[Shop 목록 / 매수 및 매도 목록](KO-Shop-Lists)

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
        UO.ClearShopList();
        UO.ClearShopList();
        return null;
    }
}
```
