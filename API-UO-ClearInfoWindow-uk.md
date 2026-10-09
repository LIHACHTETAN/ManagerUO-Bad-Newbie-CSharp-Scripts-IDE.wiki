# UO.ClearInfoWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Очищає рядки клієнтського текстового вікна.

## Точний синтаксис

```text
UO.ClearInfoWindow() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- TextClear очищує буфер; якщо вікно було відкрито, оновлює його пустим вмістом. Вікно не обов'язково зачиняється.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Очищає рядки клієнтського текстового вікна. У цій стадії викликаються `TextClear`. TextClear очищує буфер; якщо вікно було відкрито, оновлює його пустим вмістом. Вікно не обов'язково зачиняється.

```csharp
case "clearinfowindow": bridge.TextClear(); return InjectionValue.Unit;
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

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Очистити стан

```vb
# Очистити стан
#
# Очищає рядки клієнтського текстового вікна.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Очищає рядки клієнтського текстового вікна.

    # Очищає рядки клієнтського текстового вікна.
    UO.ClearInfoWindow()
END SUB
```

**Пояснення параметрів і виконання:**

- Очищає рядки клієнтського текстового вікна.

### Очистити після налаштування

```vb
# Очистити після налаштування
#
# Очищає рядки клієнтського текстового вікна.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Очистити раніше доданий рядок текстового вікна.

    # Очистити раніше доданий рядок текстового вікна.
    UO.FillInfoWindow('status')
    UO.ClearInfoWindow()
END SUB
```

**Пояснення параметрів і виконання:**

- Очистити раніше доданий рядок текстового вікна.

### Повторне очищення

```vb
# Повторне очищення
#
# Очищає рядки клієнтського текстового вікна.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Очистка порожнього набору допустима і не створює нового настроювання.

    # Очистка порожнього набору допустима і не створює нового настроювання.
    UO.ClearInfoWindow()
    UO.ClearInfoWindow()
END SUB
```

**Пояснення параметрів і виконання:**

- Очистка порожнього набору допустима і не створює нового настроювання.

---

[ru](API-UO-ClearInfoWindow) · [en](API-UO-ClearInfoWindow-en) · [uk](API-UO-ClearInfoWindow-uk) · [de](API-UO-ClearInfoWindow-de) · [fr](API-UO-ClearInfoWindow-fr) · [it](API-UO-ClearInfoWindow-it) · [es](API-UO-ClearInfoWindow-es) · [zh-tw](API-UO-ClearInfoWindow-zh-tw) · [ja](API-UO-ClearInfoWindow-ja) · [ko](API-UO-ClearInfoWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
