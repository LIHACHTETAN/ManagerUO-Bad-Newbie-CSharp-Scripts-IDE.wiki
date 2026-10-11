[Українська](API-UO-IsActiveSpellAbility) · [Русский](RU-API-UO-IsActiveSpellAbility) · [English](EN-API-UO-IsActiveSpellAbility) · [Deutsch](DE-API-UO-IsActiveSpellAbility) · [Français](FR-API-UO-IsActiveSpellAbility) · [Italiano](IT-API-UO-IsActiveSpellAbility) · [Español](ES-API-UO-IsActiveSpellAbility) · [繁體中文](ZH-TW-API-UO-IsActiveSpellAbility) · [日本語](JA-API-UO-IsActiveSpellAbility) · [한국어](KO-API-UO-IsActiveSpellAbility)

# UO.IsActiveSpellAbility

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.IsActiveSpellAbility(object? arg0);
```

서버가 선택한 능력/주문의 활성 상태를 보고했는지 확인합니다. 채널링 능력을 다시 활성화하기 전에 유용합니다. 아무 것도 켜지지 않으며, 대상을 시전하거나 선택하지도 않습니다.

## 매개변수

- `SpellName` - 유일한 필수 매개변수: 철자 카탈로그의 영어 이름 또는 전체 ID. 예를 들어, "Confidence"와 402는 동일한 Bushido 주문을 나타냅니다. 대소문자는 중요하지 않습니다. 이름의 밑줄은 공백으로 대체됩니다. 수직선도 인식됩니다. ID 캐릭터, type 아이템, 스킬번호를 넘기지 마세요.

## 반환값

int: 1 - 서버가 이 ID의 활성 상태를 보고했습니다. 0 - 현재는 그러한 활성 상태가 없습니다. C#에서 숫자 결과를 확인합니다: if (UO.IsActiveSpellAbility(402) != 0) { ... }. 이는 마지막 시전 횟수, 시간, 결과가 아닌 논리적 기호입니다. 알 수 없는 이름, ID 외부 1…65535 및 결과 상태도 0를 제공하지 않습니다.

## 동작

- 목록은 서버 패키지 0xBF/0x25를 업데이트합니다. 활성화하면 ID가 추가되고, 비활성화하면 제거됩니다. 그래픽 창이나 화면의 맞춤법 버튼 없이 작동합니다. 창을 닫으면 상태가 저장됩니다. 연결을 끊으면 연결이 지워집니다. 0라고 대답한다고 해서 캐릭터가 주문을 시전할 수 없다는 것을 증명하는 것은 아닙니다. 서버는 이 상태를 보내야 합니다. 이는 모든 버프에 대한 보편적인 검사가 아닙니다. 즉시 치유/귀환의 경우 이러한 예시는 시전 성공을 확인하지 않습니다. 주문의 지속 시간, 남은 마나, 가용성 및 성공 여부는 이 명령에 의해 결정되지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. ID를 사용하여 상태 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 402 - ID 자신감. 활성 변수에는 1 또는 0가 포함됩니다. 여기서 true은 1와 동일합니다. 메시지는 캐스트 시도의 결과가 아니라 수신된 상태를 설명합니다.

```csharp
var active = UO.IsActiveSpellAbility(402);
if (Truth(Truth(active) == true))
{
    UO.Print("Confidence is active");
}
else
{
    UO.Print("No active Confidence state received");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 액티브 능력을 반복하지 마십시오 - 스크립트 기능

**매개변수와 실행 흐름:**

- "신뢰" - 동일 ID 402. Cast 이름만 허용됩니다. 활성 상태가 없으면 요청이 한 번 전송됩니다. 서버에서의 성공을 보장하지는 않습니다. 빠른 루프에서 이 코드 조각을 실행하지 마세요. 서버 응답이 지연될 수 있습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsActiveSpellAbility("Confidence") == 0))
    {
        UO.Cast("Confidence");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 제한이 있는 승인 대기 중 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 철자 - 이름 또는 ID; 예상 — true 켜기, false 끄기; timeoutMs — 대기 제한(밀리초). Main은 25ms마다 확인하여 500ms까지 기다리며 아무것도 전송하지 않습니다. 이 함수는 일치하는 항목이 있으면 true를 반환하고, 그렇지 않으면 false를 반환합니다. 이는 지방정부의 제한된 기대일 뿐, 변경 이유를 입증하는 것은 아닙니다. 스크립트가 일시 중지되거나 로드 중인 경우 실제 시간이 늘어날 수 있습니다.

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
        if (Truth(WaitAbilityState("Confidence", true, 500)))
        {
            UO.Print("Active state received");
        }
        else
        {
            UO.Print("No active state before timeout");
        }

        return null;
    }

    dynamic WaitAbilityState(dynamic spell, dynamic expected, dynamic timeoutMs)
    {
        var elapsed = 0;
        while (Truth(elapsed < timeoutMs))
        {
            if (Truth((UO.IsActiveSpellAbility(spell) == 1) == expected))
            {
                return true;
            }

            UO.Wait(25);
            elapsed = elapsed + 25;
        }

        return Truth((UO.IsActiveSpellAbility(spell) == 1) == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
