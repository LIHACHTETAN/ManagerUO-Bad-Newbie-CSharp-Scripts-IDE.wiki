[Українська](CSharp-Using-System-Threading-Tasks) · [Русский](RU-CSharp-Using-System-Threading-Tasks) · [English](EN-CSharp-Using-System-Threading-Tasks) · [Deutsch](DE-CSharp-Using-System-Threading-Tasks) · [Français](FR-CSharp-Using-System-Threading-Tasks) · [Italiano](IT-CSharp-Using-System-Threading-Tasks) · [Español](ES-CSharp-Using-System-Threading-Tasks) · [繁體中文](ZH-TW-CSharp-Using-System-Threading-Tasks) · [日本語](JA-CSharp-Using-System-Threading-Tasks) · [한국어](KO-CSharp-Using-System-Threading-Tasks)

# `using System.Threading.Tasks;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Асинхронні операції, спільне очікування й скасування.

Основний тип `Task`.

## Коли використовувати

Використовуйте `Task.WhenAll`, коли кілька незалежних асинхронних операцій уже запущено і наступний крок потребує всіх результатів.

## Підключення в рушії

- Автоматично імпортується в .csx `using System.Threading.Tasks;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`, `System.Threading.Tasks.Parallel.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Threading.Tasks.Parallel.dll`

## Мінімальний приклад · .cs

```csharp
using System.Threading.Tasks;

System.Console.WriteLine(typeof(Task).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Threading.Tasks;
using System;
using System.Linq;

int[] data = await Task.WhenAll(Task.FromResult(2), Task.FromResult(3));
Console.WriteLine(data.Sum());
```

## Дивіться також

- [Microsoft Learn · System.Threading.Tasks](https://learn.microsoft.com/dotnet/api/system.threading.tasks?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
