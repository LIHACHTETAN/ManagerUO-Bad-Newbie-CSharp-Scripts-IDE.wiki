[Українська](API-UO-Time) · [Русский](RU-API-UO-Time) · [English](EN-API-UO-Time) · [Deutsch](DE-API-UO-Time) · [Français](FR-API-UO-Time) · [Italiano](IT-API-UO-Time) · [Español](ES-API-UO-Time) · [繁體中文](ZH-TW-API-UO-Time) · [日本語](JA-API-UO-Time) · [한국어](KO-API-UO-Time)

# UO.Time

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.Time();
```

숫자 HHMMSS를 사용하여 컴퓨터의 현지 시간을 읽습니다. 지속시간 측정이 아닌 허용 작동시간을 선택하는데 편리합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

int HHMMSS, 0..235959(유효한 분과 초 포함) 07:29:35 -> 72935; 자정 -> 0. 0은 오류나 논리 플래그 false가 아닌 유효한 시간입니다.

## 동작

- 매개변수도 없고 인수가 포함된 형식도 없습니다. 빈 괄호는 시간만 읽습니다. 호출은 기다리지 않고 타이머를 시작하거나 게임에 패킷을 보내지 않습니다.
- RealTimeSource.이제 DateTime로 표시됩니다.이제: UTC가 아닌 컴퓨터의 현지 날짜/시간, 샤드 시간 및 게임 시계가 아닙니다. 시간대, 일광 절약 시간 및 수동 시계 변경이 결과에 영향을 미칩니다. 각 통화는 다른 순간을 포착합니다.
- 선행 0은 보존되지 않으며 밀리초도 보존되지 않습니다. 수치적으로 13:00:00 빼기 12:59:59 는 1초가 지났음에도 불구하고 4041를 제공합니다. 자정에 값은 다시 0이 됩니다.
- 지연을 계산하기 위해 달력 코드를 빼지 마십시오. Timer()와 한 번의 실행에 대한 두 개의 표시를 사용하십시오. 달력 시계가 뒤로 돌아갈 수 있습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 개별 시간 필드 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 다른 초가 섞이지 않도록 스탬프를 한 번 읽습니다. Int(stamp/10000) — 시간; Int(stamp/100) MOD 100 — 분; MOD 100 – 초. 단순 문자열은 필드를 0으로 채우지 않습니다.

```csharp
var stamp = UO.Time();
var hour = stamp / 10000;
var minute = stamp / 100 % 100;
var second = stamp % 100;
UO.Print(Convert.ToString(hour) + ":" + Convert.ToString(minute) + ":" + Convert.ToString(second));
```

### 2. 저녁 시간대에만 시리즈 허용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 180000 - 18:00:00 포함; 220000 - 22:00:00 포함되지 않음. 한 번 확인하면 Main을 계속할지 여부가 결정됩니다. 일정이 등록되지 않으며 시리즈가 자동으로 시작되지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var stamp = UO.Time();
    if (Truth(stamp >= 180000) && Truth(stamp < 220000))
    {
        UO.Print("Evening batch permitted by local schedule");
    }
    else
    {
        UO.Print("Outside the local schedule");
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 자정 이후 간격 고려 - 시나리오 수업

**매개변수와 실행 흐름:**

- ClockInWindow(스탬프,첫 번째,마지막)은 유효한 HHMMSS을 허용합니다. 230000..20000는 23:00 포함부터 02:00 포함 안 됨을 의미합니다. OR는 자정을 고려합니다. 동일한 경계는 빈 간격을 의미합니다. 조용한 시간에는 메인이 종료됩니다. 기능은 전체적으로 제공됩니다.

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
        if (Truth(ClockInWindow(UO.Time(), 230000, 20000)))
        {
            UO.Print("Local quiet period; do not start a new batch");
            return null;
        }

        UO.Print("Outside the local quiet period");
        return null;
    }

    dynamic ClockInWindow(dynamic stamp, dynamic first, dynamic last)
    {
        if (Truth(first == last))
        {
            return false;
        }

        if (Truth(first < last))
        {
            return Truth(stamp >= first) && Truth(stamp < last);
        }

        return Truth(stamp >= first) || Truth(stamp < last);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
