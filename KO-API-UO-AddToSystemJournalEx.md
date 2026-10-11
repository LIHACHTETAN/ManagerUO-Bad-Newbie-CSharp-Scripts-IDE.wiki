[Українська](API-UO-AddToSystemJournalEx) · [Русский](RU-API-UO-AddToSystemJournalEx) · [English](EN-API-UO-AddToSystemJournalEx) · [Deutsch](DE-API-UO-AddToSystemJournalEx) · [Français](FR-API-UO-AddToSystemJournalEx) · [Italiano](IT-API-UO-AddToSystemJournalEx) · [Español](ES-API-UO-AddToSystemJournalEx) · [繁體中文](ZH-TW-API-UO-AddToSystemJournalEx) · [日本語](JA-API-UO-AddToSystemJournalEx) · [한국어](KO-API-UO-AddToSystemJournalEx)

# UO.AddToSystemJournalEx

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.AddToSystemJournalEx(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

게임 창에 로컬 라인을 출력하고 지정된 디자인의 대략적인 표시를 기록합니다. 구별 가능한 스크립트 진단 메시지에 유용합니다.

## 매개변수

- `TextColor` — UO hue가 아닌 0xRRGGBB 형식의 텍스트 색상입니다. 알파 채널은 사용되지 않습니다. 예 0xFF8800 - 주황색; 엔진은 UO 팔레트에서 가장 가까운 색상을 선택합니다.
- `BGColor` - 음수 - 기본 배경; 음수가 아닌 - RGB 0xRRGGBB. 요청한 배경은 IDE의 출력에 기록되지만 게임 창에는 선 뒤에 별도의 색상이 지정된 사각형이 그려지지 않습니다.
- `FontSize` — 요청된 크기(포인트): <= 0 값이 10로 대체된 다음 4..72 범위가 적용됩니다. 게임 글꼴 번호는 (크기 + 1) / 3로 정수로 계산됩니다. 게임 창에는 정확한 바탕 화면 크기가 없습니다.
- `FontName` — 출력 IDE에 디자인 정보를 쓰는 글꼴 이름입니다. 가장자리 주변의 공백이 제거됩니다. 빈 값은 Consolas를 의미합니다. 이 명령은 임의의 Windows 글꼴을 게임 창에 로드하지 않습니다.

## 반환값

반환 유형이 `void`인 메서드에 대한 호출은 독립 실행형 문 C#로 작성됩니다. 결과를 할당하거나 확인할 수 없습니다. 명세서를 작성한다고 해서 게임 서버의 확인이 이루어지는 것은 아닙니다.

## 동작

- 다섯 가지 인수(Text, TextColor, BGColor, FontSize, FontName)가 모두 필요합니다. 텍스트는 로컬로 표시됩니다. IDE에서는 요청하신 디자인이 추가로 저장됩니다. 배경색과 글꼴 이름은 디자인 단서이므로 정확하게 재현되지는 않습니다. ConColor는 명시적으로 전달된 RGB를 변경하지 않습니다.
- 메시지는 게임창 좌측하단과 로컬로그로 이동합니다. 출력 IDE에서 사본을 사용할 수 있습니다. 관리자의 일반 로그에서 스크립트 메시지 필터를 활성화하면 게임 창 없이 항목을 사용할 수 있습니다. 서버 시스템 메시지 필터는 그러한 레코드를 선택하지 않습니다. 네트워크 음성 패킷이 전송되지 않습니다. 머리 위의 비문에는 UO.CharPrint이 있습니다.
- [UO.Print](KO-API-UO-Print) · [UO.CharPrint](KO-API-UO-CharPrint) · [UO.ClientPrintEx](KO-API-UO-ClientPrintEx) · [UO.AddToSystemJournalEx](KO-API-UO-AddToSystemJournalEx)

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. UO.AddToSystemJournalEx - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- 주황색 메시지, 기본 배경 - 1, 크기 12: 게임 글꼴이 4가 됩니다. Consolas는 IDE 정보에 저장됩니다. 게임 팔레트로 인해 색상이 정확한 RGB와 다를 수 있습니다.

```csharp
UO.AddToSystemJournalEx("Route started", 0xFF8800, -1, 12, "Consolas");
```

### 2. UO.AddToSystemJournalEx — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- 0x112233의 양수 BGColor 값은 IDE에 백그라운드 요청을 저장합니다. FontSize=0 10가 사용되는 경우 빈 FontName가 Consolas가 됩니다. 게임 창에서는 이 매개변수에 따라 배경이 칠해지지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddToSystemJournalEx("Formatting details", 0x33AAFF, 0x112233, 0, "");
    return null;
}
```

### 3. UO.AddToSystemJournalEx - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- ReportCount는 완전히 선언된 절차입니다. 수량의 변화만 보고하며, 증가하는 경우 녹색 RGB을 선택하고 감소하는 경우 빨간색을 선택합니다. 다음 비교를 위해 새 수량을 반환합니다. 결과는 AddToSystemJournalEx가 아닌 ReportCount에 속합니다.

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
        var previous = 10;
        previous = ReportCount(previous, 12);
        return null;
    }

    dynamic ReportCount(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            var textColor = 0xCC3333;
            if (Truth(current > previous))
            {
                textColor = 0x33AA66;
            }

            UO.AddToSystemJournalEx("Count: " + Convert.ToString(current), textColor, -1, 10, "Consolas");
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
