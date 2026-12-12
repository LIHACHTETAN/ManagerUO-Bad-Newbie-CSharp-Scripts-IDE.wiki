[Українська](CSharp-Using-System-Text-Json-Serialization-Metadata) · [Русский](RU-CSharp-Using-System-Text-Json-Serialization-Metadata) · [English](EN-CSharp-Using-System-Text-Json-Serialization-Metadata) · [Deutsch](DE-CSharp-Using-System-Text-Json-Serialization-Metadata) · [Français](FR-CSharp-Using-System-Text-Json-Serialization-Metadata) · [Italiano](IT-CSharp-Using-System-Text-Json-Serialization-Metadata) · [Español](ES-CSharp-Using-System-Text-Json-Serialization-Metadata) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Json-Serialization-Metadata) · [日本語](JA-CSharp-Using-System-Text-Json-Serialization-Metadata) · [한국어](KO-CSharp-Using-System-Text-Json-Serialization-Metadata)

# `using System.Text.Json.Serialization.Metadata;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Налаштування контракту відбиття для серіалізації JSON.

Основний тип `DefaultJsonTypeInfoResolver`.

## Коли використовувати

Використовуйте `DefaultJsonTypeInfoResolver`, коли діагностика чи налаштування серіалізації потребують перегляду контракту типу, який бачить `JsonSerializer`.

## Підключення в рушії

- Явна директива `using System.Text.Json.Serialization.Metadata;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Text.Json.dll`

## Мінімальний приклад · .cs

```csharp
using System.Text.Json.Serialization.Metadata;

System.Console.WriteLine(typeof(DefaultJsonTypeInfoResolver).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Text.Json.Serialization.Metadata;
using System;

var resolver = new DefaultJsonTypeInfoResolver();
var options = new System.Text.Json.JsonSerializerOptions { TypeInfoResolver = resolver };
Console.WriteLine(options.GetTypeInfo(typeof(int)).Type.Name);
```

## Дивіться також

- [Microsoft Learn · System.Text.Json.Serialization.Metadata](https://learn.microsoft.com/dotnet/api/system.text.json.serialization.metadata?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
