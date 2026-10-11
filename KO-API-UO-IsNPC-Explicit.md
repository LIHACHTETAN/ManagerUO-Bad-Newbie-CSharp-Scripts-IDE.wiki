[Українська](API-UO-IsNPC-Explicit) · [Русский](RU-API-UO-IsNPC-Explicit) · [English](EN-API-UO-IsNPC-Explicit) · [Deutsch](DE-API-UO-IsNPC-Explicit) · [Français](FR-API-UO-IsNPC-Explicit) · [Italiano](IT-API-UO-IsNPC-Explicit) · [Español](ES-API-UO-IsNPC-Explicit) · [繁體中文](ZH-TW-API-UO-IsNPC-Explicit) · [日本語](JA-API-UO-IsNPC-Explicit) · [한국어](KO-API-UO-IsNPC-Explicit)

# UO.IsNPC

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.IsNPC(object? arg0);
```

로드된 mobile를 명시적으로 전달된 serial와 비교하여 확인합니다.

## 매개변수

- `id` - 특정 개체의 필수 serial/ID: int, 16진수 문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type가 아닙니다. 지정되지 않은 이름은 0로 해석됩니다. 이 명령은 새 대상을 열지 않습니다. IsNpc만 등록된 인수가 없는 형식도 있습니다. self가 사용됩니다.
- `ObjID` - 특정 개체의 필수 serial/ID: int, 16진수 문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type가 아닙니다. 지정되지 않은 이름은 0로 해석됩니다. 이 명령은 새 대상을 열지 않습니다. IsNpc만 등록된 인수가 없는 형식도 있습니다. self가 사용됩니다.

## 반환값

int 1 - 로드되었으나 삭제되지 않음 mobile. int 0 - 알 수 없는 개체 serial 또는 원격 개체입니다. IsNPC라는 이름은 "비플레이어 캐릭터 전용"을 의미하지 않습니다. 자신의 캐릭터와 다른 플레이어도 1를 제공합니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

## 동작

- 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동할 필요도 없습니다.
- 결과는 읽는 순간을 가리킨다. UO.Wait 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.
- 게임 관리자는 IsNpc 및 IsNPC를 동일한 이름의 변형으로 처리합니다. C# 소스 코드에서는 공개 형식의 정확한 철자를 사용하세요. 이 결과는 플레이어를 NPC와 확실하게 구별할 수 없습니다. 이 구별 규칙은 서버에 따라 다릅니다.

C#에서 이름의 문자는 대소문자를 구분합니다. UO.IsNPC에는 인수가 필요합니다. 인수가 없는 UO.IsNpc() 형식은 self를 선택합니다. 두 이름 모두 NPC만을 확인하는 것이 아니라 플레이어를 포함하여 mobile를 확인합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 자신의 캐릭터 serial 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 이 C# 형식에는 인수가 필요합니다. 자신의 캐릭터도 1를 제공합니다. 이는 mobile에 대한 테스트이지 NPC에만 국한된 테스트는 아닙니다.

```csharp
int mobile = UO.IsNPC(UO.Self());
UO.Print($"Self is a loaded mobile: {mobile != 0}");
```

### 2. 좌표를 읽기 전에 로드된 타겟 선택 - 스크립트 기능

**매개변수와 실행 흐름:**

- 일련번호는 lasttarget에서 가져옵니다. 클라이언트에 알려진 mobile가 있는 경우에만 좌표를 읽습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    string target = UO.GetSerial("lasttarget");
    if (UO.IsNPC(target) == 0)
        return false;
    UO.Print($"Mobile coordinates: {UO.GetX(target)}, {UO.GetY(target)}, {UO.GetZ(target)}");
    return true;
    return null;
}
```

### 3. 캐릭터와 배낭 비교 - 시나리오 수업

**매개변수와 실행 흐름:**

- 월드에 입장하는 캐릭터는 mobile이며, 배낭은 아이템입니다. 결과는 로컬 읽기의 순간을 나타냅니다.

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
        int character = UO.IsNPC(UO.Self());
        int bag = UO.IsNPC(UO.Backpack());
        UO.Print($"Character mobile flag: {character}; backpack mobile flag: {bag}");
        return null;
    }
}
```
