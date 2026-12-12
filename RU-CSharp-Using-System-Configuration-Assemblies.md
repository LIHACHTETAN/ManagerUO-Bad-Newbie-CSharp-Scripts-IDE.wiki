[Українська](CSharp-Using-System-Configuration-Assemblies) · [Русский](RU-CSharp-Using-System-Configuration-Assemblies) · [English](EN-CSharp-Using-System-Configuration-Assemblies) · [Deutsch](DE-CSharp-Using-System-Configuration-Assemblies) · [Français](FR-CSharp-Using-System-Configuration-Assemblies) · [Italiano](IT-CSharp-Using-System-Configuration-Assemblies) · [Español](ES-CSharp-Using-System-Configuration-Assemblies) · [繁體中文](ZH-TW-CSharp-Using-System-Configuration-Assemblies) · [日本語](JA-CSharp-Using-System-Configuration-Assemblies) · [한국어](KO-CSharp-Using-System-Configuration-Assemblies)

# `using System.Configuration.Assemblies;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Идентификаторы алгоритмов хэша и совместимости сборок.

Основной тип `AssemblyHashAlgorithm`.

## Когда использовать

Разбор старых метаданных сборок при проверке архивного пакета.

## Подключение в движке

- Явная директива `using System.Configuration.Assemblies;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Короткий пример · .cs

```csharp
using System.Configuration.Assemblies;

System.Console.WriteLine(typeof(AssemblyHashAlgorithm).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Configuration.Assemblies;

Console.WriteLine(string.Join(", ", Enum.GetNames<AssemblyHashAlgorithm>()));
```

## См. также

- [Microsoft Learn · System.Configuration.Assemblies](https://learn.microsoft.com/dotnet/api/system.configuration.assemblies?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.assemblies?view=net-10.0`
