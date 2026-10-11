[Українська](API-UO-GetZ) · [Русский](RU-API-UO-GetZ) · [English](EN-API-UO-GetZ) · [Deutsch](DE-API-UO-GetZ) · [Français](FR-API-UO-GetZ) · [Italiano](IT-API-UO-GetZ) · [Español](ES-API-UO-GetZ) · [繁體中文](ZH-TW-API-UO-GetZ) · [日本語](JA-API-UO-GetZ) · [한국어](KO-API-UO-GetZ)

# UO.GetZ

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.GetZ();
int UO.GetZ(object? arg0);
```

로드된 개체 또는 현재 문자의 Z 필드를 읽습니다.

## 매개변수

- `id`는 graphic/type가 아니라 객체의 Serial/ID입니다. 숫자, 16진수 문자열, 표준 이름 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 또는 이름 AddObject. 별칭을 설정해야 합니다. 존재 여부는 Exists로 확인합니다. 인수가 없는 등록 양식은 self을 사용합니다.
- `ObjID`는 graphic/type가 아니라 객체의 Serial/ID입니다. 숫자, 16진수 문자열, 표준 이름 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 또는 이름 AddObject. 별칭을 설정해야 합니다. 존재 여부는 Exists로 확인합니다. 인수가 없는 등록 양식은 self을 사용합니다.

## 반환값

int — Z의 높이. 알 수 없는 객체의 경우 0가 반환됩니다. 0도 유효한 좌표입니다. 높이는 음수일 수 있습니다. 이것은 장비 레이어나 정적 인덱스가 아닙니다.

## 동작

- 클라이언트에 이미 알려진 최신 데이터를 읽습니다. 업데이트 요청이 서버로 전송되지 않습니다.
- 알 수 없는 개체와 아직 검색되지 않은 속성은 null/빈 값을 가질 수 있습니다. Exists와 특정 동작의 조건을 확인하세요.
- 지상에 있는 캐릭터나 물체의 경우 이는 세계 좌표입니다. 컨테이너 내부의 항목은 검프 내부의 X/Y 위치를 가집니다. 명령은 이를 소유자의 세계 좌표로 변환하지 않습니다.
- 물체의 현재 좌표를 읽어옵니다. 보류 중인 단계는 이 명령에 의해 경로 계산으로 변환되지 않습니다.

## 예시 .csx

```csharp
int z = UO.GetZ();
UO.Print($"Z = {z}");
```

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 좌표 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 형식은 현재 문자인 self를 선택합니다.
- 위치에는 serial이 아닌 Z 높이가 포함되어 있습니다.

```csharp
var position = UO.GetZ();
UO.Print("Z: " + Convert.ToString(position));
```

### 2. 선택한 캐릭터와 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- lasttarget는 지면에 로드된 캐릭터나 아이템을 나타내야 합니다.
- 델타 - 한 축을 따른 차이입니다. 경로의 길이가 아닙니다. 값은 음수일 수 있습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetZ(other) - UO.GetZ();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 포인트를 기억하고 나중에 비교하세요 - 스크립트 클래스

**매개변수와 실행 흐름:**

- id="self"는 문자 선택의 명시적인 형식입니다. UO.Wait=500 밀리초.
- 비교에는 Z축의 변화만 표시됩니다. 여기서는 다른 축을 변경하거나 회전하는 것을 고려하지 않습니다.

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
        var before = UO.GetZ("self");
        await Delay(500);
        var after = UO.GetZ("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
