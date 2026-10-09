# UO.ShutdownWindows

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Всегда отклоняет попытку выключения Windows из скрипта.

## Точный синтаксис

```text
UO.ShutdownWindows(state:Any) -> Unit
```

## Параметры

- `state` — Legacy-аргумент сохранён в сигнатуре, но не используется: любой вызов блокируется.

## Возвращает

Нормального результата нет: NativeSubrutineException с сообщением "shutdownwindows is intentionally blocked: scripts may not shut down Windows."

## Поведение

- ExecuteLegacyManualAlias сразу бросает исключение. Ни выключения, ни перезагрузки, ни запуска внешнего процесса не выполняется.
- Все три примера намеренно показывают запрещённые вызовы и при запуске завершаются ошибкой. Их нельзя использовать как условие успешного выключения.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteLegacyManualAlias

Всегда отклоняет попытку выключения Windows из скрипта.

Нормального результата нет: NativeSubrutineException с сообщением "shutdownwindows is intentionally blocked: scripts may not shut down Windows."

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

Все три примера намеренно показывают запрещённые вызовы и при запуске завершаются ошибкой. Их нельзя использовать как условие успешного выключения.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Всегда отклоняет попытку выключения Windows из скрипта.
#
# Нормального результата нет: NativeSubrutineException с сообщением "shutdownwindows is
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # Всегда отклоняет попытку выключения Windows из скрипта.

    # Всегда отклоняет попытку выключения Windows из скрипта.
    UO.ShutdownWindows(0)
End Sub
```

**Разбор параметров и выполнения:**

- Всегда отклоняет попытку выключения Windows из скрипта.

### Явный вариант

```vb
# Явный вариант
#
# Всегда отклоняет попытку выключения Windows из скрипта.
#
# Нормального результата нет: NativeSubrutineException с сообщением "shutdownwindows is
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # ExecuteLegacyManualAlias сразу бросает исключение. Ни выключения, ни перезагрузки, ни запуска
    # внешнего процесса не выполняется.

    # ExecuteLegacyManualAlias сразу бросает исключение. Ни выключения, ни перезагрузки, ни запуска внешнего процесса не выполняется.
    UO.ShutdownWindows(1)
End Sub
```

**Разбор параметров и выполнения:**

- ExecuteLegacyManualAlias сразу бросает исключение. Ни выключения, ни перезагрузки, ни запуска внешнего процесса не выполняется.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Всегда отклоняет попытку выключения Windows из скрипта.
#
# Нормального результата нет: NativeSubrutineException с сообщением "shutdownwindows is
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # Все три примера намеренно показывают запрещённые вызовы и при запуске завершаются ошибкой. Их
    # нельзя использовать как условие успешного выключения.

    # Все три примера намеренно показывают запрещённые вызовы и при запуске завершаются ошибкой. Их нельзя использовать как условие успешного выключения.
    UO.Print("The next command is expected to fail")
    UO.ShutdownWindows(0)
End Sub
```

**Разбор параметров и выполнения:**

- Все три примера намеренно показывают запрещённые вызовы и при запуске завершаются ошибкой. Их нельзя использовать как условие успешного выключения.

---

[ru](API-UO-ShutdownWindows) · [en](API-UO-ShutdownWindows-en) · [uk](API-UO-ShutdownWindows-uk) · [de](API-UO-ShutdownWindows-de) · [fr](API-UO-ShutdownWindows-fr) · [it](API-UO-ShutdownWindows-it) · [es](API-UO-ShutdownWindows-es) · [zh-tw](API-UO-ShutdownWindows-zh-tw) · [ja](API-UO-ShutdownWindows-ja) · [ko](API-UO-ShutdownWindows-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
