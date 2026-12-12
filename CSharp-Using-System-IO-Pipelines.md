[Українська](CSharp-Using-System-IO-Pipelines) · [Русский](RU-CSharp-Using-System-IO-Pipelines) · [English](EN-CSharp-Using-System-IO-Pipelines) · [Deutsch](DE-CSharp-Using-System-IO-Pipelines) · [Français](FR-CSharp-Using-System-IO-Pipelines) · [Italiano](IT-CSharp-Using-System-IO-Pipelines) · [Español](ES-CSharp-Using-System-IO-Pipelines) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Pipelines) · [日本語](JA-CSharp-Using-System-IO-Pipelines) · [한국어](KO-CSharp-Using-System-IO-Pipelines)

# `using System.IO.Pipelines;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Буферизована передача байтів між виробником і споживачем.

Основний тип `Pipe`.

## Коли використовувати

Використовуйте `Pipe`, коли один компонент подає порції байтів, а інший обробляє їх поступово. Після читання позначайте вже спожиту ділянку через `AdvanceTo`.

## Підключення в рушії

- Явна директива `using System.IO.Pipelines;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.IO.Pipelines.dll`

## Мінімальний приклад · .cs

```csharp
using System.IO.Pipelines;

System.Console.WriteLine(typeof(Pipe).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.IO.Pipelines;
using System;

var pipe = new Pipe();
await pipe.Writer.WriteAsync(new byte[] { 1, 2 });
pipe.Writer.Complete();
var result = await pipe.Reader.ReadAsync();
Console.WriteLine(result.Buffer.Length);
pipe.Reader.AdvanceTo(result.Buffer.End);
pipe.Reader.Complete();
```

## Дивіться також

- [Microsoft Learn · System.IO.Pipelines](https://learn.microsoft.com/dotnet/api/system.io.pipelines?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
