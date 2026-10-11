[Українська](CSharp-Exceptions) · [Русский](RU-CSharp-Exceptions) · [English](EN-CSharp-Exceptions) · [Deutsch](DE-CSharp-Exceptions) · [Français](FR-CSharp-Exceptions) · [Italiano](IT-CSharp-Exceptions) · [Español](ES-CSharp-Exceptions) · [繁體中文](ZH-TW-CSharp-Exceptions) · [日本語](JA-CSharp-Exceptions) · [한국어](KO-CSharp-Exceptions)

# Винятки, try/catch/finally та throw

[Посібник C#](CSharp-Language-Manual) · [Приклади UO](Runtime-API-Alphabetical-Index)

`try` обмежує захищену ділянку, `catch` обробляє відповідний виняток, `finally` виконує очищення при виході. Фільтр `when` вибирає обробник. `throw;` повторно кидає поточний виняток, зберігаючи вихідний стек; `throw exception;` змінює його початок.




<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
try { int.Parse("not a number"); }
catch (System.FormatException) { System.Console.WriteLine("Invalid"); }
```

Результат:

```text
Invalid
```

<!-- SIMPLE-CSharp-END -->

```csharp
try
{
    int value = int.Parse("not a number");
    UO.Print(value.ToString());
}
catch (FormatException error)
{
    UO.Print(error.Message);
}
finally
{
    // Dispose resources owned by this scope.
}
```

```csharp
int RequirePositive(int value)
{
    if (value <= 0) throw new ArgumentOutOfRangeException(nameof(value));
    return value;
}
UO.Print(RequirePositive(3).ToString());
```

Не перехоплюйте скасування без наміру завершити сценарій. Очищення має звільняти власні ресурси; скасований ігровий виклик у `finally` може знову кинути виняток. Помилка компіляції виявляється до запуску і не є звичайною помилкою всередині `try` коду, що виконується.

Офіційна документація: [Винятки, try/catch/finally та throw - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/exceptions/).

