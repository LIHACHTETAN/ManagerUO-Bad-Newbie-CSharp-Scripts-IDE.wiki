[Українська](CSharp-Using-System-Text-Json-Serialization) · [Русский](RU-CSharp-Using-System-Text-Json-Serialization) · [English](EN-CSharp-Using-System-Text-Json-Serialization) · [Deutsch](DE-CSharp-Using-System-Text-Json-Serialization) · [Français](FR-CSharp-Using-System-Text-Json-Serialization) · [Italiano](IT-CSharp-Using-System-Text-Json-Serialization) · [Español](ES-CSharp-Using-System-Text-Json-Serialization) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Json-Serialization) · [日本語](JA-CSharp-Using-System-Text-Json-Serialization) · [한국어](KO-CSharp-Using-System-Text-Json-Serialization)

# `using System.Text.Json.Serialization;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Імена JSON-властивостей, конвертери й генерація контрактів.

Основний тип `JsonPropertyNameAttribute`.

## Коли використовувати

Задавайте `JsonPropertyName`, коли ім’я поля зовнішнього JSON-контракту має зберегтися навіть після перейменування властивості C#.

## Підключення в рушії

- Явна директива `using System.Text.Json.Serialization;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Text.Json.dll`

## Мінімальний приклад · .cs

```csharp
using System.Text.Json.Serialization;

System.Console.WriteLine(typeof(JsonPropertyNameAttribute).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Text.Json.Serialization;
using System;

var value = new Reading(3);
Console.WriteLine(System.Text.Json.JsonSerializer.Serialize(value));
record Reading([property: JsonPropertyName("count")] int Count);
```

## Дивіться також

- [Microsoft Learn · System.Text.Json.Serialization](https://learn.microsoft.com/dotnet/api/system.text.json.serialization?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
