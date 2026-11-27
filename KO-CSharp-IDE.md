[Українська](CSharp-IDE) · [Русский](RU-CSharp-IDE) · [English](EN-CSharp-IDE) · [Deutsch](DE-CSharp-IDE) · [Français](FR-CSharp-IDE) · [Italiano](IT-CSharp-IDE) · [Español](ES-CSharp-IDE) · [繁體中文](ZH-TW-CSharp-IDE) · [日本語](JA-CSharp-IDE) · [한국어](KO-CSharp-IDE)

# C# Scripts IDE

Monaco 편집기는 Eclipse Theia 셸에서 실행됩니다. Roslyn은 컴파일 검사, 현재 조각 대체 힌트, 호버 유형 정보, 정의로 이동, 파일 구조 및 오버로드 서명을 제공합니다.

## 생성, 열기 및 저장

| 형식 | 사용 방법 |
| --- | --- |
| `.csx` | C#-현재 게임 세션의 시나리오. `UO`, `Args`, `Cancellation`, `WaitAsync` 및 `Checkpoint`를 사용할 수 있습니다. |
| `.cs` | 네임스페이스와 클래스가 포함된 일반적인 완전한 C# 프로그램: `ICSharpScript`, `Main` 또는 최상위 연산자. |
| `.csproj` | `NuGet`, `ProjectReference` 및 일반 빌드/실행을 사용하여 SDK 프로젝트를 진행합니다. |
| `.sln`, `.slnx` | 작업 공간 텍스트 파일: 열기 및 저장. 실행할 독립형 스크립트가 아닙니다. |
| `.dll` | 실행 가능한 스크립트 진입점이 있는 관리형 어셈블리는 결과물로 실행할 수 있습니다. 진입점 없는 라이브러리는 Reference/HintPath 또는 #r로 참조합니다. Compile 후 .dll.csharp.json과 종속 파일도 함께 옮기세요. |
| `.cse` | 보호된 스크립트: Run에는 비밀번호가 필요 없으며 보호 생성과 Decrypt를 통한 소스 복원에는 비밀번호가 필요합니다. |
| 기타 텍스트 형식 | `.csx`로 이름을 바꾸지 않고도 원래 확장명으로 만들고 열고 저장합니다. |
| 바이너리 형식 | 사용 가능한 보기 또는 관련 응용 프로그램입니다. 바이너리 데이터를 C#-텍스트로 디코딩하거나 저장하지 마세요. |

## 스크립트 작업

- 선택한 형식의 파일을 생성하거나 기존 파일을 엽니다.
- `Validate`에는 컴파일 오류가 표시됩니다.
- `Run`는 현재 세션에서 지원되는 스크립트 또는 프로젝트를 실행합니다.
- `Pause`/`Resume`는 현재 실행을 제어합니다. `Stop` 취소를 요청합니다.
- `UO.` 뒤의 툴팁은 게임 방법을 보여주고, 변수 뒤는 C# 유형의 멤버입니다. 마우스를 가져가면 유형 및 서명에 대한 정보가 표시됩니다. 정의로 이동하면 해당 코드 위치가 열립니다.

## 소스 코드 줄로 디버깅

`.csx` 및 일반 `.cs`의 경우 실행 가능한 첫 번째 라인에서 중지, 현재 파일 및 라인, 중단점, `Pause`/`Continue`, 다음 라인으로 이동(`Step`) 및 취소(`Stop`)가 가능합니다.

일시 중지와 중지는 소스 체크포인트에서 적용됩니다. 외부 라이브러리의 블로킹 호출에는 해당 라이브러리의 취소 지원이 필요합니다. `Step`은 관찰 코드가 삽입된 다음 소스 줄로 이동하며, 임의의 `StepInto`/`StepOut`에는 관리형 디버거가 필요합니다.

## 선택한 실행의 변수 스냅샷

`Locals`와 C# 소스의 필드·상수에는 실행 중인 관찰 코드가 체크포인트에서 기록한 스냅샷이 표시됩니다. 실제 실행과 소스 프레임을 선택하세요. 다른 스크립트가 동시에 실행되어도 값은 선택한 실행에만 속합니다. 일시 중지 중에는 스냅샷이 고정되며, 실행이 끝난 뒤에도 마지막으로 캡처한 값이 유지됩니다.

미리 보기는 복사한 데이터를 사용하며 사용자 getter, 열거자, `ToString` 또는 임의의 식을 실행하지 않습니다. 표시 대상은 소스 프레임이며 전체 CLR 스택이 아닙니다. 포인터, `ref`, ref-like 값과 캡처되지 않은 값은 사용할 수 없음으로 표시됩니다. `Watch`는 선택한 C# 범위에서 캡처한 식별자만 읽습니다. `count + 1` 같은 식이나 메서드 호출은 평가하지 않습니다.

완전한 `inspection.csx` 예제입니다. Debug를 시작하고 `UO.Print`에 중단점을 설정하세요. `count`, `state`, `limit`를 확인하고 `Watch`에 `count`처럼 캡처된 이름을 입력하세요.

~~~csharp
const int limit = 3;
int count = 2;
string state = "ready";
UO.Print(state + ": " + count + "/" + limit);
~~~

## 현재 시작 시도의 오류

불러온 스크립트의 오류는 실행 완료나 편집 후에도 다음 시작 시도까지 유지됩니다. 새 시도는 해당 소유 파일의 이전 오류만 지우고 현재 시도의 오류를 표시하며, 실행에 성공하면 그 목록은 비어 있습니다. 프로젝트의 경우 다른 소스 파일에서 발생한 오류도 시작한 `.csproj`에 속합니다. 언로드하면 해당 소유자의 오류가 지워지고 다른 스크립트의 오류는 유지됩니다. 이전 실행이나 검증에서 늦게 도착한 결과는 버립니다. 한 번도 시작하지 않은 문서는 편집기의 일반 실시간 검증을 계속 사용합니다.

편집기 파일과 자동 실행 세트는 별도로 관리됩니다. 다음에 관리자 프로필을 시작할 때 실행하려면 이 프로필의 스크립트 세트에 지원되는 스크립트를 저장하세요.

[프로그램 구조](KO-CSharp-Structure) · [설명서 C#](KO-CSharp-Language-Manual) · [완전 참고 C#](KO-CSharp-Complete-Reference) · [게임 명령어](KO-UO-API-by-Topic)

<!-- CSharp-ENTRY-START -->
일반 `.cs` 또는 `.csproj` 코드에서는 어셈블리에 ICSharpScript가 있어도 Main이나 최상위 문이 우선합니다. 실행 가능한 진입점이 없으면 public이고 추상 형식이 아니며 public 매개 변수 없는 생성자가 있는 `ICSharpScript` 클래스를 하나 제공해야 합니다. 일반 코드는 전달받은 컨텍스트나 CSharpScriptContext.Current를 통해 게임 API를 사용하며 선언되지 않은 전역 `UO` 변수를 자동으로 받지 않습니다.
<!-- CSharp-ENTRY-END -->

<!-- CSHARP-ARTIFACT-GUIDES -->

- [C# 컴파일과 디컴파일](KO-CSharp-Compile-and-Decompile)
- [보호된 C# 스크립트와 비밀번호](KO-CSharp-Protected-Scripts)


<!-- SHARED_CSHARP_SESSION -->

Client와 Full_Client는 C# 스크립트 및 AutoLoad를 지원하며 Manager와 같은 게임 세션을 공유합니다. 게임 창을 닫았다가 다시 열어도 연결과 실행 중인 스크립트가 유지됩니다. 내장 C# Scripts IDE는 Full_Client에서 사용할 수 있습니다. 일반 Client에서는 Manager와 Macros로 스크립트를 관리하고 Bad Newbie에서 C# 및 AutoLoad를 켜거나 끌 수 있습니다.


[Info / Hide / Mount / Global](KO-Information-and-Shared-Globals)

[명령 모드와 오프라인 IDE](KO-Command-Modes-and-Offline-IDE)
<!-- MANAGER-NATIVE-API-OBSERVATION -->

Manager에서 캐릭터 표 아래의 스크립트 탭을 열면 디버깅 화면이 표시됩니다. 실제 실행된 네이티브 UO 명령, 인수, 결과 및 오류를 보여 주며 행을 선택하면 인수를 확인할 수 있습니다. 패널을 열면 스크립트를 다시 시작하지 않고 관찰을 시작합니다. UO.Wait 등 C#에서 직접 처리하는 작업은 목록에 나타나지 않을 수 있습니다. 스크립트 출력은 별도로 표시됩니다.

<!-- CSHARP-ENTRY-SELECTION -->
## Main과 선택한 파일

.csx 파일에는 명령을 직접 작성합니다. 실행 목록의 Main은 주 실행을 나타냅니다. .cs에서는 최상위 문, static Main 또는 ICSharpScript를 사용할 수 있습니다. Start, Pause, Stop은 선택한 파일과 실행에 적용됩니다. 아직 시작하지 않은 로드된 파일은 일시 중지하거나 중지할 수 없습니다.


<!-- CSHARP-COMPILER-SAFETY -->
## 유효한 C# 코드는 변수 검사보다 우선합니다

C# 규칙은 사용자의 원본 소스 코드를 기준으로 확인합니다. 실제 컴파일러 오류는 원본 파일, 줄, 열을 유지하며, 생성된 검사 코드가 유효한 코드에 오류를 만들어서는 안 됩니다.

지역 상수는 선언 후 현재 범위에서 읽을 수 있을 때만 스냅샷에 포함됩니다. 사용할 수 없는 값은 생략하며 이후 검사 지점에서 나타날 수 있습니다. 필드 상수에는 일반적인 C# 규칙이 적용됩니다.

변수 검사가 구문과 호환되지 않으면 값을 읽지 않고 다시 컴파일합니다. 올바르게 삽입할 수 있는 실행 제어 검사 지점은 유지합니다. 마지막 대안은 생성된 변환 없이 원본 C#을 사용하는 것입니다. 이 모드에는 C# 지역 변수나 필드의 스냅샷과 `Pause`/`Step`용 소스 코드 검사 지점이 없습니다. `UO.SetGlobal`/`UO.GetGlobal` 공유 저장소는 지역 변수 검사와 독립적으로 작동합니다.

다음은 `5`를 출력하는 완전한 `.csx` 예제입니다. 디버거는 지역 상수 `limit`를 선언 전에 읽지 않습니다.

~~~csharp
int CalculateTotal()
{
    int value = 2;
    const int limit = 3;
    return value + limit;
}

UO.Print(CalculateTotal());
~~~


<!-- CSHARP-RUNNING-AND-PROCEDURES -->
## 큰 파일과 값 검사

`.cs`와 `.csproj`는 일반적인 완전한 C#으로 유지됩니다. 반복된 변수 스냅샷이 생성 코드를 지나치게 늘리는 경우 선택적인 값 캡처만 생략합니다. 이 경량 모드는 실행 검사점, 중단점 및 Pause/Step/Stop을 유지하며 소스 길이, 구문 또는 실행을 제한하지 않습니다. 지역 변수와 필드를 표시할 수 없을 수 있지만 이전 실행의 값으로 대신하지 않습니다. `UO.SetGlobal`/`UO.GetGlobal`을 통한 공유 UO 값은 독립적으로 계속 사용할 수 있습니다.

## 오류 읽기

Problems, 편집기 도움말 및 확장 메시지는 실제 오류 코드와 원문, 파일, 줄, 열을 유지합니다. 원인, 근거 있는 예상 항목, 예제는 선택한 언어로 표시됩니다. 일치하는 소스 스냅샷이 있을 때만 토큰을 표시하며 현재 편집기 줄은 검사 당시와 달라졌을 수 있습니다. 예제는 오류 유형을 설명할 뿐 자동 수정을 보장하지 않습니다. 네이티브 오류는 원래 출처를 유지하며 메시지에 `CSxxxx`가 있다고 컴파일러 오류가 되지 않습니다.

## 명시적으로 연 스크립트

명시적으로 불러온 하위 폴더 파일은 카탈로그 새로 고침 후에도 실행 가능한 Main 항목을 유지합니다. 작업 영역 인덱싱만으로 다른 문서를 불러오거나 실행하지 않습니다. 카탈로그 새로 고침은 불러오기 해제 명령이 아닙니다.

## 서로 독립적인 두 가지 프로시저 설정

이 API 옵션은 스크립트 실행 컨텍스트에 속합니다. 화면의 확인란 세 개에는 별도의 [AutoLoad 시작 규칙](KO-AutoLoad-and-Macros#autoload-launch-rules)이 적용됩니다.

관리자는 새 프로시저 요청의 시작을 확인합니다. true이면 다른 프로시저가 실행 중, 일시 중지 중 또는 종료 중일 때 시작을 거절하며 기존 실행을 종료하지 않습니다.

같은 파일의 관리 대상 프로시저는 취소 가능한 시작 대기열을 사용합니다. 대기는 게임 스레드를 막지 않습니다. 일반적인 직접 C# 메서드 호출의 의미는 바뀌지 않습니다.

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

GUI의 C# IDE 체크 상자는 편집기만 제어하며 엔진 실행은 제어하지 않습니다. Manager의 명시적인 세션 모듈 권한은 별도 제어입니다.

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

~~~csharp
UO.SingleProcedureExecution(false);
UO.SingleProcedurePerFile(true);
{
    using var healing = Callbacks.Register("Healing", async _ => { UO.Print("healing-start"); await WaitAsync(200); UO.Print("healing-end"); });
    using var weapon = Callbacks.Register("Weapon", _ => { UO.Print("weapon"); return System.Threading.Tasks.Task.CompletedTask; });
    UO.Exec("Healing");
    UO.Exec("Weapon");
    while (UO.FunRunning("Healing") != 0 || UO.FunRunning("Weapon") != 0)
        await WaitAsync(10);
}
~~~

## 독립적인 C# 언어 예제

로컬 Client 및 Full_Client 소스 프로젝트의 `Project_Client/tests/CSharpLanguageSemantics/Scripts`와 `Project_Full/tests/CSharpLanguageSemantics/Scripts`에는 읽기 쉬운 독립 프로그램22개가 있습니다. 예상 결과는 `language-cases.json`에 있습니다. 소스 또는 직렬화된 컴파일 형식을 관찰 켜기/끄기와 조합하여88개 사례를 구성합니다. 이는 구체적인 언어 예제이며 가능한 모든 프로그램이나 전체 .NET API를 검증했다는 뜻은 아닙니다.

<!-- CSHARP-CANCELLATION-CLEANUP -->
## CLR 취소 처리기

표준 CancellationToken.Register와 UnsafeRegister를 직접 호출하면 블록 및 식 callback, 메서드 그룹, delegate 변수의 cleanup이 유지됩니다. 다른 일반 스크립트 흐름은 계속 Stop을 따릅니다.

등록자 delegate, dynamic, 리플렉션, 외부 라이브러리 또는 식 트리를 통한 간접 등록은 자동으로 다시 작성하지 않습니다. 두 번째 전체 예제처럼 callback에 ClassicUO.CSharp.CSharpExecutionScope.CancellationCleanup을 명시적으로 적용할 수 있습니다. 이는 cleanup API이며 별도의 언어 문법이 아닙니다.

Stop 이후에도 UO 게임 명령은 차단됩니다. CLR cleanup은 리소스 해제를 완료할 수 있습니다. CancelAsync는 async void callback의 완료를 기다리지 않으며, 이후 실행은 별도의 CLR 작업입니다.

직접 등록 예제입니다. 취소하면 프로그램 옆에 cleanup-direct.log가 생성됩니다.

~~~csharp
{
    var log = System.IO.Path.Combine(System.AppContext.BaseDirectory, "cleanup-direct.log");
    using var registration = Cancellation.Register(() =>
    {
        System.IO.File.AppendAllText(log, "cleanup" + System.Environment.NewLine);
    });
    while (true)
        await WaitAsync(100);
}
~~~

간접 등록 호출용 명시적 래퍼입니다. cleanup-indirect.log도 프로그램 옆에 저장됩니다.

~~~csharp
{
    var log = System.IO.Path.Combine(System.AppContext.BaseDirectory, "cleanup-indirect.log");
    System.Action cleanup = () => System.IO.File.AppendAllText(log, "cleanup" + System.Environment.NewLine);
    System.Func<System.Action, System.Threading.CancellationTokenRegistration> register = Cancellation.Register;
    using var registration = register(
        global::ClassicUO.CSharp.CSharpExecutionScope.CancellationCleanup(cleanup)!);
    while (true)
        await WaitAsync(100);
}
~~~
<!-- /CSHARP-CANCELLATION-CLEANUP -->

<!-- /CSHARP-RUNNING-AND-PROCEDURES -->
<!-- EXECUTION-OWNERSHIP -->

## 실행 상태와 게임 설정

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

GUI의 C# IDE 체크 상자는 편집기만 제어하며 엔진 실행은 제어하지 않습니다. Manager의 명시적인 세션 모듈 권한은 별도 제어입니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)

[게임 세션과 재연결](KO-Sessions-and-Reconnect) · [오류 번호와 해결 방법](KO-Errors)
