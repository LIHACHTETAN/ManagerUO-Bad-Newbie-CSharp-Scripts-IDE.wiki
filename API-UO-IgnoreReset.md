# UO.IgnoreReset

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Очищает обычный список игнорируемых serial.

## Точный синтаксис

```text
UO.IgnoreReset() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Bridge.IgnoreReset вызывает State.IgnoredSerials.Clear. Удаляет все serial из этого фильтра, включая добавленные другим поиском в общей bridge-сессии.
- Не очищает именованные AddIgnoreList, не удаляет объекты и не сбрасывает результаты FindType.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. IgnoreReset

Очищает обычный список игнорируемых serial.

Bridge.IgnoreReset вызывает State.IgnoredSerials.Clear. Удаляет все serial из этого фильтра, включая добавленные другим поиском в общей bridge-сессии.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `IgnoreReset`.

#### 2. IgnoreReset

Bridge.IgnoreReset вызывает State.IgnoredSerials.Clear. Удаляет все serial из этого фильтра, включая добавленные другим поиском в общей bridge-сессии.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `IgnoreReset`.

Не очищает именованные AddIgnoreList, не удаляет объекты и не сбрасывает результаты FindType.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Очищает обычный список игнорируемых serial.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Очищает обычный список игнорируемых serial.

    # Очищает обычный список игнорируемых serial.
    UO.IgnoreReset()
End Sub
```

**Разбор параметров и выполнения:**

- Очищает обычный список игнорируемых serial.

### Явный вариант

```vb
# Явный вариант
#
# Очищает обычный список игнорируемых serial.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Bridge.IgnoreReset вызывает State.IgnoredSerials.Clear. Удаляет все serial из этого фильтра,
    # включая добавленные другим поиском в общей bridge-сессии.

    # Bridge.IgnoreReset вызывает State.IgnoredSerials.Clear. Удаляет все serial из этого фильтра, включая добавленные другим поиском в общей bridge-сессии.
    UO.Print(UO.GetIgnoreList())
    UO.IgnoreReset()
End Sub
```

**Разбор параметров и выполнения:**

- Bridge.IgnoreReset вызывает State.IgnoredSerials.Clear. Удаляет все serial из этого фильтра, включая добавленные другим поиском в общей bridge-сессии.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Очищает обычный список игнорируемых serial.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Не очищает именованные AddIgnoreList, не удаляет объекты и не сбрасывает результаты FindType.

    # Не очищает именованные AddIgnoreList, не удаляет объекты и не сбрасывает результаты FindType.
    UO.Ignore("lasttarget")
    UO.IgnoreReset()
    UO.Print(UO.GetIgnoreList())
End Sub
```

**Разбор параметров и выполнения:**

- Не очищает именованные AddIgnoreList, не удаляет объекты и не сбрасывает результаты FindType.

---

[ru](API-UO-IgnoreReset) · [en](API-UO-IgnoreReset-en) · [uk](API-UO-IgnoreReset-uk) · [de](API-UO-IgnoreReset-de) · [fr](API-UO-IgnoreReset-fr) · [it](API-UO-IgnoreReset-it) · [es](API-UO-IgnoreReset-es) · [zh-tw](API-UO-IgnoreReset-zh-tw) · [ja](API-UO-IgnoreReset-ja) · [ko](API-UO-IgnoreReset-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
