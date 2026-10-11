[Українська](CSharp-Loops) · [Русский](RU-CSharp-Loops) · [English](EN-CSharp-Loops) · [Deutsch](DE-CSharp-Loops) · [Français](FR-CSharp-Loops) · [Italiano](IT-CSharp-Loops) · [Español](ES-CSharp-Loops) · [繁體中文](ZH-TW-CSharp-Loops) · [日本語](JA-CSharp-Loops) · [한국어](KO-CSharp-Loops)

# Цикли, break, continue та return

[Посібник C#](CSharp-Language-Manual) · [Приклади UO](Runtime-API-Alphabetical-Index)

`for` задає початкову дію, умову та зміну; `foreach` перебирає послідовність; `while` перевіряє умову до ітерації; `do` - після неї. `break` завершує цикл, `continue` переходить до наступної ітерації, `return` виходить із методу або сценарію.




<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
for (int i = 0; i < 3; i++)
    System.Console.WriteLine(i);
```

Результат:

```text
0
1
2
```

<!-- SIMPLE-CSharp-END -->

```csharp
for (int attempt = 1; attempt <= 3; attempt++)
{
    UO.Print($"Attempt {attempt}");
    await WaitAsync(100);
}
```

```csharp
string[] names = ["self", "backpack", "lasttarget"];
foreach (string name in names)
{
    if (name == "backpack") continue;
    UO.Print(UO.GetSerial(name));
}
```

```csharp
int left = 3;
while (left > 0)
{
    left--;
    await WaitAsync(50);
}
do
{
    UO.Print("Runs at least once");
} while (false);
```

Нескінченні фонові сценарії повинні мати зрозумілу умову зупинки та очікування, коли очікують на зовнішній стан. `goto` існує в мові, але звичайні цикли та методи зазвичай ясніше.

Офіційна документація: [Цикли, break, continue та return - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements).

