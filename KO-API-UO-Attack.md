[Українська](API-UO-Attack) · [Русский](RU-API-UO-Attack) · [English](EN-API-UO-Attack) · [Deutsch](DE-API-UO-Attack) · [Français](FR-API-UO-Attack) · [Italiano](IT-API-UO-Attack) · [Español](ES-API-UO-Attack) · [繁體中文](ZH-TW-API-UO-Attack) · [日本語](JA-API-UO-Attack) · [한국어](KO-API-UO-Attack)

# UO.Attack

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.Attack(object? arg0);
```

특정 serial에 공격 요청을 보냅니다. 사용자가 이미 대상을 선택했거나 다른 팀에서 찾은 경우에 적합합니다. 여기서는 의류/거리에 따른 독립적인 검색이 없습니다.

## 매개변수

- `id` — 직렬 mobile: int, 10진수/16진수 문자열 또는 확인 가능한 개체 이름(예: lasttarget 또는 이름 AddObject). graphic/type 또는 클래스 이름이 아닙니다. 필수 인수입니다. 0은 싸움을 멈추라는 명령이 아닙니다. ID 없이 대상을 선택하려면 검색 또는 게임 대상을 사용하세요.
- `ObjID` — 직렬 mobile: int, 10진수/16진수 문자열 또는 확인 가능한 개체 이름(예: lasttarget 또는 이름 AddObject). graphic/type 또는 클래스 이름이 아닙니다. 필수 인수입니다. 0은 싸움을 멈추라는 명령이 아닙니다. ID 없이 대상을 선택하려면 검색 또는 게임 대상을 사용하세요.

## 반환값

void - 값이 없습니다. var result=UO.Attack(...)가 아닌 UO.Attack(enemy)를 별도의 줄에 작성하세요. 통화를 종료한다고 해서 히트, 손상 또는 서버 승인이 확인되는 것은 아닙니다.

## 동작

- 도전 자체는 죽거나, 멀리 떨어져 있거나, self, 아군, 빈 serial 또는 아이템을 밀어내지 않습니다. 선택한 대상을 확인하세요. 바람직하게는 GetMobiles/FindMan에서 mobile를 필터링합니다.
- 표준 GameActions.Attack가 사용됩니다. EnabledCriminalActionQuery를 사용한 범죄 공격 문제가 가능합니다. 정상적으로 진행되면 LastAttack/NewTargetSystemSerial가 업데이트되고 공격 요청 패킷이 전송됩니다.
- 이 명령은 WarMode를 활성화하지 않고, 마우스를 더블 클릭하지 않으며, 경로를 계산하거나 반복 공격 루프를 시작하지 않습니다. 전투 모드와 이후 전투 처리는 서버에 따라 달라집니다.
- 알 수 없는 개체 이름을 가진 문자열의 경우 확인 오류가 발생할 수 있습니다. Exists 테스트는 객체의 존재를 증명하지만 그것이 mobile인지는 증명하지 않습니다. GetMobiles는 모바일로 제공됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 확인 후 마지막으로 선택한 라이브 타겟 공격 - 직접 스크립트

**매개변수와 실행 흐름:**

- lasttarget는 아이템일 수도 있고 친근한 캐릭터일 수도 있습니다. 허용 목록에서는 이러한 경우를 제외합니다. Attack은 최대 한 번 호출됩니다.

```csharp
var selected = UO.LastTarget();
var allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true);
var i = 0;
while (Truth(i < ArrayLength(allowed)))
{
    if (Truth(allowed[i] == selected))
    {
        UO.Attack(selected);
        return null;
    }
    i += 1;
}
UO.Print("Selected target does not pass the filters");

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 적을 먼저 찾은 후 고도가 가능할 때 공격 - 스크립트 기능

**매개변수와 실행 흐름:**

- FindMan는 serial를 반환하고 공격하지 않습니다. FindMan에는 aliveOnly가 없기 때문에 IsDead 검사가 별도로 추가됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var enemy = UO.FindMan(5, 6, true, 4, -1, -1, false);
    if (Truth(enemy == 0))
    {
        return null;
    }

    if (Truth(UO.IsDead(enemy) == 0))
    {
        UO.AddObject("enemy", enemy);
        UO.Attack(enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 별도의 지오메트리 검사를 통한 가장 가까운 대상 - 시나리오 클래스

**매개변수와 실행 흐름:**

- GetMobiles는 이미 Nearest=true로 주문되었습니다. 첫 번째 목표 앞에 벽이 있으면 다음 목표를 확인합니다. visibleOnly의 존재 자체가 CheckLOS를 대체하지는 않습니다. 서버 확인은 다를 수 있습니다.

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
        var targets = UO.GetMobiles(8, 5, -1, 10, true, false, true, true);
        var i = 0;
        while (Truth(i < ArrayLength(targets)))
        {
            var enemy = targets[i];
            if (Truth(UO.CheckLOS(UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"), UO.GetX(enemy), UO.GetY(enemy), UO.GetZ(enemy), UO.WorldNum())))
            {
                UO.Attack(enemy);
                return null;
            }

            i += 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
