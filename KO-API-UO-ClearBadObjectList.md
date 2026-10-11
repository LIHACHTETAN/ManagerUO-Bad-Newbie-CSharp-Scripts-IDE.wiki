[Українська](API-UO-ClearBadObjectList) · [Русский](RU-API-UO-ClearBadObjectList) · [English](EN-API-UO-ClearBadObjectList) · [Deutsch](DE-API-UO-ClearBadObjectList) · [Français](FR-API-UO-ClearBadObjectList) · [Italiano](IT-API-UO-ClearBadObjectList) · [Español](ES-API-UO-ClearBadObjectList) · [繁體中文](ZH-TW-API-UO-ClearBadObjectList) · [日本語](JA-API-UO-ClearBadObjectList) · [한국어](KO-API-UO-ClearBadObjectList)

# UO.ClearBadObjectList

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.ClearBadObjectList();
```

현재 런타임에서 SetBadObject에 의해 추가된 모든 type/hue/radius 규칙을 제거합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

void - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false 또는 걸음 수가 아닙니다.

## 동작

- 매개변수가 없습니다. 목록이 비어 있을 때 다시 전화하는 것이 안전합니다.
- SetBadLocation를 정화하거나 자연적인 장애물을 제거하지 않습니다. 새로운 이동이나 경로 요청은 지워진 목록을 사용합니다. 이전에 시작된 경로는 자체 스냅샷을 저장합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 항목 규칙 재설정 - 직접 스크립트

**매개변수와 실행 흐름:**

- 논쟁이 없습니다. 통화는 별도의 회선에 녹음됩니다.
- 결과 true/false가 없고 삭제된 규칙도 없습니다.

```csharp
UO.ClearBadObjectList();
```

### 2. 규칙 세트 바꾸기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 클리어 후에는 모든 색상의 type=0x398C만 추가됩니다.
- Radius=2는 다음 경로에서 적합한 항목 주변의 5×5 사각형을 제외합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, -1, 2);
    return null;
}
```

### 3. 응용 프로그램 금지를 완전히 재설정한 후 경로 다시 계산 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 두 목록은 독립적입니다. 두 명령 모두 모두 재설정하기 위해 호출됩니다.
- 동쪽에 있는 세 개의 사각형은 표적의 예입니다. 지도 통행성, 고도 및 검색 제한은 유지됩니다. 빈 배열은 여전히 ​​유효한 결과입니다.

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
        UO.ClearBadObjectList();
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
