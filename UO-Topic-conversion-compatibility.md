[Українська](UO-Topic-conversion-compatibility) · [Русский](RU-UO-Topic-conversion-compatibility) · [English](EN-UO-Topic-conversion-compatibility) · [Deutsch](DE-UO-Topic-conversion-compatibility) · [Français](FR-UO-Topic-conversion-compatibility) · [Italiano](IT-UO-Topic-conversion-compatibility) · [Español](ES-UO-Topic-conversion-compatibility) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility) · [日本語](JA-UO-Topic-conversion-compatibility) · [한국어](KO-UO-Topic-conversion-compatibility)

# Перетворення значень і сумісність

[Головна](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [Команди UO](UO-API-by-Topic) · [За абеткою](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Мови](Languages)

Перетворення чисел та ідентифікаторів об’єктів між підтримуваними форматами. Для команд сумісності перевіряйте опис: деякі імена збережено в API, але відповідна операція має обмеження або недоступна.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Шістнадцяткові та цілі числа | [UO.Hex2Int](UO-Topic-conversion-compatibility#uo-hex2int) · [UO.Int2Hex](UO-Topic-conversion-compatibility#uo-int2hex) |
| Формати ідентифікаторів EUO та Injection | [UO.EUO2ID](UO-Topic-conversion-compatibility#uo-euo2id) · [UO.EUO2Type](UO-Topic-conversion-compatibility#uo-euo2type) · [UO.EUO2Inj](UO-Topic-conversion-compatibility#uo-euo2inj) · [UO.Inj2EUO](UO-Topic-conversion-compatibility#uo-inj2euo) |
| Формат EasyUO | [UO.GetEasyUO](UO-Topic-profiles-configuration#uo-geteasyuo) · [UO.SetEasyUO](UO-Topic-profiles-configuration#uo-seteasyuo) |
| Перетворення типів | [C# та стандартна бібліотека](CSharp-Language-Manual) · [C# та стандартна бібліотека](CSharp-Language-Manual) · [C# та стандартна бібліотека](CSharp-Language-Manual) · [C# та стандартна бібліотека](CSharp-Language-Manual) · [C# та стандартна бібліотека](CSharp-Language-Manual) · [C# та стандартна бібліотека](CSharp-Language-Manual) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Перетворення

[UO.Hex2Int](UO-Topic-conversion-compatibility#uo-hex2int) · [UO.Int2Hex](UO-Topic-conversion-compatibility#uo-int2hex) · [UO.ScanInt](UO-Topic-conversion-compatibility#uo-scanint) · [UO.EUO2ID](UO-Topic-conversion-compatibility#uo-euo2id) · [UO.EUO2Inj](UO-Topic-conversion-compatibility#uo-euo2inj) · [UO.EUO2Type](UO-Topic-conversion-compatibility#uo-euo2type) · [UO.Inj2EUO](UO-Topic-conversion-compatibility#uo-inj2euo)

### Обмеження сумісності

[UO.BoxHack](UO-Topic-conversion-compatibility#uo-boxhack) · [UO.ShutdownWindows](UO-Topic-conversion-compatibility#uo-shutdownwindows)

## Приклади на тему

Нижче наведено короткі приклади. У повному описі кожної команди є параметри, результат, обмеження та кілька самостійних скриптів: прямий код, варіант із функцією та варіант із класом.

### UO.Int2Hex

[Параметри, результат та всі сценарії](UO-Topic-conversion-compatibility#uo-int2hex)

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

### UO.EUO2ID

[Параметри, результат та всі сценарії](UO-Topic-conversion-compatibility#uo-euo2id)

```csharp
var value = UO.EUO2ID("B");
UO.Print(Convert.ToString(value));
```

## Повний опис команд

---

<a name="uo-boxhack"></a>
## UO.BoxHack

[Українська](UO-Topic-conversion-compatibility#uo-boxhack) · [Русский](RU-UO-Topic-conversion-compatibility#uo-boxhack) · [English](EN-UO-Topic-conversion-compatibility#uo-boxhack) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-boxhack) · [Français](FR-UO-Topic-conversion-compatibility#uo-boxhack) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-boxhack) · [Español](ES-UO-Topic-conversion-compatibility#uo-boxhack) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-boxhack) · [日本語](JA-UO-Topic-conversion-compatibility#uo-boxhack) · [한국어](KO-UO-Topic-conversion-compatibility#uo-boxhack)

<a name="uo-boxhack-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.BoxHack();
```

Друкує повідомлення, що застарілий патч нативного клієнта BoxHack не потрібний ClassicUO.

<a name="uo-boxhack-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-boxhack-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="uo-boxhack-поведінка"></a>
### Поведінка

- Гілка ExecuteLegacyManualAlias тільки викликає SystemMessage. Вона не виправляє рух, мовлення, контейнери чи мережевий протокол.

<a name="uo-boxhack-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-boxhack-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.BoxHack");
UO.BoxHack();
```

<a name="uo-boxhack-1-сповіщення-про-сумісність--прямий-скрипт"></a>
#### 1. Сповіщення про сумісність — прямий скрипт

**Параметри та порядок виконання:**

- Повідомлення описує відсутність потреби у старому патчі.

```csharp
UO.BoxHack();
```

<a name="uo-boxhack-2-виклик-у-процедурі--функція-сценарію"></a>
#### 2. Виклик у процедурі – функція сценарію

**Параметри та порядок виконання:**

- Процедура сумісності не змінює світ ігор.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    CompatibilityNotice();
    return null;
}

void CompatibilityNotice()
{
    UO.BoxHack();
}
```

<a name="uo-boxhack-3-продовження-скрипту--клас-сценарію"></a>
#### 3. Продовження скрипту – клас сценарію

**Параметри та порядок виконання:**

- Після діагностичного повідомлення виконання продовжується.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.BoxHack();
        UO.Print("continued");
        return null;
    }
}
```

---

<a name="uo-euo2id"></a>
## UO.EUO2ID

[Українська](UO-Topic-conversion-compatibility#uo-euo2id) · [Русский](RU-UO-Topic-conversion-compatibility#uo-euo2id) · [English](EN-UO-Topic-conversion-compatibility#uo-euo2id) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-euo2id) · [Français](FR-UO-Topic-conversion-compatibility#uo-euo2id) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-euo2id) · [Español](ES-UO-Topic-conversion-compatibility#uo-euo2id) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-euo2id) · [日本語](JA-UO-Topic-conversion-compatibility#uo-euo2id) · [한국어](KO-UO-Topic-conversion-compatibility#uo-euo2id)

<a name="uo-euo2id-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.EUO2ID(object? arg0);
```

Декодує літерний запис EasyUO на основі 26 з A=0.

<a name="uo-euo2id-параметри"></a>
### Параметри

- `EUO` — Рядок/значення EasyUO. Літери наводяться до верхнього регістру; небуквенні символи пропускаються.

<a name="uo-euo2id-повернене-значення"></a>
### Повернене значення

int - отримане 32-бітне числове значення; це не hex-рядок.

<a name="uo-euo2id-поведінка"></a>
### Поведінка

- Послідовно обчислює value=value*26+(letter-A). Акумулятор uint працює unchecked, тому переповнення обертається по 32 бітам. Порожній рядок і рядок без букв дають 0. Жодних об'єктів світу не шукає.

<a name="uo-euo2id-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-euo2id-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.EUO2ID("B");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-euo2id-1-однолітерне-значення---прямий-скрипт"></a>
#### 1. Однолітерне значення - прямий скрипт

**Параметри та порядок виконання:**

- B кодує число 1.

```csharp
var value = UO.EUO2ID("B");
UO.Print(Convert.ToString(value));
```

<a name="uo-euo2id-2-небуквенні-символи--функція-сценарію"></a>
#### 2. Небуквенні символи – функція сценарію

**Параметри та порядок виконання:**

- Реєстр не важливий; дефіс та знак оклику пропускаються.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.EUO2ID("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

<a name="uo-euo2id-3-нульовий-запис--клас-сценарію"></a>
#### 3. Нульовий запис – клас сценарію

**Параметри та порядок виконання:**

- A кодує нуль; результат не означає знайдений об'єкт.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var value = UO.EUO2ID("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```

---

<a name="uo-euo2inj"></a>
## UO.EUO2Inj

[Українська](UO-Topic-conversion-compatibility#uo-euo2inj) · [Русский](RU-UO-Topic-conversion-compatibility#uo-euo2inj) · [English](EN-UO-Topic-conversion-compatibility#uo-euo2inj) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-euo2inj) · [Français](FR-UO-Topic-conversion-compatibility#uo-euo2inj) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-euo2inj) · [Español](ES-UO-Topic-conversion-compatibility#uo-euo2inj) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-euo2inj) · [日本語](JA-UO-Topic-conversion-compatibility#uo-euo2inj) · [한국어](KO-UO-Topic-conversion-compatibility#uo-euo2inj)

<a name="uo-euo2inj-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.EUO2Inj(object? arg0);
```

Декодує літерний запис EasyUO на основі 26 з A=0.

<a name="uo-euo2inj-параметри"></a>
### Параметри

- `easyValue` — Рядок/значення EasyUO. Літери наводяться до верхнього регістру; небуквенні символи пропускаються.

<a name="uo-euo2inj-повернене-значення"></a>
### Повернене значення

string - hex-рядок Injection отриманого serial.

<a name="uo-euo2inj-поведінка"></a>
### Поведінка

- Послідовно обчислює value=value*26+(letter-A). Акумулятор uint працює unchecked, тому переповнення обертається по 32 бітам. Порожній рядок і рядок без букв дають 0. Жодних об'єктів світу не шукає.

<a name="uo-euo2inj-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-euo2inj-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.EUO2Inj("B");
UO.Print("EUO2Inj: " + Convert.ToString(result));
```

<a name="uo-euo2inj-1-однолітерне-значення---прямий-скрипт"></a>
#### 1. Однолітерне значення - прямий скрипт

**Параметри та порядок виконання:**

- B кодує число 1.

```csharp
var value = UO.EUO2Inj("B");
UO.Print(Convert.ToString(value));
```

<a name="uo-euo2inj-2-небуквенні-символи--функція-сценарію"></a>
#### 2. Небуквенні символи – функція сценарію

**Параметри та порядок виконання:**

- Реєстр не важливий; дефіс та знак оклику пропускаються.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.EUO2Inj("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

<a name="uo-euo2inj-3-нульовий-запис--клас-сценарію"></a>
#### 3. Нульовий запис – клас сценарію

**Параметри та порядок виконання:**

- A кодує нуль; результат не означає знайдений об'єкт.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var value = UO.EUO2Inj("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```

---

<a name="uo-euo2type"></a>
## UO.EUO2Type

[Українська](UO-Topic-conversion-compatibility#uo-euo2type) · [Русский](RU-UO-Topic-conversion-compatibility#uo-euo2type) · [English](EN-UO-Topic-conversion-compatibility#uo-euo2type) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-euo2type) · [Français](FR-UO-Topic-conversion-compatibility#uo-euo2type) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-euo2type) · [Español](ES-UO-Topic-conversion-compatibility#uo-euo2type) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-euo2type) · [日本語](JA-UO-Topic-conversion-compatibility#uo-euo2type) · [한국어](KO-UO-Topic-conversion-compatibility#uo-euo2type)

<a name="uo-euo2type-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.EUO2Type(object? arg0);
```

Декодує літерний запис EasyUO на основі 26 з A=0.

<a name="uo-euo2type-параметри"></a>
### Параметри

- `EUO` — Рядок/значення EasyUO. Літери наводяться до верхнього регістру; небуквенні символи пропускаються.

<a name="uo-euo2type-повернене-значення"></a>
### Повернене значення

int - отримане 32-бітне числове значення; це не hex-рядок.

<a name="uo-euo2type-поведінка"></a>
### Поведінка

- Послідовно обчислює value=value*26+(letter-A). Акумулятор uint працює unchecked, тому переповнення обертається по 32 бітам. Порожній рядок і рядок без букв дають 0. Жодних об'єктів світу не шукає.

<a name="uo-euo2type-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-euo2type-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.EUO2Type("B");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-euo2type-1-однолітерне-значення---прямий-скрипт"></a>
#### 1. Однолітерне значення - прямий скрипт

**Параметри та порядок виконання:**

- B кодує число 1.

```csharp
var value = UO.EUO2Type("B");
UO.Print(Convert.ToString(value));
```

<a name="uo-euo2type-2-небуквенні-символи--функція-сценарію"></a>
#### 2. Небуквенні символи – функція сценарію

**Параметри та порядок виконання:**

- Реєстр не важливий; дефіс та знак оклику пропускаються.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.EUO2Type("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

<a name="uo-euo2type-3-нульовий-запис--клас-сценарію"></a>
#### 3. Нульовий запис – клас сценарію

**Параметри та порядок виконання:**

- A кодує нуль; результат не означає знайдений об'єкт.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var value = UO.EUO2Type("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```

---

<a name="uo-hex2int"></a>
## UO.Hex2Int

[Українська](UO-Topic-conversion-compatibility#uo-hex2int) · [Русский](RU-UO-Topic-conversion-compatibility#uo-hex2int) · [English](EN-UO-Topic-conversion-compatibility#uo-hex2int) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-hex2int) · [Français](FR-UO-Topic-conversion-compatibility#uo-hex2int) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-hex2int) · [Español](ES-UO-Topic-conversion-compatibility#uo-hex2int) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-hex2int) · [日本語](JA-UO-Topic-conversion-compatibility#uo-hex2int) · [한국어](KO-UO-Topic-conversion-compatibility#uo-hex2int)

<a name="uo-hex2int-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Hex2Int(object? arg0);
```

Перетворює числове значення або числовий текст на int.

<a name="uo-hex2int-параметри"></a>
### Параметри

- `value` - int, double, double-текст або hex-текст з 0x. Пробіли по краях та знак допускаються. Рядки аліасів "self"/"lasttarget" тут не дозволяються.

<a name="uo-hex2int-повернене-значення"></a>
### Повернене значення

int з 32 бітами; hex 0xFFFFFFFF дає -1. double усікається до нуля з перевіркою діапазону. Array і null в NumberConversions.ToInt дають 0.

<a name="uo-hex2int-поведінка"></a>
### Поведінка

- Незважаючи на ім'я, приймається десятковий текст. Неправильний текст дає FormatException, непідтримуваний тип - InvalidCastException; переповнення double – помилку перетворення.
- Зворотне форматування - UO.Int2Hex. Перетворення не доводить існування об'єкта.

<a name="uo-hex2int-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-hex2int-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Hex2Int("0x40001234");
UO.Print("Hex2Int: " + Convert.ToString(result));
```

<a name="uo-hex2int-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Перетворює числове значення або числовий текст на int.

```csharp
UO.Print(UO.Hex2Int("0x40001234"));
```

<a name="uo-hex2int-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Незважаючи на ім'я, приймається десятковий текст. Неправильний текст дає FormatException, непідтримуваний тип - InvalidCastException; переповнення double – помилку перетворення.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Hex2Int("255"));
    UO.Print(UO.Hex2Int("0xFFFFFFFF"));
    return null;
}
```

<a name="uo-hex2int-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Зворотне форматування - UO.Int2Hex. Перетворення не доводить існування об'єкта.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var number = UO.Hex2Int("0x000000FF");
        UO.Print(UO.Int2Hex(number));
        return null;
    }
}
```

---

<a name="uo-inj2euo"></a>
## UO.Inj2EUO

[Українська](UO-Topic-conversion-compatibility#uo-inj2euo) · [Русский](RU-UO-Topic-conversion-compatibility#uo-inj2euo) · [English](EN-UO-Topic-conversion-compatibility#uo-inj2euo) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-inj2euo) · [Français](FR-UO-Topic-conversion-compatibility#uo-inj2euo) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-inj2euo) · [Español](ES-UO-Topic-conversion-compatibility#uo-inj2euo) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-inj2euo) · [日本語](JA-UO-Topic-conversion-compatibility#uo-inj2euo) · [한국어](KO-UO-Topic-conversion-compatibility#uo-inj2euo)

<a name="uo-inj2euo-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.Inj2EUO(object? arg0);
```

Кодує 32-бітне число serial літерами A..Z для EasyUO.

<a name="uo-inj2euo-параметри"></a>
### Параметри

- `serialValue` — Число через NumberConversions.ToInt, потім unsigned uint із збереженням бітів. Для аліасу спочатку отримайте GetSerial/Hex2Int.

<a name="uo-inj2euo-повернене-значення"></a>
### Повернене значення

string — звичайні цифри основи 26 з A=0..Z=25. Нуль дає "A". Це не hex та не ім'я об'єкта.

<a name="uo-inj2euo-поведінка"></a>
### Поведінка

- Алгоритм вставляє ліворуч букву A + value % 26 і ділить uint на 26 до нуля. Це власна конвертація проекту, не Excel A1 номер колонки.
- EUO2Inj виконує зворотну конвертацію в hex-рядок. Кодування не створює об'єкт і не вимагає його у клієнта.

<a name="uo-inj2euo-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-inj2euo-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Inj2EUO(0);
UO.Print("Inj2EUO: " + Convert.ToString(result));
```

<a name="uo-inj2euo-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Кодує 32-бітне число serial літерами A..Z для EasyUO.

```csharp
UO.Print(UO.Inj2EUO(0));
```

<a name="uo-inj2euo-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Алгоритм вставляє ліворуч букву A + value % 26 і ділить uint на 26 до нуля. Це власна конвертація проекту, не Excel A1 номер колонки.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Inj2EUO(26));
    UO.Print(UO.Inj2EUO(25));
    return null;
}
```

<a name="uo-inj2euo-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- EUO2Inj виконує зворотну конвертацію в hex-рядок. Кодування не створює об'єкт і не вимагає його у клієнта.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var value = UO.Hex2Int("0x40001234");
        var encoded = UO.Inj2EUO(value);
        UO.Print(encoded);
        UO.Print(UO.EUO2Inj(encoded));
        return null;
    }
}
```

---

<a name="uo-int2hex"></a>
## UO.Int2Hex

[Українська](UO-Topic-conversion-compatibility#uo-int2hex) · [Русский](RU-UO-Topic-conversion-compatibility#uo-int2hex) · [English](EN-UO-Topic-conversion-compatibility#uo-int2hex) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-int2hex) · [Français](FR-UO-Topic-conversion-compatibility#uo-int2hex) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-int2hex) · [Español](ES-UO-Topic-conversion-compatibility#uo-int2hex) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-int2hex) · [日本語](JA-UO-Topic-conversion-compatibility#uo-int2hex) · [한국어](KO-UO-Topic-conversion-compatibility#uo-int2hex)

<a name="uo-int2hex-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.Int2Hex(object? arg0);
```

Форматує int як hexadecimal serial-рядок.

<a name="uo-int2hex-параметри"></a>
### Параметри

- `value` - int або числовий/hex-текст; double усікається до нуля з перевіркою переповнення. Не виконується пошук аліасу об'єкта.

<a name="uo-int2hex-повернене-значення"></a>
### Повернене значення

string "0xXXXXXXXX": вісім hex-цифр, всі 32 біта int. Негативне значення представлено додатковому коді.

<a name="uo-int2hex-поведінка"></a>
### Поведінка

- NumberConversions.ToInt виконує перетворення, потім ToHex використовує формат X8. Наприклад -1 дає "0xFFFFFFFF". Неправильний числовий текст викликає помилку; це не перевірка існування serial.
- Для уявлення числа достатньо конвертації; наявність об'єкта перевіряється UO.Exists окремо.

<a name="uo-int2hex-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-int2hex-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Int2Hex(1073746484);
UO.Print("Int2Hex: " + Convert.ToString(result));
```

<a name="uo-int2hex-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Форматує int як hexadecimal serial-рядок.

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

<a name="uo-int2hex-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- NumberConversions.ToInt виконує перетворення, потім ToHex використовує формат X8. Наприклад -1 дає "0xFFFFFFFF". Неправильний числовий текст викликає помилку; це не перевірка існування serial.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Int2Hex(-1));
    return null;
}
```

<a name="uo-int2hex-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Для уявлення числа достатньо конвертації; наявність об'єкта перевіряється UO.Exists окремо.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var encoded = UO.Int2Hex(255);
        UO.Print(encoded);
        UO.Print(UO.Hex2Int(encoded));
        return null;
    }
}
```

---

<a name="uo-scanint"></a>
## UO.ScanInt

[Українська](UO-Topic-conversion-compatibility#uo-scanint) · [Русский](RU-UO-Topic-conversion-compatibility#uo-scanint) · [English](EN-UO-Topic-conversion-compatibility#uo-scanint) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-scanint) · [Français](FR-UO-Topic-conversion-compatibility#uo-scanint) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-scanint) · [Español](ES-UO-Topic-conversion-compatibility#uo-scanint) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-scanint) · [日本語](JA-UO-Topic-conversion-compatibility#uo-scanint) · [한국어](KO-UO-Topic-conversion-compatibility#uo-scanint)

<a name="uo-scanint-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.ScanInt(object? arg0, object? arg1);
```

Знаходить перше підписане double/hex-число у рядку, починаючи з позиції.

<a name="uo-scanint-параметри"></a>
### Параметри

- `textValue` - Текст через ToString. Шукається перший збіг регулярного вираження [-+]?(?:0[xX][0-9A-Fa-f]+|\d+).
- `startValue` — int, нульова позиція UTF-16. Обмежується до 0..text.Length; не індекс від 1.

<a name="uo-scanint-повернене-значення"></a>
### Повернене значення

int - перше розпізнане 32-бітне число. Немає збігу або число не міститься - 0; справжній нуль також дає 0.

<a name="uo-scanint-поведінка"></a>
### Поведінка

- Regex.Match застосовується до Substring(start). Якщо перший збіг не вдається перетворити TryStr2Int, наступні числа не шукаються. Дробова частина, наприклад .5, не входить до числового токена.
- Негативний start стає 0, start за кінцем рядка - text.Length і результат 0. Вихідний рядок не змінюється.

<a name="uo-scanint-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-scanint-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.ScanInt("gold=123", 0);
UO.Print("ScanInt: " + Convert.ToString(result));
```

<a name="uo-scanint-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Знаходить перше підписане double/hex-число у рядку, починаючи з позиції.

```csharp
UO.Print(UO.ScanInt("gold=123", 0));
```

<a name="uo-scanint-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Regex.Match застосовується до Substring(start). Якщо перший збіг не вдається перетворити TryStr2Int, наступні числа не шукаються. Дробова частина, наприклад .5, не входить до числового токена.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ScanInt("-7 0xFF", 3));
    return null;
}
```

<a name="uo-scanint-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Негативний start стає 0, start за кінцем рядка - text.Length і результат 0. Вихідний рядок не змінюється.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var text = "count=0x20";
        var amount = UO.ScanInt(text, 6);
        UO.Print(amount);
        return null;
    }
}
```

---

<a name="uo-shutdownwindows"></a>
## UO.ShutdownWindows

[Українська](UO-Topic-conversion-compatibility#uo-shutdownwindows) · [Русский](RU-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [English](EN-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [Français](FR-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [Español](ES-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [日本語](JA-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [한국어](KO-UO-Topic-conversion-compatibility#uo-shutdownwindows)

<a name="uo-shutdownwindows-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.ShutdownWindows(object? arg0);
```

Завжди відхиляє спробу вимкнення Windows зі скрипту.

<a name="uo-shutdownwindows-параметри"></a>
### Параметри

- `state` — Legacy-аргумент збережений у сигнатурі, але не використовується: будь-який виклик блокується.

<a name="uo-shutdownwindows-повернене-значення"></a>
### Повернене значення

Нормального результату немає: NativeSubrutineException з повідомленням "shutdownwindows is intentionally blocked: scripts not shut down Windows."

<a name="uo-shutdownwindows-поведінка"></a>
### Поведінка

- ExecuteLegacyManualAlias відразу кидає виняток. Ні вимкнення, ні перезавантаження, ні запуску зовнішнього процесу не виконується.
- Усі три приклади навмисно показують заборонені дзвінки та при запуску завершуються помилкою. Їх не можна використовувати як умову успішного вимкнення.

<a name="uo-shutdownwindows-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-shutdownwindows-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

```csharp
try { UO.ShutdownWindows(0); }
catch (Exception error) { UO.Print(error.Message); }
```

<a name="uo-shutdownwindows-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Завжди відхиляє спробу вимкнення Windows зі скрипту.

```csharp
UO.ShutdownWindows(0);
```

<a name="uo-shutdownwindows-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteLegacyManualAlias відразу кидає виняток. Ні вимкнення, ні перезавантаження, ні запуску зовнішнього процесу не виконується.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ShutdownWindows(1);
    return null;
}
```

<a name="uo-shutdownwindows-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Усі три приклади навмисно показують заборонені дзвінки та при запуску завершуються помилкою. Їх не можна використовувати як умову успішного вимкнення.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.Print("The next command is expected to fail");
        UO.ShutdownWindows(0);
        return null;
    }
}
```
