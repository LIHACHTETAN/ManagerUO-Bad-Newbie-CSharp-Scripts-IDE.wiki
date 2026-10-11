[Українська](API-UO-AddFigure) · [Русский](RU-API-UO-AddFigure) · [English](EN-API-UO-AddFigure) · [Deutsch](DE-API-UO-AddFigure) · [Français](FR-API-UO-AddFigure) · [Italiano](IT-API-UO-AddFigure) · [Español](ES-API-UO-AddFigure) · [繁體中文](ZH-TW-API-UO-AddFigure) · [日本語](JA-API-UO-AddFigure) · [한국어](KO-API-UO-AddFigure)

# UO.AddFigure

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.AddFigure(object? arg0);
```

ClassicUO 세계 지도에 지역 그림을 추가하고 해당 ID를 반환합니다. 수치는 클라이언트 측에 저장되며 게임 서버에는 통보되지 않습니다.

## 매개변수

## 반환값

`int`는 추가된 수치의 양수 ID입니다. `0` 도형 데이터가 올바르지 않거나 카드가 추가를 거부하면 반환됩니다. 수신된 ID를 `UO.UpdateFigure` 또는 `UO.RemoveFigure`로 전송합니다.

## 동작

- `WorldMapGump`에 대한 로컬 그림을 생성합니다. 선, 타원, 직사각형, 방향 화살표 및 텍스트가 지원됩니다. `fcWorld` 좌표는 지도 변환 및 축척을 따릅니다. `fcScreen`는 지도 창을 기준으로 측정됩니다. 선택한 면의 모양이 표시됩니다.

배열 형식: `[kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text]`. `kind`: `0` 선, `1` 타원, `2` 직사각형, `3` 방향 화살표, `4` 텍스트. `coord`: `0` world, `1` 화면. `color`는 Delphi `TColor`(`0x00BBGGRR`) 바이트 순서를 사용합니다. 세계 좌표와 `x2=0,y2=0`가 있는 화살표의 경우 시작점은 현재 문자입니다. 호환성을 위해 기존 `brushColor` 및 `brushStyle`가 채택되었습니다. 시각적 음영은 Delphi와의 완전한 일치를 보장하지 않습니다.

그림은 삭제/제거되거나 프로세스가 종료될 때까지 클라이언트 컬렉션에 남아 있습니다. 패싯을 변경하면 다른 패싯에 속한 수치만 숨겨집니다.
- 최소 9 필드가 허용됩니다. worldNum가 없으면 현재 카드가 사용됩니다. 텍스트가 없으면 빈 문자열이 사용됩니다. 종류는 0..4, coord - 0..1로 제한됩니다. 다른 의미는 0을 제공합니다. 음수 worldNum는 모든 패싯에 표시할 수 있습니다. ID 카운터는 SetYokoMapFigure가 확인되기 전에 증가하므로 거부된 부분이 ID에 공백을 남길 수 있습니다. 수집 WorldMapGump 정적 진행 중; 한 관리자의 일반 스크립트는 공통 영구 런타임 상태를 사용합니다.
- brushColor 및 brushStyle는 항목에 저장되지만 현재 렌더러에서는 이를 사용하지 않습니다. 선과 직사각형은 윤곽선으로 그려집니다. 타원은 32 세그먼트로 구성됩니다. 텍스트 서명은 kind=4;에 대해서만 그려집니다. 다른 종류는 출력하지 않습니다. 색상은 COLORREF 0x00BBGGRR 형식으로 윤곽선을 지정합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 게임 맵의 빨간색 직사각형 윤곽선 - 직접 스크립트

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

### 2. 캐릭터에서 게임 맵의 한 지점으로의 화살표 - 스크립트 기능

**매개변수와 실행 흐름:**

- world 좌표 및 x2=0,y2=0를 사용하면 화살표의 원점은 그릴 때 캐릭터의 위치에서 가져옵니다. kind=3에 대해 East 값이 있는 텍스트는 출력되지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

### 3. 현재 패싯의 두 점 사이에 파란색 선을 만듭니다. - 스크립트 클래스

**매개변수와 실행 흐름:**

- 현재 패싯의 두 점 사이에 파란색 선을 만듭니다.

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
