[Українська](API-UO-HTTP_Post) · [Русский](RU-API-UO-HTTP_Post) · [English](EN-API-UO-HTTP_Post) · [Deutsch](DE-API-UO-HTTP_Post) · [Français](FR-API-UO-HTTP_Post) · [Italiano](IT-API-UO-HTTP_Post) · [Español](ES-API-UO-HTTP_Post) · [繁體中文](ZH-TW-API-UO-HTTP_Post) · [日本語](JA-API-UO-HTTP_Post) · [한국어](KO-API-UO-HTTP_Post)

# UO.HTTP_Post

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.HTTP_Post(object? arg0, object? arg1);
```

POST 메서드를 사용하여 HTTP 서비스에 텍스트를 보내고 응답 텍스트를 반환합니다. 예를 들어 스크립트는 경로 중지를 보고할 수 있습니다. 이는 이미 만들어진 Telegram/Discord 명령이 아닙니다. 해당 프로토콜, 인증 및 요청 형식은 별도의 지원이 필요합니다.

## 매개변수

- `URL` - 필수 string: 전체 주소 http:// 또는 https://. example.com을 서비스 주소로 바꿉니다. 이 요청에는 게임 및 게임 서버가 필요하지 않습니다. 게임 프록시 프로필이 아닌 프로세스의 일반 네트워크 연결이 사용됩니다.
- `PostData` — 요청 본문이 있는 필수 string입니다. UTF-8에서 콘텐츠 유형: text/plain; charset=utf-8. 자동 양식 인코딩 및 application/json으로의 전환은 없습니다. System.Text.Json.JsonSerializer.Serialize는 텍스트만 생성합니다. 예제 서버는 JSON를 정확하게 text/plain으로 허용해야 합니다. 이러한 명령을 사용하여 사용자 정의 헤더를 구성할 수 없습니다.

## 반환값

string — 응답 텍스트; HTTP_Body()를 통해서도 접근할 수 있습니다. 이는 bool도 아니고 코드 HTTP도 아닙니다. 빈 문자열은 오류를 나타내지 않지만, 비어 있지 않은 문자열은 서버에서의 작업 성공을 나타내지 않습니다.

## 동작

- 마지막 응답은 스크립트의 현재 런타임에만 저장됩니다. 이 런타임의 다음 GET/POST가 이를 대체합니다. 동시에 실행되는 다른 스크립트는 이를 변경하지 않습니다. 답변은 프로필에 저장되지 않습니다. 다음 요청 이후에 필요하다면 본문과 헤더를 미리 변수에 복사해 두세요.
- GET/POST 실행 중인 스크립트 스레드에서 응답을 기다립니다. 본문을 요청하고 읽는 데 걸리는 총 시간은 20초입니다. 스크립트를 중지하면 대기가 취소됩니다. HTTP_Body/HTTP_Header 아무것도 기대하지 마세요. FileStream가 전송되는 경우에도 전체 본문이 메모리에 로드됩니다. 이는 대용량 파일의 스트리밍 다운로드가 아닙니다.
- 인코딩이 없거나 알 수 없는 경우(UTF-8) 텍스트는 응답의 문자 세트에 따라 디코딩됩니다. 답변 HTTP 4xx/5xx도 읽습니다. 네트워크 오류나 시간 초과가 발생하면 클라이언트는 오류를 기록하고 본문과 헤더는 비어 있게 됩니다. Try/Catch는 예상 응답 확인을 대체하지 않습니다. 스크립트 취소가 더욱 확장됩니다. 로컬 파일 쓰기 또는 잘못된 인수 오류는 Try/Catch를 통해 포착될 수 있습니다.
- POST 본문과 헤더를 업데이트하고 동일한 본문을 문자열로 반환합니다. 응답이 비어 있다는 이유만으로 POST을 자동으로 반복하지 마세요. 서버가 이미 작업을 수행했을 수도 있습니다. 예제의 승인/상태 확인은 HTTP-성공에 대한 기본 제공 기호가 아니라 서비스에 대한 동의입니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 합의된 서비스 응답 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 서비스는 Route 중지됨 텍스트를 수락하고 동의에 따라 수락됨으로 응답합니다. Main은 이 텍스트로만 true를 반환합니다. 이는 HTTP 코드 확인이 아닌 서비스 프로토콜 확인입니다.
- example.com 주소는 예시일 뿐이며 그러한 서비스를 제공하지 않습니다. 자신의 것으로 교체하십시오. 예제를 실행하면 실제 HTTP 쿼리가 생성됩니다. 이 예에서는 게임 작업을 수행하지 않습니다.

```csharp
var reply = UO.HTTP_Post("https://example.com/C#-event", "Route stopped");
return Truth(TrimText(reply) == "accepted");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

### 2. 직렬화된 JSON 전송 및 JSON 응답 구문 분석 - 스크립트 기능

**매개변수와 실행 흐름:**

- System.Text.Json.JsonSerializer는 사전 문자열을 이스케이프합니다. JSON를 확인한 후 상태 값을 읽습니다. 데모 주소를 귀하의 것으로 바꾸십시오.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var report = new Dictionary<string, string>
    {
        ["event"] = "route-stopped",
        ["text"] = "line one\nline two"
    };
    string payload = System.Text.Json.JsonSerializer.Serialize(report);
    string reply = Convert.ToString(UO.HTTP_Post("https://example.com/csharp-report", payload)) ?? "";
    try
    {
        using (var document = System.Text.Json.JsonDocument.Parse(reply))
        {
            return document.RootElement.TryGetProperty("status", out var value) ? value.GetString() : "unknown";
        }
    }
    catch (System.Text.Json.JsonException)
    {
        return "invalid response";
    }

    return null;
}
```

### 3. 다음 요청까지 응답 저장 - 스크립트 클래스

**매개변수와 실행 흐름:**

- firstReply 및 firstHeaders는 답변 POST를 저장합니다. 후속 GET는 내부 버퍼를 대체하지만 로컬 변수에는 여전히 첫 번째 응답이 포함됩니다.
- example.com 주소는 예시일 뿐이며 그러한 서비스를 제공하지 않습니다. 자신의 것으로 교체하십시오. 예제를 실행하면 실제 HTTP 쿼리가 생성됩니다. 이 예에서는 게임 작업을 수행하지 않습니다.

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
        var firstReply = UO.HTTP_Post("https://example.com/C#-event", "Route stopped");
        var firstHeaders = UO.HTTP_Header();
        UO.HTTP_Get("https://example.com/C#-status");
        return firstReply + "|" + firstHeaders;
        return null;
    }
}
```
