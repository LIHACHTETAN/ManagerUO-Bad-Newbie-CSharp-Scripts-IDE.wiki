[Українська](CSharp-Using-System-ServiceProcess) · [Русский](RU-CSharp-Using-System-ServiceProcess) · [English](EN-CSharp-Using-System-ServiceProcess) · [Deutsch](DE-CSharp-Using-System-ServiceProcess) · [Français](FR-CSharp-Using-System-ServiceProcess) · [Italiano](IT-CSharp-Using-System-ServiceProcess) · [Español](ES-CSharp-Using-System-ServiceProcess) · [繁體中文](ZH-TW-CSharp-Using-System-ServiceProcess) · [日本語](JA-CSharp-Using-System-ServiceProcess) · [한국어](KO-CSharp-Using-System-ServiceProcess)

# `using System.ServiceProcess;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Відомості про служби Windows та керування ними.

Основний тип `ServiceController`.

## Коли використовувати

Використовуйте `ServiceController` у Windows, коли адміністративний інструмент має знайти конкретну службу за її системним ім’ям.

## Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.ServiceProcess;`
- Збірки `System.ServiceProcess.ServiceController.dll`
- Збірка перенаправляє типи до іншої DLL `System.Security.Permissions.dll`, `System.ServiceProcess.ServiceController.dll`

## Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.ServiceProcess;

System.Console.WriteLine(typeof(ServiceController).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.ServiceProcess;
using System;

using var service = new ServiceController("ExampleService");
Console.WriteLine(service.ServiceName);
```

## Дивіться також

- [Microsoft Learn · System.ServiceProcess](https://learn.microsoft.com/dotnet/api/system.serviceprocess?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
