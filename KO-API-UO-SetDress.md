[Українська](API-UO-SetDress) · [Русский](RU-API-UO-SetDress) · [English](EN-API-UO-SetDress) · [Deutsch](DE-API-UO-SetDress) · [Français](FR-API-UO-SetDress) · [Italiano](IT-API-UO-SetDress) · [Español](ES-API-UO-SetDress) · [繁體中文](ZH-TW-API-UO-SetDress) · [日本語](JA-API-UO-SetDress) · [한국어](KO-API-UO-SetDress)

# UO.SetDress

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.SetDress();
void UO.SetDress(object? arg0);
```

이후의 복원을 위해 현재 착용하고 있는 의복과 갑옷을 기억합니다.

## 매개변수

- `name` — "travel" 또는 "battle"과 같은 세트의 문자열 이름입니다. 이름은 대소문자를 구분합니다. 의류와 무기 세트는 별도로 저장됩니다. 둘 다에 동일한 이름이 허용됩니다. 이것은 ID 사물이나 파일 이름이 아닙니다. SetDress만 이름이 없는 것을 허용합니다. 그런 다음 DressSavedSet/EquipDressSet에 대해 별도의 세트가 기록됩니다.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 결과를 할당하거나 true와 비교하지 마세요. 저장하고 삭제하면 장비가 변경되는 것이 아니라 항목이 변경됩니다.

## 동작

- 의류: 레이어드 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. 무기: 1 및 2만 해당. 머리카락, 수염, 배낭, 동물, 은행은 이 세트에 포함되지 않습니다.
- 이미 로드된 특정 serial 항목은 자체 레이어에 기록됩니다. 동일한 이름을 다시 저장하면 항목이 대체됩니다. 빈 레이어도 의미가 있습니다. 복원되면 해당 점유 레이어가 자체 백팩으로 해제됩니다. 따라서 저장된 완전히 비어 있는 세트는 해당 레이어에서 항목을 제거합니다.
- 세트는 런타임 상태로 저장됩니다. 호출 자체는 파일을 생성하지 않으며 세트가 다른 프로필이나 새 런타임으로 전송된다는 것을 보장하지 않습니다. 먼저 원하는 세트를 사용된 상태로 저장합니다. 클라이언트의 일반 상태를 로드/저장하는 것은 별도의 메커니즘입니다.
- [UO.SetDress](KO-API-UO-SetDress) · [UO.Dress](KO-API-UO-Dress) · [UO.DressSavedSet](KO-API-UO-DressSavedSet) · [UO.SetArm](KO-API-UO-SetArm) · [UO.Arm](KO-API-UO-Arm) · [UO.DressSpeed](KO-API-UO-DressSpeed)
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 사용 - 직접 스크립트

**매개변수와 실행 흐름:**

- 필요한 것들이 이미 장착되었을 때 사진이 촬영됩니다. 이 챌린지는 배낭에 있는 아이템을 장착하지 않습니다.

```csharp
UO.SetDress("travel");
```

### 2. 이름 및 쿼리 모드 - 스크립트 기능

**매개변수와 실행 흐름:**

- 동일한 이름이 다른 저장소에서 사용됩니다. SetDress()는 이름이 지정되지 않은 세트도 별도로 저장합니다. 이전에 녹음된 이름을 선택하는 것이 아닙니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetArm("battle");
    UO.SetDress("battle");
    UO.SetDress();
    return null;
}
```

### 3. 완전한 도우미 스크립트 - 스크립트 클래스

**매개변수와 실행 흐름:**

- SaveIfReady는 컨트롤 레이어를 확인합니다. 3 - 옷은 신발, 1 - 무기는 오른손. 비어 있으면 스냅샷을 덮어쓰지 않습니다. 반환된 1/0는 SetDress/SetArm가 아닌 도우미에 속합니다.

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
        return SaveIfReady("travel");
        return null;
    }

    dynamic SaveIfReady(dynamic name)
    {
        if (Truth(UO.ObjAtLayerEx(3, UO.Self()) == 0))
        {
            return 0;
        }

        UO.SetDress(name);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
