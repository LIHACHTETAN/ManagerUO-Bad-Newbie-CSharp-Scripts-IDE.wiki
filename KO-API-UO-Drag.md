[Українська](API-UO-Drag) · [Русский](RU-API-UO-Drag) · [English](EN-API-UO-Drag) · [Deutsch](DE-API-UO-Drag) · [Français](FR-API-UO-Drag) · [Italiano](IT-API-UO-Drag) · [Español](ES-API-UO-Drag) · [繁體中文](ZH-TW-API-UO-Drag) · [日本語](JA-API-UO-Drag) · [한국어](KO-API-UO-Drag)

# UO.Drag

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.Drag(object? arg0);
int UO.Drag(object? arg0, object? arg1);
int UO.Drag(object? arg0, object? arg1, object? arg2);
void UO.Drag(object? arg0, object? arg1, object? arg2, object? arg3);
```

특정 항목을 커서로 올립니다. 별도의 4개 인수 형식은 Windows 창에서 마우스를 드래그합니다.

## 매개변수

- `id` — 특정 항목/문자의 일련번호: 숫자, 16진수/10진수 문자열, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 또는 저장된 이름 AddObject. 이것은 type이 아닙니다. 개체를 로드해야 합니다. 작업 전에 Exists를 확인하세요.
- `amount` — 한 스택 안에 있는 단위 수입니다. 0 또는 음수 값은 전체 스택을 의미합니다. 긍정적인 것은 사용 가능한 수량에 의해 제한됩니다. MassMove를 제한하는 것은 스택 수가 아닙니다. 없으면 0와 같습니다.
- `timeout` - 선택적인 세 번째 인수: 지정된 밀리초 수까지 관찰 가능 Picking을 기다립니다. 기본값은 0입니다. 음수 값은 0와 같습니다.
- `fromX` - 4개의 int 형식만 해당: 클라이언트 창 픽셀에서 마우스의 초기 X.
- `fromY` — 클라이언트 창 픽셀에 있는 마우스의 초기 Y입니다.
- `toX` — 마우스의 끝 X(픽셀 단위)입니다.
- `toY` — 마우스의 끝 Y(픽셀 단위)입니다.

## 반환값

1..3 인수 int: 1 — 클라이언트가 리프트 요청을 수락했습니다(시간 초과>0 사용 중인 커서도 관찰됨). 0 - 리프트가 거부되었거나 시간 초과가 만료되었습니다. 4개의 인수 사용 null: 반환 값이 없습니다. ID 아이템이 아닙니다.

## 동작

- 게임 전송의 경우 선호되는 형식은 id[,amount[,timeout]] 뒤에 DropItem 또는 단일 MoveItem이 오는 형식입니다.
- fromX/fromY/toX/toY 형식은 Windows 마우스 이벤트(이동, 누르기, 이동, 놓기)를 사용합니다. 서버 확인이 없으며 창의 실제 내용/초점에 따라 달라집니다.
- 사용 중인 커서는 대상으로의 성공적인 전송과 같지 않습니다. 캡처와 릴리스는 별도의 작업입니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 전체 스택을 집어 배낭에 넣습니다 - 직접 스크립트

**매개변수와 실행 흐름:**

- 전리품 - serial부터 AddObject까지. amount=0는 전체 스택을 의미합니다. -1/-1 검프의 자동 위치를 설정합니다.
- DropItem는 동일한 런타임 캡처를 완료합니다. 하나는 서버의 확인이 아니라 요청이 전송되었음을 의미합니다.

```csharp
if (Truth(UO.Drag("loot", 0)))
{
    var dropped = UO.DropItem("backpack", -1, -1, 0);
    UO.Print("Drop request: " + Convert.ToString(dropped));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 제한된 대기로 스택에 참여 - 스크립트 기능

**매개변수와 실행 흐름:**

- amount=10 — 한 스택의 최대 10개 단위; 시간 초과=500ms.
- 44/55 - 지도가 아닌 배낭 내부의 좌표입니다. 항목을 가져올 수 없으면 DropItem가 호출되지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Drag("loot", 10, 500)))
    {
        var dropped = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 그립 전 바쁜 손 확인 - 스크립트 수업

**매개변수와 실행 흐름:**

- 하나의 인수 Drag는 전체 스택을 의미하며 시간 초과=0입니다.
- Picking 클라이언트의 공유 커서를 확인합니다. 동시에 두 개의 독립적인 마이그레이션을 실행하지 마십시오.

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
}
```

### 4. 4개의 마우스 좌표 - 직접 스크립트

**매개변수와 실행 흐름:**

- 창 픽셀은 시작(100,120), 끝(260,180)입니다. serial, 금액 또는 시간 초과가 없습니다.
- 원하는 요소가 이 위치에 있을 때만 사용하십시오. 객체의 경우 serial로 주소를 지정하는 것이 더 안정적입니다.

```csharp
UO.Drag(100, 120, 260, 180);
```
