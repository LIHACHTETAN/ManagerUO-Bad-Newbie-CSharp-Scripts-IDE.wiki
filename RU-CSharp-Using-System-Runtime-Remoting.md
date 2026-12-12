[Українська](CSharp-Using-System-Runtime-Remoting) · [Русский](RU-CSharp-Using-System-Runtime-Remoting) · [English](EN-CSharp-Using-System-Runtime-Remoting) · [Deutsch](DE-CSharp-Using-System-Runtime-Remoting) · [Français](FR-CSharp-Using-System-Runtime-Remoting) · [Italiano](IT-CSharp-Using-System-Runtime-Remoting) · [Español](ES-CSharp-Using-System-Runtime-Remoting) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Remoting) · [日本語](JA-CSharp-Using-System-Runtime-Remoting) · [한국어](KO-CSharp-Using-System-Runtime-Remoting)

# `using System.Runtime.Remoting;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Совместимые типы старого .NET Remoting, включая ObjectHandle.

Основной тип `ObjectHandle`.

## Когда использовать

Вызывайте `ObjectHandle.Unwrap` в коде совместимости, где старый интерфейс активации всё ещё возвращает обёрнутое значение.

## Подключение в движке

- Явная директива `using System.Runtime.Remoting;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`

## Короткий пример · .cs

```csharp
using System.Runtime.Remoting;

System.Console.WriteLine(typeof(ObjectHandle).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.Remoting;
using System;

var handle = new ObjectHandle("hello");
Console.WriteLine(handle.Unwrap());
```

## См. также

- [Microsoft Learn · System.Runtime.Remoting](https://learn.microsoft.com/dotnet/api/system.runtime.remoting?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
