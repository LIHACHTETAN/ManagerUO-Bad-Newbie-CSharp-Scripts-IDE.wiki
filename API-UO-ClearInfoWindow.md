# UO.ClearInfoWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Очищает строки клиентского текстового окна.

## Точный синтаксис

```text
UO.ClearInfoWindow() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- TextClear очищает буфер; если окно было открыто, обновляет его пустым содержимым. Окно не обязательно закрывается.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Очищает строки клиентского текстового окна. В этой стадии вызываются `TextClear`. TextClear очищает буфер; если окно было открыто, обновляет его пустым содержимым. Окно не обязательно закрывается.

```csharp
case "clearinfowindow": bridge.TextClear(); return InjectionValue.Unit;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. TextClear

Метод `TextClear` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void TextClear()
        {
            _textWindow.Clear();
            if (_textWindowOpen)
                Invoke(() => YokoTextWindowGump.Show(_world, _textWindow));
        }
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `TextClear`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Очистить состояние

```vb
# Очистить состояние
#
# Очищает строки клиентского текстового окна.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Очищает строки клиентского текстового окна.

    # Очищает строки клиентского текстового окна.
    UO.ClearInfoWindow()
END SUB
```

**Разбор параметров и выполнения:**

- Очищает строки клиентского текстового окна.

### Очистить после настройки

```vb
# Очистить после настройки
#
# Очищает строки клиентского текстового окна.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Очистить ранее добавленную строку текстового окна.

    # Очистить ранее добавленную строку текстового окна.
    UO.FillInfoWindow('status')
    UO.ClearInfoWindow()
END SUB
```

**Разбор параметров и выполнения:**

- Очистить ранее добавленную строку текстового окна.

### Повторная очистка

```vb
# Повторная очистка
#
# Очищает строки клиентского текстового окна.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Очистка пустого набора допустима и не создаёт новую настройку.

    # Очистка пустого набора допустима и не создаёт новую настройку.
    UO.ClearInfoWindow()
    UO.ClearInfoWindow()
END SUB
```

**Разбор параметров и выполнения:**

- Очистка пустого набора допустима и не создаёт новую настройку.

---

[ru](API-UO-ClearInfoWindow) · [en](API-UO-ClearInfoWindow-en) · [uk](API-UO-ClearInfoWindow-uk) · [de](API-UO-ClearInfoWindow-de) · [fr](API-UO-ClearInfoWindow-fr) · [it](API-UO-ClearInfoWindow-it) · [es](API-UO-ClearInfoWindow-es) · [zh-tw](API-UO-ClearInfoWindow-zh-tw) · [ja](API-UO-ClearInfoWindow-ja) · [ko](API-UO-ClearInfoWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
