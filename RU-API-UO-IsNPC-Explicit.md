[Українська](API-UO-IsNPC-Explicit) · [Русский](RU-API-UO-IsNPC-Explicit) · [English](EN-API-UO-IsNPC-Explicit) · [Deutsch](DE-API-UO-IsNPC-Explicit) · [Français](FR-API-UO-IsNPC-Explicit) · [Italiano](IT-API-UO-IsNPC-Explicit) · [Español](ES-API-UO-IsNPC-Explicit) · [繁體中文](ZH-TW-API-UO-IsNPC-Explicit) · [日本語](JA-API-UO-IsNPC-Explicit) · [한국어](KO-API-UO-IsNPC-Explicit)

# UO.IsNPC

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.IsNPC(object? arg0);
```

Проверяет загруженный mobile по явно переданному serial.

## Параметры

- `id` — Обязательный serial/ID конкретного объекта: int, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает. Только у IsNpc также зарегистрирована форма без аргументов: используется self.
- `ObjID` — Обязательный serial/ID конкретного объекта: int, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает. Только у IsNpc также зарегистрирована форма без аргументов: используется self.

## Возвращает

int 1 — загруженный, не удалённый mobile. int 0 — предмет, неизвестный serial или удалённый объект. Название IsNPC не означает «только неигровой персонаж»: собственный персонаж и другие игроки тоже дают 1.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

## Поведение

- Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.
- Результат относится к моменту чтения. После UO.Wait или другого действия объект и его флаги могут измениться.
- Игровой диспетчер обрабатывает IsNpc и IsNPC как варианты одного имени; в исходном коде C# используйте точное написание публичной формы. По этому результату нельзя надёжно отличить игрока от NPC; правила такого различения зависят от сервера.

В C# регистр символов имени значим: UO.IsNPC требует аргумент; форма UO.IsNpc() без аргументов выбирает self. Оба имени проверяют mobile, включая игроков, а не исключительно NPC.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Проверить serial собственного персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Эта C#-форма требует аргумент. Собственный персонаж также даёт 1; это проверка mobile, а не исключительно NPC.

```csharp
int mobile = UO.IsNPC(UO.Self());
UO.Print($"Self is a loaded mobile: {mobile != 0}");
```

### 2. Отобрать загруженную цель перед чтением координат — функция сценария

**Параметры и ход выполнения:**

- Serial берётся из lasttarget. Координаты читаются только при наличии известного клиенту mobile.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    string target = UO.GetSerial("lasttarget");
    if (UO.IsNPC(target) == 0)
        return false;
    UO.Print($"Mobile coordinates: {UO.GetX(target)}, {UO.GetY(target)}, {UO.GetZ(target)}");
    return true;
    return null;
}
```

### 3. Сравнить персонажа и рюкзак — класс сценария

**Параметры и ход выполнения:**

- Вошедший в мир персонаж является mobile, а рюкзак — предметом. Результат относится к моменту локального чтения.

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
        int character = UO.IsNPC(UO.Self());
        int bag = UO.IsNPC(UO.Backpack());
        UO.Print($"Character mobile flag: {character}; backpack mobile flag: {bag}");
        return null;
    }
}
```
