[Українська](CSharp-Arrays) · [Русский](RU-CSharp-Arrays) · [English](EN-CSharp-Arrays) · [Deutsch](DE-CSharp-Arrays) · [Français](FR-CSharp-Arrays) · [Italiano](IT-CSharp-Arrays) · [Español](ES-CSharp-Arrays) · [繁體中文](ZH-TW-CSharp-Arrays) · [日本語](JA-CSharp-Arrays) · [한국어](KO-CSharp-Arrays)

# Масиви, індекси та діапазони

[Посібник C#](CSharp-Language-Manual) · [Приклади UO](Runtime-API-Alphabetical-Index)

Масив фіксує довжину при створенні та зберігає елементи одного типу. Індекс починається із нуля. `Length` повертає кількість елементів. Зубчастий масив містить інші масиви; багатовимірний використовує кілька індексів.




<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int[] counts = [2, 3, 4];
System.Console.WriteLine(counts[0]);
System.Console.WriteLine(counts[^1]);
```

Результат:

```text
2
4
```

<!-- SIMPLE-CSharp-END -->

```csharp
int[] values = [10, 20, 30, 40];
int last = values[^1];
int[] middle = values[1..3];
UO.Print($"Last={last}, middle={string.Join(",", middle)}");
```

```csharp
int[,] grid = new int[2, 3];
grid[1, 2] = 7;
int[][] groups = [[1, 2], [3]];
UO.Print($"Grid={grid[1, 2]}, group={groups[0].Length}");
```

`^1` позначає останній елемент, діапазон `start..end` не включає `end`. Для масивів з невідомим вмістом спочатку перевіряйте довжину, а потім звертайтеся до елемента. Створення діапазону масиву формує новий масив.

Офіційна документація: [Масиви, індекси та діапазони – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/arrays).

