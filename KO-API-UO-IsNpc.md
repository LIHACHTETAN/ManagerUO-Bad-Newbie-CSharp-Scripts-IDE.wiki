[Українська](API-UO-IsNpc) · [Русский](RU-API-UO-IsNpc) · [English](EN-API-UO-IsNpc) · [Deutsch](DE-API-UO-IsNpc) · [Français](FR-API-UO-IsNpc) · [Italiano](IT-API-UO-IsNpc) · [Español](ES-API-UO-IsNpc) · [繁體中文](ZH-TW-API-UO-IsNpc) · [日本語](JA-API-UO-IsNpc) · [한국어](KO-API-UO-IsNpc)

# UO.IsNpc

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.IsNpc();
int UO.IsNpc(object? arg0);
```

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

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 자신의 캐릭터를 테스트해보세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수 없는 형식에서는 self을 선택합니다. 결과 1/0는 serial가 아니며 플레이어와 NPC를 구별하지 않습니다.

```csharp
int mobile = UO.IsNpc();
if (mobile != 0) UO.Print("Self is a loaded mobile");
```

### 2. mobile, 개체와 알 수 없는 대상을 구별하는 것은 스크립트의 기능입니다.

**매개변수와 실행 흐름:**

- lasttarget를 미리 선택하세요. 먼저, 객체의 로딩이 확인됩니다. mobile 분류는 그의 적대감을 정의하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    string target = UO.GetSerial("lasttarget");
    if (UO.Exists(target) == 0)
        UO.Print("Target is not loaded");
    else
        UO.Print(UO.IsNpc(target) != 0 ? "Mobile: NPC or player" : "Loaded item");
    return null;
}
```

### 3. mobile에서만 클라이언트에 알려진 히트 읽기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 다른 사람의 조회수는 서버에 의해 정규화될 수 있습니다. 수표에서는 전체 상태를 묻지 않습니다.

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
        string target = UO.GetSerial("lasttarget");
        if (UO.IsNpc(target) != 0)
            UO.Print($"Known hits: {UO.GetHP(target)}/{UO.GetMaxHP(target)}");
        return null;
    }
}
```
