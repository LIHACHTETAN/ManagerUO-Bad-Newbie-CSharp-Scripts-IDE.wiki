[Українська](API-UO-EquipT) · [Русский](RU-API-UO-EquipT) · [English](EN-API-UO-EquipT) · [Deutsch](DE-API-UO-EquipT) · [Français](FR-API-UO-EquipT) · [Italiano](IT-API-UO-EquipT) · [Español](ES-API-UO-EquipT) · [繁體中文](ZH-TW-API-UO-EquipT) · [日本語](JA-API-UO-EquipT) · [한국어](KO-API-UO-EquipT)

# UO.EquipT

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.EquipT(object? arg0, object? arg1);
```

## 매개변수

- `layer` — 장비 레이어. "Rhand" 줄은 오른손(1)이고, "Lhand"는 왼손(2)입니다. 숫자도 허용됩니다. 인식된 모든 이름은 레이어 테이블에 나열됩니다. 문자열 "1"은 숫자 1를 대체하지 않습니다. 알 수 없는 문자열 이름으로 인해 오류가 발생합니다. 사물 자체의 실제 레이어를 선택합니다. 명령은 유효한 슬롯을 변경하지 않습니다.
- `type` - 하나의 graphic 항목(예: 0x0F51) - 단검. 그것은 특정 사물의 serial도 아니고 신체 mobile의 graphic도 아닙니다. 숫자 또는 숫자 16진수 문자열입니다. 색상이 지정되지 않았습니다. hue가 검색됩니다. 검색에는 배낭에 로드된 하위 컨테이너가 반복적으로 포함됩니다. -1/0xFFFF 여기서 와일드카드 검색은 무기 선택에 거의 쓸모가 없으므로 레이어와 일치하지 않는 첫 번째 항목이 선택됩니다.

## 반환값

void: 이 C# 형식은 값을 반환하지 않습니다. 호출을 변수에 할당하지 말고 if에서 사용하지 마세요. 두 개의 정수 인수를 사용하여 요청 수락을 테스트하려면 UO.Equipt을 사용하세요. 두 경우 모두 ObjAtLayer, GetType를 통해 서버가 응답한 후 실제 장비를 확인합니다.

## 동작

- 두 인수가 모두 필요합니다. 먼저 FindType가 배낭에서 항목을 찾은 다음 Equip가 적합성을 확인합니다. 검색은 전체 결과 FindItem/FindCount/GetFoundItems를 업데이트합니다. 일치하는 항목이 여러 개인 경우 검색에 적합한 첫 번째 항목이 선택됩니다. 품질이나 hue, 이름은 별도로 선택하실 수 없습니다.
- 클라이언트는 웨어러블 플래그, 아이템의 실제 레이어(1..29) 및 리프팅 능력을 확인합니다. 항목을 로드해야 합니다. 서버는 착용 허용 여부를 추가로 결정합니다. 수락된 로컬 요청이 성공을 증명하지는 않습니다.
- 항목이 누락된 경우 void 양식에 항목을 찾을 수 없습니다.라는 메시지가 표시됩니다. 숫자 형식은 0을 반환합니다. 색상/serial별로 특정 항목을 선택해야 하는 경우 FindType와 Equip를 구분하여 사용하세요. [UO.Equip](KO-API-UO-Equip)는 찾은 항목의 ID를 가져옵니다.
- 응답을 기다리는 동안 동시에 다른 항목 전송을 시작하지 마십시오. 동작을 끝없이 반복하기보다는 레이어의 변화를 확인해보세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 문자열 레이어 이름으로 단검 장착 - 직접 스크립트

**매개변수와 실행 흐름:**

- Rhand 라인은 오른쪽 레이어를 선택합니다. 단검은 짐을 실은 배낭에 넣어 접근할 수 있어야 합니다. 모든 색상; 인수의 수는 항상 2입니다.

```csharp
if (Truth(UO.Connected()))
{
    UO.EquipT("Rhand", 0x0F51);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 번호 양식 오류 처리 - 스크립트 기능

**매개변수와 실행 흐름:**

- 1 - 레이어, 0x0F51 - type. 문자열 C# 형식 EquipT는 void를 반환합니다. 요청의 수락 여부는 결과로 확인할 수 없습니다. 300 ms - 예를 들어 잠시 기다리세요. 이후에 아무것도 없다고 해서 확실한 서버 오류가 입증되지는 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.EquipT("Rhand", 0x0F51);
    await Delay(300);
    var worn = UO.ObjAtLayer(1);
    if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
    {
        UO.AddObject("equipped_dagger", worn);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 기능: 원하는 type를 착용하고 기다립니다 - 시나리오 수업

**매개변수와 실행 흐름:**

- timeoutMs=2000는 최대 대기 시간을 밀리초 단위로 지정합니다. 50ms마다 확인하면 재장비가 전송되지 않습니다. 이 사용자 정의 기능의 true는 클라이언트가 이미 레이어에서 원하는 type를 보고 있음을 의미합니다. 이는 반환된 Equipt 요청 수락보다 더 강력한 확인입니다.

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
        if (Truth(UO.Connected()) && !(Truth(await EnsureDagger(2000))))
        {
            UO.Print("Dagger was not confirmed within the timeout");
        }

        return null;
    }

    async Task<dynamic> EnsureDagger(dynamic timeoutMs)
    {
        var worn = UO.ObjAtLayer(1);
        if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
        {
            return true;
        }

        UO.EquipT("Rhand", 0x0F51);
        var started = Now();
        while (Truth(Now() - started < timeoutMs))
        {
            await Delay(50);
            worn = UO.ObjAtLayer(1);
            if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
            {
                return true;
            }
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```
