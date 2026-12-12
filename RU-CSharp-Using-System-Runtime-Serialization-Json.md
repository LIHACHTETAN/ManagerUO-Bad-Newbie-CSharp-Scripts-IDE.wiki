[Українська](CSharp-Using-System-Runtime-Serialization-Json) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-Json) · [English](EN-CSharp-Using-System-Runtime-Serialization-Json) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-Json) · [Français](FR-CSharp-Using-System-Runtime-Serialization-Json) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-Json) · [Español](ES-CSharp-Using-System-Runtime-Serialization-Json) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-Json) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-Json) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-Json)

# `using System.Runtime.Serialization.Json;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

JSON-сериализация для кода с контрактами данных.

Основной тип `DataContractJsonSerializer`.

## Когда использовать

Используйте `DataContractJsonSerializer` для совместимости с клиентом, который уже ожидает JSON, сформированный прежним контрактом данных.

## Подключение в движке

- Явная директива `using System.Runtime.Serialization.Json;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.DataContractSerialization.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Json.dll`

## Короткий пример · .cs

```csharp
using System.Runtime.Serialization.Json;

System.Console.WriteLine(typeof(DataContractJsonSerializer).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.Serialization.Json;
using System;

using var data = new System.IO.MemoryStream();
var serializer = new DataContractJsonSerializer(typeof(int));
serializer.WriteObject(data, 42);
Console.WriteLine(System.Text.Encoding.UTF8.GetString(data.ToArray()));
```

## См. также

- [Microsoft Learn · System.Runtime.Serialization.Json](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.json?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
