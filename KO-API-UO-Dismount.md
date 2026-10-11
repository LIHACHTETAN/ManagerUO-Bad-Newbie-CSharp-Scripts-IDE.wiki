[Українська](API-UO-Dismount) · [Русский](RU-API-UO-Dismount) · [English](EN-API-UO-Dismount) · [Deutsch](DE-API-UO-Dismount) · [Français](FR-API-UO-Dismount) · [Italiano](IT-API-UO-Dismount) · [Español](ES-API-UO-Dismount) · [繁體中文](ZH-TW-API-UO-Dismount) · [日本語](JA-API-UO-Dismount) · [한국어](KO-API-UO-Dismount)

# UO.Dismount

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.Dismount();
```

현재 캐릭터가 탑승된 경우 해제를 요청합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

void - 반환 값이 없습니다. 별도의 회선으로 호출하고 결과를 1/true와 비교하지 마세요. 서버가 응답한 후 25 레이어를 확인하세요.

## 동작

- 이 명령은 마우스 에뮬레이션 없이 프로토콜 개체 UO(0x06)를 사용하라는 요청을 보냅니다. 인터페이스의 일반적인 double-클릭 핸들러를 우회합니다. 전쟁 모드에서는 요청이 공격으로 대체되지 않습니다.
- 마운트 상태는 25 레이어에서 읽습니다. 서버 데이터 이후에 변경됩니다. 명령에서 복귀해도 착륙/하차 완료가 확인되지 않습니다.
- 반복되는 마운트/마운트 해제 요청은 일시적으로 병합됩니다. 레이어 변경, 캐릭터 변경 또는 5초가 지날 때까지 새 요청이 전송되지 않습니다. 이는 스크립트 간의 중복을 방지합니다.
- 캐릭터가 없거나, 게임이 종료되었거나, 죽은 캐릭터인 경우 요청이 전송되지 않습니다. 소유권, 가용성 및 좌석에 대한 최종 규칙은 서버에 의해 결정됩니다.
- 레이어 25가 비어 있으면 프롬프트가 표시되지 않고 종이인형이 열리지 않습니다. graphic 0x3E96 표시가 있는 서비스 보트 아이템은 해당 팀의 일반 탈것으로 간주되지 않습니다.
- UO.Exec("dismount")는 동일한 핸들러를 호출하고 동일한 재생 보호를 사용합니다. dismount 행에서는 매개변수를 전달할 수 없습니다. 추가 인수는 오류를 일으키고 요청을 보내지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 분리 요청 - 직접 스크립트

**매개변수와 실행 흐름:**

- 매개변수가 없습니다. 반환 값도 없습니다.

```csharp
UO.Dismount();
```

### 2. 요청 전 마운트된 항목이 있는지 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- 라이드 — 레이어 항목의 ID, Mount를 다시 호출할 대상이 아닙니다. Dismount는 인수를 0개 사용합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ridden = UO.ObjAtLayer(25);
    if (Truth(ridden == 0))
    {
        UO.Print("No loaded mount layer");
        return null;
    }

    UO.Print("Mounted item ID: " + Convert.ToString(ridden));
    UO.Dismount();
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 완전한 빈 레이어 대기 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 레이어가 이미 비어 있거나 예상 범위 내에서 비어 있는 경우 도우미는 true를 반환합니다. 요청은 하나만 보냅니다.
- 이는 UO.Dismount 반환 값이 아닌 서버 응답 후 클라이언트 상태를 확인하는 것입니다.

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
        var dismounted = await TryDismount();
        UO.Print("Mount layer empty: " + Convert.ToString(dismounted));
        return null;
    }

    async Task<dynamic> TryDismount()
    {
        if (Truth(UO.ObjAtLayer(25) == 0))
        {
            return true;
        }

        UO.Dismount();
        var attempts = 0;
        while (Truth(attempts < 20))
        {
            if (Truth(UO.ObjAtLayer(25) == 0))
            {
                return true;
            }

            await Delay(50);
            attempts = attempts + 1;
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
