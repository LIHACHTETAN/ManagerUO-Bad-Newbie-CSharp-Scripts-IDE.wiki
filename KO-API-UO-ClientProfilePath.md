[Українська](API-UO-ClientProfilePath) · [Русский](RU-API-UO-ClientProfilePath) · [English](EN-API-UO-ClientProfilePath) · [Deutsch](DE-API-UO-ClientProfilePath) · [Français](FR-API-UO-ClientProfilePath) · [Italiano](IT-API-UO-ClientProfilePath) · [Español](ES-API-UO-ClientProfilePath) · [繁體中文](ZH-TW-API-UO-ClientProfilePath) · [日本語](JA-API-UO-ClientProfilePath) · [한국어](KO-API-UO-ClientProfilePath)

# UO.ClientProfilePath

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
string UO.ClientProfilePath();
```

현재 클라이언트 프로필 디렉터리를 반환합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

string — 디렉터리 경로. bool도 아니고, 배열도 아니고, ID도 아닙니다. 빈 경로는 값을 사용할 수 없음을 의미합니다. 기본 현재 작업 폴더로 사용하지 마십시오.

## 동작

- ProfileManager.ProfilePath 읽기; 프로필이 아직 선택되지 않은 경우 빈 문자열이 반환됩니다. 통화 자체는 프로필을 생성하지 않으며 설정을 전송하지 않습니다.
- 이 명령은 경로를 읽기만 하고 아무것도 열거나 생성하거나 저장하지 않습니다. 후행 구분 기호를 가정하면 안 됩니다. 도우미 예제에서는 필요한 경우 이를 추가합니다.
- 이름은 게임/클라이언트 이름 API이고 철자는 UO입니다. ClientPath는 클라이언트 디렉터리를 반환하고, ClientProfilePath는 활성 프로필 디렉터리를 반환합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 읽기 경로 - 직접 스크립트

**매개변수와 실행 흐름:**

- 논쟁이 없습니다. 폴더 - 문자열; 빈 값은 별도로 처리됩니다.

```csharp
var folder = UO.ClientProfilePath();
if (Truth(folder == ""))
{
    UO.Print("Folder is not available");
    return null;
}
UO.Print(folder);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 클라이언트 폴더를 프로필 폴더와 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이러한 폴더는 다른 목적을 가지고 있습니다. 스크립트는 구성이나 프로필을 변경하지 않고 두 줄을 모두 출력합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var client = UO.ClientPath();
    var profile = UO.ClientProfilePath();
    UO.Print("Client: " + client);
    if (Truth(profile == ""))
    {
        UO.Print("No current profile");
    }
    else
    {
        UO.Print("Profile: " + profile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 파일 경로를 구축하기 위한 완전한 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- ChildPath 전체가 표시됩니다. 폴더는 결과 디렉터리이고 리프는 파일 이름입니다. 이는 범용 경로 정규화가 아닌 특정 이름에 대한 문자열 연결입니다.
- 파일이 생성되거나 읽혀지지 않습니다. 먼저 결과 문자열을 확인할 수 있습니다.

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
        var folder = UO.ClientProfilePath();
        var filePath = ChildPath(folder, "sample.json");
        if (Truth(filePath != ""))
        {
            UO.Print("Example path: " + filePath);
        }

        return null;
    }

    dynamic ChildPath(dynamic folder, dynamic leaf)
    {
        if (Truth(folder == ""))
        {
            return "";
        }

        var last = Right(folder, 1);
        if (Truth(last == "/") || Truth(last == "\\"))
        {
            return folder + leaf;
        }

        return folder + "/" + leaf;
    }

    string Right(object? value, int count)
    {
        string text = Convert.ToString(value) ?? "";
        return text[Math.Max(0, text.Length - count)..];
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
