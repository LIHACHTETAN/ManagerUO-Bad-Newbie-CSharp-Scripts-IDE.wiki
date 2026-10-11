[Українська](API-UO-UnsetArm) · [Русский](RU-API-UO-UnsetArm) · [English](EN-API-UO-UnsetArm) · [Deutsch](DE-API-UO-UnsetArm) · [Français](FR-API-UO-UnsetArm) · [Italiano](IT-API-UO-UnsetArm) · [Español](ES-API-UO-UnsetArm) · [繁體中文](ZH-TW-API-UO-UnsetArm) · [日本語](JA-API-UO-UnsetArm) · [한국어](KO-API-UO-UnsetArm)

# UO.UnsetArm

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.UnsetArm(object? arg0);
```

Видаляє запис іменованого набору зброї, не роззброюючи персонажа.

## Параметри

- `name` - Строкове ім'я набору, наприклад "travel" або "battle". Імена нечутливі до регістру. Набори одягу та зброї зберігаються окремо: однакове ім'я допустиме в обох. Це не ID речі та не ім'я файлу. Тільки SetDress допускає відсутність імені: тоді записується окремий набір для DressSavedSet/EquipDressSet.

## Повернене значення

void - значення немає. Викликайте окремим рядком; не привласнюйте результат і не порівнюйте його з true. Збереження та видалення змінюють запис, а не екіпірування.

## Поведінка

- Одяг: шари 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Зброя: тільки 1 та 2. Волосся, борода, рюкзак, тварина та банк у ці набори не входять.
- Записуються конкретні serial вже завантажених речей у своїх шарах. Повторне збереження того самого імені замінює запис. Порожні шари теж мають сенс: при відновленні відповідний шар буде звільнений у власний рюкзак. Тому збережений повністю порожній набір знімає речі своїх прошарків.
- Набір зберігається в стані runtime. Сам виклик не створює файл і не гарантує перенесення набору в інший профіль або новий timer. Спочатку збережіть потрібний набір у стані. Завантаження/збереження загального стану клієнта – окремий механізм.
- Видалення стосується лише запису вибраного імені. Речі залишаються на персонажі, інші імена та інший вид наборів не торкаються. Повторне видалення відсутнього запису допустиме. У UnsetDress та UnsetArm ім'я обов'язкове.
- [UO.SetDress](API-UO-SetDress) · [UO.Dress](API-UO-Dress) · [UO.DressSavedSet](API-UO-DressSavedSet) · [UO.SetArm](API-UO-SetArm) · [UO.Arm](API-UO-Arm) · [UO.DressSpeed](API-UO-DressSpeed)
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Пряме використання – прямий скрипт

**Параметри та порядок виконання:**

- Видаляється лише вказаний запис. Одяг/зброя не знімається.

```csharp
UO.UnsetArm("battle");
```

### 2. Імена та режим запиту – функція сценарію

**Параметри та порядок виконання:**

- Імена travel та battle видаляються окремо. Одинакове ім'я іншого типу набору зберігається.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.UnsetArm("travel");
    UO.UnsetArm("battle");
    return null;
}
```

### 3. Повний допоміжний сценарій - клас сценарію

**Параметри та порядок виконання:**

- CleanupSets — повністю оголошена процедура прибирання двох власних імен. prefix формує імена записів, не файлові шляхи.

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
        CleanupSets("mine_");
        return null;
    }

    void CleanupSets(dynamic prefix)
    {
        UO.UnsetArm(prefix + "travel");
        UO.UnsetArm(prefix + "battle");
    }
}
```
