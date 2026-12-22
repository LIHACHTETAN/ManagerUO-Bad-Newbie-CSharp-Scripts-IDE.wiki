[Українська](UO-Topic-items-Part-2) · [Русский](RU-UO-Topic-items-Part-2) · [English](EN-UO-Topic-items-Part-2) · [Deutsch](DE-UO-Topic-items-Part-2) · [Français](FR-UO-Topic-items-Part-2) · [Italiano](IT-UO-Topic-items-Part-2) · [Español](ES-UO-Topic-items-Part-2) · [繁體中文](ZH-TW-UO-Topic-items-Part-2) · [日本語](JA-UO-Topic-items-Part-2) · [한국어](KO-UO-Topic-items-Part-2)

# 아이템 — 2

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## 참조 구성

[1](KO-UO-Topic-items) · [2](KO-UO-Topic-items-Part-2)

## 전체 명령 참조

---

<a name="uo-moveitem"></a>
## UO.MoveItem

[Українська](UO-Topic-items-Part-2#uo-moveitem) · [Русский](RU-UO-Topic-items-Part-2#uo-moveitem) · [English](EN-UO-Topic-items-Part-2#uo-moveitem) · [Deutsch](DE-UO-Topic-items-Part-2#uo-moveitem) · [Français](FR-UO-Topic-items-Part-2#uo-moveitem) · [Italiano](IT-UO-Topic-items-Part-2#uo-moveitem) · [Español](ES-UO-Topic-items-Part-2#uo-moveitem) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-moveitem) · [日本語](JA-UO-Topic-items-Part-2#uo-moveitem) · [한국어](KO-UO-Topic-items-Part-2#uo-moveitem)

<a name="uo-moveitem-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.MoveItem(object? id);
int UO.MoveItem(object? id, object? amount);
int UO.MoveItem(object? id, object? amount, object? targetContainer);
int UO.MoveItem(object? item, object? amount, object? container, object? x);
int UO.MoveItem(object? item, object? amount, object? container, object? x, object? y);
int UO.MoveItem(object? id, object? amount, object? targetContainer, object? x, object? y, object? z);
int UO.MoveItem(object? item, object? amount, object? container, object? x, object? y, object? z, object? timeout);
int UO.MoveItem(object? item, object? amount, object? container, object? x, object? y, object? z, object? timeout, object? waitConfirmation);
```

serial로 하나의 특정 아이템/스택을 운반합니다. 포획하여 컨테이너나 땅에 떨어뜨립니다.

<a name="uo-moveitem-매개변수"></a>
### 매개변수

- `id` — 특정 항목/문자의 일련번호: 숫자, 16진수/10진수 문자열, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 또는 저장된 이름 AddObject. 이것은 type이 아닙니다. 개체를 로드해야 합니다. 작업 전에 Exists를 확인하세요.
- `item` — 특정 항목/문자의 일련번호: 숫자, 16진수/10진수 문자열, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 또는 저장된 이름 AddObject. 이것은 type이 아닙니다. 개체를 로드해야 합니다. 작업 전에 Exists를 확인하세요.
- `amount` — 한 스택 안에 있는 단위 수입니다. 0 또는 음수 값은 전체 스택을 의미합니다. 긍정적인 것은 사용 가능한 수량에 의해 제한됩니다. MassMove를 제한하는 것은 스택 수가 아닙니다. 기본값은 0입니다.
- `targetContainer` — 컨테이너의 일련번호 또는 세트 이름 AddObject; backpack/self/my 배낭을 선택하고, receiving/catchbag - SetCatchBag를 선택하고, 배낭이 없으면 배낭을 선택합니다. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus는 올바른 컨테이너로 확인되면 유효합니다. ground 또는 0는 토지를 명시적으로 선택합니다. -1—동일한 배낭 선택기. 알 수 없거나 지정되지 않은 이름으로 인해 항목이 캡처되기 전에 오류가 발생합니다. 목적지 인수가 없으면 배낭이 사용됩니다.
- `container` — 컨테이너의 일련번호 또는 세트 이름 AddObject; backpack/self/my 배낭을 선택하고, receiving/catchbag - SetCatchBag를 선택하고, 배낭이 없으면 배낭을 선택합니다. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus는 올바른 컨테이너로 확인되면 유효합니다. ground 또는 0는 토지를 명시적으로 선택합니다. -1—동일한 배낭 선택기. 알 수 없거나 지정되지 않은 이름으로 인해 항목이 캡처되기 전에 오류가 발생합니다. 목적지 인수가 없으면 배낭이 사용됩니다.
- `x` — 컨테이너 포함 — 검프에 X, 기본값 65535(자동). 지상에 있을 때 - 월드 X, 기본 캐릭터 X.
- `y` - Y 검프 또는 세계 Y; 기본값은 컨테이너의 경우 65535, 랜드의 경우 Y 문자입니다.
- `z` — 기본적으로 컨테이너의 높이는 0 또는 지면에 있는 캐릭터의 Z입니다.
- `timeout` — 일곱 번째 인수: 최대 대기 시간(ms), 기본값 1000; 음수 값은 0와 같습니다. 여덟 번째 waitConfirmation=true에만 사용됩니다.
- `waitConfirmation` — 여덟 번째 인수: true/1에는 관찰된 세계 변화에 대한 기대가 포함됩니다. false/0(기본값)은 요청 전송 결과를 반환합니다.

<a name="uo-moveitem-반환값"></a>
### 반환값

int 1 — 클라이언트가 캡처 및 재설정 요청을 수락했습니다. 0—요청을 완료할 수 없습니다. waitConfirmation=true 경우 컨테이너/좌표의 관찰 가능한 변경 또는 원래 스택의 감소가 추가로 필요합니다. 이는 새로운 스택의 serial도 아니고 전송된 아이템의 개수도 아닙니다. 서버 운영을 거부할 수 있습니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="uo-moveitem-동작"></a>
### 동작

- 1부터 8까지의 모든 인수 길이가 지원됩니다. x가 주어지면 y/z를 생략할 수 있습니다. 설명된 기본값이 사용됩니다.
- 알려진 대상 이름은 캡처 전에 확인됩니다. 접지의 경우 명시적으로 ground/0를 사용하세요. 이름에 오타가 있어도 해당 항목을 바닥에 던져서는 안 됩니다.
- 아이템은 상자, 가방 또는 배낭에 있을 수 있습니다. ground는 원래 컨테이너에 관계없이 지상에 목적지를 설정합니다. 첫 번째 인수는 가슴이나 type가 아닌 항목 자체의 serial을 지정합니다. 팀은 태클 자체를 수행합니다. 먼저 마우스로 항목을 잡을 필요가 없습니다.
- DropCheckCoord가 켜지면 2셀을 넘어 땅에 투기가 거부됩니다. 서버는 추가로 공간 가용성을 확인합니다. X/Y - 검프 픽셀이 아닌 셀을 매핑합니다. Z—네거티브를 포함한 선택한 표면의 높이. 컨테이너의 경우 X/Y는 여전히 용기 내부의 장소를 의미합니다.
- 확인을 기다리는 것은 클라이언트 세계의 상태를 사용합니다. 부분 스택의 경우 수량 감소, 전체의 경우 컨테이너, 지상의 경우 또 다른 X/Y/Z. 컨테이너 내부에서 검프의 정확한 위치는 이러한 예상으로 확인되지 않습니다. 스택이 사라지거나 병합되면 확인이 복잡해질 수 있습니다.
- 이는 별도의 거래 ID 확인이 아닙니다. 항목이 이미 동일한 컨테이너에 있는 경우 컨테이너를 일치한다고 해서 Gump 내에서 새로운 이동이 증명되지는 않습니다.

<a name="uo-moveitem-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-moveitem-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.MoveItem("lasttarget");
UO.Print("MoveItem: " + Convert.ToString(result));
```

<a name="uo-moveitem-1-배낭-속-아이템-전체가-다이렉트-스크립트입니다"></a>
#### 1. 배낭 속 아이템 전체가 다이렉트 스크립트입니다

**매개변수와 실행 흐름:**

- 전리품 - 이름 AddObject; 금액이 누락되었으며 0과 같습니다. 목적지는 배낭입니다.
- 특정 유형의 모든 항목이 아닌 하나의 항목/스택이 전송됩니다.

```csharp
var ok = UO.MoveItem("loot");
UO.Print("Move request: " + Convert.ToString(ok));
```

<a name="uo-moveitem-2-특정-가슴-위치에-대한-스택의-일부---스크립트-기능"></a>
#### 2. 특정 가슴 위치에 대한 스택의 일부 - 스크립트 기능

**매개변수와 실행 흐름:**

- amount=10 한 스택의 단위, chest는 컨테이너의 이름, x/y=60/70, 검프 내부, z=0.
- 수량에 MassMove에서 채택한 "10스택" 값이 없습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.MoveItem("loot", 10, "chest", 60, 70, 0);
    return null;
}
```

<a name="uo-moveitem-3-캐릭터-아래-토지는-시나리오-클래스입니다"></a>
#### 3. 캐릭터 아래 토지는 시나리오 클래스입니다.

**매개변수와 실행 흐름:**

- ground는 토지를 명시적으로 선택합니다. 누락된 X/Y/Z는 캐릭터에서 가져옵니다.
- 다른 지점의 경우 범위와 DropCheckCoord를 고려하여 세계 좌표를 전달합니다.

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
        var ok = UO.MoveItem("loot", 0, "ground");
        return null;
    }
}
```

<a name="uo-moveitem-4-가슴부터-캐릭터-옆-땅바닥까지---직접-대본"></a>
#### 4. 가슴부터 캐릭터 옆 땅바닥까지 - 직접 대본

**매개변수와 실행 흐름:**

- ground_item - 선택한 아이템을 열린 상자에 serial 저장합니다. 원래 상자는 별도의 매개변수로 전달되지 않습니다. amount=0는 전체 스택을 가져옵니다. 예를 들어, 10는 이 스택의 최대 10개 단위를 차지합니다.
- ground는 토지를 명확하게 선택합니다. x/y — 문자로부터 X를 따라 한 셀에 있는 셀의 절대 좌표입니다. z는 문자에서 따온 것이며 인접한 표면의 높이가 같은 경우에 적합합니다. 계단, 테이블, 기타 바닥에 원하는 표면의 실제 Z를 설정하세요.
- sent=1는 클라이언트가 요청을 보내는 것을 의미합니다. 여덟 번째 매개변수가 없으면 서버 확인이 예상되지 않습니다. 0 값은 요청이 실패했음을 의미합니다. 이것은 숫자 플래그입니다 int 1/0: check sent != 0 또는 sent == 0; bool와의 비교는 유효하지 않습니다.
- 발에서 직접 재설정하려면 UO.MoveItem('ground_item', 0, 'ground')이면 충분합니다. 세 좌표는 모두 캐릭터에서 가져옵니다. 상자 안에 배치하려면 ground 대신 serial/상자 이름과 검프 좌표를 지정하세요.

```csharp
UO.AddObject("ground_item");
var x = UO.GetX() + 1;
var y = UO.GetY();
var z = UO.GetZ();
var sent = UO.MoveItem("ground_item", 0, "ground", x, y, z);
if (Truth(sent == 1))
{
    UO.Print("Ground move request sent");
}
else
{
    UO.Print("Ground move request was not sent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-moveitem-5-관찰-가능한-확인-요청---스크립트-기능"></a>
#### 5. 관찰 가능한 확인 요청 - 스크립트 기능

**매개변수와 실행 흐름:**

- waitConfirmation=true이므로 timeout=1500ms가 사용됩니다. x/y=-1 — 자동 배치.
- 0는 이미 전송된 요청에 대한 시간 초과를 나타낼 수 있습니다. 맹목적으로 전송을 반복하지 마십시오. 먼저 상품의 현재 상태를 확인해주세요.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.MoveItem("loot", 0, "backpack", -1, -1, 0, 1500, true);
    if (Truth(ok == 0))
    {
        UO.Print("Move was rejected or not confirmed");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveitem-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-moveitem-uomoveitemid--uomoveitemany"></a>
#### `UO.MoveItem(id)` — `UO.MoveItem(Any)`

**매개변수:** `id` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](KO-Runtime-Helpers-8#helper-868ad4e4b2e9184f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](KO-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id })`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id)

            => CompactMoveItem(new[] { id });
```

<a name="uo-moveitem-uomoveitemid-amount--uomoveitemanyany"></a>
#### `UO.MoveItem(id, amount)` — `UO.MoveItem(Any,Any)`

**매개변수:** `id` (Any), `amount` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](KO-Runtime-Helpers-4#helper-401eee3cd0f92b94).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](KO-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id, amount })`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount)

            => CompactMoveItem(new[] { id, amount });
```

<a name="uo-moveitem-uomoveitemid-amount-targetcontainer--uomoveitemanyanyany"></a>
#### `UO.MoveItem(id, amount, targetContainer)` — `UO.MoveItem(Any,Any,Any)`

**매개변수:** `id` (Any), `amount` (Any), `targetContainer` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](KO-Runtime-Helpers-8#helper-8a3ec2864d6ecb61).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](KO-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id, amount, targetContainer })`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer)

            => CompactMoveItem(new[] { id, amount, targetContainer });
```

<a name="uo-moveitem-uomoveitemitem-amount-container-x--uomoveitemanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x)` — `UO.MoveItem(Any,Any,Any,Any)`

**매개변수:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](KO-Runtime-Helpers-B#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](KO-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<a name="uo-moveitem-uomoveitemitem-amount-container-x-y--uomoveitemanyanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x, y)` — `UO.MoveItem(Any,Any,Any,Any,Any)`

**매개변수:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any), `y` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](KO-Runtime-Helpers-B#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](KO-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<a name="uo-moveitem-uomoveitemid-amount-targetcontainer-x-y-z--uomoveitemanyanyanyanyanyany"></a>
#### `UO.MoveItem(id, amount, targetContainer, x, y, z)` — `UO.MoveItem(Any,Any,Any,Any,Any,Any)`

**매개변수:** `id` (Any), `amount` (Any), `targetContainer` (Any), `x` (Any), `y` (Any), `z` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](KO-Runtime-Helpers-C#helper-c6ff602978ef5c0f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](KO-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id, amount, targetContainer, x, y, z })`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer, InjectionValue x, InjectionValue y, InjectionValue z)

            => CompactMoveItem(new[] { id, amount, targetContainer, x, y, z });
```

<a name="uo-moveitem-uomoveitemitem-amount-container-x-y-z-timeout--uomoveitemanyanyanyanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x, y, z, timeout)` — `UO.MoveItem(Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any), `y` (Any), `z` (Any), `timeout` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](KO-Runtime-Helpers-B#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](KO-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<a name="uo-moveitem-uomoveitemitem-amount-container-x-y-z-timeout-waitconfirmation--uomoveitemanyanyanyanyanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x, y, z, timeout, waitConfirmation)` — `UO.MoveItem(Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any), `y` (Any), `z` (Any), `timeout` (Any), `waitConfirmation` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](KO-Runtime-Helpers-B#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](KO-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moveitems"></a>
## UO.MoveItems

[Українська](UO-Topic-items-Part-2#uo-moveitems) · [Русский](RU-UO-Topic-items-Part-2#uo-moveitems) · [English](EN-UO-Topic-items-Part-2#uo-moveitems) · [Deutsch](DE-UO-Topic-items-Part-2#uo-moveitems) · [Français](FR-UO-Topic-items-Part-2#uo-moveitems) · [Italiano](IT-UO-Topic-items-Part-2#uo-moveitems) · [Español](ES-UO-Topic-items-Part-2#uo-moveitems) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-moveitems) · [日本語](JA-UO-Topic-items-Part-2#uo-moveitems) · [한국어](KO-UO-Topic-items-Part-2#uo-moveitems)

<a name="uo-moveitems-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.MoveItems(object? container, object? itemsType, object? itemsColor, object? moveIntoID, object? x, object? y, object? z, object? delayMS);
```

모든 적합한 품목을 한 컨테이너에서 다른 컨테이너로 또는 지상으로 직접 옮깁니다. 항목은 graphic 및 hue에 의해 선택됩니다. 각 스택은 완전히 전송됩니다. 이것은 물건을 옮기는 것이지 캐릭터 걷기나 MassMove의 대화형 활성화가 아닙니다.

<a name="uo-moveitems-매개변수"></a>
### 매개변수

- `container` — backpack, "backpack", 이름 AddObject 또는 hex-ID와 같은 소스 컨테이너의 일련 번호입니다. 콘텐츠가 이미 다운로드되어 있어야 합니다. 0은 유효한 출처가 아닙니다. ground는 캐릭터 주변의 사물을 선택하지 않습니다. 배낭의 경우 self 대신 backpack를 사용하세요.
- `itemsType` - 그래픽 항목(예: 0x0EED) - 금. ID 사물도 아니고 mobile 몸도 아닙니다. 음수 또는 0xFFFF - 모든 유형. 배열/유형 마스크는 허용되지 않습니다.
- `itemsColor` — Hue 것들. -1(또는 기타 음수) 및 0xFFFF - 모두; 0 - hue 0에만 해당됩니다. serial도 아니고 악명도 아닙니다.
- `moveIntoID` — 대상 컨테이너 또는 개체 별칭의 일련 번호입니다. 배낭용 - backpack. 토지의 경우 - 숫자 0 (또한 ground/"ground"/UO.Ground()). 소스와 대상이 달라야 합니다. - 이 명령에서 1는 backpack의 약자가 아닙니다. Self - serial mobile 배낭을 자동으로 교체하는 대신.
- `x` — 0이 아닌 컨테이너의 경우 검프 내부의 위치입니다. -1,-1 배치는 서버에 맡기세요. 지상 - 세계 좌표 0..65535, 둘 다 필수이며 음수가 아닙니다. 게임 세계의 화면 픽셀도 아니고 경로의 끝점도 아닙니다.
- `y` — 0이 아닌 컨테이너의 경우 검프 내부의 위치입니다. -1,-1 배치는 서버에 맡기세요. 지상 - 세계 좌표 0..65535, 둘 다 필수이며 음수가 아닙니다. 게임 세계의 화면 픽셀도 아니고 경로의 끝점도 아닙니다.
- `z` — 지상에 배치했을 때 세계의 높이. 사이트의 실제 고도를 사용합니다(프로토콜 범위 -128..127). 컨테이너 예시에서는 0를 표시하세요. 이것은 장비 레이어 인덱스가 아닙니다.
- `delayMS` — 승인된 요청 간의 지연 시간(밀리초)입니다. 실제로는 max(GrabDelay, max(0, DelayMS)); 마지막 전송이 전송된 후에도 대기 시간이 있습니다. 350는 350 항목을 의미하지 않으며 350ms 안에 확인을 보장하지 않습니다.

<a name="uo-moveitems-반환값"></a>
### 반환값

등록 object? 하나 이상의 전송 요청이 승인되면 실제로는 int 1/true를 반환하고, 그렇지 않으면 0/false를 반환합니다. 이는 항목 수나 모든 경기가 이월된다는 보장이 아닙니다. 서버가 응답한 후 내용을 확인하세요. 긴급 취소는 절차를 중단하며 false를 반환할 필요가 없습니다.

<a name="uo-moveitems-동작"></a>
### 동작

- 8개의 인수가 모두 필요합니다. 원래 컨테이너의 직계 하위 목록은 한 번 생성됩니다. 재귀 순회가 없습니다. 가방이 목록에 포함되면 포장을 풀지 않고 내용물과 함께 하나의 항목으로 이동됩니다.
- 각 경기의 현재 스택 전체를 가져옵니다. 항목 또는 단위 수에 대한 제한은 이 명령으로 설정되지 않습니다. 이러한 시나리오는 [UO.MassMove](KO-UO-Topic-items#uo-massmove)를 참조하세요. Ignore는 이 샘플의 추가 필터로 사용되지 않습니다.
- 각 작업 전에 항목이 여전히 원래 컨테이너에 있는지 다시 확인합니다. 컨테이너 자체/하위 항목을 중첩하는 것을 금지하고 항목을 사용할 수 없으면 건너뛰게 될 수 있습니다. 대기열은 트랜잭션이 아닙니다. 이미 제출된 작업은 롤백되지 않습니다.
- 소스=0인 경우 동일한 소스/대상 또는 음수 X/Y 접지는 0를 반환하고 오류를 보고합니다. 서버는 해상도, 범위, 용량 및 최종 결과를 결정합니다. 들어 올려진 물건과 동시에 다른 작업을 수행하지 마십시오.

<a name="uo-moveitems-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-moveitems-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.MoveItems("lasttarget", 0x0EED, -1, "backpack", -1, -1, 0, 350);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveitems-1-선택한-상자에서-배낭으로-금을-모으십시오---직접-스크립트"></a>
#### 1. 선택한 상자에서 배낭으로 금을 모으십시오 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0x0EED - type 골드; -1 ~ ItemsColor - 모든 hue. -1,-1 이후 backpack는 지면이 아닌 검프에서의 자동 위치입니다. 350 ms - GrabDelay을 고려한 최소 원하는 지연입니다. 모든 직선 더미의 금은 전체로 간주됩니다.

```csharp
var source = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(source == 0) || Truth(source == UO.Backpack()) || !(Truth(UO.Exists(source))))
{
    return null;
}
var sent = UO.MoveItems(source, 0x0EED, -1, "backpack", -1, -1, 0, 350);
if (Truth(Truth(sent) == false))
{
    UO.Print("No gold transfer request was accepted");
}

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-moveitems-2-가슴-검프의-지정된-위치에-붕대를-놓습니다---스크립트-기능"></a>
#### 2. 가슴 검프의 지정된 위치에 붕대를 놓습니다 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0x0E21 - 인체가 아닌 붕대. backpack는 소스이고, 대상은 가슴의 serial입니다. 모든 경기는 한 점으로 진행됩니다 30,40; 서버는 스택을 병합하거나 위치를 조정할 수 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var destination = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(destination == 0) || Truth(destination == UO.Backpack()) || !(Truth(UO.Exists(destination))))
    {
        return null;
    }

    var sent = UO.MoveItems("backpack", 0x0E21, -1, destination, 30, 40, 0, 350);
    if (Truth(sent != 0))
    {
        UO.Print("Transfer requested; verify the destination contents");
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

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-moveitems-3-선택한-type의-모든-직선-스택을-바닥에-나란히-놓습니다---시나리오-클래스"></a>
#### 3. 선택한 type의 모든 직선 스택을 바닥에 나란히 놓습니다. - 시나리오 클래스

**매개변수와 실행 흐름:**

- itemType는 수량이 아닌 유형을 지정합니다. 모든 직선 스택은 배낭에 들어 있습니다. X+1/Y/Z는 동일한 높이에 있는 인접 지점의 예입니다. 경사면/벽의 경우 올바른 좌표를 선택하세요. 0 월드 모드에는 할당이 필요합니다. true는 수락된 요청에 대해서만 말하고, 출시된 배낭에 대해서는 말하지 않습니다.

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
        if (!(Truth(DropTypeBesideMe(0x0EED))))
        {
            UO.Print("No ground drop request was accepted");
        }

        return null;
    }

    dynamic DropTypeBesideMe(dynamic itemType)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        var x = UO.GetX() + 1;
        var y = UO.GetY();
        var z = UO.GetZ();
        return UO.MoveItems("backpack", itemType, -1, 0, x, y, z, 350);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveitems-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-moveitems-uomoveitemscontainer-itemstype-itemscolor-moveintoid-x-y-z-delayms--uomoveitemsanyanyanyanyanyanyanyany"></a>
#### `UO.MoveItems(container, itemsType, itemsColor, moveIntoID, x, y, z, delayMS)` — `UO.MoveItems(Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `container` (Any), `itemsType` (Any), `itemsColor` (Any), `moveIntoID` (Any), `x` (Any), `y` (Any), `z` (Any), `delayMS` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-4#helper-4bd96a4eb4b62879).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItems`](KO-Runtime-Helpers-7#helper-7261a5608a571268): `bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "moveitems": return new InjectionValue(bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-name"></a>
## UO.Name

[Українська](UO-Topic-items-Part-2#uo-name) · [Русский](RU-UO-Topic-items-Part-2#uo-name) · [English](EN-UO-Topic-items-Part-2#uo-name) · [Deutsch](DE-UO-Topic-items-Part-2#uo-name) · [Français](FR-UO-Topic-items-Part-2#uo-name) · [Italiano](IT-UO-Topic-items-Part-2#uo-name) · [Español](ES-UO-Topic-items-Part-2#uo-name) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-name) · [日本語](JA-UO-Topic-items-Part-2#uo-name) · [한국어](KO-UO-Topic-items-Part-2#uo-name)

<a name="uo-name-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.Name();
```

캐릭터의 이름을 읽습니다.

<a name="uo-name-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-name-반환값"></a>
### 반환값

string은 클라이언트에게 알려진 이름입니다. 빈 문자열은 비어 있거나 알 수 없는 값 또는 객체가 없음을 의미합니다. serial 또는 프로필 경로가 아닙니다. 게임 이름/제목은 언어 IDE로 번역되지 않습니다.

<a name="uo-name-동작"></a>
### 동작

- 이미 수신된 로컬 데이터를 읽습니다. 요청은 공개 상태가 아니며 서버가 업데이트를 보내도록 강제하지 않습니다. 사망, 맵 전환 또는 객체 삭제 후 두 호출 사이에 값이 변경될 수 있습니다.
- C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-name-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-name-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Name();
UO.Print("Name: " + Convert.ToString(result));
```

<a name="uo-name-1-로그인-후-텍스트-표시---직접-스크립트"></a>
#### 1. 로그인 후 텍스트 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 매개변수 없음: self를 읽습니다.
- 빈 문자열은 명시적으로 처리됩니다. 이것은 "0" 텍스트가 아닙니다.

```csharp
var text = UO.Name();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-name-2-로그-메시지에-텍스트-추가---스크립트-기능"></a>
#### 2. 로그 메시지에 텍스트 추가 - 스크립트 기능

**매개변수와 실행 흐름:**

- 당신의 캐릭터가 읽혀지고, 그 값은 라인으로 저장됩니다.
- + 연산자는 문자열을 결합합니다. 이 결과에는 Convert.ToString가 필요하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Name();
    UO.Print("Player имя: " + text);
    return null;
}
```

<a name="uo-name-3-두-스냅샷-비교---시나리오-클래스"></a>
#### 3. 두 스냅샷 비교 - 시나리오 클래스

**매개변수와 실행 흐름:**

- 두 호출 모두 self를 참조합니다. UO.Wait는 일시 정지 1000ms를 설정합니다.
- 그 차이는 데이터를 업데이트하거나 세상을 떠나는 것을 의미할 수 있습니다. 이 예에서는 이름이나 제목을 변경하지 않습니다.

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
        var previous = UO.Name();
        await Delay(1000);
        var current = UO.Name();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-name-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-name-uoname--uoname"></a>
#### `UO.Name()` — `UO.Name()`

**매개변수:** 매개변수가 없습니다.

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Name]`](KO-Runtime-Helpers-3#helper-32330721e3724d05).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](KO-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetName(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddText`](KO-Runtime-Helpers-6#helper-69230d5b0add3341).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-picking"></a>
## UO.Picking

[Українська](UO-Topic-items-Part-2#uo-picking) · [Русский](RU-UO-Topic-items-Part-2#uo-picking) · [English](EN-UO-Topic-items-Part-2#uo-picking) · [Deutsch](DE-UO-Topic-items-Part-2#uo-picking) · [Français](FR-UO-Topic-items-Part-2#uo-picking) · [Italiano](IT-UO-Topic-items-Part-2#uo-picking) · [Español](ES-UO-Topic-items-Part-2#uo-picking) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-picking) · [日本語](JA-UO-Topic-items-Part-2#uo-picking) · [한국어](KO-UO-Topic-items-Part-2#uo-picking)

<a name="uo-picking-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Picking();
```

클라이언트의 커서가 주운 아이템에 의해 점유되어 있는지 확인합니다.

<a name="uo-picking-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-picking-반환값"></a>
### 반환값

int 1 - ItemHold.활성화된 세트; 0 - 설치되지 않았습니다. 이는 ID이나 서버 전달 확인이 아닌 클라이언트 상태입니다. 마우스나 다른 스크립트로 선택한 개체가 고려됩니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="uo-picking-동작"></a>
### 동작

- 독서는 물건을 집거나 떨어뜨리는 것이 아닙니다.
- 직접 전송하려면 Drag/DragItem 결과도 확인하세요. 다른 사람의 바쁜 커서가 원하는 항목을 성공적으로 가져왔다는 의미는 아닙니다.

<a name="uo-picking-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-picking-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Picking();
UO.Print("Picking: " + Convert.ToString(result));
```

<a name="uo-picking-1-상태-표시---직접-스크립트"></a>
#### 1. 상태 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 논쟁이 없습니다.
- 1 또는 0이 표시됩니다.

```csharp
UO.Print(Convert.ToString(UO.Picking()));
```

<a name="uo-picking-2-그립-전-사용-중인-손-확인---스크립트-기능"></a>
#### 2. 그립 전 사용 중인 손 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- 하나의 인수 Drag는 전체 스택을 의미하며 시간 초과=0입니다.
- Picking 클라이언트의 공유 커서를 확인합니다. 동시에 두 개의 독립적인 마이그레이션을 실행하지 마십시오.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Picking() == 0))
    {
        if (Truth(UO.Drag("loot")))
        {
            var dropped = UO.DropItem("backpack", -1, -1, 0);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-picking-3-제한이-있는-자유-커서를-기다립니다---스크립트-클래스"></a>
#### 3. 제한이 있는 자유 커서를 기다립니다 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 확인은 50 ms의 일시 중지를 통해 최대 20회 반복됩니다.
- 이 명령은 커서를 해제하거나 다른 사람의 이동을 취소하지 않습니다.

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
        var tries = 0;
        while (Truth(UO.Picking()) && Truth(tries < 20))
        {
            await Delay(50);
            tries = tries + 1;
        }

        if (Truth(UO.Picking()))
        {
            UO.Print("Cursor is still occupied");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-picking-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-picking-uopicking--uopicking"></a>
#### `UO.Picking()` — `UO.Picking()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Picking`](KO-Runtime-Helpers-7#helper-7252ce62bf60c66b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Picking`](KO-Runtime-Helpers-A#helper-a3ba5525b22895dd): `bridge.Picking()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Picking() => bridge.Picking();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-receiveobjectname"></a>
## UO.ReceiveObjectName

[Українська](UO-Topic-items-Part-2#uo-receiveobjectname) · [Русский](RU-UO-Topic-items-Part-2#uo-receiveobjectname) · [English](EN-UO-Topic-items-Part-2#uo-receiveobjectname) · [Deutsch](DE-UO-Topic-items-Part-2#uo-receiveobjectname) · [Français](FR-UO-Topic-items-Part-2#uo-receiveobjectname) · [Italiano](IT-UO-Topic-items-Part-2#uo-receiveobjectname) · [Español](ES-UO-Topic-items-Part-2#uo-receiveobjectname) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-receiveobjectname) · [日本語](JA-UO-Topic-items-Part-2#uo-receiveobjectname) · [한국어](KO-UO-Topic-items-Part-2#uo-receiveobjectname)

<a name="uo-receiveobjectname-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.ReceiveObjectName(object? id);
void UO.ReceiveObjectName(object? id, object? timeout);
```

원클릭 요청으로 객체의 이름을 요청합니다.

<a name="uo-receiveobjectname-매개변수"></a>
### 매개변수

- `id` — 직렬/ID 개체: int, 숫자/16진수 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `timeout` — 선택 사항 int, 밀리초; 기본값은 0입니다. 음수 값은 기대감을 추가하지 않습니다.

<a name="uo-receiveobjectname-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-receiveobjectname-동작"></a>
### 동작

- Bridge.ReceiveObjectName는 Click(id)를 호출한 다음 GetName(id)가 비어 있을 때까지 max(0,timeout)까지 기다립니다. 25ms 이상 일시 중지하지 마세요. 이미 잘 알려진 이름이 있으면 대기가 즉시 종료됩니다.
- 타임아웃이 없으면 Click만 실행됩니다. 반환 이름이 없습니다. GetName를 별도로 읽으세요. 대기가 끝나면 시간 초과가 발생할 수 있습니다.

<a name="uo-receiveobjectname-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-receiveobjectname-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.ReceiveObjectName");
UO.ReceiveObjectName("lasttarget");
```

<a name="uo-receiveobjectname-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 원클릭 요청으로 객체의 이름을 요청합니다.

```csharp
UO.ReceiveObjectName("lasttarget");
```

<a name="uo-receiveobjectname-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Bridge.ReceiveObjectName는 Click(id)를 호출한 다음 GetName(id)가 비어 있을 때까지 max(0,timeout)까지 기다립니다. 25ms 이상 일시 중지하지 마세요. 이미 잘 알려진 이름이 있으면 대기가 즉시 종료됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.ReceiveObjectName("lasttarget", 1000);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-receiveobjectname-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 타임아웃이 없으면 Click만 실행됩니다. 반환 이름이 없습니다. GetName를 별도로 읽으세요. 대기가 끝나면 시간 초과가 발생할 수 있습니다.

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
            UO.ReceiveObjectName(id, 1000);
            UO.Print(UO.GetName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-receiveobjectname-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-receiveobjectname-uoreceiveobjectnameid--uoreceiveobjectnameany"></a>
#### `UO.ReceiveObjectName(id)` — `UO.ReceiveObjectName(Any)`

**매개변수:** `id` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ReceiveObjectName`](KO-Runtime-Helpers-C#helper-cd2f61ecfb215ff7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReceiveObjectName`](KO-Runtime-Helpers-6#helper-6ede7c066513a832): `bridge.ReceiveObjectName(GetObject(id), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void ReceiveObjectName(InjectionValue id) => bridge.ReceiveObjectName(GetObject(id), 0);
```

<a name="uo-receiveobjectname-uoreceiveobjectnameid-timeout--uoreceiveobjectnameanyany"></a>
#### `UO.ReceiveObjectName(id, timeout)` — `UO.ReceiveObjectName(Any,Any)`

**매개변수:** `id` (Any), `timeout` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ReceiveObjectName`](KO-Runtime-Helpers-1#helper-13660913ea1708f6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReceiveObjectName`](KO-Runtime-Helpers-6#helper-6ede7c066513a832): `bridge.ReceiveObjectName(GetObject(id), NumberConversions.ToInt(timeout))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void ReceiveObjectName(InjectionValue id, InjectionValue timeout) => bridge.ReceiveObjectName(GetObject(id), NumberConversions.ToInt(timeout));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ticksuse"></a>
## UO.TicksUse

[Українська](UO-Topic-items-Part-2#uo-ticksuse) · [Русский](RU-UO-Topic-items-Part-2#uo-ticksuse) · [English](EN-UO-Topic-items-Part-2#uo-ticksuse) · [Deutsch](DE-UO-Topic-items-Part-2#uo-ticksuse) · [Français](FR-UO-Topic-items-Part-2#uo-ticksuse) · [Italiano](IT-UO-Topic-items-Part-2#uo-ticksuse) · [Español](ES-UO-Topic-items-Part-2#uo-ticksuse) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-ticksuse) · [日本語](JA-UO-Topic-items-Part-2#uo-ticksuse) · [한국어](KO-UO-Topic-items-Part-2#uo-ticksuse)

<a name="uo-ticksuse-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.TicksUse();
```

저장된 마크 TicksUse를 읽습니다.

<a name="uo-ticksuse-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-ticksuse-반환값"></a>
### 반환값

int — 런타임 시작부터 10분의 1초 안에 UO.Timer를 표시합니다. 0 - 마크가 아직 설정되지 않았거나 처음 10분의 1초에 이벤트가 발생했습니다. 밀리초나 달력 시간이 아닙니다.

<a name="uo-ticksuse-동작"></a>
### 동작

- ticksUse 필드를 반환합니다. UseObject에 의해 업데이트됩니다. 모든 수동/서버 활동을 자동으로 관찰하는 것은 아닙니다. 명령 자체는 표시를 변경하지 않습니다.
- UO.Timer() - 이 표시는 10분의 1초 단위로 나이를 계산합니다. 마크는 서로 다른 런타임 간에 비교되지 않습니다.

<a name="uo-ticksuse-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-ticksuse-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.TicksUse();
UO.Print("TicksUse: " + Convert.ToString(result));
```

<a name="uo-ticksuse-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 저장된 마크 TicksUse를 읽습니다.

```csharp
var stamp = UO.TicksUse();
UO.Print(stamp);
```

<a name="uo-ticksuse-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ticksUse 필드를 반환합니다. UseObject에 의해 업데이트됩니다. 모든 수동/서버 활동을 자동으로 관찰하는 것은 아닙니다. 명령 자체는 표시를 변경하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var stamp = UO.TicksUse();
    var ageTenths = UO.Timer() - stamp;
    UO.Print(ageTenths);
    return null;
}
```

<a name="uo-ticksuse-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- UO.Timer() - 이 표시는 10분의 1초 단위로 나이를 계산합니다. 마크는 서로 다른 런타임 간에 비교되지 않습니다.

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
        var before = UO.TicksUse();
        UO.Wait(250);
        var after = UO.TicksUse();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ticksuse-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-ticksuse-uoticksuse--uoticksuse"></a>
#### `UO.TicksUse()` — `UO.TicksUse()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.TicksUse`](KO-Runtime-Helpers-8#helper-852f23a33a98af54).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int TicksUse() => ticksUse;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-updateobject"></a>
## UO.UpdateObject

[Українська](UO-Topic-items-Part-2#uo-updateobject) · [Русский](RU-UO-Topic-items-Part-2#uo-updateobject) · [English](EN-UO-Topic-items-Part-2#uo-updateobject) · [Deutsch](DE-UO-Topic-items-Part-2#uo-updateobject) · [Français](FR-UO-Topic-items-Part-2#uo-updateobject) · [Italiano](IT-UO-Topic-items-Part-2#uo-updateobject) · [Español](ES-UO-Topic-items-Part-2#uo-updateobject) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-updateobject) · [日本語](JA-UO-Topic-items-Part-2#uo-updateobject) · [한국어](KO-UO-Topic-items-Part-2#uo-updateobject)

<a name="uo-updateobject-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.UpdateObject(object? id);
```

이미 로드된 개체에 대한 업데이트를 요청합니다.

<a name="uo-updateobject-매개변수"></a>
### 매개변수

- `id` — 직렬/ID 개체: int, 숫자/16진수 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.

<a name="uo-updateobject-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-updateobject-동작"></a>
### 동작

- 모바일의 경우 항목 - SingleClick에 대해 RequestMobileStatus(..., true)가 호출됩니다. serial가 두 로컬 테이블 모두에 없으면 아무 작업도 수행되지 않습니다. 알 수 없는 개체를 다운로드하거나 업데이트를 확인하는 것이 아닙니다.
- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

<a name="uo-updateobject-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-updateobject-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.UpdateObject");
UO.UpdateObject(UO.GetSerial("lasttarget"));
```

<a name="uo-updateobject-1-직접-통화---직접-스크립트"></a>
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

<a name="uo-updateobject-2-명시적-옵션---스크립트-기능"></a>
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

<a name="uo-updateobject-3-전체-도우미-기능---스크립트-클래스"></a>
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
<a name="uo-updateobject-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-updateobject-uoupdateobjectid--uoupdateobjectany"></a>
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

---

<a name="uo-usefromground"></a>
## UO.UseFromGround

[Українська](UO-Topic-items-Part-2#uo-usefromground) · [Русский](RU-UO-Topic-items-Part-2#uo-usefromground) · [English](EN-UO-Topic-items-Part-2#uo-usefromground) · [Deutsch](DE-UO-Topic-items-Part-2#uo-usefromground) · [Français](FR-UO-Topic-items-Part-2#uo-usefromground) · [Italiano](IT-UO-Topic-items-Part-2#uo-usefromground) · [Español](ES-UO-Topic-items-Part-2#uo-usefromground) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-usefromground) · [日本語](JA-UO-Topic-items-Part-2#uo-usefromground) · [한국어](KO-UO-Topic-items-Part-2#uo-usefromground)

<a name="uo-usefromground-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.UseFromGround(object? @type);
int UO.UseFromGround(object? @type, object? color);
```

지상/세계에서 주어진 graphic의 객체를 검색하고 즉시 해당 애플리케이션을 호출합니다. 일반적으로 배낭을 여는 등 가까운 물체에 사용됩니다. 이 런타임의 중요한 기능: 검색은 FindType를 기반으로 하며 동일한 body로 mobile도 찾을 수 있습니다. 이는 엄밀히 말하면 항목만 선택하는 것이 아닙니다. 명시적인 반경과 가장 가까운 선택 항목이 있는 항목의 경우 UseType(..., ground, ...)를 사용하세요.

<a name="uo-usefromground-매개변수"></a>
### 매개변수

- `type` - 필수 graphic. 예를 들어 0x0E75는 배낭입니다. 숫자 또는 숫자 16진수 문자열. 음수/0xFFFF — 모든 graphic. 0x0190(남성) 및 0x0191(여성)과 같은 신체 값은 mobile를 선택할 수 있습니다. type 항목을 대체하지 마세요. 이 양식에서는 두 가지 유형이 동시에 전송되지 않습니다.
- `color` - 선택 사항 hue, 기본값 - 1(모든 것). 음수/0xFFFF - 모두, 0 - hue 0만. 다른 매개변수는 없습니다. 컨테이너, 거리, 가장 가까운 및 maxZ는 이 명령에 추가되지 않습니다.

<a name="uo-usefromground-반환값"></a>
### 반환값

int - 발견된 첫 번째 개체의 serial는 UseObject 또는 0에 전달됩니다. 이것은 graphic도 아니고 true/false도 아닌 개체의 개수가 아닙니다. 개체를 찾을 수 있지만 서버에서 해당 개체의 사용을 허용하지 않을 수 있습니다. id != 0 와 예상되는 게임 효과를 별도로 확인하세요.

<a name="uo-usefromground-동작"></a>
### 동작

- 현재 FindDistance 및 FindVertical를 사용하고 Ignore를 고려합니다. 검색 컨테이너는 ground로 고정되고 중첩된 콘텐츠는 탐색되지 않습니다. 모바일은 self를 제외합니다. 생명/가시성/악명에 대한 별도의 제한은 없습니다.
- FindItem/FindCount/GetFoundItems를 모든 검색 일치 항목으로 업데이트하지만 첫 번째 결과만 적용합니다. 가장 가까운 것이 보장되지는 않습니다. 월드 객체는 모바일보다 먼저 확인됩니다.
- 배낭에 있는 아이템을 집거나, 캐릭터를 움직이지 않으며, 서버 응답이나 대상의 종료를 기다리지 않습니다. 일치하는 항목이 없으면 메시지를 인쇄합니다. 아무런 조치 없이 검색하려면 [UO.FindType](KO-UO-Topic-search-Part-2#uo-findtype)를 사용하세요.

<a name="uo-usefromground-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-usefromground-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.UseFromGround(0x0E75);
UO.Print("UseFromGround: " + Convert.ToString(result));
```

<a name="uo-usefromground-1-표준-유형의-누워있는-배낭-열기---직접-스크립트"></a>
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

<a name="uo-usefromground-2-같은-높이-근처에-원하는-색상의-백팩을-적용---스크립트-기능"></a>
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

<a name="uo-usefromground-3-명시적-검색-반경을-포함한-전체-기능---스크립트-클래스"></a>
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
<a name="uo-usefromground-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-usefromground-uousefromgroundtype--uousefromgroundany"></a>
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

<a name="uo-usefromground-uousefromgroundtype-color--uousefromgroundanyany"></a>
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

---

<a name="uo-useitemonmobile"></a>
## UO.UseItemOnMobile

[Українська](UO-Topic-items-Part-2#uo-useitemonmobile) · [Русский](RU-UO-Topic-items-Part-2#uo-useitemonmobile) · [English](EN-UO-Topic-items-Part-2#uo-useitemonmobile) · [Deutsch](DE-UO-Topic-items-Part-2#uo-useitemonmobile) · [Français](FR-UO-Topic-items-Part-2#uo-useitemonmobile) · [Italiano](IT-UO-Topic-items-Part-2#uo-useitemonmobile) · [Español](ES-UO-Topic-items-Part-2#uo-useitemonmobile) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-useitemonmobile) · [日本語](JA-UO-Topic-items-Part-2#uo-useitemonmobile) · [한국어](KO-UO-Topic-items-Part-2#uo-useitemonmobile)

<a name="uo-useitemonmobile-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.UseItemOnMobile(object? itemSerial, object? targetSerial);
```

캐릭터의 타겟을 준비하고 아이템을 사용합니다.

<a name="uo-useitemonmobile-매개변수"></a>
### 매개변수

- `itemSerial` — 직렬/ID 개체: int, 숫자/16진수 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `targetSerial` — 직렬/ID 개체: int, 숫자/16진수 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.

<a name="uo-useitemonmobile-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-useitemonmobile-동작"></a>
### 동작

- ExecuteClientApiCompatibility 먼저 브리지WaitTargetObject(TargetSerial)를 호출한 다음 브리지UseObject(ItemSerial)를 호출합니다. 인수는 교환되지 않습니다. 이러한 직접 브리지 호출은 TicksTarget/TicksUse 런타임을 업데이트하지 않습니다.
- 대상/항목 유형을 확인하지 않으며 커서를 기다리지 않습니다. 사용하기 전에 대상을 준비하면 빠르게 도착하는 대상이 누락되는 것을 방지할 수 있지만 서버는 여전히 해당 작업이 유효한지 여부를 판단합니다.

<a name="uo-useitemonmobile-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-useitemonmobile-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.UseItemOnMobile");
UO.UseItemOnMobile("0x40001234", "self");
```

<a name="uo-useitemonmobile-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 캐릭터의 타겟을 준비하고 아이템을 사용합니다.

```csharp
UO.UseItemOnMobile("0x40001234", "self");
```

<a name="uo-useitemonmobile-2-명시적-옵션---스크립트-기능"></a>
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

<a name="uo-useitemonmobile-3-전체-도우미-기능---스크립트-클래스"></a>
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
<a name="uo-useitemonmobile-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-useitemonmobile-uouseitemonmobileitemserial-targetserial--uouseitemonmobileanyany"></a>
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

---

<a name="uo-useobject"></a>
## UO.UseObject

[Українська](UO-Topic-items-Part-2#uo-useobject) · [Русский](RU-UO-Topic-items-Part-2#uo-useobject) · [English](EN-UO-Topic-items-Part-2#uo-useobject) · [Deutsch](DE-UO-Topic-items-Part-2#uo-useobject) · [Français](FR-UO-Topic-items-Part-2#uo-useobject) · [Italiano](IT-UO-Topic-items-Part-2#uo-useobject) · [Español](ES-UO-Topic-items-Part-2#uo-useobject) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-useobject) · [日本語](JA-UO-Topic-items-Part-2#uo-useobject) · [한국어](KO-UO-Topic-items-Part-2#uo-useobject)

<a name="uo-useobject-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.UseObject(object? objID);
```

serial로 객체의 사용을 요청합니다. 브리지 통화 GameActions.DoubleClick; type 항목이 검색되지 않습니다.

<a name="uo-useobject-매개변수"></a>
### 매개변수

- `objID` — 직렬/ID 개체: int, 숫자/16진수 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.

<a name="uo-useobject-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-useobject-동작"></a>
### 동작

- GetObject는 별칭을 허용합니다. 알 수 없는 이름은 -1를 제공합니다. 호출 후 런타임은 TicksUse를 UO.Timer 값으로 업데이트합니다. 서버의 확인이 아닌 요청의 순간입니다.
- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

<a name="uo-useobject-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-useobject-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.UseObject");
UO.UseObject(UO.GetSerial("lasttarget"));
```

<a name="uo-useobject-1-직접-통화---직접-스크립트"></a>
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

<a name="uo-useobject-2-명시적-옵션---스크립트-기능"></a>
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

<a name="uo-useobject-3-전체-도우미-기능---스크립트-클래스"></a>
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
<a name="uo-useobject-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-useobject-uouseobjectobjid--uouseobjectany"></a>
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

<a name="uo-useobject-uouseobjectobjid--uouseobjectinteger"></a>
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

<a name="uo-useobject-uouseobjectobjid--uouseobjectstring"></a>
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

---

<a name="uo-usetype"></a>
## UO.UseType

[Українська](UO-Topic-items-Part-2#uo-usetype) · [Русский](RU-UO-Topic-items-Part-2#uo-usetype) · [English](EN-UO-Topic-items-Part-2#uo-usetype) · [Deutsch](DE-UO-Topic-items-Part-2#uo-usetype) · [Français](FR-UO-Topic-items-Part-2#uo-usetype) · [Italiano](IT-UO-Topic-items-Part-2#uo-usetype) · [Español](ES-UO-Topic-items-Part-2#uo-usetype) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-usetype) · [日本語](JA-UO-Topic-items-Part-2#uo-usetype) · [한국어](KO-UO-Topic-items-Part-2#uo-usetype)

<a name="uo-usetype-c-시그니처"></a>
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

<a name="uo-usetype-매개변수"></a>
### 매개변수

- `type` — 항목의 그래픽: 숫자 또는 16진수 문자열; 예를 들어, 0x0F0C는 치유 물약의 일종이고, 0x0E75는 배낭입니다. serial 또는 body 문자가 아닙니다. 음수 또는 0xFFFF는 모든 type을 허용합니다. 의미 있는 행동을 위해서는 정확한 graphic가 더 좋습니다.
- `color` — 항목의 색상, 기본값 - 1 (모든 것). 음수 또는 0xFFFF는 필터를 제거합니다. 0는 도색되지 않은 항목을 선택합니다. 악명도 아니고 텍스트의 색상도 아닙니다.
- `container` — 기본값 -1: 배낭과 적재된 하위 컨테이너. "my"도 같은 의미입니다. "backpack" 또는 컨테이너의 명시적인 serial는 재귀 순회 루트를 지정합니다. ground/"ground"/UO.Ground(), 숫자 0/1는 세계의 객체만을 나타냅니다. Self은 backpack의 동의어가 아닙니다. 명시적인 배낭을 사용하십시오. 알 수 없거나 null 개체 별칭은 배낭으로 해결될 수 있습니다. 먼저 Exists를 사용하여 전송된 컨테이너를 확인하세요.
- `distance` — 경로 길이가 아닌 최대 기하학적 X/Y 범위입니다. 기본 또는 음수 인수는 FindDistance입니다. 0는 동일한 셀을 의미합니다. 컨테이너에 담긴 품목의 경우 클라이언트는 소유자와의 거리를 고려합니다.
- `nearest` — 기본값 true: 가장 가까운 것을 선택하고 동일할 경우 더 작은 것 serial를 선택합니다. false: 정렬 없이 순회에서 처음 발견되었습니다. 항목 수나 실행 모드가 아닙니다.
- `maxZ` — 캐릭터와의 세계 높이 Z의 최대 절대 차이입니다. 기본 또는 음수 인수는 FindVertical입니다. 0에는 동일한 Z이 필요합니다. 가방에 들어 있는 아이템의 경우, 바닥에 있는 외부 용기의 높이 또는 소유자 캐릭터가 사용됩니다. 내부 검프 좌표는 월드 좌표로 간주되지 않습니다. 이는 보행 가능성이나 시선 확인이 아닌 높이 필터입니다.

<a name="uo-usetype-반환값"></a>
### 반환값

int - UseObject가 호출되는 항목의 serial 0 일치하는 항목이 없는 경우. ReturnKind object에 등록해도 되나요? 실제로 숫자를 반환합니다. 이는 true/false 또는 서버의 사용 확인이 아닙니다. Used == true 대신 사용됨 != 0를 확인하세요. 효과가 성공하려면 상태, 내용, 로그에 대한 별도의 확인이 필요합니다.

<a name="uo-usetype-동작"></a>
### 동작

- 1에서 6 인수. 범위를 설정하려면 색상과 컨테이너도 지정하세요. maxZ를 지정하려면 6개 위치를 모두 완료하세요. 배열 type, 마스크 | 이 명령에서는 추가 목표를 허용하지 않습니다.
- int/string를 사용하는 일반 양식과 확장 양식은 CompactUseType를 사용합니다: 항목만, Ignore, 거리 및 높이; 컨테이너는 이미 로드된 콘텐츠를 반복적으로 탐색합니다. 로딩 컨테이너는 자동으로 열리지 않습니다. FindItem/FindCount/GetFoundItems는 이 분기에서 업데이트되지 않습니다.
- 공유 소유자 및 컨테이너의 높이는 각 스택에 대한 순회 반복을 피하기 위해 호출당 한 번 계산됩니다. 원형 또는 지나치게 깊은 컨테이너 체인(루트가 없는 128 링크)은 높이 일치로 사용되지 않습니다.
- 2개의 object?의 공통 호환 등록을 유지했습니다. 통화를 브리지로 라우팅합니다.UseType 배낭 위에서 FindType를 사용하여 찾기*를 업데이트하고 첫 번째 결과를 선택합니다. 예측 가능한 압축 형식을 위해서는 부적절한 값 유형의 암시적 변환보다는 int/string를 사용하세요.
- UseObject는 시전 동작을 보내지만 명령은 대상, 치유, 음주, 창 열기, 서버 장애를 기다리지 않습니다. 검색 범위는 서버에서 허용하는 사용 범위를 확장하지 않습니다.
- 일치하는 항목이 없으면 압축 형식은 메시지를 인쇄하고 0를 반환합니다. 문자/연결이 없는 경우 결과는 행위 권한으로 간주되어서는 안 됩니다. 정확한 ID을 위해서는 [UO.UseObject](KO-UO-Topic-items-Part-2#uo-useobject)를 사용하세요.

<a name="uo-usetype-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-usetype-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.UseType(0x0F0C);
UO.Print("UseType: " + Convert.ToString(result));
```

<a name="uo-usetype-1-배낭에서-치유-물약-적용---직접-스크립트"></a>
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

<a name="uo-usetype-2-두-셀-내-지상에서-가장-가까운-배낭-열기---스크립트-기능"></a>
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

<a name="uo-usetype-3-미리-선택된-컨테이너의-아이템-사용---시나리오-클래스"></a>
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
<a name="uo-usetype-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-usetype-uousetypetype--uousetypeinteger"></a>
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

<a name="uo-usetype-uousetypetype--uousetypestring"></a>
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

<a name="uo-usetype-uousetypetype-color--uousetypeanyany"></a>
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

<a name="uo-usetype-uousetypetype-color--uousetypeintegerinteger"></a>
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

<a name="uo-usetype-uousetypetype-color--uousetypeintegerstring"></a>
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

<a name="uo-usetype-uousetypetype-color--uousetypestringinteger"></a>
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

<a name="uo-usetype-uousetypetype-color--uousetypestringstring"></a>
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

<a name="uo-usetype-uousetypetype-color-container--uousetypeanyanyany"></a>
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

<a name="uo-usetype-uousetypetype-color-container-distance--uousetypeanyanyanyany"></a>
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

<a name="uo-usetype-uousetypetype-color-container-distance-nearest--uousetypeanyanyanyanyany"></a>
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

<a name="uo-usetype-uousetypetype-color-container-distance-nearest-maxz--uousetypeanyanyanyanyanyany"></a>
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

---

<a name="uo-useworldobject"></a>
## UO.UseWorldObject

[Українська](UO-Topic-items-Part-2#uo-useworldobject) · [Русский](RU-UO-Topic-items-Part-2#uo-useworldobject) · [English](EN-UO-Topic-items-Part-2#uo-useworldobject) · [Deutsch](DE-UO-Topic-items-Part-2#uo-useworldobject) · [Français](FR-UO-Topic-items-Part-2#uo-useworldobject) · [Italiano](IT-UO-Topic-items-Part-2#uo-useworldobject) · [Español](ES-UO-Topic-items-Part-2#uo-useworldobject) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-useworldobject) · [日本語](JA-UO-Topic-items-Part-2#uo-useworldobject) · [한국어](KO-UO-Topic-items-Part-2#uo-useworldobject)

<a name="uo-useworldobject-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.UseWorldObject(object? serialOrName);
```

serialOrName부터 GetObject까지 활성화하고 UseObject를 호출합니다. 문자열 이름은 이름 graphic/type이 아닌 개체 별칭입니다.

<a name="uo-useworldobject-매개변수"></a>
### 매개변수

- `serialOrName` — 직렬/ID 개체: int, 숫자/16진수 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.

<a name="uo-useworldobject-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-useworldobject-동작"></a>
### 동작

- UserObject에 직접 메타데이터에 등록되었습니다. 이는 서버 전체 검색이 아닌 serial의 일반적인 사용입니다.
- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

<a name="uo-useworldobject-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-useworldobject-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.UseWorldObject");
UO.UseWorldObject(UO.GetSerial("lasttarget"));
```

<a name="uo-useworldobject-1-직접-통화---직접-스크립트"></a>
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

<a name="uo-useworldobject-2-명시적-옵션---스크립트-기능"></a>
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

<a name="uo-useworldobject-3-전체-도우미-기능---스크립트-클래스"></a>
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
<a name="uo-useworldobject-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-useworldobject-uouseworldobjectserialorname--uouseworldobjectany"></a>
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

---

<a name="uo-userobject"></a>
## UO.UserObject

[Українська](UO-Topic-items-Part-2#uo-userobject) · [Русский](RU-UO-Topic-items-Part-2#uo-userobject) · [English](EN-UO-Topic-items-Part-2#uo-userobject) · [Deutsch](DE-UO-Topic-items-Part-2#uo-userobject) · [Français](FR-UO-Topic-items-Part-2#uo-userobject) · [Italiano](IT-UO-Topic-items-Part-2#uo-userobject) · [Español](ES-UO-Topic-items-Part-2#uo-userobject) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-userobject) · [日本語](JA-UO-Topic-items-Part-2#uo-userobject) · [한국어](KO-UO-Topic-items-Part-2#uo-userobject)

<a name="uo-userobject-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.UserObject(object? serialOrName);
```

serialOrName부터 GetObject까지 활성화하고 UseObject를 호출합니다. 문자열 이름은 이름 graphic/type이 아닌 개체 별칭입니다.

<a name="uo-userobject-매개변수"></a>
### 매개변수

- `serialOrName` — 직렬/ID 개체: int, 숫자/16진수 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.

<a name="uo-userobject-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-userobject-동작"></a>
### 동작

- UO.UseWorldObject와 사용 경로가 동일합니다. 이 명령은 사용자 정의 개체를 생성하거나 AddObject 이름을 추가하지 않습니다.
- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

<a name="uo-userobject-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-userobject-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.UserObject");
UO.UserObject(UO.GetSerial("lasttarget"));
```

<a name="uo-userobject-1-직접-통화---직접-스크립트"></a>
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

<a name="uo-userobject-2-명시적-옵션---스크립트-기능"></a>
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

<a name="uo-userobject-3-전체-도우미-기능---스크립트-클래스"></a>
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
<a name="uo-userobject-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-userobject-uouserobjectserialorname--uouserobjectany"></a>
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
