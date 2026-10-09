# UO.FillInfoWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Добавляет одну строку в текстовое окно и показывает его.

## Точный синтаксис

```text
UO.FillInfoWindow(S:Any) -> Unit
```

## Параметры

- `S` — Текст строки; значение преобразуется в String.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- Ранее накопленные строки сохраняются до ограничения MaxTextWindowLines.
- TextPrint добавляет строку и сам показывает YokoTextWindowGump; TextOpen закрепляет открытое состояние. При переполнении буфера удаляются старейшие строки. Это отдельное текстовое окно, не серверный gump и не UO.GetInfo.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Добавляет одну строку в текстовое окно и показывает его. В этой стадии вызываются `TextPrint`, `TextOpen`. Ранее накопленные строки сохраняются до ограничения MaxTextWindowLines. TextPrint добавляет строку и сам показывает YokoTextWindowGump; TextOpen закрепляет открытое состояние. При переполнении буфера удаляются старейшие строки. Это отдельное текстовое окно, не серверный gump и не UO.GetInfo.

```csharp
case "fillinfowindow":
                    bridge.TextPrint(Text(0));
                    bridge.TextOpen();
                    return InjectionValue.Unit;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. TextPrint

Метод `TextPrint` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void TextPrint(string text)
        {
            if (_textWindow.Count >= MaxTextWindowLines)
                _textWindow.RemoveRange(0,
                    _textWindow.Count - MaxTextWindowLines + 1);
            _textWindow.Add(text ?? string.Empty);
            _textWindowOpen = true;
            Invoke(() =>
            {
                YokoTextWindowGump.Show(_world, _textWindow);
                ReportStatus($"UO.TextPrint: {_textWindow.Count} line(s) visible");
            });
        }
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `TextPrint`.

#### 3. TextOpen

Метод `TextOpen` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void TextOpen()
        {
            _textWindowOpen = true;
            Invoke(() =>
            {
                YokoTextWindowGump.Show(_world, _textWindow);
                ReportStatus("UO.TextOpen: text window is visible");
            });
        }
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `TextOpen`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Показать строку

```vb
# Показать строку
#
# Добавляет одну строку в текстовое окно и показывает его.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Текст передаётся в клиентское текстовое окно.

    # Текст передаётся в клиентское текстовое окно.
    UO.FillInfoWindow('Status ready')
END SUB
```

**Разбор параметров и выполнения:**

- Текст передаётся в клиентское текстовое окно.

### Текст из переменной

```vb
# Текст из переменной
#
# Добавляет одну строку в текстовое окно и показывает его.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Строка формируется из локального текущего HP.

    # Строка формируется из локального текущего HP.
    VAR status = 'HP: '+STR(UO.GetHP())
    UO.FillInfoWindow(status)
END SUB
```

**Разбор параметров и выполнения:**

- Строка формируется из локального текущего HP.

### Две последовательные строки

```vb
# Две последовательные строки
#
# Добавляет одну строку в текстовое окно и показывает его.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Вторая команда добавляет second после first.

    # Вторая команда добавляет second после first.
    UO.FillInfoWindow('first')
    UO.FillInfoWindow('second')
END SUB
```

**Разбор параметров и выполнения:**

- Вторая команда добавляет second после first.

---

[ru](API-UO-FillInfoWindow) · [en](API-UO-FillInfoWindow-en) · [uk](API-UO-FillInfoWindow-uk) · [de](API-UO-FillInfoWindow-de) · [fr](API-UO-FillInfoWindow-fr) · [it](API-UO-FillInfoWindow-it) · [es](API-UO-FillInfoWindow-es) · [zh-tw](API-UO-FillInfoWindow-zh-tw) · [ja](API-UO-FillInfoWindow-ja) · [ko](API-UO-FillInfoWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
