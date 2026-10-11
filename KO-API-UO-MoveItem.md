[Українська](API-UO-MoveItem) · [Русский](RU-API-UO-MoveItem) · [English](EN-API-UO-MoveItem) · [Deutsch](DE-API-UO-MoveItem) · [Français](FR-API-UO-MoveItem) · [Italiano](IT-API-UO-MoveItem) · [Español](ES-API-UO-MoveItem) · [繁體中文](ZH-TW-API-UO-MoveItem) · [日本語](JA-API-UO-MoveItem) · [한국어](KO-API-UO-MoveItem)

# UO.MoveItem

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.MoveItem(object? arg0);
int UO.MoveItem(object? arg0, object? arg1);
int UO.MoveItem(object? arg0, object? arg1, object? arg2);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

serial로 하나의 특정 아이템/스택을 운반합니다. 포획하여 컨테이너나 땅에 떨어뜨립니다.

## 매개변수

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

## 반환값

int 1 — 클라이언트가 캡처 및 재설정 요청을 수락했습니다. 0—요청을 완료할 수 없습니다. waitConfirmation=true 경우 컨테이너/좌표의 관찰 가능한 변경 또는 원래 스택의 감소가 추가로 필요합니다. 이는 새로운 스택의 serial도 아니고 전송된 아이템의 개수도 아닙니다. 서버 운영을 거부할 수 있습니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

## 동작

- 1부터 8까지의 모든 인수 길이가 지원됩니다. x가 주어지면 y/z를 생략할 수 있습니다. 설명된 기본값이 사용됩니다.
- 알려진 대상 이름은 캡처 전에 확인됩니다. 접지의 경우 명시적으로 ground/0를 사용하세요. 이름에 오타가 있어도 해당 항목을 바닥에 던져서는 안 됩니다.
- 아이템은 상자, 가방 또는 배낭에 있을 수 있습니다. ground는 원래 컨테이너에 관계없이 지상에 목적지를 설정합니다. 첫 번째 인수는 가슴이나 type가 아닌 항목 자체의 serial을 지정합니다. 팀은 태클 자체를 수행합니다. 먼저 마우스로 항목을 잡을 필요가 없습니다.
- DropCheckCoord가 켜지면 2셀을 넘어 땅에 투기가 거부됩니다. 서버는 추가로 공간 가용성을 확인합니다. X/Y - 검프 픽셀이 아닌 셀을 매핑합니다. Z—네거티브를 포함한 선택한 표면의 높이. 컨테이너의 경우 X/Y는 여전히 용기 내부의 장소를 의미합니다.
- 확인을 기다리는 것은 클라이언트 세계의 상태를 사용합니다. 부분 스택의 경우 수량 감소, 전체의 경우 컨테이너, 지상의 경우 또 다른 X/Y/Z. 컨테이너 내부에서 검프의 정확한 위치는 이러한 예상으로 확인되지 않습니다. 스택이 사라지거나 병합되면 확인이 복잡해질 수 있습니다.
- 이는 별도의 거래 ID 확인이 아닙니다. 항목이 이미 동일한 컨테이너에 있는 경우 컨테이너를 일치한다고 해서 Gump 내에서 새로운 이동이 증명되지는 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 배낭 속 아이템 전체가 다이렉트 스크립트입니다

**매개변수와 실행 흐름:**

- 전리품 - 이름 AddObject; 금액이 누락되었으며 0과 같습니다. 목적지는 배낭입니다.
- 특정 유형의 모든 항목이 아닌 하나의 항목/스택이 전송됩니다.

```csharp
var ok = UO.MoveItem("loot");
UO.Print("Move request: " + Convert.ToString(ok));
```

### 2. 특정 가슴 위치에 대한 스택의 일부 - 스크립트 기능

**매개변수와 실행 흐름:**

- amount=10 한 스택의 단위, chest는 컨테이너의 이름, x/y=60/70, 검프 내부, z=0.
- 수량에 MassMove에서 채택한 "10스택" 값이 없습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.MoveItem("loot", 10, "chest", 60, 70, 0);
    return null;
}
```

### 3. 캐릭터 아래 토지는 시나리오 클래스입니다.

**매개변수와 실행 흐름:**

- ground는 토지를 명시적으로 선택합니다. 누락된 X/Y/Z는 캐릭터에서 가져옵니다.
- 다른 지점의 경우 범위와 DropCheckCoord를 고려하여 세계 좌표를 전달합니다.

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
        var ok = UO.MoveItem("loot", 0, "ground");
        return null;
    }
}
```

### 4. 가슴부터 캐릭터 옆 땅바닥까지 - 직접 대본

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

### 5. 관찰 가능한 확인 요청 - 스크립트 기능

**매개변수와 실행 흐름:**

- waitConfirmation=true이므로 timeout=1500ms가 사용됩니다. x/y=-1 — 자동 배치.
- 0는 이미 전송된 요청에 대한 시간 초과를 나타낼 수 있습니다. 맹목적으로 전송을 반복하지 마십시오. 먼저 상품의 현재 상태를 확인해주세요.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
