[Українська](CSharp-Operators) · [Русский](RU-CSharp-Operators) · [English](EN-CSharp-Operators) · [Deutsch](DE-CSharp-Operators) · [Français](FR-CSharp-Operators) · [Italiano](IT-CSharp-Operators) · [Español](ES-CSharp-Operators) · [繁體中文](ZH-TW-CSharp-Operators) · [日本語](JA-CSharp-Operators) · [한국어](KO-CSharp-Operators)

# Операторы и порядок вычисления

[Руководство C#](RU-CSharp-Language-Manual) · [Примеры UO](RU-Runtime-API-Alphabetical-Index)

| Группа | Операторы |
| --- | --- |
| Арифметика | `+ - * / % ++ --` |
| Сравнение | `== != < > <= >=` |
| Логика | `! && ||` |
| Биты | `~ & | ^ << >> >>>` |
| Присваивание | `= += -= *= /= %= &= |= ^= <<= >>= >>>= ??=` |
| Условия и null | `?: ?? ?. ?[]` |
| Типы и объекты | `is as typeof sizeof new default` |
| Доступ и диапазоны | `. [] ^ ..` |

Целочисленное деление отбрасывает дробную часть. `&&` и `||` вычисляют второй операнд только при необходимости. Скобки делают порядок выражения явным. `&` и `|` могут применяться также к `bool`, вычисляя оба операнда.




<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(2 + 3 * 4);
System.Console.WriteLine((2 + 3) * 4);
```

Результат:

```text
14
20
```

<!-- SIMPLE-CSharp-END -->

```csharp
int hp = 50;
int maximum = 100;
bool shouldWait = maximum > 0 && hp * 100 / maximum < 60;
string state = shouldWait ? "low" : "ready";
UO.Print(state);
```

```csharp
int flags = 0b0010;
flags |= 0b0100;
bool hasFlag = (flags & 0b0100) != 0;
UO.Print($"Mask={flags}, enabled={hasFlag}");
```

Официальная документация: [Операторы и порядок вычисления — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/).

