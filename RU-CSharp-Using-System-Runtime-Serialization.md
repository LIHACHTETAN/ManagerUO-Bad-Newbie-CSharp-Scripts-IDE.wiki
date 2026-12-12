[Українська](CSharp-Using-System-Runtime-Serialization) · [Русский](RU-CSharp-Using-System-Runtime-Serialization) · [English](EN-CSharp-Using-System-Runtime-Serialization) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization) · [Français](FR-CSharp-Using-System-Runtime-Serialization) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization) · [Español](ES-CSharp-Using-System-Runtime-Serialization) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization) · [日本語](JA-CSharp-Using-System-Runtime-Serialization) · [한국어](KO-CSharp-Using-System-Runtime-Serialization)

# `using System.Runtime.Serialization;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Сериализация объектов по контрактам данных.

Основной тип `DataContractSerializer`.

## Когда использовать

Используйте `DataContractSerializer`, когда два компонента уже используют общий XML-контракт и нужно записать и восстановить типизированное значение.

## Подключение в движке

- Явная директива `using System.Runtime.Serialization;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`, `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Formatters.dll`, `System.Runtime.Serialization.Primitives.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`, `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Formatters.dll`, `System.Runtime.Serialization.Json.dll`, `System.Runtime.Serialization.Primitives.dll`, `System.Runtime.Serialization.Schema.dll`, `System.Runtime.Serialization.Xml.dll`, `System.Runtime.dll`

## Короткий пример · .cs

```csharp
using System.Runtime.Serialization;

System.Console.WriteLine(typeof(DataContractSerializer).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.Serialization;
using System;

using var data = new System.IO.MemoryStream();
var serializer = new DataContractSerializer(typeof(int));
serializer.WriteObject(data, 42);
data.Position = 0;
Console.WriteLine(serializer.ReadObject(data));
```

## См. также

- [Microsoft Learn · System.Runtime.Serialization](https://learn.microsoft.com/dotnet/api/system.runtime.serialization?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
