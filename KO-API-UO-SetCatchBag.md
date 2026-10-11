[Українська](API-UO-SetCatchBag) · [Русский](RU-API-UO-SetCatchBag) · [English](EN-API-UO-SetCatchBag) · [Deutsch](DE-API-UO-SetCatchBag) · [Français](FR-API-UO-SetCatchBag) · [Italiano](IT-API-UO-SetCatchBag) · [Español](ES-API-UO-SetCatchBag) · [繁體中文](ZH-TW-API-UO-SetCatchBag) · [日本語](JA-API-UO-SetCatchBag) · [한국어](KO-API-UO-SetCatchBag)

# UO.SetCatchBag

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.SetCatchBag();
void UO.SetCatchBag(object? arg0);
```

## 매개변수

- `container` — 컨테이너의 일련번호, 저장된 이름("backpack" 또는 "my")입니다. 0 할당이 취소됩니다. 인수가 없으면 lastobject가 사용됩니다. 재설정되지 않고 마지막으로 적용된 개체입니다. 이름이 긍정적인 serial로 확인되지 않으면 할당이 제거됩니다. 설치 자체에서는 마이그레이션할 개체의 서버 가용성과 적합성을 확인하지 않습니다.

## 반환값

void: 반환 값이 없습니다. UO.SetCatchBag(...)인 경우 var 결과 = UO.SetCatchBag(...)를 사용하거나 숫자 1를 확인으로 기대할 수 없습니다. 실제 이동은 별도의 명령(예: Grab)에 의해 수행됩니다.

## 동작

- UO.SetCatchBag() 및 UO.SetReceivingContainer()는 인수 없이 서로 다른 형식 값을 갖습니다. 첫 번째는 lastobject를 취하고 두 번째는 컨테이너를 재설정합니다.
- 명시적 재설정: UO.UnsetCatchBag(), UO.UnsetReceivingContainer() 또는 UO.SetCatchBag(0). 초기화 후 Grab는 별도의 목적 없이 배낭을 사용합니다.
- serial를 설정한다고 해서 서버가 해당 항목을 해당 위치에 배치하는 것을 허용한다는 의미는 아닙니다. 실제 전송 중에 거리, 유무 및 가용성이 확인됩니다.
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 배낭을 명시적으로 할당 - 직접 스크립트

**매개변수와 실행 흐름:**

- 단일 컨테이너 매개변수는 "backpack" 문자열을 수신합니다. 런타임에서는 배낭의 serial에서 이를 허용합니다.
- 호출은 Unit을 반환하기 때문에 var 결과 없이 별도의 줄에 작성됩니다. Print 메시지는 설정을 설명하며 항목 전송을 확인하지 않습니다.

```csharp
var destination = "backpack";
UO.SetCatchBag(destination);
UO.Print("Receiving container: own backpack");
```

### 2. 마지막으로 사용한 컨테이너 선택 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이 오버로드에는 매개변수가 없습니다. 내부적으로 이름은 lastobject입니다.
- 빈 괄호는 재설정을 의미하지 않습니다. 간단히 두 번 클릭하여 적절한 컨테이너를 미리 선택하세요. 실제 휴대용 가방의 사용 가능 여부는 현재 게임 상태에 따라 다릅니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetCatchBag();
    UO.Print("Destination taken from lastobject");
    return null;
}
```

### 3. 특정 serial를 설정한 다음 기본 대상인 스크립트 클래스를 반환합니다.

**매개변수와 실행 흐름:**

- 첫 번째 호출에서 컨테이너=bag에는 16진수 문자열 serial이 포함되어 있습니다. 0x40001234은 예시이므로 원하는 값으로 바꿔야 합니다.
- 두 번째 호출에서는 컨테이너=0가 할당을 취소합니다. 명시적인 컨테이너가 없는 다음 Grab은 배낭을 사용합니다.
- 재설정은 의도한 캐리 블록 뒤에 위치합니다. 설정 및 재설정은 결과를 반환하지 않으며 항목을 자체적으로 이동하지 않습니다.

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
        var bag = "0x40001234";
        UO.SetCatchBag(bag);
        UO.Print("Configured destination: " + bag);
        UO.SetCatchBag(0);
        UO.Print("Destination reset to the normal backpack fallback");
        return null;
    }
}
```
