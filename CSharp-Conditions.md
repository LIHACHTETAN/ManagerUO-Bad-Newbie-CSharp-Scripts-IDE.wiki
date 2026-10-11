[Українська](CSharp-Conditions) · [Русский](RU-CSharp-Conditions) · [English](EN-CSharp-Conditions) · [Deutsch](DE-CSharp-Conditions) · [Français](FR-CSharp-Conditions) · [Italiano](IT-CSharp-Conditions) · [Español](ES-CSharp-Conditions) · [繁體中文](ZH-TW-CSharp-Conditions) · [日本語](JA-CSharp-Conditions) · [한국어](KO-CSharp-Conditions)

# Умови та switch

[Посібник C#](CSharp-Language-Manual) · [Приклади UO](Runtime-API-Alphabetical-Index)

`if` приймає `bool`. Числовий результат ігрової команди перевіряйте явним порівнянням згідно з її контрактом, наприклад `result != 0`; не вважайте будь-якою нуль помилкою без опису команди.




<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int health = 80;
if (health < 50) System.Console.WriteLine("Low");
else System.Console.WriteLine("Ready");
```

Результат:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

```csharp
int hp = UO.GetHP();
if (hp > 50)
{
    UO.Print("High HP");
}
else if (hp > 0)
{
    UO.Print("HP is available");
}
else
{
    UO.Print("Check character state");
}
```

`switch`-оператор вибирає гілку з `case`, `when` та `default`. `switch`-вираз повертає значення. Гілки можуть використовувати шаблони типів, властивостей та діапазонів.

```csharp
int distance = 3;
string label = distance switch
{
    0 => "here",
    <= 2 => "near",
    < 10 => "reachable area",
    _ => "far"
};
UO.Print(label);
```

Офіційна документація: [Умови та switch - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/selection-statements).

