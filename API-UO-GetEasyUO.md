# UO.GetEasyUO

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает строку из пользовательского Windows registry EasyUO.

## Точный синтаксис

```text
UO.GetEasyUO(number:Any) -> String
```

## Параметры

- `number` — Integer/значение, преобразуемое NumberConversions.ToInt. Формирует десятичное имя registry value.

## Возвращает

String — значение HKCU\Software\EasyUO\<number>; если его нет, проверяется имя *<number>. При отсутствии ключа/значения или вне Windows возвращается пустая строка.

## Поведение

- Чтение не создаёт ключ и не обращается к игровому миру. Устаревший registry интерфейс отличается от GetGlobal. Системная ошибка доступа registry может распространиться; отдельного catch в bridge нет.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. GetEasyUO

Читает строку из пользовательского Windows registry EasyUO. В этой стадии вызываются `GetEasyUO`. Чтение не создаёт ключ и не обращается к игровому миру. Устаревший registry интерфейс отличается от GetGlobal. Системная ошибка доступа registry может распространиться; отдельного catch в bridge нет.

```csharp
public string GetEasyUO(InjectionValue number) => bridge.GetEasyUO(NumberConversions.ToInt(number));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetEasyUO`.

#### 2. GetEasyUO

Метод `GetEasyUO` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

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

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetEasyUO`.

Итог внешней команды: String — значение HKCU\Software\EasyUO\<number>; если его нет, проверяется имя *<number>. При отсутствии ключа/значения или вне Windows возвращается пустая строка.


## Примеры

### Прочитать запись 1

```vb
# Прочитать запись 1
#
# Читает строку из пользовательского Windows registry EasyUO.
#
# String — значение HKCU\Software\EasyUO\<number>; если его нет, проверяется имя *<number>. При
# отсутствии ключа/значения или вне Windows возвращается пустая строка.

SUB Main()
    # Сначала читается имя 1, затем *1.

    # Сначала читается имя 1, затем *1.
    VAR value = UO.GetEasyUO(1)
    UO.Print(value)
END SUB
```

**Разбор параметров и выполнения:**

- Сначала читается имя 1, затем *1.

### Проверить пустой результат

```vb
# Проверить пустой результат
#
# Читает строку из пользовательского Windows registry EasyUO.
#
# String — значение HKCU\Software\EasyUO\<number>; если его нет, проверяется имя *<number>. При
# отсутствии ключа/значения или вне Windows возвращается пустая строка.

SUB Main()
    # Пустая строка может быть отсутствием значения или сохранённым пустым текстом.

    # Пустая строка может быть отсутствием значения или сохранённым пустым текстом.
    VAR value = UO.GetEasyUO(999)
    IF Len(value) = 0 THEN
        UO.Print('empty')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Пустая строка может быть отсутствием значения или сохранённым пустым текстом.

### Сохранённый номер

```vb
# Сохранённый номер
#
# Читает строку из пользовательского Windows registry EasyUO.
#
# String — значение HKCU\Software\EasyUO\<number>; если его нет, проверяется имя *<number>. При
# отсутствии ключа/значения или вне Windows возвращается пустая строка.

SUB Main()
    # Номер определяет registry value, а не serial объекта.

    # Номер определяет registry value, а не serial объекта.
    VAR number = 2
    VAR value = UO.GetEasyUO(number)
    UO.Print(value)
END SUB
```

**Разбор параметров и выполнения:**

- Номер определяет registry value, а не serial объекта.

---

[ru](API-UO-GetEasyUO) · [en](API-UO-GetEasyUO-en) · [uk](API-UO-GetEasyUO-uk) · [de](API-UO-GetEasyUO-de) · [fr](API-UO-GetEasyUO-fr) · [it](API-UO-GetEasyUO-it) · [es](API-UO-GetEasyUO-es) · [zh-tw](API-UO-GetEasyUO-zh-tw) · [ja](API-UO-GetEasyUO-ja) · [ko](API-UO-GetEasyUO-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
