# UO.GetEasyUO

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає рядок з користувача Windows registry EasyUO.

## Точний синтаксис

```text
UO.GetEasyUO(number:Any) -> String
```

## Параметри

- `number` — Integer/значення, що перетворюється NumberConversions.ToInt. Формує десяткове ім'я registry value.

## Повертає

String - значення HKCU \ Software \ EasyUO \ <number>; якщо його немає, перевіряється ім'я *<number>. За відсутності ключа/значення або поза Windows повертається порожній рядок.

## Поведінка

- Читання не створює ключа і не звертається до ігрового світу. Застарілий registry інтерфейс відрізняється від GetGlobal. Системна помилка доступу registry може поширитись; окремого catch в bridge немає.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. GetEasyUO

Читає рядок з користувача Windows registry EasyUO. У цій стадії викликаються `GetEasyUO`. Читання не створює ключа і не звертається до ігрового світу. Застарілий registry інтерфейс відрізняється від GetGlobal. Системна помилка доступу registry може поширитись; окремого catch в bridge немає.

```csharp
public string GetEasyUO(InjectionValue number) => bridge.GetEasyUO(NumberConversions.ToInt(number));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetEasyUO`.

#### 2. GetEasyUO

Метод `GetEasyUO` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public string GetEasyUO(int number)
        {
            if (!OperatingSystem.IsWindows())
            {
                return string.Empty;
            }
            using RegistryKey key = Registry.CurrentUser.OpenSubKey(@"Software\EasyUO", false);
            return key?.GetValue(number.ToString(CultureInfo.InvariantCulture))?.ToString()
                ?? key?.GetValue("*" + number.ToString(CultureInfo.InvariantCulture))?.ToString()
                ?? string.Empty;
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetEasyUO`.

Підсумок зовнішньої команди: String - значення HKCU \ Software \ EasyUO \ <number>; якщо його немає, перевіряється ім'я *<number>. За відсутності ключа/значення або поза Windows повертається порожній рядок.


## Приклади

### Прочитати запис 1

```vb
# Прочитати запис 1
#
# Читає рядок з користувача Windows registry EasyUO.
#
# String - значення HKCU \ Software \ EasyUO \ <number>; якщо його немає, перевіряється ім'я
# *<number>. За відсутності ключа/значення або поза Windows повертається порожній рядок.

SUB Main()
    # Спочатку читається ім'я 1, потім *1.

    # Спочатку читається ім'я 1, потім *1.
    VAR value = UO.GetEasyUO(1)
    UO.Print(value)
END SUB
```

**Пояснення параметрів і виконання:**

- Спочатку читається ім'я 1, потім *1.

### Перевірити порожній результат

```vb
# Перевірити порожній результат
#
# Читає рядок з користувача Windows registry EasyUO.
#
# String - значення HKCU \ Software \ EasyUO \ <number>; якщо його немає, перевіряється ім'я
# *<number>. За відсутності ключа/значення або поза Windows повертається порожній рядок.

SUB Main()
    # Порожній рядок може бути відсутністю значення або пустим текстом.

    # Порожній рядок може бути відсутністю значення або пустим текстом.
    VAR value = UO.GetEasyUO(999)
    IF Len(value) = 0 THEN
        UO.Print('empty')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Порожній рядок може бути відсутністю значення або пустим текстом.

### Збережений номер

```vb
# Збережений номер
#
# Читає рядок з користувача Windows registry EasyUO.
#
# String - значення HKCU \ Software \ EasyUO \ <number>; якщо його немає, перевіряється ім'я
# *<number>. За відсутності ключа/значення або поза Windows повертається порожній рядок.

SUB Main()
    # Номер визначає registry value, а не serial об'єкта.

    # Номер визначає registry value, а не serial об'єкта.
    VAR number = 2
    VAR value = UO.GetEasyUO(number)
    UO.Print(value)
END SUB
```

**Пояснення параметрів і виконання:**

- Номер визначає registry value, а не serial об'єкта.

---

[ru](API-UO-GetEasyUO) · [en](API-UO-GetEasyUO-en) · [uk](API-UO-GetEasyUO-uk) · [de](API-UO-GetEasyUO-de) · [fr](API-UO-GetEasyUO-fr) · [it](API-UO-GetEasyUO-it) · [es](API-UO-GetEasyUO-es) · [zh-tw](API-UO-GetEasyUO-zh-tw) · [ja](API-UO-GetEasyUO-ja) · [ko](API-UO-GetEasyUO-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
