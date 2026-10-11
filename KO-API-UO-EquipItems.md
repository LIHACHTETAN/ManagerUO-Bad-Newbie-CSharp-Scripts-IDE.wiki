[Українська](API-UO-EquipItems) · [Русский](RU-API-UO-EquipItems) · [English](EN-API-UO-EquipItems) · [Deutsch](DE-API-UO-EquipItems) · [Français](FR-API-UO-EquipItems) · [Italiano](IT-API-UO-EquipItems) · [Español](ES-API-UO-EquipItems) · [繁體中文](ZH-TW-API-UO-EquipItems) · [日本語](JA-API-UO-EquipItems) · [한국어](KO-API-UO-EquipItems)

# UO.EquipItems

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.EquipItems(object? arg0);
```

하나의 아이템 또는 여러 아이템을 장착하세요. 각 아이템의 레이어는 웨어러블 데이터에 따라 결정되므로 백팩에도 착용할 수 있습니다.

## 매개변수

- `Items` - 필수 ID 또는 항목 배열 ID. 배열 요소는 숫자 또는 숫자형 16진수 문자열입니다. 단일 인수에는 "lasttarget"/name AddObject도 허용됩니다. 배열의 경우 인덱스 0 및 1에 있는 두 요소에 대해 변수 선언 항목[1]을 사용합니다. 레이어 번호나 type가 아닌 사물이 전송됩니다.

## 반환값

숫자 플래그 int: 1 (조건 충족) - 로컬 작업 허용, 0 (조건 충족 안 됨) - 거부. 이는 서버 확인도 아니고 ID도 아니고, 수량도 아닙니다. 나중에 서버가 실패할 수 있습니다. 답변 후 실제 장비를 확인하세요.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

## 동작

- 로드된 항목과 자유로운 손 드래그가 필요합니다. 제거할 때는 실제 배낭 self가 필요하며 예비 배낭 GrabBag은 사용되지 않습니다. 알 수 없거나 파손되었거나 부적합한 품목은 거부됩니다. 다른 사람의 항목은 UnequipItems를 통해 제거할 수 없습니다. 세트는 원자성 트랜잭션이 아닙니다.
- EquipItems/UnequipItems는 승인된 작업 이후 다음 요소 이전에 DressSpeed를 적용합니다. Disarm/Undress - 각 점유 레이어 다음. 출금은 캐리가 허용되는 경우 DropDelay를 추가로 존중합니다. 다른 런타임의 동일한 설정은 변경되지 않습니다. 가속은 서버 제한을 ​​무시하지 않습니다.
- 잘못된 호출 형식, 알 수 없는 레이어 이름 또는 숫자로 변환할 수 없는 값으로 인해 0 대신 스크립트 오류가 발생할 수 있습니다. 장비 스냅샷에는 이미 로드된 데이터만 포함됩니다. 어시스턴트에서는 ChangeAndConfirm 레이어=1가 오른손입니다. 또 다른 점은 실제 레이어를 전달하는 것입니다.
- 배열의 경우 1는 나열된 모든 작업이 허용됨을 의미합니다. 거부하는 경우 0가 반환됩니다. 나머지 요소는 계속 처리되며 롤백은 없습니다. 빈 배열은 아무런 작업 없이 1를 생성합니다. Disarm/Undress 필요한 레이어가 이미 비어 있는 경우에도 1를 제공합니다. 부분적인 실패는 0를 제공합니다.
- [UO.EquipItems](KO-API-UO-EquipItems) · [UO.UnequipItems](KO-API-UO-UnequipItems) · [UO.DressSpeed](KO-API-UO-DressSpeed) · [UO.DropDelay](KO-API-UO-DropDelay) · [UO.ObjAtLayerEx](KO-API-UO-ObjAtLayerEx)

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. EquipItems - 하나의 선택된 항목 또는 레이어 - 직접 스크립트

**매개변수와 실행 흐름:**

- 먼저, 게임에서 적절한 항목을 선택하세요: lasttarget - ID. Equip/WearItem 예에서 1 레이어에는 보조 무기가 필요합니다. Unequip(1)는 오른손을 제거합니다. Disarm/Undress 자체 고정 레이어를 사용하여 작동합니다. 거절 후에는 자동 재생이 되지 않습니다.

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.EquipItems(item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. EquipItems - 두 개의 항목 및 저장됨 ID - 스크립트 기능

**매개변수와 실행 흐름:**

- 장착 방법에 있어서 0x0F5E는 검의 예시이고, 0x1B76는 방패의 예시입니다. FindType는 배낭에 로드된 항목 중에서 해당 항목을 찾고, ASC는 반환된 16진수-ID를 변환합니다. 제거하려면 현재 레이어를 읽어야 합니다. 필요한 항목을 사용할 수 없으면 스크립트가 종료됩니다. 배열은 두 개의 ID를 저장합니다. 각 항목은 완전히 전송됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var first = Asc(UO.FindType(0x0F5E, -1, "backpack"), 0);
    var second = Asc(UO.FindType(0x1B76, -1, "backpack"), 0);
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    dynamic[] items = new dynamic[checked((int)(1) + 1)];
    items[0] = first;
    items[1] = second;
    return UO.EquipItems(items);
    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. EquipItems - 대기가 제한된 전체 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- ChangeAndConfirm는 명령을 한 번 실행합니다. 그런 다음 100ms의 일시 중지를 통해 최대 20회까지 실제 상태를 확인합니다. 1 - 검사 결과 예상 상태가 확인되었습니다. 0 - 실패 또는 만료된 대기입니다. 이는 새로운 내장 명령이 아닌 도우미의 결과입니다. 작업 자체를 호출하는 데에도 시간이 걸릴 수 있습니다.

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
        var item = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(item == 0))
        {
            return 0;
        }

        return ChangeAndConfirm(1, item);
        return null;
    }

    dynamic ChangeAndConfirm(dynamic layer, dynamic item)
    {
        if (Truth(item == 0))
        {
            return 0;
        }

        if (!(Truth(UO.EquipItems(item))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == item))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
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
