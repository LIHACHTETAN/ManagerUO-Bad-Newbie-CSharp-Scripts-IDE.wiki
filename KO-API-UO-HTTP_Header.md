[Українська](API-UO-HTTP_Header) · [Русский](RU-API-UO-HTTP_Header) · [English](EN-API-UO-HTTP_Header) · [Deutsch](DE-API-UO-HTTP_Header) · [Français](FR-API-UO-HTTP_Header) · [Italiano](IT-API-UO-HTTP_Header) · [Español](ES-API-UO-HTTP_Header) · [繁體中文](ZH-TW-API-UO-HTTP_Header) · [日本語](JA-API-UO-HTTP_Header) · [한국어](KO-API-UO-HTTP_Header)

# UO.HTTP_Header

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.HTTP_Header();
```

이 스크립트의 마지막 HTTP 응답 헤더(예: Content-Type)를 읽어 선언된 데이터 형식을 찾습니다. 이는 응답 본문, 요청 헤더 또는 숫자 코드 HTTP이 아닙니다.

## 매개변수

매개변수가 없습니다.

## 반환값

string — 이름: 값 형식의 줄이며 CRLF로 구분됩니다. 첫 번째 요청 전과 네트워크 오류 후 - 빈 줄입니다. HTTP/1.1 200 OK 줄은 여기에 없습니다. 상태 코드는 별도의 명령으로 표시되지 않습니다. 이름의 순서와 대소문자는 보장되지 않습니다.

## 동작

- 마지막 응답은 스크립트의 현재 런타임에만 저장됩니다. 이 런타임의 다음 GET/POST가 이를 대체합니다. 동시에 실행되는 다른 스크립트는 이를 변경하지 않습니다. 답변은 프로필에 저장되지 않습니다. 다음 요청 이후에 필요하다면 본문과 헤더를 미리 변수에 복사해 두세요.
- GET/POST 실행 중인 스크립트 스레드에서 응답을 기다립니다. 본문을 요청하고 읽는 데 걸리는 총 시간은 20초입니다. 스크립트를 중지하면 대기가 취소됩니다. HTTP_Body/HTTP_Header 아무것도 기대하지 마세요. FileStream가 전송되는 경우에도 전체 본문이 메모리에 로드됩니다. 이는 대용량 파일의 스트리밍 다운로드가 아닙니다.
- 인코딩이 없거나 알 수 없는 경우(UTF-8) 텍스트는 응답의 문자 세트에 따라 디코딩됩니다. 답변 HTTP 4xx/5xx도 읽습니다. 네트워크 오류나 시간 초과가 발생하면 클라이언트는 오류를 기록하고 본문과 헤더는 비어 있게 됩니다. Try/Catch는 예상 응답 확인을 대체하지 않습니다. 스크립트 취소가 더욱 확장됩니다. 로컬 파일 쓰기 또는 잘못된 인수 오류는 Try/Catch를 통해 포착될 수 있습니다.
- HTTP_Header는 응답 헤더와 내용을 결합합니다. 바이너리 GET 이후에도 사용할 수 있습니다. 이름은 대소문자를 구분하지 않고 확인해야 합니다. Content-Type은 콘텐츠 검사가 아닌 서버 문입니다. 다운로드한 텍스트를 코드로 실행하지 마세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 대소문자 구분 없이 응답 헤더 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 제목은 한 줄씩 구문 분석됩니다. Content-Type 이름은 대소문자를 구분하지 않고 비교됩니다. 문자열이 없으면 빈 문자열이 반환됩니다.

```csharp
UO.HTTP_Get("https://example.com/csharp-status");
return ReadHeader(Convert.ToString(UO.HTTP_Header()) ?? "", "Content-Type");

string ReadHeader(string headers, string name)
{
    foreach (string line in headers.Split(new[] { "\r\n", "\n" }, StringSplitOptions.RemoveEmptyEntries))
    {
        int separator = line.IndexOf(':');
        if (separator > 0 && line[..separator].Trim().Equals(name, StringComparison.OrdinalIgnoreCase))
            return line[(separator + 1)..].Trim();
    }
    return "";
}
```

### 2. 선언된 JSON Content-Type 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- 로컬에 저장된 헤더 텍스트가 확인됩니다. Content-Type 자체는 JSON의 정확성을 보장하지 않습니다. System.Text.Json의 내용을 별도로 확인하세요.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.HTTP_Get("https://example.com/csharp-status");
    string headers = Convert.ToString(UO.HTTP_Header()) ?? "";
    return headers.Contains("application/json", StringComparison.OrdinalIgnoreCase);
    return null;
}
```

### 3. 바이너리 응답 헤더 저장 - 스크립트 클래스

**매개변수와 실행 흐름:**

- GET는 소스 바이트를 System.IO.MemoryStream로 전달합니다. 마지막 응답 헤더는 여전히 HTTP_Header;입니다. 이 양식의 텍스트 HTTP_Body가 비어 있습니다. 헤더만 파일에 저장됩니다.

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
            string headers = Convert.ToString(UO.HTTP_Header()) ?? "";
            System.IO.File.WriteAllText("http-response-headers.txt", headers);
            UO.Print($"Saved response headers; downloaded {data.Length} binary bytes.");
            return headers;
        }

        return null;
    }
}
```
