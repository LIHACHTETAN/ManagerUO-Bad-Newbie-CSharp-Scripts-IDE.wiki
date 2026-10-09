# UO.Rename

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Запрашивает изменение имени персонажа/питомца.

## Точный синтаксис

```text
UO.Rename(mobile:Any, newName:Any) -> Unit
```

## Параметры

- `mobile` — Serial/ID объекта: Integer, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `MobID` — Serial/ID объекта: Integer, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `newName` — Текст через ToString; сохраняется как передан.
- `NewName` — Текст через ToString; сохраняется как передан.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Порядок — serial, затем новое имя. Bridge.RenameMobile вызывает GameActions.Rename(serial, name). API не проверяет CanChangeName и не меняет локальное Name сам.
- Сервер проверяет право переименования. Для питомца сначала проверьте MobileCanBeRenamed; запрос не гарантирует принятия имени.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteLegacyManualAlias

Запрашивает изменение имени персонажа/питомца.

Порядок — serial, затем новое имя. Bridge.RenameMobile вызывает GameActions.Rename(serial, name). API не проверяет CanChangeName и не меняет локальное Name сам.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. RenameMobile

Порядок — serial, затем новое имя. Bridge.RenameMobile вызывает GameActions.Rename(serial, name). API не проверяет CanChangeName и не меняет локальное Name сам.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `RenameMobile`.

Сервер проверяет право переименования. Для питомца сначала проверьте MobileCanBeRenamed; запрос не гарантирует принятия имени.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Запрашивает изменение имени персонажа/питомца.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Запрашивает изменение имени персонажа/питомца.

    # Запрашивает изменение имени персонажа/питомца.
    Dim id = UO.GetSerial("lasttarget")
    If UO.MobileCanBeRenamed(id) Then
        UO.Rename(id, "Companion")
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Запрашивает изменение имени персонажа/питомца.

### Явный вариант

```vb
# Явный вариант
#
# Запрашивает изменение имени персонажа/питомца.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Порядок — serial, затем новое имя. Bridge.RenameMobile вызывает GameActions.Rename(serial,
    # name). API не проверяет CanChangeName и не меняет локальное Name сам.

    # Порядок — serial, затем новое имя. Bridge.RenameMobile вызывает GameActions.Rename(serial, name). API не проверяет CanChangeName и не меняет локальное Name сам.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) And UO.MobileCanBeRenamed(id) Then
        UO.Rename(id, "Guardian")
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Порядок — serial, затем новое имя. Bridge.RenameMobile вызывает GameActions.Rename(serial, name). API не проверяет CanChangeName и не меняет локальное Name сам.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Запрашивает изменение имени персонажа/питомца.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Сервер проверяет право переименования. Для питомца сначала проверьте MobileCanBeRenamed;
    # запрос не гарантирует принятия имени.

    # Сервер проверяет право переименования. Для питомца сначала проверьте MobileCanBeRenamed; запрос не гарантирует принятия имени.
    RenamePet(UO.GetSerial("lasttarget"), "Companion")
End Sub

Sub RenamePet(id, name)
    # Проверка локального признака допускает отправку запроса
    If UO.MobileCanBeRenamed(id) And Len(name) > 0 Then
        UO.Rename(id, name)
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Сервер проверяет право переименования. Для питомца сначала проверьте MobileCanBeRenamed; запрос не гарантирует принятия имени.

---

[ru](API-UO-Rename) · [en](API-UO-Rename-en) · [uk](API-UO-Rename-uk) · [de](API-UO-Rename-de) · [fr](API-UO-Rename-fr) · [it](API-UO-Rename-it) · [es](API-UO-Rename-es) · [zh-tw](API-UO-Rename-zh-tw) · [ja](API-UO-Rename-ja) · [ko](API-UO-Rename-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
