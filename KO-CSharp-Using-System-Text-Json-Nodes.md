[Українська](CSharp-Using-System-Text-Json-Nodes) · [Русский](RU-CSharp-Using-System-Text-Json-Nodes) · [English](EN-CSharp-Using-System-Text-Json-Nodes) · [Deutsch](DE-CSharp-Using-System-Text-Json-Nodes) · [Français](FR-CSharp-Using-System-Text-Json-Nodes) · [Italiano](IT-CSharp-Using-System-Text-Json-Nodes) · [Español](ES-CSharp-Using-System-Text-Json-Nodes) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Json-Nodes) · [日本語](JA-CSharp-Using-System-Text-Json-Nodes) · [한국어](KO-CSharp-Using-System-Text-Json-Nodes)

# `using System.Text.Json.Nodes;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

일부 항목을 수정할 수 있는 편집 가능한 JSON 트리를 제공합니다.

대표 형식 `JsonObject`.

## 사용 시점

메모리의 JSON 필드를 바꾸고 전체 구조를 다시 쓰려면 `JsonObject`를 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Text.Json.Nodes;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Text.Json.dll`

## 짧은 예제 · .cs

```csharp
using System.Text.Json.Nodes;

System.Console.WriteLine(typeof(JsonObject).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Text.Json.Nodes;
using System;

var item = new JsonObject { ["count"] = 3 };
item["count"] = 4;
Console.WriteLine(item["count"]!.GetValue<int>());
```

## 관련 항목

- [Microsoft Learn · System.Text.Json.Nodes](https://learn.microsoft.com/dotnet/api/system.text.json.nodes?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
