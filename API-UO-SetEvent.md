[Українська](API-UO-SetEvent) · [Русский](RU-API-UO-SetEvent) · [English](EN-API-UO-SetEvent) · [Deutsch](DE-API-UO-SetEvent) · [Français](FR-API-UO-SetEvent) · [Italiano](IT-API-UO-SetEvent) · [Español](ES-API-UO-SetEvent) · [繁體中文](ZH-TW-API-UO-SetEvent) · [日本語](JA-API-UO-SetEvent) · [한국어](KO-API-UO-SetEvent)

# UO.SetEvent

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.SetEvent(object? arg0, object? arg1);
void UO.SetEvent(object? arg0, object? arg1, object? arg2);
void UO.SetEvent(object? arg0, object? arg1, object? arg2, object? arg3);
```

Включає або вимикає спостереження за змінами стану персонажа і дозволяє вибрати одноразову або реакцію, що повторюється. Наприклад, можна один раз скасувати target, що залишився, після смерті або отримувати попередження про низьку витривалість. Оброблювач задається окремо від умови; основний скрипт повинен продовжувати виконувати UO.Wait.

## Параметри

- `name` — Рядок з одним із п'яти імен: ChangeHitPoints, ChangeMana, ChangeStamina, Death, SeeNewPlayer. Реєстр не важливий; допустимо префікс ev, наприклад evChangeMana. Прогалини по краях видаляються. Числового каталогу подій немає; довільне ім'я не створює нової події.
- `nameValue` - Те ж ім'я події, що name; це назва першого параметра у формі із чотирма аргументами, не додаткове значення.
- `stateValue` — true/1 включає спостереження, false/0 знімає передплату. Передавайте логічні значення без лапок. При числовому перетворенні будь-яке ненульове ціле включає спостереження. Відключення не чекає та не зупиняє вже запущений обробник.
- `repeatOrHandler` — Третій аргумент має два призначення. Нечисловий непустий рядок, наприклад "OnManaChanged", задає обробник з автоматичним повторенням. Число/bool задає лише повтор: false/0 — одне спрацьовування, true/1 — повторювати; обробник у цій формі не призначається. Рядок "1" теж числова і не є ім'ям процедури. Для одноразового обробника використовуйте чотири аргументи.
- `repeatValue` — У формі з чотирма аргументами: false/0 — видалити підписку після першого виявленого переходу, true/1 — залишити її для наступних змін. Одноразова передплата знімається і тоді, коли обробник не знайдено або менеджер відхилив його запуск; не плутайте виявлення події з успішним завершенням процедури.

## Повернене значення

void - значення немає. Викликайте окремим рядком, без var result = і без порівняння з true/1. Завершення реєстрації не підтверджує, що обробник знайдено, запущено або що сервер здійснив дію. Якщо ім'я процедури не знайдено у випадку, виклик не відбувається.

## Поведінка

- Два аргументи: false відключає подію; true включає повторюване спостереження без обробника. Ніяка процедура з іменем, що збігається, автоматично не підставляється. Ця форма не повертає виявлений факт і не замінює перевірку HP/Mana/Dead.
- Чотири аргументи явно задають ім'я події, включення, повторення та обробник. Обидва логічні параметри пишуться без лапок. false/0 = one-shot: підписка знімається після першого виявленого переходу, а не після закінчення оброблювача.
- Повторна реєстрація однієї події замінює його попередні налаштування та запам'ятовує поточний стан як нову точку відліку. Підписки SetEvent та SetEventProc на одне нормалізоване ім'я всередині одного скрипта використовують один запис, який не накопичується.
- ChangeHitPoints порівнює поточне HP self з попереднім знімком; спрацьовує і за втрати, і за відновлення здоров'я. ChangeMana та ChangeStamina аналогічно реагують в обидві сторони. Це не тільки шкода, витрата мани чи втома.
- Death спрацьовує під час переходу живий → мертвий. Реєстрація вже мертвого персонажа не викликає обробник одразу; повторна смерть після воскресіння може спричинити його знову.
- SeeNewPlayer порівнює набір завантажених mobiles, виключаючи 0 та self. Назва не означає перевірку реального гравця: сюди входять NPC та істоти. Один або кілька нових serial за одну перевірку викликають одну спробу запуску. Повернення з завантаженого набору mobile також може вважатися новою появою. ID не передається обробнику - потрібні об'єкти треба знайти окремо.
- UO.Wait та WaitAsync ділять очікування на інтервали до 25 мс і після кожного перевіряє події; UO.Wait(0) також виконує перевірку. Це опитування доступного стану, а не перехоплення кожного мережного пакета: швидка зміна та повернення між перевірками може бути пропущено. У обчислювальному циклі без UO.Wait або після завершення основного скрипту постійного спостереження немає.
- Ім'я обробника заздалегідь зв'язується з C#-делегатом через RegisterRoutine. Callback виконується асинхронно у цій сесії; одне завдання не накладається сама на себе. Після закінчення основного скрипта її подальші дії заборонені.
- Підписка відноситься до екземпляра виконуваного скрипта. Знімайте її в Main, який її створив: однойменна команда всередині окремо запущеного оброблювача змінить власні підписки. Скасування реєстрації не зупиняє вже запущений обробник. Використовуйте try/`finally` для звичайного виходу або помилки, що обробляється; примусова зупинка також припиняє подальше опитування цього сценарію.
- Невідоме непусте ім'я події під час реєстрації відхиляється із системним повідомленням. Порожнє ім'я нічого не робить. Наявність оброблювача перевіряється лише при спрацьовуванні; помилку в його імені краще виявити заздалегідь через SubExists та перевірку скрипту в IDE.

У C# обробник потрібно явно зареєструвати: RegisterRoutine("Handler", Handler). Зміни HP, мани та витривалості надходять через чергу native-подій; Death та SeeNewPlayer перевіряються за знімками локального світу. Прямі підписки з аргументами доступні через SubscribeEvent("UO.JournalEntry", handler) та аналогічні native-імена. Усі підписки звільняються після завершення або скасування цього виконання.

## Завантажені C#-файли

Крім локальних делегатів, поточний менеджер підтримує явно завантажені C#-входи з ключем на кшталт Child.csx::Main. SubExists та FunRunning приймають такий ключ; CallSub запускає файл без Args, а Exec("exec Child.csx::Main 'north gate' 42") передає Args. Ключ із пробілами полягає в лапки всередині Exec. Унікальне коротке ім'я припустимо, неоднозначне ім'я не вибирає випадкового файлу. Локальна реєстрація має пріоритет. Файловий запуск отримує власний контекст та час життя у поточному світі/менеджері; локальні делегати належать до виконання, яке їх зареєструвало.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Один раз скасувати незавершений target після смерті – прямий скрипт

**Параметри та порядок виконання:**

- Спостереження триває вісім секунд. Death вже мертвого персонажа не викликає негайно обробник. Друга подія смерті після воскресіння у цьому прикладі вже не опрацьовується.
- Оброблювач перевіряє активний курсор мети в момент виконання і лише тоді викликає CancelTarget. Підготовлена ​​черга без активного курсору у цьому прикладі не скасовується. Скрипт не воскресає персонажа, не зупиняє всі скрипти та не завершує Main. Не запускайте приклад, якщо хочете зберегти активну мету.

```csharp
var registrationOnFirstDeath = RegisterRoutine("OnFirstDeath", OnFirstDeath);
UO.SetEvent("Death", true, false, "OnFirstDeath");
try
{
    UO.Wait(8000);
}
finally
{
    UO.SetEvent("Death", false);
}

void OnFirstDeath()
{
    if (Truth(UO.Targeting()))
    {
        UO.CancelTarget();
        UO.Print("Death detected: active targeting cancelled");
    }
    else
    {
        UO.Print("Death detected: no active target");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Попередження про витривалість: коротка форма — функція сценарію

**Параметри та порядок виконання:**

- 24 × 250 мс - шість секунд. 10 — наш поріг в обробнику, не додатковий аргумент SetEvent. Зростання витривалості також викликає обробник, але при значенні від 10 повідомлення не виводиться.
- "true", "OnFatigue" відрізняється від "true", "true": останній варіант задає повторення без процедури. Скрипт не підвищує витривалість та не змінює швидкість сервера.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registrationOnFatigue = RegisterRoutine("OnFatigue", OnFatigue);
    UO.SetEvent("evChangeStamina", true, "OnFatigue");
    try
    {
        for (int tick = (int)(1); tick <= 24; tick += (int)(1))
        {
            UO.Wait(250);
        }
    }
    finally
    {
        UO.SetEvent("ChangeStamina", false);
    }

    return null;
}

void OnFatigue()
{
    var staminaNow = UO.Stamina();
    if (Truth(staminaNow < 10))
    {
        UO.Print("Stamina is " + Convert.ToString(staminaNow) + ": consider resting");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Переключити обробник мани без накопичення передплат — клас сценарію

**Параметри та порядок виконання:**

- Перші дві секунди кожна виявлена ​​зміна викликає OnManaLog. Наступні три секунди використовується OnLowMana. Реєстрація другого оброблювача сама собою його не запускає.
- Заміна не перериває вже запущену стару процедуру. Ці короткі обробники не використовують локальні змінні Main. При забороні накладання процедур менеджер може відхилити запуск - для такого режиму перевіряйте Mana прямо в Main.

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
        var registrationOnManaLog = RegisterRoutine("OnManaLog", OnManaLog);
        var registrationOnLowMana = RegisterRoutine("OnLowMana", OnLowMana);
        UO.SetEvent("ChangeMana", true, true, "OnManaLog");
        try
        {
            UO.Wait(2000);
            UO.SetEvent("ChangeMana", true, true, "OnLowMana");
            UO.Wait(3000);
        }
        finally
        {
            UO.SetEvent("ChangeMana", false);
        }

        return null;
    }

    void OnManaLog()
    {
        UO.Print("Mana now: " + Convert.ToString(UO.Mana()));
    }

    void OnLowMana()
    {
        if (Truth(UO.Mana() < 20))
        {
            UO.Print("Mana below 20: check the cost before casting");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```
