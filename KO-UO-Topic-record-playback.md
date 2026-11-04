[Українська](UO-Topic-record-playback) · [Русский](RU-UO-Topic-record-playback) · [English](EN-UO-Topic-record-playback) · [Deutsch](DE-UO-Topic-record-playback) · [Français](FR-UO-Topic-record-playback) · [Italiano](IT-UO-Topic-record-playback) · [Español](ES-UO-Topic-record-playback) · [繁體中文](ZH-TW-UO-Topic-record-playback) · [日本語](JA-UO-Topic-record-playback) · [한국어](KO-UO-Topic-record-playback)

# 녹음/재생

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

지원되는 작업을 기록하고 반복하세요. 녹음 및 재생 제한의 구성은 명령 구현에 따라 결정됩니다.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| SetRec | [UO.SetRec](KO-UO-Topic-record-playback#uosetrec-1) |
| UseRec | [UO.UseRec](KO-UO-Topic-record-playback#uouserec-1) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 녹음

[UO.SetRec](KO-UO-Topic-record-playback#uosetrec-1) · [UO.UseRec](KO-UO-Topic-record-playback#uouserec-1)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.SetRec

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-record-playback#uosetrec-1)

```csharp
UO.SetRec();
UO.Light(15);
```

### UO.UseRec

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-record-playback#uouserec-1)

```csharp
UO.SetRec();
UO.Light(15);
UO.UseRec();
```

## 전체 명령 참조

---

<a name="uo-setrec"></a>
## UO.SetRec

[Українська](UO-Topic-record-playback#uosetrec-1) · [Русский](RU-UO-Topic-record-playback#uosetrec-1) · [English](EN-UO-Topic-record-playback#uosetrec-1) · [Deutsch](DE-UO-Topic-record-playback#uosetrec-1) · [Français](FR-UO-Topic-record-playback#uosetrec-1) · [Italiano](IT-UO-Topic-record-playback#uosetrec-1) · [Español](ES-UO-Topic-record-playback#uosetrec-1) · [繁體中文](ZH-TW-UO-Topic-record-playback#uosetrec-1) · [日本語](JA-UO-Topic-record-playback#uosetrec-1) · [한국어](KO-UO-Topic-record-playback#uosetrec-1)

<a name="uo-setrec-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetRec();
```

다음 레거시 명령 UO의 기록을 준비합니다.

<a name="uo-setrec-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-setrec-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-setrec-동작"></a>
### 동작

- ExecuteLegacyManualAlias 상태를 지웁니다. RecordedAction 및 recordNextLegacyAction=true로 설정합니다. SetRec/UseRec를 제외하고 동일한 레거시 디스패처에 대한 다음 호출에서는 명령을 실행하기 전에 이름과 인수를 직렬화한 다음 플래그를 지웁니다.
- 이것은 모든 마우스 동작, UO getter 또는 서버 이벤트를 기록하지 않습니다. 지원되는 레거시 디스패처에서 하나의 명령만 반복합니다. 이전 저장은 즉시 삭제됩니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.
- 항목은 int, double, string, recursive Array 및 void 인수 유형을 유지합니다. 다른 개체는 텍스트 ToString로 작성됩니다. 반복해도 라이브 개체/핸들이 복원되지 않습니다.
- RecordedAction는 프로필의 일반적인 상태이고, recordNextLegacyAction/replayingLegacyAction는 이 InjectionApiUO의 비공개 필드입니다. 이 인스턴스만 다음 레거시 호출을 녹음합니다. 다른 스크립트는 공유 쓰기를 지우거나 다시 실행할 수 있지만 해당 인스턴스의 쓰기 대기 플래그를 사용하지 않습니다.
- 엄격하게 인수 없이 SetRec()만 등록됩니다. RecordedAction은 즉시 지워지므로, 해당 인스턴스가 후속 레거시 작업을 작성하기 전에 stay()는 0를 반환합니다. 쓰기 대기를 활성화한다고 해서 저장된 작업이 생성되는 것은 아닙니다. stay()는 읽기만 하고 대기 플래그를 소비하지 않습니다.

<a name="uo-setrec-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-setrec-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetRec");
UO.SetRec();
```

<a name="uo-setrec-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 다음 레거시 명령 UO의 기록을 준비합니다.

```csharp
UO.SetRec();
UO.Light(15);
```

<a name="uo-setrec-2-명시적-옵션---스크립트-기능"></a>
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

<a name="uo-setrec-3-전체-도우미-기능---스크립트-클래스"></a>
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
<a name="uo-setrec-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-setrec-uosetrec--uosetrec"></a>
#### `UO.SetRec()` — `UO.SetRec()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-3).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setrec":

                    state.RecordedAction = string.Empty;

                    recordNextLegacyAction = true;

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-userec"></a>
## UO.UseRec

[Українська](UO-Topic-record-playback#uouserec-1) · [Русский](RU-UO-Topic-record-playback#uouserec-1) · [English](EN-UO-Topic-record-playback#uouserec-1) · [Deutsch](DE-UO-Topic-record-playback#uouserec-1) · [Français](FR-UO-Topic-record-playback#uouserec-1) · [Italiano](IT-UO-Topic-record-playback#uouserec-1) · [Español](ES-UO-Topic-record-playback#uouserec-1) · [繁體中文](ZH-TW-UO-Topic-record-playback#uouserec-1) · [日本語](JA-UO-Topic-record-playback#uouserec-1) · [한국어](KO-UO-Topic-record-playback#uouserec-1)

<a name="uo-userec-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.UseRec();
```

저장된 레거시 명령 UO을 반복합니다.

<a name="uo-userec-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-userec-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-userec-동작"></a>
### 동작

- TryDeserializeRecordedLegacyAction는 YOKOREC1 접두사와 입력된 인수를 확인합니다. 항목 없음/잘못된 항목 - 로컬 메시지, 작업 없음. 유효한 항목은 저장된 이름과 인수를 사용하여 ExecuteLegacyManualAlias을 호출합니다.
- replayingLegacyAction 플래그는 재생 자체가 작성되지 않도록 보호하고 오류가 발생하더라도 `finally`가 지워집니다. 반복 후에도 항목이 삭제되지 않습니다. UseRec를 다시 호출할 수 있습니다. 이름/serial은 저장된 유형과 현재 세계에 따라 결정됩니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.
- 항목은 int, double, string, recursive Array 및 void 인수 유형을 유지합니다. 다른 개체는 텍스트 ToString로 작성됩니다. 반복해도 라이브 개체/핸들이 복원되지 않습니다.
- RecordedAction는 프로필의 일반적인 상태이고, recordNextLegacyAction/replayingLegacyAction는 이 InjectionApiUO의 비공개 필드입니다. 이 인스턴스만 다음 레거시 호출을 녹음합니다. 다른 스크립트는 공유 쓰기를 지우거나 다시 실행할 수 있지만 해당 인스턴스의 쓰기 대기 플래그를 사용하지 않습니다.

<a name="uo-userec-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-userec-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.UseRec");
UO.UseRec();
```

<a name="uo-userec-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 저장된 레거시 명령 UO을 반복합니다.

```csharp
UO.SetRec();
UO.Light(15);
UO.UseRec();
```

<a name="uo-userec-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- TryDeserializeRecordedLegacyAction는 YOKOREC1 접두사와 입력된 인수를 확인합니다. 항목 없음/잘못된 항목 - 로컬 메시지, 작업 없음. 유효한 항목은 저장된 이름과 인수를 사용하여 ExecuteLegacyManualAlias을 호출합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.Wait(250);
    UO.UseRec();
    return null;
}
```

<a name="uo-userec-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- replayingLegacyAction 플래그는 재생 자체가 작성되지 않도록 보호하고 오류가 발생하더라도 `finally`가 지워집니다. 반복 후에도 항목이 삭제되지 않습니다. UseRec를 다시 호출할 수 있습니다. 이름/serial은 저장된 유형과 현재 세계에 따라 결정됩니다.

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
        UO.Light(15);
        UO.UseRec();
        UO.Wait(250);
        UO.UseRec();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-userec-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-userec-uouserec--uouserec"></a>
#### `UO.UseRec()` — `UO.UseRec()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-3).
- [`InjectionScript.Runtime.InjectionApiUO.TryDeserializeRecordedLegacyAction`](KO-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuotrydeserializerecordedlegacyaction): `TryDeserializeRecordedLegacyAction(state.RecordedAction, out string recordedName, out InjectionValue[] recordedArguments)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage("UseRec: no recorded UO action is available. Call UO.SetRec() before the action to record.")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias): `ExecuteLegacyManualAlias(recordedName, recordedArguments)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "userec":

                    if (!TryDeserializeRecordedLegacyAction(state.RecordedAction, out string recordedName, out InjectionValue[] recordedArguments))

                    {

                        if (bridge != null) SystemMessage("UseRec: no recorded UO action is available. Call UO.SetRec() before the action to record.");

                        break;

                    }

                    replayingLegacyAction = true;

                    try

                    {

                        ExecuteLegacyManualAlias(recordedName, recordedArguments);

                    }

                    finally

                    {

                        replayingLegacyAction = false;

                    }

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
