[Українська](CSharp-Using-System-ServiceProcess) · [Русский](RU-CSharp-Using-System-ServiceProcess) · [English](EN-CSharp-Using-System-ServiceProcess) · [Deutsch](DE-CSharp-Using-System-ServiceProcess) · [Français](FR-CSharp-Using-System-ServiceProcess) · [Italiano](IT-CSharp-Using-System-ServiceProcess) · [Español](ES-CSharp-Using-System-ServiceProcess) · [繁體中文](ZH-TW-CSharp-Using-System-ServiceProcess) · [日本語](JA-CSharp-Using-System-ServiceProcess) · [한국어](KO-CSharp-Using-System-ServiceProcess)

# `using System.ServiceProcess;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Сведения о службах Windows и управление ими.

Основной тип `ServiceController`.

## Когда использовать

Используйте `ServiceController` в Windows, когда административному инструменту нужно найти конкретную службу по её системному имени.

## Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.ServiceProcess;`
- Сборки `System.ServiceProcess.ServiceController.dll`
- Сборка перенаправляет типы в другую DLL `System.Security.Permissions.dll`, `System.ServiceProcess.ServiceController.dll`

## Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.ServiceProcess;

System.Console.WriteLine(typeof(ServiceController).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.ServiceProcess;
using System;

using var service = new ServiceController("ExampleService");
Console.WriteLine(service.ServiceName);
```

## См. также

- [Microsoft Learn · System.ServiceProcess](https://learn.microsoft.com/dotnet/api/system.serviceprocess?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
