[Українська](CSharp-Using-System-Text-Json-Schema) · [Русский](RU-CSharp-Using-System-Text-Json-Schema) · [English](EN-CSharp-Using-System-Text-Json-Schema) · [Deutsch](DE-CSharp-Using-System-Text-Json-Schema) · [Français](FR-CSharp-Using-System-Text-Json-Schema) · [Italiano](IT-CSharp-Using-System-Text-Json-Schema) · [Español](ES-CSharp-Using-System-Text-Json-Schema) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Json-Schema) · [日本語](JA-CSharp-Using-System-Text-Json-Schema) · [한국어](KO-CSharp-Using-System-Text-Json-Schema)

# `using System.Text.Json.Schema;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

.NET 직렬화 계약을 설명하는 JSON Schema를 내보냅니다.

대표 형식 `JsonSchemaExporter`.

## 사용 시점

현재 직렬 변환기 옵션에서 형식의 JSON 구조를 문서화하거나 검증하려면 `JsonSchemaExporter`를 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Text.Json.Schema;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Text.Json.dll`

## 짧은 예제 · .cs

```csharp
using System.Text.Json.Schema;

System.Console.WriteLine(typeof(JsonSchemaExporter).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Text.Json.Schema;
using System;

var options = System.Text.Json.JsonSerializerOptions.Default;
var schema = JsonSchemaExporter.GetJsonSchemaAsNode(options, typeof(int));
Console.WriteLine(schema["type"]);
```

## 관련 항목

- [Microsoft Learn · System.Text.Json.Schema](https://learn.microsoft.com/dotnet/api/system.text.json.schema?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
