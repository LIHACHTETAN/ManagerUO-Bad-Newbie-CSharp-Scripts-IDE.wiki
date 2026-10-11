[Українська](API-UO-RemoveUserStatic) · [Русский](RU-API-UO-RemoveUserStatic) · [English](EN-API-UO-RemoveUserStatic) · [Deutsch](DE-API-UO-RemoveUserStatic) · [Français](FR-API-UO-RemoveUserStatic) · [Italiano](IT-API-UO-RemoveUserStatic) · [Español](ES-API-UO-RemoveUserStatic) · [繁體中文](ZH-TW-API-UO-RemoveUserStatic) · [日本語](JA-API-UO-RemoveUserStatic) · [한국어](KO-API-UO-RemoveUserStatic)

# UO.RemoveUserStatic

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.RemoveUserStatic(object? arg0);
```

ID에서 사용자 정적 레코드를 삭제합니다.

## 매개변수

- `ID` - int ID, AddUserStatic 반환; graphic/type가 아닙니다.

## 반환값

숫자 플래그 int: 1 - 기록이 삭제되었습니다. 0 - ID가 누락되었습니다.

## 동작

- 첫 번째 상태.UserStatics.제거; 삭제가 성공한 경우에만 bridge.RemoveUserStatic(id)가 호출됩니다. 표준 정적 지도 파일에는 삭제가 적용되지 않습니다.
- 로컬 사용자 정의 형상이 현재 상태에서 제거됩니다. 서버 아이템 및 기타 ID 아이템은 변경되지 않습니다.
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- ID에서 사용자 정적 레코드를 삭제합니다.

```csharp
UO.Print(UO.RemoveUserStatic(1));
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 첫 번째 상태.UserStatics.제거; 삭제가 성공한 경우에만 bridge.RemoveUserStatic(id)가 호출됩니다. 표준 정적 지도 파일에는 삭제가 적용되지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.RemoveUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 로컬 사용자 정의 형상이 현재 상태에서 제거됩니다. 서버 아이템 및 기타 ID 아이템은 변경되지 않습니다.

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
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            var id = records[0][0];
            UO.Print(UO.RemoveUserStatic(id));
            UO.Print(UO.UserStaticExists(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
