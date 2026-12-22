# UO 명령 26

<a name="entry-api-uo-unequipitems"></a>

[Українська](UO-Commands-30#entry-api-uo-unequipitems) · [Русский](RU-UO-Commands-30#entry-api-uo-unequipitems) · [English](EN-UO-Commands-23#entry-api-uo-unequipitems) · [Deutsch](DE-UO-Commands-25#entry-api-uo-unequipitems) · [Français](FR-UO-Commands-25#entry-api-uo-unequipitems) · [Italiano](IT-UO-Commands-25#entry-api-uo-unequipitems) · [Español](ES-UO-Commands-25#entry-api-uo-unequipitems) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-unequipitems) · [日本語](JA-UO-Commands-27#entry-api-uo-unequipitems) · [한국어](KO-UO-Commands-26#entry-api-uo-unequipitems)

<a name="entry-api-uo-unequipitems-uounequipitems"></a>
## UO.UnequipItems

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-unequipitems-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.UnequipItems(object? items);
```

나열된 개인 물품을 배낭에 넣습니다. 다른 사람의 항목 ID은 동일한 레이어에 있는 항목을 제거하지 않습니다.

<a name="entry-api-uo-unequipitems-매개변수"></a>
### 매개변수

- `items` - 필수 ID 또는 항목 배열 ID. 배열 요소는 숫자 또는 숫자형 16진수 문자열입니다. 단일 인수에는 "lasttarget"/name AddObject도 허용됩니다. 배열의 경우 인덱스 0 및 1에 있는 두 요소에 대해 변수 선언 항목[1]을 사용합니다. 레이어 번호나 type가 아닌 사물이 전송됩니다.

<a name="entry-api-uo-unequipitems-반환값"></a>
### 반환값

숫자 플래그 int: 1 (조건 충족) - 로컬 작업 허용, 0 (조건 충족 안 됨) - 거부. 이는 서버 확인도 아니고 ID도 아니고, 수량도 아닙니다. 나중에 서버가 실패할 수 있습니다. 답변 후 실제 장비를 확인하세요.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-unequipitems-동작"></a>
### 동작

- 로드된 항목과 자유로운 손 드래그가 필요합니다. 제거할 때는 실제 배낭 self가 필요하며 예비 배낭 GrabBag은 사용되지 않습니다. 알 수 없거나 파손되었거나 부적합한 품목은 거부됩니다. 다른 사람의 항목은 UnequipItems를 통해 제거할 수 없습니다. 세트는 원자성 트랜잭션이 아닙니다.
- EquipItems/UnequipItems는 승인된 작업 이후 다음 요소 이전에 DressSpeed를 적용합니다. Disarm/Undress - 각 점유 레이어 다음. 출금은 캐리가 허용되는 경우 DropDelay를 추가로 존중합니다. 다른 런타임의 동일한 설정은 변경되지 않습니다. 가속은 서버 제한을 ​​무시하지 않습니다.
- 잘못된 호출 형식, 알 수 없는 레이어 이름 또는 숫자로 변환할 수 없는 값으로 인해 0 대신 스크립트 오류가 발생할 수 있습니다. 장비 스냅샷에는 이미 로드된 데이터만 포함됩니다. 어시스턴트에서는 ChangeAndConfirm 레이어=1가 오른손입니다. 또 다른 점은 실제 레이어를 전달하는 것입니다.
- 배열의 경우 1는 나열된 모든 작업이 허용됨을 의미합니다. 거부하는 경우 0가 반환됩니다. 나머지 요소는 계속 처리되며 롤백은 없습니다. 빈 배열은 아무런 작업 없이 1를 생성합니다. Disarm/Undress 필요한 레이어가 이미 비어 있는 경우에도 1를 제공합니다. 부분적인 실패는 0를 제공합니다.
- [UO.EquipItems](KO-UO-Commands-06#entry-api-uo-equipitems) · [UO.UnequipItems](KO-UO-Commands-26#entry-api-uo-unequipitems) · [UO.DressSpeed](KO-UO-Commands-05#entry-api-uo-dressspeed) · [UO.DropDelay](KO-UO-Commands-05#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](KO-UO-Commands-20#entry-api-uo-objatlayerex)

<a name="entry-api-uo-unequipitems-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-unequipitems-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.UnequipItems(UO.ObjAtLayerEx(1, "self"));
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-unequipitems-1-unequipitems---하나의-선택된-항목-또는-레이어---직접-스크립트"></a>
#### 1. UnequipItems - 하나의 선택된 항목 또는 레이어 - 직접 스크립트

**매개변수와 실행 흐름:**

- 먼저, 게임에서 적절한 항목을 선택하세요: lasttarget - ID. Equip/WearItem 예에서 1 레이어에는 보조 무기가 필요합니다. Unequip(1)는 오른손을 제거합니다. Disarm/Undress 자체 고정 레이어를 사용하여 작동합니다. 거절 후에는 자동 재생이 되지 않습니다.

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.UnequipItems(item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-unequipitems-2-unequipitems---두-개의-항목-및-저장됨-id---스크립트-기능"></a>
#### 2. UnequipItems - 두 개의 항목 및 저장됨 ID - 스크립트 기능

**매개변수와 실행 흐름:**

- 장착 방법에 있어서 0x0F5E는 검의 예시이고, 0x1B76는 방패의 예시입니다. FindType는 배낭에 로드된 항목 중에서 해당 항목을 찾고, ASC는 반환된 16진수-ID를 변환합니다. 제거하려면 현재 레이어를 읽어야 합니다. 필요한 항목을 사용할 수 없으면 스크립트가 종료됩니다. 배열은 두 개의 ID를 저장합니다. 각 항목은 완전히 전송됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = UO.ObjAtLayerEx(1, UO.Self());
    var second = UO.ObjAtLayerEx(2, UO.Self());
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    dynamic[] items = new dynamic[checked((int)(1) + 1)];
    items[0] = first;
    items[1] = second;
    return UO.UnequipItems(items);
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-unequipitems-3-unequipitems---대기가-제한된-전체-기능---스크립트-클래스"></a>
#### 3. UnequipItems - 대기가 제한된 전체 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- ChangeAndConfirm는 명령을 한 번 실행합니다. 그런 다음 100ms의 일시 중지를 통해 최대 20회까지 실제 상태를 확인합니다. 1 - 검사 결과 예상 상태가 확인되었습니다. 0 - 실패 또는 만료된 대기입니다. 이는 새로운 내장 명령이 아닌 도우미의 결과입니다. 작업 자체를 호출하는 데에도 시간이 걸릴 수 있습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

        if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) != item))
        {
            return 0;
        }

        if (!(Truth(UO.UnequipItems(item))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == 0))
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-unequipitems-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-unequipitems-uounequipitemsitems--uounequipitemsany"></a>
#### `UO.UnequipItems(items)` — `UO.UnequipItems(Any)`

**매개변수:** `items` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-3#helper-3681766f89a6de1f).
- [`InjectionScript.Runtime.InjectionApiUO.ChangeEquipmentItems`](KO-Runtime-Helpers-5#helper-5f5c00389279fed9): `ChangeEquipmentItems(ArrayArg(0), false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](KO-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "unequipitems":

                    return new InjectionValue(ChangeEquipmentItems(ArrayArg(0), false));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-unsetarm"></a>

[Українська](UO-Commands-30#entry-api-uo-unsetarm) · [Русский](RU-UO-Commands-30#entry-api-uo-unsetarm) · [English](EN-UO-Commands-23#entry-api-uo-unsetarm) · [Deutsch](DE-UO-Commands-25#entry-api-uo-unsetarm) · [Français](FR-UO-Commands-25#entry-api-uo-unsetarm) · [Italiano](IT-UO-Commands-25#entry-api-uo-unsetarm) · [Español](ES-UO-Commands-25#entry-api-uo-unsetarm) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-unsetarm) · [日本語](JA-UO-Commands-27#entry-api-uo-unsetarm) · [한국어](KO-UO-Commands-26#entry-api-uo-unsetarm)

<a name="entry-api-uo-unsetarm-uounsetarm"></a>
## UO.UnsetArm

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-unsetarm-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.UnsetArm(object? name);
```

캐릭터를 무장 해제하지 않고 명명된 무기 세트에 대한 항목을 제거합니다.

<a name="entry-api-uo-unsetarm-매개변수"></a>
### 매개변수

- `name` — "travel" 또는 "battle"과 같은 세트의 문자열 이름입니다. 이름은 대소문자를 구분합니다. 의류와 무기 세트는 별도로 저장됩니다. 둘 다에 동일한 이름이 허용됩니다. 이것은 ID 사물이나 파일 이름이 아닙니다. SetDress만 이름이 없는 것을 허용합니다. 그런 다음 DressSavedSet/EquipDressSet에 대해 별도의 세트가 기록됩니다.

<a name="entry-api-uo-unsetarm-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 결과를 할당하거나 true와 비교하지 마세요. 저장하고 삭제하면 장비가 변경되는 것이 아니라 항목이 변경됩니다.

<a name="entry-api-uo-unsetarm-동작"></a>
### 동작

- 의류: 레이어드 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. 무기: 1 및 2만 해당. 머리카락, 수염, 배낭, 동물, 은행은 이 세트에 포함되지 않습니다.
- 이미 로드된 특정 serial 항목은 자체 레이어에 기록됩니다. 동일한 이름을 다시 저장하면 항목이 대체됩니다. 빈 레이어도 의미가 있습니다. 복원되면 해당 점유 레이어가 자체 백팩으로 해제됩니다. 따라서 저장된 완전히 비어 있는 세트는 해당 레이어에서 항목을 제거합니다.
- 세트는 런타임 상태로 저장됩니다. 호출 자체는 파일을 생성하지 않으며 세트가 다른 프로필이나 새 런타임으로 전송된다는 것을 보장하지 않습니다. 먼저 원하는 세트를 사용된 상태로 저장합니다. 클라이언트의 일반 상태를 로드/저장하는 것은 별도의 메커니즘입니다.
- 삭제는 선택한 이름의 입력에만 영향을 미칩니다. 아이템은 캐릭터에 남아 있으며, 다른 이름과 다른 세트 유형은 영향을 받지 않습니다. 누락된 항목을 다시 삭제하는 것은 허용됩니다. UnsetDress 및 UnsetArm에는 이름이 필요합니다.
- [UO.SetDress](KO-UO-Commands-23#entry-api-uo-setdress) · [UO.Dress](KO-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](KO-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](KO-UO-Commands-23#entry-api-uo-setarm) · [UO.Arm](KO-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](KO-UO-Commands-05#entry-api-uo-dressspeed)
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-unsetarm-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-unsetarm-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.UnsetArm");
UO.UnsetArm("battle");
```

<a name="entry-api-uo-unsetarm-1-직접-사용---직접-스크립트"></a>
#### 1. 직접 사용 - 직접 스크립트

**매개변수와 실행 흐름:**

- 지정된 항목만 삭제됩니다. 옷/무기는 제거할 수 없습니다.

```csharp
UO.UnsetArm("battle");
```

<a name="entry-api-uo-unsetarm-2-이름-및-쿼리-모드---스크립트-기능"></a>
#### 2. 이름 및 쿼리 모드 - 스크립트 기능

**매개변수와 실행 흐름:**

- 여행, 전투 이름은 별도로 삭제됩니다. 다른 세트 유형의 동일한 이름은 유지됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.UnsetArm("travel");
    UO.UnsetArm("battle");
    return null;
}
```

<a name="entry-api-uo-unsetarm-3-완전한-도우미-스크립트---스크립트-클래스"></a>
#### 3. 완전한 도우미 스크립트 - 스크립트 클래스

**매개변수와 실행 흐름:**

- CleanupSets는 두 개의 고유명사를 정리하기 위해 완전히 선언된 절차입니다. 접두사는 파일 경로가 아닌 항목 이름을 생성합니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        CleanupSets("mine_");
        return null;
    }

    void CleanupSets(dynamic prefix)
    {
        UO.UnsetArm(prefix + "travel");
        UO.UnsetArm(prefix + "battle");
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-unsetarm-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-unsetarm-uounsetarmname--uounsetarmstring"></a>
#### `UO.UnsetArm(name)` — `UO.UnsetArm(String)`

**매개변수:** `name` (String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.UnsetArm`](KO-Runtime-Helpers-E#helper-e9e9969b9c5d6118).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](KO-Runtime-Helpers-C#helper-c398e54996674988): `armSets.Remove(name)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Arm set removed.")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void UnsetArm(string name)

        {

            armSets.Remove(name);

            SystemMessage("Arm set removed.");

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-unsetcatchbag"></a>

[Українська](UO-Commands-30#entry-api-uo-unsetcatchbag) · [Русский](RU-UO-Commands-30#entry-api-uo-unsetcatchbag) · [English](EN-UO-Commands-23#entry-api-uo-unsetcatchbag) · [Deutsch](DE-UO-Commands-25#entry-api-uo-unsetcatchbag) · [Français](FR-UO-Commands-25#entry-api-uo-unsetcatchbag) · [Italiano](IT-UO-Commands-25#entry-api-uo-unsetcatchbag) · [Español](ES-UO-Commands-25#entry-api-uo-unsetcatchbag) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-unsetcatchbag) · [日本語](JA-UO-Commands-27#entry-api-uo-unsetcatchbag) · [한국어](KO-UO-Commands-26#entry-api-uo-unsetcatchbag)

<a name="entry-api-uo-unsetcatchbag-uounsetcatchbag"></a>
## UO.UnsetCatchBag

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-unsetcatchbag-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.UnsetCatchBag();
```

Grab에 대한 수신 컨테이너를 지웁니다.

<a name="entry-api-uo-unsetcatchbag-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-unsetcatchbag-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-unsetcatchbag-동작"></a>
### 동작

- ExecuteLegacyManualAlias가 UnsetReceivingContainer을 호출합니다. 브리지는 ReceivingContainer=0를 할당합니다. 후속 Grab는 배낭을 사용합니다. 이것은 가방 제거가 아닙니다.
- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-unsetcatchbag-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-unsetcatchbag-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.UnsetCatchBag");
UO.UnsetCatchBag();
```

<a name="entry-api-uo-unsetcatchbag-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- Grab에 대한 수신 컨테이너를 지웁니다.

```csharp
UO.UnsetCatchBag();
```

<a name="entry-api-uo-unsetcatchbag-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias가 UnsetReceivingContainer을 호출합니다. 브리지는 ReceivingContainer=0를 할당합니다. 후속 Grab는 배낭을 사용합니다. 이것은 가방 제거가 아닙니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetCatchBag("backpack");
    UO.UnsetCatchBag();
    return null;
}
```

<a name="entry-api-uo-unsetcatchbag-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.UnsetCatchBag();
        UO.Print(UO.Backpack());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-unsetcatchbag-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-unsetcatchbag-uounsetcatchbag--uounsetcatchbag"></a>
#### `UO.UnsetCatchBag()` — `UO.UnsetCatchBag()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-1#helper-19d7a64d56d60a30).
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](KO-Runtime-Helpers-6#helper-6e1579df57826268): `UnsetReceivingContainer()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "unsetcatchbag": UnsetReceivingContainer(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-unsetdress"></a>

[Українська](UO-Commands-30#entry-api-uo-unsetdress) · [Русский](RU-UO-Commands-30#entry-api-uo-unsetdress) · [English](EN-UO-Commands-23#entry-api-uo-unsetdress) · [Deutsch](DE-UO-Commands-25#entry-api-uo-unsetdress) · [Français](FR-UO-Commands-26#entry-api-uo-unsetdress) · [Italiano](IT-UO-Commands-25#entry-api-uo-unsetdress) · [Español](ES-UO-Commands-25#entry-api-uo-unsetdress) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-unsetdress) · [日本語](JA-UO-Commands-27#entry-api-uo-unsetdress) · [한국어](KO-UO-Commands-26#entry-api-uo-unsetdress)

<a name="entry-api-uo-unsetdress-uounsetdress"></a>
## UO.UnsetDress

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-unsetdress-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.UnsetDress(object? name);
```

항목을 제거하지 않고 명명된 옷 세트에 대한 항목을 삭제합니다.

<a name="entry-api-uo-unsetdress-매개변수"></a>
### 매개변수

- `name` — "travel" 또는 "battle"과 같은 세트의 문자열 이름입니다. 이름은 대소문자를 구분합니다. 의류와 무기 세트는 별도로 저장됩니다. 둘 다에 동일한 이름이 허용됩니다. 이것은 ID 사물이나 파일 이름이 아닙니다. SetDress만 이름이 없는 것을 허용합니다. 그런 다음 DressSavedSet/EquipDressSet에 대해 별도의 세트가 기록됩니다.

<a name="entry-api-uo-unsetdress-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 결과를 할당하거나 true와 비교하지 마세요. 저장하고 삭제하면 장비가 변경되는 것이 아니라 항목이 변경됩니다.

<a name="entry-api-uo-unsetdress-동작"></a>
### 동작

- 의류: 레이어드 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. 무기: 1 및 2만 해당. 머리카락, 수염, 배낭, 동물, 은행은 이 세트에 포함되지 않습니다.
- 이미 로드된 특정 serial 항목은 자체 레이어에 기록됩니다. 동일한 이름을 다시 저장하면 항목이 대체됩니다. 빈 레이어도 의미가 있습니다. 복원되면 해당 점유 레이어가 자체 백팩으로 해제됩니다. 따라서 저장된 완전히 비어 있는 세트는 해당 레이어에서 항목을 제거합니다.
- 세트는 런타임 상태로 저장됩니다. 호출 자체는 파일을 생성하지 않으며 세트가 다른 프로필이나 새 런타임으로 전송된다는 것을 보장하지 않습니다. 먼저 원하는 세트를 사용된 상태로 저장합니다. 클라이언트의 일반 상태를 로드/저장하는 것은 별도의 메커니즘입니다.
- 삭제는 선택한 이름의 입력에만 영향을 미칩니다. 아이템은 캐릭터에 남아 있으며, 다른 이름과 다른 세트 유형은 영향을 받지 않습니다. 누락된 항목을 다시 삭제하는 것은 허용됩니다. UnsetDress 및 UnsetArm에는 이름이 필요합니다.
- [UO.SetDress](KO-UO-Commands-23#entry-api-uo-setdress) · [UO.Dress](KO-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](KO-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](KO-UO-Commands-23#entry-api-uo-setarm) · [UO.Arm](KO-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](KO-UO-Commands-05#entry-api-uo-dressspeed)
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-unsetdress-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-unsetdress-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.UnsetDress");
UO.UnsetDress("travel");
```

<a name="entry-api-uo-unsetdress-1-직접-사용---직접-스크립트"></a>
#### 1. 직접 사용 - 직접 스크립트

**매개변수와 실행 흐름:**

- 지정된 항목만 삭제됩니다. 옷/무기는 제거할 수 없습니다.

```csharp
UO.UnsetDress("travel");
```

<a name="entry-api-uo-unsetdress-2-이름-및-쿼리-모드---스크립트-기능"></a>
#### 2. 이름 및 쿼리 모드 - 스크립트 기능

**매개변수와 실행 흐름:**

- 여행, 전투 이름은 별도로 삭제됩니다. 다른 세트 유형의 동일한 이름은 유지됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.UnsetDress("travel");
    UO.UnsetDress("battle");
    return null;
}
```

<a name="entry-api-uo-unsetdress-3-완전한-도우미-스크립트---스크립트-클래스"></a>
#### 3. 완전한 도우미 스크립트 - 스크립트 클래스

**매개변수와 실행 흐름:**

- CleanupSets는 두 개의 고유명사를 정리하기 위해 완전히 선언된 절차입니다. 접두사는 파일 경로가 아닌 항목 이름을 생성합니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        CleanupSets("mine_");
        return null;
    }

    void CleanupSets(dynamic prefix)
    {
        UO.UnsetDress(prefix + "travel");
        UO.UnsetDress(prefix + "battle");
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-unsetdress-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-unsetdress-uounsetdressname--uounsetdressstring"></a>
#### `UO.UnsetDress(name)` — `UO.UnsetDress(String)`

**매개변수:** `name` (String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.UnsetDress`](KO-Runtime-Helpers-4#helper-49cbd857b7f6fb4b).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](KO-Runtime-Helpers-C#helper-c398e54996674988): `dressSets.Remove(name)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Dress set removed.")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void UnsetDress(string name)

        {

            dressSets.Remove(name);

            SystemMessage("Dress set removed.");

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-unsetreceivingcontainer"></a>

[Українська](UO-Commands-30#entry-api-uo-unsetreceivingcontainer) · [Русский](RU-UO-Commands-30#entry-api-uo-unsetreceivingcontainer) · [English](EN-UO-Commands-23#entry-api-uo-unsetreceivingcontainer) · [Deutsch](DE-UO-Commands-25#entry-api-uo-unsetreceivingcontainer) · [Français](FR-UO-Commands-26#entry-api-uo-unsetreceivingcontainer) · [Italiano](IT-UO-Commands-25#entry-api-uo-unsetreceivingcontainer) · [Español](ES-UO-Commands-25#entry-api-uo-unsetreceivingcontainer) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-unsetreceivingcontainer) · [日本語](JA-UO-Commands-27#entry-api-uo-unsetreceivingcontainer) · [한국어](KO-UO-Commands-26#entry-api-uo-unsetreceivingcontainer)

<a name="entry-api-uo-unsetreceivingcontainer-uounsetreceivingcontainer"></a>
## UO.UnsetReceivingContainer

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-unsetreceivingcontainer-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.UnsetReceivingContainer();
```

저장된 수신 컨테이너를 지웁니다.

<a name="entry-api-uo-unsetreceivingcontainer-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-unsetreceivingcontainer-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-unsetreceivingcontainer-동작"></a>
### 동작

- UnsetReceivingContainer는 ReceivingContainer=0을 할당합니다. 이어지는 Grab에서는 명시적인 목적 없이 배낭을 사용합니다. 항목이 전송되지 않습니다.
- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-unsetreceivingcontainer-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-unsetreceivingcontainer-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.UnsetReceivingContainer");
UO.UnsetReceivingContainer();
```

<a name="entry-api-uo-unsetreceivingcontainer-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 저장된 수신 컨테이너를 지웁니다.

```csharp
UO.UnsetReceivingContainer();
```

<a name="entry-api-uo-unsetreceivingcontainer-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- UnsetReceivingContainer는 ReceivingContainer=0을 할당합니다. 이어지는 Grab에서는 명시적인 목적 없이 배낭을 사용합니다. 항목이 전송되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetReceivingContainer("backpack");
    UO.UnsetReceivingContainer();
    return null;
}
```

<a name="entry-api-uo-unsetreceivingcontainer-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.UnsetReceivingContainer();
        UO.Print(UO.Backpack());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-unsetreceivingcontainer-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-unsetreceivingcontainer-uounsetreceivingcontainer--uounsetreceivingcontainer"></a>
#### `UO.UnsetReceivingContainer()` — `UO.UnsetReceivingContainer()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](KO-Runtime-Helpers-6#helper-6e1579df57826268).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnsetReceivingContainer`](KO-Runtime-Helpers-7#helper-77f7bed12f84aed1): `bridge.UnsetReceivingContainer()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void UnsetReceivingContainer() => bridge.UnsetReceivingContainer();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-updatefigure"></a>

[Українська](UO-Commands-30#entry-api-uo-updatefigure) · [Русский](RU-UO-Commands-30#entry-api-uo-updatefigure) · [English](EN-UO-Commands-23#entry-api-uo-updatefigure) · [Deutsch](DE-UO-Commands-25#entry-api-uo-updatefigure) · [Français](FR-UO-Commands-26#entry-api-uo-updatefigure) · [Italiano](IT-UO-Commands-25#entry-api-uo-updatefigure) · [Español](ES-UO-Commands-25#entry-api-uo-updatefigure) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-updatefigure) · [日本語](JA-UO-Commands-27#entry-api-uo-updatefigure) · [한국어](KO-UO-Commands-26#entry-api-uo-updatefigure)

<a name="entry-api-uo-updatefigure-uoupdatefigure"></a>
## UO.UpdateFigure

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-updatefigure-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.UpdateFigure(object? figureID, object? figure);
```

기존 지역 지도 그림의 설명을 대체합니다.

<a name="entry-api-uo-updatefigure-매개변수"></a>
### 매개변수

- `figureID` - int ID 상태입니다. MapFigures가 AddFigure에서 수신되었습니다. 알 수 없음 ID는 0를 제공합니다.
- `figure` — [kind,coord,x1,y1,x2,y2,brushColor,brushStyle,color,worldNum,text]가 포함된 배열 또는 문자열 | 최소 첫 번째 9 숫자 필드; worldNum는 기본적으로 현재 지도이고, 기본적으로 텍스트는 비어 있습니다.
- `figure[0] (kind)` - 종류는 0..4, coord - 0..1, FigureID - 양수여야 합니다. WorldMapGump.SetBadNewbieMapFigure는 이러한 경계를 위반하면 0를 반환합니다.
- `figure[1] (coord)` - 종류는 0..4, coord - 0..1, FigureID - 양수여야 합니다. WorldMapGump.SetBadNewbieMapFigure는 이러한 경계를 위반하면 0를 반환합니다.

<a name="entry-api-uo-updatefigure-반환값"></a>
### 반환값

숫자 플래그 int: 1 - 구문 분석이 성공했고 브리지되었습니다. SetMapFigure가 0이 아닌 결과를 반환한 후 레코드가 업데이트되었습니다. 0 - 아니요 ID, 구조/숫자 텍스트 필드 오류 또는 브리지 실패.

<a name="entry-api-uo-updatefigure-동작"></a>
### 동작

- TryMapFigureArg는 배열 또는 |string를 허용합니다. 첫 번째 9 필드가 변환됩니다. 숫자 텍스트는 TryStr2Int로 확인됩니다. 지원되지 않는 보기/짧은 표기법 - 0, 기타 보기 변환 오류로 인해 스크립트가 중단될 수 있습니다.
- 브릿지가 실패하면 기존 런타임 항목이 대체되지 않습니다. 성공하면 SerializeMapFigure를 10 숫자 필드 및 텍스트와 함께 저장합니다. 그림은 로컬에만 해당되며 서버 항목에는 해당되지 않습니다.
- 종류: 0 선, 1 타원(32 윤곽선 세그먼트), 2 직사각형 윤곽선, 3 화살표, 4 텍스트. coord=0 — 지도로 변환된 세계 좌표, coord=1 — 지도 그리기 영역을 기준으로 한 픽셀. x1/y1 및 x2/y2 - 끝/경계; 세계 화살표 x2=y2=0의 경우 플레이어의 시작과 x1/y1의 목표를 설정합니다. color — 0x00BBGGRR (마이너 byte 빨간색), 윤곽선 색상. brushColor/brushStyle가 저장되었지만 렌더링에서는 이를 읽지 않습니다. 채우기가 없습니다. worldNum<0는 모든 지도에 표시되며, 그렇지 않으면 지정된 지도에만 표시됩니다. 텍스트는 외곽선 색상이 아닌 지도 글꼴의 첫 번째 지점(텍스트가 아닌 도형의 경우 +3 픽셀)에 그려집니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-updatefigure-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-updatefigure-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

```csharp
object?[] figure = { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 };
var id = UO.AddFigure(figure);
figure[8] = 65280;
UO.Print("Updated flag: " + Convert.ToString(UO.UpdateFigure(id, figure)));
```

<a name="entry-api-uo-updatefigure-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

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

<a name="entry-api-uo-updatefigure-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- TryMapFigureArg는 배열 또는 |string를 허용합니다. 첫 번째 9 필드가 변환됩니다. 숫자 텍스트는 TryStr2Int로 확인됩니다. 지원되지 않는 보기/짧은 표기법 - 0, 기타 보기 변환 오류로 인해 스크립트가 중단될 수 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-updatefigure-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 브릿지가 실패하면 기존 런타임 항목이 대체되지 않습니다. 성공하면 SerializeMapFigure를 10 숫자 필드 및 텍스트와 함께 저장합니다. 그림은 로컬에만 해당되며 서버 항목에는 해당되지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var figure = "0|0|100|100|101|101|0|0|0";
        UO.Print(UO.UpdateFigure(1, figure));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-updatefigure-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-updatefigure-uoupdatefigurefigureid-figure--uoupdatefigureanyany"></a>
#### `UO.UpdateFigure(figureID, figure)` — `UO.UpdateFigure(Any,Any)`

**매개변수:** `figureID` (Any), `figure` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-8#helper-8bc5c88d4cb43eac).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`](KO-Runtime-Helpers-3#helper-35cf24539e81de11): `TryMapFigureArg(1, out int[] figure, out string figureText)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`](KO-Runtime-Helpers-7#helper-75867d3798246055): `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::SerializeMapFigure`](KO-Runtime-Helpers-8#helper-82885928c6e118ce): `SerializeMapFigure(figure, figureText)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "updatefigure":

                {

                    int id = Arg(0);

                    if (!state.MapFigures.ContainsKey(id) || !TryMapFigureArg(1, out int[] figure, out string figureText))

                        return InjectionValue.False;

                    if (bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText) == 0)

                        return InjectionValue.False;

                    state.MapFigures[id] = SerializeMapFigure(figure, figureText);

                    return InjectionValue.True;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-updateobject"></a>

[Українська](UO-Commands-30#entry-api-uo-updateobject) · [Русский](RU-UO-Commands-30#entry-api-uo-updateobject) · [English](EN-UO-Commands-23#entry-api-uo-updateobject) · [Deutsch](DE-UO-Commands-25#entry-api-uo-updateobject) · [Français](FR-UO-Commands-26#entry-api-uo-updateobject) · [Italiano](IT-UO-Commands-25#entry-api-uo-updateobject) · [Español](ES-UO-Commands-25#entry-api-uo-updateobject) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-updateobject) · [日本語](JA-UO-Commands-27#entry-api-uo-updateobject) · [한국어](KO-UO-Commands-26#entry-api-uo-updateobject)

<a name="entry-api-uo-updateobject-uoupdateobject"></a>
## UO.UpdateObject

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-updateobject-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.UpdateObject(object? id);
```

이미 로드된 개체에 대한 업데이트를 요청합니다.

<a name="entry-api-uo-updateobject-매개변수"></a>
### 매개변수

- `id` — 직렬/ID 개체: int, 숫자/16진수 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.

<a name="entry-api-uo-updateobject-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-updateobject-동작"></a>
### 동작

- 모바일의 경우 항목 - SingleClick에 대해 RequestMobileStatus(..., true)가 호출됩니다. serial가 두 로컬 테이블 모두에 없으면 아무 작업도 수행되지 않습니다. 알 수 없는 개체를 다운로드하거나 업데이트를 확인하는 것이 아닙니다.
- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

<a name="entry-api-uo-updateobject-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-updateobject-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.UpdateObject");
UO.UpdateObject(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-updateobject-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 이미 로드된 개체에 대한 업데이트를 요청합니다.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UpdateObject(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-updateobject-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 모바일의 경우 항목 - SingleClick에 대해 RequestMobileStatus(..., true)가 호출됩니다. serial가 두 로컬 테이블 모두에 없으면 아무 작업도 수행되지 않습니다. 알 수 없는 개체를 다운로드하거나 업데이트를 확인하는 것이 아닙니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UpdateObject(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-updateobject-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.UpdateObject(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-updateobject-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-updateobject-uoupdateobjectid--uoupdateobjectany"></a>
#### `UO.UpdateObject(id)` — `UO.UpdateObject(Any)`

**매개변수:** `id` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.UpdateObject`](KO-Runtime-Helpers-0#helper-0d345d055a27ec35).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UpdateObject`](KO-Runtime-Helpers-9#helper-92590b11e4e0afa5): `bridge.UpdateObject(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void UpdateObject(InjectionValue id) => bridge.UpdateObject(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useability"></a>

[Українська](UO-Commands-30#entry-api-uo-useability) · [Русский](RU-UO-Commands-30#entry-api-uo-useability) · [English](EN-UO-Commands-23#entry-api-uo-useability) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useability) · [Français](FR-UO-Commands-26#entry-api-uo-useability) · [Italiano](IT-UO-Commands-25#entry-api-uo-useability) · [Español](ES-UO-Commands-25#entry-api-uo-useability) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useability) · [日本語](JA-UO-Commands-28#entry-api-uo-useability) · [한국어](KO-UO-Commands-26#entry-api-uo-useability)

<a name="entry-api-uo-useability-uouseability"></a>
## UO.UseAbility

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-useability-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.UseAbility(object? abilityId);
```

현재 무기에 사용할 수 있는 능력을 요청합니다.

<a name="entry-api-uo-useability-매개변수"></a>
### 매개변수

- `abilityId` - 능력의 이름 또는 int ID 1..AbilityData.Abilities.Length. 이름은 정규화됩니다. 문자/숫자만 대문자로 저장되고 비교됩니다. 숫자 텍스트는 ID를 의미합니다.

<a name="entry-api-uo-useability-반환값"></a>
### 반환값

숫자 플래그 int: 1 - ID는 현재 플레이어의 기본/보조 능력과 일치하며 해당 GameActions가 호출됩니다. 0 - 플레이어 없음, 알 수 없음 ID/이름 또는 능력이 현재 무기에 속하지 않습니다.

<a name="entry-api-uo-useability-동작"></a>
### 동작

- 문자열 형식은 ResolveAbility를 사용합니다. 숫자 즉시 브리지.UseAbility. 현재 두 가지 능력에서 0x80를 마스크하고 ID와 일치시킨 다음 UsePrimaryAbility 또는 UseSecondaryAbility를 호출합니다.
- 이는 적중, 마나 소모 또는 서버 활성화 확인이 아닌 로컬 요청을 수락하는 것입니다. 사용 가능한 ID는 GetWeaponAbilities로 읽혀지며, 활성 이름은 GetActiveAbility입니다.
- GameActions는 능력 선택 비트 0x80를 토글합니다. 이미 선택된 능력은 ID 0를 보내고 선택을 취소합니다. 그렇지 않으면 두 선택 비트가 모두 지워지고 선택된 ID가 전송된 다음 해당 비트가 로컬로 설정됩니다. 따라서 다시 호출하면 능력이 꺼질 수 있습니다. 로컬 변경이 성공적인 적중이나 서버 확인을 의미하지는 않습니다.

<a name="entry-api-uo-useability-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-useability-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.UseAbility("Armor Ignore");
UO.Print("UseAbility: " + Convert.ToString(result));
```

<a name="entry-api-uo-useability-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 무기에 사용할 수 있는 능력을 요청합니다.

```csharp
UO.Print(UO.UseAbility("Armor Ignore"));
```

<a name="entry-api-uo-useability-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 문자열 형식은 ResolveAbility를 사용합니다. 숫자 즉시 브리지.UseAbility. 현재 두 가지 능력에서 0x80를 마스크하고 ID와 일치시킨 다음 UsePrimaryAbility 또는 UseSecondaryAbility를 호출합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var abilities = UO.GetWeaponAbilities();
    if (Truth(UO.GetArrayLength(abilities) > 0))
    {
        UO.Print(UO.UseAbility(abilities[0]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useability-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이는 적중, 마나 소모 또는 서버 활성화 확인이 아닌 로컬 요청을 수락하는 것입니다. 사용 가능한 ID는 GetWeaponAbilities로 읽혀지며, 활성 이름은 GetActiveAbility입니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var id = UO.GetAbilityID("Armor Ignore");
        if (Truth(id > 0))
        {
            var accepted = UO.UseAbility(id);
            UO.Print(accepted);
            UO.Print(UO.GetActiveAbility());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useability-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-useability-uouseabilityabilityid--uouseabilityinteger"></a>
#### `UO.UseAbility(abilityId)` — `UO.UseAbility(Integer)`

**매개변수:** `abilityId` (Integer/String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.UseAbility`](KO-Runtime-Helpers-4#helper-44a32e59a82edc3f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`](KO-Runtime-Helpers-6#helper-64cbbf3b72112897): `bridge.UseAbility(abilityId)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int UseAbility(int abilityId) => bridge.UseAbility(abilityId);
```

<a name="entry-api-uo-useability-uouseabilityabilityid--uouseabilitystring"></a>
#### `UO.UseAbility(abilityId)` — `UO.UseAbility(String)`

**매개변수:** `abilityId` (Integer/String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.UseAbility`](KO-Runtime-Helpers-1#helper-1fe1ff4b641f859e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveAbility`](KO-Runtime-Helpers-3#helper-3d375a1f8be97ca8): `bridge.ResolveAbility(abilityName)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`](KO-Runtime-Helpers-6#helper-64cbbf3b72112897): `bridge.UseAbility(abilityId)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int UseAbility(string abilityName)

        {

            int abilityId = bridge.ResolveAbility(abilityName);

            return abilityId > 0 ? bridge.UseAbility(abilityId) : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-usefromground"></a>

[Українська](UO-Commands-30#entry-api-uo-usefromground) · [Русский](RU-UO-Commands-31#entry-api-uo-usefromground) · [English](EN-UO-Commands-24#entry-api-uo-usefromground) · [Deutsch](DE-UO-Commands-25#entry-api-uo-usefromground) · [Français](FR-UO-Commands-26#entry-api-uo-usefromground) · [Italiano](IT-UO-Commands-25#entry-api-uo-usefromground) · [Español](ES-UO-Commands-25#entry-api-uo-usefromground) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-usefromground) · [日本語](JA-UO-Commands-28#entry-api-uo-usefromground) · [한국어](KO-UO-Commands-26#entry-api-uo-usefromground)

<a name="entry-api-uo-usefromground-uousefromground"></a>
## UO.UseFromGround

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-usefromground-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.UseFromGround(object? @type);
int UO.UseFromGround(object? @type, object? color);
```

지상/세계에서 주어진 graphic의 객체를 검색하고 즉시 해당 애플리케이션을 호출합니다. 일반적으로 배낭을 여는 등 가까운 물체에 사용됩니다. 이 런타임의 중요한 기능: 검색은 FindType를 기반으로 하며 동일한 body로 mobile도 찾을 수 있습니다. 이는 엄밀히 말하면 항목만 선택하는 것이 아닙니다. 명시적인 반경과 가장 가까운 선택 항목이 있는 항목의 경우 UseType(..., ground, ...)를 사용하세요.

<a name="entry-api-uo-usefromground-매개변수"></a>
### 매개변수

- `type` - 필수 graphic. 예를 들어 0x0E75는 배낭입니다. 숫자 또는 숫자 16진수 문자열. 음수/0xFFFF — 모든 graphic. 0x0190(남성) 및 0x0191(여성)과 같은 신체 값은 mobile를 선택할 수 있습니다. type 항목을 대체하지 마세요. 이 양식에서는 두 가지 유형이 동시에 전송되지 않습니다.
- `color` - 선택 사항 hue, 기본값 - 1(모든 것). 음수/0xFFFF - 모두, 0 - hue 0만. 다른 매개변수는 없습니다. 컨테이너, 거리, 가장 가까운 및 maxZ는 이 명령에 추가되지 않습니다.

<a name="entry-api-uo-usefromground-반환값"></a>
### 반환값

int - 발견된 첫 번째 개체의 serial는 UseObject 또는 0에 전달됩니다. 이것은 graphic도 아니고 true/false도 아닌 개체의 개수가 아닙니다. 개체를 찾을 수 있지만 서버에서 해당 개체의 사용을 허용하지 않을 수 있습니다. id != 0 와 예상되는 게임 효과를 별도로 확인하세요.

<a name="entry-api-uo-usefromground-동작"></a>
### 동작

- 현재 FindDistance 및 FindVertical를 사용하고 Ignore를 고려합니다. 검색 컨테이너는 ground로 고정되고 중첩된 콘텐츠는 탐색되지 않습니다. 모바일은 self를 제외합니다. 생명/가시성/악명에 대한 별도의 제한은 없습니다.
- FindItem/FindCount/GetFoundItems를 모든 검색 일치 항목으로 업데이트하지만 첫 번째 결과만 적용합니다. 가장 가까운 것이 보장되지는 않습니다. 월드 객체는 모바일보다 먼저 확인됩니다.
- 배낭에 있는 아이템을 집거나, 캐릭터를 움직이지 않으며, 서버 응답이나 대상의 종료를 기다리지 않습니다. 일치하는 항목이 없으면 메시지를 인쇄합니다. 아무런 조치 없이 검색하려면 [UO.FindType](KO-UO-Commands-08#entry-api-uo-findtype)를 사용하세요.

<a name="entry-api-uo-usefromground-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-usefromground-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.UseFromGround(0x0E75);
UO.Print("UseFromGround: " + Convert.ToString(result));
```

<a name="entry-api-uo-usefromground-1-표준-유형의-누워있는-배낭-열기---직접-스크립트"></a>
#### 1. 표준 유형의 누워있는 배낭 열기 - 직접 스크립트

**매개변수와 실행 흐름:**

- type만 해당; 모든 hue. 현재 FindDistance/FindVertical가 사용됩니다. bag - 첫 번째 결과의 ID, 반드시 가장 가까운 결과일 필요는 없습니다. 콘텐츠는 서버에서 허용하는 경우에만 열립니다.

```csharp
var bag = UO.UseFromGround(0x0E75);
if (Truth(bag != 0))
{
    UO.AddObject("ground_bag", bag);
}
else
{
    UO.Print("No loaded ground backpack matches the search settings");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-usefromground-2-같은-높이-근처에-원하는-색상의-백팩을-적용---스크립트-기능"></a>
#### 2. 같은 높이 근처에 원하는 색상의 백팩을 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 검색은 두 개의 셀로 제한되며 동일한 Z입니다. 색상 0x0044는 예시로 제공됩니다. 해당 색상을 아이템의 hue로 바꾸세요. 오류가 있어도 설정이 복원됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var oldDistance = UO.FindDistance();
    var oldZ = UO.FindVertical();
    try
    {
        UO.FindDistance(2);
        UO.FindVertical(0);
        var bag = UO.UseFromGround(0x0E75, 0x0044);
        if (Truth(bag != 0))
        {
            UO.AddObject("colored_ground_bag", bag);
        }
    }
    finally
    {
        UO.FindDistance(oldDistance);
        UO.FindVertical(oldZ);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-usefromground-3-명시적-검색-반경을-포함한-전체-기능---스크립트-클래스"></a>
#### 3. 명시적 검색 반경을 포함한 전체 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 반경은 세 번째 인수 UseFromGround 대신 FindDistance를 지정합니다. 3000 ms — 열기 확인이 아닌 예제를 보는 시간입니다. 창 유형 3 - 컨테이너. 이 검색 결과는 찾기*에 남아 있습니다.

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
        var selected = OpenGroundBagWithin(2);
        if (Truth(selected != 0))
        {
            await Delay(3000);
            UO.CloseClientUIWindow(3, selected);
        }

        return null;
    }

    dynamic OpenGroundBagWithin(dynamic radius)
    {
        var previous = UO.FindDistance();
        try
        {
            UO.FindDistance(radius);
            return UO.UseFromGround(0x0E75, -1);
        }
        finally
        {
            UO.FindDistance(previous);
        }
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-usefromground-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-usefromground-uousefromgroundtype--uousefromgroundany"></a>
#### `UO.UseFromGround(type)` — `UO.UseFromGround(Any)`

**매개변수:** `type` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.UseFromGround`](KO-Runtime-Helpers-7#helper-7c3322fdf58085fd).
- [`InjectionScript.Runtime.InjectionApiUO.UseFromGround`](KO-Runtime-Helpers-E#helper-e10d286d9d9c23d5): `UseFromGround(type, new InjectionValue(-1))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int UseFromGround(InjectionValue type) => UseFromGround(type, new InjectionValue(-1));
```

<a name="entry-api-uo-usefromground-uousefromgroundtype-color--uousefromgroundanyany"></a>
#### `UO.UseFromGround(type, color)` — `UO.UseFromGround(Any,Any)`

**매개변수:** `type` (Any), `color` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.UseFromGround`](KO-Runtime-Helpers-E#helper-e10d286d9d9c23d5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](KO-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](KO-Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No matching item found on ground.")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int UseFromGround(InjectionValue type, InjectionValue color)

        {

            int id = bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false);

            if (id != 0)

                UseObject(id);

            else

                SystemMessage("No matching item found on ground.");

            return id;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useitemonmobile"></a>

[Українська](UO-Commands-30#entry-api-uo-useitemonmobile) · [Русский](RU-UO-Commands-31#entry-api-uo-useitemonmobile) · [English](EN-UO-Commands-24#entry-api-uo-useitemonmobile) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useitemonmobile) · [Français](FR-UO-Commands-26#entry-api-uo-useitemonmobile) · [Italiano](IT-UO-Commands-25#entry-api-uo-useitemonmobile) · [Español](ES-UO-Commands-25#entry-api-uo-useitemonmobile) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useitemonmobile) · [日本語](JA-UO-Commands-28#entry-api-uo-useitemonmobile) · [한국어](KO-UO-Commands-26#entry-api-uo-useitemonmobile)

<a name="entry-api-uo-useitemonmobile-uouseitemonmobile"></a>
## UO.UseItemOnMobile

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-useitemonmobile-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.UseItemOnMobile(object? itemSerial, object? targetSerial);
```

캐릭터의 타겟을 준비하고 아이템을 사용합니다.

<a name="entry-api-uo-useitemonmobile-매개변수"></a>
### 매개변수

- `itemSerial` — 직렬/ID 개체: int, 숫자/16진수 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `targetSerial` — 직렬/ID 개체: int, 숫자/16진수 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.

<a name="entry-api-uo-useitemonmobile-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-useitemonmobile-동작"></a>
### 동작

- ExecuteClientApiCompatibility 먼저 브리지WaitTargetObject(TargetSerial)를 호출한 다음 브리지UseObject(ItemSerial)를 호출합니다. 인수는 교환되지 않습니다. 이러한 직접 브리지 호출은 TicksTarget/TicksUse 런타임을 업데이트하지 않습니다.
- 대상/항목 유형을 확인하지 않으며 커서를 기다리지 않습니다. 사용하기 전에 대상을 준비하면 빠르게 도착하는 대상이 누락되는 것을 방지할 수 있지만 서버는 여전히 해당 작업이 유효한지 여부를 판단합니다.

<a name="entry-api-uo-useitemonmobile-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-useitemonmobile-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.UseItemOnMobile");
UO.UseItemOnMobile("0x40001234", "self");
```

<a name="entry-api-uo-useitemonmobile-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 캐릭터의 타겟을 준비하고 아이템을 사용합니다.

```csharp
UO.UseItemOnMobile("0x40001234", "self");
```

<a name="entry-api-uo-useitemonmobile-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteClientApiCompatibility 먼저 브리지WaitTargetObject(TargetSerial)를 호출한 다음 브리지UseObject(ItemSerial)를 호출합니다. 인수는 교환되지 않습니다. 이러한 직접 브리지 호출은 TicksTarget/TicksUse 런타임을 업데이트하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.GetSerial("lastobject");
    var mobile = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(item)) && Truth(UO.Exists(mobile)))
    {
        UO.UseItemOnMobile(item, mobile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useitemonmobile-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 대상/항목 유형을 확인하지 않으며 커서를 기다리지 않습니다. 사용하기 전에 대상을 준비하면 빠르게 도착하는 대상이 누락되는 것을 방지할 수 있지만 서버는 여전히 해당 작업이 유효한지 여부를 판단합니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var item = UO.GetSerial("lastobject");
        if (Truth(UO.Exists(item)))
        {
            UO.UseItemOnMobile(item, "self");
            UO.Print(UO.Waiting());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useitemonmobile-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-useitemonmobile-uouseitemonmobileitemserial-targetserial--uouseitemonmobileanyany"></a>
#### `UO.UseItemOnMobile(itemSerial, targetSerial)` — `UO.UseItemOnMobile(Any,Any)`

**매개변수:** `itemSerial` (Any), `targetSerial` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-C#helper-cf55c9559afdaa21).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](KO-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](KO-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "useitemonmobile": bridge.WaitTargetObject(Arg(1)); bridge.UseObject(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useobject"></a>

[Українська](UO-Commands-30#entry-api-uo-useobject) · [Русский](RU-UO-Commands-31#entry-api-uo-useobject) · [English](EN-UO-Commands-24#entry-api-uo-useobject) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useobject) · [Français](FR-UO-Commands-26#entry-api-uo-useobject) · [Italiano](IT-UO-Commands-25#entry-api-uo-useobject) · [Español](ES-UO-Commands-25#entry-api-uo-useobject) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useobject) · [日本語](JA-UO-Commands-28#entry-api-uo-useobject) · [한국어](KO-UO-Commands-26#entry-api-uo-useobject)

<a name="entry-api-uo-useobject-uouseobject"></a>
## UO.UseObject

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-useobject-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.UseObject(object? objID);
```

serial로 객체의 사용을 요청합니다. 브리지 통화 GameActions.DoubleClick; type 항목이 검색되지 않습니다.

<a name="entry-api-uo-useobject-매개변수"></a>
### 매개변수

- `objID` — 직렬/ID 개체: int, 숫자/16진수 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.

<a name="entry-api-uo-useobject-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-useobject-동작"></a>
### 동작

- GetObject는 별칭을 허용합니다. 알 수 없는 이름은 -1를 제공합니다. 호출 후 런타임은 TicksUse를 UO.Timer 값으로 업데이트합니다. 서버의 확인이 아닌 요청의 순간입니다.
- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

<a name="entry-api-uo-useobject-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-useobject-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.UseObject");
UO.UseObject(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-useobject-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- serial로 객체의 사용을 요청합니다. 브리지 통화 GameActions.DoubleClick; type 항목이 검색되지 않습니다.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UseObject(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useobject-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- GetObject는 별칭을 허용합니다. 알 수 없는 이름은 -1를 제공합니다. 호출 후 런타임은 TicksUse를 UO.Timer 값으로 업데이트합니다. 서버의 확인이 아닌 요청의 순간입니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UseObject(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useobject-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.UseObject(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useobject-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-useobject-uouseobjectobjid--uouseobjectany"></a>
#### `UO.UseObject(objID)` — `UO.UseObject(Any)`

**매개변수:** `objID` (Any/Integer/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-6#helper-6bae7e7fb796a47e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](KO-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "useobject": bridge.UseObject(Arg(0)); return InjectionValue.Unit;
```

<a name="entry-api-uo-useobject-uouseobjectobjid--uouseobjectinteger"></a>
#### `UO.UseObject(objID)` — `UO.UseObject(Integer)`

**매개변수:** `objID` (Any/Integer/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](KO-Runtime-Helpers-9#helper-90cb4c05306cf655).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](KO-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](KO-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void UseObject(int id)

        {

            bridge.UseObject(id);

            ticksUse = Timer();

        }
```

<a name="entry-api-uo-useobject-uouseobjectobjid--uouseobjectstring"></a>
#### `UO.UseObject(objID)` — `UO.UseObject(String)`

**매개변수:** `objID` (Any/Integer/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](KO-Runtime-Helpers-6#helper-61f77dc98822ac2d).
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](KO-Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void UseObject(string id) => UseObject(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useotherpaperdollscroll"></a>

[Українська](UO-Commands-30#entry-api-uo-useotherpaperdollscroll) · [Русский](RU-UO-Commands-31#entry-api-uo-useotherpaperdollscroll) · [English](EN-UO-Commands-24#entry-api-uo-useotherpaperdollscroll) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useotherpaperdollscroll) · [Français](FR-UO-Commands-26#entry-api-uo-useotherpaperdollscroll) · [Italiano](IT-UO-Commands-25#entry-api-uo-useotherpaperdollscroll) · [Español](ES-UO-Commands-25#entry-api-uo-useotherpaperdollscroll) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useotherpaperdollscroll) · [日本語](JA-UO-Commands-28#entry-api-uo-useotherpaperdollscroll) · [한국어](KO-UO-Commands-26#entry-api-uo-useotherpaperdollscroll)

<a name="entry-api-uo-useotherpaperdollscroll-uouseotherpaperdollscroll"></a>
## UO.UseOtherPaperdollScroll

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-useotherpaperdollscroll-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.UseOtherPaperdollScroll(object? objID);
```

브리지를 통해 지정된 serial을 사용합니다.UseObject, 일반적으로 캐릭터의 종이인형을 엽니다.

<a name="entry-api-uo-useotherpaperdollscroll-매개변수"></a>
### 매개변수

- `objID` — 직렬/ID 개체: int, 숫자/16진수 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.

<a name="entry-api-uo-useotherpaperdollscroll-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-useotherpaperdollscroll-동작"></a>
### 동작

- ObjID는 ID 스크롤 버튼이 아닌 문자를 나타냅니다. 호출은 종이인형 구조를 읽지 않으며 그것이 열릴 때까지 기다리지 않습니다.
- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

<a name="entry-api-uo-useotherpaperdollscroll-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-useotherpaperdollscroll-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.UseOtherPaperdollScroll");
UO.UseOtherPaperdollScroll(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-useotherpaperdollscroll-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 브리지를 통해 지정된 serial을 사용합니다.UseObject, 일반적으로 캐릭터의 종이인형을 엽니다.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UseOtherPaperdollScroll(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useotherpaperdollscroll-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ObjID는 ID 스크롤 버튼이 아닌 문자를 나타냅니다. 호출은 종이인형 구조를 읽지 않으며 그것이 열릴 때까지 기다리지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UseOtherPaperdollScroll(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useotherpaperdollscroll-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.UseOtherPaperdollScroll(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useotherpaperdollscroll-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-useotherpaperdollscroll-uouseotherpaperdollscrollobjid--uouseotherpaperdollscrollany"></a>
#### `UO.UseOtherPaperdollScroll(objID)` — `UO.UseOtherPaperdollScroll(Any)`

**매개변수:** `objID` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-E#helper-e26a29101106942c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](KO-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "useotherpaperdollscroll": bridge.UseObject(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useprimaryability"></a>

[Українська](UO-Commands-30#entry-api-uo-useprimaryability) · [Русский](RU-UO-Commands-31#entry-api-uo-useprimaryability) · [English](EN-UO-Commands-24#entry-api-uo-useprimaryability) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useprimaryability) · [Français](FR-UO-Commands-26#entry-api-uo-useprimaryability) · [Italiano](IT-UO-Commands-25#entry-api-uo-useprimaryability) · [Español](ES-UO-Commands-25#entry-api-uo-useprimaryability) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useprimaryability) · [日本語](JA-UO-Commands-28#entry-api-uo-useprimaryability) · [한국어](KO-UO-Commands-26#entry-api-uo-useprimaryability)

<a name="entry-api-uo-useprimaryability-uouseprimaryability"></a>
## UO.UsePrimaryAbility

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-useprimaryability-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.UsePrimaryAbility();
```

무기의 주요 능력을 소환합니다.

<a name="entry-api-uo-useprimaryability-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-useprimaryability-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-useprimaryability-동작"></a>
### 동작

- UsePrimaryAbility는 Invoke를 통해 GameActions.UsePrimaryAbility(_world)를 전송합니다. 반환된 수락 표시가 없습니다. 활성 능력은 별도로 확인됩니다.
- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.
- GameActions는 능력 선택 비트 0x80를 토글합니다. 이미 선택된 능력은 ID 0를 보내고 선택을 취소합니다. 그렇지 않으면 두 선택 비트가 모두 지워지고 선택된 ID가 전송된 다음 해당 비트가 로컬로 설정됩니다. 따라서 다시 호출하면 능력이 꺼질 수 있습니다. 로컬 변경이 성공적인 적중이나 서버 확인을 의미하지는 않습니다.

<a name="entry-api-uo-useprimaryability-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-useprimaryability-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.UsePrimaryAbility");
UO.UsePrimaryAbility();
```

<a name="entry-api-uo-useprimaryability-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 무기의 주요 능력을 소환합니다.

```csharp
UO.UsePrimaryAbility();
```

<a name="entry-api-uo-useprimaryability-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- UsePrimaryAbility는 Invoke를 통해 GameActions.UsePrimaryAbility(_world)를 전송합니다. 반환된 수락 표시가 없습니다. 활성 능력은 별도로 확인됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.GetWeaponAbilities());
    UO.UsePrimaryAbility();
    return null;
}
```

<a name="entry-api-uo-useprimaryability-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.UsePrimaryAbility();
        UO.Print(UO.GetActiveAbility());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useprimaryability-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-useprimaryability-uouseprimaryability--uouseprimaryability"></a>
#### `UO.UsePrimaryAbility()` — `UO.UsePrimaryAbility()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-4#helper-47b70857e0a94d46).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UsePrimaryAbility`](KO-Runtime-Helpers-3#helper-300738f8b2e1d3f3): `bridge.UsePrimaryAbility()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "useprimaryability": bridge.UsePrimaryAbility(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useproxy"></a>

[Українська](UO-Commands-30#entry-api-uo-useproxy) · [Русский](RU-UO-Commands-31#entry-api-uo-useproxy) · [English](EN-UO-Commands-24#entry-api-uo-useproxy) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useproxy) · [Français](FR-UO-Commands-26#entry-api-uo-useproxy) · [Italiano](IT-UO-Commands-25#entry-api-uo-useproxy) · [Español](ES-UO-Commands-25#entry-api-uo-useproxy) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useproxy) · [日本語](JA-UO-Commands-28#entry-api-uo-useproxy) · [한국어](KO-UO-Commands-26#entry-api-uo-useproxy)

<a name="entry-api-uo-useproxy-uouseproxy"></a>
## UO.UseProxy

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-useproxy-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.UseProxy();
```

이 세션이 프록시를 통해 연결되도록 구성되었는지 확인합니다.

<a name="entry-api-uo-useproxy-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-useproxy-반환값"></a>
### 반환값

프록시가 구성된 경우 int 1 (true), 그렇지 않은 경우 0 (false). C#에서 (결과 != 0) 또는 if (결과 == 1)를 확인하세요. 결과는 int 유형이므로 if (결과) 및 true와의 비교는 허용되지 않습니다. 장치는 프록시 가용성이나 성공적인 승인을 확인하지 않습니다.

<a name="entry-api-uo-useproxy-동작"></a>
### 동작

- 매개변수가 없습니다. 연결 없이도 이 세션 소유자의 설정을 읽습니다. 프록시를 활성화 또는 비활성화하지 않으며, 프록시에 액세스하지 않으며, 다시 연결하거나 비밀번호를 공개하지 않습니다. 관리되는 프록시가 없는 일반 전체는 직접 연결 값을 반환합니다. 연결 변경 사항을 적용하려면 프로필을 변경하고 해당 세션을 다시 시작하세요. 프로필은 로그인과 게임 연결에 모두 사용됩니다.

<a name="entry-api-uo-useproxy-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-useproxy-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.UseProxy();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-useproxy-1-uouseproxy---1---직접-스크립트"></a>
#### 1. UO.UseProxy - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- Main은 현재 설정을 반환합니다. Proxy.example.invalid:1080의 경우 주소는 "proxy.example.invalid"이고 포트는 1080, UseProxy == 1입니다. 직접 연결의 경우 각각 "", 0, 0입니다. 예제 도메인은 작동 중인 프록시가 아닌 스텁입니다.

```csharp
return UO.UseProxy();
```

<a name="entry-api-uo-useproxy-2-uouseproxy--2--스크립트-기능"></a>
#### 2. UO.UseProxy — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- RouteLabel는 구성된 경로의 서명(주소:포트 또는 직접 연결을 위한 "직접")을 구축합니다. 로그인 및 비밀번호를 읽을 수 없습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    return RouteLabel();
    return null;
}

dynamic RouteLabel()
{
    if (Truth(UO.UseProxy()))
    {
        return UO.ProxyIP() + ":" + Convert.ToString(UO.ProxyPort());
    }

    return "direct";
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useproxy-3-uouseproxy---3---시나리오-수업"></a>
#### 3. UO.UseProxy - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- RequireRoute는 주소="proxy.example.invalid", 포트=1080를 수신합니다. UO.Connect까지 세 가지 설정을 모두 확인합니다. 불일치는 연결 없이 0를 제공합니다. 매치에서 연결을 요청하고 1를 제공합니다. 이는 요청이지 게임 진입 확인이 아닙니다. 두 플러그를 모두 교체하십시오. UO.Connected 따로 확인하세요.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        return RequireRoute("proxy.example.invalid", 1080);
        return null;
    }

    dynamic RequireRoute(dynamic address, dynamic port)
    {
        if (!(Truth(UO.UseProxy())))
        {
            return 0;
        }

        if (Truth(UO.ProxyIP() != address) || Truth(UO.ProxyPort() != port))
        {
            return 0;
        }

        UO.Connect();
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useproxy-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-useproxy-uouseproxy--uouseproxy"></a>
#### `UO.UseProxy()` — `UO.UseProxy()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-D#helper-d6e629239f63f115).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "useproxy": return new InjectionValue((bridge as IProxyMetadataBridge)?.UsesProxy == true ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-userec"></a>

[Українська](UO-Commands-31#entry-api-uo-userec) · [Русский](RU-UO-Commands-31#entry-api-uo-userec) · [English](EN-UO-Commands-24#entry-api-uo-userec) · [Deutsch](DE-UO-Commands-25#entry-api-uo-userec) · [Français](FR-UO-Commands-26#entry-api-uo-userec) · [Italiano](IT-UO-Commands-25#entry-api-uo-userec) · [Español](ES-UO-Commands-25#entry-api-uo-userec) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-userec) · [日本語](JA-UO-Commands-28#entry-api-uo-userec) · [한국어](KO-UO-Commands-26#entry-api-uo-userec)

<a name="entry-api-uo-userec-uouserec"></a>
## UO.UseRec

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-userec-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.UseRec();
```

저장된 레거시 명령 UO을 반복합니다.

<a name="entry-api-uo-userec-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-userec-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-userec-동작"></a>
### 동작

- TryDeserializeRecordedLegacyAction는 YOKOREC1 접두사와 입력된 인수를 확인합니다. 항목 없음/잘못된 항목 - 로컬 메시지, 작업 없음. 유효한 항목은 저장된 이름과 인수를 사용하여 ExecuteLegacyManualAlias을 호출합니다.
- replayingLegacyAction 플래그는 재생 자체가 작성되지 않도록 보호하고 오류가 발생하더라도 `finally`가 지워집니다. 반복 후에도 항목이 삭제되지 않습니다. UseRec를 다시 호출할 수 있습니다. 이름/serial은 저장된 유형과 현재 세계에 따라 결정됩니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.
- 항목은 int, double, string, recursive Array 및 void 인수 유형을 유지합니다. 다른 개체는 텍스트 ToString로 작성됩니다. 반복해도 라이브 개체/핸들이 복원되지 않습니다.
- RecordedAction는 프로필의 일반적인 상태이고, recordNextLegacyAction/replayingLegacyAction는 이 InjectionApiUO의 비공개 필드입니다. 이 인스턴스만 다음 레거시 호출을 녹음합니다. 다른 스크립트는 공유 쓰기를 지우거나 다시 실행할 수 있지만 해당 인스턴스의 쓰기 대기 플래그를 사용하지 않습니다.

<a name="entry-api-uo-userec-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-userec-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.UseRec");
UO.UseRec();
```

<a name="entry-api-uo-userec-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 저장된 레거시 명령 UO을 반복합니다.

```csharp
UO.SetRec();
UO.Light(15);
UO.UseRec();
```

<a name="entry-api-uo-userec-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- TryDeserializeRecordedLegacyAction는 YOKOREC1 접두사와 입력된 인수를 확인합니다. 항목 없음/잘못된 항목 - 로컬 메시지, 작업 없음. 유효한 항목은 저장된 이름과 인수를 사용하여 ExecuteLegacyManualAlias을 호출합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.Wait(250);
    UO.UseRec();
    return null;
}
```

<a name="entry-api-uo-userec-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- replayingLegacyAction 플래그는 재생 자체가 작성되지 않도록 보호하고 오류가 발생하더라도 `finally`가 지워집니다. 반복 후에도 항목이 삭제되지 않습니다. UseRec를 다시 호출할 수 있습니다. 이름/serial은 저장된 유형과 현재 세계에 따라 결정됩니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.SetRec();
        UO.Light(15);
        UO.UseRec();
        UO.Wait(250);
        UO.UseRec();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-userec-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-userec-uouserec--uouserec"></a>
#### `UO.UseRec()` — `UO.UseRec()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-A#helper-a8f7074a0b563cc9).
- [`InjectionScript.Runtime.InjectionApiUO.TryDeserializeRecordedLegacyAction`](KO-Runtime-Helpers-7#helper-7815ddb7b91c6fe1): `TryDeserializeRecordedLegacyAction(state.RecordedAction, out string recordedName, out InjectionValue[] recordedArguments)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UseRec: no recorded UO action is available. Call UO.SetRec() before the action to record.")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-E#helper-e61e45c2b595e6b9): `ExecuteLegacyManualAlias(recordedName, recordedArguments)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "userec":

                    if (!TryDeserializeRecordedLegacyAction(state.RecordedAction, out string recordedName, out InjectionValue[] recordedArguments))

                    {

                        if (bridge != null) SystemMessage("UseRec: no recorded UO action is available. Call UO.SetRec() before the action to record.");

                        break;

                    }

                    replayingLegacyAction = true;

                    try

                    {

                        ExecuteLegacyManualAlias(recordedName, recordedArguments);

                    }

                    finally

                    {

                        replayingLegacyAction = false;

                    }

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-usesecondaryability"></a>

[Українська](UO-Commands-31#entry-api-uo-usesecondaryability) · [Русский](RU-UO-Commands-31#entry-api-uo-usesecondaryability) · [English](EN-UO-Commands-24#entry-api-uo-usesecondaryability) · [Deutsch](DE-UO-Commands-25#entry-api-uo-usesecondaryability) · [Français](FR-UO-Commands-26#entry-api-uo-usesecondaryability) · [Italiano](IT-UO-Commands-25#entry-api-uo-usesecondaryability) · [Español](ES-UO-Commands-25#entry-api-uo-usesecondaryability) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-usesecondaryability) · [日本語](JA-UO-Commands-28#entry-api-uo-usesecondaryability) · [한국어](KO-UO-Commands-26#entry-api-uo-usesecondaryability)

<a name="entry-api-uo-usesecondaryability-uousesecondaryability"></a>
## UO.UseSecondaryAbility

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-usesecondaryability-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.UseSecondaryAbility();
```

추가 무기 능력을 소환합니다.

<a name="entry-api-uo-usesecondaryability-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-usesecondaryability-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-usesecondaryability-동작"></a>
### 동작

- UseSecondaryAbility는 Invoke를 통해 GameActions.UseSecondaryAbility(_world)를 전송합니다. 반환된 수락 표시가 없습니다. 활성 능력은 별도로 확인됩니다.
- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.
- GameActions는 능력 선택 비트 0x80를 토글합니다. 이미 선택된 능력은 ID 0를 보내고 선택을 취소합니다. 그렇지 않으면 두 선택 비트가 모두 지워지고 선택된 ID가 전송된 다음 해당 비트가 로컬로 설정됩니다. 따라서 다시 호출하면 능력이 꺼질 수 있습니다. 로컬 변경이 성공적인 적중이나 서버 확인을 의미하지는 않습니다.

<a name="entry-api-uo-usesecondaryability-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-usesecondaryability-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.UseSecondaryAbility");
UO.UseSecondaryAbility();
```

<a name="entry-api-uo-usesecondaryability-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 추가 무기 능력을 소환합니다.

```csharp
UO.UseSecondaryAbility();
```

<a name="entry-api-uo-usesecondaryability-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- UseSecondaryAbility는 Invoke를 통해 GameActions.UseSecondaryAbility(_world)를 전송합니다. 반환된 수락 표시가 없습니다. 활성 능력은 별도로 확인됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.GetWeaponAbilities());
    UO.UseSecondaryAbility();
    return null;
}
```

<a name="entry-api-uo-usesecondaryability-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.UseSecondaryAbility();
        UO.Print(UO.GetActiveAbility());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-usesecondaryability-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-usesecondaryability-uousesecondaryability--uousesecondaryability"></a>
#### `UO.UseSecondaryAbility()` — `UO.UseSecondaryAbility()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-6#helper-6861951d616d7bd1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseSecondaryAbility`](KO-Runtime-Helpers-4#helper-4686b5dd3eb62057): `bridge.UseSecondaryAbility()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "usesecondaryability": bridge.UseSecondaryAbility(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useselfpaperdollscroll"></a>

[Українська](UO-Commands-31#entry-api-uo-useselfpaperdollscroll) · [Русский](RU-UO-Commands-31#entry-api-uo-useselfpaperdollscroll) · [English](EN-UO-Commands-24#entry-api-uo-useselfpaperdollscroll) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useselfpaperdollscroll) · [Français](FR-UO-Commands-26#entry-api-uo-useselfpaperdollscroll) · [Italiano](IT-UO-Commands-25#entry-api-uo-useselfpaperdollscroll) · [Español](ES-UO-Commands-25#entry-api-uo-useselfpaperdollscroll) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useselfpaperdollscroll) · [日本語](JA-UO-Commands-28#entry-api-uo-useselfpaperdollscroll) · [한국어](KO-UO-Commands-26#entry-api-uo-useselfpaperdollscroll)

<a name="entry-api-uo-useselfpaperdollscroll-uouseselfpaperdollscroll"></a>
## UO.UseSelfPaperdollScroll

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-useselfpaperdollscroll-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.UseSelfPaperdollScroll();
```

현재 캐릭터를 사용하며 일반적으로 종이인형을 엽니다.

<a name="entry-api-uo-useselfpaperdollscroll-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-useselfpaperdollscroll-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-useselfpaperdollscroll-동작"></a>
### 동작

- ExecuteClientApiCompatibility는 브리지.UseObject(브리지.Self)을 호출합니다. 종이인형 요소를 별도로 읽거나 클릭하지 않습니다. 이는 self에 대한 일반적인 요청 UseObject입니다.
- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

<a name="entry-api-uo-useselfpaperdollscroll-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-useselfpaperdollscroll-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.UseSelfPaperdollScroll");
UO.UseSelfPaperdollScroll();
```

<a name="entry-api-uo-useselfpaperdollscroll-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 캐릭터를 사용하며 일반적으로 종이인형을 엽니다.

```csharp
UO.UseSelfPaperdollScroll();
```

<a name="entry-api-uo-useselfpaperdollscroll-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteClientApiCompatibility는 브리지.UseObject(브리지.Self)을 호출합니다. 종이인형 요소를 별도로 읽거나 클릭하지 않습니다. 이는 self에 대한 일반적인 요청 UseObject입니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Self() != 0))
    {
        UO.UseSelfPaperdollScroll();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useselfpaperdollscroll-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.UseSelfPaperdollScroll();
        UO.Wait(500);
        UO.Print(UO.Name());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useselfpaperdollscroll-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-useselfpaperdollscroll-uouseselfpaperdollscroll--uouseselfpaperdollscroll"></a>
#### `UO.UseSelfPaperdollScroll()` — `UO.UseSelfPaperdollScroll()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-2#helper-2ac8d003e9261d3a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](KO-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "useselfpaperdollscroll": bridge.UseObject(bridge.Self); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useskill"></a>

[Українська](UO-Commands-31#entry-api-uo-useskill) · [Русский](RU-UO-Commands-31#entry-api-uo-useskill) · [English](EN-UO-Commands-24#entry-api-uo-useskill) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useskill) · [Français](FR-UO-Commands-26#entry-api-uo-useskill) · [Italiano](IT-UO-Commands-25#entry-api-uo-useskill) · [Español](ES-UO-Commands-25#entry-api-uo-useskill) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useskill) · [日本語](JA-UO-Commands-28#entry-api-uo-useskill) · [한국어](KO-UO-Commands-26#entry-api-uo-useskill)

<a name="entry-api-uo-useskill-uouseskill"></a>
## UO.UseSkill

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-useskill-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.UseSkill(object? skillName);
```

서버에 이름으로 스킬을 사용하도록 요청합니다. 정확히 하나의 매개변수: skillName. UO.UseSkill("Hiding")는 자신의 캐릭터를 숨기려고 합니다. 스킬에 타겟이 필요한 경우 게임 조준경으로 선택하거나 별도의 명령 WaitTargetObject로 미리 선택하세요.

<a name="entry-api-uo-useskill-매개변수"></a>
### 매개변수

- `skillName` - 필수 문자열 - "Hiding", "Anatomy" 또는 "Meditation"과 같은 스킬의 정확한 영어 이름입니다. 대소문자는 중요하지 않습니다. 공백과 밑줄은 자동으로 수정되지 않습니다. 스킬번호, serial, self, 거리, 악명, maxZ 및 대기는 여기에 전송되지 않습니다. [모든 이름](KO-Skill-Catalog).

<a name="entry-api-uo-useskill-반환값"></a>
### 반환값

int: 1/true — 클라이언트가 요청을 수락했습니다. 0/false - 이름을 알 수 없거나 로컬 오류가 발생했습니다. 이것은 스킬 성공, 스킬 성장, 스텔스의 징후가 아닙니다. 은밀하게 읽으려면 Hidden()를 읽어보세요. if UO.UseSkill("Hiding") { ... }라고 쓰거나 1/true와 비교할 수 있습니다. 누락되거나 추가된 인수는 호출 오류입니다.

<a name="entry-api-uo-useskill-동작"></a>
### 동작

- 단일 형식: UO.UseSkill(skillName). 두 번째 또는 후속 매개변수는 없습니다. 검색, 대상 및 대기는 다른 명령으로 수행됩니다.
- 숨기기와 명상에는 다른 개체를 선택할 필요가 없습니다. 그들을 위해 WaitTargetObject를 준비하지 마십시오. 남은 폭발은 다음 외부인의 시야에 반응할 수 있습니다.
- 해부학은 범위를 사용합니다. UseSkill("Anatomy")를 호출하고 마우스로 캐릭터를 선택합니다. 자동으로 응답하려면 먼저 WaitTargetObject를 실행한 다음 UseSkill를 실행하세요. 이렇게 하면 서버의 빠른 응답을 놓치지 않을 수 있습니다.
- UseSkill는 대상 대기열을 생성하거나 지우지 않습니다. 응답을 준비했다면 실패/시간 초과 시 CancelWaitTarget를 지우세요. 동시에 다른 관찰 시나리오를 실행하지 마십시오.
- 중독, 도발 등 다단계 스킬은 별도의 추가 타겟/도구 처리가 필요합니다. 미리 선택된 하나의 개체는 어떤 스킬도 완료하지 않습니다.
- 사전에 나온 이름은 도구 없이 사용하는 것을 보장하지 않습니다. 채굴에는 도구가 필요합니다. 주문은 Cast에 의해 시전됩니다. 규칙과 성공은 서버에 의해 결정됩니다.
- 수락된 요청이 TicksSkill를 업데이트합니다. 팀은 스텔스, 효과, 스킬 증가 또는 대기열 소비를 기대하지 않습니다.

<a name="entry-api-uo-useskill-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-useskill-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.UseSkill("Hiding");
UO.Print("UseSkill: " + Convert.ToString(result));
```

<a name="entry-api-uo-useskill-1-숨기기를-통해-숨기기---직접-스크립트"></a>
#### 1. 숨기기를 통해 숨기기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 숨는 것이 유일한 주장입니다. UO.Wait(1000) 응답할 시간을 줍니다. Hidden는 수신된 플래그를 읽습니다. UseSkill에서 1로 돌아왔다고 해서 탈출했다는 의미는 아닙니다.

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(UO.Hidden()))
{
    return null;
}
if (!(Truth(UO.UseSkill("Hiding"))))
{
    UO.Print("Hiding request rejected");
    return null;
}
await Delay(1000);
if (Truth(UO.Hidden()))
{
    UO.Print("Character is hidden");
}
else
{
    UO.Print("Not hidden yet; check the game journal");
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useskill-2-별도로-준비된-타겟을-이용한-해부학---스크립트-기능"></a>
#### 2. 별도로 준비된 타겟을 이용한 해부학 - 스크립트 기능

**매개변수와 실행 흐름:**

- 해부학이 유일한 매개변수입니다 UseSkill; mobile는 WaitTargetObject을 의미합니다. ASC는 16진수 문자열 GetSerial을 범위 확인을 위한 숫자로 변환합니다. 1500 — 예시에서는 대기 시간이 밀리초입니다. 마지막으로 남은 대기열을 지웁니다. 게임에서 해부학 결과를 확인하세요.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var mobile = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(mobile <= 0) || Truth(mobile >= 0x40000000) || !(Truth(UO.Exists(mobile))))
    {
        return null;
    }

    UO.CancelWaitTarget();
    try
    {
        UO.WaitTargetObject(mobile);
        if (Truth(UO.UseSkill("Anatomy")))
        {
            await Delay(1500);
        }
    }
    finally
    {
        UO.CancelWaitTarget();
    }

    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useskill-3-명상과-마나-관찰---스크립트-수업"></a>
#### 3. 명상과 마나 관찰 - 스크립트 수업

**매개변수와 실행 흐름:**

- 명상은 목적 없이 호출됩니다. 이전 마나를 저장하기 전, 2000가 관찰 기간입니다. 마나 증가에는 다른 이유가 있을 수 있습니다. 이것은 명상의 증거도 아니고 회복 속도가 고정되어 있다는 약속도 아닙니다.

<a name="entry-api-uo-useskill-기술"></a>
### 기술

[스킬](KO-Skill-Catalog)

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
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return null;
        }

        var before = UO.Mana();
        if (!(Truth(UO.UseSkill("Meditation"))))
        {
            UO.Print("Meditation request rejected");
            return null;
        }

        await Delay(2000);
        if (Truth(UO.Mana() > before))
        {
            UO.Print("Mana increased");
        }
        else
        {
            UO.Print("No mana increase observed yet");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useskill-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-useskill-uouseskillskillname--uouseskillstring"></a>
#### `UO.UseSkill(skillName)` — `UO.UseSkill(String)`

**매개변수:** `skillName` (String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.UseSkill`](KO-Runtime-Helpers-3#helper-3ebd18055033b48c).
- [`InjectionScript.Runtime.InjectionApiUO.UseSkillCore`](KO-Runtime-Helpers-F#helper-fdd3c128357cc5f2): `UseSkillCore(skillName)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int UseSkill(string skillName)

        {

            return UseSkillCore(skillName) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-usetype"></a>

[Українська](UO-Commands-31#entry-api-uo-usetype) · [Русский](RU-UO-Commands-31#entry-api-uo-usetype) · [English](EN-UO-Commands-24#entry-api-uo-usetype) · [Deutsch](DE-UO-Commands-25#entry-api-uo-usetype) · [Français](FR-UO-Commands-26#entry-api-uo-usetype) · [Italiano](IT-UO-Commands-25#entry-api-uo-usetype) · [Español](ES-UO-Commands-25#entry-api-uo-usetype) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-usetype) · [日本語](JA-UO-Commands-28#entry-api-uo-usetype) · [한국어](KO-UO-Commands-26#entry-api-uo-usetype)

<a name="entry-api-uo-usetype-uousetype"></a>
## UO.UseType

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-usetype-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.UseType(object? @type);
int UO.UseType(object? @type, object? color);
int UO.UseType(object? @type, object? color, object? container);
int UO.UseType(object? @type, object? color, object? container, object? distance);
int UO.UseType(object? @type, object? color, object? container, object? distance, object? nearest);
int UO.UseType(object? @type, object? color, object? container, object? distance, object? nearest, object? maxZ);
```

원하는 graphic/type 중 하나의 항목을 찾아 적용합니다. 예를 들어, 배낭에서 물약을 마시거나, 근처에 있는 배낭을 열거나, 선택한 상자의 아이템을 사용합니다. 이 명령은 캐릭터를 검색하거나 이동하지 않습니다. 항목에 범위가 필요한 경우 대상을 별도로 준비해야 합니다.

<a name="entry-api-uo-usetype-매개변수"></a>
### 매개변수

- `type` — 항목의 그래픽: 숫자 또는 16진수 문자열; 예를 들어, 0x0F0C는 치유 물약의 일종이고, 0x0E75는 배낭입니다. serial 또는 body 문자가 아닙니다. 음수 또는 0xFFFF는 모든 type을 허용합니다. 의미 있는 행동을 위해서는 정확한 graphic가 더 좋습니다.
- `color` — 항목의 색상, 기본값 - 1 (모든 것). 음수 또는 0xFFFF는 필터를 제거합니다. 0는 도색되지 않은 항목을 선택합니다. 악명도 아니고 텍스트의 색상도 아닙니다.
- `container` — 기본값 -1: 배낭과 적재된 하위 컨테이너. "my"도 같은 의미입니다. "backpack" 또는 컨테이너의 명시적인 serial는 재귀 순회 루트를 지정합니다. ground/"ground"/UO.Ground(), 숫자 0/1는 세계의 객체만을 나타냅니다. Self은 backpack의 동의어가 아닙니다. 명시적인 배낭을 사용하십시오. 알 수 없거나 null 개체 별칭은 배낭으로 해결될 수 있습니다. 먼저 Exists를 사용하여 전송된 컨테이너를 확인하세요.
- `distance` — 경로 길이가 아닌 최대 기하학적 X/Y 범위입니다. 기본 또는 음수 인수는 FindDistance입니다. 0는 동일한 셀을 의미합니다. 컨테이너에 담긴 품목의 경우 클라이언트는 소유자와의 거리를 고려합니다.
- `nearest` — 기본값 true: 가장 가까운 것을 선택하고 동일할 경우 더 작은 것 serial를 선택합니다. false: 정렬 없이 순회에서 처음 발견되었습니다. 항목 수나 실행 모드가 아닙니다.
- `maxZ` — 캐릭터와의 세계 높이 Z의 최대 절대 차이입니다. 기본 또는 음수 인수는 FindVertical입니다. 0에는 동일한 Z이 필요합니다. 가방에 들어 있는 아이템의 경우, 바닥에 있는 외부 용기의 높이 또는 소유자 캐릭터가 사용됩니다. 내부 검프 좌표는 월드 좌표로 간주되지 않습니다. 이는 보행 가능성이나 시선 확인이 아닌 높이 필터입니다.

<a name="entry-api-uo-usetype-반환값"></a>
### 반환값

int - UseObject가 호출되는 항목의 serial 0 일치하는 항목이 없는 경우. ReturnKind object에 등록해도 되나요? 실제로 숫자를 반환합니다. 이는 true/false 또는 서버의 사용 확인이 아닙니다. Used == true 대신 사용됨 != 0를 확인하세요. 효과가 성공하려면 상태, 내용, 로그에 대한 별도의 확인이 필요합니다.

<a name="entry-api-uo-usetype-동작"></a>
### 동작

- 1에서 6 인수. 범위를 설정하려면 색상과 컨테이너도 지정하세요. maxZ를 지정하려면 6개 위치를 모두 완료하세요. 배열 type, 마스크 | 이 명령에서는 추가 목표를 허용하지 않습니다.
- int/string를 사용하는 일반 양식과 확장 양식은 CompactUseType를 사용합니다: 항목만, Ignore, 거리 및 높이; 컨테이너는 이미 로드된 콘텐츠를 반복적으로 탐색합니다. 로딩 컨테이너는 자동으로 열리지 않습니다. FindItem/FindCount/GetFoundItems는 이 분기에서 업데이트되지 않습니다.
- 공유 소유자 및 컨테이너의 높이는 각 스택에 대한 순회 반복을 피하기 위해 호출당 한 번 계산됩니다. 원형 또는 지나치게 깊은 컨테이너 체인(루트가 없는 128 링크)은 높이 일치로 사용되지 않습니다.
- 2개의 object?의 공통 호환 등록을 유지했습니다. 통화를 브리지로 라우팅합니다.UseType 배낭 위에서 FindType를 사용하여 찾기*를 업데이트하고 첫 번째 결과를 선택합니다. 예측 가능한 압축 형식을 위해서는 부적절한 값 유형의 암시적 변환보다는 int/string를 사용하세요.
- UseObject는 시전 동작을 보내지만 명령은 대상, 치유, 음주, 창 열기, 서버 장애를 기다리지 않습니다. 검색 범위는 서버에서 허용하는 사용 범위를 확장하지 않습니다.
- 일치하는 항목이 없으면 압축 형식은 메시지를 인쇄하고 0를 반환합니다. 문자/연결이 없는 경우 결과는 행위 권한으로 간주되어서는 안 됩니다. 정확한 ID을 위해서는 [UO.UseObject](KO-UO-Commands-26#entry-api-uo-useobject)를 사용하세요.

<a name="entry-api-uo-usetype-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-usetype-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.UseType(0x0F0C);
UO.Print("UseType: " + Convert.ToString(result));
```

<a name="entry-api-uo-usetype-1-배낭에서-치유-물약-적용---직접-스크립트"></a>
#### 1. 배낭에서 치유 물약 적용 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0x0F0C는 표준 유형의 치유 물약의 예입니다. 서버는 캐릭터 상태, 지연 시간 또는 자체 규칙으로 인해 해당 작업을 거부할 수 있습니다. 색상과 범위는 별도로 지정하지 않으며 기본값이 적용됩니다.

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
{
    return null;
}
var used = UO.UseType(0x0F0C);
if (Truth(used == 0))
{
    UO.Print("No matching healing potion in the loaded backpack");
}
else
{
    UO.Print("Potion use requested; check health and the game message");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-usetype-2-두-셀-내-지상에서-가장-가까운-배낭-열기---스크립트-기능"></a>
#### 2. 두 셀 내 지상에서 가장 가까운 배낭 열기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0x0E75 — 배낭의 type, -1 — 모든 hue, ground — 세계의 물체. 2 - 셀 X/Y, true - 가장 가까운, 4 - 차이 Z. 반품 가방 — ID. 콘텐츠에 대한 액세스는 서버에 의해 결정됩니다. 팀은 배낭을 줍지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bag = UO.UseType(0x0E75, -1, "ground", 2, true, 4);
    if (Truth(bag != 0))
    {
        UO.AddObject("nearby_bag", bag);
    }
    else
    {
        UO.Print("No suitable ground backpack within the selected bounds");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-usetype-3-미리-선택된-컨테이너의-아이템-사용---시나리오-클래스"></a>
#### 3. 미리 선택된 컨테이너의 아이템 사용 - 시나리오 클래스

**매개변수와 실행 흐름:**

- itemType — graphic 사물, 소스 — 별도의 serial 컨테이너. 도우미는 UseType와 동일하게 serial/0를 반환합니다. 발견된 아이템이라도 서버에 의해 다른 사람이나 원격 컨테이너에서 사용되는 것이 금지될 수 있습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var source = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(source == 0) || !(Truth(UO.Exists(source))))
        {
            return null;
        }

        UO.AddObject("supply", source);
        var used = UseFromNamedSupply(0x0F0C);
        if (Truth(used == 0))
        {
            UO.Print("Supply item was not found with these filters");
        }

        return null;
    }

    dynamic UseFromNamedSupply(dynamic itemType)
    {
        var source = Asc(UO.GetSerial("supply"), 0);
        if (Truth(source == 0) || !(Truth(UO.Exists(source))))
        {
            return 0;
        }

        return UO.UseType(itemType, 0, source, 2, false, 16);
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-usetype-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-usetype-uousetypetype--uousetypeinteger"></a>
#### `UO.UseType(type)` — `UO.UseType(Integer)`

**매개변수:** `type` (Integer/String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](KO-Runtime-Helpers-D#helper-d554c24c718b2f64).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](KO-Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(type, -1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int UseType(int type) => UseType(type, -1);
```

<a name="entry-api-uo-usetype-uousetypetype--uousetypestring"></a>
#### `UO.UseType(type)` — `UO.UseType(String)`

**매개변수:** `type` (Integer/String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](KO-Runtime-Helpers-C#helper-cad298ba9bb0c0ae).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](KO-Runtime-Helpers-D#helper-d554c24c718b2f64): `UseType(ResolveType(type))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int UseType(string type) => UseType(ResolveType(type));
```

<a name="entry-api-uo-usetype-uousetypetype-color--uousetypeanyany"></a>
#### `UO.UseType(type, color)` — `UO.UseType(Any,Any)`

**매개변수:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**결과:** `int` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-8#helper-810b98a09b752bc9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseType`](KO-Runtime-Helpers-4#helper-4cef1158a04f6ad1): `bridge.UseType(ResolveType(arguments[0]), arguments.Length > 1 ? Arg(1) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "usetype": return new InjectionValue(bridge.UseType(ResolveType(arguments[0]), arguments.Length > 1 ? Arg(1) : -1));
```

<a name="entry-api-uo-usetype-uousetypetype-color--uousetypeintegerinteger"></a>
#### `UO.UseType(type, color)` — `UO.UseType(Integer,Integer)`

**매개변수:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](KO-Runtime-Helpers-6#helper-6a4068436c7d1372).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](KO-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(new[] { new InjectionValue(type), new InjectionValue(color) })`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int UseType(int type, int color) => CompactUseType(new[]

        {

            new InjectionValue(type),

            new InjectionValue(color)

        });
```

<a name="entry-api-uo-usetype-uousetypetype-color--uousetypeintegerstring"></a>
#### `UO.UseType(type, color)` — `UO.UseType(Integer,String)`

**매개변수:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](KO-Runtime-Helpers-F#helper-f2568455b9f36ecf).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](KO-Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(type, NumberConversions.ToInt(color))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(color)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int UseType(int type, string color) => UseType(type, NumberConversions.ToInt(color));
```

<a name="entry-api-uo-usetype-uousetypetype-color--uousetypestringinteger"></a>
#### `UO.UseType(type, color)` — `UO.UseType(String,Integer)`

**매개변수:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](KO-Runtime-Helpers-4#helper-4664712bde2ea54b).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](KO-Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(ResolveType(type), color)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int UseType(string type, int color) => UseType(ResolveType(type), color);
```

<a name="entry-api-uo-usetype-uousetypetype-color--uousetypestringstring"></a>
#### `UO.UseType(type, color)` — `UO.UseType(String,String)`

**매개변수:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](KO-Runtime-Helpers-8#helper-8a0726e6499cc3df).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](KO-Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(ResolveType(type), NumberConversions.ToInt(color))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(color)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int UseType(string type, string color) => UseType(ResolveType(type), NumberConversions.ToInt(color));
```

<a name="entry-api-uo-usetype-uousetypetype-color-container--uousetypeanyanyany"></a>
#### `UO.UseType(type, color, container)` — `UO.UseType(Any,Any,Any)`

**매개변수:** `type` (Any), `color` (Any), `container` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [UseType]`](KO-Runtime-Helpers-E#helper-ebea2d5b757b78bc).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](KO-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<a name="entry-api-uo-usetype-uousetypetype-color-container-distance--uousetypeanyanyanyany"></a>
#### `UO.UseType(type, color, container, distance)` — `UO.UseType(Any,Any,Any,Any)`

**매개변수:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [UseType]`](KO-Runtime-Helpers-E#helper-ebea2d5b757b78bc).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](KO-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<a name="entry-api-uo-usetype-uousetypetype-color-container-distance-nearest--uousetypeanyanyanyanyany"></a>
#### `UO.UseType(type, color, container, distance, nearest)` — `UO.UseType(Any,Any,Any,Any,Any)`

**매개변수:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `nearest` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [UseType]`](KO-Runtime-Helpers-E#helper-ebea2d5b757b78bc).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](KO-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<a name="entry-api-uo-usetype-uousetypetype-color-container-distance-nearest-maxz--uousetypeanyanyanyanyanyany"></a>
#### `UO.UseType(type, color, container, distance, nearest, maxZ)` — `UO.UseType(Any,Any,Any,Any,Any,Any)`

**매개변수:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [UseType]`](KO-Runtime-Helpers-E#helper-ebea2d5b757b78bc).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](KO-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-usevirtue"></a>

[Українська](UO-Commands-31#entry-api-uo-usevirtue) · [Русский](RU-UO-Commands-31#entry-api-uo-usevirtue) · [English](EN-UO-Commands-24#entry-api-uo-usevirtue) · [Deutsch](DE-UO-Commands-25#entry-api-uo-usevirtue) · [Français](FR-UO-Commands-26#entry-api-uo-usevirtue) · [Italiano](IT-UO-Commands-25#entry-api-uo-usevirtue) · [Español](ES-UO-Commands-25#entry-api-uo-usevirtue) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-usevirtue) · [日本語](JA-UO-Commands-28#entry-api-uo-usevirtue) · [한국어](KO-UO-Commands-26#entry-api-uo-usevirtue)

<a name="entry-api-uo-usevirtue-uousevirtue"></a>
## UO.UseVirtue

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-usevirtue-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.UseVirtue(object? virtueName);
```

미덕의 적용을 요청합니다.

<a name="entry-api-uo-usevirtue-매개변수"></a>
### 매개변수

- `virtueName` — 명예/희생/용맹/연민/정직/겸손/정의/영성을 대소문자 구분 없이, 공백을 제거하고, 또는 double-text ID 1..8로 이름을 지정하세요.

<a name="entry-api-uo-usevirtue-반환값"></a>
### 반환값

숫자 플래그 int: 1 - 유효한 ID 1..8가 Send_InvokeVirtueRequest를 통해 전송되었습니다. 0 - 알 수 없는 이름/잘못된 ID. 이는 서버 효과를 확인하는 것이 아닙니다.

<a name="entry-api-uo-usevirtue-동작"></a>
### 동작

- 이름은 ID에 해당합니다: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. 이 함수의 숫자 구문 분석에서는 0x 변환이 아닌 int.TryParse를 사용합니다.
- 팀 자체에서는 후속 목표를 설정하거나 미덕 포인트/가용성을 확인하지 않습니다. 이는 서버에 의해 결정됩니다.

<a name="entry-api-uo-usevirtue-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-usevirtue-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.UseVirtue("Honor");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-usevirtue-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 미덕의 적용을 요청합니다.

```csharp
UO.Print(UO.UseVirtue("Honor"));
```

<a name="entry-api-uo-usevirtue-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이름은 ID에 해당합니다: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. 이 함수의 숫자 구문 분석에서는 0x 변환이 아닌 int.TryParse를 사용합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.UseVirtue("1"));
    return null;
}
```

<a name="entry-api-uo-usevirtue-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 팀 자체에서는 후속 목표를 설정하거나 미덕 포인트/가용성을 확인하지 않습니다. 이는 서버에 의해 결정됩니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var accepted = UO.UseVirtue("Honor");
        if (Truth(accepted))
        {
            UO.Print("Virtue request sent");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-usevirtue-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-usevirtue-uousevirtuevirtuename--uousevirtueany"></a>
#### `UO.UseVirtue(virtueName)` — `UO.UseVirtue(Any)`

**매개변수:** `virtueName` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-4#helper-4b1bdd32ce5382e1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseVirtue`](KO-Runtime-Helpers-F#helper-fc4696da57854248): `bridge.UseVirtue(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "usevirtue": return new InjectionValue(bridge.UseVirtue(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useworldobject"></a>

[Українська](UO-Commands-31#entry-api-uo-useworldobject) · [Русский](RU-UO-Commands-31#entry-api-uo-useworldobject) · [English](EN-UO-Commands-24#entry-api-uo-useworldobject) · [Deutsch](DE-UO-Commands-26#entry-api-uo-useworldobject) · [Français](FR-UO-Commands-26#entry-api-uo-useworldobject) · [Italiano](IT-UO-Commands-25#entry-api-uo-useworldobject) · [Español](ES-UO-Commands-25#entry-api-uo-useworldobject) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useworldobject) · [日本語](JA-UO-Commands-28#entry-api-uo-useworldobject) · [한국어](KO-UO-Commands-26#entry-api-uo-useworldobject)

<a name="entry-api-uo-useworldobject-uouseworldobject"></a>
## UO.UseWorldObject

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-useworldobject-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.UseWorldObject(object? serialOrName);
```

serialOrName부터 GetObject까지 활성화하고 UseObject를 호출합니다. 문자열 이름은 이름 graphic/type이 아닌 개체 별칭입니다.

<a name="entry-api-uo-useworldobject-매개변수"></a>
### 매개변수

- `serialOrName` — 직렬/ID 개체: int, 숫자/16진수 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.

<a name="entry-api-uo-useworldobject-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-useworldobject-동작"></a>
### 동작

- UserObject에 직접 메타데이터에 등록되었습니다. 이는 서버 전체 검색이 아닌 serial의 일반적인 사용입니다.
- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

<a name="entry-api-uo-useworldobject-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-useworldobject-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.UseWorldObject");
UO.UseWorldObject(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-useworldobject-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- serialOrName부터 GetObject까지 활성화하고 UseObject를 호출합니다. 문자열 이름은 이름 graphic/type이 아닌 개체 별칭입니다.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UseWorldObject(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useworldobject-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- UserObject에 직접 메타데이터에 등록되었습니다. 이는 서버 전체 검색이 아닌 serial의 일반적인 사용입니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UseWorldObject(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useworldobject-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.UseWorldObject(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useworldobject-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-useworldobject-uouseworldobjectserialorname--uouseworldobjectany"></a>
#### `UO.UseWorldObject(serialOrName)` — `UO.UseWorldObject(Any)`

**매개변수:** `serialOrName` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.UserObject`](KO-Runtime-Helpers-5#helper-52925042db245568).
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](KO-Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(GetObject(serialOrName))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(serialOrName)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void UserObject(InjectionValue serialOrName)

            => UseObject(GetObject(serialOrName));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-userobject"></a>

[Українська](UO-Commands-31#entry-api-uo-userobject) · [Русский](RU-UO-Commands-31#entry-api-uo-userobject) · [English](EN-UO-Commands-24#entry-api-uo-userobject) · [Deutsch](DE-UO-Commands-26#entry-api-uo-userobject) · [Français](FR-UO-Commands-26#entry-api-uo-userobject) · [Italiano](IT-UO-Commands-25#entry-api-uo-userobject) · [Español](ES-UO-Commands-25#entry-api-uo-userobject) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-userobject) · [日本語](JA-UO-Commands-28#entry-api-uo-userobject) · [한국어](KO-UO-Commands-26#entry-api-uo-userobject)

<a name="entry-api-uo-userobject-uouserobject"></a>
## UO.UserObject

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-userobject-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.UserObject(object? serialOrName);
```

serialOrName부터 GetObject까지 활성화하고 UseObject를 호출합니다. 문자열 이름은 이름 graphic/type이 아닌 개체 별칭입니다.

<a name="entry-api-uo-userobject-매개변수"></a>
### 매개변수

- `serialOrName` — 직렬/ID 개체: int, 숫자/16진수 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.

<a name="entry-api-uo-userobject-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-userobject-동작"></a>
### 동작

- UO.UseWorldObject와 사용 경로가 동일합니다. 이 명령은 사용자 정의 개체를 생성하거나 AddObject 이름을 추가하지 않습니다.
- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

<a name="entry-api-uo-userobject-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-userobject-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.UserObject");
UO.UserObject(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-userobject-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- serialOrName부터 GetObject까지 활성화하고 UseObject를 호출합니다. 문자열 이름은 이름 graphic/type이 아닌 개체 별칭입니다.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UserObject(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-userobject-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- UO.UseWorldObject와 사용 경로가 동일합니다. 이 명령은 사용자 정의 개체를 생성하거나 AddObject 이름을 추가하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UserObject(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-userobject-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.UserObject(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-userobject-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-userobject-uouserobjectserialorname--uouserobjectany"></a>
#### `UO.UserObject(serialOrName)` — `UO.UserObject(Any)`

**매개변수:** `serialOrName` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.UserObject`](KO-Runtime-Helpers-5#helper-52925042db245568).
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](KO-Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(GetObject(serialOrName))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(serialOrName)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void UserObject(InjectionValue serialOrName)

            => UseObject(GetObject(serialOrName));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-userstaticexists"></a>

[Українська](UO-Commands-31#entry-api-uo-userstaticexists) · [Русский](RU-UO-Commands-31#entry-api-uo-userstaticexists) · [English](EN-UO-Commands-24#entry-api-uo-userstaticexists) · [Deutsch](DE-UO-Commands-26#entry-api-uo-userstaticexists) · [Français](FR-UO-Commands-26#entry-api-uo-userstaticexists) · [Italiano](IT-UO-Commands-25#entry-api-uo-userstaticexists) · [Español](ES-UO-Commands-25#entry-api-uo-userstaticexists) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-userstaticexists) · [日本語](JA-UO-Commands-28#entry-api-uo-userstaticexists) · [한국어](KO-UO-Commands-26#entry-api-uo-userstaticexists)

<a name="entry-api-uo-userstaticexists-uouserstaticexists"></a>
## UO.UserStaticExists

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-userstaticexists-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.UserStaticExists(object? id);
```

사용자 정적 레코드에 ID가 있는지 확인합니다.

<a name="entry-api-uo-userstaticexists-매개변수"></a>
### 매개변수

- `id` — int ID AddUserStatic; graphic/type도 아니고 serial도 아닙니다.

<a name="entry-api-uo-userstaticexists-반환값"></a>
### 반환값

숫자 플래그 int: 1 - 키가 있는 상태입니다. UserStatics, 0 - 없음.

<a name="entry-api-uo-userstaticexists-동작"></a>
### 동작

- 런타임 사전에서는 ContainsKey만 확인됩니다. 지도상의 객체 가시성, 교량 객체의 성공적인 생성 및 서버 월드는 확인되지 않습니다.
- 현재 로컬 상태를 읽습니다. 패키지, 대상 또는 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-userstaticexists-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-userstaticexists-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.UserStaticExists(1);
UO.Print("UserStaticExists: " + Convert.ToString(result));
```

<a name="entry-api-uo-userstaticexists-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 사용자 정적 레코드에 ID가 있는지 확인합니다.

```csharp
UO.Print(UO.UserStaticExists(1));
```

<a name="entry-api-uo-userstaticexists-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 런타임 사전에서는 ContainsKey만 확인됩니다. 지도상의 객체 가시성, 교량 객체의 성공적인 생성 및 서버 월드는 확인되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.GetUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-userstaticexists-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 현재 로컬 상태를 읽습니다. 패키지, 대상 또는 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            UO.Print(UO.UserStaticExists(records[0][0]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-userstaticexists-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-userstaticexists-uouserstaticexistsid--uouserstaticexistsany"></a>
#### `UO.UserStaticExists(id)` — `UO.UserStaticExists(Any)`

**매개변수:** `id` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.UserStaticExists`](KO-Runtime-Helpers-E#helper-ea378349ef2393b3).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int UserStaticExists(InjectionValue id)

            => state.UserStatics.ContainsKey(NumberConversions.ToInt(id)) ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-vendormenu"></a>

[Українська](UO-Commands-31#entry-api-uo-vendormenu) · [Русский](RU-UO-Commands-31#entry-api-uo-vendormenu) · [English](EN-UO-Commands-24#entry-api-uo-vendormenu) · [Deutsch](DE-UO-Commands-26#entry-api-uo-vendormenu) · [Français](FR-UO-Commands-26#entry-api-uo-vendormenu) · [Italiano](IT-UO-Commands-25#entry-api-uo-vendormenu) · [Español](ES-UO-Commands-25#entry-api-uo-vendormenu) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-vendormenu) · [日本語](JA-UO-Commands-28#entry-api-uo-vendormenu) · [한국어](KO-UO-Commands-26#entry-api-uo-vendormenu)

<a name="entry-api-uo-vendormenu-uovendormenu"></a>
## UO.VendorMenu

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-vendormenu-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.VendorMenu(object? vendor);
void UO.VendorMenu(object? menu, object? choice);
```

판매자를 이용하거나 영구 메뉴훅을 등록합니다.

<a name="entry-api-uo-vendormenu-매개변수"></a>
### 매개변수

- `vendor` — 하나의 인수가 있는 양식: serial/판매자 개체의 별칭.
- `menu` — 제목과 메뉴 요소라는 두 개의 인수가 모두 텍스트로 포함된 양식입니다. 이것은 다른 작업입니다. 첫 번째 인수는 serial이 아닙니다.
- `choice` — 제목과 메뉴 요소라는 두 개의 인수가 모두 텍스트로 포함된 양식입니다. 이것은 다른 작업입니다. 첫 번째 인수는 serial이 아닙니다.

<a name="entry-api-uo-vendormenu-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-vendormenu-동작"></a>
### 동작

- 하나의 인수는 브리지를 호출합니다.UseObject. 두 인수는 bridge.AddMenuHook(menu,choice,true)를 호출합니다. 여기서 true는 반복 가능한 후크를 의미합니다.
- 인수가 하나이면 상인 오브젝트를 사용합니다. 인수가 두 개이면 소유자 종료 또는 명시적 취소까지 반복 응답만 등록하며 자동 구매나 판매는 하지 않습니다. 메뉴는 서버가 보냅니다.
- 대소문자를 구분하지 않는 부분 문자열로 첫 번째 열린 메뉴와 첫 번째 항목을 선택합니다. 빈 문자열은 모든 텍스트와 일치하며 숫자 텍스트도 인덱스가 아닌 부분 문자열입니다. 선택에 성공하면 응답을 보내고 메뉴를 닫습니다. 일회용 규칙은 소모되고 반복 규칙은 다시 응답할 수 있습니다. 둘 다 소유자가 종료되거나 명시적으로 취소되면 만료됩니다.


<!-- MENU-HOOK-OWNER-LIFETIME -->
<a name="entry-api-uo-vendormenu-메뉴-자동-응답의-유효-기간"></a>
### 메뉴 자동 응답의 유효 기간

스크립트가 만든 규칙은 해당 실행과 현재 이름 있는 백그라운드 프로시저 호출에 속합니다. 소유자가 중지되거나 정상 종료하거나 처리되지 않은 예외로 종료하면 해당 규칙이 자동으로 만료됩니다.

`UO.WaitMenu`는 선택에 성공하면 각 규칙을 소모합니다. `UO.AutoMenu`와 인수가 두 개인 `UO.VendorMenu`는 소유자가 활성 상태인 동안만 반복 응답할 수 있습니다. “영구”는 이 유효 기간 안에서 반복 가능하다는 뜻입니다.

백그라운드 프로시저를 중지해도 주 프로시저, 다른 스크립트 및 수동 콘솔 설정의 규칙은 유지됩니다. `UO.CancelMenu()`는 여전히 이 클라이언트의 모든 자동 응답을 명시적으로 지웁니다. 소유자 정리를 위해 `finally`에 추가하지 마세요.

`UO.MenuHookPresent()`는 만료된 등록을 제거하고 이 클라이언트에 어느 소유자의 활성 규칙이라도 있으면 `1`, 없으면 `0`을 반환합니다.

규칙을 등록하는 예제의 `UO.Wait(10000)`는 10초 대기 중 소유자를 활성 상태로 유지합니다. 이 호출은 메뉴를 열지 않습니다. 그동안 적절한 게임 오브젝트를 여세요. 소유자가 종료되면 사용하지 않은 규칙도 만료됩니다.

<!-- END-MENU-HOOK-OWNER-LIFETIME -->

<a name="entry-api-uo-vendormenu-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-vendormenu-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.VendorMenu");
UO.VendorMenu("lasttarget");
```

<a name="entry-api-uo-vendormenu-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 판매자를 이용하거나 영구 메뉴훅을 등록합니다.

```csharp
if (Truth(UO.Exists("lasttarget")))
{
    UO.VendorMenu("lasttarget");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-vendormenu-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 하나의 인수는 브리지를 호출합니다.UseObject. 두 인수는 bridge.AddMenuHook(menu,choice,true)를 호출합니다. 여기서 true는 반복 가능한 후크를 의미합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.VendorMenu("Vendor", "Buy");
    // 메뉴를 기다리는 동안 소유자를 활성 상태로 유지합니다.
    UO.Wait(10000);
    return null;
}
```

<a name="entry-api-uo-vendormenu-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 인수가 두 개인 형식은 소유자가 활성 상태인 동안만 반복 응답합니다. 메뉴는 서버가 보내며 이 명령은 구매나 판매를 수행하지 않습니다.


```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.VendorMenu("Vendor", "Buy");
        UO.Print(UO.MenuHookPresent());
        // 메뉴를 기다리는 동안 소유자를 활성 상태로 유지합니다.
        UO.Wait(10000);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-vendormenu-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-vendormenu-uovendormenuvendor--uovendormenuany"></a>
#### `UO.VendorMenu(vendor)` — `UO.VendorMenu(Any)`

**매개변수:** `vendor` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-3#helper-33895f859f1c4a3d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](KO-Runtime-Helpers-6#helper-62800ff204dc86e1): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](KO-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](KO-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "vendormenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(Text(0), Text(1), true);

                    else bridge.UseObject(Arg(0, bridge.LastTarget));

                    break;
```

<a name="entry-api-uo-vendormenu-uovendormenumenu-choice--uovendormenuanyany"></a>
#### `UO.VendorMenu(menu, choice)` — `UO.VendorMenu(Any,Any)`

**매개변수:** `menu` (Any), `choice` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-3#helper-33895f859f1c4a3d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](KO-Runtime-Helpers-6#helper-62800ff204dc86e1): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](KO-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](KO-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "vendormenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(Text(0), Text(1), true);

                    else bridge.UseObject(Arg(0, bridge.LastTarget));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-version"></a>

[Українська](UO-Commands-31#entry-api-uo-version) · [Русский](RU-UO-Commands-31#entry-api-uo-version) · [English](EN-UO-Commands-24#entry-api-uo-version) · [Deutsch](DE-UO-Commands-26#entry-api-uo-version) · [Français](FR-UO-Commands-26#entry-api-uo-version) · [Italiano](IT-UO-Commands-25#entry-api-uo-version) · [Español](ES-UO-Commands-26#entry-api-uo-version) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-version) · [日本語](JA-UO-Commands-28#entry-api-uo-version) · [한국어](KO-UO-Commands-26#entry-api-uo-version)

<a name="entry-api-uo-version-uoversion"></a>
## UO.Version

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-version-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Version();
```

제품의 이름과 런타임 버전을 인쇄합니다.

<a name="entry-api-uo-version-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-version-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-version-동작"></a>
### 동작

- ExecuteLegacyManualAlias는 브리지RuntimeProductName 및 브리지RuntimeProductVersion를 SystemMessage를 통해 출력합니다. 이는 반환된 버전 번호가 아닌 로그 문자열입니다.
- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

<a name="entry-api-uo-version-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-version-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Version");
UO.Version();
```

<a name="entry-api-uo-version-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 제품의 이름과 런타임 버전을 인쇄합니다.

```csharp
UO.Version();
```

<a name="entry-api-uo-version-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias는 브리지RuntimeProductName 및 브리지RuntimeProductVersion를 SystemMessage를 통해 출력합니다. 이는 반환된 버전 번호가 아닌 로그 문자열입니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Version();
    UO.Help();
    return null;
}
```

<a name="entry-api-uo-version-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.Version();
        UO.Print(UO.GetUserCodepage());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-version-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-version-uoversion--uoversion"></a>
#### `UO.Version()` — `UO.Version()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-0#helper-00ae4218cfb47a48).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductName`](KO-Runtime-Helpers-A#helper-a0531e710e3c33a8): `bridge.RuntimeProductName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductVersion`](KO-Runtime-Helpers-0#helper-0582d841b89f6032): `bridge.RuntimeProductVersion`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "version": SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}"); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-viewrange"></a>

<a name="entry-api-uo-viewrange-uo-viewrange"></a>
<a name="entry-api-uo-viewrange-uoviewrange"></a>
## UO.ViewRange

[진입점 구현](KO-Runtime-Entry-Points#entry-uo-viewrange)

[Українська](UO-Topic-gameplay-settings#uo-viewrange) · [English](EN-UO-Topic-gameplay-settings#uo-viewrange) · [Русский](RU-UO-Topic-gameplay-settings#uo-viewrange) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-viewrange) · [Français](FR-UO-Topic-gameplay-settings#uo-viewrange) · [Italiano](IT-UO-Topic-gameplay-settings#uo-viewrange) · [Español](ES-UO-Topic-gameplay-settings#uo-viewrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-viewrange) · [日本語](JA-UO-Topic-gameplay-settings#uo-viewrange) · [한국어](KO-UO-Topic-gameplay-settings#uo-viewrange)

<a name="entry-api-uo-viewrange-uo-viewrange-signatures"></a>
<a name="entry-api-uo-viewrange-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.ViewRange();
void UO.ViewRange(int value);
```

<a name="entry-api-uo-viewrange-uo-viewrange-purpose"></a>
<a name="entry-api-uo-viewrange-목적"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 요청한 가시 거리.

<a name="entry-api-uo-viewrange-uo-viewrange-parameters"></a>
<a name="entry-api-uo-viewrange-매개변수"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `int` | 요청한 가시 거리. 월드 타일. 값은 5…24 범위로 제한됩니다. |

매개변수가 없습니다. → getter.

<a name="entry-api-uo-viewrange-uo-viewrange-returns"></a>
<a name="entry-api-uo-viewrange-반환값"></a>
### 반환값

`int` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `18`.

<a name="entry-api-uo-viewrange-uo-viewrange-ownership"></a>
<a name="entry-api-uo-viewrange-적용-범위"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="entry-api-uo-viewrange-uo-viewrange-behavior"></a>
<a name="entry-api-uo-viewrange-실제-동작"></a>
### 실제 동작

클라이언트는 GUI, 실행 중인 스크립트, 명시한 채팅 거리의 최댓값을 `0xC8`로 요청합니다. 소유자가 종료되면 해당 요청을 해제합니다. 서버 응답은 객체 보존 범위를 제한하지만 GUI/스크립트 요청값을 덮어쓰지 않습니다. `FindDistance`는 별도 설정입니다.

`BadNewbieGameplayContexts.RefreshSessionViewRange → Send_ClientViewRange (0xC8) → World.EffectiveObjectViewRange`.

<a name="entry-api-uo-viewrange-uo-viewrange-examples"></a>
<a name="entry-api-uo-viewrange-독립-실행-예제"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
int current = UO.ViewRange();
UO.Print("ViewRange: " + current);
```

```csharp
UO.FindDistance(7);
UO.ViewRange(22);
UO.Print("Visibility: " + UO.ViewRange());
UO.Print("Find distance is separate: " + UO.FindDistance());
UO.Wait(2500);
```

<a name="entry-api-uo-viewrange-uo-viewrange-chat"></a>
<a name="entry-api-uo-viewrange-채팅에서-실행"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,ViewRange
,ViewRange 22
```

<a name="entry-api-uo-viewrange-uo-viewrange-related"></a>
<a name="entry-api-uo-viewrange-관련-명령"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)


<a name="entry-api-uo-waitforclienttargetresponse"></a>

[Українська](UO-Commands-31#entry-api-uo-waitforclienttargetresponse) · [Русский](RU-UO-Commands-31#entry-api-uo-waitforclienttargetresponse) · [English](EN-UO-Commands-24#entry-api-uo-waitforclienttargetresponse) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waitforclienttargetresponse) · [Français](FR-UO-Commands-26#entry-api-uo-waitforclienttargetresponse) · [Italiano](IT-UO-Commands-25#entry-api-uo-waitforclienttargetresponse) · [Español](ES-UO-Commands-26#entry-api-uo-waitforclienttargetresponse) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waitforclienttargetresponse) · [日本語](JA-UO-Commands-28#entry-api-uo-waitforclienttargetresponse) · [한국어](KO-UO-Commands-26#entry-api-uo-waitforclienttargetresponse)

<a name="entry-api-uo-waitforclienttargetresponse-uowaitforclienttargetresponse"></a>
## UO.WaitForClientTargetResponse

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-waitforclienttargetresponse-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.WaitForClientTargetResponse(object? maxWaitTimeMS);
```

로컬 선택 ClientRequestObjectTarget/ClientRequestTileTarget이 완료될 때까지 기다립니다.

<a name="entry-api-uo-waitforclienttargetresponse-매개변수"></a>
### 매개변수

- `maxWaitTimeMS` — 최대 시간(밀리초). 0 및 음수 값은 무한정 기다리지 않고 한 번의 확인을 제공합니다.

<a name="entry-api-uo-waitforclienttargetresponse-반환값"></a>
### 반환값

int 1 - 취소를 포함하여 응답이 이미 수신되었습니다. 0 - 제한 시간이 만료되었습니다. 1의 경우에도 ClientTargetResponse의 길이를 확인하세요. 0를 사용하면 커서 자체가 자동으로 닫히지 않습니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-waitforclienttargetresponse-동작"></a>
### 동작

- 네이티브 엔진은 대상 상태가 바뀌면 신호를 받아 대기를 이어 갑니다. 스크립트를 중지하면 대기가 중단됩니다.
- 이전 ClientRequest*이 없으면 새 선택이 시작되지 않습니다.

<a name="entry-api-uo-waitforclienttargetresponse-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-waitforclienttargetresponse-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.WaitForClientTargetResponse(5000);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-waitforclienttargetresponse-1-아이템이나-캐릭터-선택---직접-스크립트"></a>
#### 1. 아이템이나 캐릭터 선택 - 직접 스크립트

**매개변수와 실행 흐름:**

- 5000 — 클릭 대기 시간 초과(밀리초). 새 쿼리는 이전 결과를 재설정합니다.
- 5개 필드의 배열은 선택한 개체를 나타냅니다. 결과[0]는 type가 아니라 serial입니다.

```csharp
UO.ClientRequestObjectTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Serial: " + UO.Int2Hex(result[0]));
    }
    else
    {
        UO.Print("Selection cancelled");
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitforclienttargetresponse-2-선택한-타일의-좌표-읽기---스크립트-기능"></a>
#### 2. 선택한 타일의 좌표 읽기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 결과[1] - graphic, 결과[2]/[3]/[4] - X/Y/Z. 세계 타일 serial의 결과[0]는 0와 같습니다.
- 유형, 좌표 및 serial는 별도의 필드입니다. 이 배열에는 정적 레이어 인덱스가 없습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestTileTarget();
    if (Truth(UO.WaitForClientTargetResponse(5000)))
    {
        var result = UO.ClientTargetResponse();
        if (Truth(ArrayLength(result) == 5))
        {
            UO.Print("Type: " + UO.Int2Hex(result[1]));
            UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitforclienttargetresponse-3-전체-응답-구조에서-별도의-시간-초과---스크립트-클래스"></a>
#### 3. 전체 응답 구조에서 별도의 시간 초과 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 시간 초과는 밀리초 단위로 지정됩니다. 성공적인 대기는 응답을 의미하며, 그 내용을 별도로 확인해야 합니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.ClientRequestTileTarget();
        int ready = UO.WaitForClientTargetResponse(3000);
        if (ready == 0)
        {
            UO.CancelTarget();
            UO.Print("Selection timed out");
            return false;
        }

        var response = (object? [])UO.ClientTargetResponse();
        if (response.Length != 5)
            return false;
        UO.Print($"Tile coordinates: {response[2]}, {response[3]}, {response[4]}");
        return true;
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waitforclienttargetresponse-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-waitforclienttargetresponse-uowaitforclienttargetresponsemaxwaittimems--uowaitforclienttargetresponseany"></a>
#### `UO.WaitForClientTargetResponse(maxWaitTimeMS)` — `UO.WaitForClientTargetResponse(Any)`

**매개변수:** `maxWaitTimeMS` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-2#helper-20001757852bc73e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitForClientTargetResponse`](KO-Runtime-Helpers-A#helper-a69013b2bfee3b54): `bridge.WaitForClientTargetResponse(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "waitforclienttargetresponse": return new InjectionValue(bridge.WaitForClientTargetResponse(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waitgumpcheck"></a>

[Українська](UO-Commands-31#entry-api-uo-waitgumpcheck) · [Русский](RU-UO-Commands-31#entry-api-uo-waitgumpcheck) · [English](EN-UO-Commands-24#entry-api-uo-waitgumpcheck) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waitgumpcheck) · [Français](FR-UO-Commands-26#entry-api-uo-waitgumpcheck) · [Italiano](IT-UO-Commands-25#entry-api-uo-waitgumpcheck) · [Español](ES-UO-Commands-26#entry-api-uo-waitgumpcheck) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waitgumpcheck) · [日本語](JA-UO-Commands-28#entry-api-uo-waitgumpcheck) · [한국어](KO-UO-Commands-26#entry-api-uo-waitgumpcheck)

<a name="entry-api-uo-waitgumpcheck-uowaitgumpcheck"></a>
## UO.WaitGumpCheck

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-waitgumpcheck-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.WaitGumpCheck(object? index, object? state);
void UO.WaitGumpCheck(object? index, object? state, object? index2, object? state2);
void UO.WaitGumpCheck(object? index, object? state, object? index2, object? state2, object? index3, object? state3);
```

현재 검프의 체크박스 필드를 최대 3개까지 변경합니다.

<a name="entry-api-uo-waitgumpcheck-매개변수"></a>
### 매개변수

- `index` — int ID 요소 또는 SetGump와 같은 0 인덱스입니다. 인수는 선택자, 값 쌍으로 제공됩니다.
- `index2` — int ID 요소 또는 SetGump와 같은 0 인덱스입니다. 인수는 선택자, 값 쌍으로 제공됩니다.
- `index3` — int ID 요소 또는 SetGump와 같은 0 인덱스입니다. 인수는 선택자, 값 쌍으로 제공됩니다.
- `state` — ToString까지의 필드 값입니다. 확인란에는 "선택됨"/"true"/0이 아닌 숫자가 포함됩니다. textentry는 텍스트를 허용합니다.
- `state2` — ToString까지의 필드 값입니다. 확인란에는 "선택됨"/"true"/0이 아닌 숫자가 포함됩니다. textentry는 텍스트를 허용합니다.
- `state3` — ToString까지의 필드 값입니다. 확인란에는 "선택됨"/"true"/0이 아닌 숫자가 포함됩니다. textentry는 텍스트를 허용합니다.

<a name="entry-api-uo-waitgumpcheck-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-waitgumpcheck-동작"></a>
### 동작

- ExecuteLegacyManualAlias는 쌍으로 인수를 검토하고 각 인수에 대해 SetGumpValue(-1, "checkbox", selector, value)를 호출합니다. 등록된 모든 양식은 2, 4 또는 6 인수입니다.
- UO.Wait라는 이름은 대기를 의미하지 않습니다. 차단도 없고 향후 검프를 위한 대기열도 없습니다. 필드가 누락되면 오류가 표시됩니다. 버튼 응답이 전송되지 않습니다.

<a name="entry-api-uo-waitgumpcheck-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-waitgumpcheck-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.WaitGumpCheck");
UO.WaitGumpCheck(0, 1);
```

<a name="entry-api-uo-waitgumpcheck-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 검프의 체크박스 필드를 최대 3개까지 변경합니다.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.WaitGumpCheck(0, 1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitgumpcheck-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias는 쌍으로 인수를 검토하고 각 인수에 대해 SetGumpValue(-1, "checkbox", selector, value)를 호출합니다. 등록된 모든 양식은 2, 4 또는 6 인수입니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitGumpCheck(0, 1, 1, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitgumpcheck-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- UO.Wait라는 이름은 대기를 의미하지 않습니다. 차단도 없고 향후 검프를 위한 대기열도 없습니다. 필드가 누락되면 오류가 표시됩니다. 버튼 응답이 전송되지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.WaitGumpCheck(0, 1, 1, 0, 2, 1);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waitgumpcheck-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-waitgumpcheck-uowaitgumpcheckindex-state--uowaitgumpcheckanyany"></a>
#### `UO.WaitGumpCheck(index, state)` — `UO.WaitGumpCheck(Any,Any)`

**매개변수:** `index` (Any), `state` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-B#helper-b7ec0a930ff0afa7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](KO-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "waitgumpcheck":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1));

                    break;
```

<a name="entry-api-uo-waitgumpcheck-uowaitgumpcheckindex-state-index2-state2--uowaitgumpcheckanyanyanyany"></a>
#### `UO.WaitGumpCheck(index, state, index2, state2)` — `UO.WaitGumpCheck(Any,Any,Any,Any)`

**매개변수:** `index` (Any), `state` (Any), `index2` (Any), `state2` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-B#helper-b7ec0a930ff0afa7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](KO-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "waitgumpcheck":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1));

                    break;
```

<a name="entry-api-uo-waitgumpcheck-uowaitgumpcheckindex-state-index2-state2-index3-state3--uowaitgumpcheckanyanyanyanyanyany"></a>
#### `UO.WaitGumpCheck(index, state, index2, state2, index3, state3)` — `UO.WaitGumpCheck(Any,Any,Any,Any,Any,Any)`

**매개변수:** `index` (Any), `state` (Any), `index2` (Any), `state2` (Any), `index3` (Any), `state3` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-B#helper-b7ec0a930ff0afa7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](KO-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "waitgumpcheck":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


