[Українська](CSharp-Using-System-Runtime-Versioning) · [Русский](RU-CSharp-Using-System-Runtime-Versioning) · [English](EN-CSharp-Using-System-Runtime-Versioning) · [Deutsch](DE-CSharp-Using-System-Runtime-Versioning) · [Français](FR-CSharp-Using-System-Runtime-Versioning) · [Italiano](IT-CSharp-Using-System-Runtime-Versioning) · [Español](ES-CSharp-Using-System-Runtime-Versioning) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Versioning) · [日本語](JA-CSharp-Using-System-Runtime-Versioning) · [한국어](KO-CSharp-Using-System-Runtime-Versioning)

# `using System.Runtime.Versioning;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Атрибуты целевой платформы и требований совместимости.

Основной тип `TargetFrameworkAttribute`.

## Когда использовать

Разбирайте строку через `FrameworkName`, когда инструменту нужно определить целевой фреймворк и версию из метаданных сборки.

## Подключение в движке

- Явная директива `using System.Runtime.Versioning;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Короткий пример · .cs

```csharp
using System.Runtime.Versioning;

System.Console.WriteLine(typeof(TargetFrameworkAttribute).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.Versioning;
using System;

var framework = new FrameworkName(".NETCoreApp,Version=v10.0");
Console.WriteLine(framework.Version.Major);
```

## См. также

- [Microsoft Learn · System.Runtime.Versioning](https://learn.microsoft.com/dotnet/api/system.runtime.versioning?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
