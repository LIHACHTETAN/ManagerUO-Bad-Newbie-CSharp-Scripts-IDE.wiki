# UO.SetEasyUO

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Записывает строковое значение в Windows registry EasyUO.

## Точный синтаксис

```text
UO.SetEasyUO(number:Any, value:Any) -> Unit
```

## Параметры

- `number` — Integer номер значения, форматируется decimal без *-префикса.
- `value` — Текст через ToString; сохраняется как передан.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- На Windows открывает/создаёт HKCU\Software\EasyUO с правом записи, SetValue(decimalNumber,value,RegistryValueKind.String). На других ОС выводит сообщение и не записывает.
- Это внешняя постоянная запись в registry текущего пользователя, не scoped global runtime и не игровой serial. Ошибки доступа к registry не скрываются этой функцией.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. SetEasyUO

Записывает строковое значение в Windows registry EasyUO.

На Windows открывает/создаёт HKCU\Software\EasyUO с правом записи, SetValue(decimalNumber,value,RegistryValueKind.String). На других ОС выводит сообщение и не записывает.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SetEasyUO`.

#### 2. SetEasyUO

На Windows открывает/создаёт HKCU\Software\EasyUO с правом записи, SetValue(decimalNumber,value,RegistryValueKind.String). На других ОС выводит сообщение и не записывает.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SetEasyUO`.

Это внешняя постоянная запись в registry текущего пользователя, не scoped global runtime и не игровой serial. Ошибки доступа к registry не скрываются этой функцией.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Записывает строковое значение в Windows registry EasyUO.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Записывает строковое значение в Windows registry EasyUO.

    # Записывает строковое значение в Windows registry EasyUO.
    UO.SetEasyUO(9001, "manual-example")
End Sub
```

**Разбор параметров и выполнения:**

- Записывает строковое значение в Windows registry EasyUO.

### Явный вариант

```vb
# Явный вариант
#
# Записывает строковое значение в Windows registry EasyUO.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # На Windows открывает/создаёт HKCU\Software\EasyUO с правом записи,
    # SetValue(decimalNumber,value,RegistryValueKind.String). На других ОС выводит сообщение и не
    # записывает.

    # На Windows открывает/создаёт HKCU\Software\EasyUO с правом записи, SetValue(decimalNumber,value,RegistryValueKind.String). На других ОС выводит сообщение и не записывает.
    UO.SetEasyUO(9001, "")
End Sub
```

**Разбор параметров и выполнения:**

- На Windows открывает/создаёт HKCU\Software\EasyUO с правом записи, SetValue(decimalNumber,value,RegistryValueKind.String). На других ОС выводит сообщение и не записывает.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Записывает строковое значение в Windows registry EasyUO.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Это внешняя постоянная запись в registry текущего пользователя, не scoped global runtime и не
    # игровой serial. Ошибки доступа к registry не скрываются этой функцией.

    # Это внешняя постоянная запись в registry текущего пользователя, не scoped global runtime и не игровой serial. Ошибки доступа к registry не скрываются этой функцией.
    UO.SetEasyUO(9001, "manual-example")
    UO.Print(UO.GetEasyUO(9001))
End Sub
```

**Разбор параметров и выполнения:**

- Это внешняя постоянная запись в registry текущего пользователя, не scoped global runtime и не игровой serial. Ошибки доступа к registry не скрываются этой функцией.

---

[ru](API-UO-SetEasyUO) · [en](API-UO-SetEasyUO-en) · [uk](API-UO-SetEasyUO-uk) · [de](API-UO-SetEasyUO-de) · [fr](API-UO-SetEasyUO-fr) · [it](API-UO-SetEasyUO-it) · [es](API-UO-SetEasyUO-es) · [zh-tw](API-UO-SetEasyUO-zh-tw) · [ja](API-UO-SetEasyUO-ja) · [ko](API-UO-SetEasyUO-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
