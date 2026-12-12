[Українська](CSharp-Using-System-Text-Json-Serialization-Metadata) · [Русский](RU-CSharp-Using-System-Text-Json-Serialization-Metadata) · [English](EN-CSharp-Using-System-Text-Json-Serialization-Metadata) · [Deutsch](DE-CSharp-Using-System-Text-Json-Serialization-Metadata) · [Français](FR-CSharp-Using-System-Text-Json-Serialization-Metadata) · [Italiano](IT-CSharp-Using-System-Text-Json-Serialization-Metadata) · [Español](ES-CSharp-Using-System-Text-Json-Serialization-Metadata) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Json-Serialization-Metadata) · [日本語](JA-CSharp-Using-System-Text-Json-Serialization-Metadata) · [한국어](KO-CSharp-Using-System-Text-Json-Serialization-Metadata)

# `using System.Text.Json.Serialization.Metadata;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Настройка контракта отражения для сериализации JSON.

Основной тип `DefaultJsonTypeInfoResolver`.

## Когда использовать

Используйте `DefaultJsonTypeInfoResolver`, когда диагностика или настройка сериализации требует посмотреть контракт типа, который видит `JsonSerializer`.

## Подключение в движке

- Явная директива `using System.Text.Json.Serialization.Metadata;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Text.Json.dll`

## Короткий пример · .cs

```csharp
using System.Text.Json.Serialization.Metadata;

System.Console.WriteLine(typeof(DefaultJsonTypeInfoResolver).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Text.Json.Serialization.Metadata;
using System;

var resolver = new DefaultJsonTypeInfoResolver();
var options = new System.Text.Json.JsonSerializerOptions { TypeInfoResolver = resolver };
Console.WriteLine(options.GetTypeInfo(typeof(int)).Type.Name);
```

## См. также

- [Microsoft Learn · System.Text.Json.Serialization.Metadata](https://learn.microsoft.com/dotnet/api/system.text.json.serialization.metadata?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
