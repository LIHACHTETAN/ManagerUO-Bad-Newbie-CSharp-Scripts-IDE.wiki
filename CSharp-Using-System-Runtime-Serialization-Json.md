[Українська](CSharp-Using-System-Runtime-Serialization-Json) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-Json) · [English](EN-CSharp-Using-System-Runtime-Serialization-Json) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-Json) · [Français](FR-CSharp-Using-System-Runtime-Serialization-Json) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-Json) · [Español](ES-CSharp-Using-System-Runtime-Serialization-Json) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-Json) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-Json) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-Json)

# `using System.Runtime.Serialization.Json;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

JSON-серіалізація для коду з контрактами даних.

Основний тип `DataContractJsonSerializer`.

## Коли використовувати

Використовуйте `DataContractJsonSerializer` для сумісності з клієнтом, що вже очікує JSON, визначений старим контрактом даних.

## Підключення в рушії

- Явна директива `using System.Runtime.Serialization.Json;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.DataContractSerialization.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Json.dll`

## Мінімальний приклад · .cs

```csharp
using System.Runtime.Serialization.Json;

System.Console.WriteLine(typeof(DataContractJsonSerializer).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.Serialization.Json;
using System;

using var data = new System.IO.MemoryStream();
var serializer = new DataContractJsonSerializer(typeof(int));
serializer.WriteObject(data, 42);
Console.WriteLine(System.Text.Encoding.UTF8.GetString(data.ToArray()));
```

## Дивіться також

- [Microsoft Learn · System.Runtime.Serialization.Json](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.json?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
