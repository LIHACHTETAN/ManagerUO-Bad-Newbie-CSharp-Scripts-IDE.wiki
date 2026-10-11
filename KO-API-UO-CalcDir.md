[Українська](API-UO-CalcDir) · [Русский](RU-API-UO-CalcDir) · [English](EN-API-UO-CalcDir) · [Deutsch](DE-API-UO-CalcDir) · [Français](FR-API-UO-CalcDir) · [Italiano](IT-API-UO-CalcDir) · [Español](ES-API-UO-CalcDir) · [繁體中文](ZH-TW-API-UO-CalcDir) · [日本語](JA-API-UO-CalcDir) · [한국어](KO-API-UO-CalcDir)

# UO.CalcDir

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.CalcDir(object? arg0, object? arg1, object? arg2, object? arg3);
```

한 세계 지점에서 다른 세계 지점으로의 방향을 계산합니다. 캐릭터가 움직이지 않습니다.

## 매개변수

- `Xfrom` — 시작점의 X 좌표입니다.
- `Yfrom` — 시작점의 Y 좌표입니다.
- `Xto` — X 할당 좌표입니다.
- `Yto` — Y 할당 좌표입니다.

## 반환값

int — 방향 코드: 0=북쪽, 1=북동쪽, 2=동쪽, 3=남동쪽, 4=남쪽, 5=남서쪽, 6=서쪽, 7=북서쪽. 매칭 포인트는 100를 제공합니다. bool이 아닙니다. 0는 실패가 아니라 북쪽을 의미합니다. 1는 성공이 아니라 북동쪽을 의미합니다. 단계 명령에 100를 지시로 전달하지 마십시오.

## 동작

- 좌표만 계산합니다. 배치 없음, 대기 없음, 지도 로드 없음, 장애물 확인 없음, Z 없음, 세계 지도 없음. 팀은 통과 가능한 경로를 찾지 않으며 목표 달성을 보장하지 않습니다. 점은 동일한 좌표계에 속해야 합니다. 장애물을 피하면 경로가 길어질 수 있습니다.
- 네 가지 매개변수가 모두 필요합니다. 문서화된 범위 0..65535의 세계 좌표 int를 보냅니다. object? 서명에 있는 항목의 ID가 아닌 범용 어댑터를 나타냅니다. 이 명령에는 기본값이 없으며 가슴 내부의 좌표, 다섯 번째 Z 및 하나의 개체로 과부하가 발생합니다.
- 원래 좌표를 대상 좌표에서 뺀 다음 차이의 부호를 확인합니다. Y 감소 - 북쪽, 증가 X - 동쪽. 두 좌표가 모두 변경되면 차이 크기에 관계없이 대각선이 선택됩니다. 두 차이가 모두 0인 경우 - 100.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 계산 - 직접 스크립트

**매개변수와 실행 흐름:**

- 출발지(100,100), 도착지(101,100): X는 증가하고, Y는 변하지 않습니다. 주요 반환 int 2 - 동쪽. 이동 명령이 호출되지 않습니다.
- int — 방향 코드: 0=북쪽, 1=북동쪽, 2=동쪽, 3=남동쪽, 4=남쪽, 5=남서쪽, 6=서쪽, 7=북서쪽. 매칭 포인트는 100를 제공합니다. bool이 아닙니다. 0는 실패가 아니라 북쪽을 의미합니다. 1는 성공이 아니라 북동쪽을 의미합니다. 단계 명령에 100를 지시로 전달하지 마십시오.
- 원래 좌표를 대상 좌표에서 뺀 다음 차이의 부호를 확인합니다. Y 감소 - 북쪽, 증가 X - 동쪽. 두 좌표가 모두 변경되면 차이 크기에 관계없이 대각선이 선택됩니다. 두 차이가 모두 0인 경우 - 100.

```csharp
return UO.CalcDir(100,100,101,100);
```

### 2. 결과를 올바르게 확인하는 것은 스크립트의 기능입니다.

**매개변수와 실행 흐름:**

- 두 점은 동일합니다(100,100). 방향=100은 일치를 의미하므로 Main은 string "이미 존재함"을 반환합니다. 다른 지점에서는 다른 지점이 작동합니다. 확인되는 것은 true이 아니라 100입니다.
- int — 방향 코드: 0=북쪽, 1=북동쪽, 2=동쪽, 3=남동쪽, 4=남쪽, 5=남서쪽, 6=서쪽, 7=북서쪽. 매칭 포인트는 100를 제공합니다. bool이 아닙니다. 0는 실패가 아니라 북쪽을 의미합니다. 1는 성공이 아니라 북동쪽을 의미합니다. 단계 명령에 100를 지시로 전달하지 마십시오.
- 원래 좌표를 대상 좌표에서 뺀 다음 차이의 부호를 확인합니다. Y 감소 - 북쪽, 증가 X - 동쪽. 두 좌표가 모두 변경되면 차이 크기에 관계없이 대각선이 선택됩니다. 두 차이가 모두 0인 경우 - 100.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var direction = UO.CalcDir(100, 100, 100, 100);
    if (Truth(direction == 100))
    {
        return "already there";
    }

    return "different point";
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 스크립트 구문 분석 - 스크립트 클래스

**매개변수와 실행 흐름:**

- (20,20)에서 (19,21)로 갈 때, X는 감소하고, Y는 증가: UO.CalcDir는 5을 반환합니다. RebuildDirection은 이 알고리즘의 모든 분기를 표시하고 5도 제공합니다. 메인은 "5:5"을 반환합니다. 네 가지 보조 매개변수는 모두 동일한 좌표 의미를 갖습니다.
- int — 방향 코드: 0=북쪽, 1=북동쪽, 2=동쪽, 3=남동쪽, 4=남쪽, 5=남서쪽, 6=서쪽, 7=북서쪽. 매칭 포인트는 100를 제공합니다. bool이 아닙니다. 0는 실패가 아니라 북쪽을 의미합니다. 1는 성공이 아니라 북동쪽을 의미합니다. 단계 명령에 100를 지시로 전달하지 마십시오.
- 원래 좌표를 대상 좌표에서 뺀 다음 차이의 부호를 확인합니다. Y 감소 - 북쪽, 증가 X - 동쪽. 두 좌표가 모두 변경되면 차이 크기에 관계없이 대각선이 선택됩니다. 두 차이가 모두 0인 경우 - 100.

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
        var actual = UO.CalcDir(20, 20, 19, 21);
        var rebuilt = RebuildDirection(20, 20, 19, 21);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildDirection(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Xto - Xfrom;
        var dy = Yto - Yfrom;
        if (Truth(dx == 0) && Truth(dy == 0))
        {
            return 100;
        }

        if (Truth(dx == 0))
        {
            if (Truth(dy < 0))
            {
                return 0;
            }

            return 4;
        }

        if (Truth(dy == 0))
        {
            if (Truth(dx > 0))
            {
                return 2;
            }

            return 6;
        }

        if (Truth(dx > 0))
        {
            if (Truth(dy < 0))
            {
                return 1;
            }

            return 3;
        }

        if (Truth(dy > 0))
        {
            return 5;
        }

        return 7;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
