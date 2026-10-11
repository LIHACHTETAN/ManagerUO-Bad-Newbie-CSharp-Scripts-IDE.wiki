[Українська](API-UO-UOAMessage) · [Русский](RU-API-UO-UOAMessage) · [English](EN-API-UO-UOAMessage) · [Deutsch](DE-API-UO-UOAMessage) · [Français](FR-API-UO-UOAMessage) · [Italiano](IT-API-UO-UOAMessage) · [Español](ES-API-UO-UOAMessage) · [繁體中文](ZH-TW-API-UO-UOAMessage) · [日本語](JA-API-UO-UOAMessage) · [한국어](KO-API-UO-UOAMessage)

# UO.UOAMessage

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.UOAMessage(object? arg0);
```

hue를 UO.FontColor로 설정하여 ClassicUO에 로컬 메시지를 인쇄합니다. 재고, 경로 상태 또는 단계 완료에 대한 스크립트 알림에 적합합니다.

## 매개변수

## 반환값

void: 텍스트, 로그 색인 또는 true/false를 반환하지 않습니다. 호출은 로컬 출력을 수행합니다. 반환된 표시 확인이 없습니다.

## 동작

- 현재 런타임의 상태FontColor(원래는 0x03B2)를 사용합니다. 녹음은 하단 메시지 영역과 클라이언트 로그, IDE 출력을 통해 진행됩니다.
- 서버에 음성을 보내지 않고, 팝업 창을 띄우지 않으며, 다른 플레이어에게 메시지를 보내지 않습니다. 일반 UO.Print에는 고유한 색상이 있습니다.
- 상태를 변경하지 않고 하나의 메시지 색상을 지정하려면 FontColor UO.Print(text,color)를 사용할 수 있습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 하이라이트 재고 경고 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0x0021 — 색인 hue; 최종 색상은 클라이언트의 색상 파일에 따라 다릅니다. 메시지는 로컬에서 볼 수 있습니다. 캐릭터가 말하지 않습니다.

```csharp
UO.FontColor(0x0021);
var first = UO.FindList("0x0EED", "backpack");
if (Truth(first == ""))
{
    UO.UOAMessage("No gold in the loaded backpack");
}
else
{
    UO.UOAMessage("Gold units: " + Convert.ToString(UO.FindFullQuantity()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 일반 색상 알림 절차 - 스크립트 기능

**매개변수와 실행 흐름:**

- 전체 공지에는 텍스트와 hue가 허용됩니다. 마지막으로 설치된 hue는 이 런타임의 다음 UOAMessage에도 남아 있습니다. 여기에서는 읽을 수 있는 내장 FontColor()이 없습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    Notice("Supplies checked", 0x0044);
    Notice("Restock needed", 0x0021);
    return null;
}

void Notice(dynamic text, dynamic hue)
{
    UO.FontColor(hue);
    UO.UOAMessage(text);
}
```

### 3. 알려진 기본 색상으로 되돌리기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 0x03B2 — 새 런타임의 초기 값 FontColor. 마지막으로 정상적인 완료/오류 처리 시 선택한 기반을 정확하게 반환합니다. 알 수 없는 이전 값은 복원되지 않습니다.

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
        var baseHue = 0x03B2;
        try
        {
            UO.FontColor(0x0021);
            UO.UOAMessage("Check the route before moving");
        }
        finally
        {
            UO.FontColor(baseHue);
        }

        UO.UOAMessage("Ready");
        UO.Print("Regular Print keeps its own color");
        return null;
    }
}
```
