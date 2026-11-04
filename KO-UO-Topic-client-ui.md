[Українська](UO-Topic-client-ui) · [Русский](RU-UO-Topic-client-ui) · [English](EN-UO-Topic-client-ui) · [Deutsch](DE-UO-Topic-client-ui) · [Français](FR-UO-Topic-client-ui) · [Italiano](IT-UO-Topic-client-ui) · [Español](ES-UO-Topic-client-ui) · [繁體中文](ZH-TW-UO-Topic-client-ui) · [日本語](JA-UO-Topic-client-ui) · [한국어](KO-UO-Topic-client-ui)

# 클라이언트 UI

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

메시지, 서비스 창, 개체 표시 및 열기 IDE를 표시합니다. 이 단계는 서버에 음성을 보내는 것을 대체하지 않습니다.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| Print | [UO.Print](KO-UO-Topic-client-ui#uoprint-1) |
| ClientPrint | [UO.ClientPrint](KO-UO-Topic-client-ui#uoclientprint) |
| Info Window | [UO.FillInfoWindow](KO-UO-Topic-client-ui#uofillinfowindow-1) · [UO.ClearInfoWindow](KO-UO-Topic-client-ui#uoclearinfowindow) · [UO.FillNewWindow](KO-UO-Topic-client-ui#uofillnewwindow) |
| Text Window | [UO.TextOpen](KO-UO-Topic-client-ui#uotextopen) · [UO.TextPrint](KO-UO-Topic-client-ui#uotextprint) · [UO.TextClear](KO-UO-Topic-client-ui#uotextclear) · [UO.TextClose](KO-UO-Topic-client-ui#uotextclose) |
| 단순검프 | [UO.CloseSimpleGump](KO-UO-Topic-client-ui#uoclosesimplegump) |
| Close UI Window | [UO.CloseClientUIWindow](KO-UO-Topic-client-ui#uocloseclientuiwindow) |
| Circle Transparency | [UO.CircleTrans](KO-UO-Topic-client-ui#uocircletrans) |
| Show Z | [UO.SetShowZ](KO-UO-Topic-client-ui#uosetshowz) |
| Open IDE | [UO.OpenIDE](KO-UO-Topic-client-ui#uoopenide) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 메시지

[UO.Print](KO-UO-Topic-client-ui#uoprint-1) · [UO.ClientPrint](KO-UO-Topic-client-ui#uoclientprint) · [UO.ClientPrintEx](KO-UO-Topic-client-ui#uoclientprintex) · [UO.CharPrint](KO-UO-Topic-client-ui#uocharprint) · [UO.ColorPrint](KO-UO-Topic-client-ui#uocolorprint) · [UO.ConsolePrint](KO-UO-Topic-client-ui#uoconsoleprint) · [UO.ServerPrint](KO-UO-Topic-client-ui#uoserverprint) · [UO.SetSilentMode](KO-UO-Topic-client-ui#uosetsilentmode) · [UO.ConColor](KO-UO-Topic-client-ui#uoconcolor) · [UO.FontColor](KO-UO-Topic-client-ui#uofontcolor)

### 윈도우

[UO.ClearInfoWindow](KO-UO-Topic-client-ui#uoclearinfowindow) · [UO.FillInfoWindow](KO-UO-Topic-client-ui#uofillinfowindow-1) · [UO.FillNewWindow](KO-UO-Topic-client-ui#uofillnewwindow) · [UO.TextOpen](KO-UO-Topic-client-ui#uotextopen) · [UO.TextClear](KO-UO-Topic-client-ui#uotextclear) · [UO.TextClose](KO-UO-Topic-client-ui#uotextclose) · [UO.TextPrint](KO-UO-Topic-client-ui#uotextprint) · [UO.CloseSimpleGump](KO-UO-Topic-client-ui#uoclosesimplegump) · [UO.CloseClientUIWindow](KO-UO-Topic-client-ui#uocloseclientuiwindow) · [UO.ShowJournal](KO-UO-Topic-client-ui#uoshowjournal) · [UO.OpenIDE](KO-UO-Topic-client-ui#uoopenide) · [UO.HelpRequest](KO-UO-Topic-client-ui#uohelprequest) · [UO.ActivateHandle](KO-UO-Topic-client-ui#uoactivatehandle) · [UO.CloseHandle](KO-UO-Topic-client-ui#uoclosehandle) · [UO.Snap](KO-UO-Topic-client-ui#uosnap)

### 객체 표시

[UO.Hide](KO-UO-Topic-client-ui#uohide) · [UO.ClientHide](KO-UO-Topic-client-ui#uoclienthide) · [UO.ClientMarkChar](KO-UO-Topic-client-ui#uoclientmarkchar) · [UO.CircleTrans](KO-UO-Topic-client-ui#uocircletrans) · [UO.SetShowZ](KO-UO-Topic-client-ui#uosetshowz) · [UO.Morph](KO-UO-Topic-client-ui#uomorph)

### 피규어

[UO.AddFigure](KO-UO-Topic-client-ui#uoaddfigure) · [UO.UpdateFigure](KO-UO-Topic-client-ui#uoupdatefigure) · [UO.RemoveFigure](KO-UO-Topic-client-ui#uoremovefigure) · [UO.ClearFigures](KO-UO-Topic-client-ui#uoclearfigures)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.Print

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-client-ui#uoprint-1)

```csharp
var processed = 12;
UO.Print("Processed item entries: " + Convert.ToString(processed), 0x0044);
```

### UO.FillInfoWindow

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-client-ui#uofillinfowindow-1)

```csharp
UO.FillInfoWindow("Status ready");
```

## 전체 명령 참조

---

<a name="uo-activatehandle"></a>
## UO.ActivateHandle

[Українська](UO-Topic-client-ui#uoactivatehandle) · [Русский](RU-UO-Topic-client-ui#uoactivatehandle) · [English](EN-UO-Topic-client-ui#uoactivatehandle) · [Deutsch](DE-UO-Topic-client-ui#uoactivatehandle) · [Français](FR-UO-Topic-client-ui#uoactivatehandle) · [Italiano](IT-UO-Topic-client-ui#uoactivatehandle) · [Español](ES-UO-Topic-client-ui#uoactivatehandle) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoactivatehandle) · [日本語](JA-UO-Topic-client-ui#uoactivatehandle) · [한국어](KO-UO-Topic-client-ui#uoactivatehandle)

<a name="uo-activatehandle-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.ActivateHandle();
```

Windows/SDL에 현재 클라이언트 창을 앞으로 가져오도록 요청합니다. 논쟁이나 결과가 없습니다. 이는 아이템, 스킬 또는 대상 애플리케이션이 아닌 창 명령입니다. 실제 초점은 창 시스템에 따라 다릅니다.

<a name="uo-activatehandle-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-activatehandle-반환값"></a>
### 반환값

`void`. 호출은 창 활성화만을 요청합니다. 윈도우 시스템이 그것을 포그라운드로 가져온 것을 인정하지 않습니다.

<a name="uo-activatehandle-동작"></a>
### 동작

- 클라이언트는 SDL를 통해 게임 보기 창을 올립니다. 이 명령은 게임 패킷을 보내거나 월드에서 작업을 수행하지 않습니다. 최소화된 창이나 창 시스템의 제한으로 인해 실제 초점이 맞지 않을 수 있습니다.
- RequireGameView에는 Client.Game이 필요합니다. ClassicUO 그래픽 창이 열려 있지 않으면 브리지는 InvalidOperationException을 발생시킵니다. SDL_RaiseWindow는 기존 창을 올리도록 요청합니다. 초점에 대한 결정은 윈도우 시스템에 달려 있습니다.

<a name="uo-activatehandle-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-activatehandle-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.ActivateHandle");
UO.ActivateHandle();
```

<a name="uo-activatehandle-1-클라이언트-창을-전경으로-가져오도록-요청합니다---직접-스크립트"></a>
#### 1. 클라이언트 창을 전경으로 가져오도록 요청합니다. - 직접 스크립트

**매개변수와 실행 흐름:**

- 클라이언트 창을 전경으로 가져오도록 요청합니다.

```csharp
UO.ActivateHandle();
```

<a name="uo-activatehandle-2-게임에-연결하기-전에-창-포커스를-요청하지-마세요---스크립트-기능"></a>
#### 2. 게임에 연결하기 전에 창 포커스를 요청하지 마세요. - 스크립트 기능

**매개변수와 실행 흐름:**

- 게임에 연결하기 전에 창 포커스를 요청하지 마세요.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.ActivateHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-activatehandle-3-창-작업을-재사용-가능한-프로시저로-래핑합니다---스크립트-클래스"></a>
#### 3. 창 작업을 재사용 가능한 프로시저로 래핑합니다. - 스크립트 클래스

**매개변수와 실행 흐름:**

- 창 작업을 재사용 가능한 프로시저로 래핑합니다.
- 보조 프로시저를 통해 요청을 실행합니다.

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
        RunAction();
        return null;
    }

    void RunAction()
    {
        UO.ActivateHandle();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-activatehandle-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-activatehandle-uoactivatehandle--uoactivatehandle"></a>
#### `UO.ActivateHandle()` — `UO.ActivateHandle()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ActivateHandle`](KO-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoactivatehandle).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateHandle`](KO-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgeactivatehandle): `bridge.ActivateHandle()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void ActivateHandle() => bridge.ActivateHandle();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-addfigure"></a>
## UO.AddFigure

[Українська](UO-Topic-client-ui#uoaddfigure) · [Русский](RU-UO-Topic-client-ui#uoaddfigure) · [English](EN-UO-Topic-client-ui#uoaddfigure) · [Deutsch](DE-UO-Topic-client-ui#uoaddfigure) · [Français](FR-UO-Topic-client-ui#uoaddfigure) · [Italiano](IT-UO-Topic-client-ui#uoaddfigure) · [Español](ES-UO-Topic-client-ui#uoaddfigure) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoaddfigure) · [日本語](JA-UO-Topic-client-ui#uoaddfigure) · [한국어](KO-UO-Topic-client-ui#uoaddfigure)

<a name="uo-addfigure-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.AddFigure(object? figure);
```

ClassicUO 세계 지도에 지역 그림을 추가하고 해당 ID를 반환합니다. 수치는 클라이언트 측에 저장되며 게임 서버에는 통보되지 않습니다.

<a name="uo-addfigure-매개변수"></a>
### 매개변수

<a name="uo-addfigure-반환값"></a>
### 반환값

`int`는 추가된 수치의 양수 ID입니다. `0` 도형 데이터가 올바르지 않거나 카드가 추가를 거부하면 반환됩니다. 수신된 ID를 `UO.UpdateFigure` 또는 `UO.RemoveFigure`로 전송합니다.

<a name="uo-addfigure-동작"></a>
### 동작

- `WorldMapGump`에 대한 로컬 그림을 생성합니다. 선, 타원, 직사각형, 방향 화살표 및 텍스트가 지원됩니다. `fcWorld` 좌표는 지도 변환 및 축척을 따릅니다. `fcScreen`는 지도 창을 기준으로 측정됩니다. 선택한 면의 모양이 표시됩니다.

배열 형식: `[kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text]`. `kind`: `0` 선, `1` 타원, `2` 직사각형, `3` 방향 화살표, `4` 텍스트. `coord`: `0` world, `1` 화면. `color`는 Delphi `TColor`(`0x00BBGGRR`) 바이트 순서를 사용합니다. 세계 좌표와 `x2=0,y2=0`가 있는 화살표의 경우 시작점은 현재 문자입니다. 호환성을 위해 기존 `brushColor` 및 `brushStyle`가 채택되었습니다. 시각적 음영은 Delphi와의 완전한 일치를 보장하지 않습니다.

그림은 삭제/제거되거나 프로세스가 종료될 때까지 클라이언트 컬렉션에 남아 있습니다. 패싯을 변경하면 다른 패싯에 속한 수치만 숨겨집니다.
- 최소 9 필드가 허용됩니다. worldNum가 없으면 현재 카드가 사용됩니다. 텍스트가 없으면 빈 문자열이 사용됩니다. 종류는 0..4, coord - 0..1로 제한됩니다. 다른 의미는 0을 제공합니다. 음수 worldNum는 모든 패싯에 표시할 수 있습니다. ID 카운터는 SetYokoMapFigure가 확인되기 전에 증가하므로 거부된 부분이 ID에 공백을 남길 수 있습니다. 수집 WorldMapGump 정적 진행 중; 한 관리자의 일반 스크립트는 공통 영구 런타임 상태를 사용합니다.
- brushColor 및 brushStyle는 항목에 저장되지만 현재 렌더러에서는 이를 사용하지 않습니다. 선과 직사각형은 윤곽선으로 그려집니다. 타원은 32 세그먼트로 구성됩니다. 텍스트 서명은 kind=4;에 대해서만 그려집니다. 다른 종류는 출력하지 않습니다. 색상은 COLORREF 0x00BBGGRR 형식으로 윤곽선을 지정합니다.

<a name="uo-addfigure-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-addfigure-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.AddFigure(new object?[] { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-addfigure-1-게임-맵의-빨간색-직사각형-윤곽선---직접-스크립트"></a>
#### 1. 게임 맵의 빨간색 직사각형 윤곽선 - 직접 스크립트

**매개변수와 실행 흐름:**

- kind=2 빨간색 윤곽선을 그립니다. 값이 Area인 텍스트 필드가 저장되지만 이 종류의 경우 레이블이 그려지지 않습니다. 텍스트는 kind=4를 출력합니다.

```csharp
dynamic[] fig = new dynamic[checked((int)(11) + 1)];
fig[0] = 2;
fig[1] = 0;
fig[2] = UO.GetX("self")-3;
fig[3] = UO.GetY("self")-3;
fig[4] = UO.GetX("self")+3;
fig[5] = UO.GetY("self")+3;
fig[6] = 0;
fig[7] = 1;
fig[8] = 255;
fig[9] = UO.WorldNum();
fig[10] = "Area";
var figureId = UO.AddFigure(fig);
```

<a name="uo-addfigure-2-캐릭터에서-게임-맵의-한-지점으로의-화살표---스크립트-기능"></a>
#### 2. 캐릭터에서 게임 맵의 한 지점으로의 화살표 - 스크립트 기능

**매개변수와 실행 흐름:**

- world 좌표 및 x2=0,y2=0를 사용하면 화살표의 원점은 그릴 때 캐릭터의 위치에서 가져옵니다. kind=3에 대해 East 값이 있는 텍스트는 출력되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] dirFig = new dynamic[checked((int)(11) + 1)];
    dirFig[0] = 3;
    dirFig[1] = 0;
    dirFig[2] = UO.GetX("self") + 10;
    dirFig[3] = UO.GetY("self");
    dirFig[4] = 0;
    dirFig[5] = 0;
    dirFig[6] = 0;
    dirFig[7] = 1;
    dirFig[8] = 65280;
    dirFig[9] = UO.WorldNum();
    dirFig[10] = "East";
    var arrowId = UO.AddFigure(dirFig);
    return null;
}
```

<a name="uo-addfigure-3-현재-패싯의-두-점-사이에-파란색-선을-만듭니다---스크립트-클래스"></a>
#### 3. 현재 패싯의 두 점 사이에 파란색 선을 만듭니다. - 스크립트 클래스

**매개변수와 실행 흐름:**

- 현재 패싯의 두 점 사이에 파란색 선을 만듭니다.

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
        dynamic[] lineFig = new dynamic[checked((int)(11) + 1)];
        lineFig[0] = 0;
        lineFig[1] = 0;
        lineFig[2] = UO.GetX("self");
        lineFig[3] = UO.GetY("self");
        lineFig[4] = UO.GetX("self") + 8;
        lineFig[5] = UO.GetY("self");
        lineFig[6] = 0;
        lineFig[7] = 1;
        lineFig[8] = 16711680;
        lineFig[9] = UO.WorldNum();
        lineFig[10] = "";
        var lineId = UO.AddFigure(lineFig);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-addfigure-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-addfigure-uoaddfigurefigure--uoaddfigureany"></a>
#### `UO.AddFigure(figure)` — `UO.AddFigure(Any)`

**매개변수:** `figure` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`](KO-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytrymapfigurearg): `TryMapFigureArg(0, out int[] figure, out string figureText)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`](KO-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgesetmapfigure): `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::SerializeMapFigure`](KO-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityserializemapfigure): `SerializeMapFigure(figure, figureText)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "addfigure":

                {

                    if (!TryMapFigureArg(0, out int[] figure, out string figureText))

                        return InjectionValue.Zero;

                    int id = state.NextMapFigureId++;

                    if (bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText) == 0)

                        return InjectionValue.Zero;

                    state.MapFigures[id] = SerializeMapFigure(figure, figureText);

                    return new InjectionValue(id);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-charprint"></a>
## UO.CharPrint

[Українська](UO-Topic-client-ui#uocharprint) · [Русский](RU-UO-Topic-client-ui#uocharprint) · [English](EN-UO-Topic-client-ui#uocharprint) · [Deutsch](DE-UO-Topic-client-ui#uocharprint) · [Français](FR-UO-Topic-client-ui#uocharprint) · [Italiano](IT-UO-Topic-client-ui#uocharprint) · [Español](ES-UO-Topic-client-ui#uocharprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uocharprint) · [日本語](JA-UO-Topic-client-ui#uocharprint) · [한국어](KO-UO-Topic-client-ui#uocharprint)

<a name="uo-charprint-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.CharPrint(object? color, object? msg);
void UO.CharPrint(object? id, object? color, object? msg);
```

로드된 개체 위에 사용자에게만 표시되는 비문(예: 선택한 대상의 표시 또는 캐릭터 위의 경고)을 만듭니다. 이것은 캐릭터의 말이나 게임창 하단의 메시지가 아닙니다.

<a name="uo-charprint-매개변수"></a>
### 매개변수

- `id`는 graphic/type 또는 좌표가 아닌 객체의 일련번호입니다. 3인수 형식의 UO.CharPrint은 self, lasttarget 및 저장된 개체 이름도 이해합니다. UO.ClientPrintEx의 SenderID에는 UO.Hex2Int(UO.GetSerial("self")와 같은 숫자를 사용하세요. 문자열 별칭은 개체로 확인되지 않습니다.
- `color`는 UO hue이고, RGB는 아닙니다. 숫자의 최하위 16 비트가 사용됩니다. 0x0044는 예시입니다. -1은 "모든 색상"을 의미하는 것이 아니라 0xFFFF이 됩니다. 여기서는 ConColor 색상이 사용되지 않습니다.

<a name="uo-charprint-반환값"></a>
### 반환값

반환 유형이 `void`인 메서드에 대한 호출은 독립 실행형 문 C#로 작성됩니다. 결과를 할당하거나 확인할 수 없습니다. 명세서를 작성한다고 해서 게임 서버의 확인이 이루어지는 것은 아닙니다.

<a name="uo-charprint-동작"></a>
### 동작

- 개체는 로드된 세계에 존재해야 하며 삭제되어서는 안 됩니다. 빈 텍스트나 누락된 대상은 그려지지 않습니다. 이 명령은 서버에서 개체를 다운로드하지 않습니다. 서버와 다른 플레이어는 이 메시지를 받지 않습니다. 게임 창이 없으면 세계에서 비문을 볼 수 없습니다. 이는 관리자의 syslog를 대체하지 않습니다.
- UO.CharPrint(color, msg)는 자신의 캐릭터를 선택합니다. UO.CharPrint(id, color, msg)는 지정된 개체를 선택합니다. 두 형식 모두 3 글꼴을 사용합니다. UO.ClientPrintEx에는 SenderID, Color, Font, Text 순서로 네 가지 인수가 모두 필요합니다.
- 글꼴 번호는 포인트 크기나 Windows 글꼴 이름이 아닌 UO입니다. 숫자는 0..255 범위로 제한됩니다. 특정 글꼴의 사용 가능 여부는 게임 파일에 따라 다릅니다. 예에서 3는 일반 글꼴 번호입니다.
- GetSerial는 16진수 문자열을 반환합니다. Hex2Int는 숫자 0와 비교하기 전에 int로 바꿉니다. 문자열 "0x00000000"은 숫자 0로 확인할 수 없습니다.
- [UO.Print](KO-UO-Topic-client-ui#uoprint-1) · [UO.CharPrint](KO-UO-Topic-client-ui#uocharprint) · [UO.ClientPrintEx](KO-UO-Topic-client-ui#uoclientprintex) · [UO.AddToSystemJournalEx](KO-UO-Topic-journal#uoaddtosystemjournalex)

<a name="uo-charprint-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-charprint-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.CharPrint");
UO.CharPrint(0x0044, "Ready");
```

<a name="uo-charprint-1-uocharprint---1---직접-스크립트"></a>
#### 1. UO.CharPrint - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- 첫 번째 형식 CharPrint는 해당 문자 위에 Ready를 배치합니다. ClientPrintEx는 UO.Hex2Int(UO.GetSerial("self")를 통해 serial를 수신하고 해당 글꼴을 명시적으로 3에 전달합니다. 비문에는 게임 모드가 포함되어 있지 않습니다.
- GetSerial는 16진수 문자열을 반환합니다. Hex2Int는 숫자 0와 비교하기 전에 int로 바꿉니다. 문자열 "0x00000000"은 숫자 0로 확인할 수 없습니다.

```csharp
UO.CharPrint(0x0044, "Ready");
```

<a name="uo-charprint-2-uocharprint--2--스크립트-기능"></a>
#### 2. UO.CharPrint — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- target — 마지막 타겟의 serial. 0은 이 예에서 태그할 사람이 없음을 의미합니다. 선택된 대상 - 로컬 서명만: 대상은 공격받지 않으며 활성 서버 대상은 채워지지 않습니다.
- GetSerial는 16진수 문자열을 반환합니다. Hex2Int는 숫자 0와 비교하기 전에 int로 바꿉니다. 문자열 "0x00000000"은 숫자 0로 확인할 수 없습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.Hex2Int(UO.GetSerial("lasttarget"));
    if (Truth(target != 0))
    {
        UO.CharPrint(target, 0x0044, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-charprint-3-uocharprint---3---시나리오-수업"></a>
#### 3. UO.CharPrint - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- ShowWeightWarning는 아래에 전체 선언되어 있습니다. 그녀는 체중을 알려진 양의 한계와 비교하고 과부하가 걸린 경우에만 캐릭터 위에 글을 씁니다. 아무것도 버리지 않습니다. Convert.ToString는 가중치를 텍스트로 변환합니다.
- GetSerial는 16진수 문자열을 반환합니다. Hex2Int는 숫자 0와 비교하기 전에 int로 바꿉니다. 문자열 "0x00000000"은 숫자 0로 확인할 수 없습니다.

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
        ShowWeightWarning(UO.Weight(), UO.MaxWeight());
        return null;
    }

    void ShowWeightWarning(dynamic weight, dynamic maximum)
    {
        if (Truth(maximum > 0) && Truth(weight >= maximum))
        {
            UO.CharPrint(UO.Hex2Int(UO.GetSerial("self")), 0x0044, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-charprint-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-charprint-uocharprintcolor-msg--uocharprintintegerstring"></a>
#### `UO.CharPrint(color, msg)` — `UO.CharPrint(Integer,String)`

**매개변수:** `color` (Integer/String), `msg` (String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](KO-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuocharprint).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](KO-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuocharprint): `CharPrint(bridge.Self, color, msg)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int color, string msg) => CharPrint(bridge.Self, color, msg);
```

<a name="uo-charprint-uocharprintcolor-msg--uocharprintstringstring"></a>
#### `UO.CharPrint(color, msg)` — `UO.CharPrint(String,String)`

**매개변수:** `color` (Integer/String), `msg` (String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](KO-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuocharprint).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](KO-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuocharprint): `CharPrint(bridge.Self, NumberConversions.ToInt(color), msg)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-9#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(color)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(string color, string msg) => CharPrint(bridge.Self, NumberConversions.ToInt(color), msg);
```

<a name="uo-charprint-uocharprintid-color-msg--uocharprintanyanyany"></a>
#### `UO.CharPrint(id, color, msg)` — `UO.CharPrint(Any,Any,Any)`

**매개변수:** `id` (Any/Integer), `color` (Any/Integer), `msg` (Any/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](KO-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuocharprint).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](KO-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuocharprint): `CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(color)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(InjectionValue id, InjectionValue color, InjectionValue msg) 

            => CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg);
```

<a name="uo-charprint-uocharprintid-color-msg--uocharprintintegerintegerstring"></a>
#### `UO.CharPrint(id, color, msg)` — `UO.CharPrint(Integer,Integer,String)`

**매개변수:** `id` (Any/Integer), `color` (Any/Integer), `msg` (Any/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](KO-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuocharprint).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrint`](KO-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgecharprint): `bridge.CharPrint(id, color, msg)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int id, int color, string msg) => bridge.CharPrint(id, color, msg);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-circletrans"></a>
## UO.CircleTrans

[Українська](UO-Topic-client-ui#uocircletrans) · [Русский](RU-UO-Topic-client-ui#uocircletrans) · [English](EN-UO-Topic-client-ui#uocircletrans) · [Deutsch](DE-UO-Topic-client-ui#uocircletrans) · [Français](FR-UO-Topic-client-ui#uocircletrans) · [Italiano](IT-UO-Topic-client-ui#uocircletrans) · [Español](ES-UO-Topic-client-ui#uocircletrans) · [繁體中文](ZH-TW-UO-Topic-client-ui#uocircletrans) · [日本語](JA-UO-Topic-client-ui#uocircletrans) · [한국어](KO-UO-Topic-client-ui#uocircletrans)

<a name="uo-circletrans-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.CircleTrans();
void UO.CircleTrans(object? enabled);
```

활성 프로필의 투명도 원 설정을 읽거나 변경합니다.

<a name="uo-circletrans-매개변수"></a>
### 매개변수

- `enabled` - int: 0 비활성화, 0이 아닌 값은 활성화됩니다. 인수가 없으면 설정은 읽기 전용입니다.

<a name="uo-circletrans-반환값"></a>
### 반환값

인수 없음 int 1/0; 인수가 있는 양식은 null을 반환합니다.

<a name="uo-circletrans-동작"></a>
### 동작

- 프로필 없이 읽으면 0이 표시됩니다. 프로필이 없는 항목은 오류를 인쇄합니다. 프로필이 있으면 UseCircleOfTransparency를 변경하고 프로필을 저장합니다. 이는 클라이언트의 시각적 사용자 정의입니다.

<a name="uo-circletrans-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-circletrans-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.CircleTrans();
UO.Print("CircleTrans: " + Convert.ToString(result));
```

<a name="uo-circletrans-1-읽기-설정---직접-스크립트"></a>
#### 1. 읽기 설정 - 직접 스크립트

**매개변수와 실행 흐름:**

- 읽어도 프로필은 변경되지 않습니다.

```csharp
var enabled = UO.CircleTrans();
UO.Print(Convert.ToString(enabled));
```

<a name="uo-circletrans-2-투명도-활성화---스크립트-기능"></a>
#### 2. 투명도 활성화 - 스크립트 기능

**매개변수와 실행 흐름:**

- 녹음 시 투명도 원이 켜진 상태로 유지됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CircleTrans(1);
    return null;
}
```

<a name="uo-circletrans-3-이전-값-복원---스크립트-클래스"></a>
#### 3. 이전 값 복원 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 임시 설정 변경 후 저장된 플래그가 복원됩니다.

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
        var previous = UO.CircleTrans();
        UO.CircleTrans(0);
        UO.CircleTrans(previous);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-circletrans-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-circletrans-uocircletrans--uocircletrans"></a>
#### `UO.CircleTrans()` — `UO.CircleTrans()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.CircleTrans`](KO-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuocircletrans).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`](KO-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgecircletrans): `bridge.CircleTrans()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int CircleTrans() => bridge.CircleTrans();
```

<a name="uo-circletrans-uocircletransenabled--uocircletransinteger"></a>
#### `UO.CircleTrans(enabled)` — `UO.CircleTrans(Integer)`

**매개변수:** `enabled` (Integer)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.CircleTrans`](KO-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuocircletrans).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`](KO-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgecircletrans): `bridge.CircleTrans(enabled)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void CircleTrans(int enabled) => bridge.CircleTrans(enabled);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearfigures"></a>
## UO.ClearFigures

[Українська](UO-Topic-client-ui#uoclearfigures) · [Русский](RU-UO-Topic-client-ui#uoclearfigures) · [English](EN-UO-Topic-client-ui#uoclearfigures) · [Deutsch](DE-UO-Topic-client-ui#uoclearfigures) · [Français](FR-UO-Topic-client-ui#uoclearfigures) · [Italiano](IT-UO-Topic-client-ui#uoclearfigures) · [Español](ES-UO-Topic-client-ui#uoclearfigures) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoclearfigures) · [日本語](JA-UO-Topic-client-ui#uoclearfigures) · [한국어](KO-UO-Topic-client-ui#uoclearfigures)

<a name="uo-clearfigures-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.ClearFigures();
```

모든 사용자 정의 지도 모양과 해당 런타임 항목을 삭제합니다.

<a name="uo-clearfigures-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-clearfigures-반환값"></a>
### 반환값

void - 반환 값이 없습니다.

<a name="uo-clearfigures-동작"></a>
### 동작

- WorldMapGump.ClearYokoMapFigures 및 상태.MapFigures를 지웁니다. 기본 지도와 UserStatics는 변경되지 않습니다.
- ClearYokoMapFigures는 진행 중인 WorldMapGump의 정적 수집을 지운 다음, 명령은 MapFigures의 런타임 상태를 지웁니다. 이 정리 범위는 호출 스크립트의 이름뿐만 아니라 전체 클라이언트 컬렉션에 의해 결정됩니다.
- 일반 맞춤 지도 라벨(userMarkers.usr)은 유지됩니다.

<a name="uo-clearfigures-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-clearfigures-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.ClearFigures");
UO.ClearFigures();
```

<a name="uo-clearfigures-1-상태-지우기---직접-스크립트"></a>
#### 1. 상태 지우기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 모든 사용자 정의 지도 모양과 해당 런타임 항목을 삭제합니다.

```csharp
UO.ClearFigures();
```

<a name="uo-clearfigures-2-설정-후-지우기---스크립트-기능"></a>
#### 2. 설정 후 지우기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 현재 지도에 대한 로컬 모양을 만든 다음 모든 사용자 정의 모양을 삭제합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] figure = new dynamic[checked((int)(9) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = figure[2] + 1;
    figure[5] = figure[3] + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    var figureId = UO.AddFigure(figure);
    UO.ClearFigures();
    return null;
}
```

<a name="uo-clearfigures-3-재제거---스크립트-클래스"></a>
#### 3. 재제거 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.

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
        UO.ClearFigures();
        UO.ClearFigures();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearfigures-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-clearfigures-uoclearfigures--uoclearfigures"></a>
#### `UO.ClearFigures()` — `UO.ClearFigures()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMapFigures`](KO-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgeclearmapfigures): `bridge.ClearMapFigures()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "clearfigures":

                    bridge.ClearMapFigures();

                    state.MapFigures.Clear();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearinfowindow"></a>
## UO.ClearInfoWindow

[Українська](UO-Topic-client-ui#uoclearinfowindow) · [Русский](RU-UO-Topic-client-ui#uoclearinfowindow) · [English](EN-UO-Topic-client-ui#uoclearinfowindow) · [Deutsch](DE-UO-Topic-client-ui#uoclearinfowindow) · [Français](FR-UO-Topic-client-ui#uoclearinfowindow) · [Italiano](IT-UO-Topic-client-ui#uoclearinfowindow) · [Español](ES-UO-Topic-client-ui#uoclearinfowindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoclearinfowindow) · [日本語](JA-UO-Topic-client-ui#uoclearinfowindow) · [한국어](KO-UO-Topic-client-ui#uoclearinfowindow)

<a name="uo-clearinfowindow-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.ClearInfoWindow();
```

클라이언트 텍스트 창의 줄을 지웁니다.

<a name="uo-clearinfowindow-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-clearinfowindow-반환값"></a>
### 반환값

void - 반환 값이 없습니다.

<a name="uo-clearinfowindow-동작"></a>
### 동작

- TextClear 버퍼를 지웁니다. 창이 열려 있으면 빈 내용으로 업데이트합니다. 창이 반드시 닫히는 것은 아닙니다.

<a name="uo-clearinfowindow-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-clearinfowindow-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.ClearInfoWindow");
UO.ClearInfoWindow();
```

<a name="uo-clearinfowindow-1-상태-지우기---직접-스크립트"></a>
#### 1. 상태 지우기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 클라이언트 텍스트 창의 줄을 지웁니다.

```csharp
UO.ClearInfoWindow();
```

<a name="uo-clearinfowindow-2-설정-후-지우기---스크립트-기능"></a>
#### 2. 설정 후 지우기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이전에 추가한 텍스트 창 줄을 지웁니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FillInfoWindow("status");
    UO.ClearInfoWindow();
    return null;
}
```

<a name="uo-clearinfowindow-3-재제거---스크립트-클래스"></a>
#### 3. 재제거 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.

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
        UO.ClearInfoWindow();
        UO.ClearInfoWindow();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearinfowindow-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-clearinfowindow-uoclearinfowindow--uoclearinfowindow"></a>
#### `UO.ClearInfoWindow()` — `UO.ClearInfoWindow()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](KO-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgetextclear): `bridge.TextClear()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "clearinfowindow": bridge.TextClear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clienthide"></a>
## UO.ClientHide

[Українська](UO-Topic-client-ui#uoclienthide) · [Русский](RU-UO-Topic-client-ui#uoclienthide) · [English](EN-UO-Topic-client-ui#uoclienthide) · [Deutsch](DE-UO-Topic-client-ui#uoclienthide) · [Français](FR-UO-Topic-client-ui#uoclienthide) · [Italiano](IT-UO-Topic-client-ui#uoclienthide) · [Español](ES-UO-Topic-client-ui#uoclienthide) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoclienthide) · [日本語](JA-UO-Topic-client-ui#uoclienthide) · [한국어](KO-UO-Topic-client-ui#uoclienthide)

<a name="uo-clienthide-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.ClientHide(object? objID);
```

serial 로드된 아이템이나 ClassicUO 디스플레이의 기타 캐릭터(컨테이너, 종이인형, 장착된 아이템 포함)를 숨깁니다.

<a name="uo-clienthide-매개변수"></a>
### 매개변수

- `objID` — 로드된 특정 객체의 일련번호: int 또는 16진수/10진수 문자열. 이것은 graphic/type가 아닙니다. 저장된 이름은 GetSerial(이름)을 사용하세요. 매개변수는 필수입니다. 광경은 나타나지 않습니다.

<a name="uo-clienthide-반환값"></a>
### 반환값

int 1 브리지 명령을 전송한 후. 기록 결과는 객체의 존재를 확인하지 않습니다. 알 수 없는 serial 또는 self 브리지의 경우에도 실패를 출력하고 런타임은 1를 반환합니다. 이 값을 성공적인 숨기기 테스트로 사용하지 마십시오. 호환성 메타데이터에는 object?가 표시됩니다.

<a name="uo-clienthide-동작"></a>
### 동작

- 정확히 하나의 인수가 필요합니다. 마우스로 선택하려면 UO.Hide()를 사용하세요.
- Hide(serial)는 알려진 로드된 객체에 즉시 작동합니다. graphic/type 대신 특정 스택/항목의 serial를 전달하세요. 선택한 스택은 양에 관계없이 완전히 숨겨집니다.
- 항목은 컨테이너에 남아 있습니다. 수량, 소유자, 콘텐츠 및 서버 상태는 변경되지 않습니다. FindType/GetContent에서는 아직 찾을 수 있습니다. 숨기기는 검색 필터, 이월, 삭제, 숨기기 스킬 또는 서버 측 투명화가 아닙니다.
- 일반 컨테이너, 거래 창 및 전리품 그리드는 숨겨진 아이템을 그리지 않으며 클릭/드래그를 허용하지 않습니다. 동일한 로드된 개체가 사용 중인 동안 창이 다시 작성되고 다시 열릴 때 플래그가 유지됩니다.
- 장착한 아이템은 종이인형, 작은 슬롯, 캐릭터 이미지에서 사라집니다. 장착된 상태로 유지됩니다. 서버의 레이어, 갑옷 및 상태는 변경되지 않습니다. 숨겨진 가운이 더 이상 속옷과 겹치지 않습니다. 관리자의 캐릭터 이미지는 동일한 플래그를 사용하여 업데이트됩니다. 실제 장비 목록은 계속 사용 가능합니다.
- Hide는 자신의 캐릭터, 토지, 정적을 숨기지 않습니다. 존재하지 않는 serial는 메시지를 제공합니다. 가방 자체를 숨겨도 이미 열려 있는 콘텐츠 창은 닫히지 않으며, 포함된 각 항목이 자동으로 숨겨지지도 않습니다.
- 현재 API에는 별도의 숨기기 해제 명령이 없습니다. 숨기는 것은 로드된 객체 인스턴스에 속합니다. 클라이언트 세계에서 이를 제거하고 다시 로드하면(예: 다시 연결할 때) 플래그가 재설정됩니다. 단순히 상자를 닫거나 여는 것만으로는 아이템 반환이 보장되지 않습니다.

<a name="uo-clienthide-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-clienthide-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.ClientHide(0x40001234);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-clienthide-1-알려진-id로-항목-숨기기---직접-스크립트"></a>
#### 1. 알려진 ID로 항목 숨기기 - 직접 스크립트

**매개변수와 실행 흐름:**

- ObjID는 type가 아닌 특정 항목입니다. 디스플레이에서 사라지고 컨테이너에 남아 있습니다.

```csharp
var item = 0x40001234;
if (Truth(UO.Exists(item)))
{
    UO.ClientHide(item);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clienthide-2-발견된-스택-숨기기---스크립트-기능"></a>
#### 2. 발견된 스택 숨기기 - 스크립트 기능

**매개변수와 실행 흐름:**

- FindType는 backpack에서 원하는 색상의 graphic 0x0EED를 검색합니다. 반환된 serial는 ClientHide로 전송됩니다. 전체 스택이 완전히 숨겨집니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        UO.ClientHide(item);
        UO.Print("Amount is still: " + Convert.ToString(UO.GetQuantity(item)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clienthide-3-명명된-개체-사용---스크립트-클래스"></a>
#### 3. 명명된 개체 사용 - 스크립트 클래스

**매개변수와 실행 흐름:**

- GetSerial는 이전에 저장된 장식 이름을 확인합니다. 컨테이너를 여는 등 물품을 먼저 적재해야 합니다.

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
        var item = UO.GetSerial("decoration");
        if (Truth(UO.Exists(item)) && Truth(item != UO.GetSerial("self")))
        {
            UO.ClientHide(item);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clienthide-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-clienthide-uoclienthideobjid--uoclienthideany"></a>
#### `UO.ClientHide(objID)` — `UO.ClientHide(Any)`

**매개변수:** `objID` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`](KO-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgeclienthide): `bridge.ClientHide(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "clienthide": bridge.ClientHide(Arg(0)); return InjectionValue.True;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientmarkchar"></a>
## UO.ClientMarkChar

[Українська](UO-Topic-client-ui#uoclientmarkchar) · [Русский](RU-UO-Topic-client-ui#uoclientmarkchar) · [English](EN-UO-Topic-client-ui#uoclientmarkchar) · [Deutsch](DE-UO-Topic-client-ui#uoclientmarkchar) · [Français](FR-UO-Topic-client-ui#uoclientmarkchar) · [Italiano](IT-UO-Topic-client-ui#uoclientmarkchar) · [Español](ES-UO-Topic-client-ui#uoclientmarkchar) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoclientmarkchar) · [日本語](JA-UO-Topic-client-ui#uoclientmarkchar) · [한국어](KO-UO-Topic-client-ui#uoclientmarkchar)

<a name="uo-clientmarkchar-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.ClientMarkChar(object? actionIndex, object? id);
```

클라이언트 라벨 LastTarget 및/또는 LastAttack을 업데이트합니다.

<a name="uo-clientmarkchar-매개변수"></a>
### 매개변수

- `actionIndex` - int: 1 - LastTarget; 2 - LastAttack; 3 - 둘 다. 다른 값은 오류를 인쇄합니다.
- `id` — self/backpack/lasttarget/저장된 객체의 객체 일련번호 또는 지원되는 이름입니다. 숫자 문자열과 0x 문자열은 런타임에 의해 해결됩니다.

<a name="uo-clientmarkchar-반환값"></a>
### 반환값

void - 반환 값이 없습니다.

<a name="uo-clientmarkchar-동작"></a>
### 동작

- ClientMarkChar 서버 대상에 공격을 보내거나 응답하지 않고 저장된 대상을 수정합니다. 후속 명령은 새 레이블을 사용할 수 있습니다.

<a name="uo-clientmarkchar-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-clientmarkchar-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.ClientMarkChar");
UO.ClientMarkChar(1, "self");
```

<a name="uo-clientmarkchar-1-업데이트-lasttarget---직접-스크립트"></a>
#### 1. 업데이트 LastTarget - 직접 스크립트

**매개변수와 실행 흐름:**

- 저장된 대상은 나만의 캐릭터가 됩니다.

```csharp
UO.ClientMarkChar(1,"self");
```

<a name="uo-clientmarkchar-2-두-레이블-모두-업데이트---스크립트-기능"></a>
#### 2. 두 레이블 모두 업데이트 - 스크립트 기능

**매개변수와 실행 흐름:**

- 후자의 대상은 두 클라이언트 태그 모두에 사용됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.ClientMarkChar(3, target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientmarkchar-3-잘못된-작업---스크립트-클래스"></a>
#### 3. 잘못된 작업 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 0은 작업 세트의 일부가 아니며 오류 메시지가 표시됩니다.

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
        UO.ClientMarkChar(0, "self");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientmarkchar-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-clientmarkchar-uoclientmarkcharactionindex-id--uoclientmarkcharanyany"></a>
#### `UO.ClientMarkChar(actionIndex, id)` — `UO.ClientMarkChar(Any,Any)`

**매개변수:** `actionIndex` (Any), `id` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ClientMarkChar`](KO-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoclientmarkchar).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientMarkChar`](KO-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgeclientmarkchar): `bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(actionIndex)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void ClientMarkChar(InjectionValue actionIndex, InjectionValue id)

            => bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientprint"></a>
## UO.ClientPrint

[Українська](UO-Topic-client-ui#uoclientprint) · [Русский](RU-UO-Topic-client-ui#uoclientprint) · [English](EN-UO-Topic-client-ui#uoclientprint) · [Deutsch](DE-UO-Topic-client-ui#uoclientprint) · [Français](FR-UO-Topic-client-ui#uoclientprint) · [Italiano](IT-UO-Topic-client-ui#uoclientprint) · [Español](ES-UO-Topic-client-ui#uoclientprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoclientprint) · [日本語](JA-UO-Topic-client-ui#uoclientprint) · [한국어](KO-UO-Topic-client-ui#uoclientprint)

<a name="uo-clientprint-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.ClientPrint(object? text);
```

스크립트 진행 또는 중지 조건에 대한 로컬 메시지를 표시합니다. 보시다시피 다른 플레이어는 아닙니다.

<a name="uo-clientprint-매개변수"></a>
### 매개변수

<a name="uo-clientprint-반환값"></a>
### 반환값

반환 유형이 `void`인 메서드에 대한 호출은 독립 실행형 문 C#로 작성됩니다. 결과를 할당하거나 확인할 수 없습니다. 명세서를 작성한다고 해서 게임 서버의 확인이 이루어지는 것은 아닙니다.

<a name="uo-clientprint-동작"></a>
### 동작

- 메시지는 게임창 좌측하단과 로컬로그로 이동합니다. 출력 IDE에서 사본을 사용할 수 있습니다. 관리자의 일반 로그에서 스크립트 메시지 필터를 활성화하면 게임 창 없이 항목을 사용할 수 있습니다. 서버 시스템 메시지 필터는 그러한 레코드를 선택하지 않습니다. 네트워크 음성 패킷이 전송되지 않습니다. 머리 위의 비문에는 UO.CharPrint이 있습니다.
- `UO.Print`는 게임 메시지 로그에 새 항목을 추가합니다. 먼저 원하는 검색 문자열/결과를 읽거나 저장한 다음 진단 메시지를 기록합니다. 빠른 루프에서는 모든 반복이 아닌 변경 사항이 발생할 때 메시지를 기록합니다.
- 이 스크립트 런타임의 시스템 메시지 색상이 사용됩니다. 처음에는 0x0440, 변경됨 UO.ConColor. 이것은 로컬 항목입니다. 명령 이름은 서버로 보내는 것을 의미하지 않습니다.
- [UO.Print](KO-UO-Topic-client-ui#uoprint-1) · [UO.CharPrint](KO-UO-Topic-client-ui#uocharprint) · [UO.Say](KO-UO-Topic-speech-chat#uosay-1) · [UO.ConColor](KO-UO-Topic-client-ui#uoconcolor)

<a name="uo-clientprint-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-clientprint-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문이며 반환 값이 없습니다(`void`). 메시지 내용은 호출에 직접 표시됩니다.

```csharp
UO.ClientPrint("Hello from C#");
```

<a name="uo-clientprint-1-간략한-보고서---직접-스크립트"></a>
#### 1. 간략한 보고서 - 직접 스크립트

**매개변수와 실행 흐름:**

- 처리됨=12 — 이미 처리된 항목의 데모 수입니다. Convert.ToString를 문자열로 변환합니다. 이 예에서는 숫자만 보고합니다. 객체 자체를 전송하지는 않습니다.

```csharp
var processed = 12;
UO.ClientPrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-clientprint-2-과부하-경고---스크립트-기능"></a>
#### 2. 과부하 경고 - 스크립트 기능

**매개변수와 실행 흐름:**

- 캐릭터의 무게와 최대값을 읽어옵니다. 0/알 수 없는 최대값은 과부하로 간주되지 않습니다. 무게가 최대값보다 크면 한 줄이 인쇄되고 Main이 끝납니다. 물건은 버리지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ClientPrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientprint-3-중량-변경만-보고---스크립트-클래스"></a>
#### 3. 중량 변경만 보고 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Main은 가중치를 기억하고 1000 밀리초를 기다린 후 완전히 선언된 ReportWeight를 호출합니다. 보조자는 무게가 변경된 경우에만 인쇄하고 다음 점검을 위해 새 무게를 반환합니다. 그 자체로는 무한 루프를 생성하지 않습니다.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ClientPrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientprint-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-clientprint-uoclientprinttext--uoclientprintany"></a>
#### `UO.ClientPrint(text)` — `UO.ClientPrint(Any)`

**매개변수:** `text` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-4).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "addtojournal":

                case "addtosystemjournal":

                case "clientprint":

                    SystemMessage(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientprintex"></a>
## UO.ClientPrintEx

[Українська](UO-Topic-client-ui#uoclientprintex) · [Русский](RU-UO-Topic-client-ui#uoclientprintex) · [English](EN-UO-Topic-client-ui#uoclientprintex) · [Deutsch](DE-UO-Topic-client-ui#uoclientprintex) · [Français](FR-UO-Topic-client-ui#uoclientprintex) · [Italiano](IT-UO-Topic-client-ui#uoclientprintex) · [Español](ES-UO-Topic-client-ui#uoclientprintex) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoclientprintex) · [日本語](JA-UO-Topic-client-ui#uoclientprintex) · [한국어](KO-UO-Topic-client-ui#uoclientprintex)

<a name="uo-clientprintex-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.ClientPrintEx(object? senderID, object? color, object? font, object? text);
```

로드된 개체 위에 사용자에게만 표시되는 비문(예: 선택한 대상의 표시 또는 캐릭터 위의 경고)을 만듭니다. 이것은 캐릭터의 말이나 게임창 하단의 메시지가 아닙니다.

<a name="uo-clientprintex-매개변수"></a>
### 매개변수

- `senderID`는 graphic/type 또는 좌표가 아닌 객체의 일련번호입니다. 3인수 형식의 UO.CharPrint은 self, lasttarget 및 저장된 개체 이름도 이해합니다. UO.ClientPrintEx의 SenderID에는 UO.Hex2Int(UO.GetSerial("self")와 같은 숫자를 사용하세요. 문자열 별칭은 개체로 확인되지 않습니다.
- `color`는 UO hue이고, RGB는 아닙니다. 숫자의 최하위 16 비트가 사용됩니다. 0x0044는 예시입니다. -1은 "모든 색상"을 의미하는 것이 아니라 0xFFFF이 됩니다. 여기서는 ConColor 색상이 사용되지 않습니다.
- `font` — 포인트 크기나 Windows 글꼴 이름이 아닌 글꼴 번호 UO. 숫자는 0..255 범위로 제한됩니다. 특정 글꼴의 사용 가능 여부는 게임 파일에 따라 다릅니다. 예에서 3는 일반 글꼴 번호입니다.

<a name="uo-clientprintex-반환값"></a>
### 반환값

반환 유형이 `void`인 메서드에 대한 호출은 독립 실행형 문 C#로 작성됩니다. 결과를 할당하거나 확인할 수 없습니다. 명세서를 작성한다고 해서 게임 서버의 확인이 이루어지는 것은 아닙니다.

<a name="uo-clientprintex-동작"></a>
### 동작

- 개체는 로드된 세계에 존재해야 하며 삭제되어서는 안 됩니다. 빈 텍스트나 누락된 대상은 그려지지 않습니다. 이 명령은 서버에서 개체를 다운로드하지 않습니다. 서버와 다른 플레이어는 이 메시지를 받지 않습니다. 게임 창이 없으면 세계에서 비문을 볼 수 없습니다. 이는 관리자의 syslog를 대체하지 않습니다.
- UO.CharPrint(color, msg)는 자신의 캐릭터를 선택합니다. UO.CharPrint(id, color, msg)는 지정된 개체를 선택합니다. 두 형식 모두 3 글꼴을 사용합니다. UO.ClientPrintEx에는 SenderID, Color, Font, Text 순서로 네 가지 인수가 모두 필요합니다.
- 글꼴 번호는 포인트 크기나 Windows 글꼴 이름이 아닌 UO입니다. 숫자는 0..255 범위로 제한됩니다. 특정 글꼴의 사용 가능 여부는 게임 파일에 따라 다릅니다. 예에서 3는 일반 글꼴 번호입니다.
- GetSerial는 16진수 문자열을 반환합니다. Hex2Int는 숫자 0와 비교하기 전에 int로 바꿉니다. 문자열 "0x00000000"은 숫자 0로 확인할 수 없습니다.
- [UO.Print](KO-UO-Topic-client-ui#uoprint-1) · [UO.CharPrint](KO-UO-Topic-client-ui#uocharprint) · [UO.ClientPrintEx](KO-UO-Topic-client-ui#uoclientprintex) · [UO.AddToSystemJournalEx](KO-UO-Topic-journal#uoaddtosystemjournalex)

<a name="uo-clientprintex-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-clientprintex-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.ClientPrintEx");
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

<a name="uo-clientprintex-1-uoclientprintex---1---직접-스크립트"></a>
#### 1. UO.ClientPrintEx - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- 첫 번째 형식 CharPrint는 해당 문자 위에 Ready를 배치합니다. ClientPrintEx는 UO.Hex2Int(UO.GetSerial("self")를 통해 serial를 수신하고 해당 글꼴을 명시적으로 3에 전달합니다. 비문에는 게임 모드가 포함되어 있지 않습니다.
- GetSerial는 16진수 문자열을 반환합니다. Hex2Int는 숫자 0와 비교하기 전에 int로 바꿉니다. 문자열 "0x00000000"은 숫자 0로 확인할 수 없습니다.

```csharp
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

<a name="uo-clientprintex-2-uoclientprintex--2--스크립트-기능"></a>
#### 2. UO.ClientPrintEx — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- target — 마지막 타겟의 serial. 0은 이 예에서 태그할 사람이 없음을 의미합니다. 선택된 대상 - 로컬 서명만: 대상은 공격받지 않으며 활성 서버 대상은 채워지지 않습니다.
- GetSerial는 16진수 문자열을 반환합니다. Hex2Int는 숫자 0와 비교하기 전에 int로 바꿉니다. 문자열 "0x00000000"은 숫자 0로 확인할 수 없습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.Hex2Int(UO.GetSerial("lasttarget"));
    if (Truth(target != 0))
    {
        UO.ClientPrintEx(target, 0x0044, 3, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientprintex-3-uoclientprintex---3---시나리오-수업"></a>
#### 3. UO.ClientPrintEx - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- ShowWeightWarning는 아래에 전체 선언되어 있습니다. 그녀는 체중을 알려진 양의 한계와 비교하고 과부하가 걸린 경우에만 캐릭터 위에 글을 씁니다. 아무것도 버리지 않습니다. Convert.ToString는 가중치를 텍스트로 변환합니다.
- GetSerial는 16진수 문자열을 반환합니다. Hex2Int는 숫자 0와 비교하기 전에 int로 바꿉니다. 문자열 "0x00000000"은 숫자 0로 확인할 수 없습니다.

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
        ShowWeightWarning(UO.Weight(), UO.MaxWeight());
        return null;
    }

    void ShowWeightWarning(dynamic weight, dynamic maximum)
    {
        if (Truth(maximum > 0) && Truth(weight >= maximum))
        {
            UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientprintex-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-clientprintex-uoclientprintexsenderid-color-font-text--uoclientprintexanyanyanyany"></a>
#### `UO.ClientPrintEx(senderID, color, font, text)` — `UO.ClientPrintEx(Any,Any,Any,Any)`

**매개변수:** `senderID` (Any), `color` (Any), `font` (Any), `text` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrintEx`](KO-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgecharprintex): `bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(3)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "clientprintex":

                    bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closeclientuiwindow"></a>
## UO.CloseClientUIWindow

[Українська](UO-Topic-client-ui#uocloseclientuiwindow) · [Русский](RU-UO-Topic-client-ui#uocloseclientuiwindow) · [English](EN-UO-Topic-client-ui#uocloseclientuiwindow) · [Deutsch](DE-UO-Topic-client-ui#uocloseclientuiwindow) · [Français](FR-UO-Topic-client-ui#uocloseclientuiwindow) · [Italiano](IT-UO-Topic-client-ui#uocloseclientuiwindow) · [Español](ES-UO-Topic-client-ui#uocloseclientuiwindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uocloseclientuiwindow) · [日本語](JA-UO-Topic-client-ui#uocloseclientuiwindow) · [한국어](KO-UO-Topic-client-ui#uocloseclientuiwindow)

<a name="uo-closeclientuiwindow-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.CloseClientUIWindow(object? uiWindowType, object? id);
```

특정 개체에 대해 지정된 유형의 로컬 클라이언트 창을 닫습니다. 예를 들어, 캐릭터의 종이 인형, 상태, 배낭 창 등을 제거할 수 있습니다. 이 명령은 게임 클라이언트를 닫지 않으며 서버 검프 버튼에 응답하지 않습니다.

<a name="uo-closeclientuiwindow-매개변수"></a>
### 매개변수

- `uiWindowType` — 필수 숫자 창 코드: 0 — 종이인형(장비), 1 — 캐릭터 상태, 2 — 프로필, 3 — 컨테이너. 이것은 graphic/type 본문도 아니고 ID 서버 검프도 아닌 4개의 코드로 구성된 별도의 목록입니다. 다른 번호는 창을 찾을 수 없습니다.
- `id` — 창이 속한 개체의 일련 번호: 유형의 경우 self/serial 문자 0..2, 3 유형의 경우 backpack/serial 컨테이너. 숫자, 16진수 문자열 또는 확인 가능한 개체 별칭을 허용합니다. 이는 목록 InfoGumps에 있는 창 번호가 아닙니다. 알 수 없는 개체 별칭은 0로 변환됩니다.

<a name="uo-closeclientuiwindow-반환값"></a>
### 반환값

void - 값이 없습니다. 호출은 var result = 및 if UO.CloseClientUIWindow(...) 없이 별도의 줄에 작성됩니다. 적합한 열린 창이 없으면 아무 일도 일어나지 않습니다. 명령은 true/false를 반환하지 않습니다.

<a name="uo-closeclientuiwindow-동작"></a>
### 동작

- 두 매개변수가 모두 필요합니다. 창 클래스와 LocalSerial가 모두 비교됩니다. (3, self)로 콜하는 것은 배낭을 의미하지 않습니다. 배낭에는 backpack가 필요합니다.
- 우회는 이 유형/serial의 열려 있지만 아직 파괴되지 않은 창에 영향을 미칩니다. 일치하는 모든 창은 게임 스레드에서 닫힙니다. 나머지 창은 열려 있습니다.
- 인터페이스가 닫히고 항목이 컨테이너에서 제거되지 않으며 캐릭터가 세계에서 사라지지 않습니다. 반복하는 것이 안전합니다. 창이 이미 닫혀 있으면 일치하는 항목이 없습니다.
- 서버 측 대화 상자의 경우 [UO.CloseSimpleGump](KO-UO-Topic-client-ui#uoclosesimplegump) 및 [UO.NumGumpButton](KO-UO-Topic-gumps#uonumgumpbutton)을 연구하세요. 이 명령의 코드 0..3는 여기에 적용되지 않습니다.

<a name="uo-closeclientuiwindow-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-closeclientuiwindow-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.CloseClientUIWindow");
UO.CloseClientUIWindow(0, "self");
```

<a name="uo-closeclientuiwindow-1-종이-인형-제거---직접-스크립트"></a>
#### 1. 종이 인형 제거 - 직접 스크립트

**매개변수와 실행 흐름:**

- 캐릭터의 장비 창만 닫힙니다. 그의 상태, 프로필 및 배낭은 별도의 창으로 유지됩니다.

```csharp
UO.CloseClientUIWindow(0, "self");
```

<a name="uo-closeclientuiwindow-2-작업-후-백팩-창-닫기---스크립트-기능"></a>
#### 2. 작업 후 백팩 창 닫기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 배낭이 열리지 않은 경우 해당 작업은 아무 것도 변경하지 않습니다. 이 명령은 항목을 이동하지 않으며 결과를 반환하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()) && Truth(UO.Exists("backpack")))
    {
        UO.CloseClientUIWindow(3, "backpack");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closeclientuiwindow-3-선택한-캐릭터의-상태-및-프로필-제거---시나리오-클래스"></a>
#### 3. 선택한 캐릭터의 상태 및 프로필 제거 - 시나리오 클래스

**매개변수와 실행 흐름:**

- 1 - 상태, 2 - 프로필. id는 선택된 mobile의 serial입니다. ASC(text,0) 여기서는 문자열 serial를 여분의 0이 있는 숫자로 구문 분석합니다. 사용자 프로시저에서는 창의 존재 여부를 약속하지 않습니다. 두 통화 모두 단위가 있습니다.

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
        var selected = Asc(UO.GetSerial("lasttarget"), 0);
        CloseMobilePanels(selected);
        return null;
    }

    void CloseMobilePanels(dynamic id)
    {
        if (Truth(id == 0) || !(Truth(UO.Exists(id))))
        {
            return;
        }

        UO.CloseClientUIWindow(1, id);
        UO.CloseClientUIWindow(2, id);
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-closeclientuiwindow-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-closeclientuiwindow-uocloseclientuiwindowuiwindowtype-id--uocloseclientuiwindowanyany"></a>
#### `UO.CloseClientUIWindow(uiWindowType, id)` — `UO.CloseClientUIWindow(Any,Any)`

**매개변수:** `uiWindowType` (Any), `id` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientWindow`](KO-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgecloseclientwindow): `bridge.CloseClientWindow(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "closeclientuiwindow": bridge.CloseClientWindow(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closehandle"></a>
## UO.CloseHandle

[Українська](UO-Topic-client-ui#uoclosehandle) · [Русский](RU-UO-Topic-client-ui#uoclosehandle) · [English](EN-UO-Topic-client-ui#uoclosehandle) · [Deutsch](DE-UO-Topic-client-ui#uoclosehandle) · [Français](FR-UO-Topic-client-ui#uoclosehandle) · [Italiano](IT-UO-Topic-client-ui#uoclosehandle) · [Español](ES-UO-Topic-client-ui#uoclosehandle) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoclosehandle) · [日本語](JA-UO-Topic-client-ui#uoclosehandle) · [한국어](KO-UO-Topic-client-ui#uoclosehandle)

<a name="uo-closehandle-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.CloseHandle();
```

Client.Game.Exit를 통해 현재 클라이언트 애플리케이션을 종료하도록 요청합니다.

<a name="uo-closehandle-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-closehandle-반환값"></a>
### 반환값

void - 반환 값이 없습니다.

<a name="uo-closehandle-동작"></a>
### 동작

- CloseUO은 같은 다리로 향하고 있습니다. CloseHandle. 종료는 게임 스레드에서 실행됩니다. Client.Game이 누락된 경우 아무런 조치도 취하지 않습니다. 이 명령은 별도의 검프를 종료하는 것이 아닙니다.

<a name="uo-closehandle-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-closehandle-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.CloseHandle");
UO.CloseHandle();
```

<a name="uo-closehandle-1-클라이언트-종료---직접-스크립트"></a>
#### 1. 클라이언트 종료 - 직접 스크립트

**매개변수와 실행 흐름:**

- 호출은 클라이언트 애플리케이션 종료를 요청합니다.

```csharp
UO.CloseHandle();
```

<a name="uo-closehandle-2-명시적-종료-조건---스크립트-기능"></a>
#### 2. 명시적 종료 조건 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이 예에서는 제어된 조건을 보여줍니다. 0 값은 클라이언트를 열린 상태로 유지합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var finishClient = 0;
    if (Truth(finishClient))
    {
        UO.CloseHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closehandle-3-완료-절차---스크립트-클래스"></a>
#### 3. 완료 절차 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 완전히 선언된 도우미는 명시적인 종료 활성화를 허용합니다.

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
        FinishClient(0);
        return null;
    }

    void FinishClient(dynamic enabled)
    {
        if (Truth(enabled))
        {
            UO.CloseHandle();
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-closehandle-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-closehandle-uoclosehandle--uoclosehandle"></a>
#### `UO.CloseHandle()` — `UO.CloseHandle()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.CloseHandle`](KO-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoclosehandle).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle`](KO-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgeclosehandle): `bridge.CloseHandle()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void CloseHandle() => bridge.CloseHandle();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closesimplegump"></a>
## UO.CloseSimpleGump

[Українська](UO-Topic-client-ui#uoclosesimplegump) · [Русский](RU-UO-Topic-client-ui#uoclosesimplegump) · [English](EN-UO-Topic-client-ui#uoclosesimplegump) · [Deutsch](DE-UO-Topic-client-ui#uoclosesimplegump) · [Français](FR-UO-Topic-client-ui#uoclosesimplegump) · [Italiano](IT-UO-Topic-client-ui#uoclosesimplegump) · [Español](ES-UO-Topic-client-ui#uoclosesimplegump) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoclosesimplegump) · [日本語](JA-UO-Topic-client-ui#uoclosesimplegump) · [한국어](KO-UO-Topic-client-ui#uoclosesimplegump)

<a name="uo-closesimplegump-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.CloseSimpleGump(object? gumpIndex);
```

엄격한 인덱스에 의해 닫힐 수 있는 서버 검프를 로컬에서 닫습니다.

<a name="uo-closesimplegump-매개변수"></a>
### 매개변수

- `gumpIndex` — 필수 int — 0부터 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 행동하기 전에 GetGumpID/GetGumpSerial를 확인하세요.

<a name="uo-closesimplegump-반환값"></a>
### 반환값

void - 아무것도 반환하지 않습니다. 결과는 서버의 확인이나 bool로 해석되어서는 안 됩니다.

<a name="uo-closesimplegump-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 잘못된 인덱스 및 NoClose는 아무것도 변경하지 않습니다. 이 명령은 버튼 응답을 서버로 보내지 않습니다. 이 답변에는 SendGumpSelect를 사용하세요.
- 닫으면 목록과 인덱스가 수정됩니다. 일괄 종료하려면 마지막 인덱스부터 첫 번째 인덱스까지 목록을 순회하세요.

<a name="uo-closesimplegump-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-closesimplegump-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.CloseSimpleGump");
UO.CloseSimpleGump(0);
```

<a name="uo-closesimplegump-1-첫-번째-창-닫기---직접-스크립트"></a>
#### 1. 첫 번째 창 닫기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0은 ID가 아닌 인덱스입니다. 창을 닫을 수 없으면 열린 상태로 유지됩니다.

```csharp
UO.CloseSimpleGump(0);
```

<a name="uo-closesimplegump-2-활성화된-모든-창-닫기---스크립트-기능"></a>
#### 2. 활성화된 모든 창 닫기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 역순회는 마감 후 지수 이동의 영향을 줄입니다. 새 창을 동시에 열 때 목록을 다시 확인하세요.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var i = UO.GetGumpsCount() - 1;
    while (Truth(i >= 0))
    {
        UO.CloseSimpleGump(i);
        i = i - 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closesimplegump-3-닫기-전-정보-저장---스크립트-클래스"></a>
#### 3. 닫기 전 정보 저장 - 스크립트 클래스

**매개변수와 실행 흐름:**

- info[1] - GumpID가 저장되었습니다. 작업은 아무것도 반환하지 않으므로 결과가 변수에 할당되지 않습니다.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            UO.CloseSimpleGump(0);
            UO.Print(Hex(info[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-closesimplegump-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-closesimplegump-uoclosesimplegumpgumpindex--uoclosesimplegumpany"></a>
#### `UO.CloseSimpleGump(gumpIndex)` — `UO.CloseSimpleGump(Any)`

**매개변수:** `gumpIndex` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-3).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`](KO-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeclosesimplegump): `bridge.CloseSimpleGump(Arg(0))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "closesimplegump":

                    if (bridge is IApiGumpAccess gumpAccess) gumpAccess.CloseGumpAtIndex(Arg(0));

                    else bridge.CloseSimpleGump(Arg(0));

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-colorprint"></a>
## UO.ColorPrint

[Українська](UO-Topic-client-ui#uocolorprint) · [Русский](RU-UO-Topic-client-ui#uocolorprint) · [English](EN-UO-Topic-client-ui#uocolorprint) · [Deutsch](DE-UO-Topic-client-ui#uocolorprint) · [Français](FR-UO-Topic-client-ui#uocolorprint) · [Italiano](IT-UO-Topic-client-ui#uocolorprint) · [Español](ES-UO-Topic-client-ui#uocolorprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uocolorprint) · [日本語](JA-UO-Topic-client-ui#uocolorprint) · [한국어](KO-UO-Topic-client-ui#uocolorprint)

<a name="uo-colorprint-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.ColorPrint(object? color, object? msg);
```

스크립트 진행 또는 중지 조건에 대한 로컬 메시지를 표시합니다. 보시다시피 다른 플레이어는 아닙니다.

<a name="uo-colorprint-매개변수"></a>
### 매개변수

- `color` - UO hue, RGB 아님. 숫자 또는 16진수 문자열. 브리지는 낮은 16 비트를 사용합니다. graphic/type와 혼동하지 마세요. 예시에서는 0x0044가 선택된 hue입니다. 색상이 없으면 hue 0x03B2가 사용됩니다. UO.Print(text, color)는 텍스트를 먼저 받아들입니다. UO.ColorPrint(color, text) – 색상 우선.

<a name="uo-colorprint-반환값"></a>
### 반환값

반환 유형이 `void`인 메서드에 대한 호출은 독립 실행형 문 C#로 작성됩니다. 결과를 할당하거나 확인할 수 없습니다. 명세서를 작성한다고 해서 게임 서버의 확인이 이루어지는 것은 아닙니다.

<a name="uo-colorprint-동작"></a>
### 동작

- 메시지는 게임창 좌측하단과 로컬로그로 이동합니다. 출력 IDE에서 사본을 사용할 수 있습니다. 관리자의 일반 로그에서 스크립트 메시지 필터를 활성화하면 게임 창 없이 항목을 사용할 수 있습니다. 서버 시스템 메시지 필터는 그러한 레코드를 선택하지 않습니다. 네트워크 음성 패킷이 전송되지 않습니다. 머리 위의 비문에는 UO.CharPrint이 있습니다.
- `UO.Print`는 게임 메시지 로그에 새 항목을 추가합니다. 먼저 원하는 검색 문자열/결과를 읽거나 저장한 다음 진단 메시지를 기록합니다. 빠른 루프에서는 모든 반복이 아닌 변경 사항이 발생할 때 메시지를 기록합니다.
- 색상이 없으면 hue 0x03B2가 사용됩니다. UO.Print(text, color)는 텍스트를 먼저 받아들입니다. UO.ColorPrint(color, text) – 색상 우선.
- [UO.Print](KO-UO-Topic-client-ui#uoprint-1) · [UO.CharPrint](KO-UO-Topic-client-ui#uocharprint) · [UO.Say](KO-UO-Topic-speech-chat#uosay-1) · [UO.ConColor](KO-UO-Topic-client-ui#uoconcolor)

<a name="uo-colorprint-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-colorprint-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문이며 반환 값이 없습니다(`void`). 메시지 내용은 호출에 직접 표시됩니다.

```csharp
UO.ColorPrint(0x0044, "Hello from C#");
```

<a name="uo-colorprint-1-간략한-보고서---직접-스크립트"></a>
#### 1. 간략한 보고서 - 직접 스크립트

**매개변수와 실행 흐름:**

- 처리됨=12 — 이미 처리된 항목의 데모 수입니다. Convert.ToString를 문자열로 변환합니다. 이 예에서는 숫자만 보고합니다. 객체 자체를 전송하지는 않습니다.

```csharp
var processed = 12;
UO.ColorPrint(0x0044, "Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-colorprint-2-과부하-경고---스크립트-기능"></a>
#### 2. 과부하 경고 - 스크립트 기능

**매개변수와 실행 흐름:**

- 캐릭터의 무게와 최대값을 읽어옵니다. 0/알 수 없는 최대값은 과부하로 간주되지 않습니다. 무게가 최대값보다 크면 한 줄이 인쇄되고 Main이 끝납니다. 물건은 버리지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ColorPrint(0x0044, "Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-colorprint-3-중량-변경만-보고---스크립트-클래스"></a>
#### 3. 중량 변경만 보고 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Main은 가중치를 기억하고 1000 밀리초를 기다린 후 완전히 선언된 ReportWeight를 호출합니다. 보조자는 무게가 변경된 경우에만 인쇄하고 다음 점검을 위해 새 무게를 반환합니다. 그 자체로는 무한 루프를 생성하지 않습니다.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ColorPrint(0x0044, "Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-colorprint-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-colorprint-uocolorprintcolor-msg--uocolorprintanyany"></a>
#### `UO.ColorPrint(color, msg)` — `UO.ColorPrint(Any,Any)`

**매개변수:** `color` (Any), `msg` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ColorPrint`](KO-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuocolorprint).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](KO-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeprint): `bridge.Print(NumberConversions.ToInt(color), msg.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `msg.ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void ColorPrint(InjectionValue color, InjectionValue msg) => bridge.Print(NumberConversions.ToInt(color), msg.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-concolor"></a>
## UO.ConColor

[Українська](UO-Topic-client-ui#uoconcolor) · [Русский](RU-UO-Topic-client-ui#uoconcolor) · [English](EN-UO-Topic-client-ui#uoconcolor) · [Deutsch](DE-UO-Topic-client-ui#uoconcolor) · [Français](FR-UO-Topic-client-ui#uoconcolor) · [Italiano](IT-UO-Topic-client-ui#uoconcolor) · [Español](ES-UO-Topic-client-ui#uoconcolor) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoconcolor) · [日本語](JA-UO-Topic-client-ui#uoconcolor) · [한국어](KO-UO-Topic-client-ui#uoconcolor)

<a name="uo-concolor-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.ConColor(object? color);
```

이 스크립트 런타임의 후속 시스템 메시지에 대해 UO hue를 설정합니다.

<a name="uo-concolor-매개변수"></a>
### 매개변수

- `color` - UO hue, RGB 아님. 숫자 또는 16진수 문자열. 브리지는 낮은 16 비트를 사용합니다. graphic/type와 혼동하지 마세요. 예시에서는 0x0044가 선택된 hue입니다.

<a name="uo-concolor-반환값"></a>
### 반환값

반환 유형이 `void`인 메서드에 대한 호출은 독립 실행형 문 C#로 작성됩니다. 결과를 할당하거나 확인할 수 없습니다. 명세서를 작성한다고 해서 게임 서버의 확인이 이루어지는 것은 아닙니다.

<a name="uo-concolor-동작"></a>
### 동작

- 후속 UO.ClientPrint, UO.AddToJournal 및 UO.AddToSystemJournal에 영향을 미칩니다. 이전 줄을 다시 칠하지 않고, SpeechHue 프로필을 변경하지 않으며, 색상 인수 없이 UO.Print의 색상을 변경하지 않습니다. 이전 색상 getter는 여기에 없습니다. 선택한 일반 hue를 해당 변수에 저장하세요.
- [UO.Print](KO-UO-Topic-client-ui#uoprint-1) · [UO.CharPrint](KO-UO-Topic-client-ui#uocharprint) · [UO.Say](KO-UO-Topic-speech-chat#uosay-1) · [UO.ConColor](KO-UO-Topic-client-ui#uoconcolor)

<a name="uo-concolor-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-concolor-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.ConColor");
UO.ConColor(0x0044);
```

<a name="uo-concolor-1-uoconcolor---1---직접-스크립트"></a>
#### 1. UO.ConColor - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0x0044은 다음 시스템 라인의 색상이 됩니다. ConColor 자체는 아무것도 인쇄하지 않습니다.

```csharp
UO.ConColor(0x0044);
UO.AddToSystemJournal("Notice");
```

<a name="uo-concolor-2-uoconcolor--2--스크립트-기능"></a>
#### 2. UO.ConColor — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- 일반 Print은 0x03B2 색상을 유지하고 AddToJournal는 지정된 0x0044를 사용합니다. 두 메시지 모두 로컬입니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ConColor(0x0044);
    UO.Print("Normal Print color");
    UO.AddToJournal("System color");
    return null;
}
```

<a name="uo-concolor-3-uoconcolor---3---시나리오-수업"></a>
#### 3. UO.ConColor - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- usualHue=0x0440는 읽은 이전 값이 아니라 분명히 선택된 일반 색상입니다. 시도는 임시 0x0035를 사용합니다. `finally`는 usualHue를 반환하고 다음 줄은 다시 일반 색상으로 인쇄됩니다.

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
        var usualHue = 0x0440;
        UO.ConColor(usualHue);
        try
        {
            UO.ConColor(0x0035);
            UO.AddToSystemJournal("Temporary warning");
        }
        finally
        {
            UO.ConColor(usualHue);
        }

        UO.AddToSystemJournal("Normal messages again");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-concolor-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-concolor-uoconcolorcolor--uoconcolorany"></a>
#### `UO.ConColor(color)` — `UO.ConColor(Any)`

**매개변수:** `color` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ConColor`](KO-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuoconcolor).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(color)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void ConColor(InjectionValue color)

        {

            systemMessageColor = NumberConversions.ToInt(color);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-consoleprint"></a>
## UO.ConsolePrint

[Українська](UO-Topic-client-ui#uoconsoleprint) · [Русский](RU-UO-Topic-client-ui#uoconsoleprint) · [English](EN-UO-Topic-client-ui#uoconsoleprint) · [Deutsch](DE-UO-Topic-client-ui#uoconsoleprint) · [Français](FR-UO-Topic-client-ui#uoconsoleprint) · [Italiano](IT-UO-Topic-client-ui#uoconsoleprint) · [Español](ES-UO-Topic-client-ui#uoconsoleprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoconsoleprint) · [日本語](JA-UO-Topic-client-ui#uoconsoleprint) · [한국어](KO-UO-Topic-client-ui#uoconsoleprint)

<a name="uo-consoleprint-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.ConsolePrint(object? msg);
```

스크립트 진행 또는 중지 조건에 대한 로컬 메시지를 표시합니다. 보시다시피 다른 플레이어는 아닙니다.

<a name="uo-consoleprint-매개변수"></a>
### 매개변수

<a name="uo-consoleprint-반환값"></a>
### 반환값

반환 유형이 `void`인 메서드에 대한 호출은 독립 실행형 문 C#로 작성됩니다. 결과를 할당하거나 확인할 수 없습니다. 명세서를 작성한다고 해서 게임 서버의 확인이 이루어지는 것은 아닙니다.

<a name="uo-consoleprint-동작"></a>
### 동작

- 메시지는 게임창 좌측하단과 로컬로그로 이동합니다. 출력 IDE에서 사본을 사용할 수 있습니다. 관리자의 일반 로그에서 스크립트 메시지 필터를 활성화하면 게임 창 없이 항목을 사용할 수 있습니다. 서버 시스템 메시지 필터는 그러한 레코드를 선택하지 않습니다. 네트워크 음성 패킷이 전송되지 않습니다. 머리 위의 비문에는 UO.CharPrint이 있습니다.
- `UO.Print`는 게임 메시지 로그에 새 항목을 추가합니다. 먼저 원하는 검색 문자열/결과를 읽거나 저장한 다음 진단 메시지를 기록합니다. 빠른 루프에서는 모든 반복이 아닌 변경 사항이 발생할 때 메시지를 기록합니다.
- 색상이 없으면 hue 0x03B2가 사용됩니다. UO.Print(text, color)는 텍스트를 먼저 받아들입니다. UO.ColorPrint(color, text) – 색상 우선.
- 이름에 콘솔이 있음에도 불구하고 이는 별도의 Windows 터미널이 아닌 동일한 로컬 게임 출력입니다.
- [UO.Print](KO-UO-Topic-client-ui#uoprint-1) · [UO.CharPrint](KO-UO-Topic-client-ui#uocharprint) · [UO.Say](KO-UO-Topic-speech-chat#uosay-1) · [UO.ConColor](KO-UO-Topic-client-ui#uoconcolor)

<a name="uo-consoleprint-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-consoleprint-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문이며 반환 값이 없습니다(`void`). 메시지 내용은 호출에 직접 표시됩니다.

```csharp
UO.ConsolePrint("Hello from C#");
```

<a name="uo-consoleprint-1-간략한-보고서---직접-스크립트"></a>
#### 1. 간략한 보고서 - 직접 스크립트

**매개변수와 실행 흐름:**

- 처리됨=12 — 이미 처리된 항목의 데모 수입니다. Convert.ToString를 문자열로 변환합니다. 이 예에서는 숫자만 보고합니다. 객체 자체를 전송하지는 않습니다.

```csharp
var processed = 12;
UO.ConsolePrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-consoleprint-2-과부하-경고---스크립트-기능"></a>
#### 2. 과부하 경고 - 스크립트 기능

**매개변수와 실행 흐름:**

- 캐릭터의 무게와 최대값을 읽어옵니다. 0/알 수 없는 최대값은 과부하로 간주되지 않습니다. 무게가 최대값보다 크면 한 줄이 인쇄되고 Main이 끝납니다. 물건은 버리지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ConsolePrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-consoleprint-3-중량-변경만-보고---스크립트-클래스"></a>
#### 3. 중량 변경만 보고 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Main은 가중치를 기억하고 1000 밀리초를 기다린 후 완전히 선언된 ReportWeight를 호출합니다. 보조자는 무게가 변경된 경우에만 인쇄하고 다음 점검을 위해 새 무게를 반환합니다. 그 자체로는 무한 루프를 생성하지 않습니다.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ConsolePrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-consoleprint-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-consoleprint-uoconsoleprintmsg--uoconsoleprintany"></a>
#### `UO.ConsolePrint(msg)` — `UO.ConsolePrint(Any)`

**매개변수:** `msg` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ConsolePrint`](KO-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoconsoleprint).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](KO-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeprint): `bridge.Print(msg.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `msg.ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void ConsolePrint(InjectionValue msg) => bridge.Print(msg.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-fillinfowindow"></a>
## UO.FillInfoWindow

[Українська](UO-Topic-client-ui#uofillinfowindow-1) · [Русский](RU-UO-Topic-client-ui#uofillinfowindow-1) · [English](EN-UO-Topic-client-ui#uofillinfowindow-1) · [Deutsch](DE-UO-Topic-client-ui#uofillinfowindow-1) · [Français](FR-UO-Topic-client-ui#uofillinfowindow-1) · [Italiano](IT-UO-Topic-client-ui#uofillinfowindow-1) · [Español](ES-UO-Topic-client-ui#uofillinfowindow-1) · [繁體中文](ZH-TW-UO-Topic-client-ui#uofillinfowindow-1) · [日本語](JA-UO-Topic-client-ui#uofillinfowindow-1) · [한국어](KO-UO-Topic-client-ui#uofillinfowindow-1)

<a name="uo-fillinfowindow-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.FillInfoWindow(object? s);
```

텍스트 창에 한 줄을 추가하여 표시합니다.

<a name="uo-fillinfowindow-매개변수"></a>
### 매개변수

- `s` — 줄 텍스트; 값은 string로 변환됩니다.

<a name="uo-fillinfowindow-반환값"></a>
### 반환값

void - 반환 값이 없습니다.

<a name="uo-fillinfowindow-동작"></a>
### 동작

- 이전에 누적된 행은 MaxTextWindowLines 한도까지 유지됩니다.
- TextPrint는 한 줄을 추가하고 YokoTextWindowGump 자체를 표시합니다. TextOpen는 열린 상태를 확보합니다. 버퍼가 오버플로되면 가장 오래된 줄이 삭제됩니다. 이것은 서버 검프도 아니고 UO.GetInfo도 아닌 별도의 텍스트 창입니다.

<a name="uo-fillinfowindow-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-fillinfowindow-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.FillInfoWindow");
UO.FillInfoWindow("Status ready");
```

<a name="uo-fillinfowindow-1-라인-표시---직접-스크립트"></a>
#### 1. 라인 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 텍스트가 클라이언트 텍스트 창으로 전송됩니다.

```csharp
UO.FillInfoWindow("Status ready");
```

<a name="uo-fillinfowindow-2-변수의-텍스트---스크립트-기능"></a>
#### 2. 변수의 텍스트 - 스크립트 기능

**매개변수와 실행 흐름:**

- 스트링은 국부 전류 HP로 구성됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillInfoWindow(status);
    return null;
}
```

<a name="uo-fillinfowindow-3-연속된-두-줄---스크립트-클래스"></a>
#### 3. 연속된 두 줄 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 두 번째 명령은 첫 번째 뒤에 두 번째를 추가합니다.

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
        UO.FillInfoWindow("first");
        UO.FillInfoWindow("second");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-fillinfowindow-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-fillinfowindow-uofillinfowindows--uofillinfowindowany"></a>
#### `UO.FillInfoWindow(s)` — `UO.FillInfoWindow(Any)`

**매개변수:** `s` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](KO-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgetextprint): `bridge.TextPrint(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](KO-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgetextopen): `bridge.TextOpen()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "fillinfowindow":

                    bridge.TextPrint(Text(0));

                    bridge.TextOpen();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-fillnewwindow"></a>
## UO.FillNewWindow

[Українська](UO-Topic-client-ui#uofillnewwindow) · [Русский](RU-UO-Topic-client-ui#uofillnewwindow) · [English](EN-UO-Topic-client-ui#uofillnewwindow) · [Deutsch](DE-UO-Topic-client-ui#uofillnewwindow) · [Français](FR-UO-Topic-client-ui#uofillnewwindow) · [Italiano](IT-UO-Topic-client-ui#uofillnewwindow) · [Español](ES-UO-Topic-client-ui#uofillnewwindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uofillnewwindow) · [日本語](JA-UO-Topic-client-ui#uofillnewwindow) · [한국어](KO-UO-Topic-client-ui#uofillnewwindow)

<a name="uo-fillnewwindow-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.FillNewWindow(object? s);
```

텍스트 창을 지우고 한 줄을 추가하여 표시합니다.

<a name="uo-fillnewwindow-매개변수"></a>
### 매개변수

- `s` — 줄 텍스트; 값은 string로 변환됩니다.

<a name="uo-fillnewwindow-반환값"></a>
### 반환값

void - 반환 값이 없습니다.

<a name="uo-fillnewwindow-동작"></a>
### 동작

- TextPrint 이전에는 TextClear이 실행됩니다. 이전에 누적된 행이 삭제됩니다.
- TextPrint는 한 줄을 추가하고 YokoTextWindowGump 자체를 표시합니다. TextOpen는 열린 상태를 확보합니다. 버퍼가 오버플로되면 가장 오래된 줄이 삭제됩니다. 이것은 서버 검프도 아니고 UO.GetInfo도 아닌 별도의 텍스트 창입니다.

<a name="uo-fillnewwindow-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-fillnewwindow-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.FillNewWindow");
UO.FillNewWindow("Status ready");
```

<a name="uo-fillnewwindow-1-라인-표시---직접-스크립트"></a>
#### 1. 라인 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 텍스트가 클라이언트 텍스트 창으로 전송됩니다.

```csharp
UO.FillNewWindow("Status ready");
```

<a name="uo-fillnewwindow-2-변수의-텍스트---스크립트-기능"></a>
#### 2. 변수의 텍스트 - 스크립트 기능

**매개변수와 실행 흐름:**

- 스트링은 국부 전류 HP로 구성됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillNewWindow(status);
    return null;
}
```

<a name="uo-fillnewwindow-3-연속된-두-줄---스크립트-클래스"></a>
#### 3. 연속된 두 줄 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 두 번째 명령은 내용을 대체합니다. 남은 것은 두 번째입니다.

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
        UO.FillNewWindow("first");
        UO.FillNewWindow("second");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-fillnewwindow-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-fillnewwindow-uofillnewwindows--uofillnewwindowany"></a>
#### `UO.FillNewWindow(s)` — `UO.FillNewWindow(Any)`

**매개변수:** `s` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](KO-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgetextclear): `bridge.TextClear()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](KO-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgetextprint): `bridge.TextPrint(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](KO-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgetextopen): `bridge.TextOpen()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "fillnewwindow": bridge.TextClear(); bridge.TextPrint(Text(0)); bridge.TextOpen(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-fontcolor"></a>
## UO.FontColor

[Українська](UO-Topic-client-ui#uofontcolor) · [Русский](RU-UO-Topic-client-ui#uofontcolor) · [English](EN-UO-Topic-client-ui#uofontcolor) · [Deutsch](DE-UO-Topic-client-ui#uofontcolor) · [Français](FR-UO-Topic-client-ui#uofontcolor) · [Italiano](IT-UO-Topic-client-ui#uofontcolor) · [Español](ES-UO-Topic-client-ui#uofontcolor) · [繁體中文](ZH-TW-UO-Topic-client-ui#uofontcolor) · [日本語](JA-UO-Topic-client-ui#uofontcolor) · [한국어](KO-UO-Topic-client-ui#uofontcolor)

<a name="uo-fontcolor-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.FontColor(object? color);
```

hue를 이 스크립트의 후속 로컬 UO.UOAMessage로 설정합니다. 캐릭터의 음성 색상, 일반 UO.Print, InfoFindList 또는 IDE 테마를 변경하지 않습니다.

<a name="uo-fontcolor-매개변수"></a>
### 매개변수

- `color` — 필수 숫자 인덱스 hue 0..65535(예: 0x0044). 이것은 RGB이 아닙니다. int는 내부에 저장되며, 출력이 ushort로 줄어들면; -1은 재설정을 의미하지 않으며 65535가 됩니다. 새 런타임의 초기 값은 0x03B2입니다. 논쟁이 없으면 형식도 없습니다.

<a name="uo-fontcolor-반환값"></a>
### 반환값

void: 결과 없음, 오래된 색상 또는 성공 기호. 나중에 설정을 되돌리려면 선택한 hue를 스크립트 변수에 저장하세요.

<a name="uo-fontcolor-동작"></a>
### 동작

- 상태만 변경됩니다.FontColor, 메시지를 인쇄하거나 네트워크 패킷을 보내지 않습니다.
- 동일한 런타임에서 다음 FontColor까지 유효합니다. 또 다른 독립 스크립트에는 자체 상태가 있습니다. UO.Print(text,color)는 색상을 직접 설정하고 FontColor를 읽지 않습니다.

<a name="uo-fontcolor-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-fontcolor-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.FontColor");
UO.FontColor(0x0021);
```

<a name="uo-fontcolor-1-하이라이트-재고-경고---직접-스크립트"></a>
#### 1. 하이라이트 재고 경고 - 직접 스크립트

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

<a name="uo-fontcolor-2-일반-색상-알림-절차---스크립트-기능"></a>
#### 2. 일반 색상 알림 절차 - 스크립트 기능

**매개변수와 실행 흐름:**

- 전체 공지에는 텍스트와 hue가 허용됩니다. 마지막으로 설치된 hue는 이 런타임의 다음 UOAMessage에도 남아 있습니다. 여기에서는 읽을 수 있는 내장 FontColor()이 없습니다.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-fontcolor-3-알려진-기본-색상으로-되돌리기---스크립트-클래스"></a>
#### 3. 알려진 기본 색상으로 되돌리기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 0x03B2 — 새 런타임의 초기 값 FontColor. 마지막으로 정상적인 완료/오류 처리 시 선택한 기반을 정확하게 반환합니다. 알 수 없는 이전 값은 복원되지 않습니다.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-fontcolor-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-fontcolor-uofontcolorcolor--uofontcolorany"></a>
#### `UO.FontColor(color)` — `UO.FontColor(Any)`

**매개변수:** `color` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-1).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0, state.FontColor)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "fontcolor": state.FontColor = Arg(0, state.FontColor); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-helprequest"></a>
## UO.HelpRequest

[Українська](UO-Topic-client-ui#uohelprequest) · [Русский](RU-UO-Topic-client-ui#uohelprequest) · [English](EN-UO-Topic-client-ui#uohelprequest) · [Deutsch](DE-UO-Topic-client-ui#uohelprequest) · [Français](FR-UO-Topic-client-ui#uohelprequest) · [Italiano](IT-UO-Topic-client-ui#uohelprequest) · [Español](ES-UO-Topic-client-ui#uohelprequest) · [繁體中文](ZH-TW-UO-Topic-client-ui#uohelprequest) · [日本語](JA-UO-Topic-client-ui#uohelprequest) · [한국어](KO-UO-Topic-client-ui#uohelprequest)

<a name="uo-helprequest-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.HelpRequest();
```

서버 도움말 메뉴를 요청합니다.

<a name="uo-helprequest-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-helprequest-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-helprequest-동작"></a>
### 동작

- ExecuteClientApiCompatibility는 HelpRequest을 호출하고 Invoke를 통해 GameActions.RequestHelp를 보냅니다. 메뉴의 내용은 서버에 의해 결정됩니다.
- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

<a name="uo-helprequest-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-helprequest-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.HelpRequest");
UO.HelpRequest();
```

<a name="uo-helprequest-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 서버 도움말 메뉴를 요청합니다.

```csharp
UO.HelpRequest();
```

<a name="uo-helprequest-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteClientApiCompatibility는 HelpRequest을 호출하고 Invoke를 통해 GameActions.RequestHelp를 보냅니다. 메뉴의 내용은 서버에 의해 결정됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.HelpRequest();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-helprequest-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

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
        if (Truth(UO.IsOnline()))
        {
            UO.HelpRequest();
            UO.Print("Help requested");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-helprequest-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-helprequest-uohelprequest--uohelprequest"></a>
#### `UO.HelpRequest()` — `UO.HelpRequest()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HelpRequest`](KO-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgehelprequest): `bridge.HelpRequest()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "helprequest": bridge.HelpRequest(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-hide"></a>
## UO.Hide

## C# 시그니처

```csharp
void UO.Hide();
void UO.Hide(object? serial);
string UO.Hide(object? type, object? x, object? y);
string UO.Hide(object? type, object? x, object? y, object? z);
```

### 동작 및 반환값

Hide는 로드된 물체를 로컬에서 숨기며 Hiding 기술을 사용하지 않습니다. Resend/Resync는 이 숨김을 해제하고 이전 그리기 상태를 복원합니다. Hide를 반복한 경우도 같습니다. 물체 데이터와 서버 Hidden 플래그는 바뀌지 않습니다.

### 매개변수

- `serial` — 객체 시리얼 번호 또는 저장된 별칭.
- `type` — 아이템 그래픽 ID. -1은 지정 위치의 모든 종류와 일치.
- `x` — 월드 X 좌표.
- `y` — 월드 Y 좌표.
- `z` — Z 높이. 짧은 형식은 0 사용.

접두사는 C# Scripts IDE에서 설정하며 #은 예시입니다. 인수는 공백으로 구분하고 따옴표 안의 텍스트는 하나의 인수입니다. id는 serial, type은 graphic입니다. xy x y [z]는 해당 위치의 첫 로드 개체, type만 쓰면 첫 일치 개체를 선택합니다. InfoTile(x,y,map)의 세 번째 인수는 Z가 아니라 지도입니다.

### 채팅 명령

```text
#hide
#hide id 0x40001234
#hide type 0x0EED
#hide xy 1450 1690
#hide type 0x0EED xy 1450 1690 0
```

### 완전한 C# 예제

각 코드 블록은 완전한 독립 .csx입니다. 예시 serial, type과 좌표를 바꾸세요. 인수 순서와 C# 명명된 인수는 시그니처를 따릅니다.

### 1

```csharp
UO.Hide(0x40001234);
```

### 2

```csharp
UO.Print(UO.Hide(0x0EED, 1450, 1690, 0));
```

### 3

```csharp
foreach (int serial in new[] { 0x40001234, 0x40005678 })
    UO.Hide(serial);
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Hide(0x40001234);
    }
}
```

### 내부 호출

```text
CSharpGameApi.Hide
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.Hide
```

```text
ClassicUOInjectionApiBridge -> target / serial / type-position selection
  -> local hidden-object state -> renderer visibility
```

<a name="uo-hide-c-시그니처"></a>
<a name="uo-hide-매개변수"></a>
<a name="uo-hide-반환값"></a>
<a name="uo-hide-동작"></a>
<a name="uo-hide-독립-실행-c-스크립트"></a>
<a name="uo-hide-간단한-예제"></a>
<a name="uo-hide-1-열린-상자에-항목-숨기기---직접-스크립트"></a>
<a name="uo-hide-2-배낭에서-발견된-스택-숨기기---스크립트-기능"></a>
<a name="uo-hide-3-저장된-개체에서-특정-항목-숨기기---스크립트-클래스"></a>
<a name="uo-hide-4-이미지에서-가운을-제거하고-그대로-둡니다---직접-스크립트"></a>
<a name="uo-hide-명령-구현"></a>
<a name="uo-hide-uohide--uohide"></a>
<a name="uo-hide-uohideserial--uohideany"></a>

---

<a name="uo-morph"></a>
## UO.Morph

[Українська](UO-Topic-client-ui#uomorph) · [Русский](RU-UO-Topic-client-ui#uomorph) · [English](EN-UO-Topic-client-ui#uomorph) · [Deutsch](DE-UO-Topic-client-ui#uomorph) · [Français](FR-UO-Topic-client-ui#uomorph) · [Italiano](IT-UO-Topic-client-ui#uomorph) · [Español](ES-UO-Topic-client-ui#uomorph) · [繁體中文](ZH-TW-UO-Topic-client-ui#uomorph) · [日本語](JA-UO-Topic-client-ui#uomorph) · [한국어](KO-UO-Topic-client-ui#uomorph)

<a name="uo-morph-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Morph(object? @type);
```

현재 캐릭터의 graphic를 로컬에서 변경합니다.

<a name="uo-morph-매개변수"></a>
### 매개변수

- `type` - int body graphic 또는 ResolveType로 해결된 문자열 type. 0는 첫 번째 Morph에 저장된 graphic을 복원합니다. 0이 아닌 숫자는 ushort로 줄어듭니다.

<a name="uo-morph-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-morph-동작"></a>
### 동작

- Bridge.Morph 플레이어가 없으면 아무 것도 변경되지 않습니다. 처음 호출되면 _originalGraphic을 저장한 다음 Player.Graphic에 할당합니다. 플레이어가 없어도 런타임 업데이트 ticksAnim=Timer.
- 이는 서버 변신이나 종족/사용 가능 스킬의 변화가 아닌 로컬 모습입니다. ushort 외부의 값은 이 브리지 기능으로 확인되지 않으며 16 비트로 감소됩니다.

<a name="uo-morph-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-morph-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Morph");
UO.Morph("0x0190");
```

<a name="uo-morph-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 캐릭터의 graphic를 로컬에서 변경합니다.

```csharp
UO.Morph("0x0190");
```

<a name="uo-morph-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Bridge.Morph 플레이어가 없으면 아무 것도 변경되지 않습니다. 처음 호출되면 _originalGraphic을 저장한 다음 Player.Graphic에 할당합니다. 플레이어가 없어도 런타임 업데이트 ticksAnim=Timer.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Morph(0);
    return null;
}
```

<a name="uo-morph-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이는 서버 변신이나 종족/사용 가능 스킬의 변화가 아닌 로컬 모습입니다. ushort 외부의 값은 이 브리지 기능으로 확인되지 않으며 16 비트로 감소됩니다.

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
        UO.Morph("0x0190");
        UO.Wait(500);
        UO.Morph(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-morph-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-morph-uomorphtype--uomorphinteger"></a>
#### `UO.Morph(type)` — `UO.Morph(Integer)`

**매개변수:** `type` (Integer/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuomorph).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Morph`](KO-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgemorph): `bridge.Morph(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](KO-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuotimer): `Timer()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Morph(int type)

        {

            bridge.Morph(type);

            ticksAnim = Timer();

        }
```

<a name="uo-morph-uomorphtype--uomorphstring"></a>
#### `UO.Morph(type)` — `UO.Morph(String)`

**매개변수:** `type` (Integer/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](KO-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuomorph).
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuomorph): `Morph(ResolveType(type))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(type)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Morph(string type) => Morph(ResolveType(type));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-openide"></a>
## UO.OpenIDE

[Українська](UO-Topic-client-ui#uoopenide) · [Русский](RU-UO-Topic-client-ui#uoopenide) · [English](EN-UO-Topic-client-ui#uoopenide) · [Deutsch](DE-UO-Topic-client-ui#uoopenide) · [Français](FR-UO-Topic-client-ui#uoopenide) · [Italiano](IT-UO-Topic-client-ui#uoopenide) · [Español](ES-UO-Topic-client-ui#uoopenide) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoopenide) · [日本語](JA-UO-Topic-client-ui#uoopenide) · [한국어](KO-UO-Topic-client-ui#uoopenide)

<a name="uo-openide-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.OpenIDE();
void UO.OpenIDE(object? filePath);
```

<a name="uo-openide-매개변수"></a>
### 매개변수

- `filePath` — 선택적 경로. 공백/공백 - 파일을 선택하지 않고 편집기를 엽니다. 상대는 _manager.AutoloadPath에서 확인되며 절대값은 유지됩니다.

<a name="uo-openide-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-openide-동작"></a>
### 동작

- Bridge.OpenIDE는 요청된 경로를 준비한 다음 Invoke 호출 YokoScriptEditorGump.Open(_world,requested)을 호출합니다. 파일의 스크립트는 OpenIDE 명령으로 실행되지 않습니다.
- 편집기는 외부 Launch 애플리케이션이 아닌 그래픽 창입니다. 파일 읽기/표시는 경로 및 편집기 논리의 존재 여부에 따라 달라집니다.

<a name="uo-openide-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-openide-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.OpenIDE");
UO.OpenIDE();
```

<a name="uo-openide-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 그래픽 편집기 C# IDE를 엽니다.

```csharp
UO.OpenIDE();
```

<a name="uo-openide-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Bridge.OpenIDE는 요청된 경로를 준비한 다음 Invoke 호출 YokoScriptEditorGump.Open(_world,requested)을 호출합니다. 파일의 스크립트는 OpenIDE 명령으로 실행되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.OpenIDE("Example.csx");
    return null;
}
```

<a name="uo-openide-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 편집기는 외부 Launch 애플리케이션이 아닌 그래픽 창입니다. 파일 읽기/표시는 경로 및 편집기 논리의 존재 여부에 따라 달라집니다.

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
        var path = "C:\\UO Scripts\\Example.csx";
        UO.OpenIDE(path);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-openide-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-openide-uoopenide--uoopenide"></a>
#### `UO.OpenIDE()` — `UO.OpenIDE()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.OpenIDE`](KO-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoopenide).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenIDE`](KO-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgeopenide): `bridge.OpenIDE(string.Empty)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void OpenIDE() => bridge.OpenIDE(string.Empty);
```

<a name="uo-openide-uoopenidefilepath--uoopenideany"></a>
#### `UO.OpenIDE(filePath)` — `UO.OpenIDE(Any)`

**매개변수:** `filePath` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.OpenIDE`](KO-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoopenide).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenIDE`](KO-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgeopenide): `bridge.OpenIDE(filePath.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `filePath.ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void OpenIDE(InjectionValue filePath) => bridge.OpenIDE(filePath.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-print"></a>
## UO.Print

[Українська](UO-Topic-client-ui#uoprint-1) · [Русский](RU-UO-Topic-client-ui#uoprint-1) · [English](EN-UO-Topic-client-ui#uoprint-1) · [Deutsch](DE-UO-Topic-client-ui#uoprint-1) · [Français](FR-UO-Topic-client-ui#uoprint-1) · [Italiano](IT-UO-Topic-client-ui#uoprint-1) · [Español](ES-UO-Topic-client-ui#uoprint-1) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoprint-1) · [日本語](JA-UO-Topic-client-ui#uoprint-1) · [한국어](KO-UO-Topic-client-ui#uoprint-1)

<a name="uo-print-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Print(object? msg);
void UO.Print(object? msg, object? color);
```

스크립트 진행 또는 중지 조건에 대한 로컬 메시지를 표시합니다. 보시다시피 다른 플레이어는 아닙니다.

<a name="uo-print-매개변수"></a>
### 매개변수

- `color` - UO hue, RGB 아님. 숫자 또는 16진수 문자열. 브리지는 낮은 16 비트를 사용합니다. graphic/type와 혼동하지 마세요. 예시에서는 0x0044가 선택된 hue입니다. 색상이 없으면 hue 0x03B2가 사용됩니다. UO.Print(text, color)는 텍스트를 먼저 받아들입니다. UO.ColorPrint(color, text) – 색상 우선.

<a name="uo-print-반환값"></a>
### 반환값

반환 유형이 `void`인 메서드에 대한 호출은 독립 실행형 문 C#로 작성됩니다. 결과를 할당하거나 확인할 수 없습니다. 명세서를 작성한다고 해서 게임 서버의 확인이 이루어지는 것은 아닙니다.

<a name="uo-print-동작"></a>
### 동작

- 메시지는 게임창 좌측하단과 로컬로그로 이동합니다. 출력 IDE에서 사본을 사용할 수 있습니다. 관리자의 일반 로그에서 스크립트 메시지 필터를 활성화하면 게임 창 없이 항목을 사용할 수 있습니다. 서버 시스템 메시지 필터는 그러한 레코드를 선택하지 않습니다. 네트워크 음성 패킷이 전송되지 않습니다. 머리 위의 비문에는 UO.CharPrint이 있습니다.
- `UO.Print`는 게임 메시지 로그에 새 항목을 추가합니다. 먼저 원하는 검색 문자열/결과를 읽거나 저장한 다음 진단 메시지를 기록합니다. 빠른 루프에서는 모든 반복이 아닌 변경 사항이 발생할 때 메시지를 기록합니다.
- 색상이 없으면 hue 0x03B2가 사용됩니다. UO.Print(text, color)는 텍스트를 먼저 받아들입니다. UO.ColorPrint(color, text) – 색상 우선.
- [UO.Print](KO-UO-Topic-client-ui#uoprint-1) · [UO.CharPrint](KO-UO-Topic-client-ui#uocharprint) · [UO.Say](KO-UO-Topic-speech-chat#uosay-1) · [UO.ConColor](KO-UO-Topic-client-ui#uoconcolor)

<a name="uo-print-예시-csx"></a>
### 예시 .csx

```csharp
UO.Print("C# script started");
UO.Print($"Position: {UO.GetX()}, {UO.GetY()}");
```

<a name="uo-print-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-print-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문이며 반환 값이 없습니다(`void`). 메시지 내용은 호출에 직접 표시됩니다.

```csharp
UO.Print("Hello from C#");
```

<a name="uo-print-1-간략한-보고서---직접-스크립트"></a>
#### 1. 간략한 보고서 - 직접 스크립트

**매개변수와 실행 흐름:**

- 처리됨=12 — 이미 처리된 항목의 데모 수입니다. Convert.ToString를 문자열로 변환합니다. 이 예에서는 숫자만 보고합니다. 객체 자체를 전송하지는 않습니다.

```csharp
var processed = 12;
UO.Print("Processed item entries: " + Convert.ToString(processed), 0x0044);
```

<a name="uo-print-2-과부하-경고---스크립트-기능"></a>
#### 2. 과부하 경고 - 스크립트 기능

**매개변수와 실행 흐름:**

- 캐릭터의 무게와 최대값을 읽어옵니다. 0/알 수 없는 최대값은 과부하로 간주되지 않습니다. 무게가 최대값보다 크면 한 줄이 인쇄되고 Main이 끝납니다. 물건은 버리지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.Print("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum), 0x0044);
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-print-3-중량-변경만-보고---스크립트-클래스"></a>
#### 3. 중량 변경만 보고 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Main은 가중치를 기억하고 1000 밀리초를 기다린 후 완전히 선언된 ReportWeight를 호출합니다. 보조자는 무게가 변경된 경우에만 인쇄하고 다음 점검을 위해 새 무게를 반환합니다. 그 자체로는 무한 루프를 생성하지 않습니다.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.Print("Weight changed: " + Convert.ToString(current), 0x0044);
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-print-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-print-uoprintmsg--uoprintany"></a>
#### `UO.Print(msg)` — `UO.Print(Any)`

**매개변수:** `msg` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Print`](KO-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoprint).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](KO-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeprint): `bridge.Print(msg.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `msg.ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Print(InjectionValue msg)

        {

            bridge.Print(msg.ToString());

        }
```

<a name="uo-print-uoprintmsg-color--uoprintanyany"></a>
#### `UO.Print(msg, color)` — `UO.Print(Any,Any)`

**매개변수:** `msg` (Any), `color` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Print`](KO-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoprint).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](KO-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeprint): `bridge.Print(NumberConversions.ToInt(color), msg.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `msg.ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Print(InjectionValue msg, InjectionValue color)

        {

            bridge.Print(NumberConversions.ToInt(color), msg.ToString());

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-removefigure"></a>
## UO.RemoveFigure

[Українська](UO-Topic-client-ui#uoremovefigure) · [Русский](RU-UO-Topic-client-ui#uoremovefigure) · [English](EN-UO-Topic-client-ui#uoremovefigure) · [Deutsch](DE-UO-Topic-client-ui#uoremovefigure) · [Français](FR-UO-Topic-client-ui#uoremovefigure) · [Italiano](IT-UO-Topic-client-ui#uoremovefigure) · [Español](ES-UO-Topic-client-ui#uoremovefigure) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoremovefigure) · [日本語](JA-UO-Topic-client-ui#uoremovefigure) · [한국어](KO-UO-Topic-client-ui#uoremovefigure)

<a name="uo-removefigure-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.RemoveFigure(object? figureID);
```

ID로 지역 지도 그림을 삭제합니다.

<a name="uo-removefigure-매개변수"></a>
### 매개변수

- `figureID` - int ID, AddFigure를 반환했습니다. 이것은 serial 아이템도 아니고 ID 검프도 아닙니다.

<a name="uo-removefigure-반환값"></a>
### 반환값

int — 브리지의 결과.RemoveMapFigure: 1/0 제거된 그림의 존재 여부. 브릿지 결과에 관계없이 런타임 항목이 삭제됩니다.

<a name="uo-removefigure-동작"></a>
### 동작

- 먼저 bridge.RemoveMapFigure를 호출한 다음 state.MapFigures.Remove(id)를 호출하고 브리지 결과를 반환합니다. 알 수 없음 ID는 모양을 생성하지 않거나 서버 작업을 트리거하지 않습니다.
- 지도의 지역적 모습은 세계의 대상이 아니다. 다른 모양과 서버 형상은 변경되지 않습니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="uo-removefigure-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-removefigure-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

```csharp
var id = UO.AddFigure(new object?[] { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 });
UO.Print("Removed flag: " + Convert.ToString(UO.RemoveFigure(id)));
```

<a name="uo-removefigure-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- ID로 지역 지도 그림을 삭제합니다.

```csharp
UO.Print(UO.RemoveFigure(1));
```

<a name="uo-removefigure-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 먼저 bridge.RemoveMapFigure를 호출한 다음 state.MapFigures.Remove(id)를 호출하고 브리지 결과를 반환합니다. 알 수 없음 ID는 모양을 생성하지 않거나 서버 작업을 트리거하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] figure = new dynamic[checked((int)(10) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = UO.GetX() + 1;
    figure[5] = UO.GetY() + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    figure[10] = "Example";
    var id = UO.AddFigure(figure);
    if (Truth(id > 0))
    {
        UO.Print(UO.RemoveFigure(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-removefigure-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 지도의 지역적 모습은 세계의 대상이 아니다. 다른 모양과 서버 형상은 변경되지 않습니다.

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
        var id = 1;
        var first = UO.RemoveFigure(id);
        var second = UO.RemoveFigure(id);
        UO.Print(Convert.ToString(first) + " " + Convert.ToString(second));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-removefigure-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-removefigure-uoremovefigurefigureid--uoremovefigureany"></a>
#### `UO.RemoveFigure(figureID)` — `UO.RemoveFigure(Any)`

**매개변수:** `figureID` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-19).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveMapFigure`](KO-Runtime-Helpers-9#classicuogamemanagersclassicuoinjectionapibridgeremovemapfigure): `bridge.RemoveMapFigure(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "removefigure":

                {

                    int id = Arg(0);

                    int removed = bridge.RemoveMapFigure(id);

                    state.MapFigures.Remove(id);

                    return new InjectionValue(removed);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-serverprint"></a>
## UO.ServerPrint

[Українська](UO-Topic-client-ui#uoserverprint) · [Русский](RU-UO-Topic-client-ui#uoserverprint) · [English](EN-UO-Topic-client-ui#uoserverprint) · [Deutsch](DE-UO-Topic-client-ui#uoserverprint) · [Français](FR-UO-Topic-client-ui#uoserverprint) · [Italiano](IT-UO-Topic-client-ui#uoserverprint) · [Español](ES-UO-Topic-client-ui#uoserverprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoserverprint) · [日本語](JA-UO-Topic-client-ui#uoserverprint) · [한국어](KO-UO-Topic-client-ui#uoserverprint)

<a name="uo-serverprint-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.ServerPrint(object? message);
```

스크립트 진행 또는 중지 조건에 대한 로컬 메시지를 표시합니다. 보시다시피 다른 플레이어는 아닙니다.

<a name="uo-serverprint-매개변수"></a>
### 매개변수

<a name="uo-serverprint-반환값"></a>
### 반환값

반환 유형이 `void`인 메서드에 대한 호출은 독립 실행형 문 C#로 작성됩니다. 결과를 할당하거나 확인할 수 없습니다. 명세서를 작성한다고 해서 게임 서버의 확인이 이루어지는 것은 아닙니다.

<a name="uo-serverprint-동작"></a>
### 동작

- 메시지는 게임창 좌측하단과 로컬로그로 이동합니다. 출력 IDE에서 사본을 사용할 수 있습니다. 관리자의 일반 로그에서 스크립트 메시지 필터를 활성화하면 게임 창 없이 항목을 사용할 수 있습니다. 서버 시스템 메시지 필터는 그러한 레코드를 선택하지 않습니다. 네트워크 음성 패킷이 전송되지 않습니다. 머리 위의 비문에는 UO.CharPrint이 있습니다.
- `UO.Print`는 게임 메시지 로그에 새 항목을 추가합니다. 먼저 원하는 검색 문자열/결과를 읽거나 저장한 다음 진단 메시지를 기록합니다. 빠른 루프에서는 모든 반복이 아닌 변경 사항이 발생할 때 메시지를 기록합니다.
- 색상이 없으면 hue 0x03B2가 사용됩니다. UO.Print(text, color)는 텍스트를 먼저 받아들입니다. UO.ColorPrint(color, text) – 색상 우선.
- 서버 이름이나 네트워크 메시지와의 유사성에도 불구하고 이 명령은 로컬 텍스트만 인쇄합니다. 전 세계와 대화하려면 UO.Say를 사용하세요.
- [UO.Print](KO-UO-Topic-client-ui#uoprint-1) · [UO.CharPrint](KO-UO-Topic-client-ui#uocharprint) · [UO.Say](KO-UO-Topic-speech-chat#uosay-1) · [UO.ConColor](KO-UO-Topic-client-ui#uoconcolor)

<a name="uo-serverprint-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-serverprint-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문이며 반환 값이 없습니다(`void`). 메시지 내용은 호출에 직접 표시됩니다.

```csharp
UO.ServerPrint("Hello from C#");
```

<a name="uo-serverprint-1-간략한-보고서---직접-스크립트"></a>
#### 1. 간략한 보고서 - 직접 스크립트

**매개변수와 실행 흐름:**

- 처리됨=12 — 이미 처리된 항목의 데모 수입니다. Convert.ToString를 문자열로 변환합니다. 이 예에서는 숫자만 보고합니다. 객체 자체를 전송하지는 않습니다.

```csharp
var processed = 12;
UO.ServerPrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-serverprint-2-과부하-경고---스크립트-기능"></a>
#### 2. 과부하 경고 - 스크립트 기능

**매개변수와 실행 흐름:**

- 캐릭터의 무게와 최대값을 읽어옵니다. 0/알 수 없는 최대값은 과부하로 간주되지 않습니다. 무게가 최대값보다 크면 한 줄이 인쇄되고 Main이 끝납니다. 물건은 버리지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ServerPrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-serverprint-3-중량-변경만-보고---스크립트-클래스"></a>
#### 3. 중량 변경만 보고 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Main은 가중치를 기억하고 1000 밀리초를 기다린 후 완전히 선언된 ReportWeight를 호출합니다. 보조자는 무게가 변경된 경우에만 인쇄하고 다음 점검을 위해 새 무게를 반환합니다. 그 자체로는 무한 루프를 생성하지 않습니다.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ServerPrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-serverprint-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-serverprint-uoserverprintmessage--uoserverprintstring"></a>
#### `UO.ServerPrint(message)` — `UO.ServerPrint(String)`

**매개변수:** `message` (String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ServerPrint`](KO-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoserverprint).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint`](KO-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgeserverprint): `bridge.ServerPrint(message)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void ServerPrint(string message) => bridge.ServerPrint(message);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setshowz"></a>
## UO.SetShowZ

[Українська](UO-Topic-client-ui#uosetshowz) · [Русский](RU-UO-Topic-client-ui#uosetshowz) · [English](EN-UO-Topic-client-ui#uosetshowz) · [Deutsch](DE-UO-Topic-client-ui#uosetshowz) · [Français](FR-UO-Topic-client-ui#uosetshowz) · [Italiano](IT-UO-Topic-client-ui#uosetshowz) · [Español](ES-UO-Topic-client-ui#uosetshowz) · [繁體中文](ZH-TW-UO-Topic-client-ui#uosetshowz) · [日本語](JA-UO-Topic-client-ui#uosetshowz) · [한국어](KO-UO-Topic-client-ui#uosetshowz)

<a name="uo-setshowz-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetShowZ(object? stateValue);
```

로컬 플래그 showZ 런타임을 변경합니다.

<a name="uo-setshowz-매개변수"></a>
### 매개변수

- `stateValue` - 0가 꺼집니다. 0이 아닌 모든 정수가 포함됩니다.

<a name="uo-setshowz-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-setshowz-동작"></a>
### 동작

- showZ에 NumberConversions.ToInt 뒤에 0 또는 1 값을 할당합니다. 이 함수 자체는 좌표를 변경하지 않으며 패킷을 보내지도 않습니다.
- 이는 현재 런타임의 호환성 저장소입니다. 프로젝트 비공개 mulPath/showZ에는 소비자가 없습니다. 변경 사항은 자산을 다시 로드하거나 높이 표시를 변경하지 않습니다.

<a name="uo-setshowz-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-setshowz-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetShowZ");
UO.SetShowZ(1);
```

<a name="uo-setshowz-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 로컬 플래그 showZ 런타임을 변경합니다.

```csharp
UO.SetShowZ(1);
```

<a name="uo-setshowz-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- showZ에 NumberConversions.ToInt 뒤에 0 또는 1 값을 할당합니다. 이 함수 자체는 좌표를 변경하지 않으며 패킷을 보내지도 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetShowZ(0);
    return null;
}
```

<a name="uo-setshowz-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이는 현재 런타임의 호환성 저장소입니다. 프로젝트 비공개 mulPath/showZ에는 소비자가 없습니다. 변경 사항은 자산을 다시 로드하거나 높이 표시를 변경하지 않습니다.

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
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetShowZ(value);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setshowz-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-setshowz-uosetshowzstatevalue--uosetshowzany"></a>
#### `UO.SetShowZ(stateValue)` — `UO.SetShowZ(Any)`

**매개변수:** `stateValue` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SetShowZ`](KO-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuosetshowz).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(stateValue)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetShowZ(InjectionValue stateValue) => showZ = NumberConversions.ToInt(stateValue) != 0 ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setsilentmode"></a>
## UO.SetSilentMode

[Українська](UO-Topic-client-ui#uosetsilentmode) · [Русский](RU-UO-Topic-client-ui#uosetsilentmode) · [English](EN-UO-Topic-client-ui#uosetsilentmode) · [Deutsch](DE-UO-Topic-client-ui#uosetsilentmode) · [Français](FR-UO-Topic-client-ui#uosetsilentmode) · [Italiano](IT-UO-Topic-client-ui#uosetsilentmode) · [Español](ES-UO-Topic-client-ui#uosetsilentmode) · [繁體中文](ZH-TW-UO-Topic-client-ui#uosetsilentmode) · [日本語](JA-UO-Topic-client-ui#uosetsilentmode) · [한국어](KO-UO-Topic-client-ui#uosetsilentmode)

<a name="uo-setsilentmode-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetSilentMode(object? value);
```

로컬 플래그 SilentMode 런타임을 변경합니다.

<a name="uo-setsilentmode-매개변수"></a>
### 매개변수

- `value` - 0가 꺼집니다. 0이 아닌 모든 정수가 포함됩니다.

<a name="uo-setsilentmode-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-setsilentmode-동작"></a>
### 동작

- SilentMode를 0/1로 저장합니다. GumpLinesResult는 플래그를 읽습니다. 0를 사용하면 비어 있지 않은 결과 GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription가 추가로 텍스트 창에 인쇄되어 열립니다. 1를 사용하면 이 추가 표시가 억제됩니다. 반환된 배열은 변경되지 않습니다. 기타 Print 사운드와 서버 메시지는 억제되지 않습니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="uo-setsilentmode-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-setsilentmode-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetSilentMode");
UO.SetSilentMode(1);
```

<a name="uo-setsilentmode-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- SilentMode를 0/1로 저장합니다. GumpLinesResult는 플래그를 읽습니다. 0를 사용하면 비어 있지 않은 결과 GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription가 추가로 텍스트 창에 인쇄되어 열립니다. 1를 사용하면 이 추가 표시가 억제됩니다. 반환된 배열은 변경되지 않습니다. 기타 Print 사운드와 서버 메시지는 억제되지 않습니다.

```csharp
UO.SetSilentMode(1);
```

<a name="uo-setsilentmode-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- SilentMode를 0/1로 저장합니다. GumpLinesResult는 플래그를 읽습니다. 0를 사용하면 비어 있지 않은 결과 GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription가 추가로 텍스트 창에 인쇄되어 열립니다. 1를 사용하면 이 추가 표시가 억제됩니다. 반환된 배열은 변경되지 않습니다. 기타 Print 사운드와 서버 메시지는 억제되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSilentMode(0);
    return null;
}
```

<a name="uo-setsilentmode-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- SilentMode를 0/1로 저장합니다. GumpLinesResult는 플래그를 읽습니다. 0를 사용하면 비어 있지 않은 결과 GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription가 추가로 텍스트 창에 인쇄되어 열립니다. 1를 사용하면 이 추가 표시가 억제됩니다. 반환된 배열은 변경되지 않습니다. 기타 Print 사운드와 서버 메시지는 억제되지 않습니다.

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
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetSilentMode(value);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setsilentmode-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-setsilentmode-uosetsilentmodevalue--uosetsilentmodeany"></a>
#### `UO.SetSilentMode(value)` — `UO.SetSilentMode(Any)`

**매개변수:** `value` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-15).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setsilentmode": state.SilentMode = Arg(0) != 0 ? 1 : 0; return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-showjournal"></a>
## UO.ShowJournal

[Українська](UO-Topic-client-ui#uoshowjournal) · [Русский](RU-UO-Topic-client-ui#uoshowjournal) · [English](EN-UO-Topic-client-ui#uoshowjournal) · [Deutsch](DE-UO-Topic-client-ui#uoshowjournal) · [Français](FR-UO-Topic-client-ui#uoshowjournal) · [Italiano](IT-UO-Topic-client-ui#uoshowjournal) · [Español](ES-UO-Topic-client-ui#uoshowjournal) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoshowjournal) · [日本語](JA-UO-Topic-client-ui#uoshowjournal) · [한국어](KO-UO-Topic-client-ui#uoshowjournal)

<a name="uo-showjournal-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.ShowJournal();
```

로컬 클라이언트 로그 창을 엽니다.

<a name="uo-showjournal-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-showjournal-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-showjournal-동작"></a>
### 동작

- ShowJournal는 GameActions.OpenJournal(_world)를 호출합니다. 기록이 지워지지 않으며 텍스트가 서버로 전송되지 않습니다.
- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

<a name="uo-showjournal-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-showjournal-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.ShowJournal");
UO.ShowJournal();
```

<a name="uo-showjournal-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 로컬 클라이언트 로그 창을 엽니다.

```csharp
UO.ShowJournal();
```

<a name="uo-showjournal-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ShowJournal는 GameActions.OpenJournal(_world)를 호출합니다. 기록이 지워지지 않으며 텍스트가 서버로 전송되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print("Journal example");
    UO.ShowJournal();
    return null;
}
```

<a name="uo-showjournal-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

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
        UO.ShowJournal();
        UO.Print(UO.LineCount());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-showjournal-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-showjournal-uoshowjournal--uoshowjournal"></a>
#### `UO.ShowJournal()` — `UO.ShowJournal()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowJournal`](KO-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgeshowjournal): `bridge.ShowJournal()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "showjournal": bridge.ShowJournal(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-snap"></a>
## UO.Snap

[Українська](UO-Topic-client-ui#uosnap) · [Русский](RU-UO-Topic-client-ui#uosnap) · [English](EN-UO-Topic-client-ui#uosnap) · [Deutsch](DE-UO-Topic-client-ui#uosnap) · [Français](FR-UO-Topic-client-ui#uosnap) · [Italiano](IT-UO-Topic-client-ui#uosnap) · [Español](ES-UO-Topic-client-ui#uosnap) · [繁體中文](ZH-TW-UO-Topic-client-ui#uosnap) · [日本語](JA-UO-Topic-client-ui#uosnap) · [한국어](KO-UO-Topic-client-ui#uosnap)

<a name="uo-snap-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Snap();
int UO.Snap(object? name);
int UO.Snap(object? name, object? quality);
int UO.Snap(object? file, object? quality, object? includeUI);
```

클라이언트 그래픽 창의 스냅샷을 저장합니다.

<a name="uo-snap-매개변수"></a>
### 매개변수

- `name` — 선택적 파일 이름. .jpg/.jpeg는 JPEG를 선택하고, 기타/없음은 PNG를 선택합니다. 이름의 디렉토리가 제거됩니다. 기본 이름만 사용됩니다.
- `file` — 선택적 파일 이름. .jpg/.jpeg는 JPEG를 선택하고, 기타/없음은 PNG를 선택합니다. 이름의 디렉토리가 제거됩니다. 기본 이름만 사용됩니다.
- `quality` — 선택 사항 int, 기본값은 100, 1..100로 제한됩니다. JPEG에 영향을 미칩니다. PNG는 손실 품질을 사용하지 않습니다.
- `includeUI` - 선택 사항 bool, 기본값 true. false는 UI 없이 세계/조명을 그립니다.

<a name="uo-snap-반환값"></a>
### 반환값

숫자 플래그 int: 1 - 이미지 파일이 저장됨, 0 - 캡처/쓰기 오류. 그래픽 창이 없으면 RequireGameView는 TakeScreenshot 이전에 오류를 발생시킵니다.

<a name="uo-snap-동작"></a>
### 동작

- TakeScreenshot는 ExecutablePath/Data/Client/Screenshots에 기록하고, 잘못된 이름 문자를 삭제하고, 비어 있는 경우 자동으로 날짜별로 이름을 선택하고, 기존 파일이 있는 경우 _2/_3을 추가합니다. 임의의 절대 경로는 사용되지 않습니다.
- UI를 사용하면 백버퍼를 읽습니다. UI 없이 RenderTarget2D를 만들고 세상을 렌더링합니다. JPEG는 복원을 통해 FNA_GRAPHICS_JPEG_SAVE_QUALITY를 임시로 설정합니다. PNG SaveAsPng. TakeScreenshot 내부의 오류는 기록되어 0로 표시됩니다.

<a name="uo-snap-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-snap-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Snap();
UO.Print("Snap: " + Convert.ToString(result));
```

<a name="uo-snap-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 클라이언트 그래픽 창의 스냅샷을 저장합니다.

```csharp
UO.Print(UO.Snap());
```

<a name="uo-snap-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- TakeScreenshot는 ExecutablePath/Data/Client/Screenshots에 기록하고, 잘못된 이름 문자를 삭제하고, 비어 있는 경우 자동으로 날짜별로 이름을 선택하고, 기존 파일이 있는 경우 _2/_3을 추가합니다. 임의의 절대 경로는 사용되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Snap("manual-example.jpg", 85));
    return null;
}
```

<a name="uo-snap-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- UI를 사용하면 백버퍼를 읽습니다. UI 없이 RenderTarget2D를 만들고 세상을 렌더링합니다. JPEG는 복원을 통해 FNA_GRAPHICS_JPEG_SAVE_QUALITY를 임시로 설정합니다. PNG SaveAsPng. TakeScreenshot 내부의 오류는 기록되어 0로 표시됩니다.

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
        UO.Print(UO.Snap("manual-world.png", 100, false));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-snap-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-snap-uosnap--uosnap"></a>
#### `UO.Snap()` — `UO.Snap()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](KO-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuosnap).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](KO-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgesnap): `bridge.Snap(null, 100, true)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Snap() => bridge.Snap(null, 100, true);
```

<a name="uo-snap-uosnapname--uosnapstring"></a>
#### `UO.Snap(name)` — `UO.Snap(String)`

**매개변수:** `name` (String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](KO-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuosnap-1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](KO-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgesnap): `bridge.Snap(name, 100, true)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name) => bridge.Snap(name, 100, true);
```

<a name="uo-snap-uosnapname-quality--uosnapstringinteger"></a>
#### `UO.Snap(name, quality)` — `UO.Snap(String,Integer)`

**매개변수:** `name` (String), `quality` (Integer)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](KO-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuosnap).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](KO-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgesnap): `bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name, int quality) => bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true);
```

<a name="uo-snap-uosnapfile-quality-includeui--uosnapanyanyany"></a>
#### `UO.Snap(file, quality, includeUI)` — `UO.Snap(Any,Any,Any)`

**매개변수:** `file` (Any), `quality` (Any), `includeUI` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Snap]`](KO-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoregister-snap).
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](KO-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuosnap-1): `Snap(values[0].ToString(), NumberConversions.ToInt(values[1]), ToBoolean(values[2]))`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `values[0].ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](KO-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuotoboolean): `ToBoolean(values[2])`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(Snap(values[0].ToString(), NumberConversions.ToInt(values[1]), ToBoolean(values[2])))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-textclear"></a>
## UO.TextClear

[Українська](UO-Topic-client-ui#uotextclear) · [Русский](RU-UO-Topic-client-ui#uotextclear) · [English](EN-UO-Topic-client-ui#uotextclear) · [Deutsch](DE-UO-Topic-client-ui#uotextclear) · [Français](FR-UO-Topic-client-ui#uotextclear) · [Italiano](IT-UO-Topic-client-ui#uotextclear) · [Español](ES-UO-Topic-client-ui#uotextclear) · [繁體中文](ZH-TW-UO-Topic-client-ui#uotextclear) · [日本語](JA-UO-Topic-client-ui#uotextclear) · [한국어](KO-UO-Topic-client-ui#uotextclear)

<a name="uo-textclear-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.TextClear();
```

로컬 텍스트 창의 버퍼를 지웁니다.

<a name="uo-textclear-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-textclear-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-textclear-동작"></a>
### 동작

- _textWindow를 지웁니다. 창이 열려 있으면 빈 목록으로 다시 표시합니다. 닫힌 창은 닫힌 상태로 유지됩니다. 클라이언트 로그는 지워지지 않습니다.
- 작업은 로컬 인터페이스/버퍼입니다. 네트워크 메시지나 서버 확인이 없습니다.

<a name="uo-textclear-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-textclear-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.TextClear");
UO.TextClear();
```

<a name="uo-textclear-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 로컬 텍스트 창의 버퍼를 지웁니다.

```csharp
UO.TextClear();
```

<a name="uo-textclear-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- _textWindow를 지웁니다. 창이 열려 있으면 빈 목록으로 다시 표시합니다. 닫힌 창은 닫힌 상태로 유지됩니다. 클라이언트 로그는 지워지지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Old line");
    UO.TextClear();
    return null;
}
```

<a name="uo-textclear-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 작업은 로컬 인터페이스/버퍼입니다. 네트워크 메시지나 서버 확인이 없습니다.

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
        UO.TextClose();
        UO.TextClear();
        UO.TextOpen();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-textclear-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-textclear-uotextclear--uotextclear"></a>
#### `UO.TextClear()` — `UO.TextClear()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.TextClear`](KO-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuotextclear).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](KO-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgetextclear): `bridge.TextClear()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void TextClear() => bridge.TextClear();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-textclose"></a>
## UO.TextClose

[Українська](UO-Topic-client-ui#uotextclose) · [Русский](RU-UO-Topic-client-ui#uotextclose) · [English](EN-UO-Topic-client-ui#uotextclose) · [Deutsch](DE-UO-Topic-client-ui#uotextclose) · [Français](FR-UO-Topic-client-ui#uotextclose) · [Italiano](IT-UO-Topic-client-ui#uotextclose) · [Español](ES-UO-Topic-client-ui#uotextclose) · [繁體中文](ZH-TW-UO-Topic-client-ui#uotextclose) · [日本語](JA-UO-Topic-client-ui#uotextclose) · [한국어](KO-UO-Topic-client-ui#uotextclose)

<a name="uo-textclose-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.TextClose();
```

로컬 텍스트 창을 닫고 버퍼를 저장합니다.

<a name="uo-textclose-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-textclose-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-textclose-동작"></a>
### 동작

- _textWindowOpen=false를 설정하고 기존 YokoTextWindowGump를 삭제합니다. _textWindow 목록은 지워지지 않습니다. TextOpen는 해당 행을 다시 표시합니다.
- 작업은 로컬 인터페이스/버퍼입니다. 네트워크 메시지나 서버 확인이 없습니다.

<a name="uo-textclose-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-textclose-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.TextClose");
UO.TextClose();
```

<a name="uo-textclose-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 로컬 텍스트 창을 닫고 버퍼를 저장합니다.

```csharp
UO.TextClose();
```

<a name="uo-textclose-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- _textWindowOpen=false를 설정하고 기존 YokoTextWindowGump를 삭제합니다. _textWindow 목록은 지워지지 않습니다. TextOpen는 해당 행을 다시 표시합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Retained line");
    UO.TextClose();
    return null;
}
```

<a name="uo-textclose-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 작업은 로컬 인터페이스/버퍼입니다. 네트워크 메시지나 서버 확인이 없습니다.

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
        UO.TextPrint("Retained line");
        UO.TextClose();
        UO.Wait(250);
        UO.TextOpen();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-textclose-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-textclose-uotextclose--uotextclose"></a>
#### `UO.TextClose()` — `UO.TextClose()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.TextClose`](KO-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuotextclose).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClose`](KO-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgetextclose): `bridge.TextClose()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void TextClose() => bridge.TextClose();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-textopen"></a>
## UO.TextOpen

[Українська](UO-Topic-client-ui#uotextopen) · [Русский](RU-UO-Topic-client-ui#uotextopen) · [English](EN-UO-Topic-client-ui#uotextopen) · [Deutsch](DE-UO-Topic-client-ui#uotextopen) · [Français](FR-UO-Topic-client-ui#uotextopen) · [Italiano](IT-UO-Topic-client-ui#uotextopen) · [Español](ES-UO-Topic-client-ui#uotextopen) · [繁體中文](ZH-TW-UO-Topic-client-ui#uotextopen) · [日本語](JA-UO-Topic-client-ui#uotextopen) · [한국어](KO-UO-Topic-client-ui#uotextopen)

<a name="uo-textopen-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.TextOpen();
```

로컬 텍스트 창을 엽니다.

<a name="uo-textopen-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-textopen-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-textopen-동작"></a>
### 동작

- _textWindowOpen=true을 저장하고 YokoTextWindowGump를 호출합니다.현재 _textWindow로 표시합니다. 버퍼는 지워지지 않습니다. 다시 열면 누적된 행이 표시됩니다.
- 작업은 로컬 인터페이스/버퍼입니다. 네트워크 메시지나 서버 확인이 없습니다.

<a name="uo-textopen-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-textopen-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.TextOpen");
UO.TextOpen();
```

<a name="uo-textopen-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 로컬 텍스트 창을 엽니다.

```csharp
UO.TextOpen();
```

<a name="uo-textopen-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- _textWindowOpen=true을 저장하고 YokoTextWindowGump를 호출합니다.현재 _textWindow로 표시합니다. 버퍼는 지워지지 않습니다. 다시 열면 누적된 행이 표시됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Example");
    UO.TextOpen();
    return null;
}
```

<a name="uo-textopen-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 작업은 로컬 인터페이스/버퍼입니다. 네트워크 메시지나 서버 확인이 없습니다.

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
        UO.TextOpen();
        UO.Wait(500);
        UO.TextClose();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-textopen-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-textopen-uotextopen--uotextopen"></a>
#### `UO.TextOpen()` — `UO.TextOpen()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.TextOpen`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuotextopen).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](KO-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgetextopen): `bridge.TextOpen()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void TextOpen() => bridge.TextOpen();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-textprint"></a>
## UO.TextPrint

[Українська](UO-Topic-client-ui#uotextprint) · [Русский](RU-UO-Topic-client-ui#uotextprint) · [English](EN-UO-Topic-client-ui#uotextprint) · [Deutsch](DE-UO-Topic-client-ui#uotextprint) · [Français](FR-UO-Topic-client-ui#uotextprint) · [Italiano](IT-UO-Topic-client-ui#uotextprint) · [Español](ES-UO-Topic-client-ui#uotextprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uotextprint) · [日本語](JA-UO-Topic-client-ui#uotextprint) · [한국어](KO-UO-Topic-client-ui#uotextprint)

<a name="uo-textprint-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.TextPrint(object? text);
```

로컬 텍스트 창에 줄을 추가하고 엽니다.

<a name="uo-textprint-매개변수"></a>
### 매개변수

- `text` — ToString을 통한 텍스트; 전송된 상태로 저장됩니다.

<a name="uo-textprint-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-textprint-동작"></a>
### 동작

- 한계에서 MaxTextWindowLines=2000는 이전 줄을 제거한 다음 텍스트나 빈 줄을 추가하고 _textWindowOpen=true를 설정하고 창을 표시합니다. 이는 로그의 UO.Print도 아니고 서버에 대한 음성도 아닙니다.
- 작업은 로컬 인터페이스/버퍼입니다. 네트워크 메시지나 서버 확인이 없습니다.

<a name="uo-textprint-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-textprint-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.TextPrint");
UO.TextPrint("Example");
```

<a name="uo-textprint-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 로컬 텍스트 창에 줄을 추가하고 엽니다.

```csharp
UO.TextPrint("Example");
```

<a name="uo-textprint-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 한계에서 MaxTextWindowLines=2000는 이전 줄을 제거한 다음 텍스트나 빈 줄을 추가하고 _textWindowOpen=true를 설정하고 창을 표시합니다. 이는 로그의 UO.Print도 아니고 서버에 대한 음성도 아닙니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "Line 1";
    UO.TextPrint(message);
    UO.TextPrint("Line 2");
    return null;
}
```

<a name="uo-textprint-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 작업은 로컬 인터페이스/버퍼입니다. 네트워크 메시지나 서버 확인이 없습니다.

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
        UO.TextClear();
        UO.TextPrint("Fresh report");
        UO.TextClose();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-textprint-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-textprint-uotextprinttext--uotextprintstring"></a>
#### `UO.TextPrint(text)` — `UO.TextPrint(String)`

**매개변수:** `text` (String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.TextPrint`](KO-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuotextprint).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](KO-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgetextprint): `bridge.TextPrint(text)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void TextPrint(string text) => bridge.TextPrint(text);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-updatefigure"></a>
## UO.UpdateFigure

[Українська](UO-Topic-client-ui#uoupdatefigure) · [Русский](RU-UO-Topic-client-ui#uoupdatefigure) · [English](EN-UO-Topic-client-ui#uoupdatefigure) · [Deutsch](DE-UO-Topic-client-ui#uoupdatefigure) · [Français](FR-UO-Topic-client-ui#uoupdatefigure) · [Italiano](IT-UO-Topic-client-ui#uoupdatefigure) · [Español](ES-UO-Topic-client-ui#uoupdatefigure) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoupdatefigure) · [日本語](JA-UO-Topic-client-ui#uoupdatefigure) · [한국어](KO-UO-Topic-client-ui#uoupdatefigure)

<a name="uo-updatefigure-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.UpdateFigure(object? figureID, object? figure);
```

기존 지역 지도 그림의 설명을 대체합니다.

<a name="uo-updatefigure-매개변수"></a>
### 매개변수

- `figureID` - int ID 상태입니다. MapFigures가 AddFigure에서 수신되었습니다. 알 수 없음 ID는 0를 제공합니다.
- `figure` — [kind,coord,x1,y1,x2,y2,brushColor,brushStyle,color,worldNum,text]가 포함된 배열 또는 문자열 | 최소 첫 번째 9 숫자 필드; worldNum는 기본적으로 현재 지도이고, 기본적으로 텍스트는 비어 있습니다.
- `figure[0] (kind)` - 종류는 0..4, coord - 0..1, FigureID - 양수여야 합니다. WorldMapGump.SetYokoMapFigure는 이러한 경계를 위반하면 0를 반환합니다.
- `figure[1] (coord)` - 종류는 0..4, coord - 0..1, FigureID - 양수여야 합니다. WorldMapGump.SetYokoMapFigure는 이러한 경계를 위반하면 0를 반환합니다.

<a name="uo-updatefigure-반환값"></a>
### 반환값

숫자 플래그 int: 1 - 구문 분석이 성공했고 브리지되었습니다. SetMapFigure가 0이 아닌 결과를 반환한 후 레코드가 업데이트되었습니다. 0 - 아니요 ID, 구조/숫자 텍스트 필드 오류 또는 브리지 실패.

<a name="uo-updatefigure-동작"></a>
### 동작

- TryMapFigureArg는 배열 또는 |string를 허용합니다. 첫 번째 9 필드가 변환됩니다. 숫자 텍스트는 TryStr2Int로 확인됩니다. 지원되지 않는 보기/짧은 표기법 - 0, 기타 보기 변환 오류로 인해 스크립트가 중단될 수 있습니다.
- 브릿지가 실패하면 기존 런타임 항목이 대체되지 않습니다. 성공하면 SerializeMapFigure를 10 숫자 필드 및 텍스트와 함께 저장합니다. 그림은 로컬에만 해당되며 서버 항목에는 해당되지 않습니다.
- 종류: 0 선, 1 타원(32 윤곽선 세그먼트), 2 직사각형 윤곽선, 3 화살표, 4 텍스트. coord=0 — 지도로 변환된 세계 좌표, coord=1 — 지도 그리기 영역을 기준으로 한 픽셀. x1/y1 및 x2/y2 - 끝/경계; 세계 화살표 x2=y2=0의 경우 플레이어의 시작과 x1/y1의 목표를 설정합니다. color — 0x00BBGGRR (마이너 byte 빨간색), 윤곽선 색상. brushColor/brushStyle가 저장되었지만 렌더링에서는 이를 읽지 않습니다. 채우기가 없습니다. worldNum<0는 모든 지도에 표시되며, 그렇지 않으면 지정된 지도에만 표시됩니다. 텍스트는 외곽선 색상이 아닌 지도 글꼴의 첫 번째 지점(텍스트가 아닌 도형의 경우 +3 픽셀)에 그려집니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="uo-updatefigure-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-updatefigure-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

```csharp
object?[] figure = { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 };
var id = UO.AddFigure(figure);
figure[8] = 65280;
UO.Print("Updated flag: " + Convert.ToString(UO.UpdateFigure(id, figure)));
```

<a name="uo-updatefigure-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 기존 지역 지도 그림의 설명을 대체합니다.

```csharp
dynamic[] figure = new dynamic[checked((int)(8) + 1)];
figure[0] = 0;
figure[1] = 0;
figure[2] = 100;
figure[3] = 100;
figure[4] = 101;
figure[5] = 101;
figure[6] = 0;
figure[7] = 0;
figure[8] = 0;
UO.Print(UO.UpdateFigure(1, figure));
```

<a name="uo-updatefigure-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- TryMapFigureArg는 배열 또는 |string를 허용합니다. 첫 번째 9 필드가 변환됩니다. 숫자 텍스트는 TryStr2Int로 확인됩니다. 지원되지 않는 보기/짧은 표기법 - 0, 기타 보기 변환 오류로 인해 스크립트가 중단될 수 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] figure = new dynamic[checked((int)(10) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = UO.GetX() + 1;
    figure[5] = UO.GetY() + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    figure[10] = "Example";
    var id = UO.AddFigure(figure);
    if (Truth(id > 0))
    {
        UO.Print(UO.UpdateFigure(id, figure));
        UO.RemoveFigure(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-updatefigure-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 브릿지가 실패하면 기존 런타임 항목이 대체되지 않습니다. 성공하면 SerializeMapFigure를 10 숫자 필드 및 텍스트와 함께 저장합니다. 그림은 로컬에만 해당되며 서버 항목에는 해당되지 않습니다.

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
        var figure = "0|0|100|100|101|101|0|0|0";
        UO.Print(UO.UpdateFigure(1, figure));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-updatefigure-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-updatefigure-uoupdatefigurefigureid-figure--uoupdatefigureanyany"></a>
#### `UO.UpdateFigure(figureID, figure)` — `UO.UpdateFigure(Any,Any)`

**매개변수:** `figureID` (Any), `figure` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-18).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`](KO-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytrymapfigurearg): `TryMapFigureArg(1, out int[] figure, out string figureText)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`](KO-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgesetmapfigure): `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::SerializeMapFigure`](KO-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityserializemapfigure): `SerializeMapFigure(figure, figureText)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "updatefigure":

                {

                    int id = Arg(0);

                    if (!state.MapFigures.ContainsKey(id) || !TryMapFigureArg(1, out int[] figure, out string figureText))

                        return InjectionValue.False;

                    if (bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText) == 0)

                        return InjectionValue.False;

                    state.MapFigures[id] = SerializeMapFigure(figure, figureText);

                    return InjectionValue.True;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
