# UO.ConColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Задаёт UO hue для последующих системных сообщений данного скриптового runtime.

## Точный синтаксис

```text
UO.ConColor(color:Any) -> Unit
```

## Параметры

- `color` — UO hue, не RGB. Число или hex-строка; мост использует младшие 16 бит. Не путайте с graphic/type. 0x0044 в примере — выбранный hue.

## Возвращает

Unit — возвращаемого значения нет. Вызывайте отдельной строкой; результат нельзя проверять как True/False, serial или количество. Окончание вызова не подтверждает ответ сервера.

## Поведение

- Влияет на последующие UO.ClientPrint, UO.AddToJournal и UO.AddToSystemJournal. Не перекрашивает прежние строки, не меняет SpeechHue профиля и не меняет цвет UO.Print без аргумента цвета. Getter прежнего цвета здесь отсутствует: храните выбранный обычный hue в своей переменной.
- [UO.Print](API-UO-Print) · [UO.CharPrint](API-UO-CharPrint) · [UO.Say](API-UO-Say) · [UO.ConColor](API-UO-ConColor)

### Внутренние функции: от вызова до результата

Задаёт UO hue для последующих системных сообщений данного скриптового runtime.

#### 1. ConColor

UO hue, не RGB. Число или hex-строка; мост использует младшие 16 бит. Не путайте с graphic/type. 0x0044 в примере — выбранный hue.

Влияет на последующие UO.ClientPrint, UO.AddToJournal и UO.AddToSystemJournal. Не перекрашивает прежние строки, не меняет SpeechHue профиля и не меняет цвет UO.Print без аргумента цвета. Getter прежнего цвета здесь отсутствует: храните выбранный обычный hue в своей переменной.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ConColor`.

#### 2. SystemMessage

Влияет на последующие UO.ClientPrint, UO.AddToJournal и UO.AddToSystemJournal. Не перекрашивает прежние строки, не меняет SpeechHue профиля и не меняет цвет UO.Print без аргумента цвета. Getter прежнего цвета здесь отсутствует: храните выбранный обычный hue в своей переменной.

Используется цвет системных сообщений данного скриптового runtime: первоначально 0x0440, изменяется UO.ConColor. Это локальная запись; имя команды не означает отправку серверу.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SystemMessage`.




## Примеры

### UO.ConColor — 1

```vb
# UO.ConColor — 1
#
# Задаёт UO hue для последующих системных сообщений данного скриптового runtime.
#
# Unit — возвращаемого значения нет. Вызывайте отдельной строкой; результат нельзя проверять как
# True/False, serial или количество. Окончание вызова не подтверждает ответ сервера.

SUB Main()
    # 0x0044 становится цветом следующей системной строки. Сам ConColor ничего не печатает.

    # 0x0044 становится цветом следующей системной строки. Сам ConColor ничего не печатает.
    UO.ConColor(0x0044)
    UO.AddToSystemJournal("Notice")
END SUB
```

**Разбор параметров и выполнения:**

- 0x0044 становится цветом следующей системной строки. Сам ConColor ничего не печатает.

### UO.ConColor — 2

```vb
# UO.ConColor — 2
#
# Задаёт UO hue для последующих системных сообщений данного скриптового runtime.
#
# Unit — возвращаемого значения нет. Вызывайте отдельной строкой; результат нельзя проверять как
# True/False, serial или количество. Окончание вызова не подтверждает ответ сервера.

SUB Main()
    # Обычный Print сохраняет свой цвет 0x03B2, а AddToJournal использует заданный 0x0044. Оба
    # сообщения локальные.

    # Обычный Print сохраняет свой цвет 0x03B2, а AddToJournal использует заданный 0x0044. Оба сообщения локальные.
    UO.ConColor(0x0044)
    UO.Print("Normal Print color")
    UO.AddToJournal("System color")
END SUB
```

**Разбор параметров и выполнения:**

- Обычный Print сохраняет свой цвет 0x03B2, а AddToJournal использует заданный 0x0044. Оба сообщения локальные.

### UO.ConColor — 3

```vb
# UO.ConColor — 3
#
# Задаёт UO hue для последующих системных сообщений данного скриптового runtime.
#
# Unit — возвращаемого значения нет. Вызывайте отдельной строкой; результат нельзя проверять как
# True/False, serial или количество. Окончание вызова не подтверждает ответ сервера.

SUB Main()
    # usualHue=0x0440 — явно выбранный обычный цвет, а не прочитанное старое значение. В TRY
    # используется временный 0x0035; FINALLY возвращает usualHue, затем следующая строка снова
    # печатается обычным цветом.

    # usualHue=0x0440 — явно выбранный обычный цвет, а не прочитанное старое значение. В TRY используется временный 0x0035; FINALLY возвращает usualHue, затем следующая строка снова печатается обычным цветом.
    VAR usualHue = 0x0440
    UO.ConColor(usualHue)
    TRY
        UO.ConColor(0x0035)
        UO.AddToSystemJournal("Temporary warning")
    FINALLY
        UO.ConColor(usualHue)
    END TRY
    UO.AddToSystemJournal("Normal messages again")
END SUB
```

**Разбор параметров и выполнения:**

- usualHue=0x0440 — явно выбранный обычный цвет, а не прочитанное старое значение. В TRY используется временный 0x0035; FINALLY возвращает usualHue, затем следующая строка снова печатается обычным цветом.

---

[ru](API-UO-ConColor) · [en](API-UO-ConColor-en) · [uk](API-UO-ConColor-uk) · [de](API-UO-ConColor-de) · [fr](API-UO-ConColor-fr) · [it](API-UO-ConColor-it) · [es](API-UO-ConColor-es) · [zh-tw](API-UO-ConColor-zh-tw) · [ja](API-UO-ConColor-ja) · [ko](API-UO-ConColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
