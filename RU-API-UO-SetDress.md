[Українська](API-UO-SetDress) · [Русский](RU-API-UO-SetDress) · [English](EN-API-UO-SetDress) · [Deutsch](DE-API-UO-SetDress) · [Français](FR-API-UO-SetDress) · [Italiano](IT-API-UO-SetDress) · [Español](ES-API-UO-SetDress) · [繁體中文](ZH-TW-API-UO-SetDress) · [日本語](JA-API-UO-SetDress) · [한국어](KO-API-UO-SetDress)

# UO.SetDress

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.SetDress();
void UO.SetDress(object? arg0);
```

Запоминает текущие надетые одежду и доспехи для последующего восстановления.

## Параметры

- `name` — Строковое имя набора, например "travel" или "battle". Имена нечувствительны к регистру. Наборы одежды и оружия хранятся отдельно: одинаковое имя допустимо в обоих. Это не ID вещи и не имя файла. Только SetDress допускает отсутствие имени: тогда записывается отдельный набор для DressSavedSet/EquipDressSet.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; не присваивайте результат и не сравнивайте его с true. Сохранение и удаление меняют запись, а не экипировку.

## Поведение

- Одежда: слои 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Оружие: только 1 и 2. Волосы, борода, рюкзак, животное и банк в эти наборы не входят.
- Записываются конкретные serial уже загруженных вещей в своих слоях. Повторное сохранение того же имени заменяет запись. Пустые слои тоже имеют смысл: при восстановлении соответствующий занятый слой будет освобождён в собственный рюкзак. Поэтому сохранённый полностью пустой набор снимает вещи своих слоёв.
- Набор хранится в состоянии runtime. Сам вызов не создаёт файл и не гарантирует перенос набора в другой профиль или новый runtime. Сначала сохраните нужный набор в используемом состоянии. Загрузка/сохранение общего состояния клиента — отдельный механизм.
- [UO.SetDress](RU-API-UO-SetDress) · [UO.Dress](RU-API-UO-Dress) · [UO.DressSavedSet](RU-API-UO-DressSavedSet) · [UO.SetArm](RU-API-UO-SetArm) · [UO.Arm](RU-API-UO-Arm) · [UO.DressSpeed](RU-API-UO-DressSpeed)
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямое использование — прямой скрипт

**Параметры и ход выполнения:**

- Снимок делается сейчас, когда нужные вещи уже надеты. Вызов не надевает предметы из рюкзака.

```csharp
UO.SetDress("travel");
```

### 2. Имена и режим запроса — функция сценария

**Параметры и ход выполнения:**

- Одинаковое имя используется в разных хранилищах. SetDress() также отдельно сохраняет безымянный набор; это не выбор ранее записанного имени.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetArm("battle");
    UO.SetDress("battle");
    UO.SetDress();
    return null;
}
```

### 3. Полный вспомогательный сценарий — класс сценария

**Параметры и ход выполнения:**

- SaveIfReady проверяет контрольный слой: 3 — обувь для одежды, 1 — правая рука для оружия. Если он пуст, снимок не перезаписывается. Возвращаемый 1/0 принадлежит помощнику, а не SetDress/SetArm.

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
        return SaveIfReady("travel");
        return null;
    }

    dynamic SaveIfReady(dynamic name)
    {
        if (Truth(UO.ObjAtLayerEx(3, UO.Self()) == 0))
        {
            return 0;
        }

        UO.SetDress(name);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
