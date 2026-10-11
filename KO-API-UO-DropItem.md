[Українська](API-UO-DropItem) · [Русский](RU-API-UO-DropItem) · [English](EN-API-UO-DropItem) · [Deutsch](DE-API-UO-DropItem) · [Français](FR-API-UO-DropItem) · [Italiano](IT-API-UO-DropItem) · [Español](ES-API-UO-DropItem) · [繁體中文](ZH-TW-API-UO-DropItem) · [日本語](JA-API-UO-DropItem) · [한국어](KO-API-UO-DropItem)

# UO.DropItem

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.DropItem(object? arg0, object? arg1, object? arg2, object? arg3);
```

동일한 런타임에서 이전에 Drag/DragItem로 선택한 항목을 재설정합니다.

## 매개변수

- `MoveIntoID` — 직렬 대상, backpack 또는 세트 이름 AddObject. 숫자 0는 지구를 의미합니다. self 대신 backpack 사용: 이 하위 수준 인수는 self를 캐릭터의 serial로 해석합니다.
- `X` — 용기의 경우 — 검프 안에 넣습니다(-1/65535 자동). 지구를 위해 - 세계 X.
- `Y` — 용기의 경우 — 검프 안에 넣습니다(-1/65535 자동). 지구를 위해 - 세계 Y.
- `Z` — 높이 재설정; 컨테이너에서는 일반적으로 0, 지상에서는 실제 Z 지점입니다.

## 반환값

int 1 - 재설정이 전송되었으며 커서가 삭제됨으로 표시됩니다. 0 - 성공하지 못했습니다. DragItem, 커서가 변경되었거나 액세스할 수 없거나 할당이 유효하지 않습니다. 메타데이터 object? 호환성은 이 결과를 변경하지 않습니다. 수량도 아니고 serial도 아닙니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

## 동작

- 네 가지 인수가 모두 필요합니다. 이 옵션은 항목을 다시 가져오지 않습니다. Drop 및 MoveItem는 serial를 완전히 이월합니다.
- 보유하고 있는 것이 이번 런타임에 기억된 항목인지 확인합니다. 다른 사람이 가져가거나 손으로 가져간 물건을 실수로 떨어뜨리면 안 됩니다.
- 전송 후에는 캡처 메모리가 지워집니다. GrabDelay를 설정하면 스크립트 흐름에 일시 중지가 추가됩니다. 반납 후 서버 장애가 발생할 수 있습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 자동 배낭 공간 - 직접 스크립트

**매개변수와 실행 흐름:**

- MoveIntoID=backpack, X/Y=-1, Z=0.
- 성공적인 캡처는 릴리스 전에 확인됩니다.

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 가슴 안쪽 공간 - 스크립트 기능

**매개변수와 실행 흐름:**

- 가슴은 AddObject를 통해 지정됩니다. X=60/Y=70 — 검프의 좌표입니다.
- amount=10는 Drag을 의미하며, DropItem는 자체 수량이 없습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Drag("loot", 10)))
    {
        var ok = UO.DropItem("chest", 60, 70, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 캐릭터 아래 바닥에 놓기 - 시나리오 클래스

**매개변수와 실행 흐름:**

- MoveIntoID=0 토지를 명확하게 선택합니다.
- X/Y/Z는 컨테이너의 좌표가 아닌 월드 포인트입니다.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var z = UO.GetZ();
        if (Truth(UO.DragItem("loot", 0)))
        {
            var ok = UO.DropItem(0, x, y, z);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
