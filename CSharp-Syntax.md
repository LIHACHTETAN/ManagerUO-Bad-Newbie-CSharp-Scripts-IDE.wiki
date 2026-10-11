[Українська](CSharp-Syntax) · [Русский](RU-CSharp-Syntax) · [English](EN-CSharp-Syntax) · [Deutsch](DE-CSharp-Syntax) · [Français](FR-CSharp-Syntax) · [Italiano](IT-CSharp-Syntax) · [Español](ES-CSharp-Syntax) · [繁體中文](ZH-TW-CSharp-Syntax) · [日本語](JA-CSharp-Syntax) · [한국어](KO-CSharp-Syntax)

# Синтаксис, коментарі та імена

[Посібник C#](CSharp-Language-Manual) · [Приклади UO](Runtime-API-Alphabetical-Index)

Імена чутливі до регістру: `value` та `Value` — різні ідентифікатори. Ключове слово можна використовувати як ім'я з `@`, наприклад `@event`. Прогалини зазвичай поділяють токени, а `{ }` задають блок. Коментарі `//` продовжуються до кінця рядка, `/* */` займають кілька рядків.

```csharp
// A short local report.
int @event = 1;
/* This block does not execute. */
UO.Print($"Event number: {@event}");
```

Літерали задають числа, рядки, символи, `true`, `false` та `null`. Unicode допустимо у рядках та іменах. Не плутайте символ `'A'` з рядком `"A"`.

```csharp
int graphic = 0x0EED;
int mask = 0b0011;
long large = 1_000_000L;
char letter = 'A';
bool ready = true;
UO.Print($"{graphic}, {mask}, {large}, {letter}, {ready}");
```

Офіційна документація: [Синтаксис, коментарі та імена - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/tokens/).
