[Українська](API-UO-ExtChangeProfile) · [Русский](RU-API-UO-ExtChangeProfile) · [English](EN-API-UO-ExtChangeProfile) · [Deutsch](DE-API-UO-ExtChangeProfile) · [Français](FR-API-UO-ExtChangeProfile) · [Italiano](IT-API-UO-ExtChangeProfile) · [Español](ES-API-UO-ExtChangeProfile) · [繁體中文](ZH-TW-API-UO-ExtChangeProfile) · [日本語](JA-API-UO-ExtChangeProfile) · [한국어](KO-API-UO-ExtChangeProfile)

# UO.ExtChangeProfile

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.ExtChangeProfile(object? arg0);
dynamic UO.ExtChangeProfile(object? arg0, object? arg1);
dynamic UO.ExtChangeProfile(object? arg0, object? arg1, object? arg2);
```

세션 연결이 끊어지면 다음 셀프 클라이언트 연결을 위해 선택한 프로필을 변경합니다.

## 매개변수

- `ProfileName` — 선택된 샤드에 대해 TryResolveProfileCharacter로 확인된 저장된 프로필/캐릭터 이름입니다. 비어 있거나 알 수 없는 이름은 -4를 제공합니다.
- `ShardName` — 선택적 샤드 이름. 빈 값은 CurrentProfile.ServerName, World.ServerName 또는 LastServerName를 사용합니다.
- `CharName` - 선택적인 캐릭터 이름입니다. 빈 값은 저장된 프로필 이름을 사용합니다.

## 반환값

int: 0 — 선택 항목이 준비되었습니다. -2 — 관리자 세션 또는 연결/게임 세계가 활성화되어 있습니다. -3 — 둘 이상의 스크립트가 실행됩니다. -4 - 프로필 이름/샤드가 허용되지 않습니다.

## 동작

- ChangeProfile는 빈 샤드/문자를 전달합니다. ExtChangeProfile는 명시적인 샤드와 문자를 허용합니다. 관리자 세션에서는 ClassicUO Manager에서 다른 세션을 선택해야 합니다. 실행 중인 세션은 해당 프로필을 저장합니다.
- 성공하면 현재 프로필을 저장 및 언로드하고 LastServerName를 변경하고 설정을 저장하고 다음 문자를 할당합니다. 연결 자체가 시작되지 않습니다. Connect는 별도로 호출됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 실패 코드 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 실제 저장된 프로필 이름을 사용하세요. 음수 코드는 실패를 나타냅니다.

```csharp
var status = UO.ExtChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

### 2. 빈 이름 - 스크립트 기능

**매개변수와 실행 흐름:**

- 다른 위반 사항이 없는 비활성화된 독립 실행형 클라이언트는 빈 이름에 대해 -4를 반환합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = UO.ExtChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

### 3. 성공적인 선택 후 연결 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Connect는 코드 0 다음에만 호출됩니다. 아직 서버 응답이 확인되지 않았습니다.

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
        var status = UO.ExtChangeProfile("ExampleProfile");
        if (Truth(status == 0))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
