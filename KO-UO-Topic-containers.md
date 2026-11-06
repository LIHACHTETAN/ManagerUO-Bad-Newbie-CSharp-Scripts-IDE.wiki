[Українська](UO-Topic-containers) · [Русский](RU-UO-Topic-containers) · [English](EN-UO-Topic-containers) · [Deutsch](DE-UO-Topic-containers) · [Français](FR-UO-Topic-containers) · [Italiano](IT-UO-Topic-containers) · [Español](ES-UO-Topic-containers) · [繁體中文](ZH-TW-UO-Topic-containers) · [日本語](JA-UO-Topic-containers) · [한국어](KO-UO-Topic-containers)

# 컨테이너

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

자세한 명령 페이지: [UO.LastContainer](KO-API-UO-LastContainer)

내용을 읽고 대상 컨테이너를 열고 선택합니다. 닫혀 있거나 아직 로드되지 않은 컨테이너는 클라이언트에게 전체 항목 목록을 제공하지 않습니다.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| Backpack | [UO.Backpack](KO-UO-Topic-containers#uobackpack) |
| Bank | [UO.ObjAtLayerEx](KO-UO-Topic-character-Part-4#uoobjatlayerex) · [UO.OpenContainer](KO-UO-Topic-containers#uoopencontainer-1) |
| OpenContainer | [UO.OpenContainer](KO-UO-Topic-containers#uoopencontainer-1) |
| LastContainer | [UO.LastContainer](KO-UO-Topic-containers#uolastcontainer) |
| ContainerOf | [UO.ContainerOf](KO-UO-Topic-containers#uocontainerof) · [UO.GetParent](KO-UO-Topic-containers#uogetparent) |
| IsContainer | [UO.IsContainer](KO-UO-Topic-containers#uoiscontainer) |
| 중첩된 컨테이너 | [UO.GetContent](KO-UO-Topic-containers#uogetcontent) · [UO.FindTypeEx](KO-UO-Topic-search-Part-2#uofindtypeex) · [UO.FindTypesArrayEx](KO-UO-Topic-search-Part-2#uofindtypesarrayex) |
| Receiving Container | [UO.SetReceivingContainer](KO-UO-Topic-containers#uosetreceivingcontainer) · [UO.UnsetReceivingContainer](KO-UO-Topic-containers#uounsetreceivingcontainer) |
| Catch Bag | [UO.SetCatchBag](KO-UO-Topic-containers#uosetcatchbag) · [UO.UnsetCatchBag](KO-UO-Topic-containers#uounsetcatchbag) |
| Container Transfers | [UO.MoveItem](KO-UO-Topic-items-Part-2#uomoveitem) · [UO.MoveItems](KO-UO-Topic-items-Part-2#uomoveitems) · [UO.MassMove](KO-UO-Topic-items#uomassmove-1) · [UO.EmptyContainer](KO-UO-Topic-items#uoemptycontainer) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### Backpack / Ground

[UO.Backpack](KO-UO-Topic-containers#uobackpack) · [UO.Ground](KO-UO-Topic-containers#uoground)

### OpenContainer

[UO.OpenContainer](KO-UO-Topic-containers#uoopencontainer-1)

### LastContainer

[UO.LastContainer](KO-UO-Topic-containers#uolastcontainer)

### ContainerOf

[UO.ContainerOf](KO-UO-Topic-containers#uocontainerof) · [UO.GetParent](KO-UO-Topic-containers#uogetparent) · [UO.ContainerOff](KO-UO-Topic-containers#uocontaineroff)

### IsContainer

[UO.IsContainer](KO-UO-Topic-containers#uoiscontainer)

### 중첩된 컨테이너

[UO.GetContent](KO-UO-Topic-containers#uogetcontent)

### 컨테이너 수령

[UO.SetReceivingContainer](KO-UO-Topic-containers#uosetreceivingcontainer) · [UO.UnsetReceivingContainer](KO-UO-Topic-containers#uounsetreceivingcontainer)

### 캐치백

[UO.SetCatchBag](KO-UO-Topic-containers#uosetcatchbag) · [UO.UnsetCatchBag](KO-UO-Topic-containers#uounsetcatchbag)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.OpenContainer

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-containers#uoopencontainer-1)

```csharp
UO.OpenContainer("lasttarget");
```

### UO.EmptyContainer

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-items#uoemptycontainer)

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

## 전체 명령 참조

---

<a name="uo-backpack"></a>
## UO.Backpack

[Українська](UO-Topic-containers#uobackpack) · [Русский](RU-UO-Topic-containers#uobackpack) · [English](EN-UO-Topic-containers#uobackpack) · [Deutsch](DE-UO-Topic-containers#uobackpack) · [Français](FR-UO-Topic-containers#uobackpack) · [Italiano](IT-UO-Topic-containers#uobackpack) · [Español](ES-UO-Topic-containers#uobackpack) · [繁體中文](ZH-TW-UO-Topic-containers#uobackpack) · [日本語](JA-UO-Topic-containers#uobackpack) · [한국어](KO-UO-Topic-containers#uobackpack)

<a name="uo-backpack-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Backpack();
```

현재 캐릭터가 장착한 배낭의 ID를 반환합니다.

<a name="uo-backpack-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-backpack-반환값"></a>
### 반환값

int - serial/ID, graphic/type, 레이어, 항목 수 또는 bool가 아님. 0—현재 개체가 없습니다. 모든 32 비트 serial가 저장됩니다. != 0를 확인하세요. == true 또는 > 0가 아닙니다. 저장된 결과는 자체적으로 업데이트되지 않습니다. 현재 플레이어의 Backpack 레이어에서 삭제되지 않은 항목을 검색합니다. 플레이어 없음/파괴됨, 배낭이나 가방 제거 없음 - 0. 내용이 아닌 컨테이너를 반환합니다. 새 가방을 만들지 않습니다.

<a name="uo-backpack-동작"></a>
### 동작

- 매개변수가 없습니다. 게임 스트림에서 Invoke를 통해 로컬 데이터를 읽습니다. 스크립트를 취소하면 해당 스레드에 대한 대기가 중단됩니다. 패키지를 보내지 않고, 컨테이너/대상을 열지 않으며, 아이템을 전송하지 않습니다.
- 괄호 없이 내장된 self/backpack는 스크립트 변수로 재정의되지 않는 한 다시 읽혀집니다. 문자열 이름은 수신 명령에 의해 처리됩니다. 운반 대상에서 "self"는 배낭을 의미하고, UO.Self()는 캐릭터의 serial를 반환합니다. ID 컨테이너의 경우 UO.Backpack()를 명시적으로 사용하세요.
- World.Clear는 플레이어를 제거합니다. 후속 판독 결과는 0입니다. 세계에 입장하거나 장착한 가방을 바꾸면 ID가 바뀔 수 있습니다. 개별 읽기는 원자적이지 않습니다. 0이 아닌 ID는 연결, 서버 확인 또는 콘텐츠 로딩을 증명하지 않습니다.

<a name="uo-backpack-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-backpack-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Backpack();
UO.Print("Backpack: " + Convert.ToString(result));
```

<a name="uo-backpack-1-읽기-및-출력-id---직접-스크립트"></a>
#### 1. 읽기 및 출력 ID - 직접 스크립트

**매개변수와 실행 흐름:**

- id는 한 번의 호출 결과를 저장합니다. 로그용 HEX 형식 serial. 이 예에서는 아무 것도 선택하거나 사용하지 않습니다.

```csharp
var id = UO.Backpack();
UO.Print("ID: " + Hex(id));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-backpack-2-변경-감지-id---스크립트-기능"></a>
#### 2. 변경 감지 ID - 스크립트 기능

**매개변수와 실행 흐름:**

- 이전/이후는 250 ms 간격으로 읽혀집니다. UO.Wait는 예시용으로만 추가되었습니다. 평등은 동일한 최종 ID을 의미합니다. 중간 변경사항이 누락될 수 있습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Backpack();
    await Delay(250);
    var after = UO.Backpack();
    if (Truth(before != after))
    {
        UO.Print("ID changed: " + Hex(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-backpack-3-전체-기능-isownserial---스크립트-클래스"></a>
#### 3. 전체 기능 IsOwnSerial - 스크립트 클래스

**매개변수와 실행 흐름:**

- 후보자 - 저장됨 ID LastTarget. IsOwnSerial(후보자)는 하나의 serial를 취하고 bool를 반환합니다. 현재 0이 아닌 자체 ID에 대해 true, 그렇지 않으면 false입니다. 함수 정의가 전체적으로 제공됩니다. 목표는 변하지 않습니다.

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
        var candidate = UO.LastTarget();
        if (Truth(Truth(IsOwnSerial(candidate)) == true))
        {
            UO.Print("Own object selected");
        }
        else
        {
            UO.Print("Different object or no own object");
        }

        return null;
    }

    dynamic IsOwnSerial(dynamic candidate)
    {
        var current = UO.Backpack();
        return Truth(current != 0) && Truth(current == candidate);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-backpack-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-backpack-uobackpack--uobackpack"></a>
#### `UO.Backpack()` — `UO.Backpack()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](KO-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgebackpack): `bridge.Backpack`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "backpack": return new InjectionValue(bridge.Backpack);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-containerof"></a>
## UO.ContainerOf

[Українська](UO-Topic-containers#uocontainerof) · [Русский](RU-UO-Topic-containers#uocontainerof) · [English](EN-UO-Topic-containers#uocontainerof) · [Deutsch](DE-UO-Topic-containers#uocontainerof) · [Français](FR-UO-Topic-containers#uocontainerof) · [Italiano](IT-UO-Topic-containers#uocontainerof) · [Español](ES-UO-Topic-containers#uocontainerof) · [繁體中文](ZH-TW-UO-Topic-containers#uocontainerof) · [日本語](JA-UO-Topic-containers#uocontainerof) · [한국어](KO-UO-Topic-containers#uocontainerof)

<a name="uo-containerof-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.ContainerOf(object? name);
```

항목의 직계 상위 항목을 읽습니다.

<a name="uo-containerof-매개변수"></a>
### 매개변수

- `name` — 특정 객체의 일련번호/ID: int, 10진수/16진수 문자열 또는 별칭 설정 self, backpack, lasttarget, lastobject 또는 이름 AddObject. 이것은 graphic/type가 아닙니다.

<a name="uo-containerof-반환값"></a>
### 반환값

"0x40001234" 형식의 string - 컨테이너/캐릭터 소유자의 serial. 지상에 있는 아이템의 경우 "0x00000000" 또는 "0xFFFFFFFF"입니다. 알 수 없는 이름/개체 또는 모바일의 경우 - "0x00000000". 컨테이너의 graphic도 아니고, 아이템 자체의 ID도 아니고, 중첩된 가방의 루트 소유자도 아닙니다.

<a name="uo-containerof-동작"></a>
### 동작

- 재귀 순회 및 서버 호출 없이 로컬 항목의 컨테이너 필드를 읽습니다. null 결과를 해석하기 전에 Exists를 확인하세요. Ground는 두 가지 유효한 표현을 사용합니다.

<a name="uo-containerof-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-containerof-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.ContainerOf("backpack");
UO.Print("ContainerOf: " + Convert.ToString(result));
```

<a name="uo-containerof-1-항목의-컨테이너-찾기---직접-스크립트"></a>
#### 1. 항목의 컨테이너 찾기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 항목은 발견된 스택의 serial입니다. type=0x0EED는 FindType로만 전송됩니다.
- parent는 배낭을 포함하는 캐릭터가 아니라 실제 배낭을 나타냅니다.

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    var parent = UO.ContainerOf(item);
    UO.Print(Convert.ToString(parent));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-containerof-2-배낭의-주인을-찾아보세요---스크립트-기능"></a>
#### 2. 배낭의 주인을 찾아보세요 - 스크립트 기능

**매개변수와 실행 흐름:**

- 논쟁은 배낭 자체입니다.
- 장착된 배낭의 부모는 캐릭터의 serial가 됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bag = UO.GetSerial("backpack");
    if (Truth(UO.Exists(bag)))
    {
        UO.Print(Convert.ToString(UO.ContainerOf(bag)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-containerof-3-지상의-물건-확인---스크립트-클래스"></a>
#### 3. 지상의 물건 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- GetContent("ground")는 ID 컨테이너 밖의 아이템을 제공합니다.
- 토지에 대한 두 표현 모두 유효합니다. Exists가 없는 하나의 null 부모만으로는 객체의 위치를 ​​추론하기에 충분하지 않습니다.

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
        var items = UO.GetContent("ground");
        if (Truth(ArrayLength(items) > 0))
        {
            var item = items[0];
            if (Truth(UO.Exists(item)))
            {
                UO.Print(Convert.ToString(UO.ContainerOf(item)));
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-containerof-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-containerof-uocontainerofname--uocontainerofany"></a>
#### `UO.ContainerOf(name)` — `UO.ContainerOf(Any)`

**매개변수:** `name` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ContainerOf`](KO-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuocontainerof).
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](KO-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuotrygetobject): `TryGetObject(name, out int id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf`](KO-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgecontainerof): `bridge.ContainerOf(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string ContainerOf(InjectionValue name)

        {

            if (TryGetObject(name, out int id))

            {

                var containerId = bridge.ContainerOf(id);

                if (containerId < 0)

                    return "0xFFFFFFFF";



                return $"0x{containerId:X8}";

            }



            return "0x00000000";

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-containeroff"></a>
## UO.ContainerOff

[Українська](UO-Topic-containers#uocontaineroff) · [Русский](RU-UO-Topic-containers#uocontaineroff) · [English](EN-UO-Topic-containers#uocontaineroff) · [Deutsch](DE-UO-Topic-containers#uocontaineroff) · [Français](FR-UO-Topic-containers#uocontaineroff) · [Italiano](IT-UO-Topic-containers#uocontaineroff) · [Español](ES-UO-Topic-containers#uocontaineroff) · [繁體中文](ZH-TW-UO-Topic-containers#uocontaineroff) · [日本語](JA-UO-Topic-containers#uocontaineroff) · [한국어](KO-UO-Topic-containers#uocontaineroff)

<a name="uo-containeroff-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.ContainerOff();
```

지정된 수신 런타임 컨테이너를 재설정합니다.

<a name="uo-containeroff-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-containeroff-반환값"></a>
### 반환값

void - 반환 값이 없습니다.

<a name="uo-containeroff-동작"></a>
### 동작

- UnsetReceivingContainer를 호출하고 State.ReceivingContainer=0를 씁니다. 명시적인 할당이 없는 다음 Grab 작업에서는 배낭이 있는 경우 배낭을 사용합니다. 항목이 이동하지 않으며 컨테이너 창이 닫히지 않습니다.

<a name="uo-containeroff-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-containeroff-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.ContainerOff");
UO.ContainerOff();
```

<a name="uo-containeroff-1-할당-재설정---직접-스크립트"></a>
#### 1. 할당 재설정 - 직접 스크립트

**매개변수와 실행 흐름:**

- 상태 ReceivingContainer는 0가 됩니다.

```csharp
UO.ContainerOff();
```

<a name="uo-containeroff-2-할당-후-재설정---스크립트-기능"></a>
#### 2. 할당 후 재설정 - 스크립트 기능

**매개변수와 실행 흐름:**

- 할당이 지워졌습니다. 해당 작업은 콘텐츠를 이동하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetReceivingContainer("backpack");
    UO.ContainerOff();
    return null;
}
```

<a name="uo-containeroff-3-재설정---스크립트-클래스"></a>
#### 3. 재설정 - 스크립트 클래스

**매개변수와 실행 흐름:**

- null 상태에서는 반복적인 재설정이 가능합니다.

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
        UO.ContainerOff();
        UO.ContainerOff();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-containeroff-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-containeroff-uocontaineroff--uocontaineroff"></a>
#### `UO.ContainerOff()` — `UO.ContainerOff()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuounsetreceivingcontainer).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnsetReceivingContainer`](KO-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeunsetreceivingcontainer): `bridge.UnsetReceivingContainer()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void UnsetReceivingContainer() => bridge.UnsetReceivingContainer();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getcontent"></a>
## UO.GetContent

[Українська](UO-Topic-containers#uogetcontent) · [Русский](RU-UO-Topic-containers#uogetcontent) · [English](EN-UO-Topic-containers#uogetcontent) · [Deutsch](DE-UO-Topic-containers#uogetcontent) · [Français](FR-UO-Topic-containers#uogetcontent) · [Italiano](IT-UO-Topic-containers#uogetcontent) · [Español](ES-UO-Topic-containers#uogetcontent) · [繁體中文](ZH-TW-UO-Topic-containers#uogetcontent) · [日本語](JA-UO-Topic-containers#uogetcontent) · [한국어](KO-UO-Topic-containers#uogetcontent)

<a name="uo-getcontent-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetContent(object? id);
```

컨테이너나 지상에 적재된 물품의 내용물을 직접 읽어냅니다.

<a name="uo-getcontent-매개변수"></a>
### 매개변수

- `id` — 특정 개체의 일련번호/ID: int, 10진수/16진수 문자열 또는 별칭 설정 self, backpack, lasttarget, lastobject 또는 이름 AddObject. 이것은 graphic/type이 아닙니다. my/backpack 라인은 배낭을 선택합니다. 명시적으로 0, "0" 또는 "ground"로만 대지를 선택합니다. 알 수 없는 별칭, 누락된 배낭, 음수 ID 또는 부적절한 값 유형으로 인해 빈 배열이 생성됩니다.

<a name="uo-getcontent-반환값"></a>
### 반환값

각 직계 하위 항목의 배열<int> - serial. ground/0의 경우 - 컨테이너 외부 품목; 일반 접지 표시 0 및 0xFFFFFFFF가 모두 고려됩니다. 항목이 없으면 빈 배열이 반환됩니다. 목록에는 type가 아닌 ID가 포함되어 있으며 레이어도 없습니다.

<a name="uo-getcontent-동작"></a>
### 동작

- 클라이언트가 이미 다운로드한 데이터를 읽습니다. 이 명령은 전체 서버에서 컨테이너를 열거나 항목을 이동하거나 개체를 다운로드하지 않습니다.
- 배열 - 0부터 시작하는 인덱스가 있는 배열입니다. var에 저장하고, ArrayLength를 확인한 후 접속하세요. 스냅샷을 찍은 후 요소가 세계에서 사라질 수 있습니다. 조치를 취하기 전에 Exists(serial)를 확인하세요.
- 중첩된 백의 재귀 순회, 거리 정렬, Ignore 또는 FindDistance/FindVertical 필터가 없습니다. 일반 FindType 스냅샷은 변경되지 않습니다.
- 열지 않은 상자는 비어 있는 것처럼 보일 수 있습니다. 수신된 데이터가 없다고 해서 서버가 비어 있다는 의미는 아닙니다. 먼저 열린 용기를 사용하고 내용물이 나올 때까지 기다립니다.

<a name="uo-getcontent-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getcontent-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetContent("backpack");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getcontent-1-목록-크기-가져오기---직접-스크립트"></a>
#### 1. 목록 크기 가져오기 - 직접 스크립트

**매개변수와 실행 흐름:**

- ID="backpack" - 현재 캐릭터의 배낭, 직접 중첩된 항목만 해당됩니다.
- 길이 - 레코드 수/ID. 이것은 스택의 양이 아닙니다. 빈 목록은 0을 제공합니다.

```csharp
var items = UO.GetContent("backpack");
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getcontent-2-발견된-모든-항목-탐색-id---스크립트-기능"></a>
#### 2. 발견된 모든 항목 탐색 ID - 스크립트 기능

**매개변수와 실행 흐름:**

- ID="backpack" - 현재 캐릭터의 배낭, 직접 중첩된 항목만 해당됩니다.
- items[i] — 숫자 serial. 16진수는 출력에만 사용됩니다. 루프는 마지막 인덱스에 액세스하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetContent("backpack");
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

<a name="uo-getcontent-3-읽기-전에-첫-번째-기록을-확인하세요---스크립트-수업"></a>
#### 3. 읽기 전에 첫 번째 기록을 확인하세요 - 스크립트 수업

**매개변수와 실행 흐름:**

- ID="backpack" - 현재 캐릭터의 배낭, 직접 중첩된 항목만 해당됩니다.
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
        var items = UO.GetContent("backpack");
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

<a name="uo-getcontent-4-다운로드한-모든-토지-아이템-가져오기---직접-스크립트"></a>
#### 4. 다운로드한 모든 토지 아이템 가져오기 - 직접 스크립트

**매개변수와 실행 흐름:**

- ID="ground"는 명시적으로 지면을 선택합니다. NPC/players는 이 목록에 포함되지 않습니다.
- 여기서 검색 반경은 FindDistance로 제한되지 않습니다. 필터 type 및 거리의 경우 GetWorldItems(type,color,distance)가 있습니다.

```csharp
var groundItems = UO.GetContent("ground");
UO.Print(Convert.ToString(ArrayLength(groundItems)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getcontent-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getcontent-uogetcontentid--uogetcontentany"></a>
#### `UO.GetContent(id)` — `UO.GetContent(Any)`

**매개변수:** `id` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-7).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](KO-Runtime-Helpers-F#injectionscriptruntimenumberconversionstrystr2int): `NumberConversions.TryStr2Int(text, out int literal)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuogetobject): `GetObject(text)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEquipment`](KO-Runtime-Helpers-9#classicuogamemanagersclassicuoinjectionapibridgegetequipment): `bridge.GetEquipment(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent`](KO-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetcontent): `bridge.GetContent(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](KO-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgebackpack): `bridge.Backpack`.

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

<a name="uo-getparent"></a>
## UO.GetParent

[Українська](UO-Topic-containers#uogetparent) · [Русский](RU-UO-Topic-containers#uogetparent) · [English](EN-UO-Topic-containers#uogetparent) · [Deutsch](DE-UO-Topic-containers#uogetparent) · [Français](FR-UO-Topic-containers#uogetparent) · [Italiano](IT-UO-Topic-containers#uogetparent) · [Español](ES-UO-Topic-containers#uogetparent) · [繁體中文](ZH-TW-UO-Topic-containers#uogetparent) · [日本語](JA-UO-Topic-containers#uogetparent) · [한국어](KO-UO-Topic-containers#uogetparent)

<a name="uo-getparent-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetParent(object? objID);
```

항목의 직계 상위 항목을 읽습니다.

<a name="uo-getparent-매개변수"></a>
### 매개변수

- `objID` — 특정 객체의 일련번호/ID: int, 10진수/16진수 문자열 또는 별칭 설정 self, backpack, lasttarget, lastobject 또는 이름 AddObject. 이것은 graphic/type가 아닙니다.

<a name="uo-getparent-반환값"></a>
### 반환값

int - serial 컨테이너/캐릭터 소유자. 지상에 있는 아이템의 경우 클라이언트의 입력에 따라 0 또는 -1(비트 0xFFFFFFFF)입니다. 알 수 없는 물체 또는 모바일의 경우 - 0. 컨테이너의 graphic도 아니고, 아이템 자체의 ID도 아니고, 중첩된 가방의 루트 소유자도 아닙니다.

<a name="uo-getparent-동작"></a>
### 동작

- 재귀 순회 및 서버 호출 없이 로컬 항목의 컨테이너 필드를 읽습니다. null 결과를 해석하기 전에 Exists를 확인하세요. Ground는 두 가지 유효한 표현을 사용합니다.

<a name="uo-getparent-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getparent-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetParent("backpack");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getparent-1-항목의-컨테이너-찾기---직접-스크립트"></a>
#### 1. 항목의 컨테이너 찾기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 항목은 발견된 스택의 serial입니다. type=0x0EED는 FindType로만 전송됩니다.
- parent는 배낭을 포함하는 캐릭터가 아니라 실제 배낭을 나타냅니다.

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    var parent = UO.GetParent(item);
    UO.Print(Convert.ToString(parent));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getparent-2-배낭의-주인을-찾아보세요---스크립트-기능"></a>
#### 2. 배낭의 주인을 찾아보세요 - 스크립트 기능

**매개변수와 실행 흐름:**

- 논쟁은 배낭 자체입니다.
- 장착된 배낭의 부모는 캐릭터의 serial가 됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bag = UO.GetSerial("backpack");
    if (Truth(UO.Exists(bag)))
    {
        UO.Print(Convert.ToString(UO.GetParent(bag)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getparent-3-지상의-물건-확인---스크립트-클래스"></a>
#### 3. 지상의 물건 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- GetContent("ground")는 ID 컨테이너 밖의 아이템을 제공합니다.
- 토지에 대한 두 표현 모두 유효합니다. Exists가 없는 하나의 null 부모만으로는 객체의 위치를 ​​추론하기에 충분하지 않습니다.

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
        var items = UO.GetContent("ground");
        if (Truth(ArrayLength(items) > 0))
        {
            var item = items[0];
            if (Truth(UO.Exists(item)))
            {
                UO.Print(Convert.ToString(UO.GetParent(item)));
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getparent-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getparent-uogetparentobjid--uogetparentany"></a>
#### `UO.GetParent(objID)` — `UO.GetParent(Any)`

**매개변수:** `objID` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf`](KO-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgecontainerof): `bridge.ContainerOf(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getparent": return new InjectionValue(bridge.ContainerOf(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ground"></a>
## UO.Ground

[Українська](UO-Topic-containers#uoground) · [Русский](RU-UO-Topic-containers#uoground) · [English](EN-UO-Topic-containers#uoground) · [Deutsch](DE-UO-Topic-containers#uoground) · [Français](FR-UO-Topic-containers#uoground) · [Italiano](IT-UO-Topic-containers#uoground) · [Español](ES-UO-Topic-containers#uoground) · [繁體中文](ZH-TW-UO-Topic-containers#uoground) · [日本語](JA-UO-Topic-containers#uoground) · [한국어](KO-UO-Topic-containers#uoground)

<a name="uo-ground-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Ground();
```

검색 컨테이너 매개변수 또는 전송 대상에 대한 특수 토지 지정자를 반환합니다.

<a name="uo-ground-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-ground-반환값"></a>
### 반환값

int, 항상 0. 이 0은 false, 검색 오류, ID 항목, graphic, 지도 번호 또는 좌표가 아닌 유효한 지상 지정자입니다. Ground()를 성공의 표시로 확인하지 마세요. 이 값을 전달한 검색 또는 전송 결과를 확인하세요.

<a name="uo-ground-동작"></a>
### 동작

- 매개변수가 없습니다. Ground() 호출 자체는 아무것도 검색하지 않고, 아무것도 이동하지 않으며, 대상을 열지 않으며, 패킷을 보내지 않으며, 이전 검색 결과를 변경하지 않습니다. 게임에 들어가기 전에는 0도 반환합니다.
- FindType, FindList, Count, FindTypeEx, FindTypesArrayEx, CountEx 또는 MoveItem 명령을 컨테이너/대상 위치로 보냅니다. 검색에서는 로드된 월드 개체를 볼 수 있지만 멀리 있는 셀은 로드하지 않습니다. 지상으로 전송하는 경우 X/Y/Z - 컨테이너 창 픽셀이 아닌 세계 좌표입니다.
- FindType(type, color)는 여전히 인벤토리에 표시됩니다. 두 번째 매개변수는 color입니다. 토지의 경우 FindType(type, color, UO.Ground())라고 적습니다. 기존 컴팩트 FindType/MoveItem에서 숫자 -1는 재고를 나타냅니다. 호환되는 FindTypeEx/FindTypesArrayEx/CountEx - 1도 접지로 허용됩니다. UO.Ground() 또는 명시적인 이름 ground을 사용하고, 확인하지 않고 다른 명령 간에 숫자 지정을 전송하지 마십시오.
- 위의 명령과 예제 간의 표기법 차이는 이 클라이언트를 설명합니다.

<a name="uo-ground-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-ground-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Ground();
UO.Print("Ground: " + Convert.ToString(result));
```

<a name="uo-ground-1-토지-기호-읽기---직접-스크립트"></a>
#### 1. 토지 기호 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 목적지는 int 0를 수신하고, Print는 이 숫자를 출력합니다. 호출 자체는 아무것도 버리지 않습니다.

```csharp
var destination = UO.Ground();
UO.Print(Convert.ToString(destination));
```

<a name="uo-ground-2-땅에서-금더미-찾기---스크립트-기능"></a>
#### 2. 땅에서 금더미 찾기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0x0EED - 골드 그래픽; 두 번째 -1는 hue를 의미합니다. Ground()는 전 세계에서 검색을 설정하고, false는 컨테이너 재귀를 비활성화합니다. FindTypeEx는 결과가 없으면 serial 또는 0 중 하나를 반환합니다. != 0는 serial를 확인합니다. 현재 FindDistance/FindVertical 및 목록 Ignore이 사용됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.FindTypeEx(0x0EED, -1, UO.Ground(), false);
    if (Truth(id != 0))
    {
        UO.Print(Hex(id));
    }
    else
    {
        UO.Print("0");
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ground-3-지구상에서-두-개의-그래프를-찾는-완전한-기능---스크립트-클래스"></a>
#### 3. 지구상에서 두 개의 그래프를 찾는 완전한 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- FindGroundTypes(firstType, secondType, 반경, 높이)는 반경=5 및 높이=10로 금 0x0EED 및 흑진주 0x0F7A를 검색합니다. 변수 유형[1]을 선언하면 두 개의 셀이 생성됩니다. 색상[0] 및 컨테이너[0] - 각각 하나씩. 전체 스택은 하나의 결과로 계산됩니다. 유형/색상은 대체 가능하며 교차하는 컨테이너는 중복되지 않습니다 ID. 이 함수는 저장된 배열 serial를 반환합니다. 마지막으로 두 한계를 모두 복원합니다. ID마다 메인 출력이 나옵니다. 기능 코드가 전체적으로 제공됩니다.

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
        var ids = FindGroundTypes(0x0EED, 0x0F7A, 5, 10);
        foreach (var id in ids)
        {
            UO.Print(Hex(id));
        }

        return null;
    }

    dynamic FindGroundTypes(dynamic firstType, dynamic secondType, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = firstType;
        types[1] = secondType;
        dynamic[] colors = new dynamic[checked((int)(0) + 1)];
        colors[0] = -1;
        dynamic[] containers = new dynamic[checked((int)(0) + 1)];
        containers[0] = UO.Ground();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypesArrayEx(types, colors, containers, false);
            return UO.GetFoundItems();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

<a name="uo-ground-4-알려진-항목을-캐릭터의-셀로-이동---직접-스크립트"></a>
#### 4. 알려진 항목을 캐릭터의 셀로 이동 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0x40001001를 사용 가능한 항목의 serial로 바꾸세요. IsObjectExists 먼저 로드된 객체를 확인합니다. MoveItem(아이템, 금액, 목적지, X, Y, Z): 금액=0 - 전체 스택, Ground() - 토지, GetX/GetY/GetZ - 캐릭터의 월드 셀. 결과는 클라이언트가 전송 요청을 수락한 경우 1이고, 그렇지 않은 경우 0입니다. 이는 Ground()이 아닌 MoveItem의 결과이며, 서버의 전송 확인이 아닙니다.

```csharp
var item = 0x40001001;
if (Truth(UO.IsObjectExists(item)))
{
    var result = UO.MoveItem(item, 0, UO.Ground(), UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ground-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-ground-uoground--uoground"></a>
#### `UO.Ground()` — `UO.Ground()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-8).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "ground": return new InjectionValue(0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-iscontainer"></a>
## UO.IsContainer

[Українська](UO-Topic-containers#uoiscontainer) · [Русский](RU-UO-Topic-containers#uoiscontainer) · [English](EN-UO-Topic-containers#uoiscontainer) · [Deutsch](DE-UO-Topic-containers#uoiscontainer) · [Français](FR-UO-Topic-containers#uoiscontainer) · [Italiano](IT-UO-Topic-containers#uoiscontainer) · [Español](ES-UO-Topic-containers#uoiscontainer) · [繁體中文](ZH-TW-UO-Topic-containers#uoiscontainer) · [日本語](JA-UO-Topic-containers#uoiscontainer) · [한국어](KO-UO-Topic-containers#uoiscontainer)

<a name="uo-iscontainer-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsContainer(object? objID);
```

로드된 항목의 그래픽 유형 타일데이터에서 컨테이너 플래그를 확인합니다.

<a name="uo-iscontainer-매개변수"></a>
### 매개변수

- `objID` — 특정 개체의 필수 serial/ID: int, 16진수 문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type이 아닙니다. 지정되지 않은 이름은 0로 해석됩니다. 이 명령은 새 대상을 열지 않습니다.

<a name="uo-iscontainer-반환값"></a>
### 반환값

int 1 - 알려진 항목의 graphic 데이터에 컨테이너 속성이 있습니다. int 0 - 해당 기호가 없으며 개체는 mobile이며 알 수 없거나 삭제되었습니다. 이는 용기에 담긴 물건의 개수도 아니고, 열린 검프의 표시도 아니며, 내용물에 대한 접근 확인도 아닙니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="uo-iscontainer-동작"></a>
### 동작

- 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동할 필요도 없습니다.
- 결과는 읽는 순간을 가리킨다. UO.Wait 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.

<a name="uo-iscontainer-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-iscontainer-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsContainer(UO.GetSerial("lastobject"));
UO.Print("IsContainer: " + Convert.ToString(result));
```

<a name="uo-iscontainer-1-마지막으로-사용한-항목-확인---직접-스크립트"></a>
#### 1. 마지막으로 사용한 항목 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 항목은 개체 type가 아니라 개체 lastobject의 serial입니다.
- 이 명령은 컨테이너 속성만 읽고 열지는 않습니다.

```csharp
var item = UO.GetSerial("lastobject");
if (Truth(UO.IsContainer(item)))
{
    UO.Print("Known container: " + item);
}
else
{
    UO.Print("Not a known container");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-iscontainer-2-검색-전-컨테이너-선택---스크립트-기능"></a>
#### 2. 검색 전 컨테이너 선택 - 스크립트 기능

**매개변수와 실행 흐름:**

- 가방은 사전에 선택해야 하며, 내용물을 고객에게 알려야 합니다.
- FindType는 type 골드, hue 및 serial 컨테이너를 받습니다. 빈 결과는 서버 컨테이너가 비어 있음을 증명하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bag = UO.GetSerial("lasttarget");
    if (Truth(UO.IsContainer(bag)))
    {
        var found = UO.FindType(0x0EED, -1, bag);
        UO.Print("Known gold item: " + found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-iscontainer-3-유무-및-분류-별도-확인---시나리오-등급"></a>
#### 3. 유무 및 분류 별도 확인 - 시나리오 등급

**매개변수와 실행 흐름:**

- Exists과 IsContainer는 동일한 serial에 대한 다른 질문에 답합니다.
- 타일 ​​데이터가 적합하지 않거나 아직 사용할 수 없는 경우 분류가 예상과 다를 수 있습니다. 가슴 권리를 확인하는 데 사용하지 마십시오.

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
        var bag = UO.GetSerial("backpack");
        var exists = UO.Exists(bag);
        var container = UO.IsContainer(bag);
        UO.Print("Loaded: " + Convert.ToString(exists));
        UO.Print("Container flag: " + Convert.ToString(container));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-iscontainer-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-iscontainer-uoiscontainerobjid--uoiscontainerany"></a>
#### `UO.IsContainer(objID)` — `UO.IsContainer(Any)`

**매개변수:** `objID` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-15).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsContainer`](KO-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgeiscontainer): `bridge.IsContainer(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "iscontainer": return new InjectionValue(bridge.IsContainer(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-lastcontainer"></a>
## UO.LastContainer

[Українська](UO-Topic-containers#uolastcontainer) · [Русский](RU-UO-Topic-containers#uolastcontainer) · [English](EN-UO-Topic-containers#uolastcontainer) · [Deutsch](DE-UO-Topic-containers#uolastcontainer) · [Français](FR-UO-Topic-containers#uolastcontainer) · [Italiano](IT-UO-Topic-containers#uolastcontainer) · [Español](ES-UO-Topic-containers#uolastcontainer) · [繁體中文](ZH-TW-UO-Topic-containers#uolastcontainer) · [日本語](JA-UO-Topic-containers#uolastcontainer) · [한국어](KO-UO-Topic-containers#uolastcontainer)

<a name="uo-lastcontainer-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.LastContainer();
```

마지막 컨테이너의 serial를 읽습니다.

<a name="uo-lastcontainer-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-lastcontainer-반환값"></a>
### 반환값

int — 저장됨 serial; 0은 serial이 설치되지 않았음을 의미합니다. bool도 아니고 graphic/type도 아닙니다. 0이 아닌 ID는 세상에 더 이상 존재하지 않을 수 있습니다.

<a name="uo-lastcontainer-동작"></a>
### 동작

- 필드 소스: _world.LastContainer. 이 명령은 개체를 선택하거나 사용하거나 공격하지 않습니다.
- 현재 로컬 상태를 읽습니다. 패키지, 대상 또는 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

<a name="uo-lastcontainer-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-lastcontainer-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.LastContainer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-lastcontainer-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 마지막 컨테이너의 serial를 읽습니다.

```csharp
var id = UO.LastContainer();
UO.Print(Hex(id));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-lastcontainer-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 필드 소스: _world.LastContainer. 이 명령은 개체를 선택하거나 사용하거나 공격하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastContainer();
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print(UO.GetName(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-lastcontainer-3-전체-도우미-기능---스크립트-클래스"></a>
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
        var before = UO.LastContainer();
        UO.Wait(500);
        var after = UO.LastContainer();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-lastcontainer-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-lastcontainer-uolastcontainer--uolastcontainer"></a>
#### `UO.LastContainer()` — `UO.LastContainer()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-19).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastContainer`](KO-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgegetlastcontainer): `bridge.GetLastContainer()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "lastcontainer": return new InjectionValue(bridge.GetLastContainer());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-opencontainer"></a>
## UO.OpenContainer

[Українська](UO-Topic-containers#uoopencontainer-1) · [Русский](RU-UO-Topic-containers#uoopencontainer-1) · [English](EN-UO-Topic-containers#uoopencontainer-1) · [Deutsch](DE-UO-Topic-containers#uoopencontainer-1) · [Français](FR-UO-Topic-containers#uoopencontainer-1) · [Italiano](IT-UO-Topic-containers#uoopencontainer-1) · [Español](ES-UO-Topic-containers#uoopencontainer-1) · [繁體中文](ZH-TW-UO-Topic-containers#uoopencontainer-1) · [日本語](JA-UO-Topic-containers#uoopencontainer-1) · [한국어](KO-UO-Topic-containers#uoopencontainer-1)

<a name="uo-opencontainer-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.OpenContainer(object? id);
void UO.OpenContainer(object? id, object? timeout);
```

컨테이너 열기를 요청합니다.

<a name="uo-opencontainer-매개변수"></a>
### 매개변수

- `id` — 직렬/ID 개체: int, 숫자/16진수 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `timeout` — 선택 사항 int, 밀리초; 기본값은 0입니다. 음수 값은 기대감을 추가하지 않습니다.

<a name="uo-opencontainer-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-opencontainer-동작"></a>
### 동작

- Bridge.OpenContainer는 UseObject(id)를 호출한 다음 시간 초과>0인 경우에만 UO.Wait(timeout)를 호출합니다. 일시 중지는 고정되어 있습니다. 컨테이너의 유무/내용물은 확인되지 않습니다.
- 시간 초과가 없으면 일시 중지가 없습니다. 일시 중지가 끝났다고 해서 콘텐츠가 열렸거나 완전히 로드되었다는 증거로 간주되어서는 안 됩니다.

<a name="uo-opencontainer-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-opencontainer-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.OpenContainer");
UO.OpenContainer("lasttarget");
```

<a name="uo-opencontainer-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 컨테이너 열기를 요청합니다.

```csharp
UO.OpenContainer("lasttarget");
```

<a name="uo-opencontainer-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Bridge.OpenContainer는 UseObject(id)를 호출한 다음 시간 초과>0인 경우에만 UO.Wait(timeout)를 호출합니다. 일시 중지는 고정되어 있습니다. 컨테이너의 유무/내용물은 확인되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.OpenContainer("lasttarget", 1000);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-opencontainer-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 시간 초과가 없으면 일시 중지가 없습니다. 일시 중지가 끝났다고 해서 콘텐츠가 열렸거나 완전히 로드되었다는 증거로 간주되어서는 안 됩니다.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.OpenContainer(id, 1000);
            UO.Print(UO.GetName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-opencontainer-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-opencontainer-uoopencontainerid--uoopencontainerany"></a>
#### `UO.OpenContainer(id)` — `UO.OpenContainer(Any)`

**매개변수:** `id` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.OpenContainer`](KO-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoopencontainer).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenContainer`](KO-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgeopencontainer): `bridge.OpenContainer(GetObject(id), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void OpenContainer(InjectionValue id) => bridge.OpenContainer(GetObject(id), 0);
```

<a name="uo-opencontainer-uoopencontainerid-timeout--uoopencontaineranyany"></a>
#### `UO.OpenContainer(id, timeout)` — `UO.OpenContainer(Any,Any)`

**매개변수:** `id` (Any), `timeout` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.OpenContainer`](KO-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoopencontainer).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenContainer`](KO-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgeopencontainer): `bridge.OpenContainer(GetObject(id), NumberConversions.ToInt(timeout))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(timeout)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void OpenContainer(InjectionValue id, InjectionValue timeout) => bridge.OpenContainer(GetObject(id), NumberConversions.ToInt(timeout));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setcatchbag"></a>
## UO.SetCatchBag

[Українська](UO-Topic-containers#uosetcatchbag) · [Русский](RU-UO-Topic-containers#uosetcatchbag) · [English](EN-UO-Topic-containers#uosetcatchbag) · [Deutsch](DE-UO-Topic-containers#uosetcatchbag) · [Français](FR-UO-Topic-containers#uosetcatchbag) · [Italiano](IT-UO-Topic-containers#uosetcatchbag) · [Español](ES-UO-Topic-containers#uosetcatchbag) · [繁體中文](ZH-TW-UO-Topic-containers#uosetcatchbag) · [日本語](JA-UO-Topic-containers#uosetcatchbag) · [한국어](KO-UO-Topic-containers#uosetcatchbag)

<a name="uo-setcatchbag-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetCatchBag();
void UO.SetCatchBag(object? container);
```

<a name="uo-setcatchbag-매개변수"></a>
### 매개변수

- `container` — 컨테이너의 일련번호, 저장된 이름("backpack" 또는 "my")입니다. 0 할당이 취소됩니다. 인수가 없으면 lastobject가 사용됩니다. 재설정되지 않고 마지막으로 적용된 개체입니다. 이름이 긍정적인 serial로 확인되지 않으면 할당이 제거됩니다. 설치 자체에서는 마이그레이션할 개체의 서버 가용성과 적합성을 확인하지 않습니다.

<a name="uo-setcatchbag-반환값"></a>
### 반환값

void: 반환 값이 없습니다. UO.SetCatchBag(...)인 경우 var 결과 = UO.SetCatchBag(...)를 사용하거나 숫자 1를 확인으로 기대할 수 없습니다. 실제 이동은 별도의 명령(예: Grab)에 의해 수행됩니다.

<a name="uo-setcatchbag-동작"></a>
### 동작

- UO.SetCatchBag() 및 UO.SetReceivingContainer()는 인수 없이 서로 다른 형식 값을 갖습니다. 첫 번째는 lastobject를 취하고 두 번째는 컨테이너를 재설정합니다.
- 명시적 재설정: UO.UnsetCatchBag(), UO.UnsetReceivingContainer() 또는 UO.SetCatchBag(0). 초기화 후 Grab는 별도의 목적 없이 배낭을 사용합니다.
- serial를 설정한다고 해서 서버가 해당 항목을 해당 위치에 배치하는 것을 허용한다는 의미는 아닙니다. 실제 전송 중에 거리, 유무 및 가용성이 확인됩니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="uo-setcatchbag-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-setcatchbag-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetCatchBag");
UO.SetCatchBag();
```

<a name="uo-setcatchbag-1-배낭을-명시적으로-할당---직접-스크립트"></a>
#### 1. 배낭을 명시적으로 할당 - 직접 스크립트

**매개변수와 실행 흐름:**

- 단일 컨테이너 매개변수는 "backpack" 문자열을 수신합니다. 런타임에서는 배낭의 serial에서 이를 허용합니다.
- 호출은 Unit을 반환하기 때문에 var 결과 없이 별도의 줄에 작성됩니다. Print 메시지는 설정을 설명하며 항목 전송을 확인하지 않습니다.

```csharp
var destination = "backpack";
UO.SetCatchBag(destination);
UO.Print("Receiving container: own backpack");
```

<a name="uo-setcatchbag-2-마지막으로-사용한-컨테이너-선택---스크립트-기능"></a>
#### 2. 마지막으로 사용한 컨테이너 선택 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이 오버로드에는 매개변수가 없습니다. 내부적으로 이름은 lastobject입니다.
- 빈 괄호는 재설정을 의미하지 않습니다. 간단히 두 번 클릭하여 적절한 컨테이너를 미리 선택하세요. 실제 휴대용 가방의 사용 가능 여부는 현재 게임 상태에 따라 다릅니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetCatchBag();
    UO.Print("Destination taken from lastobject");
    return null;
}
```

<a name="uo-setcatchbag-3-특정-serial를-설정한-다음-기본-대상인-스크립트-클래스를-반환합니다"></a>
#### 3. 특정 serial를 설정한 다음 기본 대상인 스크립트 클래스를 반환합니다.

**매개변수와 실행 흐름:**

- 첫 번째 호출에서 컨테이너=bag에는 16진수 문자열 serial이 포함되어 있습니다. 0x40001234은 예시이므로 원하는 값으로 바꿔야 합니다.
- 두 번째 호출에서는 컨테이너=0가 할당을 취소합니다. 명시적인 컨테이너가 없는 다음 Grab은 배낭을 사용합니다.
- 재설정은 의도한 캐리 블록 뒤에 위치합니다. 설정 및 재설정은 결과를 반환하지 않으며 항목을 자체적으로 이동하지 않습니다.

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
        var bag = "0x40001234";
        UO.SetCatchBag(bag);
        UO.Print("Configured destination: " + bag);
        UO.SetCatchBag(0);
        UO.Print("Destination reset to the normal backpack fallback");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setcatchbag-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-setcatchbag-uosetcatchbag--uosetcatchbag"></a>
#### `UO.SetCatchBag()` — `UO.SetCatchBag()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-4).
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](KO-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuosetreceivingcontainer): `SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject")`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `arguments[0].ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setcatchbag":

                    SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject");

                    break;
```

<a name="uo-setcatchbag-uosetcatchbagcontainer--uosetcatchbagany"></a>
#### `UO.SetCatchBag(container)` — `UO.SetCatchBag(Any)`

**매개변수:** `container` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-4).
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](KO-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuosetreceivingcontainer): `SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject")`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `arguments[0].ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setcatchbag":

                    SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject");

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setreceivingcontainer"></a>
## UO.SetReceivingContainer

[Українська](UO-Topic-containers#uosetreceivingcontainer) · [Русский](RU-UO-Topic-containers#uosetreceivingcontainer) · [English](EN-UO-Topic-containers#uosetreceivingcontainer) · [Deutsch](DE-UO-Topic-containers#uosetreceivingcontainer) · [Français](FR-UO-Topic-containers#uosetreceivingcontainer) · [Italiano](IT-UO-Topic-containers#uosetreceivingcontainer) · [Español](ES-UO-Topic-containers#uosetreceivingcontainer) · [繁體中文](ZH-TW-UO-Topic-containers#uosetreceivingcontainer) · [日本語](JA-UO-Topic-containers#uosetreceivingcontainer) · [한국어](KO-UO-Topic-containers#uosetreceivingcontainer)

<a name="uo-setreceivingcontainer-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetReceivingContainer();
void UO.SetReceivingContainer(object? id);
```

향후 Grab에 대한 수신 컨테이너를 지정합니다.

<a name="uo-setreceivingcontainer-매개변수"></a>
### 매개변수

- `id` - 선택사항 serial/별칭. "my"/"backpack" - 현재 배낭. 긍정 ID은 존재 확인 없이 유지됩니다. 0/negative/no 인수는 설정을 지웁니다.

<a name="uo-setreceivingcontainer-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-setreceivingcontainer-동작"></a>
### 동작

- 특수한 my/backpack를 제외하고 문자열은 GetObject로 확인됩니다. Bridge.SetReceivingContainer는 State.ReceivingContainer를 할당합니다. 이 호출로는 항목이 전송되지 않습니다.
- 클리어 후 Grab는 명시적인 목적 없이 배낭을 사용합니다. 긍정적인 ID 자체만으로는 컨테이너가 로드되었거나 서버에 액세스할 수 있음을 확인하지 않습니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="uo-setreceivingcontainer-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-setreceivingcontainer-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetReceivingContainer");
UO.SetReceivingContainer();
```

<a name="uo-setreceivingcontainer-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 향후 Grab에 대한 수신 컨테이너를 지정합니다.

```csharp
UO.SetReceivingContainer("backpack");
```

<a name="uo-setreceivingcontainer-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 특수한 my/backpack를 제외하고 문자열은 GetObject로 확인됩니다. Bridge.SetReceivingContainer는 State.ReceivingContainer를 할당합니다. 이 호출로는 항목이 전송되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetReceivingContainer();
    return null;
}
```

<a name="uo-setreceivingcontainer-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 클리어 후 Grab는 명시적인 목적 없이 배낭을 사용합니다. 긍정적인 ID 자체만으로는 컨테이너가 로드되었거나 서버에 액세스할 수 있음을 확인하지 않습니다.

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
        var bag = UO.GetSerial("lastcontainer");
        if (Truth(UO.IsContainer(bag)))
        {
            UO.SetReceivingContainer(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setreceivingcontainer-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-setreceivingcontainer-uosetreceivingcontainer--uosetreceivingcontainer"></a>
#### `UO.SetReceivingContainer()` — `UO.SetReceivingContainer()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](KO-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuosetreceivingcontainer).
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuounsetreceivingcontainer): `UnsetReceivingContainer()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer() => UnsetReceivingContainer();
```

<a name="uo-setreceivingcontainer-uosetreceivingcontainerid--uosetreceivingcontainerinteger"></a>
#### `UO.SetReceivingContainer(id)` — `UO.SetReceivingContainer(Integer)`

**매개변수:** `id` (Integer/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](KO-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuosetreceivingcontainer).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnsetReceivingContainer`](KO-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeunsetreceivingcontainer): `bridge.UnsetReceivingContainer()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReceivingContainer`](KO-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgesetreceivingcontainer): `bridge.SetReceivingContainer(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer(int id)

        {

            if (id <= 0)

                bridge.UnsetReceivingContainer();

            else

                bridge.SetReceivingContainer(id);

        }
```

<a name="uo-setreceivingcontainer-uosetreceivingcontainerid--uosetreceivingcontainerstring"></a>
#### `UO.SetReceivingContainer(id)` — `UO.SetReceivingContainer(String)`

**매개변수:** `id` (Integer/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](KO-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuosetreceivingcontainer).
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](KO-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuosetreceivingcontainer): `SetReceivingContainer(bridge.Backpack)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuogetobject): `GetObject(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](KO-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgebackpack): `bridge.Backpack`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer(string id)

        {

            string name = (id ?? string.Empty).Trim();

            if (name.Equals("my", StringComparison.OrdinalIgnoreCase)

                || name.Equals("backpack", StringComparison.OrdinalIgnoreCase))

            {

                SetReceivingContainer(bridge.Backpack);

                return;

            }

            SetReceivingContainer(GetObject(id));

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-unsetcatchbag"></a>
## UO.UnsetCatchBag

[Українська](UO-Topic-containers#uounsetcatchbag) · [Русский](RU-UO-Topic-containers#uounsetcatchbag) · [English](EN-UO-Topic-containers#uounsetcatchbag) · [Deutsch](DE-UO-Topic-containers#uounsetcatchbag) · [Français](FR-UO-Topic-containers#uounsetcatchbag) · [Italiano](IT-UO-Topic-containers#uounsetcatchbag) · [Español](ES-UO-Topic-containers#uounsetcatchbag) · [繁體中文](ZH-TW-UO-Topic-containers#uounsetcatchbag) · [日本語](JA-UO-Topic-containers#uounsetcatchbag) · [한국어](KO-UO-Topic-containers#uounsetcatchbag)

<a name="uo-unsetcatchbag-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.UnsetCatchBag();
```

Grab에 대한 수신 컨테이너를 지웁니다.

<a name="uo-unsetcatchbag-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-unsetcatchbag-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-unsetcatchbag-동작"></a>
### 동작

- ExecuteLegacyManualAlias가 UnsetReceivingContainer을 호출합니다. 브리지는 ReceivingContainer=0를 할당합니다. 후속 Grab는 배낭을 사용합니다. 이것은 가방 제거가 아닙니다.
- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="uo-unsetcatchbag-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-unsetcatchbag-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.UnsetCatchBag");
UO.UnsetCatchBag();
```

<a name="uo-unsetcatchbag-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- Grab에 대한 수신 컨테이너를 지웁니다.

```csharp
UO.UnsetCatchBag();
```

<a name="uo-unsetcatchbag-2-명시적-옵션---스크립트-기능"></a>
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

<a name="uo-unsetcatchbag-3-전체-도우미-기능---스크립트-클래스"></a>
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
<a name="uo-unsetcatchbag-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-unsetcatchbag-uounsetcatchbag--uounsetcatchbag"></a>
#### `UO.UnsetCatchBag()` — `UO.UnsetCatchBag()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-7).
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuounsetreceivingcontainer): `UnsetReceivingContainer()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "unsetcatchbag": UnsetReceivingContainer(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-unsetreceivingcontainer"></a>
## UO.UnsetReceivingContainer

[Українська](UO-Topic-containers#uounsetreceivingcontainer) · [Русский](RU-UO-Topic-containers#uounsetreceivingcontainer) · [English](EN-UO-Topic-containers#uounsetreceivingcontainer) · [Deutsch](DE-UO-Topic-containers#uounsetreceivingcontainer) · [Français](FR-UO-Topic-containers#uounsetreceivingcontainer) · [Italiano](IT-UO-Topic-containers#uounsetreceivingcontainer) · [Español](ES-UO-Topic-containers#uounsetreceivingcontainer) · [繁體中文](ZH-TW-UO-Topic-containers#uounsetreceivingcontainer) · [日本語](JA-UO-Topic-containers#uounsetreceivingcontainer) · [한국어](KO-UO-Topic-containers#uounsetreceivingcontainer)

<a name="uo-unsetreceivingcontainer-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.UnsetReceivingContainer();
```

저장된 수신 컨테이너를 지웁니다.

<a name="uo-unsetreceivingcontainer-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-unsetreceivingcontainer-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-unsetreceivingcontainer-동작"></a>
### 동작

- UnsetReceivingContainer는 ReceivingContainer=0을 할당합니다. 이어지는 Grab에서는 명시적인 목적 없이 배낭을 사용합니다. 항목이 전송되지 않습니다.
- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="uo-unsetreceivingcontainer-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-unsetreceivingcontainer-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.UnsetReceivingContainer");
UO.UnsetReceivingContainer();
```

<a name="uo-unsetreceivingcontainer-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 저장된 수신 컨테이너를 지웁니다.

```csharp
UO.UnsetReceivingContainer();
```

<a name="uo-unsetreceivingcontainer-2-명시적-옵션---스크립트-기능"></a>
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

<a name="uo-unsetreceivingcontainer-3-전체-도우미-기능---스크립트-클래스"></a>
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
<a name="uo-unsetreceivingcontainer-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-unsetreceivingcontainer-uounsetreceivingcontainer--uounsetreceivingcontainer"></a>
#### `UO.UnsetReceivingContainer()` — `UO.UnsetReceivingContainer()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuounsetreceivingcontainer).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnsetReceivingContainer`](KO-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeunsetreceivingcontainer): `bridge.UnsetReceivingContainer()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void UnsetReceivingContainer() => bridge.UnsetReceivingContainer();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
