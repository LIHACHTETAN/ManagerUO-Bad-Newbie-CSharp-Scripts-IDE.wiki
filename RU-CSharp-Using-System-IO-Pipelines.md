[Українська](CSharp-Using-System-IO-Pipelines) · [Русский](RU-CSharp-Using-System-IO-Pipelines) · [English](EN-CSharp-Using-System-IO-Pipelines) · [Deutsch](DE-CSharp-Using-System-IO-Pipelines) · [Français](FR-CSharp-Using-System-IO-Pipelines) · [Italiano](IT-CSharp-Using-System-IO-Pipelines) · [Español](ES-CSharp-Using-System-IO-Pipelines) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Pipelines) · [日本語](JA-CSharp-Using-System-IO-Pipelines) · [한국어](KO-CSharp-Using-System-IO-Pipelines)

# `using System.IO.Pipelines;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Буферизированная передача байтов между производителем и потребителем.

Основной тип `Pipe`.

## Когда использовать

Используйте `Pipe`, когда один компонент выдаёт порции байтов, а другой разбирает их постепенно. После чтения отмечайте обработанный участок через `AdvanceTo`.

## Подключение в движке

- Явная директива `using System.IO.Pipelines;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.IO.Pipelines.dll`

## Короткий пример · .cs

```csharp
using System.IO.Pipelines;

System.Console.WriteLine(typeof(Pipe).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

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

## См. также

- [Microsoft Learn · System.IO.Pipelines](https://learn.microsoft.com/dotnet/api/system.io.pipelines?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
