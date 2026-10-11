[Українська](API-UO-Z) · [Русский](RU-API-UO-Z) · [English](EN-API-UO-Z) · [Deutsch](DE-API-UO-Z) · [Français](FR-API-UO-Z) · [Italiano](IT-API-UO-Z) · [Español](ES-API-UO-Z) · [繁體中文](ZH-TW-API-UO-Z) · [日本語](JA-API-UO-Z) · [한국어](KO-API-UO-Z)

# UO.Z

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.Z();
```

클라이언트 모델에서 Z 높이를 읽습니다.

## 매개변수

매개변수가 없습니다.

## 반환값

int는 월드 단위로 나타낸 객체의 높이이며 일반적으로 -128..127입니다. 이것은 층수나 장비의 레이어가 아닙니다. 0는 실제 높이일 수도 있고 물체가 없는 결과일 수도 있습니다.

## 동작

- 이미 수신된 로컬 데이터를 읽습니다. 요청은 공개 상태가 아니며 서버가 업데이트를 보내도록 강제하지 않습니다. 사망, 맵 전환 또는 객체 삭제 후 두 호출 사이에 값이 변경될 수 있습니다.
- 이는 읽기 기능입니다. 결과를 변수에 할당하면 스냅샷이 저장됩니다. 캐릭터의 특성은 바뀌지 않습니다. 이름은 대소문자를 구분하지 않습니다. 필요한 수의 인수와 함께 표시된 형식을 정확하게 사용하십시오.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 캐릭터의 현재 값 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self를 참조합니다. z 높이는 값에 저장됩니다.
- Convert.ToString는 출력할 숫자를 변환하며 결과의 의미를 변경하지 않습니다.

```csharp
var value = UO.Z();
UO.Print("Z: " + Convert.ToString(value));
```

### 2. 응용 프로그램 유효성 검사에 값 사용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 인수 없이 값을 한 번 읽습니다. z 높이는 표시된 계산 또는 조건에 사용됩니다.
- 숫자 임계값은 스크립트 조건의 예이며 새로운 클라이언트 제한이 아닙니다. 필드에는 위에 설명된 서버 단위 및 제한 사항이 저장됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Z();
    var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
    if (Truth(ArrayLength(land) >= 3))
    {
        UO.Print("Height above land: " + Convert.ToString(value - land[1]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 1초만에 변화를 지켜보세요 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 인수가 없는 두 호출 모두 현재 값을 읽습니다. UO.Wait(1000)는 샷 사이에 밀리초 단위로 일시 중지를 제공합니다.
- 비교된 변경 사항은 높이 Z입니다. 예는 세상의 어떤 것도 바꾸지 않으며 끝없이 기다리지도 않습니다. 이 초 내의 이벤트가 누락될 수 있습니다.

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
        var before = UO.Z();
        await Delay(1000);
        var after = UO.Z();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
