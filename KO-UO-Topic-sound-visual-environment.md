[Українська](UO-Topic-sound-visual-environment) · [Русский](RU-UO-Topic-sound-visual-environment) · [English](EN-UO-Topic-sound-visual-environment) · [Deutsch](DE-UO-Topic-sound-visual-environment) · [Français](FR-UO-Topic-sound-visual-environment) · [Italiano](IT-UO-Topic-sound-visual-environment) · [Español](ES-UO-Topic-sound-visual-environment) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment) · [日本語](JA-UO-Topic-sound-visual-environment) · [한국어](KO-UO-Topic-sound-visual-environment)

# Sound 및 시각적 환경

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

자세한 명령 페이지: [UO.TicksAnim](KO-API-UO-TicksAnim)

소리, 조명, 계절 및 클라이언트 날씨 효과.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| Sound | [UO.Sound](KO-UO-Topic-sound-visual-environment#uosound) |
| PlayWav | [UO.PlayWav](KO-UO-Topic-sound-visual-environment#uoplaywav-1) |
| Light | [UO.Light](KO-UO-Topic-sound-visual-environment#uolight-1) |
| Season | [UO.SetSeason](KO-UO-Topic-sound-visual-environment#uosetseason) |
| Weather Filter | [UO.FilterWeather](KO-UO-Topic-sound-visual-environment#uofilterweather) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 환경

[UO.Sound](KO-UO-Topic-sound-visual-environment#uosound) · [UO.PlayWav](KO-UO-Topic-sound-visual-environment#uoplaywav-1) · [UO.Alarm](KO-UO-Topic-sound-visual-environment#uoalarm) · [UO.Light](KO-UO-Topic-sound-visual-environment#uolight-1) · [UO.SetSeason](KO-UO-Topic-sound-visual-environment#uosetseason) · [UO.FilterWeather](KO-UO-Topic-sound-visual-environment#uofilterweather) · [UO.TicksAnim](KO-UO-Topic-sound-visual-environment#uoticksanim)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.PlayWav

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-sound-visual-environment#uoplaywav-1)

```csharp
UO.Print(UO.PlayWav("alert.wav"));
```

### UO.Light

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-sound-visual-environment#uolight-1)

```csharp
UO.Light();
```

## 전체 명령 참조

---

<a name="uo-alarm"></a>
## UO.Alarm

[Українська](UO-Topic-sound-visual-environment#uoalarm) · [Русский](RU-UO-Topic-sound-visual-environment#uoalarm) · [English](EN-UO-Topic-sound-visual-environment#uoalarm) · [Deutsch](DE-UO-Topic-sound-visual-environment#uoalarm) · [Français](FR-UO-Topic-sound-visual-environment#uoalarm) · [Italiano](IT-UO-Topic-sound-visual-environment#uoalarm) · [Español](ES-UO-Topic-sound-visual-environment#uoalarm) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uoalarm) · [日本語](JA-UO-Topic-sound-visual-environment#uoalarm) · [한국어](KO-UO-Topic-sound-visual-environment#uoalarm)

<a name="uo-alarm-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Alarm();
```

Alarm라는 단어를 로컬 syslog ClassicUO에 인쇄합니다. 스크립트에서 조건 발생에 대한 참고 사항으로 사용합니다.

<a name="uo-alarm-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-alarm-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 줄에서 실행합니다. 이는 bool 또는 사용자가 메시지를 보았다는 확인이 아닙니다.

<a name="uo-alarm-동작"></a>
### 동작

- 매개변수가 없는 UO.Alarm() 형식만 등록됩니다. 자신만의 텍스트를 입력하려면 UO.Print(text)을 사용하세요.
- 이 명령은 소리를 재생하거나 아이콘을 깜박이거나 창을 활성화하지 않습니다. 메시지는 로컬로 유지됩니다. 게임 채팅으로 전송되지 않습니다.

<a name="uo-alarm-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-alarm-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Alarm");
UO.Alarm();
```

<a name="uo-alarm-1-저널-표시---직접-스크립트"></a>
#### 1. 저널 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 매개변수가 없습니다. 시스템 로그에 Alarm라는 단어가 나타납니다.

```csharp
UO.Alarm();
```

<a name="uo-alarm-2-건강이-낮을-때-경고---스크립트-기능"></a>
#### 2. 건강이 낮을 때 경고 - 스크립트 기능

**매개변수와 실행 흐름:**

- Alarm에는 텍스트 옵션이 없습니다. Life는 숫자 HP를 반환합니다. Print에는 이유에 대한 명확한 설명이 추가됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Life() < 30))
    {
        UO.Alarm();
        UO.Print("Health is below 30");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-alarm-3-검색-결과-표시---스크립트-클래스"></a>
#### 3. 검색 결과 표시 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 0x0EED - 골드 타입, -1 - 모든 색상, backpack - 백팩. Alarm은 serial가 발견된 경우에만 호출됩니다. 그러한 호출을 지체 없이 루프에 넣지 마십시오.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            UO.Alarm();
            UO.Print("Gold stack found: " + Convert.ToString(item));
        }
        else
        {
            UO.Print("No gold stack in the loaded backpack");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-alarm-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-alarm-uoalarm--uoalarm"></a>
#### `UO.Alarm()` — `UO.Alarm()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-E#helper-e93ee3951357252b).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(arguments.Length > 0 ? Text(0) : "Alarm")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "alarm":

                    SystemMessage(arguments.Length > 0 ? Text(0) : "Alarm"); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-filterweather"></a>
## UO.FilterWeather

[Українська](UO-Topic-sound-visual-environment#uofilterweather) · [Русский](RU-UO-Topic-sound-visual-environment#uofilterweather) · [English](EN-UO-Topic-sound-visual-environment#uofilterweather) · [Deutsch](DE-UO-Topic-sound-visual-environment#uofilterweather) · [Français](FR-UO-Topic-sound-visual-environment#uofilterweather) · [Italiano](IT-UO-Topic-sound-visual-environment#uofilterweather) · [Español](ES-UO-Topic-sound-visual-environment#uofilterweather) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uofilterweather) · [日本語](JA-UO-Topic-sound-visual-environment#uofilterweather) · [한국어](KO-UO-Topic-sound-visual-environment#uofilterweather)

<a name="uo-filterweather-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.FilterWeather();
void UO.FilterWeather(object? enabled);
```

클라이언트 날씨 필터를 활성화하거나 비활성화합니다.

<a name="uo-filterweather-매개변수"></a>
### 매개변수

- `enabled` — 선택 값: 인수가 없으면 필터가 켜집니다. 0가 꺼지고 0이 아닌 int가 켜집니다.

<a name="uo-filterweather-반환값"></a>
### 반환값

void - 반환 값이 없습니다.

<a name="uo-filterweather-동작"></a>
### 동작

- 정규화된 플래그를 런타임 상태에 쓰고 이를 관리자에게 전달합니다. 필터는 클라이언트의 처리에 영향을 미칩니다. 서버 이벤트와 기타 로그 설정은 별도로 유지됩니다.

<a name="uo-filterweather-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-filterweather-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.FilterWeather");
UO.FilterWeather();
```

<a name="uo-filterweather-1-인수-없이-활성화---직접-스크립트"></a>
#### 1. 인수 없이 활성화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수 수가 0이면 읽기가 아닌 포함을 의미합니다.

```csharp
UO.FilterWeather();
```

<a name="uo-filterweather-2-끄기---스크립트-기능"></a>
#### 2. 끄기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 명시적인 0는 클라이언트 필터를 끕니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FilterWeather(0);
    return null;
}
```

<a name="uo-filterweather-3-켜고-끄기---스크립트-클래스"></a>
#### 3. 켜고 끄기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 필터가 켜지고 명확하게 꺼진 상태로 돌아갑니다.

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
        UO.FilterWeather(1);
        UO.FilterWeather(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-filterweather-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-filterweather-uofilterweather--uofilterweather"></a>
#### `UO.FilterWeather()` — `UO.FilterWeather()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-D#helper-d3563e5a8bb96ad2).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetWeatherFilter`](KO-Runtime-Helpers-5#helper-5b46c764fe89922a): `bridge.SetWeatherFilter(state.WeatherFilter)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

<a name="uo-filterweather-uofilterweatherenabled--uofilterweatherany"></a>
#### `UO.FilterWeather(enabled)` — `UO.FilterWeather(Any)`

**매개변수:** `enabled` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-D#helper-d3563e5a8bb96ad2).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetWeatherFilter`](KO-Runtime-Helpers-5#helper-5b46c764fe89922a): `bridge.SetWeatherFilter(state.WeatherFilter)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-light"></a>
## UO.Light

[Українська](UO-Topic-sound-visual-environment#uolight-1) · [Русский](RU-UO-Topic-sound-visual-environment#uolight-1) · [English](EN-UO-Topic-sound-visual-environment#uolight-1) · [Deutsch](DE-UO-Topic-sound-visual-environment#uolight-1) · [Français](FR-UO-Topic-sound-visual-environment#uolight-1) · [Italiano](IT-UO-Topic-sound-visual-environment#uolight-1) · [Español](ES-UO-Topic-sound-visual-environment#uolight-1) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uolight-1) · [日本語](JA-UO-Topic-sound-visual-environment#uolight-1) · [한국어](KO-UO-Topic-sound-visual-environment#uolight-1)

<a name="uo-light-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Light();
void UO.Light(object? value);
```

클라이언트의 전체 조명을 로컬로 설정합니다.

<a name="uo-light-매개변수"></a>
### 매개변수

- `value` — 선택적 정수: 0..30, 이 범위로 제한됩니다. 인수 없는 형식은 0를 사용합니다. 이것은 읽기가 아니라 쓰기입니다.

<a name="uo-light-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-light-동작"></a>
### 동작

- ExecuteLegacyManualAlias는 Arg(0)를 전달합니다. 여기서 누락된 인수는 0입니다. SetLight는 Light.Overall과 Light.RealOverall에 byte의 제한된 값을 할당합니다.
- 다른 플레이어의 조명을 변경하지 않으며 서버에 요청하지 않습니다. 다음 조명 서버 패키지가 값을 대체할 수 있습니다.

<a name="uo-light-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-light-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Light");
UO.Light();
```

<a name="uo-light-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 클라이언트의 전체 조명을 로컬로 설정합니다.

```csharp
UO.Light();
```

<a name="uo-light-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias는 Arg(0)를 전달합니다. 여기서 누락된 인수는 0입니다. SetLight는 Light.Overall과 Light.RealOverall에 byte의 제한된 값을 할당합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Light(15);
    return null;
}
```

<a name="uo-light-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 다른 플레이어의 조명을 변경하지 않으며 서버에 요청하지 않습니다. 다음 조명 서버 패키지가 값을 대체할 수 있습니다.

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
        UO.Light(99);
        UO.Print("Light clamped to 30");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-light-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-light-uolight--uolight"></a>
#### `UO.Light()` — `UO.Light()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-F#helper-f39840976ee8ced2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetLight`](KO-Runtime-Helpers-1#helper-152c5cffc72a9404): `bridge.SetLight(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "light": bridge.SetLight(Arg(0)); break;
```

<a name="uo-light-uolightvalue--uolightany"></a>
#### `UO.Light(value)` — `UO.Light(Any)`

**매개변수:** `value` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-F#helper-f39840976ee8ced2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetLight`](KO-Runtime-Helpers-1#helper-152c5cffc72a9404): `bridge.SetLight(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "light": bridge.SetLight(Arg(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-playwav"></a>
## UO.PlayWav

[Українська](UO-Topic-sound-visual-environment#uoplaywav-1) · [Русский](RU-UO-Topic-sound-visual-environment#uoplaywav-1) · [English](EN-UO-Topic-sound-visual-environment#uoplaywav-1) · [Deutsch](DE-UO-Topic-sound-visual-environment#uoplaywav-1) · [Français](FR-UO-Topic-sound-visual-environment#uoplaywav-1) · [Italiano](IT-UO-Topic-sound-visual-environment#uoplaywav-1) · [Español](ES-UO-Topic-sound-visual-environment#uoplaywav-1) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uoplaywav-1) · [日本語](JA-UO-Topic-sound-visual-environment#uoplaywav-1) · [한국어](KO-UO-Topic-sound-visual-environment#uoplaywav-1)

<a name="uo-playwav-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.PlayWav(object? file);
```

로컬 오디오 파일을 재생합니다.

<a name="uo-playwav-매개변수"></a>
### 매개변수

- `file` — 오디오 파일의 경로입니다. 절대 경로는 유지되고 상대 경로는 CUOEEnviroment.ExecutablePath에서 확인됩니다. 확장자 자체는 확인되지 않습니다. 파일은 SoundEffect.FromStream로 표시됩니다.

<a name="uo-playwav-반환값"></a>
### 반환값

숫자 플래그 int: 1 - sound.Play() 허용, 0 - 파일 없음, 재생 실패 또는 오류 발생. 이것이 재생의 끝이 아닙니다.

<a name="uo-playwav-동작"></a>
### 동작

- Bridge는 읽기 위해 파일을 열고, SoundEffect.FromStream를 디코딩하고, 수신된 사운드를 제한된 _sounds 목록에 저장하고, 제한에 도달하면 오래된 사운드를 삭제/폐기합니다.
- 파일/오류가 없으면 메시지가 표시되고 결과는 0입니다. 이 명령은 사운드가 끝날 때까지 기다리지 않으며 파일을 서버로 전송하지 않습니다.

<a name="uo-playwav-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-playwav-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.PlayWav("alert.wav");
UO.Print("PlayWav: " + Convert.ToString(result));
```

<a name="uo-playwav-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 로컬 오디오 파일을 재생합니다.

```csharp
UO.Print(UO.PlayWav("alert.wav"));
```

<a name="uo-playwav-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Bridge는 읽기 위해 파일을 열고, SoundEffect.FromStream를 디코딩하고, 수신된 사운드를 제한된 _sounds 목록에 저장하고, 제한에 도달하면 오래된 사운드를 삭제/폐기합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.PlayWav("C:\\UO Sounds\\alert.wav"));
    return null;
}
```

<a name="uo-playwav-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 파일/오류가 없으면 메시지가 표시되고 결과는 0입니다. 이 명령은 사운드가 끝날 때까지 기다리지 않으며 파일을 서버로 전송하지 않습니다.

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
        var accepted = UO.PlayWav("alert.wav");
        if (Truth(accepted == 0))
        {
            UO.Print("Audio file could not be played");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-playwav-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-playwav-uoplaywavfile--uoplaywavany"></a>
#### `UO.PlayWav(file)` — `UO.PlayWav(Any)`

**매개변수:** `file` (Any/String)

**결과:** `int` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-8#helper-8747d5e23e05a90a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlayWav`](KO-Runtime-Helpers-C#helper-c05195e3122cc807): `bridge.PlayWav(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "playwav": return new InjectionValue(bridge.PlayWav(Text(0)));
```

<a name="uo-playwav-uoplaywavfile--uoplaywavstring"></a>
#### `UO.PlayWav(file)` — `UO.PlayWav(String)`

**매개변수:** `file` (Any/String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.PlayWav`](KO-Runtime-Helpers-0#helper-0c56c2e0e2c64b21).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlayWav`](KO-Runtime-Helpers-C#helper-c05195e3122cc807): `bridge.PlayWav(file)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int PlayWav(string file) => bridge.PlayWav(file);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setseason"></a>
## UO.SetSeason

[Українська](UO-Topic-sound-visual-environment#uosetseason) · [Русский](RU-UO-Topic-sound-visual-environment#uosetseason) · [English](EN-UO-Topic-sound-visual-environment#uosetseason) · [Deutsch](DE-UO-Topic-sound-visual-environment#uosetseason) · [Français](FR-UO-Topic-sound-visual-environment#uosetseason) · [Italiano](IT-UO-Topic-sound-visual-environment#uosetseason) · [Español](ES-UO-Topic-sound-visual-environment#uosetseason) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uosetseason) · [日本語](JA-UO-Topic-sound-visual-environment#uosetseason) · [한국어](KO-UO-Topic-sound-visual-environment#uosetseason)

<a name="uo-setseason-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetSeason(object? season);
```

표시된 계절을 로컬에서 변경합니다.

<a name="uo-setseason-매개변수"></a>
### 매개변수

- `season` - int: 0..4; 0/위 4 아래의 값은 가장 가까운 경계로 제한됩니다. 숫자는 클라이언트의 열거형 시즌에 해당합니다.

<a name="uo-setseason-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-setseason-동작"></a>
### 동작

- Bridge.SetSeason는 _world.ChangeSeason((Season)clamp(season,0,4), -1)를 호출합니다. 이것은 클라이언트의 세계를 보여주는 것이지, 서버 시즌을 변경하라는 요청이 아닙니다.
- 서버 데이터로 인해 나중에 시즌이 다시 변경될 수 있습니다. 이 명령은 지도, 서버 날씨 또는 달력 날짜를 변경하지 않습니다.

<a name="uo-setseason-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-setseason-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetSeason");
UO.SetSeason(0);
```

<a name="uo-setseason-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 표시된 계절을 로컬에서 변경합니다.

```csharp
UO.SetSeason(0);
```

<a name="uo-setseason-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Bridge.SetSeason는 _world.ChangeSeason((Season)clamp(season,0,4), -1)를 호출합니다. 이것은 클라이언트의 세계를 보여주는 것이지, 서버 시즌을 변경하라는 요청이 아닙니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSeason(4);
    return null;
}
```

<a name="uo-setseason-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 서버 데이터로 인해 나중에 시즌이 다시 변경될 수 있습니다. 이 명령은 지도, 서버 날씨 또는 달력 날짜를 변경하지 않습니다.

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
        UO.SetSeason(99);
        UO.Print("Season clamped to 4");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setseason-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-setseason-uosetseasonseason--uosetseasonany"></a>
#### `UO.SetSeason(season)` — `UO.SetSeason(Any)`

**매개변수:** `season` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-5#helper-58f150932377d959).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSeason`](KO-Runtime-Helpers-1#helper-1a8ab3f50f01fd2c): `bridge.SetSeason(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setseason": bridge.SetSeason(Arg(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-sound"></a>
## UO.Sound

[Українська](UO-Topic-sound-visual-environment#uosound) · [Русский](RU-UO-Topic-sound-visual-environment#uosound) · [English](EN-UO-Topic-sound-visual-environment#uosound) · [Deutsch](DE-UO-Topic-sound-visual-environment#uosound) · [Français](FR-UO-Topic-sound-visual-environment#uosound) · [Italiano](IT-UO-Topic-sound-visual-environment#uosound) · [Español](ES-UO-Topic-sound-visual-environment#uosound) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uosound) · [日本語](JA-UO-Topic-sound-visual-environment#uosound) · [한국어](KO-UO-Topic-sound-visual-environment#uosound)

<a name="uo-sound-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Sound(object? soundId);
```

클라이언트 리소스의 ID에서 사운드를 재생합니다.

<a name="uo-sound-매개변수"></a>
### 매개변수

- `soundId` - int ID 음원 UO; WAV로의 경로나 기간이 아닙니다.

<a name="uo-sound-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-sound-동작"></a>
### 동작

- ExecuteLegacyManualAlias는 bridge.PlaySound를 호출합니다. 여기서 RequireGameView("PlaySound").Audio.PlaySound(sound)는 게임 스레드에서 실행됩니다.
- 오디오가 포함된 열린 그래픽 창이 필요합니다. 누락된 오류 GUI로 인해 통화가 종료될 수 있습니다. 이 void 명령은 재생 결과를 반환하지 않습니다. 로컬 파일의 경우 PlayWav을 사용하세요.

<a name="uo-sound-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-sound-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Sound");
UO.Sound(0x0040);
```

<a name="uo-sound-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 클라이언트 리소스의 ID에서 사운드를 재생합니다.

```csharp
UO.Sound(0x0040);
```

<a name="uo-sound-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias는 bridge.PlaySound를 호출합니다. 여기서 RequireGameView("PlaySound").Audio.PlaySound(sound)는 게임 스레드에서 실행됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var soundId = 0x0040;
    UO.Sound(soundId);
    return null;
}
```

<a name="uo-sound-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 오디오가 포함된 열린 그래픽 창이 필요합니다. 누락된 오류 GUI로 인해 통화가 종료될 수 있습니다. 이 단위 명령은 재생 결과를 반환하지 않습니다. 로컬 파일의 경우 PlayWav을 사용하세요.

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
        UO.Sound(0x0040);
        UO.Wait(250);
        UO.Print("Sound request made");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-sound-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-sound-uosoundsoundid--uosoundany"></a>
#### `UO.Sound(soundId)` — `UO.Sound(Any)`

**매개변수:** `soundId` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-3#helper-37309b211b6d5c48).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlaySound`](KO-Runtime-Helpers-A#helper-abbca7b8e344f051): `bridge.PlaySound(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "sound": bridge.PlaySound(Arg(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ticksanim"></a>
## UO.TicksAnim

[Українська](UO-Topic-sound-visual-environment#uoticksanim) · [Русский](RU-UO-Topic-sound-visual-environment#uoticksanim) · [English](EN-UO-Topic-sound-visual-environment#uoticksanim) · [Deutsch](DE-UO-Topic-sound-visual-environment#uoticksanim) · [Français](FR-UO-Topic-sound-visual-environment#uoticksanim) · [Italiano](IT-UO-Topic-sound-visual-environment#uoticksanim) · [Español](ES-UO-Topic-sound-visual-environment#uoticksanim) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uoticksanim) · [日本語](JA-UO-Topic-sound-visual-environment#uoticksanim) · [한국어](KO-UO-Topic-sound-visual-environment#uoticksanim)

<a name="uo-ticksanim-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.TicksAnim();
```

저장된 마크 TicksAnim를 읽습니다.

<a name="uo-ticksanim-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-ticksanim-반환값"></a>
### 반환값

int — 런타임 시작부터 10분의 1초 안에 UO.Timer를 표시합니다. 0 - 마크가 아직 설정되지 않았거나 처음 10분의 1초에 이벤트가 발생했습니다. 밀리초나 달력 시간이 아닙니다.

<a name="uo-ticksanim-동작"></a>
### 동작

- ticksAnim 필드를 반환합니다. Morph 또는 0이 아닌 결과 Move에 의해 업데이트됩니다. 모든 수동/서버 활동을 자동으로 관찰하는 것은 아닙니다. 명령 자체는 표시를 변경하지 않습니다.
- UO.Timer() - 이 표시는 10분의 1초 단위로 나이를 계산합니다. 마크는 서로 다른 런타임 간에 비교되지 않습니다.

<a name="uo-ticksanim-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-ticksanim-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.TicksAnim();
UO.Print("TicksAnim: " + Convert.ToString(result));
```

<a name="uo-ticksanim-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 저장된 마크 TicksAnim를 읽습니다.

```csharp
var stamp = UO.TicksAnim();
UO.Print(stamp);
```

<a name="uo-ticksanim-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ticksAnim 필드를 반환합니다. Morph 또는 0이 아닌 결과 Move에 의해 업데이트됩니다. 모든 수동/서버 활동을 자동으로 관찰하는 것은 아닙니다. 명령 자체는 표시를 변경하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var stamp = UO.TicksAnim();
    var ageTenths = UO.Timer() - stamp;
    UO.Print(ageTenths);
    return null;
}
```

<a name="uo-ticksanim-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- UO.Timer() - 이 표시는 10분의 1초 단위로 나이를 계산합니다. 마크는 서로 다른 런타임 간에 비교되지 않습니다.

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
        var before = UO.TicksAnim();
        UO.Wait(250);
        var after = UO.TicksAnim();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ticksanim-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-ticksanim-uoticksanim--uoticksanim"></a>
#### `UO.TicksAnim()` — `UO.TicksAnim()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.TicksAnim`](KO-Runtime-Helpers-9#helper-957d579448ef70b2).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int TicksAnim() => ticksAnim;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
