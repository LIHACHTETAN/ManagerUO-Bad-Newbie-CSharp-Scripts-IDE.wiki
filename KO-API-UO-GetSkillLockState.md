[Українська](API-UO-GetSkillLockState) · [Русский](RU-API-UO-GetSkillLockState) · [English](EN-API-UO-GetSkillLockState) · [Deutsch](DE-API-UO-GetSkillLockState) · [Français](FR-API-UO-GetSkillLockState) · [Italiano](IT-API-UO-GetSkillLockState) · [Español](ES-API-UO-GetSkillLockState) · [繁體中文](ZH-TW-API-UO-GetSkillLockState) · [日本語](JA-API-UO-GetSkillLockState) · [한국어](KO-API-UO-GetSkillLockState)

# UO.GetSkillLockState

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.GetSkillLockState(object? arg0);
```

로컬 스킬 체인지 모드를 읽습니다.

## 매개변수

- `SkillName` - 필수 기술: "Mining" 또는 "Animal Lore"와 같은 클라이언트 데이터의 이름 또는 0에서 Skills.Length−1까지의 십진수 색인, 숫자 또는 문자열. 이름의 대/소문자는 중요하지 않으며 후행 공백이 제거되고 _가 공백으로 대체됩니다. 색인이 주제의 ID 또는 1의 색인이 아닙니다. 숫자 문자열은 항상 색인을 의미합니다.

## 반환값

int: 0 - 증가, 1 - 감소, 2 - 차단. true/false가 아닌 모드 코드입니다. 알 수 없는 스킬이나 누락된 문자의 경우 −1가 반환됩니다.

## 동작

- 이미 수신된 데이터를 기반으로 게임 스레드에서 Invoke를 통해 읽기가 수행됩니다. 네트워크 패킷은 전송되지 않습니다. 스킬을 사용하거나 훈련하지 않습니다. 두 개의 요청 - 두 개의 개별 스냅샷.
- 필수 기술: "Mining" 또는 "Animal Lore"와 같은 클라이언트 데이터의 이름 또는 0에서 Skills.Length−1까지의 십진수 색인, 숫자 또는 문자열. 이름의 대/소문자는 중요하지 않으며 후행 공백이 제거되고 _가 공백으로 대체됩니다. 색인이 주제의 ID 또는 1의 색인이 아닙니다. 숫자 문자열은 항상 색인을 의미합니다.
- ExecuteClientApiCompatibility는 명령 분기를 선택합니다. Text는 스킬 선택기를 읽고, Arg는 숫자와 모드를 읽습니다. 변환할 수 없는 인수는 변환 오류로 인해 호출이 실패할 수 있습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 읽기 및 출력 - 직접 스크립트

**매개변수와 실행 흐름:**

- 이 예에서는 선택기와 녹음 시 모드가 명시적으로 지정됩니다. 첫 번째 줄에서는 이름으로 스킬을 선택하거나 숫자로 특성을 선택합니다. Print 결과만 표시됩니다.

```csharp
var selector = "Mining";
var mode = UO.GetSkillLockState(selector);
UO.Print(Convert.ToString(mode));
```

### 2. 조건 또는 비교에 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 임계값 95.1 및 모드 0/1/2가 예로 제공됩니다. −1는 모드 변경 전 확인됩니다. 쓴 후에는 로컬 복사본만 읽혀집니다. 서버가 응답할 때까지 기다리지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var mode = UO.GetSkillLockState("Mining");
    if (Truth(mode == 2))
    {
        UO.Print("Locked");
    }
    else
    {
        if (Truth(mode == -1))
        {
            UO.Print("Unknown selector");
        }
        else
        {
            UO.Print("Mode: " + Convert.ToString(mode));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 모든 도우미 코드는 Main 아래에 제공됩니다. 셀렉터는 스킬/특성을 선택하고, 모드는 녹화 모드를 설정합니다. ReadValue/ReadMode 원래 번호를 반환합니다. ApplyMode는 인수를 확인하고 작업을 수행하며 값을 반환하지 않습니다. 읽기 예시에서 UO.Wait(1000)는 두 장의 그림을 분리합니다.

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
        var before = ReadMode("Mining");
        await Delay(1000);
        var after = ReadMode("Mining");
        UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
        return null;
    }

    dynamic ReadMode(dynamic selector)
    {
        return UO.GetSkillLockState(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
