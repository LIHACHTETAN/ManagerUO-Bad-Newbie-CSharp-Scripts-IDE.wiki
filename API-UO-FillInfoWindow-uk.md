# UO.FillInfoWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Додає один рядок у текстове вікно та показує його.

## Точний синтаксис

```text
UO.FillInfoWindow(S:Any) -> Unit
```

## Параметри

- `S` — Текст рядка; значення перетворюється на String.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- Раніше накопичені рядки зберігаються до обмеження MaxTextWindowLines.
- TextPrint додає рядок і показує YokoTextWindowGump; TextOpen закріплює відкритий стан. При переповненні буфера видаляються старі рядки. Це окреме текстове вікно, не серверне gump і не UO.GetInfo.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Додає один рядок у текстове вікно та показує його. У цій стадії викликаються `TextPrint`, `TextOpen`. Раніше накопичені рядки зберігаються до обмеження MaxTextWindowLines. TextPrint додає рядок і показує YokoTextWindowGump; TextOpen закріплює відкритий стан. При переповненні буфера видаляються старі рядки. Це окреме текстове вікно, не серверне gump і не UO.GetInfo.

```csharp
case "fillinfowindow":
                    bridge.TextPrint(Text(0));
                    bridge.TextOpen();
                    return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. TextPrint

Метод `TextPrint` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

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

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `TextPrint`.

#### 3. TextOpen

Метод `TextOpen` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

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

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `TextOpen`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Показати рядок

```vb
# Показати рядок
#
# Додає один рядок у текстове вікно та показує його.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Текст передається до клієнтського текстового вікна.

    # Текст передається до клієнтського текстового вікна.
    UO.FillInfoWindow('Status ready')
END SUB
```

**Пояснення параметрів і виконання:**

- Текст передається до клієнтського текстового вікна.

### Текст із змінної

```vb
# Текст із змінної
#
# Додає один рядок у текстове вікно та показує його.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Рядок формується з локального поточного HP.

    # Рядок формується з локального поточного HP.
    VAR status = 'HP: '+STR(UO.GetHP())
    UO.FillInfoWindow(status)
END SUB
```

**Пояснення параметрів і виконання:**

- Рядок формується з локального поточного HP.

### Два послідовні рядки

```vb
# Два послідовні рядки
#
# Додає один рядок у текстове вікно та показує його.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Друга команда додає second після first.

    # Друга команда додає second після first.
    UO.FillInfoWindow('first')
    UO.FillInfoWindow('second')
END SUB
```

**Пояснення параметрів і виконання:**

- Друга команда додає second після first.

---

[ru](API-UO-FillInfoWindow) · [en](API-UO-FillInfoWindow-en) · [uk](API-UO-FillInfoWindow-uk) · [de](API-UO-FillInfoWindow-de) · [fr](API-UO-FillInfoWindow-fr) · [it](API-UO-FillInfoWindow-it) · [es](API-UO-FillInfoWindow-es) · [zh-tw](API-UO-FillInfoWindow-zh-tw) · [ja](API-UO-FillInfoWindow-ja) · [ko](API-UO-FillInfoWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
