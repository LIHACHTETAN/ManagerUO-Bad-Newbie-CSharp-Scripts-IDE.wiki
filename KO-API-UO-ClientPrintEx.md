[Українська](API-UO-ClientPrintEx) · [Русский](RU-API-UO-ClientPrintEx) · [English](EN-API-UO-ClientPrintEx) · [Deutsch](DE-API-UO-ClientPrintEx) · [Français](FR-API-UO-ClientPrintEx) · [Italiano](IT-API-UO-ClientPrintEx) · [Español](ES-API-UO-ClientPrintEx) · [繁體中文](ZH-TW-API-UO-ClientPrintEx) · [日本語](JA-API-UO-ClientPrintEx) · [한국어](KO-API-UO-ClientPrintEx)

# UO.ClientPrintEx

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.ClientPrintEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

로드된 개체 위에 사용자에게만 표시되는 비문(예: 선택한 대상의 표시 또는 캐릭터 위의 경고)을 만듭니다. 이것은 캐릭터의 말이나 게임창 하단의 메시지가 아닙니다.

## 매개변수

- `SenderID`는 graphic/type 또는 좌표가 아닌 객체의 일련번호입니다. 3인수 형식의 UO.CharPrint은 self, lasttarget 및 저장된 개체 이름도 이해합니다. UO.ClientPrintEx의 SenderID에는 UO.Hex2Int(UO.GetSerial("self")와 같은 숫자를 사용하세요. 문자열 별칭은 개체로 확인되지 않습니다.
- `Color`는 UO hue이고, RGB는 아닙니다. 숫자의 최하위 16 비트가 사용됩니다. 0x0044는 예시입니다. -1은 "모든 색상"을 의미하는 것이 아니라 0xFFFF이 됩니다. 여기서는 ConColor 색상이 사용되지 않습니다.
- `Font` — 포인트 크기나 Windows 글꼴 이름이 아닌 글꼴 번호 UO. 숫자는 0..255 범위로 제한됩니다. 특정 글꼴의 사용 가능 여부는 게임 파일에 따라 다릅니다. 예에서 3는 일반 글꼴 번호입니다.

## 반환값

반환 유형이 `void`인 메서드에 대한 호출은 독립 실행형 문 C#로 작성됩니다. 결과를 할당하거나 확인할 수 없습니다. 명세서를 작성한다고 해서 게임 서버의 확인이 이루어지는 것은 아닙니다.

## 동작

- 개체는 로드된 세계에 존재해야 하며 삭제되어서는 안 됩니다. 빈 텍스트나 누락된 대상은 그려지지 않습니다. 이 명령은 서버에서 개체를 다운로드하지 않습니다. 서버와 다른 플레이어는 이 메시지를 받지 않습니다. 게임 창이 없으면 세계에서 비문을 볼 수 없습니다. 이는 관리자의 syslog를 대체하지 않습니다.
- UO.CharPrint(color, msg)는 자신의 캐릭터를 선택합니다. UO.CharPrint(id, color, msg)는 지정된 개체를 선택합니다. 두 형식 모두 3 글꼴을 사용합니다. UO.ClientPrintEx에는 SenderID, Color, Font, Text 순서로 네 가지 인수가 모두 필요합니다.
- 글꼴 번호는 포인트 크기나 Windows 글꼴 이름이 아닌 UO입니다. 숫자는 0..255 범위로 제한됩니다. 특정 글꼴의 사용 가능 여부는 게임 파일에 따라 다릅니다. 예에서 3는 일반 글꼴 번호입니다.
- GetSerial는 16진수 문자열을 반환합니다. Hex2Int는 숫자 0와 비교하기 전에 int로 바꿉니다. 문자열 "0x00000000"은 숫자 0로 확인할 수 없습니다.
- [UO.Print](KO-API-UO-Print) · [UO.CharPrint](KO-API-UO-CharPrint) · [UO.ClientPrintEx](KO-API-UO-ClientPrintEx) · [UO.AddToSystemJournalEx](KO-API-UO-AddToSystemJournalEx)

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. UO.ClientPrintEx - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- 첫 번째 형식 CharPrint는 해당 문자 위에 Ready를 배치합니다. ClientPrintEx는 UO.Hex2Int(UO.GetSerial("self")를 통해 serial를 수신하고 해당 글꼴을 명시적으로 3에 전달합니다. 비문에는 게임 모드가 포함되어 있지 않습니다.
- GetSerial는 16진수 문자열을 반환합니다. Hex2Int는 숫자 0와 비교하기 전에 int로 바꿉니다. 문자열 "0x00000000"은 숫자 0로 확인할 수 없습니다.

```csharp
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

### 2. UO.ClientPrintEx — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- target — 마지막 타겟의 serial. 0은 이 예에서 태그할 사람이 없음을 의미합니다. 선택된 대상 - 로컬 서명만: 대상은 공격받지 않으며 활성 서버 대상은 채워지지 않습니다.
- GetSerial는 16진수 문자열을 반환합니다. Hex2Int는 숫자 0와 비교하기 전에 int로 바꿉니다. 문자열 "0x00000000"은 숫자 0로 확인할 수 없습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.Hex2Int(UO.GetSerial("lasttarget"));
    if (Truth(target != 0))
    {
        UO.ClientPrintEx(target, 0x0044, 3, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. UO.ClientPrintEx - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- ShowWeightWarning는 아래에 전체 선언되어 있습니다. 그녀는 체중을 알려진 양의 한계와 비교하고 과부하가 걸린 경우에만 캐릭터 위에 글을 씁니다. 아무것도 버리지 않습니다. Convert.ToString는 가중치를 텍스트로 변환합니다.
- GetSerial는 16진수 문자열을 반환합니다. Hex2Int는 숫자 0와 비교하기 전에 int로 바꿉니다. 문자열 "0x00000000"은 숫자 0로 확인할 수 없습니다.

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
        ShowWeightWarning(UO.Weight(), UO.MaxWeight());
        return null;
    }

    void ShowWeightWarning(dynamic weight, dynamic maximum)
    {
        if (Truth(maximum > 0) && Truth(weight >= maximum))
        {
            UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
