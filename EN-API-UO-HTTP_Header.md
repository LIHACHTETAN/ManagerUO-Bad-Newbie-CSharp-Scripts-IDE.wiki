[Українська](API-UO-HTTP_Header) · [Русский](RU-API-UO-HTTP_Header) · [English](EN-API-UO-HTTP_Header) · [Deutsch](DE-API-UO-HTTP_Header) · [Français](FR-API-UO-HTTP_Header) · [Italiano](IT-API-UO-HTTP_Header) · [Español](ES-API-UO-HTTP_Header) · [繁體中文](ZH-TW-API-UO-HTTP_Header) · [日本語](JA-API-UO-HTTP_Header) · [한국어](KO-API-UO-HTTP_Header)

# UO.HTTP_Header

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.HTTP_Header();
```

Reads the headers of the last HTTP response of this script: for example, Content-Type, to find out the declared data format. This is not the response body, request headers, or numeric code HTTP.

## Parameters

There are no parameters.

## Return value

string — strings of the form Name: value, separated by CRLF. Before the first request and after the network error - an empty line. The lines HTTP/1.1 200 OK are not here; The status code is not represented by a separate command. The order and case of names is not guaranteed.

## Behavior

- The last response is stored only in the current runtime of the script. The next GET/POST of this runtime replaces it; other simultaneously running scripts do not change it. The answer is not saved to the profile. If you need it after the next request, copy the body and headers into variables in advance.
- GET/POST wait for a response in the running script thread. The total time for requesting and reading the body is 20 seconds. Stopping the script cancels the wait; HTTP_Body/HTTP_Header expect nothing. The entire body is loaded into memory even when FileStream is transferred; This is not a streaming download of large files.
- The text is decoded according to the charset of the response, in the absence/unknown encoding - UTF-8. Answers HTTP 4xx/5xx are also read. When there is a network error or timeout, the client writes an error, the body and headers become empty; Try/Catch does not replace checking for the expected response. Script cancellation extends further. A local file write or invalid argument error can be caught by Try/Catch.
- HTTP_Header combines the headers of the response and its content. After binary GET they are also available. The name should be checked in a case-insensitive manner. Content-Type is a server statement, not a content check; don't execute the downloaded text as code.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Read response header without case sensitivity - direct script

**Parameters and execution flow:**

- Headings are parsed line by line. The Content-Type name is compared case-insensitively; if there is no string, an empty string is returned.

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

### 2. Check declared JSON Content-Type - script function

**Parameters and execution flow:**

- The locally saved header text is checked. Content-Type itself does not guarantee the correctness of JSON; check the contents separately System.Text.Json.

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

### 3. Save Binary Response Headers - Script Class

**Parameters and execution flow:**

- GET forwards the source bytes to System.IO.MemoryStream. The last response headers still read HTTP_Header; text HTTP_Body for this form is empty. Only the headers are saved to the file.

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
