[Українська](CSharp-Collections) · [Русский](RU-CSharp-Collections) · [English](EN-CSharp-Collections) · [Deutsch](DE-CSharp-Collections) · [Français](FR-CSharp-Collections) · [Italiano](IT-CSharp-Collections) · [Español](ES-CSharp-Collections) · [繁體中文](ZH-TW-CSharp-Collections) · [日本語](JA-CSharp-Collections) · [한국어](KO-CSharp-Collections)

# Liste, Wörterbuch, HashSet, Warteschlangen und Stapel

[Handbuch C#](DE-CSharp-Language-Manual) · [Beispiele UO](DE-Runtime-API-Alphabetical-Index)

Sammlungen werden durch Operationen ausgewählt: `List<T>` speichert eine geordnete veränderbare Liste, `Dictionary<TKey,TValue>` – Werte nach Schlüssel, `HashSet<T>` – eindeutige Werte, `Queue<T>` – Reihenfolge FIFO, `Stack<T>` – LIFO. Der generische Parameter gibt den Elementtyp an.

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

Ändern Sie eine reguläre Sammlung während ihres `foreach` nicht ohne einen geeigneten Algorithmus. Für den gleichzeitigen Betrieb von Threads gibt es separate gleichzeitige Sammlungen. Sie allein machen den Spielbetrieb nicht threadsicher.

Offizielle Dokumentation: [Liste, Wörterbuch, HashSet, Warteschlangen und Stapel – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/collections).
