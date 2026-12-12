[Українська](CSharp-Using-System-Configuration-Assemblies) · [Русский](RU-CSharp-Using-System-Configuration-Assemblies) · [English](EN-CSharp-Using-System-Configuration-Assemblies) · [Deutsch](DE-CSharp-Using-System-Configuration-Assemblies) · [Français](FR-CSharp-Using-System-Configuration-Assemblies) · [Italiano](IT-CSharp-Using-System-Configuration-Assemblies) · [Español](ES-CSharp-Using-System-Configuration-Assemblies) · [繁體中文](ZH-TW-CSharp-Using-System-Configuration-Assemblies) · [日本語](JA-CSharp-Using-System-Configuration-Assemblies) · [한국어](KO-CSharp-Using-System-Configuration-Assemblies)

# `using System.Configuration.Assemblies;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Ідентифікатори алгоритмів хешу й сумісності збірок.

Основний тип `AssemblyHashAlgorithm`.

## Коли використовувати

Розбір старих метаданих збірок під час перевірки архівного пакета.

## Підключення в рушії

- Явна директива `using System.Configuration.Assemblies;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Мінімальний приклад · .cs

```csharp
using System.Configuration.Assemblies;

System.Console.WriteLine(typeof(AssemblyHashAlgorithm).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Configuration.Assemblies;

Console.WriteLine(string.Join(", ", Enum.GetNames<AssemblyHashAlgorithm>()));
```

## Дивіться також

- [Microsoft Learn · System.Configuration.Assemblies](https://learn.microsoft.com/dotnet/api/system.configuration.assemblies?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.assemblies?view=net-10.0`
