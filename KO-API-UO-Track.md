[Українська](API-UO-Track) · [Русский](RU-API-UO-Track) · [English](EN-API-UO-Track) · [Deutsch](DE-API-UO-Track) · [Français](FR-API-UO-Track) · [Italiano](IT-API-UO-Track) · [Español](ES-API-UO-Track) · [繁體中文](ZH-TW-API-UO-Track) · [日本語](JA-API-UO-Track) · [한국어](KO-API-UO-Track)

# UO.Track

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.Track();
void UO.Track(object? arg0);
void UO.Track(object? arg0, object? arg1, object? arg2);
```

좌표에 대한 로컬 화살표를 생성하거나 제거합니다. 반환 장소를 표시하는 데 도움이 됩니다. 추적 스킬을 발동하지 않으며, 생물을 검색하지 않으며, 캐릭터를 움직이지 않습니다.

## 매개변수

- `flag` — 0 — 로컬 화살표를 제거합니다. 다른 전체 - 쇼. UO.Track() 및 UO.Track(1)는 그녀를 현재 X/Y 캐릭터에 배치합니다. UO.Track(1, x, y) 표시된 지점에 배치합니다. UO.Track(0, x, y)는 좌표를 무시합니다. 등록된 API에는 2개의 매개변수 형식이 포함되어 있지 않습니다.
- `flagRaw` — 0 — 로컬 화살표를 제거합니다. 다른 전체 - 쇼. UO.Track() 및 UO.Track(1)는 그녀를 현재 X/Y 캐릭터에 배치합니다. UO.Track(1, x, y) 표시된 지점에 배치합니다. UO.Track(0, x, y)는 좌표를 무시합니다. 등록된 API에는 2개의 매개변수 형식이 포함되어 있지 않습니다.
- `x` — 창 픽셀이 아닌 현재 지도의 셀 좌표입니다. Z 및 카드번호는 허용되지 않습니다. 지도에서 기존 지점을 선택합니다. 팀은 지형을 확인하거나 경로를 계획하거나 움직이는 표적을 따르지 않습니다.
- `y` — 창 픽셀이 아닌 현재 지도의 셀 좌표입니다. Z 및 카드번호는 허용되지 않습니다. 지도에서 기존 지점을 선택합니다. 팀은 지형을 확인하거나 경로를 계획하거나 움직이는 표적을 따르지 않습니다.

## 반환값

void - 값 없음; 이 명령은 이동 성공 또는 bool을 반환하지 않습니다. 로컬 토큰만 변경됩니다.

## 동작

- 서버 및 로컬 화살표는 별도로 저장됩니다. Track(0)은 서버 화살표를 제거하지 않습니다. 그래픽이 없으면 마커가 저장되고 창이 열릴 때 나타납니다. 게임 창을 닫아도 마커는 제거되지 않습니다. 연결을 끊으면 연결이 지워집니다. 서버는 화살표를 이동하거나 제거할 수 있습니다. 좌표는 목표가 달성 가능하다는 것을 증명하지 않습니다.
- 창 픽셀이 아닌 현재 지도의 셀 좌표입니다. Z 및 카드번호는 허용되지 않습니다. 지도에서 기존 지점을 선택합니다. 팀은 지형을 확인하거나 경로를 계획하거나 움직이는 표적을 따르지 않습니다.
- 0 — 로컬 화살표를 제거합니다. 다른 전체 - 쇼. UO.Track() 및 UO.Track(1)는 그녀를 현재 X/Y 캐릭터에 배치합니다. UO.Track(1, x, y)는 표시된 지점에 배치합니다. UO.Track(0, x, y)는 좌표를 무시합니다. 등록된 API에는 2개의 매개변수 형식이 포함되어 있지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 신청 - 직접 스크립트

**매개변수와 실행 흐름:**

- UO.Track()는 현재 지점을 기억합니다. 떠난 후에는 화살표가 뒤로 향합니다. 포인트는 문자 다음에 자동으로 업데이트되지 않습니다.

```csharp
UO.Track();
```

### 2. 게임 조건 - 시나리오 기능

**매개변수와 실행 흐름:**

- 현재 지도에서 1450,1690까지 지역 화살표를 표시합니다. 이미 하나의 사각형 안에 있으면 Track(0)을 사용하여 해당 사각형을 제거합니다. 좌표를 대체하십시오.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- MarkIfDistant 함수는 동일한 X/Y 및 거리를 사용합니다. 대상이 두 셀보다 멀면 화살표를 표시하고, 그렇지 않으면 제거합니다. 전체 기능은 아래와 같습니다. 여기에는 움직임이나 성취에 대한 기대가 없습니다.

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
