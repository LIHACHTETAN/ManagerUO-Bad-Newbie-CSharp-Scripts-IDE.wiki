[Українська](API-UO-IsActiveSpellAbility) · [Русский](RU-API-UO-IsActiveSpellAbility) · [English](EN-API-UO-IsActiveSpellAbility) · [Deutsch](DE-API-UO-IsActiveSpellAbility) · [Français](FR-API-UO-IsActiveSpellAbility) · [Italiano](IT-API-UO-IsActiveSpellAbility) · [Español](ES-API-UO-IsActiveSpellAbility) · [繁體中文](ZH-TW-API-UO-IsActiveSpellAbility) · [日本語](JA-API-UO-IsActiveSpellAbility) · [한국어](KO-API-UO-IsActiveSpellAbility)

# UO.IsActiveSpellAbility

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.IsActiveSpellAbility(object? arg0);
```

Проверяет, сообщил ли сервер об активном состоянии выбранной способности/заклинания. Полезна перед повторной активацией поддерживаемой способности. Сама ничего не включает, не кастует и не выбирает цель.

## Параметры

- `SpellName` — Единственный обязательный параметр: английское имя из каталога заклинаний или целый ID. Например, "Confidence" и 402 обозначают одно заклинание Bushido. Регистр не важен, подчёркивания в имени заменяются пробелами. Числовая строка тоже распознаётся. Не передавайте ID персонажа, type предмета или номер навыка.

## Возвращает

int: 1 — сервер сообщил активное состояние этого ID; 0 — такого активного состояния сейчас нет. В C# проверяйте числовой результат: if (UO.IsActiveSpellAbility(402) != 0) { ... }. Это логический признак, а не количество, время или результат последнего каста. Неизвестное имя, ID вне 1…65535 и отсутствие полученного состояния тоже дают 0.

## Поведение

- Список обновляет пакет сервера 0xBF/0x25: включение добавляет ID, выключение убирает. Работает без графического окна и без кнопки заклинания на экране. Закрытие окна сохраняет состояние; разрыв соединения очищает его. Ответ 0 не доказывает, что персонаж не способен использовать заклинание. Сервер должен присылать этот статус; это не универсальная проверка всех баффов. Для мгновенных Heal/Recall такой пример не подтверждает успешный каст. Длительность, оставшаяся мана, доступность и успех заклинания этой командой не определяются.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Проверка состояния по ID — прямой скрипт

**Параметры и ход выполнения:**

- 402 — ID Confidence. Переменная active содержит 1 либо 0; true здесь эквивалентен 1. Сообщение описывает полученный статус, не результат попытки каста.

```csharp
var active = UO.IsActiveSpellAbility(402);
if (Truth(Truth(active) == true))
{
    UO.Print("Confidence is active");
}
else
{
    UO.Print("No active Confidence state received");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Не повторять активную способность — функция сценария

**Параметры и ход выполнения:**

- "Confidence" — тот же ID 402. Cast принимает только название. Запрос отправляется один раз, если активного статуса нет; он не гарантирует успех на сервере. Не запускайте этот фрагмент в быстром цикле: ответ сервера может запаздывать.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsActiveSpellAbility("Confidence") == 0))
    {
        UO.Cast("Confidence");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Ожидание подтверждения с пределом — класс сценария

**Параметры и ход выполнения:**

- spell — название или ID; expected — true для включения, false для выключения; timeoutMs — предел ожидания в миллисекундах. Main ждёт до 500 мс с проверками каждые 25 мс и ничего не кастует. Функция возвращает true при совпадении, иначе false. Это ограниченное ожидание локального состояния, не доказательство причины его изменения; фактическое время может увеличиться при паузе скрипта или нагрузке.

## Spells / Заклинания

[Spells / Заклинания](RU-Spell-Catalog)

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
        if (Truth(WaitAbilityState("Confidence", true, 500)))
        {
            UO.Print("Active state received");
        }
        else
        {
            UO.Print("No active state before timeout");
        }

        return null;
    }

    dynamic WaitAbilityState(dynamic spell, dynamic expected, dynamic timeoutMs)
    {
        var elapsed = 0;
        while (Truth(elapsed < timeoutMs))
        {
            if (Truth((UO.IsActiveSpellAbility(spell) == 1) == expected))
            {
                return true;
            }

            UO.Wait(25);
            elapsed = elapsed + 25;
        }

        return Truth((UO.IsActiveSpellAbility(spell) == 1) == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
