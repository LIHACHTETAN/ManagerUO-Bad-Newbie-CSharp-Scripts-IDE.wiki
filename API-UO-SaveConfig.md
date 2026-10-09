# UO.SaveConfig

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Сохраняет текущий профиль ClassicUO.

## Точный синтаксис

```text
UO.SaveConfig() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- SaveConfig вызывает ProfileManager.SaveCurrentProfile через Invoke. Команда записывает настройки локального профиля; путь берётся у ProfileManager.
- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. SaveConfig

Сохраняет текущий профиль ClassicUO.

SaveConfig вызывает ProfileManager.SaveCurrentProfile через Invoke. Команда записывает настройки локального профиля; путь берётся у ProfileManager.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SaveConfig`.

#### 2. SaveConfig

SaveConfig вызывает ProfileManager.SaveCurrentProfile через Invoke. Команда записывает настройки локального профиля; путь берётся у ProfileManager.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SaveConfig`.

Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Сохраняет текущий профиль ClassicUO.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Сохраняет текущий профиль ClassicUO.

    # Сохраняет текущий профиль ClassicUO.
    UO.SaveConfig()
End Sub
```

**Разбор параметров и выполнения:**

- Сохраняет текущий профиль ClassicUO.

### Явный вариант

```vb
# Явный вариант
#
# Сохраняет текущий профиль ClassicUO.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # SaveConfig вызывает ProfileManager.SaveCurrentProfile через Invoke. Команда записывает
    # настройки локального профиля; путь берётся у ProfileManager.

    # SaveConfig вызывает ProfileManager.SaveCurrentProfile через Invoke. Команда записывает настройки локального профиля; путь берётся у ProfileManager.
    UO.Print(UO.ProfileName())
    UO.SaveConfig()
End Sub
```

**Разбор параметров и выполнения:**

- SaveConfig вызывает ProfileManager.SaveCurrentProfile через Invoke. Команда записывает настройки локального профиля; путь берётся у ProfileManager.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Сохраняет текущий профиль ClassicUO.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой
    # команды нет.

    # Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.
    UO.SaveConfig()
    UO.Print(UO.ShardPath())
End Sub
```

**Разбор параметров и выполнения:**

- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

---

[ru](API-UO-SaveConfig) · [en](API-UO-SaveConfig-en) · [uk](API-UO-SaveConfig-uk) · [de](API-UO-SaveConfig-de) · [fr](API-UO-SaveConfig-fr) · [it](API-UO-SaveConfig-it) · [es](API-UO-SaveConfig-es) · [zh-tw](API-UO-SaveConfig-zh-tw) · [ja](API-UO-SaveConfig-ja) · [ko](API-UO-SaveConfig-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
