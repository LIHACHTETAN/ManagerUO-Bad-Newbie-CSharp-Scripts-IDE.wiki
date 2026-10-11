[Українська](API-UO-ClientInfo) · [Русский](RU-API-UO-ClientInfo) · [English](EN-API-UO-ClientInfo) · [Deutsch](DE-API-UO-ClientInfo) · [Français](FR-API-UO-ClientInfo) · [Italiano](IT-API-UO-ClientInfo) · [Español](ES-API-UO-ClientInfo) · [繁體中文](ZH-TW-API-UO-ClientInfo) · [日本語](JA-API-UO-ClientInfo) · [한국어](KO-API-UO-ClientInfo)

# UO.ClientInfo

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.ClientInfo();
```

실행 중인 클라이언트에 대한 간략한 정보를 읽습니다.

## 매개변수

매개변수가 없습니다.

## 반환값

3개의 배열 string: [0] - 제품 이름, [1] - 실행 중인 클라이언트 버전, [2] - 클라이언트 디렉터리. 인덱스는 0로 시작합니다. 이것은 문자열 JSON도 아니고 사전도 아닙니다.

## 동작

- RuntimeProductName, RuntimeProductVersion 및 ClientPath에서 데이터를 읽습니다. 이 명령은 아무것도 변경하지 않으며 서버에 아무것도 보내지 않습니다.
- 일반 도우미 함수에서 색인을 생성하기 전에 ArrayLength를 사용하세요. 클라이언트 정보를 캐릭터 능력치나 서버 버전과 혼동하지 마세요.
- 현재 ClassicUO 클라이언트에 대한 정보를 읽습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 세 가지 필드 모두 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0 - 제품, 1 - 버전, 2 - 카탈로그. 버전 값은 시작 시 가져옵니다. 이 예에서는 수정되지 않았습니다.

```csharp
var info = UO.ClientInfo();
UO.Print("Product: " + info[0]);
UO.Print("Client version: " + info[1]);
UO.Print("Client folder: " + info[2]);
```

### 2. 배열을 통한 루프 - 스크립트 기능

**매개변수와 실행 흐름:**

- ArrayLength는 필드 수를 반환합니다. 마지막 유효한 인덱스는 길이에서 1을 뺀 값과 같습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var info = UO.ClientInfo();
    var i = 0;
    while (Truth(i < ArrayLength(info)))
    {
        UO.Print(Convert.ToString(i) + ": " + info[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 완전한 클라이언트 서명 검색 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- ClientCaption는 제목과 버전 문자열을 반환합니다. 원래 배열은 변경되지 않습니다.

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
        UO.Print(ClientCaption());
        return null;
    }

    dynamic ClientCaption()
    {
        var info = UO.ClientInfo();
        if (Truth(ArrayLength(info) < 2))
        {
            return "Client information unavailable";
        }

        return info[0] + " / " + info[1];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
