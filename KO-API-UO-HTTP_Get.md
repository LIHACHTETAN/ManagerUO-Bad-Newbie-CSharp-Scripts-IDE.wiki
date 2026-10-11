[Українська](API-UO-HTTP_Get) · [Русский](RU-API-UO-HTTP_Get) · [English](EN-API-UO-HTTP_Get) · [Deutsch](DE-API-UO-HTTP_Get) · [Français](FR-API-UO-HTTP_Get) · [Italiano](IT-API-UO-HTTP_Get) · [Español](ES-API-UO-HTTP_Get) · [繁體中文](ZH-TW-API-UO-HTTP_Get) · [日本語](JA-API-UO-HTTP_Get) · [한국어](KO-API-UO-HTTP_Get)

# UO.HTTP_Get

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.HTTP_Get(object? arg0);
void UO.HTTP_Get(object? arg0, object? arg1);
```

HTTP/HTTPS에 데이터를 로드합니다. 서비스에서 설정을 읽거나 파일을 수신하는 데 적합합니다. 게임 연결을 관리하거나 다운로드한 코드를 실행하지 않습니다.

## 매개변수

- `URL` - 필수 string: 전체 주소 http:// 또는 https://. example.com을 서비스 주소로 바꿉니다. 이 요청에는 게임 및 게임 서버가 필요하지 않습니다. 게임 프록시 프로필이 아닌 프로세스의 일반 네트워크 연결이 사용됩니다.
- `LStream`는 선택적 표준입니다. .NET System.IO.Stream, 쓰기 가능: 예를 들어 새로운 System.IO.MemoryStream() 또는 System.IO.File.Create(경로)입니다. 그것이 없거나 0/null를 사용하면 텍스트는 HTTP_Body()가 됩니다. 스레드는 원본 바이트를 받습니다. 검색 가능한 스트림의 경우 이전 콘텐츠는 0으로 재설정되고 쓰기 전후의 위치는 0가 됩니다. 탐색할 수 없는 스레드는 현재 위치에 대한 쓰기를 받습니다. File.Create를 통해 FileStream을 생성하면 파일이 즉시 무효화됩니다. 상위 디렉토리가 존재해야 합니다. 부적절한 인수 또는 읽기 전용 스트림은 요청 전에 거부됩니다.

## 반환값

void - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 결과는 bool, ID 또는 바이트 수로 사용할 수 없습니다. HTTP_Body()는 일반 요청 이후의 텍스트를 읽고, 전송된 스트림에서 바이너리 데이터를 읽습니다.

## 동작

- 마지막 응답은 스크립트의 현재 런타임에만 저장됩니다. 이 런타임의 다음 GET/POST가 이를 대체합니다. 동시에 실행되는 다른 스크립트는 이를 변경하지 않습니다. 답변은 프로필에 저장되지 않습니다. 다음 요청 이후에 필요하다면 본문과 헤더를 미리 변수에 복사해 두세요.
- GET/POST 실행 중인 스크립트 스레드에서 응답을 기다립니다. 본문을 요청하고 읽는 데 걸리는 총 시간은 20초입니다. 스크립트를 중지하면 대기가 취소됩니다. HTTP_Body/HTTP_Header 아무것도 기대하지 마세요. FileStream가 전송되는 경우에도 전체 본문이 메모리에 로드됩니다. 이는 대용량 파일의 스트리밍 다운로드가 아닙니다.
- 인코딩이 없거나 알 수 없는 경우(UTF-8) 텍스트는 응답의 문자 세트에 따라 디코딩됩니다. 답변 HTTP 4xx/5xx도 읽습니다. 네트워크 오류나 시간 초과가 발생하면 클라이언트는 오류를 기록하고 본문과 헤더는 비어 있게 됩니다. Try/Catch는 예상 응답 확인을 대체하지 않습니다. 스크립트 취소가 더욱 확장됩니다. 로컬 파일 쓰기 또는 잘못된 인수 오류는 Try/Catch를 통해 포착될 수 있습니다.
- GET 스레드가 없으면 텍스트와 제목을 업데이트합니다. GET는 스트림과 함께 바이트를 쓰고 HTTP_Body를 지우고 헤더를 저장합니다. 빈 응답/네트워크 오류라도 스트림의 내용을 빈 데이터로 대체합니다. 이전 파일을 저장하려면 먼저 MemoryStream에 다운로드하고 데이터를 확인하세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. JSON 읽기 - 범위 확인이 포함된 구성 - 직접 스크립트

**매개변수와 실행 흐름:**

- example.com - 데모 주소; 그것을 당신 것으로 교체하십시오. System.Text.Json은 응답 본문을 읽고 0부터 100까지 정수 minMana만 허용합니다. 비어 있거나 유효하지 않은 JSON는 기본값 30를 제공합니다.

```csharp
UO.HTTP_Get("https://example.com/csharp-config.json");
try
{
    string body = Convert.ToString(UO.HTTP_Body()) ?? "";
    using (var document = System.Text.Json.JsonDocument.Parse(body))
    {
        if (document.RootElement.TryGetProperty("minMana", out var value) &&
            value.TryGetInt32(out int threshold) && threshold is >= 0 and <= 100)
            return threshold;
    }
}
catch (System.Text.Json.JsonException)
{
    UO.Print("Response is not a valid configuration; using the default.");
}
return 30;
```

### 2. 파일을 저장하기 전에 바이너리 바이트를 확인하세요 - 스크립트 기능

**매개변수와 실행 흐름:**

- 표준 시스템.IO.MemoryStream이 전송됩니다. 응답의 원본 바이트를 수신합니다. HTTP_Body가 비어 있게 됩니다. 기존 download.bin은 비어 있지 않은 데이터를 수신한 후에만 교체됩니다. 길이를 확인한다고 해서 내용이 정확하다는 것을 증명하는 것은 아닙니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    using (var data = new System.IO.MemoryStream())
    {
        UO.HTTP_Get("https://example.com/route-data.bin", data);
        if (data.Length == 0)
        {
            UO.Print("The response is empty; no file was written.");
            return false;
        }

        System.IO.File.WriteAllBytes("download.bin", data.ToArray());
        return true;
    }

    return null;
}
```

### 3. 바이너리 응답을 FileStream - 스크립트 클래스에 직접 다운로드하세요.

**매개변수와 실행 흐름:**

- System.IO.File.Create는 파일을 생성하거나 즉시 null로 만듭니다. GET는 원래 바이트를 씁니다. 응답이 비어 있으면 파일은 비어 있는 상태로 유지됩니다. 이전 버전을 저장하려면 먼저 이전 스크립트와 마찬가지로 MemoryStream를 사용하세요. 를 사용하면 스트림이 닫힙니다.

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
        using (var output = System.IO.File.Create("http-download.bin"))
        {
            UO.HTTP_Get("https://example.com/route-data.bin", output);
        }

        return UO.HTTP_Header();
        return null;
    }
}
```
