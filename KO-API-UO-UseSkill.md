[Українська](API-UO-UseSkill) · [Русский](RU-API-UO-UseSkill) · [English](EN-API-UO-UseSkill) · [Deutsch](DE-API-UO-UseSkill) · [Français](FR-API-UO-UseSkill) · [Italiano](IT-API-UO-UseSkill) · [Español](ES-API-UO-UseSkill) · [繁體中文](ZH-TW-API-UO-UseSkill) · [日本語](JA-API-UO-UseSkill) · [한국어](KO-API-UO-UseSkill)

# UO.UseSkill

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.UseSkill(object? arg0);
```

서버에 이름으로 스킬을 사용하도록 요청합니다. 정확히 하나의 매개변수: skillName. UO.UseSkill("Hiding")는 자신의 캐릭터를 숨기려고 합니다. 스킬에 타겟이 필요한 경우 게임 조준경으로 선택하거나 별도의 명령 WaitTargetObject로 미리 선택하세요.

## 매개변수

- `skillName` - 필수 문자열 - "Hiding", "Anatomy" 또는 "Meditation"과 같은 스킬의 정확한 영어 이름입니다. 대소문자는 중요하지 않습니다. 공백과 밑줄은 자동으로 수정되지 않습니다. 스킬번호, serial, self, 거리, 악명, maxZ 및 대기는 여기에 전송되지 않습니다. [모든 이름](KO-Skill-Catalog).

## 반환값

int: 1/true — 클라이언트가 요청을 수락했습니다. 0/false - 이름을 알 수 없거나 로컬 오류가 발생했습니다. 이것은 스킬 성공, 스킬 성장, 스텔스의 징후가 아닙니다. 은밀하게 읽으려면 Hidden()를 읽어보세요. if UO.UseSkill("Hiding") { ... }라고 쓰거나 1/true와 비교할 수 있습니다. 누락되거나 추가된 인수는 호출 오류입니다.

## 동작

- 단일 형식: UO.UseSkill(skillName). 두 번째 또는 후속 매개변수는 없습니다. 검색, 대상 및 대기는 다른 명령으로 수행됩니다.
- 숨기기와 명상에는 다른 개체를 선택할 필요가 없습니다. 그들을 위해 WaitTargetObject를 준비하지 마십시오. 남은 폭발은 다음 외부인의 시야에 반응할 수 있습니다.
- 해부학은 범위를 사용합니다. UseSkill("Anatomy")를 호출하고 마우스로 캐릭터를 선택합니다. 자동으로 응답하려면 먼저 WaitTargetObject를 실행한 다음 UseSkill를 실행하세요. 이렇게 하면 서버의 빠른 응답을 놓치지 않을 수 있습니다.
- UseSkill는 대상 대기열을 생성하거나 지우지 않습니다. 응답을 준비했다면 실패/시간 초과 시 CancelWaitTarget를 지우세요. 동시에 다른 관찰 시나리오를 실행하지 마십시오.
- 중독, 도발 등 다단계 스킬은 별도의 추가 타겟/도구 처리가 필요합니다. 미리 선택된 하나의 개체는 어떤 스킬도 완료하지 않습니다.
- 사전에 나온 이름은 도구 없이 사용하는 것을 보장하지 않습니다. 채굴에는 도구가 필요합니다. 주문은 Cast에 의해 시전됩니다. 규칙과 성공은 서버에 의해 결정됩니다.
- 수락된 요청이 TicksSkill를 업데이트합니다. 팀은 스텔스, 효과, 스킬 증가 또는 대기열 소비를 기대하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 숨기기를 통해 숨기기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 숨는 것이 유일한 주장입니다. UO.Wait(1000) 응답할 시간을 줍니다. Hidden는 수신된 플래그를 읽습니다. UseSkill에서 1로 돌아왔다고 해서 탈출했다는 의미는 아닙니다.

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(UO.Hidden()))
{
    return null;
}
if (!(Truth(UO.UseSkill("Hiding"))))
{
    UO.Print("Hiding request rejected");
    return null;
}
await Delay(1000);
if (Truth(UO.Hidden()))
{
    UO.Print("Character is hidden");
}
else
{
    UO.Print("Not hidden yet; check the game journal");
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 별도로 준비된 타겟을 이용한 해부학 - 스크립트 기능

**매개변수와 실행 흐름:**

- 해부학이 유일한 매개변수입니다 UseSkill; mobile는 WaitTargetObject을 의미합니다. ASC는 16진수 문자열 GetSerial을 범위 확인을 위한 숫자로 변환합니다. 1500 — 예시에서는 대기 시간이 밀리초입니다. 마지막으로 남은 대기열을 지웁니다. 게임에서 해부학 결과를 확인하세요.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var mobile = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(mobile <= 0) || Truth(mobile >= 0x40000000) || !(Truth(UO.Exists(mobile))))
    {
        return null;
    }

    UO.CancelWaitTarget();
    try
    {
        UO.WaitTargetObject(mobile);
        if (Truth(UO.UseSkill("Anatomy")))
        {
            await Delay(1500);
        }
    }
    finally
    {
        UO.CancelWaitTarget();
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

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 명상과 마나 관찰 - 스크립트 수업

**매개변수와 실행 흐름:**

- 명상은 목적 없이 호출됩니다. 이전 마나를 저장하기 전, 2000가 관찰 기간입니다. 마나 증가에는 다른 이유가 있을 수 있습니다. 이것은 명상의 증거도 아니고 회복 속도가 고정되어 있다는 약속도 아닙니다.

## 기술

[스킬](KO-Skill-Catalog)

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
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return null;
        }

        var before = UO.Mana();
        if (!(Truth(UO.UseSkill("Meditation"))))
        {
            UO.Print("Meditation request rejected");
            return null;
        }

        await Delay(2000);
        if (Truth(UO.Mana() > before))
        {
            UO.Print("Mana increased");
        }
        else
        {
            UO.Print("No mana increase observed yet");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
