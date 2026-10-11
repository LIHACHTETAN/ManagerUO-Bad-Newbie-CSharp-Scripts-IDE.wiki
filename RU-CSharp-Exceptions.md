[Українська](CSharp-Exceptions) · [Русский](RU-CSharp-Exceptions) · [English](EN-CSharp-Exceptions) · [Deutsch](DE-CSharp-Exceptions) · [Français](FR-CSharp-Exceptions) · [Italiano](IT-CSharp-Exceptions) · [Español](ES-CSharp-Exceptions) · [繁體中文](ZH-TW-CSharp-Exceptions) · [日本語](JA-CSharp-Exceptions) · [한국어](KO-CSharp-Exceptions)

# Исключения, try/catch/finally и throw

[Руководство C#](RU-CSharp-Language-Manual) · [Примеры UO](RU-Runtime-API-Alphabetical-Index)

`try` ограничивает защищённый участок, `catch` обрабатывает подходящее исключение, `finally` выполняет очистку при выходе. Фильтр `when` выбирает обработчик. `throw;` повторно бросает текущее исключение, сохраняя исходный стек; `throw exception;` изменяет его начало.




<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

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

Не перехватывайте отмену без намерения завершить сценарий. Очистка должна освобождать собственные ресурсы; отменённый игровой вызов в `finally` может снова бросить исключение. Ошибка компиляции обнаруживается до запуска и не является обычной ошибкой внутри `try` выполняемого кода.

Официальная документация: [Исключения, try/catch/finally и throw — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/exceptions/).

