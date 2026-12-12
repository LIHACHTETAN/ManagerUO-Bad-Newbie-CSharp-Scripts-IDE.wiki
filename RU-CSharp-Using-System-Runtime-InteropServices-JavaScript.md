[Українська](CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [English](EN-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-JavaScript)

# `using System.Runtime.InteropServices.JavaScript;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Связь .NET и JavaScript в браузере и WebAssembly.

Основной тип `JSImportAttribute`.

## Когда использовать

Добавляйте `JSImport` к подходящему частичному объявлению, когда браузерному приложению .NET нужно вызвать функцию из импортированного JS-модуля.

## Подключение в движке

- Явная директива `using System.Runtime.InteropServices.JavaScript;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Runtime.InteropServices.JavaScript.dll`

## Короткий пример · .cs

```csharp
using System.Runtime.InteropServices.JavaScript;

System.Console.WriteLine(typeof(JSImportAttribute).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.InteropServices.JavaScript;
using System;

Console.WriteLine(typeof(JSImportAttribute).Name);
```

## См. также

- [Microsoft Learn · System.Runtime.InteropServices.JavaScript](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.javascript?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
