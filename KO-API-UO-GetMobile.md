[Українська](API-UO-GetMobile) · [Русский](RU-API-UO-GetMobile) · [English](EN-API-UO-GetMobile) · [Deutsch](DE-API-UO-GetMobile) · [Français](FR-API-UO-GetMobile) · [Italiano](IT-API-UO-GetMobile) · [Español](ES-API-UO-GetMobile) · [繁體中文](ZH-TW-API-UO-GetMobile) · [日本語](JA-API-UO-GetMobile) · [한국어](KO-API-UO-GetMobile)

# UO.GetMobile

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetMobile(object? arg0);
```

부동산에 대한 간략한 기록을 하나씩 수집합니다 ID.

## 매개변수

- `ID` — 특정 객체의 일련번호/ID: int, 10진수/16진수 문자열 또는 별칭 설정 self, backpack, lasttarget, lastobject 또는 이름 AddObject. 이것은 graphic/type가 아닙니다.

## 반환값

9 필드 배열: [0] int serial, [1] string 이름, [2] int X, [3] int Y, [4] int Z, [5] int HP, [6] int MaxHP, [7] int 악명, [8] int 방향 0..7. 알 수 없는 ID의 경우 배열에는 9 필드도 있습니다. 전달된 ID는 저장되고 이름은 비어 있으며 사용할 수 없는 숫자 속성은 0입니다. 이것은 완전한 파스칼 기록 TMobile이 아닙니다.

## 동작

- 클라이언트가 이미 다운로드한 데이터를 읽습니다. 이 명령은 전체 서버에서 컨테이너를 열거나 항목을 이동하거나 개체를 다운로드하지 않습니다.
- 배열 - 0부터 시작하는 인덱스가 있는 배열입니다. var에 저장하고, ArrayLength를 확인한 후 접속하세요. 스냅샷을 찍은 후 요소가 세계에서 사라질 수 있습니다. 조치를 취하기 전에 Exists(serial)를 확인하세요.
- 9개의 필드가 있다고 해서 캐릭터의 존재가 확인되는 것은 아닙니다. Exists를 사용하세요. 명령 자체는 ID가 Mobile에 속하는지 확인하지 않습니다. 항목의 이름/좌표 및 0개의 문자 속성이 반환될 수 있습니다.
- 다른 캐릭터의 HP/MaxHP는 서버에서 보내는 스케일에 따라 달라집니다. Z - 장비 레이어가 아닌 높이입니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 캐릭터의 이름과 건강 상태를 읽어보세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- ID=self. [1]는 이름이고, [5]/[6]는 Mana가 아닌 현재 및 최대 HP입니다.
- 배열에는 9개의 필드가 고정되어 있습니다. 월드에 진입하기 전 빈 이름과 0/0 가능합니다.

```csharp
var mobile = UO.GetMobile("self");
UO.Print(mobile[1] + ": " + Convert.ToString(mobile[5]) + "/" + Convert.ToString(mobile[6]));
```

### 2. 선택한 캐릭터의 좌표 읽기 - 스크립트 기능

**매개변수와 실행 흐름:**

- lasttarget는 문자를 나타내야 합니다. [2]/[3]/[4] - X/Y/Z 세계.
- 먼저, 물체의 존재 여부를 확인합니다. 대상이 가방에 있는 항목인 경우 좌표는 해당 항목의 검프를 참조합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        var mobile = UO.GetMobile(target);
        UO.Print(Convert.ToString(mobile[2]) + "," + Convert.ToString(mobile[3]) + "," + Convert.ToString(mobile[4]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 선택한 모바일의 상태를 확인하세요 - 스크립트 클래스

**매개변수와 실행 흐름:**

- [7] - 악명을 의미, [8] - 방향 0..7. type 필드가 없습니다.
- 이 명령은 알려진 데이터를 읽지만 캐릭터를 지시하거나 전투 모드를 전환하지는 않습니다.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(target)))
        {
            var mobile = UO.GetMobile(target);
            UO.Print("Notoriety: " + Convert.ToString(mobile[7]));
            UO.Print("Direction: " + Convert.ToString(mobile[8]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
