[Українська](UO-Topic-buffs-effects) · [Русский](RU-UO-Topic-buffs-effects) · [English](EN-UO-Topic-buffs-effects) · [Deutsch](DE-UO-Topic-buffs-effects) · [Français](FR-UO-Topic-buffs-effects) · [Italiano](IT-UO-Topic-buffs-effects) · [Español](ES-UO-Topic-buffs-effects) · [繁體中文](ZH-TW-UO-Topic-buffs-effects) · [日本語](JA-UO-Topic-buffs-effects) · [한국어](KO-UO-Topic-buffs-effects)

# 버프 및 효과

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

효과 및 상태 확인 패널. 부정적인 상태 확인이 가능한 모든 효과가 없다는 것을 의미하지는 않습니다.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| Buff Bar | [UO.GetBuffBarInfo](KO-UO-Topic-buffs-effects#uogetbuffbarinfo-1) |
| Poison | [UO.Poisoned](KO-UO-Topic-character-Part-4#uopoisoned) |
| Paralyze | [UO.Paralyzed](KO-UO-Topic-character-Part-4#uoparalyzed) |
| Frozen | [UO.Frozen](KO-UO-Topic-character#uofrozen) |
| Flying | [UO.Flying](KO-UO-Topic-character#uoflying) |
| 저항 | [UO.GetResist](KO-UO-Topic-character-Part-2#uogetresist) · [UO.GetPhysicalResist](KO-UO-Topic-character-Part-2#uogetphysicalresist) · [UO.GetFireResist](KO-UO-Topic-character-Part-2#uogetfireresist) · [UO.GetColdResist](KO-UO-Topic-character#uogetcoldresist) · [UO.GetPoisonResist](KO-UO-Topic-character-Part-2#uogetpoisonresist) · [UO.GetEnergyResist](KO-UO-Topic-character#uogetenergyresist) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 버프 바

[UO.GetBuffBarInfo](KO-UO-Topic-buffs-effects#uogetbuffbarinfo-1)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.GetBuffBarInfo

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-buffs-effects#uogetbuffbarinfo-1)

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.Paralyzed

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-character-Part-4#uoparalyzed)

```csharp
var state = UO.Paralyzed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

## 전체 명령 참조

---

<a name="uo-getbuffbarinfo"></a>
## UO.GetBuffBarInfo

[Українська](UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Русский](RU-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [English](EN-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Deutsch](DE-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Français](FR-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Italiano](IT-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Español](ES-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [繁體中文](ZH-TW-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [日本語](JA-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [한국어](KO-UO-Topic-buffs-effects#uogetbuffbarinfo-1)

<a name="uo-getbuffbarinfo-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetBuffBarInfo();
```

현재 캐릭터의 버프 아이콘 스냅샷을 반환합니다.

<a name="uo-getbuffbarinfo-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-getbuffbarinfo-반환값"></a>
### 반환값

type|graphic|remainingMilliseconds|text 형식의 줄 배열입니다. remainingMilliseconds=-1(Timer=uint.MaxValue의 경우); 그렇지 않으면 최대(0,Timer-Time.Ticks). 문자/아이콘 없음 - 빈 배열입니다.

<a name="uo-getbuffbarinfo-동작"></a>
### 동작

- 데이터는 서버에 대한 요청 없이 Player.BuffIcons.Values에서 가져옵니다. remainingMilliseconds 값은 클라이언트 타이머를 나타내며 최신이 아닐 수 있습니다. -1는 오류가 아닌 무기한 타이머를 나타냅니다. 텍스트에는 | 문자이므로 정확히 네 개의 간단한 단어가 있을 것으로 예상되지는 않습니다.

<a name="uo-getbuffbarinfo-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getbuffbarinfo-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetBuffBarInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getbuffbarinfo-1-버프바-스냅샷-표시---직접-스크립트"></a>
#### 1. 버프바 스냅샷 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 각 줄에는 type, graphic, 타이머 나머지 및 텍스트가 포함됩니다.

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getbuffbarinfo-2-알려진-버프-수---스크립트-기능"></a>
#### 2. 알려진 버프 수 - 스크립트 기능

**매개변수와 실행 흐름:**

- 크기는 현재 클라이언트 아이콘을 반영합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var buffs = UO.GetBuffBarInfo();
    UO.Print(Convert.ToString(ArrayLength(buffs)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getbuffbarinfo-3-휴식-후-신선한-샷---대본-수업"></a>
#### 3. 휴식 후 신선한 샷 - 대본 수업

**매개변수와 실행 흐름:**

- 새로운 호출은 현재 세트를 다시 읽습니다. 이전 어레이는 스냅샷으로 남아 있습니다.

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
        var before = UO.GetBuffBarInfo();
        await Delay(1000);
        var after = UO.GetBuffBarInfo();
        UO.Print(Convert.ToString(ArrayLength(before)) + " " + Convert.ToString(ArrayLength(after)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getbuffbarinfo-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getbuffbarinfo-uogetbuffbarinfo--uogetbuffbarinfo"></a>
#### `UO.GetBuffBarInfo()` — `UO.GetBuffBarInfo()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-0#helper-02a5ab52bd6b37e4).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](KO-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetBuffBarInfo())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetBuffBarInfo`](KO-Runtime-Helpers-3#helper-37c73cf1b3760623): `bridge.GetBuffBarInfo()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getbuffbarinfo": return StringArray(bridge.GetBuffBarInfo());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
