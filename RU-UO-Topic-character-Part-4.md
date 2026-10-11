[Українська](UO-Topic-character-Part-4) · [Русский](RU-UO-Topic-character-Part-4) · [English](EN-UO-Topic-character-Part-4) · [Deutsch](DE-UO-Topic-character-Part-4) · [Français](FR-UO-Topic-character-Part-4) · [Italiano](IT-UO-Topic-character-Part-4) · [Español](ES-UO-Topic-character-Part-4) · [繁體中文](ZH-TW-UO-Topic-character-Part-4) · [日本語](JA-UO-Topic-character-Part-4) · [한국어](KO-UO-Topic-character-Part-4)

# Характер — 4

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## Части справочника

[1](RU-UO-Topic-character) · [2](RU-UO-Topic-character-Part-2) · [3](RU-UO-Topic-character-Part-3) · [4](RU-UO-Topic-character-Part-4)

## Полное описание команд

---

<a name="uo-sex"></a>
## UO.Sex

[Українська](UO-Topic-character-Part-4#uo-sex) · [Русский](RU-UO-Topic-character-Part-4#uo-sex) · [English](EN-UO-Topic-character-Part-4#uo-sex) · [Deutsch](DE-UO-Topic-character-Part-4#uo-sex) · [Français](FR-UO-Topic-character-Part-4#uo-sex) · [Italiano](IT-UO-Topic-character-Part-4#uo-sex) · [Español](ES-UO-Topic-character-Part-4#uo-sex) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-sex) · [日本語](JA-UO-Topic-character-Part-4#uo-sex) · [한국어](KO-UO-Topic-character-Part-4#uo-sex)

<a name="uo-sex-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.Sex();
```

Читает код пола и расы из модели клиента.

<a name="uo-sex-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-sex-возвращает"></a>
### Возвращает

int — совместимый код: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. Без персонажа также 0, поэтому для наличия проверяйте Exists(self). Это не простой bool female.

<a name="uo-sex-поведение"></a>
### Поведение

- Читаются уже полученные локальные данные. Запрос не открывает status и не заставляет сервер прислать обновление. После смерти, перехода карты или удаления объекта значения могут измениться между двумя вызовами.
- Это функции чтения: присваивание результата переменной сохраняет снимок. Оно не изменяет характеристику персонажа. Имена нечувствительны к регистру; используйте именно показанную форму с нужным числом аргументов.

<a name="uo-sex-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-sex-1-вывести-текущее-значение-своего-персонажа--прямой-скрипт"></a>
#### 1. Вывести текущее значение своего персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Вызов без аргументов относится к self. Код пола и расы сохраняется в value.
- Convert.ToString преобразует число для вывода и не меняет смысл результата.

```csharp
var value = UO.Sex();
UO.Print("Sex: " + Convert.ToString(value));
```

<a name="uo-sex-2-использовать-значение-в-прикладной-проверке--функция-сценария"></a>
#### 2. Использовать значение в прикладной проверке — функция сценария

**Параметры и ход выполнения:**

- Значение читается один раз без аргументов. Код пола и расы используется в показанном расчёте или условии.
- Числовые пороги — пример условий скрипта, а не новые пределы клиента. Поле сохраняет серверные единицы и ограничения, описанные выше.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Sex();
    if (Truth(value == 4) || Truth(value == 5))
    {
        UO.Print("Gargoyle sex/race code");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-sex-3-наблюдать-изменение-за-одну-секунду--класс-сценария"></a>
#### 3. Наблюдать изменение за одну секунду — класс сценария

**Параметры и ход выполнения:**

- Оба вызова без аргумента читают своё текущее значение. UO.Wait(1000) даёт паузу в миллисекундах между снимками.
- Сравнивается изменение: код пола и расы. Пример ничего не изменяет в мире и не ждёт бесконечно. События внутри этой секунды могут быть пропущены.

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
        var before = UO.Sex();
        await Delay(1000);
        var after = UO.Sex();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-stam"></a>
## UO.Stam

[Українська](UO-Topic-character-Part-4#uo-stam) · [Русский](RU-UO-Topic-character-Part-4#uo-stam) · [English](EN-UO-Topic-character-Part-4#uo-stam) · [Deutsch](DE-UO-Topic-character-Part-4#uo-stam) · [Français](FR-UO-Topic-character-Part-4#uo-stam) · [Italiano](IT-UO-Topic-character-Part-4#uo-stam) · [Español](ES-UO-Topic-character-Part-4#uo-stam) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-stam) · [日本語](JA-UO-Topic-character-Part-4#uo-stam) · [한국어](KO-UO-Topic-character-Part-4#uo-stam)

<a name="uo-stam-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.Stam();
```

Читает текущую выносливость из локальной модели.

<a name="uo-stam-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-stam-возвращает"></a>
### Возвращает

int — значение поля Stamina, не процент и не bool. 0 бывает настоящим значением или признаком отсутствующих данных. Нулевой максимум нельзя использовать как делитель. У чужого mobile значения могут быть неизвестны. HP/HitsMax могут содержать относительную шкалу сервера вместо точных очков. HP=0 не доказывает смерть; для этого есть Dead/IsDead.

<a name="uo-stam-поведение"></a>
### Поведение

- Команда не открывает status и не запрашивает обновление сервера. Клиент только читает уже загруженные данные. Не меняет характеристики и не отправляет пакеты.
- Результат — отдельное чтение. Мир может измениться между Exists и следующим вызовом; несколько запросов не образуют атомарный снимок.
- При чтении объекта World.Get отвергает отсутствующий или IsDestroyed и получается 0. HP/HitsMax читаются у Entity, включая предметы с этими полями; Mana/Stamina — только у Mobile. Без аргумента читается self. Одноимённый вариант без параметров не обязательно имеет вариант с ID: смотрите сигнатуры.
- Чтение без аргументов тоже возвращает 0 для отсутствующего или уничтоженного Player. Это относится и к прямым Mana/Stamina и их максимумам, а не только к формам через World.Get. Присутствующий мёртвый персонаж может сохранять значения.

<a name="uo-stam-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-stam-1-вывести-значение-своего-персонажа--прямой-скрипт"></a>
#### 1. Вывести значение своего персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Вызов без аргументов читает self. value сохраняет одно число, Convert.ToString преобразует его только для сообщения.

```csharp
var value = UO.Stam();
UO.Print("Stam: " + Convert.ToString(value));
```

<a name="uo-stam-2-применить-значение-в-проверке-или-расчёте--функция-сценария"></a>
#### 2. Применить значение в проверке или расчёте — функция сценария

**Параметры и ход выполнения:**

- Показан прикладной порог или расчёт для этого поля. Числа в условии — настройки примера, не пределы сервера. Перед делением на максимум проверяется его положительность.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Stam();
    if (Truth(value < 15))
    {
        UO.Print("Known stamina is below the movement threshold of 15");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-stam-3-полная-вспомогательная-функция-readvalue--класс-сценария"></a>
#### 3. Полная вспомогательная функция ReadValue — класс сценария

**Параметры и ход выполнения:**

- У этого имени нет формы с ID. ReadValue без параметров читает self; два вызова разделены UO.Wait(1000). Сравнение двух снимков может пропустить промежуточные изменения.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.Stam();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-stamina"></a>
## UO.Stamina

[Українська](UO-Topic-character-Part-4#uo-stamina) · [Русский](RU-UO-Topic-character-Part-4#uo-stamina) · [English](EN-UO-Topic-character-Part-4#uo-stamina) · [Deutsch](DE-UO-Topic-character-Part-4#uo-stamina) · [Français](FR-UO-Topic-character-Part-4#uo-stamina) · [Italiano](IT-UO-Topic-character-Part-4#uo-stamina) · [Español](ES-UO-Topic-character-Part-4#uo-stamina) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-stamina) · [日本語](JA-UO-Topic-character-Part-4#uo-stamina) · [한국어](KO-UO-Topic-character-Part-4#uo-stamina)

<a name="uo-stamina-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Stamina();
```

Читает текущую выносливость из локальной модели.

<a name="uo-stamina-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-stamina-возвращает"></a>
### Возвращает

int — значение поля Stamina, не процент и не bool. 0 бывает настоящим значением или признаком отсутствующих данных. Нулевой максимум нельзя использовать как делитель. У чужого mobile значения могут быть неизвестны. HP/HitsMax могут содержать относительную шкалу сервера вместо точных очков. HP=0 не доказывает смерть; для этого есть Dead/IsDead.

<a name="uo-stamina-поведение"></a>
### Поведение

- Команда не открывает status и не запрашивает обновление сервера. Клиент только читает уже загруженные данные. Не меняет характеристики и не отправляет пакеты.
- Результат — отдельное чтение. Мир может измениться между Exists и следующим вызовом; несколько запросов не образуют атомарный снимок.
- При чтении объекта World.Get отвергает отсутствующий или IsDestroyed и получается 0. HP/HitsMax читаются у Entity, включая предметы с этими полями; Mana/Stamina — только у Mobile. Без аргумента читается self. Одноимённый вариант без параметров не обязательно имеет вариант с ID: смотрите сигнатуры.
- Чтение без аргументов тоже возвращает 0 для отсутствующего или уничтоженного Player. Это относится и к прямым Mana/Stamina и их максимумам, а не только к формам через World.Get. Присутствующий мёртвый персонаж может сохранять значения.

<a name="uo-stamina-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-stamina-1-вывести-значение-своего-персонажа--прямой-скрипт"></a>
#### 1. Вывести значение своего персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Вызов без аргументов читает self. value сохраняет одно число, Convert.ToString преобразует его только для сообщения.

```csharp
var value = UO.Stamina();
UO.Print("Stamina: " + Convert.ToString(value));
```

<a name="uo-stamina-2-применить-значение-в-проверке-или-расчёте--функция-сценария"></a>
#### 2. Применить значение в проверке или расчёте — функция сценария

**Параметры и ход выполнения:**

- Показан прикладной порог или расчёт для этого поля. Числа в условии — настройки примера, не пределы сервера. Перед делением на максимум проверяется его положительность.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Stamina();
    if (Truth(value < 15))
    {
        UO.Print("Known stamina is below the movement threshold of 15");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-stamina-3-полная-вспомогательная-функция-readvalue--класс-сценария"></a>
#### 3. Полная вспомогательная функция ReadValue — класс сценария

**Параметры и ход выполнения:**

- У этого имени нет формы с ID. ReadValue без параметров читает self; два вызова разделены UO.Wait(1000). Сравнение двух снимков может пропустить промежуточные изменения.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.Stamina();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-str"></a>
## UO.Str

[Українська](UO-Topic-character-Part-4#uo-str) · [Русский](RU-UO-Topic-character-Part-4#uo-str) · [English](EN-UO-Topic-character-Part-4#uo-str) · [Deutsch](DE-UO-Topic-character-Part-4#uo-str) · [Français](FR-UO-Topic-character-Part-4#uo-str) · [Italiano](IT-UO-Topic-character-Part-4#uo-str) · [Español](ES-UO-Topic-character-Part-4#uo-str) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-str) · [日本語](JA-UO-Topic-character-Part-4#uo-str) · [한국어](KO-UO-Topic-character-Part-4#uo-str)

<a name="uo-str-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Str();
```

Читает текущую силу (Strength, Convert.ToString) персонажа.

<a name="uo-str-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-str-возвращает"></a>
### Возвращает

int — текущие очки характеристики, 0..65535 в модели клиента; не процент, ID, навык, режим блокировки или bool. 0 также означает отсутствие/удаление персонажа или недоступный объект. Сравнивайте с числовым требованием, не == true. Это не предел характеристики и не гарантированное базовое значение без модификаторов.

<a name="uo-str-поведение"></a>
### Поведение

- Команда не принимает аргументов. Используйте точные сигнатуры выше.
- Читает Player.Strength, если Player существует и не уничтожен; иначе 0. Присутствующий мёртвый персонаж не является удалённым объектом. Характеристика не вычисляется из HP, маны или выносливости.
- GetStr/GetInt/GetDex принимают ObjID. Данные PlayerMobile доступны только для self; для другого serial — 0, даже для загруженного mobile. Чужая характеристика не подставляется и не угадывается.
- Invoke читает на игровом потоке с возможностью отменить ожидание скриптом. Не запрашивает status, не открывает target, не посылает пакет, не меняет характеристику и не добавляет задержку.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.
- Равнозначные имена характеристики с UO. и без него, без учёта регистра: `Convert.ToString Strength GetStr GetStrength`.

<a name="uo-str-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-str-1-прочитать-и-вывести-очки--прямой-скрипт"></a>
#### 1. Прочитать и вывести очки — прямой скрипт

**Параметры и ход выполнения:**

- value сохраняет числовой результат; Convert.ToString лишь форматирует его для журнала. Аргументов и действия персонажа нет.

```csharp
var value = UO.Str();
UO.Print("Strength: " + Convert.ToString(value));
```

<a name="uo-str-2-сравнить-два-снимка--функция-сценария"></a>
#### 2. Сравнить два снимка — функция сценария

**Параметры и ход выполнения:**

- before и after разделяет 1000 мс; UO.Wait добавлен в пример. change=after-before бывает положительным, нулевым или отрицательным. Сам по себе он не различает все промежуточные обновления и выход из мира.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Str();
    await Delay(1000);
    var after = UO.Str();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-str-3-полная-функция-проверки-требования--класс-сценария"></a>
#### 3. Полная функция проверки требования — класс сценария

**Параметры и ход выполнения:**

- minimum=80 — пример требования, не предел клиента. AttributeAtLeast(minimum) отвергает отсутствующего персонажа, один раз читает характеристику и возвращает bool: true или false по условию >= minimum. Логическое значение даёт сравнение, не сама характеристика.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Str();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-strength"></a>
## UO.Strength

[Українська](UO-Topic-character-Part-4#uo-strength) · [Русский](RU-UO-Topic-character-Part-4#uo-strength) · [English](EN-UO-Topic-character-Part-4#uo-strength) · [Deutsch](DE-UO-Topic-character-Part-4#uo-strength) · [Français](FR-UO-Topic-character-Part-4#uo-strength) · [Italiano](IT-UO-Topic-character-Part-4#uo-strength) · [Español](ES-UO-Topic-character-Part-4#uo-strength) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-strength) · [日本語](JA-UO-Topic-character-Part-4#uo-strength) · [한국어](KO-UO-Topic-character-Part-4#uo-strength)

<a name="uo-strength-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Strength();
```

Читает текущую силу (Strength, Convert.ToString) персонажа.

<a name="uo-strength-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-strength-возвращает"></a>
### Возвращает

int — текущие очки характеристики, 0..65535 в модели клиента; не процент, ID, навык, режим блокировки или bool. 0 также означает отсутствие/удаление персонажа или недоступный объект. Сравнивайте с числовым требованием, не == true. Это не предел характеристики и не гарантированное базовое значение без модификаторов.

<a name="uo-strength-поведение"></a>
### Поведение

- Команда не принимает аргументов. Используйте точные сигнатуры выше.
- Читает Player.Strength, если Player существует и не уничтожен; иначе 0. Присутствующий мёртвый персонаж не является удалённым объектом. Характеристика не вычисляется из HP, маны или выносливости.
- GetStr/GetInt/GetDex принимают ObjID. Данные PlayerMobile доступны только для self; для другого serial — 0, даже для загруженного mobile. Чужая характеристика не подставляется и не угадывается.
- Invoke читает на игровом потоке с возможностью отменить ожидание скриптом. Не запрашивает status, не открывает target, не посылает пакет, не меняет характеристику и не добавляет задержку.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.
- Равнозначные имена характеристики с UO. и без него, без учёта регистра: `Convert.ToString Strength GetStr GetStrength`.

<a name="uo-strength-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-strength-1-прочитать-и-вывести-очки--прямой-скрипт"></a>
#### 1. Прочитать и вывести очки — прямой скрипт

**Параметры и ход выполнения:**

- value сохраняет числовой результат; Convert.ToString лишь форматирует его для журнала. Аргументов и действия персонажа нет.

```csharp
var value = UO.Strength();
UO.Print("Strength: " + Convert.ToString(value));
```

<a name="uo-strength-2-сравнить-два-снимка--функция-сценария"></a>
#### 2. Сравнить два снимка — функция сценария

**Параметры и ход выполнения:**

- before и after разделяет 1000 мс; UO.Wait добавлен в пример. change=after-before бывает положительным, нулевым или отрицательным. Сам по себе он не различает все промежуточные обновления и выход из мира.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Strength();
    await Delay(1000);
    var after = UO.Strength();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-strength-3-полная-функция-проверки-требования--класс-сценария"></a>
#### 3. Полная функция проверки требования — класс сценария

**Параметры и ход выполнения:**

- minimum=80 — пример требования, не предел клиента. AttributeAtLeast(minimum) отвергает отсутствующего персонажа, один раз читает характеристику и возвращает bool: true или false по условию >= minimum. Логическое значение даёт сравнение, не сама характеристика.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Strength();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-ticksdead"></a>
## UO.TicksDead

[Українська](UO-Topic-character-Part-4#uo-ticksdead) · [Русский](RU-UO-Topic-character-Part-4#uo-ticksdead) · [English](EN-UO-Topic-character-Part-4#uo-ticksdead) · [Deutsch](DE-UO-Topic-character-Part-4#uo-ticksdead) · [Français](FR-UO-Topic-character-Part-4#uo-ticksdead) · [Italiano](IT-UO-Topic-character-Part-4#uo-ticksdead) · [Español](ES-UO-Topic-character-Part-4#uo-ticksdead) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-ticksdead) · [日本語](JA-UO-Topic-character-Part-4#uo-ticksdead) · [한국어](KO-UO-Topic-character-Part-4#uo-ticksdead)

<a name="uo-ticksdead-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.TicksDead();
```

Читает или впервые устанавливает отметку замеченной смерти.

<a name="uo-ticksdead-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-ticksdead-возвращает"></a>
### Возвращает

int — UO.Timer в десятых секунды от старта runtime, первоначально 0. Не число смертей и не длительность смерти.

<a name="uo-ticksdead-поведение"></a>
### Поведение

- При каждом вызове, если bridge.Dead()!=0 и ticksDead==0, сохраняет Timer(). Иначе возвращает прежнее ticksDead. После оживления поле этим методом не сбрасывается.
- Это отметка первого вызова TicksDead во время замеченной смерти, не точное время серверного события. В первой десятой секунды значение 0 может быть установлено повторно.

<a name="uo-ticksdead-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-ticksdead-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Читает или впервые устанавливает отметку замеченной смерти.

```csharp
UO.Print(UO.TicksDead());
```

<a name="uo-ticksdead-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- При каждом вызове, если bridge.Dead()!=0 и ticksDead==0, сохраняет Timer(). Иначе возвращает прежнее ticksDead. После оживления поле этим методом не сбрасывается.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsDead()))
    {
        var stamp = UO.TicksDead();
        UO.Print(UO.Timer() - stamp);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ticksdead-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Это отметка первого вызова TicksDead во время замеченной смерти, не точное время серверного события. В первой десятой секунды значение 0 может быть установлено повторно.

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
        var before = UO.TicksDead();
        UO.Wait(500);
        UO.Print(before = UO.TicksDead());
        return null;
    }
}
```

---

<a name="uo-togglefly"></a>
## UO.ToggleFly

[Українська](UO-Topic-character-Part-4#uo-togglefly) · [Русский](RU-UO-Topic-character-Part-4#uo-togglefly) · [English](EN-UO-Topic-character-Part-4#uo-togglefly) · [Deutsch](DE-UO-Topic-character-Part-4#uo-togglefly) · [Français](FR-UO-Topic-character-Part-4#uo-togglefly) · [Italiano](IT-UO-Topic-character-Part-4#uo-togglefly) · [Español](ES-UO-Topic-character-Part-4#uo-togglefly) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-togglefly) · [日本語](JA-UO-Topic-character-Part-4#uo-togglefly) · [한국어](KO-UO-Topic-character-Part-4#uo-togglefly)

<a name="uo-togglefly-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ToggleFly();
```

Запрашивает переключение полёта собственного Gargoyle: с земли — в полёт, из полёта — на землю. Это действие, а UO.Flying() только проверяет состояние. Команда пригодится перед маршрутом, требующим определённого режима.

<a name="uo-togglefly-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-togglefly-возвращает"></a>
### Возвращает

void — значения нет. Это не true/false и не подтверждение сервера. Фактический результат проверяйте через UO.Flying() после обработки серверного ответа.

<a name="uo-togglefly-поведение"></a>
### Поведение

- Единственная форма — UO.ToggleFly(), без ID, координат и параметра true/false. Относится к своему персонажу; полёт другого mobile изменить нельзя.
- Отправляет запрос 0xBF с подкомандой 0x0032. Сам вызов не проверяет расу, версию протокола, разрешения сервера и текущий режим; выбирайте его для собственного Gargoyle на сервере с поддержкой полёта.
- Сервер может отказать, а обновление состояния приходит позже. Не вызывайте ToggleFly в цикле ожидания: повторный запрос может отменить предыдущее переключение. Отправьте один запрос и читайте Flying до тайм-аута.
- Высота Z и признак полёта — разные данные. UO.Flying() возвращает int 1/true либо 0/false; false также возможен при отсутствии персонажа или старом протоколе.

<a name="uo-togglefly-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-togglefly-1-включить-полёт-при-необходимости-и-проверить-результат--прямой-скрипт"></a>
#### 1. Включить полёт при необходимости и проверить результат — прямой скрипт

**Параметры и ход выполнения:**

- Пример предназначен для своего Gargoyle на поддерживающем полёт сервере. EnsureFlight(timeoutMs) возвращает 1/true, если наблюдён полёт, иначе 0/false. 2000 — предел ожидания в миллисекундах; проверки каждые 50 мс. Если уже летите, ToggleFly не вызывается. Отправляется не больше одного запроса, затем проверяется ответное состояние. Пауза скрипта/задержка планировщика могут увеличить реальное время.

```csharp
if (Truth(await EnsureFlight(2000)))
{
    UO.Print("Flight confirmed; ready for the next stage");
}
else
{
    UO.Print("Flight not confirmed; route was not started");
}

async Task<dynamic> EnsureFlight(dynamic timeoutMs)
{
    if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
    {
        return false;
    }
    if (Truth(UO.Flying()))
    {
        return true;
    }
    UO.ToggleFly();
    var waited = 0;
    while (Truth(waited < timeoutMs))
    {
        if (!(Truth(UO.Connected())))
        {
            return false;
        }
        if (Truth(UO.Flying()))
        {
            return true;
        }
        await Delay(50);
        waited += 50;
    }
    return UO.Flying();
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-togglefly-2-запросить-посадку-только-во-время-полёта--функция-сценария"></a>
#### 2. Запросить посадку только во время полёта — функция сценария

**Параметры и ход выполнения:**

- До 40 ожиданий по 50 мс, только один запрос. Проверка Connected не даёт принять отключение за успешную посадку. Пауза скрипта может увеличить реальное время.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()) && Truth(UO.Flying()))
    {
        UO.ToggleFly();
        var checks = 0;
        while (Truth(UO.Connected()) && Truth(UO.Flying()) && Truth(checks < 40))
        {
            await Delay(50);
            checks += 1;
        }

        if (Truth(UO.Connected()) && !(Truth(UO.Flying())))
        {
            UO.Print("Landing state observed");
        }
        else
        {
            UO.Print("Landing not confirmed");
        }
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-togglefly-3-команда-ручного-переключения-для-горячей-клавиши--класс-сценария"></a>
#### 3. Команда ручного переключения для горячей клавиши — класс сценария

**Параметры и ход выполнения:**

- Назначьте Main на клавишу для одного запроса переключения. Это не EnsureFlight: повторное нажатие во время полёта запрашивает посадку. Повтор клавиши или два параллельных скрипта могут послать несколько запросов; ограничитель здесь не устанавливается.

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
        if (Truth(UO.Connected()) && !(Truth(UO.Dead())))
        {
            UO.ToggleFly();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-undress"></a>
## UO.Undress

[Українська](UO-Topic-character-Part-4#uo-undress) · [Русский](RU-UO-Topic-character-Part-4#uo-undress) · [English](EN-UO-Topic-character-Part-4#uo-undress) · [Deutsch](DE-UO-Topic-character-Part-4#uo-undress) · [Français](FR-UO-Topic-character-Part-4#uo-undress) · [Italiano](IT-UO-Topic-character-Part-4#uo-undress) · [Español](ES-UO-Topic-character-Part-4#uo-undress) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-undress) · [日本語](JA-UO-Topic-character-Part-4#uo-undress) · [한국어](KO-UO-Topic-character-Part-4#uo-undress)

<a name="uo-undress-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Undress();
```

Снимает одежду и доспехи со слоёв 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Руки, волосы, бороду, рюкзак, верховое животное и банк не затрагивает.

<a name="uo-undress-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-undress-возвращает"></a>
### Возвращает

Числовой флаг int: 1 (условие выполнено) — локальная операция принята, 0 (условие не выполнено) — отказ. Это не подтверждение сервера, не ID и не количество. Сервер может отказать позже; проверяйте фактическую экипировку после ответа.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-undress-поведение"></a>
### Поведение

- Нужны загруженные предметы и свободная рука перетаскивания. При снятии требуется настоящий рюкзак self: запасной GrabBag не используется. Неизвестные, уничтоженные и неподходящие вещи дают отказ. Чужие предметы нельзя снять через UnequipItems. Набор не является атомарной транзакцией.
- EquipItems/UnequipItems применяют DressSpeed после принятой операции перед следующим элементом; Disarm/Undress — после каждого занятого слоя. Снятие дополнительно соблюдает DropDelay при принятом переносе. Одноимённые настройки других runtime не меняются; ускорение не отменяет ограничения сервера.
- Неверная форма вызова, неизвестное имя слоя или непереводимое в число значение могут вызвать ошибку скрипта вместо 0. Снимок экипировки содержит только уже загруженные данные. В помощнике ChangeAndConfirm layer=1 — правая рука: для другой вещи передайте её реальный слой.
- Для массива 1 означает, что приняты все перечисленные операции; при любом отказе возвращается 0. Остальные элементы всё равно обрабатываются, отката нет. Пустой массив даёт 1 без действий. Disarm/Undress дают 1 также при уже пустых нужных слоях; частичный отказ даёт 0.
- [UO.EquipItems](RU-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](RU-UO-Topic-character-Part-4#uo-unequipitems) · [UO.DressSpeed](RU-UO-Topic-character#uo-dressspeed) · [UO.DropDelay](RU-UO-Topic-items#uo-dropdelay) · [UO.ObjAtLayerEx](RU-UO-Topic-character-Part-3#uo-objatlayerex)

<a name="uo-undress-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-undress-1-undress--один-выбранный-предмет-или-слой--прямой-скрипт"></a>
#### 1. Undress — Один выбранный предмет или слой — прямой скрипт

**Параметры и ход выполнения:**

- Сначала выберите подходящую вещь в игре: lasttarget — её ID. В примере Equip/WearItem слой 1 требует оружие правой руки. Unequip(1) снимает правую руку; Disarm/Undress работают со своими фиксированными слоями. После отказа нет автоматических повторов.

```csharp
return UO.Undress();
```

<a name="uo-undress-2-undress--два-предмета-и-сохранённые-id--функция-сценария"></a>
#### 2. Undress — Два предмета и сохранённые ID — функция сценария

**Параметры и ход выполнения:**

- Для надевания 0x0F5E — пример меча, 0x1B76 — пример щита. FindType ищет их среди загруженных вещей рюкзака, ASC преобразует возвращённый hex-ID. Для снятия читаются собственные текущие слои. Если нужной вещи нет, сценарий завершается. Массив хранит два ID; каждый предмет переносится целиком.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var first = UO.ObjAtLayerEx(5, UO.Self());
    var second = UO.ObjAtLayerEx(4, UO.Self());
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    return UO.Undress();
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-undress-3-undress--полная-функция-с-ограниченным-ожиданием--класс-сценария"></a>
#### 3. Undress — Полная функция с ограниченным ожиданием — класс сценария

**Параметры и ход выполнения:**

- ChangeAndConfirm выполняет команду один раз. Затем до 20 раз проверяет фактическое состояние с паузой 100 мс. 1 — проверка увидела ожидаемое состояние, 0 — отказ или истёкшее ожидание. Это результат нашего помощника, не новая встроенная команда. Сам вызов операции тоже может занять время.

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
        return ChangeAndConfirm();
        return null;
    }

    dynamic ChangeAndConfirm()
    {
        if (!(Truth(UO.Undress())))
        {
            return 0;
        }

        dynamic[] layers = new dynamic[checked((int)(16) + 1)];
        layers[0] = 3;
        layers[1] = 4;
        layers[2] = 5;
        layers[3] = 6;
        layers[4] = 7;
        layers[5] = 8;
        layers[6] = 10;
        layers[7] = 12;
        layers[8] = 13;
        layers[9] = 14;
        layers[10] = 17;
        layers[11] = 18;
        layers[12] = 19;
        layers[13] = 20;
        layers[14] = 22;
        layers[15] = 23;
        layers[16] = 24;
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            dynamic empty = true;
            for (int i = (int)(0); i <= ArrayLength(layers) - 1; i += (int)(1))
            {
                if (Truth(UO.ObjAtLayerEx(layers[i], UO.Self()) != 0))
                {
                    empty = false;
                }
            }

            if (Truth(empty))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-unequip"></a>
## UO.Unequip

[Українська](UO-Topic-character-Part-4#uo-unequip) · [Русский](RU-UO-Topic-character-Part-4#uo-unequip) · [English](EN-UO-Topic-character-Part-4#uo-unequip) · [Deutsch](DE-UO-Topic-character-Part-4#uo-unequip) · [Français](FR-UO-Topic-character-Part-4#uo-unequip) · [Italiano](IT-UO-Topic-character-Part-4#uo-unequip) · [Español](ES-UO-Topic-character-Part-4#uo-unequip) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-unequip) · [日本語](JA-UO-Topic-character-Part-4#uo-unequip) · [한국어](KO-UO-Topic-character-Part-4#uo-unequip)

<a name="uo-unequip-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Unequip(object? arg0);
```

Снимает свою вещь с указанного слоя в собственный рюкзак.

<a name="uo-unequip-параметры"></a>
### Параметры

- `layer` — Номер слоя, например 1 — правая рука, 2 — левая. Equip и Unequip также принимают имя слоя, например "Rhand". WearItem использует числовой слой. Слой должен совпадать с wearable-слоем предмета; это не graphic и не ID.
- `Layer` — Номер слоя, например 1 — правая рука, 2 — левая. Equip и Unequip также принимают имя слоя, например "Rhand". WearItem использует числовой слой. Слой должен совпадать с wearable-слоем предмета; это не graphic и не ID.

<a name="uo-unequip-возвращает"></a>
### Возвращает

Числовой флаг int: 1 (условие выполнено) — локальная операция принята, 0 (условие не выполнено) — отказ. Это не подтверждение сервера, не ID и не количество. Сервер может отказать позже; проверяйте фактическую экипировку после ответа.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-unequip-поведение"></a>
### Поведение

- Нужны загруженные предметы и свободная рука перетаскивания. При снятии требуется настоящий рюкзак self: запасной GrabBag не используется. Неизвестные, уничтоженные и неподходящие вещи дают отказ. Чужие предметы нельзя снять через UnequipItems. Набор не является атомарной транзакцией.
- EquipItems/UnequipItems применяют DressSpeed после принятой операции перед следующим элементом; Disarm/Undress — после каждого занятого слоя. Снятие дополнительно соблюдает DropDelay при принятом переносе. Одноимённые настройки других runtime не меняются; ускорение не отменяет ограничения сервера.
- Неверная форма вызова, неизвестное имя слоя или непереводимое в число значение могут вызвать ошибку скрипта вместо 0. Снимок экипировки содержит только уже загруженные данные. В помощнике ChangeAndConfirm layer=1 — правая рука: для другой вещи передайте её реальный слой.
- [UO.EquipItems](RU-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](RU-UO-Topic-character-Part-4#uo-unequipitems) · [UO.DressSpeed](RU-UO-Topic-character#uo-dressspeed) · [UO.DropDelay](RU-UO-Topic-items#uo-dropdelay) · [UO.ObjAtLayerEx](RU-UO-Topic-character-Part-3#uo-objatlayerex)

<a name="uo-unequip-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-unequip-1-unequip--один-выбранный-предмет-или-слой--прямой-скрипт"></a>
#### 1. Unequip — Один выбранный предмет или слой — прямой скрипт

**Параметры и ход выполнения:**

- Сначала выберите подходящую вещь в игре: lasttarget — её ID. В примере Equip/WearItem слой 1 требует оружие правой руки. Unequip(1) снимает правую руку; Disarm/Undress работают со своими фиксированными слоями. После отказа нет автоматических повторов.

```csharp
return UO.Unequip(1);
```

<a name="uo-unequip-2-unequip--два-предмета-и-сохранённые-id--функция-сценария"></a>
#### 2. Unequip — Два предмета и сохранённые ID — функция сценария

**Параметры и ход выполнения:**

- Для надевания 0x0F5E — пример меча, 0x1B76 — пример щита. FindType ищет их среди загруженных вещей рюкзака, ASC преобразует возвращённый hex-ID. Для снятия читаются собственные текущие слои. Если нужной вещи нет, сценарий завершается. Массив хранит два ID; каждый предмет переносится целиком.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var first = UO.ObjAtLayerEx(1, UO.Self());
    var second = UO.ObjAtLayerEx(2, UO.Self());
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    var firstOk = UO.Unequip(1);
    var secondOk = UO.Unequip(2);
    return firstOk != 0 && secondOk != 0;
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-unequip-3-unequip--полная-функция-с-ограниченным-ожиданием--класс-сценария"></a>
#### 3. Unequip — Полная функция с ограниченным ожиданием — класс сценария

**Параметры и ход выполнения:**

- ChangeAndConfirm выполняет команду один раз. Затем до 20 раз проверяет фактическое состояние с паузой 100 мс. 1 — проверка увидела ожидаемое состояние, 0 — отказ или истёкшее ожидание. Это результат нашего помощника, не новая встроенная команда. Сам вызов операции тоже может занять время.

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
        var item = UO.ObjAtLayerEx(1, UO.Self());
        return ChangeAndConfirm(1, item);
        return null;
    }

    dynamic ChangeAndConfirm(dynamic layer, dynamic item)
    {
        if (Truth(item == 0))
        {
            return 0;
        }

        if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) != item))
        {
            return 0;
        }

        if (!(Truth(UO.Unequip(layer))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == 0))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-unequipitems"></a>
## UO.UnequipItems

[Українська](UO-Topic-character-Part-4#uo-unequipitems) · [Русский](RU-UO-Topic-character-Part-4#uo-unequipitems) · [English](EN-UO-Topic-character-Part-4#uo-unequipitems) · [Deutsch](DE-UO-Topic-character-Part-4#uo-unequipitems) · [Français](FR-UO-Topic-character-Part-4#uo-unequipitems) · [Italiano](IT-UO-Topic-character-Part-4#uo-unequipitems) · [Español](ES-UO-Topic-character-Part-4#uo-unequipitems) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-unequipitems) · [日本語](JA-UO-Topic-character-Part-4#uo-unequipitems) · [한국어](KO-UO-Topic-character-Part-4#uo-unequipitems)

<a name="uo-unequipitems-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.UnequipItems(object? arg0);
```

Снимает перечисленные собственные надетые вещи в рюкзак. ID чужой вещи не снимает вашу вещь с того же слоя.

<a name="uo-unequipitems-параметры"></a>
### Параметры

- `Items` — Обязательный ID или массив ID предметов. Элементы массива — числа или числовые hex-строки. Одиночный аргумент также принимает "lasttarget"/имя AddObject. Для массива используйте объявление переменной items[1] для двух элементов с индексами 0 и 1. Передаются вещи, а не номера слоёв и не type.

<a name="uo-unequipitems-возвращает"></a>
### Возвращает

Числовой флаг int: 1 (условие выполнено) — локальная операция принята, 0 (условие не выполнено) — отказ. Это не подтверждение сервера, не ID и не количество. Сервер может отказать позже; проверяйте фактическую экипировку после ответа.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-unequipitems-поведение"></a>
### Поведение

- Нужны загруженные предметы и свободная рука перетаскивания. При снятии требуется настоящий рюкзак self: запасной GrabBag не используется. Неизвестные, уничтоженные и неподходящие вещи дают отказ. Чужие предметы нельзя снять через UnequipItems. Набор не является атомарной транзакцией.
- EquipItems/UnequipItems применяют DressSpeed после принятой операции перед следующим элементом; Disarm/Undress — после каждого занятого слоя. Снятие дополнительно соблюдает DropDelay при принятом переносе. Одноимённые настройки других runtime не меняются; ускорение не отменяет ограничения сервера.
- Неверная форма вызова, неизвестное имя слоя или непереводимое в число значение могут вызвать ошибку скрипта вместо 0. Снимок экипировки содержит только уже загруженные данные. В помощнике ChangeAndConfirm layer=1 — правая рука: для другой вещи передайте её реальный слой.
- Для массива 1 означает, что приняты все перечисленные операции; при любом отказе возвращается 0. Остальные элементы всё равно обрабатываются, отката нет. Пустой массив даёт 1 без действий. Disarm/Undress дают 1 также при уже пустых нужных слоях; частичный отказ даёт 0.
- [UO.EquipItems](RU-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](RU-UO-Topic-character-Part-4#uo-unequipitems) · [UO.DressSpeed](RU-UO-Topic-character#uo-dressspeed) · [UO.DropDelay](RU-UO-Topic-items#uo-dropdelay) · [UO.ObjAtLayerEx](RU-UO-Topic-character-Part-3#uo-objatlayerex)

<a name="uo-unequipitems-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-unequipitems-1-unequipitems--один-выбранный-предмет-или-слой--прямой-скрипт"></a>
#### 1. UnequipItems — Один выбранный предмет или слой — прямой скрипт

**Параметры и ход выполнения:**

- Сначала выберите подходящую вещь в игре: lasttarget — её ID. В примере Equip/WearItem слой 1 требует оружие правой руки. Unequip(1) снимает правую руку; Disarm/Undress работают со своими фиксированными слоями. После отказа нет автоматических повторов.

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.UnequipItems(item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-unequipitems-2-unequipitems--два-предмета-и-сохранённые-id--функция-сценария"></a>
#### 2. UnequipItems — Два предмета и сохранённые ID — функция сценария

**Параметры и ход выполнения:**

- Для надевания 0x0F5E — пример меча, 0x1B76 — пример щита. FindType ищет их среди загруженных вещей рюкзака, ASC преобразует возвращённый hex-ID. Для снятия читаются собственные текущие слои. Если нужной вещи нет, сценарий завершается. Массив хранит два ID; каждый предмет переносится целиком.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var first = UO.ObjAtLayerEx(1, UO.Self());
    var second = UO.ObjAtLayerEx(2, UO.Self());
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    dynamic[] items = new dynamic[checked((int)(1) + 1)];
    items[0] = first;
    items[1] = second;
    return UO.UnequipItems(items);
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-unequipitems-3-unequipitems--полная-функция-с-ограниченным-ожиданием--класс-сценария"></a>
#### 3. UnequipItems — Полная функция с ограниченным ожиданием — класс сценария

**Параметры и ход выполнения:**

- ChangeAndConfirm выполняет команду один раз. Затем до 20 раз проверяет фактическое состояние с паузой 100 мс. 1 — проверка увидела ожидаемое состояние, 0 — отказ или истёкшее ожидание. Это результат нашего помощника, не новая встроенная команда. Сам вызов операции тоже может занять время.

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

        if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) != item))
        {
            return 0;
        }

        if (!(Truth(UO.UnequipItems(item))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == 0))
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

---

<a name="uo-unsetarm"></a>
## UO.UnsetArm

[Українська](UO-Topic-character-Part-4#uo-unsetarm) · [Русский](RU-UO-Topic-character-Part-4#uo-unsetarm) · [English](EN-UO-Topic-character-Part-4#uo-unsetarm) · [Deutsch](DE-UO-Topic-character-Part-4#uo-unsetarm) · [Français](FR-UO-Topic-character-Part-4#uo-unsetarm) · [Italiano](IT-UO-Topic-character-Part-4#uo-unsetarm) · [Español](ES-UO-Topic-character-Part-4#uo-unsetarm) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-unsetarm) · [日本語](JA-UO-Topic-character-Part-4#uo-unsetarm) · [한국어](KO-UO-Topic-character-Part-4#uo-unsetarm)

<a name="uo-unsetarm-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.UnsetArm(object? arg0);
```

Удаляет запись именованного набора оружия, не разоружая персонажа.

<a name="uo-unsetarm-параметры"></a>
### Параметры

- `name` — Строковое имя набора, например "travel" или "battle". Имена нечувствительны к регистру. Наборы одежды и оружия хранятся отдельно: одинаковое имя допустимо в обоих. Это не ID вещи и не имя файла. Только SetDress допускает отсутствие имени: тогда записывается отдельный набор для DressSavedSet/EquipDressSet.

<a name="uo-unsetarm-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; не присваивайте результат и не сравнивайте его с true. Сохранение и удаление меняют запись, а не экипировку.

<a name="uo-unsetarm-поведение"></a>
### Поведение

- Одежда: слои 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Оружие: только 1 и 2. Волосы, борода, рюкзак, животное и банк в эти наборы не входят.
- Записываются конкретные serial уже загруженных вещей в своих слоях. Повторное сохранение того же имени заменяет запись. Пустые слои тоже имеют смысл: при восстановлении соответствующий занятый слой будет освобождён в собственный рюкзак. Поэтому сохранённый полностью пустой набор снимает вещи своих слоёв.
- Набор хранится в состоянии runtime. Сам вызов не создаёт файл и не гарантирует перенос набора в другой профиль или новый runtime. Сначала сохраните нужный набор в используемом состоянии. Загрузка/сохранение общего состояния клиента — отдельный механизм.
- Удаление касается только записи выбранного имени. Вещи остаются на персонаже, другие имена и другой вид наборов не затрагиваются. Повторное удаление отсутствующей записи допустимо. У UnsetDress и UnsetArm имя обязательно.
- [UO.SetDress](RU-UO-Topic-character-Part-3#uo-setdress) · [UO.Dress](RU-UO-Topic-character#uo-dress) · [UO.DressSavedSet](RU-UO-Topic-character#uo-dresssavedset) · [UO.SetArm](RU-UO-Topic-character-Part-3#uo-setarm) · [UO.Arm](RU-UO-Topic-character#uo-arm) · [UO.DressSpeed](RU-UO-Topic-character#uo-dressspeed)
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

<a name="uo-unsetarm-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-unsetarm-1-прямое-использование--прямой-скрипт"></a>
#### 1. Прямое использование — прямой скрипт

**Параметры и ход выполнения:**

- Удаляется только указанная запись. Одежда/оружие не снимаются.

```csharp
UO.UnsetArm("battle");
```

<a name="uo-unsetarm-2-имена-и-режим-запроса--функция-сценария"></a>
#### 2. Имена и режим запроса — функция сценария

**Параметры и ход выполнения:**

- Имена travel и battle удаляются отдельно. Одинаковое имя другого вида набора сохраняется.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.UnsetArm("travel");
    UO.UnsetArm("battle");
    return null;
}
```

<a name="uo-unsetarm-3-полный-вспомогательный-сценарий--класс-сценария"></a>
#### 3. Полный вспомогательный сценарий — класс сценария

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
        UO.UnsetArm(prefix + "travel");
        UO.UnsetArm(prefix + "battle");
    }
}
```

---

<a name="uo-unsetdress"></a>
## UO.UnsetDress

[Українська](UO-Topic-character-Part-4#uo-unsetdress) · [Русский](RU-UO-Topic-character-Part-4#uo-unsetdress) · [English](EN-UO-Topic-character-Part-4#uo-unsetdress) · [Deutsch](DE-UO-Topic-character-Part-4#uo-unsetdress) · [Français](FR-UO-Topic-character-Part-4#uo-unsetdress) · [Italiano](IT-UO-Topic-character-Part-4#uo-unsetdress) · [Español](ES-UO-Topic-character-Part-4#uo-unsetdress) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-unsetdress) · [日本語](JA-UO-Topic-character-Part-4#uo-unsetdress) · [한국어](KO-UO-Topic-character-Part-4#uo-unsetdress)

<a name="uo-unsetdress-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.UnsetDress(object? arg0);
```

Удаляет запись именованного набора одежды, не снимая вещи.

<a name="uo-unsetdress-параметры"></a>
### Параметры

- `name` — Строковое имя набора, например "travel" или "battle". Имена нечувствительны к регистру. Наборы одежды и оружия хранятся отдельно: одинаковое имя допустимо в обоих. Это не ID вещи и не имя файла. Только SetDress допускает отсутствие имени: тогда записывается отдельный набор для DressSavedSet/EquipDressSet.

<a name="uo-unsetdress-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; не присваивайте результат и не сравнивайте его с true. Сохранение и удаление меняют запись, а не экипировку.

<a name="uo-unsetdress-поведение"></a>
### Поведение

- Одежда: слои 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Оружие: только 1 и 2. Волосы, борода, рюкзак, животное и банк в эти наборы не входят.
- Записываются конкретные serial уже загруженных вещей в своих слоях. Повторное сохранение того же имени заменяет запись. Пустые слои тоже имеют смысл: при восстановлении соответствующий занятый слой будет освобождён в собственный рюкзак. Поэтому сохранённый полностью пустой набор снимает вещи своих слоёв.
- Набор хранится в состоянии runtime. Сам вызов не создаёт файл и не гарантирует перенос набора в другой профиль или новый runtime. Сначала сохраните нужный набор в используемом состоянии. Загрузка/сохранение общего состояния клиента — отдельный механизм.
- Удаление касается только записи выбранного имени. Вещи остаются на персонаже, другие имена и другой вид наборов не затрагиваются. Повторное удаление отсутствующей записи допустимо. У UnsetDress и UnsetArm имя обязательно.
- [UO.SetDress](RU-UO-Topic-character-Part-3#uo-setdress) · [UO.Dress](RU-UO-Topic-character#uo-dress) · [UO.DressSavedSet](RU-UO-Topic-character#uo-dresssavedset) · [UO.SetArm](RU-UO-Topic-character-Part-3#uo-setarm) · [UO.Arm](RU-UO-Topic-character#uo-arm) · [UO.DressSpeed](RU-UO-Topic-character#uo-dressspeed)
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

<a name="uo-unsetdress-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-unsetdress-1-прямое-использование--прямой-скрипт"></a>
#### 1. Прямое использование — прямой скрипт

**Параметры и ход выполнения:**

- Удаляется только указанная запись. Одежда/оружие не снимаются.

```csharp
UO.UnsetDress("travel");
```

<a name="uo-unsetdress-2-имена-и-режим-запроса--функция-сценария"></a>
#### 2. Имена и режим запроса — функция сценария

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

<a name="uo-unsetdress-3-полный-вспомогательный-сценарий--класс-сценария"></a>
#### 3. Полный вспомогательный сценарий — класс сценария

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

---

<a name="uo-useotherpaperdollscroll"></a>
## UO.UseOtherPaperdollScroll

[Українська](UO-Topic-character-Part-4#uo-useotherpaperdollscroll) · [Русский](RU-UO-Topic-character-Part-4#uo-useotherpaperdollscroll) · [English](EN-UO-Topic-character-Part-4#uo-useotherpaperdollscroll) · [Deutsch](DE-UO-Topic-character-Part-4#uo-useotherpaperdollscroll) · [Français](FR-UO-Topic-character-Part-4#uo-useotherpaperdollscroll) · [Italiano](IT-UO-Topic-character-Part-4#uo-useotherpaperdollscroll) · [Español](ES-UO-Topic-character-Part-4#uo-useotherpaperdollscroll) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-useotherpaperdollscroll) · [日本語](JA-UO-Topic-character-Part-4#uo-useotherpaperdollscroll) · [한국어](KO-UO-Topic-character-Part-4#uo-useotherpaperdollscroll)

<a name="uo-useotherpaperdollscroll-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.UseOtherPaperdollScroll(object? arg0);
```

Использует указанный serial через bridge.UseObject, обычно открывая paperdoll персонажа.

<a name="uo-useotherpaperdollscroll-параметры"></a>
### Параметры

- `id` — Serial/ID объекта: int, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `ObjID` — Serial/ID объекта: int, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `serialOrName` — Serial/ID объекта: int, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.

<a name="uo-useotherpaperdollscroll-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-useotherpaperdollscroll-поведение"></a>
### Поведение

- ObjID относится к персонажу, не к ID кнопки прокрутки. Вызов не читает структуру paperdoll и не ждёт её открытия.
- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

<a name="uo-useotherpaperdollscroll-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-useotherpaperdollscroll-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Использует указанный serial через bridge.UseObject, обычно открывая paperdoll персонажа.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UseOtherPaperdollScroll(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-useotherpaperdollscroll-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ObjID относится к персонажу, не к ID кнопки прокрутки. Вызов не читает структуру paperdoll и не ждёт её открытия.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UseOtherPaperdollScroll(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-useotherpaperdollscroll-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.UseOtherPaperdollScroll(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-useselfpaperdollscroll"></a>
## UO.UseSelfPaperdollScroll

[Українська](UO-Topic-character-Part-4#uo-useselfpaperdollscroll) · [Русский](RU-UO-Topic-character-Part-4#uo-useselfpaperdollscroll) · [English](EN-UO-Topic-character-Part-4#uo-useselfpaperdollscroll) · [Deutsch](DE-UO-Topic-character-Part-4#uo-useselfpaperdollscroll) · [Français](FR-UO-Topic-character-Part-4#uo-useselfpaperdollscroll) · [Italiano](IT-UO-Topic-character-Part-4#uo-useselfpaperdollscroll) · [Español](ES-UO-Topic-character-Part-4#uo-useselfpaperdollscroll) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-useselfpaperdollscroll) · [日本語](JA-UO-Topic-character-Part-4#uo-useselfpaperdollscroll) · [한국어](KO-UO-Topic-character-Part-4#uo-useselfpaperdollscroll)

<a name="uo-useselfpaperdollscroll-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.UseSelfPaperdollScroll();
```

Использует текущего персонажа, обычно открывая paperdoll.

<a name="uo-useselfpaperdollscroll-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-useselfpaperdollscroll-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-useselfpaperdollscroll-поведение"></a>
### Поведение

- ExecuteClientApiCompatibility вызывает bridge.UseObject(bridge.Self). Нет отдельного чтения или нажатия элемента paperdoll; это обычный запрос UseObject для self.
- В примерах UO.Wait задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

<a name="uo-useselfpaperdollscroll-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-useselfpaperdollscroll-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Использует текущего персонажа, обычно открывая paperdoll.

```csharp
UO.UseSelfPaperdollScroll();
```

<a name="uo-useselfpaperdollscroll-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ExecuteClientApiCompatibility вызывает bridge.UseObject(bridge.Self). Нет отдельного чтения или нажатия элемента paperdoll; это обычный запрос UseObject для self.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Self() != 0))
    {
        UO.UseSelfPaperdollScroll();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-useselfpaperdollscroll-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- В примерах UO.Wait задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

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
        UO.UseSelfPaperdollScroll();
        UO.Wait(500);
        UO.Print(UO.Name());
        return null;
    }
}
```

---

<a name="uo-wearitem"></a>
## UO.WearItem

[Українська](UO-Topic-character-Part-4#uo-wearitem) · [Русский](RU-UO-Topic-character-Part-4#uo-wearitem) · [English](EN-UO-Topic-character-Part-4#uo-wearitem) · [Deutsch](DE-UO-Topic-character-Part-4#uo-wearitem) · [Français](FR-UO-Topic-character-Part-4#uo-wearitem) · [Italiano](IT-UO-Topic-character-Part-4#uo-wearitem) · [Español](ES-UO-Topic-character-Part-4#uo-wearitem) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-wearitem) · [日本語](JA-UO-Topic-character-Part-4#uo-wearitem) · [한국어](KO-UO-Topic-character-Part-4#uo-wearitem)

<a name="uo-wearitem-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.WearItem(object? arg0, object? arg1);
```

Надевает выбранный предмет на числовой слой своего персонажа.

<a name="uo-wearitem-параметры"></a>
### Параметры

- `layer` — Номер слоя, например 1 — правая рука, 2 — левая. Equip и Unequip также принимают имя слоя, например "Rhand". WearItem использует числовой слой. Слой должен совпадать с wearable-слоем предмета; это не graphic и не ID.
- `Layer` — Номер слоя, например 1 — правая рука, 2 — левая. Equip и Unequip также принимают имя слоя, например "Rhand". WearItem использует числовой слой. Слой должен совпадать с wearable-слоем предмета; это не graphic и не ID.
- `id` — ID конкретной загруженной вещи: целое число, hex-строка, "lasttarget" или имя AddObject. Это не type. Пример с 0x0F5E сначала ищет меч этого graphic и получает его ID.
- `ObjID` — ID конкретной загруженной вещи: целое число, hex-строка, "lasttarget" или имя AddObject. Это не type. Пример с 0x0F5E сначала ищет меч этого graphic и получает его ID.

<a name="uo-wearitem-возвращает"></a>
### Возвращает

Числовой флаг int: 1 (условие выполнено) — локальная операция принята, 0 (условие не выполнено) — отказ. Это не подтверждение сервера, не ID и не количество. Сервер может отказать позже; проверяйте фактическую экипировку после ответа.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-wearitem-поведение"></a>
### Поведение

- Нужны загруженные предметы и свободная рука перетаскивания. При снятии требуется настоящий рюкзак self: запасной GrabBag не используется. Неизвестные, уничтоженные и неподходящие вещи дают отказ. Чужие предметы нельзя снять через UnequipItems. Набор не является атомарной транзакцией.
- EquipItems/UnequipItems применяют DressSpeed после принятой операции перед следующим элементом; Disarm/Undress — после каждого занятого слоя. Снятие дополнительно соблюдает DropDelay при принятом переносе. Одноимённые настройки других runtime не меняются; ускорение не отменяет ограничения сервера.
- Неверная форма вызова, неизвестное имя слоя или непереводимое в число значение могут вызвать ошибку скрипта вместо 0. Снимок экипировки содержит только уже загруженные данные. В помощнике ChangeAndConfirm layer=1 — правая рука: для другой вещи передайте её реальный слой.
- [UO.EquipItems](RU-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](RU-UO-Topic-character-Part-4#uo-unequipitems) · [UO.DressSpeed](RU-UO-Topic-character#uo-dressspeed) · [UO.DropDelay](RU-UO-Topic-items#uo-dropdelay) · [UO.ObjAtLayerEx](RU-UO-Topic-character-Part-3#uo-objatlayerex)

<a name="uo-wearitem-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-wearitem-1-wearitem--один-выбранный-предмет-или-слой--прямой-скрипт"></a>
#### 1. WearItem — Один выбранный предмет или слой — прямой скрипт

**Параметры и ход выполнения:**

- Сначала выберите подходящую вещь в игре: lasttarget — её ID. В примере Equip/WearItem слой 1 требует оружие правой руки. Unequip(1) снимает правую руку; Disarm/Undress работают со своими фиксированными слоями. После отказа нет автоматических повторов.

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.WearItem(1, item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-wearitem-2-wearitem--два-предмета-и-сохранённые-id--функция-сценария"></a>
#### 2. WearItem — Два предмета и сохранённые ID — функция сценария

**Параметры и ход выполнения:**

- Для надевания 0x0F5E — пример меча, 0x1B76 — пример щита. FindType ищет их среди загруженных вещей рюкзака, ASC преобразует возвращённый hex-ID. Для снятия читаются собственные текущие слои. Если нужной вещи нет, сценарий завершается. Массив хранит два ID; каждый предмет переносится целиком.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var first = Asc(UO.FindType(0x0F5E, -1, "backpack"), 0);
    var second = Asc(UO.FindType(0x1B76, -1, "backpack"), 0);
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    var firstOk = UO.WearItem(1, first);
    var secondOk = UO.WearItem(2, second);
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

<a name="uo-wearitem-3-wearitem--полная-функция-с-ограниченным-ожиданием--класс-сценария"></a>
#### 3. WearItem — Полная функция с ограниченным ожиданием — класс сценария

**Параметры и ход выполнения:**

- ChangeAndConfirm выполняет команду один раз. Затем до 20 раз проверяет фактическое состояние с паузой 100 мс. 1 — проверка увидела ожидаемое состояние, 0 — отказ или истёкшее ожидание. Это результат нашего помощника, не новая встроенная команда. Сам вызов операции тоже может занять время.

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

        if (!(Truth(UO.WearItem(layer, item))))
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

---

<a name="uo-weight"></a>
## UO.Weight

[Українська](UO-Topic-character-Part-4#uo-weight) · [Русский](RU-UO-Topic-character-Part-4#uo-weight) · [English](EN-UO-Topic-character-Part-4#uo-weight) · [Deutsch](DE-UO-Topic-character-Part-4#uo-weight) · [Français](FR-UO-Topic-character-Part-4#uo-weight) · [Italiano](IT-UO-Topic-character-Part-4#uo-weight) · [Español](ES-UO-Topic-character-Part-4#uo-weight) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-weight) · [日本語](JA-UO-Topic-character-Part-4#uo-weight) · [한국어](KO-UO-Topic-character-Part-4#uo-weight)

<a name="uo-weight-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Weight();
```

Читает счётчик статуса своего персонажа: текущий вес в stones.

<a name="uo-weight-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-weight-возвращает"></a>
### Возвращает

int — текущий вес в stones, 0..65535 в модели клиента. 0 может быть реальным значением, отсутствием данных либо отсутствующим/уничтоженным Player. Это количество, не bool, ID или type: 1 означает одну единицу, а не успех. Команда не перебирает объекты и не возвращает массив.

<a name="uo-weight-поведение"></a>
### Поведение

- Команда не принимает аргументов. Используйте точные сигнатуры выше.
- Чтение в игровом потоке берёт Player.Weight, если текущий Player существует и не уничтожен; иначе 0. Экипировка не перебирается, бонусы не пересчитываются, статус не запрашивается, ожидания обновления нет. Присутствующий призрак не равен уничтоженному Player.
- Weight читает общий вес, сообщённый сервером, в stones. Какие веса тела, экипировки и вложенных сумок входят в сумму, определяют правила шарда. Команда не обходит контейнеры, не суммирует веса предметов и не обновляет закрытые сумки. Это не свойство Weight отдельного предмета и не число items.
- CharacterStatus проверяет обязательное тело до обновления. Weight есть в собственном расширенном статусе, слоты — с type 3, Luck — с type 4, серверный WeightMax — с type 5. Компактный/старый пакет без необязательного счётчика оставляет его предыдущий кэш. Новый Player начинает с нулей; вызов не доказывает получение свежего статуса.
- RegisterCharacterGetterAliases добавляет отсутствующие функции без аргументов и встроенные имена для поля. Существующие ветки совместимости читают то же поле bridge. Регистр имени не важен; intrinsic без скобок читается заново, если его не перекрыла переменная.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.

<a name="uo-weight-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-weight-1-вывести-сохранённый-счётчик--прямой-скрипт"></a>
#### 1. Вывести сохранённый счётчик — прямой скрипт

**Параметры и ход выполнения:**

- value хранит один вызов без аргументов для собственного персонажа; Convert.ToString форматирует число для журнала, не меняя его смысл.

```csharp
var value = UO.Weight();
UO.Print("Weight: " + Convert.ToString(value));
```

<a name="uo-weight-2-наблюдать-изменение--функция-сценария"></a>
#### 2. Наблюдать изменение — функция сценария

**Параметры и ход выполнения:**

- UO.Wait(500) разделяет before и after на 500 миллисекунд. difference может быть положительной, нулевой или отрицательной; промежуточные обновления и смена персонажа могут быть пропущены. Пауза относится к примеру.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Weight();
    await Delay(500);
    var after = UO.Weight();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-weight-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- CanCarry(extra) получает дополнительный вес в stones; 10 — пример, не число стопок. Отвергает отрицательный extra, отсутствие Player или maximum <= 0, читает текущий вес и предел, затем возвращает bool: true либо false по extra <= maximum - current. Вычитание избегает переполнения current + extra. При перегрузе результат false даже для extra=0. Это локальная оценка, не разрешение сервера; чтения не атомарны, а нулевой вес может быть неизвестным.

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
        if (Truth(Truth(CanCarry(10)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic CanCarry(dynamic extra)
    {
        if (Truth(extra < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.Weight();
        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extra <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
