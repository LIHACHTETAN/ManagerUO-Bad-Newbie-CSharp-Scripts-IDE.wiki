# Команди UO 7

<a name="entry-api-uo-euo2type"></a>

[Українська](UO-Commands-07#entry-api-uo-euo2type) · [Русский](RU-UO-Commands-07#entry-api-uo-euo2type) · [English](EN-UO-Commands-05#entry-api-uo-euo2type) · [Deutsch](DE-UO-Commands-05#entry-api-uo-euo2type) · [Français](FR-UO-Commands-06#entry-api-uo-euo2type) · [Italiano](IT-UO-Commands-05#entry-api-uo-euo2type) · [Español](ES-UO-Commands-05#entry-api-uo-euo2type) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-euo2type) · [日本語](JA-UO-Commands-06#entry-api-uo-euo2type) · [한국어](KO-UO-Commands-06#entry-api-uo-euo2type)

<a name="entry-api-uo-euo2type-uoeuo2type"></a>
## UO.EUO2Type

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-euo2type-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.EUO2Type(object? euo);
```

Декодує літерний запис EasyUO на основі 26 з A=0.

<a name="entry-api-uo-euo2type-параметри"></a>
### Параметри

- `euo` — Рядок/значення EasyUO. Літери наводяться до верхнього регістру; небуквенні символи пропускаються.

<a name="entry-api-uo-euo2type-повернене-значення"></a>
### Повернене значення

int - отримане 32-бітне числове значення; це не hex-рядок.

<a name="entry-api-uo-euo2type-поведінка"></a>
### Поведінка

- Послідовно обчислює value=value*26+(letter-A). Акумулятор uint працює unchecked, тому переповнення обертається по 32 бітам. Порожній рядок і рядок без букв дають 0. Жодних об'єктів світу не шукає.

<a name="entry-api-uo-euo2type-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-euo2type-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.EUO2Type("B");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-euo2type-1-однолітерне-значення---прямий-скрипт"></a>
#### 1. Однолітерне значення - прямий скрипт

**Параметри та порядок виконання:**

- B кодує число 1.

```csharp
var value = UO.EUO2Type("B");
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-euo2type-2-небуквенні-символи--функція-сценарію"></a>
#### 2. Небуквенні символи – функція сценарію

**Параметри та порядок виконання:**

- Реєстр не важливий; дефіс та знак оклику пропускаються.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.EUO2Type("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

<a name="entry-api-uo-euo2type-3-нульовий-запис--клас-сценарію"></a>
#### 3. Нульовий запис – клас сценарію

**Параметри та порядок виконання:**

- A кодує нуль; результат не означає знайдений об'єкт.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var value = UO.EUO2Type("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-euo2type-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-euo2type-uoeuo2typeeuo--uoeuo2typeany"></a>
#### `UO.EUO2Type(euo)` — `UO.EUO2Type(Any)`

**Параметри:** `euo` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-C#helper-ce33b78a55472106).
- [`InjectionScript.Runtime.InjectionApiUO.DecodeEasyUoId`](Runtime-Helpers-7#helper-7e2f3bcc3adc75c3): `DecodeEasyUoId(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "euo2id":

                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-easyobject"></a>

[Українська](UO-Commands-07#entry-api-uo-easyobject) · [Русский](RU-UO-Commands-07#entry-api-uo-easyobject) · [English](EN-UO-Commands-05#entry-api-uo-easyobject) · [Deutsch](DE-UO-Commands-05#entry-api-uo-easyobject) · [Français](FR-UO-Commands-06#entry-api-uo-easyobject) · [Italiano](IT-UO-Commands-05#entry-api-uo-easyobject) · [Español](ES-UO-Commands-05#entry-api-uo-easyobject) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-easyobject) · [日本語](JA-UO-Commands-06#entry-api-uo-easyobject) · [한국어](KO-UO-Commands-06#entry-api-uo-easyobject)

<a name="entry-api-uo-easyobject-uoeasyobject"></a>
## UO.EasyObject

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-easyobject-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.EasyObject(object? name);
void UO.EasyObject(object? name, object? @object);
```

Зберігає ім'я об'єкта без інтерактивного запиту target.

<a name="entry-api-uo-easyobject-параметри"></a>
### Параметри

- `name` — Ім'я запису runtime Objects, що перетворюється на string.
- `object` — Необов'язковий serial/посилання. Без нього зберігається GetLastObject.

<a name="entry-api-uo-easyobject-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="entry-api-uo-easyobject-поведінка"></a>
### Поведінка

- State.Objects.Set замінює запис імені. Одноаргументна форма використовує останній використаний об'єкт, а не LastTarget. Наявність об'єкта у світі окремо не перевіряється цією гілкою.

<a name="entry-api-uo-easyobject-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-easyobject-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.EasyObject");
UO.EasyObject("last-used");
```

<a name="entry-api-uo-easyobject-1-зберегти-останній-обєкт--прямий-сценарій"></a>
#### 1. Зберегти останній об'єкт — прямий сценарій

**Параметри та порядок виконання:**

- Ім'я отримує поточний LastObject.

```csharp
UO.EasyObject("last-used");
```

<a name="entry-api-uo-easyobject-2-зберегти-себе--функція-сценарію"></a>
#### 2. Зберегти себе – функція сценарію

**Параметри та порядок виконання:**

- Двоххаргументна форма зберігає переданий serial.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.EasyObject("me", UO.Self());
    return null;
}
```

<a name="entry-api-uo-easyobject-3-видалити-тимчасовий-запис---клас-сценарію"></a>
#### 3. Видалити тимчасовий запис - клас сценарію

**Параметри та порядок виконання:**

- Forget видаляє лише збережений зв'язок імені.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.EasyObject("temporary", UO.Self());
        UO.Forget("temporary");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-easyobject-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-easyobject-uoeasyobjectname--uoeasyobjectany"></a>
#### `UO.EasyObject(name)` — `UO.EasyObject(Any)`

**Параметри:** `name` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-D#helper-dd4b65ede3d144f8).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "easyobject":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());

                    break;
```

<a name="entry-api-uo-easyobject-uoeasyobjectname-object--uoeasyobjectanyany"></a>
#### `UO.EasyObject(name, object)` — `UO.EasyObject(Any,Any)`

**Параметри:** `name` (Any), `object` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-D#helper-dd4b65ede3d144f8).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "easyobject":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-emoteaction"></a>

[Українська](UO-Commands-07#entry-api-uo-emoteaction) · [Русский](RU-UO-Commands-07#entry-api-uo-emoteaction) · [English](EN-UO-Commands-05#entry-api-uo-emoteaction) · [Deutsch](DE-UO-Commands-06#entry-api-uo-emoteaction) · [Français](FR-UO-Commands-06#entry-api-uo-emoteaction) · [Italiano](IT-UO-Commands-05#entry-api-uo-emoteaction) · [Español](ES-UO-Commands-06#entry-api-uo-emoteaction) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-emoteaction) · [日本語](JA-UO-Commands-06#entry-api-uo-emoteaction) · [한국어](KO-UO-Commands-06#entry-api-uo-emoteaction)

<a name="entry-api-uo-emoteaction-uoemoteaction"></a>
## UO.EmoteAction

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-emoteaction-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.EmoteAction(object? action);
```

Відправляє рядкове ім'я дії/анімації персонажа в GameActions.EmoteAction.

<a name="entry-api-uo-emoteaction-параметри"></a>
### Параметри

- `action` - Ім'я дії, наприклад bow або salute; перетворюється на string. Розпізнавання дії виконує GameActions.

<a name="entry-api-uo-emoteaction-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="entry-api-uo-emoteaction-поведінка"></a>
### Поведінка

- Це дія персонажа, не друкування фрази в журнал. Команда не повертає підтвердження сервера і не чекає на анімацію.

<a name="entry-api-uo-emoteaction-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-emoteaction-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.EmoteAction");
UO.EmoteAction("bow");
```

<a name="entry-api-uo-emoteaction-1-уклін---прямий-скрипт"></a>
#### 1. Уклін - прямий скрипт

**Параметри та порядок виконання:**

- Передається ім'я дії bow.

```csharp
UO.EmoteAction("bow");
```

<a name="entry-api-uo-emoteaction-2-ласкаво-просимо--функція-скрипта"></a>
#### 2. Ласкаво просимо — функція скрипта

**Параметри та порядок виконання:**

- Передається ім'я дії salute.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.EmoteAction("salute");
    return null;
}
```

<a name="entry-api-uo-emoteaction-3-імя-зі-змінної--клас-сценарію"></a>
#### 3. Ім'я зі змінної – клас сценарію

**Параметри та порядок виконання:**

- Рядок action передається без призначення об'єктної мети.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var action = "bow";
        UO.EmoteAction(action);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-emoteaction-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-emoteaction-uoemoteactionaction--uoemoteactionany"></a>
#### `UO.EmoteAction(action)` — `UO.EmoteAction(Any)`

**Параметри:** `action` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-B#helper-b444e90bbe174b77).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EmoteAction`](Runtime-Helpers-5#helper-51064afdc3c824fd): `bridge.EmoteAction(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "emoteaction": bridge.EmoteAction(Text(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-emptycontainer"></a>

[Українська](UO-Commands-07#entry-api-uo-emptycontainer) · [Русский](RU-UO-Commands-07#entry-api-uo-emptycontainer) · [English](EN-UO-Commands-05#entry-api-uo-emptycontainer) · [Deutsch](DE-UO-Commands-06#entry-api-uo-emptycontainer) · [Français](FR-UO-Commands-06#entry-api-uo-emptycontainer) · [Italiano](IT-UO-Commands-06#entry-api-uo-emptycontainer) · [Español](ES-UO-Commands-06#entry-api-uo-emptycontainer) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-emptycontainer) · [日本語](JA-UO-Commands-06#entry-api-uo-emptycontainer) · [한국어](KO-UO-Commands-06#entry-api-uo-emptycontainer)

<a name="entry-api-uo-emptycontainer-uoemptycontainer"></a>
## UO.EmptyContainer

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-emptycontainer-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.EmptyContainer(object? delay);
int UO.EmptyContainer(object? delay, object? source);
int UO.EmptyContainer(object? delay, object? source, object? destination);
```

Переносить весь прямий вміст скрині, сумки або трупа у заданий контейнер. Перший параметр завжди затримка у мілісекундах. Якщо джерело не вказано, з'являється локальний приціл: виберіть вихідний контейнер. За замовчуванням — рюкзак поточного персонажа.

<a name="entry-api-uo-emptycontainer-параметри"></a>
### Параметри

- `delay` — Перший обов'язковий параметр: затримка між переносами в мілісекундах. Наприклад 350 - 0,35 секунди. Використовуються цілі значення; негативні наводяться до 0. GrabDelay окремо до цієї затримки не додається. Остання пауза зберігається, щоб наступний рядок не обганяв останній запит.
- `source` — Другий необов'язковий параметр: serial вихідного контейнера, числове/hex-рядок або збережене ім'я об'єкта. Підтримуються lastobject, lastcontainer, lasttarget, lastcorpse, backpack/my. Якщо параметр відсутній або дорівнює 0, з'являється приціл. Виберіть предмет-контейнер чи труп; Esc скасовує дію.
- `destination` — третій необов’язковий параметр: serial або збережене ім’я контейнера призначення. backpack/self/my вибирають рюкзак персонажа. receiving/catchbag вибирають установлений SetCatchBag контейнер (або рюкзак, якщо його не встановлено). lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus допустимі, якщо визначають доступний контейнер. Невідомий або не встановлений псевдонім спричиняє помилку. Якщо параметр не вказано, використовується рюкзак; налаштування receiving container не підміняє цей вибір. Контейнер призначення має існувати й відрізнятися від source. Земля/0 тут не є допустимим контейнером призначення.

<a name="entry-api-uo-emptycontainer-повернене-значення"></a>
### Повернене значення

int: 1, якщо джерело було непустим і для кожного вибраного прямого предмета вдалося надіслати запит перенесення; 0 при порожньому джерелі, скасуванні прицілу, неправильному призначенні, тайм-ауті завантаження або частковій/повній невдачі відправки. Це результат запитів клієнта, не гарантія підтвердженого спустошення сервером.

<a name="entry-api-uo-emptycontainer-поведінка"></a>
### Поведінка

- Точні форми: "EmptyContainer"(delay), "EmptyContainer"(delay, source), "EmptyContainer"(delay, source, destination). В ігровому чаті зі стандартним префіксом: emptycontainer 350; із скрипту: UO.EmptyContainer(350).
- При виборі прицілом команда чекає на вибір, скасування або аварійну зупинку. Клієнт продовжує оновлювати зображення та мережу. Esc не надсилає переносів, не використовує старий об'єкт і повертає 0. Якщо інший приціл замінив цей вибір, дія також скасовується.
- Якщо вміст ще не завантажений, клієнт відкриває джерело і чекає на відповідь сервера до 3000 мс. Прихований від клієнта вміст неможливо перенести без отримання сервера. Недоступна/занадто скриня або заборона сервера призводять до невдачі, а не до вибору іншого контейнера.
- Після отримання даних створюється перелік прямих предметів. Кожен стек переноситься повністю, за одним запитом захоплення та скидання. Вкладена сумка переноситься повністю; її вміст окремо не перебирається. Нові предмети, додані пізніше, не входять до поточного списку.
- Перед кожним запитом повторно перевіряється, що предмет у вихідному контейнері. Не можна вкласти контейнер у себе чи власного нащадка. Якщо курсор зайнятий іншим предметом, команда не скидає його з вашого імені.
- Відсутній контейнер призначення не замінюється на рюкзак. Результат 1 не означає, що сервер вжив усіх дій: за потреби перевірте вміст після оновлення сервера. Аварійна зупинка перериває очікування; вже надіслані дії не відкочуються.
- Невідоме збережене ім'я або неприпустимий формат аргументу викликає помилку API, а не повернення 0. Відрізняйте це від коректного serial відсутнього об'єкта: йому операція повертає 0.

<a name="entry-api-uo-emptycontainer-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-emptycontainer-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.EmptyContainer(350);
UO.Print("EmptyContainer: " + Convert.ToString(result));
```

<a name="entry-api-uo-emptycontainer-1-вибрати-скриню-чи-труп-прицілом-та-перенести-до-рюкзака--прямий-скрипт"></a>
#### 1. Вибрати скриню чи труп прицілом та перенести до рюкзака — прямий скрипт

**Параметри та порядок виконання:**

- Єдиний параметр delay = 350 задає інтервал 350 мс. source відсутня, тому з'являється приціл.
- destination також відсутня: вміст у рюкзак персонажа. Вибирайте сам контейнер/труп, а не один предмет усередині нього.
- sent отримує 1 або 0. Значення 0 поєднує скасування, порожнечу та невдачу; Подробиці також дивіться у журналі.

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-emptycontainer-2-з-відомої-скрині-до-рюкзака-без-прицілу--функція-сценарію"></a>
#### 2. З відомої скрині до рюкзака без прицілу — функція сценарію

**Параметри та порядок виконання:**

- delay=350; source - реальний serial скрині, замініть зразковий ID своїм. Приціл не з'являється.
- Третій параметр не вказано, тому destination=backpack. Всі типи прямих предметів та повні стеки включаються до перенесення.
- Print виводить клієнтський результат надсилання, не кількість предметів і не підтвердження сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var source = "0x40001234";
    var sent = UO.EmptyContainer(350, source);
    UO.Print("Client request result: " + Convert.ToString(sent));
    return null;
}
```

<a name="entry-api-uo-emptycontainer-3-між-двома-вибраними-контейнерами-клас-сценарію"></a>
#### 3. Між двома вибраними контейнерами клас сценарію

**Параметри та порядок виконання:**

- AddObject з одним параметром пропонує вибрати об'єкт та зберігає його ім'я. Два вибори виконуються послідовно.
- У EmptyContainer delay = 350; source=source_bag; destination=destination_bag. Третій параметр ставить конкретну сумку замість рюкзака.
- Імена повинні вказувати на різні контейнери. Скасований AddObject видаляє колишнє значення свого імені, тому стара сумка не використовується випадково.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.Print("Select source");
        UO.AddObject("source_bag");
        UO.Print("Select destination");
        UO.AddObject("destination_bag");
        var sent = UO.EmptyContainer(350, "source_bag", "destination_bag");
        UO.Print("Client request result: " + Convert.ToString(sent));
        return null;
    }
}
```

<a name="entry-api-uo-emptycontainer-4-з-останнього-відкритого-контейнера-в-задану-скриню---прямий-скрипт"></a>
#### 4. З останнього відкритого контейнера в задану скриню - прямий скрипт

**Параметри та порядок виконання:**

- delay = 500 - інтервал півсекунди. source=lastcontainer — останній контейнер, відкритий сервером цього клієнта.
- destination — явний ID вашої скрині; замініть приклад. lastcontainer та lastobject мають різний зміст: останній відкритий контейнер та останній використаний об'єкт.
- Перед запуском переконайтеся, що останнім відкрили саме джерело. Перенесення не відкриває його вкладені сумки рекурсивно.

```csharp
var destination = "0x40005678";
UO.EmptyContainer(500, "lastcontainer", destination);
```

<a name="entry-api-uo-emptycontainer-5-вибрати-джерело-прицілом-призначення-вказати-заздалегідь--функція-сценарію"></a>
#### 5. Вибрати джерело прицілом, призначення вказати заздалегідь – функція сценарію

**Параметри та порядок виконання:**

- delay = 350; source=0 спеціально викликає приціл, зберігаючи можливість передати третій параметр.
- destination=storage вказує на заздалегідь збережену скриню. Після вибору джерела вміст переноситься туди.
- Esc повертає sent=0 без перенесення. Якщо storage невідомий або немає, інший контейнер автоматично не вибирається.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddObject("storage", "0x40005678");
    var sent = UO.EmptyContainer(350, 0, "storage");
    return null;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-emptycontainer-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-emptycontainer-uoemptycontainerdelay--uoemptycontainerany"></a>
#### `UO.EmptyContainer(delay)` — `UO.EmptyContainer(Any)`

**Параметри:** `delay` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<a name="entry-api-uo-emptycontainer-uoemptycontainerdelay-source--uoemptycontaineranyany"></a>
#### `UO.EmptyContainer(delay, source)` — `UO.EmptyContainer(Any,Any)`

**Параметри:** `delay` (Any), `source` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<a name="entry-api-uo-emptycontainer-uoemptycontainerdelay-source-destination--uoemptycontaineranyanyany"></a>
#### `UO.EmptyContainer(delay, source, destination)` — `UO.EmptyContainer(Any,Any,Any)`

**Параметри:** `delay` (Any), `source` (Any), `destination` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-energyresist"></a>

[Українська](UO-Commands-07#entry-api-uo-energyresist) · [Русский](RU-UO-Commands-07#entry-api-uo-energyresist) · [English](EN-UO-Commands-05#entry-api-uo-energyresist) · [Deutsch](DE-UO-Commands-06#entry-api-uo-energyresist) · [Français](FR-UO-Commands-06#entry-api-uo-energyresist) · [Italiano](IT-UO-Commands-06#entry-api-uo-energyresist) · [Español](ES-UO-Commands-06#entry-api-uo-energyresist) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-energyresist) · [日本語](JA-UO-Commands-06#entry-api-uo-energyresist) · [한국어](KO-UO-Commands-06#entry-api-uo-energyresist)

<a name="entry-api-uo-energyresist-uoenergyresist"></a>
## UO.EnergyResist

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-energyresist-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.EnergyResist();
```

Читає поле опору нинішнього персонажа: енергія.

<a name="entry-api-uo-energyresist-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-energyresist-повернене-значення"></a>
### Повернене значення

int - знакове значення статусу, -32768..32767 у моделі клієнта. Негативне значення зберігається. 0 буває реальним опором, відсутністю даних чи відсутнім/знищеним Player; GetResist також дає 0 для невідомого селектора Це не bool, ID, навички або межі опору. 1 означає один пункт, а чи не успішне виконання.

<a name="entry-api-uo-energyresist-поведінка"></a>
### Поведінка

- Команда не сприймає аргументів. Використовуйте точні сигнатури вище.
- Читання в ігровому потоці бере Player. EnergyResistance, якщо поточний Player існує і не знищений; інакше 0. Екіпірування не перебирається, бонуси не перераховуються, статус не запитується, очікування поновлення немає. Присутня примара не дорівнює знищеному Player.
- Стихійні поля приходять у розширеному CharacterStatus (0x11), type >= 4. Сама команда не перевіряє епоху сервера. Компактний/старий статус без цих полів залишає попередній кеш; у нового Player вихідно 0. Опір отрути не є прапор Poisoned; це також не навик Resisting Spells.
- CharacterStatus перевіряє обов'язкове тіло до зміни імені, здоров'я та власних характеристик, потім переводить кожне слово опору у знаковий Int16. Обрізане обов'язкове тіло не змінює попередні дані. Необов'язковий хвіст type 6 зберігає колишні правила; команди опорів не читають із нього максимальні межі.
- Кожен дзвінок читає локальні дані заново. Змінна зберігає знімок; окремі читання можуть отримати різні оновлення сервера. Ненульовий результат не перевіряє підключення. Нуль може бути значенням чи відсутністю даних.
- Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди. C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-energyresist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-energyresist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.EnergyResist();
UO.Print("EnergyResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-energyresist-1-вивести-збережене-значення---прямий-скрипт"></a>
#### 1. Вивести збережене значення - прямий скрипт

**Параметри та порядок виконання:**

- value зберігає результат одного дзвінка. Convert.ToString форматує число для журналу. Аргументів нема: читається свій персонаж.

```csharp
var value = UO.EnergyResist();
UO.Print("EnergyResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-energyresist-2-порівняти-два-знімки--функція-сценарію"></a>
#### 2. Порівняти два знімки – функція сценарію

**Параметри та порядок виконання:**

- Між before та after стоїть UO.Wait(500) мілісекунд; Відмінність може бути негативною. Проміжні оновлення можуть бути пропущені. Пауза відноситься, наприклад, не до затримки API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.EnergyResist();
    await Delay(500);
    var after = UO.EnergyResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-energyresist-3-повна-функція-перевірки-мінімального-опору--клас-сценарію"></a>
#### 3. Повна функція перевірки мінімального опору – клас сценарію

**Параметри та порядок виконання:**

- minimum = 50 - приклад вимоги, не межа клієнта. ResistanceAtLeast відкидає відсутній Player, читає одне значення і повертає bool: true або false за умовою value >= minimum. Сам опір не bool. Функцію повністю оголошено нижче.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.EnergyResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-energyresist-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-energyresist-uoenergyresist--uoenergyresist"></a>
#### `UO.EnergyResist()` — `UO.EnergyResist()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-E#helper-eb80d9c1ba6cced9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "energyresist": return new InjectionValue(bridge.EnergyResistance);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equip"></a>

[Українська](UO-Commands-07#entry-api-uo-equip) · [Русский](RU-UO-Commands-07#entry-api-uo-equip) · [English](EN-UO-Commands-05#entry-api-uo-equip) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equip) · [Français](FR-UO-Commands-06#entry-api-uo-equip) · [Italiano](IT-UO-Commands-06#entry-api-uo-equip) · [Español](ES-UO-Commands-06#entry-api-uo-equip) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equip) · [日本語](JA-UO-Commands-06#entry-api-uo-equip) · [한국어](KO-UO-Commands-06#entry-api-uo-equip)

<a name="entry-api-uo-equip-uoequip"></a>
## UO.Equip

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-equip-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Equip(object? layer, object? id);
```

Вдягає обраний предмет на вказаний шар свого персонажа.

<a name="entry-api-uo-equip-параметри"></a>
### Параметри

- `layer` — Номер шару, наприклад 1 — права рука, 2 — ліва. Equip та Unequip також приймають ім'я шару, наприклад "Rhand". WearItem використовує числовий шар. Шар повинен збігатися з wearable шаром предмета; це не graphic і не ID.
- `id` — ID конкретної завантаженої речі: ціле число, hex-рядок, "lasttarget" або ім'я AddObject. Це не type. Приклад з 0x0F5E спочатку шукає меч цього graphic і отримує його ID.

<a name="entry-api-uo-equip-повернене-значення"></a>
### Повернене значення

Числовий прапор int: 1 (умова виконана) - локальна операція прийнята, 0 (умова не виконано) - відмова. Це не підтвердження сервера, не ID і не кількість. Сервер може відмовити пізніше; перевіряйте фактичне екіпірування після відповіді.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-equip-поведінка"></a>
### Поведінка

- Потрібні завантажені предмети та вільна рука перетягування. При знятті потрібен справжній наплічник self: запасний GrabBag не використовується. Невідомі, знищені та невідповідні речі дають відмову. Чужі предмети не можна зняти через UnequipItems. Набір не є атомарною транзакцією.
- EquipItems/UnequipItems застосовують DressSpeed після прийнятої операції перед наступним елементом; Disarm/Undress – після кожного зайнятого шару. Зняття додатково дотримується DropDelay при прийнятому перенесенні. Однойменні налаштування інших runtime не змінюються; прискорення не скасовує обмеження сервера.
- Невірна форма виклику, невідоме ім'я шару або значення, що не переводиться в число, можуть викликати помилку скрипту замість 0. Знімок екіпірування містить лише завантажені дані. У помічнику ChangeAndConfirm layer=1 — права рука: для іншої речі передайте її реальний шар.
- [UO.EquipItems](UO-Commands-07#entry-api-uo-equipitems) · [UO.UnequipItems](UO-Commands-30#entry-api-uo-unequipitems) · [UO.DressSpeed](UO-Commands-06#entry-api-uo-dressspeed) · [UO.DropDelay](UO-Commands-06#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](UO-Commands-24#entry-api-uo-objatlayerex)

<a name="entry-api-uo-equip-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-equip-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

```csharp
int item = UO.LastTarget();
if (item != 0)
    UO.Print("Accepted flag: " + UO.Equip(1, item));
```

<a name="entry-api-uo-equip-1-equip--один-вибраний-предмет-або-шар--прямий-скрипт"></a>
#### 1. Equip — Один вибраний предмет або шар — прямий скрипт

**Параметри та порядок виконання:**

- Спочатку виберіть потрібну річ у грі: lasttarget - її ID. У прикладі Equip/WearItem шар 1 вимагає зброю правої руки. Unequip(1) знімає праву руку; Disarm/Undress працюють зі своїми фіксованими шарами. Після відмови немає автоматичних повторів.

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.Equip(1, item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equip-2-equip--два-предмети-та-збережені-id--функція-сценарію"></a>
#### 2. Equip — Два предмети та збережені ID — функція сценарію

**Параметри та порядок виконання:**

- Для надягання 0x0F5E — приклад меча, 0x1B76 — приклад щита. FindType шукає їх серед завантажених речей рюкзака, ASC перетворює повернутий hex-ID. Для зняття читаються власні поточні верстви. Якщо потрібної речі нема, сценарій завершується. Масив зберігає два ID; кожен предмет переноситься цілком.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = Asc(UO.FindType(0x0F5E, -1, "backpack"), 0);
    var second = Asc(UO.FindType(0x1B76, -1, "backpack"), 0);
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    var firstOk = UO.Equip(1, first);
    var secondOk = UO.Equip(2, second);
    return firstOk != 0 && secondOk != 0;
    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equip-3-equip--повна-функція-з-обмеженим-очікуванням--клас-сценарію"></a>
#### 3. Equip — Повна функція з обмеженим очікуванням — клас сценарію

**Параметри та порядок виконання:**

- ChangeAndConfirm виконує команду один раз. Потім до ?20? раз перевіряє фактичний стан з паузою ?100? мс. 1 — перевірка побачила очікуваний стан, 0 — відмова або очікування. Це результат нашого помічника, не нова вбудована команда. Сам виклик операції також може зайняти час.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var item = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(item == 0))
        {
            return 0;
        }

        return ChangeAndConfirm(1, item);
        return null;
    }

    dynamic ChangeAndConfirm(dynamic layer, dynamic item)
    {
        if (Truth(item == 0))
        {
            return 0;
        }

        if (!(Truth(UO.Equip(layer, item))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == item))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equip-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-equip-uoequiplayer-id--uoequipanyany"></a>
#### `UO.Equip(layer, id)` — `UO.Equip(Any,Any)`

**Параметри:** `layer` (Any/String), `id` (Any/Integer/String)

**Результат:** `int` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-D#helper-de65dd14de7e6575).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(Arg(0), Arg(1))`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "equip":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Equip(Text(0), Arg(1)) : bridge.Equip(Arg(0), Arg(1)));
```

<a name="entry-api-uo-equip-uoequiplayer-id--uoequipstringinteger"></a>
#### `UO.Equip(layer, id)` — `UO.Equip(String,Integer)`

**Параметри:** `layer` (Any/String), `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](Runtime-Helpers-9#helper-9d5e9b97e85974f0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(ConvertLayer(layer), id)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](Runtime-Helpers-6#helper-690790caec713dac): `ConvertLayer(layer)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Equip(string layer, int id) => bridge.Equip(ConvertLayer(layer), id);
```

<a name="entry-api-uo-equip-uoequiplayer-id--uoequipstringstring"></a>
#### `UO.Equip(layer, id)` — `UO.Equip(String,String)`

**Параметри:** `layer` (Any/String), `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](Runtime-Helpers-F#helper-fc00d50d9cab870e).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(layer, GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Equip(string layer, string id) => Equip(layer, GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equipdressset"></a>

[Українська](UO-Commands-07#entry-api-uo-equipdressset) · [Русский](RU-UO-Commands-07#entry-api-uo-equipdressset) · [English](EN-UO-Commands-05#entry-api-uo-equipdressset) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equipdressset) · [Français](FR-UO-Commands-06#entry-api-uo-equipdressset) · [Italiano](IT-UO-Commands-06#entry-api-uo-equipdressset) · [Español](ES-UO-Commands-06#entry-api-uo-equipdressset) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equipdressset) · [日本語](JA-UO-Commands-06#entry-api-uo-equipdressset) · [한국어](KO-UO-Commands-06#entry-api-uo-equipdressset)

<a name="entry-api-uo-equipdressset-uoequipdressset"></a>
## UO.EquipDressSet

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-equipdressset-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.EquipDressSet();
```

Альтернативне ім'я DressSavedSet: відновлює той самий безіменний набір одягу.

<a name="entry-api-uo-equipdressset-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-equipdressset-повернене-значення"></a>
### Повернене значення

Практично Числовий прапор int: 1 (умова виконано) - всі необхідні запити локально прийняті або необхідні шари вже збіглися; 0 (умова не виконана) - набору немає, з'єднання немає або хоча б один запит відхилено. Зареєструватись object? допускає цей int. Це не ID, не кількість одягнених речей і не підтвердження сервера.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-equipdressset-поведінка"></a>
### Поведінка

- Одяг: шари 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Зброя: тільки 1 та 2. Волосся, борода, рюкзак, тварина та банк у ці набори не входять.
- Записуються конкретні serial вже завантажених речей у своїх шарах. Повторне збереження того самого імені замінює запис. Порожні шари теж мають сенс: при відновленні відповідний шар буде звільнений у власний рюкзак. Тому збережений повністю порожній набір знімає речі своїх прошарків.
- Набір зберігається в стані runtime. Сам виклик не створює файл і не гарантує перенесення набору в інший профіль або новий timer. Спочатку збережіть потрібний набір у стані. Завантаження/збереження загального стану клієнта – окремий механізм.
- Точний збіг поточного та збереженого ID пропускається без повторного use/підняття. Зникла річ не замінюється схожим type. Помилка однієї операції не скасовує успішні та не заважає спробам інших; автоматичного відкату немає. Потрібні з'єднання та завантажені речі. Під час зняття використовується справжній рюкзак.
- UO.Set("equipfordress", 0) вибирає запит використання предмета (початковий режим); ненульове значення – pickup/equip. Потрібний wearable-шар перевіряється в обох режимах. Вже одягнена річ не перемикається повторним використанням. DressSpeed діє після прийнятого запиту, зняття додатково дотримується DropDelay.
- Dress і Arm мають тип результату null навіть у разі відмови. Повідомлення про прийняття запитів не означає підтвердження сервером. Якщо продовження залежить від надягання, перевіряйте фактичні шари з обмеженим очікуванням.
- [UO.SetDress](UO-Commands-27#entry-api-uo-setdress) · [UO.Dress](UO-Commands-06#entry-api-uo-dress) · [UO.DressSavedSet](UO-Commands-06#entry-api-uo-dresssavedset) · [UO.SetArm](UO-Commands-26#entry-api-uo-setarm) · [UO.Arm](UO-Commands-02#entry-api-uo-arm) · [UO.DressSpeed](UO-Commands-06#entry-api-uo-dressspeed)

<a name="entry-api-uo-equipdressset-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-equipdressset-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.EquipDressSet();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-equipdressset-1-пряме-використання--прямий-скрипт"></a>
#### 1. Пряме використання – прямий скрипт

**Параметри та порядок виконання:**

- Потрібний набір повинен бути збережений раніше у тому ж стані runtime. Не викликайте SetDress/SetArm безпосередньо перед кожним відновленням: це перепише ціль поточними речами.

```csharp
return UO.EquipDressSet();
```

<a name="entry-api-uo-equipdressset-2-імена-та-режим-запиту--функція-сценарію"></a>
#### 2. Імена та режим запиту – функція сценарію

**Параметри та порядок виконання:**

- Ненульовий equipfordress вибирає pickup/equip; 350 - мілісекунди DressSpeed. Ці настройки залишаються в runtime після прикладу. Зняття та надягання вирішує сервер.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    return UO.EquipDressSet();
    return null;
}
```

<a name="entry-api-uo-equipdressset-3-повний-допоміжний-сценарій---клас-сценарію"></a>
#### 3. Повний допоміжний сценарій - клас сценарію

**Параметри та порядок виконання:**

- lasttarget — ID речі, яка повинна входити до заздалегідь збереженого набору. Контрольний шар 3 означає взуття, 1 - Праву руку. AwaitSlot робить до 20 перевірок з паузою 100 мс і не повторює команду. Це підтверджує лише вибрану річ не весь набір.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        if (!(Truth(UO.EquipDressSet())))
        {
            return 0;
        }

        return AwaitSlot(3, expected);
        return null;
    }

    dynamic AwaitSlot(dynamic layer, dynamic expected)
    {
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == expected))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equipdressset-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-equipdressset-uoequipdressset--uoequipdressset"></a>
#### `UO.EquipDressSet()` — `UO.EquipDressSet()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-2#helper-2cda8d429a6a3bed).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "dresssavedset":

                case "equipdressset": return new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equipitems"></a>

[Українська](UO-Commands-07#entry-api-uo-equipitems) · [Русский](RU-UO-Commands-07#entry-api-uo-equipitems) · [English](EN-UO-Commands-05#entry-api-uo-equipitems) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equipitems) · [Français](FR-UO-Commands-06#entry-api-uo-equipitems) · [Italiano](IT-UO-Commands-06#entry-api-uo-equipitems) · [Español](ES-UO-Commands-06#entry-api-uo-equipitems) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equipitems) · [日本語](JA-UO-Commands-06#entry-api-uo-equipitems) · [한국어](KO-UO-Commands-06#entry-api-uo-equipitems)

<a name="entry-api-uo-equipitems-uoequipitems"></a>
## UO.EquipItems

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-equipitems-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.EquipItems(object? items);
```

Одягає один предмет або масив предметів. Шар кожної речі визначається за її wearable-даними, тому річ можна надіти з рюкзака.

<a name="entry-api-uo-equipitems-параметри"></a>
### Параметри

- `items` — Обов'язковий ID або масив ID предметів. Елементи масиву - числа або числові hex-рядки. Поодинокий аргумент також приймає "lasttarget"/ім'я AddObject. Для масиву використовуйте оголошення змінної items[1] для двох елементів з індексами 0 та 1. Передаються речі, а не номери шарів і не type.

<a name="entry-api-uo-equipitems-повернене-значення"></a>
### Повернене значення

Числовий прапор int: 1 (умова виконана) - локальна операція прийнята, 0 (умова не виконано) - відмова. Це не підтвердження сервера, не ID і не кількість. Сервер може відмовити пізніше; перевіряйте фактичне екіпірування після відповіді.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-equipitems-поведінка"></a>
### Поведінка

- Потрібні завантажені предмети та вільна рука перетягування. При знятті потрібен справжній наплічник self: запасний GrabBag не використовується. Невідомі, знищені та невідповідні речі дають відмову. Чужі предмети не можна зняти через UnequipItems. Набір не є атомарною транзакцією.
- EquipItems/UnequipItems застосовують DressSpeed після прийнятої операції перед наступним елементом; Disarm/Undress – після кожного зайнятого шару. Зняття додатково дотримується DropDelay при прийнятому перенесенні. Однойменні налаштування інших runtime не змінюються; прискорення не скасовує обмеження сервера.
- Невірна форма виклику, невідоме ім'я шару або значення, що не переводиться в число, можуть викликати помилку скрипту замість 0. Знімок екіпірування містить лише завантажені дані. У помічнику ChangeAndConfirm layer=1 — права рука: для іншої речі передайте її реальний шар.
- Для масиву 1 означає, що прийнято всі перелічені операції; при будь-якій відмові повертається 0. Інші елементи все одно обробляються, відкату немає. Порожній масив дає 1 без дій. Disarm/Undress дають 1 також при вже порожніх потрібних шарах; часткова відмова дає 0.
- [UO.EquipItems](UO-Commands-07#entry-api-uo-equipitems) · [UO.UnequipItems](UO-Commands-30#entry-api-uo-unequipitems) · [UO.DressSpeed](UO-Commands-06#entry-api-uo-dressspeed) · [UO.DropDelay](UO-Commands-06#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](UO-Commands-24#entry-api-uo-objatlayerex)

<a name="entry-api-uo-equipitems-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-equipitems-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.EquipItems(UO.LastTarget());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-equipitems-1-equipitems--один-вибраний-предмет-або-шар--прямий-скрипт"></a>
#### 1. EquipItems — Один вибраний предмет або шар — прямий скрипт

**Параметри та порядок виконання:**

- Спочатку виберіть потрібну річ у грі: lasttarget - її ID. У прикладі Equip/WearItem шар 1 вимагає зброю правої руки. Unequip(1) знімає праву руку; Disarm/Undress працюють зі своїми фіксованими шарами. Після відмови немає автоматичних повторів.

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.EquipItems(item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equipitems-2-equipitems--два-предмети-та-збережені-id--функція-сценарію"></a>
#### 2. EquipItems — Два предмети та збережені ID — функція сценарію

**Параметри та порядок виконання:**

- Для надягання 0x0F5E — приклад меча, 0x1B76 — приклад щита. FindType шукає їх серед завантажених речей рюкзака, ASC перетворює повернутий hex-ID. Для зняття читаються власні поточні верстви. Якщо потрібної речі нема, сценарій завершується. Масив зберігає два ID; кожен предмет переноситься цілком.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = Asc(UO.FindType(0x0F5E, -1, "backpack"), 0);
    var second = Asc(UO.FindType(0x1B76, -1, "backpack"), 0);
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    dynamic[] items = new dynamic[checked((int)(1) + 1)];
    items[0] = first;
    items[1] = second;
    return UO.EquipItems(items);
    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equipitems-3-equipitems--повна-функція-з-обмеженим-очікуванням--клас-сценарію"></a>
#### 3. EquipItems — Повна функція з обмеженим очікуванням — клас сценарію

**Параметри та порядок виконання:**

- ChangeAndConfirm виконує команду один раз. Потім до ?20? раз перевіряє фактичний стан з паузою ?100? мс. 1 — перевірка побачила очікуваний стан, 0 — відмова або очікування. Це результат нашого помічника, не нова вбудована команда. Сам виклик операції також може зайняти час.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var item = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(item == 0))
        {
            return 0;
        }

        return ChangeAndConfirm(1, item);
        return null;
    }

    dynamic ChangeAndConfirm(dynamic layer, dynamic item)
    {
        if (Truth(item == 0))
        {
            return 0;
        }

        if (!(Truth(UO.EquipItems(item))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == item))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equipitems-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-equipitems-uoequipitemsitems--uoequipitemsany"></a>
#### `UO.EquipItems(items)` — `UO.EquipItems(Any)`

**Параметри:** `items` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-6#helper-6abed0424b1dcdf9).
- [`InjectionScript.Runtime.InjectionApiUO.ChangeEquipmentItems`](Runtime-Helpers-5#helper-5f5c00389279fed9): `ChangeEquipmentItems(ArrayArg(0), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "equipitems":

                    return new InjectionValue(ChangeEquipmentItems(ArrayArg(0), true));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equiplastweapon"></a>

[Українська](UO-Commands-07#entry-api-uo-equiplastweapon) · [Русский](RU-UO-Commands-07#entry-api-uo-equiplastweapon) · [English](EN-UO-Commands-05#entry-api-uo-equiplastweapon) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equiplastweapon) · [Français](FR-UO-Commands-06#entry-api-uo-equiplastweapon) · [Italiano](IT-UO-Commands-06#entry-api-uo-equiplastweapon) · [Español](ES-UO-Commands-06#entry-api-uo-equiplastweapon) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equiplastweapon) · [日本語](JA-UO-Commands-06#entry-api-uo-equiplastweapon) · [한국어](KO-UO-Commands-06#entry-api-uo-equiplastweapon)

<a name="entry-api-uo-equiplastweapon-uoequiplastweapon"></a>
## UO.EquipLastWeapon

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-equiplastweapon-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.EquipLastWeapon();
```

Запитує повторне екіпірування останніх збережених предметів правої та лівої руки.

<a name="entry-api-uo-equiplastweapon-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-equiplastweapon-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="entry-api-uo-equiplastweapon-поведінка"></a>
### Поведінка

- Bridge зберігає _lastRightHand та _lastLeftHand. Ненульовий правий serial передається Equip(OneHanded), ненульовий лівий - Equip(TwoHanded). Порожні записи пропускаються. Це два можливі запити, а не підтверджене атомарне відновлення сервером.

<a name="entry-api-uo-equiplastweapon-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-equiplastweapon-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.EquipLastWeapon");
UO.EquipLastWeapon();
```

<a name="entry-api-uo-equiplastweapon-1-відновити-зброю--прямий-скрипт"></a>
#### 1. Відновити зброю – прямий скрипт

**Параметри та порядок виконання:**

- Використовуються лише збережені bridge serial рук.

```csharp
UO.EquipLastWeapon();
```

<a name="entry-api-uo-equiplastweapon-2-якщо-є-підключення---функція-скрипта"></a>
#### 2. Якщо є підключення - функція скрипта

**Параметри та порядок виконання:**

- Перевірка з'єднання виконується перед надсиланням запитів.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.EquipLastWeapon();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equiplastweapon-3-процедура-відновлення--клас-сценарію"></a>
#### 3. Процедура відновлення – клас сценарію

**Параметри та порядок виконання:**

- Повністю оголошений helper викликає одне відновлення набору рук.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        RestoreWeapons();
        return null;
    }

    void RestoreWeapons()
    {
        UO.EquipLastWeapon();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equiplastweapon-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-equiplastweapon-uoequiplastweapon--uoequiplastweapon"></a>
#### `UO.EquipLastWeapon()` — `UO.EquipLastWeapon()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-D#helper-defb9d7b84fbdaf5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EquipLastWeapon`](Runtime-Helpers-2#helper-21164259d1e26d57): `bridge.EquipLastWeapon()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "equiplastweapon": bridge.EquipLastWeapon(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equipt"></a>

[Українська](UO-Commands-07#entry-api-uo-equipt) · [Русский](RU-UO-Commands-07#entry-api-uo-equipt) · [English](EN-UO-Commands-05#entry-api-uo-equipt) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equipt) · [Français](FR-UO-Commands-06#entry-api-uo-equipt) · [Italiano](IT-UO-Commands-06#entry-api-uo-equipt) · [Español](ES-UO-Commands-06#entry-api-uo-equipt) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equipt) · [日本語](JA-UO-Commands-06#entry-api-uo-equipt) · [한국어](KO-UO-Commands-06#entry-api-uo-equipt)

<a name="entry-api-uo-equipt-uoequipt"></a>
## UO.EquipT

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-equipt-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.EquipT(object? layer, object? @type);
int UO.Equipt(object? layer, object? @type);
```

<a name="entry-api-uo-equipt-параметри"></a>
### Параметри

- `layer` — Шар екіпірування. Рядок "Rhand" - права рука (1), "Lhand" - ліва рука (2); числовий номер також допустимо. Усі імена, що розпізнаються, наведені в таблиці шарів. Рядок "1" не замінює число 1: невідоме рядкове ім'я викликає помилку. Вибирайте реальний прошарок самої речі: команда не змінює її допустимий слот.
- `type` - Один graphic предмета, наприклад 0x0F51 - кинжал. Це не serial конкретної речі та не graphic тіла mobile. Число або числове hex-рядок. Колір не встановлюється: шукається будь-який hue; пошук рекурсивно включає завантажені вкладені контейнери рюкзака. -1/0xFFFF як wildcard пошуку тут практично непотрібні для вибору зброї: буде взята перша річ, яка може не відповідати шару.

<a name="entry-api-uo-equipt-повернене-значення"></a>
### Повернене значення

void: ця C#-форма не повертає значення. Не надавайте її виклик змінній і не використовуйте його в if. Для перевірки прийняття запиту з двома цілими аргументами використовуйте UO.Equipt. В обох випадках фактичне екіпірування після відповіді сервера перевіряйте через ObjAtLayer та GetType.

<a name="entry-api-uo-equipt-поведінка"></a>
### Поведінка

- Обидва аргументи є обов'язковими. Спочатку FindType шукає річ у рюкзаку, потім Equip перевіряє її придатність. Пошук оновлює загальні результати FindItem/FindCount/GetFoundItems. При кількох збігах вибирається перша потрібна для пошуку річ; окремого вибору за якістю, hue чи імені немає.
- Клієнт перевіряє wearable-прапор, фактичний шар речі (1..29) та можливість підняти її. Предмет має бути завантажений. Сервер додатково вирішує, чи дозволено його надіти; прийнятий локальний запит не доводить успіху.
- За відсутності речі форма void виводить повідомлення No item found; числова форма повертає 0. При необхідності підібрати конкретну річ за кольором/serial використовуйте окремі FindType та Equip. [UO.Equip](UO-Commands-07#entry-api-uo-equip) приймає ID знайденої речі.
- В очікуванні відповіді не запускайте одночасно інше перенесення предметів. Перевіряйте зміну шару, а не повторюйте дію нескінченно.

<a name="entry-api-uo-equipt-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-equipt-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.EquipT");
UO.EquipT("Rhand", 0x0F51);
```

<a name="entry-api-uo-equipt-1-одягніть-кинджал-за-назвою-рядкового-шару---прямий-сценарій"></a>
#### 1. Одягніть кинджал за назвою рядкового шару - прямий сценарій

**Параметри та порядок виконання:**

- Рядок Rhand вибирає шар правої руки. Кинжал має бути доступний у завантаженому рюкзаку. Колір будь-який; кількість аргументів завжди два.

```csharp
if (Truth(UO.Connected()))
{
    UO.EquipT("Rhand", 0x0F51);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equipt-2-обробити-відмову-числової-форми--функція-сценарію"></a>
#### 2. Обробити відмову числової форми – функція сценарію

**Параметри та порядок виконання:**

- 1 - шар, 0x0F51 - type. Рядкова C#-форма EquipT повертає void; прийняття запиту за результатом перевірити не можна. 300 мс - коротке очікування прикладу; відсутність речі після нього не доводить остаточну відмову сервера.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.EquipT("Rhand", 0x0F51);
    await Delay(300);
    var worn = UO.ObjAtLayer(1);
    if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
    {
        UO.AddObject("equipped_dagger", worn);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equipt-3-повна-функція-одягнути-та-дочекатися-потрібного-type--клас-сценарію"></a>
#### 3. Повна функція: одягнути та дочекатися потрібного type – клас сценарію

**Параметри та порядок виконання:**

- timeoutMs=2000 задає максимум очікування в мілісекундах. Перевірка кожні 50 мс не надсилає повторне екіпірування. true цієї функції користувача означає, що клієнт вже бачить потрібний type на шарі; це сильніша перевірка, ніж повертається Equipt прийняття запиту.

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
        if (Truth(UO.Connected()) && !(Truth(await EnsureDagger(2000))))
        {
            UO.Print("Dagger was not confirmed within the timeout");
        }

        return null;
    }

    async Task<dynamic> EnsureDagger(dynamic timeoutMs)
    {
        var worn = UO.ObjAtLayer(1);
        if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
        {
            return true;
        }

        UO.EquipT("Rhand", 0x0F51);
        var started = Now();
        while (Truth(Now() - started < timeoutMs))
        {
            await Delay(50);
            worn = UO.ObjAtLayer(1);
            if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
            {
                return true;
            }
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equipt-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-equipt-uoequiptlayer-type--uoequiptanyany"></a>
#### `UO.EquipT(layer, type)` — `UO.EquipT(Any,Any)`

**Параметри:** `layer` (Any), `type` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.EquipT`](Runtime-Helpers-1#helper-13b8a975b4fcde7d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), -1, bridge.Backpack, -1, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No item found.")`.
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(layer.String, obj)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(NumberConversions.ToInt(layer), obj)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(layer)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void EquipT(InjectionValue layer, InjectionValue type)

        {

            var obj = bridge.FindType(ResolveType(type), -1, bridge.Backpack, -1, true);

            if (obj == 0)

            {

                SystemMessage("No item found.");

                return;

            }



            if (layer.Kind == InjectionValueKind.String)

                Equip(layer.String, obj);

            else

                bridge.Equip(NumberConversions.ToInt(layer), obj);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equipt-integer"></a>

[Українська](UO-Commands-07#entry-api-uo-equipt-integer) · [Русский](RU-UO-Commands-07#entry-api-uo-equipt-integer) · [English](EN-UO-Commands-05#entry-api-uo-equipt-integer) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equipt-integer) · [Français](FR-UO-Commands-06#entry-api-uo-equipt-integer) · [Italiano](IT-UO-Commands-06#entry-api-uo-equipt-integer) · [Español](ES-UO-Commands-06#entry-api-uo-equipt-integer) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equipt-integer) · [日本語](JA-UO-Commands-06#entry-api-uo-equipt-integer) · [한국어](KO-UO-Commands-06#entry-api-uo-equipt-integer)

<a name="entry-api-uo-equipt-integer-uoequipt"></a>
## UO.Equipt

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-equipt-integer-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Equipt(object? layer, object? @type);
```

<a name="entry-api-uo-equipt-integer-параметри"></a>
### Параметри

- `layer` / layer - цілий номер шару екіпірування. Права рука - 1, ліва - 2. Вибирайте реальний слот речі.
- `type` / type - цілий graphic предмета, наприклад 0x0F51 для кинджала. Це не serial. Шукається будь-який hue у завантаженому вмісті рюкзака та вкладених контейнерів.

<a name="entry-api-uo-equipt-integer-повернене-значення"></a>
### Повернене значення

Ця C#-форма повертає int: 1, якщо клієнт прийняв запит екіпіровки, інакше 0. Передавайте два цілих числа (номер шару та graphic); Рядкові значення вибирають інший контракт runtime і не підходять для цієї форми. Виклик не чекає на підтвердження сервера. Для рядкового імені шару використовуйте [UO.EquipT](UO-Commands-07#entry-api-uo-equipt), яка повертає void.

<a name="entry-api-uo-equipt-integer-поведінка"></a>
### Поведінка

- Обидва аргументи є обов'язковими. Спочатку FindType шукає річ у рюкзаку, потім Equip перевіряє її придатність. Пошук оновлює загальні результати FindItem/FindCount/GetFoundItems. При кількох збігах вибирається перша потрібна для пошуку річ; окремого вибору за якістю, hue чи імені немає.
- Клієнт перевіряє wearable-прапор, фактичний шар речі (1..29) та можливість підняти її. Предмет має бути завантажений. Сервер додатково вирішує, чи дозволено його надіти; прийнятий локальний запит не доводить успіху.
- За відсутності речі форма null виводить повідомлення No item found; числова форма повертає 0. При необхідності підібрати конкретну річ за кольором/serial використовуйте окремі FindType та Equip. [UO.Equip](UO-Commands-07#entry-api-uo-equip) приймає ID знайденої речі.
- В очікуванні відповіді не запускайте одночасно інше перенесення предметів. Перевіряйте зміну шару, а не повторюйте дію нескінченно.

<a name="entry-api-uo-equipt-integer-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-equipt-integer-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Equipt(1, 0x0F51);
UO.Print("Equipt: " + Convert.ToString(result));
```

<a name="entry-api-uo-equipt-integer-1-запросити-екіпірування-кинджала-по-graphic---прямий-скрипт"></a>
#### 1. Запросити екіпірування кинджала по graphic - прямий скрипт

**Параметри та порядок виконання:**

- Обидва аргументи – цілі числа: шар 1 та graphic кинджала. Значення 1 підтверджує прийняття запиту клієнтом, а не сервером.

```csharp
int accepted = UO.Equipt(1, 0x0F51);
UO.Print(accepted != 0 ? "Equip request accepted locally" : "Equip request not accepted");
```

<a name="entry-api-uo-equipt-integer-2-перевірити-слот-після-запиту--функція-сценарію"></a>
#### 2. Перевірити слот після запиту – функція сценарію

**Параметри та порядок виконання:**

- Очікування не замінює перевірку: читається фактична річ на шарі. Скрипт не повторює перенесення нескінченно.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int accepted = UO.Equipt(1, 0x0F51);
    if (accepted == 0)
        return false;
    await WaitAsync(300);
    int worn = UO.ObjAtLayer(1);
    return worn != 0 && UO.GetType(worn) == 0x0F51;
    return null;
}
```

<a name="entry-api-uo-equipt-integer-3-одягти-лише-за-відсутності-потрібного-предмета--клас-сценарію"></a>
#### 3. Одягти лише за відсутності потрібного предмета — клас сценарію

**Параметри та порядок виконання:**

- Спочатку перевіряється поточне екіпірування; після одного запиту перевірка обмежена двадцятьма спробами.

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
        return await EnsureDagger();
        return null;
    }

    async Task<bool> EnsureDagger()
    {
        int current = UO.ObjAtLayer(1);
        if (current != 0 && UO.GetType(current) == 0x0F51)
            return true;
        if (UO.Equipt(1, 0x0F51) == 0)
            return false;
        for (int attempt = 0; attempt < 20; attempt++)
        {
            await WaitAsync(100);
            current = UO.ObjAtLayer(1);
            if (current != 0 && UO.GetType(current) == 0x0F51)
                return true;
        }

        return false;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equipt-integer-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-equipt-integer-uoequiptlayer-type--uoequiptintegerinteger"></a>
#### `UO.Equipt(layer, type)` — `UO.Equipt(Integer,Integer)`

**Параметри:** `layer` (Integer), `type` (Integer)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Equipt`](Runtime-Helpers-1#helper-1f0eda73e8f5ca13).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(type, -1, bridge.Backpack, -1, true)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(layer, item)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Equipt(int layer, int type)

        {

            int item = bridge.FindType(type, -1, bridge.Backpack, -1, true);

            return item == 0 ? 0 : bridge.Equip(layer, item);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-exec"></a>

[Українська](UO-Commands-07#entry-api-uo-exec) · [Русский](RU-UO-Commands-07#entry-api-uo-exec) · [English](EN-UO-Commands-06#entry-api-uo-exec) · [Deutsch](DE-UO-Commands-06#entry-api-uo-exec) · [Français](FR-UO-Commands-06#entry-api-uo-exec) · [Italiano](IT-UO-Commands-06#entry-api-uo-exec) · [Español](ES-UO-Commands-06#entry-api-uo-exec) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-exec) · [日本語](JA-UO-Commands-06#entry-api-uo-exec) · [한국어](KO-UO-Commands-06#entry-api-uo-exec)

<a name="entry-api-uo-exec-uoexec"></a>
## UO.Exec

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-exec-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Exec(object? parameters);
```

Виконує текстову ігрову команду або запускає зареєстрований C#-делегат або завантажений C#-файл.

<a name="entry-api-uo-exec-параметри"></a>
### Параметри

- `parameters` - рядок команди: наприклад "useskill Hiding", "exec Worker 42" або "exec Child.csx::Main 'north gate' 42". Вираз C# на зразок 2+3 всередині рядка автоматично не обчислюється.

<a name="entry-api-uo-exec-повернене-значення"></a>
### Повернене значення

void: результату немає. Повернення керування не означає закінчення запуску або підтвердження ігрової дії сервером.

<a name="entry-api-uo-exec-поведінка"></a>
### Поведінка

Значення `UO.FunRunning(name) == 0` також можливе одразу після запиту скасування. Воно не означає, що блок `finally` попереднього callback уже завершився. Повторний `CallSub` або `Exec` того самого локального імені пропускається, поки попередній обробник фактично не завершить роботу.

- Спочатку перевіряється локальний реєстр RegisterRoutine. Підтримуються Name args, "exec Name args" та "_exec Name args". Делегат отримує string[]: аргумент 42 залишається рядком "42", а '00123' зберігає провідні нулі. Одинарні або подвійні лапки поєднують аргумент з пробілами; '' задає порожній рядок. Незакрита лапка викликає помилку. У цьому маршруті зворотний сліш зберігається буквально; не використовуйте синтаксис екранування C# усередині вже готового тексту команди.
- Локальний делегат запускається асинхронно. Для очікування його закінчення використовуйте FunRunning та WaitAsync. Повторний запуск активного імені не створює копію та не знімає паузу. Помилка помічника передається основному скрипту на контрольній точці.
- Явно завантажені файлові входи запускаються поточним менеджером із власним Args та часом життя. Саме прийняття запиту запуску ще означає, що файл закінчив роботу.
- Прості ігрові команди передаються native-диспетчеру. Там зберігаються контракти параметрів відповідної UO-команди; Print/Msg/Say/ConsolePrint/TextPrint об'єднують залишок рядка в текст. Для точних C#-типів та виразів використовуйте прямий виклик на кшталт UO.UseSkill("Hiding"). Невідома команда, невідповідні аргументи або лапки можуть викликати виняток, що перехоплюється try/catch.
- Псевдонім консолі: sayu → Say, closeuo → CloseHandle, CountOnGround → CountGround, clearignorelist → IgnoreReset, canceltarget → CancelTarget, cancelmove → MoveOff.

<a name="entry-api-uo-exec-завантажені-c-файли"></a>
### Завантажені C#-файли

Крім локальних делегатів, поточний менеджер підтримує явно завантажені C#-входи з ключем на кшталт Child.csx::Main. SubExists та FunRunning приймають такий ключ; CallSub запускає файл без Args, а Exec("exec Child.csx::Main 'north gate' 42") передає Args. Ключ із пробілами полягає в лапки всередині Exec. Унікальне коротке ім'я припустимо, неоднозначне ім'я не вибирає випадкового файлу. Локальна реєстрація має пріоритет. Файловий запуск отримує власний контекст та час життя у поточному світі/менеджері; локальні делегати належать до виконання, яке їх зареєструвало.

<a name="entry-api-uo-exec-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-exec-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

```csharp
RegisterRoutine("Hello", () => UO.Print("Hello from a routine"));
UO.Exec("exec Hello");
while (UO.FunRunning("Hello") != 0) await WaitAsync(25);
```

<a name="entry-api-uo-exec-1-використовувати-обрану-навичку---прямий-скрипт"></a>
#### 1. Використовувати обрану навичку - прямий скрипт

**Параметри та порядок виконання:**

- Hiding - єдиний аргумент "UseSkill". При вході у світ клієнт надсилає запит використання навички; успіх приховування визначає сервер. Та ж операція прямим викликом: UO.UseSkill("Hiding").

```csharp
UO.Exec("useskill Hiding");
```

<a name="entry-api-uo-exec-2-надіслати-рядкову-мітку-локальній-процедурі--функція-сценарію"></a>
#### 2. Надіслати рядкову мітку локальній процедурі — функція сценарію

**Параметри та порядок виконання:**

- SelectSavedRoute визначено нижче та записує назву вибраного маршруту. Лапки навколо 00123 зберігають провідні нулі. Exec запускає зареєстрований делегат асинхронно. Цикл з FunRunning та WaitAsync явно очікує його закінчення, потім сценарій повертає рядок 00123. Це навчальне збереження імені, а чи не команда руху.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registration = RegisterRoutine("SelectSavedRoute", (Action<string[]>)(arguments =>
    {
        if (arguments.Length == 1)
            SelectSavedRoute(arguments[0]);
    }));
    UO.Exec("SelectSavedRoute '00123'");
    while (UO.FunRunning("SelectSavedRoute") != 0)
        await WaitAsync(25);
    return UO.GetGlobal("manual", "savedRoute");
    return null;
}

void SelectSavedRoute(dynamic name)
{
    UO.SetGlobal("manual", "savedRoute", name);
}
```

<a name="entry-api-uo-exec-3-запустити-окремого-спостерігача--клас-сценарію"></a>
#### 3. Запустити окремого спостерігача – клас сценарію

**Параметри та порядок виконання:**

- Запускайте цей C#-скрипт: RegisterRoutine пов'язує ім'я WeightWatch з оголошеною функцією поточного виконання. exec WeightWatch запускає три виміри ваги з інтервалом 1000 мс і не чекає їх завершення. Основний скрипт залишається активним, доки працює локальний помічник; помічник не має окремого індексу менеджера. Якщо завдання вже на паузі, повторний Exec її не відновлює.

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
        var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
        UO.Exec("exec WeightWatch");
        while (UO.FunRunning("WeightWatch") != 0)
            await WaitAsync(25);
        return null;
    }

    void WeightWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Weight: " + Convert.ToString(UO.Weight()));
            }

            UO.Wait(1000);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

<a name="entry-api-uo-exec-4-завантажити-скрипт-із-папки-з-пробілами--прямий-скрипт"></a>
#### 4. Завантажити скрипт із папки з пробілами — прямий скрипт

**Параметри та порядок виконання:**

- Замініть шлях існуючим C#-файлом зі своєю процедурою Main. startscript завантажує файл та запитує запуск Main. Лапки належать текстовій команді; зворотні сліші шляхи зберігаються. Помилки запуску дивіться в IDE, оскільки Exec не повертає підтвердження.

```csharp
UO.Exec("startscript 'C:\\UO Scripts\\Gather.csx'");
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-exec-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-exec-uoexecparameters--uoexecstring"></a>
#### `UO.Exec(parameters)` — `UO.Exec(String)`

**Параметри:** `parameters` (String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](Runtime-Helpers-2#helper-29a2deba6b49fe23).
- [`InjectionScript.Runtime.InjectionRuntime.Exec`](Runtime-Helpers-6#helper-6751cde95d7a6bca).
- [`InjectionScript.Runtime.InjectionRuntime.Tokenize`](Runtime-Helpers-5#helper-54572e913ee302db): `Tokenize(parameters)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exec`](Runtime-Helpers-6#helper-69fd37d20bf83ac7): `bridge.Exec(parts[1].Text)`.
- [`InjectionScript.Runtime.InjectionRuntime.TryHandleLegacyConsoleCommand`](Runtime-Helpers-4#helper-4f59834924636595): `TryHandleLegacyConsoleCommand(command, rawArguments)`.
- [`InjectionScript.Runtime.InjectionRuntime.NormalizeConsoleAlias`](Runtime-Helpers-C#helper-c203c9d1727f4137): `NormalizeConsoleAlias(command)`.
- [`InjectionScript.Runtime.InjectionRuntime.IsRemainderTextCommand`](Runtime-Helpers-0#helper-00d4e9f87cda2172): `IsRemainderTextCommand(command)`.
- [`InjectionScript.Runtime.InjectionRuntime.ToConsoleValue`](Runtime-Helpers-C#helper-c19541b157b986d7): `ToConsoleValue(token.Text)`.
- [`InjectionScript.Runtime.InjectionRuntime.CallNativeSubrutine`](Runtime-Helpers-6#helper-6deb2edd03db077c): `CallNativeSubrutine(command, args)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "Exec":
                var words = CommandWords(Convert.ToString(arguments[0]) ?? "");
                if (words.Length == 0) return false;
                int offset = words[0].Equals("exec", StringComparison.OrdinalIgnoreCase) || words[0].Equals("_exec", StringComparison.OrdinalIgnoreCase) ? 1 : 0;
                if (words.Length > offset && Exists(words[offset]))
                { Start(words[offset], words.Skip(offset + 1).ToArray()); return true; }
                if (words.Length > offset && events is ICSharpScriptHost scriptHost
                    && (offset == 1 || scriptHost.HasCSharpScript(words[offset])))
                {
                    string command = Convert.ToString(arguments[0]) ?? "";
                    if (words[0].Equals("_exec", StringComparison.OrdinalIgnoreCase)) command = "exec" + command.TrimStart()[5..];
                    scriptHost.ExecuteCSharpScript(command); return true;
                }
                return false;
```

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Exec(string parameters)
        {
            ConsoleToken[] parts = Tokenize(parameters).ToArray();
            if (parts.Length == 0)
                return;

            string command = parts[0].Text;
            if (command.Equals("exec", StringComparison.OrdinalIgnoreCase))
            {
                if (parts.Length != 2 || string.IsNullOrWhiteSpace(parts[1].Text))
                    throw new NativeSubrutineException("Usage: exec script_function");
                bridge.Exec(parts[1].Text);
                return;
            }

            ConsoleToken[] arguments = parts.Skip(1).ToArray();
            string[] rawArguments = arguments.Select(token => token.Text).ToArray();
            if (TryHandleLegacyConsoleCommand(command, rawArguments))
                return;

            command = NormalizeConsoleAlias(command);
            if (IsRemainderTextCommand(command) && rawArguments.Length > 0)
                arguments = new[] { new ConsoleToken(string.Join(" ", rawArguments), true) };
            else if (command.Equals("ColorPrint", StringComparison.OrdinalIgnoreCase) && rawArguments.Length > 1)
                arguments = new[] { arguments[0], new ConsoleToken(string.Join(" ", rawArguments.Skip(1)), true) };
            else if (command.Equals("CharPrint", StringComparison.OrdinalIgnoreCase) && rawArguments.Length > 2)
                arguments = new[] { arguments[0], arguments[1], new ConsoleToken(string.Join(" ", rawArguments.Skip(2)), true) };

            InjectionValue[] args = arguments.Select(token => token.Quoted
                ? new InjectionValue(token.Text) : ToConsoleValue(token.Text)).ToArray();
            CallNativeSubrutine(command, args);
        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-exists"></a>

[Українська](UO-Commands-07#entry-api-uo-exists) · [Русский](RU-UO-Commands-07#entry-api-uo-exists) · [English](EN-UO-Commands-06#entry-api-uo-exists) · [Deutsch](DE-UO-Commands-06#entry-api-uo-exists) · [Français](FR-UO-Commands-06#entry-api-uo-exists) · [Italiano](IT-UO-Commands-06#entry-api-uo-exists) · [Español](ES-UO-Commands-06#entry-api-uo-exists) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-exists) · [日本語](JA-UO-Commands-06#entry-api-uo-exists) · [한국어](KO-UO-Commands-06#entry-api-uo-exists)

<a name="entry-api-uo-exists-uoexists"></a>
## UO.Exists

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-exists-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Exists(object? id);
```

Перевіряє наявність невидаленого об’єкта в локальному світі клієнта.

<a name="entry-api-uo-exists-параметри"></a>
### Параметри

- `id` — Обов'язковий serial/ID конкретного об'єкта: int, hex-рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відкриває.

<a name="entry-api-uo-exists-повернене-значення"></a>
### Повернене значення

int 1 - serial зараз дозволяється в завантажений предмет або mobile. int 0 - об'єкт невідомий клієнту, видалений або аліас не встановлений. Це не відповідь сервера про існування об'єкта: предмет поза видимою областю може існувати на сервері і давати 0 тут.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-exists-поведінка"></a>
### Поведінка

- Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.
- Результат відноситься до моменту читання. Після UO.Wait або іншої дії об'єкт та його прапори можуть змінитися.

<a name="entry-api-uo-exists-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-exists-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Exists("backpack");
UO.Print("Exists: " + Convert.ToString(result));
```

<a name="entry-api-uo-exists-1-перевірити-чи-доступний-рюкзак--прямий-скрипт"></a>
#### 1. Перевірити, чи доступний рюкзак — прямий скрипт

**Параметри та порядок виконання:**

- Аргумент backpack - аліас serial рюкзак власного персонажа.
- 1 не означає, що вміст рюкзака вже повністю отриманий або він відкритий.

```csharp
var present = UO.Exists("backpack");
if (Truth(present))
{
    UO.Print("Backpack is loaded");
}
else
{
    UO.Print("Backpack is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-exists-2-повторно-перевірити-збережений-serial---функція-сценарію"></a>
#### 2. Повторно перевірити збережений serial - функція сценарію

**Параметри та порядок виконання:**

- target зберігає конкретний serial. Нове значення lasttarget не підмінить його.
- Після паузи 500 мс об'єкт міг залишити видимість, тому перевірка виконується заново.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    await Delay(500);
    if (Truth(UO.Exists(target)))
    {
        UO.Print(UO.GetName(target));
    }
    else
    {
        UO.Print("Saved target is no longer loaded");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-exists-3-відрізнити-форматування-id-від-наявності-обєкта---клас-сценарію"></a>
#### 3. Відрізнити форматування ID від наявності об'єкта - клас сценарію

**Параметри та порядок виконання:**

- GetSerial форматує число 1073746484 як 0x40001234, навіть якщо об'єкта немає.
- Тільки наступна перевірка повідомляє про наявність цього serial у поточному локальному світі.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var serial = UO.GetSerial("1073746484");
        UO.Print("Serial: " + serial);
        var present = UO.Exists(serial);
        UO.Print("Present 1/0: " + Convert.ToString(present));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-exists-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-exists-uoexistsid--uoexistsinteger"></a>
#### `UO.Exists(id)` — `UO.Exists(Integer)`

**Параметри:** `id` (Integer/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Exists`](Runtime-Helpers-6#helper-6fc26f41fe0801c4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Exists(int id) => bridge.Exists(id);
```

<a name="entry-api-uo-exists-uoexistsid--uoexistsstring"></a>
#### `UO.Exists(id)` — `UO.Exists(String)`

**Параметри:** `id` (Integer/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Exists`](Runtime-Helpers-9#helper-9b01f9bd1963d6a2).
- [`InjectionScript.Runtime.InjectionApiUO.Exists`](Runtime-Helpers-6#helper-6fc26f41fe0801c4): `Exists(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Exists(string id) => Exists(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-extchangeprofile"></a>

[Українська](UO-Commands-07#entry-api-uo-extchangeprofile) · [Русский](RU-UO-Commands-07#entry-api-uo-extchangeprofile) · [English](EN-UO-Commands-06#entry-api-uo-extchangeprofile) · [Deutsch](DE-UO-Commands-06#entry-api-uo-extchangeprofile) · [Français](FR-UO-Commands-06#entry-api-uo-extchangeprofile) · [Italiano](IT-UO-Commands-06#entry-api-uo-extchangeprofile) · [Español](ES-UO-Commands-06#entry-api-uo-extchangeprofile) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-extchangeprofile) · [日本語](JA-UO-Commands-07#entry-api-uo-extchangeprofile) · [한국어](KO-UO-Commands-06#entry-api-uo-extchangeprofile)

<a name="entry-api-uo-extchangeprofile-uoextchangeprofile"></a>
## UO.ExtChangeProfile

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-extchangeprofile-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.ExtChangeProfile(object? profileName);
dynamic UO.ExtChangeProfile(object? profileName, object? shardName);
dynamic UO.ExtChangeProfile(object? profileName, object? shardName, object? charName);
```

Змінює вибраний профіль наступного підключення самостійного клієнта, коли сесія вимкнена.

<a name="entry-api-uo-extchangeprofile-параметри"></a>
### Параметри

- `profileName` — Ім'я збереженого профілю/персонажу, що дозволяється TryResolveProfileCharacter для вибраного shard. Порожнє/невідоме ім'я дає -4.
- `shardName` — Необов'язкове ім'я shard. Порожнє значення використовує CurrentProfile.ServerName, World.ServerName або LastServerName.
- `charName` - Необов'язкове ім'я персонажа. Порожнє значення використовує збережене ім'я профілю.

<a name="entry-api-uo-extchangeprofile-повернене-значення"></a>
### Повернене значення

int: 0 - вибір підготовлений; -2 - менеджерська сесія або підключення / ігровий світ активні; -3 - виконується більше одного скрипта; -4 - ім'я профілю/shard не дозволяється.

<a name="entry-api-uo-extchangeprofile-поведінка"></a>
### Поведінка

- ChangeProfile передає порожні shard/character; ExtChangeProfile допускає явний shard та character. У менеджерській сесії потрібно вибрати іншу сесію в ClassicUO Manager — сесія, що працює, зберігає свій профіль.
- При успіху зберігає та вивантажує поточний профіль, змінює LastServerName, зберігає налаштування та призначає наступний character. Саме підключення не починається; для нього окремо викликається Connect.

<a name="entry-api-uo-extchangeprofile-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-extchangeprofile-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.ExtChangeProfile("ExampleProfile");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-extchangeprofile-1-перевірити-код-відмови---прямий-скрипт"></a>
#### 1. Перевірити код відмови - прямий скрипт

**Параметри та порядок виконання:**

- Використовуйте збережене ім'я профілю; негативний код визначає відмову.

```csharp
var status = UO.ExtChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

<a name="entry-api-uo-extchangeprofile-2-порожнє-імя--функція-сценарію"></a>
#### 2. Порожнє ім'я – функція сценарію

**Параметри та порядок виконання:**

- Відключений standalone клієнт без іншого порушення повертає -4 для порожнього імені.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = UO.ExtChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

<a name="entry-api-uo-extchangeprofile-3-підключення-після-успішного-вибору--клас-сценарію"></a>
#### 3. Підключення після успішного вибору – клас сценарію

**Параметри та порядок виконання:**

- Connect викликається лише після коду 0; відповідь сервера ще не підтверджена.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var status = UO.ExtChangeProfile("ExampleProfile");
        if (Truth(status == 0))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-extchangeprofile-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-extchangeprofile-uoextchangeprofileprofilename--uoextchangeprofileany"></a>
#### `UO.ExtChangeProfile(profileName)` — `UO.ExtChangeProfile(Any)`

**Параметри:** `profileName` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#helper-01a1be0f4a8d445a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<a name="entry-api-uo-extchangeprofile-uoextchangeprofileprofilename-shardname--uoextchangeprofileanyany"></a>
#### `UO.ExtChangeProfile(profileName, shardName)` — `UO.ExtChangeProfile(Any,Any)`

**Параметри:** `profileName` (Any), `shardName` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#helper-01a1be0f4a8d445a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<a name="entry-api-uo-extchangeprofile-uoextchangeprofileprofilename-shardname-charname--uoextchangeprofileanyanyany"></a>
#### `UO.ExtChangeProfile(profileName, shardName, charName)` — `UO.ExtChangeProfile(Any,Any,Any)`

**Параметри:** `profileName` (Any), `shardName` (Any), `charName` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#helper-01a1be0f4a8d445a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-extendedinfo"></a>

[Українська](UO-Commands-07#entry-api-uo-extendedinfo) · [Русский](RU-UO-Commands-07#entry-api-uo-extendedinfo) · [English](EN-UO-Commands-06#entry-api-uo-extendedinfo) · [Deutsch](DE-UO-Commands-06#entry-api-uo-extendedinfo) · [Français](FR-UO-Commands-06#entry-api-uo-extendedinfo) · [Italiano](IT-UO-Commands-06#entry-api-uo-extendedinfo) · [Español](ES-UO-Commands-06#entry-api-uo-extendedinfo) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-extendedinfo) · [日本語](JA-UO-Commands-07#entry-api-uo-extendedinfo) · [한국어](KO-UO-Commands-06#entry-api-uo-extendedinfo)

<a name="entry-api-uo-extendedinfo-uoextendedinfo"></a>
## UO.ExtendedInfo

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-extendedinfo-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.ExtendedInfo();
```

Повертає чотири поля поточної конфігурації клієнта з'єднання.

<a name="entry-api-uo-extendedinfo-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-extendedinfo-повернене-значення"></a>
### Повернене значення

Array [ClientPath:string, CurrentProfilePath:string, GameServerAddress:string, GameServerPort:int].

<a name="entry-api-uo-extendedinfo-поведінка"></a>
### Поведінка

- Порядок полів фіксовано. ClientPath та CurrentProfilePath — клієнтські шляхи. GameServerAddress та GameServerPort читають глобальні Settings.GlobalSettings.IP/Port: це налаштована адреса, не перевірка фактичного peer менеджерської сесії. Список не містить пароля і не запитує відомості сервера. Порожні значення можливі до вибору профілю/з'єднання.

<a name="entry-api-uo-extendedinfo-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-extendedinfo-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.ExtendedInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-extendedinfo-1-вивести-поля---прямий-скрипт"></a>
#### 1. Вивести поля - прямий скрипт

**Параметри та порядок виконання:**

- Масив містить змішані типи, тому використовується Convert. ToString.

```csharp
var info = UO.ExtendedInfo();
for (int i = (int)(0); i <= ArrayLength(info)-1; i += (int)(1))
{
    UO.Print(Convert.ToString(info[i]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-extendedinfo-2-вивести-адресу-та-порт---функція-сценарію"></a>
#### 2. Вивести адресу та порт - функція сценарію

**Параметри та порядок виконання:**

- Індекси 2 та 3 — адреса та порт.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var info = UO.ExtendedInfo();
    UO.Print(Convert.ToString(info[2]) + ":" + Convert.ToString(info[3]));
    return null;
}
```

<a name="entry-api-uo-extendedinfo-3-прочитати-шлях-профілю---клас-сценарію"></a>
#### 3. Прочитати шлях профілю - клас сценарію

**Параметри та порядок виконання:**

- Індекс 1 — CurrentProfilePath, а не ClientPath.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var info = UO.ExtendedInfo();
        var path = info[1];
        UO.Print(path);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-extendedinfo-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-extendedinfo-uoextendedinfo--uoextendedinfo"></a>
#### `UO.ExtendedInfo()` — `UO.ExtendedInfo()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-6#helper-6a2694280753a353).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](Runtime-Helpers-3#helper-3422af6b90270cdd): `bridge.ClientPath`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](Runtime-Helpers-0#helper-03791d9cd245078e): `bridge.CurrentProfilePath`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerAddress`](Runtime-Helpers-0#helper-0b4808ae21b970c2): `bridge.GameServerAddress`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerPort`](Runtime-Helpers-7#helper-7e99ac1c31c5224d): `bridge.GameServerPort`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "extendedinfo":

                    return new InjectionValue(new[] { new InjectionValue(bridge.ClientPath), new InjectionValue(bridge.CurrentProfilePath), new InjectionValue(bridge.GameServerAddress), new InjectionValue(bridge.GameServerPort) });
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-fillinfowindow"></a>

[Українська](UO-Commands-07#entry-api-uo-fillinfowindow) · [Русский](RU-UO-Commands-07#entry-api-uo-fillinfowindow) · [English](EN-UO-Commands-06#entry-api-uo-fillinfowindow) · [Deutsch](DE-UO-Commands-06#entry-api-uo-fillinfowindow) · [Français](FR-UO-Commands-06#entry-api-uo-fillinfowindow) · [Italiano](IT-UO-Commands-06#entry-api-uo-fillinfowindow) · [Español](ES-UO-Commands-06#entry-api-uo-fillinfowindow) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-fillinfowindow) · [日本語](JA-UO-Commands-07#entry-api-uo-fillinfowindow) · [한국어](KO-UO-Commands-06#entry-api-uo-fillinfowindow)

<a name="entry-api-uo-fillinfowindow-uofillinfowindow"></a>
## UO.FillInfoWindow

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-fillinfowindow-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.FillInfoWindow(object? s);
```

Додає один рядок у текстове вікно та показує його.

<a name="entry-api-uo-fillinfowindow-параметри"></a>
### Параметри

- `s` - Текст рядка; значення перетворюється на string.

<a name="entry-api-uo-fillinfowindow-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="entry-api-uo-fillinfowindow-поведінка"></a>
### Поведінка

- Раніше накопичені рядки зберігаються до обмеження MaxTextWindowLines.
- TextPrint додає рядок і сам показує BadNewbieTextWindowGump; TextOpen закріплює відкритий стан. При переповненні буфера видаляються старі рядки. Це окреме текстове вікно, не серверний gump і не UO.GetInfo.

<a name="entry-api-uo-fillinfowindow-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-fillinfowindow-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.FillInfoWindow");
UO.FillInfoWindow("Status ready");
```

<a name="entry-api-uo-fillinfowindow-1-показати-рядок--прямий-скрипт"></a>
#### 1. Показати рядок — прямий скрипт

**Параметри та порядок виконання:**

- Текст передається до клієнтського текстового вікна.

```csharp
UO.FillInfoWindow("Status ready");
```

<a name="entry-api-uo-fillinfowindow-2-текст-із-змінної--функція-сценарію"></a>
#### 2. Текст із змінної – функція сценарію

**Параметри та порядок виконання:**

- Рядок формується з локального поточного HP.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillInfoWindow(status);
    return null;
}
```

<a name="entry-api-uo-fillinfowindow-3-два-послідовні-рядки--клас-сценарію"></a>
#### 3. Два послідовні рядки – клас сценарію

**Параметри та порядок виконання:**

- Друга команда додає second після першого.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.FillInfoWindow("first");
        UO.FillInfoWindow("second");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-fillinfowindow-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-fillinfowindow-uofillinfowindows--uofillinfowindowany"></a>
#### `UO.FillInfoWindow(s)` — `UO.FillInfoWindow(Any)`

**Параметри:** `s` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-8#helper-80c5f9c3300a8c95).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](Runtime-Helpers-7#helper-7ea4efb7a9a3052c): `bridge.TextPrint(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](Runtime-Helpers-1#helper-1a586c0558acf8ce): `bridge.TextOpen()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "fillinfowindow":

                    bridge.TextPrint(Text(0));

                    bridge.TextOpen();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-fillnewwindow"></a>

[Українська](UO-Commands-07#entry-api-uo-fillnewwindow) · [Русский](RU-UO-Commands-07#entry-api-uo-fillnewwindow) · [English](EN-UO-Commands-06#entry-api-uo-fillnewwindow) · [Deutsch](DE-UO-Commands-06#entry-api-uo-fillnewwindow) · [Français](FR-UO-Commands-06#entry-api-uo-fillnewwindow) · [Italiano](IT-UO-Commands-06#entry-api-uo-fillnewwindow) · [Español](ES-UO-Commands-06#entry-api-uo-fillnewwindow) · [繁體中文](ZH-TW-UO-Commands-06#entry-api-uo-fillnewwindow) · [日本語](JA-UO-Commands-07#entry-api-uo-fillnewwindow) · [한국어](KO-UO-Commands-06#entry-api-uo-fillnewwindow)

<a name="entry-api-uo-fillnewwindow-uofillnewwindow"></a>
## UO.FillNewWindow

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-fillnewwindow-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.FillNewWindow(object? s);
```

Замінює вміст клієнтського текстового вікна переданим текстом і показує вікно.

<a name="entry-api-uo-fillnewwindow-параметри"></a>
### Параметри

- `s` - Текст рядка; значення перетворюється на string.

<a name="entry-api-uo-fillnewwindow-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="entry-api-uo-fillnewwindow-поведінка"></a>
### Поведінка

- Новий текст замінює попередні рядки за одне оновлення вікна.
- Для додавання рядка використовуйте `UO.FillInfoWindow(s)`. Для очищення відкритого вікна використовуйте `UO.ClearInfoWindow()`.

<a name="entry-api-uo-fillnewwindow-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-fillnewwindow-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.FillNewWindow");
UO.FillNewWindow("Status ready");
```

<a name="entry-api-uo-fillnewwindow-1-показати-рядок--прямий-скрипт"></a>
#### 1. Показати рядок — прямий скрипт

**Параметри та порядок виконання:**

- Текст передається до клієнтського текстового вікна.

```csharp
UO.FillNewWindow("Status ready");
```

<a name="entry-api-uo-fillnewwindow-2-текст-із-змінної--функція-сценарію"></a>
#### 2. Текст із змінної – функція сценарію

**Параметри та порядок виконання:**

- Рядок формується з локального поточного HP.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillNewWindow(status);
    return null;
}
```

<a name="entry-api-uo-fillnewwindow-3-два-послідовні-рядки--клас-сценарію"></a>
#### 3. Два послідовні рядки – клас сценарію

**Параметри та порядок виконання:**

- Друга команда замінює вміст: залишається second.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.FillNewWindow("first");
        UO.FillNewWindow("second");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-fillnewwindow-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-fillnewwindow-uofillnewwindows--uofillnewwindowany"></a>
#### `UO.FillNewWindow(s)` — `UO.FillNewWindow(Any)`

**Параметри:** `s` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-A#helper-a1d9f645af88ef54).
- `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextReplace` — `bridge.TextReplace(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "fillnewwindow": bridge.TextReplace(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-filterspeech"></a>

[Українська](UO-Commands-07#entry-api-uo-filterspeech) · [Русский](RU-UO-Commands-07#entry-api-uo-filterspeech) · [English](EN-UO-Commands-06#entry-api-uo-filterspeech) · [Deutsch](DE-UO-Commands-06#entry-api-uo-filterspeech) · [Français](FR-UO-Commands-06#entry-api-uo-filterspeech) · [Italiano](IT-UO-Commands-06#entry-api-uo-filterspeech) · [Español](ES-UO-Commands-06#entry-api-uo-filterspeech) · [繁體中文](ZH-TW-UO-Commands-06#entry-api-uo-filterspeech) · [日本語](JA-UO-Commands-07#entry-api-uo-filterspeech) · [한국어](KO-UO-Commands-06#entry-api-uo-filterspeech)

<a name="entry-api-uo-filterspeech-uofilterspeech"></a>
## UO.FilterSpeech

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-filterspeech-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.FilterSpeech();
void UO.FilterSpeech(object? enabled);
```

Вмикає або вимикає клієнтський мовний фільтр.

<a name="entry-api-uo-filterspeech-параметри"></a>
### Параметри

- `enabled` — Необов'язкове значення: без аргументу фільтр вмикається; 0 вимикає, ненульове int включає.

<a name="entry-api-uo-filterspeech-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="entry-api-uo-filterspeech-поведінка"></a>
### Поведінка

- Записує нормалізований прапор у runtime state та передає його менеджеру. Фільтр впливає обробку клієнтом; серверні події та інші налаштування журналу залишаються окремими.

<a name="entry-api-uo-filterspeech-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-filterspeech-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.FilterSpeech");
UO.FilterSpeech();
```

<a name="entry-api-uo-filterspeech-1-включити-без-аргументу--прямий-скрипт"></a>
#### 1. Включити без аргументу – прямий скрипт

**Параметри та порядок виконання:**

- Нульова кількість аргументів означає включення, а чи не читання.

```csharp
UO.FilterSpeech();
```

<a name="entry-api-uo-filterspeech-2-вимкнути--функція-сценарію"></a>
#### 2. Вимкнути – функція сценарію

**Параметри та порядок виконання:**

- Явний 0 вимикає клієнтський фільтр.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FilterSpeech(0);
    return null;
}
```

<a name="entry-api-uo-filterspeech-3-увімкнути-і-потім-вимкнути-клас-сценарію"></a>
#### 3. Увімкнути і потім вимкнути клас сценарію

**Параметри та порядок виконання:**

- Фільтр вмикається і явно повертається у вимкнений стан.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.FilterSpeech(1);
        UO.FilterSpeech(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-filterspeech-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-filterspeech-uofilterspeech--uofilterspeech"></a>
#### `UO.FilterSpeech()` — `UO.FilterSpeech()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-E#helper-e816ec42616b9761).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSpeechFilter`](Runtime-Helpers-8#helper-86f8746f23acdc2f): `bridge.SetSpeechFilter(state.SpeechFilter)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "filterspeech": state.SpeechFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetSpeechFilter(state.SpeechFilter); break;
```

<a name="entry-api-uo-filterspeech-uofilterspeechenabled--uofilterspeechany"></a>
#### `UO.FilterSpeech(enabled)` — `UO.FilterSpeech(Any)`

**Параметри:** `enabled` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-E#helper-e816ec42616b9761).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSpeechFilter`](Runtime-Helpers-8#helper-86f8746f23acdc2f): `bridge.SetSpeechFilter(state.SpeechFilter)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "filterspeech": state.SpeechFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetSpeechFilter(state.SpeechFilter); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-filterweather"></a>

[Українська](UO-Commands-07#entry-api-uo-filterweather) · [Русский](RU-UO-Commands-07#entry-api-uo-filterweather) · [English](EN-UO-Commands-06#entry-api-uo-filterweather) · [Deutsch](DE-UO-Commands-06#entry-api-uo-filterweather) · [Français](FR-UO-Commands-06#entry-api-uo-filterweather) · [Italiano](IT-UO-Commands-06#entry-api-uo-filterweather) · [Español](ES-UO-Commands-06#entry-api-uo-filterweather) · [繁體中文](ZH-TW-UO-Commands-06#entry-api-uo-filterweather) · [日本語](JA-UO-Commands-07#entry-api-uo-filterweather) · [한국어](KO-UO-Commands-06#entry-api-uo-filterweather)

<a name="entry-api-uo-filterweather-uofilterweather"></a>
## UO.FilterWeather

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-filterweather-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.FilterWeather();
void UO.FilterWeather(object? enabled);
```

Вмикає або вимикає клієнтський погодний фільтр.

<a name="entry-api-uo-filterweather-параметри"></a>
### Параметри

- `enabled` — Необов'язкове значення: без аргументу фільтр вмикається; 0 вимикає, ненульове int включає.

<a name="entry-api-uo-filterweather-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="entry-api-uo-filterweather-поведінка"></a>
### Поведінка

- Записує нормалізований прапор у runtime state та передає його менеджеру. Фільтр впливає обробку клієнтом; серверні події та інші налаштування журналу залишаються окремими.

<a name="entry-api-uo-filterweather-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-filterweather-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.FilterWeather");
UO.FilterWeather();
```

<a name="entry-api-uo-filterweather-1-включити-без-аргументу--прямий-скрипт"></a>
#### 1. Включити без аргументу – прямий скрипт

**Параметри та порядок виконання:**

- Нульова кількість аргументів означає включення, а чи не читання.

```csharp
UO.FilterWeather();
```

<a name="entry-api-uo-filterweather-2-вимкнути--функція-сценарію"></a>
#### 2. Вимкнути – функція сценарію

**Параметри та порядок виконання:**

- Явний 0 вимикає клієнтський фільтр.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FilterWeather(0);
    return null;
}
```

<a name="entry-api-uo-filterweather-3-увімкнути-і-потім-вимкнути-клас-сценарію"></a>
#### 3. Увімкнути і потім вимкнути клас сценарію

**Параметри та порядок виконання:**

- Фільтр вмикається і явно повертається у вимкнений стан.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.FilterWeather(1);
        UO.FilterWeather(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-filterweather-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-filterweather-uofilterweather--uofilterweather"></a>
#### `UO.FilterWeather()` — `UO.FilterWeather()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-D#helper-d3563e5a8bb96ad2).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetWeatherFilter`](Runtime-Helpers-5#helper-5b46c764fe89922a): `bridge.SetWeatherFilter(state.WeatherFilter)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

<a name="entry-api-uo-filterweather-uofilterweatherenabled--uofilterweatherany"></a>
#### `UO.FilterWeather(enabled)` — `UO.FilterWeather(Any)`

**Параметри:** `enabled` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-D#helper-d3563e5a8bb96ad2).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetWeatherFilter`](Runtime-Helpers-5#helper-5b46c764fe89922a): `bridge.SetWeatherFilter(state.WeatherFilter)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


