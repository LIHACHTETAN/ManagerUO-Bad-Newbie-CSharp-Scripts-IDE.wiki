# UO.SendGumpSelect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Надсилає ButtonID для вибраного серверного гампа.

## Точний синтаксис

```text
UO.SendGumpSelect(gumpIndex:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any, timeout:Any) -> Integer
UO.SendGumpSelect(triggerId:Integer) -> Integer
UO.SendGumpSelect(triggerId:String) -> Integer
```

## Параметри

- `triggerId` — Integer або числовий рядок - серверний ButtonID. 0 зазвичай означає закриття/відмова, але точну дію визначає сервер. Наявність видимого ButtonID у дереві не потрібна.
- `gumpIndex` — Обов'язковий Integer — індекс активного серверного гампа від 0 до GetGumpsCount()-1. Це не GumpID/serial. Негативне число та індекс поза списком недійсні. Відкриття, закриття та зміна порядку вікон можуть змінити індекс; перед дією перевіряйте GetGumpID/GetGumpSerial. Використовується лише у двоаргументній формі (gumpIndex, triggerId).
- `serial` — У формах з 3/4 аргументів - числовий 32-бітний serial. 0 або -1 відключають фільтр serial; інші числа, включаючи негативні зі старшим бітом, точно порівнюються.
- `gumpId` — У формах з 3/4 аргументів - числовий 32-бітний GumpID. 0 або -1 відключають фільтр GumpID. Hex-рядки дозволені; імена AddObject тут не дозволяються.
- `timeout` — Необов'язковий четвертий аргумент, Integer мілісекунд очікування відповідної пари ID. За замовчуванням 0 одна негайна спроба; негативне обмежується 0. Інтервал повторної перевірки 20 мс.

## Повертає

Integer — 1, якщо знайдено живий серверний гамп і здійснено виклик відповіді; 0, якщо вікно не знайдено до закінчення очікування. Не повертає вибраний ID і не чекає на підтвердження результату сервером.

## Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні виклики можуть бачити різні стани списку.
- Один аргумент вибирає раніше обраний цим скриптом гамп; якщо його закрито/не вибрано — останній елемент поточного списку. Два аргументи задають суворий індекс. Три/чотири - пару ID з фільтрами.
- Вибір та виклик відповіді відбуваються в одному запиті ігрового потоку. Очікування скасовується зупинкою процедури. Не плутайте пряму відповідь сервера зі зміною сторінки: для кнопки SwitchPage потрібен NumGumpButton.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. SendGumpSelect

Надсилає ButtonID для вибраного серверного гампа.

Зареєстровані форми:
```text
UO.SendGumpSelect(triggerId:Integer) -> Integer
UO.SendGumpSelect(triggerId:String) -> Integer
UO.SendGumpSelect(gumpIndex:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any, timeout:Any) -> Integer
```

Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні виклики можуть бачити різні стани списку.

Перевірений фрагмент C#:
```csharp
public int SendGumpSelect(string triggerId) => SendGumpSelect(NumberConversions.ToInt(triggerId));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `SendGumpSelect`.

#### 2. SendGumpSelect

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Один аргумент вибирає раніше обраний цим скриптом гамп; якщо його закрито/не вибрано — останній елемент поточного списку. Два аргументи задають суворий індекс. Три/чотири - пару ID з фільтрами.

Перевірений фрагмент C#:
```csharp
public int SendGumpSelect(int triggerId) => bridge.SendGumpSelect(triggerId);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `SendGumpSelect`.

#### 3. SendGumpSelect

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Вибір та виклик відповіді відбуваються в одному запиті ігрового потоку. Очікування скасовується зупинкою процедури. Не плутайте пряму відповідь сервера зі зміною сторінки: для кнопки SwitchPage потрібен NumGumpButton.

Перевірений фрагмент C#:
```csharp
public int SendGumpSelect(InjectionValue gumpIndex, InjectionValue triggerId)
            => bridge.SendGumpSelect(NumberConversions.ToInt(gumpIndex), NumberConversions.ToInt(triggerId));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `SendGumpSelect`.

#### 4. SendGumpSelect

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Вибір та виклик відповіді відбуваються в одному запиті ігрового потоку. Очікування скасовується зупинкою процедури. Не плутайте пряму відповідь сервера зі зміною сторінки: для кнопки SwitchPage потрібен NumGumpButton.

Перевірений фрагмент C#:
```csharp
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId)
            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `SendGumpSelect`.

#### 5. SendGumpSelect

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Вибір та виклик відповіді відбуваються в одному запиті ігрового потоку. Очікування скасовується зупинкою процедури. Не плутайте пряму відповідь сервера зі зміною сторінки: для кнопки SwitchPage потрібен NumGumpButton.

Перевірений фрагмент C#:
```csharp
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId, InjectionValue timeout)
            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId),
                NumberConversions.ToInt(triggerId), Math.Max(0, NumberConversions.ToInt(timeout)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `SendGumpSelect`.

#### 6. SendGumpSelect

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Вибір та виклик відповіді відбуваються в одному запиті ігрового потоку. Очікування скасовується зупинкою процедури. Не плутайте пряму відповідь сервера зі зміною сторінки: для кнопки SwitchPage потрібен NumGumpButton.

Перевірений фрагмент C#:
```csharp
public int SendGumpSelect(int triggerId) => Invoke(() =>
        {
            Gump gump = _selectedServerGump != null && !_selectedServerGump.IsDisposed
                ? _selectedServerGump : ServerGumpsUnsafe().LastOrDefault();
            return SendGumpButtonUnsafe(gump, triggerId, "no active server gump");
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `SendGumpSelect`.

#### 7. SendGumpSelect

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Вибір та виклик відповіді відбуваються в одному запиті ігрового потоку. Очікування скасовується зупинкою процедури. Не плутайте пряму відповідь сервера зі зміною сторінки: для кнопки SwitchPage потрібен NumGumpButton.

Перевірений фрагмент C#:
```csharp
public int SendGumpSelect(int gumpIndex, int triggerId) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(gumpIndex);
            return SendGumpButtonUnsafe(gump, triggerId, $"gump index {gumpIndex} was not found");
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `SendGumpSelect`.

#### 8. SendGumpSelect

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Вибір та виклик відповіді відбуваються в одному запиті ігрового потоку. Очікування скасовується зупинкою процедури. Не плутайте пряму відповідь сервера зі зміною сторінки: для кнопки SwitchPage потрібен NumGumpButton.

Перевірений фрагмент C#:
```csharp
public int SendGumpSelect(int serial, int gumpId, int triggerId)
            => SendGumpSelect(serial, gumpId, triggerId, 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `SendGumpSelect`.

#### 9. SendGumpSelect

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Вибір та виклик відповіді відбуваються в одному запиті ігрового потоку. Очікування скасовується зупинкою процедури. Не плутайте пряму відповідь сервера зі зміною сторінки: для кнопки SwitchPage потрібен NumGumpButton.

Перевірений фрагмент C#:
```csharp
public int SendGumpSelect(int serial, int gumpId, int triggerId, int timeoutMs)
        {
            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, timeoutMs));
            do
            {
                int sent = Invoke(() => SendGumpButtonUnsafe(ServerGumpsUnsafe().LastOrDefault(item =>
                    (serial is 0 or -1 || item.LocalSerial == unchecked((uint)serial))
                    && (gumpId is 0 or -1 || item.ServerSerial == unchecked((uint)gumpId))), triggerId, string.Empty));
                if (sent != 0)
                    return sent;
                if (DateTime.UtcNow >= deadline)
                    break;
                Wait(20);
            }
            while (true);

            Error($"UO.SendGumpSelect: gump serial=0x{serial:X8}, id=0x{gumpId:X8} was not found");
            return 0;
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `SendGumpSelect`.

Integer — 1, якщо знайдено живий серверний гамп і здійснено виклик відповіді; 0, якщо вікно не знайдено до закінчення очікування. Не повертає вибраний ID і не чекає на підтвердження результату сервером.


## Приклади

### Відповісти вибраному вікну

```vb
# Відповісти вибраному вікну
#
# Надсилає ButtonID для вибраного серверного гампа.
#
# Integer — 1, якщо знайдено живий серверний гамп і здійснено виклик відповіді; 0, якщо вікно не знайдено
# до закінчення очікування. Не повертає вибраний ID і не чекає на підтвердження результату сервером.

SUB Main()
    # SelectGump вибирає тип/serial 0x12345678 або повідомляє про відсутність; 100 - ButtonID.
    # Якщо вибраного вікна немає, одноаргументна форма використовує останнє доступне вікно. Для
    # Суворої ідентичності застосовуйте форму з двома ID.

    UO.SelectGump(0x12345678)
    VAR sent = UO.SendGumpSelect(100)
    UO.Print(STR(sent))
END SUB
```

**Пояснення параметрів і виконання:**

- SelectGump вибирає тип/serial 0x12345678 або повідомляє про відсутність; 100 - ButtonID.
- Якщо вибраного вікна немає, одноаргументна форма використовує останнє доступне вікно. Для строгої ідентичності застосовуйте форму із двома ID.

### Відповісти першому елементу списку

```vb
# Відповісти першому елементу списку
#
# Надсилає ButtonID для вибраного серверного гампа.
#
# Integer — 1, якщо знайдено живий серверний гамп і здійснено виклик відповіді; 0, якщо вікно не знайдено
# до закінчення очікування. Не повертає вибраний ID і не чекає на підтвердження результату сервером.

SUB Main()
    # 0 - індекс, 100 - ButtonID. Це не serial=0 і не GumpID=100.

    VAR sent = UO.SendGumpSelect(0, 100)
    IF sent = 0 THEN
        UO.Print('No gump at index zero')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 0 - індекс, 100 - ButtonID. Це не serial=0 і не GumpID=100.

### Відповісти саме вікно зі знімка

```vb
# Відповісти саме вікно зі знімка
#
# Надсилає ButtonID для вибраного серверного гампа.
#
# Integer — 1, якщо знайдено живий серверний гамп і здійснено виклик відповіді; 0, якщо вікно не знайдено
# до закінчення очікування. Не повертає вибраний ID і не чекає на підтвердження результату сервером.

SUB Main()
    # info[0] - serial, info[1] - GumpID, 100 - ButtonID. Зміна індексу не перенаправить відповідь
    # іншому типу/власнику.
    # Serial/GumpID зі значеннями 0/-1 є фільтрами без обмеження; однакові пари не
    # розрізняють повторно відкриті екземпляри.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR sent = UO.SendGumpSelect(info[0], info[1], 100)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- info[0] - serial, info[1] - GumpID, 100 - ButtonID. Зміна індексу не перенаправить відповідь іншому типу/власнику.
- Serial/GumpID зі значеннями 0/-1 є фільтрами без обмеження; однакові пари не розрізняють повторно відкриті екземпляри.

### Чекати на конкретний тип

```vb
# Чекати на конкретний тип
#
# Надсилає ButtonID для вибраного серверного гампа.
#
# Integer — 1, якщо знайдено живий серверний гамп і здійснено виклик відповіді; 0, якщо вікно не знайдено
# до закінчення очікування. Не повертає вибраний ID і не чекає на підтвердження результату сервером.

SUB Main()
    # 0 відключає фільтр serial; 0x87654321 - точний ID зі старшим бітом; 100 - кнопка; 2000 -
    # максимум очікування у мс. Не використовується як безумовний wildcard.

    VAR sent = UO.SendGumpSelect(0, 0x87654321, 100, 2000)
    UO.Print(STR(sent))
END SUB
```

**Пояснення параметрів і виконання:**

- 0 відключає фільтр serial; 0x87654321 - точний ID зі старшим бітом; 100 - кнопка; 2000 - максимум очікування в мс. Не використовується як безумовний wildcard.

---

[ru](API-UO-SendGumpSelect) · [en](API-UO-SendGumpSelect-en) · [uk](API-UO-SendGumpSelect-uk) · [de](API-UO-SendGumpSelect-de) · [fr](API-UO-SendGumpSelect-fr) · [it](API-UO-SendGumpSelect-it) · [es](API-UO-SendGumpSelect-es) · [zh-tw](API-UO-SendGumpSelect-zh-tw) · [ja](API-UO-SendGumpSelect-ja) · [ko](API-UO-SendGumpSelect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
