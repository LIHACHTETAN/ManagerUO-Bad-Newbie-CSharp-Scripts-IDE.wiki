# UO.EUO2ID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Декодирует буквенную запись EasyUO по основанию 26 с A=0.

## Точный синтаксис

```text
UO.EUO2ID(EUO:Any) -> Any
```

## Параметры

- `EUO` — Строка/значение EasyUO. Буквы приводятся к верхнему регистру; небуквенные символы пропускаются.

## Возвращает

Integer — полученное 32-битное числовое значение; это не hex-строка.

## Поведение

- Последовательно вычисляет value=value*26+(letter-A). Аккумулятор uint работает unchecked, поэтому переполнение оборачивается по 32 битам. Пустая строка и строка без букв дают 0. Никаких объектов мира не ищет.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Декодирует буквенную запись EasyUO по основанию 26 с A=0. Последовательно вычисляет value=value*26+(letter-A). Аккумулятор uint работает unchecked, поэтому переполнение оборачивается по 32 битам. Пустая строка и строка без букв дают 0. Никаких объектов мира не ищет.

```csharp
case "euo2id":
                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. DecodeEasyUoId

Метод `DecodeEasyUoId` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
private static int DecodeEasyUoId(string easyValue)
        {
            uint value = 0;
            foreach (char character in (easyValue ?? string.Empty).ToUpperInvariant())
            {
                if (character < 'A' || character > 'Z')
                    continue;
                value = unchecked(value * 26 + (uint)(character - 'A'));
            }
            return unchecked((int)value);
        }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `DecodeEasyUoId`.

Итог внешней команды: Integer — полученное 32-битное числовое значение; это не hex-строка.


## Примеры

### Однобуквенное значение

```vb
# Однобуквенное значение
#
# Декодирует буквенную запись EasyUO по основанию 26 с A=0.
#
# Integer — полученное 32-битное числовое значение; это не hex-строка.

SUB Main()
    # B кодирует число 1.

    # B кодирует число 1.
    VAR value = UO.EUO2ID('B')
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
# Integer — полученное 32-битное числовое значение; это не hex-строка.

SUB Main()
    # Регистр не важен; дефис и восклицательный знак пропускаются.

    # Регистр не важен; дефис и восклицательный знак пропускаются.
    VAR value = UO.EUO2ID('b-!')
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
# Integer — полученное 32-битное числовое значение; это не hex-строка.

SUB Main()
    # A кодирует ноль; результат не обозначает найденный объект.

    # A кодирует ноль; результат не обозначает найденный объект.
    VAR value = UO.EUO2ID('A')
    UO.Print(CStr(value))
END SUB
```

**Разбор параметров и выполнения:**

- A кодирует ноль; результат не обозначает найденный объект.

---

[ru](API-UO-EUO2ID) · [en](API-UO-EUO2ID-en) · [uk](API-UO-EUO2ID-uk) · [de](API-UO-EUO2ID-de) · [fr](API-UO-EUO2ID-fr) · [it](API-UO-EUO2ID-it) · [es](API-UO-EUO2ID-es) · [zh-tw](API-UO-EUO2ID-zh-tw) · [ja](API-UO-EUO2ID-ja) · [ko](API-UO-EUO2ID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
