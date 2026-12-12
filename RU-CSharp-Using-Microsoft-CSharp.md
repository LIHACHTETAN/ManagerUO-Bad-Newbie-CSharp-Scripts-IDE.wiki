[Українська](CSharp-Using-Microsoft-CSharp) · [Русский](RU-CSharp-Using-Microsoft-CSharp) · [English](EN-CSharp-Using-Microsoft-CSharp) · [Deutsch](DE-CSharp-Using-Microsoft-CSharp) · [Français](FR-CSharp-Using-Microsoft-CSharp) · [Italiano](IT-CSharp-Using-Microsoft-CSharp) · [Español](ES-CSharp-Using-Microsoft-CSharp) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-CSharp) · [日本語](JA-CSharp-Using-Microsoft-CSharp) · [한국어](KO-CSharp-Using-Microsoft-CSharp)

# `using Microsoft.CSharp;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Провайдер C# для традиционных генераторов на CodeDOM.

Основной тип `CSharpCodeProvider`.

## Когда использовать

Подключите System.CodeDom при сопровождении генерации исходников через CodeDOM. Чтение FileExtension не запускает компилятор.

## Подключение в движке

- Требуется дополнительная ссылка на сборку `using Microsoft.CSharp;`
- Сборки `System.CodeDom.dll`
- Сборка перенаправляет типы в другую DLL `System.CodeDom.dll`

## Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using Microsoft.CSharp;

System.Console.WriteLine(typeof(CSharpCodeProvider).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using Microsoft.CSharp;

using var provider = new CSharpCodeProvider();
Console.WriteLine(provider.FileExtension);
```

## См. также

- [Microsoft Learn · Microsoft.CSharp](https://learn.microsoft.com/dotnet/api/microsoft.csharp?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.csharp?view=dotnet-plat-ext-10.0`
