[Українська](CSharp-Types) · [Русский](RU-CSharp-Types) · [English](EN-CSharp-Types) · [Deutsch](DE-CSharp-Types) · [Français](FR-CSharp-Types) · [Italiano](IT-CSharp-Types) · [Español](ES-CSharp-Types) · [繁體中文](ZH-TW-CSharp-Types) · [日本語](JA-CSharp-Types) · [한국어](KO-CSharp-Types)

# Все встроенные типы

[Руководство C#](RU-CSharp-Language-Manual) · [Примеры UO](RU-Runtime-API-Alphabetical-Index)

| Тип | Назначение |
| --- | --- |
| `bool` | Логическое значение |
| `byte`, `sbyte`, `short`, `ushort` | Небольшие целые числа |
| `int`, `uint`, `long`, `ulong` | Целые числа со знаком и без него |
| `nint`, `nuint` | Целые размером с указатель процесса |
| `float`, `double` | Числа с плавающей точкой |
| `decimal` | Десятичные вычисления |
| `char` | Кодовая единица UTF-16 |
| `string` | Неизменяемый текст |
| `object` | Общий базовый тип |
| `dynamic` | Связывание операций во время выполнения |

Типы значений включают числа, `bool`, `char`, структуры и перечисления. Классы, массивы, строки, интерфейсы и делегаты относятся к ссылочным типам. Присваивание структуры копирует её значение; присваивание ссылки может оставить две переменные с одним объектом.




<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 3;
string name = "Ore";
bool ready = true;
System.Console.WriteLine($"{name}:{count}:{ready}");
```

Результат:

```text
Ore:3:True
```

<!-- SIMPLE-CSharp-END -->

```csharp
int hp = 50;
double fraction = hp / 100.0;
decimal price = 12.50m;
string text = $"HP={hp}, fraction={fraction:F2}, price={price}";
UO.Print(text);
```

`var` выводит тип из начального выражения; это не отдельный динамический тип. `void` означает отсутствие возвращаемого значения метода. `default(T)` создаёт значение по умолчанию для `T`.

```csharp
var count = 3;
object boxed = count;
int restored = (int)boxed;
UO.Print(restored.ToString());
```

Официальная документация: [Все встроенные типы — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/built-in-types).

