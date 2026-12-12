[Українська](CSharp-Using-System-Runtime-Serialization-DataContracts) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-DataContracts) · [English](EN-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Français](FR-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Español](ES-CSharp-Using-System-Runtime-Serialization-DataContracts) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-DataContracts) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-DataContracts) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-DataContracts)

# `using System.Runtime.Serialization.DataContracts;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Инфраструктура метаданных контрактов сериализации.

Основной тип `DataContract`.

## Когда использовать

Проверяйте тип `DataContract`, когда исследуете реализацию сериализации или совместимость сборки с внутренним представлением контрактов.

## Подключение в движке

- Явная директива `using System.Runtime.Serialization.DataContracts;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.DataContractSerialization.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.DataContractSerialization.dll`

## Короткий пример · .cs

```csharp
using System.Runtime.Serialization.DataContracts;

System.Console.WriteLine(typeof(DataContract).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.Serialization.DataContracts;
using System;

Console.WriteLine(typeof(DataContract).FullName);
```

## См. также

- [Microsoft Learn · System.Runtime.Serialization.DataContracts](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.datacontracts?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
