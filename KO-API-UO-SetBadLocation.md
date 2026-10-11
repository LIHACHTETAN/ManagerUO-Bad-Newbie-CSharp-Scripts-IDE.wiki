[Українська](API-UO-SetBadLocation) · [Русский](RU-API-UO-SetBadLocation) · [English](EN-API-UO-SetBadLocation) · [Deutsch](DE-API-UO-SetBadLocation) · [Français](FR-API-UO-SetBadLocation) · [Italiano](IT-API-UO-SetBadLocation) · [Español](ES-API-UO-SetBadLocation) · [繁體中文](ZH-TW-API-UO-SetBadLocation) · [日本語](JA-API-UO-SetBadLocation) · [한국어](KO-API-UO-SetBadLocation)

# UO.SetBadLocation

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.SetBadLocation(object? arg0, object? arg1);
```

다음 경로 MoveXY, NewMoveXY, MoveXYZ, PMove에 대한 금지 셀 목록에 X/Y를 추가하고 GetPathArray/GetPathArray3D를 요청합니다.

## 매개변수

- `X` — 제외된 셀의 월드 X.
- `Y` — 제외된 셀의 월드 Y.

## 반환값

void - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false 또는 걸음 수가 아닙니다.

## 동작

- 키는 X/Y, 카드 없음, Z로 구성됩니다. 좌표는 0..65535 내의 정수여야 합니다. 범위를 벗어나면 스크립트 오류가 발생합니다.
- 호출 스크립트의 런타임에는 금지 사항이 적용됩니다. 새 경로나 요청은 이에 대한 스냅샷을 받습니다. 이미 실행 중인 경로는 내부 재계산을 포함하여 스냅샷을 저장합니다. 목록을 변경한 후 새로운 경로를 시작하세요.
- 이는 맵 변경이 아닙니다. 일반적인 수동 이동 및 기타 런타임 경로는 이 금지를 받지 않습니다. 금지로 표시되어 있어도 원래 사각형을 떠날 수 있습니다.
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 계산에서 인접 셀 제외 - 직접 스크립트

**매개변수와 실행 흐름:**

- X/Y - 문자의 동쪽 셀입니다.
- 순회가 가능하면 다른 전체 경로가 반환됩니다. 캐릭터가 움직이지 않습니다.

```csharp
UO.SetBadLocation(UO.GetX() + 1, UO.GetY());
var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
UO.Print(Convert.ToString(ArrayLength(path)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. 두 개의 셀 추가 - 스크립트 기능

**매개변수와 실행 흐름:**

- 호출할 때마다 하나의 X/Y 쌍이 추가됩니다.
- 한 쌍을 반복한다고 해서 별도의 두 번째 금지 사항이 생성되지는 않습니다. Z는 매개변수가 아닙니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetBadLocation(1445, 1690);
    UO.SetBadLocation(1445, 1691);
    return null;
}
```

### 3. 인접한 셀에 알려진 장애물 설정 - 시나리오 클래스

**매개변수와 실행 흐름:**

- 좌표를 실제로 통과할 수 없는 셀로 바꾸세요. 이 명령은 로컬 경로 데이터를 설정하고 세계에 개체를 생성하지 않습니다.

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
        int x = UO.GetX() + 1;
        int y = UO.GetY();
        UO.SetBadLocation(x, y);
        UO.Print($"Marked known blocked location: {x},{y}");
        return null;
    }
}
```
