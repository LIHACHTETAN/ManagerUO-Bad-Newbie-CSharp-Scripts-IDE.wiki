[Українська](CSharp-Enums) · [Русский](RU-CSharp-Enums) · [English](EN-CSharp-Enums) · [Deutsch](DE-CSharp-Enums) · [Français](FR-CSharp-Enums) · [Italiano](IT-CSharp-Enums) · [Español](ES-CSharp-Enums) · [繁體中文](ZH-TW-CSharp-Enums) · [日本語](JA-CSharp-Enums) · [한국어](KO-CSharp-Enums)

# Перечисления и битовые флаги

[Руководство C#](RU-CSharp-Language-Manual) · [Примеры UO](RU-Runtime-API-Alphabetical-Index)

`enum` задаёт именованные целочисленные значения. Его удобно применять для состояний сценария. Битовые флаги обычно имеют значения степеней двойки и атрибут `[Flags]`. Преобразование числа в enum само по себе не гарантирует, что значение объявлено.




<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
State state = State.Ready;
System.Console.WriteLine(state);
enum State { Idle, Ready }
```

Результат:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

```csharp
enum ScriptMode { Idle, Searching, Completed }
ScriptMode mode = ScriptMode.Searching;
UO.Print(mode.ToString());
```

```csharp
[Flags]
enum Checks { None = 0, Health = 1, Weight = 2, Target = 4 }
Checks enabled = Checks.Health | Checks.Weight;
bool checkHealth = (enabled & Checks.Health) != 0;
UO.Print($"Enabled={enabled}, health={checkHealth}");
```

Для интерфейса используйте понятные названия состояний. Значение `Completed` описывает ваше состояние алгоритма и не подтверждает ответ игрового сервера автоматически.

Официальная документация: [Перечисления и битовые флаги — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/enum).

