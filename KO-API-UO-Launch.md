[Українська](API-UO-Launch) · [Русский](RU-API-UO-Launch) · [English](EN-API-UO-Launch) · [Deutsch](DE-API-UO-Launch) · [Français](FR-API-UO-Launch) · [Italiano](IT-API-UO-Launch) · [Español](ES-API-UO-Launch) · [繁體中文](ZH-TW-API-UO-Launch) · [日本語](JA-API-UO-Launch) · [한국어](KO-API-UO-Launch)

# UO.Launch

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.Launch(object? arg0);
int UO.Launch(object? arg0, object? arg1);
int UO.Launch(object? arg0, object? arg1, object? arg2);
int UO.Launch(object? arg0, object? arg1, object? arg2, object? arg3);
```

## 매개변수

- `file` — 프로그램 또는 문서의 필수 경로/이름입니다. 텍스트로 변환되면 바깥쪽 공백이 제거됩니다. 값이 비어 있으면 0 및 오류 메시지가 표시됩니다. 정확한 프로그램을 선택하려면 전체 경로를 사용하십시오. 파일 자체에 외부 따옴표를 추가할 필요가 없습니다.
- `workingDirectory` — 프로세스의 선택적 작업 폴더입니다. 누락된 부분이나 빈 줄이 있는 경우 현재 스크립트의 폴더를 가져옵니다. 런타임에 해당 폴더가 없으면 브리지는 클라이언트의 현재 작업 폴더를 사용합니다. 항상 게임 폴더나 EXE 클라이언트 폴더는 아닙니다.
- `hidden` — 선택적 부울 값, 기본값은 false입니다. true는 OS 셸을 통한 열기를 비활성화하고 콘솔 창 없이 실행을 요청합니다. 실행 파일이 필요합니다. false는 문서 연결을 허용합니다. GUI 프로그램 자체는 여전히 창을 표시할 수 있습니다.

## 반환값

int: 1 (true) Process.Start가 프로세스 객체를 반환한 경우; 그렇지 않으면 0 (false). C#에서 결과 확인 == 1 또는 결과 != 0; int는 true와 직접 비교할 수 없습니다. 이는 PID, 종료 코드, 작업 완료 확인이 아닙니다. 예외가 발생하면 오류가 출력되고 0가 반환됩니다. 이미 실행 중인 프로그램을 통해 문서를 열 때 OS가 때때로 새 프로세스를 반환하지 않는 경우가 있습니다. 0 이 경우 문서가 열리지 않았음을 증명하지 않습니다.

## 동작

- 지정된 순서대로 1~4개 인수의 오버로드만 허용됩니다. 숨김을 지정하고 기본 작업 폴더를 그대로 두려면 빈 문자열을 세 번째 인수로 전달합니다. 파일/매개변수/workingDirectory를 텍스트로 변환할 때 파일의 존재 여부를 미리 확인하지 않습니다.
- 기본 폴더는 현재 실행 중인 스크립트에 따라 결정됩니다. Hidden=true을 사용하면 상대 프로그램 경로가 먼저 workingDirectory에 대해 확인됩니다. 부분적인 OS 이름 조회 및 연결은 시스템마다 다릅니다. 전체 경로는 모호성을 제거합니다. 작업 폴더나 프로그램을 사용할 수 없는 경우 시작이 실패할 수 있습니다.
- 외부 프로세스는 독립적으로 실행됩니다. Launch는 완료될 때까지 기다리지 않고, stdout/stderr을 읽지 않으며, 스크립트가 중지될 때 종료하지 않습니다. true 숨겨진 경우 실행 방법을 요청하는 것이지 모든 창을 볼 수 없게 보장하는 것은 아닙니다. Process 객체는 요청 후에 해제됩니다. 실행 중인 프로그램 자체는 계속 실행됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 미리 만들어진 마이닝 보고서 열기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 기존 loot-report.txt를 스크립트 옆에 배치하세요. OS는 .txt에 할당된 애플리케이션을 사용하여 이를 엽니다. Main은 보고서 내용이나 읽었는지 확인하는 것이 아니라 Launch 요청의 결과를 반환합니다.

```csharp
var started = UO.Launch("loot-report.txt");
return started;
```

### 2. 공백이 포함된 경로를 편집기에 전달 - 스크립트 기능

**매개변수와 실행 흐름:**

- 폴더와 보고서가 존재해야 합니다. 그것들을 당신의 것으로 교체하십시오. Chr(34)은 인수 내부에서 보고서의 전체 경로를 큰따옴표로 묶습니다. notepad.exe는 시스템에 액세스할 수 있어야 합니다. false는 일반 편집기 창을 활성화합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var report = "C:\\UO Scripts\\loot report.txt";
    var arguments = Chr(34) + report + Chr(34);
    return UO.Launch("notepad.exe", arguments, "C:\\UO Scripts", false);
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

### 3. 콘솔 창 없이 로컬 로그 목록 준비 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Windows 예제에서는 내장된 cmd.exe를 실행합니다. 스크립트 폴더에는 *.logs 목록이 포함된 log-files.txt가 생성되거나 덮어쓰여집니다. 빈 세 번째 인수는 스크립트 폴더를 저장하고, true는 콘솔을 숨깁니다. Main의 true은 실행만 의미합니다. 파일이 아직 준비되지 않았을 수 있으며 *.log가 없거나 유틸리티 오류가 발생해도 이미 얻은 결과 Launch는 변경되지 않습니다.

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
        var started = UO.Launch("cmd.exe", "/d /c dir /b *.log > log-files.txt", "", true);
        if (Truth(started == 0))
        {
            return false;
        }

        return true;
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
