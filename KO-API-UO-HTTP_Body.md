[Українська](API-UO-HTTP_Body) · [Русский](RU-API-UO-HTTP_Body) · [English](EN-API-UO-HTTP_Body) · [Deutsch](DE-API-UO-HTTP_Body) · [Français](FR-API-UO-HTTP_Body) · [Italiano](IT-API-UO-HTTP_Body) · [Español](ES-API-UO-HTTP_Body) · [繁體中文](ZH-TW-API-UO-HTTP_Body) · [日本語](JA-API-UO-HTTP_Body) · [한국어](KO-API-UO-HTTP_Body)

# UO.HTTP_Body

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.HTTP_Body();
```

이 스크립트의 마지막 HTTP 응답 텍스트를 읽습니다. 예를 들어 HTTP_Get 후에 설정으로 JSON를 구문 분석하거나 서비스 응답을 예상 문자열과 비교할 수 있습니다. 판독 자체는 네트워크로 이동하지 않습니다.

## 매개변수

매개변수가 없습니다.

## 반환값

string — 저장된 텍스트. 이 런타임의 첫 번째 요청 전, 스트림의 GET 뒤, 네트워크 오류 후 - 빈 줄입니다. 일반적인 답변에는 본문이 비어 있습니다(예: HTTP 204). 게재 여부를 판단하기 위해 결과를 true/false와 비교하지 마세요.

## 동작

- 마지막 응답은 스크립트의 현재 런타임에만 저장됩니다. 이 런타임의 다음 GET/POST가 이를 대체합니다. 동시에 실행되는 다른 스크립트는 이를 변경하지 않습니다. 답변은 프로필에 저장되지 않습니다. 다음 요청 이후에 필요하다면 본문과 헤더를 미리 변수에 복사해 두세요.
- GET/POST 실행 중인 스크립트 스레드에서 응답을 기다립니다. 본문을 요청하고 읽는 데 걸리는 총 시간은 20초입니다. 스크립트를 중지하면 대기가 취소됩니다. HTTP_Body/HTTP_Header 아무것도 기대하지 마세요. FileStream가 전송되는 경우에도 전체 본문이 메모리에 로드됩니다. 이는 대용량 파일의 스트리밍 다운로드가 아닙니다.
- 인코딩이 없거나 알 수 없는 경우(UTF-8) 텍스트는 응답의 문자 세트에 따라 디코딩됩니다. 답변 HTTP 4xx/5xx도 읽습니다. 네트워크 오류나 시간 초과가 발생하면 클라이언트는 오류를 기록하고 본문과 헤더는 비어 있게 됩니다. Try/Catch는 예상 응답 확인을 대체하지 않습니다. 스크립트 취소가 더욱 확장됩니다. 로컬 파일 쓰기 또는 잘못된 인수 오류는 Try/Catch를 통해 포착될 수 있습니다.
- HTTP_Body는 마지막 버퍼만 읽습니다. 요청을 반복하지 않고 응답을 지우지 않으며 다른 스크립트에서 데이터를 생성하지 않습니다. 바이너리 GET 이후에는 이 텍스트 버퍼가 아닌 MemoryStream.ToArray() 또는 저장된 파일을 사용하세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 예상되는 텍스트에만 작업 허용 - 직접 스크립트

**매개변수와 실행 흐름:**

- 서비스는 허용을 반환해야 합니다. 빈 답을 포함한 또 다른 답은 false입니다. 이 예에서는 해상도만 계산합니다. 이동이나 전투를 유발하지 않습니다.
- example.com 주소는 예시일 뿐이며 그러한 서비스를 제공하지 않습니다. 자신의 것으로 교체하십시오. 예제를 실행하면 실제 HTTP 쿼리가 생성됩니다. 이 예에서는 게임 작업을 수행하지 않습니다.

```csharp
UO.HTTP_Get("https://example.com/C#-permission");
var permission = TrimText(UO.HTTP_Body());
return Truth(permission == "allow");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

### 2. 두 가지 답변에서 설명 수집 - 스크립트 기능

**매개변수와 실행 흐름:**

- 먼저 경로 이름이 저장된 다음 설명이 요청됩니다. routeName가 없으면 두 번째 GET가 첫 번째 답변을 대체합니다.
- example.com 주소는 예시일 뿐이며 그러한 서비스를 제공하지 않습니다. 자신의 것으로 교체하십시오. 예제를 실행하면 실제 HTTP 쿼리가 생성됩니다. 이 예에서는 게임 작업을 수행하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.HTTP_Get("https://example.com/route-name");
    var routeName = UO.HTTP_Body();
    UO.HTTP_Get("https://example.com/route-description");
    return routeName + ": " + UO.HTTP_Body();
    return null;
}
```

### 3. 텍스트 버퍼에서 바이너리 스트림 분리 - 스크립트 클래스

**매개변수와 실행 흐름:**

- System.IO.MemoryStream의 GET 이후에는 바이트가 스트림에 있고 HTTP_Body는 비어 있습니다. 이 규칙은 올바른 이진 답변에도 적용됩니다. 빈 텍스트는 바이트가 없음을 의미하지 않습니다.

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
        using (var data = new System.IO.MemoryStream())
        {
            UO.HTTP_Get("https://example.com/route-data.bin", data);
            string body = Convert.ToString(UO.HTTP_Body()) ?? "";
            UO.Print($"Binary bytes: {data.Length}; text-body characters: {body.Length}");
            return body;
        }

        return null;
    }
}
```
