[Українська](CSharp-Using-System-Runtime-InteropServices-ComTypes) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [English](EN-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-ComTypes)

# `using System.Runtime.InteropServices.ComTypes;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

COM-интерфейсы и структуры для взаимодействия с Windows.

Основной тип `STATSTG`.

## Когда использовать

Когда компонент Windows возвращает `IStream.Stat`, читайте размер его потока из `STATSTG.cbSize`.

## Подключение в движке

- Явная директива `using System.Runtime.InteropServices.ComTypes;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`

## Короткий пример · .cs

```csharp
using System.Runtime.InteropServices.ComTypes;

System.Console.WriteLine(typeof(STATSTG).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.InteropServices.ComTypes;
using System;

var storage = new STATSTG { cbSize = 128 };
Console.WriteLine(storage.cbSize);
```

## См. также

- [Microsoft Learn · System.Runtime.InteropServices.ComTypes](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.comtypes?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
