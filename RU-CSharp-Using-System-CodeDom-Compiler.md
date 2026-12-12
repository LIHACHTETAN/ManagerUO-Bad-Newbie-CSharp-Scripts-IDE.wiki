[Українська](CSharp-Using-System-CodeDom-Compiler) · [Русский](RU-CSharp-Using-System-CodeDom-Compiler) · [English](EN-CSharp-Using-System-CodeDom-Compiler) · [Deutsch](DE-CSharp-Using-System-CodeDom-Compiler) · [Français](FR-CSharp-Using-System-CodeDom-Compiler) · [Italiano](IT-CSharp-Using-System-CodeDom-Compiler) · [Español](ES-CSharp-Using-System-CodeDom-Compiler) · [繁體中文](ZH-TW-CSharp-Using-System-CodeDom-Compiler) · [日本語](JA-CSharp-Using-System-CodeDom-Compiler) · [한국어](KO-CSharp-Using-System-CodeDom-Compiler)

# `using System.CodeDom.Compiler;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Метаданные и типы инфраструктуры для генераторов исходников. GeneratedCodeAttribute есть в ядре среды выполнения.

Основной тип `GeneratedCodeAttribute`.

## Когда использовать

Пометка сгенерированного объявления именем и версией создавшего его инструмента.

## Подключение в движке

- Явная директива `using System.CodeDom.Compiler;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.CodeDom.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Короткий пример · .cs

```csharp
using System.CodeDom.Compiler;

System.Console.WriteLine(typeof(GeneratedCodeAttribute).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.CodeDom.Compiler;

var origin = new GeneratedCodeAttribute("ExampleGenerator", "1.0");
Console.WriteLine(origin.Tool);
```

## См. также

- [Microsoft Learn · System.CodeDom.Compiler](https://learn.microsoft.com/dotnet/api/system.codedom.compiler?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.codedom.compiler?view=net-10.0`
