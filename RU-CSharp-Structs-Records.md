[Українська](CSharp-Structs-Records) · [Русский](RU-CSharp-Structs-Records) · [English](EN-CSharp-Structs-Records) · [Deutsch](DE-CSharp-Structs-Records) · [Français](FR-CSharp-Structs-Records) · [Italiano](IT-CSharp-Structs-Records) · [Español](ES-CSharp-Structs-Records) · [繁體中文](ZH-TW-CSharp-Structs-Records) · [日本語](JA-CSharp-Structs-Records) · [한국어](KO-CSharp-Structs-Records)

# Структуры, записи, кортежи и сравнение

[Руководство C#](RU-CSharp-Language-Manual) · [Примеры UO](RU-Runtime-API-Alphabetical-Index)

`struct` — тип значения; `class` — ссылочный тип. `record` задаёт тип с удобной семантикой равенства по данным; возможны `record class` и `record struct`. `with` создаёт копию записи с изменёнными членами, сохраняя исходный объект.




<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var original = new Item("ore", 1);
var copy = original with { Count = 3 };
System.Console.WriteLine($"{original.Count}:{copy.Count}");
record Item(string Name, int Count);
```

Результат:

```text
1:3
```

<!-- SIMPLE-CSharp-END -->

```csharp
record Position(int X, int Y);
var first = new Position(10, 20);
var second = first with { X = 11 };
UO.Print($"First={first}, second={second}");
```

```csharp
readonly record struct Point(int X, int Y);
var point = new Point(10, 20);
(int X, int Y) coordinates = (point.X, point.Y);
var (x, y) = coordinates;
UO.Print($"{x}, {y}");
```

Кортеж группирует несколько значений без отдельного объявления класса. Имена его элементов улучшают чтение, но не создают независимый новый тип. Для собственных типов различайте ссылочное равенство, `Equals` и перегруженный оператор `==`.

Официальная документация: [Структуры, записи, кортежи и сравнение — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record).

