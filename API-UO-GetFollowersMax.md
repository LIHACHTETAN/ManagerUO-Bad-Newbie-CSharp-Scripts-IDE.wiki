[Українська](API-UO-GetFollowersMax) · [Русский](RU-API-UO-GetFollowersMax) · [English](EN-API-UO-GetFollowersMax) · [Deutsch](DE-API-UO-GetFollowersMax) · [Français](FR-API-UO-GetFollowersMax) · [Italiano](IT-API-UO-GetFollowersMax) · [Español](ES-API-UO-GetFollowersMax) · [繁體中文](ZH-TW-API-UO-GetFollowersMax) · [日本語](JA-API-UO-GetFollowersMax) · [한국어](KO-API-UO-GetFollowersMax)

# UO.GetFollowersMax

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.GetFollowersMax();
```

Допомагає заздалегідь вирішити, чи вистачить персонажу місця для наступної прирученої чи покликаної істоти. Followers показує зайняті слоти управління, FollowersMax — їхня спільна межа. Це не число тварин поряд і не команда руху Follow.
Читає лічильник статусу свого персонажа: максимум слотів управління вихованцями.

## Параметри

Параметрів немає.

## Повернене значення

int — максимум слотів управління вихованцями, 0..255 у моделі клієнта. 0 може бути реальним значенням, відсутністю даних або відсутнім/знищеним Player. Ця кількість не bool, ID або type: 1 означає одну одиницю, а не успіх. Команда не перебирає об'єкти та не повертає масив.

## Поведінка

- Наприклад, зайнято «3» з «5» — вільно «2» слота. Значення 4 може означати чотири істоти по одному слоту, одне на чотири або іншу комбінацію. Для істоти на 2 слота перевірки «зайнято < максимум» недостатньо: потрібно maximum - current> = 2. Вартість конкретної істоти та ліміт визначає сервер; не підставляйте постійне 5 замість FollowersMax.
- 0 не доводить, що вихованець втрачений, помер або відпущений: це може бути порожнім або ще не оновленим статусом. Збільшення лічильника – лише додаткова ознака зміни контролю; воно не визначає, яка істота приручена. Перевіряйте також повідомлення сервера та самого вихованця. Ці слоти не рівні місцям у стайні.
- Команда не сприймає аргументів. Використовуйте точні сигнатури вище.
- Читання в ігровому потоці бере Player. FollowersMax, якщо поточний Player існує і не знищений; інакше 0. Екіпірування не перебирається, бонуси не перераховуються, статус не запитується, очікування поновлення немає. Присутня примара не дорівнює знищеному Player.
- PetsMax/FollowersMax повідомляє загальну дозволену сервером межу слотів зі статусу type >= 3, а не вільні слоти. Зайнятих слотів може бути більше межі. Вільну ємність рахуйте як maximum - current, замінюючи негативний результат на 0. Команда нічого не відпускає, не приручає та не закликає.
- CharacterStatus перевіряє обов'язкове тіло до оновлення. Weight є у своєму розширеному статусі, слоти - з type 3, Luck - з type 4, серверний WeightMax - з type 5. Компактний/старий пакет без необов'язкового лічильника залишає його попередній кеш. Новий Player починає з нулів; дзвінок не доводить отримання свіжого статусу.
- RegisterCharacterGetterAliases додає відсутні функції без аргументів та вбудовані імена для поля. Існуючі гілки сумісності читають те ж поле bridge. Реєстр імені не має значення; intrinsic без дужок читається наново, якщо його не перекрила змінна.
- Кожен дзвінок читає локальні дані заново. Змінна зберігає знімок; окремі читання можуть отримати різні оновлення сервера. Ненульовий результат не перевіряє підключення. Нуль може бути значенням чи відсутністю даних.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Порахувати доступні слоти перед виходом – прямий скрипт

**Параметри та порядок виконання:**

- current - зайнято, maximum - межа, freeSlots - різниця. При невідомій/нульовій межі або суперечливих даних приклад припиняється, не стверджуючи, що місце є вільним. Команда лише читає останній статус, не вимагає нове оновлення.

```csharp
var current = UO.Followers();
var maximum = UO.GetFollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Перевірити місткість перед Animal Taming – функція сценарію

**Параметри та порядок виконання:**

- Спочатку виберіть потрібну тварину, щоб її ID був у lasttarget. requiredSlots=2 — налаштування прикладу, замініть її реальною вартістю цієї істоти на вашому сервері. При нестачі місця не ставиться target і не викликається навички. Інакше черга мети готується до єдиного аргументу UseSkill("Animal Taming"). Початок спроби не гарантує успіху: важливі навички, дальність, приручення та відповідь сервера.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.GetFollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Перевикористовувати перевірку для різної вартості — клас сценарію

**Параметри та порядок виконання:**

- CanAddFollower — повністю оголошений помічник користувача, не нова UO-команда. Він повертає 1/true за достатнього кешованого ліміту, інакше 0/false. Параметр extraSlots — вартість істоти, що додається, не її type/ID. 2 - приклад; функція не приручає та не закликає. Перевірку слід повторити безпосередньо перед дії.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.GetFollowersMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
