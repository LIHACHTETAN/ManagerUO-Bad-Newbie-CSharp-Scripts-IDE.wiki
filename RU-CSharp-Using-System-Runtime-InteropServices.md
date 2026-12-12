[Українська](CSharp-Using-System-Runtime-InteropServices) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices) · [English](EN-CSharp-Using-System-Runtime-InteropServices) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices) · [Français](FR-CSharp-Using-System-Runtime-InteropServices) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices) · [Español](ES-CSharp-Using-System-Runtime-InteropServices) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices)

# `using System.Runtime.InteropServices;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Сведения о платформе и взаимодействие с нативным кодом.

Основной тип `RuntimeInformation`.

## Когда использовать

Проверяйте `RuntimeInformation.ProcessArchitecture`, когда приложение должно выбрать сборку нативной библиотеки для архитектуры текущего процесса.

## Подключение в движке

- Явная директива `using System.Runtime.InteropServices;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Collections.Immutable.dll`, `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Text.Json.dll`
- Сборка перенаправляет типы в другую DLL `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`

## Короткий пример · .cs

```csharp
using System.Runtime.InteropServices;

System.Console.WriteLine(typeof(RuntimeInformation).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.InteropServices;
using System;

Console.WriteLine(RuntimeInformation.ProcessArchitecture);
```

## См. также

- [Microsoft Learn · System.Runtime.InteropServices](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
