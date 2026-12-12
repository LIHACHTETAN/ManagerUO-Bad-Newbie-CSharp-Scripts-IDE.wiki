[Українська](CSharp-Using-System-Runtime-Serialization-DataContracts) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-DataContracts) · [English](EN-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Français](FR-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Español](ES-CSharp-Using-System-Runtime-Serialization-DataContracts) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-DataContracts) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-DataContracts) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-DataContracts)

# `using System.Runtime.Serialization.DataContracts;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Інфраструктура метаданих контрактів серіалізації.

Основний тип `DataContract`.

## Коли використовувати

Перевіряйте тип `DataContract`, коли досліджуєте реалізацію серіалізації або сумісність збірки з внутрішнім представленням контрактів.

## Підключення в рушії

- Явна директива `using System.Runtime.Serialization.DataContracts;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.DataContractSerialization.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.DataContractSerialization.dll`

## Мінімальний приклад · .cs

```csharp
using System.Runtime.Serialization.DataContracts;

System.Console.WriteLine(typeof(DataContract).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.Serialization.DataContracts;
using System;

Console.WriteLine(typeof(DataContract).FullName);
```

## Дивіться також

- [Microsoft Learn · System.Runtime.Serialization.DataContracts](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.datacontracts?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
