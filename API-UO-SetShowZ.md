# UO.SetShowZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Меняет локальный флаг showZ runtime.

## Точный синтаксис

```text
UO.SetShowZ(stateValue:Any) -> Unit
```

## Параметры

- `stateValue` — 0 выключает; любое ненулевое целое включает.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Присваивает showZ значение 0 либо 1 после NumberConversions.ToInt. Эта функция сама не изменяет координаты и не отправляет пакет.
- Это compatibility-хранилище текущего runtime. В проекте нет потребителей private mulPath/showZ; изменение не перезагружает assets и не меняет отображение высоты.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. SetShowZ

Меняет локальный флаг showZ runtime.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SetShowZ`.

Это compatibility-хранилище текущего runtime. В проекте нет потребителей private mulPath/showZ; изменение не перезагружает assets и не меняет отображение высоты.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Меняет локальный флаг showZ runtime.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Меняет локальный флаг showZ runtime.

    # Меняет локальный флаг showZ runtime.
    UO.SetShowZ(1)
End Sub
```

**Разбор параметров и выполнения:**

- Меняет локальный флаг showZ runtime.

### Явный вариант

```vb
# Явный вариант
#
# Меняет локальный флаг showZ runtime.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Присваивает showZ значение 0 либо 1 после NumberConversions.ToInt. Эта функция сама не
    # изменяет координаты и не отправляет пакет.

    # Присваивает showZ значение 0 либо 1 после NumberConversions.ToInt. Эта функция сама не изменяет координаты и не отправляет пакет.
    UO.SetShowZ(0)
End Sub
```

**Разбор параметров и выполнения:**

- Присваивает showZ значение 0 либо 1 после NumberConversions.ToInt. Эта функция сама не изменяет координаты и не отправляет пакет.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Меняет локальный флаг showZ runtime.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Это compatibility-хранилище текущего runtime. В проекте нет потребителей private
    # mulPath/showZ; изменение не перезагружает assets и не меняет отображение высоты.

    # Это compatibility-хранилище текущего runtime. В проекте нет потребителей private mulPath/showZ; изменение не перезагружает assets и не меняет отображение высоты.
    ApplyValue(1)
End Sub

Sub ApplyValue(value)
    # value передаётся без скрытого поиска объекта
    UO.SetShowZ(value)
End Sub
```

**Разбор параметров и выполнения:**

- Это compatibility-хранилище текущего runtime. В проекте нет потребителей private mulPath/showZ; изменение не перезагружает assets и не меняет отображение высоты.

---

[ru](API-UO-SetShowZ) · [en](API-UO-SetShowZ-en) · [uk](API-UO-SetShowZ-uk) · [de](API-UO-SetShowZ-de) · [fr](API-UO-SetShowZ-fr) · [it](API-UO-SetShowZ-it) · [es](API-UO-SetShowZ-es) · [zh-tw](API-UO-SetShowZ-zh-tw) · [ja](API-UO-SetShowZ-ja) · [ko](API-UO-SetShowZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
