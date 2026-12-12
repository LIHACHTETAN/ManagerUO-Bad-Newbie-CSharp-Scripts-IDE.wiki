[Українська](CSharp-Using-System-Text-Json-Serialization) · [Русский](RU-CSharp-Using-System-Text-Json-Serialization) · [English](EN-CSharp-Using-System-Text-Json-Serialization) · [Deutsch](DE-CSharp-Using-System-Text-Json-Serialization) · [Français](FR-CSharp-Using-System-Text-Json-Serialization) · [Italiano](IT-CSharp-Using-System-Text-Json-Serialization) · [Español](ES-CSharp-Using-System-Text-Json-Serialization) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Json-Serialization) · [日本語](JA-CSharp-Using-System-Text-Json-Serialization) · [한국어](KO-CSharp-Using-System-Text-Json-Serialization)

# `using System.Text.Json.Serialization;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

JSON 이름, 변환기 및 소스 생성 계약을 제어합니다.

대표 형식 `JsonPropertyNameAttribute`.

## 사용 시점

C# 속성 이름을 변경해도 외부 JSON 필드 이름을 유지해야 하면 `JsonPropertyName`을 지정합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Text.Json.Serialization;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Text.Json.dll`

## 짧은 예제 · .cs

```csharp
using System.Text.Json.Serialization;

System.Console.WriteLine(typeof(JsonPropertyNameAttribute).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Text.Json.Serialization;
using System;

var value = new Reading(3);
Console.WriteLine(System.Text.Json.JsonSerializer.Serialize(value));
record Reading([property: JsonPropertyName("count")] int Count);
```

## 관련 항목

- [Microsoft Learn · System.Text.Json.Serialization](https://learn.microsoft.com/dotnet/api/system.text.json.serialization?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
