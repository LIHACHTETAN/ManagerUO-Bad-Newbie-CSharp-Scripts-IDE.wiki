[Українська](API-UO-GetResist) · [Русский](RU-API-UO-GetResist) · [English](EN-API-UO-GetResist) · [Deutsch](DE-API-UO-GetResist) · [Français](FR-API-UO-GetResist) · [Italiano](IT-API-UO-GetResist) · [Español](ES-API-UO-GetResist) · [繁體中文](ZH-TW-API-UO-GetResist) · [日本語](JA-API-UO-GetResist) · [한국어](KO-API-UO-GetResist)

# UO.GetResist

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.GetResist(object? arg0);
```

Читает одно сопротивление своего персонажа по числовому или строковому селектору.

## Параметры

- `resistance` — resistance обязателен. Числа: 0=physical, 1=fire, 2=cold, 3=poison, 4=energy. Строки: physical/phys/armor, fire, cold, poison, energy. Регистр и крайние пробелы игнорируются. Нет serial, type, hue, прицела или второго аргумента.

## Возвращает

int — знаковое значение статуса, -32768..32767 в модели клиента. Отрицательное значение сохраняется. 0 бывает реальным сопротивлением, отсутствием данных либо отсутствующим/уничтоженным Player; GetResist также даёт 0 для неизвестного селектора. Это не bool, ID, навык или предел сопротивления. 1 означает один пункт, а не успешное выполнение.

## Поведение

- GetResistance сначала различает тип значения: строки "1" и "0" — неизвестные имена, дают 0 и не являются числовыми селекторами. Нестроковый double отбрасывает дробь к нулю: 1.9 -> fire, -0.9 -> physical. true=1 выбирает fire, false=0 — physical; Array/null тоже преобразуются в 0. Используйте явное целое либо допустимое имя. Имена AddObject не разрешаются.
- GetResistance выбирает ровно одно поле bridge. Неизвестные числа/имена дают int 0 без чтения поля. Команда не снимает пять значений атомарно и не меняет сопротивления.
- PhysicalResistance — серверное поле брони/статуса: классический сервер может передавать рейтинг брони, а правила с сопротивлениями — физическое сопротивление. API не переводит одно в другое и не вычисляет процент снижения урона. Armor и физические псевдонимы читают одно поле.
- Стихийные поля приходят в расширенном CharacterStatus (0x11), type >= 4. Сама команда не проверяет эпоху сервера. Компактный/старый статус без этих полей оставляет предыдущий кэш; у нового Player исходно 0. Сопротивление яду не является флагом Poisoned; это также не навык Resisting Spells.
- CharacterStatus проверяет обязательное тело до изменения имени, здоровья и собственных характеристик, затем переводит каждое слово сопротивления в знаковый Int16. Обрезанное обязательное тело не меняет прежние данные. Необязательный хвост type 6 сохраняет прежние правила; команды сопротивлений не читают из него максимальные пределы.
- Invoke читает на игровом потоке с возможностью отменить ожидание скриптом. Не запрашивает status, не открывает target, не посылает пакет, не меняет характеристику и не добавляет задержку.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Выбрать по имени с разным регистром — прямой скрипт

**Параметры и ход выполнения:**

- resistance=" FiRe " выбирает огонь после удаления крайних пробелов и без учёта регистра. value остаётся знаковым числом; прицел не появляется.

```csharp
var value = UO.GetResist(" FiRe ");
UO.Print("Fire resistance: " + Convert.ToString(value));
```

### 2. Сравнить числовой и строковый селекторы — функция сценария

**Параметры и ход выполнения:**

- 2 выбирает холод; "poison" — яд. Это селекторы, не serial. Сравнение двух снимков возвращает bool; сопротивление яду не говорит, отравлен ли персонаж.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var cold = UO.GetResist(2);
    var poison = UO.GetResist("poison");
    if (Truth(cold < poison))
    {
        UO.Print("Cold resistance is lower");
    }
    else
    {
        UO.Print("Cold resistance is equal or higher");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Полная функция проверки минимального сопротивления — класс сценария

**Параметры и ход выполнения:**

- minimum=50 — пример требования, не предел клиента. ResistanceAtLeast отвергает отсутствующий Player, читает одно значение и возвращает bool: true либо false по условию value >= minimum. Само сопротивление не bool. Функция полностью объявлена ниже.
- selector передаётся из функции в GetResist без изменений; пример использует "fire". Функция проверяет наличие Player, но не валидирует произвольный селектор и не подтверждает свежесть статуса. Используйте селектор из списка выше.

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
        if (Truth(Truth(ResistanceAtLeast("fire", 50)) == true))
        {
            UO.Print("Local fire resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic selector, dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResist(selector);
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
