[Українська](API-UO-UpdateFigure) · [Русский](RU-API-UO-UpdateFigure) · [English](EN-API-UO-UpdateFigure) · [Deutsch](DE-API-UO-UpdateFigure) · [Français](FR-API-UO-UpdateFigure) · [Italiano](IT-API-UO-UpdateFigure) · [Español](ES-API-UO-UpdateFigure) · [繁體中文](ZH-TW-API-UO-UpdateFigure) · [日本語](JA-API-UO-UpdateFigure) · [한국어](KO-API-UO-UpdateFigure)

# UO.UpdateFigure

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.UpdateFigure(object? arg0, object? arg1);
```

기존 지역 지도 그림의 설명을 대체합니다.

## 매개변수

- `FigureID` - int ID 상태입니다. MapFigures가 AddFigure에서 수신되었습니다. 알 수 없음 ID는 0를 제공합니다.
- `figure` — [kind,coord,x1,y1,x2,y2,brushColor,brushStyle,color,worldNum,text]가 포함된 배열 또는 문자열 | 최소 첫 번째 9 숫자 필드; worldNum는 기본적으로 현재 지도이고, 기본적으로 텍스트는 비어 있습니다.
- `figure[0] (kind)` - 종류는 0..4, coord - 0..1, FigureID - 양수여야 합니다. WorldMapGump.SetYokoMapFigure는 이러한 경계를 위반하면 0를 반환합니다.
- `figure[1] (coord)` - 종류는 0..4, coord - 0..1, FigureID - 양수여야 합니다. WorldMapGump.SetYokoMapFigure는 이러한 경계를 위반하면 0를 반환합니다.

## 반환값

숫자 플래그 int: 1 - 구문 분석이 성공했고 브리지되었습니다. SetMapFigure가 0이 아닌 결과를 반환한 후 레코드가 업데이트되었습니다. 0 - 아니요 ID, 구조/숫자 텍스트 필드 오류 또는 브리지 실패.

## 동작

- TryMapFigureArg는 배열 또는 |string를 허용합니다. 첫 번째 9 필드가 변환됩니다. 숫자 텍스트는 TryStr2Int로 확인됩니다. 지원되지 않는 보기/짧은 표기법 - 0, 기타 보기 변환 오류로 인해 스크립트가 중단될 수 있습니다.
- 브릿지가 실패하면 기존 런타임 항목이 대체되지 않습니다. 성공하면 SerializeMapFigure를 10 숫자 필드 및 텍스트와 함께 저장합니다. 그림은 로컬에만 해당되며 서버 항목에는 해당되지 않습니다.
- 종류: 0 선, 1 타원(32 윤곽선 세그먼트), 2 직사각형 윤곽선, 3 화살표, 4 텍스트. coord=0 — 지도로 변환된 세계 좌표, coord=1 — 지도 그리기 영역을 기준으로 한 픽셀. x1/y1 및 x2/y2 - 끝/경계; 세계 화살표 x2=y2=0의 경우 플레이어의 시작과 x1/y1의 목표를 설정합니다. color — 0x00BBGGRR (마이너 byte 빨간색), 윤곽선 색상. brushColor/brushStyle가 저장되었지만 렌더링에서는 이를 읽지 않습니다. 채우기가 없습니다. worldNum<0는 모든 지도에 표시되며, 그렇지 않으면 지정된 지도에만 표시됩니다. 텍스트는 외곽선 색상이 아닌 지도 글꼴의 첫 번째 지점(텍스트가 아닌 도형의 경우 +3 픽셀)에 그려집니다.
- WorldMapGump는 프로세스의 정적 사전에 그림을 저장합니다. 한 세계/프로필의 일반 스크립트/채팅/매크로는 공통 GetPersistentState 및 카운터 ID를 사용합니다. 개별 관리자 프로세스는 도면을 공유하지 않습니다. World.Clear/YokoScripts.Clear 및 프로필 로드 로드는 이 사전을 지우거나 복원하지 않습니다(로더는 UserStatics만 복원합니다). 따라서 도면은 worldNum를 고려하여 동일한 프로세스에서 월드/프로필 변경에도 살아남을 수 있습니다. 새로운 상태는 기존 ID 도면을 다시 강조할 수 있습니다. ClearFigures 도면과 현재 상태 기록을 명시적으로 지웁니다. 성공 - 표시 증명이 아닌 데이터 쓰기/삭제.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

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

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- TryMapFigureArg는 배열 또는 |string를 허용합니다. 첫 번째 9 필드가 변환됩니다. 숫자 텍스트는 TryStr2Int로 확인됩니다. 지원되지 않는 보기/짧은 표기법 - 0, 기타 보기 변환 오류로 인해 스크립트가 중단될 수 있습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 브릿지가 실패하면 기존 런타임 항목이 대체되지 않습니다. 성공하면 SerializeMapFigure를 10 숫자 필드 및 텍스트와 함께 저장합니다. 그림은 로컬에만 해당되며 서버 항목에는 해당되지 않습니다.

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
        var figure = "0|0|100|100|101|101|0|0|0";
        UO.Print(UO.UpdateFigure(1, figure));
        return null;
    }
}
```
