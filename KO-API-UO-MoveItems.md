[Українська](API-UO-MoveItems) · [Русский](RU-API-UO-MoveItems) · [English](EN-API-UO-MoveItems) · [Deutsch](DE-API-UO-MoveItems) · [Français](FR-API-UO-MoveItems) · [Italiano](IT-API-UO-MoveItems) · [Español](ES-API-UO-MoveItems) · [繁體中文](ZH-TW-API-UO-MoveItems) · [日本語](JA-API-UO-MoveItems) · [한국어](KO-API-UO-MoveItems)

# UO.MoveItems

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.MoveItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

모든 적합한 품목을 한 컨테이너에서 다른 컨테이너로 또는 지상으로 직접 옮깁니다. 항목은 graphic 및 hue에 의해 선택됩니다. 각 스택은 완전히 전송됩니다. 이것은 물건을 옮기는 것이지 캐릭터 걷기나 MassMove의 대화형 활성화가 아닙니다.

## 매개변수

- `Container` — backpack, "backpack", 이름 AddObject 또는 hex-ID와 같은 소스 컨테이너의 일련 번호입니다. 콘텐츠가 이미 다운로드되어 있어야 합니다. 0은 유효한 출처가 아닙니다. ground는 캐릭터 주변의 사물을 선택하지 않습니다. 배낭의 경우 self 대신 backpack를 사용하세요.
- `ItemsType` - 그래픽 항목(예: 0x0EED) - 금. ID 사물도 아니고 mobile 몸도 아닙니다. 음수 또는 0xFFFF - 모든 유형. 배열/유형 마스크는 허용되지 않습니다.
- `ItemsColor` — Hue 것들. -1(또는 기타 음수) 및 0xFFFF - 모두; 0 - hue 0에만 해당됩니다. serial도 아니고 악명도 아닙니다.
- `MoveIntoID` — 대상 컨테이너 또는 개체 별칭의 일련 번호입니다. 배낭용 - backpack. 토지의 경우 - 숫자 0 (또한 ground/"ground"/UO.Ground()). 소스와 대상이 달라야 합니다. - 이 명령에서 1는 backpack의 약자가 아닙니다. Self - serial mobile 배낭을 자동으로 교체하는 대신.
- `X` — 0이 아닌 컨테이너의 경우 검프 내부의 위치입니다. -1,-1 배치는 서버에 맡기세요. 지상 - 세계 좌표 0..65535, 둘 다 필수이며 음수가 아닙니다. 게임 세계의 화면 픽셀도 아니고 경로의 끝점도 아닙니다.
- `Y` — 0이 아닌 컨테이너의 경우 검프 내부의 위치입니다. -1,-1 배치는 서버에 맡기세요. 지상 - 세계 좌표 0..65535, 둘 다 필수이며 음수가 아닙니다. 게임 세계의 화면 픽셀도 아니고 경로의 끝점도 아닙니다.
- `Z` — 지상에 배치했을 때 세계의 높이. 사이트의 실제 고도를 사용합니다(프로토콜 범위 -128..127). 컨테이너 예시에서는 0를 표시하세요. 이것은 장비 레이어 인덱스가 아닙니다.
- `DelayMS` — 승인된 요청 간의 지연 시간(밀리초)입니다. 실제로는 max(GrabDelay, max(0, DelayMS)); 마지막 전송이 전송된 후에도 대기 시간이 있습니다. 350는 350 항목을 의미하지 않으며 350ms 안에 확인을 보장하지 않습니다.

## 반환값

등록 object? 하나 이상의 전송 요청이 승인되면 실제로는 int 1/true를 반환하고, 그렇지 않으면 0/false를 반환합니다. 이는 항목 수나 모든 경기가 이월된다는 보장이 아닙니다. 서버가 응답한 후 내용을 확인하세요. 긴급 취소는 절차를 중단하며 false를 반환할 필요가 없습니다.

## 동작

- 8개의 인수가 모두 필요합니다. 원래 컨테이너의 직계 하위 목록은 한 번 생성됩니다. 재귀 순회가 없습니다. 가방이 목록에 포함되면 포장을 풀지 않고 내용물과 함께 하나의 항목으로 이동됩니다.
- 각 경기의 현재 스택 전체를 가져옵니다. 항목 또는 단위 수에 대한 제한은 이 명령으로 설정되지 않습니다. 이러한 시나리오는 [UO.MassMove](KO-API-UO-MassMove)를 참조하세요. Ignore는 이 샘플의 추가 필터로 사용되지 않습니다.
- 각 작업 전에 항목이 여전히 원래 컨테이너에 있는지 다시 확인합니다. 컨테이너 자체/하위 항목을 중첩하는 것을 금지하고 항목을 사용할 수 없으면 건너뛰게 될 수 있습니다. 대기열은 트랜잭션이 아닙니다. 이미 제출된 작업은 롤백되지 않습니다.
- 소스=0인 경우 동일한 소스/대상 또는 음수 X/Y 접지는 0를 반환하고 오류를 보고합니다. 서버는 해상도, 범위, 용량 및 최종 결과를 결정합니다. 들어 올려진 물건과 동시에 다른 작업을 수행하지 마십시오.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 선택한 상자에서 배낭으로 금을 모으십시오 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0x0EED - type 골드; -1 ~ ItemsColor - 모든 hue. -1,-1 이후 backpack는 지면이 아닌 검프에서의 자동 위치입니다. 350 ms - GrabDelay을 고려한 최소 원하는 지연입니다. 모든 직선 더미의 금은 전체로 간주됩니다.

```csharp
var source = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(source == 0) || Truth(source == UO.Backpack()) || !(Truth(UO.Exists(source))))
{
    return null;
}
var sent = UO.MoveItems(source, 0x0EED, -1, "backpack", -1, -1, 0, 350);
if (Truth(Truth(sent) == false))
{
    UO.Print("No gold transfer request was accepted");
}

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 가슴 검프의 지정된 위치에 붕대를 놓습니다 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0x0E21 - 인체가 아닌 붕대. backpack는 소스이고, 대상은 가슴의 serial입니다. 모든 경기는 한 점으로 진행됩니다 30,40; 서버는 스택을 병합하거나 위치를 조정할 수 있습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var destination = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(destination == 0) || Truth(destination == UO.Backpack()) || !(Truth(UO.Exists(destination))))
    {
        return null;
    }

    var sent = UO.MoveItems("backpack", 0x0E21, -1, destination, 30, 40, 0, 350);
    if (Truth(sent != 0))
    {
        UO.Print("Transfer requested; verify the destination contents");
    }

    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 선택한 type의 모든 직선 스택을 바닥에 나란히 놓습니다. - 시나리오 클래스

**매개변수와 실행 흐름:**

- itemType는 수량이 아닌 유형을 지정합니다. 모든 직선 스택은 배낭에 들어 있습니다. X+1/Y/Z는 동일한 높이에 있는 인접 지점의 예입니다. 경사면/벽의 경우 올바른 좌표를 선택하세요. 0 월드 모드에는 할당이 필요합니다. true는 수락된 요청에 대해서만 말하고, 출시된 배낭에 대해서는 말하지 않습니다.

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
        if (!(Truth(DropTypeBesideMe(0x0EED))))
        {
            UO.Print("No ground drop request was accepted");
        }

        return null;
    }

    dynamic DropTypeBesideMe(dynamic itemType)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        var x = UO.GetX() + 1;
        var y = UO.GetY();
        var z = UO.GetZ();
        return UO.MoveItems("backpack", itemType, -1, 0, x, y, z, 350);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
