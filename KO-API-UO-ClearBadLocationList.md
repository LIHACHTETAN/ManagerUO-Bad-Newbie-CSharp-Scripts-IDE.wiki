[Українська](API-UO-ClearBadLocationList) · [Русский](RU-API-UO-ClearBadLocationList) · [English](EN-API-UO-ClearBadLocationList) · [Deutsch](DE-API-UO-ClearBadLocationList) · [Français](FR-API-UO-ClearBadLocationList) · [Italiano](IT-API-UO-ClearBadLocationList) · [Español](ES-API-UO-ClearBadLocationList) · [繁體中文](ZH-TW-API-UO-ClearBadLocationList) · [日本語](JA-API-UO-ClearBadLocationList) · [한국어](KO-API-UO-ClearBadLocationList)

# UO.ClearBadLocationList

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.ClearBadLocationList();
```

SetBadLocation에 의해 저장된 모든 쌍을 삭제합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

void - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false 또는 걸음 수가 아닙니다.

## 동작

- 서버의 지도, 캐릭터, 장애물은 변경되지 않습니다. 애플리케이션 런타임 목록만 지워집니다.
- 이미 수신된 경로 배열과 운행 경로 금지 스냅샷은 변경되지 않습니다. 새로운 결과를 얻으려면 경로 요청을 반복하거나 이동을 다시 시작하세요. 목록 SetBadObject은 별도로 삭제됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 목록 지우기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 매개변수가 없습니다.
- 반환 값이 없습니다.

```csharp
UO.ClearBadLocationList();
```

### 2. 새로운 금지 세트 시작 - 스크립트 기능

**매개변수와 실행 흐름:**

- 먼저 이전 쌍이 삭제된 다음 새 쌍이 추가됩니다.
- 이는 물리적 장애물이나 클라이언트 카드 변경이 아닙니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadLocationList();
    UO.SetBadLocation(1445, 1690);
    return null;
}
```

### 3. 청소 후 반복 계산 - 시나리오 수업

**매개변수와 실행 흐름:**

- 목표는 동쪽으로 4개 셀, 최적화=true, 정확도=0입니다.
- 삭제 후 빈 배열은 일반적인 장애물이나 검색 제한으로 인해 발생할 수 있습니다.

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
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
        if (Truth(ArrayLength(path) == 0))
        {
            UO.Print("No complete path under current constraints");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
