[Українська](API-UO-AddUserStatic) · [Русский](RU-API-UO-AddUserStatic) · [English](EN-API-UO-AddUserStatic) · [Deutsch](DE-API-UO-AddUserStatic) · [Français](FR-API-UO-AddUserStatic) · [Italiano](IT-API-UO-AddUserStatic) · [Español](ES-API-UO-AddUserStatic) · [繁體中文](ZH-TW-API-UO-AddUserStatic) · [日本語](JA-API-UO-AddUserStatic) · [한국어](KO-API-UO-AddUserStatic)

# UO.AddUserStatic

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.AddUserStatic(object? arg0, object? arg1);
int UO.AddUserStatic(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

로컬 스크립트 상태에 사용자 정의 정적 항목을 추가합니다. 숫자 graphic는 PathFinder의 로컬 장애물 확인에 사용됩니다. 개체가 서버에 생성되지 않습니다. 번호가 지정되지 않은 텍스트가 포함된 2개의 인수 호출은 레거시 값을 유지하고 패스파인더에 정적을 추가하지 않습니다.

## 매개변수

- `StaticItem` — 숫자 graphic 또는 기존 텍스트 값.
- `WorldNum` - 녹화용 카드 색인 또는 로컬 정적.
- `graphic` — ID `0`부터 `65535`까지 정적입니다.
- `z` — 높이. 패스파인더에 추가되면 값은 byte로 표시된 범위로 제한됩니다.
- `hue` - hue; 추가 시 `0`부터 `65535`까지의 범위로 제한됩니다.
- `map` — 지도 색인; 관리자 처리의 경우 범위는 `0`~`255`로 제한됩니다.
- `x` — 세계 X 사용자 통계; int. 관리자는 현재 로드된 지도 내의 좌표를 수락합니다.
- `y` — 세계 Y 사용자 통계; int. 관리자는 현재 로드된 지도 내의 좌표를 수락합니다.

## 반환값

생성된 항목의 긍정적인 ID입니다. 6개 매개변수 형식의 경우 음수 `graphic`, `x`, `y` 또는 `map`뿐 아니라 `graphic` 위의 `65535`도 `-1`가 됩니다. ID는 `UO.UserStaticExists`, `UO.RemoveUserStatic`에 전달되거나 기존 기록을 확인/삭제하는 데 사용할 수 있습니다. 반환된 ID 자체는 정적이 서버에 표시되거나 적용된다는 것을 확인하지 않습니다.

## 동작

- - `UO.AddUserStatic('tree', 0)` - `tree`은 숫자가 아니므로 런타임 상태에서 원래 값 쌍을 레거시 레코드로 저장합니다. 패스파인더는 그것을 사용하지 않습니다.
- 숫자 graphic를 사용한 2개 매개변수 호출은 해당 graphic의 정적을 캐릭터의 `z` 및 hue `0`와 함께 캐릭터의 현재 좌표에 추가합니다.
- 6개의 매개변수 호출은 주어진 graphic, 좌표, 고도, hue 및 지도를 사용하여 정적을 추가합니다. 길 찾기는 활성 지도와 클라이언트 타일 데이터의 graphic 플래그에 따라서만 이를 고려합니다.

이러한 항목은 스크립트 클라이언트에 로컬입니다. 게임 개체를 생성하거나, 네트워크를 요청하거나, 샤드 데이터를 수정하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 쌍을 레거시 데이터로 저장하십시오. 텍스트 StaticItem는 패스파인더에 장애물을 만들지 않습니다. - 직접 스크립트

**매개변수와 실행 흐름:**

- 쌍을 레거시 데이터로 저장하십시오. 텍스트 StaticItem는 패스파인더에 장애물을 만들지 않습니다.

```csharp
var legacyId = UO.AddUserStatic("tree", 0);
UO.Print(Convert.ToString(legacyId));
```

### 2. 현재 지도의 캐릭터 위치에 숫자 graphic가 추가됩니다. - 스크립트 기능

**매개변수와 실행 흐름:**

- 현재 지도의 캐릭터 위치에 숫자 graphic가 추가됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var staticId = UO.AddUserStatic(0x0CCA, UO.GetWorldNum());
    UO.Print(Convert.ToString(staticId));
    return null;
}
```

### 3. 지정된 위치와 지정된 지도에 로컬 정적 graphic를 명시적으로 추가합니다. - 스크립트 클래스

**매개변수와 실행 흐름:**

- 지정된 위치와 지정된 지도에 로컬 정적 graphic를 명시적으로 추가합니다.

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
        var staticId = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.GetWorldNum());
        UO.Print(Convert.ToString(staticId));
        return null;
    }
}
```
