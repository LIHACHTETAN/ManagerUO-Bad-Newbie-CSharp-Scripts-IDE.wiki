# UO.NumGumpButton

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Активує існуючу кнопку серверного гампа по строгому індексу вікна та точному ButtonID.

## Точний синтаксис

```text
UO.NumGumpButton(GumpIndex:Any, Value:Any) -> Integer
```

## Параметри

- `GumpIndex` — Обов'язковий Integer — індекс активного серверного гампа від 0 до GetGumpsCount()-1. Це не GumpID/serial. Негативне число та індекс поза списком недійсні. Відкриття, закриття та зміна порядку вікон можуть змінити індекс; перед дією перевіряйте GetGumpID/GetGumpSerial.
- `Value` — Integer - ButtonID з опису звичайної кнопки. Чи не номер рядка, не graphic кнопки, не GumpID.

## Повертає

Integer (Boolean) — 1, якщо вікно та кнопка знайдені та локальна дія виконана; 0, якщо немає вікна/кнопки. Зміна сторінки також повертає 1. Це не є підтвердженням обробки сервером.

Це логічний результат: 1 = TRUE, 0 = FALSE. Після VAR result = команда(...) можна писати IF result = TRUE THEN або IF result = 1 THEN; для негативного результату — IF result = FALSE THEN або IF result = 0 THEN. TRUE/FALSE без лапок. Викличте команду один раз і збережіть результат: повторний виклик може повторити дію або прочитати змінений стан.

## Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні виклики можуть бачити різні стани списку.
- Кнопка SwitchPage перемикає сторінку локально. Кнопка Activate викликає відповідь гампа; вікно зазвичай закривається. На відміну від SendGumpSelect, ця команда вимагає існуючого ButtonID у дереві контролів.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Активує існуючу кнопку серверного гампа по строгому індексу вікна та точному ButtonID.

Зареєстровані форми:
```text
UO.NumGumpButton(GumpIndex:Any, Value:Any) -> Integer
```

Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні виклики можуть бачити різні стани списку.

Перевірений фрагмент C#:
```csharp
case "numgumpbutton": return (bridge is IApiGumpAccess buttons
                    ? buttons.ActivateGumpButtonAtIndex(Arg(0), Arg(1)) : bridge.ActivateGumpButton(Arg(0), Arg(1))) != 0 ? InjectionValue.True : InjectionValue.False;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. ActivateGumpButton

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Кнопка SwitchPage перемикає сторінку локально. Кнопка Activate викликає відповідь гампа; вікно зазвичай закривається. На відміну від SendGumpSelect, ця команда вимагає існуючого ButtonID у дереві контролів.

Перевірений фрагмент C#:
```csharp
public int ActivateGumpButton(int gumpId, int buttonId)
            => Invoke(() => ActivateGumpButtonUnsafe(ResolveGumpUnsafe(gumpId), buttonId));
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `ActivateGumpButton`.

Integer (Boolean) — 1, якщо вікно та кнопка знайдені та локальна дія виконана; 0, якщо немає вікна/кнопки. Зміна сторінки також повертає 1. Це не є підтвердженням обробки сервером.


## Приклади

### Натиснути відому кнопку

```vb
# Натиснути відому кнопку
#
# Активує існуючу кнопку серверного гампа по строгому індексу вікна та точному ButtonID.
#
# Integer (Boolean) — 1, якщо вікно та кнопка знайдені та локальна дія виконана; 0, якщо ні
# вікна/кнопки. Зміна сторінки також повертає 1. Це не є підтвердженням обробки сервером.

SUB Main()
    # 0 – індекс вікна, 77 – приклад ButtonID з інспектора. Для вашої форми потрібний її справжній ID.

    VAR ok = UO.NumGumpButton(0, 77)
    IF ok = 0 THEN
        UO.Print('Button not found')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 0 – індекс вікна, 77 – приклад ButtonID з інспектора. Для вашої форми потрібний її справжній ID.

### Спочатку перевірити тип вікна

```vb
# Спочатку перевірити тип вікна
#
# Активує існуючу кнопку серверного гампа по строгому індексу вікна та точному ButtonID.
#
# Integer (Boolean) — 1, якщо вікно та кнопка знайдені та локальна дія виконана; 0, якщо ні
# вікна/кнопки. Зміна сторінки також повертає 1. Це не є підтвердженням обробки сервером.

SUB Main()
    # 0x12345678 - очікуваний GumpID, 100 - ButtonID. Ці два числа відносяться до різних просторів
    # ID.

    IF UO.GetGumpID(0) = 0x12345678 THEN
        VAR ok = UO.NumGumpButton(0, 100)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 0x12345678 - очікуваний GumpID, 100 - ButtonID. Ці два числа належать до різних просторів ID.

### Змінити прапорець перед кнопкою

```vb
# Змінити прапорець перед кнопкою
#
# Активує існуючу кнопку серверного гампа по строгому індексу вікна та точному ButtonID.
#
# Integer (Boolean) — 1, якщо вікно та кнопка знайдені та локальна дія виконана; 0, якщо ні
# вікна/кнопки. Зміна сторінки також повертає 1. Це не є підтвердженням обробки сервером.

SUB Main()
    # 33 - ID прапорця, 1 - увімкнути, 100 - ID кнопки. Стан прапорця потрапить у відповідь тільки для
    # кнопки Activate.

    IF UO.NumGumpCheckBox(0, 33, 1) THEN
        VAR ok = UO.NumGumpButton(0, 100)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 33 - ID прапорця, 1 - увімкнути, 100 - ID кнопки. Стан прапорця потрапить у відповідь лише кнопки Activate.

---

[ru](API-UO-NumGumpButton) · [en](API-UO-NumGumpButton-en) · [uk](API-UO-NumGumpButton-uk) · [de](API-UO-NumGumpButton-de) · [fr](API-UO-NumGumpButton-fr) · [it](API-UO-NumGumpButton-it) · [es](API-UO-NumGumpButton-es) · [zh-tw](API-UO-NumGumpButton-zh-tw) · [ja](API-UO-NumGumpButton-ja) · [ko](API-UO-NumGumpButton-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
