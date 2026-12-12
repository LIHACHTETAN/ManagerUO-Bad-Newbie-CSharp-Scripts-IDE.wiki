[Українська](CSharp-Using-System-Threading-Tasks-Sources) · [Русский](RU-CSharp-Using-System-Threading-Tasks-Sources) · [English](EN-CSharp-Using-System-Threading-Tasks-Sources) · [Deutsch](DE-CSharp-Using-System-Threading-Tasks-Sources) · [Français](FR-CSharp-Using-System-Threading-Tasks-Sources) · [Italiano](IT-CSharp-Using-System-Threading-Tasks-Sources) · [Español](ES-CSharp-Using-System-Threading-Tasks-Sources) · [繁體中文](ZH-TW-CSharp-Using-System-Threading-Tasks-Sources) · [日本語](JA-CSharp-Using-System-Threading-Tasks-Sources) · [한국어](KO-CSharp-Using-System-Threading-Tasks-Sources)

# `using System.Threading.Tasks.Sources;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Низькорівневі джерела результатів ValueTask.

Основний тип `ManualResetValueTaskSourceCore<int>`.

## Коли використовувати

Під час реалізації повторно використовуваного джерела `ValueTask` зберігайте `Version` у токені й викликайте `Reset` після споживання результату.

## Підключення в рушії

- Явна директива `using System.Threading.Tasks.Sources;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Мінімальний приклад · .cs

```csharp
using System.Threading.Tasks.Sources;

System.Console.WriteLine(typeof(ManualResetValueTaskSourceCore<int>).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Threading.Tasks.Sources;
using System;

var source = new ManualResetValueTaskSourceCore<int>();
short token = source.Version;
source.SetResult(42);
Console.WriteLine(source.GetResult(token));
```

## Дивіться також

- [Microsoft Learn · System.Threading.Tasks.Sources](https://learn.microsoft.com/dotnet/api/system.threading.tasks.sources?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
