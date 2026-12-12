[Українська](API-UO-Resend) · [Русский](RU-API-UO-Resend) · [English](EN-API-UO-Resend) · [Deutsch](DE-API-UO-Resend) · [Français](FR-API-UO-Resend) · [Italiano](IT-API-UO-Resend) · [Español](ES-API-UO-Resend) · [繁體中文](ZH-TW-API-UO-Resend) · [日本語](JA-API-UO-Resend) · [한국어](KO-API-UO-Resend)

# UO.Resend

Hide는 로드된 물체를 로컬에서 숨기며 Hiding 기술을 사용하지 않습니다. Resend/Resync는 이 숨김을 해제하고 이전 그리기 상태를 복원합니다. Hide를 반복한 경우도 같습니다. 물체 데이터와 서버 Hidden 플래그는 바뀌지 않습니다.


[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.Resend();
```

세계를 다시 동기화하라는 요청을 보냅니다.

## 매개변수

매개변수가 없습니다.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- Resync는 게임 스레드에서 NetClient.Socket.Send_Resync를 보냅니다. 이는 재연결이나 데이터 수신 확인이 아닌 업데이트 요청입니다.
- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

<!-- CLIENT-SERVER-RESEND -->
## 채팅의 서버 명령

일반 게임 채팅에서 서버의 명령 접두사를 붙여 `resend`를 입력합니다. 예를 들어 서버가 작은따옴표를 사용한다면 `'resend`를 입력합니다. 클라이언트는 `resend` 바로 앞에 붙인 하나 이상의 문장 부호나 기호를 인식하며 대소문자를 구분하지 않습니다. 메시지 전송이 성공하면 독립 실행 클라이언트 또는 SessionHost가 `Hide`로 로컬에서 숨긴 불러온 객체의 표시를 즉시 복원합니다. 서버의 확인 응답을 기다리지 않습니다. 서버가 숨긴 객체의 표시 여부는 계속 서버가 제어합니다.

로컬 숨김은 [UO.Hide](KO-API-UO-Hide)를 참고하세요.

**구현** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:369` · `Project_Full/src/ClassicUO.Client/Game/Sessions/DetachedSessionGameView.cs:755` · `Project_Full/src/ClassicUO.Client/Game/LocalEntityVisibility.cs:41` · `Project_Full/src/ClassicUO.Client/Game/LocalEntityVisibility.cs:80`

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Resend");
UO.Resend();
```

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 세계를 다시 동기화하라는 요청을 보냅니다.

```csharp
UO.Resend();
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Resync는 게임 스레드에서 NetClient.Socket.Send_Resync를 보냅니다. 이는 재연결이나 데이터 수신 확인이 아닌 업데이트 요청입니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.Resend();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 도우미 기능 - 스크립트 클래스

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
        UO.Resend();
        UO.Wait(500);
        UO.Print(UO.GetX());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

### `UO.Resend()` — `UO.Resend()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-6#helper-6643cc21b6afb88c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Resync`](KO-Runtime-Helpers-D#helper-d2e129ec6a079fc8): `bridge.Resync()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "resend": bridge.Resync(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
