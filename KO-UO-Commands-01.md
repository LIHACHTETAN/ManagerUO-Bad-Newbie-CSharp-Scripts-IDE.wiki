# UO 명령 1

<a name="entry-api-uo-activatehandle"></a>

[Українська](UO-Commands-01#entry-api-uo-activatehandle) · [Русский](RU-UO-Commands-01#entry-api-uo-activatehandle) · [English](EN-UO-Commands-01#entry-api-uo-activatehandle) · [Deutsch](DE-UO-Commands-01#entry-api-uo-activatehandle) · [Français](FR-UO-Commands-01#entry-api-uo-activatehandle) · [Italiano](IT-UO-Commands-01#entry-api-uo-activatehandle) · [Español](ES-UO-Commands-01#entry-api-uo-activatehandle) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-activatehandle) · [日本語](JA-UO-Commands-01#entry-api-uo-activatehandle) · [한국어](KO-UO-Commands-01#entry-api-uo-activatehandle)

<a name="entry-api-uo-activatehandle-uoactivatehandle"></a>
## UO.ActivateHandle

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-activatehandle-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.ActivateHandle();
```

Windows/SDL에 현재 클라이언트 창을 앞으로 가져오도록 요청합니다. 논쟁이나 결과가 없습니다. 이는 아이템, 스킬 또는 대상 애플리케이션이 아닌 창 명령입니다. 실제 초점은 창 시스템에 따라 다릅니다.

<a name="entry-api-uo-activatehandle-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-activatehandle-반환값"></a>
### 반환값

`void`. 호출은 창 활성화만을 요청합니다. 윈도우 시스템이 그것을 포그라운드로 가져온 것을 인정하지 않습니다.

<a name="entry-api-uo-activatehandle-동작"></a>
### 동작

- 클라이언트는 SDL를 통해 게임 보기 창을 올립니다. 이 명령은 게임 패킷을 보내거나 월드에서 작업을 수행하지 않습니다. 최소화된 창이나 창 시스템의 제한으로 인해 실제 초점이 맞지 않을 수 있습니다.
- RequireGameView에는 Client.Game이 필요합니다. ClassicUO 그래픽 창이 열려 있지 않으면 브리지는 InvalidOperationException을 발생시킵니다. SDL_RaiseWindow는 기존 창을 올리도록 요청합니다. 초점에 대한 결정은 윈도우 시스템에 달려 있습니다.

<a name="entry-api-uo-activatehandle-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-activatehandle-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.ActivateHandle");
UO.ActivateHandle();
```

<a name="entry-api-uo-activatehandle-1-클라이언트-창을-전경으로-가져오도록-요청합니다---직접-스크립트"></a>
#### 1. 클라이언트 창을 전경으로 가져오도록 요청합니다. - 직접 스크립트

**매개변수와 실행 흐름:**

- 클라이언트 창을 전경으로 가져오도록 요청합니다.

```csharp
UO.ActivateHandle();
```

<a name="entry-api-uo-activatehandle-2-게임에-연결하기-전에-창-포커스를-요청하지-마세요---스크립트-기능"></a>
#### 2. 게임에 연결하기 전에 창 포커스를 요청하지 마세요. - 스크립트 기능

**매개변수와 실행 흐름:**

- 게임에 연결하기 전에 창 포커스를 요청하지 마세요.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.ActivateHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-activatehandle-3-창-작업을-재사용-가능한-프로시저로-래핑합니다---스크립트-클래스"></a>
#### 3. 창 작업을 재사용 가능한 프로시저로 래핑합니다. - 스크립트 클래스

**매개변수와 실행 흐름:**

- 창 작업을 재사용 가능한 프로시저로 래핑합니다.
- 보조 프로시저를 통해 요청을 실행합니다.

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
        RunAction();
        return null;
    }

    void RunAction()
    {
        UO.ActivateHandle();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-activatehandle-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-activatehandle-uoactivatehandle--uoactivatehandle"></a>
#### `UO.ActivateHandle()` — `UO.ActivateHandle()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ActivateHandle`](KO-Runtime-Helpers-2#helper-29cd54cec880ce23).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateHandle`](KO-Runtime-Helpers-6#helper-6051ff22f14bcce9): `bridge.ActivateHandle()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void ActivateHandle() => bridge.ActivateHandle();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addchatuserignore"></a>

[Українська](UO-Commands-01#entry-api-uo-addchatuserignore) · [Русский](RU-UO-Commands-01#entry-api-uo-addchatuserignore) · [English](EN-UO-Commands-01#entry-api-uo-addchatuserignore) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addchatuserignore) · [Français](FR-UO-Commands-01#entry-api-uo-addchatuserignore) · [Italiano](IT-UO-Commands-01#entry-api-uo-addchatuserignore) · [Español](ES-UO-Commands-01#entry-api-uo-addchatuserignore) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addchatuserignore) · [日本語](JA-UO-Commands-01#entry-api-uo-addchatuserignore) · [한국어](KO-UO-Commands-01#entry-api-uo-addchatuserignore)

<a name="entry-api-uo-addchatuserignore-uoaddchatuserignore"></a>
## UO.AddChatUserIgnore

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-addchatuserignore-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.AddChatUserIgnore(object? userName);
```

로컬 로그 메시지 필터링 목록에 보낸 사람의 이름을 추가합니다. 필터는 이 클라이언트에서 작동하며 서버에 요청을 보내지 않습니다.

<a name="entry-api-uo-addchatuserignore-매개변수"></a>
### 매개변수

- `userName`는 로그 보낸 사람의 이름입니다. 비어 있거나 공백이 포함된 값은 무시됩니다. 가장자리 공간이 제거됩니다.

<a name="entry-api-uo-addchatuserignore-반환값"></a>
### 반환값

`void`. 이 명령은 성공적인 추가를 반환하지 않습니다.

<a name="entry-api-uo-addchatuserignore-동작"></a>
### 동작

- 보낸 사람 이름 비교에서는 대소문자를 구분하지 않습니다. 일치하는 이름의 메시지는 로컬 로그 필터에 의해 숨겨집니다. 이는 서버의 플레이어를 차단하는 것이 아닙니다. `UO.ClearChatUserIgnore()` 전체 로컬 이름 목록을 지웁니다. 필터를 지워도 이미 표시에서 제외된 기록은 복원되지 않습니다.

<a name="entry-api-uo-addchatuserignore-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-addchatuserignore-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.AddChatUserIgnore");
UO.AddChatUserIgnore("ExampleVendor");
```

<a name="entry-api-uo-addchatuserignore-1-현재-테넌트에서-이-이름으로-새-로그-항목을-숨깁니다---직접-스크립트"></a>
#### 1. 현재 테넌트에서 이 이름으로 새 로그 항목을 숨깁니다. - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 테넌트에서 이 이름으로 새 로그 항목을 숨깁니다.

```csharp
UO.AddChatUserIgnore("ExampleVendor");
```

<a name="entry-api-uo-addchatuserignore-2-문자열-변수를-통해-이름을-전달합니다---스크립트-기능"></a>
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

<a name="entry-api-uo-addchatuserignore-3-로컬-필터에-두-개의-이름을-추가합니다-호출은-서버에서-이를-차단하지-않습니다---스크립트-클래스"></a>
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
<a name="entry-api-uo-addchatuserignore-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-addchatuserignore-uoaddchatuserignoreusername--uoaddchatuserignoreany"></a>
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


<a name="entry-api-uo-adddir"></a>

<a name="entry-api-uo-adddir-uoadddir"></a>
## UO.AddDir

[Українська](UO-Topic-movement#uo-adddir) · [Русский](RU-UO-Topic-movement#uo-adddir) · [English](EN-UO-Topic-movement#uo-adddir) · [Deutsch](DE-UO-Topic-movement#uo-adddir) · [Français](FR-UO-Topic-movement#uo-adddir) · [Italiano](IT-UO-Topic-movement#uo-adddir) · [Español](ES-UO-Topic-movement#uo-adddir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-adddir) · [日本語](JA-UO-Topic-movement#uo-adddir) · [한국어](KO-UO-Topic-movement#uo-adddir)

<a name="entry-api-uo-adddir-uo-adddir-c-시그니처"></a>
<a name="entry-api-uo-adddir-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.AddDir(object? directions);
```

<a name="entry-api-uo-adddir-uo-adddir-매개변수"></a>
<a name="entry-api-uo-adddir-매개변수"></a>
### 매개변수

- `directions`는 레거시 목록에 저장된 문자열입니다. 값의 의미와 형식은 이를 사용하는 호환 스크립트에 따라 다릅니다.

<a name="entry-api-uo-adddir-uo-adddir-반환값"></a>
<a name="entry-api-uo-adddir-반환값"></a>
### 반환값

`void`. 추가된 항목은 움직임을 확인하는 것이 아닙니다.

<a name="entry-api-uo-adddir-uo-adddir-동작"></a>
<a name="entry-api-uo-adddir-동작"></a>
### 동작

- 값은 현재 런타임 상태의 목록 `AddDir`에 추가됩니다. 호출 자체는 모션 패킷을 전달하지 않고, 캐릭터를 이동하지 않으며, 이 목록을 읽기 위한 문서화된 공개 getter가 없습니다.

<a name="entry-api-uo-adddir-uo-adddir-독립-실행-c-스크립트"></a>
<a name="entry-api-uo-adddir-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-adddir-uo-adddir-간단한-예제"></a>
<a name="entry-api-uo-adddir-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.AddDir");
UO.AddDir("E");
```

<a name="entry-api-uo-adddir-uo-adddir-1-캐릭터를-이동하지-않고-방향을-레거시-호환-항목으로-저장합니다---직접-스크립트"></a>
<a name="entry-api-uo-adddir-1-캐릭터를-이동하지-않고-방향을-레거시-호환-항목으로-저장합니다---직접-스크립트"></a>
#### 1. 캐릭터를 이동하지 않고 방향을 레거시 호환 항목으로 저장합니다. - 직접 스크립트

**매개변수와 실행 흐름:**

- 캐릭터를 이동하지 않고 방향을 레거시 호환 항목으로 저장합니다.

```csharp
UO.AddDir("E");
```

<a name="entry-api-uo-adddir-uo-adddir-2-변수의-값을-레거시-목록-adddir로-전달합니다---스크립트-기능"></a>
<a name="entry-api-uo-adddir-2-변수의-값을-레거시-목록-adddir로-전달합니다---스크립트-기능"></a>
#### 2. 변수의 값을 레거시 목록 AddDir로 전달합니다. - 스크립트 기능

**매개변수와 실행 흐름:**

- 변수의 값을 레거시 목록 AddDir로 전달합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var directionEntry = "north-east";
    UO.AddDir(directionEntry);
    return null;
}
```

<a name="entry-api-uo-adddir-uo-adddir-3-호출할-때마다-런타임-상태에-다른-문자열-항목이-추가됩니다---스크립트-클래스"></a>
<a name="entry-api-uo-adddir-3-호출할-때마다-런타임-상태에-다른-문자열-항목이-추가됩니다---스크립트-클래스"></a>
#### 3. 호출할 때마다 런타임 상태에 다른 문자열 항목이 추가됩니다. - 스크립트 클래스

**매개변수와 실행 흐름:**

- 호출할 때마다 런타임 상태에 다른 문자열 항목이 추가됩니다.
- 보조 절차도 동작 명령을 보내지 않습니다.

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
        AddLegacyDirection("W");
        return null;
    }

    void AddLegacyDirection(dynamic entry)
    {
        UO.AddDir(entry);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-adddir-uo-adddir-명령-구현"></a>
<a name="entry-api-uo-adddir-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-adddir-uo-adddir-uoadddirdirections--uoadddirany"></a>
<a name="entry-api-uo-adddir-uoadddirdirections--uoadddirany"></a>
#### `UO.AddDir(directions)` — `UO.AddDir(Any)`

**매개변수:** `directions` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-6#helper-685bbe2236caf830).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](KO-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-adddir-uo-addstep"></a>


<a name="entry-api-uo-addfigure"></a>

[Українська](UO-Commands-01#entry-api-uo-addfigure) · [Русский](RU-UO-Commands-01#entry-api-uo-addfigure) · [English](EN-UO-Commands-01#entry-api-uo-addfigure) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addfigure) · [Français](FR-UO-Commands-01#entry-api-uo-addfigure) · [Italiano](IT-UO-Commands-01#entry-api-uo-addfigure) · [Español](ES-UO-Commands-01#entry-api-uo-addfigure) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addfigure) · [日本語](JA-UO-Commands-01#entry-api-uo-addfigure) · [한국어](KO-UO-Commands-01#entry-api-uo-addfigure)

<a name="entry-api-uo-addfigure-uoaddfigure"></a>
## UO.AddFigure

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-addfigure-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.AddFigure(object? figure);
```

ClassicUO 세계 지도에 지역 그림을 추가하고 해당 ID를 반환합니다. 수치는 클라이언트 측에 저장되며 게임 서버에는 통보되지 않습니다.

<a name="entry-api-uo-addfigure-매개변수"></a>
### 매개변수

<a name="entry-api-uo-addfigure-반환값"></a>
### 반환값

`int`는 추가된 수치의 양수 ID입니다. `0` 도형 데이터가 올바르지 않거나 카드가 추가를 거부하면 반환됩니다. 수신된 ID를 `UO.UpdateFigure` 또는 `UO.RemoveFigure`로 전송합니다.

<a name="entry-api-uo-addfigure-동작"></a>
### 동작

- `WorldMapGump`에 대한 로컬 그림을 생성합니다. 선, 타원, 직사각형, 방향 화살표 및 텍스트가 지원됩니다. `fcWorld` 좌표는 지도 변환 및 축척을 따릅니다. `fcScreen`는 지도 창을 기준으로 측정됩니다. 선택한 면의 모양이 표시됩니다.

배열 형식: `[kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text]`. `kind`: `0` 선, `1` 타원, `2` 직사각형, `3` 방향 화살표, `4` 텍스트. `coord`: `0` world, `1` 화면. `color`는 Delphi `TColor`(`0x00BBGGRR`) 바이트 순서를 사용합니다. 세계 좌표와 `x2=0,y2=0`가 있는 화살표의 경우 시작점은 현재 문자입니다. 호환성을 위해 기존 `brushColor` 및 `brushStyle`가 채택되었습니다. 시각적 음영은 Delphi와의 완전한 일치를 보장하지 않습니다.

그림은 삭제/제거되거나 프로세스가 종료될 때까지 클라이언트 컬렉션에 남아 있습니다. 패싯을 변경하면 다른 패싯에 속한 수치만 숨겨집니다.
- 최소 9 필드가 허용됩니다. worldNum가 없으면 현재 카드가 사용됩니다. 텍스트가 없으면 빈 문자열이 사용됩니다. 종류는 0..4, coord - 0..1로 제한됩니다. 다른 의미는 0을 제공합니다. 음수 worldNum는 모든 패싯에 표시할 수 있습니다. ID 카운터는 SetBadNewbieMapFigure가 확인되기 전에 증가하므로 거부된 부분이 ID에 공백을 남길 수 있습니다. 수집 WorldMapGump 정적 진행 중; 한 관리자의 일반 스크립트는 공통 영구 런타임 상태를 사용합니다.
- brushColor 및 brushStyle는 항목에 저장되지만 현재 렌더러에서는 이를 사용하지 않습니다. 선과 직사각형은 윤곽선으로 그려집니다. 타원은 32 세그먼트로 구성됩니다. 텍스트 서명은 kind=4;에 대해서만 그려집니다. 다른 종류는 출력하지 않습니다. 색상은 COLORREF 0x00BBGGRR 형식으로 윤곽선을 지정합니다.

<a name="entry-api-uo-addfigure-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-addfigure-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.AddFigure(new object?[] { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-addfigure-1-게임-맵의-빨간색-직사각형-윤곽선---직접-스크립트"></a>
#### 1. 게임 맵의 빨간색 직사각형 윤곽선 - 직접 스크립트

**매개변수와 실행 흐름:**

- kind=2 빨간색 윤곽선을 그립니다. 값이 Area인 텍스트 필드가 저장되지만 이 종류의 경우 레이블이 그려지지 않습니다. 텍스트는 kind=4를 출력합니다.

```csharp
dynamic[] fig = new dynamic[checked((int)(11) + 1)];
fig[0] = 2;
fig[1] = 0;
fig[2] = UO.GetX("self")-3;
fig[3] = UO.GetY("self")-3;
fig[4] = UO.GetX("self")+3;
fig[5] = UO.GetY("self")+3;
fig[6] = 0;
fig[7] = 1;
fig[8] = 255;
fig[9] = UO.WorldNum();
fig[10] = "Area";
var figureId = UO.AddFigure(fig);
```

<a name="entry-api-uo-addfigure-2-캐릭터에서-게임-맵의-한-지점으로의-화살표---스크립트-기능"></a>
#### 2. 캐릭터에서 게임 맵의 한 지점으로의 화살표 - 스크립트 기능

**매개변수와 실행 흐름:**

- world 좌표 및 x2=0,y2=0를 사용하면 화살표의 원점은 그릴 때 캐릭터의 위치에서 가져옵니다. kind=3에 대해 East 값이 있는 텍스트는 출력되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] dirFig = new dynamic[checked((int)(11) + 1)];
    dirFig[0] = 3;
    dirFig[1] = 0;
    dirFig[2] = UO.GetX("self") + 10;
    dirFig[3] = UO.GetY("self");
    dirFig[4] = 0;
    dirFig[5] = 0;
    dirFig[6] = 0;
    dirFig[7] = 1;
    dirFig[8] = 65280;
    dirFig[9] = UO.WorldNum();
    dirFig[10] = "East";
    var arrowId = UO.AddFigure(dirFig);
    return null;
}
```

<a name="entry-api-uo-addfigure-3-현재-패싯의-두-점-사이에-파란색-선을-만듭니다---스크립트-클래스"></a>
#### 3. 현재 패싯의 두 점 사이에 파란색 선을 만듭니다. - 스크립트 클래스

**매개변수와 실행 흐름:**

- 현재 패싯의 두 점 사이에 파란색 선을 만듭니다.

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
        dynamic[] lineFig = new dynamic[checked((int)(11) + 1)];
        lineFig[0] = 0;
        lineFig[1] = 0;
        lineFig[2] = UO.GetX("self");
        lineFig[3] = UO.GetY("self");
        lineFig[4] = UO.GetX("self") + 8;
        lineFig[5] = UO.GetY("self");
        lineFig[6] = 0;
        lineFig[7] = 1;
        lineFig[8] = 16711680;
        lineFig[9] = UO.WorldNum();
        lineFig[10] = "";
        var lineId = UO.AddFigure(lineFig);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addfigure-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-addfigure-uoaddfigurefigure--uoaddfigureany"></a>
#### `UO.AddFigure(figure)` — `UO.AddFigure(Any)`

**매개변수:** `figure` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#helper-94fcaa9dd57afb0a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`](KO-Runtime-Helpers-3#helper-35cf24539e81de11): `TryMapFigureArg(0, out int[] figure, out string figureText)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`](KO-Runtime-Helpers-7#helper-75867d3798246055): `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::SerializeMapFigure`](KO-Runtime-Helpers-8#helper-82885928c6e118ce): `SerializeMapFigure(figure, figureText)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "addfigure":

                {

                    if (!TryMapFigureArg(0, out int[] figure, out string figureText))

                        return InjectionValue.Zero;

                    int id = state.NextMapFigureId++;

                    if (bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText) == 0)

                        return InjectionValue.Zero;

                    state.MapFigures[id] = SerializeMapFigure(figure, figureText);

                    return new InjectionValue(id);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addfindlist"></a>

[Українська](UO-Commands-01#entry-api-uo-addfindlist) · [Русский](RU-UO-Commands-01#entry-api-uo-addfindlist) · [English](EN-UO-Commands-01#entry-api-uo-addfindlist) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addfindlist) · [Français](FR-UO-Commands-01#entry-api-uo-addfindlist) · [Italiano](IT-UO-Commands-01#entry-api-uo-addfindlist) · [Español](ES-UO-Commands-01#entry-api-uo-addfindlist) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addfindlist) · [日本語](JA-UO-Commands-01#entry-api-uo-addfindlist) · [한국어](KO-UO-Commands-01#entry-api-uo-addfindlist)

<a name="entry-api-uo-addfindlist-uoaddfindlist"></a>
## UO.AddFindList

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-addfindlist-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.AddFindList(object? list, object? @type);
void UO.AddFindList(object? list, object? @type, object? color);
```

UO.FindList의 명명된 집합에 type/hue 규칙을 추가합니다. 이 세트를 사용하면 여러 유형의 개체 또는 모바일을 반복적으로 검색할 수 있으며 추가된 순서에 따라 유형의 우선순위를 설정할 수 있습니다.

<a name="entry-api-uo-addfindlist-매개변수"></a>
### 매개변수

- `list` — 규칙 세트의 이름(예: "loot") | 없이 문자열을 전달합니다. 이 문자는 레코드 내에서 구분 기호로 사용됩니다. 이름은 대소문자를 구분하지 않습니다. 이는 serial 컨테이너나 발견된 항목의 배열이 아닙니다.
- `type` - 아이템의 그래픽/type 또는 body mobile(serial 아님). 일반적으로 int 0..65535(0x0EED 포함); -1 또는 0xFFFF는 검색 시 type를 의미합니다. 항목당 하나의 값을 제공하십시오. 여러 유형이 별도의 호출로 추가됩니다.
- `color` — RGB이 아닌 물체/몸체의 색상입니다. int 0..65535; 0 - 일반 hue 0, -1 또는 0xFFFF - 모두. AddFindList에서 색상을 건너뛰는 것은 검색 시 hue를 의미합니다.

<a name="entry-api-uo-addfindlist-반환값"></a>
### 반환값

void: 반환 값이 없습니다. 호출을 변수에 할당하지 말고 true/1에서 테스트하지 마세요. 정의 상태는 UO.InfoFindList()로 출력될 수 있습니다. 검색 자체는 UO.FindList()을 통해 별도로 시작됩니다.

<a name="entry-api-uo-addfindlist-동작"></a>
### 동작

- 정의는 지정된 스크립트 런타임 상태에 있습니다. 독립적인 다른 런타임에는 자체 세트가 있습니다. IDE 창을 닫아도 이러한 규칙은 지워지지 않습니다. 이것은 설정 파일이나 전역 게임 개체 목록이 아닙니다.
- AddFindList 항목을 끝에 추가합니다. 반복은 삭제되지 않습니다. 키트를 다시 프로비저닝하려면 먼저 ClearFindList("name")으로 전화하세요. 정의를 변경해도 이미 수신된 FindItem/FindCount/GetFoundItems는 지워지지 않습니다.
- 레코드는 텍스트 필드를 저장합니다. 숫자 리터럴 0x0EED은 "3821"로 저장되고, 문자열 "0x0EED"은 "0x0EED"로 저장됩니다. 검색은 두 옵션을 모두 숫자로 변환하고 DeleteFindList는 저장된 텍스트를 비교합니다. 추가 및 삭제 시에도 동일한 양식을 사용하세요.
- FindList의 알 수 없는 이름은 빈 등록 세트가 아닙니다. 엔진은 이를 숫자 유형 목록으로 구문 분석하려고 시도합니다. 숫자가 아닌 이름을 사용하면 변환 오류가 발생합니다. 마지막 항목을 삭제한 후 해당 이름을 검색하기 전에 새 세트를 만드십시오.
- 인수는 즉시 저장됩니다. 숫자 type/hue 확인은 FindList에서 수행됩니다. AddFindList은 검색, 아이템 운반, serial를 Ignore에 추가하지 않습니다.

<a name="entry-api-uo-addfindlist-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-addfindlist-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.AddFindList");
UO.AddFindList("simple_loot", 0x0EED);
```

<a name="entry-api-uo-addfindlist-1-자신만의-전리품-세트를-준비하고-결과를-얻으세요---직접-스크립트"></a>
#### 1. 자신만의 전리품 세트를 준비하고 결과를 얻으세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0x0EED는 골드, 0x0F7A는 세트의 두 번째 graphic입니다. 다른 서버 데이터의 경우 그래픽을 교체하세요. 전체 BuildLoot 절차는 위에 나와 있습니다.
- FindCount(item)은 특정 스택의 단위 수를 읽습니다. GetFoundItems에는 고유한 serial가 포함되어 있습니다. 이 예에서는 전송을 수행하지 않습니다.

```csharp
BuildLoot();
var first = UO.FindList("loot", "ground", 2, -1, false, 5, false);
if (Truth(first == ""))
{
    UO.Print("No matching loot nearby");
    return null;
}
var items = UO.GetFoundItems();
foreach (var item in items)
{
    UO.Print(UO.GetName(item) + " | stack: " + Convert.ToString(UO.FindCount(item)));
}

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addfindlist-2-배낭에서-원하는-색상의-아이템만-검색---스크립트-기능"></a>
#### 2. 배낭에서 원하는 색상의 아이템만 검색 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0x0044 필터 hue; 이건 serial가 아닙니다. backpack 배낭의 내용물을 직접 검색합니다. AddObject는 이 런타임에서 선택한 개체를 이름으로 저장합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearFindList("colored");
    UO.AddFindList("colored", 0x0EED, 0x0044);
    var first = UO.FindList("colored", "backpack");
    if (Truth(first != ""))
    {
        UO.AddObject("colored_item", first);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addfindlist-3-신체-유형-및-다양한-악명-값---스크립트-클래스"></a>
#### 3. 신체 유형 및 다양한 악명 값 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 각 항목에서 누락된 색상은 hue을 의미합니다. "5|6" 줄에는 두 개의 악명 코드가 허용됩니다. 이 필터는 일반 품목을 제외합니다. 검색은 공격하거나 실행하지 않습니다 Follow.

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
        UO.ClearFindList("watch");
        UO.AddFindList("watch", 0x0190);
        UO.AddFindList("watch", 0x0191);
        var nearby = UO.FindList("watch", "ground", 12, "5|6", true, 10);
        if (Truth(nearby != ""))
        {
            UO.AddObject("watched_mobile", nearby);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addfindlist-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-addfindlist-uoaddfindlistlist-type--uoaddfindlistanyany"></a>
#### `UO.AddFindList(list, type)` — `UO.AddFindList(Any,Any)`

**매개변수:** `list` (Any), `type` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-B#helper-b41c58a2edb04908).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](KO-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<a name="entry-api-uo-addfindlist-uoaddfindlistlist-type-color--uoaddfindlistanyanyany"></a>
#### `UO.AddFindList(list, type, color)` — `UO.AddFindList(Any,Any,Any)`

**매개변수:** `list` (Any), `type` (Any), `color` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-B#helper-b41c58a2edb04908).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](KO-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addgate"></a>

[Українська](UO-Commands-01#entry-api-uo-addgate) · [Русский](RU-UO-Commands-01#entry-api-uo-addgate) · [English](EN-UO-Commands-01#entry-api-uo-addgate) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addgate) · [Français](FR-UO-Commands-01#entry-api-uo-addgate) · [Italiano](IT-UO-Commands-01#entry-api-uo-addgate) · [Español](ES-UO-Commands-01#entry-api-uo-addgate) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addgate) · [日本語](JA-UO-Commands-01#entry-api-uo-addgate) · [한국어](KO-UO-Commands-01#entry-api-uo-addgate)

<a name="entry-api-uo-addgate-uoaddgate"></a>
## UO.AddGate

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-addgate-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.AddGate(object? bookSerial);
```

<a name="entry-api-uo-addgate-매개변수"></a>
### 매개변수

- `bookSerial`는 호환 스크립트가 레거시 목록 항목으로 저장하는 식별자 값입니다. 현재 런타임에서는 값이 문자열로 직렬화됩니다. 이 명령은 월드에 객체가 있는지 확인하지 않습니다.

<a name="entry-api-uo-addgate-반환값"></a>
### 반환값

`void`. 팀은 책의 가용성이나 게임 포털 생성을 확인하지 않습니다.

<a name="entry-api-uo-addgate-동작"></a>
### 동작

- 값은 현재 런타임 상태의 목록 `AddGate`에 추가됩니다. ClassicUO에서 이 호환성 목록은 게임 작업을 호출하지 않으며 읽을 수 있는 문서화된 공개 getter가 없습니다.

<a name="entry-api-uo-addgate-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-addgate-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.AddGate");
UO.AddGate("0x40012345");
```

<a name="entry-api-uo-addgate-1-게이트를-열지-않고도-id를-레거시-데이터로-저장할-수-있습니다---직접-스크립트"></a>
#### 1. 게이트를 열지 않고도 ID를 레거시 데이터로 저장할 수 있습니다. - 직접 스크립트

**매개변수와 실행 흐름:**

- 게이트를 열지 않고도 ID를 레거시 데이터로 저장할 수 있습니다.

```csharp
UO.AddGate("0x40012345");
```

<a name="entry-api-uo-addgate-2-호환되는-스크립트에-전달된-문자열의-값을-사용합니다---스크립트-기능"></a>
#### 2. 호환되는 스크립트에 전달된 문자열의 값을 사용합니다. - 스크립트 기능

**매개변수와 실행 흐름:**

- 호환되는 스크립트에 전달된 문자열의 값을 사용합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bookSerial = "0x40012345";
    UO.AddGate(bookSerial);
    return null;
}
```

<a name="entry-api-uo-addgate-3-런타임-목록-addgate에-값을-씁니다---스크립트-클래스"></a>
#### 3. 런타임 목록 AddGate에 값을 씁니다. - 스크립트 클래스

**매개변수와 실행 흐름:**

- 런타임 목록 AddGate에 값을 씁니다.
- 호출은 호환성 데이터를 저장합니다. 그는 세상에서 책을 사용하지 않습니다.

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
        RememberGateBook("0x40012345");
        return null;
    }

    void RememberGateBook(dynamic bookSerial)
    {
        UO.AddGate(bookSerial);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addgate-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-addgate-uoaddgatebookserial--uoaddgateany"></a>
#### `UO.AddGate(bookSerial)` — `UO.AddGate(Any)`

**매개변수:** `bookSerial` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-1#helper-1114d0aca126fde8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](KO-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addgumpignorebyid"></a>

[Українська](UO-Commands-01#entry-api-uo-addgumpignorebyid) · [Русский](RU-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [English](EN-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [Français](FR-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [Italiano](IT-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [Español](ES-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [日本語](JA-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [한국어](KO-UO-Commands-01#entry-api-uo-addgumpignorebyid)

<a name="entry-api-uo-addgumpignorebyid-uoaddgumpignorebyid"></a>
## UO.AddGumpIgnoreByID

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-addgumpignorebyid-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.AddGumpIgnoreByID(object? id);
```

`UO.GetGumpInfo`에서 사용하는 로컬 예외 목록에 숫자 ID gump를 추가합니다.

<a name="entry-api-uo-addgumpignorebyid-매개변수"></a>
### 매개변수

- `id`는 `UO.GetGumpInfo`을 반환하는 숫자 ID 검프입니다.

<a name="entry-api-uo-addgumpignorebyid-반환값"></a>
### 반환값

`void`. ID을 추가해도 창이 닫히거나 서버가 처리했는지 확인하지 않습니다.

<a name="entry-api-uo-addgumpignorebyid-동작"></a>
### 동작

<a name="entry-api-uo-addgumpignorebyid-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-addgumpignorebyid-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.AddGumpIgnoreByID");
UO.AddGumpIgnoreByID(123);
```

<a name="entry-api-uo-addgumpignorebyid-1-uogetgumpinfo-결과에서-id-123로-검프를-제거합니다---직접-스크립트"></a>
#### 1. UO.GetGumpInfo 결과에서 ID 123로 검프를 제거합니다. - 직접 스크립트

**매개변수와 실행 흐름:**

- UO.GetGumpInfo 결과에서 ID 123로 검프를 제거합니다.

```csharp
UO.AddGumpIgnoreByID(123);
```

<a name="entry-api-uo-addgumpignorebyid-2-예외를-발생시키기-전에-id를-변수에-저장하세요---스크립트-기능"></a>
#### 2. 예외를 발생시키기 전에 ID를 변수에 저장하세요. - 스크립트 기능

**매개변수와 실행 흐름:**

- 예외를 발생시키기 전에 ID를 변수에 저장하세요.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ignoredId = 123;
    UO.AddGumpIgnoreByID(ignoredId);
    return null;
}
```

<a name="entry-api-uo-addgumpignorebyid-3-id를-추가하세요-각-예외는-getgumpinfo에-영향을-미칩니다---스크립트-클래스"></a>
#### 3. ID를 추가하세요. 각 예외는 GetGumpInfo에 영향을 미칩니다. - 스크립트 클래스

**매개변수와 실행 흐름:**

- ID를 추가하세요. 각 예외는 GetGumpInfo에 영향을 미칩니다.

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
        UO.AddGumpIgnoreByID(123);
        UO.AddGumpIgnoreByID(456);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addgumpignorebyid-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-addgumpignorebyid-uoaddgumpignorebyidid--uoaddgumpignorebyidany"></a>
#### `UO.AddGumpIgnoreByID(id)` — `UO.AddGumpIgnoreByID(Any)`

**매개변수:** `id` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-2#helper-2a3188f0d83c8372).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "addgumpignorebyid": state.IgnoredGumpIds.Add(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addgumpignorebyserial"></a>

[Українська](UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [Русский](RU-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [English](EN-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [Français](FR-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [Italiano](IT-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [Español](ES-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [日本語](JA-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [한국어](KO-UO-Commands-01#entry-api-uo-addgumpignorebyserial)

<a name="entry-api-uo-addgumpignorebyserial-uoaddgumpignorebyserial"></a>
## UO.AddGumpIgnoreBySerial

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-addgumpignorebyserial-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.AddGumpIgnoreBySerial(object? serial);
```

`UO.GetGumpInfo`에서 사용하는 로컬 예외 목록에 serial gump를 추가합니다.

<a name="entry-api-uo-addgumpignorebyserial-매개변수"></a>
### 매개변수

- `serial`는 `UO.GetGumpInfo`을 반환하는 숫자 serial 검프입니다.

<a name="entry-api-uo-addgumpignorebyserial-반환값"></a>
### 반환값

`void`. serial을 추가해도 창이 닫히거나 서버가 처리했는지 확인하지 않습니다.

<a name="entry-api-uo-addgumpignorebyserial-동작"></a>
### 동작

<a name="entry-api-uo-addgumpignorebyserial-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-addgumpignorebyserial-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.AddGumpIgnoreBySerial");
UO.AddGumpIgnoreBySerial(1073741824);
```

<a name="entry-api-uo-addgumpignorebyserial-1-결과-uogetgumpinfo에서-serial-1073741824로-검프를-제거합니다---직접-스크립트"></a>
#### 1. 결과 UO.GetGumpInfo에서 serial 1073741824로 검프를 제거합니다. - 직접 스크립트

**매개변수와 실행 흐름:**

- 결과 UO.GetGumpInfo에서 serial 1073741824로 검프를 제거합니다.

```csharp
UO.AddGumpIgnoreBySerial(1073741824);
```

<a name="entry-api-uo-addgumpignorebyserial-2-변수에서-serial를-전달합니다---스크립트-기능"></a>
#### 2. 변수에서 serial를 전달합니다. - 스크립트 기능

**매개변수와 실행 흐름:**

- 변수에서 serial를 전달합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ignoredSerial = 1073741824;
    UO.AddGumpIgnoreBySerial(ignoredSerial);
    return null;
}
```

<a name="entry-api-uo-addgumpignorebyserial-3-getgumpinfo-출력에서-두-개의-serial-덩어리를-제거합니다---스크립트-클래스"></a>
#### 3. GetGumpInfo 출력에서 ​​두 개의 serial 덩어리를 제거합니다. - 스크립트 클래스

**매개변수와 실행 흐름:**

- GetGumpInfo 출력에서 ​​두 개의 serial 덩어리를 제거합니다.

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
        UO.AddGumpIgnoreBySerial(1073741824);
        UO.AddGumpIgnoreBySerial(1073741825);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addgumpignorebyserial-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-addgumpignorebyserial-uoaddgumpignorebyserialserial--uoaddgumpignorebyserialany"></a>
#### `UO.AddGumpIgnoreBySerial(serial)` — `UO.AddGumpIgnoreBySerial(Any)`

**매개변수:** `serial` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-7#helper-7f1675c567b2c112).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "addgumpignorebyserial": state.IgnoredGumpSerials.Add(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addignorelist"></a>

[Українська](UO-Commands-01#entry-api-uo-addignorelist) · [Русский](RU-UO-Commands-01#entry-api-uo-addignorelist) · [English](EN-UO-Commands-01#entry-api-uo-addignorelist) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addignorelist) · [Français](FR-UO-Commands-01#entry-api-uo-addignorelist) · [Italiano](IT-UO-Commands-01#entry-api-uo-addignorelist) · [Español](ES-UO-Commands-01#entry-api-uo-addignorelist) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addignorelist) · [日本語](JA-UO-Commands-01#entry-api-uo-addignorelist) · [한국어](KO-UO-Commands-01#entry-api-uo-addignorelist)

<a name="entry-api-uo-addignorelist-uoaddignorelist"></a>
## UO.AddIgnoreList

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-addignorelist-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.AddIgnoreList(object? list, object? @type);
void UO.AddIgnoreList(object? list, object? @type, object? color);
```

검색 시 건너뛰어야 하는 항목의 명명된 세트를 준비합니다. 예를 들어 금색을 선택하지 않거나 특정 색상의 항목을 선택하지 마세요. 규칙은 type 및 hue로 지정되므로 나중에 나타나는 개체를 포함하여 모든 적합한 개체에 적용됩니다. 설정 후 SelectIgnoreList를 통해 다이얼링을 활성화하세요.

<a name="entry-api-uo-addignorelist-매개변수"></a>
### 매개변수

- `list` — 비어 있지 않은 임의의 이름(예: "loot_skip") 이름은 대소문자를 구분하지 않습니다. 이는 아이템의 이름도, serial 컨테이너의 이름도, FindList의 이름도 아닙니다.
- `type` - 아이템의 그래픽/type 또는 body mobile. 예를 들어 0x0EED는 금, 0x0191은 여성 인체입니다. 숫자 또는 숫자 문자열("0x0EED", "3821"); -1/기타 부정/0xFFFF - 모든 type. 65535보다 큰 값은 허용되지 않습니다. 여러 type의 경우 여러 규칙을 추가하세요.
- `color` - 색조: 0 - 무색만, 0x0044 - 정확한 색상의 예; 부정 또는 0xFFFF - 모두. 65535보다 큰 값은 허용되지 않습니다. 추가에서 기본값은 1입니다. 하나의 규칙 내에서 유형과 hue은 AND 조건으로 연결됩니다. 다른 규칙 - 또는.

<a name="entry-api-uo-addignorelist-반환값"></a>
### 반환값

void - 값이 없습니다. var 결과 = 및 확인 =true 없이 별도의 줄에 사용하세요. 이 명령은 로컬 필터를 변경합니다. 항목 수를 반환하지 않으며 서버에 아무 것도 보내지 않습니다.

<a name="entry-api-uo-addignorelist-동작"></a>
### 동작

- 현재 선택된 목록에 관계없이 FIRST 인수로 지정된 목록에 추가합니다. 반복되는 수치적으로 동일한 쌍은 중복되지 않습니다.
- 명명된 목록에는 graphic/type + hue 규칙이 포함되어 있고 일반 Ignore에는 특정 serial 규칙이 포함되어 있습니다. 이들은 서로 다른 필터입니다. 검색이 지원되면 결합됩니다. 개체는 계속 표시되고 직접 UseObject/MoveItem에 액세스할 수 있습니다. 이는 Hide 또는 행위 금지가 아닙니다.
- 목록 이름은 대소문자를 구분하지 않습니다. 가장자리 공간이 제거됩니다. 하나의 명명된 목록이 활성화되어 있으며 초기에는 기본값입니다. AddIgnoreList는 자동으로 선택되지 않습니다. SelectIgnoreList("")은 명명된 필터만 비활성화합니다.
- 규칙은 추가된 후에 업로드된 항목을 포함하여 새로운 검색에 적용됩니다. 이미 수신된 배열과 이전 결과 FindCount는 새로운 검색이 이루어질 때까지 다시 계산되지 않습니다. 모든 것을 제외하려는 경우가 아니면 -1,-1 규칙이 있는 목록을 선택하지 마세요.
- 필터는 FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx 및 확장 선택 항목 GetMobiles, GetWorldItems, UseType을 고려합니다. WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true(제공된 경우)는 serial 및 type/hue를 모두 우회합니다. 인수가 없는 전체 열거형 GetContent/GetEquipment, GetWorldItems() 및 동사 FindMobile(human,near,...) 는 이러한 규칙을 사용하지 않습니다.
- GetIgnoreList는 명시적으로 추가된 serial만 반환합니다. 명명된 목록의 행은 이 배열에 포함되지 않습니다. IgnoreReset는 전체 serial 필터를 지우고, IgnoreOff(serial)는 하나의 serial-예외를 제거합니다. 명명된 규칙은 유지됩니다. 인수가 없는 ClearIgnoreList()는 두 보기를 모두 지웁니다.
- 상태는 클라이언트 프로필 스크립트의 일반 상태에 속합니다. 변경 사항은 이 상태의 다른 스크립트에 영향을 미칩니다. 설정은 저장된 스냅샷에 포함됩니다. 규칙을 변경한 후 다른 스크립트는 이미 이전에 찍은 스냅샷으로 검색을 수행할 수 있습니다. 다음 검색에서는 업데이트가 표시됩니다.

<a name="entry-api-uo-addignorelist-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-addignorelist-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.AddIgnoreList");
UO.AddIgnoreList("simple_skip", 0x0EED);
```

<a name="entry-api-uo-addignorelist-1-지상-탐색-시-모든-골드-스택-건너뛰기---직접-스크립트"></a>
#### 1. 지상 탐색 시 모든 골드 스택 건너뛰기 - 직접 스크립트

**매개변수와 실행 흐름:**

- loot_skip — 이름을 설정합니다. 누락된 색상은 hue를 의미합니다. FindType는 16진수 문자열 ID 또는 빈 문자열을 반환합니다. 여기서 결과는 next_loot에 저장되고 항목은 이동되지 않습니다. 토지를 검색하면 mobile도 찾을 수 있습니다.

```csharp
UO.AddIgnoreList("loot_skip", 0x0EED);
UO.SelectIgnoreList("loot_skip");
var item = UO.FindType(-1, -1, "ground");
if (Truth(item == ""))
{
    UO.Print("No unignored ground object found");
    return null;
}
UO.AddObject("next_loot", item);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addignorelist-2-한-가지-색상의-가운만-제외---스크립트-기능"></a>
#### 2. 한 가지 색상의 가운만 제외 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0x1F03 - graphic 로브; 0x0044는 보호된 색상의 예입니다. 또 다른 hue의 Robu 검색이 가능합니다. 이는 알려진 ID에 의한 직접적인 MoveItem가 아닌 필터링 검색을 통한 선택으로부터 보호됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddIgnoreList("keep_colored", 0x1F03, 0x0044);
    UO.SelectIgnoreList("keep_colored");
    var robe = UO.FindType(0x1F03, -1, "backpack");
    if (Truth(robe != ""))
    {
        UO.AddObject("candidate_robe", robe);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addignorelist-3-두-개의-독립적인-세트를-만들고-하나스크립트-클래스를-포함합니다"></a>
#### 3. 두 개의 독립적인 세트를 만들고 하나(스크립트 클래스)를 포함합니다.

**매개변수와 실행 흐름:**

- 규칙은 두 목록 모두에 저장됩니다. 금과 로브를 동시에 제외하려면 동일한 목록에 type를 모두 추가하세요.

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
        UO.AddIgnoreList("skip_gold", 0x0EED);
        UO.AddIgnoreList("skip_robes", 0x1F03);
        UO.SelectIgnoreList("skip_gold");
        UO.SelectIgnoreList("skip_robes");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addignorelist-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-addignorelist-uoaddignorelistlist-type--uoaddignorelistanyany"></a>
#### `UO.AddIgnoreList(list, type)` — `UO.AddIgnoreList(Any,Any)`

**매개변수:** `list` (Any), `type` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-5#helper-5c50aff578bce349).
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Add`](KO-Runtime-Helpers-5#helper-5ac2f359660a5324): `state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]), arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "addignorelist":

                    state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]),

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1);

                    break;
```

<a name="entry-api-uo-addignorelist-uoaddignorelistlist-type-color--uoaddignorelistanyanyany"></a>
#### `UO.AddIgnoreList(list, type, color)` — `UO.AddIgnoreList(Any,Any,Any)`

**매개변수:** `list` (Any), `type` (Any), `color` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-5#helper-5c50aff578bce349).
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Add`](KO-Runtime-Helpers-5#helper-5ac2f359660a5324): `state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]), arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "addignorelist":

                    state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]),

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addjournalignore"></a>

[Українська](UO-Commands-01#entry-api-uo-addjournalignore) · [Русский](RU-UO-Commands-01#entry-api-uo-addjournalignore) · [English](EN-UO-Commands-01#entry-api-uo-addjournalignore) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addjournalignore) · [Français](FR-UO-Commands-01#entry-api-uo-addjournalignore) · [Italiano](IT-UO-Commands-01#entry-api-uo-addjournalignore) · [Español](ES-UO-Commands-01#entry-api-uo-addjournalignore) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addjournalignore) · [日本語](JA-UO-Commands-01#entry-api-uo-addjournalignore) · [한국어](KO-UO-Commands-01#entry-api-uo-addjournalignore)

<a name="entry-api-uo-addjournalignore-uoaddjournalignore"></a>
## UO.AddJournalIgnore

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-addjournalignore-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.AddJournalIgnore(object? str);
```

ClassicUO 게임 로그 항목에 대한 로컬 텍스트 필터를 추가합니다.

<a name="entry-api-uo-addjournalignore-매개변수"></a>
### 매개변수

- `str` - 저널 항목의 텍스트에서 검색할 비어 있지 않은 텍스트 조각입니다.

<a name="entry-api-uo-addjournalignore-반환값"></a>
### 반환값

`void`. 이 명령은 일치 항목 수를 반환하지 않습니다.

<a name="entry-api-uo-addjournalignore-동작"></a>
### 동작

- 텍스트가 가장자리에서 잘립니다. 빈 줄이 추가되지 않습니다. 레코드를 확인할 때 하위 문자열 검색은 대소문자를 구분하지 않고 수행됩니다. 일치하는 항목은 클라이언트 로그에 로컬로 숨겨집니다. 서버가 필터를 받지 못합니다. `UO.ClearJournalIgnore()` 추가된 모든 텍스트 필터를 지웁니다. 이미 표시된 항목은 지워도 복원되지 않습니다.

<a name="entry-api-uo-addjournalignore-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-addjournalignore-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.AddJournalIgnore");
UO.AddJournalIgnore("You see");
```

<a name="entry-api-uo-addjournalignore-1-이-문구가-포함된-새-게시물을-숨깁니다---직접-스크립트"></a>
#### 1. 이 문구가 포함된 새 게시물을 숨깁니다. - 직접 스크립트

**매개변수와 실행 흐름:**

- 이 문구가 포함된 새 게시물을 숨깁니다.

```csharp
UO.AddJournalIgnore("You see");
```

<a name="entry-api-uo-addjournalignore-2-필터는-대소문자를-구분하지-않는-하위-문자열을-검색합니다---스크립트-기능"></a>
#### 2. 필터는 대소문자를 구분하지 않는 하위 문자열을 검색합니다. - 스크립트 기능

**매개변수와 실행 흐름:**

- 필터는 대소문자를 구분하지 않는 하위 문자열을 검색합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var phrase = "vendor";
    UO.AddJournalIgnore(phrase);
    return null;
}
```

<a name="entry-api-uo-addjournalignore-3-여러-통화를-하면-독립적인-텍스트-필터가-추가됩니다---스크립트-클래스"></a>
#### 3. 여러 통화를 하면 독립적인 텍스트 필터가 추가됩니다. - 스크립트 클래스

**매개변수와 실행 흐름:**

- 여러 통화를 하면 독립적인 텍스트 필터가 추가됩니다.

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
        UO.AddJournalIgnore("You see");
        UO.AddJournalIgnore("vendor");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addjournalignore-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-addjournalignore-uoaddjournalignorestr--uoaddjournalignoreany"></a>
#### `UO.AddJournalIgnore(str)` — `UO.AddJournalIgnore(Any)`

**매개변수:** `str` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-0#helper-00bbd67be8deef42).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddJournalIgnore`](KO-Runtime-Helpers-1#helper-18f04ebe48a83b58): `bridge.AddJournalIgnore(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "addjournalignore": bridge.AddJournalIgnore(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addobject"></a>

[Українська](UO-Commands-01#entry-api-uo-addobject) · [Русский](RU-UO-Commands-01#entry-api-uo-addobject) · [English](EN-UO-Commands-01#entry-api-uo-addobject) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addobject) · [Français](FR-UO-Commands-01#entry-api-uo-addobject) · [Italiano](IT-UO-Commands-01#entry-api-uo-addobject) · [Español](ES-UO-Commands-01#entry-api-uo-addobject) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addobject) · [日本語](JA-UO-Commands-01#entry-api-uo-addobject) · [한국어](KO-UO-Commands-01#entry-api-uo-addobject)

<a name="entry-api-uo-addobject-uoaddobject"></a>
## UO.AddObject

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-addobject-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.AddObject(object? name);
void UO.AddObject(object? name, object? objectRawId);
```

나중에 스크립트에서 사용할 수 있도록 명명된 serial 개체를 저장합니다. 두 개의 인수 형식은 개체를 즉시 지정합니다. 단일 인수는 커서로 개체를 선택하도록 트리거합니다.

<a name="entry-api-uo-addobject-매개변수"></a>
### 매개변수

- `name`는 런타임에 객체를 사용할 수 있는 비어 있지 않은 이름입니다.
- `objectRawId` - serial 또는 이미 저장된 개체 이름입니다. 단일 인수 오버로드는 이 매개 변수를 허용하지 않지만 대신 개체 선택을 요청합니다.

<a name="entry-api-uo-addobject-반환값"></a>
### 반환값

`void`. 이름별로 개체를 읽어서 저장된 바인딩을 확인하세요. 호출이 serial로 반환되지 않습니다.

<a name="entry-api-uo-addobject-동작"></a>
### 동작

- 두 개의 인수가 주어지면 런타임은 `objectRawId`를 확인하고 serial를 `name` 아래에 저장합니다. 하나의 인수를 사용하여 클라이언트는 개체 선택을 요청합니다. 즉, 항목 또는 mobile이 선택되지만 카드 셀은 선택되지 않습니다. 선택하기 전에 동일한 이름의 이전 바인딩이 삭제됩니다. 커서를 취소하거나 잃어도 커서가 복원되지 않습니다.

<a name="entry-api-uo-addobject-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-addobject-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.AddObject");
UO.AddObject("target");
```

<a name="entry-api-uo-addobject-1-알려진-항목의-serial를-편리한-이름으로-저장하세요---직접-스크립트"></a>
#### 1. 알려진 항목의 serial를 편리한 이름으로 저장하세요. - 직접 스크립트

**매개변수와 실행 흐름:**

- 알려진 항목의 serial를 편리한 이름으로 저장하세요.

```csharp
UO.AddObject("supplyBox", "0x40012345");
```

<a name="entry-api-uo-addobject-2-항목-선택을-요청하거나-커서로-mobile를-누르고-대상-이름을-지정합니다---스크립트-기능"></a>
#### 2. 항목 선택을 요청하거나 커서로 mobile를 누르고 대상 이름을 지정합니다. - 스크립트 기능

**매개변수와 실행 흐름:**

- 항목 선택을 요청하거나 커서로 mobile를 누르고 대상 이름을 지정합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddObject("target");
    return null;
}
```

<a name="entry-api-uo-addobject-3-이름을-다시-저장하면-바인딩이-새-serial로-대체됩니다---스크립트-클래스"></a>
#### 3. 이름을 다시 저장하면 바인딩이 새 serial로 대체됩니다. - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이름을 다시 저장하면 바인딩이 새 serial로 대체됩니다.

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
        var selectedSerial = "0x40012345";
        UO.AddObject("supplyBox", selectedSerial);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addobject-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-addobject-uoaddobjectname--uoaddobjectstring"></a>
#### `UO.AddObject(name)` — `UO.AddObject(String)`

**매개변수:** `name` (String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.AddObject`](KO-Runtime-Helpers-8#helper-812cbe9bfc200785).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"What is {name}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddObject`](KO-Runtime-Helpers-B#helper-bae4387b6e5cc548): `bridge.AddObject(name)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void AddObject(string name)

        {

            SystemMessage($"What is {name}");

            bridge.AddObject(name);

        }
```

<a name="entry-api-uo-addobject-uoaddobjectname-objectrawid--uoaddobjectanyany"></a>
#### `UO.AddObject(name, objectRawId)` — `UO.AddObject(Any,Any)`

**매개변수:** `name` (Any), `objectRawId` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.AddObject`](KO-Runtime-Helpers-C#helper-c27bb2a862356f8d).
- [`InjectionScript.Runtime.InjectionApiUO.ObjectChecked`](KO-Runtime-Helpers-E#helper-e3fd377b33eb7902): `ObjectChecked(objectRawId, id => AddObject((string)name, id))`.
- [`InjectionScript.Runtime.InjectionApiUO.AddObject`](KO-Runtime-Helpers-9#helper-9d48ce1df5038f82): `AddObject((string)name, id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void AddObject(InjectionValue name, InjectionValue objectRawId) 

            => ObjectChecked(objectRawId, id => AddObject((string)name, id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addrecall"></a>

[Українська](UO-Commands-01#entry-api-uo-addrecall) · [Русский](RU-UO-Commands-01#entry-api-uo-addrecall) · [English](EN-UO-Commands-01#entry-api-uo-addrecall) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addrecall) · [Français](FR-UO-Commands-01#entry-api-uo-addrecall) · [Italiano](IT-UO-Commands-01#entry-api-uo-addrecall) · [Español](ES-UO-Commands-01#entry-api-uo-addrecall) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addrecall) · [日本語](JA-UO-Commands-01#entry-api-uo-addrecall) · [한국어](KO-UO-Commands-01#entry-api-uo-addrecall)

<a name="entry-api-uo-addrecall-uoaddrecall"></a>
## UO.AddRecall

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-addrecall-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.AddRecall(object? bookSerial);
```

<a name="entry-api-uo-addrecall-매개변수"></a>
### 매개변수

- `bookSerial`는 호환 스크립트가 레거시 목록 항목으로 저장하는 식별자 값입니다. 런타임은 전달된 값을 문자열로 직렬화합니다.

<a name="entry-api-uo-addrecall-반환값"></a>
### 반환값

`void`. 호출은 결과를 반환하지 않으며 책이 있는지 확인하지 않습니다.

<a name="entry-api-uo-addrecall-동작"></a>
### 동작

- 값은 현재 런타임 상태의 목록 `AddRecall`에 추가됩니다. ClassicUO에서 이 호환성 목록 자체는 게임 명령을 보내지 않으며 읽을 수 있는 문서화된 공개 getter가 없습니다.

<a name="entry-api-uo-addrecall-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-addrecall-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.AddRecall");
UO.AddRecall("0x40012345");
```

<a name="entry-api-uo-addrecall-1-값을-호환성-데이터로-저장하고-recall을-실행하지-마십시오---직접-스크립트"></a>
#### 1. 값을 호환성 데이터로 저장하고 Recall을 실행하지 마십시오. - 직접 스크립트

**매개변수와 실행 흐름:**

- 값을 호환성 데이터로 저장하고 Recall을 실행하지 마십시오.

```csharp
UO.AddRecall("0x40012345");
```

<a name="entry-api-uo-addrecall-2-문자열-변수를-통해-식별자를-전달합니다---스크립트-기능"></a>
#### 2. 문자열 변수를 통해 식별자를 전달합니다. - 스크립트 기능

**매개변수와 실행 흐름:**

- 문자열 변수를 통해 식별자를 전달합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bookSerial = "0x40012345";
    UO.AddRecall(bookSerial);
    return null;
}
```

<a name="entry-api-uo-addrecall-3-각-호출은-현재-런타임의-addrecall에-별도의-항목을-추가합니다---스크립트-클래스"></a>
#### 3. 각 호출은 현재 런타임의 AddRecall에 별도의 항목을 추가합니다. - 스크립트 클래스

**매개변수와 실행 흐름:**

- 각 호출은 현재 런타임의 AddRecall에 별도의 항목을 추가합니다.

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
        UO.AddRecall("0x40012345");
        UO.AddRecall("0x40012346");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addrecall-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-addrecall-uoaddrecallbookserial--uoaddrecallany"></a>
#### `UO.AddRecall(bookSerial)` — `UO.AddRecall(Any)`

**매개변수:** `bookSerial` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-B#helper-b5b1904f13e472a5).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](KO-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addstep"></a>

<a name="entry-api-uo-addstep-uoaddstep"></a>
## UO.AddStep

[Українська](UO-Topic-movement#uo-addstep) · [Русский](RU-UO-Topic-movement#uo-addstep) · [English](EN-UO-Topic-movement#uo-addstep) · [Deutsch](DE-UO-Topic-movement#uo-addstep) · [Français](FR-UO-Topic-movement#uo-addstep) · [Italiano](IT-UO-Topic-movement#uo-addstep) · [Español](ES-UO-Topic-movement#uo-addstep) · [繁體中文](ZH-TW-UO-Topic-movement#uo-addstep) · [日本語](JA-UO-Topic-movement#uo-addstep) · [한국어](KO-UO-Topic-movement#uo-addstep)

<a name="entry-api-uo-addstep-uo-addstep-c-시그니처"></a>
<a name="entry-api-uo-addstep-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.AddStep(object? directions);
```

<a name="entry-api-uo-addstep-uo-addstep-매개변수"></a>
<a name="entry-api-uo-addstep-매개변수"></a>
### 매개변수

- `directions`는 런타임이 텍스트로 변환하고 호환성 목록 `AddStep`에 추가하는 값입니다. 방향 자체는 해석할 수 없습니다.

<a name="entry-api-uo-addstep-uo-addstep-반환값"></a>
<a name="entry-api-uo-addstep-반환값"></a>
### 반환값

`void`. 호출은 값을 반환하지 않으며 이동을 확인하지 않습니다.

<a name="entry-api-uo-addstep-uo-addstep-동작"></a>
<a name="entry-api-uo-addstep-동작"></a>
### 동작

- 각 호출은 현재 런타임 상태의 목록 `AddStep`에 인수의 문자열 표현을 추가합니다. 이 레거시 항목은 모션 명령을 보내지 않으며 현재 구현에는 공개 getter가 없습니다.

<a name="entry-api-uo-addstep-uo-addstep-독립-실행-c-스크립트"></a>
<a name="entry-api-uo-addstep-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-addstep-uo-addstep-간단한-예제"></a>
<a name="entry-api-uo-addstep-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.AddStep");
UO.AddStep(2);
```

<a name="entry-api-uo-addstep-uo-addstep-1-레거시-목록에-값을-씁니다-캐릭터가-움직이지-않습니다---직접-스크립트"></a>
<a name="entry-api-uo-addstep-1-레거시-목록에-값을-씁니다-캐릭터가-움직이지-않습니다---직접-스크립트"></a>
#### 1. 레거시 목록에 값을 씁니다. 캐릭터가 움직이지 않습니다. - 직접 스크립트

**매개변수와 실행 흐름:**

- 레거시 목록에 값을 씁니다. 캐릭터가 움직이지 않습니다.

```csharp
UO.AddStep(2);
```

<a name="entry-api-uo-addstep-uo-addstep-2-텍스트-값-전달-방향으로-실행되지-않고-레코드로-저장됩니다---스크립트-기능"></a>
<a name="entry-api-uo-addstep-2-텍스트-값-전달-방향으로-실행되지-않고-레코드로-저장됩니다---스크립트-기능"></a>
#### 2. 텍스트 값 전달: 방향으로 실행되지 않고 레코드로 저장됩니다. - 스크립트 기능

**매개변수와 실행 흐름:**

- 텍스트 값 전달: 방향으로 실행되지 않고 레코드로 저장됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var legacyValue = "east";
    UO.AddStep(legacyValue);
    return null;
}
```

<a name="entry-api-uo-addstep-uo-addstep-3-각-호출은-현재-런타임의-addstep에-별도의-항목을-추가합니다---스크립트-클래스"></a>
<a name="entry-api-uo-addstep-3-각-호출은-현재-런타임의-addstep에-별도의-항목을-추가합니다---스크립트-클래스"></a>
#### 3. 각 호출은 현재 런타임의 AddStep에 별도의 항목을 추가합니다. - 스크립트 클래스

**매개변수와 실행 흐름:**

- 각 호출은 현재 런타임의 AddStep에 별도의 항목을 추가합니다.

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
        UO.AddStep(1);
        UO.AddStep(2);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addstep-uo-addstep-명령-구현"></a>
<a name="entry-api-uo-addstep-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-addstep-uo-addstep-uoaddstepdirections--uoaddstepany"></a>
<a name="entry-api-uo-addstep-uoaddstepdirections--uoaddstepany"></a>
#### `UO.AddStep(directions)` — `UO.AddStep(Any)`

**매개변수:** `directions` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-1#helper-17111d5c209122e5).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](KO-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-addstep-uo-alwaysrun"></a>


<a name="entry-api-uo-addtojournal"></a>

[Українська](UO-Commands-01#entry-api-uo-addtojournal) · [Русский](RU-UO-Commands-01#entry-api-uo-addtojournal) · [English](EN-UO-Commands-01#entry-api-uo-addtojournal) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addtojournal) · [Français](FR-UO-Commands-01#entry-api-uo-addtojournal) · [Italiano](IT-UO-Commands-01#entry-api-uo-addtojournal) · [Español](ES-UO-Commands-01#entry-api-uo-addtojournal) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addtojournal) · [日本語](JA-UO-Commands-01#entry-api-uo-addtojournal) · [한국어](KO-UO-Commands-01#entry-api-uo-addtojournal)

<a name="entry-api-uo-addtojournal-uoaddtojournal"></a>
## UO.AddToJournal

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-addtojournal-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.AddToJournal(object? text);
```

스크립트 진행 또는 중지 조건에 대한 로컬 메시지를 표시합니다. 보시다시피 다른 플레이어는 아닙니다.

<a name="entry-api-uo-addtojournal-매개변수"></a>
### 매개변수

<a name="entry-api-uo-addtojournal-반환값"></a>
### 반환값

반환 유형이 `void`인 메서드에 대한 호출은 독립 실행형 문 C#로 작성됩니다. 결과를 할당하거나 확인할 수 없습니다. 명세서를 작성한다고 해서 게임 서버의 확인이 이루어지는 것은 아닙니다.

<a name="entry-api-uo-addtojournal-동작"></a>
### 동작

- 메시지는 게임창 좌측하단과 로컬로그로 이동합니다. 출력 IDE에서 사본을 사용할 수 있습니다. 관리자의 일반 로그에서 스크립트 메시지 필터를 활성화하면 게임 창 없이 항목을 사용할 수 있습니다. 서버 시스템 메시지 필터는 그러한 레코드를 선택하지 않습니다. 네트워크 음성 패킷이 전송되지 않습니다. 머리 위의 비문에는 UO.CharPrint이 있습니다.
- `UO.Print`는 게임 메시지 로그에 새 항목을 추가합니다. 먼저 원하는 검색 문자열/결과를 읽거나 저장한 다음 진단 메시지를 기록합니다. 빠른 루프에서는 모든 반복이 아닌 변경 사항이 발생할 때 메시지를 기록합니다.
- 이 스크립트 런타임의 시스템 메시지 색상이 사용됩니다. 처음에는 0x0440, 변경됨 UO.ConColor. 이것은 로컬 항목입니다. 명령 이름은 서버로 보내는 것을 의미하지 않습니다.
- [UO.Print](KO-UO-Commands-21#entry-api-uo-print) · [UO.CharPrint](KO-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](KO-UO-Commands-22#entry-api-uo-say) · [UO.ConColor](KO-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-addtojournal-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-addtojournal-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.AddToJournal");
UO.AddToJournal("Script started");
```

<a name="entry-api-uo-addtojournal-1-간략한-보고서---직접-스크립트"></a>
#### 1. 간략한 보고서 - 직접 스크립트

**매개변수와 실행 흐름:**

- 처리됨=12 — 이미 처리된 항목의 데모 수입니다. Convert.ToString를 문자열로 변환합니다. 이 예에서는 숫자만 보고합니다. 객체 자체를 전송하지는 않습니다.

```csharp
var processed = 12;
UO.AddToJournal("Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-addtojournal-2-과부하-경고---스크립트-기능"></a>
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
        UO.AddToJournal("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addtojournal-3-중량-변경만-보고---스크립트-클래스"></a>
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
            UO.AddToJournal("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addtojournal-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-addtojournal-uoaddtojournaltext--uoaddtojournalany"></a>
#### `UO.AddToJournal(text)` — `UO.AddToJournal(Any)`

**매개변수:** `text` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-6#helper-6a597fd08c5390b6).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "addtojournal":

                case "addtosystemjournal":

                case "clientprint":

                    SystemMessage(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addtosystemjournal"></a>

[Українська](UO-Commands-01#entry-api-uo-addtosystemjournal) · [Русский](RU-UO-Commands-01#entry-api-uo-addtosystemjournal) · [English](EN-UO-Commands-01#entry-api-uo-addtosystemjournal) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addtosystemjournal) · [Français](FR-UO-Commands-01#entry-api-uo-addtosystemjournal) · [Italiano](IT-UO-Commands-01#entry-api-uo-addtosystemjournal) · [Español](ES-UO-Commands-01#entry-api-uo-addtosystemjournal) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addtosystemjournal) · [日本語](JA-UO-Commands-01#entry-api-uo-addtosystemjournal) · [한국어](KO-UO-Commands-01#entry-api-uo-addtosystemjournal)

<a name="entry-api-uo-addtosystemjournal-uoaddtosystemjournal"></a>
## UO.AddToSystemJournal

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-addtosystemjournal-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.AddToSystemJournal(object? text);
```

스크립트 진행 또는 중지 조건에 대한 로컬 메시지를 표시합니다. 보시다시피 다른 플레이어는 아닙니다.

<a name="entry-api-uo-addtosystemjournal-매개변수"></a>
### 매개변수

<a name="entry-api-uo-addtosystemjournal-반환값"></a>
### 반환값

반환 유형이 `void`인 메서드에 대한 호출은 독립 실행형 문 C#로 작성됩니다. 결과를 할당하거나 확인할 수 없습니다. 명세서를 작성한다고 해서 게임 서버의 확인이 이루어지는 것은 아닙니다.

<a name="entry-api-uo-addtosystemjournal-동작"></a>
### 동작

- 메시지는 게임창 좌측하단과 로컬로그로 이동합니다. 출력 IDE에서 사본을 사용할 수 있습니다. 관리자의 일반 로그에서 스크립트 메시지 필터를 활성화하면 게임 창 없이 항목을 사용할 수 있습니다. 서버 시스템 메시지 필터는 그러한 레코드를 선택하지 않습니다. 네트워크 음성 패킷이 전송되지 않습니다. 머리 위의 비문에는 UO.CharPrint이 있습니다.
- `UO.Print`는 게임 메시지 로그에 새 항목을 추가합니다. 먼저 원하는 검색 문자열/결과를 읽거나 저장한 다음 진단 메시지를 기록합니다. 빠른 루프에서는 모든 반복이 아닌 변경 사항이 발생할 때 메시지를 기록합니다.
- 이 스크립트 런타임의 시스템 메시지 색상이 사용됩니다. 처음에는 0x0440, 변경됨 UO.ConColor. 이것은 로컬 항목입니다. 명령 이름은 서버로 보내는 것을 의미하지 않습니다.
- [UO.Print](KO-UO-Commands-21#entry-api-uo-print) · [UO.CharPrint](KO-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](KO-UO-Commands-22#entry-api-uo-say) · [UO.ConColor](KO-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-addtosystemjournal-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-addtosystemjournal-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.AddToSystemJournal");
UO.AddToSystemJournal("Script started");
```

<a name="entry-api-uo-addtosystemjournal-1-간략한-보고서---직접-스크립트"></a>
#### 1. 간략한 보고서 - 직접 스크립트

**매개변수와 실행 흐름:**

- 처리됨=12 — 이미 처리된 항목의 데모 수입니다. Convert.ToString를 문자열로 변환합니다. 이 예에서는 숫자만 보고합니다. 객체 자체를 전송하지는 않습니다.

```csharp
var processed = 12;
UO.AddToSystemJournal("Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-addtosystemjournal-2-과부하-경고---스크립트-기능"></a>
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
        UO.AddToSystemJournal("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addtosystemjournal-3-중량-변경만-보고---스크립트-클래스"></a>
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
            UO.AddToSystemJournal("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addtosystemjournal-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-addtosystemjournal-uoaddtosystemjournaltext--uoaddtosystemjournalany"></a>
#### `UO.AddToSystemJournal(text)` — `UO.AddToSystemJournal(Any)`

**매개변수:** `text` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-E#helper-ebbffb998462ea08).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "addtojournal":

                case "addtosystemjournal":

                case "clientprint":

                    SystemMessage(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addtosystemjournalex"></a>

[Українська](UO-Commands-01#entry-api-uo-addtosystemjournalex) · [Русский](RU-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [English](EN-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [Français](FR-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [Italiano](IT-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [Español](ES-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [日本語](JA-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [한국어](KO-UO-Commands-01#entry-api-uo-addtosystemjournalex)

<a name="entry-api-uo-addtosystemjournalex-uoaddtosystemjournalex"></a>
## UO.AddToSystemJournalEx

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-addtosystemjournalex-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.AddToSystemJournalEx(object? text, object? textColor, object? bgColor, object? fontSize, object? fontName);
```

게임 창에 로컬 라인을 출력하고 지정된 디자인의 대략적인 표시를 기록합니다. 구별 가능한 스크립트 진단 메시지에 유용합니다.

<a name="entry-api-uo-addtosystemjournalex-매개변수"></a>
### 매개변수

- `textColor` — UO hue가 아닌 0xRRGGBB 형식의 텍스트 색상입니다. 알파 채널은 사용되지 않습니다. 예 0xFF8800 - 주황색; 엔진은 UO 팔레트에서 가장 가까운 색상을 선택합니다.
- `bgColor` - 음수 - 기본 배경; 음수가 아닌 - RGB 0xRRGGBB. 요청한 배경은 IDE의 출력에 기록되지만 게임 창에는 선 뒤에 별도의 색상이 지정된 사각형이 그려지지 않습니다.
- `fontSize` — 요청된 크기(포인트): <= 0 값이 10로 대체된 다음 4..72 범위가 적용됩니다. 게임 글꼴 번호는 (크기 + 1) / 3로 정수로 계산됩니다. 게임 창에는 정확한 바탕 화면 크기가 없습니다.
- `fontName` — 출력 IDE에 디자인 정보를 쓰는 글꼴 이름입니다. 가장자리 주변의 공백이 제거됩니다. 빈 값은 Consolas를 의미합니다. 이 명령은 임의의 Windows 글꼴을 게임 창에 로드하지 않습니다.

<a name="entry-api-uo-addtosystemjournalex-반환값"></a>
### 반환값

반환 유형이 `void`인 메서드에 대한 호출은 독립 실행형 문 C#로 작성됩니다. 결과를 할당하거나 확인할 수 없습니다. 명세서를 작성한다고 해서 게임 서버의 확인이 이루어지는 것은 아닙니다.

<a name="entry-api-uo-addtosystemjournalex-동작"></a>
### 동작

- 다섯 가지 인수(Text, TextColor, BGColor, FontSize, FontName)가 모두 필요합니다. 텍스트는 로컬로 표시됩니다. IDE에서는 요청하신 디자인이 추가로 저장됩니다. 배경색과 글꼴 이름은 디자인 단서이므로 정확하게 재현되지는 않습니다. ConColor는 명시적으로 전달된 RGB를 변경하지 않습니다.
- 메시지는 게임창 좌측하단과 로컬로그로 이동합니다. 출력 IDE에서 사본을 사용할 수 있습니다. 관리자의 일반 로그에서 스크립트 메시지 필터를 활성화하면 게임 창 없이 항목을 사용할 수 있습니다. 서버 시스템 메시지 필터는 그러한 레코드를 선택하지 않습니다. 네트워크 음성 패킷이 전송되지 않습니다. 머리 위의 비문에는 UO.CharPrint이 있습니다.
- [UO.Print](KO-UO-Commands-21#entry-api-uo-print) · [UO.CharPrint](KO-UO-Commands-03#entry-api-uo-charprint) · [UO.ClientPrintEx](KO-UO-Commands-04#entry-api-uo-clientprintex) · [UO.AddToSystemJournalEx](KO-UO-Commands-01#entry-api-uo-addtosystemjournalex)

<a name="entry-api-uo-addtosystemjournalex-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-addtosystemjournalex-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.AddToSystemJournalEx");
UO.AddToSystemJournalEx("Route started", 0xFF8800, -1, 12, "Consolas");
```

<a name="entry-api-uo-addtosystemjournalex-1-uoaddtosystemjournalex---1---직접-스크립트"></a>
#### 1. UO.AddToSystemJournalEx - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- 주황색 메시지, 기본 배경 - 1, 크기 12: 게임 글꼴이 4가 됩니다. Consolas는 IDE 정보에 저장됩니다. 게임 팔레트로 인해 색상이 정확한 RGB와 다를 수 있습니다.

```csharp
UO.AddToSystemJournalEx("Route started", 0xFF8800, -1, 12, "Consolas");
```

<a name="entry-api-uo-addtosystemjournalex-2-uoaddtosystemjournalex--2--스크립트-기능"></a>
#### 2. UO.AddToSystemJournalEx — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- 0x112233의 양수 BGColor 값은 IDE에 백그라운드 요청을 저장합니다. FontSize=0 10가 사용되는 경우 빈 FontName가 Consolas가 됩니다. 게임 창에서는 이 매개변수에 따라 배경이 칠해지지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddToSystemJournalEx("Formatting details", 0x33AAFF, 0x112233, 0, "");
    return null;
}
```

<a name="entry-api-uo-addtosystemjournalex-3-uoaddtosystemjournalex---3---시나리오-수업"></a>
#### 3. UO.AddToSystemJournalEx - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- ReportCount는 완전히 선언된 절차입니다. 수량의 변화만 보고하며, 증가하는 경우 녹색 RGB을 선택하고 감소하는 경우 빨간색을 선택합니다. 다음 비교를 위해 새 수량을 반환합니다. 결과는 AddToSystemJournalEx가 아닌 ReportCount에 속합니다.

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
        var previous = 10;
        previous = ReportCount(previous, 12);
        return null;
    }

    dynamic ReportCount(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            var textColor = 0xCC3333;
            if (Truth(current > previous))
            {
                textColor = 0x33AA66;
            }

            UO.AddToSystemJournalEx("Count: " + Convert.ToString(current), textColor, -1, 10, "Consolas");
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addtosystemjournalex-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-addtosystemjournalex-uoaddtosystemjournalextext-textcolor-bgcolor-fontsize-fontname--uoaddtosystemjournalexanyanyanyanyany"></a>
#### `UO.AddToSystemJournalEx(text, textColor, bgColor, fontSize, fontName)` — `UO.AddToSystemJournalEx(Any,Any,Any,Any,Any)`

**매개변수:** `text` (Any), `textColor` (Any), `bgColor` (Any), `fontSize` (Any), `fontName` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-C#helper-cefdce47724a7b30).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintFormattedJournal`](KO-Runtime-Helpers-8#helper-8981d83be496a9f8): `bridge.PrintFormattedJournal(Text(0), Arg(1), Arg(2), Arg(3), Text(4))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "addtosystemjournalex":

                    bridge.PrintFormattedJournal(Text(0), Arg(1), Arg(2), Arg(3), Text(4)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addtype"></a>

[Українська](UO-Commands-01#entry-api-uo-addtype) · [Русский](RU-UO-Commands-01#entry-api-uo-addtype) · [English](EN-UO-Commands-01#entry-api-uo-addtype) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addtype) · [Français](FR-UO-Commands-01#entry-api-uo-addtype) · [Italiano](IT-UO-Commands-01#entry-api-uo-addtype) · [Español](ES-UO-Commands-01#entry-api-uo-addtype) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addtype) · [日本語](JA-UO-Commands-01#entry-api-uo-addtype) · [한국어](KO-UO-Commands-01#entry-api-uo-addtype)

<a name="entry-api-uo-addtype-uoaddtype"></a>
## UO.AddType

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-addtype-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.AddType(object? name);
void UO.AddType(object? name, object? @type);
```

항목 또는 본문 그래픽 유형 mobile에 대한 친숙한 이름을 저장합니다. 예를 들어, UO.AddType("bandage", 0x0E21) 뒤에는 각 줄에 숫자 type를 반복하지 않고도 "bandage"라는 이름을 통해 bandages를 검색하거나 사용할 수 있습니다. 이는 이름 설정 → 그래픽 매핑이며, 항목을 생성하거나 특정 항목을 기억하는 것이 아닙니다(ID).

<a name="entry-api-uo-addtype-매개변수"></a>
### 매개변수

- `name` - 따옴표로 묶인 필수 문자열 - 유형 이름. 가장자리 공간은 제거되며 대소문자는 중요하지 않습니다. "Bandage"와 "bandage"는 하나의 항목입니다. 빈 문자열, 숫자 이름, 임의의 단어, 문자 | 및 제어 문자는 금지됩니다. 이는 새 변수나 UO 명령이 아닌 매개변수 값입니다. 후속 호출에도 따옴표가 필요합니다.
- `type` - 선택 사항 int 0..65535: 그래픽/type(예: 0x0E21 또는 3617). 10진수/16진수 숫자 또는 이미 저장된 유형의 이름이 포함된 문자열이 허용됩니다. 후자는 현재 번호를 복사하고 이름 간의 연결을 생성하지 않습니다. 0x40001001 형식의 ID, 음수, 분수 및 알 수 없는 이름은 허용되지 않습니다. 인수가 없으면 선택 커서가 나타납니다. 컨테이너 내부를 포함하여 로드된 항목을 클릭하거나 mobile를 클릭합니다. 선택한 개체의 그래픽이 저장됩니다. 지표면과 정적 타일은 적합하지 않습니다.

<a name="entry-api-uo-addtype-반환값"></a>
### 반환값

void - 반환 값이 없습니다. var 결과 = 및 true/1와의 비교 없이 별도의 줄에 작성합니다. 이 명령은 선택한 type, serial 또는 성공 플래그를 반환하지 않습니다. 마우스로 취소하면 이전 항목이 유지됩니다. 이전에 이름이 없으면 정의되지 않은 상태로 유지됩니다. 일반적인 취소 후에 스크립트의 다음 줄이 실행되므로 사용자가 확실히 새 항목을 선택했다고 가정하고 작업을 자동으로 트리거하지 마세요.

<a name="entry-api-uo-addtype-동작"></a>
### 동작

- AddType(name, type) 형식은 커서나 네트워크 작업 없이 즉시 번호를 저장합니다. 동일한 이름의 반복이 해당 유형을 대체합니다. 잘못된 값은 이전 항목을 파괴하지 않습니다. AddType(이름) 양식이 선택을 기다리고 있습니다. Esc, 커서를 다른 작업으로 바꾸거나 부적절한 대상으로 인해 항목이 변경되지 않고 그대로 유지됩니다. 스크립트를 강제로 중지하면 대기가 중단되고 해당 대기에 속한 커서만 해제됩니다.
- 유형 이름은 AddObject와 별도로 유지됩니다. 동일한 단어가 FindType에서는 type을, UseObject에서는 serial를 나타낼 수 있습니다. AddType("공급", 0x0E21) 자체만으로는 UseObject("공급")이 유효하지 않습니다. 특정 항목의 경우 AddObject/GetSerial를 사용하세요. 항목군 - AddType 및 매개변수 type.
- 이름은 매개변수 type FindType(모든 형식), FindTypeEx, FindTypesArrayEx, FindList, FindNotoriety, GetWorldItems, UseType, UseFromGround, Count, CountGround, CountEx, EquipT, WaitTargetType, WaitTargetGround 및 WaitTargetObjectType. GetMobiles/FindAnyType/WaitTarget 유형의 마스크에서는 |를 통해 이름을 결합할 수 있습니다. 또는 배열; 악명에 대한 규칙은 별도로 유지됩니다. 인간/가까운 단어 및 기타 FindMobile 필터는 재정의되지 않습니다.
- 그래픽만 저장되며 색상, 수량, 컨테이너, 항목 이름, 레이어 또는 속성은 저장되지 않습니다. 색상이 다른 동일한 유형의 두 항목은 검색 시 별도의 색상이 필요합니다. 항목은 항목이 현재 존재하는지, 사용 가능한지 또는 서버가 해당 작업을 허용하는지 확인하지 않습니다.

<a name="entry-api-uo-addtype-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-addtype-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.AddType");
UO.AddType("my_tool");
```

<a name="entry-api-uo-addtype-1-발견된-금-더미-하나-올리기---직접-스크립트"></a>
#### 1. 발견된 금 더미 하나 올리기 - 직접 스크립트

**매개변수와 실행 흐름:**

- gold_stack - 이름; 0x0EED – 그래픽 골드. FindType: -1 - 모든 색상, ground - 지구, 2 - 검색 반경. 문자열 serial 또는 빈 문자열이 반환됩니다.
- MoveItem는 발견된 serial, 전체 스택에 대한 0, 그리고 대상으로 backpack를 받습니다. 이것은 반경 내 모든 스택이 아닌 하나의 스택입니다. 전송 가능 여부와 실제 결과는 서버에 따라 다릅니다. 유형 정의 자체에는 아무것도 포함되지 않습니다.

```csharp
UO.AddType("gold_stack", 0x0EED);
var item = UO.FindType("gold_stack", -1, "ground", 2);
if (Truth(item == ""))
{
    UO.Print("No loaded gold stack within 2 tiles");
    return null;
}
var moved = UO.MoveItem(item, 0, "backpack");
if (Truth(moved == 0))
{
    UO.Print("Move request failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addtype-2-체력이-낮을-때만-붕대를-사용하세요---스크립트-기능"></a>
#### 2. 체력이 낮을 때만 붕대를 사용하세요 - 스크립트 기능

**매개변수와 실행 흐름:**

- 문자열 번호 0x0E21는 int Graphic로 저장됩니다. Life/MaxHP HP 문자를 비교합니다. FindType 배낭에서 반복적으로 색상을 검색합니다. -1 거리에서는 표준 검색 동작을 사용합니다.
- self은 적용 목적이고, FindType 이후의 붕대는 serial로 변수입니다. 아이템을 사용하기 전에 대상의 대기열이 준비됩니다. 스크립트는 사용법을 보내고 처리가 이미 완료되었다고 주장하지 않습니다. 타이머/처리 규칙은 서버에 따라 다릅니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddType("bandage", "0x0E21");
    if (Truth(UO.Life() >= UO.MaxHP()))
    {
        return null;
    }

    var bandage = UO.FindType("bandage", -1, "backpack", -1, true);
    if (Truth(bandage == ""))
    {
        UO.Print("No loaded bandages in backpack");
        return null;
    }

    UO.WaitTargetObject("self");
    UO.UseObject(bandage);
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addtype-3-도구를-마우스에-할당하고-별도의-절차로-적용---스크립트-클래스"></a>
#### 3. 도구를 마우스에 할당하고 별도의 절차로 적용 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Main에는 이름만 포함되어 있으므로 커서가 열립니다. 도구 유형은 ID 및 색상이 아닌 저장됩니다. UseSavedTool은 기본 제공 명령이 아닌 일반적인 독립 실행형 절차 C#입니다.
- UseType 배낭에 저장된 모든 색상의 인스턴스를 검색하여 사용합니다. 누락된 경우 int serial 또는 0를 반환합니다. 이름이 정의되지 않은 경우 0의 결과가 아닌 인수 오류입니다. 할당 해제 후 Main은 UseSavedTool를 호출하지 않습니다.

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
        UO.AddType("my_tool");
        return null;
    }

    void UseSavedTool()
    {
        var used = UO.UseType("my_tool", -1, "backpack");
        if (Truth(used == 0))
        {
            UO.Print("No matching loaded tool in backpack");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addtype-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-addtype-uoaddtypename--uoaddtypeany"></a>
#### `UO.AddType(name)` — `UO.AddType(Any)`

**매개변수:** `name` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-8#helper-8cca1ac7e21731cf).
- [`InjectionScript.Runtime.InjectionApiUO.AddType`](KO-Runtime-Helpers-F#helper-f2ebe165524baff7): `AddType(arguments)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "addtype":

                    AddType(arguments);

                    break;
```

<a name="entry-api-uo-addtype-uoaddtypename-type--uoaddtypeanyany"></a>
#### `UO.AddType(name, type)` — `UO.AddType(Any,Any)`

**매개변수:** `name` (Any), `type` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-8#helper-8cca1ac7e21731cf).
- [`InjectionScript.Runtime.InjectionApiUO.AddType`](KO-Runtime-Helpers-F#helper-f2ebe165524baff7): `AddType(arguments)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "addtype":

                    AddType(arguments);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-adduserstatic"></a>

[Українська](UO-Commands-01#entry-api-uo-adduserstatic) · [Русский](RU-UO-Commands-01#entry-api-uo-adduserstatic) · [English](EN-UO-Commands-01#entry-api-uo-adduserstatic) · [Deutsch](DE-UO-Commands-01#entry-api-uo-adduserstatic) · [Français](FR-UO-Commands-01#entry-api-uo-adduserstatic) · [Italiano](IT-UO-Commands-01#entry-api-uo-adduserstatic) · [Español](ES-UO-Commands-01#entry-api-uo-adduserstatic) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-adduserstatic) · [日本語](JA-UO-Commands-01#entry-api-uo-adduserstatic) · [한국어](KO-UO-Commands-01#entry-api-uo-adduserstatic)

<a name="entry-api-uo-adduserstatic-uoadduserstatic"></a>
## UO.AddUserStatic

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-adduserstatic-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.AddUserStatic(object? staticItem, object? worldNum);
int UO.AddUserStatic(object? graphic, object? x, object? y, object? z, object? hue, object? map);
```

로컬 스크립트 상태에 사용자 정의 정적 항목을 추가합니다. 숫자 graphic는 PathFinder의 로컬 장애물 확인에 사용됩니다. 개체가 서버에 생성되지 않습니다. 번호가 지정되지 않은 텍스트가 포함된 2개의 인수 호출은 레거시 값을 유지하고 패스파인더에 정적을 추가하지 않습니다.

<a name="entry-api-uo-adduserstatic-매개변수"></a>
### 매개변수

- `staticItem` — 숫자 graphic 또는 기존 텍스트 값.
- `worldNum` - 녹화용 카드 색인 또는 로컬 정적.
- `graphic` — ID `0`부터 `65535`까지 정적입니다.
- `z` — 높이. 패스파인더에 추가되면 값은 byte로 표시된 범위로 제한됩니다.
- `hue` - hue; 추가 시 `0`부터 `65535`까지의 범위로 제한됩니다.
- `map` — 지도 색인; 관리자 처리의 경우 범위는 `0`~`255`로 제한됩니다.
- `x` — 세계 X 사용자 통계; int. 관리자는 현재 로드된 지도 내의 좌표를 수락합니다.
- `y` — 세계 Y 사용자 통계; int. 관리자는 현재 로드된 지도 내의 좌표를 수락합니다.

<a name="entry-api-uo-adduserstatic-반환값"></a>
### 반환값

생성된 항목의 긍정적인 ID입니다. 6개 매개변수 형식의 경우 음수 `graphic`, `x`, `y` 또는 `map`뿐 아니라 `graphic` 위의 `65535`도 `-1`가 됩니다. ID는 `UO.UserStaticExists`, `UO.RemoveUserStatic`에 전달되거나 기존 기록을 확인/삭제하는 데 사용할 수 있습니다. 반환된 ID 자체는 정적이 서버에 표시되거나 적용된다는 것을 확인하지 않습니다.

<a name="entry-api-uo-adduserstatic-동작"></a>
### 동작

- - `UO.AddUserStatic('tree', 0)` - `tree`은 숫자가 아니므로 런타임 상태에서 원래 값 쌍을 레거시 레코드로 저장합니다. 패스파인더는 그것을 사용하지 않습니다.
- 숫자 graphic를 사용한 2개 매개변수 호출은 해당 graphic의 정적을 캐릭터의 `z` 및 hue `0`와 함께 캐릭터의 현재 좌표에 추가합니다.
- 6개의 매개변수 호출은 주어진 graphic, 좌표, 고도, hue 및 지도를 사용하여 정적을 추가합니다. 길 찾기는 활성 지도와 클라이언트 타일 데이터의 graphic 플래그에 따라서만 이를 고려합니다.

이러한 항목은 스크립트 클라이언트에 로컬입니다. 게임 개체를 생성하거나, 네트워크를 요청하거나, 샤드 데이터를 수정하지 않습니다.

<a name="entry-api-uo-adduserstatic-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-adduserstatic-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.AddUserStatic(0x0CCA, UO.GetWorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-adduserstatic-1-쌍을-레거시-데이터로-저장하십시오-텍스트-staticitem는-패스파인더에-장애물을-만들지-않습니다---직접-스크립트"></a>
#### 1. 쌍을 레거시 데이터로 저장하십시오. 텍스트 StaticItem는 패스파인더에 장애물을 만들지 않습니다. - 직접 스크립트

**매개변수와 실행 흐름:**

- 쌍을 레거시 데이터로 저장하십시오. 텍스트 StaticItem는 패스파인더에 장애물을 만들지 않습니다.

```csharp
var legacyId = UO.AddUserStatic("tree", 0);
UO.Print(Convert.ToString(legacyId));
```

<a name="entry-api-uo-adduserstatic-2-현재-지도의-캐릭터-위치에-숫자-graphic가-추가됩니다---스크립트-기능"></a>
#### 2. 현재 지도의 캐릭터 위치에 숫자 graphic가 추가됩니다. - 스크립트 기능

**매개변수와 실행 흐름:**

- 현재 지도의 캐릭터 위치에 숫자 graphic가 추가됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var staticId = UO.AddUserStatic(0x0CCA, UO.GetWorldNum());
    UO.Print(Convert.ToString(staticId));
    return null;
}
```

<a name="entry-api-uo-adduserstatic-3-지정된-위치와-지정된-지도에-로컬-정적-graphic를-명시적으로-추가합니다---스크립트-클래스"></a>
#### 3. 지정된 위치와 지정된 지도에 로컬 정적 graphic를 명시적으로 추가합니다. - 스크립트 클래스

**매개변수와 실행 흐름:**

- 지정된 위치와 지정된 지도에 로컬 정적 graphic를 명시적으로 추가합니다.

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
        var staticId = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.GetWorldNum());
        UO.Print(Convert.ToString(staticId));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-adduserstatic-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-adduserstatic-uoadduserstaticstaticitem-worldnum--uoadduserstaticanyany"></a>
#### `UO.AddUserStatic(staticItem, worldNum)` — `UO.AddUserStatic(Any,Any)`

**매개변수:** `staticItem` (Any), `worldNum` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-fe538a1750e9b41d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1, bridge.WorldNumber)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](KO-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(arguments[0].String, out graphic)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.AddUserStatic`](KO-Runtime-Helpers-2#helper-2a732a826c4f3400): `AddUserStatic(graphic, bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self), 0, map)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](KO-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](KO-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](KO-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](KO-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "adduserstatic":

                {

                    int map = Arg(1, bridge.WorldNumber);

                    if (arguments[0].Kind != InjectionValueKind.Array)

                    {

                        int graphic = 0;

                        if (arguments[0].Kind == InjectionValueKind.String &&

                            !NumberConversions.TryStr2Int(arguments[0].String, out graphic))

                        {

                            int legacyId = state.NextUserStaticId++;

                            state.UserStatics[legacyId] = Text(0) + "|" + Text(1);

                            return new InjectionValue(legacyId);

                        }

                        graphic = arguments[0].Kind == InjectionValueKind.String

                            ? graphic

                            : NumberConversions.ToInt(arguments[0]);

                        return new InjectionValue(AddUserStatic(graphic, bridge.GetX(bridge.Self), bridge.GetY(bridge.Self),

                            bridge.GetZ(bridge.Self), 0, map));

                    }

                    if (arguments[0].Array.Length < 4)

                        throw new NativeSubrutineException("AddUserStatic expects [graphic,x,y,z,color] and world number, or graphic,x,y,z,color,world.");

                    InjectionValue[] item = arguments[0].Array;

                    return new InjectionValue(AddUserStatic(

                        NumberConversions.ToInt(item[0]), NumberConversions.ToInt(item[1]), NumberConversions.ToInt(item[2]),

                        NumberConversions.ToInt(item[3]), item.Length > 4 ? NumberConversions.ToInt(item[4]) : 0, map));

                }
```

<a name="entry-api-uo-adduserstatic-uoadduserstaticgraphic-x-y-z-hue-map--uoadduserstaticanyanyanyanyanyany"></a>
#### `UO.AddUserStatic(graphic, x, y, z, hue, map)` — `UO.AddUserStatic(Any,Any,Any,Any,Any,Any)`

**매개변수:** `graphic` (Any), `x` (Any), `y` (Any), `z` (Any), `hue` (Any), `map` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [AddUserStatic]`](KO-Runtime-Helpers-4#helper-4dcc541a5551130a).
- [`InjectionScript.Runtime.InjectionApiUO.AddUserStatic`](KO-Runtime-Helpers-2#helper-2a732a826c4f3400): `AddUserStatic( NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5]))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(AddUserStatic(

                    NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]),

                    NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5])))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-alarm"></a>

[Українська](UO-Commands-01#entry-api-uo-alarm) · [Русский](RU-UO-Commands-01#entry-api-uo-alarm) · [English](EN-UO-Commands-01#entry-api-uo-alarm) · [Deutsch](DE-UO-Commands-01#entry-api-uo-alarm) · [Français](FR-UO-Commands-01#entry-api-uo-alarm) · [Italiano](IT-UO-Commands-01#entry-api-uo-alarm) · [Español](ES-UO-Commands-01#entry-api-uo-alarm) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-alarm) · [日本語](JA-UO-Commands-01#entry-api-uo-alarm) · [한국어](KO-UO-Commands-01#entry-api-uo-alarm)

<a name="entry-api-uo-alarm-uoalarm"></a>
## UO.Alarm

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-alarm-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Alarm();
```

Alarm라는 단어를 로컬 syslog ClassicUO에 인쇄합니다. 스크립트에서 조건 발생에 대한 참고 사항으로 사용합니다.

<a name="entry-api-uo-alarm-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-alarm-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 줄에서 실행합니다. 이는 bool 또는 사용자가 메시지를 보았다는 확인이 아닙니다.

<a name="entry-api-uo-alarm-동작"></a>
### 동작

- 매개변수가 없는 UO.Alarm() 형식만 등록됩니다. 자신만의 텍스트를 입력하려면 UO.Print(text)을 사용하세요.
- 이 명령은 소리를 재생하거나 아이콘을 깜박이거나 창을 활성화하지 않습니다. 메시지는 로컬로 유지됩니다. 게임 채팅으로 전송되지 않습니다.

<a name="entry-api-uo-alarm-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-alarm-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Alarm");
UO.Alarm();
```

<a name="entry-api-uo-alarm-1-저널-표시---직접-스크립트"></a>
#### 1. 저널 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 매개변수가 없습니다. 시스템 로그에 Alarm라는 단어가 나타납니다.

```csharp
UO.Alarm();
```

<a name="entry-api-uo-alarm-2-건강이-낮을-때-경고---스크립트-기능"></a>
#### 2. 건강이 낮을 때 경고 - 스크립트 기능

**매개변수와 실행 흐름:**

- Alarm에는 텍스트 옵션이 없습니다. Life는 숫자 HP를 반환합니다. Print에는 이유에 대한 명확한 설명이 추가됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Life() < 30))
    {
        UO.Alarm();
        UO.Print("Health is below 30");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-alarm-3-검색-결과-표시---스크립트-클래스"></a>
#### 3. 검색 결과 표시 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 0x0EED - 골드 타입, -1 - 모든 색상, backpack - 백팩. Alarm은 serial가 발견된 경우에만 호출됩니다. 그러한 호출을 지체 없이 루프에 넣지 마십시오.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            UO.Alarm();
            UO.Print("Gold stack found: " + Convert.ToString(item));
        }
        else
        {
            UO.Print("No gold stack in the loaded backpack");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-alarm-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-alarm-uoalarm--uoalarm"></a>
#### `UO.Alarm()` — `UO.Alarm()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-E#helper-e93ee3951357252b).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(arguments.Length > 0 ? Text(0) : "Alarm")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "alarm":

                    SystemMessage(arguments.Length > 0 ? Text(0) : "Alarm"); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-alive"></a>

[Українська](UO-Commands-01#entry-api-uo-alive) · [Русский](RU-UO-Commands-01#entry-api-uo-alive) · [English](EN-UO-Commands-01#entry-api-uo-alive) · [Deutsch](DE-UO-Commands-01#entry-api-uo-alive) · [Français](FR-UO-Commands-01#entry-api-uo-alive) · [Italiano](IT-UO-Commands-01#entry-api-uo-alive) · [Español](ES-UO-Commands-01#entry-api-uo-alive) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-alive) · [日本語](JA-UO-Commands-01#entry-api-uo-alive) · [한국어](KO-UO-Commands-01#entry-api-uo-alive)

<a name="entry-api-uo-alive-uoalive"></a>
## UO.Alive

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-alive-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Alive();
int UO.Alive(object? value);
```

사망 흔적이 없는 물체의 존재 여부를 확인합니다.

<a name="entry-api-uo-alive-매개변수"></a>
### 매개변수

- `value` — 표시된 형식의 선택적 개체: serial 숫자/16진수 문자열, self, lasttarget 또는 등록된 이름 AddObject. 이것은 type가 아닙니다. 논쟁 없이 self을 읽으세요. 일부 형식의 알 수 없는 텍스트로 인해 변환 오류가 발생합니다. 전화하기 전에 이름을 확인하세요.

<a name="entry-api-uo-alive-반환값"></a>
### 반환값

숫자 플래그 int: 1(조건 충족), 0(조건 충족되지 않음). 이것은 숫자 플래그입니다: C#에서 결과를 확인하세요!= 0 또는 결과 == 0. int와 true/false 및 if(결과)를 직접 비교하는 것은 허용되지 않습니다. 1 - 양성 serial이 존재하며 죽은 것으로 표시되지 않습니다. 유명한 항목은 1도 제공합니다. 이는 mobile 필터가 아닙니다. 죽었거나 없어진 객체는 0을 제공합니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-alive-동작"></a>
### 동작

- 로컬 모델을 읽습니다. 대상을 열지 않고, 상태를 요청하지 않으며, 플래그를 변경하지 않으며, 패킷을 보내지 않습니다. 삭제된 개체는 해당 항목이 사전에서 삭제되기 전에도 누락된 것으로 간주됩니다.
- 결과는 별도의 독서입니다. Exists와 다음 도전 사이에 세상이 바뀔 수도 있습니다. 여러 쿼리는 원자성 스냅샷을 형성하지 않습니다.

<a name="entry-api-uo-alive-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-alive-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Alive();
UO.Print("Alive: " + Convert.ToString(result));
```

<a name="entry-api-uo-alive-1-자신의-상태를-확인하세요---직접-스크립트"></a>
#### 1. 자신의 상태를 확인하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 빈 괄호는 self로 읽습니다. active는 결과를 한 번 저장합니다. true 및 false는 두 개의 분기를 정의합니다. Print 예시 메시지만 표시됩니다.

```csharp
var active = UO.Alive();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-alive-2-선택한-개체-및-전체-기능-readstate---스크립트-기능"></a>
#### 2. 선택한 개체 및 전체 기능 ReadState - 스크립트 기능

**매개변수와 실행 흐름:**

- lasttarget – 이전에 선택한 개체. Exists는 존재 여부를 확인합니다. obj가 유일한 매개변수 ReadState입니다. 이 함수는 수정 없이 명령 결과를 반환합니다. 해당 정의는 복사된 코드에 포함되어 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.Alive(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-alive-3-05초-만에-변경-사항-확인---스크립트-클래스"></a>
#### 3. 0.5초 만에 변경 사항 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 인수가 없는 두 번의 호출은 self, UO.Wait(500)를 읽고 500 밀리초를 설정합니다. 두 이미지가 비교됩니다. 중간 전환을 건너뛸 수 있습니다. 끝없는 기다림은 없습니다.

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
        var before = UO.Alive();
        await Delay(500);
        var after = UO.Alive();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-alive-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-alive-uoalive--uoalive"></a>
#### `UO.Alive()` — `UO.Alive()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Alive]`](KO-Runtime-Helpers-A#helper-a8acc412a4772961).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-7#helper-792afe6d25ddc95a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](KO-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](KO-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-alive-uoalivevalue--uoaliveany"></a>
#### `UO.Alive(value)` — `UO.Alive(Any)`

**매개변수:** `value` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Alive]`](KO-Runtime-Helpers-A#helper-a8acc412a4772961).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-F#helper-fdd5f51c4afe19ee).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](KO-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](KO-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-allprice"></a>

[Українська](UO-Commands-01#entry-api-uo-allprice) · [Русский](RU-UO-Commands-01#entry-api-uo-allprice) · [English](EN-UO-Commands-01#entry-api-uo-allprice) · [Deutsch](DE-UO-Commands-01#entry-api-uo-allprice) · [Français](FR-UO-Commands-01#entry-api-uo-allprice) · [Italiano](IT-UO-Commands-01#entry-api-uo-allprice) · [Español](ES-UO-Commands-01#entry-api-uo-allprice) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-allprice) · [日本語](JA-UO-Commands-01#entry-api-uo-allprice) · [한국어](KO-UO-Commands-01#entry-api-uo-allprice)

<a name="entry-api-uo-allprice-uoallprice"></a>
## UO.AllPrice

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-allprice-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.AllPrice();
void UO.AllPrice(object? price);
void UO.AllPrice(object? price, object? @type);
```

공급업체의 인벤토리에 품목을 배치한 후 자동 가격 입력을 활성화합니다. 팀은 아이템 자체를 가지고 다니지 않습니다. 먼저 모드를 켠 다음 항목을 드래그하세요. 가격은 해당 서버 요청 후에만 전송됩니다. 두 번째 매개변수는 항목의 TYPE를 필터링합니다.

<a name="entry-api-uo-allprice-매개변수"></a>
### 매개변수

- `price` — 첫 번째 매개변수는 0부터 2147483647까지 노출된 전체 아이템/스택의 전체 가격입니다. 125는 가격 125를 의미합니다. 0 - 확실히 가격이 0입니다(서버에서 허용하는 경우 무료). 종료되지 않습니다. 음수 값은 모드를 끕니다. 인수가 없는 UO.AllPrice()을 권장합니다.
- `type` — 두 번째 선택 매개변수는 TYPE/Graphic(0부터 65535까지), 숫자 또는 16진수 문자열(예: 0x0EED)입니다. 0 또는 부재 - 모든 유형. 품목 일련번호 및 개체 이름이 적절하지 않습니다. 색상이 필터링되지 않습니다.

<a name="entry-api-uo-allprice-반환값"></a>
### 반환값

void: 값이 없습니다. 활성화 AllPrice는 활성화를 보고합니다. 전송된 가격 라인은 서버에서 확인한 가격을 수락한 것이 아니라 응답이 전송되었음을 나타냅니다.

<a name="entry-api-uo-allprice-동작"></a>
### 동작

- 모드는 꺼질 때까지 후속 전송에 적용됩니다. 포함/이전 전에 이미 보류 중인 가격 요청은 자동으로 채워지지 않습니다. 공급업체/매장 이름 변경 요청에 응답하지 않습니다.
- 컨테이너가 클라이언트에 알려진 다른 문자/NPC에 속해야 합니다. 판매자 관리 권한과 가격 수용 여부는 서버에서 확인합니다. 캐릭터의 일반 배낭, 지상의 상자, 대지는 자동 가격을 받지 않습니다.
- 표준 공급업체의 경우 cliloc 1043303 가격 요청은 고객의 언어에 관계없이 인식됩니다. 가격 입력, 가격 입력, 가격 입력, 가격 입력 또는 가격 입력으로 시작하는 시스템 텍스트 프롬프트도 지원됩니다. 수동 응답을 위해 알 수 없는 초대가 남아 있습니다.
- ASCII 및 유니코드 서버 쿼리가 지원됩니다. 10초 이내에 초대장이 도착하지 않으면 지연된 답변이 취소됩니다. 대량 전송 중에는 대기열도 중지됩니다. 이미 보낸 답장은 회수되지 않습니다.
- 다른 TYPE 품목은 가격을 받지 않습니다. MassMove이 활성화된 경우 다음 제출은 가격 요청이 처리될 때까지 기다립니다. 알 수 없거나 부적절한 요청은 항목이 섞이는 것을 방지하기 위해 대기열을 중지합니다.
- AllPrice()는 보류 가격을 지우고 모드를 끕니다. TerminateAll(), 종료, 사망, 카드 변경 시에도 자동 가격이 재설정됩니다. 이 명령은 이미 나열된 제품의 가격을 변경하지 않습니다.

<a name="entry-api-uo-allprice-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-allprice-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.AllPrice");
UO.AllPrice();
```

<a name="entry-api-uo-allprice-1-모든-유형의-후속-항목에-대한-단일-가격---직접-스크립트"></a>
#### 1. 모든 유형의 후속 항목에 대한 단일 가격 - 직접 스크립트

**매개변수와 실행 흐름:**

- 가격=125 — 각 품목의 전체 가격. type 없음: 모든 유형이 적합합니다.
- 출시 후 공급업체의 인벤토리에 항목을 수동으로 추가하세요. 고객은 가격 요청에 125로 응답합니다. 각 후속 품목은 꺼질 때까지 동일한 가격을 받습니다.
- Print 동작만 기억합니다. 이 절차 자체는 아무것도 전송하지 않습니다.

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

<a name="entry-api-uo-allprice-2-특정-유형에-대해서만-자동-가격---스크립트-기능"></a>
#### 2. 특정 유형에 대해서만 자동 가격 - 스크립트 기능

**매개변수와 실행 흐름:**

- salePrice는 가격=250로 전송됩니다. itemType은 별도의 상품의 serial가 아닌 type=0x0F7A로 전송됩니다.
- 가격 250은 표시되는 전체 스택을 나타냅니다. 이 명령은 가격에 그 안에 포함된 단위 수를 곱하지 않습니다.
- 다른 유형은 자동 응답 없이 유지됩니다. 이러한 경우 가격을 수동으로 입력하거나 다른 필터를 사용하여 AllPrice를 포함하세요.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var itemType = "0x0F7A";
    var salePrice = 250;
    UO.AllPrice(salePrice, itemType);
    return null;
}
```

<a name="entry-api-uo-allprice-3-무료로-항목을-명시적으로-노출---스크립트-클래스"></a>
#### 3. 무료로 항목을 명시적으로 노출 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 가격=0 — 0 문자열을 서버에 가격으로 보냅니다. 이것은 대화를 취소하거나 종료하는 것이 아닙니다.
- type=0x0F7A는 무료 가격을 이 유형으로 제한합니다. 무료 판매의 동작은 서버 규칙에 따라 다릅니다.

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
        UO.AllPrice(0, "0x0F7A");
        return null;
    }
}
```

<a name="entry-api-uo-allprice-4-자동-가격-책정-비활성화---직접-스크립트"></a>
#### 4. 자동 가격 책정 비활성화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수 없음: 모드가 꺼지고 보류 중인 응답이 삭제됩니다.
- 서버가 이미 설정한 가격은 변경되지 않습니다. 사용자는 다음 가격 요청을 직접 작성합니다.

<a name="entry-api-uo-allprice-shop-목록--구매-및-판매-목록"></a>
### Shop 목록 / 구매 및 판매 목록

[Shop 목록 / 매수 및 매도 목록](KO-Shop-Lists)

```csharp
UO.AllPrice();
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-allprice-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-allprice-uoallprice--uoallprice"></a>
#### `UO.AllPrice()` — `UO.AllPrice()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-A#helper-aed77d8ac966e6e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](KO-Runtime-Helpers-5#helper-5b9f824779189978): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<a name="entry-api-uo-allprice-uoallpriceprice--uoallpriceany"></a>
#### `UO.AllPrice(price)` — `UO.AllPrice(Any)`

**매개변수:** `price` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-A#helper-aed77d8ac966e6e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](KO-Runtime-Helpers-5#helper-5b9f824779189978): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<a name="entry-api-uo-allprice-uoallpriceprice-type--uoallpriceanyany"></a>
#### `UO.AllPrice(price, type)` — `UO.AllPrice(Any,Any)`

**매개변수:** `price` (Any), `type` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-A#helper-aed77d8ac966e6e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](KO-Runtime-Helpers-5#helper-5b9f824779189978): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-alwaysrun"></a>

<a name="entry-api-uo-alwaysrun-uo-alwaysrun"></a>
<a name="entry-api-uo-alwaysrun-uoalwaysrun"></a>
## UO.AlwaysRun

[진입점 구현](KO-Runtime-Entry-Points#entry-uo-alwaysrun)

[Українська](UO-Topic-movement#uo-alwaysrun) · [English](EN-UO-Topic-movement#uo-alwaysrun) · [Русский](RU-UO-Topic-movement#uo-alwaysrun) · [Deutsch](DE-UO-Topic-movement#uo-alwaysrun) · [Français](FR-UO-Topic-movement#uo-alwaysrun) · [Italiano](IT-UO-Topic-movement#uo-alwaysrun) · [Español](ES-UO-Topic-movement#uo-alwaysrun) · [繁體中文](ZH-TW-UO-Topic-movement#uo-alwaysrun) · [日本語](JA-UO-Topic-movement#uo-alwaysrun) · [한국어](KO-UO-Topic-movement#uo-alwaysrun)

<a name="entry-api-uo-alwaysrun-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.AlwaysRun();
void UO.AlwaysRun(object? enabled);
```

<a name="entry-api-uo-alwaysrun-목적"></a>
### 목적

이 실행의 항상 달리기 정책.

<a name="entry-api-uo-alwaysrun-매개변수"></a>
### 매개변수

`value` — 이 실행의 항상 달리기 정책. `0` / `1`.

<a name="entry-api-uo-alwaysrun-반환값"></a>
### 반환값

`int` → CLR `int`.

기본값: `0`.

<a name="entry-api-uo-alwaysrun-적용-범위"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-alwaysrun-실제-동작"></a>
### 실제 동작

`InjectionRuntimeState.AlwaysRun → ScriptGameActionContext → PlayerMobile.Walk`.

이 실행에서 true는 `moveCheckStamina=0`, false는 1을 설정합니다. 캐릭터 통과는 별도의 `moveThroughNPC` 기준을 사용하며 GUI IgnoreStamina가 명시값을 대체하지 않습니다. 서버는 이동을 거부할 수 있습니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="entry-api-uo-alwaysrun-독립-실행-예제"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
int current = UO.AlwaysRun();
UO.Print("AlwaysRun: " + current);
```

```csharp
int previous = UO.AlwaysRun();
UO.AlwaysRun(1);
UO.Print("Local running policy: " + UO.AlwaysRun());
UO.AlwaysRun(previous);
```

<a name="entry-api-uo-alwaysrun-채팅에서-실행"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,AlwaysRun 0
```


<a name="entry-api-uo-apinameexists"></a>

[Українська](UO-Commands-01#entry-api-uo-apinameexists) · [Русский](RU-UO-Commands-01#entry-api-uo-apinameexists) · [English](EN-UO-Commands-01#entry-api-uo-apinameexists) · [Deutsch](DE-UO-Commands-01#entry-api-uo-apinameexists) · [Français](FR-UO-Commands-01#entry-api-uo-apinameexists) · [Italiano](IT-UO-Commands-01#entry-api-uo-apinameexists) · [Español](ES-UO-Commands-01#entry-api-uo-apinameexists) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-apinameexists) · [日本語](JA-UO-Commands-01#entry-api-uo-apinameexists) · [한국어](KO-UO-Commands-01#entry-api-uo-apinameexists)

<a name="entry-api-uo-apinameexists-uoapinameexists"></a>
## UO.ApiNameExists

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-apinameexists-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.ApiNameExists(object? name);
```

호출되는 네이티브 함수의 이름이 등록되었는지 확인합니다.

<a name="entry-api-uo-apinameexists-매개변수"></a>
### 매개변수

- `name` - 필수 string: 호출 표현식이 아닌 등록된 정확한 이름입니다. 케이스와 가장자리 공간은 중요하지 않습니다. UO. 자동으로 추가되지 않습니다. 비어 있거나 알 수 없는 이름은 0를 나타냅니다. 사용자 절차는 고려되지 않습니다.

<a name="entry-api-uo-apinameexists-반환값"></a>
### 반환값

`int`: `1`은 이름이 등록되었다는 뜻이고 `0`은 등록되지 않았다는 뜻입니다. C#에서는 `result != 0` 또는 `result == 0`을 사용하세요. `int`를 `true`나 `false`와 비교할 수 없습니다. 등록 여부는 서버 동작의 완료를 확인하지 않습니다.

<a name="entry-api-uo-apinameexists-동작"></a>
### 동작

<a name="entry-api-uo-apinameexists-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-apinameexists-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.ApiNameExists("UO.GetType");
UO.Print("ApiNameExists: " + Convert.ToString(result));
```

<a name="entry-api-uo-apinameexists-1-uoapinameexists---1---직접-스크립트"></a>
#### 1. UO.ApiNameExists - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- 첫 번째 예에서는 명시적인 UO를 사용하여 게임 이름을 테스트합니다. 1을 반환합니다. 테스트 중인 정확한 이름과 필요한 경우 인수 수가 호출에 표시됩니다.

```csharp
return UO.ApiNameExists("UO.GetType");
```

<a name="entry-api-uo-apinameexists-2-uoapinameexists--2--스크립트-기능"></a>
#### 2. UO.ApiNameExists — 2 — 스크립트 기능

네이티브 이름의 등록만 확인합니다. `Convert.ToInt32`는 .NET 메서드이며 UO API 항목이 아니므로 `ApiNameExists`는 `0`을 반환합니다. 이 메서드는 일반 C#에서 계속 사용할 수 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var name = "Convert.ToInt32";
    return UO.ApiNameExists(name);
    return null;
}
```

<a name="entry-api-uo-apinameexists-3-uoapinameexists---3---시나리오-수업"></a>
#### 3. UO.ApiNameExists - 3 - 시나리오 수업

각 숫자 결과를 `0`과 비교한 다음 `&&`로 두 `bool` 값을 결합합니다. 이 이름들의 결과는 `false`입니다.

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
        return HasBoth("GetType", "UO.GetType");
        return null;
    }

    dynamic HasBoth(dynamic first, dynamic second)
    {
        return UO.ApiNameExists(first) != 0 && UO.ApiNameExists(second) != 0;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-apinameexists-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-apinameexists-uoapinameexistsname--uoapinameexistsstring"></a>
#### `UO.ApiNameExists(name)` — `UO.ApiNameExists(String)`

**매개변수:** `name` (String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ApiNameExists`](KO-Runtime-Helpers-0#helper-0b04464a550f85ad).
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeApiName`](KO-Runtime-Helpers-6#helper-64f147eab42c6214): `NormalizeApiName(name)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int ApiNameExists(string name)

        {

            string normalized = NormalizeApiName(name);

            return metadata.NativeSubrutines.Any(definition =>

                definition.Name.Equals(normalized, StringComparison.OrdinalIgnoreCase)) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-apiparameterexists"></a>

[Українська](UO-Commands-01#entry-api-uo-apiparameterexists) · [Русский](RU-UO-Commands-01#entry-api-uo-apiparameterexists) · [English](EN-UO-Commands-01#entry-api-uo-apiparameterexists) · [Deutsch](DE-UO-Commands-01#entry-api-uo-apiparameterexists) · [Français](FR-UO-Commands-01#entry-api-uo-apiparameterexists) · [Italiano](IT-UO-Commands-01#entry-api-uo-apiparameterexists) · [Español](ES-UO-Commands-01#entry-api-uo-apiparameterexists) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-apiparameterexists) · [日本語](JA-UO-Commands-01#entry-api-uo-apiparameterexists) · [한국어](KO-UO-Commands-01#entry-api-uo-apiparameterexists)

<a name="entry-api-uo-apiparameterexists-uoapiparameterexists"></a>
## UO.ApiParameterExists

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-apiparameterexists-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.ApiParameterExists(object? name);
```

런타임 값이나 명명된 개체가 등록되어 있는지 확인합니다.

<a name="entry-api-uo-apiparameterexists-매개변수"></a>
### 매개변수

- `name` - 필수 string: 호출 표현식이 아닌 등록된 정확한 이름입니다. 케이스와 가장자리 공간은 중요하지 않습니다. UO. 자동으로 추가되지 않습니다. 비어 있거나 알 수 없는 이름은 0를 나타냅니다. 사용자 절차는 고려되지 않습니다.

<a name="entry-api-uo-apiparameterexists-반환값"></a>
### 반환값

`int`: `1`은 이름이 등록되었다는 뜻이고 `0`은 등록되지 않았다는 뜻입니다. C#에서는 `result != 0` 또는 `result == 0`을 사용하세요. `int`를 `true`나 `false`와 비교할 수 없습니다. 등록 여부는 서버 동작의 완료를 확인하지 않습니다.

<a name="entry-api-uo-apiparameterexists-동작"></a>
### 동작

<a name="entry-api-uo-apiparameterexists-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-apiparameterexists-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.ApiParameterExists("backpack");
UO.Print("ApiParameterExists: " + Convert.ToString(result));
```

<a name="entry-api-uo-apiparameterexists-1-uoapiparameterexists---1---직접-스크립트"></a>
#### 1. UO.ApiParameterExists - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- 첫 번째 예에서는 명시적인 UO를 사용하여 게임 이름을 테스트합니다. 1을 반환합니다. 테스트 중인 정확한 이름과 필요한 경우 인수 수가 호출에 표시됩니다.

```csharp
return UO.ApiParameterExists("UO.GetHP");
```

<a name="entry-api-uo-apiparameterexists-2-uoapiparameterexists--2--스크립트-기능"></a>
#### 2. UO.ApiParameterExists — 2 — 스크립트 기능

등록된 `backpack` 선택자를 확인하며 결과는 `1`입니다. C# 메서드의 매개변수나 게임 세계에서 배낭의 존재를 확인하는 기능은 아닙니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var name = "backpack";
    return UO.ApiParameterExists(name);
    return null;
}
```

<a name="entry-api-uo-apiparameterexists-3-uoapiparameterexists---3---시나리오-수업"></a>
#### 3. UO.ApiParameterExists - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- 세 번째 예에는 완전한 도우미 함수가 포함되어 있습니다. 제거된 짧은 형식이나 지원되지 않는 형식을 사용 가능한 형식과 비교합니다. 매개변수 이름, 첫 번째, 두 번째 및 개수 패스 이름/개수는 변경되지 않습니다. 결과는 호출 확인의 경우 0이고 값 확인의 경우 0:1입니다.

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
        return CompareNames("GetHP", "UO.GetHP");
        return null;
    }

    dynamic CompareNames(dynamic first, dynamic second)
    {
        return Convert.ToString(UO.ApiParameterExists(first)) + ":" + Convert.ToString(UO.ApiParameterExists(second));
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-apiparameterexists-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-apiparameterexists-uoapiparameterexistsname--uoapiparameterexistsstring"></a>
#### `UO.ApiParameterExists(name)` — `UO.ApiParameterExists(String)`

**매개변수:** `name` (String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ApiParameterExists`](KO-Runtime-Helpers-5#helper-5a06539c0d471ef3).
- [`InjectionScript.Runtime.Metadata.IntrinsicVariableExists`](KO-Runtime-Helpers-B#helper-b2372a7e4d1be25e): `metadata.IntrinsicVariableExists(value)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int ApiParameterExists(string name)

        {

            string value = (name ?? string.Empty).Trim();

            if (value.Length == 0)

                return 0;



            if (Metadata.ShortcutVariables.Any(item => item.Equals(value, StringComparison.OrdinalIgnoreCase)))

                return 1;



            return metadata.IntrinsicVariableExists(value) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-apisignatureexists"></a>

[Українська](UO-Commands-01#entry-api-uo-apisignatureexists) · [Русский](RU-UO-Commands-01#entry-api-uo-apisignatureexists) · [English](EN-UO-Commands-01#entry-api-uo-apisignatureexists) · [Deutsch](DE-UO-Commands-01#entry-api-uo-apisignatureexists) · [Français](FR-UO-Commands-01#entry-api-uo-apisignatureexists) · [Italiano](IT-UO-Commands-01#entry-api-uo-apisignatureexists) · [Español](ES-UO-Commands-01#entry-api-uo-apisignatureexists) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-apisignatureexists) · [日本語](JA-UO-Commands-01#entry-api-uo-apisignatureexists) · [한국어](KO-UO-Commands-01#entry-api-uo-apisignatureexists)

<a name="entry-api-uo-apisignatureexists-uoapisignatureexists"></a>
## UO.ApiSignatureExists

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-apisignatureexists-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.ApiSignatureExists(object? name, object? argumentCount);
```

주어진 개수의 인수로 이름 등록을 테스트합니다.

<a name="entry-api-uo-apisignatureexists-매개변수"></a>
### 매개변수

- `name` - 필수 string: 호출 표현식이 아닌 등록된 정확한 이름입니다. 케이스와 가장자리 공간은 중요하지 않습니다. UO. 자동으로 추가되지 않습니다. 비어 있거나 알 수 없는 이름은 0를 나타냅니다. 사용자 절차는 고려되지 않습니다.
- `argumentCount` — 필수 int: 명시적으로 전달된 선택적 인수를 포함한 위치 인수의 총 개수입니다. 음수이거나 지원되지 않는 수량은 0입니다. 인수 자체의 유형은 확인되지 않습니다.

<a name="entry-api-uo-apisignatureexists-반환값"></a>
### 반환값

`int`: `1`은 이름이 등록되었다는 뜻이고 `0`은 등록되지 않았다는 뜻입니다. C#에서는 `result != 0` 또는 `result == 0`을 사용하세요. `int`를 `true`나 `false`와 비교할 수 없습니다. 등록 여부는 서버 동작의 완료를 확인하지 않습니다.

<a name="entry-api-uo-apisignatureexists-동작"></a>
### 동작

<a name="entry-api-uo-apisignatureexists-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-apisignatureexists-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.ApiSignatureExists("UO.GetType", 1);
UO.Print("ApiSignatureExists: " + Convert.ToString(result));
```

<a name="entry-api-uo-apisignatureexists-1-uoapisignatureexists---1---직접-스크립트"></a>
#### 1. UO.ApiSignatureExists - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- 첫 번째 예에서는 명시적인 UO를 사용하여 게임 이름을 테스트합니다. 1을 반환합니다. 테스트 중인 정확한 이름과 필요한 경우 인수 수가 호출에 표시됩니다.

```csharp
return UO.ApiSignatureExists("UO.GetType",1);
```

<a name="entry-api-uo-apisignatureexists-2-uoapisignatureexists--2--스크립트-기능"></a>
#### 2. UO.ApiSignatureExists — 2 — 스크립트 기능

`UO.FindType`의 인수가 하나인 형식과 없는 형식을 확인합니다. 결과는 문자열 `"1:0"`이며, 인수가 없는 형식은 등록되지 않았습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    return Convert.ToString(UO.ApiSignatureExists("UO.FindType", 1)) + ":" + Convert.ToString(UO.ApiSignatureExists("UO.FindType", 0));
    return null;
}
```

<a name="entry-api-uo-apisignatureexists-3-uoapisignatureexists---3---시나리오-수업"></a>
#### 3. UO.ApiSignatureExists - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- 세 번째 예에는 완전한 도우미 함수가 포함되어 있습니다. 제거된 짧은 형식이나 지원되지 않는 형식을 사용 가능한 형식과 비교합니다. 매개변수 이름, 첫 번째, 두 번째 및 개수 패스 이름/개수는 변경되지 않습니다. 결과는 호출 확인의 경우 0이고 값 확인의 경우 0:1입니다.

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
        return CheckForm("UO.GetType", 0);
        return null;
    }

    dynamic CheckForm(dynamic name, dynamic count)
    {
        return UO.ApiSignatureExists(name, count);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-apisignatureexists-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-apisignatureexists-uoapisignatureexistsname-argumentcount--uoapisignatureexistsstringinteger"></a>
#### `UO.ApiSignatureExists(name, argumentCount)` — `UO.ApiSignatureExists(String,Integer)`

**매개변수:** `name` (String), `argumentCount` (Integer)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ApiSignatureExists`](KO-Runtime-Helpers-3#helper-300ad5ea123b474b).
- [`InjectionScript.Runtime.Metadata.NativeSubrutineExists`](KO-Runtime-Helpers-D#helper-d277bd32545f6cd4): `metadata.NativeSubrutineExists(NormalizeApiName(name), argumentCount)`.
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeApiName`](KO-Runtime-Helpers-6#helper-64f147eab42c6214): `NormalizeApiName(name)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int ApiSignatureExists(string name, int argumentCount)

            => metadata.NativeSubrutineExists(NormalizeApiName(name), argumentCount) ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-arm"></a>

[Українська](UO-Commands-02#entry-api-uo-arm) · [Русский](RU-UO-Commands-02#entry-api-uo-arm) · [English](EN-UO-Commands-01#entry-api-uo-arm) · [Deutsch](DE-UO-Commands-01#entry-api-uo-arm) · [Français](FR-UO-Commands-01#entry-api-uo-arm) · [Italiano](IT-UO-Commands-01#entry-api-uo-arm) · [Español](ES-UO-Commands-01#entry-api-uo-arm) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-arm) · [日本語](JA-UO-Commands-01#entry-api-uo-arm) · [한국어](KO-UO-Commands-01#entry-api-uo-arm)

<a name="entry-api-uo-arm-uoarm"></a>
## UO.Arm

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-arm-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Arm(object? name);
```

이전에 저장한 명명된 무기 및 방패 세트를 복원합니다.

<a name="entry-api-uo-arm-매개변수"></a>
### 매개변수

- `name` — "travel" 또는 "battle"과 같은 세트의 문자열 이름입니다. 이름은 대소문자를 구분합니다. 의류와 무기 세트는 별도로 저장됩니다. 둘 다에 동일한 이름이 허용됩니다. 이것은 ID 사물이나 파일 이름이 아닙니다. SetDress만 이름이 없는 것을 허용합니다. 그런 다음 DressSavedSet/EquipDressSet에 대해 별도의 세트가 기록됩니다.

<a name="entry-api-uo-arm-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 결과를 할당하거나 true와 비교하지 마세요. 저장하고 삭제하면 장비가 변경되는 것이 아니라 항목이 변경됩니다.

<a name="entry-api-uo-arm-동작"></a>
### 동작

- 의류: 레이어드 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. 무기: 1 및 2만 해당. 머리카락, 수염, 배낭, 동물, 은행은 이 세트에 포함되지 않습니다.
- 이미 로드된 특정 serial 항목은 자체 레이어에 기록됩니다. 동일한 이름을 다시 저장하면 항목이 대체됩니다. 빈 레이어도 의미가 있습니다. 복원되면 해당 점유 레이어가 자체 백팩으로 해제됩니다. 따라서 저장된 완전히 비어 있는 세트는 해당 레이어에서 항목을 제거합니다.
- 세트는 런타임 상태로 저장됩니다. 호출 자체는 파일을 생성하지 않으며 세트가 다른 프로필이나 새 런타임으로 전송된다는 것을 보장하지 않습니다. 먼저 원하는 세트를 사용된 상태로 저장합니다. 클라이언트의 일반 상태를 로드/저장하는 것은 별도의 메커니즘입니다.
- 현재와 ​​저장된 ID 사이의 정확한 일치는 다시 사용되거나 발생하지 않고 건너뜁니다. 누락된 항목은 유사한 type로 대체되지 않습니다. 한 작업이 실패해도 성공한 작업이 취소되지 않으며 다른 작업의 시도를 방해하지 않습니다. 자동 롤백은 없습니다. 연결과 로드된 내용이 필요합니다. 제거하면 실제 배낭이 사용됩니다.
- UO.Set("equipfordress", 0)는 아이템 사용 요청을 선택합니다(초기 모드). 0이 아닌 값 - 픽업/장착. 두 모드 모두에서 원하는 웨어러블 레이어를 확인합니다. 이미 착용한 아이템은 반복 사용으로 전환할 수 없습니다. DressSpeed은 요청 수락 이후 유효하며, 철회는 DropDelay를 추가로 존중합니다.
- Dress 및 Arm는 실패 시에도 void를 반환합니다. 요청이 수락되었다는 메시지는 서버의 확인을 의미하지 않습니다. 착용에 따라 계속 진행하려면 기대치가 제한된 실제 레이어를 확인하세요.
- [UO.SetDress](KO-UO-Commands-23#entry-api-uo-setdress) · [UO.Dress](KO-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](KO-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](KO-UO-Commands-23#entry-api-uo-setarm) · [UO.Arm](KO-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](KO-UO-Commands-05#entry-api-uo-dressspeed)

<a name="entry-api-uo-arm-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-arm-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Arm");
UO.Arm("battle");
```

<a name="entry-api-uo-arm-1-직접-사용---직접-스크립트"></a>
#### 1. 직접 사용 - 직접 스크립트

**매개변수와 실행 흐름:**

- 필수 세트는 동일한 런타임 상태에서 이전에 저장되어야 합니다. 각 복원 직전에 SetDress/SetArm를 호출하지 마세요. 이렇게 하면 현재 항목으로 대상을 덮어쓰게 됩니다.

```csharp
UO.Arm("battle");
```

<a name="entry-api-uo-arm-2-이름-및-쿼리-모드---스크립트-기능"></a>
#### 2. 이름 및 쿼리 모드 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0이 아닌 장비는 픽업/장비를 선택합니다. 350 — 밀리초 DressSpeed. 이러한 설정은 예제 이후 런타임에도 유지됩니다. 제거 및 착용은 서버에서 결정됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    UO.Arm("battle");
    return null;
}
```

<a name="entry-api-uo-arm-3-완전한-도우미-스크립트---스크립트-클래스"></a>
#### 3. 완전한 도우미 스크립트 - 스크립트 클래스

**매개변수와 실행 흐름:**

- lasttarget — ID 이전에 저장된 세트에 포함되어야 하는 항목입니다. 컨트롤 레이어 3는 신발을 의미하고, 1는 오른손을 의미합니다. AwaitSlot는 100 ms 일시 중지를 통해 최대 20 검사를 수행하고 명령을 반복하지 않습니다. 이는 전체 세트가 아닌 선택한 항목만 확인합니다.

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
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        UO.Arm("battle");
        return AwaitSlot(1, expected);
        return null;
    }

    dynamic AwaitSlot(dynamic layer, dynamic expected)
    {
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == expected))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-arm-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-arm-uoarmname--uoarmstring"></a>
#### `UO.Arm(name)` — `UO.Arm(String)`

**매개변수:** `name` (String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Arm`](KO-Runtime-Helpers-F#helper-f63ff3905cab5841).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](KO-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip(name, armSets, weaponLayers, "Weapon set requests processed.", "No weapons set with setarm.")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Arm(string name)

            => Equip(name, armSets, weaponLayers, "Weapon set requests processed.", "No weapons set with setarm.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-armor"></a>

[Українська](UO-Commands-02#entry-api-uo-armor) · [Русский](RU-UO-Commands-02#entry-api-uo-armor) · [English](EN-UO-Commands-01#entry-api-uo-armor) · [Deutsch](DE-UO-Commands-01#entry-api-uo-armor) · [Français](FR-UO-Commands-01#entry-api-uo-armor) · [Italiano](IT-UO-Commands-01#entry-api-uo-armor) · [Español](ES-UO-Commands-01#entry-api-uo-armor) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-armor) · [日本語](JA-UO-Commands-01#entry-api-uo-armor) · [한국어](KO-UO-Commands-01#entry-api-uo-armor)

<a name="entry-api-uo-armor-uoarmor"></a>
## UO.Armor

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-armor-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Armor();
```

현재 캐릭터의 저항 필드(물리 방어구/저항)를 읽습니다.

<a name="entry-api-uo-armor-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-armor-반환값"></a>
### 반환값

int는 클라이언트 모델의 서명된 상태 값, -32768..32767입니다. 음수 값이 유지됩니다. 0는 실제 저항, 데이터 부족 또는 플레이어 누락/파괴일 수 있습니다. GetResist는 알 수 없는 선택기에 대해 0도 제공합니다. bool, ID, 스킬 한계나 저항 한계가 아닙니다. 1는 성공이 아닌 1점을 의미합니다.

<a name="entry-api-uo-armor-동작"></a>
### 동작

- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- 게임 스레드에서 읽으면 Player가 필요합니다.PhysicalResistance 현재 플레이어가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 장비가 정렬되지 않고, 보너스가 다시 계산되지 않으며, 상태가 요청되지 않으며, 업데이트를 기다리지 않습니다. 현재 유령은 파괴된 플레이어와 동일하지 않습니다.
- PhysicalResistance - 서버 갑옷/상태 필드: 클래식 서버는 갑옷 등급을 전송할 수 있으며, 저항이 있는 규칙은 물리적 저항을 전송할 수 있습니다. API는 서로 변환되지 않으며 피해 감소율을 계산하지 않습니다. Armor 및 물리적 별칭은 동일한 필드를 읽습니다.
- CharacterStatus는 이름, 체력, 자신의 특성을 변경하기 전에 필요한 신체를 확인한 다음 각 저항 단어를 서명된 Int16으로 변환합니다. 잘린 필수 본문은 이전 데이터를 변경하지 않습니다. 선택적 꼬리 type 6는 동일한 규칙을 유지합니다. 저항 명령은 최대 한계를 읽지 않습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.
- 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다. C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-armor-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-armor-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Armor();
UO.Print("Armor: " + Convert.ToString(result));
```

<a name="entry-api-uo-armor-1-저장된-값-인쇄---직접-스크립트"></a>
#### 1. 저장된 값 인쇄 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값은 한 번의 호출 결과를 저장합니다. Convert.ToString는 로그 번호의 형식을 지정합니다. 논쟁은 없습니다. 자신의 성격을 읽을 수 있습니다.

```csharp
var value = UO.Armor();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-armor-2-두-이미지-비교---스크립트-기능"></a>
#### 2. 두 이미지 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 전후 사이에는 UO.Wait(500) 밀리초가 있습니다. 차이는 음수가 될 수 있습니다. 중간 업데이트가 누락될 수 있습니다. 일시 정지는 지연 API이 아닌 예를 나타냅니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Armor();
    await Delay(500);
    var after = UO.Armor();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-armor-3-최소-저항-테스트-기능-완료---스크립트-클래스"></a>
#### 3. 최소 저항 테스트 기능 완료 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 최소=50는 클라이언트 제한이 아닌 요구 사항의 예입니다. ResistanceAtLeast는 누락된 플레이어를 거부하고 하나의 값을 읽고 bool를 반환합니다: true 또는 값 >= 최소인 경우 false. 저항 자체는 bool가 아닙니다. 함수는 아래에 완전히 선언되어 있습니다.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Armor();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-armor-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-armor-uoarmor--uoarmor"></a>
#### `UO.Armor()` — `UO.Armor()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-1#helper-122de3509b6c7202).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](KO-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "armor": return new InjectionValue(bridge.Armor);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-attack"></a>

[Українська](UO-Commands-02#entry-api-uo-attack) · [Русский](RU-UO-Commands-02#entry-api-uo-attack) · [English](EN-UO-Commands-01#entry-api-uo-attack) · [Deutsch](DE-UO-Commands-01#entry-api-uo-attack) · [Français](FR-UO-Commands-01#entry-api-uo-attack) · [Italiano](IT-UO-Commands-01#entry-api-uo-attack) · [Español](ES-UO-Commands-01#entry-api-uo-attack) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-attack) · [日本語](JA-UO-Commands-02#entry-api-uo-attack) · [한국어](KO-UO-Commands-01#entry-api-uo-attack)

<a name="entry-api-uo-attack-uoattack"></a>
## UO.Attack

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-attack-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Attack(object? objID);
```

특정 serial에 공격 요청을 보냅니다. 사용자가 이미 대상을 선택했거나 다른 팀에서 찾은 경우에 적합합니다. 여기서는 의류/거리에 따른 독립적인 검색이 없습니다.

<a name="entry-api-uo-attack-매개변수"></a>
### 매개변수

- `objID` — 직렬 mobile: int, 10진수/16진수 문자열 또는 확인 가능한 개체 이름(예: lasttarget 또는 이름 AddObject). graphic/type 또는 클래스 이름이 아닙니다. 필수 인수입니다. 0은 싸움을 멈추라는 명령이 아닙니다. ID 없이 대상을 선택하려면 검색 또는 게임 대상을 사용하세요.

<a name="entry-api-uo-attack-반환값"></a>
### 반환값

void - 값이 없습니다. var result=UO.Attack(...)가 아닌 UO.Attack(enemy)를 별도의 줄에 작성하세요. 통화를 종료한다고 해서 히트, 손상 또는 서버 승인이 확인되는 것은 아닙니다.

<a name="entry-api-uo-attack-동작"></a>
### 동작

- 도전 자체는 죽거나, 멀리 떨어져 있거나, self, 아군, 빈 serial 또는 아이템을 밀어내지 않습니다. 선택한 대상을 확인하세요. 바람직하게는 GetMobiles/FindMan에서 mobile를 필터링합니다.
- 스크립트 요청은 GUI의 범죄 행위 확인 창을 열지 않습니다. LastAttack/NewTargetSystemSerial을 갱신하고 공격 요청을 보내며, 수락과 결과는 서버가 결정합니다. 수동 GUI 공격은 설정된 확인 절차를 유지합니다.
- 이 명령은 WarMode를 활성화하지 않고, 마우스를 더블 클릭하지 않으며, 경로를 계산하거나 반복 공격 루프를 시작하지 않습니다. 전투 모드와 이후 전투 처리는 서버에 따라 달라집니다.
- 알 수 없는 개체 이름을 가진 문자열의 경우 확인 오류가 발생할 수 있습니다. Exists 테스트는 객체의 존재를 증명하지만 그것이 mobile인지는 증명하지 않습니다. GetMobiles는 모바일로 제공됩니다.

<a name="entry-api-uo-attack-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-attack-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Attack");
UO.Attack(UO.LastTarget());
```

<a name="entry-api-uo-attack-1-확인-후-마지막으로-선택한-라이브-타겟-공격---직접-스크립트"></a>
#### 1. 확인 후 마지막으로 선택한 라이브 타겟 공격 - 직접 스크립트

**매개변수와 실행 흐름:**

- lasttarget는 아이템일 수도 있고 친근한 캐릭터일 수도 있습니다. 허용 목록에서는 이러한 경우를 제외합니다. Attack은 최대 한 번 호출됩니다.

```csharp
var selected = UO.LastTarget();
var allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true);
var i = 0;
while (Truth(i < ArrayLength(allowed)))
{
    if (Truth(allowed[i] == selected))
    {
        UO.Attack(selected);
        return null;
    }
    i += 1;
}
UO.Print("Selected target does not pass the filters");

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-attack-2-적을-먼저-찾은-후-고도가-가능할-때-공격---스크립트-기능"></a>
#### 2. 적을 먼저 찾은 후 고도가 가능할 때 공격 - 스크립트 기능

**매개변수와 실행 흐름:**

- FindMan는 serial를 반환하고 공격하지 않습니다. FindMan에는 aliveOnly가 없기 때문에 IsDead 검사가 별도로 추가됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var enemy = UO.FindMan(5, 6, true, 4, -1, -1, false);
    if (Truth(enemy == 0))
    {
        return null;
    }

    if (Truth(UO.IsDead(enemy) == 0))
    {
        UO.AddObject("enemy", enemy);
        UO.Attack(enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-attack-3-별도의-지오메트리-검사를-통한-가장-가까운-대상---시나리오-클래스"></a>
#### 3. 별도의 지오메트리 검사를 통한 가장 가까운 대상 - 시나리오 클래스

**매개변수와 실행 흐름:**

- GetMobiles는 이미 Nearest=true로 주문되었습니다. 첫 번째 목표 앞에 벽이 있으면 다음 목표를 확인합니다. visibleOnly의 존재 자체가 CheckLOS를 대체하지는 않습니다. 서버 확인은 다를 수 있습니다.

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
        var targets = UO.GetMobiles(8, 5, -1, 10, true, false, true, true);
        var i = 0;
        while (Truth(i < ArrayLength(targets)))
        {
            var enemy = targets[i];
            if (Truth(UO.CheckLOS(UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"), UO.GetX(enemy), UO.GetY(enemy), UO.GetZ(enemy), UO.WorldNum())))
            {
                UO.Attack(enemy);
                return null;
            }

            i += 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-attack-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-attack-uoattackobjid--uoattackany"></a>
#### `UO.Attack(objID)` — `UO.Attack(Any)`

**매개변수:** `objID` (Any/Integer/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-2#helper-2a86e37d17bcb40f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Attack`](KO-Runtime-Helpers-5#helper-518f157dcd908488): `bridge.Attack(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "attack": bridge.Attack(Arg(0)); return InjectionValue.Unit;
```

<a name="entry-api-uo-attack-uoattackobjid--uoattackinteger"></a>
#### `UO.Attack(objID)` — `UO.Attack(Integer)`

**매개변수:** `objID` (Any/Integer/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Attack`](KO-Runtime-Helpers-9#helper-92d9eb895bcff1af).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Attack`](KO-Runtime-Helpers-5#helper-518f157dcd908488): `bridge.Attack(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Attack(int id) => bridge.Attack(id);
```

<a name="entry-api-uo-attack-uoattackobjid--uoattackstring"></a>
#### `UO.Attack(objID)` — `UO.Attack(String)`

**매개변수:** `objID` (Any/Integer/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Attack`](KO-Runtime-Helpers-D#helper-d4ce478e011542e0).
- [`InjectionScript.Runtime.InjectionApiUO.Attack`](KO-Runtime-Helpers-9#helper-92d9eb895bcff1af): `Attack(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Attack(string id) => Attack(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


