[Українська](API-UO-UnsetDress) · [Русский](RU-API-UO-UnsetDress) · [English](EN-API-UO-UnsetDress) · [Deutsch](DE-API-UO-UnsetDress) · [Français](FR-API-UO-UnsetDress) · [Italiano](IT-API-UO-UnsetDress) · [Español](ES-API-UO-UnsetDress) · [繁體中文](ZH-TW-API-UO-UnsetDress) · [日本語](JA-API-UO-UnsetDress) · [한국어](KO-API-UO-UnsetDress)

# UO.UnsetDress

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.UnsetDress(object? arg0);
```

Удаляет запись именованного набора одежды, не снимая вещи.

## Параметры

- `name` — Строковое имя набора, например "travel" или "battle". Имена нечувствительны к регистру. Наборы одежды и оружия хранятся отдельно: одинаковое имя допустимо в обоих. Это не ID вещи и не имя файла. Только SetDress допускает отсутствие имени: тогда записывается отдельный набор для DressSavedSet/EquipDressSet.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; не присваивайте результат и не сравнивайте его с true. Сохранение и удаление меняют запись, а не экипировку.

## Поведение

- Одежда: слои 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Оружие: только 1 и 2. Волосы, борода, рюкзак, животное и банк в эти наборы не входят.
- Записываются конкретные serial уже загруженных вещей в своих слоях. Повторное сохранение того же имени заменяет запись. Пустые слои тоже имеют смысл: при восстановлении соответствующий занятый слой будет освобождён в собственный рюкзак. Поэтому сохранённый полностью пустой набор снимает вещи своих слоёв.
- Набор хранится в состоянии runtime. Сам вызов не создаёт файл и не гарантирует перенос набора в другой профиль или новый runtime. Сначала сохраните нужный набор в используемом состоянии. Загрузка/сохранение общего состояния клиента — отдельный механизм.
- Удаление касается только записи выбранного имени. Вещи остаются на персонаже, другие имена и другой вид наборов не затрагиваются. Повторное удаление отсутствующей записи допустимо. У UnsetDress и UnsetArm имя обязательно.
- [UO.SetDress](RU-API-UO-SetDress) · [UO.Dress](RU-API-UO-Dress) · [UO.DressSavedSet](RU-API-UO-DressSavedSet) · [UO.SetArm](RU-API-UO-SetArm) · [UO.Arm](RU-API-UO-Arm) · [UO.DressSpeed](RU-API-UO-DressSpeed)
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямое использование — прямой скрипт

**Параметры и ход выполнения:**

- Удаляется только указанная запись. Одежда/оружие не снимаются.

```csharp
UO.UnsetDress("travel");
```

### 2. Имена и режим запроса — функция сценария

**Параметры и ход выполнения:**

- Имена travel и battle удаляются отдельно. Одинаковое имя другого вида набора сохраняется.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.UnsetDress("travel");
    UO.UnsetDress("battle");
    return null;
}
```

### 3. Полный вспомогательный сценарий — класс сценария

**Параметры и ход выполнения:**

- CleanupSets — полностью объявленная процедура уборки двух собственных имён. prefix формирует имена записей, не файловые пути.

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
        UO.UnsetDress(prefix + "travel");
        UO.UnsetDress(prefix + "battle");
    }
}
```
