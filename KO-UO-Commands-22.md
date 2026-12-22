# UO 명령 22

<a name="entry-api-uo-removehat"></a>

[Українська](UO-Commands-25#entry-api-uo-removehat) · [Русский](RU-UO-Commands-25#entry-api-uo-removehat) · [English](EN-UO-Commands-20#entry-api-uo-removehat) · [Deutsch](DE-UO-Commands-21#entry-api-uo-removehat) · [Français](FR-UO-Commands-21#entry-api-uo-removehat) · [Italiano](IT-UO-Commands-21#entry-api-uo-removehat) · [Español](ES-UO-Commands-21#entry-api-uo-removehat) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-removehat) · [日本語](JA-UO-Commands-23#entry-api-uo-removehat) · [한국어](KO-UO-Commands-22#entry-api-uo-removehat)

<a name="entry-api-uo-removehat-uoremovehat"></a>
## UO.RemoveHat

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-removehat-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.RemoveHat();
```

모자 레이어에서 항목 제거를 요청합니다.

<a name="entry-api-uo-removehat-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-removehat-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-removehat-동작"></a>
### 동작

- ExecuteLegacyManualAlias가 Unequip("모자")를 호출합니다. ConvertLayer 숫자 레이어인 브리지를 선택합니다. Unequip 배낭으로 이동을 요청합니다.
- 레거시 명령의 내부 Unequip(1/0) 결과는 삭제됩니다. 별도의 회선으로 전화하세요. 아이템/배낭이 없을 경우 요청이 실행되지 않을 수 있습니다. 호출 후 ObjAtLayer 검사는 로컬 상태만 읽습니다.

<a name="entry-api-uo-removehat-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-removehat-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.RemoveHat");
UO.RemoveHat();
```

<a name="entry-api-uo-removehat-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 모자 레이어에서 항목 제거를 요청합니다.

```csharp
UO.RemoveHat();
```

<a name="entry-api-uo-removehat-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias가 Unequip("모자")를 호출합니다. ConvertLayer 숫자 레이어인 브리지를 선택합니다. Unequip 배낭으로 이동을 요청합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ObjAtLayer("Hat"));
    UO.RemoveHat();
    return null;
}
```

<a name="entry-api-uo-removehat-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 레거시 명령의 내부 Unequip(1/0) 결과는 삭제됩니다. 별도의 회선으로 전화하세요. 아이템/배낭이 없을 경우 요청이 실행되지 않을 수 있습니다. 호출 후 ObjAtLayer 검사는 로컬 상태만 읽습니다.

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
        UO.RemoveHat();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Hat"));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-removehat-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-removehat-uoremovehat--uoremovehat"></a>
#### `UO.RemoveHat()` — `UO.RemoveHat()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-0#helper-0bcf51482e4989b8).
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](KO-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Hat")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "removehat": Unequip("Hat"); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-removeneckless"></a>

[Українська](UO-Commands-25#entry-api-uo-removeneckless) · [Русский](RU-UO-Commands-25#entry-api-uo-removeneckless) · [English](EN-UO-Commands-20#entry-api-uo-removeneckless) · [Deutsch](DE-UO-Commands-21#entry-api-uo-removeneckless) · [Français](FR-UO-Commands-21#entry-api-uo-removeneckless) · [Italiano](IT-UO-Commands-21#entry-api-uo-removeneckless) · [Español](ES-UO-Commands-21#entry-api-uo-removeneckless) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-removeneckless) · [日本語](JA-UO-Commands-23#entry-api-uo-removeneckless) · [한국어](KO-UO-Commands-22#entry-api-uo-removeneckless)

<a name="entry-api-uo-removeneckless-uoremoveneckless"></a>
## UO.RemoveNeckless

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-removeneckless-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.RemoveNeckless();
```

Neck 레이어에서 항목을 제거하도록 요청합니다.

<a name="entry-api-uo-removeneckless-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-removeneckless-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-removeneckless-동작"></a>
### 동작

- ExecuteLegacyManualAlias는 Unequip("목")을 호출합니다. ConvertLayer 숫자 레이어인 브리지를 선택합니다. Unequip 배낭으로 이동을 요청합니다.
- 레거시 명령의 내부 Unequip(1/0) 결과는 삭제됩니다. 별도의 회선으로 전화하세요. 아이템/배낭이 없을 경우 요청이 실행되지 않을 수 있습니다. 호출 후 ObjAtLayer 검사는 로컬 상태만 읽습니다.

<a name="entry-api-uo-removeneckless-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-removeneckless-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.RemoveNeckless");
UO.RemoveNeckless();
```

<a name="entry-api-uo-removeneckless-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- Neck 레이어에서 항목을 제거하도록 요청합니다.

```csharp
UO.RemoveNeckless();
```

<a name="entry-api-uo-removeneckless-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias는 Unequip("목")을 호출합니다. ConvertLayer 숫자 레이어인 브리지를 선택합니다. Unequip 배낭으로 이동을 요청합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ObjAtLayer("Neck"));
    UO.RemoveNeckless();
    return null;
}
```

<a name="entry-api-uo-removeneckless-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 레거시 명령의 내부 Unequip(1/0) 결과는 삭제됩니다. 별도의 회선으로 전화하세요. 아이템/배낭이 없을 경우 요청이 실행되지 않을 수 있습니다. 호출 후 ObjAtLayer 검사는 로컬 상태만 읽습니다.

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
        UO.RemoveNeckless();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Neck"));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-removeneckless-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-removeneckless-uoremoveneckless--uoremoveneckless"></a>
#### `UO.RemoveNeckless()` — `UO.RemoveNeckless()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-8#helper-84049abe4c67622d).
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](KO-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Neck")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "removeneckless": Unequip("Neck"); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-removering"></a>

[Українська](UO-Commands-25#entry-api-uo-removering) · [Русский](RU-UO-Commands-25#entry-api-uo-removering) · [English](EN-UO-Commands-20#entry-api-uo-removering) · [Deutsch](DE-UO-Commands-21#entry-api-uo-removering) · [Français](FR-UO-Commands-21#entry-api-uo-removering) · [Italiano](IT-UO-Commands-21#entry-api-uo-removering) · [Español](ES-UO-Commands-21#entry-api-uo-removering) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-removering) · [日本語](JA-UO-Commands-23#entry-api-uo-removering) · [한국어](KO-UO-Commands-22#entry-api-uo-removering)

<a name="entry-api-uo-removering-uoremovering"></a>
## UO.RemoveRing

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-removering-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.RemoveRing();
```

링 레이어에서 항목 제거를 요청합니다.

<a name="entry-api-uo-removering-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-removering-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-removering-동작"></a>
### 동작

- ExecuteLegacyManualAlias가 Unequip("벨소리")를 호출합니다. ConvertLayer 숫자 레이어인 브리지를 선택합니다. Unequip 배낭으로 이동을 요청합니다.
- 레거시 명령의 내부 Unequip(1/0) 결과는 삭제됩니다. 별도의 회선으로 전화하세요. 아이템/배낭이 없을 경우 요청이 실행되지 않을 수 있습니다. 호출 후 ObjAtLayer 검사는 로컬 상태만 읽습니다.

<a name="entry-api-uo-removering-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-removering-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.RemoveRing");
UO.RemoveRing();
```

<a name="entry-api-uo-removering-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 링 레이어에서 항목 제거를 요청합니다.

```csharp
UO.RemoveRing();
```

<a name="entry-api-uo-removering-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias가 Unequip("벨소리")를 호출합니다. ConvertLayer 숫자 레이어인 브리지를 선택합니다. Unequip 배낭으로 이동을 요청합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ObjAtLayer("Ring"));
    UO.RemoveRing();
    return null;
}
```

<a name="entry-api-uo-removering-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 레거시 명령의 내부 Unequip(1/0) 결과는 삭제됩니다. 별도의 회선으로 전화하세요. 아이템/배낭이 없을 경우 요청이 실행되지 않을 수 있습니다. 호출 후 ObjAtLayer 검사는 로컬 상태만 읽습니다.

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
        UO.RemoveRing();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Ring"));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-removering-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-removering-uoremovering--uoremovering"></a>
#### `UO.RemoveRing()` — `UO.RemoveRing()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-7#helper-785a24104a2d26a8).
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](KO-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Ring")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "removering": Unequip("Ring"); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-removeuserstatic"></a>

[Українська](UO-Commands-25#entry-api-uo-removeuserstatic) · [Русский](RU-UO-Commands-25#entry-api-uo-removeuserstatic) · [English](EN-UO-Commands-20#entry-api-uo-removeuserstatic) · [Deutsch](DE-UO-Commands-21#entry-api-uo-removeuserstatic) · [Français](FR-UO-Commands-22#entry-api-uo-removeuserstatic) · [Italiano](IT-UO-Commands-21#entry-api-uo-removeuserstatic) · [Español](ES-UO-Commands-21#entry-api-uo-removeuserstatic) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-removeuserstatic) · [日本語](JA-UO-Commands-23#entry-api-uo-removeuserstatic) · [한국어](KO-UO-Commands-22#entry-api-uo-removeuserstatic)

<a name="entry-api-uo-removeuserstatic-uoremoveuserstatic"></a>
## UO.RemoveUserStatic

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-removeuserstatic-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.RemoveUserStatic(object? id);
```

ID에서 사용자 정적 레코드를 삭제합니다.

<a name="entry-api-uo-removeuserstatic-매개변수"></a>
### 매개변수

- `id` - int ID, AddUserStatic 반환; graphic/type가 아닙니다.

<a name="entry-api-uo-removeuserstatic-반환값"></a>
### 반환값

숫자 플래그 int: 1 - 기록이 삭제되었습니다. 0 - ID가 누락되었습니다.

<a name="entry-api-uo-removeuserstatic-동작"></a>
### 동작

- 첫 번째 상태.UserStatics.제거; 삭제가 성공한 경우에만 bridge.RemoveUserStatic(id)가 호출됩니다. 표준 정적 지도 파일에는 삭제가 적용되지 않습니다.
- 로컬 사용자 정의 형상이 현재 상태에서 제거됩니다. 서버 아이템 및 기타 ID 아이템은 변경되지 않습니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-removeuserstatic-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-removeuserstatic-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.RemoveUserStatic(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-removeuserstatic-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- ID에서 사용자 정적 레코드를 삭제합니다.

```csharp
UO.Print(UO.RemoveUserStatic(1));
```

<a name="entry-api-uo-removeuserstatic-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 첫 번째 상태.UserStatics.제거; 삭제가 성공한 경우에만 bridge.RemoveUserStatic(id)가 호출됩니다. 표준 정적 지도 파일에는 삭제가 적용되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.RemoveUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-removeuserstatic-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 로컬 사용자 정의 형상이 현재 상태에서 제거됩니다. 서버 아이템 및 기타 ID 아이템은 변경되지 않습니다.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-removeuserstatic-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-removeuserstatic-uoremoveuserstaticid--uoremoveuserstaticany"></a>
#### `UO.RemoveUserStatic(id)` — `UO.RemoveUserStatic(Any)`

**매개변수:** `id` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-4#helper-4fdf839bc9bfac86).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveUserStatic`](KO-Runtime-Helpers-3#helper-317327557b75a109): `bridge.RemoveUserStatic(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "removeuserstatic":

                {

                    int id = Arg(0);

                    bool removed = state.UserStatics.Remove(id);

                    if (removed) bridge.RemoveUserStatic(id);

                    return new InjectionValue(removed ? 1 : 0);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-rename"></a>

[Українська](UO-Commands-25#entry-api-uo-rename) · [Русский](RU-UO-Commands-25#entry-api-uo-rename) · [English](EN-UO-Commands-20#entry-api-uo-rename) · [Deutsch](DE-UO-Commands-21#entry-api-uo-rename) · [Français](FR-UO-Commands-22#entry-api-uo-rename) · [Italiano](IT-UO-Commands-21#entry-api-uo-rename) · [Español](ES-UO-Commands-21#entry-api-uo-rename) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-rename) · [日本語](JA-UO-Commands-23#entry-api-uo-rename) · [한국어](KO-UO-Commands-22#entry-api-uo-rename)

<a name="entry-api-uo-rename-uorename"></a>
## UO.Rename

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-rename-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Rename(object? mobile, object? newName);
```

캐릭터/펫 이름 변경을 요청합니다.

<a name="entry-api-uo-rename-매개변수"></a>
### 매개변수

- `mobile` — 직렬/ID 개체: int, 숫자/16진수 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `newName` — ToString을 통한 텍스트; 전송된 상태로 저장됩니다.

<a name="entry-api-uo-rename-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-rename-동작"></a>
### 동작

- 순서는 serial이고 그 다음이 새 이름입니다. Bridge.RenameMobile가 GameActions.Rename(serial, 이름)에게 전화를 겁니다. API는 CanChangeName를 확인하거나 로컬 Name 자체를 변경하지 않습니다.
- 서버는 이름 바꾸기 권한을 확인합니다. 애완동물의 경우 먼저 MobileCanBeRenamed를 확인하세요. 요청이 이름 승인을 보장하지는 않습니다.

<a name="entry-api-uo-rename-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-rename-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Rename");
UO.Rename(UO.GetSerial("lasttarget"), "Companion");
```

<a name="entry-api-uo-rename-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 캐릭터/펫 이름 변경을 요청합니다.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.MobileCanBeRenamed(id)))
{
    UO.Rename(id, "Companion");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-rename-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 순서는 serial이고 그 다음이 새 이름입니다. Bridge.RenameMobile가 GameActions.Rename(serial, 이름)에게 전화를 겁니다. API는 CanChangeName를 확인하거나 로컬 Name 자체를 변경하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)) && Truth(UO.MobileCanBeRenamed(id)))
    {
        UO.Rename(id, "Guardian");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-rename-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 서버는 이름 바꾸기 권한을 확인합니다. 애완동물의 경우 먼저 MobileCanBeRenamed를 확인하세요. 요청이 이름 승인을 보장하지는 않습니다.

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
        RenamePet(UO.GetSerial("lasttarget"), "Companion");
        return null;
    }

    void RenamePet(dynamic id, dynamic name)
    {
        if (Truth(UO.MobileCanBeRenamed(id)) && Truth(Len(name) > 0))
        {
            UO.Rename(id, name);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-rename-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-rename-uorenamemobile-newname--uorenameanyany"></a>
#### `UO.Rename(mobile, newName)` — `UO.Rename(Any,Any)`

**매개변수:** `mobile` (Any), `newName` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-1#helper-1387a61308ce822c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RenameMobile`](KO-Runtime-Helpers-8#helper-86693446ce07994f): `bridge.RenameMobile(Arg(0, bridge.LastTarget), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](KO-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "rename": bridge.RenameMobile(Arg(0, bridge.LastTarget), Text(1)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-renamemobile"></a>

[Українська](UO-Commands-25#entry-api-uo-renamemobile) · [Русский](RU-UO-Commands-26#entry-api-uo-renamemobile) · [English](EN-UO-Commands-20#entry-api-uo-renamemobile) · [Deutsch](DE-UO-Commands-21#entry-api-uo-renamemobile) · [Français](FR-UO-Commands-22#entry-api-uo-renamemobile) · [Italiano](IT-UO-Commands-21#entry-api-uo-renamemobile) · [Español](ES-UO-Commands-21#entry-api-uo-renamemobile) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-renamemobile) · [日本語](JA-UO-Commands-23#entry-api-uo-renamemobile) · [한국어](KO-UO-Commands-22#entry-api-uo-renamemobile)

<a name="entry-api-uo-renamemobile-uorenamemobile"></a>
## UO.RenameMobile

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-renamemobile-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.RenameMobile(object? mobID, object? newName);
```

캐릭터/펫 이름 변경을 요청합니다.

<a name="entry-api-uo-renamemobile-매개변수"></a>
### 매개변수

- `mobID` — 직렬/ID 개체: int, 숫자/16진수 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `newName` — ToString을 통한 텍스트; 전송된 상태로 저장됩니다.

<a name="entry-api-uo-renamemobile-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-renamemobile-동작"></a>
### 동작

- 순서는 serial이고 그 다음이 새 이름입니다. Bridge.RenameMobile가 GameActions.Rename(serial, 이름)에게 전화를 겁니다. API는 CanChangeName를 확인하거나 로컬 Name 자체를 변경하지 않습니다.
- 서버는 이름 바꾸기 권한을 확인합니다. 애완동물의 경우 먼저 MobileCanBeRenamed를 확인하세요. 요청이 이름 승인을 보장하지는 않습니다.

<a name="entry-api-uo-renamemobile-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-renamemobile-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.RenameMobile");
UO.RenameMobile(UO.GetSerial("lasttarget"), "Companion");
```

<a name="entry-api-uo-renamemobile-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 캐릭터/펫 이름 변경을 요청합니다.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.MobileCanBeRenamed(id)))
{
    UO.RenameMobile(id, "Companion");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-renamemobile-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 순서는 serial이고 그 다음이 새 이름입니다. Bridge.RenameMobile가 GameActions.Rename(serial, 이름)에게 전화를 겁니다. API는 CanChangeName를 확인하거나 로컬 Name 자체를 변경하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)) && Truth(UO.MobileCanBeRenamed(id)))
    {
        UO.RenameMobile(id, "Guardian");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-renamemobile-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 서버는 이름 바꾸기 권한을 확인합니다. 애완동물의 경우 먼저 MobileCanBeRenamed를 확인하세요. 요청이 이름 승인을 보장하지는 않습니다.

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
        RenamePet(UO.GetSerial("lasttarget"), "Companion");
        return null;
    }

    void RenamePet(dynamic id, dynamic name)
    {
        if (Truth(UO.MobileCanBeRenamed(id)) && Truth(Len(name) > 0))
        {
            UO.RenameMobile(id, name);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-renamemobile-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-renamemobile-uorenamemobilemobid-newname--uorenamemobileanyany"></a>
#### `UO.RenameMobile(mobID, newName)` — `UO.RenameMobile(Any,Any)`

**매개변수:** `mobID` (Any), `newName` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-0#helper-06692ce79f3865ba).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RenameMobile`](KO-Runtime-Helpers-8#helper-86693446ce07994f): `bridge.RenameMobile(Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "renamemobile": bridge.RenameMobile(Arg(0), Text(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-reqprofile"></a>

[Українська](UO-Commands-25#entry-api-uo-reqprofile) · [Русский](RU-UO-Commands-26#entry-api-uo-reqprofile) · [English](EN-UO-Commands-20#entry-api-uo-reqprofile) · [Deutsch](DE-UO-Commands-21#entry-api-uo-reqprofile) · [Français](FR-UO-Commands-22#entry-api-uo-reqprofile) · [Italiano](IT-UO-Commands-21#entry-api-uo-reqprofile) · [Español](ES-UO-Commands-21#entry-api-uo-reqprofile) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-reqprofile) · [日本語](JA-UO-Commands-23#entry-api-uo-reqprofile) · [한국어](KO-UO-Commands-22#entry-api-uo-reqprofile)

<a name="entry-api-uo-reqprofile-uoreqprofile"></a>
## UO.ReqProfile

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-reqprofile-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.ReqProfile();
void UO.ReqProfile(object? mobile);
```

캐릭터의 알려진 프로필 텍스트를 인쇄합니다.

<a name="entry-api-uo-reqprofile-매개변수"></a>
### 매개변수

- `mobile` - 선택사항 serial/별칭. 인수 없음 - "lasttarget". 이것은 로컬 설정 프로필 ClassicUO이 아닙니다.

<a name="entry-api-uo-reqprofile-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-reqprofile-동작"></a>
### 동작

- ExecuteLegacyManualAlias가 GetProfile을 호출한 다음 SystemMessage를 호출합니다. Bridge.GetProfile는 RequestProfile를 보낸 다음 최대 3초 동안 CharacterPanels.Profile.CurrentText를 확인하고 25 ms를 일시 중지합니다. 이미 존재하는 텍스트는 즉시 반환될 수 있습니다. 시간 초과를 사용하면 메시지가 표시되고 빈 줄이 표시됩니다. 이 명령은 텍스트를 인쇄하지만 반환하지는 않습니다.
- string 값에는 UO.GetProfile를 사용하세요. 텍스트의 존재는 성공적인 이름 변경이나 캐릭터 상태의 증거가 아닙니다.

<a name="entry-api-uo-reqprofile-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-reqprofile-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.ReqProfile");
UO.ReqProfile();
```

<a name="entry-api-uo-reqprofile-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 캐릭터의 알려진 프로필 텍스트를 인쇄합니다.

```csharp
UO.ReqProfile();
```

<a name="entry-api-uo-reqprofile-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias가 GetProfile을 호출한 다음 SystemMessage를 호출합니다. Bridge.GetProfile는 RequestProfile를 보낸 다음 최대 3초 동안 CharacterPanels.Profile.CurrentText를 확인하고 25 ms를 일시 중지합니다. 이미 존재하는 텍스트는 즉시 반환될 수 있습니다. 시간 초과를 사용하면 메시지가 표시되고 빈 줄이 표시됩니다. 이 명령은 텍스트를 인쇄하지만 반환하지는 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ReqProfile("self");
    return null;
}
```

<a name="entry-api-uo-reqprofile-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- string 값에는 UO.GetProfile를 사용하세요. 텍스트의 존재는 성공적인 이름 변경이나 캐릭터 상태의 증거가 아닙니다.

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
            UO.ReqProfile(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-reqprofile-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-reqprofile-uoreqprofile--uoreqprofile"></a>
#### `UO.ReqProfile()` — `UO.ReqProfile()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-0#helper-0e597eef8a2f6657).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](KO-Runtime-Helpers-B#helper-b2188aa159bbcf8f): `GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget"))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "reqprofile":

                    SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")));

                    break;
```

<a name="entry-api-uo-reqprofile-uoreqprofilemobile--uoreqprofileany"></a>
#### `UO.ReqProfile(mobile)` — `UO.ReqProfile(Any)`

**매개변수:** `mobile` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-0#helper-0e597eef8a2f6657).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](KO-Runtime-Helpers-B#helper-b2188aa159bbcf8f): `GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget"))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "reqprofile":

                    SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-reqvirtuesgump"></a>

[Українська](UO-Commands-25#entry-api-uo-reqvirtuesgump) · [Русский](RU-UO-Commands-26#entry-api-uo-reqvirtuesgump) · [English](EN-UO-Commands-20#entry-api-uo-reqvirtuesgump) · [Deutsch](DE-UO-Commands-21#entry-api-uo-reqvirtuesgump) · [Français](FR-UO-Commands-22#entry-api-uo-reqvirtuesgump) · [Italiano](IT-UO-Commands-21#entry-api-uo-reqvirtuesgump) · [Español](ES-UO-Commands-21#entry-api-uo-reqvirtuesgump) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-reqvirtuesgump) · [日本語](JA-UO-Commands-23#entry-api-uo-reqvirtuesgump) · [한국어](KO-UO-Commands-22#entry-api-uo-reqvirtuesgump)

<a name="entry-api-uo-reqvirtuesgump-uoreqvirtuesgump"></a>
## UO.ReqVirtuesGump

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-reqvirtuesgump-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.ReqVirtuesGump();
```

캐릭터의 미덕 창을 요청합니다.

<a name="entry-api-uo-reqvirtuesgump-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-reqvirtuesgump-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-reqvirtuesgump-동작"></a>
### 동작

- RequestVirtuesGump, 플레이어가 있으면 gumpID=0x1CD, 버튼=1 및 serial 문자로 ReplyGump을 호출합니다. 플레이어가 없으면 요청이 없습니다.
- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

<a name="entry-api-uo-reqvirtuesgump-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-reqvirtuesgump-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.ReqVirtuesGump");
UO.ReqVirtuesGump();
```

<a name="entry-api-uo-reqvirtuesgump-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 캐릭터의 미덕 창을 요청합니다.

```csharp
UO.ReqVirtuesGump();
```

<a name="entry-api-uo-reqvirtuesgump-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- RequestVirtuesGump, 플레이어가 있으면 gumpID=0x1CD, 버튼=1 및 serial 문자로 ReplyGump을 호출합니다. 플레이어가 없으면 요청이 없습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Self() != 0))
    {
        UO.ReqVirtuesGump();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-reqvirtuesgump-3-전체-도우미-기능---스크립트-클래스"></a>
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
        UO.ReqVirtuesGump();
        UO.Wait(500);
        UO.Print(UO.GetGumpsCount());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-reqvirtuesgump-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-reqvirtuesgump-uoreqvirtuesgump--uoreqvirtuesgump"></a>
#### `UO.ReqVirtuesGump()` — `UO.ReqVirtuesGump()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-A#helper-a6d8fc3e1551d9d6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestVirtuesGump`](KO-Runtime-Helpers-6#helper-6289b0b09ce205e6): `bridge.RequestVirtuesGump()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "reqvirtuesgump": bridge.RequestVirtuesGump(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-requestcontextmenu"></a>

[Українська](UO-Commands-25#entry-api-uo-requestcontextmenu) · [Русский](RU-UO-Commands-26#entry-api-uo-requestcontextmenu) · [English](EN-UO-Commands-20#entry-api-uo-requestcontextmenu) · [Deutsch](DE-UO-Commands-21#entry-api-uo-requestcontextmenu) · [Français](FR-UO-Commands-22#entry-api-uo-requestcontextmenu) · [Italiano](IT-UO-Commands-21#entry-api-uo-requestcontextmenu) · [Español](ES-UO-Commands-21#entry-api-uo-requestcontextmenu) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-requestcontextmenu) · [日本語](JA-UO-Commands-23#entry-api-uo-requestcontextmenu) · [한국어](KO-UO-Commands-22#entry-api-uo-requestcontextmenu)

<a name="entry-api-uo-requestcontextmenu-uorequestcontextmenu"></a>
## UO.RequestContextMenu

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-requestcontextmenu-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.RequestContextMenu(object? objID);
```

개체의 상황에 맞는 메뉴를 요청합니다.

<a name="entry-api-uo-requestcontextmenu-매개변수"></a>
### 매개변수

- `objID` — 직렬/ID 개체: int, 숫자/16진수 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.

<a name="entry-api-uo-requestcontextmenu-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-requestcontextmenu-동작"></a>
### 동작

- 스크립트의 명시적 요청에는 Shift가 필요 없고 GUI HoldShiftForContext 설정의 영향을 받지 않습니다. 응답은 GetContextMenu로 따로 읽으며 항목을 선택하지 않습니다. 일반 GUI 클릭은 Shift 검사를 유지합니다.
- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

<a name="entry-api-uo-requestcontextmenu-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-requestcontextmenu-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.RequestContextMenu");
UO.RequestContextMenu(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-requestcontextmenu-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 개체의 상황에 맞는 메뉴를 요청합니다.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestContextMenu(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-requestcontextmenu-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 스크립트의 명시적 요청에는 Shift가 필요 없고 GUI HoldShiftForContext 설정의 영향을 받지 않습니다. 응답은 GetContextMenu로 따로 읽으며 항목을 선택하지 않습니다. 일반 GUI 클릭은 Shift 검사를 유지합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.RequestContextMenu(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-requestcontextmenu-3-전체-도우미-기능---스크립트-클래스"></a>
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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.RequestContextMenu(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-requestcontextmenu-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-requestcontextmenu-uorequestcontextmenuobjid--uorequestcontextmenuany"></a>
#### `UO.RequestContextMenu(objID)` — `UO.RequestContextMenu(Any)`

**매개변수:** `objID` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-6#helper-64030c7faa9d8334).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestContextMenu`](KO-Runtime-Helpers-D#helper-d8aa8bddee0bd98d): `bridge.RequestContextMenu(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "requestcontextmenu": bridge.RequestContextMenu(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-requeststats"></a>

[Українська](UO-Commands-26#entry-api-uo-requeststats) · [Русский](RU-UO-Commands-26#entry-api-uo-requeststats) · [English](EN-UO-Commands-20#entry-api-uo-requeststats) · [Deutsch](DE-UO-Commands-21#entry-api-uo-requeststats) · [Français](FR-UO-Commands-22#entry-api-uo-requeststats) · [Italiano](IT-UO-Commands-21#entry-api-uo-requeststats) · [Español](ES-UO-Commands-21#entry-api-uo-requeststats) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-requeststats) · [日本語](JA-UO-Commands-23#entry-api-uo-requeststats) · [한국어](KO-UO-Commands-22#entry-api-uo-requeststats)

<a name="entry-api-uo-requeststats-uorequeststats"></a>
## UO.RequestStats

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-requeststats-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.RequestStats(object? objID);
```

serial로 캐릭터의 상태를 요청합니다.

<a name="entry-api-uo-requeststats-매개변수"></a>
### 매개변수

- `objID` — 직렬/ID 개체: int, 숫자/16진수 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.

<a name="entry-api-uo-requeststats-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-requeststats-동작"></a>
### 동작

- RequestStats는 RequestMobileStatus(_world, serial, true)을 호출합니다. 호출은 특성 배열을 반환하지 않으며 응답을 기다리지 않습니다. GetHP/GetStr 다음에 로컬 모델을 읽습니다.
- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

<a name="entry-api-uo-requeststats-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-requeststats-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.RequestStats");
UO.RequestStats(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-requeststats-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- serial로 캐릭터의 상태를 요청합니다.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestStats(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-requeststats-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- RequestStats는 RequestMobileStatus(_world, serial, true)을 호출합니다. 호출은 특성 배열을 반환하지 않으며 응답을 기다리지 않습니다. GetHP/GetStr 다음에 로컬 모델을 읽습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.RequestStats(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-requeststats-3-전체-도우미-기능---스크립트-클래스"></a>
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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.RequestStats(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-requeststats-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-requeststats-uorequeststatsobjid--uorequeststatsany"></a>
#### `UO.RequestStats(objID)` — `UO.RequestStats(Any)`

**매개변수:** `objID` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-4#helper-4a108fd7c54cfdd3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestStats`](KO-Runtime-Helpers-C#helper-c9d10f51d414e453): `bridge.RequestStats(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "requeststats": bridge.RequestStats(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-resetprofile"></a>

[Українська](UO-Commands-26#entry-api-uo-resetprofile) · [Русский](RU-UO-Commands-26#entry-api-uo-resetprofile) · [English](EN-UO-Commands-20#entry-api-uo-resetprofile) · [Deutsch](DE-UO-Commands-21#entry-api-uo-resetprofile) · [Français](FR-UO-Commands-22#entry-api-uo-resetprofile) · [Italiano](IT-UO-Commands-21#entry-api-uo-resetprofile) · [Español](ES-UO-Commands-21#entry-api-uo-resetprofile) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-resetprofile) · [日本語](JA-UO-Commands-23#entry-api-uo-resetprofile) · [한국어](KO-UO-Commands-22#entry-api-uo-resetprofile)

<a name="entry-api-uo-resetprofile-uoresetprofile"></a>
## UO.ResetProfile

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-resetprofile-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.ResetProfile();
```

활성 프로필을 기본값으로 재설정합니다.

<a name="entry-api-uo-resetprofile-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-resetprofile-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-resetprofile-동작"></a>
### 동작

- ResetProfile가 ProfileManager.ResetCurrentProfileToDefault를 호출합니다. 활성 프로필이 없으면 오류가 표시됩니다. 로컬 설정을 변경하므로 저장된 사용자 값이 손실될 수 있습니다.
- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

<a name="entry-api-uo-resetprofile-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-resetprofile-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.ResetProfile");
UO.ResetProfile();
```

<a name="entry-api-uo-resetprofile-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 활성 프로필을 기본값으로 재설정합니다.

```csharp
UO.ResetProfile();
```

<a name="entry-api-uo-resetprofile-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ResetProfile가 ProfileManager.ResetCurrentProfileToDefault를 호출합니다. 활성 프로필이 없으면 오류가 표시됩니다. 로컬 설정을 변경하므로 저장된 사용자 값이 손실될 수 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.ResetProfile();
    return null;
}
```

<a name="entry-api-uo-resetprofile-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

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
        UO.ResetProfile();
        UO.SaveConfig();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-resetprofile-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-resetprofile-uoresetprofile--uoresetprofile"></a>
#### `UO.ResetProfile()` — `UO.ResetProfile()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-C#helper-c9cec2dc5efa45f3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResetProfile`](KO-Runtime-Helpers-0#helper-0b4cbedf06f0c46b): `bridge.ResetProfile()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "resetprofile": bridge.ResetProfile(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-resistcold"></a>

[Українська](UO-Commands-26#entry-api-uo-resistcold) · [Русский](RU-UO-Commands-26#entry-api-uo-resistcold) · [English](EN-UO-Commands-20#entry-api-uo-resistcold) · [Deutsch](DE-UO-Commands-21#entry-api-uo-resistcold) · [Français](FR-UO-Commands-22#entry-api-uo-resistcold) · [Italiano](IT-UO-Commands-21#entry-api-uo-resistcold) · [Español](ES-UO-Commands-21#entry-api-uo-resistcold) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-resistcold) · [日本語](JA-UO-Commands-23#entry-api-uo-resistcold) · [한국어](KO-UO-Commands-22#entry-api-uo-resistcold)

<a name="entry-api-uo-resistcold-uoresistcold"></a>
## UO.ResistCold

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-resistcold-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.ResistCold();
```

현재 캐릭터의 저항 필드: 콜드를 읽습니다.

<a name="entry-api-uo-resistcold-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-resistcold-반환값"></a>
### 반환값

int는 클라이언트 모델의 서명된 상태 값, -32768..32767입니다. 음수 값이 유지됩니다. 0는 실제 저항, 데이터 부족 또는 플레이어 누락/파괴일 수 있습니다. GetResist는 알 수 없는 선택기에 대해 0도 제공합니다. bool, ID, 스킬 한계나 저항 한계가 아닙니다. 1는 성공이 아닌 1점을 의미합니다.

<a name="entry-api-uo-resistcold-동작"></a>
### 동작

- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- 게임 스레드에서 읽으면 Player가 필요합니다.ColdResistance 현재 플레이어가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 장비가 정렬되지 않고, 보너스가 다시 계산되지 않으며, 상태가 요청되지 않으며, 업데이트를 기다리지 않습니다. 현재 유령은 파괴된 플레이어와 동일하지 않습니다.
- 요소 필드는 확장된 CharacterStatus (0x11), type >= 4로 제공됩니다. 명령 자체는 서버 시대를 확인하지 않습니다. 이러한 필드가 없는 압축/이전 상태는 이전 캐시를 그대로 유지합니다. 새 플레이어는 처음에는 0입니다. 독 저항은 Poisoned 플래그가 아닙니다. 또한 주문 저항 스킬도 아닙니다.
- CharacterStatus는 이름, 체력, 자신의 특성을 변경하기 전에 필요한 신체를 확인한 다음 각 저항 단어를 서명된 Int16으로 변환합니다. 잘린 필수 본문은 이전 데이터를 변경하지 않습니다. 선택적 꼬리 type 6는 동일한 규칙을 유지합니다. 저항 명령은 최대 한계를 읽지 않습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.
- 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다. C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-resistcold-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-resistcold-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.ResistCold();
UO.Print("ResistCold: " + Convert.ToString(result));
```

<a name="entry-api-uo-resistcold-1-저장된-값-인쇄---직접-스크립트"></a>
#### 1. 저장된 값 인쇄 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값은 한 번의 호출 결과를 저장합니다. Convert.ToString는 로그 번호의 형식을 지정합니다. 논쟁은 없습니다. 자신의 성격을 읽을 수 있습니다.

```csharp
var value = UO.ResistCold();
UO.Print("ColdResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-resistcold-2-두-이미지-비교---스크립트-기능"></a>
#### 2. 두 이미지 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 전후 사이에는 UO.Wait(500) 밀리초가 있습니다. 차이는 음수가 될 수 있습니다. 중간 업데이트가 누락될 수 있습니다. 일시 정지는 지연 API이 아닌 예를 나타냅니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ResistCold();
    await Delay(500);
    var after = UO.ResistCold();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-resistcold-3-최소-저항-테스트-기능-완료---스크립트-클래스"></a>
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

        var value = UO.ResistCold();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-resistcold-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-resistcold-uoresistcold--uoresistcold"></a>
#### `UO.ResistCold()` — `UO.ResistCold()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [ResistCold]`](KO-Runtime-Helpers-2#helper-23d20c9b3caf4567).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](KO-Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.ColdResistance
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-resistenergy"></a>

[Українська](UO-Commands-26#entry-api-uo-resistenergy) · [Русский](RU-UO-Commands-26#entry-api-uo-resistenergy) · [English](EN-UO-Commands-20#entry-api-uo-resistenergy) · [Deutsch](DE-UO-Commands-21#entry-api-uo-resistenergy) · [Français](FR-UO-Commands-22#entry-api-uo-resistenergy) · [Italiano](IT-UO-Commands-21#entry-api-uo-resistenergy) · [Español](ES-UO-Commands-21#entry-api-uo-resistenergy) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-resistenergy) · [日本語](JA-UO-Commands-23#entry-api-uo-resistenergy) · [한국어](KO-UO-Commands-22#entry-api-uo-resistenergy)

<a name="entry-api-uo-resistenergy-uoresistenergy"></a>
## UO.ResistEnergy

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-resistenergy-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.ResistEnergy();
```

현재 캐릭터의 저항장인 에너지를 읽습니다.

<a name="entry-api-uo-resistenergy-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-resistenergy-반환값"></a>
### 반환값

int는 클라이언트 모델의 서명된 상태 값, -32768..32767입니다. 음수 값이 유지됩니다. 0는 실제 저항, 데이터 부족 또는 플레이어 누락/파괴일 수 있습니다. GetResist는 알 수 없는 선택기에 대해 0도 제공합니다. bool, ID, 스킬 한계나 저항 한계가 아닙니다. 1는 성공이 아닌 1점을 의미합니다.

<a name="entry-api-uo-resistenergy-동작"></a>
### 동작

- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- 게임 스레드에서 읽으면 Player가 필요합니다.EnergyResistance 현재 플레이어가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 장비가 정렬되지 않고, 보너스가 다시 계산되지 않으며, 상태가 요청되지 않으며, 업데이트를 기다리지 않습니다. 현재 유령은 파괴된 플레이어와 동일하지 않습니다.
- 요소 필드는 확장된 CharacterStatus (0x11), type >= 4로 제공됩니다. 명령 자체는 서버 시대를 확인하지 않습니다. 이러한 필드가 없는 압축/이전 상태는 이전 캐시를 그대로 유지합니다. 새 플레이어는 처음에는 0입니다. 독 저항은 Poisoned 플래그가 아닙니다. 또한 주문 저항 스킬도 아닙니다.
- CharacterStatus는 이름, 체력, 자신의 특성을 변경하기 전에 필요한 신체를 확인한 다음 각 저항 단어를 서명된 Int16으로 변환합니다. 잘린 필수 본문은 이전 데이터를 변경하지 않습니다. 선택적 꼬리 type 6는 동일한 규칙을 유지합니다. 저항 명령은 최대 한계를 읽지 않습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.
- 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다. C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-resistenergy-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-resistenergy-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.ResistEnergy();
UO.Print("ResistEnergy: " + Convert.ToString(result));
```

<a name="entry-api-uo-resistenergy-1-저장된-값-인쇄---직접-스크립트"></a>
#### 1. 저장된 값 인쇄 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값은 한 번의 호출 결과를 저장합니다. Convert.ToString는 로그 번호의 형식을 지정합니다. 논쟁은 없습니다. 자신의 성격을 읽을 수 있습니다.

```csharp
var value = UO.ResistEnergy();
UO.Print("EnergyResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-resistenergy-2-두-이미지-비교---스크립트-기능"></a>
#### 2. 두 이미지 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 전후 사이에는 UO.Wait(500) 밀리초가 있습니다. 차이는 음수가 될 수 있습니다. 중간 업데이트가 누락될 수 있습니다. 일시 정지는 지연 API이 아닌 예를 나타냅니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ResistEnergy();
    await Delay(500);
    var after = UO.ResistEnergy();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-resistenergy-3-최소-저항-테스트-기능-완료---스크립트-클래스"></a>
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

        var value = UO.ResistEnergy();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-resistenergy-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-resistenergy-uoresistenergy--uoresistenergy"></a>
#### `UO.ResistEnergy()` — `UO.ResistEnergy()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [ResistEnergy]`](KO-Runtime-Helpers-2#helper-25fcdaebcdd0153b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](KO-Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.EnergyResistance
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-resistfire"></a>

[Українська](UO-Commands-26#entry-api-uo-resistfire) · [Русский](RU-UO-Commands-26#entry-api-uo-resistfire) · [English](EN-UO-Commands-20#entry-api-uo-resistfire) · [Deutsch](DE-UO-Commands-21#entry-api-uo-resistfire) · [Français](FR-UO-Commands-22#entry-api-uo-resistfire) · [Italiano](IT-UO-Commands-21#entry-api-uo-resistfire) · [Español](ES-UO-Commands-21#entry-api-uo-resistfire) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-resistfire) · [日本語](JA-UO-Commands-23#entry-api-uo-resistfire) · [한국어](KO-UO-Commands-22#entry-api-uo-resistfire)

<a name="entry-api-uo-resistfire-uoresistfire"></a>
## UO.ResistFire

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-resistfire-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.ResistFire();
```

현재 캐릭터의 저항 필드인 불을 읽습니다.

<a name="entry-api-uo-resistfire-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-resistfire-반환값"></a>
### 반환값

int는 클라이언트 모델의 서명된 상태 값, -32768..32767입니다. 음수 값이 유지됩니다. 0는 실제 저항, 데이터 부족 또는 플레이어 누락/파괴일 수 있습니다. GetResist는 알 수 없는 선택기에 대해 0도 제공합니다. bool, ID, 스킬 한계나 저항 한계가 아닙니다. 1는 성공이 아닌 1점을 의미합니다.

<a name="entry-api-uo-resistfire-동작"></a>
### 동작

- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- 게임 스레드에서 읽으면 Player가 필요합니다.FireResistance 현재 플레이어가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 장비가 정렬되지 않고, 보너스가 다시 계산되지 않으며, 상태가 요청되지 않으며, 업데이트를 기다리지 않습니다. 현재 유령은 파괴된 플레이어와 동일하지 않습니다.
- 요소 필드는 확장된 CharacterStatus (0x11), type >= 4로 제공됩니다. 명령 자체는 서버 시대를 확인하지 않습니다. 이러한 필드가 없는 압축/이전 상태는 이전 캐시를 그대로 유지합니다. 새 플레이어는 처음에는 0입니다. 독 저항은 Poisoned 플래그가 아닙니다. 또한 주문 저항 스킬도 아닙니다.
- CharacterStatus는 이름, 체력, 자신의 특성을 변경하기 전에 필요한 신체를 확인한 다음 각 저항 단어를 서명된 Int16으로 변환합니다. 잘린 필수 본문은 이전 데이터를 변경하지 않습니다. 선택적 꼬리 type 6는 동일한 규칙을 유지합니다. 저항 명령은 최대 한계를 읽지 않습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.
- 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다. C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-resistfire-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-resistfire-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.ResistFire();
UO.Print("ResistFire: " + Convert.ToString(result));
```

<a name="entry-api-uo-resistfire-1-저장된-값-인쇄---직접-스크립트"></a>
#### 1. 저장된 값 인쇄 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값은 한 번의 호출 결과를 저장합니다. Convert.ToString는 로그 번호의 형식을 지정합니다. 논쟁은 없습니다. 자신의 성격을 읽을 수 있습니다.

```csharp
var value = UO.ResistFire();
UO.Print("FireResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-resistfire-2-두-이미지-비교---스크립트-기능"></a>
#### 2. 두 이미지 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 전후 사이에는 UO.Wait(500) 밀리초가 있습니다. 차이는 음수가 될 수 있습니다. 중간 업데이트가 누락될 수 있습니다. 일시 정지는 지연 API이 아닌 예를 나타냅니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ResistFire();
    await Delay(500);
    var after = UO.ResistFire();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-resistfire-3-최소-저항-테스트-기능-완료---스크립트-클래스"></a>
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

        var value = UO.ResistFire();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-resistfire-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-resistfire-uoresistfire--uoresistfire"></a>
#### `UO.ResistFire()` — `UO.ResistFire()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [ResistFire]`](KO-Runtime-Helpers-9#helper-90f7fbb76b6d9fa1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](KO-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): `bridge.FireResistance`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.FireResistance
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-resistphysical"></a>

[Українська](UO-Commands-26#entry-api-uo-resistphysical) · [Русский](RU-UO-Commands-26#entry-api-uo-resistphysical) · [English](EN-UO-Commands-20#entry-api-uo-resistphysical) · [Deutsch](DE-UO-Commands-21#entry-api-uo-resistphysical) · [Français](FR-UO-Commands-22#entry-api-uo-resistphysical) · [Italiano](IT-UO-Commands-21#entry-api-uo-resistphysical) · [Español](ES-UO-Commands-21#entry-api-uo-resistphysical) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-resistphysical) · [日本語](JA-UO-Commands-23#entry-api-uo-resistphysical) · [한국어](KO-UO-Commands-22#entry-api-uo-resistphysical)

<a name="entry-api-uo-resistphysical-uoresistphysical"></a>
## UO.ResistPhysical

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-resistphysical-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.ResistPhysical();
```

현재 캐릭터의 저항 필드(물리 방어구/저항)를 읽습니다.

<a name="entry-api-uo-resistphysical-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-resistphysical-반환값"></a>
### 반환값

int는 클라이언트 모델의 서명된 상태 값, -32768..32767입니다. 음수 값이 유지됩니다. 0는 실제 저항, 데이터 부족 또는 플레이어 누락/파괴일 수 있습니다. GetResist는 알 수 없는 선택기에 대해 0도 제공합니다. bool, ID, 스킬 한계나 저항 한계가 아닙니다. 1는 성공이 아닌 1점을 의미합니다.

<a name="entry-api-uo-resistphysical-동작"></a>
### 동작

- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- 게임 스레드에서 읽으면 Player가 필요합니다.PhysicalResistance 현재 플레이어가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 장비가 정렬되지 않고, 보너스가 다시 계산되지 않으며, 상태가 요청되지 않으며, 업데이트를 기다리지 않습니다. 현재 유령은 파괴된 플레이어와 동일하지 않습니다.
- PhysicalResistance - 서버 갑옷/상태 필드: 클래식 서버는 갑옷 등급을 전송할 수 있으며, 저항이 있는 규칙은 물리적 저항을 전송할 수 있습니다. API는 서로 변환되지 않으며 피해 감소율을 계산하지 않습니다. Armor 및 물리적 별칭은 동일한 필드를 읽습니다.
- CharacterStatus는 이름, 체력, 자신의 특성을 변경하기 전에 필요한 신체를 확인한 다음 각 저항 단어를 서명된 Int16으로 변환합니다. 잘린 필수 본문은 이전 데이터를 변경하지 않습니다. 선택적 꼬리 type 6는 동일한 규칙을 유지합니다. 저항 명령은 최대 한계를 읽지 않습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.
- 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다. C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-resistphysical-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-resistphysical-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.ResistPhysical();
UO.Print("ResistPhysical: " + Convert.ToString(result));
```

<a name="entry-api-uo-resistphysical-1-저장된-값-인쇄---직접-스크립트"></a>
#### 1. 저장된 값 인쇄 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값은 한 번의 호출 결과를 저장합니다. Convert.ToString는 로그 번호의 형식을 지정합니다. 논쟁은 없습니다. 자신의 성격을 읽을 수 있습니다.

```csharp
var value = UO.ResistPhysical();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-resistphysical-2-두-이미지-비교---스크립트-기능"></a>
#### 2. 두 이미지 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 전후 사이에는 UO.Wait(500) 밀리초가 있습니다. 차이는 음수가 될 수 있습니다. 중간 업데이트가 누락될 수 있습니다. 일시 정지는 지연 API이 아닌 예를 나타냅니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ResistPhysical();
    await Delay(500);
    var after = UO.ResistPhysical();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-resistphysical-3-최소-저항-테스트-기능-완료---스크립트-클래스"></a>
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

        var value = UO.ResistPhysical();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-resistphysical-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-resistphysical-uoresistphysical--uoresistphysical"></a>
#### `UO.ResistPhysical()` — `UO.ResistPhysical()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [ResistPhysical]`](KO-Runtime-Helpers-8#helper-8e30cdfdb2e0e596).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](KO-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-resistpoison"></a>

[Українська](UO-Commands-26#entry-api-uo-resistpoison) · [Русский](RU-UO-Commands-26#entry-api-uo-resistpoison) · [English](EN-UO-Commands-20#entry-api-uo-resistpoison) · [Deutsch](DE-UO-Commands-21#entry-api-uo-resistpoison) · [Français](FR-UO-Commands-22#entry-api-uo-resistpoison) · [Italiano](IT-UO-Commands-21#entry-api-uo-resistpoison) · [Español](ES-UO-Commands-21#entry-api-uo-resistpoison) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-resistpoison) · [日本語](JA-UO-Commands-23#entry-api-uo-resistpoison) · [한국어](KO-UO-Commands-22#entry-api-uo-resistpoison)

<a name="entry-api-uo-resistpoison-uoresistpoison"></a>
## UO.ResistPoison

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-resistpoison-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.ResistPoison();
```

현재 캐릭터의 저항 필드인 독을 읽습니다.

<a name="entry-api-uo-resistpoison-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-resistpoison-반환값"></a>
### 반환값

int는 클라이언트 모델의 서명된 상태 값, -32768..32767입니다. 음수 값이 유지됩니다. 0는 실제 저항, 데이터 부족 또는 플레이어 누락/파괴일 수 있습니다. GetResist는 알 수 없는 선택기에 대해 0도 제공합니다. bool, ID, 스킬 한계나 저항 한계가 아닙니다. 1는 성공이 아닌 1점을 의미합니다.

<a name="entry-api-uo-resistpoison-동작"></a>
### 동작

- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- 게임 스레드에서 읽으면 Player가 필요합니다.PoisonResistance 현재 플레이어가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 장비가 정렬되지 않고, 보너스가 다시 계산되지 않으며, 상태가 요청되지 않으며, 업데이트를 기다리지 않습니다. 현재 유령은 파괴된 플레이어와 동일하지 않습니다.
- 요소 필드는 확장된 CharacterStatus (0x11), type >= 4로 제공됩니다. 명령 자체는 서버 시대를 확인하지 않습니다. 이러한 필드가 없는 압축/이전 상태는 이전 캐시를 그대로 유지합니다. 새 플레이어는 처음에는 0입니다. 독 저항은 Poisoned 플래그가 아닙니다. 또한 주문 저항 스킬도 아닙니다.
- CharacterStatus는 이름, 체력, 자신의 특성을 변경하기 전에 필요한 신체를 확인한 다음 각 저항 단어를 서명된 Int16으로 변환합니다. 잘린 필수 본문은 이전 데이터를 변경하지 않습니다. 선택적 꼬리 type 6는 동일한 규칙을 유지합니다. 저항 명령은 최대 한계를 읽지 않습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.
- 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다. C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-resistpoison-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-resistpoison-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.ResistPoison();
UO.Print("ResistPoison: " + Convert.ToString(result));
```

<a name="entry-api-uo-resistpoison-1-저장된-값-인쇄---직접-스크립트"></a>
#### 1. 저장된 값 인쇄 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값은 한 번의 호출 결과를 저장합니다. Convert.ToString는 로그 번호의 형식을 지정합니다. 논쟁은 없습니다. 자신의 성격을 읽을 수 있습니다.

```csharp
var value = UO.ResistPoison();
UO.Print("PoisonResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-resistpoison-2-두-이미지-비교---스크립트-기능"></a>
#### 2. 두 이미지 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 전후 사이에는 UO.Wait(500) 밀리초가 있습니다. 차이는 음수가 될 수 있습니다. 중간 업데이트가 누락될 수 있습니다. 일시 정지는 지연 API이 아닌 예를 나타냅니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ResistPoison();
    await Delay(500);
    var after = UO.ResistPoison();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-resistpoison-3-최소-저항-테스트-기능-완료---스크립트-클래스"></a>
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

        var value = UO.ResistPoison();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-resistpoison-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-resistpoison-uoresistpoison--uoresistpoison"></a>
#### `UO.ResistPoison()` — `UO.ResistPoison()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [ResistPoison]`](KO-Runtime-Helpers-9#helper-9888fd1f6e282d98).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](KO-Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.PoisonResistance
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-salute"></a>

[Українська](UO-Commands-26#entry-api-uo-salute) · [Русский](RU-UO-Commands-26#entry-api-uo-salute) · [English](EN-UO-Commands-20#entry-api-uo-salute) · [Deutsch](DE-UO-Commands-21#entry-api-uo-salute) · [Français](FR-UO-Commands-22#entry-api-uo-salute) · [Italiano](IT-UO-Commands-21#entry-api-uo-salute) · [Español](ES-UO-Commands-21#entry-api-uo-salute) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-salute) · [日本語](JA-UO-Commands-23#entry-api-uo-salute) · [한국어](KO-UO-Commands-22#entry-api-uo-salute)

<a name="entry-api-uo-salute-uosalute"></a>
## UO.Salute

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-salute-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Salute();
```

인사말 애니메이션을 요청합니다.

<a name="entry-api-uo-salute-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-salute-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-salute-동작"></a>
### 동작

- Salute는 Invoke를 통해 GameActions.EmoteAction("경례")를 호출합니다. UO.Say 텍스트가 아닌 캐릭터 액션입니다.
- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

<a name="entry-api-uo-salute-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-salute-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Salute");
UO.Salute();
```

<a name="entry-api-uo-salute-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인사말 애니메이션을 요청합니다.

```csharp
UO.Salute();
```

<a name="entry-api-uo-salute-2-명시적-옵션---스크립트-기능"></a>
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

<a name="entry-api-uo-salute-3-전체-도우미-기능---스크립트-클래스"></a>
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
<a name="entry-api-uo-salute-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-salute-uosalute--uosalute"></a>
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


<a name="entry-api-uo-saveconfig"></a>

[Українська](UO-Commands-26#entry-api-uo-saveconfig) · [Русский](RU-UO-Commands-26#entry-api-uo-saveconfig) · [English](EN-UO-Commands-20#entry-api-uo-saveconfig) · [Deutsch](DE-UO-Commands-21#entry-api-uo-saveconfig) · [Français](FR-UO-Commands-22#entry-api-uo-saveconfig) · [Italiano](IT-UO-Commands-21#entry-api-uo-saveconfig) · [Español](ES-UO-Commands-21#entry-api-uo-saveconfig) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-saveconfig) · [日本語](JA-UO-Commands-23#entry-api-uo-saveconfig) · [한국어](KO-UO-Commands-22#entry-api-uo-saveconfig)

<a name="entry-api-uo-saveconfig-uosaveconfig"></a>
## UO.SaveConfig

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-saveconfig-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SaveConfig();
```

현재 ClassicUO 프로필을 저장합니다.

<a name="entry-api-uo-saveconfig-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-saveconfig-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-saveconfig-동작"></a>
### 동작

- SaveConfig는 Invoke를 통해 ProfileManager.SaveCurrentProfile를 호출합니다. 이 명령은 로컬 프로필 설정을 기록합니다. 경로는 ProfileManager에서 가져옵니다.
- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

<a name="entry-api-uo-saveconfig-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-saveconfig-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SaveConfig");
UO.SaveConfig();
```

<a name="entry-api-uo-saveconfig-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 ClassicUO 프로필을 저장합니다.

```csharp
UO.SaveConfig();
```

<a name="entry-api-uo-saveconfig-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- SaveConfig는 Invoke를 통해 ProfileManager.SaveCurrentProfile를 호출합니다. 이 명령은 로컬 프로필 설정을 기록합니다. 경로는 ProfileManager에서 가져옵니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.SaveConfig();
    return null;
}
```

<a name="entry-api-uo-saveconfig-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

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
        UO.SaveConfig();
        UO.Print(UO.ShardPath());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-saveconfig-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-saveconfig-uosaveconfig--uosaveconfig"></a>
#### `UO.SaveConfig()` — `UO.SaveConfig()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SaveConfig`](KO-Runtime-Helpers-D#helper-d550dc34614cab80).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveConfig`](KO-Runtime-Helpers-5#helper-5a556197256f5342): `bridge.SaveConfig()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SaveConfig() => bridge.SaveConfig();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-savehotkeys"></a>

[Українська](UO-Commands-26#entry-api-uo-savehotkeys) · [Русский](RU-UO-Commands-26#entry-api-uo-savehotkeys) · [English](EN-UO-Commands-20#entry-api-uo-savehotkeys) · [Deutsch](DE-UO-Commands-21#entry-api-uo-savehotkeys) · [Français](FR-UO-Commands-22#entry-api-uo-savehotkeys) · [Italiano](IT-UO-Commands-21#entry-api-uo-savehotkeys) · [Español](ES-UO-Commands-21#entry-api-uo-savehotkeys) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-savehotkeys) · [日本語](JA-UO-Commands-23#entry-api-uo-savehotkeys) · [한국어](KO-UO-Commands-22#entry-api-uo-savehotkeys)

<a name="entry-api-uo-savehotkeys-uosavehotkeys"></a>
## UO.SaveHotkeys

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-savehotkeys-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SaveHotkeys();
```

매크로와 단축키를 저장합니다.

<a name="entry-api-uo-savehotkeys-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-savehotkeys-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-savehotkeys-동작"></a>
### 동작

- SaveHotkeys는 Invoke를 통해 _world.Macros.Save를 호출합니다. 현재 프로필의 로컬 매크로 테이블이 저장됩니다.
- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

<a name="entry-api-uo-savehotkeys-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-savehotkeys-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SaveHotkeys");
UO.SaveHotkeys();
```

<a name="entry-api-uo-savehotkeys-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 매크로와 단축키를 저장합니다.

```csharp
UO.SaveHotkeys();
```

<a name="entry-api-uo-savehotkeys-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- SaveHotkeys는 Invoke를 통해 _world.Macros.Save를 호출합니다. 현재 프로필의 로컬 매크로 테이블이 저장됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.SaveHotkeys();
    return null;
}
```

<a name="entry-api-uo-savehotkeys-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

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
        UO.SaveHotkeys();
        UO.LoadHotkeys();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-savehotkeys-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-savehotkeys-uosavehotkeys--uosavehotkeys"></a>
#### `UO.SaveHotkeys()` — `UO.SaveHotkeys()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-3#helper-3a60414d2527c7fc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveHotkeys`](KO-Runtime-Helpers-A#helper-a3639fbb024ad35f): `bridge.SaveHotkeys()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "savehotkeys": bridge.SaveHotkeys(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-say"></a>

[Українська](UO-Commands-26#entry-api-uo-say) · [Русский](RU-UO-Commands-26#entry-api-uo-say) · [English](EN-UO-Commands-20#entry-api-uo-say) · [Deutsch](DE-UO-Commands-21#entry-api-uo-say) · [Français](FR-UO-Commands-22#entry-api-uo-say) · [Italiano](IT-UO-Commands-21#entry-api-uo-say) · [Español](ES-UO-Commands-21#entry-api-uo-say) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-say) · [日本語](JA-UO-Commands-23#entry-api-uo-say) · [한국어](KO-UO-Commands-22#entry-api-uo-say)

<a name="entry-api-uo-say-uosay"></a>
## UO.Say

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-say-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Say(object? message);
```

캐릭터의 일반적인 말을 서버에 보냅니다. 예를 들어 은행원에게 주소를 보내거나 애완동물에게 명령을 보냅니다.

<a name="entry-api-uo-say-매개변수"></a>
### 매개변수

<a name="entry-api-uo-say-반환값"></a>
### 반환값

반환 유형이 `void`인 메서드에 대한 호출은 독립 실행형 문 C#로 작성됩니다. 결과를 할당하거나 확인할 수 없습니다. 명세서를 작성한다고 해서 게임 서버의 확인이 이루어지는 것은 아닙니다.

<a name="entry-api-uo-say-동작"></a>
### 동작

- 프로토콜 버전 2.0.0 이상의 경우 클라이언트는 유니코드 음성을 보냅니다. 나이가 많은 사람의 경우 - ASCII 연설. SayU라는 이름은 이전 프로토콜을 유니코드로 강제하지 않습니다. 명시적인 색상이 없으면 프로필의 SpeechHue이 촬영됩니다. UO.UOSayColor의 0xFFFF도 이 색상을 선택합니다. 텍스트가 서버로 전송되지만 스크립트는 이를 코드로 실행하지 않습니다.
- [UO.Print](KO-UO-Commands-21#entry-api-uo-print) · [UO.CharPrint](KO-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](KO-UO-Commands-22#entry-api-uo-say) · [UO.ConColor](KO-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-say-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-say-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Say");
UO.Say("bank");
```

<a name="entry-api-uo-say-1-은행원에게-문의---직접-스크립트"></a>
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

<a name="entry-api-uo-say-2-이름으로-선택한-애완동물에게-명령---스크립트-기능"></a>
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

<a name="entry-api-uo-say-3-과부하가-걸린-경우에만-은행에-문의---스크립트-클래스"></a>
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
<a name="entry-api-uo-say-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-say-uosaymessage--uosaystring"></a>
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


<a name="entry-api-uo-sayu"></a>

[Українська](UO-Commands-26#entry-api-uo-sayu) · [Русский](RU-UO-Commands-26#entry-api-uo-sayu) · [English](EN-UO-Commands-20#entry-api-uo-sayu) · [Deutsch](DE-UO-Commands-22#entry-api-uo-sayu) · [Français](FR-UO-Commands-22#entry-api-uo-sayu) · [Italiano](IT-UO-Commands-21#entry-api-uo-sayu) · [Español](ES-UO-Commands-21#entry-api-uo-sayu) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-sayu) · [日本語](JA-UO-Commands-24#entry-api-uo-sayu) · [한국어](KO-UO-Commands-22#entry-api-uo-sayu)

<a name="entry-api-uo-sayu-uosayu"></a>
## UO.SayU

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-sayu-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SayU(object? text);
```

캐릭터의 일반적인 말을 서버에 보냅니다. 예를 들어 은행원에게 주소를 보내거나 애완동물에게 명령을 보냅니다.

<a name="entry-api-uo-sayu-매개변수"></a>
### 매개변수

<a name="entry-api-uo-sayu-반환값"></a>
### 반환값

반환 유형이 `void`인 메서드에 대한 호출은 독립 실행형 문 C#로 작성됩니다. 결과를 할당하거나 확인할 수 없습니다. 명세서를 작성한다고 해서 게임 서버의 확인이 이루어지는 것은 아닙니다.

<a name="entry-api-uo-sayu-동작"></a>
### 동작

- 프로토콜 버전 2.0.0 이상의 경우 클라이언트는 유니코드 음성을 보냅니다. 나이가 많은 사람의 경우 - ASCII 연설. SayU라는 이름은 이전 프로토콜을 유니코드로 강제하지 않습니다. 명시적인 색상이 없으면 프로필의 SpeechHue이 촬영됩니다. UO.UOSayColor의 0xFFFF도 이 색상을 선택합니다. 텍스트가 서버로 전송되지만 스크립트는 이를 코드로 실행하지 않습니다.
- [UO.Print](KO-UO-Commands-21#entry-api-uo-print) · [UO.CharPrint](KO-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](KO-UO-Commands-22#entry-api-uo-say) · [UO.ConColor](KO-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-sayu-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-sayu-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SayU");
UO.SayU("bank");
```

<a name="entry-api-uo-sayu-1-은행원에게-문의---직접-스크립트"></a>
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

<a name="entry-api-uo-sayu-2-이름으로-선택한-애완동물에게-명령---스크립트-기능"></a>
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

<a name="entry-api-uo-sayu-3-과부하가-걸린-경우에만-은행에-문의---스크립트-클래스"></a>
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
<a name="entry-api-uo-sayu-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-sayu-uosayutext--uosayuany"></a>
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


<a name="entry-api-uo-scanint"></a>

[Українська](UO-Commands-26#entry-api-uo-scanint) · [Русский](RU-UO-Commands-26#entry-api-uo-scanint) · [English](EN-UO-Commands-20#entry-api-uo-scanint) · [Deutsch](DE-UO-Commands-22#entry-api-uo-scanint) · [Français](FR-UO-Commands-22#entry-api-uo-scanint) · [Italiano](IT-UO-Commands-21#entry-api-uo-scanint) · [Español](ES-UO-Commands-21#entry-api-uo-scanint) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-scanint) · [日本語](JA-UO-Commands-24#entry-api-uo-scanint) · [한국어](KO-UO-Commands-22#entry-api-uo-scanint)

<a name="entry-api-uo-scanint-uoscanint"></a>
## UO.ScanInt

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-scanint-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.ScanInt(object? textValue, object? startValue);
```

문자열의 position에서 시작하여 첫 번째 부호 있는 double/hex 숫자를 찾습니다.

<a name="entry-api-uo-scanint-매개변수"></a>
### 매개변수

- `textValue` — ToString을 통한 문자 메시지. 정규식 [-+]?(?:0[xX][0-9A-Fa-f]+|\d+)와 일치하는 첫 번째 항목을 검색합니다.
- `startValue` - int, 제로 위치 UTF-16. 0..text.Length로 제한됩니다. 1의 색인이 아닙니다.

<a name="entry-api-uo-scanint-반환값"></a>
### 반환값

int는 인식되는 첫 번째 32비트 숫자입니다. 일치하는 항목이 없거나 숫자가 맞지 않습니다. - 0; 실수 0은 0도 제공합니다.

<a name="entry-api-uo-scanint-동작"></a>
### 동작

- Regex.Match는 하위 문자열(시작)에 적용됩니다. 첫 번째 일치 항목이 TryStr2Int 변환에 실패하면 다음 숫자는 검색되지 않습니다. .5와 같은 분수 부분은 숫자 토큰에 포함되지 않습니다.
- 음수 시작은 0가 되고 줄 끝 이후의 시작은 text.Length가 되며 결과는 0입니다. 원래 줄은 변경되지 않습니다.

<a name="entry-api-uo-scanint-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-scanint-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.ScanInt("gold=123", 0);
UO.Print("ScanInt: " + Convert.ToString(result));
```

<a name="entry-api-uo-scanint-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 문자열의 position에서 시작하여 첫 번째 부호 있는 double/hex 숫자를 찾습니다.

```csharp
UO.Print(UO.ScanInt("gold=123", 0));
```

<a name="entry-api-uo-scanint-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Regex.Match는 하위 문자열(시작)에 적용됩니다. 첫 번째 일치 항목이 TryStr2Int 변환에 실패하면 다음 숫자는 검색되지 않습니다. .5와 같은 분수 부분은 숫자 토큰에 포함되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ScanInt("-7 0xFF", 3));
    return null;
}
```

<a name="entry-api-uo-scanint-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 음수 시작은 0가 되고 줄 끝 이후의 시작은 text.Length가 되며 결과는 0입니다. 원래 줄은 변경되지 않습니다.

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
        var text = "count=0x20";
        var amount = UO.ScanInt(text, 6);
        UO.Print(amount);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-scanint-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-scanint-uoscaninttextvalue-startvalue--uoscanintanyany"></a>
#### `UO.ScanInt(textValue, startValue)` — `UO.ScanInt(Any,Any)`

**매개변수:** `textValue` (Any), `startValue` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ScanInt`](KO-Runtime-Helpers-9#helper-93aa1a3abe2b81ca).
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `textValue.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(startValue)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](KO-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(match.Value, out int value)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int ScanInt(InjectionValue textValue, InjectionValue startValue)

        {

            string text = textValue.ToString() ?? string.Empty;

            int start = Math.Max(0, Math.Min(text.Length, NumberConversions.ToInt(startValue)));

            Match match = Regex.Match(text.Substring(start), @"[-+]?(?:0[xX][0-9A-Fa-f]+|\d+)", RegexOptions.CultureInvariant);

            return match.Success && NumberConversions.TryStr2Int(match.Value, out int value) ? value : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-selectgump"></a>

[Українська](UO-Commands-26#entry-api-uo-selectgump) · [Русский](RU-UO-Commands-26#entry-api-uo-selectgump) · [English](EN-UO-Commands-20#entry-api-uo-selectgump) · [Deutsch](DE-UO-Commands-22#entry-api-uo-selectgump) · [Français](FR-UO-Commands-22#entry-api-uo-selectgump) · [Italiano](IT-UO-Commands-21#entry-api-uo-selectgump) · [Español](ES-UO-Commands-21#entry-api-uo-selectgump) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-selectgump) · [日本語](JA-UO-Commands-24#entry-api-uo-selectgump) · [한국어](KO-UO-Commands-22#entry-api-uo-selectgump)

<a name="entry-api-uo-selectgump-uoselectgump"></a>
## UO.SelectGump

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-selectgump-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SelectGump(object? id);
```

후속 호출을 위해 기존 서버 Gump를 선택합니다.

<a name="entry-api-uo-selectgump-매개변수"></a>
### 매개변수

- `id` - int: LocalSerial 또는 ServerSerial를 먼저 일치시킨 다음 현재 검프 목록에서 인덱스 0을 찾습니다. ID 버튼이 아닙니다.

<a name="entry-api-uo-selectgump-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-selectgump-동작"></a>
### 동작

- Bridge.SelectGump는 _selectedServerGump를 저장합니다. serial이 일치하지 않으면 0..count-1 인덱스를 사용합니다. 찾을 수 없음 - 선택한 검프가 null가 되고 메시지가 표시됩니다.
- Gump가 열리지 않고 서버에 응답이 전송되지 않습니다. 창이 열리거나 닫힐 때 인덱스가 변경됩니다. 안정적인 선택을 위해 현재 serial/id를 사용하세요.

<a name="entry-api-uo-selectgump-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-selectgump-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SelectGump");
UO.SelectGump(0);
```

<a name="entry-api-uo-selectgump-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 후속 호출을 위해 기존 서버 Gump를 선택합니다.

```csharp
if (Truth(UO.GumpExists(0)))
{
    UO.SelectGump(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-selectgump-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Bridge.SelectGump는 _selectedServerGump를 저장합니다. serial이 일치하지 않으면 0..count-1 인덱스를 사용합니다. 찾을 수 없음 - 선택한 검프가 null가 되고 메시지가 표시됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var serial = UO.GetGumpSerial(0);
        UO.SelectGump(serial);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-selectgump-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Gump가 열리지 않고 서버에 응답이 전송되지 않습니다. 창이 열리거나 닫힐 때 인덱스가 변경됩니다. 안정적인 선택을 위해 현재 serial/id를 사용하세요.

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
            UO.SelectGump(0);
            UO.Print(UO.LastGump("gumpid"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-selectgump-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-selectgump-uoselectgumpid--uoselectgumpany"></a>
#### `UO.SelectGump(id)` — `UO.SelectGump(Any)`

**매개변수:** `id` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SelectGump`](KO-Runtime-Helpers-0#helper-00f440995d134e92).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump`](KO-Runtime-Helpers-7#helper-75060c8b443810f6): `bridge.SelectGump(NumberConversions.ToInt(id))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SelectGump(InjectionValue id) => bridge.SelectGump(NumberConversions.ToInt(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-selectignorelist"></a>

[Українська](UO-Commands-26#entry-api-uo-selectignorelist) · [Русский](RU-UO-Commands-26#entry-api-uo-selectignorelist) · [English](EN-UO-Commands-20#entry-api-uo-selectignorelist) · [Deutsch](DE-UO-Commands-22#entry-api-uo-selectignorelist) · [Français](FR-UO-Commands-22#entry-api-uo-selectignorelist) · [Italiano](IT-UO-Commands-21#entry-api-uo-selectignorelist) · [Español](ES-UO-Commands-21#entry-api-uo-selectignorelist) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-selectignorelist) · [日本語](JA-UO-Commands-24#entry-api-uo-selectignorelist) · [한국어](KO-UO-Commands-22#entry-api-uo-selectignorelist)

<a name="entry-api-uo-selectignorelist-uoselectignorelist"></a>
## UO.SelectIgnoreList

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-selectignorelist-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SelectIgnoreList(object? list);
```

활성 명명된 검색 필터를 토글합니다. 저장된 규칙을 삭제하지 않고 마이닝, 정렬 및 타겟팅 간의 예외 집합을 변경하는 것이 유용합니다. 이 명령은 검색 자체를 수행하지 않습니다.

<a name="entry-api-uo-selectignorelist-매개변수"></a>
### 매개변수

- `list` — 비어 있지 않은 임의의 이름(예: "loot_skip") 이름은 대소문자를 구분하지 않습니다. 이는 아이템의 이름도, serial 컨테이너의 이름도, FindList의 이름도 아닙니다. 여기서는 빈 문자열 ""도 허용됩니다. 명명된 규칙을 비활성화합니다.

<a name="entry-api-uo-selectignorelist-반환값"></a>
### 반환값

void - 값이 없습니다. var 결과 = 및 확인 =true 없이 별도의 줄에 사용하세요. 이 명령은 로컬 필터를 변경합니다. 항목 수를 반환하지 않으며 서버에 아무 것도 보내지 않습니다.

<a name="entry-api-uo-selectignorelist-동작"></a>
### 동작

- 존재하지 않는 이름은 빈 필터를 선택합니다. 이 이름을 가진 늦은 AddIgnoreList가 다음 검색에서 활동하기 시작합니다. Regular Ignore(serial)는 선택 여부와 상관없이 계속 동작합니다.
- 명명된 목록에는 graphic/type + hue 규칙이 포함되어 있고 일반 Ignore에는 특정 serial 규칙이 포함되어 있습니다. 이들은 서로 다른 필터입니다. 검색이 지원되면 결합됩니다. 개체는 계속 표시되고 직접 UseObject/MoveItem에 액세스할 수 있습니다. 이는 Hide 또는 행위 금지가 아닙니다.
- 목록 이름은 대소문자를 구분하지 않습니다. 가장자리 공간이 제거됩니다. 하나의 명명된 목록이 활성화되어 있으며 초기에는 기본값입니다. AddIgnoreList는 자동으로 선택되지 않습니다. SelectIgnoreList("")은 명명된 필터만 비활성화합니다.
- 규칙은 추가된 후에 업로드된 항목을 포함하여 새로운 검색에 적용됩니다. 이미 수신된 배열과 이전 결과 FindCount는 새로운 검색이 이루어질 때까지 다시 계산되지 않습니다. 모든 것을 제외하려는 경우가 아니면 -1,-1 규칙이 있는 목록을 선택하지 마세요.
- 필터는 FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx 및 확장 선택 항목 GetMobiles, GetWorldItems, UseType을 고려합니다. WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true(제공된 경우)는 serial 및 type/hue를 모두 우회합니다. 인수가 없는 전체 열거형 GetContent/GetEquipment, GetWorldItems() 및 동사 FindMobile(human,near,...) 는 이러한 규칙을 사용하지 않습니다.
- GetIgnoreList는 명시적으로 추가된 serial만 반환합니다. 명명된 목록의 행은 이 배열에 포함되지 않습니다. IgnoreReset는 전체 serial 필터를 지우고, IgnoreOff(serial)는 하나의 serial-예외를 제거합니다. 명명된 규칙은 유지됩니다. 인수가 없는 ClearIgnoreList()는 두 보기를 모두 지웁니다.
- 상태는 클라이언트 프로필 스크립트의 일반 상태에 속합니다. 변경 사항은 이 상태의 다른 스크립트에 영향을 미칩니다. 설정은 저장된 스냅샷에 포함됩니다. 규칙을 변경한 후 다른 스크립트는 이미 이전에 찍은 스냅샷으로 검색을 수행할 수 있습니다. 다음 검색에서는 업데이트가 표시됩니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-selectignorelist-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-selectignorelist-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SelectIgnoreList");
UO.SelectIgnoreList("SORT");
```

<a name="entry-api-uo-selectignorelist-1-정렬-모드-전환---직접-스크립트"></a>
#### 1. 정렬 모드 전환 - 직접 스크립트

**매개변수와 실행 흐름:**

- SORT와 sort는 하나의 목록입니다. 검색에서는 허용된 첫 번째 배낭 개체를 선택합니다. 이름을 저장해도 전송되지는 않습니다.

```csharp
UO.AddIgnoreList("sort", 0x0EED);
UO.SelectIgnoreList("SORT");
var item = UO.FindType(-1, -1, "backpack");
if (Truth(item != ""))
{
    UO.AddObject("sort_candidate", item);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-selectignorelist-2-규칙-끄기-type-세트-자체-저장---스크립트-기능"></a>
#### 2. 규칙 끄기 type, 세트 자체 저장 - 스크립트 기능

**매개변수와 실행 흐름:**

- 빈 줄은 명명된 필터만 비활성화합니다. 나중에 복원하려면 세트 이름을 다시 전달하세요.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SelectIgnoreList("");
    var gold = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(gold != ""))
    {
        UO.AddObject("gold_candidate", gold);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-selectignorelist-3-이름-선택-후-필터-준비---스크립트-클래스"></a>
#### 3. 이름 선택 후 필터 준비 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 나중에 규칙을 추가하기 전은 비어 있습니다. 일단 추가되면 방금 나타난 금 더미라도 다음 검색을 통과하지 못합니다.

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
        UO.SelectIgnoreList("later");
        UO.AddIgnoreList("later", 0x0EED);
        var item = UO.FindType(0x0EED, -1, "ground");
        if (Truth(item == ""))
        {
            UO.Print("Gold is excluded by the selected rule");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-selectignorelist-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-selectignorelist-uoselectignorelistlist--uoselectignorelistany"></a>
#### `UO.SelectIgnoreList(list)` — `UO.SelectIgnoreList(Any)`

**매개변수:** `list` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-7#helper-7c2cd0ef9771fda9).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "selectignorelist": state.SelectedIgnoreList = Text(0).Trim(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-self"></a>

[Українська](UO-Commands-26#entry-api-uo-self) · [Русский](RU-UO-Commands-26#entry-api-uo-self) · [English](EN-UO-Commands-20#entry-api-uo-self) · [Deutsch](DE-UO-Commands-22#entry-api-uo-self) · [Français](FR-UO-Commands-22#entry-api-uo-self) · [Italiano](IT-UO-Commands-21#entry-api-uo-self) · [Español](ES-UO-Commands-22#entry-api-uo-self) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-self) · [日本語](JA-UO-Commands-24#entry-api-uo-self) · [한국어](KO-UO-Commands-22#entry-api-uo-self)

<a name="entry-api-uo-self-uoself"></a>
## UO.Self

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-self-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Self();
```

현재 문자의 ID를 반환합니다.

<a name="entry-api-uo-self-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-self-반환값"></a>
### 반환값

int - serial/ID, graphic/type, 레이어, 항목 수 또는 bool가 아님. 0—현재 개체가 없습니다. 모든 32 비트 serial가 저장됩니다. != 0를 확인하세요. == true 또는 > 0가 아닙니다. 저장된 결과는 자체적으로 업데이트되지 않습니다. World.Player.Serial을 읽습니다. 실종되거나 파괴된 플레이어는 0를 제공합니다. 죽음은 제거와 다릅니다. 존재하는 유령은 캐릭터의 ID을 유지합니다.

<a name="entry-api-uo-self-동작"></a>
### 동작

- 매개변수가 없습니다. 게임 스트림에서 Invoke를 통해 로컬 데이터를 읽습니다. 스크립트를 취소하면 해당 스레드에 대한 대기가 중단됩니다. 패키지를 보내지 않고, 컨테이너/대상을 열지 않으며, 아이템을 전송하지 않습니다.
- 괄호 없이 내장된 self/backpack는 스크립트 변수로 재정의되지 않는 한 다시 읽혀집니다. 문자열 이름은 수신 명령에 의해 처리됩니다. 운반 대상에서 "self"는 배낭을 의미하고, UO.Self()는 캐릭터의 serial를 반환합니다. ID 컨테이너의 경우 UO.Backpack()를 명시적으로 사용하세요.
- World.Clear는 플레이어를 제거합니다. 후속 판독 결과는 0입니다. 세계에 입장하거나 장착한 가방을 바꾸면 ID가 바뀔 수 있습니다. 개별 읽기는 원자적이지 않습니다. 0이 아닌 ID는 연결, 서버 확인 또는 콘텐츠 로딩을 증명하지 않습니다.

<a name="entry-api-uo-self-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-self-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Self();
UO.Print("Self: " + Convert.ToString(result));
```

<a name="entry-api-uo-self-1-읽기-및-출력-id---직접-스크립트"></a>
#### 1. 읽기 및 출력 ID - 직접 스크립트

**매개변수와 실행 흐름:**

- id는 한 번의 호출 결과를 저장합니다. 로그용 HEX 형식 serial. 이 예에서는 아무 것도 선택하거나 사용하지 않습니다.

```csharp
var id = UO.Self();
UO.Print("ID: " + Hex(id));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-self-2-변경-감지-id---스크립트-기능"></a>
#### 2. 변경 감지 ID - 스크립트 기능

**매개변수와 실행 흐름:**

- 이전/이후는 250 ms 간격으로 읽혀집니다. UO.Wait는 예시용으로만 추가되었습니다. 평등은 동일한 최종 ID을 의미합니다. 중간 변경사항이 누락될 수 있습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Self();
    await Delay(250);
    var after = UO.Self();
    if (Truth(before != after))
    {
        UO.Print("ID changed: " + Hex(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-self-3-전체-기능-isownserial---스크립트-클래스"></a>
#### 3. 전체 기능 IsOwnSerial - 스크립트 클래스

**매개변수와 실행 흐름:**

- 후보자 - 저장됨 ID LastTarget. IsOwnSerial(후보자)는 하나의 serial를 취하고 bool를 반환합니다. 현재 0이 아닌 자체 ID에 대해 true, 그렇지 않으면 false입니다. 함수 정의가 전체적으로 제공됩니다. 목표는 변하지 않습니다.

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
        var candidate = UO.LastTarget();
        if (Truth(Truth(IsOwnSerial(candidate)) == true))
        {
            UO.Print("Own object selected");
        }
        else
        {
            UO.Print("Different object or no own object");
        }

        return null;
    }

    dynamic IsOwnSerial(dynamic candidate)
    {
        var current = UO.Self();
        return Truth(current != 0) && Truth(current == candidate);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-self-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-self-uoself--uoself"></a>
#### `UO.Self()` — `UO.Self()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-A#helper-ac9022e71a13c767).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "self": return new InjectionValue(bridge.Self);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-sell"></a>

<a name="entry-api-uo-sell-uo-sell"></a>
<a name="entry-api-uo-sell-uosell"></a>
## UO.Sell

[진입점 구현](KO-Runtime-Entry-Points#entry-uo-sell)

[Українська](UO-Topic-shops-vendors#uo-sell) · [English](EN-UO-Topic-shops-vendors#uo-sell) · [Русский](RU-UO-Topic-shops-vendors#uo-sell) · [Deutsch](DE-UO-Topic-shops-vendors#uo-sell) · [Français](FR-UO-Topic-shops-vendors#uo-sell) · [Italiano](IT-UO-Topic-shops-vendors#uo-sell) · [Español](ES-UO-Topic-shops-vendors#uo-sell) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-sell) · [日本語](JA-UO-Topic-shops-vendors#uo-sell) · [한국어](KO-UO-Topic-shops-vendors#uo-sell)

<a name="entry-api-uo-sell-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Sell(object? type);
void UO.Sell(object? type, object? color);
void UO.Sell(object? type, object? color, object? quantity);
```

<a name="entry-api-uo-sell-목적"></a>
### 목적

이 실행의 default 목록 규칙을 만들거나 갱신하거나 삭제합니다. 새 규칙은 활성화하지만 비활성 목록을 자동으로 켜지는 않습니다. GUI 프로필은 바뀌지 않습니다.

<a name="entry-api-uo-sell-매개변수"></a>
### 매개변수

- `type` / `itemType` — 정확한 물건 graphic/type, 0…65535이며 serial이 아닙니다.
- `color` / `itemColor` — -1 또는65535는 모든 색상이며0은 염색하지 않은 색입니다. 정확한 색상에는0…65534를 사용하세요.
- `quantity` — 제안 한 번의 양수 단위 상한으로 최대65535입니다. 0이나 음수는 규칙을 삭제하며 형식 지정 DTO의 Amount=0과 다릅니다. 배낭 목표 보유량이 아닙니다.

기본값: `color=-1`, `quantity=1`.

<a name="entry-api-uo-sell-반환값"></a>
### 반환값

`void`. 읽기는 현재 상태만 조회합니다. 설정은 이후 해당 동작을 구성하며 서버에서 성공했다는 뜻은 아닙니다.

<a name="entry-api-uo-sell-적용-범위"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-sell-실제-동작"></a>
### 실제 동작

컨트롤러는 서버에서 실제 받은 상인 제안에 수량/가격 제한을 적용하고 구매/판매 요청을 보냅니다. 읽기만으로 거래를 열지 않습니다. 지연은 요청 뒤에 예약하며 Wait가 아니고 기존 마감 시간을 다시 정하지 않습니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

스크립트 자동화는 실행이 활성 상태일 때 동작하며 종료 또는 Stop 시 해당 컨트롤러가 제거됩니다. 예제의 5000은 대기 밀리초이며 이 동안 원하는 NPC 제안을 직접 여세요. 규칙 설정은 상점을 열거나 거래 성공을 확인하지 않습니다.

GUI 편집기에 표시된 목록과 관계없이 활성화된 모든 목록(`Enabled=true`)의 규칙을 처리합니다. `default` 목록은 유지하며, 대상이 없어진 참조는 비활성 목록으로 복구합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="entry-api-uo-sell-독립-실행-예제"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
UO.Sell(0x0F51);
UO.Wait(5000);
```

```csharp
UO.Sell(0x0F51, -1, 3);
UO.Wait(5000);
UO.Sell(0x0F51, -1, 0);
```

<a name="entry-api-uo-sell-채팅에서-실행"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,Sell 0x0F51 -1 3
```

[구매 및 판매: 규칙 소유자와 상인 제안](KO-Shop-Lists)


<a name="entry-api-uo-sendgumpselect"></a>

[Українська](UO-Commands-26#entry-api-uo-sendgumpselect) · [Русский](RU-UO-Commands-26#entry-api-uo-sendgumpselect) · [English](EN-UO-Commands-20#entry-api-uo-sendgumpselect) · [Deutsch](DE-UO-Commands-22#entry-api-uo-sendgumpselect) · [Français](FR-UO-Commands-22#entry-api-uo-sendgumpselect) · [Italiano](IT-UO-Commands-22#entry-api-uo-sendgumpselect) · [Español](ES-UO-Commands-22#entry-api-uo-sendgumpselect) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-sendgumpselect) · [日本語](JA-UO-Commands-24#entry-api-uo-sendgumpselect) · [한국어](KO-UO-Commands-22#entry-api-uo-sendgumpselect)

<a name="entry-api-uo-sendgumpselect-uosendgumpselect"></a>
## UO.SendGumpSelect

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-sendgumpselect-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.SendGumpSelect(object? triggerId);
int UO.SendGumpSelect(object? gumpIndex, object? triggerId);
int UO.SendGumpSelect(object? serial, object? gumpId, object? triggerId);
int UO.SendGumpSelect(object? serial, object? gumpId, object? triggerId, object? timeout);
```

선택한 서버 Gump의 ButtonID를 보냅니다.

<a name="entry-api-uo-sendgumpselect-매개변수"></a>
### 매개변수

- `triggerId` - int 또는 숫자 문자열 - 서버 ButtonID. 0는 일반적으로 닫기/거부를 의미하지만 정확한 동작은 서버에 의해 결정됩니다. 트리에 표시되는 ButtonID는 필요하지 않습니다.
- `gumpIndex` — 필수 int — 0부터 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. GumpID/serial이 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 행동하기 전에 GetGumpID/GetGumpSerial를 확인하세요. 두 개의 인수 형식(gumpIndex, triggerId)에서만 사용됩니다.
- `serial` — 3/4 인수 형식에서 숫자 32비트 serial가 사용됩니다. 0 또는 -1는 필터 serial를 비활성화합니다. 최상위 비트의 음수를 포함한 나머지 숫자는 정확하게 비교됩니다.
- `gumpId` — 3/4 인수 형식에서 숫자 32 비트 GumpID입니다. 0 또는 -1는 GumpID 필터를 비활성화합니다. 16진수 문자열이 허용됩니다. 여기에는 이름 AddObject이 허용되지 않습니다.
- `timeout` — 선택적인 네 번째 인수, int 일치하는 ID 쌍을 기다리는 데 걸리는 시간(밀리초)입니다. 기본적으로 0는 즉각적인 시도 1회입니다. 부정은 0로 제한됩니다. 간격 20ms를 다시 확인하세요.

<a name="entry-api-uo-sendgumpselect-반환값"></a>
### 반환값

int — 1, 라이브 서버 Gump가 발견되고 응답이 호출되는 경우; 0 시간 초과가 만료되기 전에 창을 찾지 못한 경우. 선택한 ID를 반환하지 않으며 서버가 결과를 확인할 때까지 기다리지 않습니다.

<a name="entry-api-uo-sendgumpselect-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 한 인수는 이 스크립트에서 이전에 선택한 검프를 선택합니다. 닫혀 있거나 선택되지 않은 경우 - 현재 목록의 마지막 요소입니다. 두 개의 인수가 엄격한 인덱스를 지정합니다. 3/4 - 필터가 있는 ID 쌍.
- 응답 선택 및 호출은 하나의 게임 스레드 요청에서 발생합니다. 절차를 중지하면 대기가 취소됩니다. 직접적인 서버 응답과 페이지 변경을 혼동하지 마십시오. SwitchPage 버튼에는 NumGumpButton이 필요합니다.

<a name="entry-api-uo-sendgumpselect-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-sendgumpselect-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.SendGumpSelect(100);
UO.Print("SendGumpSelect: " + Convert.ToString(result));
```

<a name="entry-api-uo-sendgumpselect-1-선택한-창에-답장---직접-스크립트"></a>
#### 1. 선택한 창에 답장 - 직접 스크립트

**매개변수와 실행 흐름:**

- SelectGump 유형/serial 0x12345678을 선택하거나 부재를 신고합니다. 100 - 버튼ID.
- 더 이상 선택된 창이 없으면 단일 인수 형식은 사용 가능한 마지막 창을 사용합니다. 엄격한 신원 확인을 위해 ID 두 개가 포함된 양식을 사용하세요.

```csharp
UO.SelectGump(0x12345678);
var sent = UO.SendGumpSelect(100);
UO.Print(Convert.ToString(sent));
```

<a name="entry-api-uo-sendgumpselect-2-첫-번째-목록-항목에-응답---스크립트-기능"></a>
#### 2. 첫 번째 목록 항목에 응답 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0 — 인덱스, 100 — 버튼ID. 이것은 serial=0도 아니고 GumpID=100도 아닙니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var sent = UO.SendGumpSelect(0, 100);
    if (Truth(sent == 0))
    {
        UO.Print("No gump at index zero");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-sendgumpselect-3-스냅샷에서-창에-구체적으로-응답---스크립트-클래스"></a>
#### 3. 스냅샷에서 창에 구체적으로 응답 - 스크립트 클래스

**매개변수와 실행 흐름:**

- info[0] - serial, info[1] - GumpID, 100 - ButtonID. 인덱스를 변경해도 응답이 다른 유형/소유자로 리디렉션되지 않습니다.
- Serial/GumpID 값 ​​0/-1은 제한되지 않은 필터입니다. 동일한 쌍은 다시 열린 인스턴스를 구별하지 않습니다.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var sent = UO.SendGumpSelect(info[0], info[1], 100);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-sendgumpselect-4-특정-유형을-기대합니다---직접-스크립트"></a>
#### 4. 특정 유형을 기대합니다 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0 필터 serial를 비활성화합니다. 0x87654321 — 최상위 비트가 있는 정확한 ID; 100 — 버튼; 2000 — 최대 대기 시간(ms) 무조건적인 와일드카드로 사용되지 않습니다.

```csharp
var sent = UO.SendGumpSelect(0, 0x87654321, 100, 2000);
UO.Print(Convert.ToString(sent));
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-sendgumpselect-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-sendgumpselect-uosendgumpselecttriggerid--uosendgumpselectinteger"></a>
#### `UO.SendGumpSelect(triggerId)` — `UO.SendGumpSelect(Integer)`

**매개변수:** `triggerId` (Integer/String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](KO-Runtime-Helpers-9#helper-9c12b0ec9806a1ed).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`](KO-Runtime-Helpers-8#helper-8489c61cbb8d66e4): `bridge.SendGumpSelect(triggerId)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(int triggerId) => bridge.SendGumpSelect(triggerId);
```

<a name="entry-api-uo-sendgumpselect-uosendgumpselecttriggerid--uosendgumpselectstring"></a>
#### `UO.SendGumpSelect(triggerId)` — `UO.SendGumpSelect(String)`

**매개변수:** `triggerId` (Integer/String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](KO-Runtime-Helpers-E#helper-ec27a642e69c34a0).
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](KO-Runtime-Helpers-9#helper-9c12b0ec9806a1ed): `SendGumpSelect(NumberConversions.ToInt(triggerId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(triggerId)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(string triggerId) => SendGumpSelect(NumberConversions.ToInt(triggerId));
```

<a name="entry-api-uo-sendgumpselect-uosendgumpselectgumpindex-triggerid--uosendgumpselectanyany"></a>
#### `UO.SendGumpSelect(gumpIndex, triggerId)` — `UO.SendGumpSelect(Any,Any)`

**매개변수:** `gumpIndex` (Any), `triggerId` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](KO-Runtime-Helpers-8#helper-8f96978554de3410).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`](KO-Runtime-Helpers-7#helper-7f6262f238ee69ed): `bridge.SendGumpSelect(NumberConversions.ToInt(gumpIndex), NumberConversions.ToInt(triggerId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(gumpIndex)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(InjectionValue gumpIndex, InjectionValue triggerId)

            => bridge.SendGumpSelect(NumberConversions.ToInt(gumpIndex), NumberConversions.ToInt(triggerId));
```

<a name="entry-api-uo-sendgumpselect-uosendgumpselectserial-gumpid-triggerid--uosendgumpselectanyanyany"></a>
#### `UO.SendGumpSelect(serial, gumpId, triggerId)` — `UO.SendGumpSelect(Any,Any,Any)`

**매개변수:** `serial` (Any), `gumpId` (Any), `triggerId` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](KO-Runtime-Helpers-0#helper-0a794b39fdce483e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`](KO-Runtime-Helpers-1#helper-1e8f154c5b817182): `bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(serial)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId)

            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId));
```

<a name="entry-api-uo-sendgumpselect-uosendgumpselectserial-gumpid-triggerid-timeout--uosendgumpselectanyanyanyany"></a>
#### `UO.SendGumpSelect(serial, gumpId, triggerId, timeout)` — `UO.SendGumpSelect(Any,Any,Any,Any)`

**매개변수:** `serial` (Any), `gumpId` (Any), `triggerId` (Any), `timeout` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](KO-Runtime-Helpers-3#helper-31e45ff9f13dd58b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`](KO-Runtime-Helpers-9#helper-9cd4f4dd5e0d5de4): `bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId), Math.Max(0, NumberConversions.ToInt(timeout)))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(serial)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId, InjectionValue timeout)

            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId),

                NumberConversions.ToInt(triggerId), Math.Max(0, NumberConversions.ToInt(timeout)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-sendshopreply"></a>

[Українська](UO-Commands-26#entry-api-uo-sendshopreply) · [Русский](RU-UO-Commands-26#entry-api-uo-sendshopreply) · [English](EN-UO-Commands-20#entry-api-uo-sendshopreply) · [Deutsch](DE-UO-Commands-22#entry-api-uo-sendshopreply) · [Français](FR-UO-Commands-22#entry-api-uo-sendshopreply) · [Italiano](IT-UO-Commands-22#entry-api-uo-sendshopreply) · [Español](ES-UO-Commands-22#entry-api-uo-sendshopreply) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-sendshopreply) · [日本語](JA-UO-Commands-24#entry-api-uo-sendshopreply) · [한국어](KO-UO-Commands-22#entry-api-uo-sendshopreply)

<a name="entry-api-uo-sendshopreply-uosendshopreply"></a>
## UO.SendShopReply

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-sendshopreply-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SendShopReply(object? reply);
```

NPC 판매자의 마지막 활성 제안으로 제품 선택을 보냅니다. 거래 방향은 NPC에서 구매하거나 그에게 판매하는 제안에 따라 결정됩니다.

<a name="entry-api-uo-sendshopreply-매개변수"></a>
### 매개변수

- `reply` — 문자열: "serial:수량"; 여러 위치는 |, ;로 구분됩니다. 또는 쉼표. 대신 : =이라고 가정해 보겠습니다. 일련번호 - GetShopList의 ID 위치, 소수점 또는 0x, graphic 및 ID 판매자가 아님. 수량은 스택 수가 아닌 양의 정수 1입니다. 그렇지 않으면 1가 사용됩니다. "accept"는 대소문자를 구분하지 않으며 "1"는 초안 창을 확인합니다. 빈 줄은 빈 응답으로 트랜잭션을 취소합니다.

<a name="entry-api-uo-sendshopreply-반환값"></a>
### 반환값

void - 반환 값이 없습니다. true/false도, 금액도, 구매 확인도 없습니다. 서버는 거래가 유효한지 여부를 결정합니다. 제출 후 업데이트된 아이템이나 골드, 서버 메시지를 확인하세요.

<a name="entry-api-uo-sendshopreply-동작"></a>
### 동작

- 먼저 일반적인 게임 동작으로 원하는 NPC에서 구매 또는 판매를 열고 서버가 제공할 때까지 기다립니다. 이 팀 자체는 판매자를 찾지 않으며, 거래를 시작하지 않으며, 개인 공급업체에 가격을 설정하지 않으며, 상자 간에 항목을 이동하지 않습니다. 판매자의 ID은 매개변수로 전달되지 않습니다. 여러 제안이 있는 경우 마지막 제안이 사용됩니다.
- 관리자에서 제안은 게임 세션에 저장됩니다. 그래픽 클라이언트를 닫으면 제안서와 초안이 저장되고, 열면 창이 복원됩니다. 상점 자체를 닫거나 응답하거나 서버를 닫거나 연결을 끊으면 제안이 제거됩니다. 자동 구매/자동 판매 BadNewbie는 스크립트 전에 처리할 수 있습니다.
- 읽기에서는 서버에 요청을 보내지 않습니다. 이는 이미 받은 공급의 스냅샷이며 NPC의 현재 재고를 보장하는 것이 아닙니다. 수량 필드는 행/스택 수가 아닌 단위를 반영합니다. ArrayLength(행)은 위치를 계산합니다. 여기 가격은 GetShopList입니다. SendShopReply는 가격을 받아들이지 않습니다.
- 명시적 목록은 초안을 대체하며 추가되지 않습니다. 하나를 반복하면 serial 수량이 추가됩니다. 총 금액은 제안에 포함된 품목의 총 수량에 따라 제한됩니다. 알 수 없는 serial, 수량이 부정확하거나 양수가 아닌 경우 제출하기 전에 전체 응답을 거부하고 제안을 저장합니다. 문장이 없으면 SendShopReply는 오류를 보고합니다. "0" 줄은 실행 취소 명령이 아닙니다. 사용 "".

<a name="entry-api-uo-sendshopreply-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-sendshopreply-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SendShopReply");
UO.SendShopReply("");
```

<a name="entry-api-uo-sendshopreply-1-첫-번째-위치의-유닛을-최대-3개-선택---직접-스크립트"></a>
#### 1. 첫 번째 위치의 유닛을 최대 3개 선택 - 직접 스크립트

**매개변수와 실행 흐름:**

- 최대 3 첫 번째 위치 단위가 선택됩니다. serial 피부가 딱딱하지 않습니다. 구매 제안의 경우 구매이고, 판매 제안의 경우 판매입니다. 어떤 제안을 열었는지 확인하세요.

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
if (Truth(amount > 3))
{
    amount = 3;
}
if (Truth(amount > 0))
{
    UO.SendShopReply(ReadField(rows[0], 0, "|") + ":" + Convert.ToString(amount));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

<a name="entry-api-uo-sendshopreply-2-예산-내에서-한-항목씩-선택---스크립트-기능"></a>
#### 2. 예산 내에서 한 항목씩 선택 - 스크립트 기능

**매개변수와 실행 흐름:**

- BUY 제안에만 해당: 예산 30, 유형 0x0E21. 가격이 양수이고 남은 예산 범위 내인 경우 각 적격 품목에서 하나의 단위가 선택됩니다. 문자열은 |를 사용하여 연결됩니다. 하나의 SendShopReply는 전체 선택 항목을 보냅니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    double budget = 30;
    var reply = "";
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= budget) && Truth(amount > 0))
            {
                if (Truth(reply != ""))
                {
                    reply = reply + "|";
                }

                reply = reply + ReadField(row, 0, "|") + ":1";
                budget = budget - price;
            }
        }
    }

    if (Truth(reply != ""))
    {
        UO.SendShopReply(reply);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReadField(object? row, int index, string separator)
{
    string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
    return index >= 0 && index < fields.Length ? fields[index] : "";
}
```

<a name="entry-api-uo-sendshopreply-3-창-초안-확인---스크립트-클래스"></a>
#### 3. 창 초안 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 상점 창에서 수량을 미리 선택하세요. "accept"는 정확히 이 초안을 보냅니다. 게임 창을 닫으면 저장됩니다. 아무것도 선택하지 않으면 빈 응답이 전송됩니다. "1"은 serial 주체가 아닌 확인의 동의어입니다.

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
        UO.SendShopReply("accept");
        return null;
    }
}
```

<a name="entry-api-uo-sendshopreply-4-제안-취소---직접-스크립트"></a>
#### 4. 제안 취소 - 직접 스크립트

**매개변수와 실행 흐름:**

- 빈 줄은 빈 응답을 보내고 활성 제안을 닫습니다. GetShopList 검사는 상품이 없을 때 호출되는 것을 방지하지만 빈 문장과 없는 문장을 구분하지 않습니다.

<a name="entry-api-uo-sendshopreply-shop-목록--구매-및-판매-목록"></a>
### Shop 목록 / 구매 및 판매 목록

[Shop 목록 / 매수 및 매도 목록](KO-Shop-Lists)

```csharp
if (Truth(ArrayLength(UO.GetShopList()) > 0))
{
    UO.SendShopReply("");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-sendshopreply-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-sendshopreply-uosendshopreplyreply--uosendshopreplyany"></a>
#### `UO.SendShopReply(reply)` — `UO.SendShopReply(Any)`

**매개변수:** `reply` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SendShopReply`](KO-Runtime-Helpers-A#helper-ac096816286b3ce8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendShopReply`](KO-Runtime-Helpers-F#helper-f2ddd7d7cdb30875): `bridge.SendShopReply(reply.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `reply.ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SendShopReply(InjectionValue reply) => bridge.SendShopReply(reply.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-serverprint"></a>

[Українська](UO-Commands-26#entry-api-uo-serverprint) · [Русский](RU-UO-Commands-26#entry-api-uo-serverprint) · [English](EN-UO-Commands-20#entry-api-uo-serverprint) · [Deutsch](DE-UO-Commands-22#entry-api-uo-serverprint) · [Français](FR-UO-Commands-22#entry-api-uo-serverprint) · [Italiano](IT-UO-Commands-22#entry-api-uo-serverprint) · [Español](ES-UO-Commands-22#entry-api-uo-serverprint) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-serverprint) · [日本語](JA-UO-Commands-24#entry-api-uo-serverprint) · [한국어](KO-UO-Commands-22#entry-api-uo-serverprint)

<a name="entry-api-uo-serverprint-uoserverprint"></a>
## UO.ServerPrint

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-serverprint-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.ServerPrint(object? message);
```

스크립트 진행 또는 중지 조건에 대한 로컬 메시지를 표시합니다. 보시다시피 다른 플레이어는 아닙니다.

<a name="entry-api-uo-serverprint-매개변수"></a>
### 매개변수

<a name="entry-api-uo-serverprint-반환값"></a>
### 반환값

반환 유형이 `void`인 메서드에 대한 호출은 독립 실행형 문 C#로 작성됩니다. 결과를 할당하거나 확인할 수 없습니다. 명세서를 작성한다고 해서 게임 서버의 확인이 이루어지는 것은 아닙니다.

<a name="entry-api-uo-serverprint-동작"></a>
### 동작

- 메시지는 게임창 좌측하단과 로컬로그로 이동합니다. 출력 IDE에서 사본을 사용할 수 있습니다. 관리자의 일반 로그에서 스크립트 메시지 필터를 활성화하면 게임 창 없이 항목을 사용할 수 있습니다. 서버 시스템 메시지 필터는 그러한 레코드를 선택하지 않습니다. 네트워크 음성 패킷이 전송되지 않습니다. 머리 위의 비문에는 UO.CharPrint이 있습니다.
- `UO.Print`는 게임 메시지 로그에 새 항목을 추가합니다. 먼저 원하는 검색 문자열/결과를 읽거나 저장한 다음 진단 메시지를 기록합니다. 빠른 루프에서는 모든 반복이 아닌 변경 사항이 발생할 때 메시지를 기록합니다.
- 색상이 없으면 hue 0x03B2가 사용됩니다. UO.Print(text, color)는 텍스트를 먼저 받아들입니다. UO.ColorPrint(color, text) – 색상 우선.
- 서버 이름이나 네트워크 메시지와의 유사성에도 불구하고 이 명령은 로컬 텍스트만 인쇄합니다. 전 세계와 대화하려면 UO.Say를 사용하세요.
- [UO.Print](KO-UO-Commands-21#entry-api-uo-print) · [UO.CharPrint](KO-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](KO-UO-Commands-22#entry-api-uo-say) · [UO.ConColor](KO-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-serverprint-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-serverprint-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문이며 반환 값이 없습니다(`void`). 메시지 내용은 호출에 직접 표시됩니다.

```csharp
UO.ServerPrint("Hello from C#");
```

<a name="entry-api-uo-serverprint-1-간략한-보고서---직접-스크립트"></a>
#### 1. 간략한 보고서 - 직접 스크립트

**매개변수와 실행 흐름:**

- 처리됨=12 — 이미 처리된 항목의 데모 수입니다. Convert.ToString를 문자열로 변환합니다. 이 예에서는 숫자만 보고합니다. 객체 자체를 전송하지는 않습니다.

```csharp
var processed = 12;
UO.ServerPrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-serverprint-2-과부하-경고---스크립트-기능"></a>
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
        UO.ServerPrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-serverprint-3-중량-변경만-보고---스크립트-클래스"></a>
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
            UO.ServerPrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-serverprint-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-serverprint-uoserverprintmessage--uoserverprintstring"></a>
#### `UO.ServerPrint(message)` — `UO.ServerPrint(String)`

**매개변수:** `message` (String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ServerPrint`](KO-Runtime-Helpers-4#helper-4c8b1074e87c7147).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint`](KO-Runtime-Helpers-A#helper-a346bde8beea23df): `bridge.ServerPrint(message)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void ServerPrint(string message) => bridge.ServerPrint(message);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-set"></a>

[Українська](UO-Commands-26#entry-api-uo-set) · [Русский](RU-UO-Commands-26#entry-api-uo-set) · [English](EN-UO-Commands-20#entry-api-uo-set) · [Deutsch](DE-UO-Commands-22#entry-api-uo-set) · [Français](FR-UO-Commands-22#entry-api-uo-set) · [Italiano](IT-UO-Commands-22#entry-api-uo-set) · [Español](ES-UO-Commands-22#entry-api-uo-set) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-set) · [日本語](JA-UO-Commands-24#entry-api-uo-set) · [한국어](KO-UO-Commands-22#entry-api-uo-set)

<a name="entry-api-uo-set-uoset"></a>
## UO.Set

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-set-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Set(object? name, object? value);
```

세 가지 레거시 설정 중 하나를 변경합니다.

<a name="entry-api-uo-set-매개변수"></a>
### 매개변수

- `name` — 대소문자를 구분하지 않는 문자열: "finddistance", "grabdelay" 또는 "equipfordress". 알 수 없는 이름은 자동으로 무시됩니다.
- `value` - int 또는 double/0x-텍스트. 문자열 형식의 경우 TryStr2Int; 잘못된 텍스트는 오류가 아닌 0가 됩니다.

<a name="entry-api-uo-set-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-set-동작"></a>
### 동작

- finddistance가 브리지를 호출합니다.SetFindDistance, Grabdelay가 브리지를 호출합니다.SetGrabDelay, 장비fordress가 상태를 할당합니다.UseEquipForDress. 이는 세 가지 개별 설정입니다. 임의의 속성에 대한 범용 설정자는 없습니다.
- 문자열 값은 먼저 fallback=0를 사용하여 TryStr2Int로 변환됩니다. 따라서 인식된 설정에 오타로 인해 0가 기록될 수 있습니다. Set 자신은 물건을 찾지 않으며, 옷도 갈아입지 않습니다.

<a name="entry-api-uo-set-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-set-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Set");
UO.Set("finddistance", 10);
```

<a name="entry-api-uo-set-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 세 가지 레거시 설정 중 하나를 변경합니다.

```csharp
UO.Set("finddistance", 10);
```

<a name="entry-api-uo-set-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- finddistance가 브리지를 호출합니다.SetFindDistance, Grabdelay가 브리지를 호출합니다.SetGrabDelay, 장비fordress가 상태를 할당합니다.UseEquipForDress. 이는 세 가지 개별 설정입니다. 임의의 속성에 대한 범용 설정자는 없습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("grabdelay", "250");
    return null;
}
```

<a name="entry-api-uo-set-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 문자열 값은 먼저 fallback=0를 사용하여 TryStr2Int로 변환됩니다. 따라서 인식된 설정에 오타로 인해 0가 기록될 수 있습니다. Set 자신은 물건을 찾지 않으며, 옷도 갈아입지 않습니다.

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
        UO.Set("equipfordress", 1);
        UO.Print(UO.FindDistance());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-set-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-set-uosetname-value--uosetstringinteger"></a>
#### `UO.Set(name, value)` — `UO.Set(String,Integer)`

**매개변수:** `name` (String), `value` (Integer/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Set`](KO-Runtime-Helpers-4#helper-4024f7cce074d2cc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindDistance`](KO-Runtime-Helpers-9#helper-9e86f2c1751a8fb7): `bridge.SetFindDistance(value)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGrabDelay`](KO-Runtime-Helpers-9#helper-99c1232bc8992938): `bridge.SetGrabDelay(value)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Set(string name, int value)

        {

            if (name.Equals("finddistance", StringComparison.OrdinalIgnoreCase))

            {

                bridge.SetFindDistance(value);

            }

            else if (name.Equals("grabdelay", StringComparison.OrdinalIgnoreCase))

            {

                bridge.SetGrabDelay(value);

            }

            else if (name.Equals("equipfordress", StringComparison.OrdinalIgnoreCase))

            {

                state.UseEquipForDress = value;

            }

        }
```

<a name="entry-api-uo-set-uosetname-value--uosetstringstring"></a>
#### `UO.Set(name, value)` — `UO.Set(String,String)`

**매개변수:** `name` (String), `value` (Integer/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Set`](KO-Runtime-Helpers-A#helper-ae035b8db8f18f06).
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](KO-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(valueStr, out var value)`.
- [`InjectionScript.Runtime.InjectionApiUO.Set`](KO-Runtime-Helpers-4#helper-4024f7cce074d2cc): `Set(name, valueInt)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Set(string name, string valueStr)

        {

            int valueInt = NumberConversions.TryStr2Int(valueStr, out var value) ? value : 0;

            Set(name, valueInt);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


