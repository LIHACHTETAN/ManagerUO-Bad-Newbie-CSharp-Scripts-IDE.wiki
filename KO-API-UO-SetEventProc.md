[Українська](API-UO-SetEventProc) · [Русский](RU-API-UO-SetEventProc) · [English](EN-API-UO-SetEventProc) · [Deutsch](DE-API-UO-SetEventProc) · [Français](FR-API-UO-SetEventProc) · [Italiano](IT-API-UO-SetEventProc) · [Español](ES-API-UO-SetEventProc) · [繁體中文](ZH-TW-API-UO-SetEventProc) · [日本語](JA-API-UO-SetEventProc) · [한국어](KO-API-UO-SetEventProc)

# UO.SetEventProc

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.SetEventProc(object? arg0, object? arg1);
```

관찰된 상태가 변경될 때 클라이언트가 실행할 절차를 지정합니다. 예를 들어 체력이 손실되거나 마나가 변경되거나 새로운 mobile가 나타나는 경우입니다. 메인 사이클에서 반응을 분리할 수 있습니다. 등록 자체는 아무것도 실행하지 않습니다. 기본 스크립트는 활성 상태로 유지되어야 합니다. C#-제어점, WaitAsync 및 UO.Wait가 이벤트를 처리합니다.

## 매개변수

- `Eventname` — 다섯 가지 이름 중 하나를 포함하는 문자열: ChangeHitPoints, ChangeMana, ChangeStamina, Death, SeeNewPlayer. 대소문자는 중요하지 않습니다. 접두사 ev를 사용할 수 있습니다(예: evChangeMana). 가장자리 주변의 공백이 제거됩니다. 숫자로 된 이벤트 카탈로그는 없습니다. 임의의 이름은 새 이벤트를 생성하지 않습니다.

## 반환값

void - 값이 없습니다. var 결과가 없고 true/1와 비교하지 않고 별도의 회선으로 호출합니다. 등록을 완료해도 핸들러가 발견되었는지, 시작되었는지 또는 서버가 조치를 취했는지는 확인되지 않습니다. 이벤트에 프로시저 이름이 없으면 호출이 발생하지 않습니다.

## 동작

- 두 인수가 모두 필요합니다. 구독이 반복됩니다. 새로 감지된 변경 사항으로 인해 새로운 실행 시도가 발생합니다. 하나의 실행 스크립트에서는 하나의 정규화된 이벤트 이름에 하나의 핸들러가 할당됩니다. 재등록하면 이를 대체하고 초기 스냅샷을 업데이트합니다. SetEventProc(event, "")는 동일한 스크립트에서 구독을 취소합니다. 일회성 반응의 경우 SetEvent(event, true, false, "Handler")를 사용하세요.
- ChangeHitPoints는 현재 HP self를 이전 스냅샷과 비교합니다. 건강을 잃거나 회복할 때 모두 발동됩니다. ChangeMana 및 ChangeStamina는 양방향에서 유사하게 반응합니다. 단순히 데미지나 마나 소모, 피로도가 아닙니다.
- 살아있음→죽음으로 전환되면 죽음이 발동됩니다. 이미 죽은 캐릭터를 등록해도 핸들러가 즉시 호출되지는 않습니다. 부활 후 다시 죽으면 다시 발생할 수 있습니다.
- SeeNewPlayer는 0 및 self를 제외한 다운로드된 모바일 세트를 비교합니다. 이름은 실제 플레이어를 테스트한다는 의미가 아닙니다. 여기에는 NPC 및 생물이 포함됩니다. 검사당 하나 이상의 새로운 serial로 인해 한 번의 시작 시도가 발생합니다. 로드된 세트에서 출발한 mobile가 다시 돌아온 것도 새로운 모습이라고 볼 수 있습니다. ID는 핸들러에 전달되지 않습니다. 필요한 개체를 별도로 찾아야 합니다.
- UO.Wait 및 WaitAsync는 대기 시간을 최대 25 ms 간격으로 나누고 각각 후에 이벤트를 확인합니다. UO.Wait(0)도 검사를 수행합니다. 이는 모든 네트워크 패킷을 가로채는 것이 아니라 사용 가능한 상태를 폴링하는 것입니다. 즉, 검사 간 빠른 변경 및 반환이 누락될 수 있습니다. UO.Wait가 없거나 기본 스크립트가 완료된 후에는 계산 주기에 지속적인 모니터링이 없습니다.
- 핸들러 이름은 RegisterRoutine을 통해 C#-대리자와 사전 연결되어 있습니다. 콜백은 이 세션에서 비동기적으로 실행됩니다. 하나의 작업이 그 자체로 겹쳐지지 않습니다. 메인 대본이 끝난 후에는 그녀의 추가 행동이 금지됩니다.
- 구독은 실행 중인 스크립트의 인스턴스를 나타냅니다. 이를 생성한 Main에서 제거합니다. 별도로 시작된 핸들러 내에서 동일한 이름의 명령은 자체 구독을 변경합니다. 등록을 취소해도 이미 실행 중인 핸들러는 중지되지 않습니다. 정상적인 종료 또는 처리 가능한 오류의 경우 try/`finally`를 사용하세요. 강제 중지도 이 스크립트의 추가 폴링을 중지합니다.
- 알 수 없는 비어 있지 않은 이벤트 이름은 등록 시 시스템 메시지와 함께 거부됩니다. 빈 이름은 아무 일도 하지 않습니다. 핸들러의 존재 여부는 트리거될 때만 확인됩니다. SubExists를 통해 이름에 오류가 있는지 미리 감지하고 IDE에서 스크립트를 확인하는 것이 좋습니다.

C#에서 핸들러는 명시적으로 등록되어야 합니다: RegisterRoutine("Handler", Handler). HP에 대한 변경 사항, 마나 및 체력은 기본 이벤트 대기열을 통해 제공됩니다. 죽음과 SeeNewPlayer는 지역 세계의 스냅샷과 비교하여 확인됩니다. 인수가 있는 직접 구독은 SubscribeEvent("UO.JournalEntry", handler) 및 유사한 기본 이름을 통해 사용할 수 있습니다. 이 실행이 완료되거나 취소되면 모든 구독이 해제됩니다.

## 업로드된 C# 파일

로컬 대리자 외에도 현재 관리자는 Child.csx::Main과 같은 키를 사용하여 명시적으로 로드된 C# 항목을 지원합니다. SubExists 및 FunRunning는 이러한 키를 허용합니다. CallSub는 Args 없이 파일을 실행하고 Exec("exec Child.csx::Main 'northgate' 42")는 Args를 전달합니다. 공백이 있는 키는 Exec 안에 따옴표로 묶여 있습니다. 고유한 짧은 이름이 허용되며, 모호한 이름은 임의의 파일을 선택하지 않습니다. 로컬 등록이 우선적으로 적용됩니다. 파일 실행은 현재 월드/관리자에서 고유한 컨텍스트와 수명을 갖습니다. 로컬 대리자는 이를 등록한 실행에 속합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 10초 동안 상태 변화 모니터링 - 직접 스크립트

**매개변수와 실행 흐름:**

- ChangeHitPoints는 자신의 성격을 HP 관찰합니다. OnHealthChanged - 동일한 로드된 파일에서 Main 아래/위의 메서드 이름입니다. UO.Wait는 이벤트를 처리합니다. 두 번째 인수가 비어 있으면 반복이 비활성화됩니다.
- 핸들러는 경고만 하고 자동으로 치료를 선택하지 않습니다. HP 60 → 50 → 70를 변경하면 두 가지 반응이 수행됩니다. 이것은 히트 카운터가 아닙니다.

```csharp
var registrationOnHealthChanged = RegisterRoutine("OnHealthChanged", OnHealthChanged);
UO.SetEventProc("ChangeHitPoints", "OnHealthChanged");
try
{
    for (int tick = (int)(1); tick <= 40; tick += (int)(1))
    {
        UO.Wait(250);
    }
}
finally
{
    UO.SetEventProc("ChangeHitPoints", "");
}

void OnHealthChanged()
{
    var hp = UO.HP();
    if (Truth(hp < 40))
    {
        UO.Print("Low health: " + Convert.ToString(hp) + ". Check healing or retreat.");
    }
    else
    {
        UO.Print("Health changed: " + Convert.ToString(hp));
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 준비 중 마나, 체력 모니터링은 스크립트 기능입니다.

**매개변수와 실행 흐름:**

- evChangeMana 및 ChangeMana는 하나의 이벤트입니다. 동일한 이름의 두 핸들러가 아닌 두 개의 독립적인 구독과 두 개의 서로 다른 핸들러가 있습니다. 임계값 20 및 10를 변경할 수 있습니다.
- 대기 시간은 5초 동안 지속됩니다. 리소스 복구도 감지되지만 값이 이미 임계값을 초과하면 경고를 발행하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registrationOnManaChanged = RegisterRoutine("OnManaChanged", OnManaChanged);
    var registrationOnStaminaChanged = RegisterRoutine("OnStaminaChanged", OnStaminaChanged);
    UO.SetEventProc("evChangeMana", "OnManaChanged");
    UO.SetEventProc("ChangeStamina", "OnStaminaChanged");
    try
    {
        for (int tick = (int)(1); tick <= 20; tick += (int)(1))
        {
            UO.Wait(250);
        }
    }
    finally
    {
        UO.SetEventProc("ChangeMana", "");
        UO.SetEventProc("ChangeStamina", "");
    }

    return null;
}

void OnManaChanged()
{
    if (Truth(UO.Mana() < 20))
    {
        UO.Print("Mana below 20: postpone expensive spells");
    }
}

void OnStaminaChanged()
{
    if (Truth(UO.Stamina() < 10))
    {
        UO.Print("Stamina below 10: consider a movement break");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 새로운 모바일을 확인한 후 모니터링을 비활성화합니다 - 스크립트 클래스

**매개변수와 실행 흐름:**

- SeeNewPlayer는 NPC을 포함하여 로드된 모바일 세트에서 serial의 발생을 감지합니다. 한 번에 다섯 마리의 생물을 로드한다고 해서 다섯 마리의 소환이 보장되는 것은 아닙니다.
- GetMobiles() - 이벤트에서 ID가 아닌 실제 세트를 별도로 읽습니다. 적을 선택하려면 명시적인 조건이 필요합니다. 이 예는 의도적으로 누군가를 공격하지 않습니다.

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
        var registrationOnMobileAppeared = RegisterRoutine("OnMobileAppeared", OnMobileAppeared);
        UO.SetEventProc("SeeNewPlayer", "OnMobileAppeared");
        try
        {
            UO.Wait(5000);
        }
        finally
        {
            UO.SetEventProc("SeeNewPlayer", "");
        }

        UO.Wait(1000);
        return null;
    }

    void OnMobileAppeared()
    {
        var mobiles = UO.GetMobiles();
        UO.Print("Loaded mobiles now: " + Convert.ToString(ArrayLength(mobiles)));
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```
