# UO.ConColor

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Journal](UO-Topic-journal)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Задає UO hue для наступних системних повідомлень цього скриптового runtime.

## Точний синтаксис

```text
UO.ConColor(color:Any) -> Unit
```

## Параметри

- `color` — UO hue, не RGB. Число або hex-рядок; міст використовує молодші 16 біт. Це не graphic/type. У прикладах обрано hue 0x0044.

## Повертає

Unit — значення не повертається. Викликайте окремим рядком; результат не є True/False, serial чи кількістю. Завершення виклику не підтверджує відповідь сервера.

## Поведінка

- Впливає на наступні UO.ClientPrint, UO.AddToJournal та UO.AddToSystemJournal. Не перефарбовує старі рядки, не змінює SpeechHue профілю чи UO.Print без аргументу кольору. Getter попереднього кольору відсутній: зберігайте обраний звичайний hue у своїй змінній.
- [UO.Print](API-UO-Print) · [UO.CharPrint](API-UO-CharPrint) · [UO.Say](API-UO-Say) · [UO.ConColor](API-UO-ConColor)

### Внутрішні функції: від виклику до результату

Задає UO hue для наступних системних повідомлень цього скриптового runtime.

#### 1. ConColor

UO hue, не RGB. Число або hex-рядок; міст використовує молодші 16 біт. Це не graphic/type. У прикладах обрано hue 0x0044.

Впливає на наступні UO.ClientPrint, UO.AddToJournal та UO.AddToSystemJournal. Не перефарбовує старі рядки, не змінює SpeechHue профілю чи UO.Print без аргументу кольору. Getter попереднього кольору відсутній: зберігайте обраний звичайний hue у своїй змінній.

Код проєкту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ConColor`.

#### 2. SystemMessage

Впливає на наступні UO.ClientPrint, UO.AddToJournal та UO.AddToSystemJournal. Не перефарбовує старі рядки, не змінює SpeechHue профілю чи UO.Print без аргументу кольору. Getter попереднього кольору відсутній: зберігайте обраний звичайний hue у своїй змінній.

Використовує колір системних повідомлень цього runtime: спочатку 0x0440, змінюється UO.ConColor. Запис локальний; назва не означає надсилання серверу.

Код проєкту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `SystemMessage`.




## Приклади

### UO.ConColor — 1

```vb
# UO.ConColor — 1
#
# Задає UO hue для наступних системних повідомлень цього скриптового runtime.
#
# Unit — значення не повертається. Викликайте окремим рядком; результат не є True/False, serial
# чи кількістю. Завершення виклику не підтверджує відповідь сервера.

SUB Main()
    # 0x0044 стає кольором наступного системного рядка. Сам ConColor нічого не друкує.

    UO.ConColor(0x0044)
    UO.AddToSystemJournal("Notice")
END SUB
```

**Пояснення параметрів і виконання:**

- 0x0044 стає кольором наступного системного рядка. Сам ConColor нічого не друкує.

### UO.ConColor — 2

```vb
# UO.ConColor — 2
#
# Задає UO hue для наступних системних повідомлень цього скриптового runtime.
#
# Unit — значення не повертається. Викликайте окремим рядком; результат не є True/False, serial
# чи кількістю. Завершення виклику не підтверджує відповідь сервера.

SUB Main()
    # Звичайний Print зберігає hue 0x03B2, а AddToJournal використовує 0x0044. Обидва повідомлення
    # локальні.

    UO.ConColor(0x0044)
    UO.Print("Normal Print color")
    UO.AddToJournal("System color")
END SUB
```

**Пояснення параметрів і виконання:**

- Звичайний Print зберігає hue 0x03B2, а AddToJournal використовує 0x0044. Обидва повідомлення локальні.

### UO.ConColor — 3

```vb
# UO.ConColor — 3
#
# Задає UO hue для наступних системних повідомлень цього скриптового runtime.
#
# Unit — значення не повертається. Викликайте окремим рядком; результат не є True/False, serial
# чи кількістю. Завершення виклику не підтверджує відповідь сервера.

SUB Main()
    # usualHue=0x0440 — явно обраний звичайний колір, не прочитане старе значення. У TRY діє
    # тимчасовий 0x0035; FINALLY повертає usualHue, і наступний рядок має звичайний колір.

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

**Пояснення параметрів і виконання:**

- usualHue=0x0440 — явно обраний звичайний колір, не прочитане старе значення. У TRY діє тимчасовий 0x0035; FINALLY повертає usualHue, і наступний рядок має звичайний колір.

[Русский](API-UO-ConColor) · [English](API-UO-ConColor-en) · [Українська](API-UO-ConColor-uk) · [Deutsch](API-UO-ConColor-de) · [Français](API-UO-ConColor-fr) · [Italiano](API-UO-ConColor-it) · [Español](API-UO-ConColor-es) · [繁體中文](API-UO-ConColor-zh-tw) · [日本語](API-UO-ConColor-ja) · [한국어](API-UO-ConColor-ko)
