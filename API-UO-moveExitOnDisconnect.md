# UO.moveExitOnDisconnect

[Українська](UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [English](EN-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Français](FR-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Español](ES-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveexitondisconnect)

<a name="uo-moveexitondisconnect-c-сигнатури"></a>
## C#-сигнатури

```csharp
dynamic UO.moveExitOnDisconnect();
dynamic UO.moveExitOnDisconnect(object? value);
```

Припинення/відмова при відключеному з'єднанні.

<a name="uo-moveexitondisconnect-параметри"></a>
## Параметри

- `value` — необов'язкове нове значення. 0 вимикає, ненульове стає 1. Вимкнення перевірки не дозволяє рухатись на сервері без з'єднання.

<a name="uo-moveexitondisconnect-повернене-значення"></a>
## Повернене значення

int — поточне збережене значення. Без аргументу лише читає; з аргументом повертає значення після застосування вище правил. Це налаштування, не результат руху.

<a name="uo-moveexitondisconnect-поведінка"></a>
## Поведінка

- Налаштування зберігається в стані runtime і використовується відповідними командами під час запуску; зміна не переписує вже побудований шлях автоматично.
- Повернення вихідного значення показане для звичайного завершення. Після аварійної зупинки наступні рядки відновлення не виконуються.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="uo-moveexitondisconnect-самостійні-c-скрипти"></a>
## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-moveexitondisconnect-простий-приклад"></a>
### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.moveExitOnDisconnect();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveexitondisconnect-1-прочитати-налаштування--прямий-скрипт"></a>
### 1. Прочитати налаштування — прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає, стан не змінюється.
- value – числове значення цієї настройки.

```csharp
var value = UO.moveExitOnDisconnect();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveexitondisconnect-2-встановити-явне-значення--функція-сценарію"></a>
### 2. Встановити явне значення – функція сценарію

**Параметри та порядок виконання:**

- value=1. 0 вимикає, ненульове стає 1. Вимкнення перевірки не дозволяє рухатись на сервері без з'єднання.
- applied показує збережене значення, а чи не успішне досягнення мети.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveExitOnDisconnect(1);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveexitondisconnect-реалізація-команди"></a>
## Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-moveexitondisconnect-uomoveexitondisconnect--uomoveexitondisconnect"></a>
### `UO.moveExitOnDisconnect()` — `UO.moveExitOnDisconnect()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#helper-019826e0e763b75a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "moveexitondisconnect": if (arguments.Length > 0) state.MoveExitOnDisconnect = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveExitOnDisconnect);
```

<a name="uo-moveexitondisconnect-uomoveexitondisconnectvalue--uomoveexitondisconnectany"></a>
### `UO.moveExitOnDisconnect(value)` — `UO.moveExitOnDisconnect(Any)`

**Параметри:** `value` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#helper-019826e0e763b75a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "moveexitondisconnect": if (arguments.Length > 0) state.MoveExitOnDisconnect = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveExitOnDisconnect);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moveheuristicmult"></a>
