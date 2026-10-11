[Українська](API-UO-LastTarget) · [Русский](RU-API-UO-LastTarget) · [English](EN-API-UO-LastTarget) · [Deutsch](DE-API-UO-LastTarget) · [Français](FR-API-UO-LastTarget) · [Italiano](IT-API-UO-LastTarget) · [Español](ES-API-UO-LastTarget) · [繁體中文](ZH-TW-API-UO-LastTarget) · [日本語](JA-API-UO-LastTarget) · [한국어](KO-API-UO-LastTarget)

# UO.LastTarget

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.LastTarget();
```

마지막으로 저장된 대상 객체의 serial를 읽어옵니다.

## 매개변수

매개변수가 없습니다.

## 반환값

int - serial/ID, type도 아니고 bool도 아닙니다. 0은 목표 객체가 없음을 의미합니다. 지상 및 정적에도 serial 0가 있지만 좌표는 저장할 수 있습니다. 모든 32 비트가 유지됩니다. 0이 아닌 ID를 확인하려면 > 0 또는 == true가 아닌 != 0을 사용하세요.

## 동작

- 매개변수가 없습니다. 조준경을 켜지 않으며, 새로운 대상을 선택하지 않으며, 공격하거나 패킷을 보내지 않습니다. LastTarget는 LastAttack 및 LastStatus와 다릅니다. 일반적인 선택 self는 마지막 대상을 대체하지 않습니다. 명시적인 ClientMarkChar로 변경할 수 있습니다.
- SetEntity에는 알려진 엔터티가 보존됩니다.X/Y; 컨테이너에 있는 항목의 경우 이는 내용의 좌표가 될 수 있습니다. SetLand/SetStatic 선택한 지점의 X/Y 세상을 구하세요. 이후에 개체를 이동/제거해도 저장된 좌표는 변경되지 않습니다. 현재 위치는 GetX/GetY(serial)를 사용하세요.
- Clear 및 World.Clear 클리어 녹음(스크립트가 저장될 때 포함). 명시적 설정의 알 수 없는 serial는 이전 X/Y를 상속하지 않으며 0가 됩니다. 이는 대상이 서버에 존재함을 보장하지 않습니다.
- 별도의 명령으로 serial 및 X/Y를 읽는 것은 원자적이지 않습니다. 대상 객체의 경우 LastTile는 네트워크 X/Y=65535를 저장합니다. 이는 저장된 개체 위치가 아닙니다. 접지/정적 LastTile(1)/(2) 읽기 선택 X/Y. 괄호가 없는 lasttarget는 변수로 재정의되지 않는 한 내장된 실시간 값입니다.
- World.Clear 호출 ClearWorldState: 활성 콜백, 저장된 대상 및 재생 패킷을 재설정합니다. 정상적인 재설정은 기록을 저장합니다. 내부 TargetLast는 저장된 패킷을 활성 서버 대상에만 보냅니다. 기록이 없거나 로컬 콜백의 경우 아무것도 보내지 않고 대상을 저장합니다. 활성 클라이언트 콜백은 취소로 null를 한 번 수신합니다. 응답이 비어 있으면 ClientTargetResponsePresent는 1가 됩니다. 완료된 선택은 다시 알림을 받지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 저장된 값 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- value는 명령의 유일한 결과입니다. HEX는 ID, Convert를 표시합니다.ToString는 좌표입니다. 호출에서는 아무것도 선택되지 않습니다.

```csharp
var value = UO.LastTarget();
UO.Print("Saved value: " + Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2. 저장된 위치와 현재 위치 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- id — 저장됨 serial. Exists는 GetX/GetY 이전에 객체가 있는지 확인합니다. 저장된 좌표와 현재 좌표가 다를 수 있습니다. serial=0를 사용하면 예제에서는 선택한 점을 인쇄하지만 0 자체에서는 해당 점이 선택되었음을 증명하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 도우미 ReadTargetValue - 스크립트 클래스

**매개변수와 실행 흐름:**

- 최소/최대는 API 매개변수가 아닌 어시스턴트 결과의 허용 가능한 범위를 지정합니다. 어시스턴트는 완전히 정의되어 있습니다. -1는 자체적으로 범위를 벗어났다는 신호입니다. ID의 경우 검사에서는 범위 대신 최상위 비트를 포함하여 0이 아닌 모든 serial를 저장합니다.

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
        var value = ReadTargetValue();
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue()
    {
        var value = UO.LastTarget();
        if (Truth(value == 0))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
