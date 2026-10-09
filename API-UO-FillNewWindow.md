# UO.FillNewWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Очищает текстовое окно, добавляет одну строку и показывает его.

## Точный синтаксис

```text
UO.FillNewWindow(S:Any) -> Unit
```

## Параметры

- `S` — Текст строки; значение преобразуется в String.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- Перед TextPrint выполняется TextClear; ранее накопленные строки удаляются.
- TextPrint добавляет строку и сам показывает YokoTextWindowGump; TextOpen закрепляет открытое состояние. При переполнении буфера удаляются старейшие строки. Это отдельное текстовое окно, не серверный gump и не UO.GetInfo.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Очищает текстовое окно, добавляет одну строку и показывает его. В этой стадии вызываются `TextClear`, `TextPrint`, `TextOpen`. Перед TextPrint выполняется TextClear; ранее накопленные строки удаляются. TextPrint добавляет строку и сам показывает YokoTextWindowGump; TextOpen закрепляет открытое состояние. При переполнении буфера удаляются старейшие строки. Это отдельное текстовое окно, не серверный gump и не UO.GetInfo.

```csharp
case "fillnewwindow": bridge.TextClear(); bridge.TextPrint(Text(0)); bridge.TextOpen(); return InjectionValue.Unit;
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

#### 3. TextPrint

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

#### 4. TextOpen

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
# Очищает текстовое окно, добавляет одну строку и показывает его.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Текст передаётся в клиентское текстовое окно.

    # Текст передаётся в клиентское текстовое окно.
    UO.FillNewWindow('Status ready')
END SUB
```

**Разбор параметров и выполнения:**

- Текст передаётся в клиентское текстовое окно.

### Текст из переменной

```vb
# Текст из переменной
#
# Очищает текстовое окно, добавляет одну строку и показывает его.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Строка формируется из локального текущего HP.

    # Строка формируется из локального текущего HP.
    VAR status = 'HP: '+STR(UO.GetHP())
    UO.FillNewWindow(status)
END SUB
```

**Разбор параметров и выполнения:**

- Строка формируется из локального текущего HP.

### Две последовательные строки

```vb
# Две последовательные строки
#
# Очищает текстовое окно, добавляет одну строку и показывает его.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Вторая команда заменяет содержимое: остаётся second.

    # Вторая команда заменяет содержимое: остаётся second.
    UO.FillNewWindow('first')
    UO.FillNewWindow('second')
END SUB
```

**Разбор параметров и выполнения:**

- Вторая команда заменяет содержимое: остаётся second.

---

[ru](API-UO-FillNewWindow) · [en](API-UO-FillNewWindow-en) · [uk](API-UO-FillNewWindow-uk) · [de](API-UO-FillNewWindow-de) · [fr](API-UO-FillNewWindow-fr) · [it](API-UO-FillNewWindow-it) · [es](API-UO-FillNewWindow-es) · [zh-tw](API-UO-FillNewWindow-zh-tw) · [ja](API-UO-FillNewWindow-ja) · [ko](API-UO-FillNewWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
