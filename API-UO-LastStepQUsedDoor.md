# UO.LastStepQUsedDoor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает либо вручную изменяет отметку попытки открытия двери последней командой StepQ.

## Точный синтаксис

```text
UO.LastStepQUsedDoor() -> Any
UO.LastStepQUsedDoor(value:Any) -> Any
```

## Параметры

- `value` — Необязательное целое. С аргументом сохраняется ровно это число; без аргумента выполняется чтение.

## Возвращает

Integer — сохранённая отметка. Обычный StepQ сбрасывает её в 0 и при включённом moveOpenDoor записывает результат TryOpenDoorForStep: 1 при обнаруженной попытке, 0 иначе. Ручная форма допускает и другие числа. Это не serial двери и не подтверждение её открытия.

## Поведение

- Проверка не читает состояние двери с сервера. Резервный вызов OpenDoor не меняет нулевую отметку.
- При раннем отказе StepQ из-за соединения/выносливости сброс ещё не выполняется, поэтому может остаться предыдущее значение.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Читает либо вручную изменяет отметку попытки открытия двери последней командой StepQ.

Зарегистрированные формы:
```text
UO.LastStepQUsedDoor() -> Any
UO.LastStepQUsedDoor(value:Any) -> Any
```

Проверка не читает состояние двери с сервера. Резервный вызов OpenDoor не меняет нулевую отметку.

Проверенный фрагмент C#:
```csharp
case "laststepquseddoor":
                    if (arguments.Length > 0) state.LastStepUsedDoor = Arg(0);
                    return new InjectionValue(state.LastStepUsedDoor);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

Integer — сохранённая отметка. Обычный StepQ сбрасывает её в 0 и при включённом moveOpenDoor записывает результат TryOpenDoorForStep: 1 при обнаруженной попытке, 0 иначе. Ручная форма допускает и другие числа. Это не serial двери и не подтверждение её открытия.


## Примеры

### Прочитать отметку

```vb
# Прочитать отметку
#
# Читает либо вручную изменяет отметку попытки открытия двери последней командой StepQ.
#
# Integer — сохранённая отметка. Обычный StepQ сбрасывает её в 0 и при включённом moveOpenDoor
# записывает результат TryOpenDoorForStep: 1 при обнаруженной попытке, 0 иначе. Ручная форма
# допускает и другие числа. Это не serial двери и не подтверждение её открытия.

SUB Main()
    # Без аргументов читается сохранённое число.
    # Не используйте его как ID для UseObject.

    UO.Print(STR(UO.LastStepQUsedDoor()))
END SUB
```

**Разбор параметров и выполнения:**

- Без аргументов читается сохранённое число.
- Не используйте его как ID для UseObject.

### Сбросить перед попыткой шага

```vb
# Сбросить перед попыткой шага
#
# Читает либо вручную изменяет отметку попытки открытия двери последней командой StepQ.
#
# Integer — сохранённая отметка. Обычный StepQ сбрасывает её в 0 и при включённом moveOpenDoor
# записывает результат TryOpenDoorForStep: 1 при обнаруженной попытке, 0 иначе. Ручная форма
# допускает и другие числа. Это не serial двери и не подтверждение её открытия.

SUB Main()
    # value=0 очищает прежнюю отметку. direction=2 — E; run=FALSE.
    # Результат StepQ и отметка двери имеют разные значения.

    UO.LastStepQUsedDoor(0)
    VAR status = UO.StepQ(2, FALSE)
    UO.Print(STR(UO.LastStepQUsedDoor()))
END SUB
```

**Разбор параметров и выполнения:**

- value=0 очищает прежнюю отметку. direction=2 — E; run=FALSE.
- Результат StepQ и отметка двери имеют разные значения.

### Сохранить и восстановить отметку

```vb
# Сохранить и восстановить отметку
#
# Читает либо вручную изменяет отметку попытки открытия двери последней командой StepQ.
#
# Integer — сохранённая отметка. Обычный StepQ сбрасывает её в 0 и при включённом moveOpenDoor
# записывает результат TryOpenDoorForStep: 1 при обнаруженной попытке, 0 иначе. Ручная форма
# допускает и другие числа. Это не serial двери и не подтверждение её открытия.

SUB Main()
    # previous — сохранённое значение.
    # Ручное восстановление не выполняет никаких действий с дверью.

    VAR previous = UO.LastStepQUsedDoor()
    UO.LastStepQUsedDoor(0)
    UO.Print(STR(UO.LastStepQUsedDoor()))
    UO.LastStepQUsedDoor(previous)
END SUB
```

**Разбор параметров и выполнения:**

- previous — сохранённое значение.
- Ручное восстановление не выполняет никаких действий с дверью.

---

[ru](API-UO-LastStepQUsedDoor) · [en](API-UO-LastStepQUsedDoor-en) · [uk](API-UO-LastStepQUsedDoor-uk) · [de](API-UO-LastStepQUsedDoor-de) · [fr](API-UO-LastStepQUsedDoor-fr) · [it](API-UO-LastStepQUsedDoor-it) · [es](API-UO-LastStepQUsedDoor-es) · [zh-tw](API-UO-LastStepQUsedDoor-zh-tw) · [ja](API-UO-LastStepQUsedDoor-ja) · [ko](API-UO-LastStepQUsedDoor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
