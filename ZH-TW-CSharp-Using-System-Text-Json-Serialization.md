[Українська](CSharp-Using-System-Text-Json-Serialization) · [Русский](RU-CSharp-Using-System-Text-Json-Serialization) · [English](EN-CSharp-Using-System-Text-Json-Serialization) · [Deutsch](DE-CSharp-Using-System-Text-Json-Serialization) · [Français](FR-CSharp-Using-System-Text-Json-Serialization) · [Italiano](IT-CSharp-Using-System-Text-Json-Serialization) · [Español](ES-CSharp-Using-System-Text-Json-Serialization) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Json-Serialization) · [日本語](JA-CSharp-Using-System-Text-Json-Serialization) · [한국어](KO-CSharp-Using-System-Text-Json-Serialization)

# `using System.Text.Json.Serialization;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

控制 JSON 名稱、轉換器與使用原始碼產生的合約。

代表型別 `JsonPropertyNameAttribute`.

## 何時使用

C# 屬性重新命名後仍需保留約定的 JSON 欄位名稱時，可設定 `JsonPropertyName`。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Text.Json.Serialization;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Text.Json.dll`

## 簡短範例 · .cs

```csharp
using System.Text.Json.Serialization;

System.Console.WriteLine(typeof(JsonPropertyNameAttribute).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Text.Json.Serialization;
using System;

var value = new Reading(3);
Console.WriteLine(System.Text.Json.JsonSerializer.Serialize(value));
record Reading([property: JsonPropertyName("count")] int Count);
```

## 相關主題

- [Microsoft Learn · System.Text.Json.Serialization](https://learn.microsoft.com/dotnet/api/system.text.json.serialization?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
