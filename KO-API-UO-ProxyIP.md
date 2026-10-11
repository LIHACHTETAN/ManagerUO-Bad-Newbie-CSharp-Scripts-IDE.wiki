[Українська](API-UO-ProxyIP) · [Русский](RU-API-UO-ProxyIP) · [English](EN-API-UO-ProxyIP) · [Deutsch](DE-API-UO-ProxyIP) · [Français](FR-API-UO-ProxyIP) · [Italiano](IT-API-UO-ProxyIP) · [Español](ES-API-UO-ProxyIP) · [繁體中文](ZH-TW-API-UO-ProxyIP) · [日本語](JA-API-UO-ProxyIP) · [한국어](KO-API-UO-ProxyIP)

# UO.ProxyIP

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.ProxyIP();
```

연결하기 전에 현재 프로필의 프록시 주소를 읽어 선택한 경로를 확인합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

string: 지정된 IP 또는 DNS은 프록시 이름입니다. 직접 조인의 경우 빈 문자열입니다. DNS-이름은 여기서 IP로 변환되지 않습니다. 게임 서버 주소가 아닙니다.

## 동작

- 매개변수가 없습니다. 연결 없이도 이 세션 소유자의 설정을 읽습니다. 프록시를 활성화 또는 비활성화하지 않으며, 프록시에 액세스하지 않으며, 다시 연결하거나 비밀번호를 공개하지 않습니다. 관리되는 프록시가 없는 일반 전체는 직접 연결 값을 반환합니다. 연결 변경 사항을 적용하려면 프로필을 변경하고 해당 세션을 다시 시작하세요. 프로필은 로그인과 게임 연결에 모두 사용됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. UO.ProxyIP - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- Main은 현재 설정을 반환합니다. Proxy.example.invalid:1080의 경우 주소는 "proxy.example.invalid"이고 포트는 1080, UseProxy == 1입니다. 직접 연결의 경우 각각 "", 0, 0입니다. 예제 도메인은 작동 중인 프록시가 아닌 스텁입니다.

```csharp
return UO.ProxyIP();
```

### 2. UO.ProxyIP — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- 배열에는 정확히 일치하는 두 개의 확인된 주소가 포함되어 있습니다. 루프는 UseProxy == 1인 경우에만 구성된 이름을 비교하고, 일치하는 것이 있으면 1를 반환하고, 그렇지 않으면 0를 반환합니다. 이름을 자신의 이름으로 바꾸십시오. 이는 원격 프록시의 신뢰성이 아닌 구성 확인입니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] allowed = new dynamic[checked((int)(1) + 1)];
    allowed[0] = "proxy.example.invalid";
    allowed[1] = "127.0.0.1";
    if (Truth(UO.UseProxy()))
    {
        var index = 0;
        while (Truth(index < ArrayLength(allowed)))
        {
            if (Truth(UO.ProxyIP() == allowed[index]))
            {
                return 1;
            }

            index = index + 1;
        }
    }

    return 0;
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. UO.ProxyIP - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- RequireRoute는 주소="proxy.example.invalid", 포트=1080를 수신합니다. UO.Connect까지 세 가지 설정을 모두 확인합니다. 불일치는 연결 없이 0를 제공합니다. 매치에서 연결을 요청하고 1를 제공합니다. 이는 요청이지 게임 진입 확인이 아닙니다. 두 플러그를 모두 교체하십시오. UO.Connected 따로 확인하세요.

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
        return RequireRoute("proxy.example.invalid", 1080);
        return null;
    }

    dynamic RequireRoute(dynamic address, dynamic port)
    {
        if (!(Truth(UO.UseProxy())))
        {
            return 0;
        }

        if (Truth(UO.ProxyIP() != address) || Truth(UO.ProxyPort() != port))
        {
            return 0;
        }

        UO.Connect();
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
