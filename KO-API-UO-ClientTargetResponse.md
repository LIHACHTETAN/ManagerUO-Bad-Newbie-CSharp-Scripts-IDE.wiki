[Українська](API-UO-ClientTargetResponse) · [Русский](RU-API-UO-ClientTargetResponse) · [English](EN-API-UO-ClientTargetResponse) · [Deutsch](DE-API-UO-ClientTargetResponse) · [Français](FR-API-UO-ClientTargetResponse) · [Italiano](IT-API-UO-ClientTargetResponse) · [Español](ES-API-UO-ClientTargetResponse) · [繁體中文](ZH-TW-API-UO-ClientTargetResponse) · [日本語](JA-API-UO-ClientTargetResponse) · [한국어](KO-API-UO-ClientTargetResponse)

# UO.ClientTargetResponse

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.ClientTargetResponse();
```

마지막 로컬 ClientRequest*의 결과를 배열에 복사합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

5개의 int 배열: [0]=serial 물체(0 지상 근처/고정), [1]=graphic/type, [2]=X, [3]=Y, [4]=Z. 선택 전, 새 요청으로 재설정된 후, 취소 또는 부적절한 선택 시 빈 배열이 반환됩니다. hue, 지도, 정적 레이어 인덱스 및 토지/정적 속성이 누락되었습니다. 이것은 명명된 필드가 있는 개체가 아닙니다.

## 동작

- 읽기는 결과를 소비하지 않으며 다시 읽을 수 있습니다. 새로운 ClientRequest*가 이를 대체합니다.
- 인덱스에 액세스하기 전에 항상 ArrayLength(result)=5을 확인하세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 아이템이나 캐릭터 선택 - 직접 스크립트

**매개변수와 실행 흐름:**

- 5000 — 클릭 대기 시간 초과(밀리초). 새 쿼리는 이전 결과를 재설정합니다.
- 5개 필드의 배열은 선택한 개체를 나타냅니다. 결과[0]는 type가 아니라 serial입니다.

```csharp
UO.ClientRequestObjectTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Serial: " + UO.Int2Hex(result[0]));
    }
    else
    {
        UO.Print("Selection cancelled");
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 선택한 타일의 좌표 읽기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 결과[1] - graphic, 결과[2]/[3]/[4] - X/Y/Z. 세계 타일 serial의 결과[0]는 0와 같습니다.
- 유형, 좌표 및 serial는 별도의 필드입니다. 이 배열에는 정적 레이어 인덱스가 없습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClientRequestTileTarget();
    if (Truth(UO.WaitForClientTargetResponse(5000)))
    {
        var result = UO.ClientTargetResponse();
        if (Truth(ArrayLength(result) == 5))
        {
            UO.Print("Type: " + UO.Int2Hex(result[1]));
            UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 취소는 응답이지만 객체는 아닙니다. - 스크립트 클래스

**매개변수와 실행 흐름:**

- CancelTarget는 로컬 선택을 취소합니다. 콜백은 빈 결과를 반환합니다.
- ClientTargetResponsePresent는 1을 제공하지만 배열의 길이는 0입니다. 길이를 확인하지 않고 결과[0]에 액세스하지 마세요.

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
        UO.ClientRequestObjectTarget();
        UO.CancelTarget();
        if (Truth(UO.ClientTargetResponsePresent()))
        {
            var result = UO.ClientTargetResponse();
            UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
