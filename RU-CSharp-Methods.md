[Українська](CSharp-Methods) · [Русский](RU-CSharp-Methods) · [English](EN-CSharp-Methods) · [Deutsch](DE-CSharp-Methods) · [Français](FR-CSharp-Methods) · [Italiano](IT-CSharp-Methods) · [Español](ES-CSharp-Methods) · [繁體中文](ZH-TW-CSharp-Methods) · [日本語](JA-CSharp-Methods) · [한국어](KO-CSharp-Methods)

# Методы, параметры и локальные функции

[Руководство C#](RU-CSharp-Language-Manual) · [Примеры UO](RU-Runtime-API-Alphabetical-Index)

Метод объявляет тип результата, имя и параметры. `void` означает отсутствие результата; другие методы возвращают значение через `return`. Перегрузки различаются параметрами. Именованные и необязательные параметры относятся к объявлению конкретного метода.




<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int Double(int value) => value * 2;
System.Console.WriteLine(Double(4));
```

Результат:

```text
8
```

<!-- SIMPLE-CSharp-END -->

```csharp
string MakeMessage(string name, int count = 1)
{
    return $"{name}: {count}";
}
UO.Print(MakeMessage(name: "Items", count: 3));
UO.Print(MakeMessage("Attempt"));
```

```csharp
int Total(params int[] numbers) => numbers.Sum();
int value = Total(2, 3, 4);
UO.Print(value.ToString());
```

Обычные параметры передают значение переменной; для ссылки на объект копируется сама ссылка. `ref` позволяет читать и менять переменную вызывающего кода, `out` требует присвоить выходное значение, `in` передаёт аргумент по readonly-ссылке. Возвращение результата, вызов метода и его объявление — разные действия.

```csharp
void Increment(ref int number) => number++;
int current = 1;
Increment(ref current);
bool parsed = int.TryParse("42", out int result);
UO.Print($"Current={current}, parsed={parsed}, result={result}");
```

Официальная документация: [Методы, параметры и локальные функции — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/methods).

