[Українська](CSharp-Using-System-Runtime) · [Русский](RU-CSharp-Using-System-Runtime) · [English](EN-CSharp-Using-System-Runtime) · [Deutsch](DE-CSharp-Using-System-Runtime) · [Français](FR-CSharp-Using-System-Runtime) · [Italiano](IT-CSharp-Using-System-Runtime) · [Español](ES-CSharp-Using-System-Runtime) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime) · [日本語](JA-CSharp-Using-System-Runtime) · [한국어](KO-CSharp-Using-System-Runtime)

# `using System.Runtime;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Характеристики CLR та налаштування збирача сміття.

Основний тип `GCSettings`.

## Коли використовувати

Виводьте `GCSettings.IsServerGC` у діагностиці продуктивності, коли потрібно звірити фактичний режим збирача сміття процесу зі стендом.

## Підключення в рушії

- Явна директива `using System.Runtime;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Мінімальний приклад · .cs

```csharp
using System.Runtime;

System.Console.WriteLine(typeof(GCSettings).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime;
using System;

Console.WriteLine(GCSettings.IsServerGC);
```

## Дивіться також

- [Microsoft Learn · System.Runtime](https://learn.microsoft.com/dotnet/api/system.runtime?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
