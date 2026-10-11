[Українська](API-UO-Cast) · [Русский](RU-API-UO-Cast) · [English](EN-API-UO-Cast) · [Deutsch](DE-API-UO-Cast) · [Français](FR-API-UO-Cast) · [Italiano](IT-API-UO-Cast) · [Español](ES-API-UO-Cast) · [繁體中文](ZH-TW-API-UO-Cast) · [日本語](JA-API-UO-Cast) · [한국어](KO-API-UO-Cast)

# UO.Cast

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.Cast(object? arg0);
```

이름으로 주문의 사용을 요청합니다. 정확히 하나의 매개변수: spellName(예: UO.Cast("Heal")). 대상은 별도로 선택됩니다. 마우스로 표시된 십자선을 사용하거나 Cast 전 WaitTargetObject를 통해 선택합니다. 요청을 수락한다고 해서 성공적인 효과가 확인되는 것은 아닙니다.

## 매개변수

- `spellName` - 필수 라인 - "Heal", "Cure", "Greater Heal"과 같이 따옴표로 묶인 주문의 영어 이름입니다. 이름은 인터페이스와 함께 번역되지 않습니다. 사전은 내장된 별칭과 철자 단어도 인식합니다. 문자열 "29"을 포함한 숫자 ID, 대상, 거리, 악명, maxZ 및 대기는 Cast 매개변수가 아닙니다. [모든 이름 및 학교](KO-Spell-Catalog).

## 반환값

int: 1/true — 클라이언트가 요청을 수락했습니다. 0/false - 이름이 인식되지 않거나 요청이 로컬에서 거부됩니다. if UO.Cast("Heal") { ... }라고 쓰거나 1/true와 비교할 수 있습니다. 이는 ID 주문이나 치유/피해의 증거가 아닙니다. 누락되거나 추가된 인수로 인해 오류가 발생합니다. 이 명령은 주문의 조준 및 완료를 기대하지 않습니다.

## 동작

- 단일 형식: UO.Cast(spellName). 두 번째 또는 후속 인수가 없습니다. 대상 검색, 응답 준비, 대기, 삭제는 별도의 명령으로 수행됩니다.
- 수동으로 선택하려면 이전 대기열 CancelWaitTarget을 지우고 Cast을 호출한 다음 십자선으로 원하는 개체를 클릭하세요. Cast 자체는 대기열을 지우지 않습니다. 스크립트가 미리 대기열을 준비했을 수도 있습니다.
- 자동 대상의 경우 먼저 WaitTargetObject(serial/alias)를 호출한 다음 Cast(이름)을 호출합니다. 이 명령을 사용하면 서버의 빠른 조준에 대응할 수 있습니다. 범위가 없는 주문의 경우 답변을 준비하지 마세요.
- 서버는 주문의 가용성, 자원, 유효한 대상, 범위 및 효과를 결정합니다. 긍정적인 결과는 해당 요청이 현지에서 수락되었음을 확인하는 것입니다.
- 서버에 장애가 발생하면 준비된 대기열이 무인 상태로 유지될 수 있습니다. 제한된 대기 또는 로컬 오류가 발생한 후에는 CancelWaitTarget를 제거하세요. 대상과 동시에 다른 스크립트를 실행하지 마십시오.
- 수락된 요청이 TicksSpell를 업데이트합니다. Cast는 HP이 활성화되거나 치유되거나 변경될 때까지 기다리지 않습니다. 카탈로그 ID는 내부 프로토콜을 설명하지만 인수의 이름을 대체하지는 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 치료: 마우스로 대상 선택 - 직접 스크립트

**매개변수와 실행 흐름:**

- 치료는 Cast에 대한 유일한 주장입니다. 실행 후 게임 조준경을 사용하여 캐릭터를 선택하세요. 서버 장애 및 게임 결과를 확인해보세요.

```csharp
UO.CancelWaitTarget();
if (Truth(UO.Cast("Cure")))
{
    UO.Print("Choose the character with the spell cursor");
}
else
{
    UO.Print("Cure request rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 힐링: 자신을 위한 별도의 대상 - 스크립트 기능

**매개변수와 실행 흐름:**

- self — 인수 WaitTargetObject; 치유는 Cast의 유일한 주장입니다. 3000 - 이 예에서는 조준 시간이 3초이며, 치유 완료를 보장하는 것은 아닙니다. 마지막으로 남은 응답과 실패 시 삭제합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelWaitTarget();
    try
    {
        UO.WaitTargetObject("self");
        if (Truth(UO.Cast("Heal")))
        {
            await Delay(3000);
        }
    }
    finally
    {
        UO.CancelWaitTarget();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 선택한 동맹에 대한 전체 기능 - 시나리오 클래스

**매개변수와 실행 흐름:**

- spellName, 대상, cleanupDelayMs - 함수 CastAtObject의 매개변수, 과부하가 아닌 UO.Cast. 내부적으로 Cast는 spellName만 허용합니다. ASC는 문자열 ID을 숫자로 변환합니다. 4000 — 대기열 삭제 지연. true은 치료의 성공이 아니라 요청의 수락을 의미합니다.

## 주문 / 주문

[주문/주문](KO-Spell-Catalog)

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
        var target = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(await CastAtObject("Greater Heal", target, 4000)))
        {
            UO.Print("Request sent; verify healing in the game");
        }

        return null;
    }

    async Task<dynamic> CastAtObject(dynamic spellName, dynamic target, dynamic cleanupDelayMs)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(target <= 0) || !(Truth(UO.Exists(target))))
        {
            return false;
        }

        dynamic accepted = false;
        UO.CancelWaitTarget();
        try
        {
            UO.WaitTargetObject(target);
            accepted = UO.Cast(spellName);
            if (Truth(accepted))
            {
                await Delay(cleanupDelayMs);
            }
        }
        finally
        {
            UO.CancelWaitTarget();
        }

        return accepted;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
