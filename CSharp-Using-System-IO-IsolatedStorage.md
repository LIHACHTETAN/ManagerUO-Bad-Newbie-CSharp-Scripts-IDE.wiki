[Українська](CSharp-Using-System-IO-IsolatedStorage) · [Русский](RU-CSharp-Using-System-IO-IsolatedStorage) · [English](EN-CSharp-Using-System-IO-IsolatedStorage) · [Deutsch](DE-CSharp-Using-System-IO-IsolatedStorage) · [Français](FR-CSharp-Using-System-IO-IsolatedStorage) · [Italiano](IT-CSharp-Using-System-IO-IsolatedStorage) · [Español](ES-CSharp-Using-System-IO-IsolatedStorage) · [繁體中文](ZH-TW-CSharp-Using-System-IO-IsolatedStorage) · [日本語](JA-CSharp-Using-System-IO-IsolatedStorage) · [한국어](KO-CSharp-Using-System-IO-IsolatedStorage)

# `using System.IO.IsolatedStorage;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Сховище файлів з областю ізоляції застосунку.

Основний тип `IsolatedStorageFile`.

## Коли використовувати

У коді сумісності налаштуйте `IsolatedStorageScope`, коли потрібно окреме файлове сховище для кожного користувача або збірки.

## Підключення в рушії

- Явна директива `using System.IO.IsolatedStorage;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.IO.IsolatedStorage.dll`
- Збірка перенаправляє типи до іншої DLL `System.IO.IsolatedStorage.dll`

## Мінімальний приклад · .cs

```csharp
using System.IO.IsolatedStorage;

System.Console.WriteLine(typeof(IsolatedStorageFile).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.IO.IsolatedStorage;
using System;

var scope = IsolatedStorageScope.User | IsolatedStorageScope.Assembly;
Console.WriteLine(scope.HasFlag(IsolatedStorageScope.User));
```

## Дивіться також

- [Microsoft Learn · System.IO.IsolatedStorage](https://learn.microsoft.com/dotnet/api/system.io.isolatedstorage?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
