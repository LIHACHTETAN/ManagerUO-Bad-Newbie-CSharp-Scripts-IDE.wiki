# UO.EUO2Inj

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Декодирует буквенную запись EasyUO по основанию 26 с A=0.

## Точный синтаксис

```text
UO.EUO2Inj(easyValue:Any) -> String
```

## Параметры

- `easyValue` — Строка/значение EasyUO. Буквы приводятся к верхнему регистру; небуквенные символы пропускаются.

## Возвращает

String — hex-строка Injection полученного serial.

## Поведение

- Последовательно вычисляет value=value*26+(letter-A). Аккумулятор uint работает unchecked, поэтому переполнение оборачивается по 32 битам. Пустая строка и строка без букв дают 0. Никаких объектов мира не ищет.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. EUO2Inj

Декодирует буквенную запись EasyUO по основанию 26 с A=0. Последовательно вычисляет value=value*26+(letter-A). Аккумулятор uint работает unchecked, поэтому переполнение оборачивается по 32 битам. Пустая строка и строка без букв дают 0. Никаких объектов мира не ищет.

```csharp
public string EUO2Inj(InjectionValue easyValue)
        {
            uint value = 0;
            foreach (char c in easyValue.ToString().ToUpperInvariant())
            {
                if (c < 'A' || c > 'Z')
                    continue;
                value = unchecked(value * 26 + (uint)(c - 'A'));
            }
            return NumberConversions.ToHex(unchecked((int)value));
        }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `EUO2Inj`.

Итог внешней команды: String — hex-строка Injection полученного serial.


## Примеры

### Однобуквенное значение

```vb
# Однобуквенное значение
#
# Декодирует буквенную запись EasyUO по основанию 26 с A=0.
#
# String — hex-строка Injection полученного serial.

SUB Main()
    # B кодирует число 1.

    # B кодирует число 1.
    VAR value = UO.EUO2Inj('B')
    UO.Print(CStr(value))
END SUB
```

**Разбор параметров и выполнения:**

- B кодирует число 1.

### Небуквенные символы

```vb
# Небуквенные символы
#
# Декодирует буквенную запись EasyUO по основанию 26 с A=0.
#
# String — hex-строка Injection полученного serial.

SUB Main()
    # Регистр не важен; дефис и восклицательный знак пропускаются.

    # Регистр не важен; дефис и восклицательный знак пропускаются.
    VAR value = UO.EUO2Inj('b-!')
    UO.Print(CStr(value))
END SUB
```

**Разбор параметров и выполнения:**

- Регистр не важен; дефис и восклицательный знак пропускаются.

### Нулевая запись

```vb
# Нулевая запись
#
# Декодирует буквенную запись EasyUO по основанию 26 с A=0.
#
# String — hex-строка Injection полученного serial.

SUB Main()
    # A кодирует ноль; результат не обозначает найденный объект.

    # A кодирует ноль; результат не обозначает найденный объект.
    VAR value = UO.EUO2Inj('A')
    UO.Print(CStr(value))
END SUB
```

**Разбор параметров и выполнения:**

- A кодирует ноль; результат не обозначает найденный объект.

---

[ru](API-UO-EUO2Inj) · [en](API-UO-EUO2Inj-en) · [uk](API-UO-EUO2Inj-uk) · [de](API-UO-EUO2Inj-de) · [fr](API-UO-EUO2Inj-fr) · [it](API-UO-EUO2Inj-it) · [es](API-UO-EUO2Inj-es) · [zh-tw](API-UO-EUO2Inj-zh-tw) · [ja](API-UO-EUO2Inj-ja) · [ko](API-UO-EUO2Inj-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
