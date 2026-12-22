[Українська](UO-Topic-character-Part-2) · [Русский](RU-UO-Topic-character-Part-2) · [English](EN-UO-Topic-character-Part-2) · [Deutsch](DE-UO-Topic-character-Part-2) · [Français](FR-UO-Topic-character-Part-2) · [Italiano](IT-UO-Topic-character-Part-2) · [Español](ES-UO-Topic-character-Part-2) · [繁體中文](ZH-TW-UO-Topic-character-Part-2) · [日本語](JA-UO-Topic-character-Part-2) · [한국어](KO-UO-Topic-character-Part-2)

# 성격 — 2

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## 참조 구성

[1](KO-UO-Topic-character) · [2](KO-UO-Topic-character-Part-2) · [3](KO-UO-Topic-character-Part-3) · [4](KO-UO-Topic-character-Part-4) · [5](KO-UO-Topic-character-Part-5)

## 전체 명령 참조

---

<a name="uo-getequipment"></a>
## UO.GetEquipment

[Українська](UO-Topic-character-Part-2#uo-getequipment) · [Русский](RU-UO-Topic-character-Part-2#uo-getequipment) · [English](EN-UO-Topic-character-Part-2#uo-getequipment) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getequipment) · [Français](FR-UO-Topic-character-Part-2#uo-getequipment) · [Italiano](IT-UO-Topic-character-Part-2#uo-getequipment) · [Español](ES-UO-Topic-character-Part-2#uo-getequipment) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getequipment) · [日本語](JA-UO-Topic-character-Part-2#uo-getequipment) · [한국어](KO-UO-Topic-character-Part-2#uo-getequipment)

<a name="uo-getequipment-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetEquipment(object? id);
```

0이 아닌 객체 레이어의 장비 목록을 읽습니다.

<a name="uo-getequipment-매개변수"></a>
### 매개변수

- `id` — 특정 개체의 일련번호/ID: int, 10진수/16진수 문자열 또는 별칭 설정 self, backpack, lasttarget, lastobject 또는 이름 AddObject. 이것은 graphic/type이 아닙니다. my/backpack 라인은 배낭을 선택합니다. 명시적으로 0, "0" 또는 "ground"로만 대지를 선택합니다. 알 수 없는 별칭, 누락된 배낭, 음수 ID 또는 부적절한 값 유형으로 인해 빈 배열이 생성됩니다.

<a name="uo-getequipment-반환값"></a>
### 반환값

배열<int> - 컨테이너가 ID이고 레이어가 유효하지 않은 각 항목의 serial. ground/0의 경우 빈 배열이 반환됩니다. 항목이 없으면 빈 배열이 반환됩니다. 목록에는 type가 아닌 ID가 포함되어 있으며 레이어도 없습니다.

<a name="uo-getequipment-동작"></a>
### 동작

- 클라이언트가 이미 다운로드한 데이터를 읽습니다. 이 명령은 전체 서버에서 컨테이너를 열거나 항목을 이동하거나 개체를 다운로드하지 않습니다.
- 배열 - 0부터 시작하는 인덱스가 있는 배열입니다. var에 저장하고, ArrayLength를 확인한 후 접속하세요. 스냅샷을 찍은 후 요소가 세계에서 사라질 수 있습니다. 조치를 취하기 전에 Exists(serial)를 확인하세요.
- 중첩된 백의 재귀 순회, 거리 정렬, Ignore 또는 FindDistance/FindVertical 필터가 없습니다. 일반 FindType 스냅샷은 변경되지 않습니다.
- GetEquipment(self)에는 배낭 및 기타 알려진 0이 아닌 레이어가 포함됩니다. 레이어라는 단순한 사실이 무기나 갑옷을 착용한다는 의미는 아닙니다. GetContent(self)는 부모가 캐릭터이기 때문에 장비를 포함할 수 있습니다.

<a name="uo-getequipment-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getequipment-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetEquipment("self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getequipment-1-목록-크기-가져오기---직접-스크립트"></a>
#### 1. 목록 크기 가져오기 - 직접 스크립트

**매개변수와 실행 흐름:**

- ID="self" - 현재 캐릭터, 0이 아닌 레이어가 있는 직접 아이템이 선택됩니다.
- 길이 - 레코드 수/ID. 이것은 스택의 양이 아닙니다. 빈 목록은 0을 제공합니다.

```csharp
var items = UO.GetEquipment("self");
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getequipment-2-발견된-모든-항목-탐색-id---스크립트-기능"></a>
#### 2. 발견된 모든 항목 탐색 ID - 스크립트 기능

**매개변수와 실행 흐름:**

- ID="self" - 현재 캐릭터, 0이 아닌 레이어가 있는 직접 아이템이 선택됩니다.
- items[i] — 숫자 serial. 16진수는 출력에만 사용됩니다. 루프는 마지막 인덱스에 액세스하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetEquipment("self");
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getequipment-3-읽기-전에-첫-번째-기록을-확인하세요---스크립트-수업"></a>
#### 3. 읽기 전에 첫 번째 기록을 확인하세요 - 스크립트 수업

**매개변수와 실행 흐름:**

- ID="self" - 현재 캐릭터, 0이 아닌 레이어가 있는 직접 아이템이 선택됩니다.
- 두 가지 다른 사항, 즉 스냅샷의 기록과 현재 개체의 존재 여부를 확인합니다. 명시적인 정렬이 없는 순서는 친밀함을 의미하지 않습니다.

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
        var items = UO.GetEquipment("self");
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getequipment-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getequipment-uogetequipmentid--uogetequipmentany"></a>
#### `UO.GetEquipment(id)` — `UO.GetEquipment(Any)`

**매개변수:** `id` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-A#helper-ad0df7733ac8908e).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](KO-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(text, out int literal)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(text)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEquipment`](KO-Runtime-Helpers-9#helper-9b12cbe8922ba590): `bridge.GetEquipment(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent`](KO-Runtime-Helpers-2#helper-27a18aa011b7f9f7): `bridge.GetContent(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](KO-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getcontent":

                case "getequipment":

                {

                    InjectionValue selection = arguments[0];

                    bool ground = false, explicitZero;

                    int container;

                    if (selection.Kind == InjectionValueKind.String)

                    {

                        string text = Text(0).Trim();

                        ground = text.Equals("ground", StringComparison.OrdinalIgnoreCase);

                        explicitZero = NumberConversions.TryStr2Int(text, out int literal) && literal == 0;

                        container = ground ? 0 : text.Equals("my", StringComparison.OrdinalIgnoreCase)

                            ? bridge.Backpack : GetObject(text);

                    }

                    else

                    {

                        if (selection.Kind != InjectionValueKind.Integer && selection.Kind != InjectionValueKind.Decimal)

                            return new InjectionValue(Array.Empty<InjectionValue>());

                        container = Arg(0);

                        explicitZero = selection.Kind == InjectionValueKind.Integer ? selection.Integer == 0 : selection.Decimal == 0d;

                    }

                    // Only an explicit ground/zero selector may query world items.

                    if (container < 0 || container == 0 && !ground && !explicitZero)

                        return new InjectionValue(Array.Empty<InjectionValue>());

                    bool equipment = name.Equals("GetEquipment", StringComparison.OrdinalIgnoreCase);

                    int[] items = equipment

                        ? container == 0 ? Array.Empty<int>() : bridge.GetEquipment(container)

                        : bridge.GetContent(container);

                    return new InjectionValue(items.Select(serial => new InjectionValue(serial)).ToArray());

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getfireresist"></a>
## UO.GetFireResist

[Українська](UO-Topic-character-Part-2#uo-getfireresist) · [Русский](RU-UO-Topic-character-Part-2#uo-getfireresist) · [English](EN-UO-Topic-character-Part-2#uo-getfireresist) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getfireresist) · [Français](FR-UO-Topic-character-Part-2#uo-getfireresist) · [Italiano](IT-UO-Topic-character-Part-2#uo-getfireresist) · [Español](ES-UO-Topic-character-Part-2#uo-getfireresist) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getfireresist) · [日本語](JA-UO-Topic-character-Part-2#uo-getfireresist) · [한국어](KO-UO-Topic-character-Part-2#uo-getfireresist)

<a name="uo-getfireresist-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetFireResist();
```

현재 캐릭터의 저항 필드인 불을 읽습니다.

<a name="uo-getfireresist-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-getfireresist-반환값"></a>
### 반환값

int는 클라이언트 모델의 서명된 상태 값, -32768..32767입니다. 음수 값이 유지됩니다. 0는 실제 저항, 데이터 부족 또는 플레이어 누락/파괴일 수 있습니다. GetResist는 알 수 없는 선택기에 대해 0도 제공합니다. bool, ID, 스킬 한계나 저항 한계가 아닙니다. 1는 성공이 아닌 1점을 의미합니다.

<a name="uo-getfireresist-동작"></a>
### 동작

- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- 게임 스레드에서 읽으면 Player가 필요합니다.FireResistance 현재 플레이어가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 장비가 정렬되지 않고, 보너스가 다시 계산되지 않으며, 상태가 요청되지 않으며, 업데이트를 기다리지 않습니다. 현재 유령은 파괴된 플레이어와 동일하지 않습니다.
- 요소 필드는 확장된 CharacterStatus (0x11), type >= 4로 제공됩니다. 명령 자체는 서버 시대를 확인하지 않습니다. 이러한 필드가 없는 압축/이전 상태는 이전 캐시를 그대로 유지합니다. 새 플레이어는 처음에는 0입니다. 독 저항은 Poisoned 플래그가 아닙니다. 또한 주문 저항 스킬도 아닙니다.
- CharacterStatus는 이름, 체력, 자신의 특성을 변경하기 전에 필요한 신체를 확인한 다음 각 저항 단어를 서명된 Int16으로 변환합니다. 잘린 필수 본문은 이전 데이터를 변경하지 않습니다. 선택적 꼬리 type 6는 동일한 규칙을 유지합니다. 저항 명령은 최대 한계를 읽지 않습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.
- 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다. C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getfireresist-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getfireresist-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetFireResist();
UO.Print("GetFireResist: " + Convert.ToString(result));
```

<a name="uo-getfireresist-1-저장된-값-인쇄---직접-스크립트"></a>
#### 1. 저장된 값 인쇄 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값은 한 번의 호출 결과를 저장합니다. Convert.ToString는 로그 번호의 형식을 지정합니다. 논쟁은 없습니다. 자신의 성격을 읽을 수 있습니다.

```csharp
var value = UO.GetFireResist();
UO.Print("FireResistance: " + Convert.ToString(value));
```

<a name="uo-getfireresist-2-두-이미지-비교---스크립트-기능"></a>
#### 2. 두 이미지 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 전후 사이에는 UO.Wait(500) 밀리초가 있습니다. 차이는 음수가 될 수 있습니다. 중간 업데이트가 누락될 수 있습니다. 일시 정지는 지연 API이 아닌 예를 나타냅니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetFireResist();
    await Delay(500);
    var after = UO.GetFireResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getfireresist-3-최소-저항-테스트-기능-완료---스크립트-클래스"></a>
#### 3. 최소 저항 테스트 기능 완료 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 최소=50는 클라이언트 제한이 아닌 요구 사항의 예입니다. ResistanceAtLeast는 누락된 플레이어를 거부하고 하나의 값을 읽고 bool를 반환합니다: true 또는 값 >= 최소인 경우 false. 저항 자체는 bool가 아닙니다. 함수는 아래에 완전히 선언되어 있습니다.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetFireResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getfireresist-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getfireresist-uogetfireresist--uogetfireresist"></a>
#### `UO.GetFireResist()` — `UO.GetFireResist()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFireResist]`](KO-Runtime-Helpers-B#helper-bb89b2640c01fb68).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](KO-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): `bridge.FireResistance`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.FireResistance
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getflying"></a>
## UO.GetFlying

[Українська](UO-Topic-character-Part-2#uo-getflying) · [Русский](RU-UO-Topic-character-Part-2#uo-getflying) · [English](EN-UO-Topic-character-Part-2#uo-getflying) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getflying) · [Français](FR-UO-Topic-character-Part-2#uo-getflying) · [Italiano](IT-UO-Topic-character-Part-2#uo-getflying) · [Español](ES-UO-Topic-character-Part-2#uo-getflying) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getflying) · [日本語](JA-UO-Topic-character-Part-2#uo-getflying) · [한국어](KO-UO-Topic-character-Part-2#uo-getflying)

<a name="uo-getflying-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetFlying();
int UO.GetFlying(object? value);
```

캐릭터가 현재 날고 있는지 확인합니다. 이는 일반적으로 Gargoyle에 필요합니다. 예를 들어 경로를 시작하기 전이나 비행 활성화를 요청하기 전입니다. "내 캐릭터가 지금 날고 있나요?"라는 질문에 답합니다. 논쟁없이. 이 명령은 상태만 읽습니다. 비행, 착륙 또는 캐릭터 이동을 활성화하지 않습니다.

<a name="uo-getflying-매개변수"></a>
### 매개변수

- `value` - 선택 사항 serial 문자: 숫자, 16진수 문자열, self, lasttarget 또는 UO.AddObject을 통해 저장된 이름. 인수가 없으면 귀하의 캐릭터가 사용됩니다. 이것은 특정 mobile의 ID이며, graphic/type도 아니고 Z의 좌표도 아닙니다. 알 수 없는 이름, 누락/제거된 mobile 또는 항목에 0이 표시됩니다.

<a name="uo-getflying-반환값"></a>
### 반환값

숫자 플래그 int: 1(조건 충족), 0(조건 충족되지 않음). 이것은 숫자 플래그입니다: C#에서 결과를 확인하세요!= 0 또는 결과 == 0. int와 true/false 및 if(결과)를 직접 비교하는 것은 허용되지 않습니다. 1 - mobile에는 IsFlying이 있고, 0에는 플래그가 없거나 mobile가 없습니다. 고도 Z 자체가 비행을 의미하는 것은 아닙니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="uo-getflying-동작"></a>
### 동작

- 주요 게임 응용 프로그램은 가고일의 비행입니다. 그러나 getter는 경합을 확인하지 않습니다. 이 클라이언트에서는 프로토콜 버전 7.0.0.0 이상을 사용하여 mobile에서 0x04 비트를 읽습니다. 이전 프로토콜에서는 0를 반환합니다. 지붕 위에 서기, 높은 Z, 날개 애니메이션 또는 가고일 경주 자체는 비행이 가능하다는 증거가 아닙니다.
- 상태 변경을 위한 별도의 UO.ToggleFly()가 있습니다. "켜기" 명령이 아닌 스위치 요청을 보냅니다. 이미 비행 중이라면 착륙을 요청하는 전화가 반복됩니다. 서버가 실패할 수 있습니다. 메시지가 표시된 후 제한적으로 기다리면서 Flying을 다시 읽으세요. false도 캐릭터/데이터가 없어도 가능하므로 액션 플레이 전 Connected를 확인하세요.
- 로컬 모델을 읽습니다. 대상을 열지 않고, 상태를 요청하지 않으며, 플래그를 변경하지 않으며, 패킷을 보내지 않습니다. 삭제된 개체는 해당 항목이 사전에서 삭제되기 전에도 누락된 것으로 간주됩니다.
- 결과는 별도의 독서입니다. Exists와 다음 도전 사이에 세상이 바뀔 수도 있습니다. 여러 쿼리는 원자성 스냅샷을 형성하지 않습니다.

<a name="uo-getflying-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getflying-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetFlying();
UO.Print("GetFlying: " + Convert.ToString(result));
```

<a name="uo-getflying-1-다음-스크립트-단계-전-모드-확인---직접-스크립트"></a>
#### 1. 다음 스크립트 단계 전 모드 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 빈 괄호는 self을 나타냅니다. true는 1와 같고, false는 0와 같습니다. UO.Flying() { ... }가 허용되는 경우. 이 예에서는 아무것도 전환하지 않습니다.

```csharp
var active = UO.GetFlying();
if (Truth(Truth(active) == true))
{
    UO.Print("Flying mode active");
}
else
{
    UO.Print("Ground mode or character data unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getflying-2-이전에-선택한-캐릭터-확인---스크립트-기능"></a>
#### 2. 이전에 선택한 캐릭터 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- ReadState(obj)는 serial/alias를 취하고 상태를 반환합니다. 전체 정의는 아래와 같습니다. 객체가 없으면 읽기 전에 처리됩니다. 다른 사람의 캐릭터도 클라이언트가 이미 받은 데이터와 비교하여 확인됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(target != 0) && Truth(UO.Exists(target)))
    {
        if (Truth(ReadState(target)))
        {
            UO.AddObject("flying_mobile", target);
        }
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    if (!(Truth(UO.Exists(obj))))
    {
        return false;
    }

    return UO.GetFlying(obj);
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

<a name="uo-getflying-3-한-번-비행을-요청하고-결과를-기다리세요---시나리오-수업"></a>
#### 3. 한 번 비행을 요청하고 결과를 기다리세요 - 시나리오 수업

**매개변수와 실행 흐름:**

- 비행 지원 서버의 가고일에 대한 예입니다. EnsureFlight(timeoutMs)는 비행이 관찰되면 1/true를 반환하고, 그렇지 않으면 0/false를 반환합니다. 2000 — 대기 제한(밀리초); 50 ms마다 확인합니다. 이미 비행 중이라면 ToggleFly가 호출되지 않습니다. 최대 1개의 요청이 전송되면 응답 상태가 확인됩니다. 스크립트 일시 중지/스케줄러 지연으로 인해 실시간이 늘어날 수 있습니다.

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
        if (Truth(await EnsureFlight(2000)))
        {
            UO.Print("Flight confirmed; ready for the next stage");
        }
        else
        {
            UO.Print("Flight not confirmed; route was not started");
        }

        return null;
    }

    async Task<dynamic> EnsureFlight(dynamic timeoutMs)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        if (Truth(UO.GetFlying()))
        {
            return true;
        }

        UO.ToggleFly();
        var waited = 0;
        while (Truth(waited < timeoutMs))
        {
            if (!(Truth(UO.Connected())))
            {
                return false;
            }

            if (Truth(UO.GetFlying()))
            {
                return true;
            }

            await Delay(50);
            waited += 50;
        }

        return UO.GetFlying();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getflying-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getflying-uogetflying--uogetflying"></a>
#### `UO.GetFlying()` — `UO.GetFlying()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFlying]`](KO-Runtime-Helpers-7#helper-7f5e154982b75158).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-8#helper-8994a76aa8e65e79).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](KO-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Flying(serial)
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="uo-getflying-uogetflyingvalue--uogetflyingany"></a>
#### `UO.GetFlying(value)` — `UO.GetFlying(Any)`

**매개변수:** `value` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFlying]`](KO-Runtime-Helpers-7#helper-7f5e154982b75158).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-A#helper-a38e6e48f17ea8cb).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](KO-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Flying(serial)
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getfrozen"></a>
## UO.GetFrozen

[Українська](UO-Topic-character-Part-2#uo-getfrozen) · [Русский](RU-UO-Topic-character-Part-2#uo-getfrozen) · [English](EN-UO-Topic-character-Part-2#uo-getfrozen) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getfrozen) · [Français](FR-UO-Topic-character-Part-2#uo-getfrozen) · [Italiano](IT-UO-Topic-character-Part-2#uo-getfrozen) · [Español](ES-UO-Topic-character-Part-2#uo-getfrozen) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getfrozen) · [日本語](JA-UO-Topic-character-Part-2#uo-getfrozen) · [한국어](KO-UO-Topic-character-Part-2#uo-getfrozen)

<a name="uo-getfrozen-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetFrozen();
int UO.GetFrozen(object? value);
```

클라이언트에 알려진 캐릭터의 마비 플래그를 확인합니다.

<a name="uo-getfrozen-매개변수"></a>
### 매개변수

- `value` - 선택 사항 serial/ID mobile: 숫자, 16진수 문자열, self, lasttarget 또는 기타 표준 개체 이름 또는 AddObject 이름. 이것은 graphic/type이 아닙니다. 인수가 없으면 self가 사용됩니다. 알 수 없는 이름은 0에서 해결됩니다. 타겟이 열리지 않습니다.

<a name="uo-getfrozen-반환값"></a>
### 반환값

숫자 플래그 int: 1 (조건 충족) - 로드됨 mobile에는 플래그 IsParalyzed이 있습니다. 0 (조건이 충족되지 않음) - 플래그 없음, mobile 알 수 없음, 삭제되었거나 개체가 항목입니다. 이는 마비 시간이 아니며 0 결과로 이동 능력을 보장하지 않습니다.

<a name="uo-getfrozen-동작"></a>
### 동작

- 마비 플래그를 확인하려면 Paralyzed를 사용하세요. Is/Get, GetParalisa, Frozen 및 GetLocked 옵션은 동일한 플래그를 읽습니다.
- 이 명령은 로컬 데이터만 읽습니다. 마비를 적용하거나 제거하지 않으며, 마비가 끝날 때까지 기다리지 않으며, 서버에 업데이트 요청을 보내지 않습니다.
- 이 명령의 결과는 int 유형입니다. if (value != 0) 또는 if (value == 0)를 사용하세요. true/false 및 C#의 if (값)과의 직접 비교는 허용되지 않습니다. 값은 수량이나 ID이 아닌 플래그의 의미를 유지합니다.

<a name="uo-getfrozen-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getfrozen-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetFrozen();
UO.Print("GetFrozen: " + Convert.ToString(result));
```

<a name="uo-getfrozen-1-true---직접-스크립트를-통해-자신을-테스트해-보세요"></a>
#### 1. true - 직접 스크립트를 통해 자신을 테스트해 보세요.

**매개변수와 실행 흐름:**

- 빈 괄호는 self를 선택합니다. 상태는 플래그의 하나의 스냅샷을 저장합니다. true은 수치상수 1입니다.
- false 결과는 벽, 체력 부족 또는 기타 정지 이유를 배제하지 않습니다.

```csharp
var state = UO.GetFrozen();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getfrozen-2-선택됨-확인-mobile---스크립트-기능"></a>
#### 2. 선택됨 확인 mobile - 스크립트 기능

**매개변수와 실행 흐름:**

- target은 마지막 타겟의 16진수 문자열 serial을 저장합니다. IsNpc는 플레이어를 포함하여 로드된 mobile인지 확인합니다.
- 인수가 포함된 명령은 대상을 읽습니다. 그녀는 새로운 캐릭터를 선택하거나 변경하지 않습니다 lasttarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetFrozen(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getfrozen-3-마비가-제거될-때까지-제한된-대기---시나리오-수업"></a>
#### 3. 마비가 제거될 때까지 제한된 대기 - 시나리오 수업

**매개변수와 실행 흐름:**

- 100ms 동안 10 이상 일시 중지되지 않습니다. 인수 없이 호출할 때마다 self를 다시 읽습니다.
- 루프 후에는 self 존재 여부를 별도로 확인합니다. 이는 약 1초 동안의 관찰과 명령 실행을 합한 것이며 마비가 완전히 제거된다는 보장은 없습니다.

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
        var attempts = 0;
        while (Truth(Truth(UO.GetFrozen()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.GetFrozen()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getfrozen-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getfrozen-uogetfrozen--uogetfrozen"></a>
#### `UO.GetFrozen()` — `UO.GetFrozen()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFrozen]`](KO-Runtime-Helpers-9#helper-99e1fb1ecc35c432).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-D#helper-d35b2334249500dc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](KO-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="uo-getfrozen-uogetfrozenvalue--uogetfrozenany"></a>
#### `UO.GetFrozen(value)` — `UO.GetFrozen(Any)`

**매개변수:** `value` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFrozen]`](KO-Runtime-Helpers-9#helper-99e1fb1ecc35c432).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-6#helper-6b3c18c5dc157f6b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](KO-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getgold"></a>
## UO.GetGold

[Українська](UO-Topic-character-Part-2#uo-getgold) · [Русский](RU-UO-Topic-character-Part-2#uo-getgold) · [English](EN-UO-Topic-character-Part-2#uo-getgold) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getgold) · [Français](FR-UO-Topic-character-Part-2#uo-getgold) · [Italiano](IT-UO-Topic-character-Part-2#uo-getgold) · [Español](ES-UO-Topic-character-Part-2#uo-getgold) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getgold) · [日本語](JA-UO-Topic-character-Part-2#uo-getgold) · [한국어](KO-UO-Topic-character-Part-2#uo-getgold)

<a name="uo-getgold-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetGold();
```

현재 캐릭터의 상태에서 골드의 양을 읽어옵니다.

<a name="uo-getgold-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-getgold-반환값"></a>
### 반환값

int/double는 음수가 아닌 합 0..4294967295입니다. 2147483647 int까지 double(Double) 위까지 반환되며, 이는 32비트 부호 없는 정수를 정확하게 나타냅니다. 0은 또한 현재 삭제 취소된 플레이어나 받은 금액이 없음을 의미합니다. bool, ID, 스택 수 또는 백팩/뱅크 바이패스가 아닙니다.

<a name="uo-getgold-동작"></a>
### 동작

- 매개변수가 없습니다. CharacterStatus(0x11)에서 Player.Gold 캐시를 읽습니다. 서버는 카운터에 어떤 금이 포함되어 있는지 결정합니다. 팀은 가방을 뒤지거나 은행 잔고를 요구하지 않습니다. 없음/파괴된 플레이어 - 0; 유령 존재는 상태 양을 유지할 수 있습니다.
- ReadGoldValue 브리지를 한 번 읽습니다.Gold. 이전 C# 브리지는 Int32 서명을 유지하고 UInt32 비트를 전송합니다. 확인되지 않은 변환은 부호 없는 합계를 복원합니다. 적은 양은 int로, 많은 양은 double로 변합니다. 가장 중요한 비트가 더 이상 잔액을 마이너스로 바꾸지 않습니다. 변환은 로컬이며 패키지가 없습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.

<a name="uo-getgold-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getgold-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetGold();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgold-1-받은-금액-인출---직접-스크립트"></a>
#### 1. 받은 금액 인출 - 직접 스크립트

**매개변수와 실행 흐름:**

- amount는 하나의 결과를 저장합니다. 변환합니다.ToString 잡지용으로 포맷합니다. 금은 추구하거나 운반하거나 소비하지 않습니다.

```csharp
var amount = UO.GetGold();
UO.Print("Status gold: " + Convert.ToString(amount));
```

<a name="uo-getgold-2-큰-가격의-전체-기능-canafford---스크립트-기능"></a>
#### 2. 큰 가격의 전체 기능 CanAfford - 스크립트 기능

**매개변수와 실행 흐름:**

- 가격=3000000000.0는 한도가 아닌 가격 예시입니다. CanAfford(가격)은 음수 가격을 거부하거나 플레이어가 없는 경우 금액을 한 번 읽고 bool를 반환합니다. true 또는 금액 >= 가격인 경우 false. 금액 자체는 bool가 아닙니다. 이 기능은 아래에 완전히 정의되어 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var price = 3000000000.0;
    if (Truth(Truth(CanAfford(price)) == true))
    {
        UO.Print("Local balance is sufficient");
    }
    else
    {
        UO.Print("Local check failed");
    }

    return null;
}

dynamic CanAfford(dynamic price)
{
    if (Truth(price < 0) || Truth(UO.Self() == 0))
    {
        return false;
    }

    var amount = UO.GetGold();
    return amount >= price;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgold-3-밸런스-변화-관찰---스크립트-클래스"></a>
#### 3. 밸런스 변화 관찰 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 전/후는 UO.Wait(500) 밀리초로 구분됩니다. 차이=이후-이전은 잔고가 감소할 때 음수일 수 있습니다. 이는 고정된 부호 없는 카운터 오버플로가 아닙니다. 중간 업데이트 및 캐릭터 변경 사항이 누락될 수 있습니다.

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
        var before = UO.GetGold();
        await Delay(500);
        var after = UO.GetGold();
        var difference = after - before;
        UO.Print("Balance change: " + Convert.ToString(difference));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getgold-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getgold-uogetgold--uogetgold"></a>
#### `UO.GetGold()` — `UO.GetGold()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ReadGoldValue`](KO-Runtime-Helpers-A#helper-a0aed13176f44d44).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Gold`](KO-Runtime-Helpers-B#helper-bf63232c3c816c67): `bridge.Gold`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private InjectionValue ReadGoldValue()

        {

            // The existing bridge carries all 32 unsigned status-counter bits in

            // an Int32. Keep small results Integer; Double exactly represents

            // every UInt32 and avoids returning a negative large gold amount.

            uint amount = unchecked((uint)bridge.Gold);

            return amount <= int.MaxValue ? new InjectionValue((int)amount)

                : new InjectionValue((double)amount);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gethp"></a>
## UO.GetHP

[Українська](UO-Topic-character-Part-2#uo-gethp) · [Русский](RU-UO-Topic-character-Part-2#uo-gethp) · [English](EN-UO-Topic-character-Part-2#uo-gethp) · [Deutsch](DE-UO-Topic-character-Part-2#uo-gethp) · [Français](FR-UO-Topic-character-Part-2#uo-gethp) · [Italiano](IT-UO-Topic-character-Part-2#uo-gethp) · [Español](ES-UO-Topic-character-Part-2#uo-gethp) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-gethp) · [日本語](JA-UO-Topic-character-Part-2#uo-gethp) · [한국어](KO-UO-Topic-character-Part-2#uo-gethp)

<a name="uo-gethp-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetHP();
int UO.GetHP(object? id);
```

로컬 모델에서 현재 상태를 읽습니다.

<a name="uo-gethp-매개변수"></a>
### 매개변수

- `id` — 표시된 형식의 선택적 개체: serial 숫자/16진수 문자열, self, lasttarget 또는 등록된 이름 AddObject. 이것은 type가 아닙니다. 논쟁 없이 self을 읽으세요. 일부 형식의 알 수 없는 텍스트로 인해 변환 오류가 발생합니다. 전화하기 전에 이름을 확인하세요.

<a name="uo-gethp-반환값"></a>
### 반환값

int는 bool나 백분율이 아닌 Hits 필드의 값입니다. 0는 실제 값이거나 누락된 데이터를 나타낼 수 있습니다. 최대값 0은 제수로 사용할 수 없습니다. 다른 사람의 mobile의 경우 의미가 알려지지 않았을 수 있습니다. HP/HitsMax에는 정확한 포인트 대신 상대적인 서버 규모가 포함될 수 있습니다. HP=0는 사망을 증명하지 않습니다. 이에 대한 Dead/IsDead이 있습니다.

<a name="uo-gethp-동작"></a>
### 동작

- 이 명령은 상태를 열지 않으며 서버 업데이트를 요청하지 않습니다. 클라이언트는 이미 로드된 데이터만 읽습니다. 특성을 변경하지 않으며 패킷을 보내지 않습니다.
- 결과는 별도의 독서입니다. Exists와 다음 도전 사이에 세상이 바뀔 수도 있습니다. 여러 쿼리는 원자성 스냅샷을 형성하지 않습니다.
- 객체를 읽을 때 World.Get은 누락된 또는 IsDestroyed를 거부하고 결과는 0입니다. HP/HitsMax는 이러한 필드가 있는 항목을 포함하여 엔터티에서 읽습니다. Mana/Stamina - 모바일 전용입니다. 논쟁 없이 self을 읽으세요. 매개변수가 없는 동일한 이름의 변형이 반드시 ID를 포함한 변형을 가질 필요는 없습니다. 서명을 참조하세요.
- 인수 없이 읽으면 누락되거나 파괴된 플레이어에 대해 0도 반환됩니다. 이는 World.Get을 통한 형식뿐만 아니라 직접 Mana/Stamina 및 최대값에 적용됩니다. 현재 죽은 캐릭터는 값을 유지할 수 있습니다.

<a name="uo-gethp-예시-csx"></a>
### 예시 .csx

```csharp
int hp = UO.GetHP();
UO.Print($"HP = {hp}");
```

<a name="uo-gethp-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-gethp-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetHP();
UO.Print("GetHP: " + Convert.ToString(result));
```

<a name="uo-gethp-1-캐릭터의-가치를-인쇄하세요---직접-스크립트"></a>
#### 1. 캐릭터의 가치를 인쇄하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self로 표시됩니다. 값은 하나의 숫자를 저장하고 변환합니다.ToString는 메시지용으로만 변환합니다.

```csharp
var value = UO.GetHP();
UO.Print("GetHP: " + Convert.ToString(value));
```

<a name="uo-gethp-2-확인-또는-계산-시-값-적용---스크립트-기능"></a>
#### 2. 확인 또는 계산 시 값 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이 필드에 적용된 임계값 또는 계산이 표시됩니다. 조건의 숫자는 서버 제한이 아닌 예시 설정입니다. 최대값으로 나누기 전에 양성 여부를 확인합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetHP();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gethp-3-전체-도우미-기능-readvalue---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 ReadValue - 스크립트 클래스

**매개변수와 실행 흐름:**

- lasttarget — 이전에 선택한 개체; Exists는 가용성을 확인합니다. obj는 ReadValue의 유일한 매개변수입니다. 이 함수는 명령 번호를 변경하지 않고 반환하며 전체 내용이 제공됩니다.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetHP(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-gethp-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-gethp-uogethp--uogethp"></a>
#### `UO.GetHP()` — `UO.GetHP()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](KO-Runtime-Helpers-B#helper-b164bb20724f34d7).
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](KO-Runtime-Helpers-5#helper-598b9c96f2cbf2d3): `GetHP("self")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetHP() => GetHP("self");
```

<a name="uo-gethp-uogethpid--uogethpany"></a>
#### `UO.GetHP(id)` — `UO.GetHP(Any)`

**매개변수:** `id` (Any/Integer/String)

**결과:** `int` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-2#helper-2e7fc7566c0f8715).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](KO-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "gethp": return new InjectionValue(bridge.GetHP(Arg(0, bridge.Self)));
```

<a name="uo-gethp-uogethpid--uogethpinteger"></a>
#### `UO.GetHP(id)` — `UO.GetHP(Integer)`

**매개변수:** `id` (Any/Integer/String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](KO-Runtime-Helpers-9#helper-9edd066e9d76d807).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](KO-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetHP(int id) => bridge.GetHP(id);
```

<a name="uo-gethp-uogethpid--uogethpstring"></a>
#### `UO.GetHP(id)` — `UO.GetHP(String)`

**매개변수:** `id` (Any/Integer/String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](KO-Runtime-Helpers-5#helper-598b9c96f2cbf2d3).
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](KO-Runtime-Helpers-9#helper-9edd066e9d76d807): `GetHP(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetHP(string id) => GetHP(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gethidden"></a>
## UO.GetHidden

[Українська](UO-Topic-character-Part-2#uo-gethidden) · [Русский](RU-UO-Topic-character-Part-2#uo-gethidden) · [English](EN-UO-Topic-character-Part-2#uo-gethidden) · [Deutsch](DE-UO-Topic-character-Part-2#uo-gethidden) · [Français](FR-UO-Topic-character-Part-2#uo-gethidden) · [Italiano](IT-UO-Topic-character-Part-2#uo-gethidden) · [Español](ES-UO-Topic-character-Part-2#uo-gethidden) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-gethidden) · [日本語](JA-UO-Topic-character-Part-2#uo-gethidden) · [한국어](KO-UO-Topic-character-Part-2#uo-gethidden)

<a name="uo-gethidden-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetHidden();
int UO.GetHidden(object? value);
```

캐릭터의 스텔스를 테스트합니다.

<a name="uo-gethidden-매개변수"></a>
### 매개변수

- `value` — 표시된 형식의 선택적 개체: serial 숫자/16진수 문자열, self, lasttarget 또는 등록된 이름 AddObject. 이것은 type가 아닙니다. 논쟁 없이 self을 읽으세요. 일부 형식의 알 수 없는 텍스트로 인해 변환 오류가 발생합니다. 전화하기 전에 이름을 확인하세요.

<a name="uo-gethidden-반환값"></a>
### 반환값

숫자 플래그 int: 1(조건 충족), 0(조건 충족되지 않음). 이것은 숫자 플래그입니다. C#에서 결과를 확인하세요!= 0 또는 결과 == 0입니다. int와 true/false 및 if(결과)를 직접 비교하는 것은 허용되지 않습니다. 1 - mobile에는 IsHidden이 있고, 0에는 플래그가 없거나 mobile가 없습니다. 이것은 벽 뒤의 가시성이 아닌 서버 플래그입니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="uo-gethidden-동작"></a>
### 동작

- 로컬 모델을 읽습니다. 대상을 열지 않고, 상태를 요청하지 않으며, 플래그를 변경하지 않으며, 패킷을 보내지 않습니다. 삭제된 개체는 해당 항목이 사전에서 삭제되기 전에도 누락된 것으로 간주됩니다.
- 결과는 별도의 독서입니다. Exists와 다음 도전 사이에 세상이 바뀔 수도 있습니다. 여러 쿼리는 원자성 스냅샷을 형성하지 않습니다.

<a name="uo-gethidden-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-gethidden-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetHidden();
UO.Print("GetHidden: " + Convert.ToString(result));
```

<a name="uo-gethidden-1-자신의-상태를-확인하세요---직접-스크립트"></a>
#### 1. 자신의 상태를 확인하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 빈 괄호는 self로 읽습니다. active는 결과를 한 번 저장합니다. true 및 false는 두 개의 분기를 정의합니다. Print 예시 메시지만 표시됩니다.

```csharp
var active = UO.GetHidden();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gethidden-2-선택한-개체-및-전체-기능-readstate---스크립트-기능"></a>
#### 2. 선택한 개체 및 전체 기능 ReadState - 스크립트 기능

**매개변수와 실행 흐름:**

- lasttarget – 이전에 선택한 개체. Exists는 존재 여부를 확인합니다. obj가 유일한 매개변수 ReadState입니다. 이 함수는 수정 없이 명령 결과를 반환합니다. 해당 정의는 복사된 코드에 포함되어 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.GetHidden(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gethidden-3-05초-만에-변경-사항-확인---스크립트-클래스"></a>
#### 3. 0.5초 만에 변경 사항 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 인수가 없는 두 번의 호출은 self, UO.Wait(500)를 읽고 500 밀리초를 설정합니다. 두 이미지가 비교됩니다. 중간 전환을 건너뛸 수 있습니다. 끝없는 기다림은 없습니다.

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
        var before = UO.GetHidden();
        await Delay(500);
        var after = UO.GetHidden();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-gethidden-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-gethidden-uogethidden--uogethidden"></a>
#### `UO.GetHidden()` — `UO.GetHidden()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetHidden]`](KO-Runtime-Helpers-F#helper-fb415a648c9de4cd).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-D#helper-d11307f8bb1ac9c9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](KO-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Hidden(serial)
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="uo-gethidden-uogethiddenvalue--uogethiddenany"></a>
#### `UO.GetHidden(value)` — `UO.GetHidden(Any)`

**매개변수:** `value` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetHidden]`](KO-Runtime-Helpers-F#helper-fb415a648c9de4cd).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-6#helper-6b134ee3752c3ee2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](KO-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Hidden(serial)
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getint"></a>
## UO.GetInt

[Українська](UO-Topic-character-Part-2#uo-getint) · [Русский](RU-UO-Topic-character-Part-2#uo-getint) · [English](EN-UO-Topic-character-Part-2#uo-getint) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getint) · [Français](FR-UO-Topic-character-Part-2#uo-getint) · [Italiano](IT-UO-Topic-character-Part-2#uo-getint) · [Español](ES-UO-Topic-character-Part-2#uo-getint) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getint) · [日本語](JA-UO-Topic-character-Part-2#uo-getint) · [한국어](KO-UO-Topic-character-Part-2#uo-getint)

<a name="uo-getint-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetInt();
int UO.GetInt(object? objID);
```

캐릭터의 현재 지능(Intelligence, INT)을 읽어옵니다.

<a name="uo-getint-매개변수"></a>
### 매개변수

- `objID` — 하나의 인수(serial 문자 번호, 10진수/0x 16진수 문자열, "self", "lasttarget" 또는 이름 AddObject)가 포함된 표시된 형식의 ObjID입니다. graphic/type 이외의 개체를 선택합니다. 인수가 없으면 현재 문자를 읽습니다.

<a name="uo-getint-반환값"></a>
### 반환값

int — 클라이언트 모델의 현재 통계 포인트, 0..65535; 백분율, ID, 스킬, 잠금 모드 또는 bool가 아닙니다. 0는 누락/삭제된 문자 또는 접근할 수 없는 객체를 의미하기도 합니다. == true가 아닌 수치 요구 사항과 비교하십시오. 이는 스텟 한도나 수정 없이 보장된 기본 값이 아닙니다.

<a name="uo-getint-동작"></a>
### 동작

- self의 경우 (), 명시적 개체의 경우 (ObjID)가 지원됩니다. 다른 선택적 인수는 없습니다.
- Player를 읽습니다.Intelligence Player가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 존재하는 죽은 캐릭터는 제거된 개체가 아닙니다. 스텟은 HP, 마나, 체력으로 계산되지 않습니다.
- GetStr/GetInt/GetDex ObjID를 수락합니다. PlayerMobile 데이터는 self에서만 사용할 수 있습니다. 다른 serial - 0의 경우, 로드된 mobile의 경우에도 마찬가지입니다. 다른 사람의 특성은 대체되거나 추측되지 않습니다.
- Invoke는 스크립트로 대기를 취소하는 기능을 통해 게임 스트림에서 읽기를 수행합니다. 상태를 쿼리하지 않으며, 대상을 열지 않으며, 패킷을 보내지 않으며, 특성을 변경하지 않으며 지연을 추가하지 않습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.
- C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요. `UO.Int()`, `UO.Intelligence()`, `UO.GetInt()`, `UO.GetIntelligence()`.
- ExecuteClientApiCompatibility.Arg는 먼저 개체 이름을 확인한 다음 숫자를 변환합니다. 알 수 없는 숫자가 아닌 문자열로 인해 대상이 아닌 변환 오류가 발생합니다. double은 int로 줄어들고, Array/void는 0로 줄어듭니다. 문자를 선택하려면 이러한 변환이 아닌 올바른 serial를 사용하세요.

<a name="uo-getint-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getint-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetInt();
UO.Print("GetInt: " + Convert.ToString(result));
```

<a name="uo-getint-1-포인트-읽기-및-표시---직접-스크립트"></a>
#### 1. 포인트 읽기 및 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- value는 숫자 결과를 저장합니다. 변환합니다.ToString 잡지용으로 포맷합니다. 논쟁이나 캐릭터 행동이 없습니다.

```csharp
var value = UO.GetInt();
UO.Print("Intelligence: " + Convert.ToString(value));
```

<a name="uo-getint-2-두-이미지-비교---스크립트-기능"></a>
#### 2. 두 이미지 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 별도의 1000 ms 전후; UO.Wait 예시에 추가되었습니다. Change=after-before는 양수, 0 또는 음수일 수 있습니다. 그 자체로는 모든 중간 업데이트와 월드 종료를 구분하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetInt();
    await Delay(1000);
    var after = UO.GetInt();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getint-3-완전한-요구사항-검증-기능---스크립트-클래스"></a>
#### 3. 완전한 요구사항 검증 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 최소=80는 클라이언트 제한이 아닌 요구 사항의 예입니다. AttributeAtLeast(최소)는 누락된 문자를 거부하고 특성을 한 번 읽고 bool를 반환합니다: true 또는 >= 최소인 경우 false. 논리적 의미는 특성 자체가 아닌 비교에 의해 부여됩니다.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetInt();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-getint-4-serial-및-개체-이름으로-문자-선택---직접-스크립트"></a>
#### 4. serial 및 개체 이름으로 문자 선택 - 직접 스크립트

**매개변수와 실행 흐름:**

- id는 type가 아니라 UO.Self()의 결과입니다. AddObject는 두 번째 인수가 지정되었기 때문에 ID를 범위 없이 statSubject로 저장합니다. 두 호출 모두 동일한 문자를 선택하지만 판독값은 원자적이지 않습니다.

```csharp
var id = UO.Self();
if (Truth(id != 0))
{
    UO.AddObject("statSubject", id);
    var direct = UO.GetInt(id);
    var byName = UO.GetInt("statSubject");
    UO.Print("Direct: " + Convert.ToString(direct) + "; alias: " + Convert.ToString(byName));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getint-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getint-uogetint--uogetint"></a>
#### `UO.GetInt()` — `UO.GetInt()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetInt]`](KO-Runtime-Helpers-3#helper-32d7aea6182bd4ef).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](KO-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.Intelligence
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="uo-getint-uogetintobjid--uogetintany"></a>
#### `UO.GetInt(objID)` — `UO.GetInt(Any)`

**매개변수:** `objID` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-7#helper-7cb9ade25d5acaf0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIntelligence`](KO-Runtime-Helpers-D#helper-d4242322ce171f1b): `bridge.GetIntelligence(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](KO-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getint": return new InjectionValue(arguments.Length > 0 ? bridge.GetIntelligence(Arg(0)) : bridge.Intelligence);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getintelligence"></a>
## UO.GetIntelligence

[Українська](UO-Topic-character-Part-2#uo-getintelligence) · [Русский](RU-UO-Topic-character-Part-2#uo-getintelligence) · [English](EN-UO-Topic-character-Part-2#uo-getintelligence) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getintelligence) · [Français](FR-UO-Topic-character-Part-2#uo-getintelligence) · [Italiano](IT-UO-Topic-character-Part-2#uo-getintelligence) · [Español](ES-UO-Topic-character-Part-2#uo-getintelligence) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getintelligence) · [日本語](JA-UO-Topic-character-Part-2#uo-getintelligence) · [한국어](KO-UO-Topic-character-Part-2#uo-getintelligence)

<a name="uo-getintelligence-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetIntelligence();
```

캐릭터의 현재 지능(Intelligence, INT)을 읽어옵니다.

<a name="uo-getintelligence-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-getintelligence-반환값"></a>
### 반환값

int — 클라이언트 모델의 현재 통계 포인트, 0..65535; 백분율, ID, 스킬, 잠금 모드 또는 bool가 아닙니다. 0는 누락/삭제된 문자 또는 접근할 수 없는 객체를 의미하기도 합니다. == true가 아닌 수치 요구 사항과 비교하십시오. 이는 스텟 한도나 수정 없이 보장된 기본 값이 아닙니다.

<a name="uo-getintelligence-동작"></a>
### 동작

- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- Player를 읽습니다.Intelligence Player가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 존재하는 죽은 캐릭터는 제거된 개체가 아닙니다. 스텟은 HP, 마나, 체력으로 계산되지 않습니다.
- GetStr/GetInt/GetDex ObjID를 수락합니다. PlayerMobile 데이터는 self에서만 사용할 수 있습니다. 다른 serial - 0의 경우, 로드된 mobile의 경우에도 마찬가지입니다. 다른 사람의 특성은 대체되거나 추측되지 않습니다.
- Invoke는 스크립트로 대기를 취소하는 기능을 통해 게임 스트림에서 읽기를 수행합니다. 상태를 쿼리하지 않으며, 대상을 열지 않으며, 패킷을 보내지 않으며, 특성을 변경하지 않으며 지연을 추가하지 않습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.
- C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요. `UO.Int()`, `UO.Intelligence()`, `UO.GetInt()`, `UO.GetIntelligence()`.

<a name="uo-getintelligence-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getintelligence-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetIntelligence();
UO.Print("GetIntelligence: " + Convert.ToString(result));
```

<a name="uo-getintelligence-1-포인트-읽기-및-표시---직접-스크립트"></a>
#### 1. 포인트 읽기 및 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- value는 숫자 결과를 저장합니다. 변환합니다.ToString 잡지용으로 포맷합니다. 논쟁이나 캐릭터 행동이 없습니다.

```csharp
var value = UO.GetIntelligence();
UO.Print("Intelligence: " + Convert.ToString(value));
```

<a name="uo-getintelligence-2-두-이미지-비교---스크립트-기능"></a>
#### 2. 두 이미지 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 별도의 1000 ms 전후; UO.Wait 예시에 추가되었습니다. Change=after-before는 양수, 0 또는 음수일 수 있습니다. 그 자체로는 모든 중간 업데이트와 월드 종료를 구분하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetIntelligence();
    await Delay(1000);
    var after = UO.GetIntelligence();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getintelligence-3-완전한-요구사항-검증-기능---스크립트-클래스"></a>
#### 3. 완전한 요구사항 검증 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 최소=80는 클라이언트 제한이 아닌 요구 사항의 예입니다. AttributeAtLeast(최소)는 누락된 문자를 거부하고 특성을 한 번 읽고 bool를 반환합니다: true 또는 >= 최소인 경우 false. 논리적 의미는 특성 자체가 아닌 비교에 의해 부여됩니다.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetIntelligence();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getintelligence-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getintelligence-uogetintelligence--uogetintelligence"></a>
#### `UO.GetIntelligence()` — `UO.GetIntelligence()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetIntelligence]`](KO-Runtime-Helpers-6#helper-6b9b014aeeb20658).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](KO-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.Intelligence
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getlife"></a>
## UO.GetLife

[Українська](UO-Topic-character-Part-2#uo-getlife) · [Русский](RU-UO-Topic-character-Part-2#uo-getlife) · [English](EN-UO-Topic-character-Part-2#uo-getlife) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getlife) · [Français](FR-UO-Topic-character-Part-2#uo-getlife) · [Italiano](IT-UO-Topic-character-Part-2#uo-getlife) · [Español](ES-UO-Topic-character-Part-2#uo-getlife) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getlife) · [日本語](JA-UO-Topic-character-Part-2#uo-getlife) · [한국어](KO-UO-Topic-character-Part-2#uo-getlife)

<a name="uo-getlife-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetLife();
```

로컬 모델에서 현재 상태를 읽습니다.

<a name="uo-getlife-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-getlife-반환값"></a>
### 반환값

int는 bool나 백분율이 아닌 Hits 필드의 값입니다. 0는 실제 값이거나 누락된 데이터를 나타낼 수 있습니다. 최대값 0은 제수로 사용할 수 없습니다. 다른 사람의 mobile의 경우 의미가 알려지지 않았을 수 있습니다. HP/HitsMax에는 정확한 포인트 대신 상대적인 서버 규모가 포함될 수 있습니다. HP=0는 사망을 증명하지 않습니다. 이에 대한 Dead/IsDead이 있습니다.

<a name="uo-getlife-동작"></a>
### 동작

- 이 명령은 상태를 열지 않으며 서버 업데이트를 요청하지 않습니다. 클라이언트는 이미 로드된 데이터만 읽습니다. 특성을 변경하지 않으며 패킷을 보내지 않습니다.
- 결과는 별도의 독서입니다. Exists와 다음 도전 사이에 세상이 바뀔 수도 있습니다. 여러 쿼리는 원자성 스냅샷을 형성하지 않습니다.
- 객체를 읽을 때 World.Get은 누락된 또는 IsDestroyed를 거부하고 결과는 0입니다. HP/HitsMax는 이러한 필드가 있는 항목을 포함하여 엔터티에서 읽습니다. Mana/Stamina - 모바일 전용입니다. 논쟁 없이 self을 읽으세요. 매개변수가 없는 동일한 이름의 변형이 반드시 ID를 포함한 변형을 가질 필요는 없습니다. 서명을 참조하세요.
- 인수 없이 읽으면 누락되거나 파괴된 플레이어에 대해 0도 반환됩니다. 이는 World.Get을 통한 형식뿐만 아니라 직접 Mana/Stamina 및 최대값에 적용됩니다. 현재 죽은 캐릭터는 값을 유지할 수 있습니다.

<a name="uo-getlife-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getlife-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetLife();
UO.Print("GetLife: " + Convert.ToString(result));
```

<a name="uo-getlife-1-캐릭터의-가치를-인쇄하세요---직접-스크립트"></a>
#### 1. 캐릭터의 가치를 인쇄하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self로 표시됩니다. 값은 하나의 숫자를 저장하고 변환합니다.ToString는 메시지용으로만 변환합니다.

```csharp
var value = UO.GetLife();
UO.Print("GetLife: " + Convert.ToString(value));
```

<a name="uo-getlife-2-확인-또는-계산-시-값-적용---스크립트-기능"></a>
#### 2. 확인 또는 계산 시 값 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이 필드에 적용된 임계값 또는 계산이 표시됩니다. 조건의 숫자는 서버 제한이 아닌 예시 설정입니다. 최대값으로 나누기 전에 양성 여부를 확인합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetLife();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlife-3-전체-도우미-기능-readvalue---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 ReadValue - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이 이름에는 ID 형식이 없습니다. ReadValue 매개변수가 없으면 self를 읽습니다. 두 호출은 UO.Wait(1000)로 구분됩니다. 두 개의 스냅샷을 비교하면 중간 변경 사항이 누락될 수 있습니다.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.GetLife();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getlife-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getlife-uogetlife--uogetlife"></a>
#### `UO.GetLife()` — `UO.GetLife()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetLife]`](KO-Runtime-Helpers-1#helper-12c2c25ce65e439f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](KO-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetHP(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getluck"></a>
## UO.GetLuck

[Українська](UO-Topic-character-Part-2#uo-getluck) · [Русский](RU-UO-Topic-character-Part-2#uo-getluck) · [English](EN-UO-Topic-character-Part-2#uo-getluck) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getluck) · [Français](FR-UO-Topic-character-Part-2#uo-getluck) · [Italiano](IT-UO-Topic-character-Part-2#uo-getluck) · [Español](ES-UO-Topic-character-Part-2#uo-getluck) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getluck) · [日本語](JA-UO-Topic-character-Part-2#uo-getluck) · [한국어](KO-UO-Topic-character-Part-2#uo-getluck)

<a name="uo-getluck-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetLuck();
```

캐릭터의 상태 카운터(행운 포인트)를 읽습니다.

<a name="uo-getluck-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-getluck-반환값"></a>
### 반환값

int — 행운 포인트, 클라이언트 모델의 0..65535. 0는 실제 값이거나, 데이터가 없거나, 누락/파괴된 플레이어일 수 있습니다. 이는 bool, ID 또는 type가 아닌 수량입니다. 1는 성공이 아니라 하나의 단위를 의미합니다. 이 명령은 개체를 반복하지 않으며 배열을 반환하지 않습니다.

<a name="uo-getluck-동작"></a>
### 동작

- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- 게임 스레드에서 읽으면 Player가 필요합니다.Luck 현재 플레이어가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 장비가 정렬되지 않고, 보너스가 다시 계산되지 않으며, 상태가 요청되지 않으며, 업데이트를 기다리지 않습니다. 현재 유령은 파괴된 플레이어와 동일하지 않습니다.
- Luck 상태 type >= 4에서 UInt16으로 저장된 서버 행운 포인트를 읽습니다. 이는 백분율, 임의의 숫자 또는 전리품 품질을 보장하지 않습니다. 읽을 때 클라이언트는 드롭률을 계산하지 않으며 장비 보너스를 추가하지 않습니다.
- CharacterStatus는 업데이트하기 전에 필요한 본문을 확인합니다. Weight는 자체 확장 상태인 슬롯 - type 3, Luck - type 4, 서버 WeightMax - type 5에서 사용할 수 있습니다. 선택적 카운터가 없는 컴팩트/오래된 패키지는 이전 캐시를 그대로 유지합니다. 새 플레이어는 처음부터 시작됩니다. 통화는 새로운 상태를 받았다는 것을 증명하지 않습니다.
- 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다. C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.

<a name="uo-getluck-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getluck-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetLuck();
UO.Print("GetLuck: " + Convert.ToString(result));
```

<a name="uo-getluck-1-저장된-카운터-표시---직접-스크립트"></a>
#### 1. 저장된 카운터 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- value는 자신의 문자에 대한 인수 없는 호출을 한 번 저장합니다. Convert.ToString는 의미를 변경하지 않고 로그 번호의 형식을 지정합니다.

```csharp
var value = UO.GetLuck();
UO.Print("Luck: " + Convert.ToString(value));
```

<a name="uo-getluck-2-변화-관찰---스크립트-기능"></a>
#### 2. 변화 관찰 - 스크립트 기능

**매개변수와 실행 흐름:**

- UO.Wait(500)는 500 밀리초 단위로 전후를 구분합니다. 차이는 양수, 0 또는 음수일 수 있습니다. 중간 업데이트 및 캐릭터 변경은 생략될 수 있습니다. 일시 정지가 그 예입니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetLuck();
    await Delay(500);
    var after = UO.GetLuck();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getluck-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- LuckAtLeast(최소) 숫자 요구 사항을 받습니다. 1000는 예시이지 한도나 비율이 아닙니다. 플레이어 부재를 거부하고 행운을 한 번 읽고 bool: true 또는 false 값 >= 최소값으로 반환합니다. 행운 자체는 bool가 아닙니다. 캐시된 포인트를 비교하여 전리품 드롭을 예측하지 않습니다.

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
        if (Truth(Truth(LuckAtLeast(1000)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic LuckAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetLuck();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getluck-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getluck-uogetluck--uogetluck"></a>
#### `UO.GetLuck()` — `UO.GetLuck()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetLuck]`](KO-Runtime-Helpers-A#helper-ab80724025fec0e7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Luck`](KO-Runtime-Helpers-E#helper-e85e223d751ec801): `bridge.Luck`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.Luck
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmana"></a>
## UO.GetMana

[Українська](UO-Topic-character-Part-2#uo-getmana) · [Русский](RU-UO-Topic-character-Part-2#uo-getmana) · [English](EN-UO-Topic-character-Part-2#uo-getmana) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getmana) · [Français](FR-UO-Topic-character-Part-2#uo-getmana) · [Italiano](IT-UO-Topic-character-Part-2#uo-getmana) · [Español](ES-UO-Topic-character-Part-2#uo-getmana) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getmana) · [日本語](JA-UO-Topic-character-Part-2#uo-getmana) · [한국어](KO-UO-Topic-character-Part-2#uo-getmana)

<a name="uo-getmana-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetMana();
dynamic UO.GetMana(object? objID);
```

로컬 모델에서 현재 마나를 읽습니다.

<a name="uo-getmana-매개변수"></a>
### 매개변수

- `objID` — 표시된 형식의 선택적 개체: serial 숫자/16진수 문자열, self, lasttarget 또는 등록된 이름 AddObject. 이것은 type가 아닙니다. 논쟁 없이 self을 읽으세요. 일부 형식의 알 수 없는 텍스트로 인해 변환 오류가 발생합니다. 전화하기 전에 이름을 확인하세요.

<a name="uo-getmana-반환값"></a>
### 반환값

int는 백분율이나 bool가 아닌 Mana 필드의 값입니다. 0는 실제 값이거나 누락된 데이터를 나타낼 수 있습니다. 최대값 0은 제수로 사용할 수 없습니다. 다른 사람의 mobile의 경우 의미가 알려지지 않았을 수 있습니다. HP/HitsMax에는 정확한 포인트 대신 상대적인 서버 규모가 포함될 수 있습니다. HP=0는 사망을 증명하지 않습니다. Dead/IsDead가 있습니다.

<a name="uo-getmana-동작"></a>
### 동작

- 이 명령은 상태를 열지 않으며 서버 업데이트를 요청하지 않습니다. 클라이언트는 이미 로드된 데이터만 읽습니다. 특성을 변경하지 않으며 패킷을 보내지 않습니다.
- 결과는 별도의 독서입니다. Exists와 다음 도전 사이에 세상이 바뀔 수도 있습니다. 여러 쿼리는 원자성 스냅샷을 형성하지 않습니다.
- 객체를 읽을 때 World.Get은 누락된 또는 IsDestroyed를 거부하고 결과는 0입니다. HP/HitsMax는 이러한 필드가 있는 항목을 포함하여 엔터티에서 읽습니다. Mana/Stamina - 모바일 전용입니다. 논쟁 없이 self을 읽으세요. 매개변수가 없는 동일한 이름의 변형이 반드시 ID를 포함한 변형을 가질 필요는 없습니다. 서명을 참조하세요.
- 인수 없이 읽으면 누락되거나 파괴된 플레이어에 대해 0도 반환됩니다. 이는 World.Get을 통한 형식뿐만 아니라 직접 Mana/Stamina 및 최대값에 적용됩니다. 현재 죽은 캐릭터는 값을 유지할 수 있습니다.

<a name="uo-getmana-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getmana-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetMana();
UO.Print("GetMana: " + Convert.ToString(result));
```

<a name="uo-getmana-1-캐릭터의-가치를-인쇄하세요---직접-스크립트"></a>
#### 1. 캐릭터의 가치를 인쇄하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self로 표시됩니다. 값은 하나의 숫자를 저장하고 변환합니다.ToString는 메시지용으로만 변환합니다.

```csharp
var value = UO.GetMana();
UO.Print("GetMana: " + Convert.ToString(value));
```

<a name="uo-getmana-2-확인-또는-계산-시-값-적용---스크립트-기능"></a>
#### 2. 확인 또는 계산 시 값 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이 필드에 적용된 임계값 또는 계산이 표시됩니다. 조건의 숫자는 서버 제한이 아닌 예시 설정입니다. 최대값으로 나누기 전에 양성 여부를 확인합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetMana();
    if (Truth(value >= 10))
    {
        UO.Print("At least ten mana points are known");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmana-3-전체-도우미-기능-readvalue---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 ReadValue - 스크립트 클래스

**매개변수와 실행 흐름:**

- lasttarget — 이전에 선택한 개체; Exists는 가용성을 확인합니다. obj는 ReadValue의 유일한 매개변수입니다. 이 함수는 명령 번호를 변경하지 않고 반환하며 전체 내용이 제공됩니다.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetMana(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmana-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getmana-uogetmana--uogetmana"></a>
#### `UO.GetMana()` — `UO.GetMana()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMana]`](KO-Runtime-Helpers-9#helper-99588d78f0b610ed).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`](KO-Runtime-Helpers-3#helper-3233fd8bd13bf59f): `bridge.Mana`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.Mana
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="uo-getmana-uogetmanaobjid--uogetmanaany"></a>
#### `UO.GetMana(objID)` — `UO.GetMana(Any)`

**매개변수:** `objID` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-8#helper-80354b79a52f9eac).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMana`](KO-Runtime-Helpers-1#helper-155ae2b4d7d0e9b1): `bridge.GetMana(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`](KO-Runtime-Helpers-3#helper-3233fd8bd13bf59f): `bridge.Mana`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getmana": return new InjectionValue(arguments.Length > 0 ? bridge.GetMana(Arg(0)) : bridge.Mana);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmaxhp"></a>
## UO.GetMaxHP

[Українська](UO-Topic-character-Part-2#uo-getmaxhp) · [Русский](RU-UO-Topic-character-Part-2#uo-getmaxhp) · [English](EN-UO-Topic-character-Part-2#uo-getmaxhp) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getmaxhp) · [Français](FR-UO-Topic-character-Part-2#uo-getmaxhp) · [Italiano](IT-UO-Topic-character-Part-2#uo-getmaxhp) · [Español](ES-UO-Topic-character-Part-2#uo-getmaxhp) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getmaxhp) · [日本語](JA-UO-Topic-character-Part-2#uo-getmaxhp) · [한국어](KO-UO-Topic-character-Part-2#uo-getmaxhp)

<a name="uo-getmaxhp-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetMaxHP();
int UO.GetMaxHP(object? id);
```

로컬 모델에서 최대 상태를 읽습니다.

<a name="uo-getmaxhp-매개변수"></a>
### 매개변수

- `id` — 표시된 형식의 선택적 개체: serial 숫자/16진수 문자열, self, lasttarget 또는 등록된 이름 AddObject. 이것은 type가 아닙니다. 논쟁 없이 self을 읽으세요. 일부 형식의 알 수 없는 텍스트로 인해 변환 오류가 발생합니다. 전화하기 전에 이름을 확인하세요.

<a name="uo-getmaxhp-반환값"></a>
### 반환값

int는 백분율이나 bool가 아닌 HitsMax 필드의 값입니다. 0는 실제 값이거나 누락된 데이터를 나타낼 수 있습니다. 최대값 0은 제수로 사용할 수 없습니다. 다른 사람의 mobile의 경우 의미가 알려지지 않았을 수 있습니다. HP/HitsMax에는 정확한 포인트 대신 상대적인 서버 규모가 포함될 수 있습니다. HP=0는 사망을 증명하지 않습니다. Dead/IsDead가 있습니다.

<a name="uo-getmaxhp-동작"></a>
### 동작

- 이 명령은 상태를 열지 않으며 서버 업데이트를 요청하지 않습니다. 클라이언트는 이미 로드된 데이터만 읽습니다. 특성을 변경하지 않으며 패킷을 보내지 않습니다.
- 결과는 별도의 독서입니다. Exists와 다음 도전 사이에 세상이 바뀔 수도 있습니다. 여러 쿼리는 원자성 스냅샷을 형성하지 않습니다.
- 객체를 읽을 때 World.Get은 누락된 또는 IsDestroyed를 거부하고 결과는 0입니다. HP/HitsMax는 이러한 필드가 있는 항목을 포함하여 엔터티에서 읽습니다. Mana/Stamina - 모바일 전용입니다. 논쟁 없이 self을 읽으세요. 매개변수가 없는 동일한 이름의 변형이 반드시 ID를 포함한 변형을 가질 필요는 없습니다. 서명을 참조하세요.
- 인수 없이 읽으면 누락되거나 파괴된 플레이어에 대해 0도 반환됩니다. 이는 World.Get을 통한 형식뿐만 아니라 직접 Mana/Stamina 및 최대값에 적용됩니다. 현재 죽은 캐릭터는 값을 유지할 수 있습니다.

<a name="uo-getmaxhp-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getmaxhp-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetMaxHP();
UO.Print("GetMaxHP: " + Convert.ToString(result));
```

<a name="uo-getmaxhp-1-캐릭터의-가치를-인쇄하세요---직접-스크립트"></a>
#### 1. 캐릭터의 가치를 인쇄하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self로 표시됩니다. 값은 하나의 숫자를 저장하고 변환합니다.ToString는 메시지용으로만 변환합니다.

```csharp
var value = UO.GetMaxHP();
UO.Print("GetMaxHP: " + Convert.ToString(value));
```

<a name="uo-getmaxhp-2-확인-또는-계산-시-값-적용---스크립트-기능"></a>
#### 2. 확인 또는 계산 시 값 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이 필드에 적용된 임계값 또는 계산이 표시됩니다. 조건의 숫자는 서버 제한이 아닌 예시 설정입니다. 최대값으로 나누기 전에 양성 여부를 확인합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetMaxHP();
    if (Truth(value > 0))
    {
        UO.Print("Known HP percent: " + Convert.ToString(UO.GetHP() * 100 / value));
    }
    else
    {
        UO.Print("HP maximum unavailable");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmaxhp-3-전체-도우미-기능-readvalue---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 ReadValue - 스크립트 클래스

**매개변수와 실행 흐름:**

- lasttarget — 이전에 선택한 개체; Exists는 가용성을 확인합니다. obj는 ReadValue의 유일한 매개변수입니다. 이 함수는 명령 번호를 변경하지 않고 반환하며 전체 내용이 제공됩니다.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetMaxHP(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmaxhp-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getmaxhp-uogetmaxhp--uogetmaxhp"></a>
#### `UO.GetMaxHP()` — `UO.GetMaxHP()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetMaxHP`](KO-Runtime-Helpers-E#helper-ebc128cac63c03e4).
- [`InjectionScript.Runtime.InjectionApiUO.GetMaxHP`](KO-Runtime-Helpers-B#helper-bcc512da59f1e98f): `GetMaxHP("self")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetMaxHP() => GetMaxHP("self");
```

<a name="uo-getmaxhp-uogetmaxhpid--uogetmaxhpany"></a>
#### `UO.GetMaxHP(id)` — `UO.GetMaxHP(Any)`

**매개변수:** `id` (Any/Integer/String)

**결과:** `int` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-2#helper-219b571561e31f7c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](KO-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getmaxhp": return new InjectionValue(bridge.GetMaxHP(Arg(0, bridge.Self)));
```

<a name="uo-getmaxhp-uogetmaxhpid--uogetmaxhpinteger"></a>
#### `UO.GetMaxHP(id)` — `UO.GetMaxHP(Integer)`

**매개변수:** `id` (Any/Integer/String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetMaxHP`](KO-Runtime-Helpers-9#helper-9e920aba57bdf223).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](KO-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetMaxHP(int id) => bridge.GetMaxHP(id);
```

<a name="uo-getmaxhp-uogetmaxhpid--uogetmaxhpstring"></a>
#### `UO.GetMaxHP(id)` — `UO.GetMaxHP(String)`

**매개변수:** `id` (Any/Integer/String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetMaxHP`](KO-Runtime-Helpers-B#helper-bcc512da59f1e98f).
- [`InjectionScript.Runtime.InjectionApiUO.GetMaxHP`](KO-Runtime-Helpers-9#helper-9e920aba57bdf223): `GetMaxHP(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetMaxHP(string id) => GetMaxHP(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmaxlife"></a>
## UO.GetMaxLife

[Українська](UO-Topic-character-Part-2#uo-getmaxlife) · [Русский](RU-UO-Topic-character-Part-2#uo-getmaxlife) · [English](EN-UO-Topic-character-Part-2#uo-getmaxlife) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getmaxlife) · [Français](FR-UO-Topic-character-Part-2#uo-getmaxlife) · [Italiano](IT-UO-Topic-character-Part-2#uo-getmaxlife) · [Español](ES-UO-Topic-character-Part-2#uo-getmaxlife) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getmaxlife) · [日本語](JA-UO-Topic-character-Part-2#uo-getmaxlife) · [한국어](KO-UO-Topic-character-Part-2#uo-getmaxlife)

<a name="uo-getmaxlife-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetMaxLife();
```

로컬 모델에서 최대 상태를 읽습니다.

<a name="uo-getmaxlife-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-getmaxlife-반환값"></a>
### 반환값

int는 백분율이나 bool가 아닌 HitsMax 필드의 값입니다. 0는 실제 값이거나 누락된 데이터를 나타낼 수 있습니다. 최대값 0은 제수로 사용할 수 없습니다. 다른 사람의 mobile의 경우 의미가 알려지지 않았을 수 있습니다. HP/HitsMax에는 정확한 포인트 대신 상대적인 서버 규모가 포함될 수 있습니다. HP=0는 사망을 증명하지 않습니다. Dead/IsDead가 있습니다.

<a name="uo-getmaxlife-동작"></a>
### 동작

- 이 명령은 상태를 열지 않으며 서버 업데이트를 요청하지 않습니다. 클라이언트는 이미 로드된 데이터만 읽습니다. 특성을 변경하지 않으며 패킷을 보내지 않습니다.
- 결과는 별도의 독서입니다. Exists와 다음 도전 사이에 세상이 바뀔 수도 있습니다. 여러 쿼리는 원자성 스냅샷을 형성하지 않습니다.
- 객체를 읽을 때 World.Get은 누락된 또는 IsDestroyed를 거부하고 결과는 0입니다. HP/HitsMax는 이러한 필드가 있는 항목을 포함하여 엔터티에서 읽습니다. Mana/Stamina - 모바일 전용입니다. 논쟁 없이 self을 읽으세요. 매개변수가 없는 동일한 이름의 변형이 반드시 ID를 포함한 변형을 가질 필요는 없습니다. 서명을 참조하세요.
- 인수 없이 읽으면 누락되거나 파괴된 플레이어에 대해 0도 반환됩니다. 이는 World.Get을 통한 형식뿐만 아니라 직접 Mana/Stamina 및 최대값에 적용됩니다. 현재 죽은 캐릭터는 값을 유지할 수 있습니다.

<a name="uo-getmaxlife-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getmaxlife-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetMaxLife();
UO.Print("GetMaxLife: " + Convert.ToString(result));
```

<a name="uo-getmaxlife-1-캐릭터의-가치를-인쇄하세요---직접-스크립트"></a>
#### 1. 캐릭터의 가치를 인쇄하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self로 표시됩니다. 값은 하나의 숫자를 저장하고 변환합니다.ToString는 메시지용으로만 변환합니다.

```csharp
var value = UO.GetMaxLife();
UO.Print("GetMaxLife: " + Convert.ToString(value));
```

<a name="uo-getmaxlife-2-확인-또는-계산-시-값-적용---스크립트-기능"></a>
#### 2. 확인 또는 계산 시 값 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이 필드에 적용된 임계값 또는 계산이 표시됩니다. 조건의 숫자는 서버 제한이 아닌 예시 설정입니다. 최대값으로 나누기 전에 양성 여부를 확인합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetMaxLife();
    if (Truth(value > 0))
    {
        UO.Print("Known HP percent: " + Convert.ToString(UO.GetHP() * 100 / value));
    }
    else
    {
        UO.Print("HP maximum unavailable");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmaxlife-3-전체-도우미-기능-readvalue---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 ReadValue - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이 이름에는 ID 형식이 없습니다. ReadValue 매개변수가 없으면 self를 읽습니다. 두 호출은 UO.Wait(1000)로 구분됩니다. 두 개의 스냅샷을 비교하면 중간 변경 사항이 누락될 수 있습니다.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.GetMaxLife();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmaxlife-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getmaxlife-uogetmaxlife--uogetmaxlife"></a>
#### `UO.GetMaxLife()` — `UO.GetMaxLife()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxLife]`](KO-Runtime-Helpers-2#helper-2f88967e5a13c513).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](KO-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetMaxHP(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmaxmana"></a>
## UO.GetMaxMana

[Українська](UO-Topic-character-Part-2#uo-getmaxmana) · [Русский](RU-UO-Topic-character-Part-2#uo-getmaxmana) · [English](EN-UO-Topic-character-Part-2#uo-getmaxmana) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getmaxmana) · [Français](FR-UO-Topic-character-Part-2#uo-getmaxmana) · [Italiano](IT-UO-Topic-character-Part-2#uo-getmaxmana) · [Español](ES-UO-Topic-character-Part-2#uo-getmaxmana) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getmaxmana) · [日本語](JA-UO-Topic-character-Part-2#uo-getmaxmana) · [한국어](KO-UO-Topic-character-Part-2#uo-getmaxmana)

<a name="uo-getmaxmana-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetMaxMana();
dynamic UO.GetMaxMana(object? objID);
```

로컬 모델에서 최대 마나를 읽습니다.

<a name="uo-getmaxmana-매개변수"></a>
### 매개변수

- `objID` — 표시된 형식의 선택적 개체: serial 숫자/16진수 문자열, self, lasttarget 또는 등록된 이름 AddObject. 이것은 type가 아닙니다. 논쟁 없이 self을 읽으세요. 일부 형식의 알 수 없는 텍스트로 인해 변환 오류가 발생합니다. 전화하기 전에 이름을 확인하세요.

<a name="uo-getmaxmana-반환값"></a>
### 반환값

int는 백분율이나 bool가 아닌 ManaMax 필드의 값입니다. 0는 실제 값이거나 누락된 데이터를 나타낼 수 있습니다. 최대값 0은 제수로 사용할 수 없습니다. 다른 사람의 mobile의 경우 의미가 알려지지 않았을 수 있습니다. HP/HitsMax에는 정확한 포인트 대신 상대적인 서버 규모가 포함될 수 있습니다. HP=0는 사망을 증명하지 않습니다. Dead/IsDead가 있습니다.

<a name="uo-getmaxmana-동작"></a>
### 동작

- 이 명령은 상태를 열지 않으며 서버 업데이트를 요청하지 않습니다. 클라이언트는 이미 로드된 데이터만 읽습니다. 특성을 변경하지 않으며 패킷을 보내지 않습니다.
- 결과는 별도의 독서입니다. Exists와 다음 도전 사이에 세상이 바뀔 수도 있습니다. 여러 쿼리는 원자성 스냅샷을 형성하지 않습니다.
- 객체를 읽을 때 World.Get은 누락된 또는 IsDestroyed를 거부하고 결과는 0입니다. HP/HitsMax는 이러한 필드가 있는 항목을 포함하여 엔터티에서 읽습니다. Mana/Stamina - 모바일 전용입니다. 논쟁 없이 self을 읽으세요. 매개변수가 없는 동일한 이름의 변형이 반드시 ID를 포함한 변형을 가질 필요는 없습니다. 서명을 참조하세요.
- 인수 없이 읽으면 누락되거나 파괴된 플레이어에 대해 0도 반환됩니다. 이는 World.Get을 통한 형식뿐만 아니라 직접 Mana/Stamina 및 최대값에 적용됩니다. 현재 죽은 캐릭터는 값을 유지할 수 있습니다.

<a name="uo-getmaxmana-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getmaxmana-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetMaxMana();
UO.Print("GetMaxMana: " + Convert.ToString(result));
```

<a name="uo-getmaxmana-1-캐릭터의-가치를-인쇄하세요---직접-스크립트"></a>
#### 1. 캐릭터의 가치를 인쇄하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self로 표시됩니다. 값은 하나의 숫자를 저장하고 변환합니다.ToString는 메시지용으로만 변환합니다.

```csharp
var value = UO.GetMaxMana();
UO.Print("GetMaxMana: " + Convert.ToString(value));
```

<a name="uo-getmaxmana-2-확인-또는-계산-시-값-적용---스크립트-기능"></a>
#### 2. 확인 또는 계산 시 값 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이 필드에 적용된 임계값 또는 계산이 표시됩니다. 조건의 숫자는 서버 제한이 아닌 예시 설정입니다. 최대값으로 나누기 전에 양성 여부를 확인합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetMaxMana();
    if (Truth(value > 0))
    {
        UO.Print("Mana percent: " + Convert.ToString(UO.Mana() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmaxmana-3-전체-도우미-기능-readvalue---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 ReadValue - 스크립트 클래스

**매개변수와 실행 흐름:**

- lasttarget — 이전에 선택한 개체; Exists는 가용성을 확인합니다. obj는 ReadValue의 유일한 매개변수입니다. 이 함수는 명령 번호를 변경하지 않고 반환하며 전체 내용이 제공됩니다.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetMaxMana(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmaxmana-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getmaxmana-uogetmaxmana--uogetmaxmana"></a>
#### `UO.GetMaxMana()` — `UO.GetMaxMana()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxMana]`](KO-Runtime-Helpers-0#helper-0d404dcbaea10516).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxMana`](KO-Runtime-Helpers-7#helper-761d2d1a6c5d63f8): `bridge.MaxMana`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxMana
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="uo-getmaxmana-uogetmaxmanaobjid--uogetmaxmanaany"></a>
#### `UO.GetMaxMana(objID)` — `UO.GetMaxMana(Any)`

**매개변수:** `objID` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-C#helper-c35942ad08c6c1e4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxMana`](KO-Runtime-Helpers-B#helper-bf70d11a7da50361): `bridge.GetMaxMana(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getmaxmana": return new InjectionValue(bridge.GetMaxMana(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmaxstam"></a>
## UO.GetMaxStam

[Українська](UO-Topic-character-Part-2#uo-getmaxstam) · [Русский](RU-UO-Topic-character-Part-2#uo-getmaxstam) · [English](EN-UO-Topic-character-Part-2#uo-getmaxstam) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getmaxstam) · [Français](FR-UO-Topic-character-Part-2#uo-getmaxstam) · [Italiano](IT-UO-Topic-character-Part-2#uo-getmaxstam) · [Español](ES-UO-Topic-character-Part-2#uo-getmaxstam) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getmaxstam) · [日本語](JA-UO-Topic-character-Part-2#uo-getmaxstam) · [한국어](KO-UO-Topic-character-Part-2#uo-getmaxstam)

<a name="uo-getmaxstam-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetMaxStam();
dynamic UO.GetMaxStam(object? objID);
```

로컬 모델에서 최대 내구성을 읽습니다.

<a name="uo-getmaxstam-매개변수"></a>
### 매개변수

- `objID` — 표시된 형식의 선택적 개체: serial 숫자/16진수 문자열, self, lasttarget 또는 등록된 이름 AddObject. 이것은 type가 아닙니다. 논쟁 없이 self을 읽으세요. 일부 형식의 알 수 없는 텍스트로 인해 변환 오류가 발생합니다. 전화하기 전에 이름을 확인하세요.

<a name="uo-getmaxstam-반환값"></a>
### 반환값

int는 백분율이나 bool가 아닌 StaminaMax 필드의 값입니다. 0는 실제 값이거나 누락된 데이터를 나타낼 수 있습니다. 최대값 0은 제수로 사용할 수 없습니다. 다른 사람의 mobile의 경우 의미가 알려지지 않았을 수 있습니다. HP/HitsMax에는 정확한 포인트 대신 상대적인 서버 규모가 포함될 수 있습니다. HP=0는 사망을 증명하지 않습니다. Dead/IsDead가 있습니다.

<a name="uo-getmaxstam-동작"></a>
### 동작

- 이 명령은 상태를 열지 않으며 서버 업데이트를 요청하지 않습니다. 클라이언트는 이미 로드된 데이터만 읽습니다. 특성을 변경하지 않으며 패킷을 보내지 않습니다.
- 결과는 별도의 독서입니다. Exists와 다음 도전 사이에 세상이 바뀔 수도 있습니다. 여러 쿼리는 원자성 스냅샷을 형성하지 않습니다.
- 객체를 읽을 때 World.Get은 누락된 또는 IsDestroyed를 거부하고 결과는 0입니다. HP/HitsMax는 이러한 필드가 있는 항목을 포함하여 엔터티에서 읽습니다. Mana/Stamina - 모바일 전용입니다. 논쟁 없이 self을 읽으세요. 매개변수가 없는 동일한 이름의 변형이 반드시 ID를 포함한 변형을 가질 필요는 없습니다. 서명을 참조하세요.
- 인수 없이 읽으면 누락되거나 파괴된 플레이어에 대해 0도 반환됩니다. 이는 World.Get을 통한 형식뿐만 아니라 직접 Mana/Stamina 및 최대값에 적용됩니다. 현재 죽은 캐릭터는 값을 유지할 수 있습니다.

<a name="uo-getmaxstam-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getmaxstam-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetMaxStam();
UO.Print("GetMaxStam: " + Convert.ToString(result));
```

<a name="uo-getmaxstam-1-캐릭터의-가치를-인쇄하세요---직접-스크립트"></a>
#### 1. 캐릭터의 가치를 인쇄하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self로 표시됩니다. 값은 하나의 숫자를 저장하고 변환합니다.ToString는 메시지용으로만 변환합니다.

```csharp
var value = UO.GetMaxStam();
UO.Print("GetMaxStam: " + Convert.ToString(value));
```

<a name="uo-getmaxstam-2-확인-또는-계산-시-값-적용---스크립트-기능"></a>
#### 2. 확인 또는 계산 시 값 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이 필드에 적용된 임계값 또는 계산이 표시됩니다. 조건의 숫자는 서버 제한이 아닌 예시 설정입니다. 최대값으로 나누기 전에 양성 여부를 확인합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetMaxStam();
    if (Truth(value > 0))
    {
        UO.Print("Stamina percent: " + Convert.ToString(UO.Stamina() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmaxstam-3-전체-도우미-기능-readvalue---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 ReadValue - 스크립트 클래스

**매개변수와 실행 흐름:**

- lasttarget — 이전에 선택한 개체; Exists는 가용성을 확인합니다. obj는 ReadValue의 유일한 매개변수입니다. 이 함수는 명령 번호를 변경하지 않고 반환하며 전체 내용이 제공됩니다.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetMaxStam(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmaxstam-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getmaxstam-uogetmaxstam--uogetmaxstam"></a>
#### `UO.GetMaxStam()` — `UO.GetMaxStam()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxStam]`](KO-Runtime-Helpers-5#helper-58123b27b6ce1d07).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`](KO-Runtime-Helpers-A#helper-a792123dee121e06): `bridge.MaxStamina`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxStamina
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="uo-getmaxstam-uogetmaxstamobjid--uogetmaxstamany"></a>
#### `UO.GetMaxStam(objID)` — `UO.GetMaxStam(Any)`

**매개변수:** `objID` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-2#helper-23e6ac3843073b71).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxStamina`](KO-Runtime-Helpers-F#helper-f3d033d016b3d9e6): `bridge.GetMaxStamina(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getmaxstam": return new InjectionValue(bridge.GetMaxStamina(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmaxstamina"></a>
## UO.GetMaxStamina

[Українська](UO-Topic-character-Part-2#uo-getmaxstamina) · [Русский](RU-UO-Topic-character-Part-2#uo-getmaxstamina) · [English](EN-UO-Topic-character-Part-2#uo-getmaxstamina) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getmaxstamina) · [Français](FR-UO-Topic-character-Part-2#uo-getmaxstamina) · [Italiano](IT-UO-Topic-character-Part-2#uo-getmaxstamina) · [Español](ES-UO-Topic-character-Part-2#uo-getmaxstamina) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getmaxstamina) · [日本語](JA-UO-Topic-character-Part-2#uo-getmaxstamina) · [한국어](KO-UO-Topic-character-Part-2#uo-getmaxstamina)

<a name="uo-getmaxstamina-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetMaxStamina();
```

로컬 모델에서 최대 내구성을 읽습니다.

<a name="uo-getmaxstamina-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-getmaxstamina-반환값"></a>
### 반환값

int는 백분율이나 bool가 아닌 StaminaMax 필드의 값입니다. 0는 실제 값이거나 누락된 데이터를 나타낼 수 있습니다. 최대값 0은 제수로 사용할 수 없습니다. 다른 사람의 mobile의 경우 의미가 알려지지 않았을 수 있습니다. HP/HitsMax에는 정확한 포인트 대신 상대적인 서버 규모가 포함될 수 있습니다. HP=0는 사망을 증명하지 않습니다. Dead/IsDead가 있습니다.

<a name="uo-getmaxstamina-동작"></a>
### 동작

- 이 명령은 상태를 열지 않으며 서버 업데이트를 요청하지 않습니다. 클라이언트는 이미 로드된 데이터만 읽습니다. 특성을 변경하지 않으며 패킷을 보내지 않습니다.
- 결과는 별도의 독서입니다. Exists와 다음 도전 사이에 세상이 바뀔 수도 있습니다. 여러 쿼리는 원자성 스냅샷을 형성하지 않습니다.
- 객체를 읽을 때 World.Get은 누락된 또는 IsDestroyed를 거부하고 결과는 0입니다. HP/HitsMax는 이러한 필드가 있는 항목을 포함하여 엔터티에서 읽습니다. Mana/Stamina - 모바일 전용입니다. 논쟁 없이 self을 읽으세요. 매개변수가 없는 동일한 이름의 변형이 반드시 ID를 포함한 변형을 가질 필요는 없습니다. 서명을 참조하세요.
- 인수 없이 읽으면 누락되거나 파괴된 플레이어에 대해 0도 반환됩니다. 이는 World.Get을 통한 형식뿐만 아니라 직접 Mana/Stamina 및 최대값에 적용됩니다. 현재 죽은 캐릭터는 값을 유지할 수 있습니다.

<a name="uo-getmaxstamina-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getmaxstamina-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetMaxStamina();
UO.Print("GetMaxStamina: " + Convert.ToString(result));
```

<a name="uo-getmaxstamina-1-캐릭터의-가치를-인쇄하세요---직접-스크립트"></a>
#### 1. 캐릭터의 가치를 인쇄하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self로 표시됩니다. 값은 하나의 숫자를 저장하고 변환합니다.ToString는 메시지용으로만 변환합니다.

```csharp
var value = UO.GetMaxStamina();
UO.Print("GetMaxStamina: " + Convert.ToString(value));
```

<a name="uo-getmaxstamina-2-확인-또는-계산-시-값-적용---스크립트-기능"></a>
#### 2. 확인 또는 계산 시 값 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이 필드에 적용된 임계값 또는 계산이 표시됩니다. 조건의 숫자는 서버 제한이 아닌 예시 설정입니다. 최대값으로 나누기 전에 양성 여부를 확인합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetMaxStamina();
    if (Truth(value > 0))
    {
        UO.Print("Stamina percent: " + Convert.ToString(UO.Stamina() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmaxstamina-3-전체-도우미-기능-readvalue---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 ReadValue - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이 이름에는 ID 형식이 없습니다. ReadValue 매개변수가 없으면 self를 읽습니다. 두 호출은 UO.Wait(1000)로 구분됩니다. 두 개의 스냅샷을 비교하면 중간 변경 사항이 누락될 수 있습니다.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.GetMaxStamina();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmaxstamina-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getmaxstamina-uogetmaxstamina--uogetmaxstamina"></a>
#### `UO.GetMaxStamina()` — `UO.GetMaxStamina()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxStamina]`](KO-Runtime-Helpers-F#helper-fee04bd9e5187916).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`](KO-Runtime-Helpers-A#helper-a792123dee121e06): `bridge.MaxStamina`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxStamina
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmaxweight"></a>
## UO.GetMaxWeight

[Українська](UO-Topic-character-Part-2#uo-getmaxweight) · [Русский](RU-UO-Topic-character-Part-2#uo-getmaxweight) · [English](EN-UO-Topic-character-Part-2#uo-getmaxweight) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getmaxweight) · [Français](FR-UO-Topic-character-Part-2#uo-getmaxweight) · [Italiano](IT-UO-Topic-character-Part-2#uo-getmaxweight) · [Español](ES-UO-Topic-character-Part-2#uo-getmaxweight) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getmaxweight) · [日本語](JA-UO-Topic-character-Part-2#uo-getmaxweight) · [한국어](KO-UO-Topic-character-Part-2#uo-getmaxweight)

<a name="uo-getmaxweight-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetMaxWeight();
```

캐릭터의 상태 카운터(돌의 최대 무게)를 읽습니다.

<a name="uo-getmaxweight-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-getmaxweight-반환값"></a>
### 반환값

int — 클라이언트 모델에서는 돌의 최대 무게, 0..65535. 0는 실제 값이거나, 데이터가 없거나, 누락/파괴된 플레이어일 수 있습니다. 이는 bool, ID 또는 type가 아닌 수량입니다. 1는 성공이 아니라 하나의 단위를 의미합니다. 이 명령은 개체를 반복하지 않으며 배열을 반환하지 않습니다.

<a name="uo-getmaxweight-동작"></a>
### 동작

- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- 게임 스레드에서 읽으면 Player가 필요합니다.WeightMax 현재 플레이어가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 장비가 정렬되지 않고, 보너스가 다시 계산되지 않으며, 상태가 요청되지 않으며, 업데이트를 기다리지 않습니다. 현재 유령은 파괴된 플레이어와 동일하지 않습니다.
- MaxWeight는 WeightMax 캐시를 읽습니다. 기본 상태 type >= 5는 0와 동일하더라도 서버 제한을 ​​UInt16으로 설정합니다. 이전 확장 상태는 수신 시 이를 한 번 계산합니다. 프로토콜 UO >= 5.0.0a - 7 * Floor(Strength / 2) + 40; 오래된 것은 변환입니다.ToString * 4 + 25. 결과는 UInt16으로 저장됩니다. 극단값은 모듈로 65536로 래핑됩니다. 변환합니다.ToString=101는 각각 390 또는 429를 제공합니다. Strength를 별도로 변경하는 경우 getter 자체는 한도를 다시 계산하지 않습니다.
- CharacterStatus는 업데이트하기 전에 필요한 본문을 확인합니다. Weight는 자체 확장 상태인 슬롯 - type 3, Luck - type 4, 서버 WeightMax - type 5에서 사용할 수 있습니다. 선택적 카운터가 없는 컴팩트/오래된 패키지는 이전 캐시를 그대로 유지합니다. 새 플레이어는 처음부터 시작됩니다. 통화는 새로운 상태를 받았다는 것을 증명하지 않습니다.
- 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다. C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.

<a name="uo-getmaxweight-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getmaxweight-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetMaxWeight();
UO.Print("GetMaxWeight: " + Convert.ToString(result));
```

<a name="uo-getmaxweight-1-저장된-카운터-표시---직접-스크립트"></a>
#### 1. 저장된 카운터 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- value는 자신의 문자에 대한 인수 없는 호출을 한 번 저장합니다. Convert.ToString는 의미를 변경하지 않고 로그 번호의 형식을 지정합니다.

```csharp
var value = UO.GetMaxWeight();
UO.Print("WeightMax: " + Convert.ToString(value));
```

<a name="uo-getmaxweight-2-변화-관찰---스크립트-기능"></a>
#### 2. 변화 관찰 - 스크립트 기능

**매개변수와 실행 흐름:**

- UO.Wait(500)는 500 밀리초 단위로 전후를 구분합니다. 차이는 양수, 0 또는 음수일 수 있습니다. 중간 업데이트 및 캐릭터 변경은 생략될 수 있습니다. 일시 정지가 그 예입니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetMaxWeight();
    await Delay(500);
    var after = UO.GetMaxWeight();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getmaxweight-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- CanCarry(extra)는 스톤에 추가 가중치를 부여합니다. 10는 예시이며 스택 개수는 아닙니다. 음수 추가, 플레이어 없음 또는 최대 <= 0를 거부하고 현재 무게와 제한을 읽은 다음 bool를 반환합니다: true 또는 false를 추가 <= 최대 - 현재로 반환합니다. 빼기는 현재 + 추가 오버플로를 방지합니다. 오버로드되면 extra=0의 경우에도 결과는 false입니다. 이는 서버 확인이 아닌 로컬 평가입니다. 읽기는 원자적이지 않으며 0 가중치를 알 수 없습니다.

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
        if (Truth(Truth(CanCarry(10)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic CanCarry(dynamic extra)
    {
        if (Truth(extra < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.Weight();
        var maximum = UO.GetMaxWeight();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extra <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmaxweight-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getmaxweight-uogetmaxweight--uogetmaxweight"></a>
#### `UO.GetMaxWeight()` — `UO.GetMaxWeight()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxWeight]`](KO-Runtime-Helpers-7#helper-71dd229996974103).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxWeight`](KO-Runtime-Helpers-3#helper-3b0194126ceaafa7): `bridge.MaxWeight`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxWeight
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getparalisa"></a>
## UO.GetParalisa

[Українська](UO-Topic-character-Part-2#uo-getparalisa) · [Русский](RU-UO-Topic-character-Part-2#uo-getparalisa) · [English](EN-UO-Topic-character-Part-2#uo-getparalisa) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getparalisa) · [Français](FR-UO-Topic-character-Part-2#uo-getparalisa) · [Italiano](IT-UO-Topic-character-Part-2#uo-getparalisa) · [Español](ES-UO-Topic-character-Part-2#uo-getparalisa) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getparalisa) · [日本語](JA-UO-Topic-character-Part-2#uo-getparalisa) · [한국어](KO-UO-Topic-character-Part-2#uo-getparalisa)

<a name="uo-getparalisa-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetParalisa();
int UO.GetParalisa(object? value);
```

클라이언트에 알려진 캐릭터의 마비 플래그를 확인합니다.

<a name="uo-getparalisa-매개변수"></a>
### 매개변수

- `value` - 선택 사항 serial/ID mobile: 숫자, 16진수 문자열, self, lasttarget 또는 기타 표준 개체 이름 또는 AddObject 이름. 이것은 graphic/type이 아닙니다. 인수가 없으면 self가 사용됩니다. 알 수 없는 이름은 0에서 해결됩니다. 타겟이 열리지 않습니다.

<a name="uo-getparalisa-반환값"></a>
### 반환값

숫자 플래그 int: 1 (조건 충족) - 로드됨 mobile에는 플래그 IsParalyzed이 있습니다. 0 (조건이 충족되지 않음) - 플래그 없음, mobile 알 수 없음, 삭제되었거나 개체가 항목입니다. 이는 마비 시간이 아니며 0 결과로 이동 능력을 보장하지 않습니다.

<a name="uo-getparalisa-동작"></a>
### 동작

- 마비 플래그를 확인하려면 Paralyzed를 사용하세요. Is/Get, GetParalisa, Frozen 및 GetLocked 옵션은 동일한 플래그를 읽습니다.
- 이 명령은 로컬 데이터만 읽습니다. 마비를 적용하거나 제거하지 않으며, 마비가 끝날 때까지 기다리지 않으며, 서버에 업데이트 요청을 보내지 않습니다.
- 이 명령의 결과는 int 유형입니다. if (value != 0) 또는 if (value == 0)를 사용하세요. true/false 및 C#의 if (값)과의 직접 비교는 허용되지 않습니다. 값은 수량이나 ID이 아닌 플래그의 의미를 유지합니다.

<a name="uo-getparalisa-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getparalisa-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetParalisa();
UO.Print("GetParalisa: " + Convert.ToString(result));
```

<a name="uo-getparalisa-1-true---직접-스크립트를-통해-자신을-테스트해-보세요"></a>
#### 1. true - 직접 스크립트를 통해 자신을 테스트해 보세요.

**매개변수와 실행 흐름:**

- 빈 괄호는 self를 선택합니다. 상태는 플래그의 하나의 스냅샷을 저장합니다. true은 수치상수 1입니다.
- false 결과는 벽, 체력 부족 또는 기타 정지 이유를 배제하지 않습니다.

```csharp
var state = UO.GetParalisa();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getparalisa-2-선택됨-확인-mobile---스크립트-기능"></a>
#### 2. 선택됨 확인 mobile - 스크립트 기능

**매개변수와 실행 흐름:**

- target은 마지막 타겟의 16진수 문자열 serial을 저장합니다. IsNpc는 플레이어를 포함하여 로드된 mobile인지 확인합니다.
- 인수가 포함된 명령은 대상을 읽습니다. 그녀는 새로운 캐릭터를 선택하거나 변경하지 않습니다 lasttarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetParalisa(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getparalisa-3-마비가-제거될-때까지-제한된-대기---시나리오-수업"></a>
#### 3. 마비가 제거될 때까지 제한된 대기 - 시나리오 수업

**매개변수와 실행 흐름:**

- 100ms 동안 10 이상 일시 중지되지 않습니다. 인수 없이 호출할 때마다 self를 다시 읽습니다.
- 루프 후에는 self 존재 여부를 별도로 확인합니다. 이는 약 1초 동안의 관찰과 명령 실행을 합한 것이며 마비가 완전히 제거된다는 보장은 없습니다.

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
        var attempts = 0;
        while (Truth(Truth(UO.GetParalisa()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.GetParalisa()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getparalisa-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getparalisa-uogetparalisa--uogetparalisa"></a>
#### `UO.GetParalisa()` — `UO.GetParalisa()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalisa]`](KO-Runtime-Helpers-5#helper-5137dcb9f66364db).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-D#helper-d7ecc654c635a9e4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](KO-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="uo-getparalisa-uogetparalisavalue--uogetparalisaany"></a>
#### `UO.GetParalisa(value)` — `UO.GetParalisa(Any)`

**매개변수:** `value` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalisa]`](KO-Runtime-Helpers-5#helper-5137dcb9f66364db).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-3#helper-38bcdd043d862343).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](KO-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getparalysed"></a>
## UO.GetParalysed

[Українська](UO-Topic-character-Part-2#uo-getparalysed) · [Русский](RU-UO-Topic-character-Part-2#uo-getparalysed) · [English](EN-UO-Topic-character-Part-2#uo-getparalysed) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getparalysed) · [Français](FR-UO-Topic-character-Part-2#uo-getparalysed) · [Italiano](IT-UO-Topic-character-Part-2#uo-getparalysed) · [Español](ES-UO-Topic-character-Part-2#uo-getparalysed) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getparalysed) · [日本語](JA-UO-Topic-character-Part-2#uo-getparalysed) · [한국어](KO-UO-Topic-character-Part-2#uo-getparalysed)

<a name="uo-getparalysed-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetParalysed();
int UO.GetParalysed(object? value);
```

클라이언트에 알려진 캐릭터의 마비 플래그를 확인합니다.

<a name="uo-getparalysed-매개변수"></a>
### 매개변수

- `value` - 선택 사항 serial/ID mobile: 숫자, 16진수 문자열, self, lasttarget 또는 기타 표준 개체 이름 또는 AddObject 이름. 이것은 graphic/type이 아닙니다. 인수가 없으면 self가 사용됩니다. 알 수 없는 이름은 0에서 해결됩니다. 타겟이 열리지 않습니다.

<a name="uo-getparalysed-반환값"></a>
### 반환값

숫자 플래그 int: 1 (조건 충족) - 로드됨 mobile에는 플래그 IsParalyzed이 있습니다. 0 (조건이 충족되지 않음) - 플래그 없음, mobile 알 수 없음, 삭제되었거나 개체가 항목입니다. 이는 마비 시간이 아니며 0 결과로 이동 능력을 보장하지 않습니다.

<a name="uo-getparalysed-동작"></a>
### 동작

- 마비 플래그를 확인하려면 Paralyzed를 사용하세요. Is/Get, GetParalisa, Frozen 및 GetLocked 옵션은 동일한 플래그를 읽습니다.
- 이 명령은 로컬 데이터만 읽습니다. 마비를 적용하거나 제거하지 않으며, 마비가 끝날 때까지 기다리지 않으며, 서버에 업데이트 요청을 보내지 않습니다.
- 이 명령의 결과는 int 유형입니다. if (value != 0) 또는 if (value == 0)를 사용하세요. true/false 및 C#의 if (값)과의 직접 비교는 허용되지 않습니다. 값은 수량이나 ID이 아닌 플래그의 의미를 유지합니다.

<a name="uo-getparalysed-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getparalysed-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetParalysed();
UO.Print("GetParalysed: " + Convert.ToString(result));
```

<a name="uo-getparalysed-1-true---직접-스크립트를-통해-자신을-테스트해-보세요"></a>
#### 1. true - 직접 스크립트를 통해 자신을 테스트해 보세요.

**매개변수와 실행 흐름:**

- 빈 괄호는 self를 선택합니다. 상태는 플래그의 하나의 스냅샷을 저장합니다. true은 수치상수 1입니다.
- false 결과는 벽, 체력 부족 또는 기타 정지 이유를 배제하지 않습니다.

```csharp
var state = UO.GetParalysed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getparalysed-2-선택됨-확인-mobile---스크립트-기능"></a>
#### 2. 선택됨 확인 mobile - 스크립트 기능

**매개변수와 실행 흐름:**

- target은 마지막 타겟의 16진수 문자열 serial을 저장합니다. IsNpc는 플레이어를 포함하여 로드된 mobile인지 확인합니다.
- 인수가 포함된 명령은 대상을 읽습니다. 그녀는 새로운 캐릭터를 선택하거나 변경하지 않습니다 lasttarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetParalysed(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getparalysed-3-마비가-제거될-때까지-제한된-대기---시나리오-수업"></a>
#### 3. 마비가 제거될 때까지 제한된 대기 - 시나리오 수업

**매개변수와 실행 흐름:**

- 100ms 동안 10 이상 일시 중지되지 않습니다. 인수 없이 호출할 때마다 self를 다시 읽습니다.
- 루프 후에는 self 존재 여부를 별도로 확인합니다. 이는 약 1초 동안의 관찰과 명령 실행을 합한 것이며 마비가 완전히 제거된다는 보장은 없습니다.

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
        var attempts = 0;
        while (Truth(Truth(UO.GetParalysed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.GetParalysed()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getparalysed-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getparalysed-uogetparalysed--uogetparalysed"></a>
#### `UO.GetParalysed()` — `UO.GetParalysed()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalysed]`](KO-Runtime-Helpers-3#helper-32bc987b795fa389).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-F#helper-f64d4e0e7c936176).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](KO-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="uo-getparalysed-uogetparalysedvalue--uogetparalysedany"></a>
#### `UO.GetParalysed(value)` — `UO.GetParalysed(Any)`

**매개변수:** `value` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalysed]`](KO-Runtime-Helpers-3#helper-32bc987b795fa389).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-C#helper-c7460e4e98ab99f7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](KO-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getparalyzed"></a>
## UO.GetParalyzed

[Українська](UO-Topic-character-Part-2#uo-getparalyzed) · [Русский](RU-UO-Topic-character-Part-2#uo-getparalyzed) · [English](EN-UO-Topic-character-Part-2#uo-getparalyzed) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getparalyzed) · [Français](FR-UO-Topic-character-Part-2#uo-getparalyzed) · [Italiano](IT-UO-Topic-character-Part-2#uo-getparalyzed) · [Español](ES-UO-Topic-character-Part-2#uo-getparalyzed) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getparalyzed) · [日本語](JA-UO-Topic-character-Part-2#uo-getparalyzed) · [한국어](KO-UO-Topic-character-Part-2#uo-getparalyzed)

<a name="uo-getparalyzed-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetParalyzed();
int UO.GetParalyzed(object? value);
```

클라이언트에 알려진 캐릭터의 마비 플래그를 확인합니다.

<a name="uo-getparalyzed-매개변수"></a>
### 매개변수

- `value` - 선택 사항 serial/ID mobile: 숫자, 16진수 문자열, self, lasttarget 또는 기타 표준 개체 이름 또는 AddObject 이름. 이것은 graphic/type이 아닙니다. 인수가 없으면 self가 사용됩니다. 알 수 없는 이름은 0에서 해결됩니다. 타겟이 열리지 않습니다.

<a name="uo-getparalyzed-반환값"></a>
### 반환값

숫자 플래그 int: 1 (조건 충족) - 로드됨 mobile에는 플래그 IsParalyzed이 있습니다. 0 (조건이 충족되지 않음) - 플래그 없음, mobile 알 수 없음, 삭제되었거나 개체가 항목입니다. 이는 마비 시간이 아니며 0 결과로 이동 능력을 보장하지 않습니다.

<a name="uo-getparalyzed-동작"></a>
### 동작

- 마비 플래그를 확인하려면 Paralyzed를 사용하세요. Is/Get, GetParalisa, Frozen 및 GetLocked 옵션은 동일한 플래그를 읽습니다.
- 이 명령은 로컬 데이터만 읽습니다. 마비를 적용하거나 제거하지 않으며, 마비가 끝날 때까지 기다리지 않으며, 서버에 업데이트 요청을 보내지 않습니다.
- 이 명령의 결과는 int 유형입니다. if (value != 0) 또는 if (value == 0)를 사용하세요. true/false 및 C#의 if (값)과의 직접 비교는 허용되지 않습니다. 값은 수량이나 ID이 아닌 플래그의 의미를 유지합니다.

<a name="uo-getparalyzed-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getparalyzed-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetParalyzed();
UO.Print("GetParalyzed: " + Convert.ToString(result));
```

<a name="uo-getparalyzed-1-true---직접-스크립트를-통해-자신을-테스트해-보세요"></a>
#### 1. true - 직접 스크립트를 통해 자신을 테스트해 보세요.

**매개변수와 실행 흐름:**

- 빈 괄호는 self를 선택합니다. 상태는 플래그의 하나의 스냅샷을 저장합니다. true은 수치상수 1입니다.
- false 결과는 벽, 체력 부족 또는 기타 정지 이유를 배제하지 않습니다.

```csharp
var state = UO.GetParalyzed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getparalyzed-2-선택됨-확인-mobile---스크립트-기능"></a>
#### 2. 선택됨 확인 mobile - 스크립트 기능

**매개변수와 실행 흐름:**

- target은 마지막 타겟의 16진수 문자열 serial을 저장합니다. IsNpc는 플레이어를 포함하여 로드된 mobile인지 확인합니다.
- 인수가 포함된 명령은 대상을 읽습니다. 그녀는 새로운 캐릭터를 선택하거나 변경하지 않습니다 lasttarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetParalyzed(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getparalyzed-3-마비가-제거될-때까지-제한된-대기---시나리오-수업"></a>
#### 3. 마비가 제거될 때까지 제한된 대기 - 시나리오 수업

**매개변수와 실행 흐름:**

- 100ms 동안 10 이상 일시 중지되지 않습니다. 인수 없이 호출할 때마다 self를 다시 읽습니다.
- 루프 후에는 self 존재 여부를 별도로 확인합니다. 이는 약 1초 동안의 관찰과 명령 실행을 합한 것이며 마비가 완전히 제거된다는 보장은 없습니다.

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
        var attempts = 0;
        while (Truth(Truth(UO.GetParalyzed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.GetParalyzed()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getparalyzed-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getparalyzed-uogetparalyzed--uogetparalyzed"></a>
#### `UO.GetParalyzed()` — `UO.GetParalyzed()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalyzed]`](KO-Runtime-Helpers-4#helper-4dfec3eef4a41a42).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-A#helper-aa28816391286f39).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](KO-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="uo-getparalyzed-uogetparalyzedvalue--uogetparalyzedany"></a>
#### `UO.GetParalyzed(value)` — `UO.GetParalyzed(Any)`

**매개변수:** `value` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalyzed]`](KO-Runtime-Helpers-4#helper-4dfec3eef4a41a42).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-5#helper-5f691f2bc8284b4e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](KO-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getphysicalresist"></a>
## UO.GetPhysicalResist

[Українська](UO-Topic-character-Part-2#uo-getphysicalresist) · [Русский](RU-UO-Topic-character-Part-2#uo-getphysicalresist) · [English](EN-UO-Topic-character-Part-2#uo-getphysicalresist) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getphysicalresist) · [Français](FR-UO-Topic-character-Part-2#uo-getphysicalresist) · [Italiano](IT-UO-Topic-character-Part-2#uo-getphysicalresist) · [Español](ES-UO-Topic-character-Part-2#uo-getphysicalresist) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getphysicalresist) · [日本語](JA-UO-Topic-character-Part-2#uo-getphysicalresist) · [한국어](KO-UO-Topic-character-Part-2#uo-getphysicalresist)

<a name="uo-getphysicalresist-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetPhysicalResist();
```

현재 캐릭터의 저항 필드(물리 방어구/저항)를 읽습니다.

<a name="uo-getphysicalresist-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-getphysicalresist-반환값"></a>
### 반환값

int는 클라이언트 모델의 서명된 상태 값, -32768..32767입니다. 음수 값이 유지됩니다. 0는 실제 저항, 데이터 부족 또는 플레이어 누락/파괴일 수 있습니다. GetResist는 알 수 없는 선택기에 대해 0도 제공합니다. bool, ID, 스킬 한계나 저항 한계가 아닙니다. 1는 성공이 아닌 1점을 의미합니다.

<a name="uo-getphysicalresist-동작"></a>
### 동작

- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- 게임 스레드에서 읽으면 Player가 필요합니다.PhysicalResistance 현재 플레이어가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 장비가 정렬되지 않고, 보너스가 다시 계산되지 않으며, 상태가 요청되지 않으며, 업데이트를 기다리지 않습니다. 현재 유령은 파괴된 플레이어와 동일하지 않습니다.
- PhysicalResistance - 서버 갑옷/상태 필드: 클래식 서버는 갑옷 등급을 전송할 수 있으며, 저항이 있는 규칙은 물리적 저항을 전송할 수 있습니다. API는 서로 변환되지 않으며 피해 감소율을 계산하지 않습니다. Armor 및 물리적 별칭은 동일한 필드를 읽습니다.
- CharacterStatus는 이름, 체력, 자신의 특성을 변경하기 전에 필요한 신체를 확인한 다음 각 저항 단어를 서명된 Int16으로 변환합니다. 잘린 필수 본문은 이전 데이터를 변경하지 않습니다. 선택적 꼬리 type 6는 동일한 규칙을 유지합니다. 저항 명령은 최대 한계를 읽지 않습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.
- 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다. C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getphysicalresist-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getphysicalresist-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetPhysicalResist();
UO.Print("GetPhysicalResist: " + Convert.ToString(result));
```

<a name="uo-getphysicalresist-1-저장된-값-인쇄---직접-스크립트"></a>
#### 1. 저장된 값 인쇄 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값은 한 번의 호출 결과를 저장합니다. Convert.ToString는 로그 번호의 형식을 지정합니다. 논쟁은 없습니다. 자신의 성격을 읽을 수 있습니다.

```csharp
var value = UO.GetPhysicalResist();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="uo-getphysicalresist-2-두-이미지-비교---스크립트-기능"></a>
#### 2. 두 이미지 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 전후 사이에는 UO.Wait(500) 밀리초가 있습니다. 차이는 음수가 될 수 있습니다. 중간 업데이트가 누락될 수 있습니다. 일시 정지는 지연 API이 아닌 예를 나타냅니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetPhysicalResist();
    await Delay(500);
    var after = UO.GetPhysicalResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getphysicalresist-3-최소-저항-테스트-기능-완료---스크립트-클래스"></a>
#### 3. 최소 저항 테스트 기능 완료 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 최소=50는 클라이언트 제한이 아닌 요구 사항의 예입니다. ResistanceAtLeast는 누락된 플레이어를 거부하고 하나의 값을 읽고 bool를 반환합니다: true 또는 값 >= 최소인 경우 false. 저항 자체는 bool가 아닙니다. 함수는 아래에 완전히 선언되어 있습니다.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetPhysicalResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getphysicalresist-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getphysicalresist-uogetphysicalresist--uogetphysicalresist"></a>
#### `UO.GetPhysicalResist()` — `UO.GetPhysicalResist()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPhysicalResist]`](KO-Runtime-Helpers-B#helper-be8376b48fd93853).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](KO-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getplayerstatustext"></a>
## UO.GetPlayerStatusText

[Українська](UO-Topic-character-Part-2#uo-getplayerstatustext) · [Русский](RU-UO-Topic-character-Part-2#uo-getplayerstatustext) · [English](EN-UO-Topic-character-Part-2#uo-getplayerstatustext) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getplayerstatustext) · [Français](FR-UO-Topic-character-Part-2#uo-getplayerstatustext) · [Italiano](IT-UO-Topic-character-Part-2#uo-getplayerstatustext) · [Español](ES-UO-Topic-character-Part-2#uo-getplayerstatustext) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getplayerstatustext) · [日本語](JA-UO-Topic-character-Part-2#uo-getplayerstatustext) · [한국어](KO-UO-Topic-character-Part-2#uo-getplayerstatustext)

<a name="uo-getplayerstatustext-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetPlayerStatusText(object? objID);
```

개체의 이름과 상태에 대한 짧은 텍스트를 생성합니다.

<a name="uo-getplayerstatustext-매개변수"></a>
### 매개변수

- `objID` — 특정 객체의 일련번호/ID: int, 10진수/16진수 문자열 또는 별칭 설정 self, backpack, lasttarget, lastobject 또는 이름 AddObject. 이것은 graphic/type가 아닙니다.

<a name="uo-getplayerstatustext-반환값"></a>
### 반환값

string "이름 HP/MaxHP" 형식입니다. 예를 들어 "Raven 75/100"입니다. 알 수 없는 개체의 경우 일반적으로 선행 공백이 있는 "0/0"입니다. 이는 구조가 아닌 텍스트, bool 또는 공개 상태 검프입니다.

<a name="uo-getplayerstatustext-동작"></a>
### 동작

- GetName/GetHP/GetMaxHP는 업데이트를 요청하지 않고 읽습니다. ID 또는 HP를 얻기 위해 공백으로 텍스트를 구문 분석하지 마세요. 이름에 공백이 포함될 수 있으므로 숫자에는 별도의 getter 명령을 사용하세요.

<a name="uo-getplayerstatustext-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getplayerstatustext-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetPlayerStatusText("self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getplayerstatustext-1-건강을-보여주세요---직접-스크립트"></a>
#### 1. 건강을 보여주세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- ObjID=self - 현재 캐릭터.
- Print에는 저널의 완성된 텍스트가 표시됩니다.

```csharp
UO.Print(UO.GetPlayerStatusText("self"));
```

<a name="uo-getplayerstatustext-2-표시하기-전에-대상-확인---스크립트-기능"></a>
#### 2. 표시하기 전에 대상 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- 마지막 대상의 ObjID=serial입니다.
- Exists는 0/0와 같은 알 수 없는 객체의 출력을 방지합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        UO.Print(UO.GetPlayerStatusText(target));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getplayerstatustext-3-두-개의-스냅샷-저장---스크립트-클래스"></a>
#### 3. 두 개의 스냅샷 저장 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 500 - 판독 사이의 밀리초.
- 이름/HP의 텍스트를 비교하는 것이지 캐릭터의 모든 특성을 비교하는 것은 아닙니다.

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
        var before = UO.GetPlayerStatusText("self");
        await Delay(500);
        var after = UO.GetPlayerStatusText("self");
        if (Truth(before != after))
        {
            UO.Print(after);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getplayerstatustext-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getplayerstatustext-uogetplayerstatustextobjid--uogetplayerstatustextany"></a>
#### `UO.GetPlayerStatusText(objID)` — `UO.GetPlayerStatusText(Any)`

**매개변수:** `objID` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-4#helper-423bfec096c42647).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](KO-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](KO-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(Arg(0))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](KO-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(Arg(0))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getplayerstatustext": return new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getpoisonresist"></a>
## UO.GetPoisonResist

[Українська](UO-Topic-character-Part-2#uo-getpoisonresist) · [Русский](RU-UO-Topic-character-Part-2#uo-getpoisonresist) · [English](EN-UO-Topic-character-Part-2#uo-getpoisonresist) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getpoisonresist) · [Français](FR-UO-Topic-character-Part-2#uo-getpoisonresist) · [Italiano](IT-UO-Topic-character-Part-2#uo-getpoisonresist) · [Español](ES-UO-Topic-character-Part-2#uo-getpoisonresist) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getpoisonresist) · [日本語](JA-UO-Topic-character-Part-2#uo-getpoisonresist) · [한국어](KO-UO-Topic-character-Part-2#uo-getpoisonresist)

<a name="uo-getpoisonresist-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetPoisonResist();
```

현재 캐릭터의 저항 필드인 독을 읽습니다.

<a name="uo-getpoisonresist-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-getpoisonresist-반환값"></a>
### 반환값

int는 클라이언트 모델의 서명된 상태 값, -32768..32767입니다. 음수 값이 유지됩니다. 0는 실제 저항, 데이터 부족 또는 플레이어 누락/파괴일 수 있습니다. GetResist는 알 수 없는 선택기에 대해 0도 제공합니다. bool, ID, 스킬 한계나 저항 한계가 아닙니다. 1는 성공이 아닌 1점을 의미합니다.

<a name="uo-getpoisonresist-동작"></a>
### 동작

- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- 게임 스레드에서 읽으면 Player가 필요합니다.PoisonResistance 현재 플레이어가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 장비가 정렬되지 않고, 보너스가 다시 계산되지 않으며, 상태가 요청되지 않으며, 업데이트를 기다리지 않습니다. 현재 유령은 파괴된 플레이어와 동일하지 않습니다.
- 요소 필드는 확장된 CharacterStatus (0x11), type >= 4로 제공됩니다. 명령 자체는 서버 시대를 확인하지 않습니다. 이러한 필드가 없는 압축/이전 상태는 이전 캐시를 그대로 유지합니다. 새 플레이어는 처음에는 0입니다. 독 저항은 Poisoned 플래그가 아닙니다. 또한 주문 저항 스킬도 아닙니다.
- CharacterStatus는 이름, 체력, 자신의 특성을 변경하기 전에 필요한 신체를 확인한 다음 각 저항 단어를 서명된 Int16으로 변환합니다. 잘린 필수 본문은 이전 데이터를 변경하지 않습니다. 선택적 꼬리 type 6는 동일한 규칙을 유지합니다. 저항 명령은 최대 한계를 읽지 않습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.
- 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다. C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getpoisonresist-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getpoisonresist-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetPoisonResist();
UO.Print("GetPoisonResist: " + Convert.ToString(result));
```

<a name="uo-getpoisonresist-1-저장된-값-인쇄---직접-스크립트"></a>
#### 1. 저장된 값 인쇄 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값은 한 번의 호출 결과를 저장합니다. Convert.ToString는 로그 번호의 형식을 지정합니다. 논쟁은 없습니다. 자신의 성격을 읽을 수 있습니다.

```csharp
var value = UO.GetPoisonResist();
UO.Print("PoisonResistance: " + Convert.ToString(value));
```

<a name="uo-getpoisonresist-2-두-이미지-비교---스크립트-기능"></a>
#### 2. 두 이미지 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 전후 사이에는 UO.Wait(500) 밀리초가 있습니다. 차이는 음수가 될 수 있습니다. 중간 업데이트가 누락될 수 있습니다. 일시 정지는 지연 API이 아닌 예를 나타냅니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetPoisonResist();
    await Delay(500);
    var after = UO.GetPoisonResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getpoisonresist-3-최소-저항-테스트-기능-완료---스크립트-클래스"></a>
#### 3. 최소 저항 테스트 기능 완료 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 최소=50는 클라이언트 제한이 아닌 요구 사항의 예입니다. ResistanceAtLeast는 누락된 플레이어를 거부하고 하나의 값을 읽고 bool를 반환합니다: true 또는 값 >= 최소인 경우 false. 저항 자체는 bool가 아닙니다. 함수는 아래에 완전히 선언되어 있습니다.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetPoisonResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getpoisonresist-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getpoisonresist-uogetpoisonresist--uogetpoisonresist"></a>
#### `UO.GetPoisonResist()` — `UO.GetPoisonResist()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPoisonResist]`](KO-Runtime-Helpers-4#helper-4d4178d005117dde).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](KO-Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.PoisonResistance
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getpoisoned"></a>
## UO.GetPoisoned

[Українська](UO-Topic-character-Part-2#uo-getpoisoned) · [Русский](RU-UO-Topic-character-Part-2#uo-getpoisoned) · [English](EN-UO-Topic-character-Part-2#uo-getpoisoned) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getpoisoned) · [Français](FR-UO-Topic-character-Part-2#uo-getpoisoned) · [Italiano](IT-UO-Topic-character-Part-2#uo-getpoisoned) · [Español](ES-UO-Topic-character-Part-2#uo-getpoisoned) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getpoisoned) · [日本語](JA-UO-Topic-character-Part-2#uo-getpoisoned) · [한국어](KO-UO-Topic-character-Part-2#uo-getpoisoned)

<a name="uo-getpoisoned-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetPoisoned();
int UO.GetPoisoned(object? value);
```

캐릭터의 중독 상태를 확인합니다.

<a name="uo-getpoisoned-매개변수"></a>
### 매개변수

- `value` — 표시된 형식의 선택적 개체: serial 숫자/16진수 문자열, self, lasttarget 또는 등록된 이름 AddObject. 이것은 type가 아닙니다. 논쟁 없이 self을 읽으세요. 일부 형식의 알 수 없는 텍스트로 인해 변환 오류가 발생합니다. 전화하기 전에 이름을 확인하세요.

<a name="uo-getpoisoned-반환값"></a>
### 반환값

숫자 플래그 int: 1(조건 충족), 0(조건 충족되지 않음). 이것은 숫자 플래그입니다. C#에서 결과를 확인하세요!= 0 또는 결과 == 0입니다. int와 true/false 및 if(결과)를 직접 비교하는 것은 허용되지 않습니다. 1 - mobile에는 IsPoisoned이 있고, 0에는 플래그가 없거나 mobile가 없습니다. 독의 정도와 남은 시간은 반환되지 않습니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="uo-getpoisoned-동작"></a>
### 동작

- 로컬 모델을 읽습니다. 대상을 열지 않고, 상태를 요청하지 않으며, 플래그를 변경하지 않으며, 패킷을 보내지 않습니다. 삭제된 개체는 해당 항목이 사전에서 삭제되기 전에도 누락된 것으로 간주됩니다.
- 결과는 별도의 독서입니다. Exists와 다음 도전 사이에 세상이 바뀔 수도 있습니다. 여러 쿼리는 원자성 스냅샷을 형성하지 않습니다.
- Poisoned/Flying의 경우 프로토콜 버전이 고려됩니다. 최대 7.0.0.0까지 0x04 비트는 독을 의미합니다. 7.0.0.0로 시작하면 비행을 의미하며, 독은 별도로 보관됩니다. Z에서 항공편이 계산되지 않습니다.

<a name="uo-getpoisoned-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getpoisoned-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetPoisoned();
UO.Print("GetPoisoned: " + Convert.ToString(result));
```

<a name="uo-getpoisoned-1-자신의-상태를-확인하세요---직접-스크립트"></a>
#### 1. 자신의 상태를 확인하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 빈 괄호는 self로 읽습니다. active는 결과를 한 번 저장합니다. true 및 false는 두 개의 분기를 정의합니다. Print 예시 메시지만 표시됩니다.

```csharp
var active = UO.GetPoisoned();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpoisoned-2-선택한-개체-및-전체-기능-readstate---스크립트-기능"></a>
#### 2. 선택한 개체 및 전체 기능 ReadState - 스크립트 기능

**매개변수와 실행 흐름:**

- lasttarget – 이전에 선택한 개체. Exists는 존재 여부를 확인합니다. obj가 유일한 매개변수 ReadState입니다. 이 함수는 수정 없이 명령 결과를 반환합니다. 해당 정의는 복사된 코드에 포함되어 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.GetPoisoned(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpoisoned-3-05초-만에-변경-사항-확인---스크립트-클래스"></a>
#### 3. 0.5초 만에 변경 사항 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 인수가 없는 두 번의 호출은 self, UO.Wait(500)를 읽고 500 밀리초를 설정합니다. 두 이미지가 비교됩니다. 중간 전환을 건너뛸 수 있습니다. 끝없는 기다림은 없습니다.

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
        var before = UO.GetPoisoned();
        await Delay(500);
        var after = UO.GetPoisoned();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getpoisoned-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getpoisoned-uogetpoisoned--uogetpoisoned"></a>
#### `UO.GetPoisoned()` — `UO.GetPoisoned()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPoisoned]`](KO-Runtime-Helpers-D#helper-d5cdfc18df78e077).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-5#helper-5da24316ddecfc1e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](KO-Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Poisoned(serial)
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="uo-getpoisoned-uogetpoisonedvalue--uogetpoisonedany"></a>
#### `UO.GetPoisoned(value)` — `UO.GetPoisoned(Any)`

**매개변수:** `value` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPoisoned]`](KO-Runtime-Helpers-D#helper-d5cdfc18df78e077).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-2#helper-2d0fa617d0df9666).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](KO-Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Poisoned(serial)
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getrace"></a>
## UO.GetRace

[Українська](UO-Topic-character-Part-2#uo-getrace) · [Русский](RU-UO-Topic-character-Part-2#uo-getrace) · [English](EN-UO-Topic-character-Part-2#uo-getrace) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getrace) · [Français](FR-UO-Topic-character-Part-2#uo-getrace) · [Italiano](IT-UO-Topic-character-Part-2#uo-getrace) · [Español](ES-UO-Topic-character-Part-2#uo-getrace) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getrace) · [日本語](JA-UO-Topic-character-Part-2#uo-getrace) · [한국어](KO-UO-Topic-character-Part-2#uo-getrace)

<a name="uo-getrace-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetRace();
```

클라이언트 모델에서 캐릭터의 인종을 읽습니다.

<a name="uo-getrace-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-getrace-반환값"></a>
### 반환값

int — 1=인간, 2=요정, 3=가고일(클라이언트 모델에 따름). 0는 로드된 문자가 없음을 의미합니다. body/graphic도 아니고 serial도 아닙니다.

<a name="uo-getrace-동작"></a>
### 동작

- 이미 수신된 로컬 데이터를 읽습니다. 요청은 공개 상태가 아니며 서버가 업데이트를 보내도록 강제하지 않습니다. 사망, 맵 전환 또는 객체 삭제 후 두 호출 사이에 값이 변경될 수 있습니다.
- C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getrace-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getrace-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetRace();
UO.Print("GetRace: " + Convert.ToString(result));
```

<a name="uo-getrace-1-캐릭터의-현재-값-표시---직접-스크립트"></a>
#### 1. 캐릭터의 현재 값 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self를 참조합니다. 캐릭터의 종족은 값으로 저장됩니다.
- Convert.ToString는 출력할 숫자를 변환하며 결과의 의미를 변경하지 않습니다.

```csharp
var value = UO.GetRace();
UO.Print("GetRace: " + Convert.ToString(value));
```

<a name="uo-getrace-2-응용-프로그램-유효성-검사에-값-사용---스크립트-기능"></a>
#### 2. 응용 프로그램 유효성 검사에 값 사용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 인수 없이 값을 한 번 읽습니다. 캐릭터의 인종은 표시된 계산이나 조건에 사용됩니다.
- 숫자 임계값은 스크립트 조건의 예이며 새로운 클라이언트 제한이 아닙니다. 필드에는 위에 설명된 서버 단위 및 제한 사항이 저장됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetRace();
    if (Truth(value == 3))
    {
        UO.Print("Player race is gargoyle");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getrace-3-1초만에-변화를-지켜보세요---스크립트-클래스"></a>
#### 3. 1초만에 변화를 지켜보세요 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 인수가 없는 두 호출 모두 현재 값을 읽습니다. UO.Wait(1000)는 샷 사이에 밀리초 단위로 일시 중지를 제공합니다.
- 비교된 변경 사항: 캐릭터 종족. 예는 세상의 어떤 것도 바꾸지 않으며 끝없이 기다리지도 않습니다. 이 초 내의 이벤트가 누락될 수 있습니다.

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
        var before = UO.GetRace();
        await Delay(1000);
        var after = UO.GetRace();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getrace-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getrace-uogetrace--uogetrace"></a>
#### `UO.GetRace()` — `UO.GetRace()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetRace]`](KO-Runtime-Helpers-0#helper-022aa6993b293706).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Race`](KO-Runtime-Helpers-7#helper-7b5a3501085f9747): `bridge.Race`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.Race
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getresist"></a>
## UO.GetResist

[Українська](UO-Topic-character-Part-2#uo-getresist) · [Русский](RU-UO-Topic-character-Part-2#uo-getresist) · [English](EN-UO-Topic-character-Part-2#uo-getresist) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getresist) · [Français](FR-UO-Topic-character-Part-2#uo-getresist) · [Italiano](IT-UO-Topic-character-Part-2#uo-getresist) · [Español](ES-UO-Topic-character-Part-2#uo-getresist) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getresist) · [日本語](JA-UO-Topic-character-Part-2#uo-getresist) · [한국어](KO-UO-Topic-character-Part-2#uo-getresist)

<a name="uo-getresist-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetResist(object? resistance);
```

숫자 또는 문자열 선택기를 사용하여 캐릭터의 저항 중 하나를 읽습니다.

<a name="uo-getresist-매개변수"></a>
### 매개변수

- `resistance` — 저항이 필요합니다. 숫자: 0=물리적, 1=불, 2=냉기, 3=독, 4=에너지. 라인: 물리/물리/방어구, 불, 냉기, 독, 에너지. 대소문자 및 후행 공백은 무시됩니다. serial, type, hue, 시력 또는 두 번째 인수가 없습니다.

<a name="uo-getresist-반환값"></a>
### 반환값

int는 클라이언트 모델의 서명된 상태 값, -32768..32767입니다. 음수 값이 유지됩니다. 0는 실제 저항, 데이터 부족 또는 플레이어 누락/파괴일 수 있습니다. GetResist는 알 수 없는 선택기에 대해 0도 제공합니다. bool, ID, 스킬 한계나 저항 한계가 아닙니다. 1는 성공이 아닌 1점을 의미합니다.

<a name="uo-getresist-동작"></a>
### 동작

- GetResistance는 먼저 값 유형을 구별합니다. 문자열 "1" 및 "0"은 알 수 없는 이름이고 0을 제공하며 숫자 선택기가 아닙니다. 문자열이 아닌 double는 분수를 0으로 버립니다: 1.9 -> 화재, -0.9 -> 물리적. true=1는 불을 선택하고, false=0는 물리를 선택합니다. 배열/null도 0로 변환됩니다. 명시적인 정수 또는 유효한 이름을 사용하십시오. AddObject 이름은 허용되지 않습니다.
- GetResistance는 정확히 하나의 브리지 필드를 선택합니다. 알 수 없는 숫자/이름은 필드를 읽지 않고 int 0를 제공합니다. 이 명령은 5개의 값을 원자적으로 제거하지 않으며 저항을 변경하지 않습니다.
- PhysicalResistance - 서버 갑옷/상태 필드: 클래식 서버는 갑옷 등급을 전송할 수 있으며, 저항이 있는 규칙은 물리적 저항을 전송할 수 있습니다. API는 서로 변환되지 않으며 피해 감소율을 계산하지 않습니다. Armor 및 물리적 별칭은 동일한 필드를 읽습니다.
- 요소 필드는 확장된 CharacterStatus (0x11), type >= 4로 제공됩니다. 명령 자체는 서버 시대를 확인하지 않습니다. 이러한 필드가 없는 압축/이전 상태는 이전 캐시를 그대로 유지합니다. 새 플레이어는 처음에는 0입니다. 독 저항은 Poisoned 플래그가 아닙니다. 또한 주문 저항 스킬도 아닙니다.
- CharacterStatus는 이름, 체력, 자신의 특성을 변경하기 전에 필요한 신체를 확인한 다음 각 저항 단어를 서명된 Int16으로 변환합니다. 잘린 필수 본문은 이전 데이터를 변경하지 않습니다. 선택적 꼬리 type 6는 동일한 규칙을 유지합니다. 저항 명령은 최대 한계를 읽지 않습니다.
- Invoke는 스크립트로 대기를 취소하는 기능을 통해 게임 스트림에서 읽기를 수행합니다. 상태를 쿼리하지 않으며, 대상을 열지 않으며, 패킷을 보내지 않으며, 특성을 변경하지 않으며 지연을 추가하지 않습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.

<a name="uo-getresist-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getresist-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetResist("fire");
UO.Print("GetResist: " + Convert.ToString(result));
```

<a name="uo-getresist-1-대소문자가-다른-이름으로-선택---직접-스크립트"></a>
#### 1. 대소문자가 다른 이름으로 선택 - 직접 스크립트

**매개변수와 실행 흐름:**

- resistance=" FiRe "는 후행 공백을 제거한 후 화재를 선택하며 대소문자를 구분하지 않습니다. 값은 부호 있는 숫자로 유지됩니다. 광경은 나타나지 않습니다.

```csharp
var value = UO.GetResist(" FiRe ");
UO.Print("Fire resistance: " + Convert.ToString(value));
```

<a name="uo-getresist-2-숫자-선택기와-문자열-선택기-비교---스크립트-기능"></a>
#### 2. 숫자 선택기와 문자열 선택기 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 2는 차가운 것을 선택합니다. "독" - 독. 이는 serial가 아닌 선택기입니다. 두 스냅샷을 비교하면 bool; 독 저항은 캐릭터가 중독되었는지 여부를 알려주지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var cold = UO.GetResist(2);
    var poison = UO.GetResist("poison");
    if (Truth(cold < poison))
    {
        UO.Print("Cold resistance is lower");
    }
    else
    {
        UO.Print("Cold resistance is equal or higher");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getresist-3-최소-저항-테스트-기능-완료---스크립트-클래스"></a>
#### 3. 최소 저항 테스트 기능 완료 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 최소=50는 클라이언트 제한이 아닌 요구 사항의 예입니다. ResistanceAtLeast는 누락된 플레이어를 거부하고 하나의 값을 읽고 bool를 반환합니다: true 또는 값 >= 최소인 경우 false. 저항 자체는 bool가 아닙니다. 함수는 아래에 완전히 선언되어 있습니다.
- 선택기는 변경 없이 함수에서 GetResist로 전달됩니다. 이 예에서는 "fire"를 사용합니다. 이 함수는 Player의 존재 여부를 확인하지만 임의 선택기의 유효성을 검사하지 않으며 상태의 최신성을 확인하지 않습니다. 위 목록에서 선택기를 사용하세요.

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
        if (Truth(Truth(ResistanceAtLeast("fire", 50)) == true))
        {
            UO.Print("Local fire resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic selector, dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResist(selector);
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getresist-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getresist-uogetresistresistance--uogetresistany"></a>
#### `UO.GetResist(resistance)` — `UO.GetResist(Any)`

**매개변수:** `resistance` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetResistance`](KO-Runtime-Helpers-5#helper-500232323ccbf448).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(resistance)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](KO-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](KO-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): `bridge.FireResistance`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](KO-Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](KO-Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](KO-Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private int GetResistance(InjectionValue resistance)

        {

            if (resistance.Kind != InjectionValueKind.String)

            {

                switch (NumberConversions.ToInt(resistance))

                {

                    case 0: return bridge.Armor;

                    case 1: return bridge.FireResistance;

                    case 2: return bridge.ColdResistance;

                    case 3: return bridge.PoisonResistance;

                    case 4: return bridge.EnergyResistance;

                    default: return 0;

                }

            }



            switch ((resistance.String ?? string.Empty).Trim().ToLowerInvariant())

            {

                case "physical":

                case "phys":

                case "armor": return bridge.Armor;

                case "fire": return bridge.FireResistance;

                case "cold": return bridge.ColdResistance;

                case "poison": return bridge.PoisonResistance;

                case "energy": return bridge.EnergyResistance;

                default: return 0;

            }

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getresistcold"></a>
## UO.GetResistCold

[Українська](UO-Topic-character-Part-2#uo-getresistcold) · [Русский](RU-UO-Topic-character-Part-2#uo-getresistcold) · [English](EN-UO-Topic-character-Part-2#uo-getresistcold) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getresistcold) · [Français](FR-UO-Topic-character-Part-2#uo-getresistcold) · [Italiano](IT-UO-Topic-character-Part-2#uo-getresistcold) · [Español](ES-UO-Topic-character-Part-2#uo-getresistcold) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getresistcold) · [日本語](JA-UO-Topic-character-Part-2#uo-getresistcold) · [한국어](KO-UO-Topic-character-Part-2#uo-getresistcold)

<a name="uo-getresistcold-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetResistCold();
```

현재 캐릭터의 저항 필드: 콜드를 읽습니다.

<a name="uo-getresistcold-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-getresistcold-반환값"></a>
### 반환값

int는 클라이언트 모델의 서명된 상태 값, -32768..32767입니다. 음수 값이 유지됩니다. 0는 실제 저항, 데이터 부족 또는 플레이어 누락/파괴일 수 있습니다. GetResist는 알 수 없는 선택기에 대해 0도 제공합니다. bool, ID, 스킬 한계나 저항 한계가 아닙니다. 1는 성공이 아닌 1점을 의미합니다.

<a name="uo-getresistcold-동작"></a>
### 동작

- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- 게임 스레드에서 읽으면 Player가 필요합니다.ColdResistance 현재 플레이어가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 장비가 정렬되지 않고, 보너스가 다시 계산되지 않으며, 상태가 요청되지 않으며, 업데이트를 기다리지 않습니다. 현재 유령은 파괴된 플레이어와 동일하지 않습니다.
- 요소 필드는 확장된 CharacterStatus (0x11), type >= 4로 제공됩니다. 명령 자체는 서버 시대를 확인하지 않습니다. 이러한 필드가 없는 압축/이전 상태는 이전 캐시를 그대로 유지합니다. 새 플레이어는 처음에는 0입니다. 독 저항은 Poisoned 플래그가 아닙니다. 또한 주문 저항 스킬도 아닙니다.
- CharacterStatus는 이름, 체력, 자신의 특성을 변경하기 전에 필요한 신체를 확인한 다음 각 저항 단어를 서명된 Int16으로 변환합니다. 잘린 필수 본문은 이전 데이터를 변경하지 않습니다. 선택적 꼬리 type 6는 동일한 규칙을 유지합니다. 저항 명령은 최대 한계를 읽지 않습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.
- 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다. C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getresistcold-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getresistcold-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetResistCold();
UO.Print("GetResistCold: " + Convert.ToString(result));
```

<a name="uo-getresistcold-1-저장된-값-인쇄---직접-스크립트"></a>
#### 1. 저장된 값 인쇄 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값은 한 번의 호출 결과를 저장합니다. Convert.ToString는 로그 번호의 형식을 지정합니다. 논쟁은 없습니다. 자신의 성격을 읽을 수 있습니다.

```csharp
var value = UO.GetResistCold();
UO.Print("ColdResistance: " + Convert.ToString(value));
```

<a name="uo-getresistcold-2-두-이미지-비교---스크립트-기능"></a>
#### 2. 두 이미지 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 전후 사이에는 UO.Wait(500) 밀리초가 있습니다. 차이는 음수가 될 수 있습니다. 중간 업데이트가 누락될 수 있습니다. 일시 정지는 지연 API이 아닌 예를 나타냅니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistCold();
    await Delay(500);
    var after = UO.GetResistCold();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getresistcold-3-최소-저항-테스트-기능-완료---스크립트-클래스"></a>
#### 3. 최소 저항 테스트 기능 완료 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 최소=50는 클라이언트 제한이 아닌 요구 사항의 예입니다. ResistanceAtLeast는 누락된 플레이어를 거부하고 하나의 값을 읽고 bool를 반환합니다: true 또는 값 >= 최소인 경우 false. 저항 자체는 bool가 아닙니다. 함수는 아래에 완전히 선언되어 있습니다.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResistCold();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getresistcold-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getresistcold-uogetresistcold--uogetresistcold"></a>
#### `UO.GetResistCold()` — `UO.GetResistCold()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistCold]`](KO-Runtime-Helpers-5#helper-58f32763fb5d5e3d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](KO-Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.ColdResistance
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getresistenergy"></a>
## UO.GetResistEnergy

[Українська](UO-Topic-character-Part-2#uo-getresistenergy) · [Русский](RU-UO-Topic-character-Part-2#uo-getresistenergy) · [English](EN-UO-Topic-character-Part-2#uo-getresistenergy) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getresistenergy) · [Français](FR-UO-Topic-character-Part-2#uo-getresistenergy) · [Italiano](IT-UO-Topic-character-Part-2#uo-getresistenergy) · [Español](ES-UO-Topic-character-Part-2#uo-getresistenergy) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getresistenergy) · [日本語](JA-UO-Topic-character-Part-2#uo-getresistenergy) · [한국어](KO-UO-Topic-character-Part-2#uo-getresistenergy)

<a name="uo-getresistenergy-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetResistEnergy();
```

현재 캐릭터의 저항장인 에너지를 읽습니다.

<a name="uo-getresistenergy-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-getresistenergy-반환값"></a>
### 반환값

int는 클라이언트 모델의 서명된 상태 값, -32768..32767입니다. 음수 값이 유지됩니다. 0는 실제 저항, 데이터 부족 또는 플레이어 누락/파괴일 수 있습니다. GetResist는 알 수 없는 선택기에 대해 0도 제공합니다. bool, ID, 스킬 한계나 저항 한계가 아닙니다. 1는 성공이 아닌 1점을 의미합니다.

<a name="uo-getresistenergy-동작"></a>
### 동작

- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- 게임 스레드에서 읽으면 Player가 필요합니다.EnergyResistance 현재 플레이어가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 장비가 정렬되지 않고, 보너스가 다시 계산되지 않으며, 상태가 요청되지 않으며, 업데이트를 기다리지 않습니다. 현재 유령은 파괴된 플레이어와 동일하지 않습니다.
- 요소 필드는 확장된 CharacterStatus (0x11), type >= 4로 제공됩니다. 명령 자체는 서버 시대를 확인하지 않습니다. 이러한 필드가 없는 압축/이전 상태는 이전 캐시를 그대로 유지합니다. 새 플레이어는 처음에는 0입니다. 독 저항은 Poisoned 플래그가 아닙니다. 또한 주문 저항 스킬도 아닙니다.
- CharacterStatus는 이름, 체력, 자신의 특성을 변경하기 전에 필요한 신체를 확인한 다음 각 저항 단어를 서명된 Int16으로 변환합니다. 잘린 필수 본문은 이전 데이터를 변경하지 않습니다. 선택적 꼬리 type 6는 동일한 규칙을 유지합니다. 저항 명령은 최대 한계를 읽지 않습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.
- 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다. C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getresistenergy-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getresistenergy-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetResistEnergy();
UO.Print("GetResistEnergy: " + Convert.ToString(result));
```

<a name="uo-getresistenergy-1-저장된-값-인쇄---직접-스크립트"></a>
#### 1. 저장된 값 인쇄 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값은 한 번의 호출 결과를 저장합니다. Convert.ToString는 로그 번호의 형식을 지정합니다. 논쟁은 없습니다. 자신의 성격을 읽을 수 있습니다.

```csharp
var value = UO.GetResistEnergy();
UO.Print("EnergyResistance: " + Convert.ToString(value));
```

<a name="uo-getresistenergy-2-두-이미지-비교---스크립트-기능"></a>
#### 2. 두 이미지 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 전후 사이에는 UO.Wait(500) 밀리초가 있습니다. 차이는 음수가 될 수 있습니다. 중간 업데이트가 누락될 수 있습니다. 일시 정지는 지연 API이 아닌 예를 나타냅니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistEnergy();
    await Delay(500);
    var after = UO.GetResistEnergy();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getresistenergy-3-최소-저항-테스트-기능-완료---스크립트-클래스"></a>
#### 3. 최소 저항 테스트 기능 완료 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 최소=50는 클라이언트 제한이 아닌 요구 사항의 예입니다. ResistanceAtLeast는 누락된 플레이어를 거부하고 하나의 값을 읽고 bool를 반환합니다: true 또는 값 >= 최소인 경우 false. 저항 자체는 bool가 아닙니다. 함수는 아래에 완전히 선언되어 있습니다.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResistEnergy();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getresistenergy-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getresistenergy-uogetresistenergy--uogetresistenergy"></a>
#### `UO.GetResistEnergy()` — `UO.GetResistEnergy()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistEnergy]`](KO-Runtime-Helpers-C#helper-cf70a7a4f293c135).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](KO-Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.EnergyResistance
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getresistfire"></a>
## UO.GetResistFire

[Українська](UO-Topic-character-Part-2#uo-getresistfire) · [Русский](RU-UO-Topic-character-Part-2#uo-getresistfire) · [English](EN-UO-Topic-character-Part-2#uo-getresistfire) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getresistfire) · [Français](FR-UO-Topic-character-Part-2#uo-getresistfire) · [Italiano](IT-UO-Topic-character-Part-2#uo-getresistfire) · [Español](ES-UO-Topic-character-Part-2#uo-getresistfire) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getresistfire) · [日本語](JA-UO-Topic-character-Part-2#uo-getresistfire) · [한국어](KO-UO-Topic-character-Part-2#uo-getresistfire)

<a name="uo-getresistfire-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetResistFire();
```

현재 캐릭터의 저항 필드인 불을 읽습니다.

<a name="uo-getresistfire-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-getresistfire-반환값"></a>
### 반환값

int는 클라이언트 모델의 서명된 상태 값, -32768..32767입니다. 음수 값이 유지됩니다. 0는 실제 저항, 데이터 부족 또는 플레이어 누락/파괴일 수 있습니다. GetResist는 알 수 없는 선택기에 대해 0도 제공합니다. bool, ID, 스킬 한계나 저항 한계가 아닙니다. 1는 성공이 아닌 1점을 의미합니다.

<a name="uo-getresistfire-동작"></a>
### 동작

- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- 게임 스레드에서 읽으면 Player가 필요합니다.FireResistance 현재 플레이어가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 장비가 정렬되지 않고, 보너스가 다시 계산되지 않으며, 상태가 요청되지 않으며, 업데이트를 기다리지 않습니다. 현재 유령은 파괴된 플레이어와 동일하지 않습니다.
- 요소 필드는 확장된 CharacterStatus (0x11), type >= 4로 제공됩니다. 명령 자체는 서버 시대를 확인하지 않습니다. 이러한 필드가 없는 압축/이전 상태는 이전 캐시를 그대로 유지합니다. 새 플레이어는 처음에는 0입니다. 독 저항은 Poisoned 플래그가 아닙니다. 또한 주문 저항 스킬도 아닙니다.
- CharacterStatus는 이름, 체력, 자신의 특성을 변경하기 전에 필요한 신체를 확인한 다음 각 저항 단어를 서명된 Int16으로 변환합니다. 잘린 필수 본문은 이전 데이터를 변경하지 않습니다. 선택적 꼬리 type 6는 동일한 규칙을 유지합니다. 저항 명령은 최대 한계를 읽지 않습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.
- 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다. C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getresistfire-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getresistfire-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetResistFire();
UO.Print("GetResistFire: " + Convert.ToString(result));
```

<a name="uo-getresistfire-1-저장된-값-인쇄---직접-스크립트"></a>
#### 1. 저장된 값 인쇄 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값은 한 번의 호출 결과를 저장합니다. Convert.ToString는 로그 번호의 형식을 지정합니다. 논쟁은 없습니다. 자신의 성격을 읽을 수 있습니다.

```csharp
var value = UO.GetResistFire();
UO.Print("FireResistance: " + Convert.ToString(value));
```

<a name="uo-getresistfire-2-두-이미지-비교---스크립트-기능"></a>
#### 2. 두 이미지 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 전후 사이에는 UO.Wait(500) 밀리초가 있습니다. 차이는 음수가 될 수 있습니다. 중간 업데이트가 누락될 수 있습니다. 일시 정지는 지연 API이 아닌 예를 나타냅니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistFire();
    await Delay(500);
    var after = UO.GetResistFire();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getresistfire-3-최소-저항-테스트-기능-완료---스크립트-클래스"></a>
#### 3. 최소 저항 테스트 기능 완료 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 최소=50는 클라이언트 제한이 아닌 요구 사항의 예입니다. ResistanceAtLeast는 누락된 플레이어를 거부하고 하나의 값을 읽고 bool를 반환합니다: true 또는 값 >= 최소인 경우 false. 저항 자체는 bool가 아닙니다. 함수는 아래에 완전히 선언되어 있습니다.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResistFire();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getresistfire-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getresistfire-uogetresistfire--uogetresistfire"></a>
#### `UO.GetResistFire()` — `UO.GetResistFire()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistFire]`](KO-Runtime-Helpers-E#helper-ee45721d127728a9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](KO-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): `bridge.FireResistance`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.FireResistance
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getresistphysical"></a>
## UO.GetResistPhysical

[Українська](UO-Topic-character-Part-2#uo-getresistphysical) · [Русский](RU-UO-Topic-character-Part-2#uo-getresistphysical) · [English](EN-UO-Topic-character-Part-2#uo-getresistphysical) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getresistphysical) · [Français](FR-UO-Topic-character-Part-2#uo-getresistphysical) · [Italiano](IT-UO-Topic-character-Part-2#uo-getresistphysical) · [Español](ES-UO-Topic-character-Part-2#uo-getresistphysical) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getresistphysical) · [日本語](JA-UO-Topic-character-Part-2#uo-getresistphysical) · [한국어](KO-UO-Topic-character-Part-2#uo-getresistphysical)

<a name="uo-getresistphysical-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetResistPhysical();
```

현재 캐릭터의 저항 필드(물리 방어구/저항)를 읽습니다.

<a name="uo-getresistphysical-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-getresistphysical-반환값"></a>
### 반환값

int는 클라이언트 모델의 서명된 상태 값, -32768..32767입니다. 음수 값이 유지됩니다. 0는 실제 저항, 데이터 부족 또는 플레이어 누락/파괴일 수 있습니다. GetResist는 알 수 없는 선택기에 대해 0도 제공합니다. bool, ID, 스킬 한계나 저항 한계가 아닙니다. 1는 성공이 아닌 1점을 의미합니다.

<a name="uo-getresistphysical-동작"></a>
### 동작

- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- 게임 스레드에서 읽으면 Player가 필요합니다.PhysicalResistance 현재 플레이어가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 장비가 정렬되지 않고, 보너스가 다시 계산되지 않으며, 상태가 요청되지 않으며, 업데이트를 기다리지 않습니다. 현재 유령은 파괴된 플레이어와 동일하지 않습니다.
- PhysicalResistance - 서버 갑옷/상태 필드: 클래식 서버는 갑옷 등급을 전송할 수 있으며, 저항이 있는 규칙은 물리적 저항을 전송할 수 있습니다. API는 서로 변환되지 않으며 피해 감소율을 계산하지 않습니다. Armor 및 물리적 별칭은 동일한 필드를 읽습니다.
- CharacterStatus는 이름, 체력, 자신의 특성을 변경하기 전에 필요한 신체를 확인한 다음 각 저항 단어를 서명된 Int16으로 변환합니다. 잘린 필수 본문은 이전 데이터를 변경하지 않습니다. 선택적 꼬리 type 6는 동일한 규칙을 유지합니다. 저항 명령은 최대 한계를 읽지 않습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.
- 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다. C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getresistphysical-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getresistphysical-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetResistPhysical();
UO.Print("GetResistPhysical: " + Convert.ToString(result));
```

<a name="uo-getresistphysical-1-저장된-값-인쇄---직접-스크립트"></a>
#### 1. 저장된 값 인쇄 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값은 한 번의 호출 결과를 저장합니다. Convert.ToString는 로그 번호의 형식을 지정합니다. 논쟁은 없습니다. 자신의 성격을 읽을 수 있습니다.

```csharp
var value = UO.GetResistPhysical();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="uo-getresistphysical-2-두-이미지-비교---스크립트-기능"></a>
#### 2. 두 이미지 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 전후 사이에는 UO.Wait(500) 밀리초가 있습니다. 차이는 음수가 될 수 있습니다. 중간 업데이트가 누락될 수 있습니다. 일시 정지는 지연 API이 아닌 예를 나타냅니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistPhysical();
    await Delay(500);
    var after = UO.GetResistPhysical();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getresistphysical-3-최소-저항-테스트-기능-완료---스크립트-클래스"></a>
#### 3. 최소 저항 테스트 기능 완료 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 최소=50는 클라이언트 제한이 아닌 요구 사항의 예입니다. ResistanceAtLeast는 누락된 플레이어를 거부하고 하나의 값을 읽고 bool를 반환합니다: true 또는 값 >= 최소인 경우 false. 저항 자체는 bool가 아닙니다. 함수는 아래에 완전히 선언되어 있습니다.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResistPhysical();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getresistphysical-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getresistphysical-uogetresistphysical--uogetresistphysical"></a>
#### `UO.GetResistPhysical()` — `UO.GetResistPhysical()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistPhysical]`](KO-Runtime-Helpers-2#helper-251466beab753bf2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](KO-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getresistpoison"></a>
## UO.GetResistPoison

[Українська](UO-Topic-character-Part-2#uo-getresistpoison) · [Русский](RU-UO-Topic-character-Part-2#uo-getresistpoison) · [English](EN-UO-Topic-character-Part-2#uo-getresistpoison) · [Deutsch](DE-UO-Topic-character-Part-2#uo-getresistpoison) · [Français](FR-UO-Topic-character-Part-2#uo-getresistpoison) · [Italiano](IT-UO-Topic-character-Part-2#uo-getresistpoison) · [Español](ES-UO-Topic-character-Part-2#uo-getresistpoison) · [繁體中文](ZH-TW-UO-Topic-character-Part-2#uo-getresistpoison) · [日本語](JA-UO-Topic-character-Part-2#uo-getresistpoison) · [한국어](KO-UO-Topic-character-Part-2#uo-getresistpoison)

<a name="uo-getresistpoison-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetResistPoison();
```

현재 캐릭터의 저항 필드인 독을 읽습니다.

<a name="uo-getresistpoison-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-getresistpoison-반환값"></a>
### 반환값

int는 클라이언트 모델의 서명된 상태 값, -32768..32767입니다. 음수 값이 유지됩니다. 0는 실제 저항, 데이터 부족 또는 플레이어 누락/파괴일 수 있습니다. GetResist는 알 수 없는 선택기에 대해 0도 제공합니다. bool, ID, 스킬 한계나 저항 한계가 아닙니다. 1는 성공이 아닌 1점을 의미합니다.

<a name="uo-getresistpoison-동작"></a>
### 동작

- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- 게임 스레드에서 읽으면 Player가 필요합니다.PoisonResistance 현재 플레이어가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 장비가 정렬되지 않고, 보너스가 다시 계산되지 않으며, 상태가 요청되지 않으며, 업데이트를 기다리지 않습니다. 현재 유령은 파괴된 플레이어와 동일하지 않습니다.
- 요소 필드는 확장된 CharacterStatus (0x11), type >= 4로 제공됩니다. 명령 자체는 서버 시대를 확인하지 않습니다. 이러한 필드가 없는 압축/이전 상태는 이전 캐시를 그대로 유지합니다. 새 플레이어는 처음에는 0입니다. 독 저항은 Poisoned 플래그가 아닙니다. 또한 주문 저항 스킬도 아닙니다.
- CharacterStatus는 이름, 체력, 자신의 특성을 변경하기 전에 필요한 신체를 확인한 다음 각 저항 단어를 서명된 Int16으로 변환합니다. 잘린 필수 본문은 이전 데이터를 변경하지 않습니다. 선택적 꼬리 type 6는 동일한 규칙을 유지합니다. 저항 명령은 최대 한계를 읽지 않습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.
- 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다. C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getresistpoison-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getresistpoison-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetResistPoison();
UO.Print("GetResistPoison: " + Convert.ToString(result));
```

<a name="uo-getresistpoison-1-저장된-값-인쇄---직접-스크립트"></a>
#### 1. 저장된 값 인쇄 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값은 한 번의 호출 결과를 저장합니다. Convert.ToString는 로그 번호의 형식을 지정합니다. 논쟁은 없습니다. 자신의 성격을 읽을 수 있습니다.

```csharp
var value = UO.GetResistPoison();
UO.Print("PoisonResistance: " + Convert.ToString(value));
```

<a name="uo-getresistpoison-2-두-이미지-비교---스크립트-기능"></a>
#### 2. 두 이미지 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 전후 사이에는 UO.Wait(500) 밀리초가 있습니다. 차이는 음수가 될 수 있습니다. 중간 업데이트가 누락될 수 있습니다. 일시 정지는 지연 API이 아닌 예를 나타냅니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistPoison();
    await Delay(500);
    var after = UO.GetResistPoison();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getresistpoison-3-최소-저항-테스트-기능-완료---스크립트-클래스"></a>
#### 3. 최소 저항 테스트 기능 완료 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 최소=50는 클라이언트 제한이 아닌 요구 사항의 예입니다. ResistanceAtLeast는 누락된 플레이어를 거부하고 하나의 값을 읽고 bool를 반환합니다: true 또는 값 >= 최소인 경우 false. 저항 자체는 bool가 아닙니다. 함수는 아래에 완전히 선언되어 있습니다.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResistPoison();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getresistpoison-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getresistpoison-uogetresistpoison--uogetresistpoison"></a>
#### `UO.GetResistPoison()` — `UO.GetResistPoison()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistPoison]`](KO-Runtime-Helpers-E#helper-ea5977adf2a186ea).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](KO-Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.PoisonResistance
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
