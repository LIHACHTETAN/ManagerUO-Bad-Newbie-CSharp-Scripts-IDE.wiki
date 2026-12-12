[Українська](CSharp-Using-System-Text-Json-Nodes) · [Русский](RU-CSharp-Using-System-Text-Json-Nodes) · [English](EN-CSharp-Using-System-Text-Json-Nodes) · [Deutsch](DE-CSharp-Using-System-Text-Json-Nodes) · [Français](FR-CSharp-Using-System-Text-Json-Nodes) · [Italiano](IT-CSharp-Using-System-Text-Json-Nodes) · [Español](ES-CSharp-Using-System-Text-Json-Nodes) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Json-Nodes) · [日本語](JA-CSharp-Using-System-Text-Json-Nodes) · [한국어](KO-CSharp-Using-System-Text-Json-Nodes)

# `using System.Text.Json.Nodes;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Змінне дерево JSON для локального редагування.

Основний тип `JsonObject`.

## Коли використовувати

Беріть `JsonObject`, коли потрібно замінити одне поле JSON у пам’яті й зберегти решту структури для подальшого запису.

## Підключення в рушії

- Явна директива `using System.Text.Json.Nodes;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Text.Json.dll`

## Мінімальний приклад · .cs

```csharp
using System.Text.Json.Nodes;

System.Console.WriteLine(typeof(JsonObject).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Text.Json.Nodes;
using System;

var item = new JsonObject { ["count"] = 3 };
item["count"] = 4;
Console.WriteLine(item["count"]!.GetValue<int>());
```

## Дивіться також

- [Microsoft Learn · System.Text.Json.Nodes](https://learn.microsoft.com/dotnet/api/system.text.json.nodes?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
