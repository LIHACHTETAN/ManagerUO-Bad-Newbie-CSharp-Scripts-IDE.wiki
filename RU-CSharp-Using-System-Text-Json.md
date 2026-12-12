[Українська](CSharp-Using-System-Text-Json) · [Русский](RU-CSharp-Using-System-Text-Json) · [English](EN-CSharp-Using-System-Text-Json) · [Deutsch](DE-CSharp-Using-System-Text-Json) · [Français](FR-CSharp-Using-System-Text-Json) · [Italiano](IT-CSharp-Using-System-Text-Json) · [Español](ES-CSharp-Using-System-Text-Json) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Json) · [日本語](JA-CSharp-Using-System-Text-Json) · [한국어](KO-CSharp-Using-System-Text-Json)

# `using System.Text.Json;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Чтение JSON и сериализация обычных объектов .NET.

Основной тип `JsonDocument`.

## Когда использовать

Используйте `JsonDocument`, когда нужно прочитать несколько полей полученного JSON и затем освободить документ через `using`.

## Подключение в движке

- Явная директива `using System.Text.Json;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Text.Json.dll`

## Короткий пример · .cs

```csharp
using System.Text.Json;

System.Console.WriteLine(typeof(JsonDocument).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Text.Json;
using System;

using var json = JsonDocument.Parse("""{"count":3}""");
Console.WriteLine(json.RootElement.GetProperty("count").GetInt32());
```

## См. также

- [Microsoft Learn · System.Text.Json](https://learn.microsoft.com/dotnet/api/system.text.json?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
