[Українська](Examples-and-Recipes) · [Русский](RU-Examples-and-Recipes) · [English](EN-Examples-and-Recipes) · [Deutsch](DE-Examples-and-Recipes) · [Français](FR-Examples-and-Recipes) · [Italiano](IT-Examples-and-Recipes) · [Español](ES-Examples-and-Recipes) · [繁體中文](ZH-TW-Examples-and-Recipes) · [日本語](JA-Examples-and-Recipes) · [한국어](KO-Examples-and-Recipes)

# Приклади C#-скриптів

Усі приклади зберігаються як `.csx`. Вони використовують ігрові дані поточної сесії.

## Локальне повідомлення

```csharp
UO.Print("Hello from C#!");
await WaitAsync(100);
```

## Декілька перевірок координат

```csharp
for (int i = 0; i < 3; i++)
{
    UO.Print($"Position: {UO.GetX()}, {UO.GetY()}, {UO.GetZ()}");
    await WaitAsync(500);
}
```

## Колекції та розрахунки

```csharp
var values = new List<int> { 2, 3, 4 };
int total = values.Sum();
UO.Print($"Total = {total}");
```

## Аргументи запуску

```csharp
string message = Args.Length > 0 ? Args[0] : "No arguments";
UO.Print(message);
```

Синтаксис, async, виклики UO та поділ аргументів перевіряються автоматичним C#-probe. Перевірка реальної відповіді сервера проводиться окремо.
