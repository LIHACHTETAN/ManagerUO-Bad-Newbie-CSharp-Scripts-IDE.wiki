# UO.SetMulPath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Сохраняет строку пути mulPath в runtime.

## Точный синтаксис

```text
UO.SetMulPath(pathValue:Any) -> Unit
```

## Параметры

- `pathValue` — Текст через ToString; сохраняется как передан.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Присваивает mulPath = ToString или пустая строка. Файл не открывается, данные карты не перезагружаются и доступность пути не проверяется этой функцией.
- Это compatibility-хранилище текущего runtime. В проекте нет потребителей private mulPath/showZ; изменение не перезагружает assets и не меняет отображение высоты.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. SetMulPath

Сохраняет строку пути mulPath в runtime.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SetMulPath`.

Это compatibility-хранилище текущего runtime. В проекте нет потребителей private mulPath/showZ; изменение не перезагружает assets и не меняет отображение высоты.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Сохраняет строку пути mulPath в runtime.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Сохраняет строку пути mulPath в runtime.

    # Сохраняет строку пути mulPath в runtime.
    UO.SetMulPath("C:\Ultima Online")
End Sub
```

**Разбор параметров и выполнения:**

- Сохраняет строку пути mulPath в runtime.

### Явный вариант

```vb
# Явный вариант
#
# Сохраняет строку пути mulPath в runtime.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Присваивает mulPath = ToString или пустая строка. Файл не открывается, данные карты не
    # перезагружаются и доступность пути не проверяется этой функцией.

    # Присваивает mulPath = ToString или пустая строка. Файл не открывается, данные карты не перезагружаются и доступность пути не проверяется этой функцией.
    UO.SetMulPath("")
End Sub
```

**Разбор параметров и выполнения:**

- Присваивает mulPath = ToString или пустая строка. Файл не открывается, данные карты не перезагружаются и доступность пути не проверяется этой функцией.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Сохраняет строку пути mulPath в runtime.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Это compatibility-хранилище текущего runtime. В проекте нет потребителей private
    # mulPath/showZ; изменение не перезагружает assets и не меняет отображение высоты.

    # Это compatibility-хранилище текущего runtime. В проекте нет потребителей private mulPath/showZ; изменение не перезагружает assets и не меняет отображение высоты.
    ApplyValue("C:\Ultima Online")
End Sub

Sub ApplyValue(value)
    # value передаётся без скрытого поиска объекта
    UO.SetMulPath(value)
End Sub
```

**Разбор параметров и выполнения:**

- Это compatibility-хранилище текущего runtime. В проекте нет потребителей private mulPath/showZ; изменение не перезагружает assets и не меняет отображение высоты.

---

[ru](API-UO-SetMulPath) · [en](API-UO-SetMulPath-en) · [uk](API-UO-SetMulPath-uk) · [de](API-UO-SetMulPath-de) · [fr](API-UO-SetMulPath-fr) · [it](API-UO-SetMulPath-it) · [es](API-UO-SetMulPath-es) · [zh-tw](API-UO-SetMulPath-zh-tw) · [ja](API-UO-SetMulPath-ja) · [ko](API-UO-SetMulPath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
