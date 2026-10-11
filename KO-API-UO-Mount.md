[Українська](API-UO-Mount) · [Русский](RU-API-UO-Mount) · [English](EN-API-UO-Mount) · [Deutsch](DE-API-UO-Mount) · [Français](FR-API-UO-Mount) · [Italiano](IT-API-UO-Mount) · [Español](ES-API-UO-Mount) · [繁體中文](ZH-TW-API-UO-Mount) · [日本語](JA-API-UO-Mount) · [한국어](KO-API-UO-Mount)

# UO.Mount

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.Mount();
void UO.Mount(object? arg0);
```

선택한 마운트/아이템을 마운트하도록 요청합니다.

## 매개변수

- `mount` - 선택적인 serial 타겟. 인수가 없으면 LastTarget가 사용됩니다. graphic/type가 아니라 ID입니다. 라이브 mobile는 로드되어야 하며 한 셀 이상 떨어져 있지 않아야 합니다. 해당 아이템은 캐릭터의 인벤토리에 있어야 합니다(예: 에테르 탈것). 인벤토리에 있는 임의의 아이템은 장착할 수 없게 됩니다: 서버가 결정합니다.

## 반환값

void - 반환 값이 없습니다. 별도의 회선으로 호출하고 결과를 1/true와 비교하지 마세요. 서버가 응답한 후 25 레이어를 확인하세요.

## 동작

- 이 명령은 마우스 에뮬레이션 없이 프로토콜 개체 UO(0x06)를 사용하라는 요청을 보냅니다. 인터페이스의 일반적인 double-클릭 핸들러를 우회합니다. 전쟁 모드에서는 요청이 공격으로 대체되지 않습니다.
- 마운트 상태는 25 레이어에서 읽습니다. 서버 데이터 이후에 변경됩니다. 명령에서 복귀해도 착륙/하차 완료가 확인되지 않습니다.
- 반복되는 마운트/마운트 해제 요청은 일시적으로 병합됩니다. 레이어 변경, 캐릭터 변경 또는 5초가 지날 때까지 새 요청이 전송되지 않습니다. 이는 스크립트 간의 중복을 방지합니다.
- 캐릭터가 없거나, 게임이 종료되었거나, 죽은 캐릭터인 경우 요청이 전송되지 않습니다. 소유권, 가용성 및 좌석에 대한 최종 규칙은 서버에 의해 결정됩니다.
- 이미 탑승한 캐릭터, 대상이 0/self이거나, 파괴되었거나, 죽었거나, 지정된 조건에 의해 사용할 수 없는 경우에는 요청이 전송되지 않습니다. 땅에 있는 물체는 거부됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 매개변수 없이 lasttarget에 착륙 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수 없음: LastTarget가 사용됩니다. Print는 서버 동의를 확인하지 않습니다.

```csharp
if (Truth(UO.GetSerial("lasttarget") == "0x00000000"))
{
    UO.Print("Mount target not selected");
    return null;
}
UO.Mount();
UO.Print("Mount request processed locally");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 명시적 ID 전달 및 레이어 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- mount=target, number 25는 사용자 정의 캐릭터 레이어를 나타냅니다. 이미 탑승 중인 경우 새로 요청할 필요가 없습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(target == "0x00000000"))
    {
        return null;
    }

    if (Truth(UO.ObjAtLayer(25) == 0))
    {
        UO.Mount(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 제한된 대기를 사용한 완전한 함수 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 대상 — ID 대상. 한 번의 요청 이후 최대 20는 50 ms 동안 대기합니다. true/false는 도우미를 반환하고, UO.Mount 자체는 Unit을 반환합니다.
- false는 이 기간 동안 레이어가 나타나지 않았음을 의미합니다. 늦은 서버 응답은 여전히 ​​가능합니다.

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
        var mounted = await TryMount("lasttarget");
        UO.Print("Mounted within one second: " + Convert.ToString(mounted));
        return null;
    }

    async Task<dynamic> TryMount(dynamic target)
    {
        if (Truth(UO.ObjAtLayer(25) != 0))
        {
            return true;
        }

        if (Truth(target == "0x00000000"))
        {
            return false;
        }

        UO.Mount(target);
        var attempts = 0;
        while (Truth(attempts < 20))
        {
            if (Truth(UO.ObjAtLayer(25) != 0))
            {
                return true;
            }

            await Delay(50);
            attempts = attempts + 1;
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
