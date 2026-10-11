[Українська](API-UO-HTTP_Get) · [Русский](RU-API-UO-HTTP_Get) · [English](EN-API-UO-HTTP_Get) · [Deutsch](DE-API-UO-HTTP_Get) · [Français](FR-API-UO-HTTP_Get) · [Italiano](IT-API-UO-HTTP_Get) · [Español](ES-API-UO-HTTP_Get) · [繁體中文](ZH-TW-API-UO-HTTP_Get) · [日本語](JA-API-UO-HTTP_Get) · [한국어](KO-API-UO-HTTP_Get)

# UO.HTTP_Get

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.HTTP_Get(object? arg0);
void UO.HTTP_Get(object? arg0, object? arg1);
```

Loads data on HTTP/HTTPS. Suitable for reading settings from your service or receiving a file; does not manage the game connection or run downloaded code.

## Parameters

- `URL` — Required string: full address http:// or https://. Replace example.com with the address of your service. The game and game server are not needed for this request; The normal network connection of the process is used, and not the game proxy profile.
- `LStream` is an optional standard .NET System.IO.Stream, writable: for example new System.IO.MemoryStream() or System.IO.File.Create(path). Without it or with 0/null the text reads HTTP_Body(). The thread receives the original bytes. For a seekable stream, the previous content is reset to zero, and the position before and after the write becomes 0; The non-seekable thread receives a write to the current position. Creating FileStream via File.Create nullifies the file immediately; the parent directory must exist. An inappropriate argument or read-only stream is rejected before the request.

## Return value

void - no return value. Call on a separate line; the result cannot be used as a bool, ID, or number of bytes. The text after a normal request is read by HTTP_Body(), the binary data is read from the transferred stream.

## Behavior

- The last response is stored only in the current runtime of the script. The next GET/POST of this runtime replaces it; other simultaneously running scripts do not change it. The answer is not saved to the profile. If you need it after the next request, copy the body and headers into variables in advance.
- GET/POST wait for a response in the running script thread. The total time for requesting and reading the body is 20 seconds. Stopping the script cancels the wait; HTTP_Body/HTTP_Header expect nothing. The entire body is loaded into memory even when FileStream is transferred; This is not a streaming download of large files.
- The text is decoded according to the charset of the response, in the absence/unknown encoding - UTF-8. Answers HTTP 4xx/5xx are also read. When there is a network error or timeout, the client writes an error, the body and headers become empty; Try/Catch does not replace checking for the expected response. Script cancellation extends further. A local file write or invalid argument error can be caught by Try/Catch.
- GET without thread updates text and headings. GET with stream writes bytes, clears HTTP_Body and saves headers. Even an empty response/network error replaces the contents of the stream with empty data: to save the old file, first download to MemoryStream and check the data.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Read JSON-configuration with range check - direct script

**Parameters and execution flow:**

- example.com - demo address; replace it with yours. System.Text.Json reads the response body and only accepts the integer minMana from 0 to 100. An empty/invalid JSON gives the default value 30.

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

### 2. Check binary bytes before saving file - script function

**Parameters and execution flow:**

- The standard System.IO.MemoryStream is transmitted. It receives the original bytes of the response; HTTP_Body becomes empty. The existing download.bin is replaced only after receiving non-empty data. Checking the length does not prove the content is correct.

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

### 3. Download the binary response directly into FileStream - script class

**Parameters and execution flow:**

- System.IO.File.Create creates or immediately nulls a file; GET writes the original bytes. If the response is empty, the file will remain empty. To save the previous version, first use MemoryStream as in the previous script. using closes the stream.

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
