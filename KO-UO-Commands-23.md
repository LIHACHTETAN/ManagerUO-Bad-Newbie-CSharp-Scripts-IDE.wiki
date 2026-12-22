# UO 명령 23

<a name="entry-api-uo-setarextparams"></a>

[Українська](UO-Commands-26#entry-api-uo-setarextparams) · [Русский](RU-UO-Commands-27#entry-api-uo-setarextparams) · [English](EN-UO-Commands-21#entry-api-uo-setarextparams) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setarextparams) · [Français](FR-UO-Commands-22#entry-api-uo-setarextparams) · [Italiano](IT-UO-Commands-22#entry-api-uo-setarextparams) · [Español](ES-UO-Commands-22#entry-api-uo-setarextparams) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setarextparams) · [日本語](JA-UO-Commands-24#entry-api-uo-setarextparams) · [한국어](KO-UO-Commands-23#entry-api-uo-setarextparams)

<a name="entry-api-uo-setarextparams-uosetarextparams"></a>
## UO.SetARExtParams

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-setarextparams-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetARExtParams();
void UO.SetARExtParams(object? shardName);
void UO.SetARExtParams(object? shardName, object? charName);
void UO.SetARExtParams(object? shardName, object? charName, object? useAtEveryConnect);
```

샤드 목록에서 서버를 지정하고 후속 로그인을 위한 캐릭터를 지정합니다. 동일한 계정의 특정 캐릭터로 스크립트를 다시 연결해야 할 때 유용합니다.

<a name="entry-api-uo-setarextparams-매개변수"></a>
### 매개변수

- `shardName` — IP 또는 포트가 아닌 로그인 목록의 서버 표시 이름(선택 사항)입니다. 비어 있거나 누락된 값은 현재 ShardName에서 사용됩니다. 가장자리 주변의 공백이 제거됩니다.
- `charName` - 기존 계정 캐릭터의 선택적 이름입니다. 비어 있거나 누락된 값은 알려진 경우 self라는 이름을 사용합니다. 이는 슬롯 번호나 serial가 아닌 이름입니다. 비어 있지 않은 이름은 프로필 슬롯보다 우선합니다.
- `useAtEveryConnect` - 선택적 플래그: false/0 기본적으로 - 일회성 선택; true/1 또는 기타 0이 아닌 정수—이 세션에서 향후 로그인을 위해 선택 항목을 저장합니다.

<a name="entry-api-uo-setarextparams-반환값"></a>
### 반환값

void - 값이 없습니다. 이는 캐릭터의 연결이나 존재를 확인하는 것이 아니라 다음 입력을 설정하는 것입니다.

<a name="entry-api-uo-setarextparams-동작"></a>
### 동작

- 관리자에서 nonce는 실패한 네트워크 시도에 대해 저장되며 세계에 들어간 후에만 소비됩니다. 다음 연결은 프로필 설정으로 돌아갑니다. 지속적인 선택은 새로운 설정이나 세션 소유자가 종료될 때까지 지속됩니다. 관리자 프로필 파일은 덮어쓰지 않습니다. 로그인 중 새로운 설정은 다음 로그인에 적용되며 현재 로그인이 완료되어도 손실되지 않습니다.
- 별도의 그래픽 클라이언트에서는 서버는 LastServerName, 캐릭터는 LastCharacterManager로 저장됩니다. 로그인에 성공하면 해당 캐릭터는 마지막으로 사용한 캐릭터가 됩니다. 일회용이 이전 캐릭터로 자동으로 돌아가는 것을 의미하지는 않습니다. 영구 재정의는 현재 프로세스에 적용됩니다.
- 명령 자체는 자동 재연결을 활성화하지 않으며 연결을 끊지 않습니다. 이렇게 하려면 SetARStatus, Connect 및 Disconnect를 별도로 사용하세요. 서버 목록에 이름이 있어야 합니다. 비교에서는 대소문자를 구분하지 않습니다. 관리자에서 자동 문자 입력이 비활성화된 경우 수동 선택이 유지됩니다. 오프라인 이름 self을 알 수 없습니다. 이름을 명시적으로 지정하세요. 이 명령은 계정, 비밀번호, IP, 포트 및 암호화를 변경하지 않습니다. 현재 이름을 사용할 수 없는 빈 값은 이전에 설정된 선택을 지우지 않습니다.

<a name="entry-api-uo-setarextparams-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setarextparams-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetARExtParams");
UO.SetARExtParams("", "", true);
```

<a name="entry-api-uo-setarextparams-1-setarextparams---1---직접-스크립트"></a>
#### 1. SetARExtParams - 1 - 직접 스크립트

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

<a name="entry-api-uo-setarextparams-2-setarextparams--2--스크립트-기능"></a>
#### 2. SetARExtParams — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- 두 번째 예에서는 이 이름이 실제 GetCharsListForShard인 경우에만 예제 문자를 선택합니다. 배열은 0로 인덱싱됩니다. ToLowerInvariant는 대소문자를 구분하지 않고 이름을 비교합니다. false는 한 번의 성공적인 입력을 의미하며, 구성 후 자동 재연결이 활성화되고 Disconnect가 호출됩니다. 이름을 귀하의 이름으로 바꾸십시오. 이름이 없으면 연결이 유지됩니다. 자동 일시중지는 연결이 복원될 때까지 복귀를 지연시킬 수 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-setarextparams-3-setarextparams---3---시나리오-수업"></a>
#### 3. SetARExtParams - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- 세 번째 예는 실행 중인 오프라인 스크립트에서 시작됩니다. 예시 샤드와 예시 캐릭터가 명시적으로 지정됩니다. 실제 이름으로 바꾸십시오. true는 선택 사항을 저장하고, SetARStatus의 false는 자동 반복을 비활성화하고, Connect는 하나의 입력을 요청합니다. 저장된 계정 세부정보가 필요합니다. Connect는 세상이 준비될 때까지 기다리지 않습니다. 자동으로 일시 중지된 스크립트는 다시 시작하지 않으면 이 줄에 도달하지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setarextparams-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setarextparams-uosetarextparams--uosetarextparams"></a>
#### `UO.SetARExtParams()` — `UO.SetARExtParams()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-f18b689d444fc74d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](KO-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReconnectSelection`](KO-Runtime-Helpers-5#helper-5ddb2300bf4f8b93): `bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](KO-Runtime-Helpers-5#helper-5684d2f5dc1b72c2): `bridge.ShardName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setarextparams":

                {

                    string requestedShard = arguments.Length > 0 ? Text(0) : string.Empty;

                    string requestedCharacter = arguments.Length > 1 ? Text(1) : string.Empty;

                    state.AutoReconnectShard = string.IsNullOrWhiteSpace(requestedShard)

                        ? bridge.ShardName

                        : requestedShard;

                    state.AutoReconnectCharacter = string.IsNullOrWhiteSpace(requestedCharacter)

                        ? bridge.GetName(bridge.Self) ?? string.Empty

                        : requestedCharacter;

                    int useAtEveryConnect = arguments.Length > 2 ? Arg(2) : 0;

                    bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect);

                    return InjectionValue.Unit;

                }
```

<a name="entry-api-uo-setarextparams-uosetarextparamsshardname--uosetarextparamsany"></a>
#### `UO.SetARExtParams(shardName)` — `UO.SetARExtParams(Any)`

**매개변수:** `shardName` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-f18b689d444fc74d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](KO-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReconnectSelection`](KO-Runtime-Helpers-5#helper-5ddb2300bf4f8b93): `bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](KO-Runtime-Helpers-5#helper-5684d2f5dc1b72c2): `bridge.ShardName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setarextparams":

                {

                    string requestedShard = arguments.Length > 0 ? Text(0) : string.Empty;

                    string requestedCharacter = arguments.Length > 1 ? Text(1) : string.Empty;

                    state.AutoReconnectShard = string.IsNullOrWhiteSpace(requestedShard)

                        ? bridge.ShardName

                        : requestedShard;

                    state.AutoReconnectCharacter = string.IsNullOrWhiteSpace(requestedCharacter)

                        ? bridge.GetName(bridge.Self) ?? string.Empty

                        : requestedCharacter;

                    int useAtEveryConnect = arguments.Length > 2 ? Arg(2) : 0;

                    bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect);

                    return InjectionValue.Unit;

                }
```

<a name="entry-api-uo-setarextparams-uosetarextparamsshardname-charname--uosetarextparamsanyany"></a>
#### `UO.SetARExtParams(shardName, charName)` — `UO.SetARExtParams(Any,Any)`

**매개변수:** `shardName` (Any), `charName` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-f18b689d444fc74d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](KO-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReconnectSelection`](KO-Runtime-Helpers-5#helper-5ddb2300bf4f8b93): `bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](KO-Runtime-Helpers-5#helper-5684d2f5dc1b72c2): `bridge.ShardName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setarextparams":

                {

                    string requestedShard = arguments.Length > 0 ? Text(0) : string.Empty;

                    string requestedCharacter = arguments.Length > 1 ? Text(1) : string.Empty;

                    state.AutoReconnectShard = string.IsNullOrWhiteSpace(requestedShard)

                        ? bridge.ShardName

                        : requestedShard;

                    state.AutoReconnectCharacter = string.IsNullOrWhiteSpace(requestedCharacter)

                        ? bridge.GetName(bridge.Self) ?? string.Empty

                        : requestedCharacter;

                    int useAtEveryConnect = arguments.Length > 2 ? Arg(2) : 0;

                    bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect);

                    return InjectionValue.Unit;

                }
```

<a name="entry-api-uo-setarextparams-uosetarextparamsshardname-charname-useateveryconnect--uosetarextparamsanyanyany"></a>
#### `UO.SetARExtParams(shardName, charName, useAtEveryConnect)` — `UO.SetARExtParams(Any,Any,Any)`

**매개변수:** `shardName` (Any), `charName` (Any), `useAtEveryConnect` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-f18b689d444fc74d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](KO-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReconnectSelection`](KO-Runtime-Helpers-5#helper-5ddb2300bf4f8b93): `bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](KO-Runtime-Helpers-5#helper-5684d2f5dc1b72c2): `bridge.ShardName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setarextparams":

                {

                    string requestedShard = arguments.Length > 0 ? Text(0) : string.Empty;

                    string requestedCharacter = arguments.Length > 1 ? Text(1) : string.Empty;

                    state.AutoReconnectShard = string.IsNullOrWhiteSpace(requestedShard)

                        ? bridge.ShardName

                        : requestedShard;

                    state.AutoReconnectCharacter = string.IsNullOrWhiteSpace(requestedCharacter)

                        ? bridge.GetName(bridge.Self) ?? string.Empty

                        : requestedCharacter;

                    int useAtEveryConnect = arguments.Length > 2 ? Arg(2) : 0;

                    bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setarstatus"></a>

[Українська](UO-Commands-26#entry-api-uo-setarstatus) · [Русский](RU-UO-Commands-27#entry-api-uo-setarstatus) · [English](EN-UO-Commands-21#entry-api-uo-setarstatus) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setarstatus) · [Français](FR-UO-Commands-22#entry-api-uo-setarstatus) · [Italiano](IT-UO-Commands-22#entry-api-uo-setarstatus) · [Español](ES-UO-Commands-22#entry-api-uo-setarstatus) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setarstatus) · [日本語](JA-UO-Commands-24#entry-api-uo-setarstatus) · [한국어](KO-UO-Commands-23#entry-api-uo-setarstatus)

<a name="entry-api-uo-setarstatus-uosetarstatus"></a>
## UO.SetARStatus

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-setarstatus-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetARStatus(object? value);
```

자동 재연결을 활성화하거나 비활성화합니다.

<a name="entry-api-uo-setarstatus-매개변수"></a>
### 매개변수

- `value` - 0가 꺼집니다. 0이 아닌 모든 정수가 포함됩니다.

<a name="entry-api-uo-setarstatus-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-setarstatus-동작"></a>
### 동작

- Bridge.SetAutoReconnect는 자동 재연결 설정을 변경합니다. 값은 활성화된 것으로 해석됩니다 != 0; 서버에 즉시 로그인/로그아웃되지 않습니다.
- 클라이언트 설정을 변경합니다. 이 값은 연결 테스트의 결과가 아니며 서버의 처리를 확인하지 않습니다.

<a name="entry-api-uo-setarstatus-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setarstatus-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetARStatus");
UO.SetARStatus(1);
```

<a name="entry-api-uo-setarstatus-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 자동 재연결을 활성화하거나 비활성화합니다.

```csharp
UO.SetARStatus(1);
```

<a name="entry-api-uo-setarstatus-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Bridge.SetAutoReconnect는 자동 재연결 설정을 변경합니다. 값은 활성화된 것으로 해석됩니다 != 0; 서버에 즉시 로그인/로그아웃되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetARStatus(0);
    return null;
}
```

<a name="entry-api-uo-setarstatus-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 클라이언트 설정을 변경합니다. 이 값은 연결 테스트의 결과가 아니며 서버의 처리를 확인하지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.SetARStatus(mode);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setarstatus-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setarstatus-uosetarstatusvalue--uosetarstatusany"></a>
#### `UO.SetARStatus(value)` — `UO.SetARStatus(Any)`

**매개변수:** `value` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-C#helper-c6ffe5e0aa185b36).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoReconnect`](KO-Runtime-Helpers-C#helper-ccaa8e29ddc5215f): `bridge.SetAutoReconnect(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setarstatus": bridge.SetAutoReconnect(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setarm"></a>

[Українська](UO-Commands-26#entry-api-uo-setarm) · [Русский](RU-UO-Commands-27#entry-api-uo-setarm) · [English](EN-UO-Commands-21#entry-api-uo-setarm) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setarm) · [Français](FR-UO-Commands-23#entry-api-uo-setarm) · [Italiano](IT-UO-Commands-22#entry-api-uo-setarm) · [Español](ES-UO-Commands-22#entry-api-uo-setarm) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setarm) · [日本語](JA-UO-Commands-24#entry-api-uo-setarm) · [한국어](KO-UO-Commands-23#entry-api-uo-setarm)

<a name="entry-api-uo-setarm-uosetarm"></a>
## UO.SetArm

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-setarm-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetArm(object? name);
```

명명된 세트의 현재 무기와 방패를 기억합니다.

<a name="entry-api-uo-setarm-매개변수"></a>
### 매개변수

- `name` — "travel" 또는 "battle"과 같은 세트의 문자열 이름입니다. 이름은 대소문자를 구분합니다. 의류와 무기 세트는 별도로 저장됩니다. 둘 다에 동일한 이름이 허용됩니다. 이것은 ID 사물이나 파일 이름이 아닙니다. SetDress만 이름이 없는 것을 허용합니다. 그런 다음 DressSavedSet/EquipDressSet에 대해 별도의 세트가 기록됩니다.

<a name="entry-api-uo-setarm-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 결과를 할당하거나 true와 비교하지 마세요. 저장하고 삭제하면 장비가 변경되는 것이 아니라 항목이 변경됩니다.

<a name="entry-api-uo-setarm-동작"></a>
### 동작

- 의류: 레이어드 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. 무기: 1 및 2만 해당. 머리카락, 수염, 배낭, 동물, 은행은 이 세트에 포함되지 않습니다.
- 이미 로드된 특정 serial 항목은 자체 레이어에 기록됩니다. 동일한 이름을 다시 저장하면 항목이 대체됩니다. 빈 레이어도 의미가 있습니다. 복원되면 해당 점유 레이어가 자체 백팩으로 해제됩니다. 따라서 저장된 완전히 비어 있는 세트는 해당 레이어에서 항목을 제거합니다.
- 세트는 런타임 상태로 저장됩니다. 호출 자체는 파일을 생성하지 않으며 세트가 다른 프로필이나 새 런타임으로 전송된다는 것을 보장하지 않습니다. 먼저 원하는 세트를 사용된 상태로 저장합니다. 클라이언트의 일반 상태를 로드/저장하는 것은 별도의 메커니즘입니다.
- [UO.SetDress](KO-UO-Commands-23#entry-api-uo-setdress) · [UO.Dress](KO-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](KO-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](KO-UO-Commands-23#entry-api-uo-setarm) · [UO.Arm](KO-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](KO-UO-Commands-05#entry-api-uo-dressspeed)
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-setarm-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setarm-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetArm");
UO.SetArm("battle");
```

<a name="entry-api-uo-setarm-1-직접-사용---직접-스크립트"></a>
#### 1. 직접 사용 - 직접 스크립트

**매개변수와 실행 흐름:**

- 필요한 것들이 이미 장착되었을 때 사진이 촬영됩니다. 이 챌린지는 배낭에 있는 아이템을 장착하지 않습니다.

```csharp
UO.SetArm("battle");
```

<a name="entry-api-uo-setarm-2-이름-및-쿼리-모드---스크립트-기능"></a>
#### 2. 이름 및 쿼리 모드 - 스크립트 기능

**매개변수와 실행 흐름:**

- 동일한 이름이 다른 저장소에서 사용됩니다. SetDress()는 이름이 지정되지 않은 세트도 별도로 저장합니다. 이전에 녹음된 이름을 선택하는 것이 아닙니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetArm("battle");
    UO.SetDress("battle");
    return null;
}
```

<a name="entry-api-uo-setarm-3-완전한-도우미-스크립트---스크립트-클래스"></a>
#### 3. 완전한 도우미 스크립트 - 스크립트 클래스

**매개변수와 실행 흐름:**

- SaveIfReady는 컨트롤 레이어를 확인합니다. 3 - 옷은 신발, 1 - 무기는 오른손. 비어 있으면 스냅샷을 덮어쓰지 않습니다. 반환된 1/0는 SetDress/SetArm가 아닌 도우미에 속합니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        return SaveIfReady("battle");
        return null;
    }

    dynamic SaveIfReady(dynamic name)
    {
        if (Truth(UO.ObjAtLayerEx(1, UO.Self()) == 0))
        {
            return 0;
        }

        UO.SetArm(name);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setarm-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setarm-uosetarmname--uosetarmstring"></a>
#### `UO.SetArm(name)` — `UO.SetArm(String)`

**매개변수:** `name` (String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SetArm`](KO-Runtime-Helpers-6#helper-6bf1c344a711cfab).
- [`InjectionScript.Runtime.InjectionApiUO.SetEquip`](KO-Runtime-Helpers-3#helper-3f3fc06f0774abbf): `SetEquip(name, armSets, weaponLayers, "Arm set.")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetArm(string name)

            => SetEquip(name, armSets, weaponLayers, "Arm set.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setautobuydelay"></a>

<a name="entry-api-uo-setautobuydelay-uo-setautobuydelay"></a>
<a name="entry-api-uo-setautobuydelay-uosetautobuydelay"></a>
## UO.SetAutoBuyDelay

[진입점 구현](KO-Runtime-Entry-Points#entry-uo-setautobuydelay)

[Українська](UO-Topic-shops-vendors#uo-setautobuydelay) · [English](EN-UO-Topic-shops-vendors#uo-setautobuydelay) · [Русский](RU-UO-Topic-shops-vendors#uo-setautobuydelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-setautobuydelay) · [Français](FR-UO-Topic-shops-vendors#uo-setautobuydelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-setautobuydelay) · [Español](ES-UO-Topic-shops-vendors#uo-setautobuydelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-setautobuydelay) · [日本語](JA-UO-Topic-shops-vendors#uo-setautobuydelay) · [한국어](KO-UO-Topic-shops-vendors#uo-setautobuydelay)

<a name="entry-api-uo-setautobuydelay-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetAutoBuyDelay(object? value);
```

<a name="entry-api-uo-setautobuydelay-목적"></a>
### 목적

자동 구매 지연.

<a name="entry-api-uo-setautobuydelay-매개변수"></a>
### 매개변수

`value` — 자동 구매 지연. 밀리초. `0…65535`.

<a name="entry-api-uo-setautobuydelay-반환값"></a>
### 반환값

`void`.

기본값: `3`.

<a name="entry-api-uo-setautobuydelay-적용-범위"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-setautobuydelay-실제-동작"></a>
### 실제 동작

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

컨트롤러는 서버에서 실제 받은 상인 제안에 수량/가격 제한을 적용하고 구매/판매 요청을 보냅니다. 읽기만으로 거래를 열지 않습니다. 지연은 요청 뒤에 예약하며 Wait가 아니고 기존 마감 시간을 다시 정하지 않습니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="entry-api-uo-setautobuydelay-독립-실행-예제"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
int delay = Convert.ToInt32(UO.GetAutoBuyDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoBuyDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoBuyDelay());
UO.SetAutoBuyDelay(0);
UO.Print("No extra delay: " + UO.GetAutoBuyDelay());
```

<a name="entry-api-uo-setautobuydelay-채팅에서-실행"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,SetAutoBuyDelay 0
```


<a name="entry-api-uo-setautoselldelay"></a>

<a name="entry-api-uo-setautoselldelay-uo-setautoselldelay"></a>
<a name="entry-api-uo-setautoselldelay-uosetautoselldelay"></a>
## UO.SetAutoSellDelay

[진입점 구현](KO-Runtime-Entry-Points#entry-uo-setautoselldelay)

[Українська](UO-Topic-shops-vendors#uo-setautoselldelay) · [English](EN-UO-Topic-shops-vendors#uo-setautoselldelay) · [Русский](RU-UO-Topic-shops-vendors#uo-setautoselldelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-setautoselldelay) · [Français](FR-UO-Topic-shops-vendors#uo-setautoselldelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-setautoselldelay) · [Español](ES-UO-Topic-shops-vendors#uo-setautoselldelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-setautoselldelay) · [日本語](JA-UO-Topic-shops-vendors#uo-setautoselldelay) · [한국어](KO-UO-Topic-shops-vendors#uo-setautoselldelay)

<a name="entry-api-uo-setautoselldelay-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetAutoSellDelay(object? value);
```

<a name="entry-api-uo-setautoselldelay-목적"></a>
### 목적

자동 판매 지연.

<a name="entry-api-uo-setautoselldelay-매개변수"></a>
### 매개변수

`value` — 자동 판매 지연. 밀리초. `0…65535`.

<a name="entry-api-uo-setautoselldelay-반환값"></a>
### 반환값

`void`.

기본값: `3`.

<a name="entry-api-uo-setautoselldelay-적용-범위"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-setautoselldelay-실제-동작"></a>
### 실제 동작

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

컨트롤러는 서버에서 실제 받은 상인 제안에 수량/가격 제한을 적용하고 구매/판매 요청을 보냅니다. 읽기만으로 거래를 열지 않습니다. 지연은 요청 뒤에 예약하며 Wait가 아니고 기존 마감 시간을 다시 정하지 않습니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="entry-api-uo-setautoselldelay-독립-실행-예제"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
int delay = Convert.ToInt32(UO.GetAutoSellDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoSellDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoSellDelay());
UO.SetAutoSellDelay(0);
UO.Print("No extra delay: " + UO.GetAutoSellDelay());
```

<a name="entry-api-uo-setautoselldelay-채팅에서-실행"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,SetAutoSellDelay 0
```


<a name="entry-api-uo-setbadlocation"></a>

[Українська](UO-Commands-27#entry-api-uo-setbadlocation) · [Русский](RU-UO-Commands-27#entry-api-uo-setbadlocation) · [English](EN-UO-Commands-21#entry-api-uo-setbadlocation) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setbadlocation) · [Français](FR-UO-Commands-23#entry-api-uo-setbadlocation) · [Italiano](IT-UO-Commands-22#entry-api-uo-setbadlocation) · [Español](ES-UO-Commands-22#entry-api-uo-setbadlocation) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setbadlocation) · [日本語](JA-UO-Commands-24#entry-api-uo-setbadlocation) · [한국어](KO-UO-Commands-23#entry-api-uo-setbadlocation)

<a name="entry-api-uo-setbadlocation-uosetbadlocation"></a>
## UO.SetBadLocation

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-setbadlocation-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetBadLocation(object? x, object? y);
```

다음 경로 MoveXY, MoveXYZ에 대한 금지 셀 목록에 X/Y를 추가하고 GetPathArray/GetPathArray3D를 요청합니다.

<a name="entry-api-uo-setbadlocation-매개변수"></a>
### 매개변수

- `x` — 제외된 셀의 월드 X.
- `y` — 제외된 셀의 월드 Y.

<a name="entry-api-uo-setbadlocation-반환값"></a>
### 반환값

void - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false 또는 걸음 수가 아닙니다.

<a name="entry-api-uo-setbadlocation-동작"></a>
### 동작

- 키는 X/Y, 카드 없음, Z로 구성됩니다. 좌표는 0..65535 내의 정수여야 합니다. 범위를 벗어나면 스크립트 오류가 발생합니다.
- 호출 스크립트의 런타임에는 금지 사항이 적용됩니다. 새 경로나 요청은 이에 대한 스냅샷을 받습니다. 이미 실행 중인 경로는 내부 재계산을 포함하여 스냅샷을 저장합니다. 목록을 변경한 후 새로운 경로를 시작하세요.
- 이는 맵 변경이 아닙니다. 일반적인 수동 이동 및 기타 런타임 경로는 이 금지를 받지 않습니다. 금지로 표시되어 있어도 원래 사각형을 떠날 수 있습니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-setbadlocation-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setbadlocation-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetBadLocation");
UO.SetBadLocation(UO.GetX() + 1, UO.GetY());
```

<a name="entry-api-uo-setbadlocation-1-계산에서-인접-셀-제외---직접-스크립트"></a>
#### 1. 계산에서 인접 셀 제외 - 직접 스크립트

**매개변수와 실행 흐름:**

- X/Y - 문자의 동쪽 셀입니다.
- 순회가 가능하면 다른 전체 경로가 반환됩니다. 캐릭터가 움직이지 않습니다.

```csharp
UO.SetBadLocation(UO.GetX() + 1, UO.GetY());
var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
UO.Print(Convert.ToString(ArrayLength(path)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-setbadlocation-2-두-개의-셀-추가---스크립트-기능"></a>
#### 2. 두 개의 셀 추가 - 스크립트 기능

**매개변수와 실행 흐름:**

- 호출할 때마다 하나의 X/Y 쌍이 추가됩니다.
- 한 쌍을 반복한다고 해서 별도의 두 번째 금지 사항이 생성되지는 않습니다. Z는 매개변수가 아닙니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetBadLocation(1445, 1690);
    UO.SetBadLocation(1445, 1691);
    return null;
}
```

<a name="entry-api-uo-setbadlocation-3-인접한-셀에-알려진-장애물-설정---시나리오-클래스"></a>
#### 3. 인접한 셀에 알려진 장애물 설정 - 시나리오 클래스

**매개변수와 실행 흐름:**

- 좌표를 실제로 통과할 수 없는 셀로 바꾸세요. 이 명령은 로컬 경로 데이터를 설정하고 세계에 개체를 생성하지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        int x = UO.GetX() + 1;
        int y = UO.GetY();
        UO.SetBadLocation(x, y);
        UO.Print($"Marked known blocked location: {x},{y}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setbadlocation-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setbadlocation-uosetbadlocationx-y--uosetbadlocationanyany"></a>
#### `UO.SetBadLocation(x, y)` — `UO.SetBadLocation(Any,Any)`

**매개변수:** `x` (Any), `y` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-1#helper-1f983c64867d67ed).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setbadlocation":

                {

                    int x = Arg(0), y = Arg(1);

                    if (x < 0 || x > ushort.MaxValue || y < 0 || y > ushort.MaxValue)

                        throw new NativeSubrutineException("UO.SetBadLocation requires world X/Y in 0..65535.");

                    state.BadLocations.Add(x + "," + y);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setbadobject"></a>

[Українська](UO-Commands-27#entry-api-uo-setbadobject) · [Русский](RU-UO-Commands-27#entry-api-uo-setbadobject) · [English](EN-UO-Commands-21#entry-api-uo-setbadobject) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setbadobject) · [Français](FR-UO-Commands-23#entry-api-uo-setbadobject) · [Italiano](IT-UO-Commands-22#entry-api-uo-setbadobject) · [Español](ES-UO-Commands-22#entry-api-uo-setbadobject) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setbadobject) · [日本語](JA-UO-Commands-24#entry-api-uo-setbadobject) · [한국어](KO-UO-Commands-23#entry-api-uo-setbadobject)

<a name="entry-api-uo-setbadobject-uosetbadobject"></a>
## UO.SetBadObject

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-setbadobject-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetBadObject(object? objType, object? color, object? radius);
```

다음 경로에서 제외하고 graphic 및 hue에 의해 선택된 로드된 세계 개체 주변의 셀 경로를 쿼리합니다.

<a name="entry-api-uo-setbadobject-매개변수"></a>
### 매개변수

- `objType` - 아이템의 그래픽/type, 0..65535. 0xFFFF 또는 -1는 모든 유형을 허용합니다. 이는 serial 특정 인스턴스가 아닙니다.
- `color` — 아이템의 색상, 0..65535. 0xFFFF 또는 -1는 모든 색상을 허용합니다. 0은 정확히 hue 0을 의미합니다.
- `radius` — 셀의 반경, 0..255 포함. 0는 항목 셀을 제외합니다. R은 대각선 셀을 포함하여 주변의 정사각형 max(abs(dx),abs(dy)) <= R을 제외합니다.

<a name="entry-api-uo-setbadobject-반환값"></a>
### 반환값

void - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false 또는 걸음 수가 아닙니다.

<a name="entry-api-uo-setbadobject-동작"></a>
### 동작

- 매개변수는 필수입니다. 범위가 적절하지 않으면 숫자가 자동으로 잘리지 않고 스크립트 오류가 발생합니다.
- 규칙은 현재 런타임에 누적됩니다. 일치 규칙이 결합됩니다. 가장 큰 반경이 하나의 항목에 적용됩니다. ClearBadObjectList는 이러한 모든 규칙을 제거합니다.
- 클라이언트가 접근할 수 있는 문을 포함하여 컨테이너=0로 로드된 동적 항목이 고려됩니다. 컨테이너 내부의 항목, NPC 및 지도 통계는 이 필터에 의해 선택되지 않습니다. 문자의 경우 avoidMobiles를 사용하고, 개별 셀의 경우 SetBadLocation를 사용합니다.
- MoveXY/MoveXYZ 또는 GetPathArray/GetPathArray3D를 시작하면 항목의 규칙과 위치에 대한 스냅샷이 생성됩니다. 세계와 목록을 추가로 변경해도 이 스냅샷은 변경되지 않습니다. 새로운 출시는 새로운 데이터를 받습니다.
- 필터는 서버에 아무 것도 보내지 않으며 닫힌 컨테이너에 콘텐츠를 강제로 로드하지 않으며 수동 이동을 변경하지 않습니다. X/Y 규칙에는 별도의 Z 제한이 없습니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-setbadobject-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setbadobject-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetBadObject");
UO.SetBadObject(0x398C, 0xFFFF, 1);
```

<a name="entry-api-uo-setbadobject-2-움직임-없이-정확한-색상으로-경로-확인---스크립트-기능"></a>
#### 2. 움직임 없이 정확한 색상으로 경로 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- Color=0x0044는 hue만 선택하고 Radius=0는 항목이 차지하는 셀만 제외합니다. ClearBadObjectList는 이전 유형 및 색상 규칙을 제거합니다.
- GetPathArray는 원점을 포함하여 [x,y,z] 항목을 반환합니다. 빈 배열은 현재 제약 조건에 따라 전체 경로가 없음을 의미합니다. 캐릭터는 그대로 유지됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, 0x0044, 0);
    var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
    UO.Print("Path records: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-setbadobject-3-세계의-모든-개체의-셀을-일시적으로-제외---스크립트-클래스"></a>
#### 3. 세계의 모든 개체의 셀을 일시적으로 제외 - 스크립트 클래스

**매개변수와 실행 흐름:**

- ObjType=-1 및 Color=-1는 모두 와일드카드입니다. Radius=0는 로드된 모든 월드 아이템의 셀을 제외하지만 NPC 또는 가방의 내용물은 제외합니다.
- 정리는 향후 요청에 적용됩니다. 이미 수신된 경로가 저장됩니다. 이는 활성 경로가 아닌 좌표 배열입니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.SetBadObject(-1, -1, 0);
        var path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), true, 0);
        UO.ClearBadObjectList();
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setbadobject-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setbadobject-uosetbadobjectobjtype-color-radius--uosetbadobjectanyanyany"></a>
#### `UO.SetBadObject(objType, color, radius)` — `UO.SetBadObject(Any,Any,Any)`

**매개변수:** `objType` (Any), `color` (Any), `radius` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-C#helper-c95131d0d6e60f0d).
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setbadobject":

                {

                    int type = ResolveType(arguments[0]), hue = Arg(1), radius = Arg(2);

                    if (type < -1 || type > ushort.MaxValue || hue < -1 || hue > ushort.MaxValue || radius < 0 || radius > byte.MaxValue)

                        throw new NativeSubrutineException("UO.SetBadObject requires type/color 0..65535 (or -1) and radius 0..255.");

                    state.BadObjects.Add(type + "," + hue + "," + radius);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setcatchbag"></a>

[Українська](UO-Commands-27#entry-api-uo-setcatchbag) · [Русский](RU-UO-Commands-27#entry-api-uo-setcatchbag) · [English](EN-UO-Commands-21#entry-api-uo-setcatchbag) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setcatchbag) · [Français](FR-UO-Commands-23#entry-api-uo-setcatchbag) · [Italiano](IT-UO-Commands-22#entry-api-uo-setcatchbag) · [Español](ES-UO-Commands-22#entry-api-uo-setcatchbag) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setcatchbag) · [日本語](JA-UO-Commands-24#entry-api-uo-setcatchbag) · [한국어](KO-UO-Commands-23#entry-api-uo-setcatchbag)

<a name="entry-api-uo-setcatchbag-uosetcatchbag"></a>
## UO.SetCatchBag

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-setcatchbag-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetCatchBag();
void UO.SetCatchBag(object? container);
```

<a name="entry-api-uo-setcatchbag-매개변수"></a>
### 매개변수

- `container` — 컨테이너의 일련번호, 저장된 이름("backpack" 또는 "my")입니다. 0 할당이 취소됩니다. 인수가 없으면 lastobject가 사용됩니다. 재설정되지 않고 마지막으로 적용된 개체입니다. 이름이 긍정적인 serial로 확인되지 않으면 할당이 제거됩니다. 설치 자체에서는 마이그레이션할 개체의 서버 가용성과 적합성을 확인하지 않습니다.

<a name="entry-api-uo-setcatchbag-반환값"></a>
### 반환값

void: 반환 값이 없습니다. UO.SetCatchBag(...)인 경우 var 결과 = UO.SetCatchBag(...)를 사용하거나 숫자 1를 확인으로 기대할 수 없습니다. 실제 이동은 별도의 명령(예: Grab)에 의해 수행됩니다.

<a name="entry-api-uo-setcatchbag-동작"></a>
### 동작

- UO.SetCatchBag() 및 UO.SetReceivingContainer()는 인수 없이 서로 다른 형식 값을 갖습니다. 첫 번째는 lastobject를 취하고 두 번째는 컨테이너를 재설정합니다.
- 명시적 재설정: UO.UnsetCatchBag(), UO.UnsetReceivingContainer() 또는 UO.SetCatchBag(0). 초기화 후 Grab는 별도의 목적 없이 배낭을 사용합니다.
- serial를 설정한다고 해서 서버가 해당 항목을 해당 위치에 배치하는 것을 허용한다는 의미는 아닙니다. 실제 전송 중에 거리, 유무 및 가용성이 확인됩니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-setcatchbag-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setcatchbag-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetCatchBag");
UO.SetCatchBag();
```

<a name="entry-api-uo-setcatchbag-1-배낭을-명시적으로-할당---직접-스크립트"></a>
#### 1. 배낭을 명시적으로 할당 - 직접 스크립트

**매개변수와 실행 흐름:**

- 단일 컨테이너 매개변수는 "backpack" 문자열을 수신합니다. 런타임에서는 배낭의 serial에서 이를 허용합니다.
- 호출은 Unit을 반환하기 때문에 var 결과 없이 별도의 줄에 작성됩니다. Print 메시지는 설정을 설명하며 항목 전송을 확인하지 않습니다.

```csharp
var destination = "backpack";
UO.SetCatchBag(destination);
UO.Print("Receiving container: own backpack");
```

<a name="entry-api-uo-setcatchbag-2-마지막으로-사용한-컨테이너-선택---스크립트-기능"></a>
#### 2. 마지막으로 사용한 컨테이너 선택 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이 오버로드에는 매개변수가 없습니다. 내부적으로 이름은 lastobject입니다.
- 빈 괄호는 재설정을 의미하지 않습니다. 간단히 두 번 클릭하여 적절한 컨테이너를 미리 선택하세요. 실제 휴대용 가방의 사용 가능 여부는 현재 게임 상태에 따라 다릅니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetCatchBag();
    UO.Print("Destination taken from lastobject");
    return null;
}
```

<a name="entry-api-uo-setcatchbag-3-특정-serial를-설정한-다음-기본-대상인-스크립트-클래스를-반환합니다"></a>
#### 3. 특정 serial를 설정한 다음 기본 대상인 스크립트 클래스를 반환합니다.

**매개변수와 실행 흐름:**

- 첫 번째 호출에서 컨테이너=bag에는 16진수 문자열 serial이 포함되어 있습니다. 0x40001234은 예시이므로 원하는 값으로 바꿔야 합니다.
- 두 번째 호출에서는 컨테이너=0가 할당을 취소합니다. 명시적인 컨테이너가 없는 다음 Grab은 배낭을 사용합니다.
- 재설정은 의도한 캐리 블록 뒤에 위치합니다. 설정 및 재설정은 결과를 반환하지 않으며 항목을 자체적으로 이동하지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setcatchbag-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setcatchbag-uosetcatchbag--uosetcatchbag"></a>
#### `UO.SetCatchBag()` — `UO.SetCatchBag()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-5#helper-500e871f74be673c).
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](KO-Runtime-Helpers-9#helper-9e425a6d23b4daea): `SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject")`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setcatchbag":

                    SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject");

                    break;
```

<a name="entry-api-uo-setcatchbag-uosetcatchbagcontainer--uosetcatchbagany"></a>
#### `UO.SetCatchBag(container)` — `UO.SetCatchBag(Any)`

**매개변수:** `container` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-5#helper-500e871f74be673c).
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](KO-Runtime-Helpers-9#helper-9e425a6d23b4daea): `SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject")`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setcatchbag":

                    SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject");

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setclassmask"></a>

[Українська](UO-Commands-27#entry-api-uo-setclassmask) · [Русский](RU-UO-Commands-27#entry-api-uo-setclassmask) · [English](EN-UO-Commands-21#entry-api-uo-setclassmask) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setclassmask) · [Français](FR-UO-Commands-23#entry-api-uo-setclassmask) · [Italiano](IT-UO-Commands-22#entry-api-uo-setclassmask) · [Español](ES-UO-Commands-22#entry-api-uo-setclassmask) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setclassmask) · [日本語](JA-UO-Commands-24#entry-api-uo-setclassmask) · [한국어](KO-UO-Commands-23#entry-api-uo-setclassmask)

<a name="entry-api-uo-setclassmask-uosetclassmask"></a>
## UO.SetClassMask

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-setclassmask-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.SetClassMask(object? name, object? required);
int UO.SetClassMask(object? name, object? required, object? forbidden);
```

classMask에 대한 사용자 정의 장비 클래스를 UO.AttackNearest로 생성하거나 교체합니다. 이름과 graphic/type 항목을 선택합니다. 내장된 직책은 필요하지 않습니다.

<a name="entry-api-uo-setclassmask-매개변수"></a>
### 매개변수

- `name` — 이름이 포함된 비어 있지 않은 문자열(예: "DTMH", "my_group", "archer_with_shield") 대소문자는 중요하지 않으며 가장자리 주변의 공백은 제거됩니다. | , ; 금지됨: 우선순위 구분 기호입니다. any/all/-1는 필터를 비활성화하기 위해 예약되어 있습니다.
- `required` — 하나의 type, 대체 항목의 단순 배열 또는 필수 그룹의 배열입니다. 각 그룹은 type 또는 평면 배열입니다. 각 그룹에서 최소한 한 가지가 필요합니다. 빈 필수 그룹은 허용되지 않습니다. 각 type는 int/숫자/16진수 문자열 1..65534입니다. 그룹 배열보다 더 깊게 중첩되는 것은 허용되지 않습니다. 이는 serial이나 body 문자가 아닌 graphic 항목입니다.
- `forbidden` — 선택적 type 또는 잘못된 유형의 평면 배열입니다. 기본적으로 금지된 품목은 없습니다. 빈 배열도 허용됩니다. 그러한 품목을 착용하면 규칙이 일치하지 않습니다. 동일한 경계 1..65534; -1/여기에서는 허용되지 않습니다. 필수 그룹에 대한 모든 대안을 완전히 금지하는 것은 불가능합니다.

<a name="entry-api-uo-setclassmask-반환값"></a>
### 반환값

int 1 - 규칙을 확인하고 기록했습니다. 잘못된 유형/이름/빈 필수 그룹/불일치로 인해 스크립트 오류가 발생하며, 이는 try/CATCH에 의해 포착될 수 있습니다. 이전 규칙이 그대로 유지됩니다. serial 또는 발견된 문자를 반환하지 않으며 공격을 시작하지 않습니다.

<a name="entry-api-uo-setclassmask-동작"></a>
### 동작

- 이름은 서버 직업이 아닌 커스텀 라벨입니다. 규칙을 DTMH, my_group 또는 다른 단어로 호출할 수 있습니다. 엔진은 서버의 스킬/클래스를 캐릭터 이름으로 결정하지 않습니다.
- 필수에서 하나의 type 또는 평면 배열은 목록에서 최소한 하나의 항목을 의미합니다. 그룹 배열이란 각 그룹에서 최소한 하나의 항목이 필요함을 의미합니다. 예를 들어, [leather, staves]에는 가죽과 지팡이가 필요합니다. 이는 대안 세트이며 나열된 옷장 전체를 착용해야 하는 요구 사항은 아닙니다.
- 금지된 항목을 착용한 모든 항목은 필수 항목이 충족되더라도 이 규칙에서 캐릭터를 제외합니다. 가죽과 금지된 체인은 가죽 규정을 통과하지 못합니다. 다른 규칙은 계속 테스트됩니다.
- 배낭 21을 제외하고 레이어 1..24에 착용한 아이템만 포함됩니다. 배낭/가슴, 마운트 25, 탄창 26..28 및 은행 29의 내용물은 의류로 간주되지 않습니다. graphic/type를 비교합니다. serial, 이름 및 hue 항목은 여기서 사용되지 않습니다.
- 적절한 장비가 로드되지 않으면 목록이 일치하지 않습니다. 서버가 아직 장비를 전송하지 않은 경우 로컬 데이터에 금지 항목이 없다고 해서 서버에 해당 항목이 없음을 증명하는 것은 아닙니다. 클라이언트는 숨겨진 데이터를 추측하지 않습니다.
- 규칙은 해당 기능과 포함을 포함하여 하나의 런타임 스크립트에 속합니다. 다른 독립적인 실행으로 전송되지 않으며 프로필에 저장되지 않습니다. 다시 시작할 때 일반 설정 절차 등을 통해 다시 정의하십시오. 반복되는 SetClassMask는 새 데이터가 완전히 검증된 후에만 규칙을 동일한 이름으로 대체합니다.
- 배열은 등록 중에 복사됩니다. 원래 배열을 변경해도 규칙은 변경되지 않습니다. SetClassMask를 반복하세요. 여러 일치 규칙은 classMask의 이름 순서에 따라 결정됩니다. 표준 서버 의류 테이블은 없습니다.

<a name="entry-api-uo-setclassmask-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setclassmask-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.SetClassMask("simple_sword", 0x0F5E);
UO.Print("SetClassMask: " + Convert.ToString(result));
```

<a name="entry-api-uo-setclassmask-1-dtmh-체인-없는-나만의-스킨---직접-스크립트"></a>
#### 1. DTMH: 체인 없는 나만의 스킨 - 직접 스크립트

**매개변수와 실행 흐름:**

- DTMH - 당신 이름만요. myLeather/forbiddenChain의 값은 예시입니다. 서버의 실제 graphic로 대체/보충하세요. 플랫 목록은 전체 세트가 아닌 OR를 의미합니다.

```csharp
var myLeather = Gear(0x13C4, 0x13C7);
var forbiddenChain = Gear(0x13BF, 0x13C0);
UO.SetClassMask("DTMH", myLeather, forbiddenChain);
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "DTMH", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("leather_enemy", enemy);
}

dynamic Gear(params dynamic[] values)
{
    return values;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setclassmask-2-귀하의-이름-귀하의-물건-및-공격-순서---스크립트의-기능"></a>
#### 2. 귀하의 이름, 귀하의 물건 및 공격 순서 - 스크립트의 기능

**매개변수와 실행 흐름:**

- DTMH가 먼저 선택됩니다. 적합한 DTMH가 없는 경우에만 - 무겁고 사냥꾼입니다. 10 셀의 DTMH는 2 셀의 Heavy보다 우선순위가 높습니다. 순서를 바꾸려면 classMask 줄을 변경하세요. 두 개의 DTMH 중 가장 가까운 것이 선택됩니다.
- 기어는 별도의 명령 UO이 아닌 완전히 축소된 사용자 기능 C#입니다. Gear(가죽, 지팡이)의 두 배열은 두 개의 필수 그룹을 구성합니다. 가죽에 유형을 추가하면 대안이 확장됩니다. 두 개의 가죽 아이템을 착용할 필요가 없습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var leather = Gear(0x13C4, 0x13C7);
    var staves = Gear(0x0DF0, 0x0E81);
    var chain = Gear(0x13BF, 0x13C0);
    var plate = Gear(0x1415, 0x1411);
    var bows = Gear(0x13B2, 0x0F50);
    UO.SetClassMask("DTMH", Gear(leather, staves), chain);
    UO.SetClassMask("охотник", bows);
    UO.SetClassMask("тяжёлый", plate);
    var notoriety = "5|6";
    var distance = 12;
    var body = -1;
    var maxZ = 8;
    dynamic nearest = true;
    var color = -1;
    var classMask = "DTMH|тяжёлый|охотник";
    dynamic aliveOnly = true;
    dynamic visibleOnly = true;
    var enemy = UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly);
    if (Truth(enemy == 0))
    {
        UO.Print("No matching enemy; no attack sent");
        return null;
    }

    UO.AddObject("selected_enemy", enemy);
    return null;
}

dynamic Gear(params dynamic[] values)
{
    return values;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setclassmask-3-변수-선언을-통한-필수-유형-전체-세트---스크립트-클래스"></a>
#### 3. 변수 선언을 통한 필수 유형 전체 세트 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 변수 필수[1]를 선언하면 인덱스 0 및 1가 있는 두 요소가 생성됩니다. 두 개의 중첩된 그룹에는 몸통과 무기가 필요합니다. flat [torsoType,weaponType]은 몸통 또는 무기를 의미합니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        dynamic[] required = new dynamic[checked((int)(1) + 1)];
        dynamic[] torso = new dynamic[checked((int)(0) + 1)];
        dynamic[] weapon = new dynamic[checked((int)(0) + 1)];
        torso[0] = 0x13C4;
        weapon[0] = 0x0DF0;
        required[0] = torso;
        required[1] = weapon;
        UO.SetClassMask("мой_комплект", required);
        var enemy = UO.AttackNearest(5, 6, -1, 4, true, -1, "мой_комплект", true, true);
        if (Truth(enemy != 0))
        {
            UO.AddObject("outfit_enemy", enemy);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-setclassmask-4-다음-공격-전에-규칙의-옷을-갈아입으세요---직접-스크립트"></a>
#### 4. 다음 공격 전에 규칙의 옷을 갈아입으세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 재등록하면 규칙 사본이 대체됩니다. 이전 이름은 동일하게 유지되므로 우선순위 행을 다시 작성할 필요가 없습니다.

```csharp
dynamic[] allowed = new dynamic[checked((int)(0) + 1)];
allowed[0] = 0x13B2;
UO.SetClassMask("приоритетный", allowed);
allowed[0] = 0x0F50;
UO.SetClassMask("приоритетный", allowed);
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "приоритетный", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("updated_outfit", enemy);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setclassmask-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setclassmask-uosetclassmaskname-required--uosetclassmaskanyany"></a>
#### `UO.SetClassMask(name, required)` — `UO.SetClassMask(Any,Any)`

**매개변수:** `name` (Any), `required` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [SetClassMask]`](KO-Runtime-Helpers-3#helper-301bc1ded0b9d173).
- [`InjectionScript.Runtime.InjectionApiUO.SetClassMask`](KO-Runtime-Helpers-3#helper-3d406969f53fec95): `SetClassMask(args)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(SetClassMask(args))
```

<a name="entry-api-uo-setclassmask-uosetclassmaskname-required-forbidden--uosetclassmaskanyanyany"></a>
#### `UO.SetClassMask(name, required, forbidden)` — `UO.SetClassMask(Any,Any,Any)`

**매개변수:** `name` (Any), `required` (Any), `forbidden` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [SetClassMask]`](KO-Runtime-Helpers-3#helper-301bc1ded0b9d173).
- [`InjectionScript.Runtime.InjectionApiUO.SetClassMask`](KO-Runtime-Helpers-3#helper-3d406969f53fec95): `SetClassMask(args)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(SetClassMask(args))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setcontextmenuhook"></a>

[Українська](UO-Commands-27#entry-api-uo-setcontextmenuhook) · [Русский](RU-UO-Commands-27#entry-api-uo-setcontextmenuhook) · [English](EN-UO-Commands-21#entry-api-uo-setcontextmenuhook) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setcontextmenuhook) · [Français](FR-UO-Commands-23#entry-api-uo-setcontextmenuhook) · [Italiano](IT-UO-Commands-22#entry-api-uo-setcontextmenuhook) · [Español](ES-UO-Commands-22#entry-api-uo-setcontextmenuhook) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setcontextmenuhook) · [日本語](JA-UO-Commands-24#entry-api-uo-setcontextmenuhook) · [한국어](KO-UO-Commands-23#entry-api-uo-setcontextmenuhook)

<a name="entry-api-uo-setcontextmenuhook-uosetcontextmenuhook"></a>
## UO.SetContextMenuHook

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-setcontextmenuhook-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetContextMenuHook(object? menuID, object? entryNumber);
```

상황에 맞는 메뉴 항목의 일회성 선택을 등록합니다.

<a name="entry-api-uo-setcontextmenuhook-매개변수"></a>
### 매개변수

- `menuID` — 메뉴 개체의 일련 번호이며 uint로 축소되었습니다. 0는 어떤 serial에도 적합합니다. 이것은 서버 검프 ID가 아닙니다.
- `entryNumber` — 영점 인덱스; 음수 값은 보류 중인 컨텍스트 후크를 비활성화합니다. 0..GetArrayLength(UO.GetContextMenu())-1.

<a name="entry-api-uo-setcontextmenuhook-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-setcontextmenuhook-동작"></a>
### 동작

- Bridge는 데이터를 _manager.SetContextMenuHook로 전달하며, 여기에 _contextMenuSerial/_contextMenuEntry가 저장됩니다. ProcessMenuHooks 핸들러는 일치하는 기존 컨텍스트 메뉴를 기다립니다.
- SelectBadNewbieItem가 성공하면 필드가 0/-1로 지워집니다. 이 설정자는 메뉴를 요청하지 않습니다. RequestContextMenu만 사용하세요. 호출 자체는 서버 작업을 차단하거나 확인하지 않습니다.

<a name="entry-api-uo-setcontextmenuhook-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setcontextmenuhook-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetContextMenuHook");
UO.SetContextMenuHook(0, 0);
```

<a name="entry-api-uo-setcontextmenuhook-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 상황에 맞는 메뉴 항목의 일회성 선택을 등록합니다.

```csharp
UO.SetContextMenuHook(0, 0);
```

<a name="entry-api-uo-setcontextmenuhook-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Bridge는 데이터를 _manager.SetContextMenuHook로 전달하며, 여기에 _contextMenuSerial/_contextMenuEntry가 저장됩니다. ProcessMenuHooks 핸들러는 일치하는 기존 컨텍스트 메뉴를 기다립니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    UO.SetContextMenuHook(UO.Hex2Int(id), 0);
    UO.RequestContextMenu(id);
    return null;
}
```

<a name="entry-api-uo-setcontextmenuhook-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- SelectBadNewbieItem가 성공하면 필드가 0/-1로 지워집니다. 이 설정자는 메뉴를 요청하지 않습니다. RequestContextMenu만 사용하세요. 호출 자체는 서버 작업을 차단하거나 확인하지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.SetContextMenuHook(0, -1);
        UO.Print(UO.GetContextMenu());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setcontextmenuhook-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setcontextmenuhook-uosetcontextmenuhookmenuid-entrynumber--uosetcontextmenuhookanyany"></a>
#### `UO.SetContextMenuHook(menuID, entryNumber)` — `UO.SetContextMenuHook(Any,Any)`

**매개변수:** `menuID` (Any), `entryNumber` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-7#helper-74c7c5f8331e76b1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetContextMenuHook`](KO-Runtime-Helpers-2#helper-2cf5f101752a3007): `bridge.SetContextMenuHook(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setcontextmenuhook": bridge.SetContextMenuHook(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setdefault"></a>

[Українська](UO-Commands-27#entry-api-uo-setdefault) · [Русский](RU-UO-Commands-27#entry-api-uo-setdefault) · [English](EN-UO-Commands-21#entry-api-uo-setdefault) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setdefault) · [Français](FR-UO-Commands-23#entry-api-uo-setdefault) · [Italiano](IT-UO-Commands-22#entry-api-uo-setdefault) · [Español](ES-UO-Commands-22#entry-api-uo-setdefault) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setdefault) · [日本語](JA-UO-Commands-24#entry-api-uo-setdefault) · [한국어](KO-UO-Commands-23#entry-api-uo-setdefault)

<a name="entry-api-uo-setdefault-uosetdefault"></a>
## UO.SetDefault

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-setdefault-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetDefault(object? name, object? @object);
```

런타임 상태에 명명된 별칭 serial을 저장합니다.

<a name="entry-api-uo-setdefault-매개변수"></a>
### 매개변수

- `name` — 별칭을 텍스트로 지정하고 사례는 개체 사전을 처리합니다.
- `object` — Arg/GetObject을 통한 직렬/별칭. 이름과 serial 순서대로 입력하세요.

<a name="entry-api-uo-setdefault-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-setdefault-동작"></a>
### 동작

- ExecuteLegacyManualAlias는 state.Objects.Set(Text(0),Arg(1))를 호출합니다. 대화식 선택은 없습니다. serial의 존재는 확인되지 않았습니다.
- 이는 프로필을 재설정하거나 모든 설정을 기본값으로 변경하는 것이 아니라 개체 이름을 기록하는 것입니다. 후속 호출에서는 별칭이 다시 확인됩니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-setdefault-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setdefault-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetDefault");
UO.SetDefault("manualObject", UO.Self());
```

<a name="entry-api-uo-setdefault-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 런타임 상태에 명명된 별칭 serial을 저장합니다.

```csharp
UO.SetDefault("manualObject", UO.Self());
```

<a name="entry-api-uo-setdefault-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias는 state.Objects.Set(Text(0),Arg(1))를 호출합니다. 대화식 선택은 없습니다. serial의 존재는 확인되지 않았습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetDefault("manualBag", UO.Backpack());
    UO.Print(UO.GetSerial("manualBag"));
    return null;
}
```

<a name="entry-api-uo-setdefault-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이는 프로필을 재설정하거나 모든 설정을 기본값으로 변경하는 것이 아니라 개체 이름을 기록하는 것입니다. 후속 호출에서는 별칭이 다시 확인됩니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.SetDefault("manualTarget", id);
            UO.Print(UO.GetName("manualTarget"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setdefault-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setdefault-uosetdefaultname-object--uosetdefaultanyany"></a>
#### `UO.SetDefault(name, object)` — `UO.SetDefault(Any,Any)`

**매개변수:** `name` (Any), `object` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-1#helper-1d212f3bf5c64e7c).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](KO-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setdefault":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setdress"></a>

[Українська](UO-Commands-27#entry-api-uo-setdress) · [Русский](RU-UO-Commands-27#entry-api-uo-setdress) · [English](EN-UO-Commands-21#entry-api-uo-setdress) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setdress) · [Français](FR-UO-Commands-23#entry-api-uo-setdress) · [Italiano](IT-UO-Commands-22#entry-api-uo-setdress) · [Español](ES-UO-Commands-22#entry-api-uo-setdress) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setdress) · [日本語](JA-UO-Commands-24#entry-api-uo-setdress) · [한국어](KO-UO-Commands-23#entry-api-uo-setdress)

<a name="entry-api-uo-setdress-uosetdress"></a>
## UO.SetDress

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-setdress-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetDress();
void UO.SetDress(object? name);
```

이후의 복원을 위해 현재 착용하고 있는 의복과 갑옷을 기억합니다.

<a name="entry-api-uo-setdress-매개변수"></a>
### 매개변수

- `name` — "travel" 또는 "battle"과 같은 세트의 문자열 이름입니다. 이름은 대소문자를 구분합니다. 의류와 무기 세트는 별도로 저장됩니다. 둘 다에 동일한 이름이 허용됩니다. 이것은 ID 사물이나 파일 이름이 아닙니다. SetDress만 이름이 없는 것을 허용합니다. 그런 다음 DressSavedSet/EquipDressSet에 대해 별도의 세트가 기록됩니다.

<a name="entry-api-uo-setdress-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 결과를 할당하거나 true와 비교하지 마세요. 저장하고 삭제하면 장비가 변경되는 것이 아니라 항목이 변경됩니다.

<a name="entry-api-uo-setdress-동작"></a>
### 동작

- 의류: 레이어드 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. 무기: 1 및 2만 해당. 머리카락, 수염, 배낭, 동물, 은행은 이 세트에 포함되지 않습니다.
- 이미 로드된 특정 serial 항목은 자체 레이어에 기록됩니다. 동일한 이름을 다시 저장하면 항목이 대체됩니다. 빈 레이어도 의미가 있습니다. 복원되면 해당 점유 레이어가 자체 백팩으로 해제됩니다. 따라서 저장된 완전히 비어 있는 세트는 해당 레이어에서 항목을 제거합니다.
- 세트는 런타임 상태로 저장됩니다. 호출 자체는 파일을 생성하지 않으며 세트가 다른 프로필이나 새 런타임으로 전송된다는 것을 보장하지 않습니다. 먼저 원하는 세트를 사용된 상태로 저장합니다. 클라이언트의 일반 상태를 로드/저장하는 것은 별도의 메커니즘입니다.
- [UO.SetDress](KO-UO-Commands-23#entry-api-uo-setdress) · [UO.Dress](KO-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](KO-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](KO-UO-Commands-23#entry-api-uo-setarm) · [UO.Arm](KO-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](KO-UO-Commands-05#entry-api-uo-dressspeed)
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-setdress-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setdress-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetDress");
UO.SetDress();
```

<a name="entry-api-uo-setdress-1-직접-사용---직접-스크립트"></a>
#### 1. 직접 사용 - 직접 스크립트

**매개변수와 실행 흐름:**

- 필요한 것들이 이미 장착되었을 때 사진이 촬영됩니다. 이 챌린지는 배낭에 있는 아이템을 장착하지 않습니다.

```csharp
UO.SetDress("travel");
```

<a name="entry-api-uo-setdress-2-이름-및-쿼리-모드---스크립트-기능"></a>
#### 2. 이름 및 쿼리 모드 - 스크립트 기능

**매개변수와 실행 흐름:**

- 동일한 이름이 다른 저장소에서 사용됩니다. SetDress()는 이름이 지정되지 않은 세트도 별도로 저장합니다. 이전에 녹음된 이름을 선택하는 것이 아닙니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetArm("battle");
    UO.SetDress("battle");
    UO.SetDress();
    return null;
}
```

<a name="entry-api-uo-setdress-3-완전한-도우미-스크립트---스크립트-클래스"></a>
#### 3. 완전한 도우미 스크립트 - 스크립트 클래스

**매개변수와 실행 흐름:**

- SaveIfReady는 컨트롤 레이어를 확인합니다. 3 - 옷은 신발, 1 - 무기는 오른손. 비어 있으면 스냅샷을 덮어쓰지 않습니다. 반환된 1/0는 SetDress/SetArm가 아닌 도우미에 속합니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setdress-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setdress-uosetdress--uosetdress"></a>
#### `UO.SetDress()` — `UO.SetDress()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-1#helper-14d3025f2415c2b5).
- [`InjectionScript.Runtime.InjectionApiUO.SetDress`](KO-Runtime-Helpers-C#helper-c9f216be81e799dd): `SetDress("__stealth_saved_set__")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setdress": SetDress("__stealth_saved_set__"); return InjectionValue.Unit;
```

<a name="entry-api-uo-setdress-uosetdressname--uosetdressstring"></a>
#### `UO.SetDress(name)` — `UO.SetDress(String)`

**매개변수:** `name` (String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SetDress`](KO-Runtime-Helpers-C#helper-c9f216be81e799dd).
- [`InjectionScript.Runtime.InjectionApiUO.SetEquip`](KO-Runtime-Helpers-3#helper-3f3fc06f0774abbf): `SetEquip(name, dressSets, dressLayers, "Clothing set.")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetDress(string name)

            => SetEquip(name, dressSets, dressLayers, "Clothing set.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setdressspeed"></a>

[Українська](UO-Commands-27#entry-api-uo-setdressspeed) · [Русский](RU-UO-Commands-27#entry-api-uo-setdressspeed) · [English](EN-UO-Commands-21#entry-api-uo-setdressspeed) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setdressspeed) · [Français](FR-UO-Commands-23#entry-api-uo-setdressspeed) · [Italiano](IT-UO-Commands-22#entry-api-uo-setdressspeed) · [Español](ES-UO-Commands-22#entry-api-uo-setdressspeed) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setdressspeed) · [日本語](JA-UO-Commands-24#entry-api-uo-setdressspeed) · [한국어](KO-UO-Commands-23#entry-api-uo-setdressspeed)

<a name="entry-api-uo-setdressspeed-uosetdressspeed"></a>
## UO.SetDressSpeed

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-setdressspeed-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetDressSpeed(object? delayms);
```

옷 갈아입기 요청 사이에 일시 중지를 설정합니다.

<a name="entry-api-uo-setdressspeed-매개변수"></a>
### 매개변수

- `delayms` - int, 밀리초. 값은 10..10000 포함으로 제한됩니다.

<a name="entry-api-uo-setdressspeed-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-setdressspeed-동작"></a>
### 동작

- SetDressSpeed는 상태를 저장합니다.DressSpeed = max(10, min(10000, Delayms)). 저장된 세트 작업은 이를 활용합니다. 서버에서 허용하는 작업 속도는 변경되지 않습니다.
- 10보다 작은 값은 10가 되고, 10000보다 큰 값은 10000가 됩니다. 팀에서는 물건을 착용하거나 벗지 않습니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-setdressspeed-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setdressspeed-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetDressSpeed");
UO.SetDressSpeed(250);
```

<a name="entry-api-uo-setdressspeed-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 옷 갈아입기 요청 사이에 일시 중지를 설정합니다.

```csharp
UO.SetDressSpeed(250);
```

<a name="entry-api-uo-setdressspeed-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- SetDressSpeed는 상태를 저장합니다.DressSpeed = max(10, min(10000, Delayms)). 저장된 세트 작업은 이를 활용합니다. 서버에서 허용하는 작업 속도는 변경되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetDressSpeed(0);
    UO.Print(UO.DressSpeed());
    return null;
}
```

<a name="entry-api-uo-setdressspeed-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 10보다 작은 값은 10가 되고, 10000보다 큰 값은 10000가 됩니다. 팀에서는 물건을 착용하거나 벗지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.SetDressSpeed(20000);
        UO.Print(UO.DressSpeed());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setdressspeed-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setdressspeed-uosetdressspeeddelayms--uosetdressspeedinteger"></a>
#### `UO.SetDressSpeed(delayms)` — `UO.SetDressSpeed(Integer)`

**매개변수:** `delayms` (Integer)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SetDressSpeed`](KO-Runtime-Helpers-C#helper-c1620738aec3f638).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetDressSpeed(int delayms) => state.DressSpeed = Math.Max(10, Math.Min(10_000, delayms));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-seteasyuo"></a>

[Українська](UO-Commands-27#entry-api-uo-seteasyuo) · [Русский](RU-UO-Commands-27#entry-api-uo-seteasyuo) · [English](EN-UO-Commands-21#entry-api-uo-seteasyuo) · [Deutsch](DE-UO-Commands-22#entry-api-uo-seteasyuo) · [Français](FR-UO-Commands-23#entry-api-uo-seteasyuo) · [Italiano](IT-UO-Commands-22#entry-api-uo-seteasyuo) · [Español](ES-UO-Commands-22#entry-api-uo-seteasyuo) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-seteasyuo) · [日本語](JA-UO-Commands-24#entry-api-uo-seteasyuo) · [한국어](KO-UO-Commands-23#entry-api-uo-seteasyuo)

<a name="entry-api-uo-seteasyuo-uoseteasyuo"></a>
## UO.SetEasyUO

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-seteasyuo-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetEasyUO(object? number, object? value);
```

Windows 레지스트리 EasyUO에 문자열 값을 씁니다.

<a name="entry-api-uo-seteasyuo-매개변수"></a>
### 매개변수

- `number` — int 값 번호, *-접두사 없이 double 형식.
- `value` — ToString을 통한 텍스트; 전송된 상태로 저장됩니다.

<a name="entry-api-uo-seteasyuo-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-seteasyuo-동작"></a>
### 동작

- Windows에서는 쓰기 권한 SetValue(decimalNumber,value,RegistryValueKind.string)이 있는 HKCU\Software\EasyUO를 열거나 생성합니다. 다른 OS에서는 메시지를 표시하고 기록하지 않습니다.
- 이는 현재 사용자 레지스트리의 외부 영구 항목이며, 범위가 지정된 전역 런타임이 아니며 게임 serial도 아닙니다. 이 기능은 레지스트리 액세스 오류를 숨기지 않습니다.

<a name="entry-api-uo-seteasyuo-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-seteasyuo-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetEasyUO");
UO.SetEasyUO(9001, "manual-example");
```

<a name="entry-api-uo-seteasyuo-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- Windows 레지스트리 EasyUO에 문자열 값을 씁니다.

```csharp
UO.SetEasyUO(9001, "manual-example");
```

<a name="entry-api-uo-seteasyuo-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Windows에서는 쓰기 권한 SetValue(decimalNumber,value,RegistryValueKind.String)이 있는 HKCU\Software\EasyUO를 열거나 생성합니다. 다른 OS에서는 메시지를 표시하고 기록하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetEasyUO(9001, "");
    return null;
}
```

<a name="entry-api-uo-seteasyuo-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이는 현재 사용자 레지스트리의 외부 영구 항목이며, 범위가 지정된 전역 런타임이 아니며 게임 serial도 아닙니다. 이 기능은 레지스트리 액세스 오류를 숨기지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.SetEasyUO(9001, "manual-example");
        UO.Print(UO.GetEasyUO(9001));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-seteasyuo-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-seteasyuo-uoseteasyuonumber-value--uoseteasyuoanyany"></a>
#### `UO.SetEasyUO(number, value)` — `UO.SetEasyUO(Any,Any)`

**매개변수:** `number` (Any), `value` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SetEasyUO`](KO-Runtime-Helpers-A#helper-a3c6ad4e4efe6b33).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetEasyUO`](KO-Runtime-Helpers-5#helper-52a91cc86def7a37): `bridge.SetEasyUO(NumberConversions.ToInt(number), value.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(number)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetEasyUO(InjectionValue number, InjectionValue value)

            => bridge.SetEasyUO(NumberConversions.ToInt(number), value.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setevent"></a>

[Українська](UO-Commands-27#entry-api-uo-setevent) · [Русский](RU-UO-Commands-27#entry-api-uo-setevent) · [English](EN-UO-Commands-21#entry-api-uo-setevent) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setevent) · [Français](FR-UO-Commands-23#entry-api-uo-setevent) · [Italiano](IT-UO-Commands-22#entry-api-uo-setevent) · [Español](ES-UO-Commands-22#entry-api-uo-setevent) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setevent) · [日本語](JA-UO-Commands-25#entry-api-uo-setevent) · [한국어](KO-UO-Commands-23#entry-api-uo-setevent)

<a name="entry-api-uo-setevent-uosetevent"></a>
## UO.SetEvent

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-setevent-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetEvent(object? name, object? stateValue);
void UO.SetEvent(object? name, object? stateValue, object? repeatOrHandler);
void UO.SetEvent(object? nameValue, object? stateValue, object? repeatValue, object? subNameValue);
```

캐릭터 상태 변화 모니터링을 활성화 또는 비활성화하고 일회성 또는 반복 반응을 선택할 수 있습니다. 예를 들어, 사망 후 남은 대상을 한 번 취소하거나 체력 부족 경고를 받을 수 있습니다. 핸들러는 조건과 별도로 지정됩니다. 메인 스크립트는 계속해서 UO.Wait를 실행해야 합니다.

<a name="entry-api-uo-setevent-매개변수"></a>
### 매개변수

- `name` — 다섯 가지 이름 중 하나를 포함하는 문자열: ChangeHitPoints, ChangeMana, ChangeStamina, Death, SeeNewPlayer. 대소문자는 중요하지 않습니다. 접두사 ev를 사용할 수 있습니다(예: evChangeMana). 가장자리 주변의 공백이 제거됩니다. 숫자로 된 이벤트 카탈로그는 없습니다. 임의의 이름은 새 이벤트를 생성하지 않습니다.
- `nameValue` — 이름과 동일한 이벤트 이름; 이는 선택적 값이 아닌 4개 인수 형식의 첫 번째 매개변수 이름입니다.
- `stateValue` - true/1 감시 기능을 켜고, false/0 구독을 취소합니다. 따옴표 없이 부울 값을 전달합니다. 숫자 변환에서는 0이 아닌 모든 정수에 관측치가 포함됩니다. 비활성화해도 이미 실행 중인 핸들러를 기다리거나 중지하지 않습니다.
- `repeatOrHandler` — 세 번째 인수에는 두 가지 목적이 있습니다. "OnManaChanged"와 같이 숫자가 아닌 비어 있지 않은 문자열은 자동 반복 핸들러를 지정합니다. Number/bool는 반복만 설정합니다: false/0 — 한 번의 작업, true/1 — 반복; 이 양식에는 핸들러가 할당되지 않습니다. 문자열 "1"도 숫자이며 프로시저 이름이 아닙니다. 일회성 핸들러의 경우 4개의 인수를 사용하십시오.
- `repeatValue` - 4개의 인수가 있는 형식: false/0 - 처음 감지된 전환 후 구독을 삭제하고, true/1 - 다음 변경을 위해 그대로 둡니다. 핸들러를 찾을 수 없거나 관리자가 실행을 거부하면 일회성 구독도 취소됩니다. 이벤트 감지를 절차의 성공적인 완료와 혼동하지 마십시오.

<a name="entry-api-uo-setevent-반환값"></a>
### 반환값

void - 값이 없습니다. var 결과가 없고 true/1와 비교하지 않고 별도의 회선으로 호출합니다. 등록을 완료해도 핸들러가 발견되었는지, 시작되었는지 또는 서버가 조치를 취했는지는 확인되지 않습니다. 이벤트에 프로시저 이름이 없으면 호출이 발생하지 않습니다.

<a name="entry-api-uo-setevent-동작"></a>
### 동작

- 두 가지 인수: false는 이벤트를 비활성화합니다. true는 핸들러 없이 반복적으로 관찰하는 것입니다. 이름이 일치하는 프로시저는 자동으로 대체되지 않습니다. 이 양식은 결과를 반환하지 않으며 HP/Mana/Dead 테스트를 대체하지 않습니다.
- 네 개의 인수는 이벤트 이름, 활성화, 반복 및 핸들러를 명시적으로 지정합니다. 두 부울 매개변수는 모두 따옴표 없이 작성됩니다. false/0 = 원샷: 핸들러 종료 후가 아니라 첫 번째 전환이 감지된 후 구독이 취소됩니다.
- 하나의 이벤트를 다시 등록하면 이전 설정이 대체되고 현재 상태가 새로운 참조 지점으로 기억됩니다. 하나의 스크립트 내에서 하나의 정규화된 이름에 대한 구독 SetEvent 및 SetEventProc은 하나의 레코드를 사용하며 누적되지 않습니다.
- ChangeHitPoints는 현재 HP self를 이전 스냅샷과 비교합니다. 건강을 잃거나 회복할 때 모두 발동됩니다. ChangeMana 및 ChangeStamina는 양방향에서 유사하게 반응합니다. 단순히 데미지나 마나 소모, 피로도가 아닙니다.
- 살아있음→죽음으로 전환되면 죽음이 발동됩니다. 이미 죽은 캐릭터를 등록해도 핸들러가 즉시 호출되지는 않습니다. 부활 후 다시 죽으면 다시 발생할 수 있습니다.
- SeeNewPlayer는 0 및 self를 제외한 다운로드된 모바일 세트를 비교합니다. 이름은 실제 플레이어를 테스트한다는 의미가 아닙니다. 여기에는 NPC 및 생물이 포함됩니다. 검사당 하나 이상의 새로운 serial로 인해 한 번의 시작 시도가 발생합니다. 로드된 세트에서 출발한 mobile가 다시 돌아온 것도 새로운 모습이라고 볼 수 있습니다. ID는 핸들러에 전달되지 않습니다. 필요한 개체를 별도로 찾아야 합니다.
- UO.Wait 및 WaitAsync는 대기 시간을 최대 25 ms 간격으로 나누고 각각 후에 이벤트를 확인합니다. UO.Wait(0)도 검사를 수행합니다. 이는 모든 네트워크 패킷을 가로채는 것이 아니라 사용 가능한 상태를 폴링하는 것입니다. 즉, 검사 간 빠른 변경 및 반환이 누락될 수 있습니다. UO.Wait가 없거나 기본 스크립트가 완료된 후에는 계산 주기에 지속적인 모니터링이 없습니다.
- 핸들러 이름은 RegisterRoutine을 통해 C#-대리자와 사전 연결되어 있습니다. 콜백은 이 세션에서 비동기적으로 실행됩니다. 하나의 작업이 그 자체로 겹쳐지지 않습니다. 메인 대본이 끝난 후에는 그녀의 추가 행동이 금지됩니다.
- 구독은 실행 중인 스크립트의 인스턴스를 나타냅니다. 이를 생성한 Main에서 제거합니다. 별도로 시작된 핸들러 내에서 동일한 이름의 명령은 자체 구독을 변경합니다. 등록을 취소해도 이미 실행 중인 핸들러는 중지되지 않습니다. 정상적인 종료 또는 처리 가능한 오류의 경우 try/`finally`를 사용하세요. 강제 중지도 이 스크립트의 추가 폴링을 중지합니다.
- 알 수 없는 비어 있지 않은 이벤트 이름은 등록 시 시스템 메시지와 함께 거부됩니다. 빈 이름은 아무 일도 하지 않습니다. 핸들러의 존재 여부는 트리거될 때만 확인됩니다. SubExists를 통해 이름에 오류가 있는지 미리 감지하고 IDE에서 스크립트를 확인하는 것이 좋습니다.

C#에서 핸들러는 명시적으로 등록되어야 합니다: RegisterRoutine("Handler", Handler). HP에 대한 변경 사항, 마나 및 체력은 기본 이벤트 대기열을 통해 제공됩니다. 죽음과 SeeNewPlayer는 지역 세계의 스냅샷과 비교하여 확인됩니다. 인수가 있는 직접 구독은 SubscribeEvent("UO.JournalEntry", handler) 및 유사한 기본 이름을 통해 사용할 수 있습니다. 이 실행이 완료되거나 취소되면 모든 구독이 해제됩니다.

<a name="entry-api-uo-setevent-업로드된-c-파일"></a>
### 업로드된 C# 파일

로컬 대리자 외에도 현재 관리자는 Child.csx::Main과 같은 키를 사용하여 명시적으로 로드된 C# 항목을 지원합니다. SubExists 및 FunRunning는 이러한 키를 허용합니다. CallSub는 Args 없이 파일을 실행하고 Exec("exec Child.csx::Main 'northgate' 42")는 Args를 전달합니다. 공백이 있는 키는 Exec 안에 따옴표로 묶여 있습니다. 고유한 짧은 이름이 허용되며, 모호한 이름은 임의의 파일을 선택하지 않습니다. 로컬 등록이 우선적으로 적용됩니다. 파일 실행은 현재 월드/관리자에서 고유한 컨텍스트와 수명을 갖습니다. 로컬 대리자는 이를 등록한 실행에 속합니다.

<a name="entry-api-uo-setevent-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setevent-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

```csharp
RegisterRoutine("HealthChanged", () => UO.Print("HP changed"));
UO.SetEvent("ChangeHitPoints", true, false, "HealthChanged");
await WaitAsync(5000);
```

<a name="entry-api-uo-setevent-1-사망-후-불완전한-대상을-한-번-취소---직접-스크립트"></a>
#### 1. 사망 후 불완전한 대상을 한 번 취소 - 직접 스크립트

**매개변수와 실행 흐름:**

- 관찰은 8초 동안 지속됩니다. 이미 죽은 캐릭터의 죽음은 핸들러를 즉시 호출하지 않습니다. 이 예에서는 부활 후 두 번째 사망 이벤트가 더 이상 처리되지 않습니다.
- 핸들러는 실행 시 대상의 활성 커서를 확인한 다음 CancelTarget를 호출합니다. 이 예에서는 활성 커서가 없는 준비된 큐가 취소되지 않습니다. 스크립트는 캐릭터를 부활시키지 않고 모든 스크립트를 중지하며 메인을 종료하지 않습니다. 대상을 활성 상태로 유지하려면 예제를 실행하지 마세요.

```csharp
var registrationOnFirstDeath = RegisterRoutine("OnFirstDeath", OnFirstDeath);
UO.SetEvent("Death", true, false, "OnFirstDeath");
try
{
    UO.Wait(8000);
}
finally
{
    UO.SetEvent("Death", false);
}

void OnFirstDeath()
{
    if (Truth(UO.Targeting()))
    {
        UO.CancelTarget();
        UO.Print("Death detected: active targeting cancelled");
    }
    else
    {
        UO.Print("Death detected: no active target");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setevent-2-반복되는-체력-경고-약식---스크립트-기능"></a>
#### 2. 반복되는 체력 경고: 약식 - 스크립트 기능

**매개변수와 실행 흐름:**

- 24 × 250 ms – 6초. 10는 추가 인수 SetEvent가 아니라 핸들러의 임계값입니다. 내구성 증가도 핸들러에 의해 발생하지만 10 값을 사용하면 메시지가 표시되지 않습니다.
- true, "OnFatigue"은 true, true와 다릅니다. 후자의 옵션은 절차 없이 반복을 지정합니다. 스크립트는 내구성을 높이거나 서버 속도를 변경하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var registrationOnFatigue = RegisterRoutine("OnFatigue", OnFatigue);
    UO.SetEvent("evChangeStamina", true, "OnFatigue");
    try
    {
        for (int tick = (int)(1); tick <= 24; tick += (int)(1))
        {
            UO.Wait(250);
        }
    }
    finally
    {
        UO.SetEvent("ChangeStamina", false);
    }

    return null;
}

void OnFatigue()
{
    var staminaNow = UO.Stamina();
    if (Truth(staminaNow < 10))
    {
        UO.Print("Stamina is " + Convert.ToString(staminaNow) + ": consider resting");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setevent-3-구독을-누적하지-않고-mana-핸들러-전환---스크립트-클래스"></a>
#### 3. 구독을 누적하지 않고 Mana 핸들러 전환 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 처음 2초 동안 감지된 각 변경 사항은 OnManaLog를 트리거합니다. 다음 3초 동안은 OnLowMana이 사용됩니다. 두 번째 핸들러를 등록한다고 해서 그 자체가 트리거되는 것은 아닙니다.
- 교체는 이미 실행 중인 이전 프로시저를 중단하지 않습니다. 이러한 짧은 처리기는 기본 지역 변수를 사용하지 않습니다. 절차의 부과를 금지하는 경우 관리자는 실행을 거부할 수 있습니다. 이 모드의 경우 Main에서 직접 Mana를 확인하세요.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var registrationOnManaLog = RegisterRoutine("OnManaLog", OnManaLog);
        var registrationOnLowMana = RegisterRoutine("OnLowMana", OnLowMana);
        UO.SetEvent("ChangeMana", true, true, "OnManaLog");
        try
        {
            UO.Wait(2000);
            UO.SetEvent("ChangeMana", true, true, "OnLowMana");
            UO.Wait(3000);
        }
        finally
        {
            UO.SetEvent("ChangeMana", false);
        }

        return null;
    }

    void OnManaLog()
    {
        UO.Print("Mana now: " + Convert.ToString(UO.Mana()));
    }

    void OnLowMana()
    {
        if (Truth(UO.Mana() < 20))
        {
            UO.Print("Mana below 20: check the cost before casting");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setevent-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setevent-uoseteventname-statevalue--uoseteventanyany"></a>
#### `UO.SetEvent(name, stateValue)` — `UO.SetEvent(Any,Any)`

**매개변수:** `name` (Any), `stateValue` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](KO-Runtime-Helpers-9#helper-9b4351c0ffc4b828).
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](KO-Runtime-Helpers-F#helper-f1e1a34fe9b9b2fe).
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](KO-Runtime-Helpers-B#helper-bdda263848663aa6): `SetEvent(name, stateValue, InjectionValue.True, new InjectionValue(string.Empty))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "SetEvent": SetStateEvent(arguments); return true;
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetEvent(InjectionValue name, InjectionValue stateValue)

            => SetEvent(name, stateValue, InjectionValue.True, new InjectionValue(string.Empty));
```

<a name="entry-api-uo-setevent-uoseteventname-statevalue-repeatorhandler--uoseteventanyanyany"></a>
#### `UO.SetEvent(name, stateValue, repeatOrHandler)` — `UO.SetEvent(Any,Any,Any)`

**매개변수:** `name` (Any), `stateValue` (Any), `repeatOrHandler` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](KO-Runtime-Helpers-9#helper-9b4351c0ffc4b828).
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](KO-Runtime-Helpers-6#helper-6e981e93342a160d).
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `repeatOrHandler.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](KO-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(raw, out _)`.
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](KO-Runtime-Helpers-B#helper-bdda263848663aa6): `SetEvent(name, stateValue, InjectionValue.True, repeatOrHandler)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "SetEvent": SetStateEvent(arguments); return true;
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetEvent(InjectionValue name, InjectionValue stateValue, InjectionValue repeatOrHandler)

        {

            string raw = repeatOrHandler.ToString() ?? string.Empty;

            if (!string.IsNullOrWhiteSpace(raw) && !NumberConversions.TryStr2Int(raw, out _))

                SetEvent(name, stateValue, InjectionValue.True, repeatOrHandler);

            else

                SetEvent(name, stateValue, repeatOrHandler, new InjectionValue(string.Empty));

        }
```

<a name="entry-api-uo-setevent-uoseteventnamevalue-statevalue-repeatvalue-subnamevalue--uoseteventanyanyanyany"></a>
#### `UO.SetEvent(nameValue, stateValue, repeatValue, subNameValue)` — `UO.SetEvent(Any,Any,Any,Any)`

**매개변수:** `nameValue` (Any), `stateValue` (Any), `repeatValue` (Any), `subNameValue` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](KO-Runtime-Helpers-9#helper-9b4351c0ffc4b828).
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](KO-Runtime-Helpers-B#helper-bdda263848663aa6).
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLegacyEventName`](KO-Runtime-Helpers-9#helper-9a7f589b32243acf): `NormalizeLegacyEventName(nameValue.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `nameValue.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(stateValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.IsSupportedLegacyEventName`](KO-Runtime-Helpers-F#helper-faeff96fcf78e8f0): `IsSupportedLegacyEventName(name)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"SetEvent: unsupported event '{name}'. Supported: SeeNewPlayer, Death, ChangeHitPoints, ChangeMana, ChangeStamina.")`.
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLegacyEventHandler`](KO-Runtime-Helpers-3#helper-32a7e0e316faee7b): `NormalizeLegacyEventHandler(subNameValue.ToString())`.
- [`InjectionScript.Runtime.InjectionApiUO.CaptureLegacyEventSnapshot`](KO-Runtime-Helpers-D#helper-ddfeb819996655c4): `CaptureLegacyEventSnapshot(subscription)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "SetEvent": SetStateEvent(arguments); return true;
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetEvent(InjectionValue nameValue, InjectionValue stateValue, InjectionValue repeatValue, InjectionValue subNameValue)

        {

            string name = NormalizeLegacyEventName(nameValue.ToString());

            if (string.IsNullOrEmpty(name))

                return;



            bool enabled = NumberConversions.ToInt(stateValue) != 0;

            eventStates[name] = enabled ? 1 : 0;

            if (!enabled)

            {

                legacyEvents.Remove(name);

                return;

            }



            if (!IsSupportedLegacyEventName(name))

            {

                eventStates[name] = 0;

                legacyEvents.Remove(name);

                SystemMessage($"SetEvent: unsupported event '{name}'. Supported: SeeNewPlayer, Death, ChangeHitPoints, ChangeMana, ChangeStamina.");

                return;

            }



            var subscription = new LegacyEventSubscription

            {

                Name = name,

                Repeat = NumberConversions.ToInt(repeatValue) != 0,

                Handler = NormalizeLegacyEventHandler(subNameValue.ToString())

            };

            CaptureLegacyEventSnapshot(subscription);

            legacyEvents[name] = subscription;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-seteventproc"></a>

[Українська](UO-Commands-27#entry-api-uo-seteventproc) · [Русский](RU-UO-Commands-27#entry-api-uo-seteventproc) · [English](EN-UO-Commands-21#entry-api-uo-seteventproc) · [Deutsch](DE-UO-Commands-22#entry-api-uo-seteventproc) · [Français](FR-UO-Commands-23#entry-api-uo-seteventproc) · [Italiano](IT-UO-Commands-22#entry-api-uo-seteventproc) · [Español](ES-UO-Commands-22#entry-api-uo-seteventproc) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-seteventproc) · [日本語](JA-UO-Commands-25#entry-api-uo-seteventproc) · [한국어](KO-UO-Commands-23#entry-api-uo-seteventproc)

<a name="entry-api-uo-seteventproc-uoseteventproc"></a>
## UO.SetEventProc

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-seteventproc-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetEventProc(object? eventname, object? procname);
```

관찰된 상태가 변경될 때 클라이언트가 실행할 절차를 지정합니다. 예를 들어 체력이 손실되거나 마나가 변경되거나 새로운 mobile가 나타나는 경우입니다. 메인 사이클에서 반응을 분리할 수 있습니다. 등록 자체는 아무것도 실행하지 않습니다. 기본 스크립트는 활성 상태로 유지되어야 합니다. C#-제어점, WaitAsync 및 UO.Wait가 이벤트를 처리합니다.

<a name="entry-api-uo-seteventproc-매개변수"></a>
### 매개변수

- `eventname` — 다섯 가지 이름 중 하나를 포함하는 문자열: ChangeHitPoints, ChangeMana, ChangeStamina, Death, SeeNewPlayer. 대소문자는 중요하지 않습니다. 접두사 ev를 사용할 수 있습니다(예: evChangeMana). 가장자리 주변의 공백이 제거됩니다. 숫자로 된 이벤트 카탈로그는 없습니다. 임의의 이름은 새 이벤트를 생성하지 않습니다.

<a name="entry-api-uo-seteventproc-반환값"></a>
### 반환값

void - 값이 없습니다. var 결과가 없고 true/1와 비교하지 않고 별도의 회선으로 호출합니다. 등록을 완료해도 핸들러가 발견되었는지, 시작되었는지 또는 서버가 조치를 취했는지는 확인되지 않습니다. 이벤트에 프로시저 이름이 없으면 호출이 발생하지 않습니다.

<a name="entry-api-uo-seteventproc-동작"></a>
### 동작

- 두 인수가 모두 필요합니다. 구독이 반복됩니다. 새로 감지된 변경 사항으로 인해 새로운 실행 시도가 발생합니다. 하나의 실행 스크립트에서는 하나의 정규화된 이벤트 이름에 하나의 핸들러가 할당됩니다. 재등록하면 이를 대체하고 초기 스냅샷을 업데이트합니다. SetEventProc(event, "")는 동일한 스크립트에서 구독을 취소합니다. 일회성 반응의 경우 SetEvent(event, true, false, "Handler")를 사용하세요.
- ChangeHitPoints는 현재 HP self를 이전 스냅샷과 비교합니다. 건강을 잃거나 회복할 때 모두 발동됩니다. ChangeMana 및 ChangeStamina는 양방향에서 유사하게 반응합니다. 단순히 데미지나 마나 소모, 피로도가 아닙니다.
- 살아있음→죽음으로 전환되면 죽음이 발동됩니다. 이미 죽은 캐릭터를 등록해도 핸들러가 즉시 호출되지는 않습니다. 부활 후 다시 죽으면 다시 발생할 수 있습니다.
- SeeNewPlayer는 0 및 self를 제외한 다운로드된 모바일 세트를 비교합니다. 이름은 실제 플레이어를 테스트한다는 의미가 아닙니다. 여기에는 NPC 및 생물이 포함됩니다. 검사당 하나 이상의 새로운 serial로 인해 한 번의 시작 시도가 발생합니다. 로드된 세트에서 출발한 mobile가 다시 돌아온 것도 새로운 모습이라고 볼 수 있습니다. ID는 핸들러에 전달되지 않습니다. 필요한 개체를 별도로 찾아야 합니다.
- UO.Wait 및 WaitAsync는 대기 시간을 최대 25 ms 간격으로 나누고 각각 후에 이벤트를 확인합니다. UO.Wait(0)도 검사를 수행합니다. 이는 모든 네트워크 패킷을 가로채는 것이 아니라 사용 가능한 상태를 폴링하는 것입니다. 즉, 검사 간 빠른 변경 및 반환이 누락될 수 있습니다. UO.Wait가 없거나 기본 스크립트가 완료된 후에는 계산 주기에 지속적인 모니터링이 없습니다.
- 핸들러 이름은 RegisterRoutine을 통해 C#-대리자와 사전 연결되어 있습니다. 콜백은 이 세션에서 비동기적으로 실행됩니다. 하나의 작업이 그 자체로 겹쳐지지 않습니다. 메인 대본이 끝난 후에는 그녀의 추가 행동이 금지됩니다.
- 구독은 실행 중인 스크립트의 인스턴스를 나타냅니다. 이를 생성한 Main에서 제거합니다. 별도로 시작된 핸들러 내에서 동일한 이름의 명령은 자체 구독을 변경합니다. 등록을 취소해도 이미 실행 중인 핸들러는 중지되지 않습니다. 정상적인 종료 또는 처리 가능한 오류의 경우 try/`finally`를 사용하세요. 강제 중지도 이 스크립트의 추가 폴링을 중지합니다.
- 알 수 없는 비어 있지 않은 이벤트 이름은 등록 시 시스템 메시지와 함께 거부됩니다. 빈 이름은 아무 일도 하지 않습니다. 핸들러의 존재 여부는 트리거될 때만 확인됩니다. SubExists를 통해 이름에 오류가 있는지 미리 감지하고 IDE에서 스크립트를 확인하는 것이 좋습니다.

C#에서 핸들러는 명시적으로 등록되어야 합니다: RegisterRoutine("Handler", Handler). HP에 대한 변경 사항, 마나 및 체력은 기본 이벤트 대기열을 통해 제공됩니다. 죽음과 SeeNewPlayer는 지역 세계의 스냅샷과 비교하여 확인됩니다. 인수가 있는 직접 구독은 SubscribeEvent("UO.JournalEntry", handler) 및 유사한 기본 이름을 통해 사용할 수 있습니다. 이 실행이 완료되거나 취소되면 모든 구독이 해제됩니다.

<a name="entry-api-uo-seteventproc-업로드된-c-파일"></a>
### 업로드된 C# 파일

로컬 대리자 외에도 현재 관리자는 Child.csx::Main과 같은 키를 사용하여 명시적으로 로드된 C# 항목을 지원합니다. SubExists 및 FunRunning는 이러한 키를 허용합니다. CallSub는 Args 없이 파일을 실행하고 Exec("exec Child.csx::Main 'northgate' 42")는 Args를 전달합니다. 공백이 있는 키는 Exec 안에 따옴표로 묶여 있습니다. 고유한 짧은 이름이 허용되며, 모호한 이름은 임의의 파일을 선택하지 않습니다. 로컬 등록이 우선적으로 적용됩니다. 파일 실행은 현재 월드/관리자에서 고유한 컨텍스트와 수명을 갖습니다. 로컬 대리자는 이를 등록한 실행에 속합니다.

<a name="entry-api-uo-seteventproc-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-seteventproc-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

```csharp
RegisterRoutine("HealthChanged", () => UO.Print("HP changed"));
UO.SetEventProc("ChangeHitPoints", "HealthChanged");
await WaitAsync(5000);
```

<a name="entry-api-uo-seteventproc-1-10초-동안-상태-변화-모니터링---직접-스크립트"></a>
#### 1. 10초 동안 상태 변화 모니터링 - 직접 스크립트

**매개변수와 실행 흐름:**

- ChangeHitPoints는 자신의 성격을 HP 관찰합니다. OnHealthChanged - 동일한 로드된 파일에서 Main 아래/위의 메서드 이름입니다. UO.Wait는 이벤트를 처리합니다. 두 번째 인수가 비어 있으면 반복이 비활성화됩니다.
- 핸들러는 경고만 하고 자동으로 치료를 선택하지 않습니다. HP 60 → 50 → 70를 변경하면 두 가지 반응이 수행됩니다. 이것은 히트 카운터가 아닙니다.

```csharp
var registrationOnHealthChanged = RegisterRoutine("OnHealthChanged", OnHealthChanged);
UO.SetEventProc("ChangeHitPoints", "OnHealthChanged");
try
{
    for (int tick = (int)(1); tick <= 40; tick += (int)(1))
    {
        UO.Wait(250);
    }
}
finally
{
    UO.SetEventProc("ChangeHitPoints", "");
}

void OnHealthChanged()
{
    var hp = UO.HP();
    if (Truth(hp < 40))
    {
        UO.Print("Low health: " + Convert.ToString(hp) + ". Check healing or retreat.");
    }
    else
    {
        UO.Print("Health changed: " + Convert.ToString(hp));
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-seteventproc-2-준비-중-마나-체력-모니터링은-스크립트-기능입니다"></a>
#### 2. 준비 중 마나, 체력 모니터링은 스크립트 기능입니다.

**매개변수와 실행 흐름:**

- evChangeMana 및 ChangeMana는 하나의 이벤트입니다. 동일한 이름의 두 핸들러가 아닌 두 개의 독립적인 구독과 두 개의 서로 다른 핸들러가 있습니다. 임계값 20 및 10를 변경할 수 있습니다.
- 대기 시간은 5초 동안 지속됩니다. 리소스 복구도 감지되지만 값이 이미 임계값을 초과하면 경고를 발행하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var registrationOnManaChanged = RegisterRoutine("OnManaChanged", OnManaChanged);
    var registrationOnStaminaChanged = RegisterRoutine("OnStaminaChanged", OnStaminaChanged);
    UO.SetEventProc("evChangeMana", "OnManaChanged");
    UO.SetEventProc("ChangeStamina", "OnStaminaChanged");
    try
    {
        for (int tick = (int)(1); tick <= 20; tick += (int)(1))
        {
            UO.Wait(250);
        }
    }
    finally
    {
        UO.SetEventProc("ChangeMana", "");
        UO.SetEventProc("ChangeStamina", "");
    }

    return null;
}

void OnManaChanged()
{
    if (Truth(UO.Mana() < 20))
    {
        UO.Print("Mana below 20: postpone expensive spells");
    }
}

void OnStaminaChanged()
{
    if (Truth(UO.Stamina() < 10))
    {
        UO.Print("Stamina below 10: consider a movement break");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-seteventproc-3-새로운-모바일을-확인한-후-모니터링을-비활성화합니다---스크립트-클래스"></a>
#### 3. 새로운 모바일을 확인한 후 모니터링을 비활성화합니다 - 스크립트 클래스

**매개변수와 실행 흐름:**

- SeeNewPlayer는 NPC을 포함하여 로드된 모바일 세트에서 serial의 발생을 감지합니다. 한 번에 다섯 마리의 생물을 로드한다고 해서 다섯 마리의 소환이 보장되는 것은 아닙니다.
- GetMobiles() - 이벤트에서 ID가 아닌 실제 세트를 별도로 읽습니다. 적을 선택하려면 명시적인 조건이 필요합니다. 이 예는 의도적으로 누군가를 공격하지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var registrationOnMobileAppeared = RegisterRoutine("OnMobileAppeared", OnMobileAppeared);
        UO.SetEventProc("SeeNewPlayer", "OnMobileAppeared");
        try
        {
            UO.Wait(5000);
        }
        finally
        {
            UO.SetEventProc("SeeNewPlayer", "");
        }

        UO.Wait(1000);
        return null;
    }

    void OnMobileAppeared()
    {
        var mobiles = UO.GetMobiles();
        UO.Print("Loaded mobiles now: " + Convert.ToString(ArrayLength(mobiles)));
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-seteventproc-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-seteventproc-uoseteventproceventname-procname--uoseteventprocanyany"></a>
#### `UO.SetEventProc(eventname, procname)` — `UO.SetEventProc(Any,Any)`

**매개변수:** `eventname` (Any), `procname` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](KO-Runtime-Helpers-2#helper-224030bee2c1a030).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-4#helper-4467855f6896290e).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](KO-Runtime-Helpers-F#helper-f1e1a34fe9b9b2fe): `SetEvent(arguments[0], InjectionValue.False)`.
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](KO-Runtime-Helpers-B#helper-bdda263848663aa6): `SetEvent(arguments[0], InjectionValue.True, InjectionValue.True, arguments[1])`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "SetEventProc":
                SetStateEvent([arguments[0], !string.IsNullOrWhiteSpace(Convert.ToString(arguments[1])), true, arguments[1]]);
                return true;
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "seteventproc":

                {

                    if (string.IsNullOrWhiteSpace(Text(1)))

                        SetEvent(arguments[0], InjectionValue.False);

                    else

                        SetEvent(arguments[0], InjectionValue.True, InjectionValue.True, arguments[1]);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setgump"></a>

[Українська](UO-Commands-27#entry-api-uo-setgump) · [Русский](RU-UO-Commands-27#entry-api-uo-setgump) · [English](EN-UO-Commands-21#entry-api-uo-setgump) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setgump) · [Français](FR-UO-Commands-23#entry-api-uo-setgump) · [Italiano](IT-UO-Commands-22#entry-api-uo-setgump) · [Español](ES-UO-Commands-22#entry-api-uo-setgump) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setgump) · [日本語](JA-UO-Commands-25#entry-api-uo-setgump) · [한국어](KO-UO-Commands-23#entry-api-uo-setgump)

<a name="entry-api-uo-setgump-uosetgump"></a>
## UO.SetGump

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-setgump-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetGump(object? identifier, object? key, object? stateValue);
void UO.SetGump(object? gumpId, object? identifier, object? key, object? stateValue);
```

기존 서버 검프의 필드를 변경합니다.

<a name="entry-api-uo-setgump-매개변수"></a>
### 매개변수

- `gumpId` - 4개의 인수 형식만 해당: serial/id 또는 0 검프 인덱스. 세 가지 용도로 사용되는 형태 -1 - 선택/마지막 검프.
- `identifier` — 문자열 "checkbox", "radio" 또는 "textentry", 대소문자는 중요하지 않습니다. 지원되지 않는 이름은 필드를 변경하지 않습니다.
- `key` - int: 먼저 LocalSerial/ID 요소, 그 다음에는 지정된 종류의 요소 중 인덱스가 0입니다. 요소 없음 - 오류 메시지입니다.
- `stateValue` — 체크박스/라디오의 경우: "checked", "true" 대소문자를 구분하지 않거나 0이 아닌 인식된 int 포함; 다른 하나는 꺼집니다. 텍스트 입력의 경우 - ToString까지의 모든 텍스트입니다.

<a name="entry-api-uo-setgump-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-setgump-동작"></a>
### 동작

- SetGumpValue 전화 TrySetGumpValue; 0를 사용하면 메시지가 표시됩니다. 이미 존재하는 Gump의 로컬 필드를 변경하고 새 창을 기다리는 후크를 등록하지 않습니다.
- 체크박스/텍스트 항목을 변경해도 서버 자체에 응답이 전송되지 않습니다. 전화를 받으려면 SendGumpSelect/WaitGump 버튼을 선택하세요. 라디오 버튼은 별도의 보기에서 처리됩니다.

<a name="entry-api-uo-setgump-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setgump-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetGump");
UO.SetGump("checkbox", 0, 1);
```

<a name="entry-api-uo-setgump-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 기존 서버 검프의 필드를 변경합니다.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.SetGump("checkbox", 0, 1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setgump-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- SetGumpValue 전화 TrySetGumpValue; 0를 사용하면 메시지가 표시됩니다. 이미 존재하는 Gump의 로컬 필드를 변경하고 새 창을 기다리는 후크를 등록하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.SetGump(0, "textentry", 0, "Example");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setgump-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 체크박스/텍스트 항목을 변경해도 서버 자체에 응답이 전송되지 않습니다. 전화를 받으려면 SendGumpSelect/WaitGump 버튼을 선택하세요. 라디오 버튼은 별도의 보기에서 처리됩니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.SetGump("radio", 0, "true");
            UO.SetGump("checkbox", 0, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setgump-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setgump-uosetgumpidentifier-key-statevalue--uosetgumpanyanyany"></a>
#### `UO.SetGump(identifier, key, stateValue)` — `UO.SetGump(Any,Any,Any)`

**매개변수:** `identifier` (Any), `key` (Any), `stateValue` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SetGump`](KO-Runtime-Helpers-F#helper-f593fce9237202cf).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](KO-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `identifier.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(key)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetGump(InjectionValue identifier, InjectionValue key, InjectionValue stateValue)

            => bridge.SetGumpValue(-1, identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString());
```

<a name="entry-api-uo-setgump-uosetgumpgumpid-identifier-key-statevalue--uosetgumpanyanyanyany"></a>
#### `UO.SetGump(gumpId, identifier, key, stateValue)` — `UO.SetGump(Any,Any,Any,Any)`

**매개변수:** `gumpId` (Any), `identifier` (Any), `key` (Any), `stateValue` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SetGump`](KO-Runtime-Helpers-A#helper-ac989b0985111711).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](KO-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(NumberConversions.ToInt(gumpId), identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(gumpId)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `identifier.ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetGump(InjectionValue gumpId, InjectionValue identifier, InjectionValue key, InjectionValue stateValue)

            => bridge.SetGumpValue(NumberConversions.ToInt(gumpId), identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setjournalline"></a>

[Українська](UO-Commands-27#entry-api-uo-setjournalline) · [Русский](RU-UO-Commands-27#entry-api-uo-setjournalline) · [English](EN-UO-Commands-21#entry-api-uo-setjournalline) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setjournalline) · [Français](FR-UO-Commands-23#entry-api-uo-setjournalline) · [Italiano](IT-UO-Commands-22#entry-api-uo-setjournalline) · [Español](ES-UO-Commands-22#entry-api-uo-setjournalline) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setjournalline) · [日本語](JA-UO-Commands-25#entry-api-uo-setjournalline) · [한국어](KO-UO-Commands-23#entry-api-uo-setjournalline)

<a name="entry-api-uo-setjournalline-uosetjournalline"></a>
## UO.SetJournalLine

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-setjournalline-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetJournalLine(object? index);
void UO.SetJournalLine(object? stringIndex, object? text);
```

줄의 텍스트를 변경합니다. 별도의 단일 인수 형식은 검색의 하한을 지정합니다.

<a name="entry-api-uo-setjournalline-매개변수"></a>
### 매개변수

- `index` — 양식(색인,텍스트)의 경우: 0의 현재 색인입니다. 여기서 0은 새 줄입니다. 형식(색인)의 경우: 내부 버퍼의 시작 부분에서 건너뛴 이전 줄 수, 색인 Journal 아님; 0는 제한을 제거합니다. 음수 단일 인수 범위는 0로 제한됩니다.
- `stringIndex` — 호환되는 두 인수 로깅의 인덱스 이름: 0의 현재 인덱스 Journal.
- `text` — 빈 줄을 포함하여 기존 줄의 새 텍스트입니다. 텍스트 대체 양식에 필요합니다.

<a name="entry-api-uo-setjournalline-반환값"></a>
### 반환값

void - 반환 값이 없습니다. 인덱스가 유효하지 않은 경우 두 인수 형식은 아무 것도 변경하지 않습니다. 단일 인수 형식은 텍스트를 변경하지 않습니다.

<a name="entry-api-uo-setjournalline-동작"></a>
### 동작

- 교체는 로컬이며 서버로 아무 것도 전송되지 않습니다. 작성자/시간 필드는 유지됩니다. 이미 선택된 텍스트 스냅샷은 Journal 또는 검색이 반복될 때까지 동일하게 유지됩니다.
- 단일 인수 경계는 더 이상 사용되지 않는 확장입니다. 현재 버퍼의 이전 행 수입니다. 기록이 축출/삭제되면 그 의미가 달라집니다. 작업 간의 안정적인 경계를 위해 Now()와 함께 InJournalBetweenTimes를 사용하세요.

<a name="entry-api-uo-setjournalline-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setjournalline-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetJournalLine");
UO.SetJournalLine(0);
```

<a name="entry-api-uo-setjournalline-1-마지막-줄-표시---직접-스크립트"></a>
#### 1. 마지막 줄 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0 — 새 줄; 두 번째 인수는 새로운 전체 텍스트입니다.
- 그러면 로컬 버퍼가 변경됩니다. 읽고 쓰는 사이에 새로운 메시지가 도착할 수 있습니다. 인덱스가 일정하지 않습니다 ID.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.SetJournalLine(0, "[read] " + text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setjournalline-2-텍스트를-빈-문자열로-바꾸기---스크립트-함수"></a>
#### 2. 텍스트를 빈 문자열로 바꾸기 - 스크립트 함수

**매개변수와 실행 흐름:**

- 빈 줄은 텍스트를 대체하지만 항목이나 작성자를 제거하지는 않습니다.
- 잘못된 인덱스는 건너뜁니다. 존재하는 것은 text=""인 경우에도 true일 수 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetJournalLine(0, "");
    var text = UO.Journal(0);
    var exists = UO.LineIndex() >= 0;
    UO.Print(Convert.ToString(exists));
    return null;
}
```

<a name="entry-api-uo-setjournalline-3-검색-제한-제거---스크립트-클래스"></a>
#### 3. 검색 제한 제거 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 한 가지 인수 0는 이전 줄을 건너뛰지 말라는 의미입니다. 이것은 또 다른 형태의 명령이다.
- 제한 없이 검색하고 대소문자를 구분하지 않습니다. 이 양식으로 대체되는 텍스트는 없습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.SetJournalLine(0);
        var found = UO.InJournal("notice", -1);
        UO.Print(Convert.ToString(found));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setjournalline-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setjournalline-uosetjournallineindex--uosetjournallineinteger"></a>
#### `UO.SetJournalLine(index)` — `UO.SetJournalLine(Integer)`

**매개변수:** `index` (Integer)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SetJournalLine`](KO-Runtime-Helpers-6#helper-6699aaed56b144e0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`](KO-Runtime-Helpers-5#helper-58d3c68d5de2b9af): `bridge.SetJournalLine(index)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetJournalLine(int index) => bridge.SetJournalLine(index);
```

<a name="entry-api-uo-setjournalline-uosetjournallinestringindex-text--uosetjournallineanyany"></a>
#### `UO.SetJournalLine(stringIndex, text)` — `UO.SetJournalLine(Any,Any)`

**매개변수:** `stringIndex` (Any/Integer), `text` (Any/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-E#helper-e42d8462f81b4443).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`](KO-Runtime-Helpers-8#helper-8b45c5b28accf6aa): `bridge.SetJournalLine(Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`](KO-Runtime-Helpers-5#helper-58d3c68d5de2b9af): `bridge.SetJournalLine(Arg(0))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setjournalline":

                    if (arguments.Length > 1) bridge.SetJournalLine(Arg(0), Text(1));

                    else bridge.SetJournalLine(Arg(0));

                    return InjectionValue.Unit;
```

<a name="entry-api-uo-setjournalline-uosetjournallinestringindex-text--uosetjournallineintegerstring"></a>
#### `UO.SetJournalLine(stringIndex, text)` — `UO.SetJournalLine(Integer,String)`

**매개변수:** `stringIndex` (Any/Integer), `text` (Any/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SetJournalLine`](KO-Runtime-Helpers-E#helper-e68190c3f3ad0b29).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`](KO-Runtime-Helpers-8#helper-8b45c5b28accf6aa): `bridge.SetJournalLine(index, text)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetJournalLine(int index, string text) => bridge.SetJournalLine(index, text);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setmulpath"></a>

[Українська](UO-Commands-27#entry-api-uo-setmulpath) · [Русский](RU-UO-Commands-27#entry-api-uo-setmulpath) · [English](EN-UO-Commands-21#entry-api-uo-setmulpath) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setmulpath) · [Français](FR-UO-Commands-23#entry-api-uo-setmulpath) · [Italiano](IT-UO-Commands-22#entry-api-uo-setmulpath) · [Español](ES-UO-Commands-22#entry-api-uo-setmulpath) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setmulpath) · [日本語](JA-UO-Commands-25#entry-api-uo-setmulpath) · [한국어](KO-UO-Commands-23#entry-api-uo-setmulpath)

<a name="entry-api-uo-setmulpath-uosetmulpath"></a>
## UO.SetMulPath

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-setmulpath-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetMulPath(object? pathValue);
```

런타임에 경로 문자열 mulPath을 저장합니다.

<a name="entry-api-uo-setmulpath-매개변수"></a>
### 매개변수

- `pathValue` — ToString을 통한 텍스트; 전송된 상태로 저장됩니다.

<a name="entry-api-uo-setmulpath-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-setmulpath-동작"></a>
### 동작

- mulPath = ToString 또는 빈 문자열을 할당합니다. 파일이 열리지 않고 지도 데이터가 다시 로드되지 않으며 이 기능으로 경로 가용성을 확인하지 않습니다.
- 이는 현재 런타임의 호환성 저장소입니다. 프로젝트 비공개 mulPath/showZ에는 소비자가 없습니다. 변경 사항은 자산을 다시 로드하거나 높이 표시를 변경하지 않습니다.

<a name="entry-api-uo-setmulpath-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setmulpath-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetMulPath");
UO.SetMulPath("C:\\Ultima Online");
```

<a name="entry-api-uo-setmulpath-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 런타임에 경로 문자열 mulPath을 저장합니다.

```csharp
UO.SetMulPath("C:\\Ultima Online");
```

<a name="entry-api-uo-setmulpath-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- mulPath = ToString 또는 빈 문자열을 할당합니다. 파일이 열리지 않고 지도 데이터가 다시 로드되지 않으며 이 기능으로 경로 가용성을 확인하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetMulPath("");
    return null;
}
```

<a name="entry-api-uo-setmulpath-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이는 현재 런타임의 호환성 저장소입니다. 프로젝트 비공개 mulPath/showZ에는 소비자가 없습니다. 변경 사항은 자산을 다시 로드하거나 높이 표시를 변경하지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        ApplyValue("C:\\Ultima Online");
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetMulPath(value);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setmulpath-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setmulpath-uosetmulpathpathvalue--uosetmulpathany"></a>
#### `UO.SetMulPath(pathValue)` — `UO.SetMulPath(Any)`

**매개변수:** `pathValue` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SetMulPath`](KO-Runtime-Helpers-4#helper-4dc7a96757270342).
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `pathValue.ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetMulPath(InjectionValue pathValue) => mulPath = pathValue.ToString() ?? string.Empty;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setpausescriptondisconnectstatus"></a>

[Українська](UO-Commands-27#entry-api-uo-setpausescriptondisconnectstatus) · [Русский](RU-UO-Commands-27#entry-api-uo-setpausescriptondisconnectstatus) · [English](EN-UO-Commands-21#entry-api-uo-setpausescriptondisconnectstatus) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setpausescriptondisconnectstatus) · [Français](FR-UO-Commands-23#entry-api-uo-setpausescriptondisconnectstatus) · [Italiano](IT-UO-Commands-22#entry-api-uo-setpausescriptondisconnectstatus) · [Español](ES-UO-Commands-22#entry-api-uo-setpausescriptondisconnectstatus) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setpausescriptondisconnectstatus) · [日本語](JA-UO-Commands-25#entry-api-uo-setpausescriptondisconnectstatus) · [한국어](KO-UO-Commands-23#entry-api-uo-setpausescriptondisconnectstatus)

<a name="entry-api-uo-setpausescriptondisconnectstatus-uosetpausescriptondisconnectstatus"></a>
## UO.SetPauseScriptOnDisconnectStatus

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-setpausescriptondisconnectstatus-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetPauseScriptOnDisconnectStatus(object? value);
```

현재 C# 실행 소유자의 연결 해제 시 일시 중지 정책을 바꿉니다.

<a name="entry-api-uo-setpausescriptondisconnectstatus-매개변수"></a>
### 매개변수

- `value` - 0가 꺼집니다. 0이 아닌 모든 정수가 포함됩니다.

<a name="entry-api-uo-setpausescriptondisconnectstatus-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-setpausescriptondisconnectstatus-동작"></a>
### 동작


- UO.PauseScriptsOnDisconnect의 숫자 호환 별칭입니다. 0은 정책을 끄고 0이 아닌 정수는 이 실행에서 켭니다. GUI 환경 설정, 다른 실행의 기본값과 다른 소유자는 바꾸지 않습니다.
- 연결 해제 시 동작을 정하는 정책이며 수동 일시 중지·재개 명령이 아닙니다. 연결 상태와 현재 일시 중지 상태는 따로 확인하십시오.

<a name="entry-api-uo-setpausescriptondisconnectstatus-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setpausescriptondisconnectstatus-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetPauseScriptOnDisconnectStatus");
UO.SetPauseScriptOnDisconnectStatus(1);
```

<a name="entry-api-uo-setpausescriptondisconnectstatus-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 C# 실행 소유자의 연결 해제 시 일시 중지 정책을 바꿉니다.

```csharp
UO.SetPauseScriptOnDisconnectStatus(1);
```

<a name="entry-api-uo-setpausescriptondisconnectstatus-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- UO.PauseScriptsOnDisconnect의 숫자 호환 별칭입니다. 0은 정책을 끄고 0이 아닌 정수는 이 실행에서 켭니다. GUI 환경 설정, 다른 실행의 기본값과 다른 소유자는 바꾸지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetPauseScriptOnDisconnectStatus(0);
    return null;
}
```

<a name="entry-api-uo-setpausescriptondisconnectstatus-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 연결 해제 시 동작을 정하는 정책이며 수동 일시 중지·재개 명령이 아닙니다. 연결 상태와 현재 일시 중지 상태는 따로 확인하십시오.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.SetPauseScriptOnDisconnectStatus(mode);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setpausescriptondisconnectstatus-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setpausescriptondisconnectstatus-uosetpausescriptondisconnectstatusvalue--uosetpausescriptondisconnectstatusany"></a>
#### `UO.SetPauseScriptOnDisconnectStatus(value)` — `UO.SetPauseScriptOnDisconnectStatus(Any)`

**매개변수:** `value` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-5#helper-5934c6f6cf0a52f5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetPauseScriptOnDisconnectStatus`](KO-Runtime-Helpers-7#helper-7a9010838e65ce91): `bridge.SetPauseScriptOnDisconnectStatus(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setpausescriptondisconnectstatus": bridge.SetPauseScriptOnDisconnectStatus(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setrec"></a>

[Українська](UO-Commands-27#entry-api-uo-setrec) · [Русский](RU-UO-Commands-27#entry-api-uo-setrec) · [English](EN-UO-Commands-21#entry-api-uo-setrec) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setrec) · [Français](FR-UO-Commands-23#entry-api-uo-setrec) · [Italiano](IT-UO-Commands-22#entry-api-uo-setrec) · [Español](ES-UO-Commands-23#entry-api-uo-setrec) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setrec) · [日本語](JA-UO-Commands-25#entry-api-uo-setrec) · [한국어](KO-UO-Commands-23#entry-api-uo-setrec)

<a name="entry-api-uo-setrec-uosetrec"></a>
## UO.SetRec

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-setrec-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetRec();
```

다음 레거시 명령 UO의 기록을 준비합니다.

<a name="entry-api-uo-setrec-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-setrec-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-setrec-동작"></a>
### 동작

- ExecuteLegacyManualAlias 상태를 지웁니다. RecordedAction 및 recordNextLegacyAction=true로 설정합니다. SetRec/UseRec를 제외하고 동일한 레거시 디스패처에 대한 다음 호출에서는 명령을 실행하기 전에 이름과 인수를 직렬화한 다음 플래그를 지웁니다.
- 이것은 모든 마우스 동작, UO getter 또는 서버 이벤트를 기록하지 않습니다. 지원되는 레거시 디스패처에서 하나의 명령만 반복합니다. 이전 저장은 즉시 삭제됩니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.
- 항목은 int, double, string, recursive Array 및 void 인수 유형을 유지합니다. 다른 개체는 텍스트 ToString로 작성됩니다. 반복해도 라이브 개체/핸들이 복원되지 않습니다.
- RecordedAction는 프로필의 일반적인 상태이고, recordNextLegacyAction/replayingLegacyAction는 이 InjectionApiUO의 비공개 필드입니다. 이 인스턴스만 다음 레거시 호출을 녹음합니다. 다른 스크립트는 공유 쓰기를 지우거나 다시 실행할 수 있지만 해당 인스턴스의 쓰기 대기 플래그를 사용하지 않습니다.
- 엄격하게 인수 없이 SetRec()만 등록됩니다. RecordedAction은 즉시 지워지므로, 해당 인스턴스가 후속 레거시 작업을 작성하기 전에 stay()는 0를 반환합니다. 쓰기 대기를 활성화한다고 해서 저장된 작업이 생성되는 것은 아닙니다. stay()는 읽기만 하고 대기 플래그를 소비하지 않습니다.

<a name="entry-api-uo-setrec-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setrec-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetRec");
UO.SetRec();
```

<a name="entry-api-uo-setrec-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 다음 레거시 명령 UO의 기록을 준비합니다.

```csharp
UO.SetRec();
UO.Light(15);
```

<a name="entry-api-uo-setrec-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias 상태를 지웁니다. RecordedAction 및 recordNextLegacyAction=true로 설정합니다. SetRec/UseRec를 제외하고 동일한 레거시 디스패처에 대한 다음 호출에서는 명령을 실행하기 전에 이름과 인수를 직렬화한 다음 플래그를 지웁니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.UseRec();
    return null;
}
```

<a name="entry-api-uo-setrec-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이것은 모든 마우스 동작, UO getter 또는 서버 이벤트를 기록하지 않습니다. 지원되는 레거시 디스패처에서 하나의 명령만 반복합니다. 이전 저장은 즉시 삭제됩니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.SetRec();
        UO.TextPrint("This is not a legacy recording route");
        UO.Light(15);
        UO.UseRec();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setrec-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setrec-uosetrec--uosetrec"></a>
#### `UO.SetRec()` — `UO.SetRec()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-3#helper-3990a714d447d5bb).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setrec":

                    state.RecordedAction = string.Empty;

                    recordNextLegacyAction = true;

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setreceivingcontainer"></a>

[Українська](UO-Commands-27#entry-api-uo-setreceivingcontainer) · [Русский](RU-UO-Commands-28#entry-api-uo-setreceivingcontainer) · [English](EN-UO-Commands-21#entry-api-uo-setreceivingcontainer) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setreceivingcontainer) · [Français](FR-UO-Commands-23#entry-api-uo-setreceivingcontainer) · [Italiano](IT-UO-Commands-22#entry-api-uo-setreceivingcontainer) · [Español](ES-UO-Commands-23#entry-api-uo-setreceivingcontainer) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setreceivingcontainer) · [日本語](JA-UO-Commands-25#entry-api-uo-setreceivingcontainer) · [한국어](KO-UO-Commands-23#entry-api-uo-setreceivingcontainer)

<a name="entry-api-uo-setreceivingcontainer-uosetreceivingcontainer"></a>
## UO.SetReceivingContainer

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-setreceivingcontainer-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetReceivingContainer();
void UO.SetReceivingContainer(object? id);
```

향후 Grab에 대한 수신 컨테이너를 지정합니다.

<a name="entry-api-uo-setreceivingcontainer-매개변수"></a>
### 매개변수

- `id` - 선택사항 serial/별칭. "my"/"backpack" - 현재 배낭. 긍정 ID은 존재 확인 없이 유지됩니다. 0/negative/no 인수는 설정을 지웁니다.

<a name="entry-api-uo-setreceivingcontainer-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-setreceivingcontainer-동작"></a>
### 동작

- 특수한 my/backpack를 제외하고 문자열은 GetObject로 확인됩니다. Bridge.SetReceivingContainer는 State.ReceivingContainer를 할당합니다. 이 호출로는 항목이 전송되지 않습니다.
- 클리어 후 Grab는 명시적인 목적 없이 배낭을 사용합니다. 긍정적인 ID 자체만으로는 컨테이너가 로드되었거나 서버에 액세스할 수 있음을 확인하지 않습니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-setreceivingcontainer-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setreceivingcontainer-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetReceivingContainer");
UO.SetReceivingContainer();
```

<a name="entry-api-uo-setreceivingcontainer-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 향후 Grab에 대한 수신 컨테이너를 지정합니다.

```csharp
UO.SetReceivingContainer("backpack");
```

<a name="entry-api-uo-setreceivingcontainer-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 특수한 my/backpack를 제외하고 문자열은 GetObject로 확인됩니다. Bridge.SetReceivingContainer는 State.ReceivingContainer를 할당합니다. 이 호출로는 항목이 전송되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetReceivingContainer();
    return null;
}
```

<a name="entry-api-uo-setreceivingcontainer-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 클리어 후 Grab는 명시적인 목적 없이 배낭을 사용합니다. 긍정적인 ID 자체만으로는 컨테이너가 로드되었거나 서버에 액세스할 수 있음을 확인하지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var bag = UO.GetSerial("lastcontainer");
        if (Truth(UO.IsContainer(bag)))
        {
            UO.SetReceivingContainer(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setreceivingcontainer-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setreceivingcontainer-uosetreceivingcontainer--uosetreceivingcontainer"></a>
#### `UO.SetReceivingContainer()` — `UO.SetReceivingContainer()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](KO-Runtime-Helpers-8#helper-89796c5f99edc758).
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](KO-Runtime-Helpers-6#helper-6e1579df57826268): `UnsetReceivingContainer()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer() => UnsetReceivingContainer();
```

<a name="entry-api-uo-setreceivingcontainer-uosetreceivingcontainerid--uosetreceivingcontainerinteger"></a>
#### `UO.SetReceivingContainer(id)` — `UO.SetReceivingContainer(Integer)`

**매개변수:** `id` (Integer/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](KO-Runtime-Helpers-3#helper-3d8a5f52e74cacb2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnsetReceivingContainer`](KO-Runtime-Helpers-7#helper-77f7bed12f84aed1): `bridge.UnsetReceivingContainer()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReceivingContainer`](KO-Runtime-Helpers-D#helper-dea455047ce3c896): `bridge.SetReceivingContainer(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer(int id)

        {

            if (id <= 0)

                bridge.UnsetReceivingContainer();

            else

                bridge.SetReceivingContainer(id);

        }
```

<a name="entry-api-uo-setreceivingcontainer-uosetreceivingcontainerid--uosetreceivingcontainerstring"></a>
#### `UO.SetReceivingContainer(id)` — `UO.SetReceivingContainer(String)`

**매개변수:** `id` (Integer/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](KO-Runtime-Helpers-9#helper-9e425a6d23b4daea).
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](KO-Runtime-Helpers-3#helper-3d8a5f52e74cacb2): `SetReceivingContainer(bridge.Backpack)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](KO-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer(string id)

        {

            string name = (id ?? string.Empty).Trim();

            if (name.Equals("my", StringComparison.OrdinalIgnoreCase)

                || name.Equals("backpack", StringComparison.OrdinalIgnoreCase))

            {

                SetReceivingContainer(bridge.Backpack);

                return;

            }

            SetReceivingContainer(GetObject(id));

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setrunmounttimer"></a>

<a name="entry-api-uo-setrunmounttimer-uosetrunmounttimer"></a>
## UO.SetRunMountTimer

[Українська](UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setrunmounttimer)

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-c-시그니처"></a>
<a name="entry-api-uo-setrunmounttimer-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetRunMountTimer(object? value);
```

말을 타고 달리는 걸음 간격을 설정합니다. 의도적으로 속도를 줄이거나 표준 속도로 돌아갈 때 사용합니다. 이 명령을 사용하면 표준 템포 이상으로 이동 속도를 높일 수 없습니다.

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-매개변수"></a>
<a name="entry-api-uo-setrunmounttimer-매개변수"></a>
### 매개변수

- `value` — 필수 정수 밀리초입니다. 범위 100..2000; 0 및 음수 값을 포함한 작은 값은 100로 올라가고, 큰 값은 2000로 감소합니다.

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-반환값"></a>
<a name="entry-api-uo-setrunmounttimer-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 적용된 간격을 읽으려면 UO.GetRunMountTimer()를 사용하세요. 이는 서버에서 단계를 확인하는 것이 아닙니다.

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-동작"></a>
<a name="entry-api-uo-setrunmounttimer-동작"></a>
### 동작

- 설정은 라이딩 모드에 적용됩니다. 표준 및 최소 허용 값은 100 ms입니다. 상한은 2000ms입니다. 다른 세 가지 모드에는 별도의 설정이 있습니다.
- 이는 핑, FPS, 경로 찾기 시간 초과 또는 측정된 서버 단계 지속 시간이 아닌 캐릭터의 로컬 이동 간격입니다. 숫자를 늘리면 움직임이 느려집니다. 표준 간격 아래로 줄이면 패킷 전송 속도가 빨라지지 않습니다.
- 팀 자체는 움직이지 않고, 탈것을 장착하지 않으며, 걷기/달리기 모드를 변경하지 않습니다. 운전 중에 모드가 선택됩니다. 서버에서 지정한 속도 모드와 비행도 클라이언트에서 고려됩니다.
- 설정은 이 클라이언트의 이동에 대한 일반적인 것입니다. 수동 제어, 지도 경로 및 기타 스크립트에서 사용할 수 있습니다. 일시적으로 변경하여 이전 값을 유지하고 작업 후 복원합니다. 여러 절차에서 동시에 하나의 모드를 변경하지 마십시오.
- 회전 및 이탈 단계는 일반적인 동작과 다릅니다. 서버 확인, 통신 지연 및 장애로 인해 실제 시간이 늘어날 수 있습니다. 클라이언트는 누락된 프레임을 따라잡기 위해 일련의 가속화된 단계를 보내지 않습니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-독립-실행-c-스크립트"></a>
<a name="entry-api-uo-setrunmounttimer-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-간단한-예제"></a>
<a name="entry-api-uo-setrunmounttimer-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetRunMountTimer");
UO.SetRunMountTimer(100);
```

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-1-표준-템포-복원---직접-스크립트"></a>
<a name="entry-api-uo-setrunmounttimer-1-표준-템포-복원---직접-스크립트"></a>
#### 1. 표준 템포 복원 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값=100 — 밀리초. 호출은 후속 이동을 설정하지만 경로를 시작하지는 않습니다.

```csharp
UO.SetRunMountTimer(100);
```

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-2-하나의-모션-요청을-일시적으로-느리게---스크립트-기능"></a>
<a name="entry-api-uo-setrunmounttimer-2-하나의-모션-요청을-일시적으로-느리게---스크립트-기능"></a>
#### 2. 하나의 모션 요청을 일시적으로 느리게 - 스크립트 기능

**매개변수와 실행 흐름:**

- 값=200은 표준 간격에 100ms를 추가합니다. 변경 사항은 승마에만 적용됩니다. 예를 들어 자유 방향을 선택합니다.
- UO.Step은 Direction=2 및 Running=true을 얻습니다. 코드 7는 회전만을 의미할 수 있습니다. 다른 코드는 true/false가 아닙니다. `finally` 정상 종료 또는 오류 처리 시 이전 설정을 복원합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetRunMountTimer();
    try
    {
        UO.SetRunMountTimer(200);
        var stepResult = UO.Step(2, true);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetRunMountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-3-너무-낮은-값에-대한-보호-확인---스크립트-클래스"></a>
<a name="entry-api-uo-setrunmounttimer-3-너무-낮은-값에-대한-보호-확인---스크립트-클래스"></a>
#### 3. 너무 낮은 값에 대한 보호 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 적용된 값=1 이후는 100과 같습니다. 이 예에서는 문자를 이동하지 않고 원래 간격을 복원합니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var previous = UO.GetRunMountTimer();
        try
        {
            UO.SetRunMountTimer(1);
            var applied = UO.GetRunMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetRunMountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-명령-구현"></a>
<a name="entry-api-uo-setrunmounttimer-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-uosetrunmounttimervalue--uosetrunmounttimerany"></a>
<a name="entry-api-uo-setrunmounttimer-uosetrunmounttimervalue--uosetrunmounttimerany"></a>
#### `UO.SetRunMountTimer(value)` — `UO.SetRunMountTimer(Any)`

**매개변수:** `value` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#helper-9c3305da89b5f235).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](KO-Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 100)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](KO-Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setrunmounttimer":

                    state.RunMountTimer = ClampMoveTimer(Arg(0), 100);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-setrunmounttimer-uo-setrununmounttimer"></a>


<a name="entry-api-uo-setrununmounttimer"></a>

<a name="entry-api-uo-setrununmounttimer-uosetrununmounttimer"></a>
## UO.SetRunUnmountTimer

[Українська](UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setrununmounttimer)

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-c-시그니처"></a>
<a name="entry-api-uo-setrununmounttimer-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetRunUnmountTimer(object? value);
```

걷는 보폭 간격을 설정합니다. 의도적으로 속도를 줄이거나 표준 속도로 돌아갈 때 사용합니다. 이 명령을 사용하면 표준 템포 이상으로 이동 속도를 높일 수 없습니다.

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-매개변수"></a>
<a name="entry-api-uo-setrununmounttimer-매개변수"></a>
### 매개변수

- `value` — 필수 정수 밀리초입니다. 범위 200..2000; 0 및 음수 값을 포함한 작은 값은 200로 올라가고, 큰 값은 2000로 감소합니다.

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-반환값"></a>
<a name="entry-api-uo-setrununmounttimer-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 적용된 간격을 읽으려면 UO.GetRunUnmountTimer()를 사용하세요. 이는 서버에서 단계를 확인하는 것이 아닙니다.

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-동작"></a>
<a name="entry-api-uo-setrununmounttimer-동작"></a>
### 동작

- 설정은 걷기 모드에 적용됩니다. 표준 및 최소 허용 값은 200 ms입니다. 상한은 2000ms입니다. 다른 세 가지 모드에는 별도의 설정이 있습니다.
- 이는 핑, FPS, 경로 찾기 시간 초과 또는 측정된 서버 단계 지속 시간이 아닌 캐릭터의 로컬 이동 간격입니다. 숫자를 늘리면 움직임이 느려집니다. 표준 간격 아래로 줄이면 패킷 전송 속도가 빨라지지 않습니다.
- 팀 자체는 움직이지 않고, 탈것을 장착하지 않으며, 걷기/달리기 모드를 변경하지 않습니다. 운전 중에 모드가 선택됩니다. 서버에서 지정한 속도 모드와 비행도 클라이언트에서 고려됩니다.
- 설정은 이 클라이언트의 이동에 대한 일반적인 것입니다. 수동 제어, 지도 경로 및 기타 스크립트에서 사용할 수 있습니다. 일시적으로 변경하여 이전 값을 유지하고 작업 후 복원합니다. 여러 절차에서 동시에 하나의 모드를 변경하지 마십시오.
- 회전 및 이탈 단계는 일반적인 동작과 다릅니다. 서버 확인, 통신 지연 및 장애로 인해 실제 시간이 늘어날 수 있습니다. 클라이언트는 누락된 프레임을 따라잡기 위해 일련의 가속화된 단계를 보내지 않습니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-독립-실행-c-스크립트"></a>
<a name="entry-api-uo-setrununmounttimer-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-간단한-예제"></a>
<a name="entry-api-uo-setrununmounttimer-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetRunUnmountTimer");
UO.SetRunUnmountTimer(200);
```

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-1-표준-템포-복원---직접-스크립트"></a>
<a name="entry-api-uo-setrununmounttimer-1-표준-템포-복원---직접-스크립트"></a>
#### 1. 표준 템포 복원 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값=200 — 밀리초. 호출은 후속 이동을 설정하지만 경로를 시작하지는 않습니다.

```csharp
UO.SetRunUnmountTimer(200);
```

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-2-하나의-모션-요청을-일시적으로-느리게---스크립트-기능"></a>
<a name="entry-api-uo-setrununmounttimer-2-하나의-모션-요청을-일시적으로-느리게---스크립트-기능"></a>
#### 2. 하나의 모션 요청을 일시적으로 느리게 - 스크립트 기능

**매개변수와 실행 흐름:**

- 값=300은 표준 간격에 100ms를 추가합니다. 변경 사항은 도보로 달리는 경우에만 적용됩니다. 예를 들어 자유 방향을 선택합니다.
- UO.Step은 Direction=2 및 Running=true을 얻습니다. 코드 7는 회전만을 의미할 수 있습니다. 다른 코드는 true/false가 아닙니다. `finally` 정상 종료 또는 오류 처리 시 이전 설정을 복원합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetRunUnMountTimer();
    try
    {
        UO.SetRunUnmountTimer(300);
        var stepResult = UO.Step(2, true);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetRunUnmountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-3-너무-낮은-값에-대한-보호-확인---스크립트-클래스"></a>
<a name="entry-api-uo-setrununmounttimer-3-너무-낮은-값에-대한-보호-확인---스크립트-클래스"></a>
#### 3. 너무 낮은 값에 대한 보호 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 적용된 값=1 이후는 200과 같습니다. 이 예에서는 문자를 이동하지 않고 원래 간격을 복원합니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var previous = UO.GetRunUnMountTimer();
        try
        {
            UO.SetRunUnmountTimer(1);
            var applied = UO.GetRunUnMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetRunUnmountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-명령-구현"></a>
<a name="entry-api-uo-setrununmounttimer-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-uosetrununmounttimervalue--uosetrununmounttimerany"></a>
<a name="entry-api-uo-setrununmounttimer-uosetrununmounttimervalue--uosetrununmounttimerany"></a>
#### `UO.SetRunUnmountTimer(value)` — `UO.SetRunUnmountTimer(Any)`

**매개변수:** `value` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-f7bbd8d82fe16e41).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](KO-Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 200)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](KO-Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setrununmounttimer":

                    state.RunUnmountTimer = ClampMoveTimer(Arg(0), 200);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-setrununmounttimer-uo-setwalkmounttimer"></a>


<a name="entry-api-uo-setscriptname"></a>

[Українська](UO-Commands-28#entry-api-uo-setscriptname) · [Русский](RU-UO-Commands-28#entry-api-uo-setscriptname) · [English](EN-UO-Commands-21#entry-api-uo-setscriptname) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setscriptname) · [Français](FR-UO-Commands-23#entry-api-uo-setscriptname) · [Italiano](IT-UO-Commands-23#entry-api-uo-setscriptname) · [Español](ES-UO-Commands-23#entry-api-uo-setscriptname) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-setscriptname) · [日本語](JA-UO-Commands-25#entry-api-uo-setscriptname) · [한국어](KO-UO-Commands-23#entry-api-uo-setscriptname)

<a name="entry-api-uo-setscriptname-uosetscriptname"></a>
## UO.SetScriptName

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-setscriptname-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetScriptName(object? scriptIndex, object? value);
```

하나의 활성 실행의 표시 이름을 변경합니다. 목록과 GetScriptName를 통해 실행 중인 작업을 구별하는 데 도움이 됩니다.

<a name="entry-api-uo-setscriptname-매개변수"></a>
### 매개변수

- `scriptIndex` - 필수 ScriptIndex - 현재 실행 인덱스: 0는 첫 번째를 의미하고 그 다음은 1, 2... GetScriptsList를 통해 가져옵니다. 파일 이름인 serial도 아니고 StartScript의 결과도 아닙니다. 음수/누락 색인은 아무 것도 변경하지 않습니다.
- `value` - 필수 값 - 문자열로 변환된 새 이름입니다. 공백이 허용됩니다. 빈 문자열도 허용됩니다. 이는 현재 실행의 서명이며 소스에 있는 파일이나 프로시저의 새 이름이 아닙니다.

<a name="entry-api-uo-setscriptname-반환값"></a>
### 반환값

void - 반환 값이 없습니다. 호출을 true/1와 비교하지 마세요. GetScriptState를 별도로 읽어서 상태를 확인하세요. 이러한 판독 결과는 0(시작 없음), 1(실행 중), 2(일시 중지)입니다.

<a name="entry-api-uo-setscriptname-동작"></a>
### 동작

- 현재 세션 실행에서만 작동합니다. 실행되지 않은 열린 탭은 활성 실행이 아닙니다. 중지해도 원본 파일이 삭제되거나 서버 연결이 끊어지지는 않습니다.
- 인덱스는 동적입니다. 다른 실행이 완료된 후 위치가 이동할 수 있습니다. 다중 API 호출은 원자적 작업이 아닙니다. 예제는 목록에 대한 병렬 변경이 없도록 설계되었습니다. 작업 전에 원하는 실행을 다시 찾고 UO.Wait를 통해 인덱스를 저장하지 마십시오.

<a name="entry-api-uo-setscriptname-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-setscriptname-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

```csharp
for (int index = 0; index < UO.GetScriptsCount(); index++)
    if (UO.GetScriptName(index) == "Worker")
    { UO.SetScriptName(index, "Worker renamed"); break; }
```

<a name="entry-api-uo-setscriptname-1-작업에-명확한-이름을-지정하세요---직접-스크립트"></a>
#### 1. 작업에 명확한 이름을 지정하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- MineOre는 활성 실행에서 검색되며 채굴은 새로운 서명입니다. 따옴표 안의 이름은 사용자가 만든 이름이며 교체할 수 있습니다.
- 인덱스는 동적입니다. 다른 실행이 완료된 후 위치가 이동할 수 있습니다. 다중 API 호출은 원자적 작업이 아닙니다. 예제는 목록에 대한 병렬 변경이 없도록 설계되었습니다. 작업 전에 원하는 실행을 다시 찾고 UO.Wait를 통해 인덱스를 저장하지 마십시오.

```csharp
var index = FindNamedRun("MineOre");
if (Truth(index >= 0))
{
    UO.SetScriptName(index, "Mining");
}

dynamic FindNamedRun(dynamic wanted)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptName(index) == wanted))
        {
            return index;
        }
    }
    return -1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setscriptname-2-다른-파일의-작업-구별---스크립트-기능"></a>
#### 2. 다른 파일의 작업 구별 - 스크립트 기능

**매개변수와 실행 흐름:**

- wantedPath를 절대 경로로 바꾸세요. 이 파일의 첫 번째 활성 실행 서명은 변경되지만 디스크의 파일은 동일한 위치에 유지됩니다.
- 인덱스는 동적입니다. 다른 실행이 완료된 후 위치가 이동할 수 있습니다. 다중 API 호출은 원자적 작업이 아닙니다. 예제는 목록에 대한 병렬 변경이 없도록 설계되었습니다. 작업 전에 원하는 실행을 다시 찾고 UO.Wait를 통해 인덱스를 저장하지 마십시오.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var wantedPath = "D:/Game/AutoLoad/Scripts/Worker.csx";
    var index = FindFileRun(wantedPath);
    if (Truth(index >= 0))
    {
        UO.SetScriptName(index, "Worker A");
    }

    return null;
}

dynamic FindFileRun(dynamic wantedPath)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(Convert.ToString(ReplaceText(UO.GetScriptPath(index), Chr(92), "/")) == Convert.ToString(ReplaceText(wantedPath, Chr(92), "/"))))
        {
            return index;
        }
    }

    return -1;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReplaceText(object? value, object? oldValue, object? newValue) => (Convert.ToString(value) ?? "").Replace(Convert.ToString(oldValue) ?? "", Convert.ToString(newValue) ?? "");
```

<a name="entry-api-uo-setscriptname-3-서명에-상태-추가---스크립트-클래스"></a>
#### 3. 서명에 상태 추가 - 스크립트 클래스

**매개변수와 실행 흐름:**

- GetScriptState = 2 이름에 일시 중지된 텍스트를 추가합니다. 이는 일회성 서명입니다. 계속한 후에 자동으로 업데이트되지 않으며 일시 중지 자체를 제어하지 않습니다.
- 인덱스는 동적입니다. 다른 실행이 완료된 후 위치가 이동할 수 있습니다. 다중 API 호출은 원자적 작업이 아닙니다. 예제는 목록에 대한 병렬 변경이 없도록 설계되었습니다. 작업 전에 원하는 실행을 다시 찾고 UO.Wait를 통해 인덱스를 저장하지 마십시오.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var index = FindNamedRun("Mining");
        if (Truth(index >= 0))
        {
            var newName = "Mining";
            if (Truth(UO.GetScriptState(index) == 2))
            {
                newName = "Mining (paused)";
            }

            UO.SetScriptName(index, newName);
        }

        return null;
    }

    dynamic FindNamedRun(dynamic wanted)
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            if (Truth(UO.GetScriptName(index) == wanted))
            {
                return index;
            }
        }

        return -1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setscriptname-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-setscriptname-uosetscriptnamescriptindex-value--uosetscriptnameanyany"></a>
#### `UO.SetScriptName(scriptIndex, value)` — `UO.SetScriptName(Any,Any)`

**매개변수:** `scriptIndex` (Any), `value` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#helper-9a2b91d921b5e9eb).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetScriptName`](KO-Runtime-Helpers-1#helper-1c5a38d2cc7b62ef): `bridge.SetScriptName(Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setscriptname": bridge.SetScriptName(Arg(0), Text(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


