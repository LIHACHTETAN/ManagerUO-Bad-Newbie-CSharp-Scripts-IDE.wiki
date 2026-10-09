# UO.RemoveEarrings

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Запрашивает снятие предмета со слоя Ear.

## Точный синтаксис

```text
UO.RemoveEarrings() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteLegacyManualAlias вызывает Unequip("Ear"). ConvertLayer выбирает числовой слой, bridge.Unequip запрашивает перенос в рюкзак.
- Результат внутреннего Unequip (1/0) у legacy-команды отбрасывается; вызывайте отдельной строкой. При отсутствии вещи/рюкзака запрос может не выполняться. Проверка ObjAtLayer после вызова читает только локальное состояние.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteLegacyManualAlias

Запрашивает снятие предмета со слоя Ear.

ExecuteLegacyManualAlias вызывает Unequip("Ear"). ConvertLayer выбирает числовой слой, bridge.Unequip запрашивает перенос в рюкзак.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. Unequip

ExecuteLegacyManualAlias вызывает Unequip("Ear"). ConvertLayer выбирает числовой слой, bridge.Unequip запрашивает перенос в рюкзак.

Результат внутреннего Unequip (1/0) у legacy-команды отбрасывается; вызывайте отдельной строкой. При отсутствии вещи/рюкзака запрос может не выполняться. Проверка ObjAtLayer после вызова читает только локальное состояние.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Unequip`.

#### 3. Unequip

Результат внутреннего Unequip (1/0) у legacy-команды отбрасывается; вызывайте отдельной строкой. При отсутствии вещи/рюкзака запрос может не выполняться. Проверка ObjAtLayer после вызова читает только локальное состояние.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Unequip`.

Результат внутреннего Unequip (1/0) у legacy-команды отбрасывается; вызывайте отдельной строкой. При отсутствии вещи/рюкзака запрос может не выполняться. Проверка ObjAtLayer после вызова читает только локальное состояние.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Запрашивает снятие предмета со слоя Ear.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Запрашивает снятие предмета со слоя Ear.

    # Запрашивает снятие предмета со слоя Ear.
    UO.RemoveEarrings()
End Sub
```

**Разбор параметров и выполнения:**

- Запрашивает снятие предмета со слоя Ear.

### Явный вариант

```vb
# Явный вариант
#
# Запрашивает снятие предмета со слоя Ear.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # ExecuteLegacyManualAlias вызывает Unequip("Ear"). ConvertLayer выбирает числовой слой,
    # bridge.Unequip запрашивает перенос в рюкзак.

    # ExecuteLegacyManualAlias вызывает Unequip("Ear"). ConvertLayer выбирает числовой слой, bridge.Unequip запрашивает перенос в рюкзак.
    UO.Print(UO.ObjAtLayer("Ear"))
    UO.RemoveEarrings()
End Sub
```

**Разбор параметров и выполнения:**

- ExecuteLegacyManualAlias вызывает Unequip("Ear"). ConvertLayer выбирает числовой слой, bridge.Unequip запрашивает перенос в рюкзак.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Запрашивает снятие предмета со слоя Ear.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Результат внутреннего Unequip (1/0) у legacy-команды отбрасывается; вызывайте отдельной
    # строкой. При отсутствии вещи/рюкзака запрос может не выполняться. Проверка ObjAtLayer после
    # вызова читает только локальное состояние.

    # Результат внутреннего Unequip (1/0) у legacy-команды отбрасывается; вызывайте отдельной строкой. При отсутствии вещи/рюкзака запрос может не выполняться. Проверка ObjAtLayer после вызова читает только локальное состояние.
    UO.RemoveEarrings()
    UO.Wait(500)
    UO.Print(UO.ObjAtLayer("Ear"))
End Sub
```

**Разбор параметров и выполнения:**

- Результат внутреннего Unequip (1/0) у legacy-команды отбрасывается; вызывайте отдельной строкой. При отсутствии вещи/рюкзака запрос может не выполняться. Проверка ObjAtLayer после вызова читает только локальное состояние.

---

[ru](API-UO-RemoveEarrings) · [en](API-UO-RemoveEarrings-en) · [uk](API-UO-RemoveEarrings-uk) · [de](API-UO-RemoveEarrings-de) · [fr](API-UO-RemoveEarrings-fr) · [it](API-UO-RemoveEarrings-it) · [es](API-UO-RemoveEarrings-es) · [zh-tw](API-UO-RemoveEarrings-zh-tw) · [ja](API-UO-RemoveEarrings-ja) · [ko](API-UO-RemoveEarrings-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
