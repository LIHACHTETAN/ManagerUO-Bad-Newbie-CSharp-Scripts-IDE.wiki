[Українська](API-UO-SkillVal) · [Русский](RU-API-UO-SkillVal) · [English](EN-API-UO-SkillVal) · [Deutsch](DE-API-UO-SkillVal) · [Français](FR-API-UO-SkillVal) · [Italiano](IT-API-UO-SkillVal) · [Español](ES-API-UO-SkillVal) · [繁體中文](ZH-TW-API-UO-SkillVal) · [日本語](JA-API-UO-SkillVal) · [한국어](KO-API-UO-SkillVal)

# UO.SkillVal

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.SkillVal(object? arg0);
int UO.SkillVal(object? arg0, object? arg1);
```

스킬이나 모드/성장의 레거시 가치를 읽습니다.

## 매개변수

- `variant` - 선택 사항 int: 0 - 유효 값(기본값), 1 - 기본 값, 2 - 런타임에서 이 스킬을 처음 읽을 때 기본 값 증가, 3 - 차단 모드.
- `skillName` — 런타임 사전 skillNameToSkillId의 이름(예: "Mining") 대소문자는 중요하지 않지만 공백은 잘리지 않으며 _는 대체되지 않습니다. 이 레거시 함수의 숫자 텍스트는 색인이 아닙니다. 알 수 없는 이름은 메시지를 표시하고 0를 제공합니다.
- `skill` — 런타임 사전 skillNameToSkillId의 이름(예: "Mining") 대소문자는 중요하지 않지만 공백은 잘리지 않으며 _는 대체되지 않습니다. 이 레거시 함수의 숫자 텍스트는 색인이 아닙니다. 알 수 없는 이름은 메시지를 표시하고 0를 제공합니다.

## 반환값

int: 옵션 0/1/2 - 스킬 포인트의 10분의 1 (951 = 95.1); 옵션 3 - 모드 0/1/2 또는 -1 플레이어/스킬이 없는 경우. 알 수 없는 이름/변종은 0를 제공합니다. Player가 없고 base=0인 경우를 포함하여 base가 저장된 기본 런타임보다 낮을 경우 옵션 2은 음수가 될 수 있습니다. 이것은 bool이 아닙니다.

## 동작

- 변형을 선택하기 전에 SkillBaseVal를 취하고, 스킬을 처음 읽는 경우 기준선이 저장됩니다. 따라서 변종=0/1/3을 읽어도 미래 성장 변종=2의 출발점이 설정됩니다.
- 잘못된 변형은 메시지를 표시하고 0을 제공하지만 기준선이 이미 생성되었을 수 있습니다. GetSkillValue/GetSkillCurrentValue 값은 double 안경으로 측정되며 척도가 다릅니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 스킬이나 모드/성장의 레거시 가치를 읽습니다.

```csharp
UO.Print(UO.SkillVal("Mining"));
UO.Print(UO.SkillVal("Mining", 1));
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 변형을 선택하기 전에 SkillBaseVal를 취하고, 스킬을 처음 읽는 경우 기준선이 저장됩니다. 따라서 변종=0/1/3을 읽어도 미래 성장 변종=2의 출발점이 설정됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var baseline = UO.SkillVal("Mining", 2);
    UO.Wait(1000);
    UO.Print(UO.SkillVal("Mining", 2) - baseline);
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 잘못된 변형은 메시지를 표시하고 0을 제공하지만 기준선이 이미 생성되었을 수 있습니다. GetSkillValue/GetSkillCurrentValue 값은 double 안경으로 측정되며 척도가 다릅니다.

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
        var lockMode = UO.SkillVal("Mining", 3);
        if (Truth(lockMode == 2))
        {
            UO.Print("Skill locked");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
