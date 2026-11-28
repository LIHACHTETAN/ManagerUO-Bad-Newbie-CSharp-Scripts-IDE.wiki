[Українська](UO-Topic-skills) · [Русский](RU-UO-Topic-skills) · [English](EN-UO-Topic-skills) · [Deutsch](DE-UO-Topic-skills) · [Français](FR-UO-Topic-skills) · [Italiano](IT-UO-Topic-skills) · [Español](ES-UO-Topic-skills) · [繁體中文](ZH-TW-UO-Topic-skills) · [日本語](JA-UO-Topic-skills) · [한국어](KO-UO-Topic-skills)

# 기술

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

스킬 적용, 값 읽기 및 스킬 잠금 관리. 스킬의 이름과 작업의 가용성은 클라이언트/서버에서 지원하는 데이터에 따라 다릅니다.

## 기술: 정확한 이름과 숫자

[전체 카탈로그 및 예시 열기](KO-Skill-Catalog)

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| UseSkill | [UO.UseSkill](KO-UO-Topic-skills#uo-useskill) |
| Skill Value | [UO.GetSkillValue](KO-UO-Topic-skills#uo-getskillvalue) · [UO.SkillVal](KO-UO-Topic-skills#uo-skillval) |
| Skill Current Value | [UO.GetSkillCurrentValue](KO-UO-Topic-skills#uo-getskillcurrentvalue) |
| Skill Cap | [UO.GetSkillCap](KO-UO-Topic-skills#uo-getskillcap) |
| Skill Locks | [UO.GetSkillLockState](KO-UO-Topic-skills#uo-getskilllockstate) · [UO.SetSkillLockState](KO-UO-Topic-skills#uo-setskilllockstate) |
| Tracking | [UO.Track](KO-UO-Topic-skills#uo-track) |
| Snooping | [UO.Snoop](KO-UO-Topic-skills#uo-snoop) |
| Stealth | [UO.StealthCnt](KO-UO-Topic-skills#uo-stealthcnt) · [UO.UseSkill](KO-UO-Topic-skills#uo-useskill) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 기술

[UO.UseSkill](KO-UO-Topic-skills#uo-useskill) · [UO.GetSkillCap](KO-UO-Topic-skills#uo-getskillcap) · [UO.GetSkillCurrentValue](KO-UO-Topic-skills#uo-getskillcurrentvalue) · [UO.GetSkillValue](KO-UO-Topic-skills#uo-getskillvalue) · [UO.GetSkillLockState](KO-UO-Topic-skills#uo-getskilllockstate) · [UO.SetSkillLockState](KO-UO-Topic-skills#uo-setskilllockstate) · [UO.SkillLockState](KO-UO-Topic-skills#uo-skilllockstate) · [UO.SkillVal](KO-UO-Topic-skills#uo-skillval) · [UO.Track](KO-UO-Topic-skills#uo-track) · [UO.Snoop](KO-UO-Topic-skills#uo-snoop) · [UO.StealthCnt](KO-UO-Topic-skills#uo-stealthcnt) · [UO.TicksSkill](KO-UO-Topic-skills#uo-ticksskill)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.UseSkill

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-skills#uo-useskill)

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

### UO.GetSkillValue

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-skills#uo-getskillvalue)

```csharp
var selector = "Mining";
var value = UO.GetSkillValue(selector);
UO.Print(Convert.ToString(value));
```

## 전체 명령 참조

---

<a name="uo-getskillcap"></a>
## UO.GetSkillCap

[Українська](UO-Topic-skills#uo-getskillcap) · [Русский](RU-UO-Topic-skills#uo-getskillcap) · [English](EN-UO-Topic-skills#uo-getskillcap) · [Deutsch](DE-UO-Topic-skills#uo-getskillcap) · [Français](FR-UO-Topic-skills#uo-getskillcap) · [Italiano](IT-UO-Topic-skills#uo-getskillcap) · [Español](ES-UO-Topic-skills#uo-getskillcap) · [繁體中文](ZH-TW-UO-Topic-skills#uo-getskillcap) · [日本語](JA-UO-Topic-skills#uo-getskillcap) · [한국어](KO-UO-Topic-skills#uo-getskillcap)

<a name="uo-getskillcap-c-시그니처"></a>
### C# 시그니처

```csharp
double UO.GetSkillCap(object? skillName);
```

서버로부터 받은 스킬 리미트를 읽어옵니다.

<a name="uo-getskillcap-매개변수"></a>
### 매개변수

- `skillName` - 필수 기술: "Mining" 또는 "Animal Lore"와 같은 클라이언트 데이터의 이름 또는 0에서 Skills.Length−1까지의 십진수 색인, 숫자 또는 문자열. 이름의 대/소문자는 중요하지 않으며 후행 공백이 제거되고 _가 공백으로 대체됩니다. 색인이 주제의 ID 또는 1의 색인이 아닙니다. 숫자 문자열은 항상 색인을 의미합니다.

<a name="uo-getskillcap-반환값"></a>
### 반환값

double (Double) - 스킬 포인트가 0,1 단위로 증가합니다. 예를 들어 951가 아닌 95,1입니다. CapFixed 필드는 10에 의해 직접 Double로 나누어집니다. 0는 스킬이 없거나 캐릭터/스킬이 없음을 의미합니다. 결과는 bool가 아닙니다. 레거시 SkillVal/BaseVal는 규모가 다릅니다. 이러한 계열을 혼합하지 마십시오.

<a name="uo-getskillcap-동작"></a>
### 동작

- 이미 수신된 데이터를 기반으로 게임 스레드에서 Invoke를 통해 읽기가 수행됩니다. 네트워크 패킷은 전송되지 않습니다. 스킬을 사용하거나 훈련하지 않습니다. 두 개의 요청 - 두 개의 개별 스냅샷.
- 필수 기술: "Mining" 또는 "Animal Lore"와 같은 클라이언트 데이터의 이름 또는 0에서 Skills.Length−1까지의 십진수 색인, 숫자 또는 문자열. 이름의 대/소문자는 중요하지 않으며 후행 공백이 제거되고 _가 공백으로 대체됩니다. 색인이 주제의 ID 또는 1의 색인이 아닙니다. 숫자 문자열은 항상 색인을 의미합니다.
- ExecuteClientApiCompatibility는 명령 분기를 선택합니다. Text는 스킬 선택기를 읽고, Arg는 숫자와 모드를 읽습니다. 변환할 수 없는 인수는 변환 오류로 인해 호출이 실패할 수 있습니다.

<a name="uo-getskillcap-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getskillcap-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetSkillCap("Mining");
UO.Print("GetSkillCap: " + Convert.ToString(result));
```

<a name="uo-getskillcap-1-읽기-및-출력---직접-스크립트"></a>
#### 1. 읽기 및 출력 - 직접 스크립트

**매개변수와 실행 흐름:**

- 이 예에서는 선택기와 녹음 시 모드가 명시적으로 지정됩니다. 첫 번째 줄에서는 이름으로 스킬을 선택하거나 숫자로 특성을 선택합니다. Print 결과만 표시됩니다.

```csharp
var selector = "Mining";
var value = UO.GetSkillCap(selector);
UO.Print(Convert.ToString(value));
```

<a name="uo-getskillcap-2-조건-또는-비교에-적용---스크립트-기능"></a>
#### 2. 조건 또는 비교에 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 임계값 95.1 및 모드 0/1/2가 예로 제공됩니다. −1는 모드 변경 전 확인됩니다. 쓴 후에는 로컬 복사본만 읽혀집니다. 서버가 응답할 때까지 기다리지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetSkillLockState("Mining") >= 0))
    {
        var value = UO.GetSkillCap("Mining");
        if (Truth(value >= 95.1))
        {
            UO.Print("Value >= 95.1: " + Convert.ToString(value));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getskillcap-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 모든 도우미 코드는 Main 아래에 제공됩니다. 셀렉터는 스킬/특성을 선택하고, 모드는 녹화 모드를 설정합니다. ReadValue/ReadMode 원래 번호를 반환합니다. ApplyMode는 인수를 확인하고 작업을 수행하며 값을 반환하지 않습니다. 읽기 예시에서 UO.Wait(1000)는 두 장의 그림을 분리합니다.

<a name="uo-getskillcap-기술"></a>
### 기술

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
        var before = ReadValue("Animal_Lore");
        await Delay(1000);
        var after = ReadValue("Animal Lore");
        UO.Print(Convert.ToString(after - before));
        return null;
    }

    dynamic ReadValue(dynamic selector)
    {
        return UO.GetSkillCap(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getskillcap-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getskillcap-uogetskillcapskillname--uogetskillcapany"></a>
#### `UO.GetSkillCap(skillName)` — `UO.GetSkillCap(Any)`

**매개변수:** `skillName` (Any)

**결과:** `double` / `Decimal`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-4#helper-41bd3a14bc8cc243).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](KO-Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), false, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getskillcap": return new InjectionValue(bridge.GetSkillValue(Text(0), false, true));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getskillcurrentvalue"></a>
## UO.GetSkillCurrentValue

[Українська](UO-Topic-skills#uo-getskillcurrentvalue) · [Русский](RU-UO-Topic-skills#uo-getskillcurrentvalue) · [English](EN-UO-Topic-skills#uo-getskillcurrentvalue) · [Deutsch](DE-UO-Topic-skills#uo-getskillcurrentvalue) · [Français](FR-UO-Topic-skills#uo-getskillcurrentvalue) · [Italiano](IT-UO-Topic-skills#uo-getskillcurrentvalue) · [Español](ES-UO-Topic-skills#uo-getskillcurrentvalue) · [繁體中文](ZH-TW-UO-Topic-skills#uo-getskillcurrentvalue) · [日本語](JA-UO-Topic-skills#uo-getskillcurrentvalue) · [한국어](KO-UO-Topic-skills#uo-getskillcurrentvalue)

<a name="uo-getskillcurrentvalue-c-시그니처"></a>
### C# 시그니처

```csharp
double UO.GetSkillCurrentValue(object? skillName);
```

수식어가 포함된 스킬의 유효 값을 읽습니다.

<a name="uo-getskillcurrentvalue-매개변수"></a>
### 매개변수

- `skillName` - 필수 기술: "Mining" 또는 "Animal Lore"와 같은 클라이언트 데이터의 이름 또는 0에서 Skills.Length−1까지의 십진수 색인, 숫자 또는 문자열. 이름의 대/소문자는 중요하지 않으며 후행 공백이 제거되고 _가 공백으로 대체됩니다. 색인이 주제의 ID 또는 1의 색인이 아닙니다. 숫자 문자열은 항상 색인을 의미합니다.

<a name="uo-getskillcurrentvalue-반환값"></a>
### 반환값

double (Double) - 스킬 포인트가 0,1 단위로 증가합니다. 예를 들어 951가 아닌 95,1입니다. ValueFixed 필드는 10에 의해 직접 Double로 나누어집니다. 0는 스킬이 없거나 캐릭터/스킬이 없음을 의미합니다. 결과는 bool가 아닙니다. 레거시 SkillVal/BaseVal는 규모가 다릅니다. 이러한 계열을 혼합하지 마십시오.

<a name="uo-getskillcurrentvalue-동작"></a>
### 동작

- 이미 수신된 데이터를 기반으로 게임 스레드에서 Invoke를 통해 읽기가 수행됩니다. 네트워크 패킷은 전송되지 않습니다. 스킬을 사용하거나 훈련하지 않습니다. 두 개의 요청 - 두 개의 개별 스냅샷.
- 필수 기술: "Mining" 또는 "Animal Lore"와 같은 클라이언트 데이터의 이름 또는 0에서 Skills.Length−1까지의 십진수 색인, 숫자 또는 문자열. 이름의 대/소문자는 중요하지 않으며 후행 공백이 제거되고 _가 공백으로 대체됩니다. 색인이 주제의 ID 또는 1의 색인이 아닙니다. 숫자 문자열은 항상 색인을 의미합니다.
- ExecuteClientApiCompatibility는 명령 분기를 선택합니다. Text는 스킬 선택기를 읽고, Arg는 숫자와 모드를 읽습니다. 변환할 수 없는 인수는 변환 오류로 인해 호출이 실패할 수 있습니다.

<a name="uo-getskillcurrentvalue-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getskillcurrentvalue-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetSkillCurrentValue("Mining");
UO.Print("GetSkillCurrentValue: " + Convert.ToString(result));
```

<a name="uo-getskillcurrentvalue-1-읽기-및-출력---직접-스크립트"></a>
#### 1. 읽기 및 출력 - 직접 스크립트

**매개변수와 실행 흐름:**

- 이 예에서는 선택기와 녹음 시 모드가 명시적으로 지정됩니다. 첫 번째 줄에서는 이름으로 스킬을 선택하거나 숫자로 특성을 선택합니다. Print 결과만 표시됩니다.

```csharp
var selector = "Mining";
var value = UO.GetSkillCurrentValue(selector);
UO.Print(Convert.ToString(value));
```

<a name="uo-getskillcurrentvalue-2-조건-또는-비교에-적용---스크립트-기능"></a>
#### 2. 조건 또는 비교에 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 임계값 95.1 및 모드 0/1/2가 예로 제공됩니다. −1는 모드 변경 전 확인됩니다. 쓴 후에는 로컬 복사본만 읽혀집니다. 서버가 응답할 때까지 기다리지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetSkillLockState("Mining") >= 0))
    {
        var value = UO.GetSkillCurrentValue("Mining");
        if (Truth(value >= 95.1))
        {
            UO.Print("Value >= 95.1: " + Convert.ToString(value));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getskillcurrentvalue-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 모든 도우미 코드는 Main 아래에 제공됩니다. 셀렉터는 스킬/특성을 선택하고, 모드는 녹화 모드를 설정합니다. ReadValue/ReadMode 원래 번호를 반환합니다. ApplyMode는 인수를 확인하고 작업을 수행하며 값을 반환하지 않습니다. 읽기 예시에서 UO.Wait(1000)는 두 장의 그림을 분리합니다.

<a name="uo-getskillcurrentvalue-기술"></a>
### 기술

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
        var before = ReadValue("Animal_Lore");
        await Delay(1000);
        var after = ReadValue("Animal Lore");
        UO.Print(Convert.ToString(after - before));
        return null;
    }

    dynamic ReadValue(dynamic selector)
    {
        return UO.GetSkillCurrentValue(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getskillcurrentvalue-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getskillcurrentvalue-uogetskillcurrentvalueskillname--uogetskillcurrentvalueany"></a>
#### `UO.GetSkillCurrentValue(skillName)` — `UO.GetSkillCurrentValue(Any)`

**매개변수:** `skillName` (Any)

**결과:** `double` / `Decimal`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-1#helper-1cc8aa1bae70065b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](KO-Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), true, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getskillcurrentvalue": return new InjectionValue(bridge.GetSkillValue(Text(0), true, false));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getskilllockstate"></a>
## UO.GetSkillLockState

[Українська](UO-Topic-skills#uo-getskilllockstate) · [Русский](RU-UO-Topic-skills#uo-getskilllockstate) · [English](EN-UO-Topic-skills#uo-getskilllockstate) · [Deutsch](DE-UO-Topic-skills#uo-getskilllockstate) · [Français](FR-UO-Topic-skills#uo-getskilllockstate) · [Italiano](IT-UO-Topic-skills#uo-getskilllockstate) · [Español](ES-UO-Topic-skills#uo-getskilllockstate) · [繁體中文](ZH-TW-UO-Topic-skills#uo-getskilllockstate) · [日本語](JA-UO-Topic-skills#uo-getskilllockstate) · [한국어](KO-UO-Topic-skills#uo-getskilllockstate)

<a name="uo-getskilllockstate-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetSkillLockState(object? skillName);
```

로컬 스킬 체인지 모드를 읽습니다.

<a name="uo-getskilllockstate-매개변수"></a>
### 매개변수

- `skillName` - 필수 기술: "Mining" 또는 "Animal Lore"와 같은 클라이언트 데이터의 이름 또는 0에서 Skills.Length−1까지의 십진수 색인, 숫자 또는 문자열. 이름의 대/소문자는 중요하지 않으며 후행 공백이 제거되고 _가 공백으로 대체됩니다. 색인이 주제의 ID 또는 1의 색인이 아닙니다. 숫자 문자열은 항상 색인을 의미합니다.

<a name="uo-getskilllockstate-반환값"></a>
### 반환값

int: 0 - 증가, 1 - 감소, 2 - 차단. true/false가 아닌 모드 코드입니다. 알 수 없는 스킬이나 누락된 문자의 경우 −1가 반환됩니다.

<a name="uo-getskilllockstate-동작"></a>
### 동작

- 이미 수신된 데이터를 기반으로 게임 스레드에서 Invoke를 통해 읽기가 수행됩니다. 네트워크 패킷은 전송되지 않습니다. 스킬을 사용하거나 훈련하지 않습니다. 두 개의 요청 - 두 개의 개별 스냅샷.
- 필수 기술: "Mining" 또는 "Animal Lore"와 같은 클라이언트 데이터의 이름 또는 0에서 Skills.Length−1까지의 십진수 색인, 숫자 또는 문자열. 이름의 대/소문자는 중요하지 않으며 후행 공백이 제거되고 _가 공백으로 대체됩니다. 색인이 주제의 ID 또는 1의 색인이 아닙니다. 숫자 문자열은 항상 색인을 의미합니다.
- ExecuteClientApiCompatibility는 명령 분기를 선택합니다. Text는 스킬 선택기를 읽고, Arg는 숫자와 모드를 읽습니다. 변환할 수 없는 인수는 변환 오류로 인해 호출이 실패할 수 있습니다.

<a name="uo-getskilllockstate-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getskilllockstate-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetSkillLockState("Mining");
UO.Print("GetSkillLockState: " + Convert.ToString(result));
```

<a name="uo-getskilllockstate-1-읽기-및-출력---직접-스크립트"></a>
#### 1. 읽기 및 출력 - 직접 스크립트

**매개변수와 실행 흐름:**

- 이 예에서는 선택기와 녹음 시 모드가 명시적으로 지정됩니다. 첫 번째 줄에서는 이름으로 스킬을 선택하거나 숫자로 특성을 선택합니다. Print 결과만 표시됩니다.

```csharp
var selector = "Mining";
var mode = UO.GetSkillLockState(selector);
UO.Print(Convert.ToString(mode));
```

<a name="uo-getskilllockstate-2-조건-또는-비교에-적용---스크립트-기능"></a>
#### 2. 조건 또는 비교에 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 임계값 95.1 및 모드 0/1/2가 예로 제공됩니다. −1는 모드 변경 전 확인됩니다. 쓴 후에는 로컬 복사본만 읽혀집니다. 서버가 응답할 때까지 기다리지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-getskilllockstate-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 모든 도우미 코드는 Main 아래에 제공됩니다. 셀렉터는 스킬/특성을 선택하고, 모드는 녹화 모드를 설정합니다. ReadValue/ReadMode 원래 번호를 반환합니다. ApplyMode는 인수를 확인하고 작업을 수행하며 값을 반환하지 않습니다. 읽기 예시에서 UO.Wait(1000)는 두 장의 그림을 분리합니다.

<a name="uo-getskilllockstate-기술"></a>
### 기술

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getskilllockstate-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getskilllockstate-uogetskilllockstateskillname--uogetskilllockstateany"></a>
#### `UO.GetSkillLockState(skillName)` — `UO.GetSkillLockState(Any)`

**매개변수:** `skillName` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-E#helper-e84fb89f2c16a4fe).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillLockState`](KO-Runtime-Helpers-B#helper-b47b0bdf8849fe10): `bridge.GetSkillLockState(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getskilllockstate": return new InjectionValue(bridge.GetSkillLockState(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getskillvalue"></a>
## UO.GetSkillValue

[Українська](UO-Topic-skills#uo-getskillvalue) · [Русский](RU-UO-Topic-skills#uo-getskillvalue) · [English](EN-UO-Topic-skills#uo-getskillvalue) · [Deutsch](DE-UO-Topic-skills#uo-getskillvalue) · [Français](FR-UO-Topic-skills#uo-getskillvalue) · [Italiano](IT-UO-Topic-skills#uo-getskillvalue) · [Español](ES-UO-Topic-skills#uo-getskillvalue) · [繁體中文](ZH-TW-UO-Topic-skills#uo-getskillvalue) · [日本語](JA-UO-Topic-skills#uo-getskillvalue) · [한국어](KO-UO-Topic-skills#uo-getskillvalue)

<a name="uo-getskillvalue-c-시그니처"></a>
### C# 시그니처

```csharp
double UO.GetSkillValue(object? skillName);
```

수식어 없이 스킬의 기본 값을 읽습니다.

<a name="uo-getskillvalue-매개변수"></a>
### 매개변수

- `skillName` - 필수 기술: "Mining" 또는 "Animal Lore"와 같은 클라이언트 데이터의 이름 또는 0에서 Skills.Length−1까지의 십진수 색인, 숫자 또는 문자열. 이름의 대/소문자는 중요하지 않으며 후행 공백이 제거되고 _가 공백으로 대체됩니다. 색인이 주제의 ID 또는 1의 색인이 아닙니다. 숫자 문자열은 항상 색인을 의미합니다.

<a name="uo-getskillvalue-반환값"></a>
### 반환값

double (Double) - 스킬 포인트가 0,1 단위로 증가합니다. 예를 들어 951가 아닌 95,1입니다. BaseFixed 필드는 10에 의해 직접 Double로 나누어집니다. 0는 스킬이 없거나 캐릭터/스킬이 없음을 의미합니다. 결과는 bool가 아닙니다. 레거시 SkillVal/BaseVal는 규모가 다릅니다. 이러한 계열을 혼합하지 마십시오.

<a name="uo-getskillvalue-동작"></a>
### 동작

- 이미 수신된 데이터를 기반으로 게임 스레드에서 Invoke를 통해 읽기가 수행됩니다. 네트워크 패킷은 전송되지 않습니다. 스킬을 사용하거나 훈련하지 않습니다. 두 개의 요청 - 두 개의 개별 스냅샷.
- 필수 기술: "Mining" 또는 "Animal Lore"와 같은 클라이언트 데이터의 이름 또는 0에서 Skills.Length−1까지의 십진수 색인, 숫자 또는 문자열. 이름의 대/소문자는 중요하지 않으며 후행 공백이 제거되고 _가 공백으로 대체됩니다. 색인이 주제의 ID 또는 1의 색인이 아닙니다. 숫자 문자열은 항상 색인을 의미합니다.
- ExecuteClientApiCompatibility는 명령 분기를 선택합니다. Text는 스킬 선택기를 읽고, Arg는 숫자와 모드를 읽습니다. 변환할 수 없는 인수는 변환 오류로 인해 호출이 실패할 수 있습니다.

<a name="uo-getskillvalue-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getskillvalue-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetSkillValue("Mining");
UO.Print("GetSkillValue: " + Convert.ToString(result));
```

<a name="uo-getskillvalue-1-읽기-및-출력---직접-스크립트"></a>
#### 1. 읽기 및 출력 - 직접 스크립트

**매개변수와 실행 흐름:**

- 이 예에서는 선택기와 녹음 시 모드가 명시적으로 지정됩니다. 첫 번째 줄에서는 이름으로 스킬을 선택하거나 숫자로 특성을 선택합니다. Print 결과만 표시됩니다.

```csharp
var selector = "Mining";
var value = UO.GetSkillValue(selector);
UO.Print(Convert.ToString(value));
```

<a name="uo-getskillvalue-2-조건-또는-비교에-적용---스크립트-기능"></a>
#### 2. 조건 또는 비교에 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 임계값 95.1 및 모드 0/1/2가 예로 제공됩니다. −1는 모드 변경 전 확인됩니다. 쓴 후에는 로컬 복사본만 읽혀집니다. 서버가 응답할 때까지 기다리지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetSkillLockState("Mining") >= 0))
    {
        var value = UO.GetSkillValue("Mining");
        if (Truth(value >= 95.1))
        {
            UO.Print("Value >= 95.1: " + Convert.ToString(value));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getskillvalue-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 모든 도우미 코드는 Main 아래에 제공됩니다. 셀렉터는 스킬/특성을 선택하고, 모드는 녹화 모드를 설정합니다. ReadValue/ReadMode 원래 번호를 반환합니다. ApplyMode는 인수를 확인하고 작업을 수행하며 값을 반환하지 않습니다. 읽기 예시에서 UO.Wait(1000)는 두 장의 그림을 분리합니다.

<a name="uo-getskillvalue-기술"></a>
### 기술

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
        var before = ReadValue("Animal_Lore");
        await Delay(1000);
        var after = ReadValue("Animal Lore");
        UO.Print(Convert.ToString(after - before));
        return null;
    }

    dynamic ReadValue(dynamic selector)
    {
        return UO.GetSkillValue(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getskillvalue-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getskillvalue-uogetskillvalueskillname--uogetskillvalueany"></a>
#### `UO.GetSkillValue(skillName)` — `UO.GetSkillValue(Any)`

**매개변수:** `skillName` (Any)

**결과:** `double` / `Decimal`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-5#helper-587fbf94ab7ebb1c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](KO-Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), false, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getskillvalue": return new InjectionValue(bridge.GetSkillValue(Text(0), false, false));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setskilllockstate"></a>
## UO.SetSkillLockState

[Українська](UO-Topic-skills#uo-setskilllockstate) · [Русский](RU-UO-Topic-skills#uo-setskilllockstate) · [English](EN-UO-Topic-skills#uo-setskilllockstate) · [Deutsch](DE-UO-Topic-skills#uo-setskilllockstate) · [Français](FR-UO-Topic-skills#uo-setskilllockstate) · [Italiano](IT-UO-Topic-skills#uo-setskilllockstate) · [Español](ES-UO-Topic-skills#uo-setskilllockstate) · [繁體中文](ZH-TW-UO-Topic-skills#uo-setskilllockstate) · [日本語](JA-UO-Topic-skills#uo-setskilllockstate) · [한국어](KO-UO-Topic-skills#uo-setskilllockstate)

<a name="uo-setskilllockstate-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetSkillLockState(object? skillName, object? skillState);
```

스킬 모드로의 변경을 요청합니다.

<a name="uo-setskilllockstate-매개변수"></a>
### 매개변수

- `skillName` - 필수 기술: "Mining" 또는 "Animal Lore"와 같은 클라이언트 데이터의 이름 또는 0에서 Skills.Length−1까지의 십진수 색인, 숫자 또는 문자열. 이름의 대/소문자는 중요하지 않으며 후행 공백이 제거되고 _가 공백으로 대체됩니다. 색인이 주제의 ID 또는 1의 색인이 아닙니다. 숫자 문자열은 항상 색인을 의미합니다.
- `skillState` — 필수 모드: 0 — 증가, 1 — 감소, 2 — 차단. 이는 bool이 아닌 세 가지 코드입니다. true/false 모든 모드의 이름을 바꾸지 마세요.

<a name="uo-setskilllockstate-반환값"></a>
### 반환값

void - 반환 값이 없습니다. 결과는 성공/실패로 사용되거나 true와 비교할 수 없습니다. 후속 읽기에서는 서버의 확인이 아닌 로컬 모델을 보여줍니다.

<a name="uo-setskilllockstate-동작"></a>
### 동작

- 유효한 요청은 GameActions를 통해 하나의 패킷을 전송하고 즉시 로컬 모드를 변경합니다. 서버는 자체 제한 사항을 적용할 수 있습니다. 스킬이나 스텟의 증가는 보장되지 않습니다. 알 수 없는 스킬, 잘못된 인덱스/모드 및 누락된 문자는 패키지 없이 무시됩니다.
- 필수 기술: "Mining" 또는 "Animal Lore"와 같은 클라이언트 데이터의 이름 또는 0에서 Skills.Length−1까지의 십진수 색인, 숫자 또는 문자열. 이름의 대/소문자는 중요하지 않으며 후행 공백이 제거되고 _가 공백으로 대체됩니다. 색인이 주제의 ID 또는 1의 색인이 아닙니다. 숫자 문자열은 항상 색인을 의미합니다.
- ExecuteClientApiCompatibility는 명령 분기를 선택합니다. Text는 스킬 선택기를 읽고, Arg는 숫자와 모드를 읽습니다. 변환할 수 없는 인수는 변환 오류로 인해 호출이 실패할 수 있습니다.

<a name="uo-setskilllockstate-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-setskilllockstate-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetSkillLockState");
UO.SetSkillLockState("Mining", 2);
```

<a name="uo-setskilllockstate-1-읽기-및-출력---직접-스크립트"></a>
#### 1. 읽기 및 출력 - 직접 스크립트

**매개변수와 실행 흐름:**

- 이 예에서는 선택기와 녹음 시 모드가 명시적으로 지정됩니다. 첫 번째 줄에서는 이름으로 스킬을 선택하거나 숫자로 특성을 선택합니다. Print 결과만 표시됩니다.

```csharp
var selector = "Mining";
var mode = 2;
UO.SetSkillLockState(selector, mode);
UO.Print(Convert.ToString(UO.GetSkillLockState(selector)));
```

<a name="uo-setskilllockstate-2-조건-또는-비교에-적용---스크립트-기능"></a>
#### 2. 조건 또는 비교에 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 임계값 95.1 및 모드 0/1/2가 예로 제공됩니다. −1는 모드 변경 전 확인됩니다. 쓴 후에는 로컬 복사본만 읽혀집니다. 서버가 응답할 때까지 기다리지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var selector = "Mining";
    var before = UO.GetSkillLockState(selector);
    if (Truth(before >= 0) && Truth(before <= 2))
    {
        UO.SetSkillLockState(selector, 0);
        UO.Print(Convert.ToString(UO.GetSkillLockState(selector)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setskilllockstate-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 모든 도우미 코드는 Main 아래에 제공됩니다. 셀렉터는 스킬/특성을 선택하고, 모드는 녹화 모드를 설정합니다. ReadValue/ReadMode 원래 번호를 반환합니다. ApplyMode는 인수를 확인하고 작업을 수행하며 값을 반환하지 않습니다. 읽기 예시에서 UO.Wait(1000)는 두 장의 그림을 분리합니다.

<a name="uo-setskilllockstate-기술"></a>
### 기술

[스킬](KO-Skill-Catalog)

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        ApplyMode("Mining", 2);
        return null;
    }

    void ApplyMode(dynamic selector, dynamic mode)
    {
        if (Truth(mode < 0) || Truth(mode > 2))
        {
            return;
        }

        if (Truth(UO.GetSkillLockState(selector) < 0))
        {
            return;
        }

        UO.SetSkillLockState(selector, mode);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setskilllockstate-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-setskilllockstate-uosetskilllockstateskillname-skillstate--uosetskilllockstateanyany"></a>
#### `UO.SetSkillLockState(skillName, skillState)` — `UO.SetSkillLockState(Any,Any)`

**매개변수:** `skillName` (Any), `skillState` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#helper-9a257937f8dcf08e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSkillLockState`](KO-Runtime-Helpers-E#helper-ed1b5b511a5836cd): `bridge.SetSkillLockState(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setskilllockstate":

                case "skilllockstate": bridge.SetSkillLockState(Text(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-skilllockstate"></a>
## UO.SkillLockState

[Українська](UO-Topic-skills#uo-skilllockstate) · [Русский](RU-UO-Topic-skills#uo-skilllockstate) · [English](EN-UO-Topic-skills#uo-skilllockstate) · [Deutsch](DE-UO-Topic-skills#uo-skilllockstate) · [Français](FR-UO-Topic-skills#uo-skilllockstate) · [Italiano](IT-UO-Topic-skills#uo-skilllockstate) · [Español](ES-UO-Topic-skills#uo-skilllockstate) · [繁體中文](ZH-TW-UO-Topic-skills#uo-skilllockstate) · [日本語](JA-UO-Topic-skills#uo-skilllockstate) · [한국어](KO-UO-Topic-skills#uo-skilllockstate)

<a name="uo-skilllockstate-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SkillLockState(object? skillName, object? skillState);
```

스킬 모드로의 변경을 요청합니다.

<a name="uo-skilllockstate-매개변수"></a>
### 매개변수

- `skillName` - 필수 기술: "Mining" 또는 "Animal Lore"와 같은 클라이언트 데이터의 이름 또는 0에서 Skills.Length−1까지의 십진수 색인, 숫자 또는 문자열. 이름의 대/소문자는 중요하지 않으며 후행 공백이 제거되고 _가 공백으로 대체됩니다. 색인이 주제의 ID 또는 1의 색인이 아닙니다. 숫자 문자열은 항상 색인을 의미합니다.
- `skillState` — 필수 모드: 0 — 증가, 1 — 감소, 2 — 차단. 이는 bool이 아닌 세 가지 코드입니다. true/false 모든 모드의 이름을 바꾸지 마세요.

<a name="uo-skilllockstate-반환값"></a>
### 반환값

void - 반환 값이 없습니다. 결과는 성공/실패로 사용되거나 true와 비교할 수 없습니다. 후속 읽기에서는 서버의 확인이 아닌 로컬 모델을 보여줍니다.

<a name="uo-skilllockstate-동작"></a>
### 동작

- 유효한 요청은 GameActions를 통해 하나의 패킷을 전송하고 즉시 로컬 모드를 변경합니다. 서버는 자체 제한 사항을 적용할 수 있습니다. 스킬이나 스텟의 증가는 보장되지 않습니다. 알 수 없는 스킬, 잘못된 인덱스/모드 및 누락된 문자는 패키지 없이 무시됩니다.
- 필수 기술: "Mining" 또는 "Animal Lore"와 같은 클라이언트 데이터의 이름 또는 0에서 Skills.Length−1까지의 십진수 색인, 숫자 또는 문자열. 이름의 대/소문자는 중요하지 않으며 후행 공백이 제거되고 _가 공백으로 대체됩니다. 색인이 주제의 ID 또는 1의 색인이 아닙니다. 숫자 문자열은 항상 색인을 의미합니다.
- ExecuteClientApiCompatibility는 명령 분기를 선택합니다. Text는 스킬 선택기를 읽고, Arg는 숫자와 모드를 읽습니다. 변환할 수 없는 인수는 변환 오류로 인해 호출이 실패할 수 있습니다.

<a name="uo-skilllockstate-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-skilllockstate-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SkillLockState");
UO.SkillLockState("Mining", 2);
```

<a name="uo-skilllockstate-1-읽기-및-출력---직접-스크립트"></a>
#### 1. 읽기 및 출력 - 직접 스크립트

**매개변수와 실행 흐름:**

- 이 예에서는 선택기와 녹음 시 모드가 명시적으로 지정됩니다. 첫 번째 줄에서는 이름으로 스킬을 선택하거나 숫자로 특성을 선택합니다. Print 결과만 표시됩니다.

```csharp
var selector = "Mining";
var mode = 2;
UO.SkillLockState(selector, mode);
UO.Print(Convert.ToString(UO.GetSkillLockState(selector)));
```

<a name="uo-skilllockstate-2-조건-또는-비교에-적용---스크립트-기능"></a>
#### 2. 조건 또는 비교에 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 임계값 95.1 및 모드 0/1/2가 예로 제공됩니다. −1는 모드 변경 전 확인됩니다. 쓴 후에는 로컬 복사본만 읽혀집니다. 서버가 응답할 때까지 기다리지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var selector = "Mining";
    var before = UO.GetSkillLockState(selector);
    if (Truth(before >= 0) && Truth(before <= 2))
    {
        UO.SkillLockState(selector, 0);
        UO.Print(Convert.ToString(UO.GetSkillLockState(selector)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-skilllockstate-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 모든 도우미 코드는 Main 아래에 제공됩니다. 셀렉터는 스킬/특성을 선택하고, 모드는 녹화 모드를 설정합니다. ReadValue/ReadMode 원래 번호를 반환합니다. ApplyMode는 인수를 확인하고 작업을 수행하며 값을 반환하지 않습니다. 읽기 예시에서 UO.Wait(1000)는 두 장의 그림을 분리합니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        ApplyMode("Mining", 2);
        return null;
    }

    void ApplyMode(dynamic selector, dynamic mode)
    {
        if (Truth(mode < 0) || Truth(mode > 2))
        {
            return;
        }

        if (Truth(UO.GetSkillLockState(selector) < 0))
        {
            return;
        }

        UO.SkillLockState(selector, mode);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-skilllockstate-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-skilllockstate-uoskilllockstateskillname-skillstate--uoskilllockstateanyany"></a>
#### `UO.SkillLockState(skillName, skillState)` — `UO.SkillLockState(Any,Any)`

**매개변수:** `skillName` (Any), `skillState` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-A#helper-a6bbf283af267e7a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSkillLockState`](KO-Runtime-Helpers-E#helper-ed1b5b511a5836cd): `bridge.SetSkillLockState(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setskilllockstate":

                case "skilllockstate": bridge.SetSkillLockState(Text(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-skillval"></a>
## UO.SkillVal

[Українська](UO-Topic-skills#uo-skillval) · [Русский](RU-UO-Topic-skills#uo-skillval) · [English](EN-UO-Topic-skills#uo-skillval) · [Deutsch](DE-UO-Topic-skills#uo-skillval) · [Français](FR-UO-Topic-skills#uo-skillval) · [Italiano](IT-UO-Topic-skills#uo-skillval) · [Español](ES-UO-Topic-skills#uo-skillval) · [繁體中文](ZH-TW-UO-Topic-skills#uo-skillval) · [日本語](JA-UO-Topic-skills#uo-skillval) · [한국어](KO-UO-Topic-skills#uo-skillval)

<a name="uo-skillval-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.SkillVal(object? skillName);
int UO.SkillVal(object? skill, object? variant);
```

스킬이나 모드/성장의 레거시 가치를 읽습니다.

<a name="uo-skillval-매개변수"></a>
### 매개변수

- `variant` - 선택 사항 int: 0 - 유효 값(기본값), 1 - 기본 값, 2 - 런타임에서 이 스킬을 처음 읽을 때 기본 값 증가, 3 - 차단 모드.
- `skillName` — 런타임 사전 skillNameToSkillId의 이름(예: "Mining") 대소문자는 중요하지 않지만 공백은 잘리지 않으며 _는 대체되지 않습니다. 이 레거시 함수의 숫자 텍스트는 색인이 아닙니다. 알 수 없는 이름은 메시지를 표시하고 0를 제공합니다.
- `skill` — 런타임 사전 skillNameToSkillId의 이름(예: "Mining") 대소문자는 중요하지 않지만 공백은 잘리지 않으며 _는 대체되지 않습니다. 이 레거시 함수의 숫자 텍스트는 색인이 아닙니다. 알 수 없는 이름은 메시지를 표시하고 0를 제공합니다.

<a name="uo-skillval-반환값"></a>
### 반환값

int: 옵션 0/1/2 - 스킬 포인트의 10분의 1 (951 = 95.1); 옵션 3 - 모드 0/1/2 또는 -1 플레이어/스킬이 없는 경우. 알 수 없는 이름/변종은 0를 제공합니다. Player가 없고 base=0인 경우를 포함하여 base가 저장된 기본 런타임보다 낮을 경우 옵션 2은 음수가 될 수 있습니다. 이것은 bool이 아닙니다.

<a name="uo-skillval-동작"></a>
### 동작

- 변형을 선택하기 전에 SkillBaseVal를 취하고, 스킬을 처음 읽는 경우 기준선이 저장됩니다. 따라서 변종=0/1/3을 읽어도 미래 성장 변종=2의 출발점이 설정됩니다.
- 잘못된 변형은 메시지를 표시하고 0을 제공하지만 기준선이 이미 생성되었을 수 있습니다. GetSkillValue/GetSkillCurrentValue 값은 double 안경으로 측정되며 척도가 다릅니다.

<a name="uo-skillval-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-skillval-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.SkillVal("Mining");
UO.Print("SkillVal: " + Convert.ToString(result));
```

<a name="uo-skillval-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 스킬이나 모드/성장의 레거시 가치를 읽습니다.

```csharp
UO.Print(UO.SkillVal("Mining"));
UO.Print(UO.SkillVal("Mining", 1));
```

<a name="uo-skillval-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 변형을 선택하기 전에 SkillBaseVal를 취하고, 스킬을 처음 읽는 경우 기준선이 저장됩니다. 따라서 변종=0/1/3을 읽어도 미래 성장 변종=2의 출발점이 설정됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var baseline = UO.SkillVal("Mining", 2);
    UO.Wait(1000);
    UO.Print(UO.SkillVal("Mining", 2) - baseline);
    return null;
}
```

<a name="uo-skillval-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 잘못된 변형은 메시지를 표시하고 0을 제공하지만 기준선이 이미 생성되었을 수 있습니다. GetSkillValue/GetSkillCurrentValue 값은 double 안경으로 측정되며 척도가 다릅니다.

<a name="uo-skillval-기술"></a>
### 기술

[스킬](KO-Skill-Catalog)

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-skillval-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-skillval-uoskillvalskillname--uoskillvalstring"></a>
#### `UO.SkillVal(skillName)` — `UO.SkillVal(String)`

**매개변수:** `skillName` (String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SkillVal`](KO-Runtime-Helpers-C#helper-cd2c5ac597adcd0a).
- [`InjectionScript.Runtime.InjectionApiUO.SkillVal`](KO-Runtime-Helpers-F#helper-ffca0e5f05af8228): `SkillVal(skillName, 0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int SkillVal(string skillName) => SkillVal(skillName, 0);
```

<a name="uo-skillval-uoskillvalskill-variant--uoskillvalanyany"></a>
#### `UO.SkillVal(skill, variant)` — `UO.SkillVal(Any,Any)`

**매개변수:** `skill` (Any), `variant` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [SkillVal]`](Runtime-Helpers-6.md#helper-6aed10a9d1f6aee8).
- [`InjectionScript.Runtime.InjectionApiUO.SkillVal`](KO-Runtime-Helpers-F#helper-ffca0e5f05af8228): `SkillVal(values[0].ToString(), NumberConversions.ToInt(values[1]))`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `values[0].ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(SkillVal(values[0].ToString(), NumberConversions.ToInt(values[1])))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-snoop"></a>
## UO.Snoop

[Українська](UO-Topic-skills#uo-snoop) · [Русский](RU-UO-Topic-skills#uo-snoop) · [English](EN-UO-Topic-skills#uo-snoop) · [Deutsch](DE-UO-Topic-skills#uo-snoop) · [Français](FR-UO-Topic-skills#uo-snoop) · [Italiano](IT-UO-Topic-skills#uo-snoop) · [Español](ES-UO-Topic-skills#uo-snoop) · [繁體中文](ZH-TW-UO-Topic-skills#uo-snoop) · [日本語](JA-UO-Topic-skills#uo-snoop) · [한국어](KO-UO-Topic-skills#uo-snoop)

<a name="uo-snoop-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Snoop();
void UO.Snoop(object? container);
```

일반적으로 열도록 요청하는 컨테이너/객체를 사용합니다.

<a name="uo-snoop-매개변수"></a>
### 매개변수

- `container` - 선택사항 serial/별칭. 기본값은 브리지입니다.LastTarget. 이 명령은 IsContainer 또는 소속을 확인하지 않습니다.

<a name="uo-snoop-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-snoop-동작"></a>
### 동작

- ExecuteLegacyManualAlias는 브리지.UseObject(Arg(0,bridge.LastTarget))을 호출합니다. 이는 스누핑 스킬을 위한 별도의 클라이언트 알고리즘이 아닌 일반적인 double-클릭 요청입니다.
- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

<a name="uo-snoop-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-snoop-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Snoop");
UO.Snoop();
```

<a name="uo-snoop-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 일반적으로 열도록 요청하는 컨테이너/객체를 사용합니다.

```csharp
UO.Snoop();
```

<a name="uo-snoop-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias는 브리지.UseObject(Arg(0,bridge.LastTarget))을 호출합니다. 이는 스누핑 스킬을 위한 별도의 클라이언트 알고리즘이 아닌 일반적인 double-클릭 요청입니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsContainer("lasttarget")))
    {
        UO.Snoop("lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-snoop-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.Snoop(id);
            UO.Wait(500);
            UO.Print(UO.GetContent(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-snoop-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-snoop-uosnoop--uosnoop"></a>
#### `UO.Snoop()` — `UO.Snoop()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-1#helper-1cab56e6adce20d0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](KO-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](KO-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "snoop": bridge.UseObject(Arg(0, bridge.LastTarget)); break;
```

<a name="uo-snoop-uosnoopcontainer--uosnoopany"></a>
#### `UO.Snoop(container)` — `UO.Snoop(Any)`

**매개변수:** `container` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-1#helper-1cab56e6adce20d0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](KO-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](KO-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "snoop": bridge.UseObject(Arg(0, bridge.LastTarget)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-stealthcnt"></a>
## UO.StealthCnt

[Українська](UO-Topic-skills#uo-stealthcnt) · [Русский](RU-UO-Topic-skills#uo-stealthcnt) · [English](EN-UO-Topic-skills#uo-stealthcnt) · [Deutsch](DE-UO-Topic-skills#uo-stealthcnt) · [Français](FR-UO-Topic-skills#uo-stealthcnt) · [Italiano](IT-UO-Topic-skills#uo-stealthcnt) · [Español](ES-UO-Topic-skills#uo-stealthcnt) · [繁體中文](ZH-TW-UO-Topic-skills#uo-stealthcnt) · [日本語](JA-UO-Topic-skills#uo-stealthcnt) · [한국어](KO-UO-Topic-skills#uo-stealthcnt)

<a name="uo-stealthcnt-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.StealthCnt();
```

캐릭터의 로컬 스텔스 오프셋 카운터를 읽습니다.

<a name="uo-stealthcnt-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-stealthcnt-반환값"></a>
### 반환값

int — IsHidden 호출 간 누적 합계 max(abs(deltaX),abs(deltaY)). 이는 보장된 서버 스텔스 단계 수나 남은 한도가 아닙니다.

<a name="uo-stealthcnt-동작"></a>
### 동작

- 플레이어가 없거나 플레이어가 숨겨져 있지 않으면 count=0를 재설정하고 현재 X/Y(또는 -1)을 저장합니다. 스텔스 시 이전에 저장된 X/Y와 비교하여 오프셋을 추가하고 좌표를 업데이트합니다.
- 카운터는 읽혀지면서 변경됩니다. 통화 간 앞뒤 이동을 건너뛸 수 있습니다. X/Y 없이 Z을 변경해도 카운터가 증가하지 않습니다.

<a name="uo-stealthcnt-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-stealthcnt-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.StealthCnt();
UO.Print("StealthCnt: " + Convert.ToString(result));
```

<a name="uo-stealthcnt-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 캐릭터의 로컬 스텔스 오프셋 카운터를 읽습니다.

```csharp
UO.Print(UO.StealthCnt());
```

<a name="uo-stealthcnt-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 플레이어가 없거나 플레이어가 숨겨져 있지 않으면 count=0를 재설정하고 현재 X/Y(또는 -1)을 저장합니다. 스텔스 시 이전에 저장된 X/Y와 비교하여 오프셋을 추가하고 좌표를 업데이트합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var before = UO.StealthCnt();
    UO.Wait(500);
    UO.Print(UO.StealthCnt() - before);
    return null;
}
```

<a name="uo-stealthcnt-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 카운터는 읽혀지면서 변경됩니다. 통화 간 앞뒤 이동을 건너뛸 수 있습니다. X/Y 없이 Z을 변경해도 카운터가 증가하지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.Hidden()))
        {
            UO.Print(UO.StealthCnt());
        }
        else
        {
            UO.Print(UO.StealthCnt());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-stealthcnt-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-stealthcnt-uostealthcnt--uostealthcnt"></a>
#### `UO.StealthCnt()` — `UO.StealthCnt()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.StealthCnt`](KO-Runtime-Helpers-2#helper-23e4362d84b102fd).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StealthCnt`](KO-Runtime-Helpers-3#helper-3943568c1fcaa32b): `bridge.StealthCnt()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int StealthCnt() => bridge.StealthCnt();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ticksskill"></a>
## UO.TicksSkill

[Українська](UO-Topic-skills#uo-ticksskill) · [Русский](RU-UO-Topic-skills#uo-ticksskill) · [English](EN-UO-Topic-skills#uo-ticksskill) · [Deutsch](DE-UO-Topic-skills#uo-ticksskill) · [Français](FR-UO-Topic-skills#uo-ticksskill) · [Italiano](IT-UO-Topic-skills#uo-ticksskill) · [Español](ES-UO-Topic-skills#uo-ticksskill) · [繁體中文](ZH-TW-UO-Topic-skills#uo-ticksskill) · [日本語](JA-UO-Topic-skills#uo-ticksskill) · [한국어](KO-UO-Topic-skills#uo-ticksskill)

<a name="uo-ticksskill-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.TicksSkill();
```

저장된 마크 TicksSkill를 읽습니다.

<a name="uo-ticksskill-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-ticksskill-반환값"></a>
### 반환값

int — 런타임 시작부터 10분의 1초 안에 UO.Timer를 표시합니다. 0 - 마크가 아직 설정되지 않았거나 처음 10분의 1초에 이벤트가 발생했습니다. 밀리초나 달력 시간이 아닙니다.

<a name="uo-ticksskill-동작"></a>
### 동작

- ticksSkill 필드를 반환합니다. 성공적으로 승인된 UseSkill/UseSkillAtTarget에 의해 업데이트됩니다. 모든 수동/서버 활동을 자동으로 관찰하는 것은 아닙니다. 명령 자체는 표시를 변경하지 않습니다.
- UO.Timer() - 이 표시는 10분의 1초 단위로 나이를 계산합니다. 마크는 서로 다른 런타임 간에 비교되지 않습니다.

<a name="uo-ticksskill-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-ticksskill-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.TicksSkill();
UO.Print("TicksSkill: " + Convert.ToString(result));
```

<a name="uo-ticksskill-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 저장된 마크 TicksSkill를 읽습니다.

```csharp
var stamp = UO.TicksSkill();
UO.Print(stamp);
```

<a name="uo-ticksskill-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ticksSkill 필드를 반환합니다. 성공적으로 승인된 UseSkill/UseSkillAtTarget에 의해 업데이트됩니다. 모든 수동/서버 활동을 자동으로 관찰하는 것은 아닙니다. 명령 자체는 표시를 변경하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var stamp = UO.TicksSkill();
    var ageTenths = UO.Timer() - stamp;
    UO.Print(ageTenths);
    return null;
}
```

<a name="uo-ticksskill-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- UO.Timer() - 이 표시는 10분의 1초 단위로 나이를 계산합니다. 마크는 서로 다른 런타임 간에 비교되지 않습니다.

<a name="uo-ticksskill-기술"></a>
### 기술

[스킬](KO-Skill-Catalog)

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var before = UO.TicksSkill();
        UO.Wait(250);
        var after = UO.TicksSkill();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ticksskill-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-ticksskill-uoticksskill--uoticksskill"></a>
#### `UO.TicksSkill()` — `UO.TicksSkill()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.TicksSkill`](KO-Runtime-Helpers-8#helper-8413268c9ac41c6f).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int TicksSkill() => ticksSkill;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-track"></a>
## UO.Track

[Українська](UO-Topic-skills#uo-track) · [Русский](RU-UO-Topic-skills#uo-track) · [English](EN-UO-Topic-skills#uo-track) · [Deutsch](DE-UO-Topic-skills#uo-track) · [Français](FR-UO-Topic-skills#uo-track) · [Italiano](IT-UO-Topic-skills#uo-track) · [Español](ES-UO-Topic-skills#uo-track) · [繁體中文](ZH-TW-UO-Topic-skills#uo-track) · [日本語](JA-UO-Topic-skills#uo-track) · [한국어](KO-UO-Topic-skills#uo-track)

<a name="uo-track-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Track();
void UO.Track(object? flag);
void UO.Track(object? flagRaw, object? x, object? y);
```

좌표에 대한 로컬 화살표를 생성하거나 제거합니다. 반환 장소를 표시하는 데 도움이 됩니다. 추적 스킬을 발동하지 않으며, 생물을 검색하지 않으며, 캐릭터를 움직이지 않습니다.

<a name="uo-track-매개변수"></a>
### 매개변수

- `flag` — 0 — 로컬 화살표를 제거합니다. 다른 전체 - 쇼. UO.Track() 및 UO.Track(1)는 그녀를 현재 X/Y 캐릭터에 배치합니다. UO.Track(1, x, y) 표시된 지점에 배치합니다. UO.Track(0, x, y)는 좌표를 무시합니다. 등록된 API에는 2개의 매개변수 형식이 포함되어 있지 않습니다.
- `flagRaw` — 0 — 로컬 화살표를 제거합니다. 다른 전체 - 쇼. UO.Track() 및 UO.Track(1)는 그녀를 현재 X/Y 캐릭터에 배치합니다. UO.Track(1, x, y) 표시된 지점에 배치합니다. UO.Track(0, x, y)는 좌표를 무시합니다. 등록된 API에는 2개의 매개변수 형식이 포함되어 있지 않습니다.
- `x` — 창 픽셀이 아닌 현재 지도의 셀 좌표입니다. Z 및 카드번호는 허용되지 않습니다. 지도에서 기존 지점을 선택합니다. 팀은 지형을 확인하거나 경로를 계획하거나 움직이는 표적을 따르지 않습니다.
- `y` — 창 픽셀이 아닌 현재 지도의 셀 좌표입니다. Z 및 카드번호는 허용되지 않습니다. 지도에서 기존 지점을 선택합니다. 팀은 지형을 확인하거나 경로를 계획하거나 움직이는 표적을 따르지 않습니다.

<a name="uo-track-반환값"></a>
### 반환값

void - 값 없음; 이 명령은 이동 성공 또는 bool을 반환하지 않습니다. 로컬 토큰만 변경됩니다.

<a name="uo-track-동작"></a>
### 동작

- 서버 및 로컬 화살표는 별도로 저장됩니다. Track(0)은 서버 화살표를 제거하지 않습니다. 그래픽이 없으면 마커가 저장되고 창이 열릴 때 나타납니다. 게임 창을 닫아도 마커는 제거되지 않습니다. 연결을 끊으면 연결이 지워집니다. 서버는 화살표를 이동하거나 제거할 수 있습니다. 좌표는 목표가 달성 가능하다는 것을 증명하지 않습니다.
- 창 픽셀이 아닌 현재 지도의 셀 좌표입니다. Z 및 카드번호는 허용되지 않습니다. 지도에서 기존 지점을 선택합니다. 팀은 지형을 확인하거나 경로를 계획하거나 움직이는 표적을 따르지 않습니다.
- 0 — 로컬 화살표를 제거합니다. 다른 전체 - 쇼. UO.Track() 및 UO.Track(1)는 그녀를 현재 X/Y 캐릭터에 배치합니다. UO.Track(1, x, y)는 표시된 지점에 배치합니다. UO.Track(0, x, y)는 좌표를 무시합니다. 등록된 API에는 2개의 매개변수 형식이 포함되어 있지 않습니다.

<a name="uo-track-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-track-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Track");
UO.Track();
```

<a name="uo-track-1-직접-신청---직접-스크립트"></a>
#### 1. 직접 신청 - 직접 스크립트

**매개변수와 실행 흐름:**

- UO.Track()는 현재 지점을 기억합니다. 떠난 후에는 화살표가 뒤로 향합니다. 포인트는 문자 다음에 자동으로 업데이트되지 않습니다.

```csharp
UO.Track();
```

<a name="uo-track-2-게임-조건---시나리오-기능"></a>
#### 2. 게임 조건 - 시나리오 기능

**매개변수와 실행 흐름:**

- 현재 지도에서 1450,1690까지 지역 화살표를 표시합니다. 이미 하나의 사각형 안에 있으면 Track(0)을 사용하여 해당 사각형을 제거합니다. 좌표를 대체하십시오.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 1450;
    var y = 1690;
    UO.Track(1, x, y);
    if (Truth(UO.GetDistance(x, y) <= 1))
    {
        UO.Track(0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-track-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- MarkIfDistant 함수는 동일한 X/Y 및 거리를 사용합니다. 대상이 두 셀보다 멀면 화살표를 표시하고, 그렇지 않으면 제거합니다. 전체 기능은 아래와 같습니다. 여기에는 움직임이나 성취에 대한 기대가 없습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        MarkIfDistant(1450, 1690);
        return null;
    }

    void MarkIfDistant(dynamic x, dynamic y)
    {
        if (Truth(UO.GetDistance(x, y) > 2))
        {
            UO.Track(1, x, y);
        }
        else
        {
            UO.Track(0);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-track-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-track-uotrack--uotrack"></a>
#### `UO.Track()` — `UO.Track()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Track`](KO-Runtime-Helpers-C#helper-cfd336780e1cc50d).
- [`InjectionScript.Runtime.InjectionApiUO.Track`](KO-Runtime-Helpers-5#helper-51a1670bee6192d4): `Track(1, GetX(), GetY())`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](KO-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](KO-Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Track() => Track(1, GetX(), GetY());
```

<a name="uo-track-uotrackflag--uotrackany"></a>
#### `UO.Track(flag)` — `UO.Track(Any)`

**매개변수:** `flag` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Track`](KO-Runtime-Helpers-6#helper-6cbc3862ce739a06).
- [`InjectionScript.Runtime.InjectionApiUO.Track`](KO-Runtime-Helpers-5#helper-51a1670bee6192d4): `Track(NumberConversions.ToInt(flag), GetX(), GetY())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(flag)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](KO-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](KO-Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Track(InjectionValue flag) => Track(NumberConversions.ToInt(flag), GetX(), GetY());
```

<a name="uo-track-uotrackflagraw-x-y--uotrackanyanyany"></a>
#### `UO.Track(flagRaw, x, y)` — `UO.Track(Any,Any,Any)`

**매개변수:** `flagRaw` (Any), `x` (Any), `y` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Track`](KO-Runtime-Helpers-8#helper-8d9d6e46aa94a6d8).
- [`InjectionScript.Runtime.InjectionApiUO.Track`](KO-Runtime-Helpers-5#helper-51a1670bee6192d4): `Track(NumberConversions.ToInt(flagRaw), NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(flagRaw)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Track(InjectionValue flagRaw, InjectionValue x, InjectionValue y)

            => Track(NumberConversions.ToInt(flagRaw), NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-useskill"></a>
## UO.UseSkill

[Українська](UO-Topic-skills#uo-useskill) · [Русский](RU-UO-Topic-skills#uo-useskill) · [English](EN-UO-Topic-skills#uo-useskill) · [Deutsch](DE-UO-Topic-skills#uo-useskill) · [Français](FR-UO-Topic-skills#uo-useskill) · [Italiano](IT-UO-Topic-skills#uo-useskill) · [Español](ES-UO-Topic-skills#uo-useskill) · [繁體中文](ZH-TW-UO-Topic-skills#uo-useskill) · [日本語](JA-UO-Topic-skills#uo-useskill) · [한국어](KO-UO-Topic-skills#uo-useskill)

<a name="uo-useskill-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.UseSkill(object? skillName);
```

서버에 이름으로 스킬을 사용하도록 요청합니다. 정확히 하나의 매개변수: skillName. UO.UseSkill("Hiding")는 자신의 캐릭터를 숨기려고 합니다. 스킬에 타겟이 필요한 경우 게임 조준경으로 선택하거나 별도의 명령 WaitTargetObject로 미리 선택하세요.

<a name="uo-useskill-매개변수"></a>
### 매개변수

- `skillName` - 필수 문자열 - "Hiding", "Anatomy" 또는 "Meditation"과 같은 스킬의 정확한 영어 이름입니다. 대소문자는 중요하지 않습니다. 공백과 밑줄은 자동으로 수정되지 않습니다. 스킬번호, serial, self, 거리, 악명, maxZ 및 대기는 여기에 전송되지 않습니다. [모든 이름](KO-Skill-Catalog).

<a name="uo-useskill-반환값"></a>
### 반환값

int: 1/true — 클라이언트가 요청을 수락했습니다. 0/false - 이름을 알 수 없거나 로컬 오류가 발생했습니다. 이것은 스킬 성공, 스킬 성장, 스텔스의 징후가 아닙니다. 은밀하게 읽으려면 Hidden()를 읽어보세요. if UO.UseSkill("Hiding") { ... }라고 쓰거나 1/true와 비교할 수 있습니다. 누락되거나 추가된 인수는 호출 오류입니다.

<a name="uo-useskill-동작"></a>
### 동작

- 단일 형식: UO.UseSkill(skillName). 두 번째 또는 후속 매개변수는 없습니다. 검색, 대상 및 대기는 다른 명령으로 수행됩니다.
- 숨기기와 명상에는 다른 개체를 선택할 필요가 없습니다. 그들을 위해 WaitTargetObject를 준비하지 마십시오. 남은 폭발은 다음 외부인의 시야에 반응할 수 있습니다.
- 해부학은 범위를 사용합니다. UseSkill("Anatomy")를 호출하고 마우스로 캐릭터를 선택합니다. 자동으로 응답하려면 먼저 WaitTargetObject를 실행한 다음 UseSkill를 실행하세요. 이렇게 하면 서버의 빠른 응답을 놓치지 않을 수 있습니다.
- UseSkill는 대상 대기열을 생성하거나 지우지 않습니다. 응답을 준비했다면 실패/시간 초과 시 CancelWaitTarget를 지우세요. 동시에 다른 관찰 시나리오를 실행하지 마십시오.
- 중독, 도발 등 다단계 스킬은 별도의 추가 타겟/도구 처리가 필요합니다. 미리 선택된 하나의 개체는 어떤 스킬도 완료하지 않습니다.
- 사전에 나온 이름은 도구 없이 사용하는 것을 보장하지 않습니다. 채굴에는 도구가 필요합니다. 주문은 Cast에 의해 시전됩니다. 규칙과 성공은 서버에 의해 결정됩니다.
- 수락된 요청이 TicksSkill를 업데이트합니다. 팀은 스텔스, 효과, 스킬 증가 또는 대기열 소비를 기대하지 않습니다.

<a name="uo-useskill-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-useskill-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.UseSkill("Hiding");
UO.Print("UseSkill: " + Convert.ToString(result));
```

<a name="uo-useskill-1-숨기기를-통해-숨기기---직접-스크립트"></a>
#### 1. 숨기기를 통해 숨기기 - 직접 스크립트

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

<a name="uo-useskill-2-별도로-준비된-타겟을-이용한-해부학---스크립트-기능"></a>
#### 2. 별도로 준비된 타겟을 이용한 해부학 - 스크립트 기능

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

<a name="uo-useskill-3-명상과-마나-관찰---스크립트-수업"></a>
#### 3. 명상과 마나 관찰 - 스크립트 수업

**매개변수와 실행 흐름:**

- 명상은 목적 없이 호출됩니다. 이전 마나를 저장하기 전, 2000가 관찰 기간입니다. 마나 증가에는 다른 이유가 있을 수 있습니다. 이것은 명상의 증거도 아니고 회복 속도가 고정되어 있다는 약속도 아닙니다.

<a name="uo-useskill-기술"></a>
### 기술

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-useskill-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-useskill-uouseskillskillname--uouseskillstring"></a>
#### `UO.UseSkill(skillName)` — `UO.UseSkill(String)`

**매개변수:** `skillName` (String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.UseSkill`](KO-Runtime-Helpers-3#helper-3ebd18055033b48c).
- [`InjectionScript.Runtime.InjectionApiUO.UseSkillCore`](KO-Runtime-Helpers-F#helper-fdd3c128357cc5f2): `UseSkillCore(skillName)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int UseSkill(string skillName)

        {

            return UseSkillCore(skillName) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
