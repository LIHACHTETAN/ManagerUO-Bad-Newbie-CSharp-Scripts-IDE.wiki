[Українська](API-UO-ContainerOf) · [Русский](RU-API-UO-ContainerOf) · [English](EN-API-UO-ContainerOf) · [Deutsch](DE-API-UO-ContainerOf) · [Français](FR-API-UO-ContainerOf) · [Italiano](IT-API-UO-ContainerOf) · [Español](ES-API-UO-ContainerOf) · [繁體中文](ZH-TW-API-UO-ContainerOf) · [日本語](JA-API-UO-ContainerOf) · [한국어](KO-API-UO-ContainerOf)

# UO.ContainerOf

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
string UO.ContainerOf(object? arg0);
```

항목의 직계 상위 항목을 읽습니다.

## 매개변수

- `name` — 특정 객체의 일련번호/ID: int, 10진수/16진수 문자열 또는 별칭 설정 self, backpack, lasttarget, lastobject 또는 이름 AddObject. 이것은 graphic/type가 아닙니다.

## 반환값

"0x40001234" 형식의 string - 컨테이너/캐릭터 소유자의 serial. 지상에 있는 아이템의 경우 "0x00000000" 또는 "0xFFFFFFFF"입니다. 알 수 없는 이름/개체 또는 모바일의 경우 - "0x00000000". 컨테이너의 graphic도 아니고, 아이템 자체의 ID도 아니고, 중첩된 가방의 루트 소유자도 아닙니다.

## 동작

- 재귀 순회 및 서버 호출 없이 로컬 항목의 컨테이너 필드를 읽습니다. null 결과를 해석하기 전에 Exists를 확인하세요. Ground는 두 가지 유효한 표현을 사용합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 항목의 컨테이너 찾기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 항목은 발견된 스택의 serial입니다. type=0x0EED는 FindType로만 전송됩니다.
- parent는 배낭을 포함하는 캐릭터가 아니라 실제 배낭을 나타냅니다.

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    var parent = UO.ContainerOf(item);
    UO.Print(Convert.ToString(parent));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 배낭의 주인을 찾아보세요 - 스크립트 기능

**매개변수와 실행 흐름:**

- 논쟁은 배낭 자체입니다.
- 장착된 배낭의 부모는 캐릭터의 serial가 됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bag = UO.GetSerial("backpack");
    if (Truth(UO.Exists(bag)))
    {
        UO.Print(Convert.ToString(UO.ContainerOf(bag)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 지상의 물건 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- GetContent("ground")는 ID 컨테이너 밖의 아이템을 제공합니다.
- 토지에 대한 두 표현 모두 유효합니다. Exists가 없는 하나의 null 부모만으로는 객체의 위치를 ​​추론하기에 충분하지 않습니다.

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
        var items = UO.GetContent("ground");
        if (Truth(ArrayLength(items) > 0))
        {
            var item = items[0];
            if (Truth(UO.Exists(item)))
            {
                UO.Print(Convert.ToString(UO.ContainerOf(item)));
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
