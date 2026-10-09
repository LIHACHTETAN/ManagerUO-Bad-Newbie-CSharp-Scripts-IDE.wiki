# UO.WaitGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Реєструє послідовність одноразових відповідей кнопками. Скрипт продовжується відразу; відсутність вікна не блокує його на 30 секунд.

## Точний синтаксис

```text
UO.WaitGump(Value:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any, trigger16:Any) -> Unit
UO.WaitGump(triggerId:Integer) -> Unit
UO.WaitGump(triggerId:String) -> Unit
```

## Параметри

- `triggerId` — Integer ButtonID або числова String. Один рядок може містити послідовність через | або кому. Форми з 2..16 аргументами приймають послідовності, зокрема масиви та вкладені послідовності. Усі ID розбираються до реєстрації. Порожня послідовність, понад 256 очікуваних кнопок клієнта або вкладеність понад 32 рівні спричиняють помилку без часткової реєстрації.
- `Value` — Елемент послідовності: Integer ButtonID, числова String, рядок з |/комою або Array таких елементів. Порядок — зліва направо; діють межі та правила triggerId. Value — назва єдиного параметра Any, який також приймає масив.
- `trigger1` — Елемент послідовності: Integer ButtonID, числова String, рядок з |/комою або Array таких елементів. Порядок — зліва направо; діють межі та правила triggerId. Value — назва єдиного параметра Any, який також приймає масив.
- `trigger2` — Елемент послідовності: Integer ButtonID, числова String, рядок з |/комою або Array таких елементів. Порядок — зліва направо; діють межі та правила triggerId. Value — назва єдиного параметра Any, який також приймає масив.
- `trigger3` — Елемент послідовності: Integer ButtonID, числова String, рядок з |/комою або Array таких елементів. Порядок — зліва направо; діють межі та правила triggerId. Value — назва єдиного параметра Any, який також приймає масив.
- `trigger4` — Елемент послідовності: Integer ButtonID, числова String, рядок з |/комою або Array таких елементів. Порядок — зліва направо; діють межі та правила triggerId. Value — назва єдиного параметра Any, який також приймає масив.
- `trigger5` — Елемент послідовності: Integer ButtonID, числова String, рядок з |/комою або Array таких елементів. Порядок — зліва направо; діють межі та правила triggerId. Value — назва єдиного параметра Any, який також приймає масив.
- `trigger6` — Елемент послідовності: Integer ButtonID, числова String, рядок з |/комою або Array таких елементів. Порядок — зліва направо; діють межі та правила triggerId. Value — назва єдиного параметра Any, який також приймає масив.
- `trigger7` — Елемент послідовності: Integer ButtonID, числова String, рядок з |/комою або Array таких елементів. Порядок — зліва направо; діють межі та правила triggerId. Value — назва єдиного параметра Any, який також приймає масив.
- `trigger8` — Елемент послідовності: Integer ButtonID, числова String, рядок з |/комою або Array таких елементів. Порядок — зліва направо; діють межі та правила triggerId. Value — назва єдиного параметра Any, який також приймає масив.
- `trigger9` — Елемент послідовності: Integer ButtonID, числова String, рядок з |/комою або Array таких елементів. Порядок — зліва направо; діють межі та правила triggerId. Value — назва єдиного параметра Any, який також приймає масив.
- `trigger10` — Елемент послідовності: Integer ButtonID, числова String, рядок з |/комою або Array таких елементів. Порядок — зліва направо; діють межі та правила triggerId. Value — назва єдиного параметра Any, який також приймає масив.
- `trigger11` — Елемент послідовності: Integer ButtonID, числова String, рядок з |/комою або Array таких елементів. Порядок — зліва направо; діють межі та правила triggerId. Value — назва єдиного параметра Any, який також приймає масив.
- `trigger12` — Елемент послідовності: Integer ButtonID, числова String, рядок з |/комою або Array таких елементів. Порядок — зліва направо; діють межі та правила triggerId. Value — назва єдиного параметра Any, який також приймає масив.
- `trigger13` — Елемент послідовності: Integer ButtonID, числова String, рядок з |/комою або Array таких елементів. Порядок — зліва направо; діють межі та правила triggerId. Value — назва єдиного параметра Any, який також приймає масив.
- `trigger14` — Елемент послідовності: Integer ButtonID, числова String, рядок з |/комою або Array таких елементів. Порядок — зліва направо; діють межі та правила triggerId. Value — назва єдиного параметра Any, який також приймає масив.
- `trigger15` — Елемент послідовності: Integer ButtonID, числова String, рядок з |/комою або Array таких елементів. Порядок — зліва направо; діють межі та правила triggerId. Value — назва єдиного параметра Any, який також приймає масив.
- `trigger16` — Елемент послідовності: Integer ButtonID, числова String, рядок з |/комою або Array таких елементів. Порядок — зліва направо; діють межі та правила triggerId. Value — назва єдиного параметра Any, який також приймає масив.

## Повертає

Unit — нічого не повертає: ані успіх, ані нове значення, ані підтвердження сервера.

## Поведінка

- Потрібна справжня кнопка Activate з відповідним ButtonID; перемикачі сторінок та сторонні вікна пропускаються. Наступні ID не оминають перший очікуваний. За одне надходження розмітки — щонайбільше одна відповідь у кожне вікно. Оновлена розмітка може використати той самий об’єкт вікна.
- Наступний WaitGump того самого скрипту доповнює його чергу. Пошук не обмежений GumpID: для точного вибору використовуйте NumGumpButton або SendGumpSelect. ButtonID=0 потребує справжньої кнопки Activate з ID 0; це не універсальне закриття.
- Звичайне завершення процедури зберігає очікування. Скасування власника або Terminate з його іменем видаляє його дії; TerminateAll видаляє всі, включно з діями завершених процедур. Зміна світу очищає чергу. Дії не записуються в профіль.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. WaitGump

Реєструє послідовність одноразових відповідей кнопки. Скрипт продовжує роботу одразу; відсутність вікна не викликає 30-секундну затримку.

Зареєстровані форми:
```text
UO.WaitGump(triggerId:Integer) -> Unit
UO.WaitGump(triggerId:String) -> Unit
UO.WaitGump(Value:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any, trigger16:Any) -> Unit
```

Шукає реальну кнопку Activate із потрібним ButtonID; кнопки перемикання сторінки та вікна без потрібної кнопки пропускаються. Наступні ID не оминають перший чекаючий. На одну доставку розмітки не більше однієї відповіді в одне вікно. Оновлена ​​розмітка може використовувати той самий об'єкт вікна.

Перевірений фрагмент C#:
```csharp
public void WaitGump(string triggerId)
        {
            string text = (triggerId ?? string.Empty).Trim();
            if (text.Contains('|') || text.Contains(','))
            {
                InjectionValue[] chain = text.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)
                    .Select(value => new InjectionValue(value.Trim())).ToArray();
                CompactWaitGump(chain);
                return;
            }
            WaitGump(NumberConversions.ToInt(triggerId));
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `WaitGump`.

#### 2. WaitGump

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Наступний WaitGump того ж скрипта доповнює його очікувану послідовність. Пошук не обмежений GumpID: для точного вибору використовуйте NumGumpButton або SendGumpSelect. ButtonID=0 спрацює тільки за наявної кнопки Activate з ID 0; це універсальне закриття.

Перевірений фрагмент C#:
```csharp
public void WaitGump(int triggerId)
        {
            if (bridge is IApiGumpAutomation automation) automation.QueueGumpButtons(new[] { triggerId });
            else bridge.WaitGumpSelect(triggerId, 30_000);
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `WaitGump`.

#### 3. ExecuteClientApiCompatibility

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Звичайне завершення процедури зберігає очікування. Скасування власника або Terminate з його ім'ям видаляє його очікування; TerminateAll видаляє всі, включаючи процедури, що залишилися після завершення. Зміна світу очищає чергу. Очікування не зберігаються у профіль.

Перевірений фрагмент C#:
```csharp
case "waitgump": CompactWaitGump(arguments); return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 4. Register

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Звичайне завершення процедури зберігає очікування. Скасування власника або Terminate з його ім'ям видаляє його очікування; TerminateAll видаляє всі, включаючи процедури, що залишилися після завершення. Зміна світу очищає чергу. Очікування не зберігаються у профіль.

Перевірений фрагмент C#:
```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<int>)WaitGump));
            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<string>)WaitGump));
            for (int arity = 2; arity <= 16; arity++)
            {
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Register`.

#### 5. Register

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Звичайне завершення процедури зберігає очікування. Скасування власника або Terminate з його ім'ям видаляє його очікування; TerminateAll видаляє всі, включаючи процедури, що залишилися після завершення. Зміна світу очищає чергу. Очікування не зберігаються у профіль.

Перевірений фрагмент C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<int>)WaitGump));
            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<string>)WaitGump));
            for (int arity = 2; arity <= 16; arity++)
            {
                int capturedArity = arity;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Register`.

#### 6. Register

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Звичайне завершення процедури зберігає очікування. Скасування власника або Terminate з його ім'ям видаляє його очікування; TerminateAll видаляє всі, включаючи процедури, що залишилися після завершення. Зміна світу очищає чергу. Очікування не зберігаються у профіль.

Перевірений фрагмент C#:
```csharp
                string[] names = Enumerable.Range(1, capturedArity).Select(i => $"trigger{i}").ToArray();
                metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", capturedArity,
                    values =>
                    {
                        CompactWaitGump(values);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Register`.

#### 7. CompactWaitGump

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Звичайне завершення процедури зберігає очікування. Скасування власника або Terminate з його ім'ям видаляє його очікування; TerminateAll видаляє всі, включаючи процедури, що залишилися після завершення. Зміна світу очищає чергу. Очікування не зберігаються у профіль.

Перевірений фрагмент C#:
```csharp
private int CompactWaitGump(InjectionValue[] values)
        {
            if (values == null || values.Length == 0)
                throw new NativeSubrutineException("UO.WaitGump requires at least one trigger/button id.");

            if (bridge is IApiGumpAutomation automation)
            {
                var buttons = new List<int>();
                CollectGumpButtons(values, buttons);
                automation.QueueGumpButtons(buttons.ToArray());
                return 1;
            }

            foreach (InjectionValue value in values)
            {
                if (value.Kind == InjectionValueKind.Array)
                {
                    if (CompactWaitGump(value.Array) == 0)
                        return 0;
                    continue;
                }

                if (value.Kind == InjectionValueKind.String
                    && ((value.String ?? string.Empty).Contains('|') || (value.String ?? string.Empty).Contains(',')))
                {
                    InjectionValue[] nested = (value.String ?? string.Empty)
                        .Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)
                        .Select(part => new InjectionValue(part.Trim())).ToArray();
                    if (CompactWaitGump(nested) == 0)
                        return 0;
                    continue;
                }

                int triggerId = NumberConversions.ToInt(value);
                if (bridge.WaitGumpSelect(triggerId, 30_000) == 0)
                    return 0;
            }
            return 1;
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `CompactWaitGump`.

#### 8. WaitGumpSelect

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Звичайне завершення процедури зберігає очікування. Скасування власника або Terminate з його ім'ям видаляє його очікування; TerminateAll видаляє всі, включаючи процедури, що залишилися після завершення. Зміна світу очищає чергу. Очікування не зберігаються у профіль.

Перевірений фрагмент C#:
```csharp
public int WaitGumpSelect(int triggerId, int timeoutMs)
        {
            HashSet<Gump> existing = Invoke(() => ServerGumpsUnsafe().ToHashSet());
            DateTime timeout = DateTime.UtcNow.AddMilliseconds(Math.Max(0, timeoutMs));
            do
            {
                int sent = Invoke(() => SendGumpButtonUnsafe(ServerGumpsUnsafe().FirstOrDefault(g => !existing.Contains(g)), triggerId, string.Empty));
                if (sent != 0)
                    return 1;
                if (DateTime.UtcNow >= timeout)
                    break;
                Wait(50);
            }
            while (true);
            Error($"UO.WaitGump: timeout waiting to select button {triggerId}");
            return 0;
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `WaitGumpSelect`.

Unit - нічого не повертає: ні успіх, ні нове значення, ні підтвердження сервера.


## Приклади

### Одна відповідь

```vb
# Одна відповідь
#
# Реєструє послідовність одноразових відповідей кнопками. Скрипт продовжується відразу;
# відсутність вікна не блокує його на 30 секунд.
#
# Unit — нічого не повертає: ані успіх, ані нове значення, ані підтвердження сервера.

SUB Main()
    # 100 — ButtonID відповіді. WaitGump реєструє його перед UseObject; продовження скрипту не
    # означає підтвердження сервером.

    UO.WaitGump(100)
    UO.UseObject('0x40001234')
END SUB
```

**Пояснення параметрів і виконання:**

- 100 — ButtonID відповіді. WaitGump реєструє його перед UseObject; продовження скрипту не означає підтвердження сервером.

### Кілька етапів

```vb
# Кілька етапів
#
# Реєструє послідовність одноразових відповідей кнопками. Скрипт продовжується відразу;
# відсутність вікна не блокує його на 30 секунд.
#
# Unit — нічого не повертає: ані успіх, ані нове значення, ані підтвердження сервера.

SUB Main()
    # 7, 22 і 1 — ButtonID послідовних форм, що перевіряються в цьому порядку. Кількість аргументів
    # не задає затримку; виклик реєструє всю послідовність.

    UO.WaitGump(7,22,1)
    UO.UseObject('0x40001234')
END SUB
```

**Пояснення параметрів і виконання:**

- 7, 22 і 1 — ButtonID послідовних форм, що перевіряються в цьому порядку. Кількість аргументів не задає затримку; виклик реєструє всю послідовність.

### Скасувати очікування

```vb
# Скасувати очікування
#
# Реєструє послідовність одноразових відповідей кнопками. Скрипт продовжується відразу;
# відсутність вікна не блокує його на 30 секунд.
#
# Unit — нічого не повертає: ані успіх, ані нове значення, ані підтвердження сервера.

SUB Main()
    # Рядок 7|22|1 задає ту саму послідовність. TerminateAll очищає всі очікувані дії гампів і
    # зупиняє всі процедури; це глобальна дія.

    UO.WaitGump('7|22|1')
    UO.TerminateAll()
END SUB
```

**Пояснення параметрів і виконання:**

- Рядок 7|22|1 задає ту саму послідовність. TerminateAll очищає всі очікувані дії гампів і зупиняє всі процедури; це глобальна дія.

---

[ru](API-UO-WaitGump) · [en](API-UO-WaitGump-en) · [uk](API-UO-WaitGump-uk) · [de](API-UO-WaitGump-de) · [fr](API-UO-WaitGump-fr) · [it](API-UO-WaitGump-it) · [es](API-UO-WaitGump-es) · [zh-tw](API-UO-WaitGump-zh-tw) · [ja](API-UO-WaitGump-ja) · [ko](API-UO-WaitGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
