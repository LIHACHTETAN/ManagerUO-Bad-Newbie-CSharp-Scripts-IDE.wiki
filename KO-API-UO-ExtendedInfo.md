[Українська](API-UO-ExtendedInfo) · [Русский](RU-API-UO-ExtendedInfo) · [English](EN-API-UO-ExtendedInfo) · [Deutsch](DE-API-UO-ExtendedInfo) · [Français](FR-API-UO-ExtendedInfo) · [Italiano](IT-API-UO-ExtendedInfo) · [Español](ES-API-UO-ExtendedInfo) · [繁體中文](ZH-TW-API-UO-ExtendedInfo) · [日本語](JA-API-UO-ExtendedInfo) · [한국어](KO-API-UO-ExtendedInfo)

# UO.ExtendedInfo

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.ExtendedInfo();
```

현재 클라이언트 연결 구성의 4개 필드를 반환합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

Array [ClientPath:string, CurrentProfilePath:string, GameServerAddress:string, GameServerPort:int].

## 동작

- 필드의 순서는 고정되어 있습니다. ClientPath 및 CurrentProfilePath은 클라이언트 경로입니다. GameServerAddress 및 GameServerPort는 전역 설정을 읽습니다.GlobalSettings.IP/Port: 실제 피어 관리자 세션을 확인하지 않고 구성된 주소입니다. 목록에는 비밀번호가 포함되어 있지 않으며 서버에 정보를 묻는 메시지를 표시하지 않습니다. 프로필/연결을 선택하기 전에 공백 값이 가능합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 출력 필드 - 직접 스크립트

**매개변수와 실행 흐름:**

- 배열에는 혼합 유형이 포함되어 있으므로 Convert.ToString가 사용됩니다.

```csharp
var info = UO.ExtendedInfo();
for (int i = (int)(0); i <= ArrayLength(info)-1; i += (int)(1))
{
    UO.Print(Convert.ToString(info[i]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. 주소 및 포트 인쇄 - 스크립트 기능

**매개변수와 실행 흐름:**

- 색인 2 및 3은 주소와 포트입니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var info = UO.ExtendedInfo();
    UO.Print(Convert.ToString(info[2]) + ":" + Convert.ToString(info[3]));
    return null;
}
```

### 3. 프로필 경로 읽기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 색인 1 — CurrentProfilePath, ClientPath 아님.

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
        var info = UO.ExtendedInfo();
        var path = info[1];
        UO.Print(path);
        return null;
    }
}
```
