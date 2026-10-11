[Українська](API-UO-Picking) · [Русский](RU-API-UO-Picking) · [English](EN-API-UO-Picking) · [Deutsch](DE-API-UO-Picking) · [Français](FR-API-UO-Picking) · [Italiano](IT-API-UO-Picking) · [Español](ES-API-UO-Picking) · [繁體中文](ZH-TW-API-UO-Picking) · [日本語](JA-API-UO-Picking) · [한국어](KO-API-UO-Picking)

# UO.Picking

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.Picking();
```

클라이언트의 커서가 주운 아이템에 의해 점유되어 있는지 확인합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

int 1 - ItemHold.활성화된 세트; 0 - 설치되지 않았습니다. 이는 ID이나 서버 전달 확인이 아닌 클라이언트 상태입니다. 마우스나 다른 스크립트로 선택한 개체가 고려됩니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

## 동작

- 독서는 물건을 집거나 떨어뜨리는 것이 아닙니다.
- 직접 전송하려면 Drag/DragItem 결과도 확인하세요. 다른 사람의 바쁜 커서가 원하는 항목을 성공적으로 가져왔다는 의미는 아닙니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 상태 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 논쟁이 없습니다.
- 1 또는 0이 표시됩니다.

```csharp
UO.Print(Convert.ToString(UO.Picking()));
```

### 2. 그립 전 사용 중인 손 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- 하나의 인수 Drag는 전체 스택을 의미하며 시간 초과=0입니다.
- Picking 클라이언트의 공유 커서를 확인합니다. 동시에 두 개의 독립적인 마이그레이션을 실행하지 마십시오.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

### 3. 제한이 있는 자유 커서를 기다립니다 - 스크립트 클래스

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
