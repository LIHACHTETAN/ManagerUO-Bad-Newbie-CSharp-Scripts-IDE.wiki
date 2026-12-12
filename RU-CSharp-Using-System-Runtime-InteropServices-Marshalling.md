[Українська](CSharp-Using-System-Runtime-InteropServices-Marshalling) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [English](EN-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-Marshalling)

# `using System.Runtime.InteropServices.Marshalling;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Настройка преобразования данных при переходе в нативный код.

Основной тип `MarshalUsingAttribute`.

## Когда использовать

Используйте `MarshalUsingAttribute`, когда для параметра нативного вызова нужно явно указать способ преобразования, например кодирование строки в UTF-8.

## Подключение в движке

- Явная директива `using System.Runtime.InteropServices.Marshalling;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`

## Короткий пример · .cs

```csharp
using System.Runtime.InteropServices.Marshalling;

System.Console.WriteLine(typeof(MarshalUsingAttribute).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.InteropServices.Marshalling;
using System;

var rule = new MarshalUsingAttribute(typeof(Utf8StringMarshaller));
Console.WriteLine(rule.NativeType?.Name);
```

## См. также

- [Microsoft Learn · System.Runtime.InteropServices.Marshalling](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.marshalling?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
