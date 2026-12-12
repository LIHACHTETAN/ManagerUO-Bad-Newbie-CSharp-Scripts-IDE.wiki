[Українська](CSharp-Using-System-Threading-Tasks-Dataflow) · [Русский](RU-CSharp-Using-System-Threading-Tasks-Dataflow) · [English](EN-CSharp-Using-System-Threading-Tasks-Dataflow) · [Deutsch](DE-CSharp-Using-System-Threading-Tasks-Dataflow) · [Français](FR-CSharp-Using-System-Threading-Tasks-Dataflow) · [Italiano](IT-CSharp-Using-System-Threading-Tasks-Dataflow) · [Español](ES-CSharp-Using-System-Threading-Tasks-Dataflow) · [繁體中文](ZH-TW-CSharp-Using-System-Threading-Tasks-Dataflow) · [日本語](JA-CSharp-Using-System-Threading-Tasks-Dataflow) · [한국어](KO-CSharp-Using-System-Threading-Tasks-Dataflow)

# `using System.Threading.Tasks.Dataflow;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Конвейеры обработки из асинхронных блоков.

Основной тип `BufferBlock<int>`.

## Когда использовать

Добавляйте `BufferBlock<T>` между этапами конвейера, когда каждый этап работает асинхронно, а промежуточные сообщения нужно хранить до получения.

## Подключение в движке

- Явная директива `using System.Threading.Tasks.Dataflow;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Threading.Tasks.Dataflow.dll`

## Короткий пример · .cs

```csharp
using System.Threading.Tasks.Dataflow;

System.Console.WriteLine(typeof(BufferBlock<int>).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Threading.Tasks.Dataflow;
using System;

var buffer = new BufferBlock<int>();
buffer.Post(42);
Console.WriteLine(await buffer.ReceiveAsync());
buffer.Complete();
```

## См. также

- [Microsoft Learn · System.Threading.Tasks.Dataflow](https://learn.microsoft.com/dotnet/api/system.threading.tasks.dataflow?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
