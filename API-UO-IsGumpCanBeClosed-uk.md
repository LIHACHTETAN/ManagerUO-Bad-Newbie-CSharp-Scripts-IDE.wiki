# UO.IsGumpCanBeClosed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Перевіряє, чи локальне закриття серверного гампа дозволено правою кнопкою.

## Точний синтаксис

```text
UO.IsGumpCanBeClosed(GumpIndex:Any) -> Integer
```

## Параметри

- `GumpIndex` — Обов'язковий Integer — індекс активного серверного гампа від 0 до GetGumpsCount()-1. Це не GumpID/serial. Негативне число та індекс поза списком недійсні. Відкриття, закриття та зміна порядку вікон можуть змінити індекс; перед дією перевіряйте GetGumpID/GetGumpSerial.

## Повертає

Integer - 1, якщо вікно існує і CanCloseWithRightClick включений; інакше 0. Це не результат закриття та не наявність кнопки Cancel.

## Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні виклики можуть бачити різні стани списку.
- NoClose забороняє CloseSimpleGump; можливість надіслати серверу ButtonID - окрема дія.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Перевіряє, чи локальне закриття серверного гампа дозволено правою кнопкою.

Зареєстровані форми:
```text
UO.IsGumpCanBeClosed(GumpIndex:Any) -> Integer
```

Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні виклики можуть бачити різні стани списку.

Перевірений фрагмент C#:
```csharp
case "isgumpcanbeclosed": return new InjectionValue(bridge.IsGumpCanBeClosed(Arg(0)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. IsGumpCanBeClosed

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

NoClose забороняє CloseSimpleGump; можливість відправити серверу ButtonID - окрема дія.

Перевірений фрагмент C#:
```csharp
public int IsGumpCanBeClosed(int index) => Invoke(() => ServerGumpsUnsafe().ElementAtOrDefault(index)?.CanCloseWithRightClick == true ? 1 : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `IsGumpCanBeClosed`.

Integer - 1, якщо вікно існує і CanCloseWithRightClick включений; інакше 0. Це не результат закриття та не наявність кнопки Cancel.


## Приклади

### Умовне закриття

```vb
# Умовне закриття
#
# Перевіряє, чи локальне закриття серверного гампа дозволено правою кнопкою.
#
# Integer - 1, якщо вікно існує і CanCloseWithRightClick включений; інакше 0. Це не результат
# закриття та не наявність кнопки Cancel.

SUB Main()
    # 0 - індекс вікна. Перевірка та закриття – різні виклики; індекс може змінитися з-поміж них.

    IF UO.IsGumpCanBeClosed(0) THEN
        UO.CloseSimpleGump(0)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 0 - індекс вікна. Перевірка та закриття – різні виклики; індекс може змінитися з-поміж них.

### Показати заборону закриття

```vb
# Показати заборону закриття
#
# Перевіряє, чи локальне закриття серверного гампа дозволено правою кнопкою.
#
# Integer - 1, якщо вікно існує і CanCloseWithRightClick включений; інакше 0. Це не результат
# закриття та не наявність кнопки Cancel.

SUB Main()
    # closable=0 у існуючого вікна означає заборону закриття, а не відсутність вікна.

    IF UO.GetGumpsCount() > 0 THEN
        VAR closable = UO.IsGumpCanBeClosed(0)
        UO.Print(STR(closable))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- closable=0 у існуючого вікна означає заборону закриття, а не відсутність вікна.

### Недійсний індекс

```vb
# Недійсний індекс
#
# Перевіряє, чи локальне закриття серверного гампа дозволено правою кнопкою.
#
# Integer - 1, якщо вікно існує і CanCloseWithRightClick включений; інакше 0. Це не результат
# закриття та не наявність кнопки Cancel.

SUB Main()
    # -1 недійсний для цієї індексної команди та дає 0; це не вибір останнього вікна.

    VAR result = UO.IsGumpCanBeClosed(-1)
    UO.Print(STR(result))
END SUB
```

**Пояснення параметрів і виконання:**

- -1 недійсний для цієї індексної команди та дає 0; це не вибір останнього вікна.

---

[ru](API-UO-IsGumpCanBeClosed) · [en](API-UO-IsGumpCanBeClosed-en) · [uk](API-UO-IsGumpCanBeClosed-uk) · [de](API-UO-IsGumpCanBeClosed-de) · [fr](API-UO-IsGumpCanBeClosed-fr) · [it](API-UO-IsGumpCanBeClosed-it) · [es](API-UO-IsGumpCanBeClosed-es) · [zh-tw](API-UO-IsGumpCanBeClosed-zh-tw) · [ja](API-UO-IsGumpCanBeClosed-ja) · [ko](API-UO-IsGumpCanBeClosed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
