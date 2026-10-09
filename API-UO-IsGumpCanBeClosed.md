# UO.IsGumpCanBeClosed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Проверяет, разрешено ли локальное закрытие серверного гампа правой кнопкой.

## Точный синтаксис

```text
UO.IsGumpCanBeClosed(GumpIndex:Any) -> Integer
```

## Параметры

- `GumpIndex` — Обязательный Integer — индекс активного серверного гампа, от 0 до GetGumpsCount()-1. Это не GumpID/serial. Отрицательное число и индекс вне списка недействительны. Открытие, закрытие и изменение порядка окон могут изменить индекс; перед действием проверяйте GetGumpID/GetGumpSerial.

## Возвращает

Integer — 1, если окно существует и CanCloseWithRightClick включён; иначе 0. Это не результат закрытия и не наличие кнопки Cancel.

## Поведение

- Работает с активными серверными гампами. Рюкзак, карта, настройки и другие локальные окна не входят в этот список. Один вызов читает данные в игровом потоке; разные вызовы могут увидеть разные состояния списка.
- NoClose запрещает CloseSimpleGump; возможность отправить серверу ButtonID — отдельное действие.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Проверяет, разрешено ли локальное закрытие серверного гампа правой кнопкой.

Зарегистрированные формы:
```text
UO.IsGumpCanBeClosed(GumpIndex:Any) -> Integer
```

Работает с активными серверными гампами. Рюкзак, карта, настройки и другие локальные окна не входят в этот список. Один вызов читает данные в игровом потоке; разные вызовы могут увидеть разные состояния списка.

Проверенный фрагмент C#:
```csharp
case "isgumpcanbeclosed": return new InjectionValue(bridge.IsGumpCanBeClosed(Arg(0)));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. IsGumpCanBeClosed

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

NoClose запрещает CloseSimpleGump; возможность отправить серверу ButtonID — отдельное действие.

Проверенный фрагмент C#:
```csharp
public int IsGumpCanBeClosed(int index) => Invoke(() => ServerGumpsUnsafe().ElementAtOrDefault(index)?.CanCloseWithRightClick == true ? 1 : 0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `IsGumpCanBeClosed`.

Integer — 1, если окно существует и CanCloseWithRightClick включён; иначе 0. Это не результат закрытия и не наличие кнопки Cancel.


## Примеры

### Условное закрытие

```vb
# Условное закрытие
#
# Проверяет, разрешено ли локальное закрытие серверного гампа правой кнопкой.
#
# Integer — 1, если окно существует и CanCloseWithRightClick включён; иначе 0. Это не результат
# закрытия и не наличие кнопки Cancel.

SUB Main()
    # 0 — индекс окна. Проверка и закрытие — разные вызовы; индекс может измениться между ними.

    IF UO.IsGumpCanBeClosed(0) THEN
        UO.CloseSimpleGump(0)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- 0 — индекс окна. Проверка и закрытие — разные вызовы; индекс может измениться между ними.

### Показать запрет закрытия

```vb
# Показать запрет закрытия
#
# Проверяет, разрешено ли локальное закрытие серверного гампа правой кнопкой.
#
# Integer — 1, если окно существует и CanCloseWithRightClick включён; иначе 0. Это не результат
# закрытия и не наличие кнопки Cancel.

SUB Main()
    # closable=0 у существующего окна означает запрет закрытия, а не отсутствие окна.

    IF UO.GetGumpsCount() > 0 THEN
        VAR closable = UO.IsGumpCanBeClosed(0)
        UO.Print(STR(closable))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- closable=0 у существующего окна означает запрет закрытия, а не отсутствие окна.

### Недействительный индекс

```vb
# Недействительный индекс
#
# Проверяет, разрешено ли локальное закрытие серверного гампа правой кнопкой.
#
# Integer — 1, если окно существует и CanCloseWithRightClick включён; иначе 0. Это не результат
# закрытия и не наличие кнопки Cancel.

SUB Main()
    # -1 недействителен для этой индексной команды и даёт 0; это не выбор последнего окна.

    VAR result = UO.IsGumpCanBeClosed(-1)
    UO.Print(STR(result))
END SUB
```

**Разбор параметров и выполнения:**

- -1 недействителен для этой индексной команды и даёт 0; это не выбор последнего окна.

---

[ru](API-UO-IsGumpCanBeClosed) · [en](API-UO-IsGumpCanBeClosed-en) · [uk](API-UO-IsGumpCanBeClosed-uk) · [de](API-UO-IsGumpCanBeClosed-de) · [fr](API-UO-IsGumpCanBeClosed-fr) · [it](API-UO-IsGumpCanBeClosed-it) · [es](API-UO-IsGumpCanBeClosed-es) · [zh-tw](API-UO-IsGumpCanBeClosed-zh-tw) · [ja](API-UO-IsGumpCanBeClosed-ja) · [ko](API-UO-IsGumpCanBeClosed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
