[Українська](CSharp-Using-System-Threading) · [Русский](RU-CSharp-Using-System-Threading) · [English](EN-CSharp-Using-System-Threading) · [Deutsch](DE-CSharp-Using-System-Threading) · [Français](FR-CSharp-Using-System-Threading) · [Italiano](IT-CSharp-Using-System-Threading) · [Español](ES-CSharp-Using-System-Threading) · [繁體中文](ZH-TW-CSharp-Using-System-Threading) · [日本語](JA-CSharp-Using-System-Threading) · [한국어](KO-CSharp-Using-System-Threading)

# `using System.Threading;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Отмена операций, синхронизация и координация потоков.

Основной тип `CancellationTokenSource`.

## Когда использовать

Передавайте `CancellationTokenSource.Token` в длительную операцию, когда закрытие окна или отмена пользователем должны остановить дальнейшую работу.

## Подключение в движке

- Автоматически импортируется в .csx `using System.Threading;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`, `System.Threading.AccessControl.dll`, `System.Threading.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Threading.Overlapped.dll`, `System.Threading.Thread.dll`, `System.Threading.ThreadPool.dll`, `System.Threading.dll`

## Короткий пример · .cs

```csharp
using System.Threading;

System.Console.WriteLine(typeof(CancellationTokenSource).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Threading;
using System;

using var request = new CancellationTokenSource();
request.Cancel();
Console.WriteLine(request.Token.IsCancellationRequested);
```

## См. также

- [Microsoft Learn · System.Threading](https://learn.microsoft.com/dotnet/api/system.threading?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
