# UO.UseRec

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Повторяет сохранённую legacy-команду UO.

## Точный синтаксис

```text
UO.UseRec() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- TryDeserializeRecordedLegacyAction проверяет префикс YOKOREC1 и typed-аргументы. Нет/неверная запись — локальное сообщение, действия нет. Допустимая запись вызывает ExecuteLegacyManualAlias с сохранённым именем и аргументами.
- Флаг replayingLegacyAction защищает повтор от записи самого себя и сбрасывается finally, даже при ошибке. Запись не удаляется после повтора: UseRec можно вызывать снова. Имена/serial разрешаются согласно сохранённым типам и текущему миру.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.
- Запись сохраняет виды аргументов Integer, Decimal, String, рекурсивный Array и Unit. Другие Object записываются как текст ToString; живой объект/handle при повторе не восстанавливается.
- RecordedAction — общее состояние профиля, а recordNextLegacyAction/replayingLegacyAction — private-поля этого InjectionApiUO. Только этот экземпляр записывает свой следующий legacy-вызов. Другой скрипт может очистить или повторить общую запись, но не расходует флаг ожидания записи этого экземпляра.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteLegacyManualAlias

Повторяет сохранённую legacy-команду UO.

TryDeserializeRecordedLegacyAction проверяет префикс YOKOREC1 и typed-аргументы. Нет/неверная запись — локальное сообщение, действия нет. Допустимая запись вызывает ExecuteLegacyManualAlias с сохранённым именем и аргументами.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. TryDeserializeRecordedLegacyAction

TryDeserializeRecordedLegacyAction проверяет префикс YOKOREC1 и typed-аргументы. Нет/неверная запись — локальное сообщение, действия нет. Допустимая запись вызывает ExecuteLegacyManualAlias с сохранённым именем и аргументами.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `TryDeserializeRecordedLegacyAction`.

#### 3. SerializeRecordedValue

Запись сохраняет виды аргументов Integer, Decimal, String, рекурсивный Array и Unit. Другие Object записываются как текст ToString; живой объект/handle при повторе не восстанавливается.

Запись сохраняет виды аргументов Integer, Decimal, String, рекурсивный Array и Unit. Другие Object записываются как текст ToString; живой объект/handle при повторе не восстанавливается.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SerializeRecordedValue`.

Флаг replayingLegacyAction защищает повтор от записи самого себя и сбрасывается finally, даже при ошибке. Запись не удаляется после повтора: UseRec можно вызывать снова. Имена/serial разрешаются согласно сохранённым типам и текущему миру.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Повторяет сохранённую legacy-команду UO.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Повторяет сохранённую legacy-команду UO.

    # Повторяет сохранённую legacy-команду UO.
    UO.SetRec()
    UO.Light(15)
    UO.UseRec()
End Sub
```

**Разбор параметров и выполнения:**

- Повторяет сохранённую legacy-команду UO.

### Явный вариант

```vb
# Явный вариант
#
# Повторяет сохранённую legacy-команду UO.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # TryDeserializeRecordedLegacyAction проверяет префикс YOKOREC1 и typed-аргументы. Нет/неверная
    # запись — локальное сообщение, действия нет. Допустимая запись вызывает
    # ExecuteLegacyManualAlias с сохранённым именем и аргументами.

    # TryDeserializeRecordedLegacyAction проверяет префикс YOKOREC1 и typed-аргументы. Нет/неверная запись — локальное сообщение, действия нет. Допустимая запись вызывает ExecuteLegacyManualAlias с сохранённым именем и аргументами.
    UO.SetRec()
    UO.Sound(0x0040)
    UO.Wait(250)
    UO.UseRec()
End Sub
```

**Разбор параметров и выполнения:**

- TryDeserializeRecordedLegacyAction проверяет префикс YOKOREC1 и typed-аргументы. Нет/неверная запись — локальное сообщение, действия нет. Допустимая запись вызывает ExecuteLegacyManualAlias с сохранённым именем и аргументами.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Повторяет сохранённую legacy-команду UO.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Флаг replayingLegacyAction защищает повтор от записи самого себя и сбрасывается finally, даже
    # при ошибке. Запись не удаляется после повтора: UseRec можно вызывать снова. Имена/serial
    # разрешаются согласно сохранённым типам и текущему миру.

    # Флаг replayingLegacyAction защищает повтор от записи самого себя и сбрасывается finally, даже при ошибке. Запись не удаляется после повтора: UseRec можно вызывать снова. Имена/serial разрешаются согласно сохранённым типам и текущему миру.
    UO.SetRec()
    UO.Light(15)
    UO.UseRec()
    UO.Wait(250)
    UO.UseRec()
End Sub
```

**Разбор параметров и выполнения:**

- Флаг replayingLegacyAction защищает повтор от записи самого себя и сбрасывается finally, даже при ошибке. Запись не удаляется после повтора: UseRec можно вызывать снова. Имена/serial разрешаются согласно сохранённым типам и текущему миру.

---

[ru](API-UO-UseRec) · [en](API-UO-UseRec-en) · [uk](API-UO-UseRec-uk) · [de](API-UO-UseRec-de) · [fr](API-UO-UseRec-fr) · [it](API-UO-UseRec-it) · [es](API-UO-UseRec-es) · [zh-tw](API-UO-UseRec-zh-tw) · [ja](API-UO-UseRec-ja) · [ko](API-UO-UseRec-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
