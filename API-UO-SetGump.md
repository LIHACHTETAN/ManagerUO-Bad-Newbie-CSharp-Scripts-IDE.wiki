# UO.SetGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Меняет поле существующего серверного gump.

## Точный синтаксис

```text
UO.SetGump(gumpId:Any, identifier:Any, key:Any, stateValue:Any) -> Unit
UO.SetGump(identifier:Any, key:Any, stateValue:Any) -> Unit
```

## Параметры

- `gumpId` — Только форма с четырьмя аргументами: serial/id либо нулевой индекс gump. Форма с тремя использует -1 — выбранный/последний gump.
- `identifier` — Строка "checkbox", "radio" либо "textentry", регистр не важен. Неподдерживаемое имя не меняет поле.
- `key` — Integer: сначала LocalSerial/ID элемента, затем нулевой индекс среди элементов указанного вида. Нет элемента — сообщение об ошибке.
- `stateValue` — Для checkbox/radio: "checked", "true" без учёта регистра либо ненулевой распознанный Integer включает; другое выключает. Для textentry — весь текст через ToString.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- SetGumpValue вызывает TrySetGumpValue; при 0 выводит сообщение. Меняет локальное поле уже существующего gump и не регистрирует hook ожидания нового окна.
- Изменение checkbox/textentry не отправляет ответ серверу само по себе. Для ответа выбирайте кнопку через SendGumpSelect/WaitGump; радиокнопки обрабатываются отдельным видом.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. SetGump

Меняет поле существующего серверного gump.

SetGumpValue вызывает TrySetGumpValue; при 0 выводит сообщение. Меняет локальное поле уже существующего gump и не регистрирует hook ожидания нового окна.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SetGump`.

#### 2. SetGumpValue

SetGumpValue вызывает TrySetGumpValue; при 0 выводит сообщение. Меняет локальное поле уже существующего gump и не регистрирует hook ожидания нового окна.

Изменение checkbox/textentry не отправляет ответ серверу само по себе. Для ответа выбирайте кнопку через SendGumpSelect/WaitGump; радиокнопки обрабатываются отдельным видом.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

Изменение checkbox/textentry не отправляет ответ серверу само по себе. Для ответа выбирайте кнопку через SendGumpSelect/WaitGump; радиокнопки обрабатываются отдельным видом.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `TrySetGumpValueUnsafe`.

Изменение checkbox/textentry не отправляет ответ серверу само по себе. Для ответа выбирайте кнопку через SendGumpSelect/WaitGump; радиокнопки обрабатываются отдельным видом.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Меняет поле существующего серверного gump.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Меняет поле существующего серверного gump.

    # Меняет поле существующего серверного gump.
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump("checkbox", 0, 1)
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Меняет поле существующего серверного gump.

### Явный вариант

```vb
# Явный вариант
#
# Меняет поле существующего серверного gump.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # SetGumpValue вызывает TrySetGumpValue; при 0 выводит сообщение. Меняет локальное поле уже
    # существующего gump и не регистрирует hook ожидания нового окна.

    # SetGumpValue вызывает TrySetGumpValue; при 0 выводит сообщение. Меняет локальное поле уже существующего gump и не регистрирует hook ожидания нового окна.
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump(0, "textentry", 0, "Example")
    End If
End Sub
```

**Разбор параметров и выполнения:**

- SetGumpValue вызывает TrySetGumpValue; при 0 выводит сообщение. Меняет локальное поле уже существующего gump и не регистрирует hook ожидания нового окна.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Меняет поле существующего серверного gump.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Изменение checkbox/textentry не отправляет ответ серверу само по себе. Для ответа выбирайте
    # кнопку через SendGumpSelect/WaitGump; радиокнопки обрабатываются отдельным видом.

    # Изменение checkbox/textentry не отправляет ответ серверу само по себе. Для ответа выбирайте кнопку через SendGumpSelect/WaitGump; радиокнопки обрабатываются отдельным видом.
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump("radio", 0, "true")
        UO.SetGump("checkbox", 0, 0)
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Изменение checkbox/textentry не отправляет ответ серверу само по себе. Для ответа выбирайте кнопку через SendGumpSelect/WaitGump; радиокнопки обрабатываются отдельным видом.

---

[ru](API-UO-SetGump) · [en](API-UO-SetGump-en) · [uk](API-UO-SetGump-uk) · [de](API-UO-SetGump-de) · [fr](API-UO-SetGump-fr) · [it](API-UO-SetGump-it) · [es](API-UO-SetGump-es) · [zh-tw](API-UO-SetGump-zh-tw) · [ja](API-UO-SetGump-ja) · [ko](API-UO-SetGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
