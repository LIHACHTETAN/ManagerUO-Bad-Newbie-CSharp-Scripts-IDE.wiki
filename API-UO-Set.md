# UO.Set

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Меняет одну из трёх legacy-настроек.

## Точный синтаксис

```text
UO.Set(name:String, value:Integer) -> Unit
UO.Set(name:String, valueStr:String) -> Unit
```

## Параметры

- `name` — Строка без учёта регистра: "finddistance", "grabdelay" либо "equipfordress". Неизвестное имя молча игнорируется.
- `value` — Integer либо decimal/0x-текст. Для строковой формы TryStr2Int; неверный текст превращается в 0, не ошибку.
- `valueStr` — Integer либо decimal/0x-текст. Для строковой формы TryStr2Int; неверный текст превращается в 0, не ошибку.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- finddistance вызывает bridge.SetFindDistance, grabdelay — bridge.SetGrabDelay, equipfordress присваивает state.UseEquipForDress. Это три отдельных настройки; универсального setter произвольных свойств нет.
- Строковое значение сначала преобразуется TryStr2Int с fallback=0. Поэтому опечатка может записать 0 в распознанную настройку. Сам Set не ищет предметы и не переодевает.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. Set

Меняет одну из трёх legacy-настроек.

finddistance вызывает bridge.SetFindDistance, grabdelay — bridge.SetGrabDelay, equipfordress присваивает state.UseEquipForDress. Это три отдельных настройки; универсального setter произвольных свойств нет.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Set`.

#### 2. SetFindDistance

finddistance вызывает bridge.SetFindDistance, grabdelay — bridge.SetGrabDelay, equipfordress присваивает state.UseEquipForDress. Это три отдельных настройки; универсального setter произвольных свойств нет.

Строковое значение сначала преобразуется TryStr2Int с fallback=0. Поэтому опечатка может записать 0 в распознанную настройку. Сам Set не ищет предметы и не переодевает.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SetFindDistance`.

#### 3. SetGrabDelay

Строковое значение сначала преобразуется TryStr2Int с fallback=0. Поэтому опечатка может записать 0 в распознанную настройку. Сам Set не ищет предметы и не переодевает.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SetGrabDelay`.

Строковое значение сначала преобразуется TryStr2Int с fallback=0. Поэтому опечатка может записать 0 в распознанную настройку. Сам Set не ищет предметы и не переодевает.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Меняет одну из трёх legacy-настроек.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Меняет одну из трёх legacy-настроек.

    # Меняет одну из трёх legacy-настроек.
    UO.Set("finddistance", 10)
End Sub
```

**Разбор параметров и выполнения:**

- Меняет одну из трёх legacy-настроек.

### Явный вариант

```vb
# Явный вариант
#
# Меняет одну из трёх legacy-настроек.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # finddistance вызывает bridge.SetFindDistance, grabdelay — bridge.SetGrabDelay, equipfordress
    # присваивает state.UseEquipForDress. Это три отдельных настройки; универсального setter
    # произвольных свойств нет.

    # finddistance вызывает bridge.SetFindDistance, grabdelay — bridge.SetGrabDelay, equipfordress присваивает state.UseEquipForDress. Это три отдельных настройки; универсального setter произвольных свойств нет.
    UO.Set("grabdelay", "250")
End Sub
```

**Разбор параметров и выполнения:**

- finddistance вызывает bridge.SetFindDistance, grabdelay — bridge.SetGrabDelay, equipfordress присваивает state.UseEquipForDress. Это три отдельных настройки; универсального setter произвольных свойств нет.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Меняет одну из трёх legacy-настроек.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Строковое значение сначала преобразуется TryStr2Int с fallback=0. Поэтому опечатка может
    # записать 0 в распознанную настройку. Сам Set не ищет предметы и не переодевает.

    # Строковое значение сначала преобразуется TryStr2Int с fallback=0. Поэтому опечатка может записать 0 в распознанную настройку. Сам Set не ищет предметы и не переодевает.
    UO.Set("equipfordress", 1)
    UO.Print(UO.FindDistance())
End Sub
```

**Разбор параметров и выполнения:**

- Строковое значение сначала преобразуется TryStr2Int с fallback=0. Поэтому опечатка может записать 0 в распознанную настройку. Сам Set не ищет предметы и не переодевает.

---

[ru](API-UO-Set) · [en](API-UO-Set-en) · [uk](API-UO-Set-uk) · [de](API-UO-Set-de) · [fr](API-UO-Set-fr) · [it](API-UO-Set-it) · [es](API-UO-Set-es) · [zh-tw](API-UO-Set-zh-tw) · [ja](API-UO-Set-ja) · [ko](API-UO-Set-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
