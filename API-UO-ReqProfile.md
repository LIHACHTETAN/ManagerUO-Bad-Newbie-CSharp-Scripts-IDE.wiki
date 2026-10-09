# UO.ReqProfile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Печатает известный profile-текст персонажа.

## Точный синтаксис

```text
UO.ReqProfile() -> Unit
UO.ReqProfile(mobile:Any) -> Unit
```

## Параметры

- `mobile` — Необязательный serial/алиас. Без аргумента — "lasttarget". Это не локальный профиль настроек ClassicUO.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteLegacyManualAlias вызывает GetProfile, затем SystemMessage. Bridge.GetProfile отправляет RequestProfile, затем до 3 секунд проверяет CharacterPanels.Profile.CurrentText с паузами 25 ms. Уже имеющийся текст может вернуться сразу; при timeout выводит сообщение и даёт пустую строку. Эта команда печатает текст, но не возвращает его.
- Для значения String используйте UO.GetProfile. Наличие текста не является доказательством успешного переименования или статуса персонажа.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteLegacyManualAlias

Печатает известный profile-текст персонажа.

ExecuteLegacyManualAlias вызывает GetProfile, затем SystemMessage. Bridge.GetProfile отправляет RequestProfile, затем до 3 секунд проверяет CharacterPanels.Profile.CurrentText с паузами 25 ms. Уже имеющийся текст может вернуться сразу; при timeout выводит сообщение и даёт пустую строку. Эта команда печатает текст, но не возвращает его.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. GetProfile

ExecuteLegacyManualAlias вызывает GetProfile, затем SystemMessage. Bridge.GetProfile отправляет RequestProfile, затем до 3 секунд проверяет CharacterPanels.Profile.CurrentText с паузами 25 ms. Уже имеющийся текст может вернуться сразу; при timeout выводит сообщение и даёт пустую строку. Эта команда печатает текст, но не возвращает его.

Для значения String используйте UO.GetProfile. Наличие текста не является доказательством успешного переименования или статуса персонажа.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetProfile`.

#### 3. GetProfile

Для значения String используйте UO.GetProfile. Наличие текста не является доказательством успешного переименования или статуса персонажа.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetProfile`.

Для значения String используйте UO.GetProfile. Наличие текста не является доказательством успешного переименования или статуса персонажа.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Печатает известный profile-текст персонажа.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Печатает известный profile-текст персонажа.

    # Печатает известный profile-текст персонажа.
    UO.ReqProfile()
End Sub
```

**Разбор параметров и выполнения:**

- Печатает известный profile-текст персонажа.

### Явный вариант

```vb
# Явный вариант
#
# Печатает известный profile-текст персонажа.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # ExecuteLegacyManualAlias вызывает GetProfile, затем SystemMessage. Bridge.GetProfile
    # отправляет RequestProfile, затем до 3 секунд проверяет CharacterPanels.Profile.CurrentText с
    # паузами 25 ms. Уже имеющийся текст может вернуться сразу; при timeout выводит сообщение и даёт
    # пустую строку. Эта команда печатает текст, но не возвращает его.

    # ExecuteLegacyManualAlias вызывает GetProfile, затем SystemMessage. Bridge.GetProfile отправляет RequestProfile, затем до 3 секунд проверяет CharacterPanels.Profile.CurrentText с паузами 25 ms. Уже имеющийся текст может вернуться сразу; при timeout выводит сообщение и даёт пустую строку. Эта команда печатает текст, но не возвращает его.
    UO.ReqProfile("self")
End Sub
```

**Разбор параметров и выполнения:**

- ExecuteLegacyManualAlias вызывает GetProfile, затем SystemMessage. Bridge.GetProfile отправляет RequestProfile, затем до 3 секунд проверяет CharacterPanels.Profile.CurrentText с паузами 25 ms. Уже имеющийся текст может вернуться сразу; при timeout выводит сообщение и даёт пустую строку. Эта команда печатает текст, но не возвращает его.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Печатает известный profile-текст персонажа.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Для значения String используйте UO.GetProfile. Наличие текста не является доказательством
    # успешного переименования или статуса персонажа.

    # Для значения String используйте UO.GetProfile. Наличие текста не является доказательством успешного переименования или статуса персонажа.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.ReqProfile(id)
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Для значения String используйте UO.GetProfile. Наличие текста не является доказательством успешного переименования или статуса персонажа.

---

[ru](API-UO-ReqProfile) · [en](API-UO-ReqProfile-en) · [uk](API-UO-ReqProfile-uk) · [de](API-UO-ReqProfile-de) · [fr](API-UO-ReqProfile-fr) · [it](API-UO-ReqProfile-it) · [es](API-UO-ReqProfile-es) · [zh-tw](API-UO-ReqProfile-zh-tw) · [ja](API-UO-ReqProfile-ja) · [ko](API-UO-ReqProfile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
