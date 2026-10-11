[Українська](CSharp-Conditions) · [Русский](RU-CSharp-Conditions) · [English](EN-CSharp-Conditions) · [Deutsch](DE-CSharp-Conditions) · [Français](FR-CSharp-Conditions) · [Italiano](IT-CSharp-Conditions) · [Español](ES-CSharp-Conditions) · [繁體中文](ZH-TW-CSharp-Conditions) · [日本語](JA-CSharp-Conditions) · [한국어](KO-CSharp-Conditions)

# Условия и switch

[Руководство C#](RU-CSharp-Language-Manual) · [Примеры UO](RU-Runtime-API-Alphabetical-Index)

`if` принимает `bool`. Числовой результат игровой команды проверяйте явным сравнением согласно её контракту, например `result != 0`; не считайте любой ноль ошибкой без описания команды.




<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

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

`switch`-оператор выбирает ветвь с `case`, `when` и `default`. `switch`-выражение возвращает значение. Ветви могут использовать шаблоны типов, свойств и диапазонов.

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

Официальная документация: [Условия и switch — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/selection-statements).

