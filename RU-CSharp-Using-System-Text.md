[Українська](CSharp-Using-System-Text) · [Русский](RU-CSharp-Using-System-Text) · [English](EN-CSharp-Using-System-Text) · [Deutsch](DE-CSharp-Using-System-Text) · [Français](FR-CSharp-Using-System-Text) · [Italiano](IT-CSharp-Using-System-Text) · [Español](ES-CSharp-Using-System-Text) · [繁體中文](ZH-TW-CSharp-Using-System-Text) · [日本語](JA-CSharp-Using-System-Text) · [한국어](KO-CSharp-Using-System-Text)

# `using System.Text;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Сборка и кодирование текста, работа со скалярами Unicode.

Основной тип `StringBuilder`.

## Когда использовать

Выбирайте `StringBuilder`, когда отчёт или журнал собирается последовательными добавлениями, а итоговая строка нужна после завершения цикла.

## Подключение в движке

- Явная директива `using System.Text;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Text.Encoding.CodePages.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Text.Encoding.Extensions.dll`

## Короткий пример · .cs

```csharp
using System.Text;

System.Console.WriteLine(typeof(StringBuilder).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Text;
using System;

var text = new StringBuilder();
text.Append("Count = ").Append(3);
Console.WriteLine(text.ToString());
```

## См. также

- [Microsoft Learn · System.Text](https://learn.microsoft.com/dotnet/api/system.text?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
