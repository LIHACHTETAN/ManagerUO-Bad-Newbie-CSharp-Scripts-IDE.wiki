# UO.FillNewWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Очищає текстове вікно, додає один рядок та показує його.

## Точний синтаксис

```text
UO.FillNewWindow(S:Any) -> Unit
```

## Параметри

- `S` — Текст рядка; значення перетворюється на String.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- Перед TextPrint виконується TextClear; раніше накопичені рядки видаляються.
- TextPrint додає рядок і показує YokoTextWindowGump; TextOpen закріплює відкритий стан. При переповненні буфера видаляються старі рядки. Це окреме текстове вікно, не серверне gump і не UO.GetInfo.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Очищає текстове вікно, додає один рядок та показує його. У цій стадії викликаються `TextClear`, `TextPrint`, `TextOpen`. Перед TextPrint виконується TextClear; раніше накопичені рядки видаляються. TextPrint додає рядок і показує YokoTextWindowGump; TextOpen закріплює відкритий стан. При переповненні буфера видаляються старі рядки. Це окреме текстове вікно, не серверне gump і не UO.GetInfo.

```csharp
case "fillnewwindow": bridge.TextClear(); bridge.TextPrint(Text(0)); bridge.TextOpen(); return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. TextClear

Метод `TextClear` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void TextClear()
        {
            _textWindow.Clear();
            if (_textWindowOpen)
                Invoke(() => YokoTextWindowGump.Show(_world, _textWindow));
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `TextClear`.

#### 3. TextPrint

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

#### 4. TextOpen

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
# Очищає текстове вікно, додає один рядок та показує його.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Текст передається до клієнтського текстового вікна.

    # Текст передається до клієнтського текстового вікна.
    UO.FillNewWindow('Status ready')
END SUB
```

**Пояснення параметрів і виконання:**

- Текст передається до клієнтського текстового вікна.

### Текст із змінної

```vb
# Текст із змінної
#
# Очищає текстове вікно, додає один рядок та показує його.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Рядок формується з локального поточного HP.

    # Рядок формується з локального поточного HP.
    VAR status = 'HP: '+STR(UO.GetHP())
    UO.FillNewWindow(status)
END SUB
```

**Пояснення параметрів і виконання:**

- Рядок формується з локального поточного HP.

### Два послідовні рядки

```vb
# Два послідовні рядки
#
# Очищає текстове вікно, додає один рядок та показує його.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Друга команда замінює вміст: залишається second.

    # Друга команда замінює вміст: залишається second.
    UO.FillNewWindow('first')
    UO.FillNewWindow('second')
END SUB
```

**Пояснення параметрів і виконання:**

- Друга команда замінює вміст: залишається second.

---

[ru](API-UO-FillNewWindow) · [en](API-UO-FillNewWindow-en) · [uk](API-UO-FillNewWindow-uk) · [de](API-UO-FillNewWindow-de) · [fr](API-UO-FillNewWindow-fr) · [it](API-UO-FillNewWindow-it) · [es](API-UO-FillNewWindow-es) · [zh-tw](API-UO-FillNewWindow-zh-tw) · [ja](API-UO-FillNewWindow-ja) · [ko](API-UO-FillNewWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
