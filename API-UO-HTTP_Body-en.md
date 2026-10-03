# UO.HTTP_Body

[Русский](API-UO-HTTP_Body) · [English](API-UO-HTTP_Body-en) · [Українська](API-UO-HTTP_Body-uk) · [Deutsch](API-UO-HTTP_Body-de) · [Français](API-UO-HTTP_Body-fr) · [Italiano](API-UO-HTTP_Body-it) · [Español](API-UO-HTTP_Body-es) · [繁體中文](API-UO-HTTP_Body-zh-tw) · [日本語](API-UO-HTTP_Body-ja) · [한국어](API-UO-HTTP_Body-ko)

[UO.HTTP_Get](API-UO-HTTP_Get-en) · [UO.HTTP_Post](API-UO-HTTP_Post-en) · [UO.HTTP_Body](API-UO-HTTP_Body-en) · [UO.HTTP_Header](API-UO-HTTP_Header-en)

ClassicUO • Runtime API


Reads this script's last HTTP response text, for example to parse downloaded JSON settings or compare a service response. Reading does not contact the network.

## Exact syntax

```text
UO.HTTP_Body() -> Any
```

## Parameters

No parameters.

## Returns

String — cached text. Empty before this runtime's first request, after GET into a stream, or after a network failure. A valid response such as HTTP 204 may also have no body. Do not treat it as a True/False delivery result.

## Behavior

- The last response belongs to the current script runtime. Its next GET/POST replaces it; other concurrent scripts do not. It is not saved in the profile. Copy body and headers to local variables before another request if needed.
- GET/POST wait in the executing script thread. One 20-second deadline covers the request and body read. Stopping the script cancels the wait; HTTP_Body/HTTP_Header never wait. The whole response is buffered in memory even with File; this is not streaming for large downloads.
- Response charset controls text decoding; missing/unknown charset falls back to UTF-8. HTTP 4xx/5xx bodies are read too. A network failure/timeout logs an error and empties body and headers; Try/Catch does not replace checking the expected response. Script cancellation propagates. Local file-write or argument errors may be caught by Try/Catch.
- HTTP_Body only reads the last buffer: it neither repeats the request, clears it, nor reads another script's data. After binary GET, use MemoryStream.ToArray() or the saved file instead.

### Internal functions: from call to result

These are actual client stages, not extra UO commands. GET/POST call HttpRequest; HTTP_Body/HTTP_Header only read its result within their runtime.

#### 1. ExecuteClientApiCompatibility

HTTP_Body only reads the last buffer: it neither repeats the request, clears it, nor reads another script's data. After binary GET, use MemoryStream.ToArray() or the saved file instead.

String — cached text. Empty before this runtime's first request, after GET into a stream, or after a network failure. A valid response such as HTTP 204 may also have no body. Do not treat it as a True/False delivery result.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

These are actual client stages, not extra UO commands. GET/POST call HttpRequest; HTTP_Body/HTTP_Header only read its result within their runtime.


## Examples

### Allow an action only for expected text

```vb
# Allow an action only for expected text
#
# Reads this script's last HTTP response text, for example to parse downloaded JSON settings or
# compare a service response. Reading does not contact the network.
#
# String — cached text. Empty before this runtime's first request, after GET into a stream, or
# after a network failure. A valid response such as HTTP 204 may also have no body. Do not treat
# it as a True/False delivery result.

SUB Main()
    # The service must return allow. Any other response, including empty, yields False. This
    # computes permission only; it does not start movement or combat.
    # The example.com URLs are illustrative and do not provide this service. Replace them with your
    # endpoints; running an example performs real HTTP requests. No game actions are performed.

    UO.HTTP_Get("https://example.com/basic-permission")
    Dim permission = Trim(UO.HTTP_Body())
    Return permission = "allow"
END SUB
```

**Parameter and execution notes:**

- The service must return allow. Any other response, including empty, yields False. This computes permission only; it does not start movement or combat.
- The example.com URLs are illustrative and do not provide this service. Replace them with your endpoints; running an example performs real HTTP requests. No game actions are performed.

### Combine two service responses

```vb
# Combine two service responses
#
# Reads this script's last HTTP response text, for example to parse downloaded JSON settings or
# compare a service response. Reading does not contact the network.
#
# String — cached text. Empty before this runtime's first request, after GET into a stream, or
# after a network failure. A valid response such as HTTP 204 may also have no body. Do not treat
# it as a True/False delivery result.

SUB Main()
    # Save the route name first, then request its description. Without routeName, the second GET
    # would overwrite the first response.
    # The example.com URLs are illustrative and do not provide this service. Replace them with your
    # endpoints; running an example performs real HTTP requests. No game actions are performed.

    UO.HTTP_Get("https://example.com/route-name")
    Dim routeName = UO.HTTP_Body()
    UO.HTTP_Get("https://example.com/route-description")
    Return routeName & ": " & UO.HTTP_Body()
END SUB
```

**Parameter and execution notes:**

- Save the route name first, then request its description. Without routeName, the second GET would overwrite the first response.
- The example.com URLs are illustrative and do not provide this service. Replace them with your endpoints; running an example performs real HTTP requests. No game actions are performed.

### Distinguish bytes from cached text

```vb
# Distinguish bytes from cached text
#
# Reads this script's last HTTP response text, for example to parse downloaded JSON settings or
# compare a service response. Reading does not contact the network.
#
# String — cached text. Empty before this runtime's first request, after GET into a stream, or
# after a network failure. A valid response such as HTTP 204 may also have no body. Do not treat
# it as a True/False delivery result.

SUB Main()
    # After GET into MemoryStream, the text buffer is empty. Three downloaded bytes produce the
    # string 3:; the bytes remain in data until Using ends.
    # The example.com URLs are illustrative and do not provide this service. Replace them with your
    # endpoints; running an example performs real HTTP requests. No game actions are performed.

    Dim data = MemoryStream()
    Using data
        UO.HTTP_Get("https://example.com/route-data.bin", data)
        Return CStr(data.Length()) & ":" & UO.HTTP_Body()
    End Using
END SUB
```

**Parameter and execution notes:**

- After GET into MemoryStream, the text buffer is empty. Three downloaded bytes produce the string 3:; the bytes remain in data until Using ends.
- The example.com URLs are illustrative and do not provide this service. Replace them with your endpoints; running an example performs real HTTP requests. No game actions are performed.
