# UO.RemoveNeckless

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Запрашивает снятие предмета со слоя Neck.

## Точный синтаксис

```text
UO.RemoveNeckless() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteLegacyManualAlias вызывает Unequip("Neck"). ConvertLayer выбирает числовой слой, bridge.Unequip запрашивает перенос в рюкзак.
- Результат внутреннего Unequip (1/0) у legacy-команды отбрасывается; вызывайте отдельной строкой. При отсутствии вещи/рюкзака запрос может не выполняться. Проверка ObjAtLayer после вызова читает только локальное состояние.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteLegacyManualAlias

Запрашивает снятие предмета со слоя Neck.

ExecuteLegacyManualAlias вызывает Unequip("Neck"). ConvertLayer выбирает числовой слой, bridge.Unequip запрашивает перенос в рюкзак.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. Unequip

ExecuteLegacyManualAlias вызывает Unequip("Neck"). ConvertLayer выбирает числовой слой, bridge.Unequip запрашивает перенос в рюкзак.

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
# Запрашивает снятие предмета со слоя Neck.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Запрашивает снятие предмета со слоя Neck.

    # Запрашивает снятие предмета со слоя Neck.
    UO.RemoveNeckless()
End Sub
```

**Разбор параметров и выполнения:**

- Запрашивает снятие предмета со слоя Neck.

### Явный вариант

```vb
# Явный вариант
#
# Запрашивает снятие предмета со слоя Neck.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # ExecuteLegacyManualAlias вызывает Unequip("Neck"). ConvertLayer выбирает числовой слой,
    # bridge.Unequip запрашивает перенос в рюкзак.

    # ExecuteLegacyManualAlias вызывает Unequip("Neck"). ConvertLayer выбирает числовой слой, bridge.Unequip запрашивает перенос в рюкзак.
    UO.Print(UO.ObjAtLayer("Neck"))
    UO.RemoveNeckless()
End Sub
```

**Разбор параметров и выполнения:**

- ExecuteLegacyManualAlias вызывает Unequip("Neck"). ConvertLayer выбирает числовой слой, bridge.Unequip запрашивает перенос в рюкзак.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Запрашивает снятие предмета со слоя Neck.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Результат внутреннего Unequip (1/0) у legacy-команды отбрасывается; вызывайте отдельной
    # строкой. При отсутствии вещи/рюкзака запрос может не выполняться. Проверка ObjAtLayer после
    # вызова читает только локальное состояние.

    # Результат внутреннего Unequip (1/0) у legacy-команды отбрасывается; вызывайте отдельной строкой. При отсутствии вещи/рюкзака запрос может не выполняться. Проверка ObjAtLayer после вызова читает только локальное состояние.
    UO.RemoveNeckless()
    UO.Wait(500)
    UO.Print(UO.ObjAtLayer("Neck"))
End Sub
```

**Разбор параметров и выполнения:**

- Результат внутреннего Unequip (1/0) у legacy-команды отбрасывается; вызывайте отдельной строкой. При отсутствии вещи/рюкзака запрос может не выполняться. Проверка ObjAtLayer после вызова читает только локальное состояние.

---

[ru](API-UO-RemoveNeckless) · [en](API-UO-RemoveNeckless-en) · [uk](API-UO-RemoveNeckless-uk) · [de](API-UO-RemoveNeckless-de) · [fr](API-UO-RemoveNeckless-fr) · [it](API-UO-RemoveNeckless-it) · [es](API-UO-RemoveNeckless-es) · [zh-tw](API-UO-RemoveNeckless-zh-tw) · [ja](API-UO-RemoveNeckless-ja) · [ko](API-UO-RemoveNeckless-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
