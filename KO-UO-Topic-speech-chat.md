[Українська](UO-Topic-speech-chat) · [Русский](RU-UO-Topic-speech-chat) · [English](EN-UO-Topic-speech-chat) · [Deutsch](DE-UO-Topic-speech-chat) · [Français](FR-UO-Topic-speech-chat) · [Italiano](IT-UO-Topic-speech-chat) · [Español](ES-UO-Topic-speech-chat) · [繁體中文](ZH-TW-UO-Topic-speech-chat) · [日本語](JA-UO-Topic-speech-chat) · [한국어](KO-UO-Topic-speech-chat)

# 음성 및 채팅

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

캐릭터 음성, 감정, 채팅 채널 및 필터. 클라이언트의 로컬 메시지 인쇄는 클라이언트 UI에 있습니다.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| Say | [UO.Say](KO-UO-Topic-speech-chat#uo-say) |
| SayU | [UO.SayU](KO-UO-Topic-speech-chat#uo-sayu) |
| UOSay | [UO.UOSay](KO-UO-Topic-speech-chat#uo-uosay) |
| Emote | [UO.EmoteAction](KO-UO-Topic-speech-chat#uo-emoteaction) · [UO.Bow](KO-UO-Topic-speech-chat#uo-bow) · [UO.Salute](KO-UO-Topic-speech-chat#uo-salute) |
| Speech Filters | [UO.FilterSpeech](KO-UO-Topic-speech-chat#uo-filterspeech) |
| Global Chat | [UO.GlobalChatSendMsg](KO-UO-Topic-speech-chat#uo-globalchatsendmsg) · [UO.GlobalChatActiveChannel](KO-UO-Topic-speech-chat#uo-globalchatactivechannel) |
| Channels | [UO.GlobalChatChannelsList](KO-UO-Topic-speech-chat#uo-globalchatchannelslist) · [UO.GlobalChatJoinChannel](KO-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [UO.GlobalChatLeaveChannel](KO-UO-Topic-speech-chat#uo-globalchatleavechannel) |
| Ignore Users | [UO.AddChatUserIgnore](KO-UO-Topic-speech-chat#uo-addchatuserignore) · [UO.ClearChatUserIgnore](KO-UO-Topic-speech-chat#uo-clearchatuserignore) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 연설

[UO.Say](KO-UO-Topic-speech-chat#uo-say) · [UO.SayU](KO-UO-Topic-speech-chat#uo-sayu) · [UO.UOSay](KO-UO-Topic-speech-chat#uo-uosay) · [UO.UOSayColor](KO-UO-Topic-speech-chat#uo-uosaycolor) · [UO.Msg](KO-UO-Topic-speech-chat#uo-msg) · [UO.UOAMessage](KO-UO-Topic-speech-chat#uo-uoamessage) · [UO.FixTalk](KO-UO-Topic-speech-chat#uo-fixtalk)

### 감정 표현

[UO.Bow](KO-UO-Topic-speech-chat#uo-bow) · [UO.Salute](KO-UO-Topic-speech-chat#uo-salute) · [UO.EmoteAction](KO-UO-Topic-speech-chat#uo-emoteaction)

### 필터/채널

[UO.FilterSpeech](KO-UO-Topic-speech-chat#uo-filterspeech) · [UO.AddChatUserIgnore](KO-UO-Topic-speech-chat#uo-addchatuserignore) · [UO.ClearChatUserIgnore](KO-UO-Topic-speech-chat#uo-clearchatuserignore) · [UO.GlobalChatActiveChannel](KO-UO-Topic-speech-chat#uo-globalchatactivechannel) · [UO.GlobalChatChannelsList](KO-UO-Topic-speech-chat#uo-globalchatchannelslist) · [UO.GlobalChatJoinChannel](KO-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [UO.GlobalChatLeaveChannel](KO-UO-Topic-speech-chat#uo-globalchatleavechannel) · [UO.GlobalChatSendMsg](KO-UO-Topic-speech-chat#uo-globalchatsendmsg)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.Say

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-speech-chat#uo-say)

```csharp
if (Truth(UO.Connected()))
{
    UO.Say("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GlobalChatSendMsg

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-speech-chat#uo-globalchatsendmsg)

```csharp
UO.GlobalChatSendMsg("Hello");
```

## 전체 명령 참조

---

<a name="uo-addchatuserignore"></a>
## UO.AddChatUserIgnore

[Українська](UO-Topic-speech-chat#uo-addchatuserignore) · [Русский](RU-UO-Topic-speech-chat#uo-addchatuserignore) · [English](EN-UO-Topic-speech-chat#uo-addchatuserignore) · [Deutsch](DE-UO-Topic-speech-chat#uo-addchatuserignore) · [Français](FR-UO-Topic-speech-chat#uo-addchatuserignore) · [Italiano](IT-UO-Topic-speech-chat#uo-addchatuserignore) · [Español](ES-UO-Topic-speech-chat#uo-addchatuserignore) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-addchatuserignore) · [日本語](JA-UO-Topic-speech-chat#uo-addchatuserignore) · [한국어](KO-UO-Topic-speech-chat#uo-addchatuserignore)

<a name="uo-addchatuserignore-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.AddChatUserIgnore(object? userName);
```

로컬 로그 메시지 필터링 목록에 보낸 사람의 이름을 추가합니다. 필터는 이 클라이언트에서 작동하며 서버에 요청을 보내지 않습니다.

<a name="uo-addchatuserignore-매개변수"></a>
### 매개변수

- `userName`는 로그 보낸 사람의 이름입니다. 비어 있거나 공백이 포함된 값은 무시됩니다. 가장자리 공간이 제거됩니다.

<a name="uo-addchatuserignore-반환값"></a>
### 반환값

`void`. 이 명령은 성공적인 추가를 반환하지 않습니다.

<a name="uo-addchatuserignore-동작"></a>
### 동작

- 보낸 사람 이름 비교에서는 대소문자를 구분하지 않습니다. 일치하는 이름의 메시지는 로컬 로그 필터에 의해 숨겨집니다. 이는 서버의 플레이어를 차단하는 것이 아닙니다. `UO.ClearChatUserIgnore()` 전체 로컬 이름 목록을 지웁니다. 필터를 지워도 이미 표시에서 제외된 기록은 복원되지 않습니다.

<a name="uo-addchatuserignore-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-addchatuserignore-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.AddChatUserIgnore");
UO.AddChatUserIgnore("ExampleVendor");
```

<a name="uo-addchatuserignore-1-현재-테넌트에서-이-이름으로-새-로그-항목을-숨깁니다---직접-스크립트"></a>
#### 1. 현재 테넌트에서 이 이름으로 새 로그 항목을 숨깁니다. - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 테넌트에서 이 이름으로 새 로그 항목을 숨깁니다.

```csharp
UO.AddChatUserIgnore("ExampleVendor");
```

<a name="uo-addchatuserignore-2-문자열-변수를-통해-이름을-전달합니다---스크립트-기능"></a>
#### 2. 문자열 변수를 통해 이름을 전달합니다. - 스크립트 기능

**매개변수와 실행 흐름:**

- 문자열 변수를 통해 이름을 전달합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var sender = "ExampleVendor";
    UO.AddChatUserIgnore(sender);
    return null;
}
```

<a name="uo-addchatuserignore-3-로컬-필터에-두-개의-이름을-추가합니다-호출은-서버에서-이를-차단하지-않습니다---스크립트-클래스"></a>
#### 3. 로컬 필터에 두 개의 이름을 추가합니다. 호출은 서버에서 이를 차단하지 않습니다. - 스크립트 클래스

**매개변수와 실행 흐름:**

- 로컬 필터에 두 개의 이름을 추가합니다. 호출은 서버에서 이를 차단하지 않습니다.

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
        UO.AddChatUserIgnore("ExampleVendor");
        UO.AddChatUserIgnore("ExamplePlayer");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-addchatuserignore-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-addchatuserignore-uoaddchatuserignoreusername--uoaddchatuserignoreany"></a>
#### `UO.AddChatUserIgnore(userName)` — `UO.AddChatUserIgnore(Any)`

**매개변수:** `userName` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-0#helper-09563d39850bb9de).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddChatUserIgnore`](KO-Runtime-Helpers-6#helper-6aed3108867cf0c8): `bridge.AddChatUserIgnore(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "addchatuserignore": bridge.AddChatUserIgnore(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-bow"></a>
## UO.Bow

[Українська](UO-Topic-speech-chat#uo-bow) · [Русский](RU-UO-Topic-speech-chat#uo-bow) · [English](EN-UO-Topic-speech-chat#uo-bow) · [Deutsch](DE-UO-Topic-speech-chat#uo-bow) · [Français](FR-UO-Topic-speech-chat#uo-bow) · [Italiano](IT-UO-Topic-speech-chat#uo-bow) · [Español](ES-UO-Topic-speech-chat#uo-bow) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-bow) · [日本語](JA-UO-Topic-speech-chat#uo-bow) · [한국어](KO-UO-Topic-speech-chat#uo-bow)

<a name="uo-bow-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Bow();
```

GameActions.EmoteAction을 통해 활 캐릭터의 동작을 보냅니다.

<a name="uo-bow-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-bow-반환값"></a>
### 반환값

void - 반환 값이 없습니다.

<a name="uo-bow-동작"></a>
### 동작

- 캐릭터의 애니메이션/액션입니다. 이 명령은 서버 확인을 반환하지 않으며 애니메이션이 완료될 때까지 기다리지 않습니다.

<a name="uo-bow-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-bow-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Bow");
UO.Bow();
```

<a name="uo-bow-1-활---직접-스크립트"></a>
#### 1. 활 - 직접 스크립트

**매개변수와 실행 흐름:**

- 활 하나를 보내십시오.

```csharp
UO.Bow();
```

<a name="uo-bow-2-연결-시-인사---스크립트-기능"></a>
#### 2. 연결 시 인사 - 스크립트 기능

**매개변수와 실행 흐름:**

- 작업을 보내기 전에 연결을 확인하세요.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.Bow();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-bow-3-안녕하세요-절차---스크립트-클래스"></a>
#### 3. 안녕하세요 절차 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 완전히 선언된 프로시저는 동일한 작업을 전달합니다.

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
        Greet();
        return null;
    }

    void Greet()
    {
        UO.Bow();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-bow-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-bow-uobow--uobow"></a>
#### `UO.Bow()` — `UO.Bow()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-B#helper-b5c49ece93be294e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Bow`](KO-Runtime-Helpers-7#helper-7e1c42317e683b25): `bridge.Bow()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "bow": bridge.Bow(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearchatuserignore"></a>
## UO.ClearChatUserIgnore

[Українська](UO-Topic-speech-chat#uo-clearchatuserignore) · [Русский](RU-UO-Topic-speech-chat#uo-clearchatuserignore) · [English](EN-UO-Topic-speech-chat#uo-clearchatuserignore) · [Deutsch](DE-UO-Topic-speech-chat#uo-clearchatuserignore) · [Français](FR-UO-Topic-speech-chat#uo-clearchatuserignore) · [Italiano](IT-UO-Topic-speech-chat#uo-clearchatuserignore) · [Español](ES-UO-Topic-speech-chat#uo-clearchatuserignore) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-clearchatuserignore) · [日本語](JA-UO-Topic-speech-chat#uo-clearchatuserignore) · [한국어](KO-UO-Topic-speech-chat#uo-clearchatuserignore)

<a name="uo-clearchatuserignore-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.ClearChatUserIgnore();
```

대소문자를 구분하지 않는 모든 보낸 사람 이름 필터 JournalManager를 제거합니다.

<a name="uo-clearchatuserignore-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-clearchatuserignore-반환값"></a>
### 반환값

void - 반환 값이 없습니다.

<a name="uo-clearchatuserignore-동작"></a>
### 동작

- 필터를 제거해도 기록 항목이 삭제되거나 AddJournalIgnore 텍스트 필터가 취소되지 않습니다.

<a name="uo-clearchatuserignore-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-clearchatuserignore-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.ClearChatUserIgnore");
UO.ClearChatUserIgnore();
```

<a name="uo-clearchatuserignore-1-상태-지우기---직접-스크립트"></a>
#### 1. 상태 지우기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 대소문자를 구분하지 않는 모든 보낸 사람 이름 필터 JournalManager를 제거합니다.

```csharp
UO.ClearChatUserIgnore();
```

<a name="uo-clearchatuserignore-2-설정-후-지우기---스크립트-기능"></a>
#### 2. 설정 후 지우기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 공급업체를 대신하여 메시지 표시를 다시 활성화합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddChatUserIgnore("Vendor");
    UO.ClearChatUserIgnore();
    return null;
}
```

<a name="uo-clearchatuserignore-3-재제거---스크립트-클래스"></a>
#### 3. 재제거 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.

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
        UO.ClearChatUserIgnore();
        UO.ClearChatUserIgnore();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearchatuserignore-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-clearchatuserignore-uoclearchatuserignore--uoclearchatuserignore"></a>
#### `UO.ClearChatUserIgnore()` — `UO.ClearChatUserIgnore()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-5#helper-55c3395fc29a09fc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearChatUserIgnore`](KO-Runtime-Helpers-D#helper-df67821e71bcc138): `bridge.ClearChatUserIgnore()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "clearchatuserignore": bridge.ClearChatUserIgnore(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-emoteaction"></a>
## UO.EmoteAction

[Українська](UO-Topic-speech-chat#uo-emoteaction) · [Русский](RU-UO-Topic-speech-chat#uo-emoteaction) · [English](EN-UO-Topic-speech-chat#uo-emoteaction) · [Deutsch](DE-UO-Topic-speech-chat#uo-emoteaction) · [Français](FR-UO-Topic-speech-chat#uo-emoteaction) · [Italiano](IT-UO-Topic-speech-chat#uo-emoteaction) · [Español](ES-UO-Topic-speech-chat#uo-emoteaction) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-emoteaction) · [日本語](JA-UO-Topic-speech-chat#uo-emoteaction) · [한국어](KO-UO-Topic-speech-chat#uo-emoteaction)

<a name="uo-emoteaction-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.EmoteAction(object? action);
```

캐릭터 액션/애니메이션 문자열 이름을 GameActions.EmoteAction로 보냅니다.

<a name="uo-emoteaction-매개변수"></a>
### 매개변수

- `action` — 인사나 경례와 같은 동작 이름. string로 변환되었습니다. 동작 인식은 GameActions에 의해 수행됩니다.

<a name="uo-emoteaction-반환값"></a>
### 반환값

void - 반환 값이 없습니다.

<a name="uo-emoteaction-동작"></a>
### 동작

- 이것은 잡지에 문구를 인쇄하는 것이 아니라 캐릭터 액션입니다. 이 명령은 서버 확인을 반환하지 않으며 애니메이션을 기다리지 않습니다.

<a name="uo-emoteaction-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-emoteaction-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.EmoteAction");
UO.EmoteAction("bow");
```

<a name="uo-emoteaction-1-활---직접-스크립트"></a>
#### 1. 활 - 직접 스크립트

**매개변수와 실행 흐름:**

- 액션 이름은 활입니다.

```csharp
UO.EmoteAction("bow");
```

<a name="uo-emoteaction-2-환영합니다--스크립트-기능"></a>
#### 2. 환영합니다 — 스크립트 기능

**매개변수와 실행 흐름:**

- 작업 이름 경례가 전달되었습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.EmoteAction("salute");
    return null;
}
```

<a name="uo-emoteaction-3-변수의-이름---스크립트-클래스"></a>
#### 3. 변수의 이름 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 작업 문자열은 개체 대상을 할당하지 않고 전달됩니다.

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
        var action = "bow";
        UO.EmoteAction(action);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-emoteaction-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-emoteaction-uoemoteactionaction--uoemoteactionany"></a>
#### `UO.EmoteAction(action)` — `UO.EmoteAction(Any)`

**매개변수:** `action` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-B#helper-b444e90bbe174b77).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EmoteAction`](KO-Runtime-Helpers-5#helper-51064afdc3c824fd): `bridge.EmoteAction(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "emoteaction": bridge.EmoteAction(Text(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-filterspeech"></a>
## UO.FilterSpeech

[Українська](UO-Topic-speech-chat#uo-filterspeech) · [Русский](RU-UO-Topic-speech-chat#uo-filterspeech) · [English](EN-UO-Topic-speech-chat#uo-filterspeech) · [Deutsch](DE-UO-Topic-speech-chat#uo-filterspeech) · [Français](FR-UO-Topic-speech-chat#uo-filterspeech) · [Italiano](IT-UO-Topic-speech-chat#uo-filterspeech) · [Español](ES-UO-Topic-speech-chat#uo-filterspeech) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-filterspeech) · [日本語](JA-UO-Topic-speech-chat#uo-filterspeech) · [한국어](KO-UO-Topic-speech-chat#uo-filterspeech)

<a name="uo-filterspeech-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.FilterSpeech();
void UO.FilterSpeech(object? enabled);
```

클라이언트 음성 필터를 활성화하거나 비활성화합니다.

<a name="uo-filterspeech-매개변수"></a>
### 매개변수

- `enabled` — 선택 값: 인수가 없으면 필터가 켜집니다. 0가 꺼지고 0이 아닌 int가 켜집니다.

<a name="uo-filterspeech-반환값"></a>
### 반환값

void - 반환 값이 없습니다.

<a name="uo-filterspeech-동작"></a>
### 동작

- 정규화된 플래그를 런타임 상태에 쓰고 이를 관리자에게 전달합니다. 필터는 클라이언트의 처리에 영향을 미칩니다. 서버 이벤트와 기타 로그 설정은 별도로 유지됩니다.

<a name="uo-filterspeech-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-filterspeech-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.FilterSpeech");
UO.FilterSpeech();
```

<a name="uo-filterspeech-1-인수-없이-활성화---직접-스크립트"></a>
#### 1. 인수 없이 활성화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수 수가 0이면 읽기가 아닌 포함을 의미합니다.

```csharp
UO.FilterSpeech();
```

<a name="uo-filterspeech-2-끄기---스크립트-기능"></a>
#### 2. 끄기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 명시적인 0는 클라이언트 필터를 끕니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FilterSpeech(0);
    return null;
}
```

<a name="uo-filterspeech-3-켜고-끄기---스크립트-클래스"></a>
#### 3. 켜고 끄기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 필터가 켜지고 명확하게 꺼진 상태로 돌아갑니다.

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
        UO.FilterSpeech(1);
        UO.FilterSpeech(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-filterspeech-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-filterspeech-uofilterspeech--uofilterspeech"></a>
#### `UO.FilterSpeech()` — `UO.FilterSpeech()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-E#helper-e816ec42616b9761).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSpeechFilter`](KO-Runtime-Helpers-8#helper-86f8746f23acdc2f): `bridge.SetSpeechFilter(state.SpeechFilter)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "filterspeech": state.SpeechFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetSpeechFilter(state.SpeechFilter); break;
```

<a name="uo-filterspeech-uofilterspeechenabled--uofilterspeechany"></a>
#### `UO.FilterSpeech(enabled)` — `UO.FilterSpeech(Any)`

**매개변수:** `enabled` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-E#helper-e816ec42616b9761).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSpeechFilter`](KO-Runtime-Helpers-8#helper-86f8746f23acdc2f): `bridge.SetSpeechFilter(state.SpeechFilter)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "filterspeech": state.SpeechFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetSpeechFilter(state.SpeechFilter); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-fixtalk"></a>
## UO.FixTalk

[Українська](UO-Topic-speech-chat#uo-fixtalk) · [Русский](RU-UO-Topic-speech-chat#uo-fixtalk) · [English](EN-UO-Topic-speech-chat#uo-fixtalk) · [Deutsch](DE-UO-Topic-speech-chat#uo-fixtalk) · [Français](FR-UO-Topic-speech-chat#uo-fixtalk) · [Italiano](IT-UO-Topic-speech-chat#uo-fixtalk) · [Español](ES-UO-Topic-speech-chat#uo-fixtalk) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-fixtalk) · [日本語](JA-UO-Topic-speech-chat#uo-fixtalk) · [한국어](KO-UO-Topic-speech-chat#uo-fixtalk)

<a name="uo-fixtalk-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.FixTalk();
```

레거시 네이티브 클라이언트 패치 FixTalk가 필요하지 않음 ClassicUO을 알리는 알림을 인쇄합니다.

<a name="uo-fixtalk-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-fixtalk-반환값"></a>
### 반환값

void - 반환 값이 없습니다.

<a name="uo-fixtalk-동작"></a>
### 동작

- ExecuteLegacyManualAlias 분기는 SystemMessage만 호출합니다. 동작, 음성, 컨테이너 또는 네트워크 프로토콜은 수정되지 않습니다.

<a name="uo-fixtalk-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-fixtalk-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.FixTalk");
UO.FixTalk();
```

<a name="uo-fixtalk-1-호환성-공지---직접-스크립트"></a>
#### 1. 호환성 공지 - 직접 스크립트

**매개변수와 실행 흐름:**

- 메시지는 이전 패치가 필요하지 않음을 설명합니다.

```csharp
UO.FixTalk();
```

<a name="uo-fixtalk-2-호출-절차---스크립트-기능"></a>
#### 2. 호출 절차 - 스크립트 기능

**매개변수와 실행 흐름:**

- 호환성 절차는 게임 세계를 바꾸지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    CompatibilityNotice();
    return null;
}

void CompatibilityNotice()
{
    UO.FixTalk();
}
```

<a name="uo-fixtalk-3-스크립트-연속---스크립트-클래스"></a>
#### 3. 스크립트 연속 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 진단 메시지 후에 실행이 계속됩니다.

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
        UO.FixTalk();
        UO.Print("continued");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-fixtalk-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-fixtalk-uofixtalk--uofixtalk"></a>
#### `UO.FixTalk()` — `UO.FixTalk()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-0#helper-0801ea8753b9905a).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "boxhack":

                case "fixtalk":

                case "fixwalk":

                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-globalchatactivechannel"></a>
## UO.GlobalChatActiveChannel

[Українська](UO-Topic-speech-chat#uo-globalchatactivechannel) · [Русский](RU-UO-Topic-speech-chat#uo-globalchatactivechannel) · [English](EN-UO-Topic-speech-chat#uo-globalchatactivechannel) · [Deutsch](DE-UO-Topic-speech-chat#uo-globalchatactivechannel) · [Français](FR-UO-Topic-speech-chat#uo-globalchatactivechannel) · [Italiano](IT-UO-Topic-speech-chat#uo-globalchatactivechannel) · [Español](ES-UO-Topic-speech-chat#uo-globalchatactivechannel) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-globalchatactivechannel) · [日本語](JA-UO-Topic-speech-chat#uo-globalchatactivechannel) · [한국어](KO-UO-Topic-speech-chat#uo-globalchatactivechannel)

<a name="uo-globalchatactivechannel-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GlobalChatActiveChannel();
```

ChatManager.CurrentChannelName을 읽습니다.

<a name="uo-globalchatactivechannel-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-globalchatactivechannel-반환값"></a>
### 반환값

string — CurrentChannelName 또는 채널이 선택되지 않은 경우 빈 문자열입니다.

<a name="uo-globalchatactivechannel-동작"></a>
### 동작

- ChatManager.CurrentChannelName을 읽습니다. 빈 줄 - 이름 없음, 오류 코드 없음; 채널 자체는 입력되지 않습니다.
- 현재 로컬 상태를 읽습니다. 패키지, 대상 또는 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

<a name="uo-globalchatactivechannel-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-globalchatactivechannel-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GlobalChatActiveChannel();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-globalchatactivechannel-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- ChatManager.CurrentChannelName을 읽습니다.

```csharp
UO.Print(UO.GlobalChatActiveChannel());
```

<a name="uo-globalchatactivechannel-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ChatManager.CurrentChannelName을 읽습니다. 빈 줄 - 이름 없음, 오류 코드 없음; 채널 자체는 입력되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var channel = UO.GlobalChatActiveChannel();
    if (Truth(Len(channel) > 0))
    {
        UO.Print(channel);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-globalchatactivechannel-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 현재 로컬 상태를 읽습니다. 패키지, 대상 또는 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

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
        var before = UO.GlobalChatActiveChannel();
        UO.Wait(500);
        var after = UO.GlobalChatActiveChannel();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-globalchatactivechannel-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-globalchatactivechannel-uoglobalchatactivechannel--uoglobalchatactivechannel"></a>
#### `UO.GlobalChatActiveChannel()` — `UO.GlobalChatActiveChannel()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-f699f03db152709c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatActiveChannel`](KO-Runtime-Helpers-1#helper-1d3bf3541ea9ea75): `bridge.GlobalChatActiveChannel()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "globalchatactivechannel": return new InjectionValue(bridge.GlobalChatActiveChannel());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-globalchatchannelslist"></a>
## UO.GlobalChatChannelsList

[Українська](UO-Topic-speech-chat#uo-globalchatchannelslist) · [Русский](RU-UO-Topic-speech-chat#uo-globalchatchannelslist) · [English](EN-UO-Topic-speech-chat#uo-globalchatchannelslist) · [Deutsch](DE-UO-Topic-speech-chat#uo-globalchatchannelslist) · [Français](FR-UO-Topic-speech-chat#uo-globalchatchannelslist) · [Italiano](IT-UO-Topic-speech-chat#uo-globalchatchannelslist) · [Español](ES-UO-Topic-speech-chat#uo-globalchatchannelslist) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-globalchatchannelslist) · [日本語](JA-UO-Topic-speech-chat#uo-globalchatchannelslist) · [한국어](KO-UO-Topic-speech-chat#uo-globalchatchannelslist)

<a name="uo-globalchatchannelslist-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GlobalChatChannelsList();
```

Bridge는 ChatManager.Channels.Keys.OrderBy(이름 => 이름)을 반환합니다.

<a name="uo-globalchatchannelslist-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-globalchatchannelslist-반환값"></a>
### 반환값

이름별로 정렬된 채널 이름 문자열 배열입니다. 빈 로컬 테이블은 빈 배열을 생성합니다.

<a name="uo-globalchatchannelslist-동작"></a>
### 동작

- Bridge는 ChatManager.Channels.Keys.OrderBy(이름 => 이름)을 반환합니다. 목록은 클라이언트에 알려지며 서버가 업데이트될 때까지 완료되지 않을 수 있습니다.
- 현재 로컬 상태를 읽습니다. 패키지, 대상 또는 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

<a name="uo-globalchatchannelslist-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-globalchatchannelslist-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GlobalChatChannelsList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-globalchatchannelslist-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- Bridge는 ChatManager.Channels.Keys.OrderBy(이름 => 이름)을 반환합니다.

```csharp
var channels = UO.GlobalChatChannelsList();
UO.Print(UO.GetArrayLength(channels));
```

<a name="uo-globalchatchannelslist-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Bridge는 ChatManager.Channels.Keys.OrderBy(이름 => 이름)을 반환합니다. 목록은 클라이언트에 알려지며 서버가 업데이트될 때까지 완료되지 않을 수 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var channels = UO.GlobalChatChannelsList();
    if (Truth(UO.GetArrayLength(channels) > 0))
    {
        UO.Print(channels[0]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-globalchatchannelslist-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 현재 로컬 상태를 읽습니다. 패키지, 대상 또는 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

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
        var before = UO.GlobalChatChannelsList();
        UO.Wait(500);
        var after = UO.GlobalChatChannelsList();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-globalchatchannelslist-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-globalchatchannelslist-uoglobalchatchannelslist--uoglobalchatchannelslist"></a>
#### `UO.GlobalChatChannelsList()` — `UO.GlobalChatChannelsList()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-A#helper-ab8887dbb9e34da5).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](KO-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GlobalChatChannels())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatChannels`](KO-Runtime-Helpers-1#helper-118ee599099eb245): `bridge.GlobalChatChannels()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "globalchatchannelslist": return StringArray(bridge.GlobalChatChannels());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-globalchatjoinchannel"></a>
## UO.GlobalChatJoinChannel

[Українська](UO-Topic-speech-chat#uo-globalchatjoinchannel) · [Русский](RU-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [English](EN-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [Deutsch](DE-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [Français](FR-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [Italiano](IT-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [Español](ES-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [日本語](JA-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [한국어](KO-UO-Topic-speech-chat#uo-globalchatjoinchannel)

<a name="uo-globalchatjoinchannel-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.GlobalChatJoinChannel(object? chName);
```

글로벌 채팅 채널에 입장을 요청합니다.

<a name="uo-globalchatjoinchannel-매개변수"></a>
### 매개변수

- `chName` — ToString을 통한 텍스트; 전송된 상태로 저장됩니다.

<a name="uo-globalchatjoinchannel-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-globalchatjoinchannel-동작"></a>
### 동작

- 주어진 채널 이름으로 Send_ChatJoinCommand를 보냅니다. 채널의 존재 여부와 입장 권한은 서버에 의해 결정됩니다. 로컬 활성 채널의 이름은 별도로 읽혀집니다.
- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

<a name="uo-globalchatjoinchannel-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-globalchatjoinchannel-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.GlobalChatJoinChannel");
UO.GlobalChatJoinChannel("General");
```

<a name="uo-globalchatjoinchannel-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 글로벌 채팅 채널에 입장을 요청합니다.

```csharp
UO.GlobalChatJoinChannel("General");
```

<a name="uo-globalchatjoinchannel-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 주어진 채널 이름으로 Send_ChatJoinCommand를 보냅니다. 채널의 존재 여부와 입장 권한은 서버에 의해 결정됩니다. 로컬 활성 채널의 이름은 별도로 읽혀집니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "General";
    if (Truth(UO.IsOnline()))
    {
        UO.GlobalChatJoinChannel(message);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-globalchatjoinchannel-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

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
        SendText("General");
        return null;
    }

    void SendText(dynamic message)
    {
        if (Truth(Len(message) > 0))
        {
            UO.GlobalChatJoinChannel(message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-globalchatjoinchannel-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-globalchatjoinchannel-uoglobalchatjoinchannelchname--uoglobalchatjoinchannelany"></a>
#### `UO.GlobalChatJoinChannel(chName)` — `UO.GlobalChatJoinChannel(Any)`

**매개변수:** `chName` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-2#helper-22e59a9eced3b948).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatJoin`](KO-Runtime-Helpers-8#helper-8dde0acad3ce0eab): `bridge.GlobalChatJoin(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "globalchatjoinchannel": bridge.GlobalChatJoin(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-globalchatleavechannel"></a>
## UO.GlobalChatLeaveChannel

[Українська](UO-Topic-speech-chat#uo-globalchatleavechannel) · [Русский](RU-UO-Topic-speech-chat#uo-globalchatleavechannel) · [English](EN-UO-Topic-speech-chat#uo-globalchatleavechannel) · [Deutsch](DE-UO-Topic-speech-chat#uo-globalchatleavechannel) · [Français](FR-UO-Topic-speech-chat#uo-globalchatleavechannel) · [Italiano](IT-UO-Topic-speech-chat#uo-globalchatleavechannel) · [Español](ES-UO-Topic-speech-chat#uo-globalchatleavechannel) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-globalchatleavechannel) · [日本語](JA-UO-Topic-speech-chat#uo-globalchatleavechannel) · [한국어](KO-UO-Topic-speech-chat#uo-globalchatleavechannel)

<a name="uo-globalchatleavechannel-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.GlobalChatLeaveChannel();
```

글로벌 채팅 채널 탈퇴를 요청합니다.

<a name="uo-globalchatleavechannel-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-globalchatleavechannel-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-globalchatleavechannel-동작"></a>
### 동작

- GlobalChatLeave는 Send_ChatLeaveChannelCommand를 보냅니다. 채팅 데이터가 처리된 후 로컬 채널 이름이 변경됩니다.
- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

<a name="uo-globalchatleavechannel-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-globalchatleavechannel-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.GlobalChatLeaveChannel");
UO.GlobalChatLeaveChannel();
```

<a name="uo-globalchatleavechannel-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 글로벌 채팅 채널 탈퇴를 요청합니다.

```csharp
UO.GlobalChatLeaveChannel();
```

<a name="uo-globalchatleavechannel-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- GlobalChatLeave는 Send_ChatLeaveChannelCommand를 보냅니다. 채팅 데이터가 처리된 후 로컬 채널 이름이 변경됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.GlobalChatActiveChannel());
    UO.GlobalChatLeaveChannel();
    return null;
}
```

<a name="uo-globalchatleavechannel-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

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
        UO.GlobalChatLeaveChannel();
        UO.Wait(500);
        UO.Print(UO.GlobalChatActiveChannel());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-globalchatleavechannel-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-globalchatleavechannel-uoglobalchatleavechannel--uoglobalchatleavechannel"></a>
#### `UO.GlobalChatLeaveChannel()` — `UO.GlobalChatLeaveChannel()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-f22f86662f5910e3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatLeave`](KO-Runtime-Helpers-A#helper-a07dd956e0152d3b): `bridge.GlobalChatLeave()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "globalchatleavechannel": bridge.GlobalChatLeave(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-globalchatsendmsg"></a>
## UO.GlobalChatSendMsg

[Українська](UO-Topic-speech-chat#uo-globalchatsendmsg) · [Русский](RU-UO-Topic-speech-chat#uo-globalchatsendmsg) · [English](EN-UO-Topic-speech-chat#uo-globalchatsendmsg) · [Deutsch](DE-UO-Topic-speech-chat#uo-globalchatsendmsg) · [Français](FR-UO-Topic-speech-chat#uo-globalchatsendmsg) · [Italiano](IT-UO-Topic-speech-chat#uo-globalchatsendmsg) · [Español](ES-UO-Topic-speech-chat#uo-globalchatsendmsg) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-globalchatsendmsg) · [日本語](JA-UO-Topic-speech-chat#uo-globalchatsendmsg) · [한국어](KO-UO-Topic-speech-chat#uo-globalchatsendmsg)

<a name="uo-globalchatsendmsg-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.GlobalChatSendMsg(object? msgText);
```

글로벌 채팅에 메시지를 보냅니다.

<a name="uo-globalchatsendmsg-매개변수"></a>
### 매개변수

- `msgText` — ToString을 통한 텍스트; 전송된 상태로 저장됩니다.

<a name="uo-globalchatsendmsg-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-globalchatsendmsg-동작"></a>
### 동작

- 전송된 텍스트와 함께 Send_ChatMessageCommand를 보냅니다. 채널은 클라이언트/서버 채팅 상태를 사용합니다. 팀은 채널 자체를 선택하지 않습니다.
- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

<a name="uo-globalchatsendmsg-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-globalchatsendmsg-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.GlobalChatSendMsg");
UO.GlobalChatSendMsg("Hello");
```

<a name="uo-globalchatsendmsg-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 글로벌 채팅에 메시지를 보냅니다.

```csharp
UO.GlobalChatSendMsg("Hello");
```

<a name="uo-globalchatsendmsg-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 전송된 텍스트와 함께 Send_ChatMessageCommand를 보냅니다. 채널은 클라이언트/서버 채팅 상태를 사용합니다. 팀은 채널 자체를 선택하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "Hello";
    if (Truth(UO.IsOnline()))
    {
        UO.GlobalChatSendMsg(message);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-globalchatsendmsg-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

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
        SendText("Hello");
        return null;
    }

    void SendText(dynamic message)
    {
        if (Truth(Len(message) > 0))
        {
            UO.GlobalChatSendMsg(message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-globalchatsendmsg-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-globalchatsendmsg-uoglobalchatsendmsgmsgtext--uoglobalchatsendmsgany"></a>
#### `UO.GlobalChatSendMsg(msgText)` — `UO.GlobalChatSendMsg(Any)`

**매개변수:** `msgText` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-6#helper-6a1f49a0b42e2c49).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatSend`](KO-Runtime-Helpers-F#helper-f754b355dd89436c): `bridge.GlobalChatSend(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "globalchatsendmsg": bridge.GlobalChatSend(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-msg"></a>
## UO.Msg

[Українська](UO-Topic-speech-chat#uo-msg) · [Русский](RU-UO-Topic-speech-chat#uo-msg) · [English](EN-UO-Topic-speech-chat#uo-msg) · [Deutsch](DE-UO-Topic-speech-chat#uo-msg) · [Français](FR-UO-Topic-speech-chat#uo-msg) · [Italiano](IT-UO-Topic-speech-chat#uo-msg) · [Español](ES-UO-Topic-speech-chat#uo-msg) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-msg) · [日本語](JA-UO-Topic-speech-chat#uo-msg) · [한국어](KO-UO-Topic-speech-chat#uo-msg)

<a name="uo-msg-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Msg(object? message);
```

스크립트 진행 또는 중지 조건에 대한 로컬 메시지를 표시합니다. 보시다시피 다른 플레이어는 아닙니다.

<a name="uo-msg-매개변수"></a>
### 매개변수

<a name="uo-msg-반환값"></a>
### 반환값

반환 유형이 `void`인 메서드에 대한 호출은 독립 실행형 문 C#로 작성됩니다. 결과를 할당하거나 확인할 수 없습니다. 명세서를 작성한다고 해서 게임 서버의 확인이 이루어지는 것은 아닙니다.

<a name="uo-msg-동작"></a>
### 동작

- 메시지는 게임창 좌측하단과 로컬로그로 이동합니다. 출력 IDE에서 사본을 사용할 수 있습니다. 관리자의 일반 로그에서 스크립트 메시지 필터를 활성화하면 게임 창 없이 항목을 사용할 수 있습니다. 서버 시스템 메시지 필터는 그러한 레코드를 선택하지 않습니다. 네트워크 음성 패킷이 전송되지 않습니다. 머리 위의 비문에는 UO.CharPrint이 있습니다.
- `UO.Print`는 게임 메시지 로그에 새 항목을 추가합니다. 먼저 원하는 검색 문자열/결과를 읽거나 저장한 다음 진단 메시지를 기록합니다. 빠른 루프에서는 모든 반복이 아닌 변경 사항이 발생할 때 메시지를 기록합니다.
- 색상이 없으면 hue 0x03B2가 사용됩니다. UO.Print(text, color)는 텍스트를 먼저 받아들입니다. UO.ColorPrint(color, text) – 색상 우선.
- 서버 이름이나 네트워크 메시지와의 유사성에도 불구하고 이 명령은 로컬 텍스트만 인쇄합니다. 전 세계와 대화하려면 UO.Say를 사용하세요.
- [UO.Print](KO-UO-Topic-client-ui#uo-print) · [UO.CharPrint](KO-UO-Topic-client-ui#uo-charprint) · [UO.Say](KO-UO-Topic-speech-chat#uo-say) · [UO.ConColor](KO-UO-Topic-client-ui#uo-concolor)

<a name="uo-msg-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-msg-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문이며 반환 값이 없습니다(`void`). 메시지 내용은 호출에 직접 표시됩니다.

```csharp
UO.Msg("Hello from C#");
```

<a name="uo-msg-1-간략한-보고서---직접-스크립트"></a>
#### 1. 간략한 보고서 - 직접 스크립트

**매개변수와 실행 흐름:**

- 처리됨=12 — 이미 처리된 항목의 데모 수입니다. Convert.ToString를 문자열로 변환합니다. 이 예에서는 숫자만 보고합니다. 객체 자체를 전송하지는 않습니다.

```csharp
var processed = 12;
UO.Msg("Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-msg-2-과부하-경고---스크립트-기능"></a>
#### 2. 과부하 경고 - 스크립트 기능

**매개변수와 실행 흐름:**

- 캐릭터의 무게와 최대값을 읽어옵니다. 0/알 수 없는 최대값은 과부하로 간주되지 않습니다. 무게가 최대값보다 크면 한 줄이 인쇄되고 Main이 끝납니다. 물건은 버리지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.Msg("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-msg-3-중량-변경만-보고---스크립트-클래스"></a>
#### 3. 중량 변경만 보고 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Main은 가중치를 기억하고 1000 밀리초를 기다린 후 완전히 선언된 ReportWeight를 호출합니다. 보조자는 무게가 변경된 경우에만 인쇄하고 다음 점검을 위해 새 무게를 반환합니다. 그 자체로는 무한 루프를 생성하지 않습니다.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.Msg("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-msg-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-msg-uomsgmessage--uomsgstring"></a>
#### `UO.Msg(message)` — `UO.Msg(String)`

**매개변수:** `message` (String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Msg`](KO-Runtime-Helpers-0#helper-0153fb60b97570b9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint`](KO-Runtime-Helpers-A#helper-a346bde8beea23df): `bridge.ServerPrint(message)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Msg(string message) => bridge.ServerPrint(message);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-salute"></a>
## UO.Salute

[Українська](UO-Topic-speech-chat#uo-salute) · [Русский](RU-UO-Topic-speech-chat#uo-salute) · [English](EN-UO-Topic-speech-chat#uo-salute) · [Deutsch](DE-UO-Topic-speech-chat#uo-salute) · [Français](FR-UO-Topic-speech-chat#uo-salute) · [Italiano](IT-UO-Topic-speech-chat#uo-salute) · [Español](ES-UO-Topic-speech-chat#uo-salute) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-salute) · [日本語](JA-UO-Topic-speech-chat#uo-salute) · [한국어](KO-UO-Topic-speech-chat#uo-salute)

<a name="uo-salute-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Salute();
```

인사말 애니메이션을 요청합니다.

<a name="uo-salute-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-salute-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-salute-동작"></a>
### 동작

- Salute는 Invoke를 통해 GameActions.EmoteAction("경례")를 호출합니다. UO.Say 텍스트가 아닌 캐릭터 액션입니다.
- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

<a name="uo-salute-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-salute-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Salute");
UO.Salute();
```

<a name="uo-salute-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인사말 애니메이션을 요청합니다.

```csharp
UO.Salute();
```

<a name="uo-salute-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Salute는 Invoke를 통해 GameActions.EmoteAction("경례")를 호출합니다. UO.Say 텍스트가 아닌 캐릭터 액션입니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.Salute();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-salute-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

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
        UO.Salute();
        UO.Wait(1000);
        UO.Print("Salute requested");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-salute-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-salute-uosalute--uosalute"></a>
#### `UO.Salute()` — `UO.Salute()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-B#helper-b3399a6a704b1b77).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Salute`](KO-Runtime-Helpers-8#helper-8bbd2de8d27cc8d9): `bridge.Salute()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "salute": bridge.Salute(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-say"></a>
## UO.Say

[Українська](UO-Topic-speech-chat#uo-say) · [Русский](RU-UO-Topic-speech-chat#uo-say) · [English](EN-UO-Topic-speech-chat#uo-say) · [Deutsch](DE-UO-Topic-speech-chat#uo-say) · [Français](FR-UO-Topic-speech-chat#uo-say) · [Italiano](IT-UO-Topic-speech-chat#uo-say) · [Español](ES-UO-Topic-speech-chat#uo-say) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-say) · [日本語](JA-UO-Topic-speech-chat#uo-say) · [한국어](KO-UO-Topic-speech-chat#uo-say)

<a name="uo-say-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Say(object? message);
```

캐릭터의 일반적인 말을 서버에 보냅니다. 예를 들어 은행원에게 주소를 보내거나 애완동물에게 명령을 보냅니다.

<a name="uo-say-매개변수"></a>
### 매개변수

<a name="uo-say-반환값"></a>
### 반환값

반환 유형이 `void`인 메서드에 대한 호출은 독립 실행형 문 C#로 작성됩니다. 결과를 할당하거나 확인할 수 없습니다. 명세서를 작성한다고 해서 게임 서버의 확인이 이루어지는 것은 아닙니다.

<a name="uo-say-동작"></a>
### 동작

- 프로토콜 버전 2.0.0 이상의 경우 클라이언트는 유니코드 음성을 보냅니다. 나이가 많은 사람의 경우 - ASCII 연설. SayU라는 이름은 이전 프로토콜을 유니코드로 강제하지 않습니다. 명시적인 색상이 없으면 프로필의 SpeechHue이 촬영됩니다. UO.UOSayColor의 0xFFFF도 이 색상을 선택합니다. 텍스트가 서버로 전송되지만 스크립트는 이를 코드로 실행하지 않습니다.
- [UO.Print](KO-UO-Topic-client-ui#uo-print) · [UO.CharPrint](KO-UO-Topic-client-ui#uo-charprint) · [UO.Say](KO-UO-Topic-speech-chat#uo-say) · [UO.ConColor](KO-UO-Topic-client-ui#uo-concolor)

<a name="uo-say-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-say-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Say");
UO.Say("bank");
```

<a name="uo-say-1-은행원에게-문의---직접-스크립트"></a>
#### 1. 은행원에게 문의 - 직접 스크립트

**매개변수와 실행 흐름:**

- Connected는 발송 전 확인됩니다. 은행은 이름 API이 아니라 한 줄의 연설입니다. 은행을 개설하려면 일반적으로 근처에 적합한 NPC이 필요합니다. 서버가 다른 문구를 사용하는 경우 이를 바꾸십시오.

```csharp
if (Truth(UO.Connected()))
{
    UO.Say("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-say-2-이름으로-선택한-애완동물에게-명령---스크립트-기능"></a>
#### 2. 이름으로 선택한 애완동물에게 명령 - 스크립트 기능

**매개변수와 실행 흐름:**

- petName는 애완동물의 이름입니다. 여기서는 Shadow입니다. 한 줄로 구성됩니다. Shadow follow me. 캐릭터를 움직이는 UO.Follow이 아닌 펫이 따라오도록 하는 명령입니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.Say(petName + " follow me");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-say-3-과부하가-걸린-경우에만-은행에-문의---스크립트-클래스"></a>
#### 3. 과부하가 걸린 경우에만 은행에 문의 - 스크립트 클래스

**매개변수와 실행 흐름:**

- RequestBankIfHeavy 연결과 안정적인 양수 최대 중량을 확인합니다. 과부하가 걸린 경우에만 뱅크를 보내고 전송된 요청의 표시로 1를 반환합니다. 0—요청이 전송되지 않았습니다. 이 결과는 음성 명령이 아닌 보조자에게 속합니다.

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.Say("bank");
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-say-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-say-uosaymessage--uosaystring"></a>
#### `UO.Say(message)` — `UO.Say(String)`

**매개변수:** `message` (String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Say`](KO-Runtime-Helpers-7#helper-768e8e197d391cd4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Say`](KO-Runtime-Helpers-8#helper-8bd8b705484ddc52): `bridge.Say(message)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Say(string message) => bridge.Say(message);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-sayu"></a>
## UO.SayU

[Українська](UO-Topic-speech-chat#uo-sayu) · [Русский](RU-UO-Topic-speech-chat#uo-sayu) · [English](EN-UO-Topic-speech-chat#uo-sayu) · [Deutsch](DE-UO-Topic-speech-chat#uo-sayu) · [Français](FR-UO-Topic-speech-chat#uo-sayu) · [Italiano](IT-UO-Topic-speech-chat#uo-sayu) · [Español](ES-UO-Topic-speech-chat#uo-sayu) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-sayu) · [日本語](JA-UO-Topic-speech-chat#uo-sayu) · [한국어](KO-UO-Topic-speech-chat#uo-sayu)

<a name="uo-sayu-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SayU(object? text);
```

캐릭터의 일반적인 말을 서버에 보냅니다. 예를 들어 은행원에게 주소를 보내거나 애완동물에게 명령을 보냅니다.

<a name="uo-sayu-매개변수"></a>
### 매개변수

<a name="uo-sayu-반환값"></a>
### 반환값

반환 유형이 `void`인 메서드에 대한 호출은 독립 실행형 문 C#로 작성됩니다. 결과를 할당하거나 확인할 수 없습니다. 명세서를 작성한다고 해서 게임 서버의 확인이 이루어지는 것은 아닙니다.

<a name="uo-sayu-동작"></a>
### 동작

- 프로토콜 버전 2.0.0 이상의 경우 클라이언트는 유니코드 음성을 보냅니다. 나이가 많은 사람의 경우 - ASCII 연설. SayU라는 이름은 이전 프로토콜을 유니코드로 강제하지 않습니다. 명시적인 색상이 없으면 프로필의 SpeechHue이 촬영됩니다. UO.UOSayColor의 0xFFFF도 이 색상을 선택합니다. 텍스트가 서버로 전송되지만 스크립트는 이를 코드로 실행하지 않습니다.
- [UO.Print](KO-UO-Topic-client-ui#uo-print) · [UO.CharPrint](KO-UO-Topic-client-ui#uo-charprint) · [UO.Say](KO-UO-Topic-speech-chat#uo-say) · [UO.ConColor](KO-UO-Topic-client-ui#uo-concolor)

<a name="uo-sayu-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-sayu-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SayU");
UO.SayU("bank");
```

<a name="uo-sayu-1-은행원에게-문의---직접-스크립트"></a>
#### 1. 은행원에게 문의 - 직접 스크립트

**매개변수와 실행 흐름:**

- Connected는 발송 전 확인됩니다. 은행은 이름 API이 아니라 한 줄의 연설입니다. 은행을 개설하려면 일반적으로 근처에 적합한 NPC이 필요합니다. 서버가 다른 문구를 사용하는 경우 이를 바꾸십시오.

```csharp
if (Truth(UO.Connected()))
{
    UO.SayU("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-sayu-2-이름으로-선택한-애완동물에게-명령---스크립트-기능"></a>
#### 2. 이름으로 선택한 애완동물에게 명령 - 스크립트 기능

**매개변수와 실행 흐름:**

- petName는 애완동물의 이름입니다. 여기서는 Shadow입니다. 한 줄로 구성됩니다. Shadow follow me. 캐릭터를 움직이는 UO.Follow이 아닌 펫이 따라오도록 하는 명령입니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.SayU(petName + " follow me");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-sayu-3-과부하가-걸린-경우에만-은행에-문의---스크립트-클래스"></a>
#### 3. 과부하가 걸린 경우에만 은행에 문의 - 스크립트 클래스

**매개변수와 실행 흐름:**

- RequestBankIfHeavy 연결과 안정적인 양수 최대 중량을 확인합니다. 과부하가 걸린 경우에만 뱅크를 보내고 전송된 요청의 표시로 1를 반환합니다. 0—요청이 전송되지 않았습니다. 이 결과는 음성 명령이 아닌 보조자에게 속합니다.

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.SayU("bank");
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-sayu-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-sayu-uosayutext--uosayuany"></a>
#### `UO.SayU(text)` — `UO.SayU(Any)`

**매개변수:** `text` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-4#helper-42b888ecdbe82df7).
- [`InjectionScript.Runtime.InjectionApiUO.Say`](KO-Runtime-Helpers-7#helper-768e8e197d391cd4): `Say(arguments.Length > 0 ? arguments[0].ToString() : string.Empty)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "sayu": Say(arguments.Length > 0 ? arguments[0].ToString() : string.Empty); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-uoamessage"></a>
## UO.UOAMessage

[Українська](UO-Topic-speech-chat#uo-uoamessage) · [Русский](RU-UO-Topic-speech-chat#uo-uoamessage) · [English](EN-UO-Topic-speech-chat#uo-uoamessage) · [Deutsch](DE-UO-Topic-speech-chat#uo-uoamessage) · [Français](FR-UO-Topic-speech-chat#uo-uoamessage) · [Italiano](IT-UO-Topic-speech-chat#uo-uoamessage) · [Español](ES-UO-Topic-speech-chat#uo-uoamessage) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-uoamessage) · [日本語](JA-UO-Topic-speech-chat#uo-uoamessage) · [한국어](KO-UO-Topic-speech-chat#uo-uoamessage)

<a name="uo-uoamessage-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.UOAMessage(object? text);
```

hue를 UO.FontColor로 설정하여 ClassicUO에 로컬 메시지를 인쇄합니다. 재고, 경로 상태 또는 단계 완료에 대한 스크립트 알림에 적합합니다.

<a name="uo-uoamessage-매개변수"></a>
### 매개변수

<a name="uo-uoamessage-반환값"></a>
### 반환값

void: 텍스트, 로그 색인 또는 true/false를 반환하지 않습니다. 호출은 로컬 출력을 수행합니다. 반환된 표시 확인이 없습니다.

<a name="uo-uoamessage-동작"></a>
### 동작

- 현재 런타임의 상태FontColor(원래는 0x03B2)를 사용합니다. 녹음은 하단 메시지 영역과 클라이언트 로그, IDE 출력을 통해 진행됩니다.
- 서버에 음성을 보내지 않고, 팝업 창을 띄우지 않으며, 다른 플레이어에게 메시지를 보내지 않습니다. 일반 UO.Print에는 고유한 색상이 있습니다.
- 상태를 변경하지 않고 하나의 메시지 색상을 지정하려면 FontColor UO.Print(text,color)를 사용할 수 있습니다.

<a name="uo-uoamessage-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-uoamessage-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문이며 반환 값이 없습니다(`void`). 메시지 내용은 호출에 직접 표시됩니다.

```csharp
UO.UOAMessage("Hello from C#");
```

<a name="uo-uoamessage-1-하이라이트-재고-경고---직접-스크립트"></a>
#### 1. 하이라이트 재고 경고 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0x0021 — 색인 hue; 최종 색상은 클라이언트의 색상 파일에 따라 다릅니다. 메시지는 로컬에서 볼 수 있습니다. 캐릭터가 말하지 않습니다.

```csharp
UO.FontColor(0x0021);
var first = UO.FindList("0x0EED", "backpack");
if (Truth(first == ""))
{
    UO.UOAMessage("No gold in the loaded backpack");
}
else
{
    UO.UOAMessage("Gold units: " + Convert.ToString(UO.FindFullQuantity()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-uoamessage-2-일반-색상-알림-절차---스크립트-기능"></a>
#### 2. 일반 색상 알림 절차 - 스크립트 기능

**매개변수와 실행 흐름:**

- 전체 공지에는 텍스트와 hue가 허용됩니다. 마지막으로 설치된 hue는 이 런타임의 다음 UOAMessage에도 남아 있습니다. 여기에서는 읽을 수 있는 내장 FontColor()이 없습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    Notice("Supplies checked", 0x0044);
    Notice("Restock needed", 0x0021);
    return null;
}

void Notice(dynamic text, dynamic hue)
{
    UO.FontColor(hue);
    UO.UOAMessage(text);
}
```

<a name="uo-uoamessage-3-알려진-기본-색상으로-되돌리기---스크립트-클래스"></a>
#### 3. 알려진 기본 색상으로 되돌리기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 0x03B2 — 새 런타임의 초기 값 FontColor. 마지막으로 정상적인 완료/오류 처리 시 선택한 기반을 정확하게 반환합니다. 알 수 없는 이전 값은 복원되지 않습니다.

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
        var baseHue = 0x03B2;
        try
        {
            UO.FontColor(0x0021);
            UO.UOAMessage("Check the route before moving");
        }
        finally
        {
            UO.FontColor(baseHue);
        }

        UO.UOAMessage("Ready");
        UO.Print("Regular Print keeps its own color");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-uoamessage-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-uoamessage-uouoamessagetext--uouoamessageany"></a>
#### `UO.UOAMessage(text)` — `UO.UOAMessage(Any)`

**매개변수:** `text` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-9#helper-9d04d05271e2912b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](KO-Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(state.FontColor, Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "uoamessage": bridge.Print(state.FontColor, Text(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-uosay"></a>
## UO.UOSay

[Українська](UO-Topic-speech-chat#uo-uosay) · [Русский](RU-UO-Topic-speech-chat#uo-uosay) · [English](EN-UO-Topic-speech-chat#uo-uosay) · [Deutsch](DE-UO-Topic-speech-chat#uo-uosay) · [Français](FR-UO-Topic-speech-chat#uo-uosay) · [Italiano](IT-UO-Topic-speech-chat#uo-uosay) · [Español](ES-UO-Topic-speech-chat#uo-uosay) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-uosay) · [日本語](JA-UO-Topic-speech-chat#uo-uosay) · [한국어](KO-UO-Topic-speech-chat#uo-uosay)

<a name="uo-uosay-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.UOSay(object? text);
```

캐릭터의 일반적인 말을 서버에 보냅니다. 예를 들어 은행원에게 주소를 보내거나 애완동물에게 명령을 보냅니다.

<a name="uo-uosay-매개변수"></a>
### 매개변수

<a name="uo-uosay-반환값"></a>
### 반환값

반환 유형이 `void`인 메서드에 대한 호출은 독립 실행형 문 C#로 작성됩니다. 결과를 할당하거나 확인할 수 없습니다. 명세서를 작성한다고 해서 게임 서버의 확인이 이루어지는 것은 아닙니다.

<a name="uo-uosay-동작"></a>
### 동작

- 프로토콜 버전 2.0.0 이상의 경우 클라이언트는 유니코드 음성을 보냅니다. 나이가 많은 사람의 경우 - ASCII 연설. SayU라는 이름은 이전 프로토콜을 유니코드로 강제하지 않습니다. 명시적인 색상이 없으면 프로필의 SpeechHue이 촬영됩니다. UO.UOSayColor의 0xFFFF도 이 색상을 선택합니다. 텍스트가 서버로 전송되지만 스크립트는 이를 코드로 실행하지 않습니다.
- [UO.Print](KO-UO-Topic-client-ui#uo-print) · [UO.CharPrint](KO-UO-Topic-client-ui#uo-charprint) · [UO.Say](KO-UO-Topic-speech-chat#uo-say) · [UO.ConColor](KO-UO-Topic-client-ui#uo-concolor)

<a name="uo-uosay-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-uosay-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.UOSay");
UO.UOSay("bank");
```

<a name="uo-uosay-1-은행원에게-문의---직접-스크립트"></a>
#### 1. 은행원에게 문의 - 직접 스크립트

**매개변수와 실행 흐름:**

- Connected는 발송 전 확인됩니다. 은행은 이름 API이 아니라 한 줄의 연설입니다. 은행을 개설하려면 일반적으로 근처에 적합한 NPC이 필요합니다. 서버가 다른 문구를 사용하는 경우 이를 바꾸십시오.

```csharp
if (Truth(UO.Connected()))
{
    UO.UOSay("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-uosay-2-이름으로-선택한-애완동물에게-명령---스크립트-기능"></a>
#### 2. 이름으로 선택한 애완동물에게 명령 - 스크립트 기능

**매개변수와 실행 흐름:**

- petName는 애완동물의 이름입니다. 여기서는 Shadow입니다. 한 줄로 구성됩니다. Shadow follow me. 캐릭터를 움직이는 UO.Follow이 아닌 펫이 따라오도록 하는 명령입니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.UOSay(petName + " follow me");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-uosay-3-과부하가-걸린-경우에만-은행에-문의---스크립트-클래스"></a>
#### 3. 과부하가 걸린 경우에만 은행에 문의 - 스크립트 클래스

**매개변수와 실행 흐름:**

- RequestBankIfHeavy 연결과 안정적인 양수 최대 중량을 확인합니다. 과부하가 걸린 경우에만 뱅크를 보내고 전송된 요청의 표시로 1를 반환합니다. 0—요청이 전송되지 않았습니다. 이 결과는 음성 명령이 아닌 보조자에게 속합니다.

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.UOSay("bank");
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-uosay-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-uosay-uouosaytext--uouosayany"></a>
#### `UO.UOSay(text)` — `UO.UOSay(Any)`

**매개변수:** `text` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-5#helper-582011eed19aca09).
- [`InjectionScript.Runtime.InjectionApiUO.Say`](KO-Runtime-Helpers-7#helper-768e8e197d391cd4): `Say(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "uosay": Say(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-uosaycolor"></a>
## UO.UOSayColor

[Українська](UO-Topic-speech-chat#uo-uosaycolor) · [Русский](RU-UO-Topic-speech-chat#uo-uosaycolor) · [English](EN-UO-Topic-speech-chat#uo-uosaycolor) · [Deutsch](DE-UO-Topic-speech-chat#uo-uosaycolor) · [Français](FR-UO-Topic-speech-chat#uo-uosaycolor) · [Italiano](IT-UO-Topic-speech-chat#uo-uosaycolor) · [Español](ES-UO-Topic-speech-chat#uo-uosaycolor) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-uosaycolor) · [日本語](JA-UO-Topic-speech-chat#uo-uosaycolor) · [한국어](KO-UO-Topic-speech-chat#uo-uosaycolor)

<a name="uo-uosaycolor-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.UOSayColor(object? text, object? color);
```

캐릭터의 일반적인 말을 서버에 보냅니다. 예를 들어 은행원에게 주소를 보내거나 애완동물에게 명령을 보냅니다.

<a name="uo-uosaycolor-매개변수"></a>
### 매개변수

- `color` - UO hue, RGB 아님. 숫자 또는 16진수 문자열. 브리지는 낮은 16 비트를 사용합니다. graphic/type와 혼동하지 마세요. 예시에서는 0x0044가 선택된 hue입니다. 프로토콜 버전 2.0.0 이상의 경우 클라이언트는 유니코드 음성을 보냅니다. 나이가 많은 사람의 경우 - ASCII 연설. SayU이라는 이름은 이전 프로토콜을 유니코드로 강제 지정하지 않습니다. 뚜렷한 색상이 없으면 프로필의 SpeechHue가 촬영됩니다. UO.UOSayColor의 0xFFFF도 이 색상을 선택합니다. 텍스트가 서버로 전송되지만 스크립트는 이를 코드로 실행하지 않습니다.

<a name="uo-uosaycolor-반환값"></a>
### 반환값

반환 유형이 `void`인 메서드에 대한 호출은 독립 실행형 문 C#로 작성됩니다. 결과를 할당하거나 확인할 수 없습니다. 명세서를 작성한다고 해서 게임 서버의 확인이 이루어지는 것은 아닙니다.

<a name="uo-uosaycolor-동작"></a>
### 동작

- 프로토콜 버전 2.0.0 이상의 경우 클라이언트는 유니코드 음성을 보냅니다. 나이가 많은 사람의 경우 - ASCII 연설. SayU라는 이름은 이전 프로토콜을 유니코드로 강제하지 않습니다. 명시적인 색상이 없으면 프로필의 SpeechHue이 촬영됩니다. UO.UOSayColor의 0xFFFF도 이 색상을 선택합니다. 텍스트가 서버로 전송되지만 스크립트는 이를 코드로 실행하지 않습니다.
- [UO.Print](KO-UO-Topic-client-ui#uo-print) · [UO.CharPrint](KO-UO-Topic-client-ui#uo-charprint) · [UO.Say](KO-UO-Topic-speech-chat#uo-say) · [UO.ConColor](KO-UO-Topic-client-ui#uo-concolor)

<a name="uo-uosaycolor-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-uosaycolor-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.UOSayColor");
UO.UOSayColor("bank", 0x0044);
```

<a name="uo-uosaycolor-1-은행원에게-문의---직접-스크립트"></a>
#### 1. 은행원에게 문의 - 직접 스크립트

**매개변수와 실행 흐름:**

- Connected는 발송 전 확인됩니다. 은행은 이름 API이 아니라 한 줄의 연설입니다. 은행을 개설하려면 일반적으로 근처에 적합한 NPC이 필요합니다. 서버가 다른 문구를 사용하는 경우 이를 바꾸십시오.

```csharp
if (Truth(UO.Connected()))
{
    UO.UOSayColor("bank", 0x0044);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-uosaycolor-2-이름으로-선택한-애완동물에게-명령---스크립트-기능"></a>
#### 2. 이름으로 선택한 애완동물에게 명령 - 스크립트 기능

**매개변수와 실행 흐름:**

- petName는 애완동물의 이름입니다. 여기서는 Shadow입니다. 한 줄로 구성됩니다. Shadow follow me. 캐릭터를 움직이는 UO.Follow이 아닌 펫이 따라오도록 하는 명령입니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.UOSayColor(petName + " follow me", 0x0044);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-uosaycolor-3-과부하가-걸린-경우에만-은행에-문의---스크립트-클래스"></a>
#### 3. 과부하가 걸린 경우에만 은행에 문의 - 스크립트 클래스

**매개변수와 실행 흐름:**

- RequestBankIfHeavy 연결과 안정적인 양수 최대 중량을 확인합니다. 과부하가 걸린 경우에만 뱅크를 보내고 전송된 요청의 표시로 1를 반환합니다. 0—요청이 전송되지 않았습니다. 이 결과는 음성 명령이 아닌 보조자에게 속합니다.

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.UOSayColor("bank", 0x0044);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-uosaycolor-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-uosaycolor-uouosaycolortext-color--uouosaycoloranyany"></a>
#### `UO.UOSayColor(text, color)` — `UO.UOSayColor(Any,Any)`

**매개변수:** `text` (Any), `color` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-B#helper-b6f1a0b6298c4afc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Say`](KO-Runtime-Helpers-F#helper-f3521d4999bb4b41): `bridge.Say(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "uosaycolor": bridge.Say(Text(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
