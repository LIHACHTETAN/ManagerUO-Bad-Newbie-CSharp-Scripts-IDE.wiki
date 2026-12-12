[Українська](CSharp-Using-System-Runtime-CompilerServices) · [Русский](RU-CSharp-Using-System-Runtime-CompilerServices) · [English](EN-CSharp-Using-System-Runtime-CompilerServices) · [Deutsch](DE-CSharp-Using-System-Runtime-CompilerServices) · [Français](FR-CSharp-Using-System-Runtime-CompilerServices) · [Italiano](IT-CSharp-Using-System-Runtime-CompilerServices) · [Español](ES-CSharp-Using-System-Runtime-CompilerServices) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-CompilerServices) · [日本語](JA-CSharp-Using-System-Runtime-CompilerServices) · [한국어](KO-CSharp-Using-System-Runtime-CompilerServices)

# `using System.Runtime.CompilerServices;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Атрибуты и вспомогательные типы компилятора и CLR.

Основной тип `CallerMemberNameAttribute`.

## Когда использовать

Пометьте необязательный параметр `[CallerMemberName]`, когда вспомогательный метод журнала должен получать имя вызывающего метода автоматически.

## Подключение в движке

- Явная директива `using System.Runtime.CompilerServices;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Linq.Expressions.dll`, `System.Private.CoreLib.dll`, `System.Runtime.CompilerServices.VisualC.dll`, `System.Runtime.InteropServices.dll`
- Сборка перенаправляет типы в другую DLL `System.Diagnostics.Contracts.dll`, `System.Linq.Expressions.dll`, `System.Private.CoreLib.dll`, `System.Runtime.CompilerServices.VisualC.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`

## Короткий пример · .cs

```csharp
using System.Runtime.CompilerServices;

System.Console.WriteLine(typeof(CallerMemberNameAttribute).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.CompilerServices;
using System;

void ShowCaller([CallerMemberName] string caller = "") => Console.WriteLine(caller);
void Update() => ShowCaller();
Update();
```

## См. также

- [Microsoft Learn · System.Runtime.CompilerServices](https://learn.microsoft.com/dotnet/api/system.runtime.compilerservices?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
