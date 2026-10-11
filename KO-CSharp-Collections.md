[Українська](CSharp-Collections) · [Русский](RU-CSharp-Collections) · [English](EN-CSharp-Collections) · [Deutsch](DE-CSharp-Collections) · [Français](FR-CSharp-Collections) · [Italiano](IT-CSharp-Collections) · [Español](ES-CSharp-Collections) · [繁體中文](ZH-TW-CSharp-Collections) · [日本語](JA-CSharp-Collections) · [한국어](KO-CSharp-Collections)

# 목록, 사전, HashSet, 대기열 및 스택

[설명서 C#](KO-CSharp-Language-Manual) · [예시 UO](KO-Runtime-API-Alphabetical-Index)

컬렉션은 작업에 의해 선택됩니다: `List<T>`는 순서가 지정된 변경 가능한 목록을 저장합니다. `Dictionary<TKey,TValue>` - 키별 값, `HashSet<T>` - 고유 값, `Queue<T>` - 순서 FIFO, `Stack<T>` - LIFO. 일반 매개변수는 요소 유형을 지정합니다.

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

적절한 알고리즘 없이 `foreach` 동안 일반 컬렉션을 수정하지 마세요. 스레드의 동시 작업을 위해 별도의 동시 컬렉션이 있습니다. 게임 작업을 자체적으로 스레드로부터 안전하게 만들지는 않습니다.

공식 문서: [목록, 사전, HashSet, 큐 및 스택 - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/collections).
