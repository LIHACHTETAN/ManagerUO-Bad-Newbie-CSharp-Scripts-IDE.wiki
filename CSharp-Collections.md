[Українська](CSharp-Collections) · [Русский](RU-CSharp-Collections) · [English](EN-CSharp-Collections) · [Deutsch](DE-CSharp-Collections) · [Français](FR-CSharp-Collections) · [Italiano](IT-CSharp-Collections) · [Español](ES-CSharp-Collections) · [繁體中文](ZH-TW-CSharp-Collections) · [日本語](JA-CSharp-Collections) · [한국어](KO-CSharp-Collections)

# List, Dictionary, HashSet, черги та стеки

[Посібник C#](CSharp-Language-Manual) · [Приклади UO](Runtime-API-Alphabetical-Index)

Колекції обирають за операціями: `List<T>` зберігає впорядкований список, що змінюється, `Dictionary<TKey,TValue>` - Значення по ключу, `HashSet<T>` - Унікальні значення, `Queue<T>` — порядок FIFO, `Stack<T>` — LIFO. Generic-параметр визначає тип елемента.




<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var counts = new System.Collections.Generic.List<int> { 2, 3 };
counts.Add(4);
System.Console.WriteLine(counts.Count);
```

Результат:

```text
3
```

<!-- SIMPLE-CSharp-END -->

```csharp
var visited = new HashSet<string>(StringComparer.OrdinalIgnoreCase);
visited.Add("backpack");
visited.Add("BACKPACK");
UO.Print($"Unique names: {visited.Count}");
```

```csharp
var delays = new Dictionary<string, int>
{
    ["short"] = 100,
    ["long"] = 500
};
if (delays.TryGetValue("short", out int delay))
{
    await WaitAsync(delay);
}
var queue = new Queue<string>();
queue.Enqueue("first");
queue.Enqueue("second");
UO.Print(queue.Dequeue());
```

Не змінюйте звичайну колекцію під час її `foreach` без відповідного алгоритму. Для одночасної роботи потоків є окремі concurrent-колекції; вони не перетворюють ігрові операції на потокобезпечні власними силами.

Офіційна документація: [List, Dictionary, HashSet, черги та стеки - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/collections).

