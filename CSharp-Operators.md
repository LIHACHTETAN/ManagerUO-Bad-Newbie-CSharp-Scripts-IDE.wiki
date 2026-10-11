[Українська](CSharp-Operators) · [Русский](RU-CSharp-Operators) · [English](EN-CSharp-Operators) · [Deutsch](DE-CSharp-Operators) · [Français](FR-CSharp-Operators) · [Italiano](IT-CSharp-Operators) · [Español](ES-CSharp-Operators) · [繁體中文](ZH-TW-CSharp-Operators) · [日本語](JA-CSharp-Operators) · [한국어](KO-CSharp-Operators)

# Оператори та порядок обчислення

[Посібник C#](CSharp-Language-Manual) · [Приклади UO](Runtime-API-Alphabetical-Index)

| Група | Оператори |
| --- | --- |
| Арифметика | `+ - * / % ++ --` |
| Порівняння | `== != < > <= >=` |
| Логіка | `! && ||` |
| Біти | `~ & | ^ << >> >>>` |
| Привласнення | `= += -= *= /= %= &= |= ^= <<= >>= >>>= ??=` |
| Умови та null | `?: ?? ?. ?[]` |
| Типи та об'єкти | `is as typeof sizeof new default` |
| Доступ та діапазони | `. [] ^ ..` |

Цілочисельне розподіл відкидає дробову частину. `&&` та `||` обчислюють другий операнд тільки за необхідності. Дужки роблять порядок вираження явним. `&` і `|` можуть застосовуватися також до `bool`, обчислюючи обидва операнди.




<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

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

Офіційна документація: [Оператори та порядок обчислення – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/).

