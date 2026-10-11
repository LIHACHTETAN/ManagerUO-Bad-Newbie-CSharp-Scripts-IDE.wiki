[Українська](API-UO-SetARExtParams) · [Русский](RU-API-UO-SetARExtParams) · [English](EN-API-UO-SetARExtParams) · [Deutsch](DE-API-UO-SetARExtParams) · [Français](FR-API-UO-SetARExtParams) · [Italiano](IT-API-UO-SetARExtParams) · [Español](ES-API-UO-SetARExtParams) · [繁體中文](ZH-TW-API-UO-SetARExtParams) · [日本語](JA-API-UO-SetARExtParams) · [한국어](KO-API-UO-SetARExtParams)

# UO.SetARExtParams

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.SetARExtParams();
void UO.SetARExtParams(object? arg0);
void UO.SetARExtParams(object? arg0, object? arg1);
void UO.SetARExtParams(object? arg0, object? arg1, object? arg2);
```

샤드 목록에서 서버를 지정하고 후속 로그인을 위한 캐릭터를 지정합니다. 동일한 계정의 특정 캐릭터로 스크립트를 다시 연결해야 할 때 유용합니다.

## 매개변수

- `ShardName` — IP 또는 포트가 아닌 로그인 목록의 서버 표시 이름(선택 사항)입니다. 비어 있거나 누락된 값은 현재 ShardName에서 사용됩니다. 가장자리 주변의 공백이 제거됩니다.
- `CharName` - 기존 계정 캐릭터의 선택적 이름입니다. 비어 있거나 누락된 값은 알려진 경우 self라는 이름을 사용합니다. 이는 슬롯 번호나 serial가 아닌 이름입니다. 비어 있지 않은 이름은 프로필 슬롯보다 우선합니다.
- `UseAtEveryConnect` - 선택적 플래그: false/0 기본적으로 - 일회성 선택; true/1 또는 기타 0이 아닌 정수—이 세션에서 향후 로그인을 위해 선택 항목을 저장합니다.

## 반환값

void - 값이 없습니다. 이는 캐릭터의 연결이나 존재를 확인하는 것이 아니라 다음 입력을 설정하는 것입니다.

## 동작

- 관리자에서 nonce는 실패한 네트워크 시도에 대해 저장되며 세계에 들어간 후에만 소비됩니다. 다음 연결은 프로필 설정으로 돌아갑니다. 지속적인 선택은 새로운 설정이나 세션 소유자가 종료될 때까지 지속됩니다. 관리자 프로필 파일은 덮어쓰지 않습니다. 로그인 중 새로운 설정은 다음 로그인에 적용되며 현재 로그인이 완료되어도 손실되지 않습니다.
- 별도의 그래픽 클라이언트에서는 서버는 LastServerName, 캐릭터는 LastCharacterManager로 저장됩니다. 로그인에 성공하면 해당 캐릭터는 마지막으로 사용한 캐릭터가 됩니다. 일회용이 이전 캐릭터로 자동으로 돌아가는 것을 의미하지는 않습니다. 영구 재정의는 현재 프로세스에 적용됩니다.
- 명령 자체는 자동 재연결을 활성화하지 않으며 연결을 끊지 않습니다. 이렇게 하려면 SetARStatus, Connect 및 Disconnect를 별도로 사용하세요. 서버 목록에 이름이 있어야 합니다. 비교에서는 대소문자를 구분하지 않습니다. 관리자에서 자동 문자 입력이 비활성화된 경우 수동 선택이 유지됩니다. 오프라인 이름 self을 알 수 없습니다. 이름을 명시적으로 지정하세요. 이 명령은 계정, 비밀번호, IP, 포트 및 암호화를 변경하지 않습니다. 현재 이름을 사용할 수 없는 빈 값은 이전에 설정된 선택을 지우지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. SetARExtParams - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- 첫 번째 예는 온라인에서만 작동합니다. 두 개의 빈 줄은 현재 이름을 사용합니다. true는 재로그인을 위해 저장하고, SetARStatus(true)는 자동 재연결 정책을 활성화합니다. 즉각적인 재접속은 없습니다.

```csharp
if (!(Truth(UO.Connected())))
{
    return null;
}
UO.SetARExtParams("", "", true);
UO.SetARStatus(true);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. SetARExtParams — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- 두 번째 예에서는 이 이름이 실제 GetCharsListForShard인 경우에만 예제 문자를 선택합니다. 배열은 0로 인덱싱됩니다. ToLowerInvariant는 대소문자를 구분하지 않고 이름을 비교합니다. false는 한 번의 성공적인 입력을 의미하며, 구성 후 자동 재연결이 활성화되고 Disconnect가 호출됩니다. 이름을 귀하의 이름으로 바꾸십시오. 이름이 없으면 연결이 유지됩니다. 자동 일시중지는 연결이 복원될 때까지 복귀를 지연시킬 수 있습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (!(Truth(UO.Connected())))
    {
        return null;
    }

    var wanted = "Example Character";
    var names = UO.GetCharsListForShard();
    var i = 0;
    while (Truth(i < ArrayLength(names)))
    {
        if (Truth(Convert.ToString(names[i]) == Convert.ToString(wanted)))
        {
            UO.SetARExtParams("", names[i], false);
            UO.SetARStatus(true);
            UO.Disconnect();
            return null;
        }

        i += 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. SetARExtParams - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- 세 번째 예는 실행 중인 오프라인 스크립트에서 시작됩니다. 예시 샤드와 예시 캐릭터가 명시적으로 지정됩니다. 실제 이름으로 바꾸십시오. true는 선택 사항을 저장하고, SetARStatus의 false는 자동 반복을 비활성화하고, Connect는 하나의 입력을 요청합니다. 저장된 계정 세부정보가 필요합니다. Connect는 세상이 준비될 때까지 기다리지 않습니다. 자동으로 일시 중지된 스크립트는 다시 시작하지 않으면 이 줄에 도달하지 않습니다.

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
        if (Truth(UO.Connected()))
        {
            return null;
        }

        UO.SetARExtParams("Example Shard", "Example Character", true);
        UO.SetARStatus(false);
        UO.Connect();
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
